# 7.5. Concurrent mark

A full collection may run its mark phase concurrently with mutators, and its block sweep after it. Minor collection and explicit `nabi_gc_collect` are always stop-the-world ([7.3](703-gc-algorithm.md)). After a concurrent mark, evacuation runs concurrently too when every module was built with the loaded-value barrier (7.5.5), and stop-the-world otherwise.

> [!NOTE]
> This section is informative: it describes the reference runtime's GC, which may change in any release. Only the object layout fixed as ABI in [8.1](../008-abi/801-object-header-abi.md) is normative.

## 7.5.1. When

| `NABIR_GC_CONCURRENT` | Full collection                                                                                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `auto` (default)      | Concurrent mark if old objects total 32 MiB or more, or a pause goal is set ([bare 1.6.12](../../refs-standard-libraries/100-bare/106-gc-pin.md#1612-set_pause_goal---a-pause-goal)) |
| `always`              | Always concurrent mark                                                                                                                                                               |
| `off`                 | Always STW                                                                                                                                                                           |

An unset or empty variable has its default. A value outside those listed prints one warning line on stderr naming the variable, the value and the accepted values, and the variable has its default.

## 7.5.2. Phases

1. **Initial pause (STW).** Run one minor collection and take a snapshot of the roots at a safepoint. Set the global `MARKING` flag.
2. **Concurrent mark.** The marker thread marks starting from the snapshot; once its queue holds enough to share, the `NABIR_GC_WORKERS` helper threads ([7.3.3](703-gc-algorithm.md#733-mark-procedure)) mark beside it, each from a stack of its own. When a pause needs the mark, every one of them stops within a few hundred objects and hands back what it still holds, so the pause waits for no marking. Each object is scanned by the one thread whose atomic `fetch_or` set its `MARK`, so the snapshot (7.5.3) does not depend on how many threads mark. Mutators keep running; one whose allocation outruns the markers marks too (7.5.4).
3. **Final pause (STW).** Drain the SATB buffers, rescan the roots and finish the mark (on the helper threads too, as in a stop-the-world mark), and sweep the large objects. Clear `MARKING`.
4. **Lazy sweep.** The blocks are swept after the final pause while mutators run: by the marker thread, by an allocating thread that finds no free block (it sweeps a few blocks instead of growing the heap), and by the next pause for whatever is left, which every pause finishes first. A block is handed out again as soon as it is swept; free blocks beyond the next cycle's budget go back to the OS first.

## 7.5.3. SATB barrier

Snapshot-at-the-beginning (Yuasa), per object: before an object's first store during mark, the references it held at that moment are logged, so everything reachable when mark began stays marked. It needs no barrier of its own. The generational write barrier ([7.4.2](704-barriers-and-roots.md#742-write-barrier-object-remembering)) already takes its slow path on the first store into an object, and that slow path does the logging. The generational barrier remembers the object stored into; it is not an incremental-update barrier, which would record the stored value instead.

- The slow path on the first write to an `UNLOGGED` object, when `MARKING` is set, records all of that object's current references in the SATB buffer (TLS `nabi_tls_satb_cursor` / `nabi_tls_satb_limit`, [8.3](../008-abi/803-tls-slots.md)).
- While recording, it sets the header's `SATB` bit. A competing store to the same object waits until that bit is cleared.
- A large (LOS) object is logged one 512 B card at a time: the first store into each card records the references that card holds (the slow path receives the slot and the stored size), and two bits per card, after the card table, say whether a card is being or has been recorded. A store waits for at most one card, never for the whole object; the object stays `UNLOGGED` for the rest of the mark.
- So the barrier code the compiler emits is the same whether or not concurrent mark is in use.

## 7.5.4. Allocation and collection

- Allocation during mark is black at line granularity (objects in that line are treated as live). Objects allocated during mark are young after mark finishes.
- No minor collection happens during mark. A mark has twice the young budget to allocate in; past it, the allocating thread marks a share of what is left itself (a mark assist, 4096 objects) and earns more room in proportion: the young budget over the objects the last mark marked, per object marked. Only past four times the budget, or at the heap limit ([bare 1.6.14](../../refs-standard-libraries/100-bare/106-gc-pin.md#1614-set_heap_limit---a-heap-limit)), does allocation finish the mark in a pause. When an assist finds nothing left to mark, it finishes the mark (a short final pause).
- If the lazy sweep finds the heap fragmented, the next minor collection starts a concurrent evacuation (7.5.5); where that is off, the next full collection is done as STW with evacuation (not with a pause goal). The lines allocated during the mark count as occupied in that test ([7.3.1](703-gc-algorithm.md#731-immix-mark-region)), so allocation alone never makes the next full collection stop the world.
- While a `no_collect` region is open ([bare 1.6.13](../../refs-standard-libraries/100-bare/106-gc-pin.md#1613-no_collect---a-region-without-collections)), the marker keeps marking but waits with the final pause until the region closes.

## 7.5.5. Concurrent evacuation

In a program whose every module was built with `-C gc-load-barrier` ([9.1](../009-tools/901-nabic-cli.md)), survivors move out of fragmented blocks while mutators run. A module built without it (its `nabi_gc_module_barrier` call, [8.5](../008-abi/805-extern-symbols.md#nabi_gc_lvb--nabi_gc_module_barrier)) turns concurrent evacuation off for the rest of the process, and so do `NABIR_GC_CONCURRENT_EVAC=off` ([9.9.8](../009-tools/909-debug-tools.md#998-memory--gc-tools)) and targets without threads; evacuation then happens only in STW full collections (7.5.4).

**Loaded-value barrier.** After each load from the heap of a value holding references the collector may move, compiled code tests the thread's `nabi_tls_evac_flag` ([8.3](../008-abi/803-tls-slots.md)). While it is set, each such reference word goes through `nabi_gc_lvb(slot, value)`, which returns the object's new address (copying the object first if no thread has) and stores it back into the slot unless a store changed the slot meanwhile. An `any` value's box word goes through it only when its tag says boxed, a sum value's words only for the variant its tag selects; ambiguous words need none, since what they reach never moves. Before an atomic update of a reference word the word is healed the same way, so the comparison sees the address that stays. A mutator thus never holds the address of an object's old copy, and the write barrier, the SATB barrier, raw pointers and FFI are as without the barrier.

1. **Start pause (STW).** The minor collection after the lazy sweep found the heap fragmented chooses the candidate blocks as in [7.3.1](703-gc-algorithm.md#731-immix-mark-region), reserves free blocks for the copies, and marks every candidate object a root word points into as staying. It sets every thread's `nabi_tls_evac_flag`. At most one concurrent evacuation follows each concurrent mark: the next waits for a new mark.
2. **Copy (concurrent).** The marker thread and the `NABIR_GC_WORKERS` helper threads copy every survivor of the candidates, a block at a time. A thread claims an object by setting its `COPYING` header bit ([8.1.3](../008-abi/801-object-header-abi.md#813-gc_flags-offset-4-u32)), copies it, stores the new address in the old copy's `gc_word` and sets `FORWARDED`; a mutator's barrier reaching the object first copies it the same way, and a thread that finds `COPYING` waits for `FORWARDED`. When the reserved blocks run out, the remaining objects stay.
3. **Fix (concurrent).** The same threads rewrite every precise reference into a candidate held by an object that existed at the start, a block at a time, each word by compare-and-swap so that a racing store wins.
4. **End pause (STW).** It finishes any copying or fixing left, fixes the objects stored into and the objects allocated since the start (the remembered set, dirty cards, young objects), frees the old copies and clears the flags. Any collection that comes during an evacuation ends it first.

Objects not moved are the same as in a stop-the-world evacuation: those roots point to (exact words of a stack map included: a concurrent evacuation rewrites no root word), `PINNED` and `NOMOVE` objects (so raw pointers and pointers handed to C stay valid, [8.5](../008-abi/805-extern-symbols.md#nabi_gc_pin--nabi_gc_unpin)), LOS objects, and objects an ambiguous word points to (every mark notes them, so the full concurrent mark before an evacuation found them all). An object pinned at the start pause, or while the evacuation runs (`nabi_gc_pin` then waits while the object is being copied), stays until the end pause even if unpinned before it. `NABIR_GC_LOG` logs the two pauses as `minor, concurrent evacuation started` and `concurrent evacuation finished`.

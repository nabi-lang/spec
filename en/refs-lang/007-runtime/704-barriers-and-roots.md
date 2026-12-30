# 7.4. Barriers and root tracking

This document defines the [GC](../000-meta/007-glossary.md#gc-garbage-collector)'s mark starting points (roots) and the recording of old → young references (write barrier).

> [!NOTE]
> This section is informative: it describes the reference runtime's GC, which may change in any release. Only the object layout fixed as ABI in [8.1](../008-abi/801-object-header-abi.md) is normative.

## 7.4.1. Root tracking: a shadow stack emitted directly by the compiler

### Choosing a shadow stack

The two most common root-tracking approaches are:

| Approach                   | Advantage                 | Disadvantage                                                         |
| -------------------------- | ------------------------- | -------------------------------------------------------------------- |
| Stack maps                 | Precise, no per-call work | A map format and a stack walk per target; WASM cannot walk its stack |
| Shadow stack (direct emit) | Same code on every target | Extra stack memory and push/pop                                      |

The supported [platform targets](../000-meta/006-platform-targets.md) include 32-bit ARM (`armv7`), 32-bit x86 (`i686`) and WASM. WASM code cannot inspect its own stack, so the only approach applicable to all of them is a [shadow stack](../000-meta/007-glossary.md#shadow-stack), with one chain per thread.

> [!IMPORTANT]
> Nabi's root tracking is a shadow stack whose frame push / pop the compiler emits directly. The chain head is the slot at offset 0 of `nabi_tls` (`nabi_tls_shadow_stack_top`), one per thread ([8.3.8](../008-abi/803-tls-slots.md#838-form-of-compiler-emission)). It works the same way on every supported target (including 32-bit ARM / x86 / WASM).

### Structure of the shadow stack

Each OS thread has its own shadow stack: a linked list, via `prev`, of frames placed on each function's machine stack.

```
nabi_tls_shadow_stack_top ──► frame N      (current function)
                             ├── prev ──► frame N-1 (caller) ──► ... ──► null
                             ├── count = 2
                             ├── slots[0]  ──► &word (local x)      ──► GC object
                             └── slots[1]  ──► &word (spill slot)   ──► GC object
```

```
ShadowFrame {
    prev:  ptr          // caller's frame (null if none)
    count: usize        // number of slots (pointer width)
    slots: [ptr; count] // addresses of words holding GC references
}
```

Above `-O0` a slot `(n << 1) | 1` followed by an address stands for `n` adjacent words from that address, and a frame with `count` 0 points with its one slot at a static descriptor holding the list in 16-bit entries, each address as an offset from the frame ([8.9.12](../008-abi/809-lowering-control.md#8912-shadow-stack-frame)).

On every native target (all but wasm32), outside `--hot` builds, the frame is described by a **stack map** instead ([8.9.12](../008-abi/809-lowering-control.md#8912-shadow-stack-frame)): `count` has its top bit set and holds the complement of the number of the safepoint the function is stopped at (all ones at the first), and the one slot holds the address of the function's map in read-only data. The map lists every root word of the frame, each as its offset from the frame, and marks, for each safepoint, the exact ones: a word that holds an object's start (or null) and that the code reads again after the safepoint, with nothing derived from it outliving the safepoint. A collection may move the object an exact word points to and rewrite the word ([objects pointed to by roots](#objects-pointed-to-by-roots-are-not-moved)).

```
ShadowFrame (stack map) {
    prev:  ptr          // caller's frame (null if none)
    count: usize        // !site: top bit set
    map:   ptr          // the function's map
}
```

`slots` holds not GC reference values but **addresses of words holding GC references**. Such a word is a local variable's stack slot or a spill slot; words inside array elements or `struct` fields are pointed to the same way. So assigning to a variable needs no separate frame update.

### Compiler emit rules

A function needs a frame only if it holds GC references and can reach a safepoint ([8.4.2](../008-abi/804-safepoint.md#842-emission-sites)). Calls to functions that never return (panics) and to runtime functions that neither allocate nor block ([8.5.2](../008-abi/805-extern-symbols.md#functions-that-are-not-safepoints)) do not count. For such functions, the compiler directly emits the following code:

Only locals live across a safepoint need a root.

1. On entry, zero the GC reference words.
2. Reserve a `ShadowFrame` on the machine stack. Before the first safepoint on each path through the function, record the addresses of those words in `slots`, save the current `nabi_tls_shadow_stack_top` in `prev`, then set the head to this frame (link). The link may come earlier, up to the function's entry; where paths join, either all of them have linked or none has. A path that reaches no safepoint need not link.
3. Immediately before every `return` on a path that linked the frame, restore the head to `prev` (unlink). An error return is also an ordinary `return`, so it takes the same path. A panic terminates the process, so no unlink is needed.
4. A local live across back-edge polls only ([8.4.8](../008-abi/804-safepoint.md#848-loop-back-edge-poll)), and across no other safepoint, may instead be registered on the poll's slow path alone: in a second frame whose words the slow path writes (null where the local is dead) just before it links that frame and calls the runtime, and which it unlinks right after. Such a word is written nowhere else. A frame of rule 2 not yet linked on that path is linked and unlinked with it. This rests on one rule: a thread stops for a collection only at a safepoint the compiler counts (a call, an allocation, an entry poll) or at a back-edge poll. A runtime function that is not a safepoint ([8.5.2](../008-abi/805-extern-symbols.md#functions-that-are-not-safepoints)) must therefore never wait for a stop: it neither allocates, nor blocks, nor polls.

When a variable is no longer used (by liveness), the word its root slot points to may be cleared to null. This does not change meaning as long as that word is not read again, and keeps the frame from holding dead objects alive. A stack map lists every root word at every safepoint, as the list does, so the clear matters there too.

With a stack map, rule 2 links `map` instead of the addresses, and every safepoint first stores its number's complement in `count`, unless the word holds it already on every path there. A safepoint here is a call, except inside the native window of an `extern "C"` call ([8.4.10](../008-abi/804-safepoint.md#8410-native-calls)), where the collector may read the frame at any moment: the window's start is the safepoint for the whole window. A reference kept in a register between safepoints is written to its word before each safepoint where the map lists it, and read back after it.

When marking, the GC starts from every thread's chain head, walks the frames, and marks the value of the word each `slots[i]` points to as a root; for a stack-map frame, the words the map lists for the safepoint its `count` names.

### Objects pointed to by roots are not moved

Objects pointed to directly by roots (shadow stack, `static`s, registered thread roots) are not moved in that collection, with one exception: an exact word of a stack map. Its object may move when every root word that points to it is exact; the collector then rewrites those words. The compiler marks a word exact only where its type holds an object's start and nothing outlives the safepoint that holds a copy of it or a pointer computed from it: no live temporary, no argument of the call, no store to memory the frame does not list. A word passed to a runtime function or an `extern "C"` function is never exact at that call, nor is any word inside a native window. So a GC pointer passed to a blocking runtime call or an `extern "C"` function stays in place **as long as the argument is in the roots until the call ends**. If C code keeps the pointer after the call ends, it must be pinned with `nabi_gc_pin` ([8.5.1](../008-abi/805-extern-symbols.md#851-gc-area)).

A coroutine frame is a GC heap object ([7.8](708-coroutine.md)), so the variables in it are tracked through the frame object's scan table, not the shadow stack.

### Contract with the collector

Roots (the shadow stack of this section) and the write barrier ([7.4.2](#742-write-barrier-object-remembering)) are emitted as specified here. The collector requires nothing else from compiler output.

### Coexistence with error propagation

Errors of [Error control flow](../003-expressions/314-error-control-flow.md) are delivered through the return value of a throwing function ([8.6.5](../008-abi/806-calling-convention.md#865-return-of-throwing-functions-value-based-error-propagation)). When an error propagates, each frame still exits through the ordinary return path and pops its shadow stack entry, so the shadow stack always matches the actual call stack without any special adjustment for error handling.

## 7.4.2. Write barrier: object remembering

### Why a write barrier is needed

Minor collection does not enter old objects ([7.3.2](703-gc-algorithm.md#732-sticky-mark-bit-generational-collection)). When an old object comes to point to a young object, the write barrier informs the collector. Otherwise that young object would be reclaimed.

### Object-remembering

The barrier checks **only the header of the destination object `p`**. A surviving (old) object has the `UNLOGGED` bit ([8.1.3](../008-abi/801-object-header-abi.md#813-gc_flags-offset-4-u32)) set along with `STICKY`; on the first write to that object, the whole object is recorded in the remembered set.

```
*p = q;
                                // ↓ barrier (may be before the store)
if (p.gc_flags & UNLOGGED) {
    nabi_gc_wb_slow(p, &p.f, len);  // clear UNLOGGED and put p in the remembered set
}
```

- The header of the stored value `q` (`q.sticky` etc.) is **not read**. `q` may be an inline integer in an `any` slot or an interior pointer of a `str`, so reading it as an object header is unsafe.
- The barrier may be placed before the store.
- The slow path `nabi_gc_wb_slow(obj, slot, len)` takes the object, the address of the slot about to be written and the size of the stored value. It clears `UNLOGGED` with an atomic `fetch_and`. During concurrent mark, it also records the object's current references in the SATB buffer ([7.5.3](705-concurrent-collection.md#753-satb-barrier)); a large object's, only those of the cards `slot..slot + len` spans. So even when several threads write concurrently, only one thread records the object. The slow path must not be a safepoint (a collection must not start inside it).
- A young GC treats objects in the remembered set as roots and marks the young objects they point to. After the collection, `UNLOGGED` is set again on the recorded objects.

### Card marking

Old objects of 8 KiB or more are recorded per 512-byte **card** instead of as a whole object. Such objects have the `CARDED` bit ([8.1.3](../008-abi/801-object-header-abi.md#813-gc_flags-offset-4-u32)) set together with `UNLOGGED`.

- Such an object has a card table (1 byte per 512 B), allocated after the object. The pointer to that card table is in the word immediately before the header.
- The inline fast path checks `UNLOGGED | CARDED` in `p`'s header at once (one load, one branch).
- Order: if `UNLOGGED`, call the slow path first; then, if `CARDED`, mark the cards. So the first store into such an object after a collection puts it in the remembered set, and every store marks its cards.
- If `CARDED`, the barrier marks dirty, inline and without a call, the cards the written slot spans, i.e. from `(slot - p) >> 9` to `(slot + len - 1 - p) >> 9`. So the barrier takes the slot address and the size of the stored value (`len`).
- If `UNLOGGED`, it calls `nabi_gc_wb_slow(p, slot, len)` as above (unchanged).
- Minor collection scans only the dirty cards of the `CARDED` objects in the remembered set and cleans those cards; it does not walk the other large objects. After a concurrent mark, whose barrier records cards for the snapshot instead ([7.5.3](705-concurrent-collection.md#753-satb-barrier)), the next minor collection scans the dirty cards of every `CARDED` object once.

Stores that need no barrier:

| Store                                | Reason                                             |
| ------------------------------------ | -------------------------------------------------- |
| Initializing a just-allocated object | No GC between allocation and store, so still young |
| Writing to a `static`                | Statics are roots                                  |
| Raw `Ptr<T>` memory                  | Not tracked by the GC                              |
| Atomics (non-reference values)       | Not GC references                                  |

### Remembered set

Each thread has a log chunk of 512 words (4 KiB on 64-bit targets, 2 KiB on 32-bit) (TLS slots `nabi_tls_wb_log_cursor` / `nabi_tls_wb_log_limit`). Full chunks, and all chunks at collection or thread exit, are pushed onto a lock-free stack. The collector drains that stack and uses the recorded objects as roots.

### Inline cost

The fast path is one load of `p`'s header and one branch (`UNLOGGED | CARDED`); usually both bits are clear (a young object or already recorded), so it passes straight through.

### Compiler emit

The compiler emits the fast path inline; only the slow path calls a runtime function ([8.5](../008-abi/805-extern-symbols.md)).

```
extern "C" {
    fn nabi_gc_wb_slow(obj: Ptr<u8>, slot: ConstPtr<u8>, len: usize);   // clear UNLOGGED and add to the remembered set (slow path, not a safepoint)
}
```

## 7.4.3. Safepoint polling

A collection proceeds while all mutator threads are stopped at safepoints. The compiler emits a safepoint poll in every function and loop (8.4.2's exceptions aside) ([8.4](../008-abi/804-safepoint.md)).

```
poll:
    if tls.yield_flag {
        call nabi_runtime_yield()       // signal arrival at a GC-safe point
    }
```

`nabi_tls_yield_flag` is normally 0. When the collector sets it, each thread stops at its next poll.

## 7.4.4. Walking the shadow stack

When the GC starts marking, it does the following:

```
for each thread T:
    frame = T.nabi_tls_shadow_stack_top
    while frame != null:
        if frame.count & top bit:       // a stack map
            for (word, exact) in frame.map.list(!frame.count):
                ref = *(frame + word)
                if ref != null:
                    mark(ref, pin = !exact)
        else:
            for i in 0..frame.count:
                ref = *frame.slots[i]      // slot is the address of a word
                if ref != null:
                    mark(ref, pin = true)
        frame = frame.prev
```

It walks each thread's shadow stack and adds every live GC object variable to the mark queue. An evacuating collection leaves every pinned object in place and, after moving the others, rewrites each exact word whose object moved.

After that, the mark algorithm ([GC algorithm](703-gc-algorithm.md)) starts from those objects and follows their children.

## 7.4.5. Key TLS slots

Each thread has the following TLS slots. The slots are fields at fixed offsets of one per-thread block, `nabi_tls`, exported by the runtime ([8.3.1](../008-abi/803-tls-slots.md#831-tls-slot-structure)).

| Slot                        | Meaning                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| `nabi_tls_yield_flag`       | Whether to `yield` at a safepoint                                                                       |
| `nabi_tls_tlab_cursor`      | Next allocation position in the [TLAB](../000-meta/007-glossary.md#tlab-thread-local-allocation-buffer) |
| `nabi_tls_tlab_limit`       | End of the TLAB                                                                                         |
| `nabi_tls_shadow_stack_top` | Shadow stack chain head (innermost frame)                                                               |
| `nabi_tls_wb_log_cursor`    | Position in the write barrier log                                                                       |
| `nabi_tls_mutator_state`    | Current mutator state (running / GC-cooperating)                                                        |

Detailed TLS slot definitions are in [TLS slots](../008-abi/803-tls-slots.md).

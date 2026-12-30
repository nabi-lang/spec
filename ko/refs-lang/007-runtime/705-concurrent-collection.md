# 7.5. 동시 mark

full 수집은 mark 단계를 mutator와 동시에 실행할 수 있고, block sweep은 그 뒤에 mutator와 함께 합니다. minor 수집과 명시적 `nabi_gc_collect` 호출은 언제나 stop-the-world입니다([7.3](703-gc-algorithm.md)). 동시 mark 뒤의 evacuation은 모든 모듈을 loaded-value barrier를 넣어 빌드했으면 역시 동시에 하고(7.5.5), 그렇지 않으면 stop-the-world로 합니다.

> [!NOTE]
> 이 절은 비규범(참고용)입니다. 참조 런타임의 GC를 설명하며, 어느 릴리스에서든 바뀔 수 있습니다. 규범은 [8.1](../008-abi/801-object-header-abi.md)에서 ABI로 고정한 객체 레이아웃뿐입니다.

## 7.5.1. 언제

| `NABIR_GC_CONCURRENT` | full 수집                                                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `auto` (기본)         | old 객체가 32 MiB 이상이거나 일시 정지 목표가 있으면 동시 mark([bare 1.6.12](../../refs-standard-libraries/100-bare/106-gc-pin.md#1612-set_pause_goal-일시-정지-목표)) |
| `always`              | 언제나 동시 mark                                                                                                                                                       |
| `off`                 | 언제나 STW                                                                                                                                                             |

설정하지 않았거나 비어 있는 변수는 기본값을 씁니다. 값이 표에 없으면 런타임은 stderr에 경고 한 줄을 출력하고 기본값을 씁니다. 경고에는 변수 이름, 그 값, 허용되는 값이 들어갑니다.

## 7.5.2. 단계

1. **시작 pause (STW).** minor 수집을 한 번 하고, safepoint에서 루트의 스냅숏을 뜹니다. 전역 `MARKING` 플래그를 켭니다.
2. **동시 mark.** marker 스레드가 스냅숏에서 출발해 mark합니다. 큐에 나눌 만큼 쌓이면 도우미 스레드 `NABIR_GC_WORKERS`개([7.3.3](703-gc-algorithm.md#733-mark의-절차))가 저마다 자기 스택에서 함께 mark합니다. pause가 mark를 넘겨받아야 하면 모두 수백 객체 안에 멈추고 들고 있던 일을 돌려주므로, pause는 mark가 끝나기를 기다리지 않습니다. 객체는 atomic `fetch_or`로 `MARK`를 켠 스레드 하나만 훑으므로, 스냅숏(7.5.3)은 mark하는 스레드 수와 상관없이 지켜집니다. mutator는 계속 실행되고, 할당이 marker를 앞지른 mutator는 직접 mark를 돕습니다(7.5.4).
3. **마지막 pause (STW).** SATB 버퍼를 비우고 루트를 다시 훑어 mark를 마친 뒤(stop-the-world mark처럼 도우미 스레드도 함께 합니다) 큰 객체를 sweep합니다. `MARKING`을 끕니다.
4. **지연 sweep.** block은 마지막 pause 뒤에 mutator가 실행되는 동안 sweep합니다. marker 스레드가 하고, 빈 block을 찾지 못한 할당 스레드가 힙을 늘리는 대신 block 몇 개를 sweep하고, 남은 것은 다음 pause가 마칩니다. 모든 pause는 먼저 이것부터 끝냅니다. sweep한 block은 바로 다시 나눠 줍니다. 다음 사이클의 예산을 넘는 빈 block은 그 전에 OS에 돌려줍니다.

## 7.5.3. SATB 배리어

객체 단위의 snapshot-at-the-beginning(Yuasa) 방식입니다. mark 중 어떤 객체에 처음 store하기 전에 그 순간 객체가 가진 참조를 기록하므로, mark를 시작할 때 도달 가능했던 것은 모두 mark된 채로 남습니다. 따로 barrier가 필요하지 않습니다. 세대 수집의 write barrier([7.4.2](704-barriers-and-roots.md#742-write-barrier-object-remembering))가 이미 객체에 처음 store할 때 slow path를 타고, 그 slow path가 기록을 맡습니다. 세대 수집 barrier는 store 대상 객체를 기억합니다. 저장되는 값을 기록하는 incremental update barrier가 아닙니다.

- `UNLOGGED` 객체에 처음 쓰면 slow path를 탑니다. 이때 `MARKING`이 켜져 있으면 slow path는 그 객체의 현재 참조를 모두 SATB 버퍼에 기록합니다(TLS `nabi_tls_satb_cursor` / `nabi_tls_satb_limit`, [8.3](../008-abi/803-tls-slots.md)).
- slow path는 기록하는 동안 헤더의 `SATB` 비트를 켭니다. 같은 객체에 경쟁하는 store는 그 비트가 꺼질 때까지 기다립니다.
- 큰(LOS) 객체는 512 B card 하나씩 기록합니다. card마다 처음 하는 store가 그 card가 가진 참조를 기록합니다(slow path는 슬롯과 저장하는 크기를 받습니다). card table 뒤에 card마다 두 비트를 두어 기록 중인지, 기록했는지 나타냅니다. store는 객체 전체가 아니라 많아야 card 하나를 기다립니다. 객체는 mark가 끝날 때까지 `UNLOGGED`로 남습니다.
- 그래서 컴파일러가 내보내는 barrier 코드는 동시 mark를 쓰든 안 쓰든 같습니다.

## 7.5.4. 할당과 수집

- mark 중의 할당은 line 단위로 black입니다. 그 line의 객체는 살아 있는 것으로 봅니다. mark 중에 할당된 객체는 mark가 끝나면 young 객체가 됩니다.
- mark 중에는 minor 수집을 하지 않습니다. mark에는 young 예산의 두 배까지 할당할 수 있습니다. 그것을 넘으면 할당하는 스레드가 남은 mark의 일부(객체 4096개)를 직접 하고(mark assist), 한 만큼 할당할 자리를 더 얻습니다. 얻는 양은 객체 하나에 young 예산을 직전 mark가 mark한 객체 수로 나눈 만큼입니다. 예산의 네 배를 넘거나 힙 상한([bare 1.6.14](../../refs-standard-libraries/100-bare/106-gc-pin.md#1614-set_heap_limit-힙-상한))에 이르러야 할당이 pause 안에서 mark를 끝냅니다. assist가 더 mark할 것이 없음을 알면 mark를 끝냅니다(짧은 마지막 pause).
- 지연 sweep이 힙의 단편화를 찾으면 다음 minor 수집이 동시 evacuation을 시작합니다(7.5.5). 동시 evacuation이 꺼져 있으면 다음 full 수집은 evacuation을 포함한 STW로 합니다(일시 정지 목표가 있으면 하지 않습니다). 이 판단에서 mark 중에 할당한 line은 차 있는 것으로 셉니다([7.3.1](703-gc-algorithm.md#731-immix-mark-region)). 그래서 할당만으로 다음 full 수집이 world를 멈추지는 않습니다.
- `no_collect` 구간([bare 1.6.13](../../refs-standard-libraries/100-bare/106-gc-pin.md#1613-no_collect-수집하지-않는-구간))이 열려 있는 동안 marker는 mark를 계속하되, 마지막 pause는 구간이 닫힐 때까지 미룹니다.

## 7.5.5. 동시 evacuation

모든 모듈을 `-C gc-load-barrier`([9.1](../009-tools/901-nabic-cli.md))로 빌드한 프로그램에서는 mutator가 실행되는 동안 살아남은 객체를 단편화된 block 밖으로 옮깁니다. 이 옵션 없이 빌드한 모듈이 있으면(그 모듈의 `nabi_gc_module_barrier` 호출, [8.5](../008-abi/805-extern-symbols.md#nabi_gc_lvb--nabi_gc_module_barrier)) 프로세스가 끝날 때까지 동시 evacuation이 꺼집니다. `NABIR_GC_CONCURRENT_EVAC=off`([9.9.8](../009-tools/909-debug-tools.md#998-메모리--gc-도구))와 스레드가 없는 타깃도 마찬가지입니다. 그러면 evacuation은 STW full 수집에서만 합니다(7.5.4).

**loaded-value barrier.** 컴파일된 코드는 수집기가 옮길 수 있는 참조를 담은 값을 힙에서 읽을 때마다 그 뒤에 스레드의 `nabi_tls_evac_flag`([8.3](../008-abi/803-tls-slots.md))를 검사합니다. 플래그가 켜져 있는 동안 그런 참조 word는 하나하나 `nabi_gc_lvb(slot, value)`를 거칩니다. 이 함수는 객체의 새 주소를 반환하고(아직 어느 스레드도 복사하지 않았으면 먼저 복사합니다), 그사이 store가 슬롯을 바꾸지 않았으면 그 주소를 슬롯에 다시 저장합니다. `any` 값의 box word는 tag가 box라고 할 때만, 합 타입 값의 word는 tag가 고른 변형의 것만 거칩니다. 모호한 word는 거치지 않아도 됩니다. 그 word가 닿는 객체는 옮기지 않기 때문입니다. 참조 word를 atomic으로 갱신하기 전에도 그 word를 같은 방식으로 고쳐 두므로, 비교는 남을 주소를 봅니다. 그래서 mutator는 객체의 옛 복사본 주소를 들고 있는 일이 없고, write barrier, SATB barrier, 원시 포인터, FFI는 이 barrier가 없을 때와 같습니다.

1. **시작 pause (STW).** 지연 sweep이 힙의 단편화를 찾은 뒤의 minor 수집이 [7.3.1](703-gc-algorithm.md#731-immix-mark-region)에서처럼 후보 block을 고르고, 복사본을 놓을 빈 block을 확보하고, 루트 word가 안을 가리키는 후보 객체를 모두 남을 객체로 표시합니다. 모든 스레드의 `nabi_tls_evac_flag`를 켭니다. 동시 mark 한 번 뒤에는 동시 evacuation이 많아야 한 번 오고, 다음 evacuation은 새 mark를 기다립니다.
2. **복사 (동시).** marker 스레드와 도우미 스레드 `NABIR_GC_WORKERS`개가 후보 block의 살아남은 객체를 block 단위로 모두 복사합니다. 스레드는 헤더의 `COPYING` 비트([8.1.3](../008-abi/801-object-header-abi.md#813-gc_flags오프셋-4-u32))를 켜서 객체를 차지하고, 복사한 뒤 새 주소를 옛 복사본의 `gc_word`에 저장하고 `FORWARDED`를 켭니다. mutator의 barrier가 먼저 객체에 닿으면 같은 방식으로 복사하고, `COPYING`을 본 스레드는 `FORWARDED`가 켜질 때까지 기다립니다. 확보한 block이 바닥나면 남은 객체는 그 자리에 남습니다.
3. **고치기 (동시).** 같은 스레드들이 시작할 때 있던 객체가 가진, 후보를 가리키는 정밀 참조를 block 단위로 모두 고칩니다. 경쟁하는 store가 이기도록 word마다 compare-and-swap으로 고칩니다.
4. **끝 pause (STW).** 남은 복사와 고치기를 마치고, 시작 뒤에 store된 객체와 할당된 객체(remembered set, dirty card, young 객체)를 고치고, 옛 복사본을 해제하고 플래그를 끕니다. evacuation 중에 오는 수집은 무엇이든 먼저 evacuation을 끝냅니다.

옮기지 않는 객체는 stop-the-world evacuation과 같습니다. 루트가 가리키는 객체(stack map의 exact word가 가리키는 객체도 포함합니다. 동시 evacuation은 루트 word를 고쳐 쓰지 않습니다), `PINNED`와 `NOMOVE` 객체(그래서 원시 포인터와 C에 넘긴 포인터는 계속 유효합니다, [8.5](../008-abi/805-extern-symbols.md#nabi_gc_pin--nabi_gc_unpin)), LOS 객체, 모호한 word가 가리키는 객체입니다. 마지막 것은 mark할 때마다 기록하므로, evacuation 앞의 동시 full mark가 모두 찾아 둡니다. 시작 pause 때 pin된 객체와 evacuation 중에 pin된 객체(이때 `nabi_gc_pin`은 객체가 복사되는 동안 기다립니다)는 그 전에 unpin되어도 종료 pause까지 옮기지 않습니다. `NABIR_GC_LOG`는 두 pause를 `minor, concurrent evacuation started`와 `concurrent evacuation finished`로 기록합니다.

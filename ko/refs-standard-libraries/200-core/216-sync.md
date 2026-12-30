# 2.16. sync: 동시성 기본 요소

`core::sync` 모듈은 공유 상태에 안전하게 접근하는 기본 트레잇과 타입을 정의합니다. Nabi의 GC와 M:N 스케줄러 아래에서 여러 task나 스레드가 데이터를 공유할 때 씁니다.

`Atomic`, `Mutex`, `RwLock`, `Cell`은 [prelude](../000-meta/002-import.md)에 들어 있어 따로 가져오지 않아도 씁니다. 순서 enum(`LoadOrdering`, `StoreOrdering`, `UpdateOrdering`)은 들어 있지 않지만 그 변형은 매개변수 타입으로 정해집니다(`x.load(SeqCst)`). 동시성 코드임을 드러내고 싶은 자리에서는 다음처럼 필요한 항목만 가져오기를 권장합니다.

```nabi
use core::sync::{Atomic, Mutex, RwLock, Once, Condvar, Cell};
```

## 2.16.1. 기본 요소 개요

기본 요소는 각각 다른 동시성 상황을 맡습니다. 각 타입의 의미와 쓰는 자리는 다음과 같습니다.

| 타입                                | 의미                                                                                                                                       | 사용 자리                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| `Atomic<T>`                         | lock-free 원자 연산 (T = primitive)                                                                                                        | counter, flag, sequence number |
| `Mutex<T>`                          | 배타적 잠금 (쓰는 쪽 하나)                                                                                                                 | 공유 가변 상태                 |
| `RwLock<T>`                         | 읽는 쪽 여럿 또는 쓰는 쪽 하나                                                                                                             | 읽기가 많은 상태               |
| `Cell<T>`                           | thread-local interior mutability (no lock)                                                                                                 | single-threaded mutable        |
| `Once`                              | 초기화를 정확히 한 번 실행 (2.16.4a)                                                                                                       | 지연 전역 설정                 |
| `Condvar`                           | `Mutex` 아래에서 조건을 기다림 (2.16.4a)                                                                                                   | 생산자 / 소비자                |
| `Frozen<T>`                         | 복사한 값을 읽기 전용으로 공유 (2.16.4b)                                                                                                   | 공유 설정                      |
| `Semaphore`                         | 허가(permit) 개수 (2.16.4c)                                                                                                                | 동시 실행 수 제한              |
| `Barrier`                           | `n`개 호출자가 서로를 기다림 (2.16.4c)                                                                                                     | 단계별 작업                    |
| `OnceCell<T>`, `Lazy<T>`            | 한 번 정한 뒤 읽기만 하는 값 (2.16.4d)                                                                                                     | 지연 전역 값                   |
| `FrozenList<T>`, `FrozenDict<K, V>` | 아무도 바꾸지 않는 컬렉션을 복사 없이 공유 ([2.9.7b](209-collections.md#297b-frozenlistt--frozendictk-v-s--frozensett-s-읽기-전용-컬렉션)) | 테이블, 읽기 위주 맵           |

## 2.16.2. `Atomic<T>`: lock-free 원자 타입

가장 가벼운 기본 요소는 `Atomic<T>`입니다. 내부는 T마다 atomic 명령어로 구현합니다. 형태는 다음과 같습니다.

```nabi
struct Atomic<T> {
    // 내부: T 별 atomic 명령어로 다루는 원소 하나짜리 cell
}

trait AtomicPrimitive { /* marker: i8/i16/i32/i64/isize, u8/u16/u32/u64/usize, bool, Ptr<T> */ }

impl<T: AtomicPrimitive + PartialEq> Atomic<T> {
    const fn new(value: T) -> Atomic<T>;

    fn load(self, ordering: LoadOrdering = SeqCst) -> T;
    fn store(self, value: T, ordering: StoreOrdering = SeqCst);
    #[discardable]
    fn swap(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
    fn compare_exchange(
        self, current: T, new: T,
        success: UpdateOrdering, failure: LoadOrdering,
    ) -> Result<T, T>;                  // 실패 결과도 값, 에러가 아님
    fn compare_exchange_weak(
        self, current: T, new: T,
        success: UpdateOrdering, failure: LoadOrdering,
    ) -> Result<T, T>;                  // 실패 결과도 값, 에러가 아님

    // 정수 전용, fetch_* 는 모두 #[discardable]
    fn fetch_add(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
    fn fetch_sub(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
    fn fetch_and(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
    fn fetch_or(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
    fn fetch_xor(self, value: T, ordering: UpdateOrdering = SeqCst) -> T;
}

impl Atomic<i32> {
    fn wait(self, expected: i32);                          // 값이 expected 인 동안 대기
    fn wait_timeout(self, expected: i32, timeout: Duration);   // wait, 최대 timeout 까지 (남은 시간이 없으면 바로 돌아옴)
    fn wake(self);                                         // 이 cell 에서 wait 중인 스레드를 모두 깨움
}
```

`wait`는 이유 없이 돌아올 수 있으므로 호출자가 조건을 다시 확인합니다(futex 의미).

`store`는 swap이 아니라 atomic store입니다. 이 구현에서 `compare_exchange_weak`는 이유 없이 실패하지 않고 `compare_exchange`와 똑같이 동작합니다. `compare_exchange`가 이전 값을 `current`와 비교하므로 `PartialEq`가 필요합니다. `Ptr<T>`는 주소로 비교합니다.

### `LoadOrdering`, `StoreOrdering`, `UpdateOrdering`

원자 연산은 메모리 순서 보장 강도에 따라 다섯 가지로 나뉩니다. 연산 종류마다 그 연산이 받을 수 있는 ordering만 담은 타입이 따로 있어서, 맞지 않는 ordering은 실행 중 검사가 아니라 컴파일 에러가 됩니다(Swift Atomics의 구분).

```nabi
enum LoadOrdering   { Relaxed, Acquire, SeqCst }                     // load, 실패한 compare-exchange
enum StoreOrdering  { Relaxed, Release, SeqCst }                     // store
enum UpdateOrdering { Relaxed, Acquire, Release, AcqRel, SeqCst }    // swap, fetch_*, 성공한 compare-exchange
```

| Ordering  | 의미                             |
| --------- | -------------------------------- |
| `Relaxed` | 동기화 없음 (counter 등)         |
| `Acquire` | load 후 동기화 보장              |
| `Release` | store 전 동기화 보장             |
| `AcqRel`  | read-modify-write 시 양방향      |
| `SeqCst`  | 전역 순차 일관성 (default, 안전) |

각 ordering은 C++20의 뜻을 가집니다. ordering이 속하는 메모리 모델(happens-before, 어떤 라이브러리 연산이 동기화하는지, 데이터 경쟁)은 [refs-lang 7.9](../../refs-lang/007-runtime/709-memory-model.md)에 있습니다. 기본값은 안전한 `SeqCst`입니다. load는 release할 수 없고 store는 acquire할 수 없습니다. `a.store(x, Acquire)`는 컴파일 에러입니다(`StoreOrdering`에는 `Acquire`가 없고, store는 `Relaxed`, `Release`, `SeqCst`를 받습니다). compare-exchange의 실패 ordering은 load ordering입니다. 변형은 접두 없이 씁니다. 매개변수의 타입이 enum을 정합니다([refs-lang 2.4.8](../../refs-lang/002-types/204-enum.md#248-기대-타입으로-정하는-맨-변형)). 세 타입은 prelude에 없고, 이름이 비교용 `cmp::Ordering`과 겹치지 않습니다. ordering 인자는 컴파일 타임 상수여야 합니다. 약한 ordering은 성능이 중요한 자리에서만 신중하게 쓰기를 권장합니다.

### 사용 예

가장 흔한 용도인 카운터 증가는 다음과 같이 씁니다.

```nabi
static COUNTER: Atomic<i32> = Atomic::new(0);

task::spawn(async { COUNTER.fetch_add(1, Relaxed); });
task::spawn(async { COUNTER.fetch_add(1, Relaxed); });
// 결과: COUNTER == 2 (race 없음)

let v = COUNTER.load(SeqCst);     //→ 2
```

### CAS (compare-and-swap)

atomic 연산에 없는 갱신은 compare-and-swap 루프로 만듭니다. 다음은 지금까지 저장된 값 가운데 가장 큰 값을 유지하는 예입니다.

```nabi
fn store_max(cell: Atomic<i64>, x: i64) {
    let cur = cell.load(Acquire);
    loop {
        if cur >= x { break; }
        match cell.compare_exchange(cur, x, AcqRel, Acquire) {
            Ok(_)       => break,
            Err(actual) => cur = actual,          // 다른 task 가 먼저. 그 값으로 재시도
        }
    }
}
```

원소 타입은 `AtomicPrimitive`여야 합니다. `List<T>` 같은 컬렉션은 `Atomic`에 담을 수 없습니다. 이 트레잇은 sealed입니다([refs-lang 6.2.14](../../refs-lang/006-meta-system/602-built-in-attributes.md#6214-sealed-정의한-패키지에서만-구현)). 위의 타입이 impl의 전부이고, 다른 패키지에서 `impl AtomicPrimitive`를 쓰면 에러입니다. 공유 컬렉션은 `Mutex<T>`(2.16.3)에 둡니다.

## 2.16.3. `Mutex<T>`: 배타적 잠금

원자 연산만으로 표현하기 어려운 공유 상태에는 `Mutex<T>`를 씁니다. 내부는 futex와 페이로드로 이루어집니다. `using`으로 묶은 가드가 잠금을 풉니다.

```nabi
struct Mutex<T> {
    // 내부: futex + payload
}

impl<T> Mutex<T> {
    const fn new(value: T) -> Mutex<T>;
    const unsafe fn new_unshared(value: T) -> Mutex<T>;   // 넘김 복사 없는 new

    fn lock(self) -> MutexGuard<T>;            // 스레드를 block
    fn lock_async(self) -> LockFuture<T>;      // await m.lock_async(): task 만 중단 (Future<Output = MutexGuard<T>>)
    fn try_lock(self) -> MutexGuard<T> | none; // non-blocking
    fn with<R>(self, f: fn(T) -> R) -> R;      // 잠그고 f(값), 풂
}

struct MutexGuard<T> { /* RAII guard */ }

impl<T> Drop for MutexGuard<T> {
    fn drop(ref self) {
        // futex_wake + 잠금 해제
    }
}

impl<T> MutexGuard<T> {
    fn get(self) -> T;                  // 보호된 값의 범위 한정 뷰
    fn get_clone(self) -> T where T: Clone;   // 깊은 복사본, 잠금보다 오래 살아도 됨
    fn set(self, value: T);             // 값 교체
    fn update(self, f: fn(T) -> T);     // 읽고 바꿔 씀
}
```

가드는 자신이 보호하는 값의 메서드를 전달(forward)하지 않습니다. `MutexGuard<List<i32>>`에 `g.push(1)`을 쓰면 에러입니다. 값에는 `get`, `set`, `update`로 접근합니다.

`m.with(f)`는 잠그고, 보호하는 값으로 `f`를 호출하고, `f`가 돌아오면 풀며 그 결과를 돌려줍니다: `log.with(|v| v.push(x))`, `let n = log.with(|v| v.len())`. 값은 `get()`의 뷰처럼 `ThreadLocal::with`의 규칙으로 `f`에 빌려줍니다. 값은 `f` 밖으로 나갈 수 없으므로(반환, 저장, 전송, 피호출자나 클로저가 보관) `f`는 `async`일 수 없습니다(E0136). 복사본(`.clone()`)이나 값으로 계산한 것을 돌려주세요. 여러 문장이나 `await`에 걸쳐 잠금을 쥐려면 가드를 둡니다(`using g = m.lock()`). `RwLock::read_with(f)`와 `write_with(f)`는 읽기 잠금과 쓰기 잠금으로 같은 일을 합니다.

### 사용 예

가드를 `using`으로 묶으면 블록을 빠져나갈 때 `drop`되어 잠금이 풀립니다. `using` 없이 받은 가드는 자동으로 풀리지 않으므로 항상 `using`으로 묶어야 합니다. 가드는 호출, 메서드 호출, `await`에서 받습니다. 받은 가드로는 세 가지만 할 수 있습니다. 바인딩(`let`, 패턴, `using`)을 초기화하거나, 변수에 대입하거나, 호출자에게 넘기는(`return`, 함수의 값) 것입니다. 함수에 넘기거나, 그 위에서 메서드를 부르거나, 필드나 컬렉션에 저장하거나, 버리면 컴파일 에러입니다. `using`으로 묶은 가드는 함수에 넘길 수 있습니다. `using` 없이 묶은 가드는 넘긴다고 해서 풀리지 않습니다. `using`으로 풀리지 않는 일반 `let`(또는 `if let`)으로 가드를 묶거나, `lock`이 돌려준 가드를 버리면 컴파일 에러입니다.

`Mutex::new(value)`는 `value`를 넘겨받습니다. 그 뒤에 호출자의 핸들을 쓰면 컴파일 에러입니다. 다음도 모두 컴파일 에러입니다([2.13.9](213-marker.md#2139-send--sync-스레드-경계-마커)).

- 가드의 `using` 블록이 끝난 뒤 `get`이 돌려준 것이나 `set`이 준 것을 쓰는 것
- 가드가 쥐고 있는 동안(set으로 잠금에 새 값을 주기 전까지) 그 값을 넘기는 것
- 그것을 돌려주거나, yield하거나, 블록의 값으로 삼거나, 블록 뒤에 실행하는 코루틴에 주는 것
- 그것을 담은 에러를 던지는 것(`throw Leak { xs: g.get() };`). 잡는 쪽은 잠금이 풀린 뒤에 실행됩니다
- 그것을 간직하는 함수(`Cell`, 필드, 캡처, 스레드 로컬에 저장하는 함수)에 넘기는 것. 이 에러(E0106)는 호출 위치에서 나며 도움말이 `get_clone()`을 알려 줍니다

`get`이 돌려주는 것은 범위가 한정된 뷰입니다. 가드처럼 `Send`도 `Sync`도 아닙니다. `get_clone()`은 깊은 복사본을 돌려주며(`T: Clone`), 이것은 잠금보다 오래 살아도 됩니다. 뷰는 `using` 블록 안에서 다루거나 `get_clone()`을 남겨 두세요. 가드는 `!Sync`이고 자기 `using` 블록 안에서만 쓸 수 있습니다. 블록이 끝난 뒤 가드의 복사본(컬렉션, 클로저, 필드 안의 것)을 쓰면 컴파일 에러입니다. 다른 스레드에서 도는 클로저에서 값을 쓰려면 먼저 깊은 복사본을 받고(`let v = g.get_clone();`) `v`를 캡처합니다. `RwLockReadGuard`와 `RwLockWriteGuard`에도 같은 `get`, `get_clone`이 있습니다. 실행 시에는 `new`, `set`, `update`가 값이 들여오는 컬렉션의 복사본을 저장합니다(2.13.9). `new_unshared`는 복사를 건너뜁니다. 이때 `value`의 컬렉션에 다른 것이 닿지 않는다는 점(방금 만든 값)은 호출자가 보장합니다.

```nabi
static STATE: Mutex<List<i32>> = Mutex::new([]);

task::spawn(async {
    using g = STATE.lock() {
        g.update(|xs| { xs.push(42); xs });
    }   // ← g.drop() → 잠금 해제 ([2.13 marker](213-marker.md))
});
```

### deadlock 회피: `try_lock`

교착 상태를 피하려면 블록하지 않고 `try_lock`으로 한 번 시도해 볼 수 있습니다.

```nabi
match STATE.try_lock() {
    v: sync::MutexGuard<List<i32>> => using g = v { g.update(|xs| { xs.push(1); xs }); },
    none => { log("locked, skip"); },
}
```

### poisoning: 없음

Nabi의 Mutex는 Rust의 PoisonError 모델과 다릅니다. panic이 일어나도 잠금은 자동으로 풀리고, 다음 task는 정상적으로 들어갈 수 있습니다. 이렇게 설계한 이유는 두 가지입니다.

1. panic은 잡을 수 없고 프로세스를 끝내므로 panic 도중의 잠금 상태를 다른 task가 볼 일이 없습니다. 예외는 C가 호출하는 함수의 `#[on_panic]`입니다. 건너뛴 프레임의 drop은 실행되지 않고, 그 프레임이 잠근 `Mutex`는 잠긴 채 남습니다(잠금을 쥔 채 panic하지 말고 에러 값을 반환하세요). 에러가 `throw`로 전파되어 `using` 블록을 벗어날 때에는 [`using`이 Drop을 호출](213-marker.md#2134-drop-해제-시-정리)합니다. 그래서 `MutexGuard`의 drop이 잠금을 풉니다.
2. poisoning은 보수적으로 보이지만 쓰는 쪽의 부담이 크고, 대부분 거짓 양성(false positive)입니다.

에러로 빠져나가기 전에 일관성을 꼭 되돌려야 하는 자리에서는 다음과 같이 직접 처리합니다.

```nabi
using g = MUTEX.lock() {
    try unsafe_op(g) catch e {
        g.set(known_good_state());
        throw e;
    };
}
```

## 2.16.4. `RwLock<T>`: 읽기와 쓰기 분리

읽기가 쓰기보다 훨씬 많은 자리에는 `RwLock<T>`가 더 맞습니다. 읽는 쪽 여럿과 쓰는 쪽 하나를 나눠 처리량을 높입니다.

```nabi
struct RwLock<T> { /* ... */ }

impl<T> RwLock<T> {
    const fn new(value: T) -> RwLock<T>;

    fn read(self) -> RwLockReadGuard<T>;        // 다중 reader OK
    fn write(self) -> RwLockWriteGuard<T>;      // 단일 writer

    fn try_read(self) -> RwLockReadGuard<T> | none;
    fn try_write(self) -> RwLockWriteGuard<T> | none;

    fn read_async(self) -> ReadFuture<T>;       // await l.read_async(): task 만 중단
    fn write_async(self) -> WriteFuture<T>;

    fn read_with<R>(self, f: fn(T) -> R) -> R;  // Mutex::with 와 같음, 읽기 잠금 아래에서
    fn write_with<R>(self, f: fn(T) -> R) -> R; // Mutex::with 와 같음, 쓰기 잠금 아래에서
}

struct RwLockReadGuard<T> { /* RAII 가드: 읽기 잠금을 풂 */ }

impl<T> RwLockReadGuard<T> {
    fn get(self) -> T;                  // 보호된 값의 범위 한정 뷰
    fn get_clone(self) -> T where T: Clone;   // 깊은 복사본, 잠금보다 오래 살아도 됨
}

struct RwLockWriteGuard<T> { /* RAII 가드: 쓰기 잠금을 풂 */ }

impl<T> RwLockWriteGuard<T> {
    fn get(self) -> T;
    fn get_clone(self) -> T where T: Clone;
    fn set(self, value: T);             // 값을 바꿈
    fn update(self, f: fn(T) -> T);     // 읽고, 변환하고, 다시 씀
}

// 두 가드 모두: Drop (잠금을 풂), Debug, !Sync
```

설정이나 캐시처럼 읽기가 대부분인 상태에 알맞습니다. 쓰기가 드문 작업에서는 Mutex보다 처리량이 높습니다.

```nabi
static CONFIG: RwLock<Config> = RwLock::new(Config::default());

using c = CONFIG.read() {        // 다른 reader 와 동시 OK
    process(c);
}   // ← read guard drop, lock 해제

using w = CONFIG.write() {       // 잠시 모든 reader 차단
    w.set(Config::load_from_file());
}
```

`RwLock<T>`는 `T`가 `Send + Sync`일 때만 `Sync`입니다([2.16.5](#send--sync-마커)). 그래서 여기서 `Config`는 `Sync`여야 합니다. 그 안의 컬렉션은 얼립니다(`RwLock<FrozenDict<K, V>>`). 읽는 쪽은 그것을 공유하고, 쓰는 쪽은 통째로 바꿉니다(2.16.4b).

`Mutex`와 마찬가지로 `RwLock::new(value)`는 `value`를 넘겨받습니다. 그 뒤에 호출자의 핸들을 쓰면 컴파일 에러입니다. `using` 블록이 끝난 뒤 가드의 `get`이 돌려준 것이나 `set`이 준 것을 쓰는 것도 컴파일 에러입니다. 가드가 쥐고 있는 동안(set으로 잠금에 새 값을 주기 전까지) 그것을 넘기는 것, 블록 안에서 그것을 돌려주는 것도 마찬가지입니다([2.13.9](213-marker.md#2139-send--sync-스레드-경계-마커)). 값은 `using` 블록 안에서 다루거나 `clone()`을 남겨 두세요. `Mutex`와 마찬가지로 `new`와 쓰기 가드의 `set`, `update`는 복사본을 저장합니다.

`RwLock` 가드에도 같은 규칙이 적용됩니다. `read` / `write`의 가드를 `using`이 풀지 않는 일반 `let`(또는 `if let`)으로 묶거나 버리면 컴파일 에러입니다.

## 2.16.4a. `Once` / `Condvar`

Rust와 같은 모양의 기본 요소 두 가지입니다. poisoning은 없습니다.

```nabi
struct Once { /* ... */ }
impl Once {
    const fn new() -> Once;
    fn call_once(self, f: fn());          // 처음 한 번만 f 실행, 동시 호출자는 끝날 때까지 대기
    fn is_completed(self) -> bool;        // call_once 가 한 번 끝났으면 true
}

struct Condvar { /* ... */ }
impl Condvar {
    const fn new() -> Condvar;
    fn wait<T>(self, guard: MutexGuard<T>) -> MutexGuard<T>;   // 잠금을 풀고 대기, 깨면 다시 잠금
    fn wait_async<T>(self, guard: MutexGuard<T>) -> CondvarWait<T>;   // g = await cv.wait_async(g): task 만 중단
    fn notify_one(self);
    fn notify_all(self);
}
```

`wait`는 이유 없이 깨어날(spurious wakeup) 수 있으므로 조건을 루프에서 다시 확인합니다. `notify_one`은 기다리는 쪽을 적어도 하나 깨웁니다. 기다리는 쪽이 async이면 둘 이상 깨울 수도 있습니다.

### async 잠금과 취소

`lock_async` / `read_async` / `write_async` / `wait_async`의 future는 취소된 poll에서 잠금을 잡지 않습니다([2.18.4](218-task.md#2184-협력적-취소-taskcancel)). 취소된 `wait_async`는 다음과 같이 끝납니다.

- 뮤텍스가 비어 있으면 다시 잡습니다. 그래서 호출자의 `using` 가드가 평소처럼 풉니다.
- 다른 task가 잡고 있으면 잡지 않고 떠납니다. 버려지는 가드는 그 뮤텍스를 풀지 않습니다.

## 2.16.4b. `Frozen<T>`: 읽기 전용 공유

한 번 만든 뒤 읽기만 하는 값(설정, 신뢰 앵커, 표)은 `Frozen<T>`로 공유합니다. 어느 스레드든 잠금 없이 읽을 수 있습니다.

```nabi
struct Frozen<T> { /* ... */ }   // T: Send 이면 Sync

impl<T> Frozen<T> {
    const fn new(value: T) -> Frozen<T>;   // 다른 것이 닿지 않는 복사본을 둡니다
    fn get(self) -> T;                       // 읽는 쪽만의 복사본
}
```

큰 컬렉션 하나라면 대신 얼립니다([2.9.7b](209-collections.md#297b-frozenlistt--frozendictk-v-s--frozensett-s-읽기-전용-컬렉션)). `FrozenList` / `FrozenDict` / `FrozenSet`은 모든 스레드가 복사 없이 그 자리에서 읽습니다. `Frozen<T>`는 여러 부분으로 된 값, 그 가운데 몇몇 컬렉션을 읽는 쪽마다 자기 사본에서 바꿀 수 있는 값을 위한 것입니다.

`new`는 넘김(hand-off)과 마찬가지로 `value`가 닿는 컬렉션의 복사본을 둡니다([2.13.9](213-marker.md#2139-send--sync-스레드-경계-마커)). 그래서 바깥의 어떤 것도 그 안에 쥔 것에 닿지 않습니다. `get`은 읽는 쪽마다 따로 복사본을 줍니다. 그 복사본을 바꿔도 다른 읽는 쪽이 보는 값은 바뀌지 않습니다. `Sync`인 구성 요소(`Mutex`, 스스로 잠그는 캐시, 바뀌지 않는 `Sync` 타입의 값)는 복사하지 않고 공유합니다. 그래서 `get`의 비용은 값의 나머지 컬렉션을 복사하는 만큼입니다. 큰 읽기 전용 부분은 이 복사에서 빼 두세요. `Sync` 타입으로 두거나, 필요한 곳에서 읽는 별도의 `Frozen` 필드에 두면 됩니다.

```nabi
struct Settings {
    name: str;
    limits: List<i64>;               // get 마다 복사: 작게
    table: Frozen<List<Entry>>;      // 공유: 필요한 곳에서 table.get()
}

static SETTINGS: Frozen<Settings> = Frozen::new(load());
```

표준 라이브러리의 TLS `Certificate`가 그런 타입입니다. 파싱한 뒤로 바뀌지 않고 접근자가 복사본을 줍니다. 그래서 `Frozen<ClientConfig>`의 `get`은 신뢰 앵커를 공유합니다.

### 읽기 위주 상태: 스냅샷

여러 스레드가 읽고 가끔 바뀌는 상태(서버의 라우팅 테이블, 캐시, 다시 읽어 들이는 설정)는 잠금 뒤의 얼린 스냅샷으로 둡니다. 읽는 쪽은 현재 스냅샷을 꺼내(`Sync` 값은 잠금의 클로저나 `using` 블록 밖으로 나갈 수 있습니다) 잠금 없이 읽습니다. 쓰는 쪽은 사본에서 다음 스냅샷을 만들어 넣습니다. 옛 스냅샷을 꺼낸 읽는 쪽은 그것을 계속 읽고, 아무도 읽지 않게 되면 수집기가 해제합니다.

```nabi
static ROUTES: Mutex<FrozenDict<str, Route>> = Mutex::new(FrozenDict::new());

fn lookup(path: str) -> Route | none {
    let routes = ROUTES.with(|r| r);          // 현재 스냅샷; 잠금은 이 동안만 잡음
    routes.get(path)
}

fn add_route(path: str, r: Route) {
    using g = ROUTES.lock() {
        let next = g.get().to_dict();       // 바꿀 사본
        next[path] = r;
        g.set(next.freeze());
    }
}
```

`RwLock<FrozenDict<..>>`도 `read_with` / `write`로 같은 식으로 씁니다. 잠금이 지키는 것이 스냅샷 꺼내기뿐이라면 `Mutex`로 충분합니다.

## 2.16.4c. `Semaphore` / `Barrier`

`Semaphore`는 동시에 무언가를 하는 task나 스레드의 수를 제한하고, `Barrier`는 정해진 수의 호출자가 서로를 기다리게 합니다. 둘 다 `lock` / `lock_async`처럼 스레드를 막는 형태와 task만 중단하는 `_async` 형태가 있습니다.

```nabi
struct Semaphore { /* ... */ }
impl Semaphore {
    const fn new(permits: usize) -> Semaphore;          // i32::MAX 를 넘으면 panic
    fn acquire(self) -> SemaphorePermit;                // 스레드를 막음
    fn acquire_async(self) -> AcquireFuture;            // await s.acquire_async(): task 만 중단
    fn try_acquire(self) -> SemaphorePermit | none;     // non-blocking
    fn add_permits(self, n: usize);                     // 빈 허가 n 개 추가, 기다리는 쪽을 깨움
    fn available(self) -> usize;                        // 지금 빈 허가 수
}

struct SemaphorePermit { /* ... */ }    // Drop 이 허가를 돌려줌

struct Barrier { /* ... */ }
impl Barrier {
    const fn new(n: usize) -> Barrier;                  // 한 라운드에 n 개 호출자, 0 은 1 로 셈
    #[discardable]
    fn wait(self) -> bool;                              // n 개가 기다릴 때까지 막음, 라운드의 리더면 true
    fn wait_async(self) -> BarrierWait;                 // await b.wait_async(): task 만 중단
}
```

허가는 잠금 가드가 아니라 보통의 `Drop` 값입니다([2.13.4](213-marker.md#2134-drop-해제-시-정리)). 자기 `using` 블록이 끝나거나 소유자가 스코프를 벗어날 때 허가를 돌려주며, 다른 affine 값처럼 옮기고 돌려주고 저장할 수 있습니다. 기다리는 쪽은 순서대로 받지 않습니다. 돌아온 허가는 먼저 잡는 쪽이 가져갑니다.

```nabi
static CONNS: Semaphore = Semaphore::new(16);

async fn fetch(url: str) throws (IoError) -> str {
    using p = await CONNS.acquire_async() {     // fetch 는 한 번에 최대 16 개
        try await get(url)
    }
}
```

배리어는 라운드 단위로 동작합니다. `wait`는 `n`개 호출자가 기다리면 돌아오고, 다음 라운드가 시작됩니다. 라운드마다 마지막에 도착한 호출자 하나만 `true`(리더)를 받으므로, 라운드에 한 번 할 일을 맡깁니다. 한 배리어는 라운드마다 같은 `n`개 호출자가 씁니다.

```nabi
let b = Barrier::new(workers);
// 각 worker 에서
for step in 0..steps {
    compute(step);
    if b.wait() { publish(step); }    // 리더가 라운드마다 한 번 publish
    b.wait();                         // publish 전에는 아무도 step + 1 을 시작하지 않음
}
```

`acquire_async`와 `wait_async`의 future는 async 잠금의 규칙(2.16.4a)을 따릅니다. 취소된 poll은 허가를 잡지 않고 도착하지도 않습니다. 허가를 기다리다 취소된 task는 허가를 가져가지 않습니다. 배리어에 도착한 뒤 취소된 task는 그 라운드에 계속 셈에 들어가며, 라운드는 그 task가 아직 기다리는 것처럼 끝납니다.

## 2.16.4d. `OnceCell<T>` / `Lazy<T>`

`OnceCell<T>`는 최대 한 번 정한 뒤 읽기만 하는 값을 담습니다. `Lazy<T>`는 첫 읽기 때 자기 초기화 함수가 채우는 cell입니다. 둘 다 `Frozen<T>`(2.16.4b)를 따릅니다. 어느 스레드든 잠금 없이 읽고, cell은 값이 닿는 컬렉션의 복사본을 두며, 읽을 때마다 읽는 쪽만의 복사본을 줍니다(`Sync`인 부분은 공유된 채 남습니다). 큰 표는 `FrozenList` / `FrozenDict`로 두면 복사 없이 공유합니다.

```nabi
struct OnceCell<T> { /* ... */ }        // T: Send 이면 Sync
impl<T> OnceCell<T> {
    const fn new() -> OnceCell<T>;
    fn get(self) -> T | none;                   // 복사본, 비어 있으면 none. 막지 않음
    #[discardable]
    fn set(self, value: T) -> bool;             // 이미 정해져 있으면 false (이전 값이 남음)
    fn get_or_init(self, f: fn() -> T) -> T;    // 비어 있으면 f 실행, 동시 호출자는 끝날 때까지 대기
}

struct Lazy<T> { /* ... */ }            // T: Send 이면 Sync
impl<T> Lazy<T> {
    const fn new(init: fn() -> T + Sync) -> Lazy<T>;
    fn get(self) -> T;                          // get_or_init(init)
    fn is_initialized(self) -> bool;
}
```

`get_or_init`은 호출자 하나에서 `f`를 실행합니다. 다른 호출자는 어느 스레드에 있든 `Once::call_once`처럼 그것이 끝날 때까지 막혔다가 그 값을 읽습니다. 같은 cell에 다시 닿는 `f`는 끝나지 않습니다. `f`의 panic은 프로세스를 끝내므로, 반쯤 만든 값을 읽는 쪽은 없습니다.

리터럴이 아닌 초기값을 가진 `static`도 첫 접근 때 만들어집니다([refs-lang 5.3.9](../../refs-lang/005-modules/503-static.md#539-초기값과-const)). `Lazy`는 static을 처음 언급할 때가 아니라 첫 `get` 때 만들 값, 또는 static이 아닌 값(필드, 주고받는 값)에 씁니다. `is_initialized`는 값이 만들어졌는지 알려 줍니다.

```nabi
static ROUTES: Lazy<FrozenDict<str, Route>> = Lazy::new(load_routes);

fn route(path: str) -> Route | none {
    ROUTES.get().get(path)          // load_routes 는 첫 호출에서 한 번 실행
}
```

## 2.16.5. `Cell<T>`: 단일 스레드 내부 가변성

`Cell<T>`는 단일 task 안에서만 동작하는 내부 가변성(interior mutability)입니다.

```nabi
struct Cell<T> { /* ... */ }

impl<T> Cell<T> {
    const fn new(value: T) -> Cell<T>;
    fn get(self) -> T            where T: Copy;
    fn set(ref self, value: T);
    #[discardable]
    fn replace(ref self, value: T) -> T;
    #[discardable]
    fn take(ref self) -> T       where T: Default;
}
```

`Cell<T>`는 스레드 로컬 내부 가변성이므로 여러 스레드에서는 안전하지 않습니다. 단일 task 안에서만 공유할 수 있고, 잠금이 없어서 매우 빠릅니다.

```nabi
let c: Cell<i32> = Cell::new(0);
c.set(42);
let v = c.get();          //→ 42

// task 간 공유: 컴파일 에러 (Cell 은 Send / Sync 가 정의되지 않음)
task::spawn(async { c.set(100) });       // ERROR: Cell 은 cross-task 안전 X
```

### `Send` / `Sync` 마커

`Send` / `Sync`는 [2.13.9](213-marker.md#2139-send--sync-스레드-경계-마커)의 자동 마커 트레잇입니다. 이 장의 타입은 다음 정책을 따릅니다.

- `Atomic<T>`: Send + Sync. `Atomic<Ptr<T>>`도 마찬가지입니다(cell은 주소를 담습니다)
- `Mutex<T>`: `T: Send`이면 Send + Sync
- `RwLock<T>`: `T: Send`이면 Send, `T: Send + Sync`이면 Sync. 여러 읽는 쪽이 값을 동시에 공유하므로 컬렉션(`!Sync`)의 `RwLock`은 스레드 사이에서 공유할 수 없습니다. `Mutex<T>`를 씁니다.
- `MutexGuard<T>`, `RwLockReadGuard<T>`, `RwLockWriteGuard<T>`: Send, `!Sync`. 가드는 자기 `using` 블록 안에서만 쓰며, `get`이 돌려주는 뷰는 `Send`도 `Sync`도 아닙니다(E0106가 추적합니다, 2.16.3).
- `Frozen<T>`: `T: Send`이면 Sync (2.16.4b)
- `OnceCell<T>`, `Lazy<T>`: `T: Send`이면 Sync (2.16.4d)
- `Semaphore`, `Barrier`: Send + Sync. `SemaphorePermit`: Send (2.16.4c)
- `FrozenList<T>`, `FrozenSet<T, S>`: 원소(와 해셔)가 `Send + Sync`이면 Sync. `FrozenDict<K, V, S>`는 `K`, `V`, `S`가 그러면 Sync ([2.9.7b](209-collections.md#297b-frozenlistt--frozendictk-v-s--frozensett-s-읽기-전용-컬렉션))
- `Cell<T>`: 둘 다 아님(단일 task 전용). 위 `task::spawn`이 에러인 이유는 `async` 블록이 `Cell`을 캡처해서 `Send`가 아니기 때문입니다.

## 2.16.6. 모듈 매핑

모든 항목은 `core::sync`에 정의되고, 그 경로 하나만 있습니다([0.1.6](../000-meta/001-tier-model.md#016-항목마다-경로-하나)). 타입별 하위 모듈은 없습니다.

| 타입                                              | 모듈         | 내부 구조                                                      |
| ------------------------------------------------- | ------------ | -------------------------------------------------------------- |
| `Atomic<T>`                                       | `core::sync` | atomic 명령어 (`nabi.atomic.*`)                                |
| `Mutex<T>`                                        | `core::sync` | futex / wait queue (타깃별)                                    |
| `RwLock<T>`                                       | `core::sync` | futex + reader counter                                         |
| `Cell<T>`                                         | `core::sync` | 단순 래퍼, 잠금 없음                                           |
| `MutexGuard`                                      | `core::sync` | RAII via Drop                                                  |
| `RwLockReadGuard`, `RwLockWriteGuard`             | `core::sync` | RAII via Drop                                                  |
| `LockFuture`, `ReadFuture`, `WriteFuture`         | `core::sync` | `lock_async` / `read_async` / `write_async`의 future           |
| `Once`                                            | `core::sync` | 상태 워드 + 대기 큐                                            |
| `Condvar`, `CondvarWait`                          | `core::sync` | 대기 큐, `CondvarWait`는 `wait_async`의 future                 |
| `Frozen<T>`                                       | `core::sync` | 다른 것이 닿지 않는 복사본                                     |
| `Semaphore`, `SemaphorePermit`, `AcquireFuture`   | `core::sync` | 허가 수 + 대기 큐, `AcquireFuture`는 `acquire_async`의 future  |
| `Barrier`, `BarrierWait`                          | `core::sync` | 라운드 카운터 + 대기 큐, `BarrierWait`는 `wait_async`의 future |
| `OnceCell<T>`, `Lazy<T>`                          | `core::sync` | 상태 워드 + 대기 큐 + 다른 것이 닿지 않는 복사본               |
| `LoadOrdering`, `StoreOrdering`, `UpdateOrdering` | `core::sync` | 메모리 순서 (2.16.2)                                           |
| `AtomicPrimitive`                                 | `core::sync` | sealed 마커 트레잇                                             |

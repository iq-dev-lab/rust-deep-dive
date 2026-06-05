# 스마트 포인터 조합 — Rc<RefCell<T>>·Arc<Mutex<T>>가 각각 보장하는 것과 비용

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Rc<RefCell<T>>`와 `Arc<Mutex<T>>`는 *왜 두 층*인가? 각 층이 무엇을 담당하는가?
- `Arc<RefCell<T>>`는 *왜 컴파일이 안 되는가*? (E0277) — 컴파일러는 무엇을 보는가?
- `Rc<Mutex<T>>`는 컴파일은 되지만 *왜 권장되지 않는가*? — 의미 없는 비용 지불
- 각 조합의 메모리 레이아웃과 연산 비용을 정확히 분해할 수 있는가?
- 락을 피할 대안 — Atomic, ArcSwap, message passing — 은 언제 더 좋은가?

---

## 🔍 왜 이게 존재하는가

### 문제: 단일 도구로는 모든 시나리오를 못 다룬다

```
필요한 능력 4가지:
  [1] 공유 소유권  — 여러 변수가 같은 객체를 가리킨다
  [2] 내부 가변성  — &T로도 변경 가능
  [3] 스레드 경계  — Send/Sync로 다중 스레드 안전
  [4] 동기화       — race 방지 (락/원자명령/카운터)

각 도구가 *일부*만 제공:
  Box<T>         : 단독 소유, 가변 불가 (&mut 필요)
  Rc<T>          : 공유 소유, 가변 불가, 단일 스레드
  Arc<T>         : 공유 소유, 가변 불가, 멀티 스레드
  Cell<T>        : 단독, 통째 교체, 단일 스레드
  RefCell<T>     : 단독, 참조 발급, 단일 스레드
  Mutex<T>       : 단독, 가변 + 동기화, 멀티 스레드
  Atomic<T>      : 단독, 가변 + lock-free, 멀티 스레드 (T는 워드 크기)

→ 조합으로 능력을 합성한다
  Rc<RefCell<T>>  : 공유 소유 + 단일 스레드 가변
  Arc<Mutex<T>>   : 공유 소유 + 멀티 스레드 가변 + 동기화
  Arc<RwLock<T>>  : 공유 소유 + 멀티 스레드 read 위주
  Arc<AtomicT>    : 공유 소유 + 단일 워드 lock-free
```

### 조합의 원칙: 외층은 *공유*, 내층은 *동기화*

```
바깥(outer)   ← 누가 *소유*하는가
  Box: 1명
  Rc:  N명 (단일 스레드)
  Arc: N명 (멀티 스레드)

안쪽(inner)  ← 어떻게 *가변*하는가
  &mut T:       컴파일 타임 검사 (직접)
  Cell:         통째 교체 (단일 스레드, 검사 없음)
  RefCell:      참조 발급 + 런타임 카운터 (단일 스레드)
  Mutex:        OS 락 (멀티 스레드)
  RwLock:       read/write 분리 (멀티 스레드)
  AtomicT:      원자 명령 (멀티 스레드, lock-free)

호환성 (Send/Sync로 강제):
  Rc<T>:  !Send + !Sync → 내층도 단일 스레드만 가능
          Rc<RefCell<T>>  OK   (RefCell도 단일 스레드)
          Rc<Mutex<T>>    컴파일은 되지만 의미 없음
  Arc<T>: Send + Sync (T가 Send + Sync면) → 내층이 Sync여야 함
          Arc<RefCell<T>> ❌ (RefCell: !Sync)
          Arc<Mutex<T>>   ✅ (Mutex: Sync)
```

---

## 😱 잘못된 이해

### Before: Arc<Mutex<T>>로 다 해결된다

```rust
// ❌ 잘못된 이해
// "공유 가변? Arc<Mutex<T>>면 끝"

// ✅ 실제:
// - 단일 스레드면 Rc<RefCell<T>> (Arc의 원자 카운터, Mutex의 OS 락 둘 다 낭비)
// - read 비율이 높으면 Arc<RwLock<T>>
// - 단일 워드 카운터면 Arc<AtomicUsize> (락 자체가 낭비)
// - 데이터 보내기만 하면 mpsc 채널 (공유 자체 회피)
//
// "공유+가변=Arc<Mutex>" 자동반응은 마이크로 벤치에서 곧잘 100배 차이를 만든다
```

### Before: 조합은 비용이 합산된다

```rust
// ❌ 잘못된 이해
// "Arc<Mutex<T>>는 Arc 비용 + Mutex 비용 = 합산"

// ✅ 실제:
// 비용은 *연산별로 다르게* 합산:
//   clone:   Arc::clone (~10ns)만 — Mutex는 건드리지 않음
//   lock:    Mutex::lock (~10~수μs)만 — Arc는 건드리지 않음
//   drop:    Arc 카운트--, 마지막이면 Mutex drop + T drop
//   메모리:  Arc 카운터 16B + Mutex(16~64B) + T
//
// "조합 비용 = max(개별 비용)"이 더 정확 — 동시 발생하는 경우는 없음
// 메모리는 합산 (정렬 고려)
```

### Before: Rc<Mutex<T>>는 그냥 안전한 RefCell

```rust
// ❌ 잘못된 이해
// "단일 스레드인데 Mutex 쓰면 락이 안전망 역할"

// ✅ 실제:
// Rc<Mutex<T>>는 컴파일은 된다 (Mutex<T>: !Sync면 Rc 가능, Mutex는 Sync니까 가능)
// 그러나 의미가 없다:
//   - Mutex의 OS 락은 *다른 스레드 대기*가 목적
//   - 단일 스레드라면 같은 스레드가 lock 두 번 → 데드락 (재진입 아님)
//   - RefCell이라면 panic이라 빠른 실패가 가능
// → "단일 스레드면 RefCell, 멀티 스레드면 Mutex" 원칙
```

---

## ✨ 올바른 이해와 패턴

### After: 의사결정 트리

```
시나리오:
  소유자 1명?
    Yes → Box<T> 또는 직접 T
    No → 멀티 스레드?
           Yes → Arc<...>
                  가변?
                    No → Arc<T>
                    Yes → 단일 워드 (counter, flag)?
                            Yes → Arc<AtomicXxx>
                            No → read:write 비율 >> 1?
                                   Yes → Arc<RwLock<T>>
                                   No → Arc<Mutex<T>>
           No → Rc<...>
                  가변?
                    No → Rc<T>
                    Yes → 참조 발급 필요?
                            No → Rc<Cell<T>> (T: Copy)
                            Yes → Rc<RefCell<T>>
```

### After: Rc<RefCell<T>> — 단일 스레드 그래프

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    value: i32,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });

    // 나중에 leaf에도 다른 노드 연결 가능 (&self로!)
    leaf.children.borrow_mut().push(Rc::new(Node {
        value: 10,
        children: RefCell::new(vec![]),
    }));
}

// 비용:
//   Rc::clone:   ~2ns (비원자 ++)
//   borrow_mut:  ~2ns (카운터 검사)
//   메모리/노드: 16B(Rc 헤더) + RefCell(16+) + value
```

### After: Arc<Mutex<T>> — 멀티 스레드 카운터/버퍼

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let buffer = Arc::new(Mutex::new(Vec::<u8>::new()));

let handles: Vec<_> = (0..4).map(|i| {
    let b = Arc::clone(&buffer);
    thread::spawn(move || {
        for _ in 0..1000 {
            let mut g = b.lock().unwrap();
            g.push(i);
        }
    })
}).collect();

for h in handles { h.join().unwrap(); }
println!("len = {}", buffer.lock().unwrap().len());   // 4000

// 비용:
//   Arc::clone:    ~10ns (lock xadd)
//   Mutex::lock:   ~15ns fast path / ~수μs 경합
//   메모리:        Arc 헤더(16B) + Mutex(16~64B) + Vec
```

### After: Arc<RwLock<T>> vs Arc<Mutex<T>>

```rust
use std::sync::{Arc, RwLock};

// 핫 캐시 — 읽기 99%, 쓰기 1%
let cache = Arc::new(RwLock::new(HashMap::<i32, String>::new()));

// 읽기 (병렬)
let c = Arc::clone(&cache);
thread::spawn(move || {
    let r = c.read().unwrap();
    if let Some(v) = r.get(&42) { /* use v */ }
});

// 쓰기 (단독)
let c = Arc::clone(&cache);
thread::spawn(move || {
    let mut w = c.write().unwrap();
    w.insert(42, "hello".to_string());
});

// 주의: writer starvation 가능 — read가 계속 오면 write 무한 대기
// 공정성이 필요하면 parking_lot::RwLock 또는 ArcSwap 검토
```

### After: 락을 피하는 대안

```rust
// [대안 1] Atomic — 단일 워드 lock-free
use std::sync::atomic::{AtomicUsize, Ordering};
let counter = Arc::new(AtomicUsize::new(0));
counter.fetch_add(1, Ordering::Relaxed);   // 락보다 5~10배 빠름

// [대안 2] ArcSwap — read 시 lock-free
use arc_swap::ArcSwap;
let config = ArcSwap::from_pointee(Config::default());
let snapshot = config.load();                          // lock-free read
config.store(Arc::new(Config::new()));                 // atomic swap

// [대안 3] 메시지 패싱 — 공유 자체 회피
use std::sync::mpsc;
let (tx, rx) = mpsc::channel();
// 데이터를 send → 소유권 이전 → 받는 쪽만 접근
// race 자체가 표현 불가
```

---

## 🔬 내부 동작 원리 — 조합의 메모리와 호출 흐름

### 1. Rc<RefCell<T>> 메모리 레이아웃

```
스택:
  Rc { ptr: NonNull<RcBox<RefCell<T>>> }   8B

힙 (RcBox):
  ┌──────────────────────────┐
  │ strong:    Cell<usize>   │ 8B  (비원자 카운터)
  │ weak:      Cell<usize>   │ 8B
  │ value:     RefCell<T>    │
  │   ├─ borrow: Cell<isize> │ 8B  (빌림 플래그)
  │   └─ value:  UnsafeCell<T>│ size_of(T)
  └──────────────────────────┘

총 메모리: 24B (Rc 헤더) + 8B (RefCell flag) + size_of::<T>() + 정렬 padding
스택: 8B
```

### 2. Arc<Mutex<T>> 메모리 레이아웃

```
스택:
  Arc { ptr: NonNull<ArcInner<Mutex<T>>> }   8B

힙 (ArcInner):
  ┌──────────────────────────────────┐
  │ strong:  AtomicUsize             │ 8B  (원자 카운터)
  │ weak:    AtomicUsize             │ 8B
  │ data:    Mutex<T>                │
  │   ├─ inner: sys::Mutex           │ 4~40B (OS 의존)
  │   ├─ poison: poison::Flag        │ 1B + 정렬
  │   └─ data:  UnsafeCell<T>        │ size_of(T)
  └──────────────────────────────────┘

총 메모리: 24B (Arc 헤더) + 16~50B (Mutex) + size_of::<T>() + 정렬
스택: 8B

(Linux futex 기준 Mutex는 ~16B, pthread 기준 ~40B)
```

### 3. lock + clone 동시 호출 시 어셈블리

```rust
fn update(shared: &Arc<Mutex<i32>>) {
    let mut g = shared.lock().unwrap();
    *g += 1;
}

// godbolt rustc -O 결과 (단순화):
//   update:
//     mov  rdi, qword ptr [shared]
//     ; --- Mutex::lock fast path ---
//     mov  eax, 0
//     mov  edx, 1
//     lock cmpxchg dword ptr [rdi + 16], edx  ; futex CAS 0→1
//     jne  .slow_path                          ; 실패면 slow
//     ; --- 데이터 변경 ---
//     add  dword ptr [rdi + 20], 1
//     ; --- unlock (drop) ---
//     mov  dword ptr [rdi + 16], 0
//     ret
//   .slow_path:
//     call __rust_lock_contended_path

// 핵심:
//   경합 없음 fast path: 4~5 명령어
//   Arc 자체는 건드리지 않음 (lock 호출에 Arc 카운터 무관)
//   data 위치: Arc 헤더(16B) + Mutex futex(4B) = offset 20
```

### 4. Send/Sync 추론 트레이스

```rust
// Arc<RefCell<i32>>를 thread::spawn으로 보내려는 경우
// 컴파일러의 추론:
//   thread::spawn<F: FnOnce() + Send + 'static>(f: F)
//   F가 캡처한 변수 타입: Arc<RefCell<i32>>
//   Arc<T>: Send 요건 — T: Send + Sync
//   RefCell<i32>: !Sync (UnsafeCell 자동 파생)
//   → Arc<RefCell<i32>>: !Send
//   → F: !Send
//   → 컴파일 거부

// error[E0277]: `RefCell<i32>` cannot be shared between threads safely
//   = help: within `[closure]`, the trait `Sync` is not implemented for `RefCell<i32>`
//   = note: required because of the requirements on the impl of `Send` for `Arc<RefCell<i32>>`
//   = note: required because it appears within the type `[closure...]`

// 수정: Arc<Mutex<i32>> — Mutex<T>: Sync if T: Send → 통과
```

### 5. clone과 lock의 비용 분해

```
Arc::clone:
  메모리 access: 1회 (strong count)
  명령어:        lock xadd (1)
  비용:          ~5~10 ns 단일 스레드, ~50~200ns 경합
  Mutex/T는 건드리지 않음

Mutex::lock (fast path):
  메모리 access: 1회 (futex)
  명령어:        lock cmpxchg (1)
  비용:          ~5~20 ns 단일 스레드
  Arc는 건드리지 않음

Mutex::lock (경합):
  futex_wait 시스템콜 → 컨텍스트 스위치
  비용:          ~1~10 μs

→ 조합 비용은 합산이 아니라 *연산 시점별 발생*
→ "Arc + Mutex = Atomic의 10배"가 아니라
   "lock 자체"가 Atomic의 10배 (clone과는 별개)
```

### 6. Atomic으로 락 자체 회피

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

let c = Arc::new(AtomicUsize::new(0));
c.fetch_add(1, Ordering::Relaxed);

// 어셈블리:
//   lock xadd qword ptr [rax], 1
//
// vs Arc<Mutex<usize>>:
//   lock cmpxchg [rax+offset], rdx   ; lock 획득
//   add [rax+data_offset], 1          ; 변경
//   mov [rax+offset], 0               ; unlock
//
// → Atomic은 *명령 1개*, Mutex는 락 사이클 + 변경 + unlock = 3+ 명령
→ 카운터/플래그 같은 단일 워드는 *항상 Atomic이 우선*
```

---

## 💻 실험으로 확인하기

### 실험 1: Arc<RefCell<T>> 컴파일 거부 (E0277)

```rust
use std::cell::RefCell;
use std::sync::Arc;
use std::thread;

fn main() {
    let r = Arc::new(RefCell::new(0));
    let r2 = Arc::clone(&r);
    thread::spawn(move || {
        *r2.borrow_mut() += 1;
    });
}
// error[E0277]: `RefCell<i32>` cannot be shared between threads safely
```

### 실험 2: Rc<Mutex<T>>는 컴파일은 되지만 못 spawn

```rust
use std::rc::Rc;
use std::sync::Mutex;
use std::thread;

fn main() {
    let r = Rc::new(Mutex::new(0));   // 컴파일 OK
    let r2 = Rc::clone(&r);
    thread::spawn(move || {            // 여기서 거부
        *r2.lock().unwrap() += 1;
    });
}
// error[E0277]: `Rc<Mutex<i32>>` cannot be sent between threads safely
//   = note: required because `Rc<Mutex<i32>>` does not implement `Send`
//
// 즉 단일 스레드에서는 만들 수 있지만 의미가 없다 (Mutex의 락은 다른 스레드 대기 용도)
```

### 실험 3: 비용 측정 — 단일 스레드 카운터

```rust
use std::time::Instant;
use std::rc::Rc;
use std::cell::Cell;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Mutex;

fn main() {
    let n = 100_000_000;

    // [1] Rc<Cell<usize>>
    let c = Rc::new(Cell::new(0usize));
    let t = Instant::now();
    for _ in 0..n { c.set(c.get() + 1); }
    println!("Rc<Cell>:           {:?}", t.elapsed());

    // [2] Rc<RefCell<usize>>
    let c = Rc::new(std::cell::RefCell::new(0usize));
    let t = Instant::now();
    for _ in 0..n { *c.borrow_mut() += 1; }
    println!("Rc<RefCell>:        {:?}", t.elapsed());

    // [3] Arc<AtomicUsize>
    let c = Arc::new(AtomicUsize::new(0));
    let t = Instant::now();
    for _ in 0..n { c.fetch_add(1, Ordering::Relaxed); }
    println!("Arc<AtomicUsize>:   {:?}", t.elapsed());

    // [4] Arc<Mutex<usize>>
    let c = Arc::new(Mutex::new(0usize));
    let t = Instant::now();
    for _ in 0..n { *c.lock().unwrap() += 1; }
    println!("Arc<Mutex>:         {:?}", t.elapsed());
}

// 단일 스레드 결과 (예시):
//   Rc<Cell>:         ~150 ms
//   Rc<RefCell>:      ~220 ms
//   Arc<AtomicUsize>: ~800 ms
//   Arc<Mutex>:       ~1500 ms
//
// 단일 스레드인데 Arc<Mutex>를 쓰면 — Rc<Cell>보다 10배 느림
```

### 실험 4: 4스레드 카운터 경합

```rust
use std::sync::{Arc, Mutex};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;
use std::time::Instant;

fn bench_mutex(n: usize) -> std::time::Duration {
    let c = Arc::new(Mutex::new(0usize));
    let t = Instant::now();
    let handles: Vec<_> = (0..4).map(|_| {
        let c = Arc::clone(&c);
        thread::spawn(move || {
            for _ in 0..n { *c.lock().unwrap() += 1; }
        })
    }).collect();
    for h in handles { h.join().unwrap(); }
    t.elapsed()
}

fn bench_atomic(n: usize) -> std::time::Duration {
    let c = Arc::new(AtomicUsize::new(0));
    let t = Instant::now();
    let handles: Vec<_> = (0..4).map(|_| {
        let c = Arc::clone(&c);
        thread::spawn(move || {
            for _ in 0..n { c.fetch_add(1, Ordering::Relaxed); }
        })
    }).collect();
    for h in handles { h.join().unwrap(); }
    t.elapsed()
}

fn main() {
    let n = 1_000_000;
    println!("Arc<Mutex>:     {:?}", bench_mutex(n));      // ~600ms
    println!("Arc<Atomic>:    {:?}", bench_atomic(n));     // ~80ms
    // 경합 시 Mutex는 시스템콜 → Atomic의 7~8배 차이
}
```

### 실험 5: Arc<Mutex<T>> drop 흐름

```rust
use std::sync::{Arc, Mutex};
struct Watch;
impl Drop for Watch { fn drop(&mut self) { println!("drop"); } }

fn main() {
    let a = Arc::new(Mutex::new(Watch));
    let b = Arc::clone(&a);
    drop(a);   // strong 카운트 2 → 1, drop 출력 없음
    println!("after a drop");
    drop(b);   // strong 1 → 0, Mutex::drop + Watch::drop
    println!("after b drop");
}
// 출력:
//   after a drop
//   drop
//   after b drop
```

---

## 📊 측정

```
size_of (64비트, T = i32, Linux futex):

  i32                              4
  Rc<RefCell<i32>>     스택 8 / 힙 28+ (Rc:16 + RefCell:12)
  Arc<Mutex<i32>>      스택 8 / 힙 36+ (Arc:16 + Mutex:16 + i32:4)
  Arc<RwLock<i32>>     스택 8 / 힙 ~70 (Arc:16 + RwLock:~56)
  Arc<AtomicI32>       스택 8 / 힙 20  (Arc:16 + AtomicI32:4)

연산 비용 (단일 스레드, 1억회):
  Rc::clone               ~150 ms
  Arc::clone              ~800 ms
  Rc::clone + RefCell::borrow_mut   ~400 ms
  Arc::clone + Mutex::lock          ~2300 ms
  Arc::clone + Atomic::fetch_add    ~900 ms

연산 비용 (4스레드 경합, 백만 회/스레드):
  Arc<Mutex<i32>>:   ~600 ms (락 컨텍스트 스위치)
  Arc<AtomicI32>:    ~80 ms (cache line bouncing만)
  Arc<RwLock<i32>>:  ~700 ms (writer 경합 시)
  → Atomic은 lock-free → 7~8배 빠름

조합별 권장 시나리오:
  Rc<RefCell<T>>     단일 스레드 그래프, observer 패턴
  Arc<Mutex<T>>      멀티 스레드 공유 자료구조 (단순)
  Arc<RwLock<T>>     read-heavy 캐시 (read:write > 10:1)
  Arc<AtomicXxx>     단일 워드 카운터/플래그
  ArcSwap<T>         자주 읽고 가끔 통째 교체하는 설정 객체

메모리 효율 비교:
  Box<i32>           힙 4B
  Rc<i32>            힙 20B (헤더 16 + i32 4) — 5배
  Arc<i32>           힙 20B
  Rc<RefCell<i32>>   힙 28B — 7배
  Arc<Mutex<i32>>    힙 36B (Linux) — 9배
  → "감쌀수록 메모리는 누진"
  → 작은 값을 N개 만드는 코드에선 신중히
```

---

## 🤔 트레이드오프

```
조합 비용은 *연산별*로 다르다:
  clone:  바깥(Rc/Arc)만
  borrow/lock: 안쪽(RefCell/Mutex)만
  drop:   바깥 카운트 -- + 마지막이면 안쪽 drop + T drop

설계 원칙:
  1) 단독 소유로 충분? → Box (가장 가벼움)
  2) 공유 필요? → Rc (단일 스레드) / Arc (멀티)
  3) 가변 필요? → 안쪽 결정
     단일 워드 카운터 → Atomic
     단일 스레드 큰 데이터 → RefCell
     멀티 스레드 큰 데이터 → Mutex
     read 위주 → RwLock 또는 ArcSwap
  4) 락 자체를 피할 수 있나? → 메시지 패싱 검토

복잡한 그래프 패턴:
  부모-자식 단방향 트리: Rc<Node>로 충분
  부모-자식 양방향:      Rc<Node> + child의 Weak<Parent>
  DAG:                  Rc<RefCell<Node>> 또는 Arena
  순환 그래프:          Arena (Vec<Node>) + 인덱스로 참조

라이브러리 비교:
  std::sync::Mutex      안전, 포이즌 처리, 비교적 느림
  parking_lot::Mutex    빠름 (5~10배), 포이즌 없음, no_std 지원
  std::sync::RwLock     안전, write starvation 가능
  parking_lot::RwLock   빠름, 공정성 옵션
  ArcSwap               lock-free read, 통째 교체에 최적
  crossbeam::ArcCell    원자적 Arc 교체

C++/Java 대응:
  Rust: Rc<RefCell<T>>    ↔ C++: shared_ptr<T> + mutable + 단일 스레드 가정
                          ↔ Java: 단일 스레드 한정 객체 + final 안 붙은 필드
  Rust: Arc<Mutex<T>>     ↔ C++: shared_ptr<T> + std::mutex (별개)
                          ↔ Java: synchronized 메서드 또는 ReentrantLock
  Rust: Arc<AtomicXxx>    ↔ C++: shared_ptr<atomic<T>>
                          ↔ Java: AtomicInteger 등

  핵심 차이:
    Rust는 *조합으로 능력을 표현* — 각 layer가 명시적
    Java/C++은 한 객체에 여러 의미가 섞임 — 컨벤션에 의존

조합의 의미적 이득:
  코드 읽는 사람이 *비용을 즉시 안다*
    Rc<RefCell<...>>: "단일 스레드 공유 가변" (싸지만 panic 가능)
    Arc<Mutex<...>>:  "멀티 스레드 공유 가변" (느리지만 안전)
    Arc<RwLock<...>>: "멀티 스레드 read 위주"
    Arc<AtomicXxx>:   "lock-free 단일 워드"
  → 시그니처가 곧 *의도와 비용의 문서화*
```

---

## 📌 핵심 정리

```
조합의 원칙:
  바깥(소유) ← Box / Rc / Arc
  안쪽(가변) ← Cell / RefCell / Mutex / RwLock / Atomic

호환성 (Send/Sync로 강제):
  Rc<T>은 !Send → 단일 스레드 전용
    Rc<RefCell<T>> ✅  (둘 다 단일 스레드)
    Rc<Mutex<T>>   컴파일 OK, 의미 없음
  Arc<T>은 Send if T: Send + Sync
    Arc<RefCell<T>> ❌  (RefCell !Sync, E0277)
    Arc<Mutex<T>>   ✅  (Mutex Sync)
    Arc<AtomicXxx>  ✅  (Atomic Sync)

가장 흔한 4가지 조합:
  Rc<RefCell<T>>    단일 스레드 그래프
  Arc<Mutex<T>>     멀티 스레드 정통
  Arc<RwLock<T>>    read 위주 (>> 10:1)
  Arc<AtomicXxx>    단일 워드 lock-free

비용 분해:
  clone:  바깥만 (Rc ~2ns / Arc ~10ns)
  변경:   안쪽만 (RefCell ~2ns / Mutex ~15ns / Atomic ~5ns)
  drop:   바깥 -- + 마지막이면 안쪽 drop
  메모리: 합산 (Arc 16 + Mutex 16~64 + T)

대안 (락 피하기):
  Atomic       단일 워드
  ArcSwap      통째 교체 + lock-free read
  메시지 패싱  공유 회피

다음 챕터:
  Chapter 5 → 동시성 — 런타임 없는 안전성
    스레드와 데이터 공유 / Send와 Sync / 두려움 없는 동시성의 실체
```

---

## 🤔 생각해볼 문제

**Q1.** `Arc<RefCell<T>>`는 `RefCell: !Sync` 때문에 컴파일 거부된다. 그렇다면 `Arc<Mutex<RefCell<T>>>`는 컴파일될까? 의미는 있는가, 아니면 의미 없는 조합인가?

**Q2.** 다음 두 코드의 의미와 비용을 비교하라.
```rust
// (A)
let counter = Arc::new(Mutex::new(0u64));
for _ in 0..1_000_000 { *counter.lock().unwrap() += 1; }

// (B)
let counter = Arc::new(AtomicU64::new(0));
for _ in 0..1_000_000 { counter.fetch_add(1, Ordering::Relaxed); }
```
어느 쪽이 얼마나 빠른가? "락은 항상 더 느리다"가 사실인가?

**Q3.** 다음 구조를 어떻게 설계하겠는가?
> "여러 스레드가 동시에 read하고, 가끔(1초에 한 번) 통째로 새 데이터로 교체되는 *설정 객체*. read 지연이 핵심."
>
> `Arc<RwLock<Config>>`, `Arc<Mutex<Config>>`, `ArcSwap<Config>`, `Arc<AtomicPtr<Config>>` 중 무엇이 좋은가? 각의 read 비용은?

> 💡 **해설**
>
> **Q1.** 컴파일된다. `Mutex<T>: Sync` if `T: Send`, 그리고 `RefCell<T>: Send` (Send는 OK — 단일 스레드 안에서 옮길 수 있음, 공유는 불가). 따라서 `Mutex<RefCell<T>>: Sync` → `Arc<Mutex<RefCell<T>>>: Send + Sync` → 컴파일 OK. *의미는 무엇인가?* — `Mutex`가 한 번에 한 스레드만 안에 들어오게 보장하므로, 그 스레드가 들어와 있는 동안엔 사실상 단일 스레드 환경 → `RefCell`의 비원자 카운터가 안전하게 작동. 즉 "락 안에서 단일 스레드 가변성을 쓰는" 패턴. 그러나 이 조합은 *대부분의 경우 불필요*하다: `Mutex<T>`가 이미 가변 접근을 제공하므로 안쪽 `RefCell`이 또 필요한가? 정당한 시나리오는 — 락 안에서 *복수의 가변 빌림*이 필요한데(예: 두 필드를 동시에 빌림) `&mut self`로는 borrow checker가 만족 못 할 때. 또는 *기존에 `RefCell`을 쓰는 자료구조를 그대로 멀티 스레드로 끌어올릴 때* (drop-in wrapping). 그러나 보통은 `Mutex<T>` 안의 T를 재설계해 `RefCell` 없이 풀 수 있다. 비용은 합산 (Mutex lock + RefCell borrow_mut) — 두 검사를 모두 거친다.
>
> **Q2.** 단일 스레드면: (A) `Arc<Mutex>` ~1500ms, (B) `Arc<Atomic>` ~800ms — Atomic이 2배 빠름. 멀티 스레드 4스레드면: (A) ~600ms (백만회), (B) ~80ms — Atomic이 7~8배 빠름 (경합 시 락은 시스템콜 비용 발생). "락이 항상 더 느리다"는 *대부분 사실이지만 절대적은 아니다*: (a) 단일 워드가 아니라 *여러 필드를 동시에 변경*해야 하는 시나리오면 락이 유일한 답 (atomic으로 여러 필드 동시 갱신은 별도 알고리즘 필요). (b) 락은 *대기*를 지원 — CV/Condvar로 통지/대기가 자연스러움; atomic은 spin-wait 또는 직접 futex 호출 필요. (c) 락 안에서 긴 작업이 있다면 atomic은 적합하지 않음 (lock-free 알고리즘은 보통 짧은 임계영역). 즉 *단일 워드 카운터/플래그면 atomic이 명백히 우위*, *여러 필드 일관성이 필요하거나 통지 패턴이 필요하면 Mutex/CV*. 두 도구가 다른 추상화 레벨을 다룸.
>
> **Q3.** **ArcSwap이 가장 좋다.** 분석: (a) `Arc<RwLock<Config>>` — read 시 RwLock::read 호출 (~20ns), read 카운터 증가 → 다른 read와 cache line 경합. write가 끼면 read도 일시 대기. (b) `Arc<Mutex<Config>>` — read도 lock 필요 → ~15ns + 직렬화 → write가 거의 없어도 모든 read가 줄 서서 들어감. 최악. (c) `ArcSwap<Config>` — read는 lock-free, ~3~5ns (RCU 비슷한 패턴: `Guard`를 통한 hazard pointer 또는 epoch GC). write는 `Arc`를 통째로 새것으로 atomic swap → 기존 read는 자기가 들고 있는 옛 `Arc`로 계속 작업. read와 write가 완전히 독립적. (d) `Arc<AtomicPtr<Config>>` — 가능하지만 메모리 해제(소유권 이전)를 직접 관리해야 함 → 사실상 ArcSwap의 수동 버전 → 직접 안 만드는 게 답. 비용 비교 (1000만 read): RwLock ~600ms, Mutex ~1500ms, ArcSwap ~50~80ms. read 빈도가 높을수록 ArcSwap의 우위가 명확. 캐비엇: ArcSwap은 외부 크레이트, std에는 없음. nightly에서 비슷한 패턴을 위해 `arc_swap` 또는 `crossbeam::epoch` 사용. 핵심 통찰: "공유 가변"이라고 자동으로 `Mutex`를 떠올리지 말고 — *접근 패턴*(read 빈도, write 빈도, 데이터 크기, 일관성 요구)에 따라 도구를 선택하라.

---

<div align="center">

**[⬅️ 이전: 내부 가변성의 안전성](./05-unsafecell-foundation.md)** | **[다음 챕터: 스레드와 데이터 공유 ➡️](../concurrency-without-runtime/01-thread-and-sharing.md)**

</div>

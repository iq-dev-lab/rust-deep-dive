# Rc와 Arc — 참조 카운팅으로 공유 소유권, 그리고 그 비용의 정확한 측정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Rc<T>`와 `Arc<T>`는 같은 일을 하는데 *왜 두 개*가 존재하는가?
- `Arc`의 카운터가 "원자적"이라는 것은 어셈블리 레벨에서 무엇을 뜻하는가?
- `Rc`는 왜 `Send`가 아닌가? 컴파일러는 무엇을 보고 거부하는가? (E0277)
- 순환 참조가 누수를 만드는 메커니즘은? `Weak`은 어떻게 이를 푸는가?
- C++의 `shared_ptr`은 *항상* 원자적인데 Rust가 `Rc`/`Arc`를 분리한 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: Box는 단독 소유만 가능 — 그래프·DAG·캐시는 어떻게?

```rust
// 우리가 쓰고 싶은 코드
struct Node { value: i32 }

let shared = Box::new(Node { value: 42 });
let a = shared;       // 소유권 이동
let b = shared;       // ❌ E0382: use of moved value `shared`
```

```
실제 자료구조의 요구:
  [1] 한 노드를 *여러* 컨테이너가 동시에 가리킨다 (DAG)
  [2] 마지막 참조가 사라지면 해제되어야 한다 (자동)
  [3] 다중 참조 중 누구도 "다음에 누가 떨어질지" 모른다 → 카운터가 필요

해결 패턴: 참조 카운팅
  Rc<T>  = Reference Counted   (단일 스레드 전용, 비원자 카운터)
  Arc<T> = Atomically Reference Counted (스레드 안전, 원자 카운터)

핵심: 카운터를 *값과 함께 힙에* 둔다
  스택의 Rc/Arc는 그저 8바이트 포인터
  힙의 RcBox/ArcInner = { strong: usize, weak: usize, value: T }
```

### 왜 두 개로 나뉘었는가 — Rust 핵심 설계

```
C++의 답: shared_ptr<T> 하나
  → 원자적 카운터 (스레드 안전)
  → 단일 스레드에서도 atomic fetch_add 비용 지불

Rust의 답: Rc<T> + Arc<T> 두 개
  → Rc: 비원자 ++ (~1ns) → 빠름
  → Arc: lock cmpxchg (~5~20ns) → 안전
  → 사용자가 *비용을 선택*

판단 기준:
  스레드 경계를 넘는가? → Arc
  단일 스레드인가?     → Rc (~5배 빠른 클론)

타입 시스템 인코딩:
  Rc<T>: !Send + !Sync
  Arc<T>: Send + Sync (T가 Send + Sync일 때)
```

---

## 😱 잘못된 이해

### Before: Rc/Arc는 GC와 같다

```rust
// ❌ 잘못된 이해
// "Rc/Arc는 사실상 GC지? 카운트가 0이면 해제"

// ✅ 실제:
// GC: 그래프 추적, *임의 시점*에 해제, 스레드 멈춤(STW), 순환 자동 처리
// Rc/Arc: 카운트 0 즉시 해제, *결정적*, STW 없음, 순환 누수
//
// Rc/Arc는 "참조 카운팅"이지 GC가 아니다 — 둘은 메모리 관리 알고리즘의 *다른 가족*
// CPython의 객체 관리도 참조 카운팅이지만 "GC를 한다"고 말하지 않는 이유와 동일
```

### Before: Arc는 Mutex가 들어있어 안전하다

```rust
// ❌ 잘못된 이해
let counter = Arc::new(0);
thread::spawn(move || {
    *counter += 1;  // 안전하겠지?
});

// ✅ 실제:
// Arc<T>는 *카운트*만 원자적이다 — *내부 데이터*는 보호하지 않는다
// Arc<T>를 통한 &T는 여전히 불변 참조 (T: !Sync면 그것도 안 됨)
//
// error[E0594]: cannot assign to data in an `Arc`
//   Arc는 Deref<Target=T>만 — DerefMut는 없다 (다중 공유자 중 누구의 &mut?)
//
// 가변 공유: Arc<Mutex<T>> 또는 Arc<RwLock<T>>
```

### Before: Rc/Arc의 카운터 비용은 무시 가능

```rust
// ❌ 잘못된 이해
// "++만 하면 되니까 Box와 비슷한 비용이겠지"

// ✅ 실제:
// Rc::clone: ~1~2ns (보통 메모리 + 1)
// Arc::clone: ~5~20ns (lock; xadd 명령 — cache line 경합 시 수십~수백 ns)
//
// 마이크로벤치 1억회:
//   Box::clone (없음)     N/A
//   Rc::clone           ~150ms
//   Arc::clone          ~800ms (단일 스레드)
//   Arc::clone (4스레드 경합) ~6000ms (캐시 라인 ping-pong)
//
// 핫패스에서는 Arc::clone도 무시 못 한다 — 가능하면 &Arc<T>로 빌려쓰기
```

---

## ✨ 올바른 이해와 패턴

### After: Rc/Arc는 *읽기 전용* 공유 소유권

```rust
use std::rc::Rc;

let a = Rc::new(vec![1, 2, 3]);
let b = Rc::clone(&a);     // 카운트 ++, 새 할당 아님
let c = a.clone();         // 동일 (관습적으로 Rc::clone 권장)

println!("{}", Rc::strong_count(&a));  // 3
drop(a);
println!("{}", Rc::strong_count(&b));  // 2

// 모든 Rc가 떨어지면 → 카운트 0 → 힙 해제 + T 드롭
```

### After: 가변이 필요하면 *내부 가변성*과 조합

```rust
use std::rc::Rc;
use std::cell::RefCell;

let shared = Rc::new(RefCell::new(vec![1, 2]));

let a = Rc::clone(&shared);
let b = Rc::clone(&shared);

a.borrow_mut().push(3);    // 가변 빌림은 RefCell이 런타임 검사
b.borrow_mut().push(4);    // 동시에 두 가변 빌림이 살아 있으면 panic
                            // (실제로는 a.borrow_mut() 끝난 후 b는 OK)
println!("{:?}", shared.borrow());  // [1, 2, 3, 4]

// 패턴 명명: "Rc<RefCell<T>>" = 단일 스레드 공유 가변
// 스레드 공유 가변은 "Arc<Mutex<T>>" — 03, 04, 06장에서 자세히
```

### After: 순환 참조는 Weak으로 끊는다

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,    // ← 약 참조 (카운트 ↑ 안 함)
    children: RefCell<Vec<Rc<Node>>>,
}

// parent → child: 강 참조 (Rc) — 카운트 ↑
// child → parent: 약 참조 (Weak) — 카운트 ↑ 안 함
//
// 부모가 해제되면 child의 Weak는 자동 무효화 (upgrade()가 None 반환)
// 순환은 형성되지 않고 누수 없음
```

---

## 🔬 내부 동작 원리 — std 소스와 원자 명령

### 1. Rc의 메모리 레이아웃 (단순화)

```rust
// liballoc/rc.rs
pub struct Rc<T: ?Sized> {
    ptr: NonNull<RcBox<T>>,
    phantom: PhantomData<RcBox<T>>,
}

#[repr(C)]
struct RcBox<T: ?Sized> {
    strong: Cell<usize>,   // 강 참조 카운트 (비원자)
    weak: Cell<usize>,     // 약 참조 카운트 + 1 (강이 살아있는 동안)
    value: T,              // 실제 데이터
}

// 그림:
//   스택              힙
//   Rc { ptr } ──→  ┌──────────────┐
//                   │ strong: 3    │
//                   │ weak:   1    │
//                   │ value:  ...  │
//                   └──────────────┘
```

### 2. Rc::clone — 그저 ++

```rust
impl<T: ?Sized> Clone for Rc<T> {
    fn clone(&self) -> Rc<T> {
        // 비원자 증가
        let prev = self.inner().strong.get();
        self.inner().strong.set(prev + 1);
        Rc { ptr: self.ptr, phantom: PhantomData }
    }
}

// 어셈블리 (godbolt rustc -O):
//   mov  rax, qword ptr [rdi]      ; ptr 로드
//   mov  rcx, qword ptr [rax]      ; strong 로드
//   inc  rcx
//   mov  qword ptr [rax], rcx      ; 저장
//   ret
//
// ~3 명령어, 원자 동기화 없음 → 빠름
```

### 3. Arc::clone — 원자적 fetch_add

```rust
impl<T: ?Sized> Clone for Arc<T> {
    fn clone(&self) -> Arc<T> {
        // Relaxed로 충분: 카운트만 늘리는 건 다른 메모리 접근과 동기화 필요 없음
        // (마지막 drop에서만 Acquire로 동기화)
        let old_size = self.inner().strong.fetch_add(1, Ordering::Relaxed);
        if old_size > MAX_REFCOUNT { abort(); }
        Self { ptr: self.ptr, phantom: PhantomData }
    }
}

// 어셈블리 (x86_64):
//   mov  rax, qword ptr [rdi]
//   lock xadd qword ptr [rax], 1   ; ← 원자 명령 (cache line lock)
//   ret
//
// lock xadd:
//   - 단일 스레드에서도 ~5~20 사이클
//   - 다른 코어와 경합 시 cache line bouncing → 수십~수백 ns
//   - Relaxed 순서면 메모리 배리어는 거의 없음
```

### 4. Arc::drop의 원자적 동기화 패턴

```rust
impl<T: ?Sized> Drop for Arc<T> {
    fn drop(&mut self) {
        // Release: 이전의 모든 쓰기가 다른 스레드의 마지막 Acquire 전에 보이도록
        if self.inner().strong.fetch_sub(1, Ordering::Release) != 1 {
            return;  // 마지막이 아니면 끝
        }
        // 마지막 강 참조였다 → 메모리 펜스로 동기화 보장
        atomic::fence(Ordering::Acquire);
        
        unsafe {
            // T를 drop (값은 죽지만 RcBox는 weak > 0이면 남는다)
            ptr::drop_in_place(&mut self.ptr.as_mut().value);
        }
        
        // weak 카운트도 0이면 ArcInner 자체 해제
        if self.inner().weak.fetch_sub(1, Ordering::Release) == 1 {
            atomic::fence(Ordering::Acquire);
            dealloc(self.ptr.cast(), Layout::for_value(self.ptr.as_ref()));
        }
    }
}

// 두 단계 해제:
//   strong == 0 → T 드롭
//   weak == 0   → ArcInner 헤더 해제
// → Weak이 살아있는 동안 헤더는 보존 (upgrade() 안전성)
```

### 5. !Send 컴파일 거부 (E0277)

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let a = Rc::new(5);
    thread::spawn(move || {
        println!("{}", a);
    });
}
//
// error[E0277]: `Rc<i32>` cannot be sent between threads safely
//    --> src/main.rs:6:5
//     |
//   6 |     thread::spawn(move || {
//     |     ^^^^^^^^^^^^^ `Rc<i32>` cannot be sent between threads safely
//     |
//     = help: within `[closure]`, the trait `Send` is not implemented for `Rc<i32>`
//     = note: required because it appears within the type `[closure]`
//
// 컴파일러의 추론:
//   Rc<T>는 PhantomData<Cell<usize>>처럼 동작 → !Send 자동 파생
//   thread::spawn<F: Send + 'static>(f: F)
//   클로저가 Rc를 캡처 → 클로저: !Send → 시그니처 위반 → E0277
//
// 수정: Arc<i32>로 교체
```

### 6. Weak의 메모리 모델

```rust
// Weak은 strong을 늘리지 않고 weak만 늘린다
//
// strong == 0이 되면 T는 즉시 drop된다 — but RcBox 헤더(카운터)는 살아있다
// (weak > 0인 동안)
// 
// Weak::upgrade():
//   if strong > 0 { strong++; Some(Rc) } else { None }
//   → 멸살 후 강참조 부활 방지
//   Arc의 경우 lock cmpxchg로 원자적으로 처리

// weak 카운트 초기값 = 1 (모든 강참조의 "묶음"이 1개의 약참조처럼 헤더를 잡고 있음)
// → 강 0 + 약 0이 되어야 헤더 해제
```

---

## 💻 실험으로 확인하기

### 실험 1: Rc 카운트 추적

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(String::from("hi"));
    println!("after a:        {}", Rc::strong_count(&a));  // 1
    let b = Rc::clone(&a);
    println!("after b = clone:{}", Rc::strong_count(&a));  // 2
    {
        let c = a.clone();
        println!("after c (inner):{}", Rc::strong_count(&a));  // 3
    }
    println!("after c drop:   {}", Rc::strong_count(&a));  // 2
}
```

### 실험 2: Rc는 스레드 경계를 못 넘는다 (E0277)

```rust
use std::rc::Rc;
use std::sync::Arc;
use std::thread;

fn main() {
    let rc = Rc::new(5);
    // thread::spawn(move || println!("{}", rc));  ❌ E0277

    let arc = Arc::new(5);
    thread::spawn(move || println!("{}", arc)).join().unwrap();  // ✅
}
```

### 실험 3: 순환 참조 누수 재현

```rust
use std::rc::Rc;
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    next: RefCell<Option<Rc<Node>>>,
}

impl Drop for Node {
    fn drop(&mut self) {
        println!("dropping {}", self.value);
    }
}

fn main() {
    let a = Rc::new(Node { value: 1, next: RefCell::new(None) });
    let b = Rc::new(Node { value: 2, next: RefCell::new(None) });

    *a.next.borrow_mut() = Some(Rc::clone(&b));
    *b.next.borrow_mut() = Some(Rc::clone(&a));  // 순환 형성

    // 프로그램 종료: "dropping" 메시지 *없음* → 누수
    // strong: a=2 (자기 변수 + b의 next), b=2 (자기 변수 + a의 next)
    // 변수 drop 시: 1로 감소 → 0이 안 됨 → 영원히 살아남음
}
```

### 실험 4: Weak로 해결

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Parent {
    children: RefCell<Vec<Rc<Child>>>,
}
struct Child {
    parent: RefCell<Weak<Parent>>,
}

impl Drop for Parent { fn drop(&mut self) { println!("Parent drop"); } }
impl Drop for Child  { fn drop(&mut self) { println!("Child drop"); } }

fn main() {
    let p = Rc::new(Parent { children: RefCell::new(vec![]) });
    let c = Rc::new(Child { parent: RefCell::new(Rc::downgrade(&p)) });
    p.children.borrow_mut().push(Rc::clone(&c));

    // p drop 시: strong=1 → 0 → Parent drop → 자식 강참조 끊김 → Child drop
    // ✅ 둘 다 해제됨
}
```

### 실험 5: Arc::clone 비용 측정

```rust
use std::sync::Arc;
use std::time::Instant;

fn main() {
    let a = Arc::new(42);
    let start = Instant::now();
    for _ in 0..100_000_000 {
        let _b = Arc::clone(&a);
    }
    println!("Arc::clone x 1e8: {:?}", start.elapsed());
    // 대략 800ms (단일 스레드, 경합 없음)
    // 4스레드 동시 → 캐시 라인 경합 → 5~8배 느려짐
}
```

---

## 📊 측정

```
size_of (64비트):
  Rc<T>            8B  (포인터 1개, 카운트는 힙)
  Arc<T>           8B  (동일)
  Weak<T>          8B
  Rc<dyn Trait>   16B  (fat: data + vtable)
  Arc<dyn Trait>  16B

힙 페이로드 (Sized T 기준):
  RcBox            16 + size_of::<T>()  (strong, weak, value)
  ArcInner         16 + size_of::<T>()  (strong, weak는 AtomicUsize)
                    (정렬에 따라 padding)

Clone 비용 (단일 스레드):
  Box: 없음 (clone은 deep copy)
  Rc::clone        ~1~2 ns   (3명령어, 비원자)
  Arc::clone       ~5~10 ns  (lock xadd)
  shared_ptr (C++) ~5~10 ns  (동일, *항상* 원자적)

Clone 비용 (4스레드 동일 Arc 경합):
  Arc::clone       ~40~80 ns  (캐시 라인 ping-pong)
  → 핫패스 공유 카운터는 *심각한 병목*
  → 해결: Arc를 *덜* 복제, 함수 시그니처에 &Arc<T>로 전달

Drop 비용:
  Rc::drop (마지막 아님)    ~2 ns
  Rc::drop (마지막)         ~30 ns (drop_in_place + dealloc)
  Arc::drop (마지막 아님)   ~5~10 ns (lock xadd, Release)
  Arc::drop (마지막)        ~50 ns (Acquire fence + drop + dealloc)

순환 참조 누수 측정:
  100K 노드 × 2참조 순환 → 100K × (16 + Node 크기) 영구 누수
  Valgrind/LeakSanitizer로는 추적 가능, miri로도 검출 가능

Rc vs Arc 단일 스레드 핫루프 1억회:
  Rc::clone   ~120 ms
  Arc::clone  ~750 ms
  → 6배 차이 — "스레드 경계 안 넘으면 무조건 Rc"의 근거
```

---

## 🤔 트레이드오프

```
Rc<T> vs Arc<T> 선택 기준:
  단일 스레드만? → Rc (5~10배 빠른 clone)
  스레드 경계?   → Arc (안전 + 비용)
  → 컴파일러가 강제: !Send vs Send

Rc/Arc가 잘 맞는 상황:
  ✅ DAG (트리는 Box, 그래프는 Rc/Arc)
  ✅ 캐시 — 여러 곳에서 동일 객체 참조
  ✅ Observer 패턴 — 발행자가 구독자를 약참조로 보유

Rc/Arc가 답이 아닐 때:
  ❌ 단일 소유로 충분 → Box (카운터 비용 절약)
  ❌ 트리 — 부모-자식 단방향이면 Box로 충분
  ❌ 가변 공유 — Rc<RefCell<T>> 또는 Arc<Mutex<T>>로 *조합* 필요
  ❌ 핫패스 — Arc::clone 비용이 누적

C++ shared_ptr와의 차이:
  공통: 강 참조 카운트, weak_ptr와 weak 카운트, 순환 누수
  차이:
    Rust는 Rc/Arc 분리 → 비원자/원자를 *타입으로* 선택
    C++ shared_ptr는 항상 원자적 → 단일 스레드 코드도 비용 지불
    Rust는 빌림 규칙으로 가변 공유를 제한 (Rc<T>는 &T만 노출)
    C++는 const_cast 등으로 우회 가능 → UB 위험

Java 참조와의 차이:
  Java는 모든 객체가 GC 추적 → 순환 *자동 처리* (mark-and-sweep)
  Rust Rc/Arc는 RC → 순환은 누수 → Weak 명시 필요
  Java: 단순, but GC pause / 메모리 오버헤드
  Rust: 결정적, but 순환 관리 책임

CPython과의 유사:
  CPython 객체 = ref counted (Py_INCREF, Py_DECREF)
  순환은 별도 *generational GC*로 수거
  → Rust는 그런 GC 없음 → Weak 강제

설계 의도:
  "비용은 타입으로 가시화"
  단일 스레드 비용 vs 멀티 스레드 안전성을 사용자 결정에 맡김
```

---

## 📌 핵심 정리

```
Rc<T> / Arc<T> = 참조 카운팅 기반 공유 소유권

레이아웃:
  스택: 8B 포인터 (Sized T) / 16B (dyn/[T]/str)
  힙: { strong, weak, T } — 카운터는 페이로드와 함께

Rc vs Arc:
  Rc:  비원자 ++ (~2ns), !Send + !Sync, 단일 스레드 전용
  Arc: 원자적 fetch_add (~10ns), Send + Sync (T가 Send+Sync면)
  C++ shared_ptr와 달리 *비용을 사용자가 선택*

빌림:
  Rc/Arc는 Deref<Target=T>만 (DerefMut 없음) — 공유 가변 직접 안 됨
  가변이 필요하면: Rc<RefCell<T>> / Arc<Mutex<T>>

순환:
  강참조만 순환하면 카운트가 0이 안 됨 → 누수
  Weak: 강 카운트 안 늘림 → 부모-자식 참조에 사용
  Weak::upgrade() → Option<Rc/Arc>

타입 시스템 인코딩 (E0277):
  Rc<T>: !Send → thread::spawn에 못 들어감
  컴파일러가 *타입만 보고* 스레드 안전성 판정

다음 챕터 예고:
  03 → Cell/RefCell — Rc의 짝꿍, 내부 가변성의 단일 스레드 버전
  04 → Mutex/RwLock — Arc의 짝꿍, 스레드 동기화
  05 → UnsafeCell — 모든 내부 가변성의 토대
```

---

## 🤔 생각해볼 문제

**Q1.** `Rc<T>`는 카운트만 비원자이고 데이터 자체는 단일 스레드에서만 본다. 그런데도 컴파일러는 `Rc<T>`를 `!Send`로 만든다. 왜 "어차피 한 스레드만 쓰는데 다른 스레드로 *이동*은 안전하지 않을까?"라는 직관은 틀렸는가?

**Q2.** `Arc::clone`이 `Ordering::Relaxed`로 충분한 이유는? 만약 `Release`/`Acquire`로 했다면 더 안전했을까, 아니면 잘못된 모델일까? 반면 `Arc::drop`은 왜 `Release` + `Acquire fence`가 필요한가?

**Q3.** 다음 두 코드의 메모리 동작 차이를 설명하라.
```rust
let v = vec![Arc::new(0); 1000];           // 모두 같은 Arc<i32>(0)을 공유
let w: Vec<Arc<i32>> = (0..1000).map(|i| Arc::new(i)).collect();  // 각각 새 Arc
```
어느 쪽이 더 메모리 효율적인가? 두 코드의 `v.iter().map(|x| **x).sum::<i32>()`은 같은 결과를 내는가?

> 💡 **해설**
>
> **Q1.** "이동"이 문제다. `Rc<T>`의 카운터는 비원자 `Cell<usize>`. 만약 스레드 A에서 만든 `Rc`를 스레드 B로 *이동*한 뒤, A에 남아있던 *다른* `Rc<T>` 클론과 B의 `Rc<T>`가 같은 카운터를 동시에 ++한다면 → 데이터 레이스 → 카운트 손실 → 이중 해제 또는 누수 → UB. 그래서 "이 `Rc` 하나만 옮기는 거니까 안전"한 게 아니다 — 이미 다른 클론이 존재할 수 있고, 그 클론과의 카운터 공유가 깨진다. 만약 "단 하나의 `Rc`만 있고 그것만 이동"하는 시나리오라면 안전하긴 하지만, 타입 시스템은 *그런 동적 조건*을 표현하지 못한다 → 보수적으로 `Rc<T>: !Send`로 두는 게 유일한 안전한 선택. 이게 Rust 타입 시스템의 핵심 패턴이다: "혹시 모를 시나리오"가 있으면 전부 금지하고, 안전한 우회로(Arc)를 별도 타입으로 제공.
>
> **Q2.** `Arc::clone`은 "카운터를 1 늘리기"만 한다 — *다른 메모리 접근과의 순서*를 동기화할 필요가 없다. 새 `Arc`를 만든 스레드에서 그 `Arc`를 통해 데이터를 *쓰는* 행위는 어차피 발생할 수 없다 (`Arc`는 `&T`만 노출). 따라서 `Relaxed`로 충분. `Release`/`Acquire`로 했다면 *불필요한 메모리 배리어 비용*만 발생 — 안전하지만 느림. 반면 `Arc::drop`은 다르다. "마지막 강참조가 사라졌다" → "이제 T를 dealloc해도 안전" 이라는 결론을 내리려면, 다른 스레드의 모든 *이전 쓰기*가 이 스레드에서 보여야 한다. 그래서 `fetch_sub(Release)`로 "내가 이 객체에 한 쓰기를 다른 drop에서 볼 수 있게" 한 다음, 마지막인 경우 `fence(Acquire)`로 "다른 스레드들이 이 객체에 한 쓰기를 내가 볼 수 있게" 동기화한다. 이건 표준 RC 패턴 — Boost 문서, Sutter의 자료, C++ atomic 문서에 모두 나오는 정석.
>
> **Q3.** `v`는 1000개의 `Arc`가 모두 *같은 힙 객체*(값=0)를 가리킨다. 메모리 = 1000 × 8B 포인터(스택의 Vec 원소) + 1 × (16 + 4)B(힙 ArcInner). 카운트는 1001 (Vec의 모든 원소 + 자유 변수 없음, `vec![x; n]`은 Clone으로 복제). `w`는 1000개의 독립 `Arc` — 메모리 = 1000 × 8B + 1000 × ~20B = 약 28KB. 따라서 `v`가 훨씬 효율적. `v.iter().map(|x| **x).sum()`은 1000개의 `*x`가 모두 0이므로 0. `w`의 경우 각각 0..999가 들어있어 합은 499500. 즉 같은 의미가 아니다 — `vec![Arc::new(0); 1000]`은 *공유 참조 1000개*, `map(|i| Arc::new(i))`는 *각자 다른 값 1000개*. 실무에서 자주 헷갈리는 패턴이므로 의도를 명확히 — "공유"이면 `vec![...; n]` + clone 카운트 1, "독립 객체"이면 명시적 map.

---

<div align="center">

**[⬅️ 이전: Box](./01-box.md)** | **[다음: Cell/RefCell ➡️](./03-cell-and-refcell.md)**

</div>

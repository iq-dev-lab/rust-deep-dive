# Send와 Sync — 타입으로 스레드 안전성을 표현하는 두 마커

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Send`와 `Sync`는 정확히 어떤 명제(proposition)인가?
- 왜 `Sync`가 `&T: Send`로 정의되는가? — 이 정의가 어떻게 동시 접근 안전을 함의하는가?
- 컴파일러는 어떻게 `Vec<T>`에 `Send`/`Sync`를 *자동으로* 부여하는가?
- `Rc<T>: !Send`, `MutexGuard<T>: !Send`, `Cell<T>: !Sync` — 각각의 부정 구현은 *어떤* 버그를 막는가?
- Java의 `synchronized`, C++의 `std::mutex`, Go의 채널 컨벤션과 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "이 타입을 스레드에 보내도 안전한가?"를 누가 판단하는가

```
같은 질문, 네 언어:

C/C++   : "프로그래머의 정신 모델". 컴파일러는 검사 안 함.
Java    : "런타임에 동기화하면 됨". 타입은 무관.
Go      : "공유하지 마라"는 컨벤션. -race로 사후 검출.
Rust    : 타입에 인코딩. 컴파일러가 검사.

질문이 두 가지로 나뉜다:
  1. 이 타입의 값을 *다른 스레드로 옮겨도* 안전한가?    → Send
  2. 이 타입을 *여러 스레드가 공유*해도 안전한가?      → Sync
```

### 두 질문이 분리되어야 하는 이유

```
Mutex<T>:
  옮길 수 있나? 예 (소유권 이동)               → Send
  &Mutex<T>를 공유할 수 있나? 예 (락이 직렬화)  → Sync

MutexGuard<'_, T> (lock()의 반환값):
  옮길 수 있나? 아니오 (락은 거는 스레드가 풀어야 함)
                                              → !Send
  &MutexGuard를 공유할 수 있나? T가 Sync면 예  → 조건부 Sync

Cell<T>:
  옮길 수 있나? 예 (값 자체는 단일 스레드 안전)  → Send (T가 Send면)
  공유할 수 있나? 아니오 (race condition)      → !Sync
```

→ Send와 Sync는 *직교*하는 두 능력. 한쪽만 만족하는 타입이 많다.

---

## 😱 잘못된 이해

### Before: Sync는 "스레드 안전"이라는 뜻이다

```rust
// ❌ 잘못된 이해
// "Vec<T>가 Sync면 두 스레드에서 push해도 된다"

// ✅ 실제:
// Sync는 &T(불변 참조)를 두 스레드가 가져도 race가 없다는 의미.
// &mut T는 어차피 한 번에 하나만 존재 가능 (XOR).
// Vec<T>: Sync는 "여러 스레드가 *읽기*만 하면 안전" 이다.
// push는 &mut self 필요 → 한 번에 하나만 → race 불가능.
// 두 스레드가 *동시에 쓰려면* Mutex<Vec<T>> 또는 Arc<Mutex<Vec<T>>>.
```

### Before: 트레이트를 직접 구현해야 한다

```rust
// ❌ 잘못된 이해
// "내 구조체에 unsafe impl Send for MyStruct {} 적어야 한다"

// ✅ 실제:
// Send와 Sync는 auto trait이다.
// 구조체의 모든 필드가 Send/Sync이면 자동으로 Send/Sync.
// 자동 파생이 *기본*이고, unsafe impl은 예외(raw 포인터 포함 시 등).
#[derive(Debug)]
struct MyType {
    a: String,
    b: u32,
}
// 둘 다 Send + Sync → MyType도 Send + Sync 자동 부여
```

### Before: !Send는 unsafe다

```rust
// ❌ 잘못된 이해
// "어떤 타입을 !Send로 만들려면 unsafe가 필요하다"

// ✅ 실제:
// !Send/!Sync는 안전한 마커.
// PhantomData<*const ()> 같은 패턴으로 안전하게 부여 가능.
// Rc<T>의 정의에 있는 것:
//   struct Rc<T> { ptr: NonNull<RcBox<T>>, phantom: PhantomData<RcBox<T>> }
// 또는 명시적:
//   impl<T> !Send for Rc<T> {}   (nightly)
// 안정 버전에서는 PhantomData<*const T>로 자동 부정.
```

---

## ✨ 올바른 이해와 패턴

### After: Send와 Sync의 정확한 정의

```rust
// 표준 라이브러리의 정의 (요약)

/// "이 타입의 값을 다른 스레드로 옮겨도 안전하다"
pub unsafe auto trait Send {}

/// "&T를 여러 스레드가 가져도 안전하다"  
/// 정의: T: Sync ⟺ &T: Send
pub unsafe auto trait Sync {}
```

```
Sync의 정의를 풀면:

  T: Sync
    ↔ &T: Send
    ↔ "&T 참조를 다른 스레드로 옮길 수 있다"
    ↔ "여러 스레드가 동시에 &T를 가져도 race 없음"

이게 바로 "공유해도 안전"이다.
```

### After: 대표 타입의 Send/Sync 표

```
타입                  Send   Sync   이유
─────────────────────────────────────────────────────────────
i32, bool, ...        ✓      ✓     원시 타입
String, Vec<T>        ✓*     ✓*    T가 Send/Sync이면
Box<T>                ✓*     ✓*    T가 Send/Sync이면
&T                    ✓**    ✓     T: Sync이면 &T: Send
&mut T                ✓**    ✓**   T: Send/Sync이면
Rc<T>                 ✗      ✗     비원자 카운터
Arc<T>                ✓*     ✓*    T가 Send+Sync면
Cell<T>               ✓*     ✗     race 가능
RefCell<T>            ✓*     ✗     borrow flag race
Mutex<T>              ✓*     ✓*    T가 Send면
MutexGuard<'_, T>     ✗      ✓*    POSIX 락은 잠근 스레드가 풀어야
RwLock<T>             ✓*     ✓*    T가 Send+Sync면
*const T, *mut T      ✗      ✗     raw 포인터 (수동 보증 책임)
Rc<T>를 가진 클로저   ✗      ✗     필드 중 하나라도 !Send면 !Send
```

### After: 부정 구현이 막는 시나리오 매핑

```
!Send 부여 → "이 값은 스레드 경계를 넘지 못 함"
  Rc<T>          : 카운터 race → use-after-free
  MutexGuard     : OS 락 invariant 위반
  RefCell의 Ref  : borrow 카운터 race

!Sync 부여 → "이 타입을 &로 공유하지 못 함"
  Cell<T>        : 내부 변경이 race
  RefCell<T>     : borrow flag race
  UnsafeCell<T>  : 모든 내부 가변성의 토대 — 일부러 !Sync
```

---

## 🔬 내부 동작 원리 — auto trait 메커니즘

### auto trait의 컴파일러 처리

```
일반 트레이트:
  impl Display for MyType { ... }     // 명시적
  파생 가능한 경우: #[derive(Debug)]    // 매크로

auto trait (Send, Sync, Unpin):
  // 구현을 *적지 않는다*
  // 컴파일러가 구조에 따라 *자동* 부여
  // 모든 필드가 Send이면 → 구조체 Send
  // 한 필드라도 !Send면 → 구조체 !Send
```

### 컴파일러가 보는 것 (Vec<T>의 경우)

```rust
pub struct Vec<T, A: Allocator = Global> {
    buf: RawVec<T, A>,
    len: usize,
}

pub(crate) struct RawVec<T, A: Allocator> {
    ptr: Unique<T>,
    cap: Cap,
    alloc: A,
}

pub struct Unique<T: ?Sized> {
    pointer: NonNull<T>,
    _marker: PhantomData<T>,  // ← 이게 핵심
}
```

```
컴파일러의 auto-trait 결정:

  Vec<T>: Send
    ↔ RawVec<T, Global>: Send
    ↔ Unique<T>: Send ∧ Cap: Send ∧ Global: Send
    ↔ PhantomData<T>: Send (즉 T: Send)
    ↔ T: Send

→ "Vec<T>: Send iff T: Send" 가 자동으로 도출됨
→ unsafe impl이 어디에도 없음 (Vec 정의에)
```

### Rc<T>가 어떻게 !Send가 되는가

```rust
pub struct Rc<T: ?Sized> {
    ptr: NonNull<RcBox<T>>,
    phantom: PhantomData<Rc<T>>,  // ← 자기참조로 Send/Sync 부정
}

// 또는 명시 (nightly):
impl<T: ?Sized> !Send for Rc<T> {}
impl<T: ?Sized> !Sync for Rc<T> {}
```

```
PhantomData<RcBox<T>>는 RcBox를 "소유한 것처럼" 동작.
RcBox는 내부에 비원자 카운터(Cell<usize>)를 가짐.
Cell<usize>: !Sync → RcBox: !Sync → PhantomData<RcBox>: !Sync
                                                  → Rc<T>: !Sync

또한 nightly 명시 impl !Send이 안정 버전과 같은 효과를 낸다.
```

### `&T: Send` 유도 다이어그램

```
T: Sync 라는 사실의 의미를 풀어보자:

   T: Sync
   ─────────────  (정의)
   &T: Send
   ─────────────  (Send의 의미)
   &T를 다른 스레드로 옮겨도 안전
   ─────────────  (의미 확장)
   여러 스레드가 동시에 &T를 가져도 OK
   ─────────────  (T의 메서드 호출 가능 범위)
   여러 스레드가 동시에 T의 &self 메서드를 호출해도 race 없음

그래서 Mutex<T>: Sync는 다음을 의미한다:
  &Mutex<T>를 여러 스레드가 가질 수 있다
  → 여러 스레드가 동시에 lock()을 호출 가능
  → lock() 내부가 직렬화 보장
  → 사용자 입장에서 race 없음
```

### MutexGuard가 !Send인 이유

```rust
// pthread mutex의 invariant:
//   잠근 스레드와 푸는 스레드가 같아야 한다
//   (recursive/error-checking 옵션 따라 다름. POSIX 일반 mutex는 UB)

pub struct MutexGuard<'a, T: ?Sized + 'a> {
    lock: &'a Mutex<T>,
    _poison: poison::Guard,
    // 명시:
    // marker: PhantomData<*mut T>  → !Send
}

unsafe impl<T: Sync + ?Sized> Sync for MutexGuard<'_, T> {}
// → &MutexGuard를 공유하는 것은 OK
//   (어차피 가변 접근은 *guard로만 가능)
// 그러나 Send는 부여 안 함 → 스레드 경계 못 넘음
```

```
시나리오 차단:
  let g = mutex.lock();
  thread::spawn(move || drop(g));   // ← MutexGuard: !Send → 컴파일 거부

  → POSIX 약속 위반(다른 스레드가 unlock) 시나리오가 표현 불가
```

### Java synchronized와의 대조

```java
// Java
Object lock = new Object();
synchronized (lock) {
    // 임계 구역
}
// 잠금과 풀림이 같은 스레드라는 게 *바이트코드*에 인코딩됨
// 다른 스레드에서 풀려고 시도 = IllegalMonitorStateException (런타임)
```

```
Java: 위반 = 런타임 예외 (실행해야 발견)
Rust: 위반 = 컴파일 거부 (코딩 단계에서 발견)

Java의 synchronized는 *블록*이라 항상 같은 스레드 종료 보장.
그러나 ReentrantLock은 다르다:
  Lock l = new ReentrantLock();
  l.lock();    // 스레드 A
  // 다른 스레드 B가 l.unlock() 호출 = IllegalMonitorStateException
  // → 컴파일 통과, 런타임 검출

Rust의 MutexGuard: !Send는 *컴파일 시점에* 같은 시나리오를 차단.
```

### C++ std::lock_guard와의 대조

```cpp
// C++
std::mutex m;
{
    std::lock_guard<std::mutex> g(m);
    // 임계 구역
}  // 자동 unlock — 같은 스코프
```

```
C++ lock_guard는 RAII로 같은 스코프 보장.
그러나 std::unique_lock은 이동 가능 — *다른 스레드로 보내면* UB.

  std::unique_lock<std::mutex> g(m);
  std::thread([g = std::move(g)]{ /* drop */ }).detach();  // UB

Rust의 MutexGuard: !Send → 같은 코드가 컴파일 거부.
```

---

## 💻 실험으로 확인하기

### 실험 1: 내 타입의 Send/Sync 확인

```rust
fn assert_send<T: Send>() {}
fn assert_sync<T: Sync>() {}

#[derive(Debug)]
struct Plain {
    a: String,
    b: Vec<u32>,
}

// 컴파일 통과 = Send + Sync
fn check_plain() {
    assert_send::<Plain>();
    assert_sync::<Plain>();
}

use std::rc::Rc;
struct WithRc {
    r: Rc<i32>,
}

// 컴파일 거부 시도
fn check_with_rc() {
    // assert_send::<WithRc>();  // E0277
    // assert_sync::<WithRc>();  // E0277
}
```

```
error[E0277]: `Rc<i32>` cannot be sent between threads safely
   |
   |     assert_send::<WithRc>();
   |                   ^^^^^^ `Rc<i32>` cannot be sent between threads safely
   |
note: required because it appears within the type `WithRc`
note: required by a bound in `assert_send`
   |
   | fn assert_send<T: Send>() {}
   |                   ^^^^ required by this bound in `assert_send`
```

→ 한 필드 때문에 전체가 !Send가 된다는 메커니즘 확인.

### 실험 2: 부정 구현을 명시적으로

```rust
use std::marker::PhantomData;

struct DefinitelyNotSend {
    _ph: PhantomData<*const ()>,  // raw pointer는 !Send
    data: i32,
}

fn ex() {
    // assert_send::<DefinitelyNotSend>();  // E0277
}
```

```rust
// PhantomData<*mut T> → !Send + !Sync
// PhantomData<&'static T> (T: Sync) → Send + Sync
// PhantomData<Rc<T>> → !Send + !Sync
// PhantomData<MutexGuard<T>> → !Send (가능하면 !Sync 처럼)
```

### 실험 3: MutexGuard의 !Send를 직접 위반 시도

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn try_send_guard() {
    let m = Arc::new(Mutex::new(0));
    let g = m.lock().unwrap();
    
    thread::spawn(move || {
        drop(g);  // ← 다른 스레드에서 해제 시도
    });
}
```

```
error[E0277]: `MutexGuard<'_, i32>` cannot be sent between threads safely
   |
   |     thread::spawn(move || {
   |     ^^^^^^^^^^^^^ `MutexGuard<'_, i32>` cannot be sent between threads safely
   |
note: required by a bound in `spawn`
```

### 실험 4: unsafe impl로 우회 (위험)

```rust
struct ManualPtr {
    p: *mut u8,
}

unsafe impl Send for ManualPtr {}  // 약속: 안전하게 다룬다
unsafe impl Sync for ManualPtr {}

// 책임:
//   * p가 가리키는 메모리에 대한 모든 접근이 동기화됨을 *내가 보증*
//   * 위반 시 UB
// 라이브러리 작성자만 신중하게 사용
```

→ `unsafe impl Send`/`Sync`는 "이 타입의 사용자가 무엇을 해도 안전함을 *나*(라이브러리 작성자)가 보증한다"는 약속. 잘못하면 안전한 코드에서 UB 발생.

---

## 📊 측정

### auto trait 결정의 컴파일 비용

```
Send/Sync auto-trait inference는 trait solver의 작업.
대형 타입(중첩 generic + lifetime)에선 컴파일러가 수십 ms 소요.
일반적으로 무시 가능.

벤치마크: serde의 Value 타입 (재귀적 enum)
  rustc trait solve: ~5 ms
```

### Send 마커가 만드는 런타임 비용

```
0.

Send/Sync는 *마커 트레이트*. 메서드도 vtable도 없다.
컴파일러의 검증 메타데이터일 뿐.
바이너리 사이즈 0 증가, 런타임 0 오버헤드.

비교:
  Java synchronized: 객체 헤더에 monitor 필드 + 락 acquisition
  C++ std::mutex: pthread_mutex 구조체 (수십 bytes) + syscall
  Rust Send/Sync: 0 bytes, 0 cycles
```

### auto trait이 막은 실제 버그 사례

```
crate                 막은 버그
─────────────────────────────────────────────────────────────
serde_json (초기)     Rc<...>를 풀 안에 보관 → !Send → 풀이 멀티스레드면 거부
tokio                 task::spawn은 Send 요구. spawn_local은 안 요구
                      → Rc 사용 시 spawn_local을 강제
sqlx                  Connection: !Send (스레드 affinity 있는 client)
                      → 풀에서 가져올 때 같은 task 안에서 사용 강제
```

→ 모두 *컴파일 시점*에 거부 → 운영 중 발견될 버그가 사전 차단.

---

## 🤔 트레이드오프

```
auto trait 방식의 강점:
  ✅ 0 런타임 비용
  ✅ 명시적 impl 안 적어도 됨 — 코드가 깨끗
  ✅ 부정도 자동 — Rc/Cell 등이 자연스럽게 !Send/!Sync
  ✅ 사용자 타입이 동시성 안전성을 *상속* 받음

단점:
  ❌ 구조 변경 시 Send/Sync가 *조용히* 바뀜
    예: 필드에 Rc를 추가하면 갑자기 !Send가 됨
    → API 호환성을 깨뜨릴 수 있음 → SemVer 주의
  ❌ "왜 내 타입이 !Send인가?" 추적이 어려울 때 있음
    → cargo-traits, rust-analyzer로 도움 받음
  ❌ unsafe impl은 진정한 안전 보증을 요구
    → 잘못 적으면 안전한 코드에서 UB

비교 대상:
  Java: 모든 객체가 모든 스레드에 *접근 가능*. 안전은 동기화 책임.
        ✓ 단순함
        ✗ 컴파일 검증 없음
  Kotlin: Java와 동일. Coroutine은 별도 dispatcher 추상화.
  C++: thread-safety annotation (Clang)으로 일부 검증.
        ✗ 표준이 아님, 컴파일러 의존
  Go: 컨벤션 + race detector. 컴파일 검증 없음.
        ✓ 가벼움
        ✗ 사후 검출만 가능

Rust의 의미:
  *타입 시스템 안에* 동시성 안전을 인코딩한 첫 주류 언어.
  Send/Sync = 컴파일러가 검증하는 "이 값은 어디까지 갈 수 있는가"의 증명.
```

---

## 📌 핵심 정리

```
Send:
  "이 타입의 값을 다른 스레드로 옮겨도 안전"
  값을 통째로 이동하는 시나리오 (thread::spawn move 클로저, channel send)

Sync:
  T: Sync ⟺ &T: Send
  "여러 스레드가 동시에 &T를 가져도 안전"
  공유 참조 시나리오 (Arc<T>, 글로벌 상태)

auto trait:
  명시 impl 없음. 컴파일러가 구조 분석으로 자동 부여/부정.
  모든 필드 Send → 구조체 Send
  한 필드 !Send → 구조체 !Send

대표 부정 사례:
  Rc<T>          : !Send (비원자 카운터)
  Cell/RefCell   : !Sync (race condition)
  MutexGuard     : !Send (락 invariant)
  *mut T         : !Send + !Sync (raw 포인터)
  PhantomData<*const ()> : 트릭으로 !Send + !Sync 부여

unsafe impl:
  Send/Sync를 *수동으로* 부여
  "안전성을 내가 보증한다"는 약속
  잘못하면 안전한 코드에서 UB → 라이브러리 작성자만 신중히

다른 언어 비교:
  Java synchronized — 런타임 검사
  C++ thread-safety — 명시 안 함, 표준 외 annotation
  Go race detector — 사후 검출
  Rust Send/Sync — 컴파일 차단, 0 런타임 비용

다음 문서 예고:
  Ch5-03 — Send/Sync로 차단되는 실제 데이터 레이스 시나리오를 코드로
```

---

## 🤔 생각해볼 문제

**Q1.** `Cell<T>`는 `Send`인데(T: Send이면) `Sync`는 아니다. 이 비대칭이 *어떤* race를 막는가? `Cell<i32>`를 두 스레드가 `&Cell<i32>`로 공유한다면 무엇이 깨지는가?

**Q2.** `Mutex<Rc<i32>>`는 컴파일이 통과될까? `Arc<Mutex<Rc<i32>>>`는? 각각 가능/불가능을 *Send/Sync 규칙*만 따라 추론하라.

**Q3.** `unsafe impl Send for MyType {}`를 잘못 적었을 때 어떤 종류의 UB가 가능한가? 안전 API 사용자의 입장에서 무엇이 깨지는가?

> 💡 **해설**
>
> **Q1.** `Cell<T>::set(&self, value: T)`는 `&self`만 받고 내부 값을 *덮어쓴다*. 두 스레드가 같은 `&Cell<i32>`를 가지고 동시에 `set`을 호출하면 read-modify-write가 race한다. 결과: (a) 값이 손상될 수 있음(예: 64비트 i64를 32비트씩 쓰는 플랫폼에서 torn write), (b) 멀티 워드 타입에서 부분 업데이트 — 한 필드만 새 값, 다른 필드는 옛 값, (c) 컴파일러 최적화가 "한 스레드만 만진다"고 가정해 더 심각한 변환을 적용할 수 있음. `Cell<T>: !Sync` 표시는 *이런 race가 일어나기 전에 컴파일을 거부*한다. 반면 `Cell<T>: Send` (T: Send면)는 OK — 값 *전체*를 한 번에 다른 스레드로 옮기는 건 race가 아니다(소유권이 이동했으므로 동시 접근 자체가 불가능). 이 비대칭이 Send/Sync 분리의 *효용*이다.
>
> **Q2.** (a) `Mutex<Rc<i32>>`: 컴파일 통과한다 — `Mutex<T>: Send`는 `T: Send`를 요구하는데, 단일 스레드에서 `Mutex<Rc<i32>>`를 만드는 건 가능하다. 그러나 *thread::spawn*에 보내려 하면: `Mutex<Rc<i32>>: Send`인가? Mutex의 정의: `unsafe impl<T: ?Sized + Send> Send for Mutex<T>`. T = Rc<i32>는 !Send → Mutex<Rc<i32>>: !Send → spawn 시 거부. 즉 *만들 수는 있지만 스레드에 못 보낸다*. (b) `Arc<Mutex<Rc<i32>>>`: `Arc<T>: Send`는 `T: Send + Sync`를 요구. T = Mutex<Rc<i32>>가 Send인가? 위에서 본 대로 아니오. → Arc<Mutex<Rc<i32>>>: !Send → 스레드에 못 보냄. 결론: Rc는 어떤 wrapper로 감싸도 멀티스레드 진입 불가. 컴파일러가 wrapper의 내부 타입까지 *재귀적으로* 검사한다.
>
> **Q3.** `unsafe impl Send for MyType`이 잘못된 경우(예: 내부에 raw pointer가 있는데 멀티스레드 접근에 동기화가 없는 경우): 사용자가 `thread::spawn(move || my_value.work())`을 안전한 코드로 작성. 컴파일 통과. 실행 시 두 스레드가 같은 raw pointer로 동시에 접근 → data race → UB. UB의 형태: (1) torn read/write로 잘못된 값, (2) 컴파일러 최적화가 "한 스레드 가정"으로 코드 재배치 → 논리 깨짐, (3) raw pointer가 다른 스레드 풀의 메모리를 잘못 가리켜 SIGSEGV, (4) use-after-free, (5) 보안 취약점. 핵심: 안전 API 사용자는 *어떤 unsafe도 적지 않았는데* UB가 발생한다. 그래서 `unsafe impl Send/Sync`는 "이 타입을 임의의 안전 코드가 어떻게 사용해도 안전함을 *나*가 보증"이라는 매우 무거운 약속이다. 라이브러리 작성자만 신중히 적고, 가능하면 `Mutex`나 `Atomic` 등 *이미 안전*한 빌딩 블록으로 감싸 자동 파생에 맡기는 것이 좋다.

---

<div align="center">

**[⬅️ 이전: 스레드와 데이터 공유](./01-thread-and-sharing.md)** | **[다음: 두려움 없는 동시성의 실체 ➡️](./03-fearless-concurrency.md)**

</div>

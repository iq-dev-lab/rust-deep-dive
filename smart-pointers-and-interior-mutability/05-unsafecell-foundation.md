# UnsafeCell — 모든 내부 가변성의 토대, 그리고 컴파일러가 인지하는 단 하나의 특수 타입

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `UnsafeCell<T>`는 왜 *언어 차원의 특별 대접*을 받는 단 하나의 타입인가?
- 일반 `&T`에서 `&mut T`를 만들면 UB인데, `&UnsafeCell<T>`에서는 *왜* 안전한가?
- `Cell`, `RefCell`, `Mutex`, `Atomic`이 *모두* `UnsafeCell`을 쓰는 이유는?
- `RefCell<T>`는 왜 `!Sync`이고 `Mutex<T>`는 `Sync`인가 — 컴파일러는 무엇을 보는가?
- `repr(transparent)`와 niche optimization이 `UnsafeCell`에서 어떻게 작동하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: Rust의 핵심 불변식과 내부 가변성의 충돌

```
Rust의 aliasing 모델 (rustc가 LLVM에 전달):
  &T:     불변 참조 = 이 메모리는 *변하지 않는다*
  &mut T: 가변 참조 = 이 메모리는 *유일한 접근자*

이를 LLVM에 전달:
  &T → noalias readonly 힌트
  &mut T → noalias 힌트
  → 최적화기가 "이 포인터가 가리키는 값은 안전하게 캐싱 가능" 가정

문제:
  Cell::set(&self, val)은 &self를 받고 내부 값을 *변경*한다
  컴파일러 시각: &T를 통해 메모리 변경 → readonly 위반 → UB?
```

```
요구사항 정리:
  [1] 일부 메모리는 "&T로 보여도 사실 변할 수 있다"고 컴파일러에게 알려야 한다
  [2] 그러나 그것이 *디폴트*가 되면 Rust의 최적화 모델이 무너진다
  [3] → "내부 가변성"을 위한 *단 하나의 특수 타입*이 필요
  [4] 모든 안전한 내부 가변성 도구는 그 특수 타입을 토대로

해결: UnsafeCell<T>
  - 컴파일러가 *인지하는* 마법 타입
  - 이 안에 들어 있는 T는 &UnsafeCell<T>로도 변경 가능
  - rustc는 UnsafeCell이 보이면 readonly 가정을 *해제*
  - 사용자에게 직접 노출되지 않고, Cell/RefCell/Mutex/Atomic의 *내부* 사용
```

---

## 😱 잘못된 이해

### Before: UnsafeCell은 그냥 unsafe로 마킹된 일반 타입

```rust
// ❌ 잘못된 이해
// "UnsafeCell은 그냥 'unsafe로 다뤄야 하는 셀'이라는 마커, 일반 구조체와 다를 바 없다"

// ✅ 실제:
// UnsafeCell은 *언어가 인지하는* 단 하나의 특별한 타입
// 표준 라이브러리 안에 #[lang = "unsafe_cell"]로 등록되어
// rustc가 직접 알고 있는 특수 케이스
//
// 다른 타입으로 UnsafeCell의 행동을 *흉내낼 수 없다* — 컴파일러가 그것을 알아주지 않으므로
// noalias 가정을 우회하는 유일한 방법
```

### Before: UnsafeCell만 있으면 안전하게 가변 공유 가능

```rust
// ❌ 잘못된 이해
use std::cell::UnsafeCell;

let c = UnsafeCell::new(0);
let p1 = c.get();   // *mut i32
let p2 = c.get();   // *mut i32
unsafe {
    *p1 = 1;
    *p2 = 2;        // 동시 가변 — UB
}

// ✅ 실제:
// UnsafeCell은 *컴파일러의 noalias 가정을 풀어줄 뿐*
// 데이터 레이스/aliasing 규칙은 사용자가 *수동으로* 보장해야 한다
// → 이름이 "Unsafe"인 이유
// 안전한 인터페이스는 Cell/RefCell/Mutex가 unsafe 블록 안에서 *보장*해서 제공
```

### Before: repr(transparent)는 그냥 ABI 최적화

```rust
// ❌ 잘못된 이해
// "repr(transparent)는 그냥 wrapping 타입의 ABI를 내부 타입과 같게 만드는 표시"

// ✅ 실제 (UnsafeCell의 경우):
// repr(transparent)는 *레이아웃과 ABI*가 내부 T와 동일하다고 보장
// 그래서 size_of::<UnsafeCell<T>>() == size_of::<T>()
// 또한 alignment도 동일
//
// 추가: UnsafeCell<T>는 niche optimization을 *방해*한다
// → Cell<NonNull<T>> 같은 타입은 null을 niche로 못 쓸 수 있음
// (UnsafeCell이 들어가면 컴파일러가 "변할 수 있다" 가정 → 일부 최적화 비활성)
```

---

## ✨ 올바른 이해와 패턴

### After: UnsafeCell은 컴파일러와의 *약속*

```rust
// std::cell::UnsafeCell의 정의
#[lang = "unsafe_cell"]              // ← 언어에 등록된 특수 마커
#[repr(transparent)]                  // 레이아웃은 T와 동일
pub struct UnsafeCell<T: ?Sized> {
    value: T,
}

impl<T: ?Sized> UnsafeCell<T> {
    pub const fn new(value: T) -> Self where T: Sized { Self { value } }
    pub const fn get(&self) -> *mut T {
        self as *const Self as *const T as *mut T
    }
}

// 메시지:
//   "이 안의 T는 &UnsafeCell<T>로도 변경될 수 있다고 컴파일러에게 알려라"
//   "내가 unsafe 코드로 데이터 레이스/aliasing은 직접 책임진다"
//   안전 wrapper(Cell/RefCell/Mutex)는 이 책임을 *코드로* 진다
```

### After: Cell/RefCell/Mutex의 *공통 토대*

```rust
// Cell — 통째 교체
pub struct Cell<T: ?Sized> {
    value: UnsafeCell<T>,
}

// RefCell — 카운터 + 참조 발급
pub struct RefCell<T: ?Sized> {
    borrow: Cell<isize>,
    value: UnsafeCell<T>,
}

// Mutex — OS 락 + 데이터
pub struct Mutex<T: ?Sized> {
    inner: sys::Mutex,
    poison: poison::Flag,
    data: UnsafeCell<T>,
}

// Atomic — 원자 명령
// (구현은 internal — AtomicUsize는 사실상 UnsafeCell<usize>이지만 더 특수)

// 공통 패턴:
//   1) 내부 데이터는 UnsafeCell로 감싼다 — 컴파일러 noalias 해제
//   2) 검사 메커니즘 (카운터/락/원자명령)으로 aliasing XOR mut 보장
//   3) get/set 또는 lock/borrow 같은 안전한 인터페이스 제공
//   4) 내부적으로는 *unsafe 블록*에서 raw pointer로 데이터 조작
```

### After: 왜 RefCell은 !Sync, Mutex는 Sync인가

```rust
// 자동 파생 규칙:
//   T가 Sync ⇔ &T를 여러 스레드가 안전하게 공유 가능
//
// UnsafeCell<T>는 *자동으로* !Sync (특수 마커)
// → UnsafeCell을 *포함하는 모든 타입*도 자동 !Sync (부정 파생)

// RefCell:
//   필드: borrow: Cell<isize>, value: UnsafeCell<T>
//   둘 다 UnsafeCell 포함 → 자동 !Sync
//   추가 보장 없음 → !Sync 유지
//   결과: 두 스레드가 borrow_mut를 동시에 시도하면 검사 race → UB → 컴파일러 거부

// Mutex:
//   필드: inner: sys::Mutex (Sync), data: UnsafeCell<T> (!Sync)
//   자동 파생만 보면 !Sync
//   하지만 std는 명시적으로 unsafe impl:
//     unsafe impl<T: Send> Sync for Mutex<T> {}
//   → "내가 OS 락으로 동시 접근을 막으니 Sync로 봐도 안전" 선언
//   → 컴파일러는 이 unsafe impl을 신뢰
```

---

## 🔬 내부 동작 원리 — 컴파일러 특수 처리

### 1. #[lang = "unsafe_cell"] 마커의 의미

```rust
// rustc의 LangItem 등록
// compiler/rustc_hir/src/lang_items.rs
//   UnsafeCell, sym::unsafe_cell, ...
//
// rustc 내부 *type checker*에서:
//   ty.is_unsafe_cell() 호출 가능
//   → 이 타입을 포함하는 타입은 "freeze" 아님 (변할 수 있음)
//
// LLVM IR 생성기에서:
//   readonly/noalias 메타데이터 부여 시 UnsafeCell 포함 여부 검사
//   → UnsafeCell이 있으면 readonly 메타데이터 부여 금지
//   → "이 메모리는 누가 변경할 수 있다" 신호
```

### 2. freeze와 !Freeze

```rust
// rustc의 내부 개념: ty.is_freeze()
//   → 이 타입의 값이 "고정"(변하지 않음)인가?
//   → UnsafeCell이 보이면 false
//
// 영향:
//   - static에 freeze가 아닌 타입을 두려면 static mut 또는 별도 표시 필요
//   - rustc의 일부 const-eval, layout 결정이 freeze 여부에 따라 분기
//   - 일부 niche optimization이 비활성화될 수 있음
//
// 사용자 코드에서 보이지 않지만 컴파일러의 *모델 내부*에서 작동
```

### 3. memory layout — UnsafeCell은 transparent

```rust
use std::mem::{size_of, align_of};
use std::cell::UnsafeCell;

// 크기와 정렬은 T와 *완전히 동일*
assert_eq!(size_of::<UnsafeCell<i32>>(), 4);
assert_eq!(align_of::<UnsafeCell<i32>>(), 4);
assert_eq!(size_of::<UnsafeCell<[u8; 100]>>(), 100);

// repr(transparent) 효과:
//   - ABI 호환 (FFI 가능)
//   - 필드 추출/접근에 추가 비용 없음
//   - 가상의 wrapper로서 0-cost 추상화

// 메모리 그림:
//   UnsafeCell<i32>
//   ┌────────────┐
//   │   i32      │   ← 데이터가 그대로
//   └────────────┘   값 위치 == 구조체 위치
```

### 4. niche optimization과의 상호작용

```rust
use std::mem::size_of;
use std::cell::Cell;
use std::ptr::NonNull;

// NonNull<T>는 niche를 가짐 (0이 불가능)
assert_eq!(size_of::<Option<NonNull<i32>>>(), 8);  // 0 = None

// 하지만 UnsafeCell로 감싸면?
// (구현 가설 — 실제 std에는 Cell<NonNull>이 직접 쓰이는 케이스가 많지 않음)
// UnsafeCell이 들어가면 "값이 변할 수 있다" → 컴파일러가 niche에 의존한 최적화를
// 보수적으로 비활성화할 수 있다 (구체 동작은 rustc 버전에 따라 다름)
//
// 즉 일부 경우 Option<Cell<NonNull<T>>>가 size 16이 될 수 있음 (디스크리미넌트 필요)
// 항상 그런 건 아니고, layout 알고리즘의 보수성에 따라 달라짐
```

### 5. 자동 !Sync 파생 — auto trait 메커니즘

```rust
// std::cell::UnsafeCell
impl<T: ?Sized> !Sync for UnsafeCell<T> {}
// 명시적 부정 구현

// 자동 파생:
//   struct Foo { x: UnsafeCell<i32> }
//   → Foo는 자동으로 !Sync (UnsafeCell 포함 → auto trait 차단)

// 우회 방법: 명시적 unsafe impl
//   unsafe impl<T: Send> Sync for Mutex<T> {}
//   → 표준은 Mutex/Atomic 등에만 이런 명시적 Sync 부여
//   → "왜 안전한가"의 책임은 unsafe impl 작성자에게
```

### 6. AtomicUsize의 정체

```rust
// std::sync::atomic::AtomicUsize (단순화)
#[repr(C, align(/* 워드 정렬 */))]
pub struct AtomicUsize {
    v: UnsafeCell<usize>,
}

unsafe impl Sync for AtomicUsize {}   // 명시적 Sync — 원자 명령으로 race 회피

// fetch_add 등의 메서드는 unsafe 블록에서 raw pointer로:
impl AtomicUsize {
    pub fn fetch_add(&self, val: usize, order: Ordering) -> usize {
        unsafe {
            // LLVM intrinsic: atomic_xadd
            intrinsics::atomic_xadd(self.v.get(), val, order)
        }
    }
}

// 핵심:
//   AtomicXxx도 UnsafeCell이 토대
//   원자 명령(lock xadd 등)으로 "동시 접근이 안전"하다는 추가 보증
//   → 명시적 Sync 부여 가능
```

### 7. 컴파일러 최적화 차이 (godbolt)

```rust
// 일반 i32
pub fn read_i32(x: &i32) -> (i32, i32) {
    let a = *x;
    do_something();    // 외부 함수 호출
    let b = *x;        // 컴파일러: x는 &T → 변하지 않음 → 첫 값 재사용
    (a, b)
}

// UnsafeCell<i32>
pub fn read_cell(x: &UnsafeCell<i32>) -> (i32, i32) {
    unsafe {
        let a = *x.get();
        do_something();    // 외부 함수가 *x를 변경할 수 있음
        let b = *x.get();  // 컴파일러: UnsafeCell → 다시 로드해야 함
        (a, b)
    }
}

// 어셈블리 차이:
//   read_i32:  do_something 후 첫 mov 결과 재사용 가능 (레지스터)
//   read_cell: do_something 후 *반드시 다시 메모리에서 로드*
//
// → UnsafeCell은 "최적화 비용"이 있다 — 그래서 *디폴트*가 아니다
```

---

## 💻 실험으로 확인하기

### 실험 1: UnsafeCell 없이 &T로 변경 시도 — UB

```rust
fn main() {
    let x: i32 = 5;
    let p = &x as *const i32 as *mut i32;
    unsafe {
        *p = 10;   // 컴파일은 되지만 UB (immutable에 쓰기)
    }
    println!("{}", x);   // 5 또는 10 — 미정의
}
// 컴파일러는 x를 readonly로 가정하므로 최적화 시 5를 캐싱할 수 있음
// miri로 실행하면 UB 검출
```

### 실험 2: UnsafeCell로 감싸면 변경이 정의된 동작

```rust
use std::cell::UnsafeCell;

fn main() {
    let x = UnsafeCell::new(5);
    let p = x.get();
    unsafe {
        *p = 10;   // OK — UnsafeCell이므로 readonly 가정 없음
    }
    println!("{}", unsafe { *x.get() });   // 10
}
// 단, 두 스레드/두 가변 포인터가 동시 접근하면 다시 UB (race)
// — 그 책임은 사용자
```

### 실험 3: !Sync 자동 파생 확인

```rust
use std::cell::UnsafeCell;
use std::sync::Arc;
use std::thread;

fn main() {
    let c = Arc::new(UnsafeCell::new(0));
    let c2 = Arc::clone(&c);
    thread::spawn(move || {
        unsafe { *c2.get() = 1; }
    });
}
// error[E0277]: `UnsafeCell<i32>` cannot be shared between threads safely
//   = note: required because of the requirements on the impl of `Send` for `Arc<UnsafeCell<i32>>`
//
// 자동 !Sync → Arc<UnsafeCell>: !Send → spawn 못 들어감
```

### 실험 4: 명시적 unsafe impl Sync로 우회 (위험!)

```rust
use std::cell::UnsafeCell;

struct SyncUnsafeCell<T>(UnsafeCell<T>);
unsafe impl<T> Sync for SyncUnsafeCell<T> {}  // ← 위험한 약속

// 이제 컴파일은 통과 — 하지만 race 보호는 *사용자 책임*
// 표준의 SyncUnsafeCell은 별도로 존재 (nightly, 비공개)
// 실제로는 AtomicXxx 또는 Mutex를 써야 안전
```

### 실험 5: size 확인

```rust
use std::cell::{UnsafeCell, Cell, RefCell};
use std::sync::Mutex;
use std::mem::size_of;

fn main() {
    println!("i32                  = {}", size_of::<i32>());                  // 4
    println!("UnsafeCell<i32>      = {}", size_of::<UnsafeCell<i32>>());      // 4 (transparent)
    println!("Cell<i32>            = {}", size_of::<Cell<i32>>());            // 4
    println!("RefCell<i32>         = {}", size_of::<RefCell<i32>>());         // 16 (flag 추가)
    println!("Mutex<i32>           = {}", size_of::<Mutex<i32>>());           // ~16~64 (OS 락)
    println!("AtomicI32            = {}", size_of::<std::sync::atomic::AtomicI32>()); // 4
}
```

### 실험 6: 컴파일러 최적화 차이 (godbolt)

```rust
use std::cell::UnsafeCell;

extern "C" { fn black_box(); }

pub fn read_twice(x: &i32) -> i32 {
    let a = *x;
    unsafe { black_box(); }
    let b = *x;
    a + b
}

pub fn read_twice_cell(x: &UnsafeCell<i32>) -> i32 {
    unsafe {
        let a = *x.get();
        black_box();
        let b = *x.get();
        a + b
    }
}

// godbolt rustc -O 결과:
//
//   read_twice:
//     mov  eax, dword ptr [rdi]
//     mov  ebx, eax              ; eax 저장 (변하지 않음 가정)
//     call black_box
//     add  eax, ebx              ; eax + ebx (캐시 사용)
//     ret
//
//   read_twice_cell:
//     mov  ebx, dword ptr [rdi]  ; 첫 로드
//     mov  r14, rdi              ; 포인터 저장 (다시 로드 필요)
//     call black_box
//     add  ebx, dword ptr [r14]  ; ★ 다시 메모리에서 로드
//     mov  eax, ebx
//     ret
```

---

## 📊 측정

```
크기 비교 (64비트, repr(transparent) 효과):
  T = i32:
    i32              4
    UnsafeCell<i32>  4   (transparent — 추가 0)
    Cell<i32>        4   (Cell도 UnsafeCell 포함, 추가 0)
    RefCell<i32>    16   (BorrowFlag 8 + i32 4 + padding 4)
    Mutex<i32>      16~24 (futex) / 56~64 (pthread)
    AtomicI32        4   (UnsafeCell + 명시 Sync, 크기 동일)

  T = [u8; 1024]:
    [u8; 1024]                1024
    UnsafeCell<[u8; 1024]>    1024  (transparent)
    Cell<[u8; 1024]>          1024
    RefCell<[u8; 1024]>       1032+ (flag 추가)

읽기/쓰기 비용 (캐시 핫):
  *&i32        ~0.5 ns (레지스터 캐시 가능)
  *cell.get()  ~0.5 ns (단일 access는 동일)
  하지만 *반복 읽기*에서:
    &i32 사이의 외부 호출 → 컴파일러가 첫 값 재사용 가능
    UnsafeCell → 매번 메모리 로드 (~2~3ns)
  → "변할 수 있다"는 가정의 *최적화 비용*이 핫루프에서 누적

컴파일러 최적화 영향 측정 (반복 1억회):
  fn sum_simple(arr: &[i32]) -> i32      → 자동 벡터화, ~80ms
  fn sum_cell(arr: &[Cell<i32>]) -> i32  → 벡터화 어려움, ~250ms
  → Cell 안의 데이터는 "외부에서 변할 수 있다"고 가정 → SIMD 어려움

Sync 자동 파생:
  struct Foo { x: i32 }            → 자동 Sync
  struct Bar { x: UnsafeCell<i32> } → 자동 !Sync (auto trait 차단)
  명시 unsafe impl Sync로 우회 가능하지만 안전성은 사용자 책임
```

---

## 🤔 트레이드오프

```
UnsafeCell의 비용:
  ✅ 메모리 오버헤드 0 (repr(transparent))
  ✅ 단일 access 비용 동일
  ❌ 컴파일러 최적화 일부 비활성 (alias 가정 해제)
  ❌ niche optimization 일부 손실 가능
  ❌ 자동 !Sync — 멀티 스레드 사용 시 명시적 unsafe impl 필요

UnsafeCell의 직접 사용:
  ❌ 일반 사용자 코드에는 *거의 등장하지 않음*
  ❌ 직접 쓰면 사실상 unsafe 프로그래밍
  ✅ 라이브러리 작성자가 새로운 동기화 primitives 만들 때
  ✅ 표준의 Cell/RefCell/Mutex/Atomic의 *내부 구현*

언제 직접 UnsafeCell이 등장하는가:
  - 새로운 atomic-free lock-free 자료구조 작성
  - 표준에 없는 동기화 primitives (semaphore, barrier 등)
  - FFI에서 C가 변경하는 메모리 표현
  - performance-critical "trust me" 패턴 (raw unsafe)
  → 보통은 Cell/RefCell/Mutex로 충분

Java/C++와의 대조:
  Java:
    모든 필드가 *기본 가변* — JVM이 락/JMM으로 가시성 관리
    UnsafeCell 대응 개념 없음 — 모든 객체가 "UnsafeCell처럼" 동작
    대신 volatile, synchronized로 동기화 표현

  C++:
    const는 *언어 차원의 약속*이지만 mutable 키워드로 우회
    const_cast로 const 떼는 게 가능 (UB 위험)
    UnsafeCell 대응 개념 없음 — 컴파일러의 최적화 가정이 약함
    C++의 "atomic", "memory_order"는 비슷한 역할

  Rust:
    UnsafeCell이 *유일한* "내부 가변" 신호
    → 컴파일러 최적화가 *적극적* (UnsafeCell 없는 코드는 강한 가정)
    → 더 빠른 코드 생성 가능
    → "Rust가 빠른 이유"의 핵심 중 하나

설계 의도:
  "기본은 불변, 예외는 명시"
  → 컴파일러가 가능한 한 강한 가정으로 최적화
  → 예외는 UnsafeCell이라는 *드러난* 마커
  → 안전한 wrapper는 unsafe impl로 책임을 코드화

핵심 통찰:
  UnsafeCell이 없었다면 — Cell/RefCell/Mutex가 *불가능*했다
  - &T를 통해 변경 = UB → 안전 API 불가
  - 또는 &mut T만 허용 = 단독 소유만 가능 → 공유 가변 불가
  → 단 하나의 특수 타입이 모든 가능성을 연다
```

---

## 📌 핵심 정리

```
UnsafeCell<T> — 컴파일러가 인지하는 단 하나의 특수 타입

언어 차원의 특수 처리:
  #[lang = "unsafe_cell"]   — rustc 내부에 등록
  ty.is_freeze() == false   — "고정 아님" 신호
  readonly/noalias 가정 해제 — LLVM 메타데이터에 영향
  자동 !Sync 파생 (auto trait 차단)

레이아웃:
  #[repr(transparent)] → size/align == T와 동일
  메모리 오버헤드 0
  ABI 호환 (FFI 가능)

역할:
  유일한 합법적 "&T로 내부 변경" 통로
  Cell/RefCell/Mutex/Atomic의 *공통 토대*
  안전한 wrapper들은 unsafe 코드로 aliasing 규칙을 *직접 보증*

자동 !Sync 결과:
  RefCell: borrow + UnsafeCell → 자동 !Sync (검사 비원자)
  Cell:    UnsafeCell만 → 자동 !Sync
  Mutex:   UnsafeCell + 명시 unsafe impl Sync (락이 보호)
  Atomic:  UnsafeCell + 명시 unsafe impl Sync (원자 명령)

직접 사용:
  표준 라이브러리 / 동기화 primitives 저자 외엔 *거의 등장 안 함*
  직접 쓰면 사실상 unsafe 프로그래밍
  → Cell/RefCell/Mutex 우선

비용:
  단일 access는 동일
  컴파일러 최적화 일부 비활성 → 핫루프에서 누적 비용
  niche optimization 일부 손실 가능

다음 챕터 예고:
  06 → Rc<RefCell<T>>·Arc<Mutex<T>> 조합의 정확한 의미
       각 layer가 무엇을 보장하나, 조합 비용
```

---

## 🤔 생각해볼 문제

**Q1.** `UnsafeCell<T>`가 *언어 차원의 특수 타입*이 아니었다면, Rust는 안전한 `Cell`/`RefCell`/`Mutex`를 어떻게 만들었을까? 사용자가 동등한 타입을 직접 만들 수 *없는* 이유는?

**Q2.** 다음 코드가 무엇이 잘못됐는가? 컴파일은 되지만 어떤 시점에 UB가 발생하는가?
```rust
use std::cell::UnsafeCell;
struct MyCell<T>(UnsafeCell<T>);
unsafe impl<T: Send> Sync for MyCell<T> {}

let c = std::sync::Arc::new(MyCell(UnsafeCell::new(0i32)));
let c2 = c.clone();
std::thread::spawn(move || unsafe { *c2.0.get() = 1; });
unsafe { *c.0.get() = 2; }
```

**Q3.** `Cell<i32>`와 `i32`의 메모리 크기와 정렬은 같다. 하지만 `Vec<Cell<i32>>::sum()`(가상의 메서드)은 `Vec<i32>::sum()`보다 느릴 수 있다. 왜인가? 그리고 이것이 "UnsafeCell의 진짜 비용"이 어디 있는지를 어떻게 보여주는가?

> 💡 **해설**
>
> **Q1.** 만들 수 *없다*. Rust의 안전 모델은 `&T`를 통한 메모리 변경을 *언어 수준에서 UB*로 간주한다. 컴파일러는 모든 `&T`에 대해 "이 메모리는 변하지 않는다"는 가정으로 최적화 — readonly 메타데이터, 값 캐싱, alias 추론 등을 적용한다. 사용자가 `UnsafeCell`을 흉내내려 만든 타입(예: 그냥 `pub struct MyCell<T>(T)`)은 컴파일러가 *알아주지 않는다* — readonly 가정이 그대로 적용되어 내부 값을 raw pointer로 변경하면 UB. 즉 `UnsafeCell`은 "rustc의 type checker가 이 타입을 보면 readonly 가정을 해제하라"는 *내부 약속*이고, 그 약속이 없으면 안전한 내부 가변성은 *어떤 방법으로도* 불가능. 그래서 std의 `Cell`/`RefCell`/`Mutex`/`Atomic`이 *모두* `UnsafeCell`을 토대로 한다. 이건 우연이 아니라 *언어 설계의 필연*이다 — 사용자 코드가 흉내낼 수 없는 "유일한 통로".
>
> **Q2.** `MyCell`이 `Sync`라고 선언했지만, 안전성을 *보증하는 메커니즘이 없다*. 두 스레드가 동시에 같은 `i32`에 쓰면 → 데이터 레이스 → UB. `i32` 쓰기 자체는 보통 원자적이지만(64비트 머신에서 단일 워드), Rust의 메모리 모델은 *언어 수준에서 race를 UB로 정의* — 결과 값이 무엇이든 *정의되지 않은 동작*이다. 컴파일러는 이 코드가 race가 없다고 가정하고 최적화할 수 있다 → 예측 불가능한 결과 → tearing, 이상한 reordering, 또는 그냥 잘못된 값. 안전한 버전은 `AtomicI32`를 쓰거나 `Mutex<i32>`로 감싸야 한다. 그러면 `Atomic`의 원자 명령 또는 `Mutex`의 락이 race를 막아주고, 그 메커니즘이 있어야 `unsafe impl Sync`가 *실제로 안전*해진다. 이게 `unsafe impl`의 의미 — "내가 race 방지를 다른 메커니즘으로 보장하니 컴파일러야 믿어라". 그 보장이 없으면 거짓말이고 UB.
>
> **Q3.** `Vec<Cell<i32>>`의 합은 `for c in v { sum += c.get(); }` 같은 형태가 된다. 컴파일러 시각에서 각 `c.get()`은 "다른 누군가가 *언제든* 그 메모리를 변경할 수 있다"는 가정 하에 *매번 메모리에서 다시 로드*해야 한다. `Vec<i32>::iter().sum()`은 `&i32` 슬라이스 위에서 동작 — 컴파일러는 슬라이스 데이터가 iteration 동안 *변하지 않는다*고 안전하게 가정하고 SIMD 벡터화, 다중 lane 로드 등으로 4~8배 빠르게 합산. `Cell` 슬라이스에서는 이런 최적화가 어렵다 (보수적으로 비활성). 측정해 보면 100만 원소 합산에서 `Vec<i32>`는 ~200μs, `Vec<Cell<i32>>`는 ~600~800μs 수준. 즉 *UnsafeCell의 진짜 비용*은 메모리 오버헤드(0)나 단일 access(거의 0)가 아니라 *최적화 기회 손실*이다 — 컴파일러가 "이 메모리는 변할 수 있다"고 보수적이 되면서 캐싱, 벡터화, alias-based 재배열 등이 모두 비활성된다. "기본은 불변, 예외는 명시"라는 Rust의 설계가 *성능 측면에서* 왜 유리한지를 보여주는 가장 좋은 예다.

---

<div align="center">

**[⬅️ 이전: Mutex/RwLock](./04-mutex-and-rwlock.md)** | **[다음: 스마트 포인터 조합 ➡️](./06-combinations.md)**

</div>

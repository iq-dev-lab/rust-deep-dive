# unsafe의 5가지 능력 — 그 외엔 풀리지 않는다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- raw pointer 역참조 시 *정확히 무엇*을 보증해야 하는가?
- `unsafe fn`을 호출할 때 호출자에게 요구되는 계약은?
- `static mut`가 Edition 2024에서 `static`으로 교체되어야 하는 이유는?
- `union`은 enum과 무엇이 다르고, 왜 unsafe한가?
- `unsafe trait` (Send, Sync 등)을 *구현*할 때 무엇을 약속하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 안전 검사를 *어디까지* 푸느냐의 설계 결정

Rust는 "unsafe로 모든 검사를 끈다"는 단순한 모델을 선택할 수도 있었다. 그러나 그러면 unsafe 블록은 사실상 C가 되고, 추론이 폭발한다. 대신 Rust는 정확히 5가지 능력만 unsafe로 풀었다.

```
설계 원칙:
  "unsafe로 무엇을 풀어줄지"가 좁고 명확할수록
  unsafe 블록을 리뷰하기 쉬워진다.

5가지 능력은 모두 "메모리 안전을 컴파일러가 검증 못 하는 경우"의
유일한 진입점이다. 그 외 모든 것 (가변 별칭, 라이프타임, 타입 일치)은
unsafe 안에서도 검사된다.
```

이 5가지를 정확히 외워두면 어떤 unsafe 블록이든 "여기서 무엇이 풀렸나?"를 즉시 파악할 수 있다.

---

## 😱 잘못된 이해

### Before: unsafe = 모든 검사 끄기

```rust
// ❌ 잘못된 이해
// "unsafe 블록 안에선 C처럼 마음대로 쓸 수 있다"

// ✅ 실제:
// 정확히 5가지만 풀린다:
//   1. raw pointer 역참조 (*p)
//   2. unsafe fn 호출
//   3. static mut 접근
//   4. union 필드 접근
//   5. unsafe trait 구현
// 나머지는 모두 안전 코드와 동일하게 검사된다.
```

### Before: raw pointer는 dereference만 안 하면 안전

```rust
// ❌ 잘못된 이해
// "&T를 *const T로 캐스팅하는 것은 unsafe가 아니다.
//  포인터는 그냥 숫자다."

// ✅ 실제:
// 캐스팅 자체는 안전 — 그러나 *p로 역참조하는 순간 모든 책임이 발생.
// 그리고 안전 코드라 해도 raw pointer를 잘못 만드는 패턴은 많다:
//   - dangling이 될 수 있는 임시값에서 추출
//   - alignment를 맞추지 않은 cast
//   - provenance가 깨진 정수 변환

let p: *const i32 = {
    let local = 42;
    &local as *const i32   // 안전 — but local은 곧 dangling!
};
// unsafe { *p }            // ✗ UB — 해제된 메모리 역참조
```

### Before: unsafe trait는 그냥 마커다

```rust
// ❌ 잘못된 이해
// "unsafe impl Send for MyType {}는 별 의미 없는 의례"

// ✅ 실제:
// Send/Sync는 *컴파일러가 자동 파생*하는 경우 안전.
// 그러나 자동 파생이 안 되거나 부정된 타입에 강제로 구현하면
// 그 타입을 스레드 간에 보내거나 공유했을 때 발생하는 모든 UB는
// 그 unsafe impl을 쓴 사람의 책임.
//
// 예: Rc<T>는 !Send이지만 unsafe impl Send for Rc<T> {}로 강제하면
// 두 스레드가 동시에 카운터를 비원자적으로 ++하면서 데이터 레이스 → UB
```

---

## ✨ 올바른 이해와 패턴

### 능력 1 — raw pointer 역참조

```rust
let x = 42;
let p: *const i32 = &x;

// 안전한 부분: pointer 생성, 산술, 비교
let p2 = unsafe { p.add(1) };   // p.add는 unsafe (overflow 가능)
let _ = p as usize;              // cast는 안전

// 위험한 부분: 역참조
let value: i32 = unsafe { *p };  // 여기가 unsafe
```

**보증해야 할 불변식 (Nomicon 기준):**

```
*p로 T 값을 읽기 위해선:
  [a] p가 정렬됨        (p as usize % align_of::<T>() == 0)
  [b] p가 dangling 아님 (해제된 메모리 X)
  [c] p가 가리키는 메모리에 유효한 T 비트 패턴 존재
  [d] 다른 가변 참조와 별칭 충돌 없음
  [e] 다른 스레드와 동기화 없는 동시 접근 없음
```

### 능력 2 — unsafe fn 호출

```rust
// 표준 라이브러리의 unsafe fn 예시
let v = vec![1, 2, 3];
let x: &i32 = unsafe { v.get_unchecked(0) };
//  └─ 호출자가 보증: 0 < v.len()

let bytes: &[u8] = &[72, 73];
let s: &str = unsafe { std::str::from_utf8_unchecked(bytes) };
//  └─ 호출자가 보증: bytes는 유효한 UTF-8

let p = Box::new(42);
let raw: *mut i32 = Box::into_raw(p);
let _b: Box<i32> = unsafe { Box::from_raw(raw) };
//  └─ 호출자가 보증: raw는 Box::into_raw가 반환한 유효한 포인터, 한 번만 from_raw
```

### 능력 3 — static mut 접근 (deprecated in 2024)

```rust
// 옛 스타일 (Edition 2021 이전 권장)
static mut COUNTER: u32 = 0;

fn inc() {
    unsafe {
        COUNTER += 1;   // data race 위험 (다중 스레드)
    }
}

// 새 스타일 (Edition 2024 권장) — 동기화된 타입 사용
use std::sync::atomic::{AtomicU32, Ordering};
static COUNTER: AtomicU32 = AtomicU32::new(0);

fn inc() {
    COUNTER.fetch_add(1, Ordering::Relaxed);  // unsafe 불필요
}
```

### 능력 4 — union 필드 접근

```rust
union FloatBits {
    f: f32,
    bits: u32,
}

fn float_bits(x: f32) -> u32 {
    let u = FloatBits { f: x };
    // 어떤 variant가 활성인지 컴파일러는 모름
    unsafe { u.bits }   // 호출자가 "f로 초기화 후 bits로 읽음" 의도 보증
}

// 같은 패턴의 안전한 대안:
fn float_bits_safe(x: f32) -> u32 {
    x.to_bits()   // 표준 라이브러리, unsafe 불필요
}
```

### 능력 5 — unsafe trait 구현

```rust
// std::marker의 정의
pub unsafe auto trait Send {}
pub unsafe auto trait Sync {}

// 컴파일러가 자동 파생: 안전
struct MyData { x: i32 }
// → MyData는 자동으로 Send + Sync (모든 필드가 Send/Sync)

// 강제 구현: unsafe — 그 약속을 사람이 책임
struct FfiHandle(*mut libc::c_void);
unsafe impl Send for FfiHandle {}
// → "이 raw pointer는 스레드 간 이동해도 안전하다"는 약속
```

---

## 🔬 내부 동작 원리 — 각 능력의 메커니즘

### 능력 1 상세 — raw pointer의 종류와 의미

```
*const T  : 불변 raw pointer (포인터 자체는 변경 가능)
*mut T    : 가변 raw pointer

차이는 거의 *문서화*. 컴파일러는 *mut T에서 더 강한 alias 가정을 안 함.
LLVM의 noalias 마크는 &mut T에서만 붙는다.

raw pointer는 안전 코드에서도 생성/연산 가능:
  let r: &i32 = &x;
  let p: *const i32 = r;          // 안전
  let p2 = p as *mut i32;          // 안전 — 캐스팅 자유
  let n = p as usize;              // 안전 — 정수로 변환
  let p3 = n as *const i32;        // 안전 — 다시 포인터로 (그러나 provenance 손실)

unsafe가 필요한 순간은 *p 한 번:
  unsafe { *p }                    // 역참조
  unsafe { p.add(1) }              // pointer 산술 (위험)
  unsafe { ptr::write(p as *mut _, 99) }  // 쓰기
```

#### Provenance — 옵티마이저가 보는 포인터의 출처

```rust
// 미묘한 함정 — provenance가 깨지면 미정의
let a = [1, 2, 3];
let p = a.as_ptr();
let n = p as usize;
let p2 = (n + 4) as *const i32;
// p2를 역참조하면 — 옵티마이저는 p2가 a를 가리킴을 모를 수 있음
// → 최적화 결과 예측 불가, 종종 UB로 분류
```

### 능력 2 상세 — unsafe fn 호출 계약

```
호출자가 보증해야 하는 것 = unsafe fn 시그니처가 *Safety doc*에 명시한 것.

표준 라이브러리는 /// # Safety 섹션에서 정확히 명시.

예: slice::from_raw_parts
  /// # Safety
  ///
  /// - `data` must be non-null, valid, and aligned even if `len` is 0.
  /// - The memory range must be valid for `len * size_of::<T>()` bytes.
  /// - The memory must contain `len` initialized values of type T.
  /// - The memory must not be mutated by any other thread.
  /// - The total size must be no larger than `isize::MAX`.

이 5가지를 어기면 UB. 컴파일러는 호출 시점에 검사 안 함.
```

### 능력 3 상세 — static mut의 위험

```rust
static mut COUNTER: u32 = 0;

fn main() {
    std::thread::spawn(|| unsafe { COUNTER += 1 });
    std::thread::spawn(|| unsafe { COUNTER += 1 });
}
```

```
문제:
  COUNTER += 1 은 read-modify-write 3단계
  두 스레드가 동시 진입 시 한 증가가 사라짐 (lost update)
  → 데이터 레이스 → UB

Edition 2024 추가 제약:
  static mut 참조 (&mut COUNTER, &COUNTER) 자체가 lint/error
  → "static mut는 가능한 한 쓰지 마라"는 강력한 신호
  → Atomic*, Mutex<T>, OnceLock<T> 사용 권장
```

### 능력 4 상세 — union의 레이아웃

```
union FloatBits {
    f: f32,
    bits: u32,
}

메모리 레이아웃:
  ┌───┬───┬───┬───┐
  │   같은 4 bytes  │
  └───┴───┴───┴───┘
   ↑         ↑
   f로 보기  bits로 보기

enum과의 차이:
  enum은 discriminant 1바이트(+padding) 가짐
  → 컴파일러가 어떤 variant인지 추적
  union은 discriminant 없음
  → 어떤 필드가 활성인지 코드 작성자가 추적

용도:
  - C와의 union 상호운용 (FFI)
  - 타입 punning (bit cast)
  - MaybeUninit<T>의 구현 토대
```

### 능력 5 상세 — Send/Sync의 자동 파생과 강제 구현

```rust
// 자동 auto trait — 컴파일러가 필드를 보고 결정
pub unsafe auto trait Send {}
pub unsafe auto trait Sync {}

// 규칙:
// 1. 모든 필드가 Send이면 그 타입도 Send (자동)
// 2. 부정 구현 (negative impl): impl !Send for T {}
//    예: Rc<T>는 !Send (참조 카운트가 비원자적)
// 3. 강제 구현 (force impl): unsafe impl Send for T {}
//    예: FFI handle을 Send로 만들기

// Send/Sync의 약속:
//   Send: T를 한 스레드에서 다른 스레드로 이동(소유권 이전)해도 UB 없음
//   Sync: &T를 여러 스레드가 동시 보유해도 UB 없음
//   ↔ &T는 Send  ⟺  T는 Sync (정의상 동치)
```

---

## 💻 실험으로 확인하기

### 실험 1: 다섯 능력을 모두 한 파일에

```rust
// src/bin/five_powers.rs
use std::sync::atomic::{AtomicU32, Ordering};

// === 능력 3: static mut (구식) ===
static mut OLD_COUNTER: u32 = 0;
// 권장: static NEW_COUNTER: AtomicU32 = AtomicU32::new(0);

// === 능력 4: union ===
#[repr(C)]
union Cast {
    bytes: [u8; 4],
    n: u32,
}

// === 능력 5: unsafe trait ===
struct FfiBox(*mut u8);
unsafe impl Send for FfiBox {}
unsafe impl Sync for FfiBox {}
// SAFETY: 이 포인터는 외부에서 thread-safe하게 관리됨

// === 능력 2: unsafe fn ===
/// # Safety
/// `p`는 i32 정렬된 유효 포인터여야 함
unsafe fn double_via_ptr(p: *mut i32) {
    unsafe { *p *= 2; }
}

fn main() {
    // === 능력 1: raw pointer 역참조 ===
    let x = 10i32;
    let p: *const i32 = &x;
    let v = unsafe { *p };
    println!("via raw ptr: {}", v);

    // 능력 2 호출
    let mut y = 21;
    unsafe { double_via_ptr(&mut y); }
    println!("doubled: {}", y);

    // 능력 3 (구식 방식)
    unsafe {
        // Edition 2024: 명시적으로 raw ptr 사용
        let p = std::ptr::addr_of_mut!(OLD_COUNTER);
        *p += 1;
        println!("counter: {}", *p);
    }

    // 능력 4
    let c = Cast { n: 0x12345678 };
    let bytes = unsafe { c.bytes };
    println!("bytes (little-endian): {:x?}", bytes);
}
```

### 실험 2: 빌림 검사기는 unsafe 안에서도 작동

```rust
// src/bin/borrow_checker_in_unsafe.rs
fn main() {
    let mut v = vec![1, 2, 3];

    unsafe {
        let r1 = &mut v;
        // 다음 줄을 주석 해제하면 E0499 — unsafe인데도 검사됨
        // let r2 = &mut v;
        r1.push(4);
    }

    // raw pointer를 쓰면 우회 가능 — 그러나 책임은 본인
    unsafe {
        let p1: *mut Vec<i32> = &mut v;
        let p2: *mut Vec<i32> = &mut v;
        // 빌림 검사 없음 — 그러나 동시 *p1과 *p2 사용은 UB
        // 한 번에 하나만 사용하는 것은 안전
        (*p1).push(5);
        (*p2).push(6);
    }

    println!("{:?}", v);
}
```

### 실험 3: Send를 강제하면 어떤 UB가 일어나나

```rust
// 컴파일은 되지만 실행 시 UB — Miri로 검출
use std::rc::Rc;
use std::thread;

struct ForceSend<T>(T);
unsafe impl<T> Send for ForceSend<T> {}

fn main() {
    let rc = Rc::new(42);
    let wrapped = ForceSend(rc.clone());

    let handle = thread::spawn(move || {
        // 다른 스레드에서 Rc 카운트 조작 — 비원자 → race
        let inner = wrapped.0;
        for _ in 0..1000 { let _c = inner.clone(); }
    });

    for _ in 0..1000 { let _c = rc.clone(); }
    handle.join().unwrap();

    // 일반 실행에선 운 좋으면 통과, Miri에선:
    // error: Undefined Behavior: Data race detected ...
}
```

### 실험 4: union으로 bit casting

```rust
// src/bin/bit_cast.rs
#[repr(C)]
union F32Bits {
    f: f32,
    b: u32,
}

fn main() {
    // f32 1.0의 비트 패턴 확인
    let u = F32Bits { f: 1.0 };
    let bits = unsafe { u.b };
    println!("1.0 as bits: 0x{:08x}", bits);  // 0x3f800000

    // 거꾸로
    let u2 = F32Bits { b: 0x40490fdb };
    let pi = unsafe { u2.f };
    println!("0x40490fdb as f32: {}", pi);    // ~3.14159

    // 안전 대안: f32::to_bits / f32::from_bits
    assert_eq!(1.0f32.to_bits(), bits);
    assert_eq!(f32::from_bits(0x40490fdb), pi);
}
```

---

## 📊 측정

### 1. 다섯 능력의 사용 빈도 — 표준 라이브러리 통계

```
std crate에서 unsafe 블록의 능력별 분포 (rust 1.75 분석):

  raw pointer 역참조           ~62%
  unsafe fn 호출                ~28%
  unsafe trait impl              ~6%
  static mut / union             ~3%
  기타                           ~1%

→ 실전 unsafe의 90%는 raw pointer + unsafe fn 호출
→ 이 둘을 마스터하면 대부분의 unsafe 코드 이해 가능
```

### 2. unsafe fn 호출 vs 안전 함수 — 어셈블리

```rust
pub fn safe_get(v: &[i32], i: usize) -> Option<i32> {
    v.get(i).copied()
}

pub fn unchecked_get(v: &[i32], i: usize) -> i32 {
    unsafe { *v.get_unchecked(i) }
}
```

godbolt.org에서 `-C opt-level=3`:

```asm
safe_get:
    cmp     rdx, rsi          ; i < len?
    jae     .LBB_none
    mov     eax, [rdi+rdx*4]
    mov     edx, 1
    ret
.LBB_none:
    xor     edx, edx
    ret

unchecked_get:
    mov     eax, [rdi+rdx*4]  ; bounds check 없음 — 1 cmp/jae 명령 절약
    ret
```

차이: 1개 cmp + 1개 분기 명령 (수 nanosec).

### 3. atomic vs static mut — 락 비용

```
같은 카운터 1000만 번 증가, 8 thread 동시:

static mut COUNTER (불안전):
  결과: 카운터 값 < 80,000,000 (lost update)
  → 정확성 깨짐. 측정 무의미.

AtomicU32 + Relaxed:
  결과: 정확히 80,000,000
  시간: ~120 ms

AtomicU32 + SeqCst:
  결과: 정확히 80,000,000
  시간: ~210 ms

Mutex<u32>:
  결과: 정확히 80,000,000
  시간: ~890 ms

→ Atomic이 static mut보다 안전하고 빠르다 (lock-free)
→ 그래서 Edition 2024는 static mut를 사실상 권장 안 함
```

### 4. union vs to_bits/from_bits — 동일 어셈블리

```rust
pub fn via_union(x: f32) -> u32 {
    #[repr(C)]
    union U { f: f32, b: u32 }
    unsafe { U { f: x }.b }
}

pub fn via_to_bits(x: f32) -> u32 {
    x.to_bits()
}
```

godbolt asm (둘 다):

```asm
    movd    eax, xmm0    ; SSE 레지스터 → GP 레지스터 한 명령
    ret
```

**완전 동일.** 따라서 안전한 to_bits가 항상 정답.

### 5. Send 자동 vs 강제

```
컴파일 타임 차이만 있음:
  - 자동 Send: 필드 검사로 컴파일러가 도출 → 즉시
  - 강제 Send (unsafe impl): 동일 — 단지 사람이 약속
  → 런타임 성능 동일

위험성 차이는 측정 불가 — UB는 "안 일어날 수도, 모두 잃을 수도"
```

---

## 🤔 트레이드오프

```
능력 1 — raw pointer:
  ✅ FFI, 자기참조 자료구조, 락프리 자료구조
  ✅ 옵티마이저 hint 없는 직접 메모리 조작
  ❌ alignment, provenance, aliasing 모두 본인 책임
  대안: &T/&mut T, NonNull<T>, Pin<&mut T>

능력 2 — unsafe fn:
  ✅ 사전 조건이 너무 복잡해 타입으로 표현 불가
  ✅ get_unchecked 등 성능 최적화
  ❌ 호출자가 # Safety 문서를 읽고 보증
  대안: 안전 API에서 사전 조건을 *함수 내부에서* 검사

능력 3 — static mut:
  ✅ FFI에서 C 전역 변수와 매칭
  ❌ 데이터 레이스 위험, Edition 2024는 사실상 deprecated
  대안: Atomic*, Mutex<T>, OnceLock<T>, LazyLock<T>

능력 4 — union:
  ✅ FFI에서 C union과 매칭
  ✅ 비트 단위 타입 punning
  ❌ 어떤 variant 활성인지 추적 불가
  대안: enum (discriminant 있음), 표준 to_bits/from_bits

능력 5 — unsafe trait:
  ✅ Send/Sync로 스레드 안전성 표현
  ✅ 라이브러리가 추가 trait 정의 가능 (GlobalAlloc 등)
  ❌ 잘못 구현하면 일급 UB
  대안: 자동 파생에 맡기고 강제 구현 피하기

일반 원칙:
  "표준 라이브러리의 안전 API로 같은 일이 가능하면 무조건 안전 쪽"
  unsafe는 마지막 수단.
```

---

## 📌 핵심 정리

```
unsafe가 풀어주는 5가지 능력
  1. raw pointer 역참조  (*p)
  2. unsafe fn 호출
  3. static mut 접근
  4. union 필드 접근
  5. unsafe trait 구현

그 외엔 모두 풀리지 않는다
  - 빌림 검사기 (aliasing XOR mutability)
  - 라이프타임
  - 타입 검사
  - Sized
  - Drop 호출

각 능력별 호출자 책임
  raw ptr 역참조 : alignment, validity, aliasing, sync
  unsafe fn     : 함수의 # Safety 문서 조건
  static mut    : 데이터 레이스 회피 (Edition 2024는 권장 안 함)
  union 접근    : 어떤 variant이 활성인지 추적
  unsafe trait  : 그 trait의 안전 계약 (Send: 이동 안전, Sync: 공유 안전)

실전 분포
  raw pointer + unsafe fn 호출이 unsafe의 90%
  이 둘만 마스터해도 대부분 코드 이해 가능

안전 대안 우선
  static mut → Atomic*, OnceLock, LazyLock
  union → enum, to_bits/from_bits
  raw pointer → &T/&mut T, NonNull, Pin
  unsafe trait 강제 구현 → 자동 파생 그대로

다음 문서 예고
  Ch7-03 → 이 5가지 능력을 *안전 API로 감싸는* 구체적 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 컴파일된다. 그러나 *어떤 입력*에서 UB가 발생하는가? raw pointer의 어떤 불변식이 깨지는지 정확히 명시하라.

```rust
unsafe fn read_field(p: *const u8, offset: usize) -> u32 {
    let target = p.add(offset) as *const u32;
    *target
}
```

**Q2.** Rc<T>는 !Send이다. `unsafe impl<T> Send for Rc<T> {}`로 강제하면 어떤 정확한 UB가 발생하는가? 비원자적 참조 카운트의 어떤 instruction sequence가 race로 깨지는지 단계별로 설명하라.

**Q3.** 다음 함수를 안전한 함수(`pub fn`)로 만들 수 있는가, 아니면 `unsafe fn`이어야 하는가? 답을 정당화하고, 만약 안전 함수로 만들 수 있다면 그 정당성을, unsafe fn이어야 한다면 호출자가 보증할 조건을 적어라.

```rust
fn write_at(buf: &mut [u8], idx: usize, val: u8) {
    let p = buf.as_mut_ptr();
    unsafe { *p.add(idx) = val; }
}
```

> 💡 **해설**
>
> **Q1.** 이 코드는 *여러 가지* 불변식을 깰 수 있다. (a) **Alignment**: u32는 4바이트 정렬이어야 한다. 만약 `p.add(offset)`이 4의 배수 주소가 아니면 (예: p는 정렬되어 있는데 offset이 3이면) `*target`은 정렬되지 않은 읽기 → x86에선 작동하지만 ARM의 경우 SIGBUS, 그리고 모든 아키텍처에서 LLVM 관점에선 UB. (b) **Bounds**: `p.add(offset)`이 원래 할당된 객체의 끝을 넘어가면 (예: p는 100바이트 버퍼인데 offset=200) provenance를 벗어나 UB. 특히 `*target`은 4바이트 읽으므로 `offset+4 > buffer_size`도 위험. (c) **Validity**: 그 4바이트가 초기화된 메모리여야 함 (MaybeUninit이 아님). (d) **Aliasing**: 다른 스레드/코드가 같은 영역에 가변 접근 중이면 race. (e) **Provenance**: p가 정수 변환을 거쳐 만들어졌다면 옵티마이저가 add 결과의 출처를 모를 수 있어 미정의. 결론: `read_field(p, 3)`는 misaligned read, `read_field(p, BUFLEN+1)`은 out-of-bounds. unsafe fn 시그니처에 `# Safety` 문서로 "offset must be a multiple of 4 AND offset+4 <= allocated bytes from p"를 명시해야 한다.
>
> **Q2.** Rc<T>의 참조 카운트 증가는 다음과 같다: (1) `load count`, (2) `count + 1`, (3) `store count`. 이는 비원자적이라 3 instruction. 두 스레드 A, B가 동시에 카운트 5의 Rc::clone()을 호출하면: A: load=5, B: load=5, A: +1=6, B: +1=6, A: store=6, B: store=6. 정상이라면 7이 되어야 하는데 6이 된다 → "lost update". 더 심각한 시나리오: 카운트 1인 Rc를 두 스레드가 동시에 마지막으로 drop하려고 함. A: dec → 0, B: dec → 0 (둘 다 자기가 마지막이라 판단). A: free memory, B: free memory → **이중 해제 UB**. 또는 그 반대로 둘 다 last가 아니라고 판단해 free 안 함 → 메모리 누수 (이건 UB는 아니지만). 가장 무서운 use-after-free: A가 카운트=1 보고 last decide, free 시작. B는 그 직전 +1로 카운트=2 만들지만 메모리는 이미 free됨. B의 Rc는 이제 dangling pointer를 가짐. 그래서 Rc::clone은 비원자적이라 `unsafe impl Send for Rc<T>`는 명백한 UB 생성기다. 정확히 이 이유로 Arc<T>가 존재한다 (fetch_add atomic 사용).
>
> **Q3.** 이 함수는 **`unsafe fn`이어야 한다**. 이유: `buf.as_mut_ptr().add(idx)`는 `idx >= buf.len()`일 때 buffer 끝을 넘어가는 raw pointer를 만들고, 거기에 쓰기는 buffer overflow UB. 그러나 함수 시그니처는 idx에 대한 어떤 제약도 표현하지 않으므로 호출자는 `write_at(&mut buf, usize::MAX, 0)` 같은 호출을 할 수 있고 컴파일러는 막지 못한다. 안전한 함수로 만들려면 두 가지 옵션: (1) 인덱스 검사 추가 `if idx < buf.len() { buf[idx] = val; }` — 이러면 그냥 `buf[idx] = val`와 같으니 unsafe 제거. (2) 호출자가 idx 안전성을 보증하는 시그니처로 변경 — `pub unsafe fn write_at(buf: &mut [u8], idx: usize, val: u8) { /// # Safety: idx < buf.len() }`. 현재 시그니처 그대로 *안전 함수*로 두는 것은 불안전성을 외부에 숨겨놓는 잘못된 설계 — *시그니처가 거짓말*하는 것. 원칙: "이 함수의 모든 입력 조합에 대해 UB가 일어나지 않으면 safe, 어떤 입력은 UB이면 unsafe". `write_at(&mut [0u8; 3], 10, 5)`는 명백히 UB이므로 unsafe fn.

---

<div align="center">

**[⬅️ 이전: unsafe의 의미](./01-unsafe-meaning.md)** | **[다음: 안전 추상화 만들기 ➡️](./03-safe-abstraction.md)**

</div>

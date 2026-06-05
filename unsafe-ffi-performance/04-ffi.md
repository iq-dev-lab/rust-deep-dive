# FFI — C와의 상호운용과 메모리 소유권 경계

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `extern "C"`는 *무엇*을 약속하는가? ABI란 정확히 무엇인가?
- `#[repr(C)]`는 구조체 레이아웃을 어떻게 바꾸나? 기본 `#[repr(Rust)]`와 어떻게 다른가?
- C로 할당한 메모리를 Rust에서, 또는 그 반대로 *해제하면* 왜 위험한가?
- C 콜백을 Rust에서 받을 때 panic이 일어나면 어떻게 되는가?
- Rust의 라이프타임을 C 인터페이스에서 어떻게 *잃어버리지 않고* 보존하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 세상의 라이브러리는 대부분 C ABI

```
존재하는 코드 자산:
  - OS API (POSIX, Win32) — 전부 C ABI
  - SQLite, libcurl, OpenSSL, zlib — C 라이브러리
  - CUDA, OpenCL — C ABI 진입점
  - Python C API, Node.js native modules — C ABI 기반
  - 게임 엔진, 그래픽 라이브러리 (Vulkan, OpenGL) — C 함수 시그니처

Rust가 단독으로 존재할 수 없는 이유:
  이 모든 자산을 다시 쓸 수 없음.
  → C와의 양방향 호출이 필수
  → "FFI(Foreign Function Interface)"
```

### Rust FFI의 두 방향

```
Rust → C (호출):
  C 라이브러리 함수를 Rust에서 호출
  예: libc::malloc, sqlite3_open
  사용처: 시스템 호출, 기존 라이브러리 활용

C → Rust (제공):
  Rust로 만든 라이브러리를 C에서 호출
  예: cbindgen으로 헤더 생성, .so/.dll 빌드
  사용처: Rust로 작성한 빠른 코어를 Python/Node가 호출
```

### FFI의 본질적 위험

```
Rust의 안전 보장이 *경계에서 멈춘다*:
  - C 함수는 빌림 검사 안 됨
  - C 코드의 메모리 안전성은 C 코드의 책임
  - 두 언어 모두 같은 메모리 영역을 잘못 다루면 UB

→ FFI 호출은 모두 unsafe
→ 안전 wrapper를 작성하여 격리하는 것이 표준
```

---

## 😱 잘못된 이해

### Before: extern "C"는 그저 함수 호출 모디파이어

```rust
// ❌ 잘못된 이해
// "extern \"C\"는 그냥 C와 함수 시그니처를 맞추는 마커.
//  C 컴파일러가 본 Rust를 호출하면 알아서 잘 된다."

// ✅ 실제:
// extern "C"는 calling convention 약속:
//   - 인자/반환값을 어떤 레지스터/스택 위치로 전달?
//   - 누가 스택 정리?
//   - 이름 mangling 규칙
//   - struct passing 규칙
// 이것이 일치하지 않으면 호출 시 segfault.
```

### Before: #[repr(C)]는 정렬을 위한 거다

```rust
// ❌ 잘못된 이해
// "#[repr(C)]는 패킹/정렬 옵션 같은 거. 필요할 때만 쓰면 된다"

// ✅ 실제:
// #[repr(C)] 없이는 Rust 컴파일러가 *임의로* 필드 순서를 재배치할 수 있음.
//
//   #[repr(Rust)] struct S { a: u8, b: u32, c: u8 }
//   → 컴파일러 마음대로 정렬 (예: { b: u32, a: u8, c: u8, _pad } → 8 bytes)
//
//   #[repr(C)] struct S { a: u8, b: u32, c: u8 }
//   → 선언 순서 보장 ({ a: u8, _pad[3], b: u32, c: u8, _pad[3] } → 12 bytes)
//
// FFI struct는 *반드시* repr(C). 아니면 C 측이 본 layout과 불일치 → UB.
```

### Before: C 메모리는 Rust로 받으면 Box::from_raw

```rust
// ❌ 잘못된 이해
// "C가 malloc한 포인터를 Rust로 받으면 Box::from_raw로 감싸면 됨"

// ✅ 실제:
// Box::from_raw는 Rust의 *Global allocator*가 할당한 메모리를 가정한다.
// C의 malloc과 Rust의 alloc이 같은 allocator일 *보장 없음*.
// Box drop 시 Rust의 dealloc 호출 → C의 free와 호환 안 됨 → 힙 손상 UB.
//
// 규칙:
//   C가 malloc한 것 → C의 free로 해제
//   Rust가 alloc한 것 → Rust의 dealloc로 해제
//   해제 책임은 *할당한 쪽*에 머문다.
```

---

## ✨ 올바른 이해와 패턴

### 1. ABI — Application Binary Interface

```
ABI는 두 컴파일 단위 사이의 *바이너리 레벨* 규약:

  [a] Calling convention
      인자가 RDI, RSI, RDX, RCX, R8, R9에 (System V AMD64)
      또는 RCX, RDX, R8, R9에 (Win64)

  [b] Stack frame layout
      누가 정리하는가 (caller? callee?)

  [c] Name mangling
      C: 그대로 (printf → printf)
      Rust: _ZN5alloc6...     (decoration)
      C++: 더 복잡 (_Z6fooi 등)

  [d] Struct passing
      16바이트 이하 → 레지스터
      그 이상 → 스택 또는 메모리 포인터

  [e] Floating point
      SSE/AVX 레지스터 사용 규칙

extern "C"는 위 모든 것을 C 컴파일러와 *동일*하게 맞춤.
```

### 2. #[repr(C)] 레이아웃 규칙

```
#[repr(C)] struct는 다음 알고리즘으로 레이아웃:

1. offset = 0
2. 각 필드에 대해:
   a. align = 필드 타입의 alignment
   b. offset를 align의 배수로 올림 (padding 추가)
   c. 필드 배치
   d. offset += sizeof(필드)
3. struct 전체 size는 가장 큰 필드의 alignment로 round-up

예:
  #[repr(C)] struct S { a: u8, b: u32, c: u8 }

  offset=0: a(u8), align=1 → 그대로 → offset=1
  offset=1: b(u32), align=4 → 4로 올림 → offset=4, b 배치 → offset=8
  offset=8: c(u8), align=1 → 그대로 → c 배치 → offset=9
  struct align = max(1,4,1) = 4
  struct size = 9를 4의 배수로 → 12

  layout: a(0), pad[1..4], b(4..8), c(8), pad[9..12]
```

### 3. 소유권 경계의 명시

```
extern "C" fn rust_create() -> *mut Foo {
    let boxed = Box::new(Foo::new());
    Box::into_raw(boxed)   // 소유권을 C에게 이전
}

extern "C" fn rust_destroy(p: *mut Foo) {
    if p.is_null() { return; }
    unsafe { drop(Box::from_raw(p)); }   // C가 돌려준 소유권 회수 + drop
}

규칙:
  - 함수 시그니처 + 문서에 "포인터 소유권이 누구에게"를 명시
  - 항상 *같은* allocator로 alloc/dealloc 쌍 맞춤
  - 호출자 측 wrapper는 *한 번만* destroy 호출 보장
```

### 4. 콜백과 panic의 위험

```rust
extern "C" fn rust_callback() {
    panic!("oops");   // ❌ undefined behavior!
}

// 이유:
//   panic은 unwinding을 일으킴.
//   C 코드는 unwinding 처리 안 함 (제 C 표준엔 없음).
//   → unwind가 C frame을 지나가면 UB.

// 해결:
extern "C" fn rust_callback() {
    let result = std::panic::catch_unwind(|| {
        // 실제 로직
    });
    if result.is_err() {
        // 에러를 C-호환 방식으로 신호 (예: 반환 코드)
    }
}
```

---

## 🔬 내부 동작 원리 — FFI 메모리 흐름과 ABI

### 1. 소유권 경계 다이어그램

```
시나리오 1: Rust가 메모리 할당, C가 사용, Rust가 해제
  ─────────────────────────────────────────────────────
  Rust:                                C:
    Box::new(Foo)                       
       │                                  
       ▼ Box::into_raw                    
       *mut Foo  ────────────────────►  void* foo
                                          │
                                          │ foo->method()
                                          ▼ 사용
                                       Rust로 반환
       *mut Foo  ◄────────────────────  void* foo
       │
       ▼ Box::from_raw + drop
       메모리 해제 (Rust의 dealloc)
  
  소유권: Rust → C(임대) → Rust → drop

시나리오 2: C가 할당, Rust가 사용, C가 해제
  ─────────────────────────────────────────────────────
  C:                                   Rust:
    void* p = malloc(size)              
       │                                  
       ▼                                  
       p  ──────────────────────────►  *mut u8 (raw pointer 사용)
                                          │
                                          │ unsafe { *p = ... }
                                          ▼
                                       반환
       p  ◄──────────────────────────  *mut u8
       │
       ▼ free(p)
       메모리 해제 (C의 free)
  
  소유권: C → Rust(임대) → C → free

시나리오 3 (위험): C 할당 → Rust drop
  ─────────────────────────────────────────────────────
  C:                                   Rust:
    void* p = malloc(size)              
       p  ──────────────────────────►  Box::from_raw(p as *mut T)
                                          │
                                          ▼ drop
                                       Rust dealloc(p)
                                          │
                                          ▼
                                       ❌ malloc/dealloc mismatch
                                          → 힙 손상 UB
```

### 2. extern "C" 함수 호출의 어셈블리

```rust
extern "C" {
    fn abs(n: i32) -> i32;
}

pub fn use_abs(x: i32) -> i32 {
    unsafe { abs(x) }
}
```

어셈블리 (Linux x86-64, System V ABI):

```asm
use_abs:
    ; x는 EDI에 있음 (Rust도 System V 호환)
    jmp     abs   ; tail call — abs는 외부 심볼
                  ; abs도 EDI에서 인자, EAX로 반환 가정
```

Windows에서 같은 코드는 RCX에서 인자 받는 ABI가 다르므로, 컴파일러가 자동으로 변환. extern "C"가 핵심.

### 3. #[repr(C)] vs #[repr(Rust)] 크기 비교

```rust
#[repr(Rust)]
struct Default {
    a: u8,
    b: u32,
    c: u8,
}

#[repr(C)]
struct C {
    a: u8,
    b: u32,
    c: u8,
}

fn main() {
    println!("Rust default: {} bytes", std::mem::size_of::<Default>());
    println!("repr(C):      {} bytes", std::mem::size_of::<C>());
}

// 출력 (rustc 1.75, Linux x86-64):
//   Rust default: 8 bytes   ← 필드 재배치로 packing
//   repr(C):      12 bytes  ← C 호환 (padding 그대로)
```

```
Rust 기본 layout (재배치 가능):
  { b: u32 (0..4), a: u8 (4), c: u8 (5), pad[6..8] } → 8 bytes
  
C 호환 layout (선언 순서):
  { a: u8 (0), pad[1..4], b: u32 (4..8), c: u8 (8), pad[9..12] } → 12 bytes
```

### 4. bindgen과 cbindgen 도구

```
방향 1: C 헤더 → Rust 바인딩 (bindgen)
  C lib의 .h를 읽어 Rust extern 블록 자동 생성
  
  $ bindgen wrapper.h -o bindings.rs
  
  결과:
  extern "C" {
      pub fn sqlite3_open(filename: *const c_char, ppDb: *mut *mut sqlite3) -> c_int;
      // ... 함수 수백 개
  }

방향 2: Rust → C 헤더 (cbindgen)
  Rust의 pub extern "C" fn을 읽어 .h 자동 생성
  
  $ cbindgen --output mylib.h
  
  결과:
  typedef struct MyStruct MyStruct;
  void mylib_init(MyStruct* s);
  void mylib_destroy(MyStruct* s);
```

### 5. C ABI와 C++ ABI의 차이

```
C ABI:
  - 함수 이름 = 심볼 이름 (no mangling)
  - struct는 C struct layout
  - 예외 없음 (어떤 종류든)
  - vtable 개념 없음

C++ ABI (Itanium 또는 MSVC):
  - 이름 mangling 있음 (오버로딩, 네임스페이스)
  - virtual 함수 → vtable
  - 예외 unwinding (Itanium / SEH)
  - 컴파일러마다 ABI 다를 수 있음 (안정성 약함)

Rust ↔ C++ 직접 FFI 불가:
  - 표준 C++ ABI가 없어 안정 인터페이스 어려움
  - 해결책: cxx crate (C++ 측 wrapper 자동 생성)
            또는 둘 다 extern "C" 진입점으로
```

---

## 💻 실험으로 확인하기

### 실험 1: C 함수 호출

```toml
# Cargo.toml
[dependencies]
libc = "0.2"
```

```rust
// src/bin/call_c.rs
use libc::{c_int, abs, getpid, getenv};
use std::ffi::CString;

fn main() {
    // abs - 단순 함수
    let neg = -42i32;
    let positive = unsafe { abs(neg) };
    println!("abs({}) = {}", neg, positive);

    // getpid - 인자 없음
    let pid = unsafe { getpid() };
    println!("pid = {}", pid);

    // getenv - C string 다루기
    let key = CString::new("PATH").unwrap();
    unsafe {
        let value_ptr = getenv(key.as_ptr());
        if value_ptr.is_null() {
            println!("PATH not set");
        } else {
            let value = std::ffi::CStr::from_ptr(value_ptr);
            println!("PATH = {}", value.to_string_lossy());
        }
    }
}
```

### 실험 2: Rust struct를 C로 노출

```rust
// src/lib.rs (cdylib 빌드)
// Cargo.toml에 [lib] crate-type = ["cdylib"] 필요

#[repr(C)]
pub struct Point {
    pub x: f64,
    pub y: f64,
}

#[no_mangle]
pub extern "C" fn point_new(x: f64, y: f64) -> *mut Point {
    Box::into_raw(Box::new(Point { x, y }))
}

#[no_mangle]
pub extern "C" fn point_distance(p1: *const Point, p2: *const Point) -> f64 {
    if p1.is_null() || p2.is_null() {
        return f64::NAN;
    }
    unsafe {
        let dx = (*p1).x - (*p2).x;
        let dy = (*p1).y - (*p2).y;
        (dx * dx + dy * dy).sqrt()
    }
}

#[no_mangle]
pub extern "C" fn point_free(p: *mut Point) {
    if p.is_null() { return; }
    unsafe { drop(Box::from_raw(p)); }
}
```

C 측에서 사용:

```c
// main.c
#include <stdio.h>

typedef struct Point Point;

Point* point_new(double x, double y);
double point_distance(const Point* p1, const Point* p2);
void point_free(Point* p);

int main() {
    Point* p1 = point_new(0.0, 0.0);
    Point* p2 = point_new(3.0, 4.0);
    printf("distance = %f\n", point_distance(p1, p2));   // 5.0
    point_free(p1);
    point_free(p2);
    return 0;
}
```

### 실험 3: 콜백을 panic으로부터 보호

```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

#[no_mangle]
pub extern "C" fn safe_callback(input: i32) -> i32 {
    let result = catch_unwind(AssertUnwindSafe(|| {
        // 실제 작업 — 사용자 코드가 panic할 수도
        if input < 0 {
            panic!("negative input");
        }
        input * 2
    }));
    match result {
        Ok(v) => v,
        Err(_) => -1,   // 에러를 C-호환 방식으로 신호
    }
}
```

### 실험 4: 잘못된 allocator 사용 검출

```rust
use std::alloc::{alloc, dealloc, Layout};

fn main() {
    // [잘못된 패턴] C의 malloc → Rust의 Box로 받아 drop
    let cap = 100;
    let p = unsafe { libc::malloc(cap) as *mut u8 };
    // ❌ Box::from_raw_in으로 감싸면 drop 시 Rust dealloc 호출
    //    그러나 p는 malloc → free 쌍이어야 함

    // [올바른 패턴]
    unsafe { libc::free(p as *mut libc::c_void); }

    // 또는 Rust 측에서:
    let layout = Layout::array::<u8>(cap).unwrap();
    let q = unsafe { alloc(layout) };
    // ... 사용 ...
    unsafe { dealloc(q, layout); }
}
```

Miri로 실행하면 잘못된 free는 에러 출력:

```
error: Undefined Behavior: deallocating malloc'd memory using Rust's Global allocator
```

---

## 📊 측정

### 1. FFI 호출 오버헤드

```
Rust → C 함수 호출 (단순 abs):
  bare call:         1.2 ns
  via libc::abs:     1.3 ns
  네이티브 Rust:    1.1 ns
  → 거의 비용 없음 (jmp/call 한 명령)

Rust → C 함수 호출 (CString 변환 포함):
  with CString::new: 25 ns  (heap allocation)
  with CStr::from_bytes_with_nul: 8 ns  (heap 없음)
  → 변환이 호출보다 비쌈

C → Rust 콜백:
  bare call:         1.2 ns
  catch_unwind 감싼: 12 ns   (try-catch 비용)
  → panic 안전을 위한 cost
```

### 2. #[repr(C)]의 크기 차이

```
struct Default {  // #[repr(Rust)]
  a: u8, b: u32, c: u8, d: u16
}
→ Rust default: 12 bytes (재배치 후)
→ repr(C):      14 bytes (선언 순서, padding)
→ repr(packed): 8 bytes (alignment 무시 — alignment 위반 시 UB!)

repr(packed)는 unaligned access를 일으킬 수 있어 위험.
ARM/RISC-V에선 unaligned read가 trap을 일으킬 수 있음.
x86은 보통 작동하지만 LLVM 관점에선 UB.
```

### 3. 다양한 String 표현 비용

```
Rust → C 문자열 전달:
  CString::new("hello")        : 25 ns  (heap, null 검사, 복사)
  CStr::from_bytes_with_nul(b"hello\0"): 1 ns  (정적, 검증만)
  literal c"hello" (Edition 2024): 0.5 ns  (컴파일 타임)

C → Rust 문자열 수신:
  CStr::from_ptr(p)            : 1 ns  (포인터 래핑만)
  .to_str()?                   : 12 ns  (UTF-8 검증)
  .to_string_lossy()           : 30 ns  (필요시 할당)
  .to_string()                 : 35 ns  (항상 할당)
```

### 4. SQLite FFI 실제 벤치 (단순 SELECT)

```
sqlite3_open + prepare + step + finalize + close:
  C 직접:                     45 μs
  Rust + libsqlite3-sys:      46 μs   (~2% 오버헤드)
  Rust + rusqlite (안전 wrapper): 52 μs  (~15% 오버헤드)

rusqlite의 추가 비용:
  - String 변환 (CString allocation)
  - Result 에러 처리
  - Statement 라이프타임 추적
→ 매번 마이크로벤치에선 보이지만 실제 쿼리(I/O)에 비하면 무시 가능
```

---

## 🤔 트레이드오프

```
FFI 사용 — 가능한 것:
  ✅ 기존 C 라이브러리 즉시 활용 (libcurl, OpenSSL, OS API)
  ✅ Rust 코어를 다른 언어가 호출 (Python, Node, Go도 C ABI로)
  ✅ 점진적 마이그레이션 (C 코드베이스를 Rust로 단계적 교체)
  ✅ 성능 임계 영역만 Rust로 변환

FFI 사용 — 잃는 것:
  ❌ 빌림 검사가 경계에서 멈춤 — 안전성 보장 없음
  ❌ panic이 C 경계 넘으면 UB — catch_unwind 필수
  ❌ 메모리 소유권을 *코드 외*에서 추적 (문서로)
  ❌ build 복잡도 — link, .so/.dll, cross-compile

ABI 선택:
  extern "C"        : 가장 안정, 거의 모든 곳 작동
  extern "system"   : Win32 API 호환 (Windows에서 stdcall)
  extern "Rust"     : 기본 — 불안정 ABI, FFI 비권장
  extern "C-unwind" : C ABI + unwinding 허용 (안정화 중)

소유권 경계 패턴:
  ✅ 한 쪽만 할당+해제 책임 (가장 단순)
  ✅ 명시적 ownership transfer API (handle 패턴)
  ✅ opaque pointer (struct는 한쪽만 알고, 반대편은 포인터만)
  ❌ 양쪽이 같은 메모리에 동시 수정 — 명시적 동기화 필요

대안:
  - WebAssembly: 안전한 sandbox 안에서 다언어 통합
  - Protobuf/Cap'n Proto: 경계에서 직렬화 + 격리
  - gRPC: 프로세스 경계로 안전 격리
  - 그러나 성능 비용 있음
```

---

## 📌 핵심 정리

```
FFI = Rust ↔ C 경계 호출
  Rust → C: 시스템 라이브러리 활용
  C → Rust: Rust 코어를 다른 언어가 사용

ABI = 바이너리 레벨 호출 규약
  calling convention, name mangling,
  struct layout, exception handling
  extern "C"가 C 컴파일러와 일치

#[repr(C)]
  선언 순서대로 필드 배치
  C 헤더와 layout 호환
  FFI struct는 *반드시*
  
#[repr(packed)]는 unaligned access 위험 — 신중히

메모리 소유권 경계
  - 할당한 쪽이 해제
  - 같은 allocator만 짝지어
  - 절대로 malloc → Box::from_raw 또는 그 반대 금지
  - 명시적 destroy 함수 제공

panic 격리
  C로 unwinding 누출은 UB
  extern "C" 콜백 안에 catch_unwind 필수
  에러는 C-호환 반환 코드로 신호

자동 도구
  bindgen   : C .h → Rust extern 블록
  cbindgen  : Rust pub extern fn → C .h
  cxx       : C++ 양방향 안전 wrapper

성능
  call 자체는 거의 무료 (~1 ns)
  string/struct 변환이 주된 비용
  안전 wrapper는 ~5~15% 오버헤드

다음 문서 예고
  Ch7-05 → Miri로 unsafe/FFI 코드의 UB 자동 검출
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 Rust에서 C 함수 `qsort`를 호출한다. 어떤 부분이 잠재적 UB를 만들 수 있는가? 특히 콜백 함수와 메모리 안전성 관점에서 분석하라.

```rust
extern "C" {
    fn qsort(base: *mut libc::c_void, n: usize, size: usize,
             cmp: extern "C" fn(*const libc::c_void, *const libc::c_void) -> i32);
}

extern "C" fn cmp_i32(a: *const libc::c_void, b: *const libc::c_void) -> i32 {
    unsafe {
        let av = *(a as *const i32);
        let bv = *(b as *const i32);
        if av < bv { -1 } else if av > bv { 1 } else { 0 }
    }
}

fn main() {
    let mut arr = vec![3, 1, 4, 1, 5, 9];
    unsafe {
        qsort(arr.as_mut_ptr() as *mut _, arr.len(), 4, cmp_i32);
    }
}
```

**Q2.** Rust 라이브러리를 .so로 빌드하여 Python에서 `ctypes`로 호출하려고 한다. Rust struct `Config { name: String, retries: u32 }`을 Python에 어떻게 전달해야 하는가? `String`을 그대로 노출하면 왜 안 되는지, 어떻게 변환해야 하는지 설명하라.

**Q3.** C 코드 안에 Rust로 작성한 콜백을 등록한다. 이 콜백이 panic하면 어떤 단계의 UB가 일어나는가? Rust 1.81부터 안정화된 `extern "C-unwind"`는 이 문제를 어떻게 해결하는가, 그리고 여전히 `catch_unwind`가 필요한 이유는?

> 💡 **해설**
>
> **Q1.** 잠재적 UB 분석: (a) **alignment**: `*(a as *const i32)`은 `a`가 4바이트 정렬을 보증해야 한다. `arr`의 원소들은 그렇게 정렬되어 있지만, 임의의 `*const libc::c_void`가 항상 그런 보장 없음. qsort가 적절한 alignment의 원소들에 대해 호출되므로 *이 경우*는 OK이지만, size를 잘못 전달하면 깨질 수 있음. (b) **size mismatch**: `size=4`를 i32의 크기로 사용하는데 만약 i32 대신 다른 타입이 섞이면 alignment/크기 mismatch로 UB. `std::mem::size_of::<i32>()`로 명시하는 게 안전. (c) **panic in callback**: `cmp_i32`가 panic하면 unwinding이 C 코드(qsort 내부)를 통과하려 함 → UB. i32 비교는 panic 안 하지만 일반적 패턴엔 `catch_unwind` 필요. (d) **null check 누락**: qsort는 보통 null 안 전달하지만 일반화된 콜백에선 null 가능. (e) **소유권/aliasing**: qsort가 a, b에 *동시 가변 접근*하지 않는다는 것은 C의 qsort 명세에 따른 가정. Rust 빌림 규칙이 검증 안 함. (f) **반환값 범위**: cmp 반환값을 i32로 명시했지만 C 표준의 cmp는 "negative/zero/positive"만 의미 있고 정확한 값은 무관 — 여기선 -1/0/1로 충분. 안전 wrapper로 만들려면: `pub fn sort_i32(arr: &mut [i32])`로 시그니처 좁히고, 내부에서 qsort 호출, callback에서 panic 차단. 사실 Rust에서는 `arr.sort()`가 더 빠르고 안전하므로 qsort를 쓸 이유 거의 없음.
>
> **Q2.** `String`을 그대로 노출하면 안 되는 이유: (1) Rust의 String은 `(ptr, len, cap)`의 3-tuple로 *Rust 내부 표현*이고 C/Python에서 직접 다루는 표준 형식이 아님. (2) Python의 ctypes는 C 타입만 이해 — Rust 특정 layout 모름. (3) 더 근본적으로 `String`의 메모리는 Rust의 global allocator로 할당된 것으로, Python이 받아도 해제 책임을 누가 가지는지 불명. 변환 방법: (a) **C string으로 변환** — `CString::new(s)?.into_raw()`로 `*mut c_char` 반환. Python에서 `ctypes.c_char_p`로 받음. 해제는 별도 함수 `free_string(*mut c_char)` 제공 → 내부에서 `CString::from_raw + drop`. (b) **포인터+길이** — `(*mut u8, usize)` 페어 반환, Python에서 ctypes로 buffer로 해석, 별도 해제 함수. (c) **opaque handle** — Config 자체를 Box<Config>로 wrap하고 `*mut Config`만 노출, 모든 접근은 `config_get_name(handle, out_buf)` 식의 함수. struct도 같은 문제: `#[repr(C)] struct ConfigC { name: *mut c_char, retries: u32 }`로 C 호환 변환 필요. 또는 Rust 측에서 모든 로직 처리하고 단순 결과만 노출. 권장: PyO3 crate 사용 — Python 객체로 자동 변환, 메모리 관리 자동, 위 모든 함정 회피.
>
> **Q3.** **panic의 UB 단계**: (1) panic! 호출 → unwinding 시작 (기본 동작, `panic="abort"`가 아니면). (2) Rust frame을 차례로 unwind하며 Drop 호출. (3) C frame 만남 — C에는 unwinding 정보 없음 (DWARF unwind info가 없거나 다름). (4) `extern "C"` 함수에서 unwinding이 C frame을 *통과하면 UB* — 명세에 정의되지 않은 동작. 실제로는 stack frame이 망가지고 SIGSEGV 등으로 crash하는 경우가 많지만, 운 나쁘면 silent 데이터 손상. **`extern "C-unwind"`의 해결**: Rust 1.81부터 안정. 이 ABI는 "이 함수 경계에서 unwinding이 *허용*된다"를 명시. C++ exception이나 Rust panic이 C-unwind 함수를 통과해도 UB 아님 (단 C 코드 자체는 unwinding을 캐치 못 함). 사용 예: longjmp/setjmp 다루는 C 라이브러리, GCC/Clang의 `__attribute__((nothrow))` 안 붙은 함수 인터페이스. **여전히 catch_unwind가 필요한 이유**: (1) C 코드 안에서 unwinding이 무엇을 하는지 *C 명세는 정의 안 함* — extern "C-unwind"는 "Rust가 unwinding을 일으킬 수 있다"를 표시할 뿐, C가 그것을 어떻게 처리할지는 별개 문제. C 코드 안의 lock, malloc/free pair가 unwinding으로 깨질 수 있음. (2) FFI 경계에서 *예상 가능한 동작*을 원함 — catch_unwind는 "panic은 여기서 종결, 에러 코드로 변환"의 명시적 신호. (3) JIT 컴파일러나 SIMD 코드 같이 unwinding이 의미 없는 환경. 권장 패턴: extern "C-unwind"는 *언어 차원 정의 가능* 케이스에만 사용, 대부분의 일반 FFI 콜백은 extern "C" + catch_unwind로 panic을 격리.

---

<div align="center">

**[⬅️ 이전: 안전 추상화 만들기](./03-safe-abstraction.md)** | **[다음: UB와 miri ➡️](./05-ub-and-miri.md)**

</div>

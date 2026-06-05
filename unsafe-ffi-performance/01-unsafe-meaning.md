# unsafe의 의미 — "검증 못 하는 불변식을 내가 보증"

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `unsafe` 블록 안에서 *정확히 무엇이 풀리는가*?
- `unsafe`가 **풀지 않는** 것은 무엇인가? (대부분 사람들이 오해하는 지점)
- "컴파일러가 검증 못 하는 불변식을 내가 보증한다"는 말의 정확한 의미는?
- `unsafe fn`과 `unsafe { ... }` 블록의 차이는?
- 왜 표준 라이브러리 내부에 그렇게 많은 `unsafe`가 존재하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 컴파일러의 안전성 보장에는 한계가 있다

Rust 컴파일러(rustc)는 매우 강력하지만, 결국 *정적 분석*이다. 그리고 정적 분석은 본질적으로 다음 두 한계를 가진다:

```
한계 1 — 보수성 (sound but incomplete)
  컴파일러는 "안전하지 않을 수도 있는" 코드는 모두 거부해야 한다.
  → 실제로는 안전하지만 컴파일러가 증명 못 하는 코드도 존재
  → 예: Vec의 split_at_mut — 같은 슬라이스의 다른 부분에 대한 가변 참조 2개
        (사람이 보기엔 명백히 disjoint, 컴파일러는 추적 불가)

한계 2 — 외부 세계
  C 라이브러리 호출, OS 시스템 콜, 하드웨어 레지스터 접근
  → 이들에 대해 컴파일러가 "안전 규칙을 따르는가?"를 알 길이 없음
  → 정의상 "Rust 밖"
```

### `unsafe`의 진짜 역할: "탈출구"가 아니라 "약속"

`unsafe` 키워드는 흔히 "안전 검사를 끄는 스위치"로 이해되지만, 이는 정확하지 않다. 더 정확히는:

```
unsafe는 프로그래머의 약속이다:
  "이 블록 안에서 컴파일러가 검증할 수 없는 불변식을
   내가 책임지고 지킨다. 만약 어기면 미정의 동작(UB)이 발생할 수 있다."

즉 unsafe는:
  - 컴파일러 → 프로그래머에게 책임을 위임하는 마커
  - 코드 리뷰의 초점을 정확히 그 블록으로 좁히는 도구
  - 안전 추상화를 만들 수 있는 *유일한* 방법
```

표준 라이브러리의 `Vec`, `Box`, `Mutex`, `Arc` — 모두 내부적으로 `unsafe`를 쓴다. 사용자에게는 안전한 API를 제공하면서, 그 *내부*에서 컴파일러가 검증 못 하는 메모리 조작을 직접 한다.

---

## 😱 잘못된 이해

### Before: unsafe = "안전 검사 끄기"

```rust
// ❌ 잘못된 이해
// "unsafe 블록 안은 C와 같다. 빌림 검사도 안 되고 라이프타임도 무시된다"

// ✅ 실제:
// unsafe는 5가지 추가 능력을 풀어줄 뿐이다.
//   1. raw pointer 역참조 (*p)
//   2. unsafe fn 호출
//   3. static mut 접근
//   4. union 필드 접근
//   5. unsafe trait 구현
// 그 외엔 모두 그대로 — 빌림 검사기는 unsafe 블록 안에서도 작동한다!

unsafe {
    let mut s = String::from("hi");
    let r1 = &mut s;
    let r2 = &mut s;  // ❌ E0499 — unsafe 블록 안에서도 거부됨
    println!("{} {}", r1, r2);
}
```

### Before: unsafe는 위험하니까 절대 쓰면 안 된다

```rust
// ❌ 잘못된 이해
// "unsafe는 Rust 정신에 위배된다. 안 쓰는 게 정답이다"

// ✅ 실제:
// 표준 라이브러리의 Vec, Box, Mutex, Arc, RefCell — 전부 내부에 unsafe
// std::ptr, std::mem, std::slice의 대부분이 unsafe 위에서 구축됨
// "안전한 Rust"는 사실 "안전 API로 래핑된 unsafe Rust"다.
//
// 핵심은 "unsafe를 피하기"가 아니라
//        "unsafe를 정확히 격리하고 그 위에 안전 API를 만들기"
```

### Before: unsafe fn은 함수 본문 전체가 unsafe다

```rust
// ❌ 잘못된 이해
// "unsafe fn으로 선언하면 함수 본문이 자동으로 unsafe 블록처럼 된다"

// ✅ 실제 (Edition 2024):
// unsafe fn은 "호출자가 불변식을 보증해야 한다"는 시그니처 마커.
// 함수 본문 안에서 raw pointer 역참조 등을 하려면
// 여전히 unsafe 블록이 필요하다.

unsafe fn foo(p: *const i32) -> i32 {
    // Edition 2024부터 본문도 명시적 unsafe 블록 필요
    unsafe { *p }
}

// 호출 측:
unsafe { foo(p) }
```

---

## ✨ 올바른 이해와 패턴

### After: unsafe의 정확한 정의

```
unsafe는 다음 5가지를 가능하게 한다:

  [a] raw pointer 역참조
      *const T, *mut T를 *p로 읽음/쓰기

  [b] unsafe fn 호출
      slice::get_unchecked, str::from_utf8_unchecked 등

  [c] static mut 접근
      전역 가변 변수 읽기/쓰기 (Edition 2024부터 더 엄격)

  [d] union 필드 접근
      어떤 variant이 활성화되었는지 컴파일러가 모름

  [e] unsafe trait 구현
      Send, Sync, GlobalAlloc 등 — 트레이트 측이 정의한 불변식 약속

그 외 모든 검사는 그대로:
  ✓ 빌림 검사기 (aliasing XOR mutability)
  ✓ 라이프타임 검사
  ✓ 타입 검사
  ✓ Drop 호출
  ✓ Sized 제약
```

### After: 보증해야 할 불변식

`unsafe`가 풀어주는 5가지 능력 각각이 *어떤 불변식을 약속하는지* 분명히 해야 한다.

```
raw pointer 역참조 (*p) — 정확히 보증해야 하는 것:
  [1] p는 정렬된 주소를 가리킨다 (T의 alignment에 맞음)
  [2] p는 dangling이 아니다 (해제된 메모리 X)
  [3] p가 가리키는 메모리는 T의 유효한 비트 패턴이다
  [4] aliasing 규칙 — 같은 메모리에 대한 다른 &mut와 겹치지 않음
  [5] 스레드 동기화 — 다른 스레드와 공유 시 data race 없음

  이 중 하나라도 어기면 → UB (미정의 동작)
```

### After: unsafe의 단위는 "블록"이 아니라 "추상화"

```rust
// ✨ 좋은 패턴 — 안전 API 안에 unsafe 격리
pub fn split_first<T>(slice: &[T]) -> Option<(&T, &[T])> {
    if slice.is_empty() {
        return None;
    }
    // 불변식: slice는 비어있지 않다 → 첫 원소가 존재 → 인덱스 0 유효
    let first = unsafe { slice.get_unchecked(0) };
    let rest = unsafe { slice.get_unchecked(..1.min(slice.len())..) };
    // (실제 구현은 더 복잡, 개념 설명용)
    Some((first, &slice[1..]))
}
// → 호출자는 unsafe를 볼 일 없음, 내부에서 책임짐
```

---

## 🔬 내부 동작 원리 — unsafe가 컴파일러에게 보내는 신호

### 1. unsafe의 의미: 검사 끄기가 아닌 능력 켜기

rustc 내부에서 `unsafe`는 "검사 비활성화 플래그"가 아니다. 다음과 같이 동작한다:

```
일반 컨텍스트에서:
  *raw_ptr             → 에러 E0133 ("requires unsafe block")
  unsafe_fn()          → 에러 E0133
  STATIC_MUT = 5;      → 에러 E0133
  union.field          → 에러 E0133
  unsafe impl Send ... → 에러 E0133

unsafe 블록/함수 컨텍스트에서:
  위 5가지 표현이 합법이 됨
  나머지 모든 검사는 그대로 작동
```

### 2. Vec::set_len — 표준 라이브러리의 unsafe 예시

`Vec::set_len`은 **`pub unsafe fn`**이다. 시그니처와 docs를 그대로 발췌:

```rust
// std::vec::Vec
impl<T> Vec<T> {
    /// Forces the length of the vector to `new_len`.
    ///
    /// # Safety
    ///
    /// - `new_len` must be less than or equal to [`capacity()`].
    /// - The elements at `old_len..new_len` must be initialized.
    pub unsafe fn set_len(&mut self, new_len: usize) {
        self.len = new_len;
    }
}
```

함수 자체는 단 한 줄 — 그저 필드 대입이다. 그러나 `unsafe`인 이유는:

```
호출자가 보증해야 할 불변식:
  1. new_len <= capacity
     → 어기면: Vec의 메모리 영역 밖 인덱스 접근 → buffer overflow
  2. old_len..new_len 영역이 초기화됨
     → 어기면: 미초기화 메모리를 T로 읽음 → UB (특히 Drop 시)

이 두 조건이 깨지면 set_len 자체는 panic하지 않지만,
그 이후 vec[i]에 접근하거나 vec가 drop될 때 UB가 발생한다.
→ "당장은 안 터지지만 나중에 터지는" 폭탄을 심는 행위
→ 그래서 unsafe 표시 + 호출자 책임
```

### 3. Box::into_raw — 소유권을 raw pointer로

```rust
impl<T: ?Sized> Box<T> {
    pub fn into_raw(b: Box<T>) -> *mut T {
        Box::into_raw_with_allocator(b, Global).0
    }
}
```

이 함수는 `unsafe`가 아니다! Box를 받아 raw pointer를 *반환*하는 것은 안전하다. 문제는 그 *반환된 포인터를 어떻게 쓰느냐*:

```rust
let b: Box<i32> = Box::new(42);
let raw: *mut i32 = Box::into_raw(b);

// 여기서 b는 더 이상 유효하지 않음 (소유권 이전)
// raw가 가리키는 메모리를 해제할 책임은 호출자에게 이전됨

// 다시 Box로 복원해서 해제:
let b: Box<i32> = unsafe { Box::from_raw(raw) };
// drop 시 자동 해제

// 만약 from_raw로 복원하지 않으면 → 메모리 누수
// 같은 raw로 from_raw를 두 번 호출하면 → 이중 해제 UB
```

### 4. unsafe fn vs unsafe block — Edition 차이

Rust Edition 2021까지는 `unsafe fn`의 본문 전체가 자동으로 unsafe 블록으로 취급되었다. Edition 2024부터는 *명시적으로* 블록을 열어야 한다.

```rust
// Edition 2021
unsafe fn old_style(p: *const i32) -> i32 {
    *p  // OK — 본문 전체가 unsafe
}

// Edition 2024 (또는 #![warn(unsafe_op_in_unsafe_fn)])
unsafe fn new_style(p: *const i32) -> i32 {
    unsafe { *p }  // 명시적 unsafe 블록 필요
}
```

설계 이유: `unsafe fn`이 너무 길어지면 어떤 줄이 위험한 줄인지 흐려진다. 명시적 블록은 위험 지점을 좁힌다.

### 5. unsafe가 풀지 않는 것 — 실험으로 보기

```rust
fn main() {
    let mut s = String::from("hello");
    unsafe {
        let r1 = &mut s;
        let r2 = &mut s;  // 컴파일 에러!
        println!("{} {}", r1, r2);
    }
}
```

```
error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/main.rs:5:18
  |
4 |         let r1 = &mut s;
  |                  ------ first mutable borrow occurs here
5 |         let r2 = &mut s;
  |                  ^^^^^^ second mutable borrow occurs here
6 |         println!("{} {}", r1, r2);
  |                           -- first borrow later used here
```

`unsafe` 블록 안인데도 빌림 검사기가 그대로 작동한다. unsafe는 *5가지 능력만* 풀어준다는 사실의 직접 증거다.

---

## 💻 실험으로 확인하기

### 실험 1: unsafe가 풀지 않는 것 직접 확인

```rust
// src/bin/unsafe_limits.rs
fn main() {
    let mut v = vec![1, 2, 3];

    // [실험 A] 빌림 검사기는 unsafe 안에서도 작동
    unsafe {
        let r1 = &mut v;
        // let r2 = &mut v;  // E0499 — 주석 해제하면 컴파일 에러
        r1.push(4);
    }

    // [실험 B] 라이프타임도 그대로 검사됨
    let r: &i32;
    unsafe {
        let local = 100;
        // r = &local;  // E0597 — local does not live long enough
    }
    // println!("{}", r);

    // [실험 C] 타입 검사도 그대로
    unsafe {
        // let x: i32 = "hello";  // E0308 — mismatched types
    }

    println!("v = {:?}", v);
}
```

### 실험 2: unsafe가 풀어주는 5가지 능력

```rust
// src/bin/unsafe_powers.rs
static mut COUNTER: u32 = 0;

unsafe fn dangerous_fn() {
    println!("called");
}

union MyUnion {
    i: i32,
    f: f32,
}

unsafe trait MyUnsafeTrait {}

fn main() {
    // 1. raw pointer 역참조
    let x = 42;
    let p: *const i32 = &x;
    unsafe {
        println!("via raw ptr: {}", *p);
    }

    // 2. unsafe fn 호출
    unsafe {
        dangerous_fn();
    }

    // 3. static mut 접근 (Edition 2024부터 더 엄격)
    unsafe {
        COUNTER += 1;
        println!("counter = {}", COUNTER);
    }

    // 4. union 필드 접근
    let u = MyUnion { i: 1065353216 };  // f32 1.0의 비트 패턴
    unsafe {
        println!("as f32: {}", u.f);  // 1.0
    }

    // 5. unsafe trait 구현 — 컴파일 타임 (코드 외)
}

struct MyType;
unsafe impl MyUnsafeTrait for MyType {}
```

### 실험 3: unsafe 블록의 의도된 사용 — get_unchecked

```rust
// src/bin/get_unchecked.rs
use std::time::Instant;

fn sum_checked(v: &[i32]) -> i64 {
    let mut sum = 0i64;
    for i in 0..v.len() {
        sum += v[i] as i64;  // bounds check 매번
    }
    sum
}

fn sum_unchecked(v: &[i32]) -> i64 {
    let mut sum = 0i64;
    let len = v.len();
    for i in 0..len {
        // 불변식: i < len이 루프 조건으로 보장됨
        sum += unsafe { *v.get_unchecked(i) } as i64;
    }
    sum
}

fn main() {
    let v: Vec<i32> = (0..10_000_000).collect();

    let t = Instant::now();
    let s1 = sum_checked(&v);
    println!("checked   : {:?}, sum = {}", t.elapsed(), s1);

    let t = Instant::now();
    let s2 = sum_unchecked(&v);
    println!("unchecked : {:?}, sum = {}", t.elapsed(), s2);
}
// 실제로는 옵티마이저가 bounds check를 제거하는 경우가 많아
// release 빌드에선 거의 차이 없음. 그래서 .iter().sum()이 이김.
```

---

## 📊 측정

### 1. unsafe 블록의 컴파일 결과 — 어셈블리 비교

```rust
// 안전 버전
pub fn first_safe(v: &[i32]) -> Option<i32> {
    v.first().copied()
}

// unsafe 버전 (사전 검사 후)
pub fn first_unsafe(v: &[i32]) -> Option<i32> {
    if v.is_empty() {
        None
    } else {
        Some(unsafe { *v.get_unchecked(0) })
    }
}
```

`cargo asm --rust first_safe`와 `first_unsafe`를 비교하면:

```
first_safe:
    test    rsi, rsi
    je      .LBB0_1
    mov     eax, dword ptr [rdi]
    mov     edx, 1
    ret
.LBB0_1:
    xor     edx, edx
    ret

first_unsafe:
    test    rsi, rsi
    je      .LBB1_1
    mov     eax, dword ptr [rdi]
    mov     edx, 1
    ret
.LBB1_1:
    xor     edx, edx
    ret
```

**완전히 동일하다.** 안전한 코드가 더 느릴 거라는 통념은 종종 옵티마이저에 의해 깨진다.

### 2. unsafe가 실제로 이기는 경우 — 옵티마이저가 못 보는 불변식

```
배경: 옵티마이저가 알 수 없는 사용자 정의 불변식이 있을 때.

예: 사용자가 "이 인덱스는 절대 v.len() 초과 안 함"을 외부에서 보증.
    안전 버전은 매 접근마다 (i < len)을 체크.
    unsafe get_unchecked는 체크 없음.

10M 정수 합산 (M1 Pro, -O3):
  iter().sum::<i32>()          → 12.3 ms  (LLVM이 vectorize)
  for i in 0..v.len()(v[i])    → 12.5 ms  (bounds check 제거됨)
  unsafe { *v.get_unchecked(i) } → 12.4 ms  (동일)

복잡한 인덱싱 패턴 (예: v[indices[i]]):
  bounds check 버전              → 18 ms
  unchecked 버전                 → 14 ms
  (~22% 개선 — 그러나 잘못 쓰면 UB)
```

### 3. unsafe 코드의 비율 — 표준 라이브러리

```
std 내부 unsafe 비율 (대략):
  Vec       — 코드의 ~30%가 unsafe (raw pointer, ptr::write/read)
  Box       — 핵심 메서드 거의 모두
  Arc       — 참조 카운트 원자 조작, Drop 로직
  Mutex     — sys 레이어의 syscall 래핑
  &str      — utf-8 불변식 보증
  HashMap   — SwissTable 구현, raw pointer + SIMD

→ "안전한 Rust"는 사실 "안전 API로 캡슐화된 unsafe Rust"
→ 사용자는 이 캡슐화 덕분에 unsafe를 직접 쓰지 않아도 됨
```

---

## 🤔 트레이드오프

```
unsafe 사용 — 잘 쓰면:
  ✅ FFI (C 라이브러리 호출) — 다른 방법 없음
  ✅ 성능 핫패스 — 옵티마이저가 못 보는 불변식 활용
  ✅ 새 추상화 (자기참조, 락프리 자료구조)
  ✅ 하드웨어 직접 제어 (커널, 임베디드)
  ❌ 잘못 쓰면 UB — 메모리 손상, 보안 취약점

unsafe 회피 — 가능하면:
  ✅ 검토 부담 0
  ✅ Miri/Loom 같은 도구 없이도 안전
  ❌ 일부 추상화는 unsafe 없이 불가능
  ❌ 성능을 위해 가끔은 필요

unsafe를 잘 쓰는 원칙:
  1. 최소 단위로 격리 — 가능한 한 작은 블록
  2. 안전 API로 감싸기 — 외부에 unsafe 노출 X
  3. SAFETY 주석 — 모든 unsafe 블록에 "왜 안전한가" 명시
  4. Miri로 테스트 — UB 검출
  5. 같은 효과를 안전하게 낼 수 있는지 먼저 확인

언어 비교:
  C/C++   : 모든 코드가 사실상 unsafe (검사 없음)
  Java/Go : unsafe 거의 없음 (sun.misc.Unsafe, syscall) — GC가 토대
  Rust    : 기본 안전 + 명시적 unsafe — 양쪽 모두 활용 가능
```

---

## 📌 핵심 정리

```
unsafe는 "검사 끄기"가 아니다
  → 5가지 추가 능력을 켜는 마커
  → 빌림 검사기, 라이프타임, 타입 검사는 그대로 작동

unsafe의 5가지 능력
  1. raw pointer 역참조
  2. unsafe fn 호출
  3. static mut 접근
  4. union 필드 접근
  5. unsafe trait 구현

unsafe는 약속이다
  컴파일러가 검증 못 하는 불변식을
  프로그래머가 책임지고 지킨다는 약속.
  어기면 UB.

표준 라이브러리는 unsafe 위에 만들어졌다
  Vec, Box, Arc, Mutex — 내부에 unsafe 가득.
  사용자에게는 안전 API로 노출.
  "안전 추상화"가 Rust 디자인의 핵심.

unsafe 사용 원칙
  - 최소 단위로 격리
  - 안전 API로 감싸기
  - SAFETY 주석 필수
  - Miri로 UB 테스트

unsafe fn != unsafe block
  unsafe fn  : 호출자가 불변식 보증
  unsafe { } : 본문 안에서 5가지 능력 사용 가능
  Edition 2024 — unsafe fn 본문도 명시적 블록 필요

다음 문서 예고
  Ch7-02 → unsafe의 5가지 능력을 코드로 하나씩
  Ch7-03 → Vec/Box의 내부 unsafe와 안전 API의 불변식
```

---

## 🤔 생각해볼 문제

**Q1.** `unsafe { let mut v = vec![1,2,3]; let r1 = &mut v; let r2 = &mut v; }` 코드가 컴파일에 실패한다. unsafe 블록 안인데 왜 빌림 검사기가 작동하는가? 만약 작동하지 않는다면 어떤 문제가 생길 수 있는가?

**Q2.** `Vec::set_len`은 한 줄짜리 함수(`self.len = new_len`)인데 왜 `unsafe`인가? 컴파일러가 검증 못 하는 불변식 2가지를 정확히 명시하고, 그 불변식이 깨졌을 때 정확히 *언제* UB가 발생하는지 설명하라.

**Q3.** 다음 함수는 안전한가, 아니면 `unsafe`로 표시되어야 하는가? 답을 정당화하고, 만약 unsafe라면 호출자가 보증해야 할 불변식을 적어라.

```rust
pub fn split_at_mut_v2<T>(slice: &mut [T], mid: usize) -> (&mut [T], &mut [T]) {
    let len = slice.len();
    let ptr = slice.as_mut_ptr();
    assert!(mid <= len);
    unsafe {
        (std::slice::from_raw_parts_mut(ptr, mid),
         std::slice::from_raw_parts_mut(ptr.add(mid), len - mid))
    }
}
```

> 💡 **해설**
>
> **Q1.** unsafe 블록 안에서도 빌림 검사기가 작동하는 이유는 "unsafe는 5가지 능력만 풀어준다"는 설계 원칙 때문이다. 만약 unsafe 블록이 빌림 검사를 완전히 끄면 다음과 같은 재앙이 일어난다: (a) Vec에 가변 참조 두 개로 동시에 push하면 둘 다 같은 주소를 새 슬롯이라 믿고 쓰기 → 데이터 손상, (b) Vec이 reallocation 도중 동시에 다른 참조가 접근하면 dangling, (c) 이러한 UB가 unsafe 블록 *밖*까지 전파될 수 있어 "안전한" 코드도 안전 보장을 잃음. Rust의 큰 강점은 "unsafe로 푸는 능력의 범위가 좁다"는 것이다. 만약 unsafe가 모든 검사를 끈다면 C++와 다를 바 없는 사용자 경험이 된다. 빌림 검사기가 그대로 작동하기 때문에, unsafe 블록 안에서도 대부분의 패턴은 안전하게 작성된다. 다만 raw pointer를 쓸 때만 빌림 검사를 *우회*할 수 있고, 이 우회를 통한 동시 가변 별칭은 프로그래머가 책임진다.
>
> **Q2.** `Vec::set_len`이 보증해야 할 두 불변식: (1) `new_len <= self.capacity()` — Vec의 메모리 버퍼는 capacity만큼만 할당되어 있다. set_len으로 len을 capacity를 넘어가게 만들면 이후 v[i]나 iteration이 *할당되지 않은 메모리*를 읽거나 쓴다 → 버퍼 오버플로 UB. (2) `old_len..new_len` 범위의 원소가 모두 초기화되어 있다 — len을 늘리면 Vec은 그 인덱스들이 유효한 T 값이라고 가정한다. 미초기화 메모리를 T로 읽으면 (예: drop 시 T의 destructor가 garbage 비트를 따라가 dangling pointer 역참조) UB. UB가 발생하는 정확한 시점: set_len 호출 자체는 단순 필드 대입이라 panic 안 함. UB는 *나중에* 일어난다 — (a) `vec[i]`로 접근할 때, (b) `for x in &vec` iteration할 때, (c) vec이 scope를 벗어나 Drop::drop이 각 원소의 destructor를 호출할 때. 특히 (c)가 가장 음흉한데, set_len(big)을 호출하고 한참 후 vec drop 시점에 미초기화 메모리에 대해 `ptr::drop_in_place`가 실행되어 random 함수 포인터로 점프하는 보안 취약점이 된다.
>
> **Q3.** 이 함수는 `pub fn`(unsafe 아님)으로 둬도 *안전하다*. 이유는: 시그니처가 `&mut [T]` 하나를 받아서 lifetime이 같은 두 disjoint slice를 반환한다. 빌림 검사기는 컴파일러가 두 반환 슬라이스가 서로 겹치지 않음을 *직접 추론 불가능*하지만, 함수 내부의 `assert!(mid <= len)`이 이를 런타임에 보증하고 `ptr.add(mid)`로 시작점을 분리한다. 호출자가 `unsafe`를 쓸 필요 없이 안전하게 사용 가능 — 실제로 표준 라이브러리의 `<[T]>::split_at_mut`이 이렇게 구현되어 있고 `unsafe`가 아니다. 핵심은 "함수 내부에 unsafe가 있어도 *함수 시그니처가 안전한 사용을 보장*하면 함수 자체는 안전"하다는 것이다. 호출자에게 추가 보증을 요구하지 않는다 — `mid > len`이면 패닉이 일어날 뿐, UB는 없다. 이것이 "안전 추상화"의 정확한 정의이며, 다음 문서에서 깊이 다룬다. 만약 assert! 없이 `ptr.add(mid)`를 그냥 한다면 그땐 `unsafe fn`으로 표시해야 하고, 호출자에게 "mid <= slice.len()" 보증을 요구해야 한다.

---

<div align="center">

**[⬅️ 이전: async 비교](../async-await/06-async-compared.md)** | **[다음: unsafe의 5가지 능력 ➡️](./02-unsafe-five-powers.md)**

</div>

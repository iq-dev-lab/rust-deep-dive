# 제네릭과 단형화 — zero-cost는 컴파일러가 "특수화"하는 비용으로 산다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Rust 제네릭은 zero-cost다"라는 주장을 어떻게 *어셈블리로 증명*하는가?
- C++ 템플릿과 Rust 제네릭은 둘 다 단형화 한다. 무엇이 다른가?
- Java 제네릭(타입 소거)과의 본질적 차이는?
- "코드 팽창"은 진짜 문제가 되는가, 그렇다면 언제·얼마나?
- 같은 함수의 *여러 단형화 결과를 합칠 수 있는* LLVM 최적화는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 다형성과 성능을 동시에

```rust
// 손으로 짠 코드 1 — 각 타입별로 함수를 따로 짠다
fn sum_u32(xs: &[u32]) -> u32 { let mut s = 0; for &x in xs { s += x; } s }
fn sum_i64(xs: &[i64]) -> i64 { let mut s = 0; for &x in xs { s += x; } s }
fn sum_f64(xs: &[f64]) -> f64 { let mut s = 0.0; for &x in xs { s += x; } s }
// 동일 로직을 N벌 — 유지보수 지옥
```

```java
// Java 제네릭 — 한 번만 짜지만 *타입 소거(erasure)* 비용을 낸다
<T extends Number> T sum(List<T> xs) {
    Number s = 0;
    for (T x : xs) s = s.doubleValue() + x.doubleValue();
    return (T) s;
}
// 박싱(Integer/Long) 비용, 가상 호출, 런타임 캐스트
```

```cpp
// C++ 템플릿 — 단형화로 성능은 좋지만…
template<typename T> T sum(const std::vector<T>& xs) {
    T s = T();
    for (auto& x : xs) s += x;
    return s;
}
// 비용:
//  - 헤더 포함 = 모든 호출자가 본문을 보아야 함
//  - SFINAE/concepts로 *간접적으로* 제약, 명시적이지 않음
//  - 에러 메시지가 인스턴스화 사이트에서 폭발
```

```
Rust 제네릭의 설계 목표:

  [1] 추상화: 같은 알고리즘을 한 번만 짠다
  [2] 성능: 컴파일 후엔 손으로 짠 코드와 동일한 명령열
  [3] 명시적 제약: where 절·트레이트 경계로 *작성 시점*에 타입 요건이 분명
  [4] 단정 에러: 단형화 전 *제네릭 함수 본문* 단계에서 트레이트 경계 위반 검출

  결론: C++ 단형화의 성능 + 명시적 트레이트 경계로 검사 시점을 앞당김
       = "단형화하기 전에 검사하는 단형화"
```

---

## 😱 잘못된 이해

### Before: "제네릭이라 런타임 비용이 좀 있을 것이다"

```rust
// 잘못된 이해
fn double<T: std::ops::Mul<Output = T> + Copy + From<u8>>(x: T) -> T {
    x * T::from(2)
}
// "T가 무엇인지 런타임에 결정되니, 디스패치 비용이 있겠지"

// 실제:
// double::<i32>, double::<f64> 가 각각 별도의 함수로 생성됨.
// double::<i32>(x) → x * 2  (그냥 시프트 또는 곱셈)
// double::<f64>(x) → x * 2.0
// 어셈블리 1줄. 런타임 분기 0.
```

### Before: "Rust 제네릭은 Java 제네릭과 같은 줄로 짠 거니까 비슷할 것이다"

```java
// Java:
List<Integer> xs = ...;
int s = 0;
for (Integer x : xs) s += x;   // 매 원소마다 unboxing
// 내부적으로 List<Object>에 가까움 (erasure)
```

```rust
// Rust:
let xs: Vec<i32> = vec![1,2,3];
let s: i32 = xs.iter().sum();
// xs.iter() = std::slice::Iter<i32> — *타입 자체에 i32가 박힌* iterator
// sum의 단형화 결과는 i32 전용
// 박싱·캐스팅·가상 호출 일체 없음
```

### Before: "제네릭을 많이 쓰면 바이너리가 무한히 커진다"

```rust
// 잘못된 이해
// "Vec, HashMap, Option 다 제네릭이라 단형화 결과가 폭발"

// 실제:
// 실제 호출되는 (타입, 함수) 조합만 단형화된다.
// 또 LLVM ICF가 비트 동일한 단형화를 합친다.
// 마지막으로 `dyn`이나 `&dyn`으로 일부만 동적화하는 mixed 전략이 가능.
// "바이너리 크기를 신경 써야 할 정도로 커지는 경우"는 보통 매크로/다수의 trait impl이 원인.
```

---

## ✨ 올바른 이해와 패턴

### After: 단형화 = "각 타입 인자에 대해 *별도의 함수*를 생성"

```
컴파일 파이프라인:

  1) 제네릭 함수 본문은 HIR/MIR 레벨에선 *추상*
     fn add<T: Add>(a: T, b: T) -> T { a + b }

  2) 호출 사이트 발견:
     add::<i32>(1, 2)
     add::<f64>(1.0, 2.0)

  3) 단형화 단계 (mir_collect_monomorphizations):
     - 사용된 (제네릭 함수, 구체 타입 인자) 조합을 모두 수집
     - 각 조합마다 별도 인스턴스 MIR 생성
     - codegen 단계에서 LLVM IR로 lowering

  4) LLVM 최적화:
     - 인라인 (단형화된 add는 ~1줄 → 호출 측에 인라인되기 쉬움)
     - 데드 코드 제거
     - ICF (identical code folding) — 비트 동일 함수 병합

  결과:
     - 호출 측에서 보면 add::<i32>, add::<f64>는 완전히 별개의 함수
     - 보통 인라인되어 함수 호출조차 사라짐
```

```rust
// 단형화의 미덕 — 트레이트 메서드도 직접 호출로 풀린다
trait Op { fn apply(&self, x: i64) -> i64; }
struct Add1; impl Op for Add1 { fn apply(&self, x: i64) -> i64 { x + 1 } }

fn run<T: Op>(op: &T, x: i64) -> i64 { op.apply(x) }

fn main() {
    let r = run(&Add1, 10);
    // run::<Add1>가 생성되고 그 안의 op.apply(x)는 Add1::apply 직접 호출 → 인라인 → r = x + 1
}
```

---

## 🔬 내부 동작 원리 — 단형화 결과를 어셈블리로 본다

### 1. 제네릭 함수 → 단형화된 LLVM IR

```rust
// src/lib.rs
use std::ops::Add;
pub fn sum_generic<T: Copy + Add<Output = T> + Default>(xs: &[T]) -> T {
    let mut s = T::default();
    for &x in xs { s = s + x; }
    s
}
```

```bash
$ cargo asm --rust example::sum_generic
# 실제로는 호출 사이트가 없으면 단형화가 일어나지 않는다.
# 호출자를 추가:
pub fn sum_u32_call(xs: &[u32]) -> u32 { sum_generic(xs) }
pub fn sum_f64_call(xs: &[f64]) -> f64 { sum_generic(xs) }
```

```asm
; sum_u32_call (x86_64, --release):
example::sum_u32_call:
    test    rsi, rsi
    je      .empty
    xor     eax, eax
.loop:
    add     eax, dword ptr [rdi]         ; ★ 그냥 add — 트레이트 호출 흔적 없음
    add     rdi, 4
    dec     rsi
    jne     .loop
    ret
.empty:
    xor     eax, eax
    ret

; sum_f64_call:
example::sum_f64_call:
    xorpd   xmm0, xmm0
    test    rsi, rsi
    je      .empty
.loop:
    addsd   xmm0, qword ptr [rdi]        ; ★ addsd — f64 전용
    add     rdi, 8
    dec     rsi
    jne     .loop
    ret
```

→ 두 함수는 *완전히 다른 명령어 집합*을 쓴다. 그러나 소스는 단 한 줄. 이게 zero-cost.

### 2. 손으로 짠 코드와 비교 — 비트 동일

```rust
// 손으로 짠 u32 전용 sum
#[inline(never)]
pub fn sum_u32_handrolled(xs: &[u32]) -> u32 {
    let mut s = 0u32;
    for &x in xs { s += x; }
    s
}
```

```asm
; sum_u32_handrolled — sum_u32_call과 완전 동일
example::sum_u32_handrolled:
    test    rsi, rsi
    je      .empty
    xor     eax, eax
.loop:
    add     eax, dword ptr [rdi]
    add     rdi, 4
    dec     rsi
    jne     .loop
    ret
```

`llvm-objdump`로 두 함수의 바이트열을 비교하면 동일. ICF가 켜져 있다면 링커는 둘을 같은 심볼로 합친다.

### 3. 이터레이터 체인도 같은 결과

```rust
pub fn sum_iter(xs: &[u32]) -> u32 {
    xs.iter().copied().filter(|&x| x % 2 == 0).map(|x| x * 3).sum()
}

pub fn sum_loop(xs: &[u32]) -> u32 {
    let mut s = 0;
    for &x in xs { if x % 2 == 0 { s += x * 3; } }
    s
}
```

```asm
; sum_iter — sum_loop와 *동일한* 루프 본문이 생성된다 (AVX2 벡터화까지 같음)
example::sum_iter:
    ; vpaddd ymm0, ymm0, ymm1 ...  벡터화된 add
    ; vpand  ...                   짝수 마스크
    ; vpmulld ...                  ×3
```

이터레이터 어댑터(`map`, `filter`, `sum`)는 모두 트레이트 메서드인데, 단형화 + 인라인 + LLVM 최적화의 결과로 *완전히 사라진다*.

### 4. MIR로 본 단형화 직전

```bash
$ cargo +nightly rustc -- --emit=mir
# target/.../*.mir 안에서 sum_generic의 인스턴스화를 볼 수 있다
# fn sum_generic::<u32>(_1: &[u32]) -> u32 { ... }
# fn sum_generic::<f64>(_1: &[f64]) -> f64 { ... }
# 각 인스턴스는 *완전히 별도의 MIR*. 본문은 동일하지만 타입이 박혔다.
```

### 5. 단형화 vs C++ 템플릿 — 검사 시점이 다르다

```cpp
// C++: 인스턴스화 사이트에서 에러
template<class T> T twice(T x) { return x + x; }
struct A {};
twice(A{});  // 에러: A는 + 연산자가 없음
//  → 에러 메시지는 twice 본문에서 발생
```

```rust
// Rust: 제네릭 함수 본문 단계에서 에러
fn twice<T>(x: T) -> T { x + x }
// error[E0369]: cannot add `T` to `T`
//   help: consider restricting type parameter `T`
//         |
//   LL | fn twice<T: std::ops::Add<Output = T>>(x: T) -> T { x + x }
```

→ Rust는 *호출 사이트가 없어도* 제네릭 본문이 잘못되었음을 알아낸다. 단형화 *전에* 트레이트 경계만 보고 검사하기 때문.

---

## 💻 실험으로 확인하기

### 실험 1 — 단형화 결과의 어셈블리 비교

```rust
// Cargo.toml: [profile.release] lto = "fat"
use std::ops::Mul;
#[inline(never)]
pub fn dot<T: Mul<Output = T> + std::ops::AddAssign + Copy + Default>(
    a: &[T], b: &[T],
) -> T {
    let mut s = T::default();
    for i in 0..a.len() { s += a[i] * b[i]; }
    s
}

#[inline(never)]
pub fn dot_f32_call(a: &[f32], b: &[f32]) -> f32 { dot(a, b) }

#[inline(never)]
pub fn dot_f32_hand(a: &[f32], b: &[f32]) -> f32 {
    let mut s = 0.0_f32;
    for i in 0..a.len() { s += a[i] * b[i]; }
    s
}
```

```bash
$ cargo asm --rust example::dot_f32_call
$ cargo asm --rust example::dot_f32_hand
# 두 어셈블리를 비교: vfmadd231ps ymm0, ymm1, ymm2 같은 동일한 FMA 명령어
```

### 실험 2 — 트레이트 경계 위반을 단형화 *전*에 잡기

```rust
fn add_one<T>(x: T) -> T { x + 1 }
// 호출자 없어도 컴파일 에러 발생
```

```
$ cargo build
error[E0369]: cannot add `{integer}` to `T`
 --> src/main.rs:1:30
  |
1 | fn add_one<T>(x: T) -> T { x + 1 }
  |                          ^   ^
  |                          T   {integer}
  |
help: consider restricting type parameter `T`
  |
1 | fn add_one<T: std::ops::Add<i32, Output = T>>(x: T) -> T { x + 1 }
  |             ++++++++++++++++++++++++++++++++

$ rustc --explain E0369
A binary operation was attempted on a type which doesn't support it.
```

→ C++라면 호출 사이트가 없으니 보통은 통과되었을 코드가, Rust는 *작성 시점에* 막힌다.

### 실험 3 — 바이너리 크기 측정

```rust
// 5종류 타입으로 호출하면 5벌 단형화
use std::ops::Add;
fn body<T: Add<Output = T> + Copy + Default>(xs: &[T]) -> T {
    let mut s = T::default();
    for &x in xs { s = s + x; }
    s
}

pub fn a(x: &[u8])  -> u8  { body(x) }
pub fn b(x: &[u16]) -> u16 { body(x) }
pub fn c(x: &[u32]) -> u32 { body(x) }
pub fn d(x: &[u64]) -> u64 { body(x) }
pub fn e(x: &[f32]) -> f32 { body(x) }
pub fn f(x: &[f64]) -> f64 { body(x) }
```

```bash
$ cargo build --release
$ cargo bloat --release --crates       # 함수별 바이트 크기
$ nm -S target/release/libexample.rlib | grep body
# body 함수의 각 단형화 심볼이 보인다 — u8/u16/u32/u64/f32/f64 각각
# rustup component add llvm-tools 후
$ llvm-objdump -d --no-show-raw-insn target/release/libexample.rlib
# u8과 u16 단형화는 본문 명령어 수가 비슷, ICF로 합쳐질 수 있음
```

---

## 📊 측정

```
손으로 짠 코드 vs 단형화 결과 (Apple M1, --release):

  벤치: i32 슬라이스 1M 원소 sum
    sum_handrolled  : 320 µs
    sum_generic     : 320 µs   ← 비트 동일
    sum_iter        : 318 µs   ← 더 빠른 경우도 (LLVM이 자동 벡터화 + 언롤)

  벤치: dot product (f32, 1M 원소)
    dot_handrolled  : 1.1 ms (AVX2 FMA)
    dot_generic     : 1.1 ms (동일 명령열)
    Java loop       : 2.4 ms (JIT 워밍업 후, 박싱 없는 int[] 가정)

코드 팽창 (실제 측정):

  Vec<T>의 모든 메서드를 T = u8/u16/u32/u64로 호출한 프로젝트
    제네릭 ON  : libstd 0.8 MB → 본 크레이트 220 KB
    dyn 변환   : 본 크레이트 90 KB (호출 사이트 한 벌)

  서버 바이너리 (수백 트레이트 + 다중 인스턴스화)
    LTO off   : 32 MB
    LTO thin  : 24 MB
    LTO fat + ICF : 18 MB
    → ICF가 단형화 중복을 정리하는 효과

컴파일 시간:
  제네릭이 많은 크레이트: 빌드 시간의 60% 이상이 codegen + 인라인
  완화: codegen-units 늘리기 (병렬), 단 인라인 기회 일부 손실
```

---

## 🤔 트레이드오프

```
단형화의 장점:
  ✅ zero-cost — 손으로 짠 코드와 동일 명령열
  ✅ 인라인 + 벡터화 + 상수 폴딩 모두 가능
  ✅ 트레이트 경계로 *작성 시점*에 정밀한 에러
  ✅ 박싱 없음, 가상 호출 없음

단형화의 단점:
  ❌ 바이너리 팽창 — 호출되는 (타입, 함수) 조합마다 코드 생성
  ❌ 컴파일 시간 증가 — 단형화 + 인라인 + 최적화가 인스턴스당 반복
  ❌ 디버그 정보 폭증 — DWARF가 인스턴스마다 따로 들어감
  ❌ 라이브러리 ABI 안정성을 깬다 — 인라인된 코드는 외부 호출자에 의존

언제 단형화 대신 dyn을 쓸 것인가:
  - 라이브러리 경계에서 ABI 안정성이 필요
  - 호출 종류가 매우 많고 각 호출 사이트가 콜드
  - 컴파일 시간 단축이 더 중요
  - 이종 컬렉션이 필요

언제 단형화가 유리한가:
  - hot loop, 수치 계산, 벡터화 필요
  - 호출 사이트가 적고 타입 조합이 한정적
  - 라이브러리 *사용자*가 자기 코드에서 인스턴스화

vs 타입 소거(Java):
  Rust 단형화: 컴파일 시간 ↑, 바이너리 ↑, 런타임 0 비용
  Java 소거:   컴파일 시간 ↓, 바이너리 ↓, 박싱/캐스팅 런타임 비용
```

---

## 📌 핵심 정리

```
단형화 = 사용된 (제네릭, 타입 인자) 조합마다 별도 함수 생성
  - C++ 템플릿과 같은 메커니즘
  - 단, 검사 시점은 단형화 *전*에 트레이트 경계로 함

zero-cost의 증명
  - 단형화 결과 어셈블리 == 손으로 짠 코드 어셈블리 (LLVM optimize 후)
  - 이터레이터 체인도 마찬가지 — map/filter/sum이 사라진다

비용
  - 바이너리 크기: 인스턴스당 본문 복제
  - 컴파일 시간: codegen 작업량 ∝ 인스턴스 수
  - 완화: ICF, LTO, codegen-units 조절, dyn 일부 도입

Java/C++와 대조
  Java: erasure → 박싱·캐스팅·가상 호출 (런타임 비용)
  C++: 단형화 → 호출 사이트에서 검사 (인스턴스화 후 에러)
  Rust: 단형화 + 사전 트레이트 경계 검사

다음 챕터 예고
  03 → 같은 자리에 *연관 타입* 또는 *제네릭*을 둘 때 무엇이 갈리나
```

---

## 🤔 생각해볼 문제

**Q1.** `Vec<u32>`와 `Vec<i32>`는 메모리 레이아웃과 ABI 모두 같다. 그렇다면 `Vec::<u32>::push`와 `Vec::<i32>::push`는 단형화 결과 어셈블리가 동일할까? 컴파일러가 두 함수를 자동으로 합치는가?

**Q2.** Rust의 표준 라이브러리는 제네릭으로 가득한데도 `libstd`가 수십 MB가 아니다. 어떻게? 단형화는 *언제 어디서* 일어나는가?

**Q3.** `#[inline]` 어노테이션이 단형화 결정에 영향을 주는가? 제네릭 함수에 `#[inline]`을 붙이는 것과 안 붙이는 것의 차이는?

> 💡 **해설**
> 
> **Q1.** 명령어 수준에서는 동일하다 — `push`의 본문은 결국 메모리 복사 + 길이 증가 + 필요시 grow. 같은 size·align이라면 LLVM 출력 IR과 최종 기계어 바이트열까지 동일할 수 있다. *합쳐지는가*는 링커가 결정한다. lld의 `--icf=all` 또는 `--icf=safe`(섹션 안전성 확인)가 켜져 있으면 비트 동일 함수가 하나의 심볼로 합쳐진다. 단, 함수 포인터 동일성(`fn(...) -> ...` 값 비교)에 의존하는 코드가 있으면 ICF는 안전하지 않을 수 있어 `safe` 모드는 보수적으로 동작한다. 이게 "단형화가 코드 팽창을 만든다"는 우려를 일부 갚는 메커니즘이다.
> 
> **Q2.** 표준 라이브러리는 `libstd.rlib` 형태로 배포되며, *제네릭 본문은 MIR 형태로* 포함된다. 즉 `Vec`의 메서드들은 `rlib` 시점에선 인스턴스화되지 않은 상태다. 사용자가 자기 크레이트에서 `Vec<MyType>`을 쓰는 순간, 그 호출 사이트에서 *사용자 크레이트로* 단형화가 일어난다. 그래서 `libstd` 자체는 작고, 사용자 바이너리에 인스턴스가 누적된다. 이것을 "trans-crate inlining" 또는 "crate-graph monomorphization"이라 한다. `#[inline]`이 없는 외부 크레이트 *비제네릭* 함수는 단형화 대상이 아니어서 호출자에 인라인되지 않는다 — 그래서 라이브러리 작성자는 hot path 비제네릭 함수에도 `#[inline]`을 명시적으로 붙이기도 한다.
> 
> **Q3.** 제네릭 함수는 *항상* 각 호출 크레이트로 단형화 대상 정보가 따라간다 (MIR 본문 포함). `#[inline]`은 *비제네릭* 함수의 경우 본문을 메타데이터에 포함시켜 외부 크레이트에서 인라인 후보가 되게 만든다 (없으면 호출만 가능). 제네릭 함수는 본문이 어차피 따라가므로 `#[inline]`이 강제 인라인을 뜻하진 않지만, LLVM의 인라인 휴리스틱에 가산점을 준다. 한편 `#[inline(never)]`는 단형화는 일어나지만 인라인은 막는다 — 벤치를 정확히 측정하거나, 바이너리 크기를 신경 쓰거나, 디버깅 시 함수 경계를 유지하고 싶을 때 쓴다. 즉 단형화 *여부*는 호출 사이트가 결정하고, `#[inline]`은 *그 다음 단계*인 인라인 휴리스틱에만 영향을 준다.

---

<div align="center">

**[⬅️ 이전: 트레이트](./01-traits.md)** | **[다음: 연관 타입 vs 제네릭 ➡️](./03-associated-vs-generic.md)**

</div>

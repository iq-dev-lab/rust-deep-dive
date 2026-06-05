# 트레이트 — 인터페이스 + α, 정적/동적 디스패치의 양면

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "트레이트는 인터페이스다" 라는 설명이 왜 절반만 맞는가?
- 같은 트레이트가 *제네릭으로 쓰일 때*와 *`dyn`으로 쓰일 때* 컴파일러는 완전히 다른 코드를 생성한다 — 어떻게 다른가?
- `impl Trait`, `T: Trait`, `Box<dyn Trait>` 셋은 시그니처가 비슷한데 *어셈블리 레벨에서* 어떻게 갈리는가?
- vtable은 정확히 어디에, 무엇이 들어 있고, 호출 비용은 얼마인가?
- Java의 `interface`, C++의 `virtual`, Go의 `interface`와 비교해 *Rust 트레이트만의 강점*은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: "다형성"의 비용은 누가 내는가

```rust
// 문제 상황 — 같은 이름의 함수를 여러 타입에 적용하고 싶다
fn area_of_circle(r: f64) -> f64 { 3.14 * r * r }
fn area_of_square(s: f64) -> f64 { s * s }
fn area_of_triangle(b: f64, h: f64) -> f64 { 0.5 * b * h }

// 호출 측은 타입마다 다른 함수 이름을 외워야 한다.
// 동일한 컬렉션에 섞어 담을 수도 없다.
```

```java
// Java 식 해법 — interface + invokevirtual (런타임 가상 호출)
interface Shape { double area(); }
class Circle implements Shape { ... }
class Square implements Shape { ... }

double sum(List<Shape> shapes) {
    double s = 0;
    for (Shape sh : shapes) s += sh.area();  // 매 호출 vtable 조회
    return s;
}
// 모든 호출이 항상 동적 디스패치 — JIT의 monomorphic/inline cache 없으면 비용 부담
```

```cpp
// C++ 식 해법 — 둘 다 가능하지만 문법이 분리되어 있다
class Shape { virtual double area() = 0; };   // 가상함수 → vtable
template<typename T> double area(T t);         // 템플릿 → monomorphize

// 그러나 둘은 호환되지 않고, "이 함수는 둘 다 받겠다"가 어렵다
```

```
Rust가 풀어야 했던 설계 문제:

  [1] 정적 다형성 (제네릭/단형화)과
  [2] 동적 다형성 (vtable 디스패치)을
  하나의 추상화(트레이트)로 통합하면서,
  zero-cost가 필요한 자리에선 [1]이,
  이종 컬렉션이 필요한 자리에선 [2]가
  *호출 측 선택만으로* 결정되게 한다.

  결정 시점:
    impl Trait / T: Trait   → 단형화 (호출 측 타입이 컴파일 타임에 확정)
    dyn Trait                → vtable 디스패치 (타입이 런타임에 결정)

  비용:
    [1] 직접 호출 + inline 가능 → 0
    [2] indirect call + inline 불가 → ~1~2 cycle + 캐시 미스
```

---

## 😱 잘못된 이해 (흔한 오해)

### Before: "트레이트는 그냥 Rust의 인터페이스다"

```rust
// 잘못된 이해
// "Java interface 또는 TypeScript interface와 같은 것"
// "메서드 시그니처의 집합을 정의하고 타입이 implements 하는 것"

// 실제:
// 트레이트는 인터페이스의 부분집합이 아니라 *상위집합*이다.
//   - 기본 메서드 구현 (default method) 보유
//   - 연관 타입 (associated type)
//   - 연관 상수 (associated const)
//   - 트레이트 상속 (supertrait)
//   - 자동 파생 (#[derive]) 메커니즘
//   - 객체 안전성에 따라 *런타임 디스패치 가능 여부*가 갈림
//   - orphan rule에 의해 *어디서 구현할 수 있는지* 컴파일러가 검증
// 그리고 결정적으로:
//   같은 트레이트가 정적/동적 디스패치 둘 다로 쓰일 수 있다.
```

### Before: "dyn Trait를 쓰면 느려진다, 무조건 제네릭이 빠르다"

```rust
// 잘못된 이해
// "성능 = 항상 제네릭. dyn은 자바스러운 거라서 느림"

// 실제:
// dyn 호출 1회 비용 ≈ indirect call 한 번 (수 사이클)
// 제네릭은 *코드 팽창*과 *컴파일 시간 증가*를 댓가로 그 비용을 소거
// 호출이 매우 자주 일어나는 hot path → 제네릭이 유리
// 호출 빈도가 낮고 타입 종류가 많은 콜드 path → dyn이 유리 (바이너리 크기·컴파일 시간)
// "무조건 빠른 쪽"은 없다. *어디서* 비용을 내고 *어디서* 거두느냐의 선택.
```

### Before: "트레이트는 Self를 메서드에 마음대로 쓸 수 있다"

```rust
// 잘못된 이해
trait Cloneable {
    fn make_copy(&self) -> Self;
}

fn take(x: Box<dyn Cloneable>) { /* ... */ }
// "그냥 잘 되겠지"

// 실제 — E0038:
// error[E0038]: the trait `Cloneable` cannot be made into an object
//   note: ... method `make_copy` references the `Self` type in its return type
//
// → 객체 안전성(object safety) 위반.
// 반환 타입 Self는 호출 시점에 *어떤 구체 타입을 만들지* 컴파일러가 결정할 수 없다.
// 트레이트가 *모두* dyn으로 쓰일 수 있는 건 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: 트레이트 = "타입이 만족하는 계약 + 디스패치 결정 권한"

```
트레이트의 두 얼굴:

  [정적 디스패치 — Static Dispatch]
    fn area<T: Shape>(s: &T) -> f64 { s.area() }
    호출마다 T가 컴파일 타임에 확정 → 각 타입별로 *별도 함수가 생성됨* (단형화)
    호출은 일반 함수 호출 — 인라인 가능, 비용 0
    트레이드오프: 바이너리 팽창

  [동적 디스패치 — Dynamic Dispatch]
    fn area(s: &dyn Shape) -> f64 { s.area() }
    s는 fat pointer = (data_ptr, vtable_ptr)
    호출은 vtable에서 함수 포인터를 fetch → indirect call
    트레이드오프: 호출 비용 + 인라인 불가, 바이너리 한 번만 생성
```

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> &'static str { "shape" }   // 기본 메서드
}

struct Circle { r: f64 }
struct Square { s: f64 }

impl Shape for Circle {
    fn area(&self) -> f64 { 3.14 * self.r * self.r }
    fn name(&self) -> &'static str { "circle" }
}
impl Shape for Square {
    fn area(&self) -> f64 { self.s * self.s }
}

// [A] 정적 — Circle 전용, Square 전용 두 벌이 만들어진다
fn print_area_static<T: Shape>(t: &T) {
    println!("{} = {}", t.name(), t.area());
}

// [B] 동적 — 한 벌만 만들어지고 호출은 vtable 거침
fn print_area_dynamic(t: &dyn Shape) {
    println!("{} = {}", t.name(), t.area());
}

// [C] impl Trait — 정적의 단축 표기 (반환 위치에선 "익명의 단일 타입")
fn make_shape() -> impl Shape { Circle { r: 1.0 } }
```

---

## 🔬 내부 동작 원리 — 같은 트레이트, 두 가지 코드 생성

### 1. 정적 디스패치: 단형화로 *완전히 다른 함수*가 만들어진다

```
원본:
  fn print_area_static<T: Shape>(t: &T) { ... t.area() ... }

호출:
  print_area_static(&Circle { r: 1.0 });
  print_area_static(&Square { s: 2.0 });

컴파일러가 생성하는 것 (개념):

  fn print_area_static__Circle(t: &Circle) {
      // t.area() → Circle::area로 직접 호출, 인라인 가능
      let a = 3.14 * t.r * t.r;
      println!("{} = {}", "circle", a);
  }
  fn print_area_static__Square(t: &Square) {
      let a = t.s * t.s;
      println!("{} = {}", "shape", a);
  }

→ 함수 2개. 각 함수 안의 area() 호출은 *direct call* (또는 인라인됨).
→ 어셈블리: callq Circle::area  (또는 곱셈이 그 자리에 인라인)
```

### 2. 동적 디스패치: 한 벌의 함수 + fat pointer

```
&dyn Shape 의 메모리 표현 — fat pointer:

  ┌──────────────────────────┐
  │   data_ptr  (8 bytes)    │  → &Circle 또는 &Square 실제 데이터
  ├──────────────────────────┤
  │   vtable_ptr (8 bytes)   │  → 정적 영역의 vtable
  └──────────────────────────┘
       ↓
  vtable for Shape (Circle용):
  ┌──────────────────────────┐
  │ drop_in_place(*mut())    │  ← 자동 해제용 (Box<dyn Shape> 등)
  ├──────────────────────────┤
  │ size:  usize             │  ← 16 (Circle 크기)
  ├──────────────────────────┤
  │ align: usize             │  ← 8
  ├──────────────────────────┤
  │ Shape::area  fn ptr      │  → Circle::area
  ├──────────────────────────┤
  │ Shape::name  fn ptr      │  → Circle::name
  └──────────────────────────┘

호출:
  t.area()
  →  mov   rax, [rdi+8]      ; vtable 포인터 로드
     call  [rax+24]           ; vtable의 area 슬롯 indirect call
```

### 3. 어셈블리 비교 (godbolt, rustc 1.78, -C opt-level=3)

```asm
; [정적] print_area_static::<Circle>(&Circle{ r: 2.0 })
example::print_area_static:
    movsd   xmm0, qword ptr [rip + .L__circle_r]   ; r 로드
    mulsd   xmm0, xmm0                              ; r*r
    mulsd   xmm0, qword ptr [rip + .L__3_14]        ; *3.14
    ; ... println 직접 호출 ...
    ; ★ Shape::area 호출 흔적 없음 — 산술이 그 자리에 인라인됨

; [동적] print_area_dynamic(&dyn Shape)
example::print_area_dynamic:
    mov     rax, qword ptr [rdi + 8]   ; vtable 포인터 로드
    mov     rcx, qword ptr [rax + 24]  ; area 슬롯 로드
    call    rcx                        ; ★ indirect call — 인라인 불가
    ; ... println ...
```

### 4. `impl Trait`, `T: Trait`, `dyn Trait` — 시점별 차이

```
fn f1<T: Shape>(t: T)          → 단형화 (각 T마다 별도 함수)
fn f2(t: impl Shape)           → 위와 동일 (문법 사탕)
fn f3(t: &dyn Shape)           → 단일 함수 + vtable 호출

fn g1<T: Shape>() -> T         → 호출자가 T 결정 (제네릭 반환)
fn g2() -> impl Shape          → 함수 작성자가 단일 타입 결정 (외부엔 익명)
fn g3() -> Box<dyn Shape>      → 런타임 결정 가능 (조건 분기로 다른 타입 반환 OK)
```

---

## 💻 실험으로 확인하기

### 실험 1 — 객체 안전성 위반을 컴파일러에게 직접 듣기

```rust
trait Cloneable {
    fn make_copy(&self) -> Self;   // ★ Self를 반환
}

struct A;
impl Cloneable for A {
    fn make_copy(&self) -> Self { A }
}

fn main() {
    let x: Box<dyn Cloneable> = Box::new(A);   // ← 컴파일 에러
}
```

```
$ cargo build
error[E0038]: the trait `Cloneable` cannot be made into an object
 --> src/main.rs:8:9
  |
8 |     let x: Box<dyn Cloneable> = Box::new(A);
  |            ^^^^^^^^^^^^^^^^^^ `Cloneable` cannot be made into an object
  |
note: for a trait to be "object safe" it needs to allow building a vtable
      to allow the call to be resolvable dynamically;
      for more information visit
      <https://doc.rust-lang.org/reference/items/traits.html#object-safety>
  = note: method `make_copy` references the `Self` type in its return type

$ rustc --explain E0038
You tried to use a trait as a type, but the trait is not object-safe.
A trait is object-safe if it doesn't have any associated functions that
don't use `&self`, doesn't return `Self`, and doesn't have generic
parameters in its methods.
```

→ 해결: `where Self: Sized`로 그 메서드만 객체에서 제외하거나, 반환을 `Box<dyn Cloneable>`로 바꾼다.

### 실험 2 — 정적 vs 동적, 어셈블리 길이 측정

```rust
// src/lib.rs
pub trait Op { fn apply(&self, x: u64) -> u64; }
pub struct AddOne; pub struct MulTwo;
impl Op for AddOne { fn apply(&self, x: u64) -> u64 { x + 1 } }
impl Op for MulTwo { fn apply(&self, x: u64) -> u64 { x * 2 } }

#[inline(never)]
pub fn sum_static<T: Op>(op: &T, xs: &[u64]) -> u64 {
    xs.iter().map(|&x| op.apply(x)).sum()
}

#[inline(never)]
pub fn sum_dynamic(op: &dyn Op, xs: &[u64]) -> u64 {
    xs.iter().map(|&x| op.apply(x)).sum()
}
```

```bash
$ cargo asm --rust --lib example::sum_static
# AddOne 버전과 MulTwo 버전 — 각각 별도 심볼이 생성된다
# 루프 안에는 add 또는 shl만 보인다 (apply 호출 흔적 없음, 완전 인라인)

$ cargo asm --rust --lib example::sum_dynamic
# 단일 심볼. 루프 안에 call qword ptr [rdi + 24] 가 보인다.
# 매 반복마다 vtable indirect call → 인라인 불가
```

### 실험 3 — 같은 자리에서 정적/동적 토글

```rust
trait Greet { fn hi(&self); }
struct En; struct Ko;
impl Greet for En { fn hi(&self) { println!("hi"); } }
impl Greet for Ko { fn hi(&self) { println!("안녕"); } }

fn run_static<T: Greet>(g: &T)    { g.hi(); }
fn run_dyn(g: &dyn Greet)         { g.hi(); }

fn main() {
    let e = En; let k = Ko;

    // 정적 — 컴파일 타임에 두 함수가 만들어진다
    run_static(&e);
    run_static(&k);

    // 동적 — 런타임에 어느 타입을 줄지 결정 가능
    let chosen: &dyn Greet = if std::env::args().len() > 1 { &e } else { &k };
    run_dyn(chosen);
}
```

`cargo bloat --release`로 바이너리를 보면 `run_static::En`, `run_static::Ko` 두 심볼이 모두 등장하지만, `run_dyn`은 단일 심볼이다.

---

## 📊 측정

```
호출 1회 비용 (Apple M1, rustc 1.78, --release, criterion 10M iter):

  직접 호출 (인라인됨)           : ~0.3 ns   (산술이 그 자리에 펼쳐짐)
  제네릭 호출 (단형화)           : ~0.3 ns   (위와 어셈블리 동일)
  dyn 호출 (vtable indirect)     : ~1.2 ns   (1차 indirect call + 캐시 적중)
  dyn 호출 (vtable, 캐시 미스)   : ~5~10 ns (분기 예측 실패 시 더 큼)

  Java interface (HotSpot JIT, 인라인 캐시 적중 시) : ~0.5~2 ns
  C++ virtual                                       : ~1~2 ns
  Go interface method call                          : ~1.5~3 ns

바이너리 크기 (sum 함수 + 5종류 Op):
  제네릭 (T:Op, 5번 인스턴스화) : sum 함수 본문 ×5 = ~수십 KB까지 가능
  dyn 디스패치                  : sum 함수 본문 ×1 + vtable 5개 (각 ~40B)
  → 호출 종류가 많을수록 dyn이 *바이너리는* 작다

루프 안에서의 차이 (1억 회 .apply 호출):
  정적: 70 ms   (벡터화 + 인라인)
  동적: 320 ms  (vtable lookup + indirect call이 매 반복)
  → hot loop에선 4~5배 차이가 흔하다
```

---

## 🤔 트레이드오프

```
정적 디스패치 (제네릭) 채택:
  ✅ zero-cost — 어셈블리 레벨에서 추상화 비용 0
  ✅ 인라인·벡터화 가능
  ✅ 호출 비용 측정 자체가 의미 없을 만큼 작음
  ❌ 코드 팽창 (Circle용·Square용 함수가 따로 생성)
  ❌ 컴파일 시간 증가
  ❌ 동적으로 "이번엔 Circle, 다음엔 Square"는 불가
  ❌ 이종 컬렉션 Vec<T: Shape>는 한 종류 T만 들어감

동적 디스패치 (dyn Trait) 채택:
  ✅ 이종 컬렉션 Vec<Box<dyn Shape>> 가능
  ✅ 단일 함수 본문 → 바이너리 작음, 컴파일 빠름
  ✅ 라이브러리 ABI 안정성에 유리
  ❌ 매 호출 vtable lookup + indirect call
  ❌ 인라인 불가 → 벡터화 기회 상실
  ❌ 객체 안전성 제약 — Self 반환, 제네릭 메서드 불가
  ❌ 트레이트 객체는 fat pointer라 size_of::<&dyn T> = 16

어디서 무엇을 쓸지:
  hot path / 수치 계산 / 단일 호출 사이트   → 제네릭
  플러그인 / GUI 컴포넌트 / 콜백 리스트     → dyn
  API 경계 (ABI 안정성, 컴파일 시간 분리)   → dyn
  표준 라이브러리 트레이트 (Iterator 등)    → 제네릭이 기본, 필요시 dyn 가능
```

---

## 📌 핵심 정리

```
트레이트는 인터페이스의 상위집합
  - 메서드 시그니처 + 기본 구현 + 연관 타입/상수 + 슈퍼트레이트
  - 정적/동적 디스패치 *둘 다* 동일 정의에서 가능
  - 객체 안전 규칙을 만족할 때만 dyn 사용 가능

정적 vs 동적 — 결정은 *호출 측*에서
  T: Trait, impl Trait     → 단형화 (각 타입별 코드 생성)
  &dyn Trait, Box<dyn T>   → vtable indirect call

fat pointer = (data ptr, vtable ptr)
  - size_of::<&dyn T> = 16 (64bit), size_of::<&T> = 8
  - vtable: drop_in_place + size + align + 메서드 포인터들

비용
  정적: 0 (인라인 가능) — 바이너리 팽창과 트레이드
  동적: indirect call 한 번 — hot loop에서 측정 가능

다음 챕터 예고
  02 → 단형화가 정확히 어떻게 zero-cost를 *증명*하는가 (어셈블리)
  03 → 연관 타입 vs 제네릭 — 같아 보이는데 왜 갈리나
  04 → 객체 안전 규칙 전체와 fat pointer 해부
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 `fn run<T: Trait>(t: T)`를 100가지 타입으로 호출하면 바이너리에는 함수가 100벌 생성된다. 그러나 어떤 경우엔 LLVM이 *합쳐버리기도* 한다. 어떤 조건에서, 어떤 메커니즘으로?

**Q2.** `Box<dyn Trait>`은 두 개의 포인터를 가진다. 그런데 `Box<dyn Trait + Send + Sync>`처럼 다중 트레이트로 만들 때, vtable은 왜 *여전히 하나*만 있는가? 다중 vtable이 안 되는 이유는?

**Q3.** Java의 `interface` 호출은 매번 vtable을 거치지만, 실제 벤치에선 Rust의 `dyn Trait` 호출만큼 또는 더 빠를 때가 있다. 어떻게 가능한가?

> 💡 **해설**
> 
> **Q1.** LLVM의 **identical code folding (ICF)** 옵션 (`-C link-arg=-Wl,--icf=safe` 또는 lld의 `--icf=all`)이 켜져 있고, 단형화된 함수들의 *기계어 바이트열이 비트 단위로 동일*하면 링커가 하나의 심볼로 합친다. 예컨대 `T`가 메서드를 호출하지 않고 단지 `size_of::<T>()`만 쓰며 그 값이 같은 두 타입(`u64`와 `i64`)이면 합쳐질 수 있다. 또 `T`가 트레이트 메서드를 호출하더라도 그 메서드 본문이 *정확히 같은 명령열*로 인라인되면 합쳐진다. 합쳐지지 않는 가장 흔한 이유는 호출되는 구체 메서드의 코드가 달라서다. ICF는 zero-cost의 "코드 팽창" 단점을 부분적으로 갚아준다.
> 
> **Q2.** `dyn Trait + Send + Sync` 같은 marker trait의 추가는 *vtable 자체를 바꾸지 않는다*. `Send`와 `Sync`는 메서드가 없는 marker trait이므로 vtable에 추가될 슬롯이 없다. 컴파일러는 단지 "이 타입이 그 marker도 만족한다"는 *타입 수준의 사실*만 추적한다. 다중 vtable이 일반적으로 안 되는 진짜 이유는 fat pointer가 *vtable 포인터 슬롯 하나*만 가지기 때문이고, 두 트레이트 메서드의 vtable을 동시에 가리키려면 fat pointer가 더 두꺼워져야(예: `(data, vtbl_A, vtbl_B)`) 한다. Rust는 단순성과 ABI 안정성을 위해 단일 vtable을 채택했다. 그래서 `Box<dyn TraitA + TraitB>`는 *제한적으로만* 허용된다(주로 자동 트레이트만).
> 
> **Q3.** HotSpot은 호출 사이트마다 **inline cache (IC)**를 둔다. 첫 호출에서 실제 타깃 클래스를 기록해두고, 다음 호출에서 타입이 같으면 *vtable 조회 없이 직접 호출*로 점프한다. 이게 monomorphic IC다. 더 나아가 JIT은 hot한 monomorphic IC를 *인라인*하기까지 한다. 결과적으로 "이 콜 사이트는 늘 한 가지 구체 타입"인 경우 Java의 가상 호출 비용은 Rust의 직접 호출과 같아질 수 있다. Rust의 `dyn`은 *항상* indirect call이고, 컴파일러가 호출 사이트별 프로파일을 모으지 않으므로 이런 최적화가 없다. 대신 Rust는 *컴파일 타임 단형화*로 그 이상을 얻을 수 있다 — 호출 측이 `T: Trait`을 선택하기만 하면. "어느 시점에 다형성을 풀 것인가"의 철학 차이다.

---

<div align="center">

**[⬅️ 이전: 어려운 케이스 (self-ref와 Pin)](../lifetimes/05-self-referential-and-pin.md)** | **[다음: 제네릭과 단형화 ➡️](./02-monomorphization.md)**

</div>

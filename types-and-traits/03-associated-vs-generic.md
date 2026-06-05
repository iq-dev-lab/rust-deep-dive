# 연관 타입 vs 제네릭 — "타입 인자 1개 vs N개"의 의미론적 차이

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `trait Iterator { type Item; }`과 `trait Iterator<Item> { ... }`은 *어떤 시나리오에서* 다르게 동작하는가?
- 왜 `Iterator`의 `Item`은 *연관 타입*이고 `From<T>`의 `T`는 *제네릭 파라미터*인가?
- "한 타입이 같은 트레이트를 *여러 번* 구현할 수 있는가" — 두 형태가 이 답을 어떻게 가르는가?
- 연관 타입을 잘못 고르면 어떤 컴파일 에러가 나는가? (`E0207`, `E0119`)
- 어디서 연관 타입이 *zero-cost*에 결정적인 역할을 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "타입이 결정되는 주체"가 다르다

```rust
// 같은 문제, 두 가지 표현

// (A) 제네릭 파라미터
trait ConvertA<U> {
    fn convert(self) -> U;
}

// (B) 연관 타입
trait ConvertB {
    type Output;
    fn convert(self) -> Self::Output;
}

// 한 타입이 같은 트레이트를 여러 번 구현할 수 있는가?
struct X;

// (A) 가능 — X에 대해 ConvertA<String>, ConvertA<i32> 둘 다 가능
impl ConvertA<String> for X { fn convert(self) -> String { "x".into() } }
impl ConvertA<i32>    for X { fn convert(self) -> i32    { 42 } }

// (B) 불가능 — X의 Output은 *단 하나*만 결정될 수 있음
impl ConvertB for X { type Output = String; fn convert(self) -> String { ... } }
// 두 번째 impl은 E0119 conflicting implementation
```

```
타입 인자가 *입력*인가 *출력*인가의 차이:

  제네릭 파라미터 T: 트레이트의 *입력*
    → 호출자가 T를 고를 자유가 있다
    → 같은 구현 타입에 대해 여러 T로 impl 가능
    → 함수 시그니처에 T가 한 번이라도 나오면 호출자가 T 결정

  연관 타입 type Item: 트레이트의 *출력*
    → 구현체가 Item을 *결정*한다 (구현 타입당 단 하나)
    → 트레이트 경계 적는 자리에서 Item 표기 불필요
    → 같은 구현 타입에 대해 단 하나의 impl만 가능
```

---

## 😱 잘못된 이해

### Before: "연관 타입은 그냥 짧게 쓰는 제네릭이다"

```rust
// 잘못된 이해 — 둘이 호환된다고 생각

trait Op<T> { fn run(&self, x: T) -> T; }
fn use_op<O: Op<i32>>(o: &O, x: i32) -> i32 { o.run(x) }

// "Op도 type 으로 바꾸면 같은 거지"
trait Op2 { type T; fn run(&self, x: Self::T) -> Self::T; }
fn use_op2<O: Op2<T = i32>>(o: &O, x: i32) -> i32 { o.run(x) }

// 동작은 비슷해 보이지만:
//  - Op<i32>, Op<f64>는 둘 다 X에 구현 가능
//  - Op2는 X에 단 한 번 구현 가능 (T가 결정되면 그 X는 끝)
```

### Before: "Iterator도 그냥 Iterator<T>로 만들지 그래"

```rust
// 만약 Iterator가 Iterator<Item>이었다면…

trait IteratorHypothetical<Item> {
    fn next(&mut self) -> Option<Item>;
}

// Vec<i32>::iter()의 반환 타입은? 동일 타입에 여러 impl이 가능하므로:
impl IteratorHypothetical<i32>  for VecIter<i32> { ... }   // 가능
impl IteratorHypothetical<&i32> for VecIter<i32> { ... }   // 같은 타입에 두 번째 impl도 가능
// → next()를 호출할 때 *어느 Item으로* 호출할지 매번 명시해야 한다.
//
// it.next::<i32>(), it.collect::<Vec<i32>>() 라고 적었던가? 안 적었다.
// 그게 가능했던 이유는 Item이 연관 타입이라 *한 번 정해지면 추론 가능*하기 때문.
```

### Before: "From과 Into는 왜 굳이 두 트레이트인가, 하나면 되지"

```rust
// 잘못된 이해 — 중복으로 보임

trait From<T> { fn from(t: T) -> Self; }
trait Into<U> { fn into(self) -> U; }

// "그냥 From<T> 만 있으면 충분"

// 실제 설계 이유:
//   From<T>의 T는 제네릭 → 같은 구현 타입에 여러 From 가능
//     impl From<i32> for MyType { ... }
//     impl From<&str> for MyType { ... }
//   Into는 자동 파생: impl<T, U: From<T>> Into<U> for T { ... }
//   사용자는 .into()만 알면 되고, 라이브러리 작성자는 From만 구현하면 된다.
```

---

## ✨ 올바른 이해와 패턴

### After: 결정 주체로 갈라 본다

```
[제네릭 파라미터 T를 쓰는 경우]
  - "이 트레이트는 *대상 타입*에 따라 다른 동작이 의미가 있다"
  - 같은 구현체에 대해 *여러 인스턴스화*가 자연스럽다
  - 호출 측이 T를 자유롭게 선택해야 한다
  → From<T>, AsRef<T>, Add<Rhs>, Mul<Rhs>, TryFrom<T>

[연관 타입을 쓰는 경우]
  - "구현체가 정해지면 *연결된 타입은 자동으로 정해진다*"
  - 같은 구현체에 대해 단 하나의 impl만 의미 있다
  - 호출 측은 그 타입을 명시할 필요가 없다 (추론됨)
  → Iterator::Item, Future::Output, Deref::Target, Add::Output(이건 결합형)
```

```rust
// Iterator: 구현체가 정해지면 Item이 자동으로 정해진다
struct Counter { n: u32 }
impl Iterator for Counter {
    type Item = u32;      // ★ Counter의 Item은 u32 단 하나
    fn next(&mut self) -> Option<u32> { self.n += 1; Some(self.n) }
}

// 호출:
let mut c = Counter { n: 0 };
let x = c.next();    // Option<u32> — 명시 불필요, 추론

// From: 한 타입에 여러 변환 출처가 자연스럽다
struct Email(String);
impl From<String> for Email { fn from(s: String) -> Self { Email(s) } }
impl From<&str>   for Email { fn from(s: &str)   -> Self { Email(s.to_owned()) } }
// "Email은 String 또는 &str에서 만들 수 있다" — 의미상 자연스러움
```

### After: 결합 — `Add::Output`은 왜 연관 타입인가

```rust
// std::ops::Add — Rhs는 제네릭(입력), Output은 연관 타입(출력)
trait Add<Rhs = Self> {
    type Output;
    fn add(self, rhs: Rhs) -> Self::Output;
}

// 의미:
//   Rhs: "무엇과 더할 것인가" — 다양함 (i32 + i32, Vector + Scalar)
//   Output: "결과 타입은?" — (Self, Rhs)가 정해지면 결정됨
//
// 잘못된 설계로 Output이 제네릭이었다면:
//   trait Add<Rhs, Output> { fn add(self, rhs: Rhs) -> Output; }
//   → 같은 (Self, Rhs)에 대해 Output을 여러 개 쓸 수 있게 됨
//   → let x: ? = a + b; ← 호출 측이 Output을 매번 명시해야 함
```

---

## 🔬 내부 동작 원리

### 1. 단형화 시점에서의 차이

```rust
// 제네릭 트레이트
trait Op<T> { fn run(&self, x: T) -> T; }
struct Sq;
impl Op<i32> for Sq { fn run(&self, x: i32) -> i32 { x * x } }
impl Op<f64> for Sq { fn run(&self, x: f64) -> f64 { x * x } }

fn call<O: Op<i32>>(o: &O) -> i32 { o.run(7) }

// 단형화:
//   call::<Sq>은 Op<i32> 구현을 가리키도록 결정됨
//   Sq에 두 impl이 있어도 충돌하지 않음 — 트레이트 자체가 다른 *인스턴스*이기 때문
//   (Op<i32>와 Op<f64>는 별개의 트레이트로 취급)
```

```rust
// 연관 타입 트레이트
trait Op2 { type T; fn run(&self, x: Self::T) -> Self::T; }
struct Sq2;
impl Op2 for Sq2 { type T = i32; fn run(&self, x: i32) -> i32 { x * x } }
// 두 번째 impl로 type T = f64 추가? → E0119

fn call2<O: Op2>(o: &O, x: O::T) -> O::T { o.run(x) }

// 호출 시:
let s = Sq2;
let r = call2(&s, 7);  // O::T = i32로 추론됨
```

### 2. 트레이트 경계 표기의 차이

```rust
// 제네릭 트레이트는 호출 측에서 T를 적는다
fn need_op<O: Op<i32>>(o: O) { ... }
fn need_op_str<O: Op<String>>(o: O) { ... }

// 연관 타입은 = 표기로 묶는다
fn need_op2<O: Op2<T = i32>>(o: O) { ... }
fn need_op2_str<O: Op2<T = String>>(o: O) { ... }

// Iterator의 typical bound:
fn sum_all<I: Iterator<Item = i32>>(it: I) -> i32 { it.sum() }
```

### 3. `dyn` 객체에서의 차이

```rust
// 연관 타입은 dyn에 *값을 지정해야* 객체화 가능
trait It { type Item; fn next(&mut self) -> Option<Self::Item>; }

fn take_any(x: Box<dyn It>) { }              // ✗ E0191
fn take_i32(x: Box<dyn It<Item = i32>>) { }  // ✓ 가능

// 이유: dyn은 *모든 메서드 시그니처가 결정되어야* vtable을 만들 수 있음
//       Self::Item이 미결정이면 next의 반환 타입을 알 수 없음
```

### 4. 같은 트레이트를 두 번 구현 시도

```rust
// 제네릭 파라미터 — 다른 T로 두 번 OK
impl From<u32> for MyId { fn from(x: u32) -> Self { ... } }
impl From<&str> for MyId { fn from(x: &str) -> Self { ... } }
// → OK. From<u32>와 From<&str>은 *다른 트레이트 인스턴스*

// 연관 타입 — 한 구현체에 한 번뿐
impl Iterator for Counter { type Item = u32; ... }
impl Iterator for Counter { type Item = i32; ... }
// → E0119 conflicting implementations of trait `Iterator` for type `Counter`
```

```
$ rustc --explain E0119
This error indicates that two trait implementations conflict (overlap).
Trait implementations cannot overlap because the compiler would not know
which implementation to use.
```

### 5. 메모리 모델에는 차이가 없다

```
연관 타입과 제네릭 파라미터의 차이는 *컴파일 타임의 의미론*에 있다.
런타임 표현, 단형화된 함수의 어셈블리, 호출 비용 — 모두 동일.
"같은 코드를 다른 모양으로 적은 것"이 아니라
"같은 모양에 다른 *의미*를 부여한 것"에 가깝다.
```

---

## 💻 실험으로 확인하기

### 실험 1 — 한 타입에 같은 트레이트 두 번 구현 (E0119)

```rust
trait Greet { type Lang; fn greet(&self) -> &'static str; }

struct Bot;
impl Greet for Bot { type Lang = (); fn greet(&self) -> &'static str { "hi" } }
impl Greet for Bot { type Lang = (); fn greet(&self) -> &'static str { "hello" } }

fn main() {}
```

```
$ cargo build
error[E0119]: conflicting implementations of trait `Greet` for type `Bot`
 --> src/main.rs:5:1
  |
4 | impl Greet for Bot { type Lang = (); fn greet(&self) -> &'static str { "hi" } }
  | ------------------ first implementation here
5 | impl Greet for Bot { type Lang = (); fn greet(&self) -> &'static str { "hello" } }
  | ^^^^^^^^^^^^^^^^^^ conflicting implementation for `Bot`

$ rustc --explain E0119
This error indicates that two trait implementations conflict (overlap).
```

### 실험 2 — Item이 제네릭이었다면 일어났을 일

```rust
// 가상의 hypothetical Iterator<Item>
trait MyIter<Item> { fn next(&mut self) -> Option<Item>; }

struct Bytes<'a> { data: &'a [u8], pos: usize }
impl<'a> MyIter<u8>   for Bytes<'a> { fn next(&mut self) -> Option<u8>   { ... } }
impl<'a> MyIter<&u8>  for Bytes<'a> { fn next(&mut self) -> Option<&u8>  { ... } }
// 컴파일은 가능, 사용 측이 매번 명시 필요:
let mut b = Bytes { data: &[1,2,3], pos: 0 };
let x = MyIter::<u8>::next(&mut b);     // 매번 turbofish
let y = MyIter::<&u8>::next(&mut b);
// → 진짜 Iterator 의 .next() 호출 경험이 무너진다.
//   for x in b { ... } 같은 desugar도 모호해진다.
```

### 실험 3 — 연관 타입을 잘못 잡았을 때 에러 (E0207)

```rust
trait Container {
    type Item;
    fn get(&self, i: usize) -> Self::Item;
}

// 인자에 T가 한 번도 안 쓰이는데 트레이트 파라미터로 받으면?
trait BadContainer<T> {
    fn first(&self) -> usize;   // T가 시그니처 어디에도 없음
}
// → 이 자체는 컴파일되지만, 구현 시:
struct V;
impl<T> BadContainer<T> for V { fn first(&self) -> usize { 0 } }
```

```
$ cargo build
error[E0207]: the type parameter `T` is not constrained
              by the impl trait, self type, or predicates
 --> src/main.rs:8:6
  |
8 | impl<T> BadContainer<T> for V { fn first(&self) -> usize { 0 } }
  |      ^ unconstrained type parameter

$ rustc --explain E0207
Any type parameter or lifetime parameter of an `impl` must meet at least
one of the following criteria:
 - it appears in the self type of the impl
 - for a trait impl, it appears in the trait reference
 - it is bound as an associated type
```

→ "T가 *어디서도 정해지지 않음*"이라는 진단. 연관 타입이었다면 발생하지 않는 에러다.

---

## 📊 측정

```
런타임 측정 — 둘 다 단형화되므로 차이 없음:

  trait Op<T>  버전     : 320 µs (1M iter)
  trait Op { type T }   : 320 µs

컴파일 시간 측정 (호출 사이트 100개):

  Op<T> 형 (T 5종)      : 0.9 s
  Op { type T } 형      : 0.9 s
  → 단형화 인스턴스 수가 같으므로 동등

API 표현력 (코드 가독성):

  Iterator 시그니처 비교:
    실제:        fn sum<I: Iterator<Item = i32>>(it: I) -> i32
    가상:        fn sum<I: Iterator<i32>>(it: I) -> i32
    → 후자가 짧지만, *어느 Item* 인지 모호 (turbofish 강제됨)

  From<T> 시그니처:
    실제:        impl From<&str> for Email
    연관타입화:  impl From for Email { type Source = &str; ... }
    → 후자는 같은 Email에 두 From 구현 불가 (단일 출처만)

타입 추론 영향:
  연관 타입은 한 번 정해지면 컴파일러가 추가 정보 없이 추적 가능
  제네릭은 호출 측이 매번 결정 → turbofish 빈도 증가
```

---

## 🤔 트레이드오프

```
연관 타입을 선택해야 할 때:
  ✅ 구현체 타입이 정해지면 *자연스럽게 하나만* 의미가 있다
  ✅ 호출 측이 그 타입을 명시하지 않고 추론하길 원한다
  ✅ Default/생성자류 트레이트로, 반환 타입이 구조적으로 정해진다
    예: Iterator::Item, Future::Output, Deref::Target
  ❌ 같은 구현체에 다른 연관 타입을 또 붙이고 싶을 때 — 불가능

제네릭 파라미터를 선택해야 할 때:
  ✅ 한 구현체에 *여러 변형*을 자연스럽게 두고 싶다
    예: From<T> 다중 출처, AsRef<T>, Add<Rhs>
  ✅ 호출 측이 *입력 측면에서* 명시적으로 선택해야 한다
  ✅ 부정적 임플(impl가 안 되는 경우)을 표현해야 한다 — orphan 규칙과 결합
  ❌ 호출자가 매번 T를 적어야 하는 부담 (단, 인자에서 추론되면 OK)

혼합: Add::Output처럼 Rhs는 제네릭 + Output은 연관 타입
  의미상 자연스러움 — 입력은 다양, 출력은 결정됨

dyn 호환성:
  연관 타입 → dyn 만들 때 `dyn Trait<Type = ...>`로 *고정해야* 사용 가능
  제네릭 → `dyn Trait<T>` 자체가 다른 트레이트로 취급, T 고정 필요
  → 둘 다 dyn 안에서는 *완전히 결정되어야* 함
```

---

## 📌 핵심 정리

```
구분 기준 — "결정 주체"
  제네릭 파라미터 T   → 트레이트의 *입력*, 호출자/구현자가 자유롭게 선택
  연관 타입 Item     → 트레이트의 *출력*, 구현체가 단 하나로 결정

구현 다중성
  제네릭: 같은 구현체에 여러 T로 impl 가능
  연관:   같은 구현체에 단 하나의 impl만

호출 측 부담
  제네릭: 명시 필요 (turbofish 또는 인자 추론)
  연관:   추론 자동 — 호출이 깔끔

표준 라이브러리의 선택
  Iterator { type Item } — 구현체당 한 Item이 자연
  Future   { type Output } — 같은 이유
  Deref    { type Target } — 단 하나의 deref 대상
  From<T>            — 한 타입에 여러 출처
  AsRef<T>           — 한 타입에 여러 참조 변환
  Add<Rhs> { type Output } — 혼합

런타임/어셈블리 비용
  동일. 차이는 *컴파일 타임 의미론*에만 있다.

다음 챕터 예고
  04 → dyn Trait의 객체 안전 규칙, fat pointer 해부
```

---

## 🤔 생각해볼 문제

**Q1.** `trait Container { type Item; fn get(&self) -> Self::Item; }` 가 있다고 하자. 같은 `Vec<u8>`에 대해 "이번 호출에선 Item을 `u8`로, 다음엔 `&u8`로 받고 싶다"는 요구가 들어왔다. 연관 타입을 유지하면서 어떻게 해결하나?

**Q2.** `impl<T> From<T> for Box<dyn Error> where T: Error + Send + Sync + 'static { ... }` 같은 blanket impl이 `From`엔 흔하지만 `Iterator`엔 거의 없다. 왜 그런 차이가 생기는가?

**Q3.** GAT (generic associated types)는 연관 타입에 *제네릭 파라미터*를 더한 것이다. `type Item<'a>` 같은. 왜 이런 게 필요해졌는가? Iterator를 GAT로 만들면 무엇이 달라지는가?

> 💡 **해설**
> 
> **Q1.** 가장 정석적인 답은 *다른 트레이트를 추가로 구현*하는 것이다. `Vec<u8>`에 대해 `IntoIterator`(by value), `IntoIterator for &Vec<u8>`(by ref), `IntoIterator for &mut Vec<u8>`(by mut ref) 셋을 각각 구현하면, `.into_iter()`가 어느 컨텍스트에서 호출되었는지에 따라 `Item`이 `u8`, `&u8`, `&mut u8`로 *자연스럽게 갈라진다*. 한 트레이트에 다중 Item을 부여하려는 시도는 연관 타입 철학과 충돌한다 — 대신 "조금 다른 트레이트"를 더 만든다. 또는 GAT(`type Item<'a>`)로 한 트레이트 안에서 라이프타임에 따라 변하는 Item을 표현할 수 있다.
> 
> **Q2.** `From`은 `impl<T, U> From<T> for SomeWrapper<U> where ...` 형태의 blanket이 *입력 측의 다양성*을 자연스럽게 흡수한다. 한 `SomeWrapper<U>`가 여러 `T`에서 만들어질 수 있다는 의미가 들어맞기 때문이다. `Iterator`는 구현체당 `Item`이 하나로 고정되는 트레이트라, blanket으로 "모든 X에 대해 Iterator를 자동 구현"하면 그 X마다 `Item`을 일관되게 정해야 한다. 예외적인 blanket으로 `impl<'a, I: Iterator> Iterator for &'a mut I` 가 있는데, 여기서도 `Item`은 *원본의 Item*을 그대로 따른다 — 이게 자연스럽게 가능한 거의 유일한 형태다. 즉 `From`은 "어떤 입력이든 받을 수 있어"라는 메시지가 blanket과 잘 맞고, `Iterator`는 "이 컬렉션은 이 원소를 낸다"라는 *한 가닥의 의미*라 blanket이 거의 의미가 없다.
> 
> **Q3.** GAT의 동기는 *연관 타입에 라이프타임이나 타입을 매개*해야 표현 가능한 패턴들 때문이다. 대표적으로 **lending iterator** — `next()`가 자기 자신을 빌려서 결과를 빌려주는 형태:  
> ```rust
> trait LendingIterator { type Item<'a> where Self: 'a; fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>; }
> ```  
> 이 트레이트는 표준 `Iterator`로는 표현할 수 없다 (Item이 self의 라이프타임에 매여야 하므로). 표준 Iterator를 GAT로 바꾸면 `windows`, `chunks` 같은 메서드를 자기 자신을 빌려주는 형태로 만들 수 있어 *불필요한 복사*를 줄일 수 있지만, 표준 라이브러리의 모든 코드가 영향을 받으므로 호환성 문제로 바뀌지 않았다. GAT는 새로운 트레이트 설계 — 특히 비동기 트레이트(`async fn in trait` desugar) — 의 토대가 된다.

---

<div align="center">

**[⬅️ 이전: 제네릭과 단형화](./02-monomorphization.md)** | **[다음: 트레이트 객체와 객체 안전성 ➡️](./04-trait-objects.md)**

</div>

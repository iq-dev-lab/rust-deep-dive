# 트레이트 일관성 — orphan rule과 newtype 패턴

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "내 크레이트에서 `Vec<T>`에 `Display`를 구현하지 못한다" — 이 제약을 *coherence*라 부른다. 정확히 무엇을 보호하는가?
- E0117(orphan rule)과 E0119(conflicting impl)는 같은 가족이지만 다른 에러다. 둘의 관계는?
- 만약 orphan rule이 없다면 *어떤 종류의 빌드 실패*가 가능한가? 라이브러리 두 개가 서로의 존재를 모르고 같은 impl을 정의했다면?
- "newtype 패턴"은 orphan rule을 *우회하는* 게 아니라 *맞춰 따르는* 패턴이다. 어떻게 그렇게 되는가?
- 다른 언어(Haskell, Scala implicits, C# 확장 메서드, Go method set)는 이 문제를 어떻게 푸는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "같은 타입에 두 곳에서 같은 트레이트를 구현"이 가능하면

```rust
// 가상의 시나리오 — orphan rule이 없다고 가정

// 크레이트 A
impl Display for Vec<u8> {
    fn fmt(&self, f: &mut Formatter) -> Result { write!(f, "hex={:?}", self) }
}

// 크레이트 B (A의 존재를 모름)
impl Display for Vec<u8> {
    fn fmt(&self, f: &mut Formatter) -> Result { write!(f, "bytes={:?}", self) }
}

// 사용자 크레이트 C — A와 B를 둘 다 의존성으로 추가
fn main() {
    let v = vec![1u8, 2, 3];
    println!("{}", v);   // ★ 어느 구현을 써야 하나?
}
```

```
이 상황의 본질:
  - 한 (트레이트, 타입) 쌍의 구현은 *전역에서 단 하나*여야 한다 (coherence)
  - 그렇지 않으면 동일한 표현식이 어느 크레이트가 먼저 컴파일되었는지에 따라
    *다른 동작*을 보인다 → 모듈 시스템과 모노모피제이션이 모두 깨진다.
  - 게다가 vtable, ICF 등 컴파일러 최적화의 기반이 무너진다.

해결책:
  - "어디서 구현할 수 있는가"를 제한 → orphan rule
  - 그 위에 "두 impl이 동시에 적용되면 안 된다" → coherence (overlap 금지)

orphan rule (간단 버전):
  impl Trait for Type {  } 을 작성하려면, *Trait*이나 *Type* 중 *적어도 하나*는
  현재 크레이트에서 정의되어야 한다.
```

---

## 😱 잘못된 이해

### Before: "그냥 Vec<u8>에 Display 붙이면 안 되나?"

```rust
// 잘못된 시도
use std::fmt::{self, Display, Formatter};
impl Display for Vec<u8> {
    fn fmt(&self, f: &mut Formatter) -> fmt::Result {
        for b in self { write!(f, "{:02x}", b)?; }
        Ok(())
    }
}
```

```
$ cargo build
error[E0117]: only traits defined in the current crate can be implemented
              for types defined outside of the crate
 --> src/main.rs:3:1
  |
3 | impl Display for Vec<u8> {
  | ^^^^^^^^^^^^^^^^^^------
  | |                |
  | |                `Vec` is not defined in the current crate
  | impl doesn't use only types from inside the current crate
  |
  = note: define and implement a trait or new type instead

$ rustc --explain E0117
You cannot implement a trait on a type for which you are not the owner.
This is referred to as the "orphan rule".
```

### Before: "orphan rule은 라이브러리 작성자가 갑질하려고 만든 것"

```rust
// 잘못된 이해
// "내 코드에 Vec<u8> 쓰는 건데, 왜 std가 못 막게 하는 거지"

// 실제:
// 보호 대상은 *나*가 아니라 *생태계*다.
// 두 의존성이 동일 impl을 정의하면 *내 빌드가 깨진다*.
// orphan rule이 없다면 "이 라이브러리를 추가하면 빌드가 실패"하는 일이 생긴다.
// Rust는 그걸 *컴파일 단계에서 사전 차단*한다.
```

### Before: "newtype 패턴은 orphan rule을 *우회*한다"

```rust
// 잘못된 이해
struct MyVec(Vec<u8>);
impl Display for MyVec { /* ... */ }
// "이걸로 orphan rule을 피해갔다"

// 실제:
// 우회가 아니라 *순응*이다.
// MyVec는 *내 크레이트가 정의한 타입*이므로 orphan rule이 명시적으로 허용한 경우.
// 트레이트는 외부(std::fmt::Display), 타입은 내부(MyVec) → 규칙 만족.
// 결과적으로 "다른 크레이트가 동일 impl을 정의할 수 없다"는 보장이 유지된다.
```

---

## ✨ 올바른 이해와 패턴

### After: orphan rule의 정확한 규칙

```
정의 (RFC 1023의 chain of "fundamental"과 covered type 규칙 단순화):

  impl<P1, ..., Pn> Trait<T1, ..., Tm> for U  를 작성하려면:

  [1] Trait가 *현재 크레이트*에서 정의되었거나
  [2] U가 *현재 크레이트*에서 정의된 *fundamental 타입* (또는 그 일부)이거나
  [3] T1, ..., Tm 중 *현재 크레이트의 타입이* "covered" 위치에 있어야 한다

  여기서 "fundamental" 타입:
    - 사용자 정의 타입은 그 정의 크레이트에서 fundamental
    - Box<T>, &T, &mut T 는 T를 따라가는 fundamental wrapper
    - 그 외 외부 타입(Vec, HashMap, Option ...)은 fundamental이 아니다

쉽게: "트레이트나 타입 중 *최소 하나*가 우리 크레이트의 새 것이어야 한다"
     (단, 외부 generic 타입에 우리 타입을 인자로 넣는 일부 경우는 허용 — 후술)
```

```rust
// === 허용되는 케이스 ===

// (a) 트레이트가 우리 것 + 타입은 외부
trait MyTrait { fn m(&self); }
impl MyTrait for Vec<u8> { fn m(&self) { /* ... */ } }   // OK

// (b) 트레이트는 외부 + 타입이 우리 것
struct MyType;
impl Display for MyType { /* ... */ }                    // OK

// (c) 트레이트는 외부 + 외부 타입의 인자로 우리 타입을 넣음
struct MyId(u32);
impl From<MyId> for u32 { fn from(x: MyId) -> u32 { x.0 } }  // OK — From<*우리타입*>

// === 거부되는 케이스 ===

// (d) 둘 다 외부
impl Display for Vec<u8> { /* ... */ }                   // E0117

// (e) 우리 타입이 안에 있어도, From의 모양으로는 안 됨
impl From<Vec<MyId>> for String { ... }                  // E0210 (uncovered)
```

### After: newtype 패턴 — 책임 있는 외부 통합

```rust
// 외부 Vec<u8>에 Display를 붙이고 싶다면:
struct Hex(Vec<u8>);

impl Display for Hex {
    fn fmt(&self, f: &mut Formatter) -> Result {
        for b in &self.0 { write!(f, "{:02x}", b)?; }
        Ok(())
    }
}

let v = vec![0xDE, 0xAD, 0xBE, 0xEF];
println!("{}", Hex(v));     // → deadbeef
```

```
newtype의 효과:
  - Hex는 내 크레이트의 타입 → orphan rule 만족
  - 두 크레이트가 각자 Hex를 정의해도 *다른 타입*이므로 충돌 없음
  - Hex와 Vec<u8>은 런타임 표현이 동일 (transparent wrapper)
  - #[repr(transparent)]를 붙이면 ABI 동등성도 보장
  
대안: extension trait
  trait HexExt { fn to_hex(&self) -> String; }
  impl HexExt for Vec<u8> { fn to_hex(&self) -> String { ... } }
  → 트레이트(HexExt)는 내 것 → OK
  → use HexExt; 후 v.to_hex() 호출 가능
```

---

## 🔬 내부 동작 원리

### 1. coherence 검사의 두 단계

```
컴파일러는 coherence 검사를 두 단계로 한다:

  [Stage 1: orphan check]
    impl 한 줄 한 줄을 보고 "이 크레이트가 이 impl을 쓸 권리가 있는가" 판정.
    → E0117 또는 E0210 (uncovered type)

  [Stage 2: overlap check]
    크레이트 전체의 impl 집합 + 의존 크레이트의 impl 집합을 모아,
    "어느 두 impl이 *같은 타입에 대해 같은 트레이트*를 구현하지 않는가" 판정.
    → E0119 (conflicting implementations)
```

### 2. 같은 크레이트에서 conflict

```rust
trait Foo { fn f(&self); }
impl<T> Foo for T { fn f(&self) { println!("blanket"); } }
impl Foo for u32 { fn f(&self) { println!("specific"); } }
```

```
$ cargo build
error[E0119]: conflicting implementations of trait `Foo` for type `u32`
 --> src/main.rs:4:1
  |
3 | impl<T> Foo for T { fn f(&self) { println!("blanket"); } }
  | ----------------- first implementation here
4 | impl Foo for u32 { fn f(&self) { println!("specific"); } }
  | ^^^^^^^^^^^^^^^^ conflicting implementation for `u32`

$ rustc --explain E0119
Two trait implementations conflict (overlap).
```

→ 두 impl이 동시에 `u32`에 적용 가능. 컴파일러는 어느 걸 쓸지 결정 못 함. 
   해결: blanket을 더 좁히거나(`impl<T: Bound> Foo for T`), 한쪽만 남기거나, specialization (nightly) 사용.

### 3. 의존 크레이트 간 잠재 conflict

```rust
// 시나리오: 미래의 std가 impl From<MyId> for u32 를 추가했다면?
// 내 크레이트에 이미 impl From<MyId> for u32 가 있다면 — 빌드 실패

// 이걸 막기 위해 std는 *외부 타입의 우리 타입 변환을 추가하지 않는 정책*을 보수적으로 유지.
// 사용자 측에선:
//   - 외부 트레이트 × 외부 타입은 *영원히* 구현 못 함 (안전)
//   - 외부 트레이트 × 우리 타입은 안전 (다른 크레이트가 우리 타입을 모름)
//   - 우리 트레이트 × 외부 타입은 안전 (다른 크레이트는 우리 트레이트를 모름)
```

### 4. fundamental 타입과 "covered" 위치

```rust
// std::boxed::Box 는 #[fundamental]
impl MyTrait for Box<MyType> { ... }     // OK — Box는 fundamental, MyType은 내 것
impl MyTrait for Box<u32> { ... }        // E0117 — Box도 외부, u32도 외부

// 일반 외부 제네릭(Vec 등)은 fundamental 아님
impl MyTrait for Vec<MyType> { ... }     // E0117

// 그러나 From은 *우리 타입을 T 위치에* 두면 허용
impl From<MyType> for Vec<u32> { ... }   // OK — From<MyType>의 MyType이 covered
```

```
$ rustc --explain E0210
The trait `Foo` is implemented for a type that is outside of the current
crate, but uses a type parameter `T` that does not appear in the type
being implemented.
```

### 5. Haskell, Scala, C# 비교

```
Haskell typeclass:
  - 표준은 "instance가 어느 모듈에서 정의되었나"를 무시 (no orphan rule)
  - 그러나 GHC가 "orphan instance" 경고를 띄움 — 베스트 프랙티스로 권장
  - 동일 (class, type) instance가 두 모듈에 있으면 컴파일 가능하지만 *링크 시*나 *추론*에서 모호
  - 실무에선 orphan instance는 피하라는 합의

Scala implicits / Scala 3 given:
  - import 가시성으로 어느 인스턴스를 쓸지 결정 (import 의존)
  - 모호하면 컴파일 에러
  - 라이브러리 안정성보다 *호출 시점의 사용자 선택*에 무게

C# 확장 메서드:
  - using 가시성으로 결정
  - 동일 시그니처가 충돌하면 모호 에러
  - Rust처럼 *전역 보장*을 시도하지 않음

Go method set:
  - 외부 타입에 메서드를 추가할 수 없음 (정확한 우회: type aliasing or embedding)
  - "외부 타입에 인터페이스를 구현"하려면 wrapper 필요 → Rust newtype과 유사

→ Rust orphan rule은 *전 생태계의 일관성*을 위해 가장 엄격한 입장을 택함.
   비용: 표현력 일부 양보. 이득: "라이브러리 추가만으로 빌드가 깨지지 않음" 보장.
```

---

## 💻 실험으로 확인하기

### 실험 1 — 외부+외부 impl 거부 직접 확인

```rust
use std::fmt::{self, Display, Formatter};

impl Display for Vec<u8> {
    fn fmt(&self, f: &mut Formatter) -> fmt::Result {
        for b in self { write!(f, "{:02x}", b)?; }
        Ok(())
    }
}

fn main() { println!("{}", vec![0xff_u8, 0xee]); }
```

```
$ cargo build
error[E0117]: only traits defined in the current crate can be implemented
              for types defined outside of the crate
 --> src/main.rs:3:1
  |
3 | impl Display for Vec<u8> {
  | ^^^^^^^^^^^^^^^^^^^^^^^^
  | |
  | impl doesn't use only types from inside the current crate
  | `Vec` is not defined in the current crate
  |
  = note: define and implement a trait or new type instead
```

### 실험 2 — newtype 패턴으로 해결

```rust
use std::fmt::{self, Display, Formatter};

#[repr(transparent)]
struct Hex(Vec<u8>);

impl Display for Hex {
    fn fmt(&self, f: &mut Formatter) -> fmt::Result {
        for b in &self.0 { write!(f, "{:02x}", b)?; }
        Ok(())
    }
}

// repr(transparent) 덕에 Vec<u8>과 ABI 동등 — unsafe 변환 가능
fn as_hex(v: &Vec<u8>) -> &Hex {
    unsafe { &*(v as *const Vec<u8> as *const Hex) }
}

fn main() {
    let v = vec![0xDE, 0xAD, 0xBE, 0xEF];
    println!("{}", Hex(v.clone()));      // owned newtype
    println!("{}", as_hex(&v));          // borrowed (transparent 덕분에 안전)
}
```

### 실험 3 — extension trait 패턴

```rust
trait HexExt { fn to_hex(&self) -> String; }
impl HexExt for [u8] {
    fn to_hex(&self) -> String {
        let mut s = String::with_capacity(self.len() * 2);
        for b in self { s.push_str(&format!("{:02x}", b)); }
        s
    }
}

// HexExt는 *우리 트레이트* → 외부 타입 [u8]에 구현해도 OK
fn main() {
    let v: Vec<u8> = vec![0xCA, 0xFE];
    println!("{}", v.to_hex());     // "cafe" — 트레이트 메서드로 호출
}
```

### 실험 4 — blanket impl과 conflict (E0119)

```rust
trait Tag { fn tag(&self) -> &'static str; }
impl<T: std::fmt::Debug> Tag for T { fn tag(&self) -> &'static str { "debug" } }
impl Tag for i32 { fn tag(&self) -> &'static str { "i32" } }
```

```
$ cargo build
error[E0119]: conflicting implementations of trait `Tag` for type `i32`
  |
3 | impl<T: std::fmt::Debug> Tag for T { ... }
  | ---------------------------------- first implementation here
4 | impl Tag for i32 { ... }
  | ^^^^^^^^^^^^^^^^ conflicting implementation for `i32`
```

→ blanket impl이 *i32에도 적용 가능*하므로 충돌. specialization(nightly only)이 있다면 "더 구체적인 것을 우선"으로 해결 가능.

---

## 📊 측정

```
런타임 비용: 0
  - orphan rule은 *컴파일 타임*에만 검사
  - 통과한 코드의 런타임 동작은 같은 트레이트 호출과 동일

컴파일 비용:
  - coherence 검사는 보통 빠름 (O(impl 수 × overlap 후보))
  - 단, blanket impl이 많은 크레이트에서는 *overlap 검사*가 비용 (특히 trait solver)
  - serde, diesel처럼 blanket이 많은 라이브러리는 컴파일 시간의 큰 부분이 trait 해결

newtype 비용:
  - #[repr(transparent)] 사용 시 메모리·ABI 비용 0
  - 패턴 매칭·필드 접근에서 .0 노이즈가 추가됨 (Deref 구현으로 완화 가능)
  - 표준 트레이트(Debug, Clone, ...)는 #[derive] 또는 위임으로 해결

실제 사례 — 표준 라이브러리에서:
  - Wrapping<T>, Reverse<T>, NotNan<T>(crate ordered-float)
  - PathBuf vs String — 의미 차이를 newtype으로 *타입에 인코딩*
  - chrono::Utc, chrono::Local — 같은 DateTime이지만 의미 다른 marker

비교 — 다른 언어의 비용:
  Haskell: orphan instance 사용 시 *추론 모호성*이 런타임처럼 보일 수 있음
  Scala:   implicit ambiguity로 컴파일 실패 또는 import 순서 의존
  C#:      확장 메서드 충돌은 명시적 호출(this.M()) 필요
  Rust:    구조적으로 사전 차단 → 빌드 실패 또는 코드 모호 없음
```

---

## 🤔 트레이드오프

```
orphan rule 채택의 장점:
  ✅ 라이브러리 의존성 추가만으로 빌드가 깨지지 않음
  ✅ (트레이트, 타입) 쌍의 단일 구현 보장 → 어디서 컴파일해도 같은 결과
  ✅ ICF·인라인·단형화 등 최적화의 기반
  ✅ 다운스트림 호환성 — 라이브러리가 새 impl을 추가해도 안전

orphan rule 채택의 비용:
  ❌ 표현력 양보 — Vec<u8>::to_hex() 같은 단순한 확장도 우회 필요
  ❌ newtype 노이즈 — .0 또는 Deref 구현 필요
  ❌ 통합 라이브러리(serde-x-y) 에코시스템이 증식 — 라이브러리 작성자가 두 트레이트 충돌을 피해 wrapper 제공
  ❌ "fundamental"의 정확한 규칙이 미묘 (E0210)

언제 newtype:
  - 외부 타입에 외부 트레이트를 적용해야 할 때
  - 의미적 구분이 필요할 때 (Email vs String, UserId vs u64)
  - 불변식 유지 (NonEmpty<Vec<T>>, NotNan<f64>)

언제 extension trait:
  - 외부 타입에 *추가 메서드만* 필요할 때
  - 외부 트레이트 구현이 아닐 때
  - 호출 측에 use 가 추가되는 게 허용될 때
```

---

## 📌 핵심 정리

```
coherence = "(트레이트, 타입) 쌍 당 단일 구현" 의 전역 불변식
  - 이를 위해 사전 차단 규칙 = orphan rule
  - "트레이트나 타입 중 최소 하나가 우리 크레이트의 새것"이어야 함

orphan rule의 핵심 케이스:
  ✓ 우리 트레이트 + 외부 타입       (확장 가능)
  ✓ 외부 트레이트 + 우리 타입       (newtype, 사용자 타입)
  ✗ 외부 트레이트 + 외부 타입       (E0117) — 절대 불가
  미묘: From<우리타입> for 외부타입 (covered → 허용)

newtype 패턴
  struct My(Other);
  #[repr(transparent)] 로 ABI 동등 보장
  Deref/AsRef/From 구현으로 노이즈 완화
  의미적 구분(Email vs String)에도 적극 활용

다른 언어 대조
  Haskell: orphan instance 가능하나 권장 X
  Scala:   implicit ambiguity (import 의존)
  C#:      확장 메서드, 충돌 시 명시적 호출
  Go:      외부 타입에 메서드 추가 불가, embedding 우회
  Rust:    구조적 사전 차단 (가장 엄격)

다음 챕터 예고
  06 → 표준 트레이트로 짜는 관용 API의 zero-cost 원리
```

---

## 🤔 생각해볼 문제

**Q1.** `impl<T> From<T> for Box<dyn Error + Send + Sync>` 같은 blanket impl이 *std에 존재*한다. 그런데 사용자가 자기 크레이트에서 `impl From<MyError> for Box<dyn Error + Send + Sync>`를 또 작성하려고 하면 어떻게 되는가? 이게 가능한 이유는?

**Q2.** 만약 Rust가 orphan rule을 제거하고 "마지막에 정의된 impl을 쓴다" 같은 규칙으로 바꾼다면, 어떤 종류의 실제 버그가 생산 환경에서 발생할 수 있는가?

**Q3.** Haskell의 orphan instance가 *경고만* 띄우고 통과되는데, 왜 실무에서 잘 동작하는가? Rust가 같은 정책을 택할 수 없는 본질적 이유는 무엇인가?

> 💡 **해설**
> 
> **Q1.** std의 blanket은 `T: Error + Send + Sync + 'static`이라는 *경계*가 있고, 사용자의 `impl From<MyError>`도 이 blanket의 *특수화*에 해당한다. 두 impl이 *동일한 (From<MyError>, Box<dyn Error + Send + Sync>) 페어를 커버*하므로 E0119가 난다. 사용자는 그래서 blanket을 활용하면 된다: `MyError`에 `impl Error for MyError`만 구현하면, std의 blanket이 자동으로 `From<MyError>` 변환을 제공한다. `?` 연산자는 이 blanket을 통해 *임의의 Error를 Box<dyn Error>로 끌어올리는 마법*처럼 동작한다 — 사실은 단순한 trait coherence + blanket의 조합.
> 
> **Q2.** 가장 직접적인 버그는 **"의존성 업그레이드만으로 동작이 바뀌는 침묵의 실패"**다. 두 라이브러리 A, B가 동일 (트레이트, 타입) impl을 가지고, 마지막 정의가 우선이라면 — A를 최신 버전으로 올렸을 때 의존성 그래프 순서가 바뀌어 *어제까지 B의 impl을 쓰던 코드가 오늘 A의 impl을 쓴다*. 정확성 문제: `Hash` impl이 바뀌면 HashMap의 키 분포가 달라져 *기존 데이터를 찾을 수 없다*. `Display` impl이 바뀌면 로그 포맷이 침묵으로 변한다. `Serialize` impl이 바뀌면 *디스크의 데이터를 읽지 못한다*. Java/JS 생태계에서 클래스패스 충돌·prototype monkey patching이 만드는 종류의 버그가 Rust 빌드에 들어온다. Rust는 이걸 *컴파일 단계에서 사전 차단*함으로써 "의존성 추가는 결정적"이라는 보장을 산다.
> 
> **Q3.** Haskell은 *런타임 다형성보다 컴파일 타임 타입 추론*에 무게가 큰 언어다. 인스턴스는 타입 추론 시 *현재 import 가시 범위*에서 선택되므로, orphan instance를 만들어도 사용자 모듈이 *명시적으로 import*하지 않으면 영향이 없다. 또한 Haskell은 단형화·트레이트 객체의 vtable 같은 무거운 코드 생성 의존을 *덜* 한다 (dictionary-passing은 했지만 모듈 단위로 분리). Rust는 (1) 단형화 결과를 LTO·ICF로 깊게 최적화하고, (2) trait object의 vtable이 *전역 정적 객체*로 한 번만 존재해야 하며, (3) 크레이트 그래프가 거대해 사용자가 임포트 순서를 관리하기 비현실적이다. 그래서 Haskell처럼 "가시성 기반"이 아니라 "전역 단일성"을 강제하는 쪽으로 갔다. 표현력은 줄지만 빌드의 결정성·최적화 기반·생태계 확장성이 산다.

---

<div align="center">

**[⬅️ 이전: 트레이트 객체와 객체 안전성](./04-trait-objects.md)** | **[다음: 표준 트레이트 ➡️](./06-standard-traits.md)**

</div>

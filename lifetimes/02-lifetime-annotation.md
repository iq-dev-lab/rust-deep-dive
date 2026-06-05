# 라이프타임 표기 — `'a`의 의미와 생략 규칙 3가지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`에서 `'a`는 *무엇을 약속*하는가?
- 라이프타임 표기는 함수 *내부*와 *호출자* 중 누구에게 정보를 주는가?
- 생략 규칙(elision) 3가지는 정확히 어떤 패턴을 흡수하는가?
- `'static`은 "영원히 산다"인가 아니면 "최대로 길다"인가?
- 라이프타임 표기를 잘못 적으면 어떤 에러가 나오고 어떻게 읽어야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 함수 시그니처만으로는 참조의 관계가 모호하다

```rust
// 컴파일러가 검사 시점에 보는 것은 *시그니처*뿐
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}

// 호출자 입장:
//   "반환된 참조는 x의 수명을 따르는가? y의 수명을 따르는가?
//    아니면 둘 중 짧은 쪽? 둘 중 긴 쪽? 함수 본문을 봐야 알 수 있는가?"
//
// 컴파일러는 호출자를 *시그니처만 보고* 검증해야 한다.
// 본문을 매 호출마다 재분석하는 것은 *모듈성*을 깬다.
//
// → 시그니처에 "반환 참조의 수명은 x와 y 중 짧은 쪽 이하"를
//   명시할 표기법이 필요하다.
```

```
요구사항 정리:
  [1] 함수 시그니처가 "참조 간 수명 관계"를 표현해야 한다
  [2] 호출자는 시그니처만 보고 자기 코드가 안전한지 검사 가능해야 한다
  [3] 표기 비용은 최소화 — 흔한 패턴은 *생략 가능*해야 한다
  [4] 표기가 잘못되면 명확한 에러로 알려야 한다

해결: 라이프타임 파라미터 'a, 'b, 'static
  fn foo<'a>(x: &'a T) -> &'a U
        └── 함수가 정의하는 라이프타임 이름
           └── "이 참조와 저 참조가 같은(이상의) 수명을 가진다"는 *약속*
  + 생략 규칙(elision) — 흔한 패턴 3가지는 컴파일러가 자동 추론
```

---

## 😱 잘못된 이해

### Before: `'a`는 *함수가 정하는 수명*이다

```rust
// ❌ 잘못된 이해
fn make<'a>() -> &'a str {
    "hello"  // ← "'a 라이프타임을 새로 만든다"
}

// "함수가 'a를 정의하면 그 수명만큼 참조가 산다"

// ✅ 실제:
// 'a는 *호출 측*이 정하는 라이프타임이다.
// 함수는 "내가 주는 참조는 호출자가 지정한 'a 안에 살아있어야 한다"고 약속.
// 함수 내부에서 'a만큼 살 데이터를 *만들 수는 없다*.
// (위 코드는 'hello'가 'static literal이라 우연히 통과)

fn make<'a>() -> &'a str {
    let s = String::from("hi");
    &s   // ❌ E0515 — s는 함수 끝에 죽음, 'a는 그보다 길 수 있음
}
```

### Before: 같은 이름의 `'a`는 같은 수명을 가진다

```rust
// ❌ 잘못된 이해
fn foo<'a>(x: &'a str) -> &'a str {
    let s = String::from("local");
    &s   // ❌ "내가 만든 s를 'a로 반환"
}

// ✅ 실제:
// 'a는 *호출 측의 제약*을 가져온 이름.
// 함수 내부에서 새로 만든 String의 수명은 'a보다 *짧다*.
// 같은 이름이어도 "내가 결정하는 수명"이 아니라 "호출자가 보낸 제약".
```

### Before: 라이프타임을 더 길게 잡으면 더 유연해진다

```rust
// ❌ 잘못된 이해
fn always_static<'a>(x: &'a str) -> &'static str {
    x   // ❌ "'a를 'static으로 늘려 반환"
}

// ✅ 실제:
// 라이프타임은 *좁아질 수만 있고 늘어날 수 없다*.
// 'a ⊆ 'static은 *호출자가 'static을 넘겼을 때만* 성립.
// 일반적으로 'a는 'static보다 짧을 수 있으므로 위 코드는 거부.
//
// error[E0621]: explicit lifetime required in the type of `x`
```

---

## ✨ 올바른 이해와 패턴

### After: 'a는 "호출자 측의 어느 영역" 이름

```
호출자:
  let s = String::from("hello");
  {
      let t = String::from("hi");
      let r = longest(&s, &t);    // ← 여기서 'a가 결정됨
      // 'a = "&s와 &t 둘 다 살아있는 영역"
      //    = {&s 빌림 시작 .. &t 빌림 끝 까지}
      //    = 위 스코프의 일부분
      println!("{}", r);          // ← r 사용은 'a 안에 있음
  }   // ← &t 빌림 끝, 'a 영역 종료
  // r은 이미 죽음 — 더 사용하면 E0597

함수:
  fn longest<'a>(x: &'a str, y: &'a str) -> &'a str
  → "x도 y도 반환값도 모두 같은 'a 안에 있다"
  → 함수는 *내부에서* 새로운 길이의 라이프타임을 만들지 않음
```

### After: 생략 규칙 3가지 (Lifetime Elision)

```
Rust 1.0부터 적용되는 *생략 규칙*은 정확히 3가지다.
이 규칙들이 흔한 패턴 99%를 흡수한다.

규칙 1 — 입력 위치(input position)
  모든 *생략된 입력 참조*는 각자 *고유한* 라이프타임을 가진다.
  
  fn foo(x: &str, y: &str)
  → fn foo<'a, 'b>(x: &'a str, y: &'b str)

규칙 2 — 단일 입력 참조
  *입력 참조가 정확히 하나*면, 그 라이프타임이 모든 생략된 출력 참조에 적용.
  
  fn foo(x: &str) -> &str
  → fn foo<'a>(x: &'a str) -> &'a str

규칙 3 — &self / &mut self
  메서드에서 *입력 중 &self 또는 &mut self가 있으면*
  그 self의 라이프타임이 생략된 출력 참조에 적용.
  
  impl Foo {
      fn bar(&self, x: &str) -> &str
      → fn bar<'a, 'b>(&'a self, x: &'b str) -> &'a str
      //                                          ↑ self의 'a로 추론
  }

규칙이 *적용되지 않으면* (예: 입력 참조 다수, self 없음, 반환 참조 있음)
컴파일러는 표기 누락(E0106)으로 거부한다.
```

### After: 'static의 정확한 의미

```rust
// 'static = "프로그램 전체 수명"
//        ≠ "참조가 *반드시* 프로그램 끝까지 산다"
//        = "참조가 *그렇게 살 수 있는 권리를 갖는다*"

let s: &'static str = "literal";   // ✅ 문자열 리터럴은 .rodata에 있음, 영원히 산다
let x = 42;
let r: &'static i32 = &x;          // ❌ x는 스택 — 'static을 충족 못함

// 'static은 *대부분 길게 갖는* 라이프타임이지 *반드시 영원히 산다*가 아니다.
// 't: 'static은 "t는 'static의 부분집합 — 즉 영원히 살아도 됨"의 의미.
```

---

## 🔬 내부 동작 원리 — 표기가 검사기에 주는 정보

### 1. 시그니처가 호출자에게 약속하는 것

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str { ... }

// 컴파일러가 호출자에서 사용하는 정보:
//   1. 두 인자 모두 같은 'a로 빌림됨 → 두 인자의 수명의 *교집합*이 'a
//   2. 반환값은 'a 안에 산다 → 그 교집합 안에서만 사용 가능
//
// 본문을 *전혀 보지 않고* 호출자 검사 가능 — 모듈성

// 호출:
let s1 = String::from("long");
let r;
{
    let s2 = String::from("hi");
    r = longest(&s1, &s2);  // 'a = "s1과 s2가 모두 살아있는 영역" = 안쪽 스코프
}   // s2 drop, 'a 끝
println!("{}", r);  // ❌ E0597 — r은 'a 안에서만 유효
```

### 2. 다른 라이프타임은 다른 정보

```rust
fn pick_first<'a, 'b>(x: &'a str, _y: &'b str) -> &'a str {
    x   // 반환은 x의 수명만 따름
}

// 호출자가 받는 정보:
//   "반환 참조는 x의 수명만 따른다 — y는 무관"
// 호출:
let s1 = String::from("long");
let r;
{
    let s2 = String::from("hi");
    r = pick_first(&s1, &s2);   // 'b = inner, 'a = outer
}
println!("{}", r);   // ✅ r은 s1의 수명을 따르므로 OK
```

### 3. 생략 규칙 적용 추적

```rust
// 적용 사례
impl<'s> StrWrapper<'s> {
    fn announce(&self, announcement: &str) -> &str {
        announcement   // ❌ E0623 — 반환은 self의 'a로 추론되는데 announcement는 다른 'b
    }
}

// 컴파일러 추론:
//   규칙 1 적용: announcement: &'b str
//   규칙 3 적용: 반환은 self의 라이프타임 → &'s str
//   → announcement(&'b)를 &'s로 반환 — 호환 안 됨
//
// error[E0623]: lifetime mismatch
//   --> ...
//    |
//    |     fn announce(&self, announcement: &str) -> &str {
//    |                                       ----     ----
//    |                                       |        |
//    |                                       |        return type is declared with self's lifetime
//    |                                       this parameter and the return type are declared with different lifetimes
//    |         announcement
//    |         ^^^^^^^^^^^^ ...but data from `announcement` is returned here
```

### 4. 'a: 'b 표기 — 하위 라이프타임(subtyping)

```rust
// "'a는 'b보다 길거나 같다"는 명시적 제약
fn longer_or_equal<'a: 'b, 'b>(x: &'a str, y: &'b str) -> &'b str {
    if x.len() > y.len() { x } else { y }
}
// 'a: 'b 덕분에 x(&'a str)도 &'b str로 *축소*하여 반환 가능
// "긴 라이프타임을 가진 참조는 더 짧은 라이프타임이 필요한 자리에 *그대로* 들어간다"
//   (라이프타임은 covariant — 'a: 'b면 &'a T는 &'b T의 하위 타입)
```

### 5. async fn에서의 라이프타임 (Ch6 미리보기)

```rust
// async fn의 시그니처는 단순해 보이지만 컴파일러가 변환할 때
// 모든 입력 라이프타임이 반환 Future에 *포함*되어야 한다

async fn fetch<'a>(url: &'a str) -> String { ... }
// 변환 후:
// fn fetch<'a>(url: &'a str) -> impl Future<Output = String> + 'a
//                                                              ↑
//                                          반환 Future가 url을 캡처하므로 'a 필요

// 그래서 다음 에러가 흔하다:
async fn bad(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}
// error[E0106]: missing lifetime specifier — 어느 입력의 'a를 따라야 하나?
```

---

## 💻 실험으로 확인하기

### 실험 1: 생략 규칙 세 가지가 적용되는 함수 작성

```rust
// 규칙 1만 적용: 입력만 있고 출력은 참조 아님
fn print_two(a: &str, b: &str) {
    println!("{} {}", a, b);
}
// 컴파일러 추론: fn print_two<'a, 'b>(a: &'a str, b: &'b str)

// 규칙 1+2 적용: 입력 1개 + 출력 참조
fn first_word(s: &str) -> &str {
    &s[..s.find(' ').unwrap_or(s.len())]
}
// 추론: fn first_word<'a>(s: &'a str) -> &'a str

// 규칙 1+3 적용: 메서드 + 출력 참조
struct Owner { name: String }
impl Owner {
    fn name(&self) -> &str {
        &self.name
    }
}
// 추론: fn name<'a>(&'a self) -> &'a str

// 규칙이 적용 *안 되는* 경우 — 명시 필요
// fn longest(x: &str, y: &str) -> &str  ← 거부 (E0106)
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

### 실험 2: E0623 (lifetime mismatch)

```rust
// 의도적으로 라이프타임 mismatch 만들기
struct Container<'a> {
    inner: &'a str,
}

impl<'a> Container<'a> {
    fn replace_and_get(&mut self, new: &str) -> &str {
        self.inner = new;   // ❌ new의 'b ≠ self의 'a
        self.inner
    }
}
// error[E0623]: lifetime mismatch
//   = note: but lifetime '_ must outlive 'a
//
// 수정: new도 'a로 받기
impl<'a> Container<'a> {
    fn replace_and_get(&mut self, new: &'a str) -> &'a str {
        self.inner = new;   // ✅
        self.inner
    }
}
```

### 실험 3: 'static 잘못 쓰기 → E0521

```rust
fn store_callback(cb: impl Fn() + 'static) { /* ... */ }

fn use_local() {
    let x = String::from("hi");
    store_callback(|| println!("{}", x));
    // ❌ x를 캡처한 클로저는 *x의 수명* 안에서만 산다 — 'static 못 충족
}
// error[E0373] / E0521: borrowed data escapes outside of function
// = note: requirement occurs because of the `'static` bound
//
// 해결: move 클로저 + 소유 데이터
fn use_local_fixed() {
    let x = String::from("hi");
    store_callback(move || println!("{}", x));   // ✅ x를 클로저가 소유
}
```

---

## 📊 측정

```
표기 자체의 컴파일 비용:
  거의 0 — 라이프타임 변수 추가는 제약 그래프 노드 1~2개 추가
  borrow check 단계에서 처리되며 codegen 영향 없음

생략 규칙 적용 비용:
  추론 단계에서 패턴 매칭으로 즉시 결정 — 매우 빠름
  복잡한 함수도 ms 단위 이내 처리

런타임 비용:
  0. 라이프타임 표기는 codegen 단계에서 *완전히 제거*된다.

표기의 *학습 비용*은 실제 성능 비용보다 훨씬 크다.
  - 신규 Rust 개발자가 라이프타임 에러를 읽고 고치는 데 평균 며칠
  - 라이프타임 에러는 Rust 컴파일 에러 빈도 Top 5 안 (rustc 통계)
  - 그러나 *익숙해진 후*에는 시그니처가 자기-문서화되는 이점
```

---

## 🤔 트레이드오프

```
명시적 표기 vs 생략:
  ✅ 명시  : 의도가 코드에 남음, 복잡한 케이스에서 검사기를 *돕는다*
  ✅ 생략  : 흔한 패턴에서 노이즈 제거, 작성/읽기 간결
  ⚠ 균형  : 생략 규칙으로 안 풀리는 케이스에서 *과도하게 표기 추가*하지 말고
           정확히 *필요한 곳*만 표기 (예: 반환값이 어느 입력의 'a인지 명시)

표기 강도 선택:
  - fn foo<'a>(x: &'a T) -> &'a U          → 같은 라이프타임
  - fn foo<'a, 'b>(x: &'a T, y: &'b U)     → 독립적 라이프타임 (더 유연한 호출)
  - fn foo<'a: 'b, 'b>(...)                → 명시적 hierarchy
  → 가능한 *가장 약한* 제약을 선택 (호출자에게 더 많은 자유)

'static 사용:
  ✅ 장점 : 라이프타임 고민 없음, API 단순
  ❌ 단점 : 호출자가 'static 데이터만 넘길 수 있음 — 큰 제약
           메모리 누수 위험 (의도적 누수, 예: Box::leak)
  → 콜백 등록 같은 *진짜 영구적 보관*에만 사용

함수형 vs OOP 스타일:
  함수형: 짧은 함수, 라이프타임 흐름이 명확
  OOP   : 메서드에 self가 있어 규칙 3 적용 — 라이프타임 거의 안 보임
  → Rust는 OOP 스타일에서 표기 부담이 가장 적다 (의도된 설계)
```

---

## 📌 핵심 정리

```
'a의 의미
  함수가 정의 → 호출자가 결정
  함수: "내가 주는 참조는 'a 안에 살아있다"고 *약속*
  호출자: 'a를 자신의 코드 영역으로 *결정*

생략 규칙 3가지
  규칙 1: 모든 생략된 입력 참조는 각자 다른 'a
  규칙 2: 입력 참조가 *하나*면 그것이 출력에 전파
  규칙 3: 메서드에서 &self가 있으면 self의 'a가 출력에 전파

'static
  "최대로 길 수 있는" 라이프타임 (= 프로그램 전체)
  의미: 그렇게 살 *권리가 있다*
  남용 금지 — 호출자에게 큰 제약

에러 코드
  E0106  미싱 라이프타임 (시그니처에서 추론 불가)
  E0515  지역 변수의 참조 반환
  E0597  borrowed value does not live long enough
  E0623  lifetime mismatch (둘 이상의 'a가 충돌)
  E0521  borrowed data escapes (주로 'static 위반)
  E0716  temporary value dropped while borrowed

표기 작성 원칙
  최약 제약(weakest constraint) 선택
  생략 규칙이 처리하는 케이스는 생략
  *필요한 곳에만* 정확히 명시

다음 문서 예고
  03 → 구조체가 참조를 담을 때의 라이프타임 전파
  04 → NLL/Polonius로 분석이 정밀해진 이야기
  05 → self-referential의 어려움과 Pin
```

---

## 🤔 생각해볼 문제

**Q1.** `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`와 `fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &'a str`는 호출자에게 어떻게 다른 의미를 주는가? 어느 쪽이 더 *약한* 제약인가?

**Q2.** 생략 규칙은 "단일 입력 참조"와 "&self 메서드"에서만 출력 라이프타임을 자동으로 정한다. 왜 "입력 참조 N개"인 경우는 생략 규칙이 출력에 적용되지 않게 설계했을까? 만약 "기본값은 가장 짧은 'a"라고 정했다면 어떤 문제가 생기는가?

**Q3.** `'static` 라이프타임은 "프로그램 전체 수명"인데, `Box::leak(Box::new(x))`로 *런타임에* `&'static T`를 만들 수 있다. 이것이 라이프타임의 "정적 정보" 본질과 모순되는가, 아니면 모순이 아닌가?

> 💡 **해설**
>
> **Q1.** 첫 번째는 "x와 y가 *같은* 'a를 공유" — 즉 호출자는 x와 y의 라이프타임의 교집합을 'a로 잡아야 한다. 두 번째는 "x와 y는 *독립적인* 'a, 'b — 반환은 'a만 따른다" — 호출자는 두 인자의 수명을 자유롭게 줄 수 있다. 두 번째가 *더 약한 제약*이다. 예: `let s1 = String::from("long"); let r; { let s2 = String::from("hi"); r = longest(&s1, &s2); } println!("{}", r);` — 첫 번째 시그니처는 거부(`'a`가 inner 스코프), 두 번째는 통과(`'b`만 inner, 반환은 `'a` = outer). 일반 원칙: *반환 참조의 출처가 명확히 한쪽*이면 그 쪽의 'a만 잡고, 나머지는 독립적인 'b로 두라. 호출자에게 최대 자유를 준다. 단, 본문 로직이 둘 중 어느 쪽을 반환할지 *런타임에 결정*된다면(`if-else`처럼) 첫 번째 시그니처가 강제된다.
>
> **Q2.** 입력 참조 N개일 때 "기본값을 가장 짧은 'a"로 정하면 *틀린 추론*이 자주 발생한다. 예: `fn longest(x: &str, y: &str) -> &str`에서 본문이 `x.len() > y.len() { x } else { y }`라면 반환은 *둘 중 짧은 쪽*의 라이프타임을 따르는 게 맞지만, `fn first(x: &str, _y: &str) -> &str { x }`라면 *x의 라이프타임*만 따르는 게 맞다. 시그니처는 본문을 안 봐도 의미가 결정되어야 하는데, "기본값 = 짧은 쪽"으로 강제하면 두 번째 케이스에서 *호출자가 불필요한 제약*을 받게 된다(y가 짧아도 반환은 못 쓰게 됨). 모호성을 자동으로 처리하기보다 *명시를 요구*하는 게 안전한 선택이다 — 이것이 Rust의 일관된 디자인 철학(*explicit over implicit when ambiguous*).
>
> **Q3.** 모순이 *아니다*. `'static`은 "데이터가 프로그램 전체 동안 *살아 있을 수 있다*"는 *증명*이지 "데이터가 *정적으로 할당*되었다"는 의미가 아니다. `Box::leak`은 힙에 할당된 데이터를 의도적으로 `drop` 호출 없이 영원히 남기겠다고 *증명*하는 동작이다 — 즉 메모리 자체는 동적이지만 "수명은 무한"이라는 *정적 사실*을 만들어낸다. 컴파일러는 `Box::leak`이 반환하는 `&'static T`라는 *타입 정보*만으로 검증하며, 그 정보가 진짜인지는 `Box::leak`의 구현이 *불변식으로 보증*한다(메모리를 절대 해제하지 않음). 이건 사실 `unsafe`의 일반 패턴 — "정적으로 증명 못하는 사실을 *프로그래머가 보증해서* 정적 정보로 격상". `Box::leak`은 그 보증을 안전 API로 감싼 예. 같은 관점에서 `'static` 라이프타임이 등장하는 모든 자리는 *런타임 사실*이 아니라 *증명 가능한 정적 사실*을 요구한다.

---

<div align="center">

**[⬅️ 이전: 라이프타임이 왜 필요한가](./01-why-lifetimes.md)** | **[다음: 구조체와 라이프타임 ➡️](./03-struct-lifetimes.md)**

</div>

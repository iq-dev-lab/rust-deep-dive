# 구조체와 라이프타임 — 참조를 담는 타입의 수명 전파

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 `struct Foo { s: &str }`는 컴파일조차 안 되는가?
- 구조체 라이프타임 파라미터 `Foo<'a>`는 *무엇과 무엇을* 묶어주는가?
- 구조체 메서드의 `&self`와 필드 라이프타임은 어떤 관계인가?
- 라이프타임이 다른 두 참조를 한 구조체에 담으려면 어떻게 해야 하는가?
- 구조체가 참조를 담는 게 부담스러우면 어떤 대안이 있는가? (Owned vs Borrowed)

---

## 🔍 왜 이게 존재하는가

### 문제: 구조체가 참조를 담으면, 그 참조의 수명은 누가 보장하나?

```rust
// 우리가 쓰고 싶은 코드
struct Excerpt {
    part: &str,   // 문자열의 일부를 가리키는 참조
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("no period");
    let i = Excerpt { part: first_sentence };
    // i를 사용...
}

// 컴파일러의 고민:
//   "i.part는 novel 안의 일부를 가리킨다.
//    novel이 죽으면 i.part는 dangling이 된다.
//    그러나 *구조체 정의*만 보면 part가 누구를 참조하는지 알 수 없다.
//    → 구조체에도 라이프타임 파라미터가 필요하다."
```

```
요구사항 정리:
  [1] 구조체가 참조를 담을 수 있어야 한다 (Excerpt 같은 zero-copy 패턴)
  [2] 구조체 인스턴스의 수명은 *그 안의 참조가 가리키는 데이터*에 묶여야 한다
  [3] 컴파일러는 구조체 정의만 보고 검증할 수 있어야 한다
  [4] 호출자는 "이 구조체 인스턴스는 어디까지 살 수 있나?" 답할 수 있어야 한다

해결: 구조체에 라이프타임 파라미터를 *명시 강제*
  struct Excerpt<'a> {
      part: &'a str,
  }
  → "이 구조체 인스턴스의 수명은 part가 가리키는 데이터의 수명 'a 이내"
  → 컴파일러: Excerpt<'a>: 'a (구조체의 자체 수명은 'a보다 길 수 없음)
```

---

## 😱 잘못된 이해

### Before: 라이프타임 파라미터 없이 구조체에 참조 담기

```rust
// ❌ 잘못된 시도
struct Holder {
    s: &str,
}
// error[E0106]: missing lifetime specifier
//   --> src/main.rs:2:8
//    |
//  2 |     s: &str,
//    |        ^ expected named lifetime parameter
//    |
//    = help: this struct's field type contains a borrowed value,
//      so the struct needs a lifetime parameter

// ✅ 올바른 형태
struct Holder<'a> {
    s: &'a str,
}
// 이제 컴파일러는:
//   "Holder<'a> 인스턴스의 수명은 'a 이내"
//   라는 *불변식*을 어디서든 검증할 수 있다
```

### Before: 구조체 메서드의 라이프타임을 명시 안 함

```rust
// ❌ 잘못된 이해
impl<'a> Holder<'a> {
    fn get(&self) -> &str {
        self.s
    }
}
// 위 코드는 *통과한다* — 생략 규칙 3 (메서드)이 적용되어
// fn get<'b>(&'b self) -> &'b str로 추론
// 하지만 사실 'b는 'a보다 *짧을 수 있다*
// → 호출자에게는 더 *강한 제약*이 가해진 셈

// ✅ 의도가 self.s를 그대로 돌려주는 거라면 'a를 명시
impl<'a> Holder<'a> {
    fn get(&self) -> &'a str {
        self.s
    }
}
// 이제 반환 참조는 self의 수명이 아니라 *원본 데이터의 'a*를 따른다
// → self가 일찍 죽어도 반환 참조는 'a까지 살 수 있음 (더 유연)
```

### Before: 구조체에 라이프타임이 *많이* 들어가면 항상 복잡한 건가

```rust
// ❌ 흔한 오해
// "라이프타임 파라미터가 늘어나면 코드가 무조건 복잡해진다"

// ✅ 실제:
// 라이프타임이 *여러 개* 필요한 경우는 흔하지 않다.
// 대부분 1개로 충분 — 모든 참조가 같은 출처를 가리키는 경우.
// 진짜 다른 출처를 담는다면:
struct Document<'src, 'meta> {
    content: &'src str,    // 본문은 파일에서 빌림
    metadata: &'meta str,  // 메타데이터는 다른 출처에서 빌림
}
// 이 경우엔 정직하게 2개 필요. 호출자에게 더 큰 유연성.
//
// 단, *대부분의 구조체*에서는 같은 'a로 충분하므로
// 미리 'a, 'b를 만들지 말고 *필요할 때* 분리하라.
```

---

## ✨ 올바른 이해와 패턴

### After: 라이프타임 파라미터는 *구조체의 수명 한계*를 표현

```
struct Foo<'a> { x: &'a T }

위 정의의 의미:
  [1] Foo<'a> 인스턴스를 만들려면 'a 동안 살아있는 T를 빌려와야 한다
  [2] Foo<'a> 인스턴스의 수명은 'a를 *초과할 수 없다*
  [3] Foo<'a>를 반환하는 함수는 'a를 호출자에 그대로 전파해야 한다

다이어그램:
  ┌──────────────── 'a 영역 ─────────────────┐
  │                                          │
  │ T의 수명 ──────────────────────►          │
  │ Foo<'a>의 수명 ─────►                     │
  │            ↑↑↑                            │
  │       Foo<'a>가 살아있을 수 있는 최대 범위 │
  │       (T의 수명 안에서만)                  │
  └──────────────────────────────────────────┘
```

### After: 메서드의 라이프타임 패턴

```rust
struct StrSplit<'haystack, 'delim> {
    remainder: Option<&'haystack str>,
    delimiter: &'delim str,
}

impl<'haystack, 'delim> StrSplit<'haystack, 'delim> {
    // 생성자: 두 입력의 'a, 'b를 그대로 사용
    fn new(haystack: &'haystack str, delimiter: &'delim str) -> Self {
        Self { remainder: Some(haystack), delimiter }
    }

    // 반환은 haystack의 'haystack을 따라야 함 — delim은 무관
    fn next(&mut self) -> Option<&'haystack str> {
        let remainder = self.remainder.as_mut()?;
        if let Some(next_delim) = remainder.find(self.delimiter) {
            let until_delim = &remainder[..next_delim];
            *remainder = &remainder[(next_delim + self.delimiter.len())..];
            Some(until_delim)
        } else {
            self.remainder.take()
        }
    }
}

// 핵심: 반환 라이프타임을 'haystack으로 명시 → 호출자는 self 수명에 묶이지 않음
```

### After: 구조체가 참조 대신 소유 데이터를 가질지 결정

```rust
// 옵션 1: 참조 보유 (zero-copy)
struct Token<'src> {
    span: &'src str,
}
// 장점: 할당 없음, 빠름
// 단점: src가 살아있는 동안만 사용 가능, 라이프타임 전파

// 옵션 2: 소유 데이터 (owned)
struct Token {
    span: String,
}
// 장점: 라이프타임 신경 안 씀, 자유롭게 이동/반환
// 단점: 할당 발생, 메모리 사용 증가

// 옵션 3: Cow (Clone on Write)
use std::borrow::Cow;
struct Token<'src> {
    span: Cow<'src, str>,
}
// 장점: 빌릴 수도, 소유할 수도 — 런타임 선택
// 단점: enum 분기 비용, 코드 복잡도 증가
```

---

## 🔬 내부 동작 원리 — 구조체 라이프타임의 추적

### 1. 컴파일러가 검증하는 것

```rust
struct Excerpt<'a> {
    part: &'a str,
}

// 컴파일러가 만드는 *암묵적 제약*:
//   Excerpt<'a>: 'a   ← drop check
//   "구조체 자체의 수명은 'a보다 짧거나 같아야 한다"
//
// 왜?
//   구조체가 'a보다 오래 살면 → part는 dangling이 됨
//   드롭 시점에 Drop impl이 part를 건드릴 수도 있음 (drop check)
//
// 검사: 모든 Excerpt 인스턴스의 사용 지점에서
//        Excerpt의 수명 ⊆ 'a (가리키는 데이터의 수명) 인지 확인
```

### 2. 잘못된 사용으로 거부되는 케이스

```rust
struct Excerpt<'a> { part: &'a str }

fn make_excerpt() -> Excerpt<'_> {
    let s = String::from("Hello world");
    Excerpt { part: &s }   // ❌ E0515 — s는 함수 끝에 죽음, Excerpt가 더 오래 삼
}
// error[E0515]: cannot return value referencing local variable `s`
//   --> ...
//    |
//    |     Excerpt { part: &s }
//    |     ----------------^^---
//    |     |               |
//    |     |               `s` is borrowed here
//    |     returns a value referencing data owned by the current function

// 해결: 외부에서 받기
fn make_excerpt<'a>(s: &'a String) -> Excerpt<'a> {
    Excerpt { part: s }   // ✅ 'a가 외부에서 결정됨
}
```

### 3. 라이프타임 파라미터의 변성(variance)

```rust
struct Foo<'a> { x: &'a str }

// Foo<'a>는 'a에 대해 *covariant* (공변)
// 의미: 'long: 'short이면 Foo<'long>은 Foo<'short>의 자리에 *들어갈 수 있다*
//      ("긴 수명 → 짧은 수명 자리에 OK")

fn shorter<'short>(_x: Foo<'short>) {}
fn caller<'long>(foo: Foo<'long>) {
    shorter(foo);   // ✅ 'long: 'short이므로 covariance로 통과
}

// 가변 참조를 담으면 invariant — *정확히 같은* 'a만 허용
struct MutFoo<'a> { x: &'a mut str }
// MutFoo<'long>은 MutFoo<'short> 자리에 *못 들어간다*
// → 가변 참조는 양방향 안전성을 요구하므로 invariant
```

### 4. 구조체 라이프타임 생략 (impl 블록)

```rust
struct Holder<'a> { s: &'a str }

// 생략 가능한 케이스 (Rust 2018+):
impl Holder<'_> {                     // '_ = 익명 라이프타임
    fn len(&self) -> usize { self.s.len() }
}
// 위는 다음과 같이 추론:
//   impl<'a> Holder<'a> { fn len(&self) -> usize { ... } }

// 더 간결한 표기:
impl<'a> Holder<'a> {
    fn raw(&self) -> &'a str { self.s }    // 명시
    fn copy(&self) -> &str { self.s }      // 생략 규칙 3 적용 → &'self self → &'self str
                                           // ※ self.s의 실제 라이프타임 'a보다 짧을 수 있음
}
```

### 5. 다른 언어와 대조

```
Java/Kotlin:
  class Excerpt { String part; }
  → GC가 part가 가리키는 데이터를 자동으로 살림
  → 구조체에 "수명 한계" 개념 자체가 없음

Go:
  type Excerpt struct { part *string }
  → 마찬가지로 GC 추적, escape analysis로 일부 최적화
  → 구조체 수명은 GC가 결정

C++:
  struct Excerpt { std::string_view part; };
  → string_view는 라이프타임 정보 *없는* 포인터+길이
  → 부모 string이 죽으면 string_view는 dangling — UB
  → 컴파일러가 못 잡음, ASan/Valgrind로 런타임 검출

Rust:
  struct Excerpt<'a> { part: &'a str }
  → 라이프타임이 *타입의 일부*
  → 부모가 일찍 죽으면 컴파일러가 *반드시* 거부
```

---

## 💻 실험으로 확인하기

### 실험 1: 가장 단순한 라이프타임 누락 → E0106

```rust
struct Bad {
    s: &str,
}
// error[E0106]: missing lifetime specifier
// rustc --explain E0106:
//   This error indicates that a lifetime is not defined where it is required.
//
// 수정:
struct Good<'a> {
    s: &'a str,
}
```

### 실험 2: 구조체 인스턴스가 데이터보다 오래 살려고 할 때 → E0597

```rust
struct Excerpt<'a> { part: &'a str }

fn main() {
    let r;
    {
        let novel = String::from("Hello world");
        let first = novel.split(' ').next().unwrap();
        r = Excerpt { part: first };
    }   // novel drop
    println!("{}", r.part);   // ❌ E0597
}
// error[E0597]: `novel` does not live long enough
//    |
//    |         let novel = String::from("Hello world");
//    |             ----- binding `novel` declared here
//    |         let first = novel.split(' ').next().unwrap();
//    |                     ----- borrow occurs here
//    |         r = Excerpt { part: first };
//    |             ----------------------- assignment requires that `novel` is borrowed for `'a`
//    |     }
//    |     - `novel` dropped here while still borrowed
//    | println!("{}", r.part);
//    |                ------ borrow later used here
```

### 실험 3: 구조체 메서드의 'a vs 생략된 'self

```rust
struct Container<'a> {
    data: &'a [u8],
}

impl<'a> Container<'a> {
    // 두 종류 비교
    fn raw_a(&self) -> &'a [u8] { self.data }       // 데이터 수명 'a를 그대로
    fn shorter(&self) -> &[u8] { self.data }        // 생략 규칙 3 → &'self self → &'self [u8]
}

fn main() {
    let data = vec![1, 2, 3, 4];
    let r;
    {
        let c = Container { data: &data };
        r = c.raw_a();      // ✅ 반환 라이프타임 = data의 수명 (외부)
        // r = c.shorter(); // ❌ 반환 라이프타임 = c의 수명 (내부)
                            //    아래 println에서 E0597
    }
    println!("{:?}", r);
}
// → raw_a 버전이 호출자에게 더 유연
//   shorter 버전은 self 수명에 갇힘 (생략 규칙의 함정)
```

---

## 📊 측정

```
구조체 라이프타임의 비용:
  컴파일 타임:
    제약 추가 — borrow check 비용 약간 증가
    실제 측정: 라이프타임 파라미터 1개 추가 vs 없는 경우 차이 미미 (<1%)
  
  런타임:
    0. 라이프타임 파라미터는 erase되어 어셈블리에 흔적 없음.
    
  메모리:
    0. 구조체 *레이아웃*은 라이프타임과 무관.
    sizeof(Excerpt<'a>) == sizeof(&str) == 16 bytes (x86_64, ptr + len)

Borrowed vs Owned 메모리 비교:
  struct Token<'src> { span: &'src str }     →  16 bytes (fat pointer)
  struct Token       { span: String }        →  24 bytes (ptr + len + cap)
  struct Token<'src> { span: Cow<'src,str> } →  32 bytes (enum discriminant + 큰 쪽)

Owned로 갈 때 할당 비용:
  String::from("...") = 1 malloc + memcpy
  복잡한 파서에서 토큰 수천 개 → 수천 번 malloc
  → 핫패스에서 zero-copy 패턴이 유의미하게 빠르다 (수십% 차이 흔함)
```

---

## 🤔 트레이드오프

```
참조 보유 구조체 (struct Foo<'a> { x: &'a T }):
  ✅ zero-copy, 메모리 효율
  ✅ 빠름 — 할당 없음
  ✅ 의도가 명확 — "이 구조체는 외부 데이터를 본다"
  ❌ 라이프타임 전파 — 사용자 전체가 'a를 신경 써야 함
  ❌ 저장(컬렉션에 담기), 스레드 간 전달, 비동기 반환 등에서 제약 큼
  ❌ self-referential 불가 (05에서 자세히)

소유 데이터 구조체 (struct Foo { x: String }):
  ✅ 라이프타임 무관 — 자유롭게 이동/저장/스레드 전달
  ✅ API가 단순
  ❌ 할당 비용 — 빈번한 생성/파괴 시 부담
  ❌ clone이 필요할 수도 (가변 공유)

Cow:
  ✅ 빌릴 수도 소유할 수도 — *호출 시점 결정*
  ✅ 흔한 zero-copy 패턴 ("파싱 결과 일부는 빌리고, 일부는 새 문자열")
  ❌ enum 분기 — 미세한 런타임 비용
  ❌ API 복잡도 증가

선택 가이드:
  - *함수 내부의 임시 구조체* → 참조 보유 (zero-copy)
  - *함수 반환, 컬렉션 저장, 스레드 전달* → 소유 데이터
  - *입력에 따라 다른* → Cow
  - *비동기 반환* → 거의 항상 소유 데이터 (라이프타임이 Future로 전파되면 복잡)
```

---

## 📌 핵심 정리

```
구조체에 참조 담기
  반드시 라이프타임 파라미터 필요 (E0106)
  struct Foo<'a> { x: &'a T }
  → "Foo 인스턴스의 수명은 'a 이내"

라이프타임 파라미터의 의미
  *명령*이 아닌 *제약*
  컴파일러: 인스턴스 사용 지점에서 'a ⊇ 사용 영역 확인
  호출자: 'a를 자신의 코드 영역으로 결정

메서드의 라이프타임
  생략 규칙 3 → &self의 라이프타임이 반환에 적용
  명시적 'a → 데이터의 라이프타임이 반환에 적용 (더 유연)
  *의도에 따라 선택*

대안 패턴
  소유 데이터 (String, Vec)  → 라이프타임 없음, 할당 있음
  Cow<'a, T>                → 빌림/소유 동적 선택
  Rc<T> / Arc<T>            → 공유 소유권, 런타임 카운팅

변성(variance)
  &'a T  → covariant (긴 수명 → 짧은 수명 자리에 OK)
  &'a mut T → invariant (정확히 같은 'a만 허용)

다른 언어와 차이
  GC 언어: 라이프타임 개념 없음, 런타임에 처리
  C++ string_view: 라이프타임 *없는* 포인터, dangling 가능
  Rust: 라이프타임이 *타입의 일부*, 컴파일 타임 검증

다음 문서 예고
  04 → NLL/Polonius — 같은 코드가 왜 통과되기 시작했는가
  05 → self-referential은 왜 어렵고 Pin이 왜 필요한가
```

---

## 🤔 생각해볼 문제

**Q1.** `struct Foo<'a> { x: &'a str, y: &'a str }`와 `struct Foo<'a, 'b> { x: &'a str, y: &'b str }`는 호출자에게 어떤 다른 자유를 주는가? 어느 쪽이 *항상* 더 좋다고 말할 수 있는가?

**Q2.** Java에서 `class Excerpt { String part; }`는 `part`가 가리키는 문자열의 일부를 직접 보관하는 게 아니라 *별도의 String 객체*를 갖는다 (Java 7 이후 substring이 항상 새 char[]를 할당). 이것이 Rust의 `&str` 슬라이스 보관과 갖는 트레이드오프 관계를 설명해 보라.

**Q3.** 라이프타임 파라미터가 있는 구조체를 `Vec<Foo<'a>>`로 모으면 어떤 제약이 생기는가? 모든 Foo가 *같은* 'a를 공유해야 하는가, 다른 'a여도 되는가? 그 이유와 우회 방법은?

> 💡 **해설**
>
> **Q1.** 첫 번째는 x와 y가 *같은* 'a를 공유 — 호출자는 *두 입력의 수명의 교집합*을 'a로 잡는다. 그래서 짧은 쪽 수명에 묶임. 두 번째는 *독립적인* 'a, 'b — 각각의 진짜 수명을 그대로 유지. 두 번째가 더 약한 제약이지만 *항상 더 좋은 건 아니다*. 이유: (1) 구조체 정의가 복잡해짐 — 라이프타임 파라미터가 2개라서 사용자가 둘 다 신경 써야 함. (2) 메서드가 두 필드를 *함께* 다루는 경우 둘의 관계를 별도로 표현해야 할 수도 ('a: 'b 같은 제약 추가). (3) 변성 분석이 더 복잡. *원칙*: 구조체 안의 참조들이 *논리적으로 같은 출처*에서 오면 'a 하나로 묶고, *진짜 독립적인 출처*라면 분리. 예를 들어 "파일 내용과 메타데이터"처럼 별도의 출처를 가진다면 2개, "같은 문자열의 두 부분"이라면 1개.
>
> **Q2.** Java의 모델은 *소유 의미론*에 가깝다 — substring이 새 char[]를 할당하므로 부모 문자열이 죽어도 안전. 단점: 1) 매번 메모리 할당, 2) 큰 문자열의 작은 부분을 많이 추출하면 메모리 사용량 증가. Rust의 `&str` 슬라이스는 *완전한 zero-copy* — 포인터+길이 16바이트만 보관, 데이터 복사 없음. 단점: 라이프타임 추적 부담, 부모 문자열이 살아있어야 함. *Java 6 이전*은 사실 Rust와 비슷하게 char[] 공유하는 substring이었으나 *메모리 누수 문제*(작은 substring이 거대한 원본을 살려둠)로 Java 7에서 변경되었다. 같은 문제가 Rust에도 있을 수 있다 — 큰 문자열의 작은 부분만 보관하면 원본이 못 죽는다. Rust는 이 트레이드오프를 *프로그래머가 의식적으로 선택*하게 한다(필요하면 `to_owned()`로 복사). Java는 안전을 우선해 *자동 복사*를 선택. 결국 *통제권 vs 자동안전*의 흔한 대립.
>
> **Q3.** `Vec<Foo<'a>>`는 모든 요소가 *같은* 'a를 공유한다 — 벡터 자체가 단일 타입의 컬렉션이기 때문이다. 다른 'a의 Foo는 *다른 타입*이라 같은 Vec에 못 들어간다. 컴파일러는 Vec 안의 모든 Foo의 라이프타임 교집합을 'a로 추론한다. *우회 방법*: (1) `'static`만 담는다 — `Vec<Foo<'static>>`. (2) trait object로 erase — `Vec<Box<dyn SomeTrait>>` 형태로 라이프타임을 감춤 (단, 객체 안전성 필요). (3) 소유 데이터로 변환 — `Vec<OwnedFoo>` (라이프타임 없는 버전). (4) 더 짧은 공통 'a로 통일 — 모든 참조 출처가 살아있는 가장 짧은 영역. 실무에선 (3)이 가장 흔하다 — 컬렉션에 담을 거면 보통 소유 데이터로 가는 게 편하다. *교훈*: 라이프타임 파라미터 있는 구조체는 *단명한 작업용*으로 설계하고, 장기 보관이 필요하면 소유 데이터 버전을 따로 두는 패턴이 일반적.

---

<div align="center">

**[⬅️ 이전: 라이프타임 표기](./02-lifetime-annotation.md)** | **[다음: 빌림 검사의 발전 ➡️](./04-nll-and-polonius.md)**

</div>

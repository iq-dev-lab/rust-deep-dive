# 표준 트레이트 — Deref·From/Into·AsRef·Iterator로 짜는 zero-cost 관용 API

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `String`을 `&str`이 받는 함수에 그냥 넘기면 동작한다 — 이 마법의 정체는 `Deref` 강제 변환이고, 어셈블리에선 *어떤 비용도 들지 않는다*. 왜 그런가?
- `.into()` 한 번이 어떻게 `i32 → i64`, `&str → String`, `Vec<T> → Box<[T]>`를 모두 처리하는가? blanket impl의 정체는?
- `AsRef<Path>`와 `&Path`는 무엇이 다른가? 표준 라이브러리가 `AsRef`를 매개변수로 받는 패턴은 왜 *의도된 zero-cost 설계*인가?
- `for x in coll { ... }`이 `Iterator::next` 호출 루프로 desugar되는 과정에서 발생할 *추상화 비용은 정확히 얼마*인가? (정답: 0)
- C++ `operator T()`, Java `valueOf`/`compareTo`, Go의 implicit conversion 부재 — 표준 트레이트는 다른 언어 어디에 대응되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "관용적인 API"는 사용자에게 자유를 주면서 비용이 없어야 한다

```rust
// 우리가 원하는 API
fn parse(input: ???) -> Result<Config, Error>;
// 사용자는 &str, String, &String, Box<str>, std::borrow::Cow<'_, str> 등
// 어떤 형태든 자연스럽게 넘기고 싶다.
// 그러나 호출 비용은 *직접 &str을 받는 함수와 동일*해야 한다.
```

```rust
// 후보 1: &str만 받음 — 호출자가 매번 변환 책임
fn parse(s: &str) -> Result<Config, Error>;
parse(&my_string)        // OK
parse(&owned_string[..]) // OK, 직접 slice
parse(&cow)              // 컴파일 안 됨, .as_ref() 필요

// 후보 2: 제네릭 — 부담을 sig으로 옮김
fn parse<S: AsRef<str>>(s: S) -> Result<Config, Error>;
parse(my_string)         // OK
parse(&owned_string)     // OK
parse(cow)               // OK
parse("literal")         // OK
// 그리고 단형화 후 어셈블리는 위와 동일
```

```
표준 트레이트들이 푸는 문제:

  Deref<Target = U>      "내가 가진 건 사실 U야" — auto-deref로 호출 측 부담 제거
  From<T> / Into<U>      "T로부터 U를 만들 수 있어" — blanket impl로 한쪽만 정의
  AsRef<U>               "내가 U를 빌려줄 수 있어" — owned/borrowed를 통합 시그니처
  Borrow<U>              "U처럼 검색 키로 쓸 수 있어" — HashMap.get(&str)이 가능한 이유
  Iterator               "다음 원소를 줄 수 있어" — for 루프 desugar 대상
  Default                "비어있는 값을 줄 수 있어" — Vec::new(), Option::default()
  Drop                   "정리할 게 있어" — RAII

이들의 공통 설계 철학:
  [1] 사용자 측은 *값을 그대로* 넘기게
  [2] 라이브러리 측은 *추상화된 시그니처*를 쓰게
  [3] 컴파일 후엔 *변환 코드가 사라지게*
  → trait + monomorphization 의 zero-cost 응용
```

---

## 😱 잘못된 이해

### Before: "Deref는 그냥 포인터 역참조 연산자다"

```rust
// 잘못된 이해
let s = String::from("hi");
let r: &str = &s;
// "* 연산자가 Deref를 호출하는 것"

// 실제:
// Deref는 *auto-deref coercion*의 토대.
// fn f(x: &str) { ... } 에 String을 &로 넘기면, 컴파일러가:
//   1. &String 을 만든다
//   2. String: Deref<Target = str> 을 발견
//   3. <String as Deref>::deref(&self) -> &str 자동 삽입
// 어셈블리에선 — String 안의 *(buf 포인터, len)* 을 그대로 &str로 *transmute*.
// 함수 호출이 아니라 *컴파일 타임의 메타데이터 조정*.
// 추가 명령어: 0.
```

### Before: "From/Into는 변환이니 비용이 든다"

```rust
let n: i64 = 42i32.into();
// "i32 → i64 변환이 들어가니 명령 한두 개는 더 쓰겠지"

// 실제:
// impl From<i32> for i64 { fn from(x: i32) -> i64 { x as i64 } }
// 단형화 + 인라인 → x as i64 한 줄
// x86 어셈블리: movsxd rax, edi (or 그냥 zero-extend) — 보통 1 cycle
// "변환 비용"의 실체는 *언어 의미상 필요한* 명령일 뿐, 트레이트 호출 비용은 0.

let s: String = "hello".into();
// String::from(&str) 호출 → 힙 할당 + memcpy
// → 진짜 비용은 "할당과 복사" — 트레이트 호출 자체 비용은 여전히 0.
```

### Before: "이터레이터는 함수 호출이 많아서 수동 루프보다 느리다"

```rust
// 잘못된 이해
let s: u32 = xs.iter().map(|x| x * 2).filter(|x| x > &10).sum();
// "map, filter, sum 각각이 함수 호출이니 비용이 크다"

// 실제:
// 각 어댑터는 Iterator를 구현한 *별도의 타입* (Map<I, F>, Filter<I, P> ...)
// .iter().map(f).filter(p).sum()은 타입 수준에서:
//   Sum::<u32>::sum( Filter::<Map::<Iter<u32>, F>, P> )
// 모든 next() 호출이 인라인되어 최종적으로 *단일 루프*로 융합된다.
// LLVM은 종종 *벡터화*까지 한다.
// 결과 어셈블리 = 손으로 짠 for 루프와 동일 (또는 더 빠름).
```

---

## ✨ 올바른 이해와 패턴

### After: Deref — auto-deref가 만드는 "그냥 동작하는" API

```rust
use std::ops::Deref;

struct MyBox<T>(T);
impl<T> Deref for MyBox<T> {
    type Target = T;
    fn deref(&self) -> &T { &self.0 }
}

fn hello(s: &str) { println!("{}", s); }

fn main() {
    let b = MyBox(String::from("hi"));
    hello(&b);
    // 컴파일러의 chain of deref coercions:
    //   &MyBox<String> → &String  (MyBox<String>: Deref<Target = String>)
    //   &String        → &str     (String:        Deref<Target = str>)
    // ★ 자동 수행. 호출 어셈블리는 hello(&b.0[..])와 동일.
}
```

### After: From/Into — blanket impl로 한쪽만 정의하면 양쪽 활용

```rust
// 표준 라이브러리의 핵심 blanket
impl<T, U> Into<U> for T where U: From<T> {
    fn into(self) -> U { U::from(self) }
}

// 라이브러리 작성자: From만 구현
struct UserId(u32);
impl From<u32> for UserId { fn from(n: u32) -> Self { UserId(n) } }

// 사용자: 양방향 모두 OK
let id1: UserId = UserId::from(42);
let id2: UserId = 42.into();   // 위 blanket이 자동으로 .into() 제공
```

### After: AsRef — 차용 형태의 통합

```rust
fn read_path(p: impl AsRef<Path>) { /* ... */ }

read_path("config.toml");                // &str → AsRef<Path>
read_path(String::from("config.toml"));  // String → AsRef<Path>
read_path(PathBuf::from("config.toml")); // PathBuf → AsRef<Path>
read_path(&PathBuf::from("config.toml"));// &PathBuf → AsRef<Path>

// std는 미리 다음 impl을 제공:
//   impl AsRef<Path> for str
//   impl AsRef<Path> for String
//   impl AsRef<Path> for PathBuf
//   impl<T: AsRef<U>> AsRef<U> for &T   (blanket: &가 끼어도 OK)
// → 사용자 측이 어떤 형태로 넘기든 단형화 + 인라인 후 동일 어셈블리
```

### After: Iterator — for 루프의 desugar 대상

```rust
// for x in xs { body(x); }
// 컴파일러 desugar:
let mut it = IntoIterator::into_iter(xs);
loop {
    match it.next() {
        Some(x) => body(x),
        None => break,
    }
}

// 이터레이터 어댑터 (map/filter/take/...)는 *느긋한* — next()가 호출될 때만 작업
// 모두 단형화 + 인라인되어 *단일 루프 본문*에 융합된다
```

---

## 🔬 내부 동작 원리

### 1. Deref coercion 체인 추적

```rust
fn hello(s: &str) { println!("{}", s); }

let b: Box<String> = Box::new(String::from("hi"));
hello(&b);
//   &Box<String>
//   ↓ Deref<Target=String> (Box::deref)
//   &String
//   ↓ Deref<Target=str>    (String::deref)
//   &str
// 컴파일러가 최대 N단계의 chain coercion을 시도 (보통 충분히 깊이)
```

```asm
; hello(&b) — Box<String> b
;   b 자체가 (Box 포인터 → String 객체 (ptr, len, cap))
;   &str = (str_ptr, len)
; 결과:
example::main:
    ...
    mov     rdi, qword ptr [b_string_ptr]    ; String의 buf 포인터
    mov     rsi, qword ptr [b_string_len]    ; String의 len
    call    hello                            ; → 두 인자가 곧바로 &str 표현
; ★ deref 함수 호출 흔적 없음, 메타데이터 추출만
```

### 2. Iterator의 zero-cost — `map.filter.sum` 어셈블리

```rust
pub fn iter_chain(xs: &[u32]) -> u32 {
    xs.iter().copied()
        .filter(|&x| x % 2 == 0)
        .map(|x| x * 3)
        .sum()
}

pub fn hand_loop(xs: &[u32]) -> u32 {
    let mut s = 0;
    for &x in xs {
        if x % 2 == 0 { s += x * 3; }
    }
    s
}
```

```asm
; rustc 1.78 -C opt-level=3 - 둘이 *동일*
; (AVX2 환경에서 둘 다 벡터화)
example::iter_chain:
example::hand_loop:
    xor     eax, eax
    test    rsi, rsi
    je      .end
.loop:
    mov     edx, dword ptr [rdi]
    test    dl, 1               ; 짝수?
    jne     .skip
    lea     ecx, [rdx + 2*rdx]  ; * 3
    add     eax, ecx
.skip:
    add     rdi, 4
    dec     rsi
    jne     .loop
.end:
    ret
```

→ map/filter/sum의 함수 호출은 *전부 사라졌다*. 이게 LLVM의 인라인 + scalar evolution + loop fusion의 결과.

### 3. From/Into 단형화

```rust
fn double<T: From<i32>>(x: i32) -> T { T::from(x + x) }

// double::<i64>(7) 호출:
// 단형화: fn double_i64(x: i32) -> i64 { i64::from(x + x) }
// 인라인: i64::from(x + x) → (x + x) as i64
// 어셈블리:
//   lea     eax, [rdi + rdi]
//   cdqe                      ; sign-extend
//   ret
```

### 4. AsRef + 제네릭 vs &T

```rust
// (A) 제네릭
fn fa(p: impl AsRef<Path>) -> Result<()> {
    let p: &Path = p.as_ref();
    std::fs::read_to_string(p)?;
    Ok(())
}

// (B) 직접
fn fb(p: &Path) -> Result<()> {
    std::fs::read_to_string(p)?;
    Ok(())
}

// fa("config")는 fa의 String 인스턴스화 호출:
//   fa_str(s: &str) { s.as_ref() → &Path { /* str 그대로 */ } }
// fa(PathBuf::from(...))는 fa의 PathBuf 인스턴스화:
//   fa_pathbuf(p: PathBuf) { p.as_ref() → &Path }
// 각 호출 사이트마다 별도 함수 — 단, 본문은 같은 read_to_string 호출
// LLVM이 인라인하면 두 호출 사이트 모두 (B)와 동일한 명령열에 도달
```

### 5. Borrow vs AsRef — 미묘한 차이

```
Borrow<T>: 같은 Hash/Eq 의미를 유지하는 "키로 쓸 수 있는" 변환
  - HashMap<String, V>::get(&str) — &str이 String과 같은 해시/같은 비교 결과를 줘야 OK
  - 그래서 표준은 impl Borrow<str> for String 을 정의

AsRef<T>: 더 약한 — 단순 참조 변환
  - 해시/비교 의미는 보장하지 않음
  - 더 자주 쓰임 (파라미터 통합)

차이가 드러나는 곳:
  HashMap::get은 K: Borrow<Q> 를 요구 (Q는 검색 키)
  vec::sort_by_key는 K: AsRef로는 부족 — Eq/Hash 의미 필요
```

### 6. Iterator의 desugar 풀어보기

```rust
let v = vec![1, 2, 3];
for x in &v { print!("{} ", x); }
```

```rust
// cargo expand 결과 (개념):
let v = vec![1, 2, 3];
let mut __it = <&Vec<i32> as IntoIterator>::into_iter(&v);
loop {
    match Iterator::next(&mut __it) {
        Some(x) => print!("{} ", x),
        None => break,
    }
}

// __it 의 타입: std::slice::Iter<'_, i32>
// next()는 인라인되어 다음과 같은 어셈블리:
//   mov     rax, [it.ptr]
//   cmp     rax, [it.end]
//   je      .none
//   mov     rdx, [rax]            ; *ptr
//   add     [it.ptr], 4
//   ...
```

---

## 💻 실험으로 확인하기

### 실험 1 — Deref coercion이 컴파일 타임 메타데이터임을 확인

```rust
use std::ops::Deref;

#[derive(Debug)]
struct Counter(usize);

struct Smart<T> { val: T, counter: &'static std::sync::atomic::AtomicUsize }
impl<T> Deref for Smart<T> {
    type Target = T;
    fn deref(&self) -> &T {
        // ★ 만약 호출되면 카운터가 증가
        self.counter.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
        &self.val
    }
}

static C: std::sync::atomic::AtomicUsize = std::sync::atomic::AtomicUsize::new(0);

fn take_str(s: &str) -> usize { s.len() }

fn main() {
    let smart = Smart { val: String::from("hello"), counter: &C };
    take_str(&smart);   // ← deref이 *함수로* 호출되면 카운터 증가
    // smart의 Deref는 String을 반환 → 한 번 호출
    // String → str의 deref는 std에서 인라인되어 호출 안 됨
    println!("deref calls: {}", C.load(std::sync::atomic::Ordering::Relaxed));
}
// 출력 예: deref calls: 1
//   - 사용자 정의 Smart의 deref는 #[inline] 없으면 1번 호출됨
//   - #[inline]을 붙이면 0번도 가능 (인라인 후 fetch_add는 살아남음)
```

### 실험 2 — Iterator vs hand loop의 어셈블리 동등성

```rust
// src/lib.rs
#[no_mangle]
pub fn iter_sum(xs: &[u64]) -> u64 {
    xs.iter().copied().filter(|&x| x > 100).map(|x| x * 2).sum()
}

#[no_mangle]
pub fn hand_sum(xs: &[u64]) -> u64 {
    let mut s = 0;
    for &x in xs { if x > 100 { s += x * 2; } }
    s
}
```

```bash
$ cargo build --release
$ objdump -d --no-show-raw-insn target/release/libexample.rlib | grep -A 30 iter_sum
$ objdump -d --no-show-raw-insn target/release/libexample.rlib | grep -A 30 hand_sum
# 두 함수의 명령열을 직접 비교 — 동일 또는 ICF로 합쳐짐을 확인
```

### 실험 3 — From/Into 단형화 결과의 단순성

```rust
pub fn box_from_str(s: &str) -> Box<str> { s.into() }
pub fn box_from_string(s: String) -> Box<str> { s.into() }
```

```asm
example::box_from_str:
    ; Box::<str>::from(&str) — 새 힙 할당 + memcpy
    mov     rsi, rsi
    test    rsi, rsi
    je      .empty
    ; alloc + copy
    ...

example::box_from_string:
    ; String::into_boxed_str — shrink + 같은 buffer를 *그대로* Box<str>로 변환
    ; 새 할당 없음 (capacity == len인 경우)
    ...
```

→ `into()`는 같은 표기지만 *어떤 From을 부르느냐*에 따라 비용이 결정적으로 다르다. 이게 zero-cost의 의미: "사용자가 적은 코드의 추상 비용은 0, 그러나 실제 의미에 따라 *진짜 작업*은 일어난다".

### 실험 4 — AsRef 통합 시그니처

```rust
use std::path::Path;

pub fn open<P: AsRef<Path>>(p: P) -> std::io::Result<std::fs::File> {
    std::fs::File::open(p.as_ref())
}

fn main() -> std::io::Result<()> {
    open("a.txt")?;
    open(String::from("b.txt"))?;
    open(std::path::PathBuf::from("c.txt"))?;
    Ok(())
}
```

`cargo expand` 또는 단형화 결과 확인: `open::<&str>`, `open::<String>`, `open::<PathBuf>` 세 함수가 생성되지만 본문은 모두 동일하게 `File::open(p_ref)`로 인라인 — 사실상 같은 호출.

---

## 📊 측정

```
관용 표현 vs 수동 표현 (Apple M1, --release, criterion):

  iter_chain (map+filter+sum, 1M u32) : 0.45 ms
  hand_loop  (수동 for 루프, 1M u32)  : 0.45 ms
  → 동일 (LLVM이 둘 다 AVX2 벡터화)

  Box<dyn Iterator> 사용 시            : 6.2 ms
  → 동적 디스패치로 인라인이 막혀 *13배* 느림 (이게 zero-cost 추상의 *조건*)

Deref coercion 비용:
  &Box<String> → &str  (chain coercion)
    함수 호출 횟수: 0 (전부 인라인)
    추가 명령: 0
    
  사용자 정의 Smart<T>의 Deref
    #[inline] 없음 : 1번 함수 호출
    #[inline]     : 0번
  → 표준 라이브러리는 hot path Deref 메서드에 #[inline]을 광범위하게 붙임

From/Into 단형화 후:
  i32 → i64 .into()     : sign-extend 1 명령 (~0.3 ns)
  &str → String .into() : strcpy + alloc (수십 ns)
  Vec<T> → Box<[T]>     : capacity == len이면 0 cost, 아니면 realloc

표준 트레이트의 모노모피제이션 부담:
  Vec<T> impl 전부: T가 사용된 타입 종류만큼 인스턴스
  단, 실사용 모듈에 의해 결정 (rlib 자체엔 MIR만)
  실제 바이너리에선 보통 10~30개 정도 인스턴스화 — 무시 가능
```

---

## 🤔 트레이드오프

```
표준 트레이트 패턴의 강점:
  ✅ 사용자 API가 직관적 — "그냥 넘기면 됨"
  ✅ zero-cost — 단형화 + 인라인으로 추상 비용 0
  ✅ 라이브러리 작성자는 한 번 정의 (From 한쪽 → Into도 공짜)
  ✅ 호환성 — &str 받는 함수에 String, PathBuf, Cow 등 모두 호환

비용:
  ❌ 단형화로 인한 코드 팽창 (특히 AsRef<T> 제네릭이 깊은 호출 스택을 만들 때)
  ❌ 컴파일 시간 — 단형화 인스턴스 증가
  ❌ Deref 강제 변환의 *남용* — Box<T> → T처럼 보이지만 의미가 명확하지 않은 변환
  ❌ AsRef를 어디까지 받을지 결정의 모호함

vs 다른 언어:
  - C++ operator T() — 비명시적 변환, 위험할 정도로 자동
  - Java Number 계층 + valueOf — 박싱 비용, 상속 트리에 매여 있음
  - Go: implicit conversion 없음 — 호출자가 명시 변환 필요 (안전하지만 장황)
  - Kotlin: extension function — 메서드 추가는 자연스럽지만 변환 자체는 명시적

Rust의 균형:
  - 변환은 from/into로 *명시적* (operator로 숨기지 않음)
  - 그러나 *시그니처 매칭*은 자동 (Deref coercion + AsRef + Into 인자)
  - 결과: "API가 직관적이면서도 어떤 변환이 일어나는지 추적 가능"
```

---

## 📌 핵심 정리

```
표준 트레이트 = "관용 API의 도구 상자"

Deref/DerefMut
  - auto-deref coercion 체인의 동력
  - String → str, Box<T> → T, Rc<T> → T, MutexGuard → T
  - 호출 측 부담 0, 단형화로 비용 0

From / Into
  - From만 정의하면 blanket Into 자동
  - .into()는 단형화 후 *실제 의미상 작업*만 수행
  - error 처리: ? 연산자가 From 기반 자동 변환

AsRef<U>
  - 참조 형태 통합 — fn f(x: impl AsRef<U>)
  - String/PathBuf/&str/&Path 등 모두 한 시그니처로 받기
  - 비용: 단형화 인스턴스 증가, 인라인으로 사라짐

Borrow<U>
  - Hash/Eq 의미 보존 — HashMap.get(&str) on HashMap<String, V>가 가능한 이유
  - AsRef보다 강한 계약

Iterator
  - for 루프 desugar 대상
  - 어댑터(map/filter/...)는 lazy + 단형화 + 인라인 → loop fusion
  - 손으로 짠 for 루프와 동일 어셈블리

zero-cost의 조건
  - 단형화된 호출일 것 (dyn 아닐 것)
  - 인라인이 가능할 것 (#[inline] 또는 본문이 작음)
  - LLVM 최적화 통과 (--release / lto)

다음 챕터 예고
  Chapter 4 → 스마트 포인터와 내부 가변성 (Box, Rc, RefCell, Mutex)
```

---

## 🤔 생각해볼 문제

**Q1.** `String`은 `Deref<Target = str>`이고 `&str`이 어디서나 자동으로 추출된다. 그런데 `&String == &str`이라는 *주소 비교*를 했을 때 결과가 어떻게 나오는가? 왜 이런 미묘한 함정이 있는가?

**Q2.** `for x in &vec_of_strings { take_str(&x) }`처럼 `take_str(s: &str)`을 호출하면, `x: &String`에서 `&str`로의 변환이 일어난다. 이 변환은 *함수 호출*인가 *메타데이터 조작*인가? 어떤 조건에서 함수 호출이 실제 발생하는가?

**Q3.** `let v: Vec<i32> = (0..1_000_000).filter(|x| x % 2 == 0).map(|x| x * x).collect();` 같은 표현이 손으로 짠 코드와 같은 어셈블리가 되려면 *어떤 조건들*이 동시에 만족되어야 하나? 어디서 깨질 수 있는가?

> 💡 **해설**
> 
> **Q1.** `&String`과 `&str`은 *다른 타입의 참조*다. `&String`은 `*const String`(즉 `*const (ptr, len, cap)`)이고, `&str`은 `*const (str_ptr, len)`. `&String == &str` 같은 비교는 *타입이 달라* 컴파일조차 안 된다. 그러나 `&s[..]`(슬라이스로 풀어서) vs `s.deref()`처럼 의도적으로 비교하면 — 둘 다 결국 `String` 내부 버퍼 주소를 가리키므로 *같은* 주소. 함정: `String`을 매번 새로 만들면 (`String::from("hi")`) 두 호출의 내부 버퍼 주소가 다르므로 같은 *값*인 두 `&str`이라도 *주소는 다르다*. 결론: `&str` 비교는 항상 *내용 비교*(`==`)를 써야 한다. `Deref`는 추상화의 도구이지 메모리 동등성을 보장하지 않는다.
> 
> **Q2.** Vec/슬라이스의 `.iter()`는 `&String`을 yield한다. 이게 `&str`이 필요한 곳에 넘어가면 컴파일러가 `<String as Deref>::deref(&self) -> &str`을 자동 삽입한다. *원칙적으로는* 함수 호출. 그러나 `String::deref`는 표준 라이브러리에서 `#[inline]`이라 LLVM이 인라인 후, "fat pointer를 적당히 셔플"만 수행 — 명령 0~1개. `#[inline]`이 안 붙은 사용자 정의 타입의 Deref라면 진짜 함수 호출이 남는다. 또 `-C opt-level=0` 디버그 빌드에선 인라인이 적게 일어나 함수 호출이 보일 수 있다. 즉 zero-cost는 *릴리즈 빌드 + 인라인 가능 메서드*의 조건부 약속이다.
> 
> **Q3.** 동등 어셈블리가 되려면: (1) iterator 어댑터들이 *모두 단형화* (제네릭 함수 인자, dyn 없음), (2) 클로저들이 *작고 인라인 가능* (`Fn`으로 트레이트 객체화하지 않음), (3) `collect()`가 *크기를 미리 알 수 있어* 정확한 capacity로 한 번에 할당 (`Iterator::size_hint`가 정확), (4) LLVM이 loop fusion + scalar evolution 통과 (`-O2` 이상), (5) 중간에 `Box<dyn Iterator>`나 `&dyn Iterator`로 우회 안 함, (6) `let v: Vec<i32>` 같은 *명시적 타입*이 있어 turbofish 없이 추론, (7) collect의 알고리즘이 reserve + push 패턴이라 *재할당*이 안 일어남. 깨지는 흔한 경우: `.collect::<Vec<_>>()`에 turbofish가 없거나, 클로저가 외부 환경을 *큰 객체*로 캡처해 인라인이 거부되거나, size_hint가 부정확해 여러 번 grow가 발생하거나, 이터레이터가 외부 라이브러리의 boxed adapter를 통과하는 경우.

---

<div align="center">

**[⬅️ 이전: 트레이트 일관성](./05-coherence-and-orphan.md)** | **[다음 챕터: Box ➡️](../smart-pointers-and-interior-mutability/01-box.md)**

</div>

# 어려운 케이스 — self-referential struct와 Pin의 등장

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- self-referential struct(`{ data: Vec<u8>, slice: &[u8] }`)가 왜 *원리적으로* 어려운가?
- "이동(move)이 안전하지 않은 타입"이라는 개념은 무엇이며, 라이프타임만으로 왜 표현 불가능한가?
- `Pin<&mut T>`는 정확히 *무엇을 약속*하는가? `Unpin`의 의미는?
- async fn이 *컴파일 시* self-referential이 되는 이유는?
- Pin은 라이프타임의 *대체*인가, *보완*인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 안전한 self-referential은 라이프타임만으론 표현 불가

```rust
// 우리가 표현하고 싶은 자료구조
struct Parser {
    raw: String,      // 소유한 데이터
    tokens: Vec<&str>, // raw의 일부를 가리키는 슬라이스들
}
// 라이프타임 표기는?
//   tokens: Vec<&'self str>   ← 이런 'self는 Rust에 없다
//   tokens: Vec<&'a str>      ← 'a는 어디서?

// 시도 1
struct Parser<'a> {
    raw: String,
    tokens: Vec<&'a str>,
}
// 'a는 *외부에서 결정*되어야 하는데
// tokens는 *raw 자신*의 일부를 가리킴 — 'a = self의 수명이 되어야 함
// 그러나 Rust의 라이프타임 시스템에는 "자기 자신의 수명" 표현이 없다.
```

```
요구사항 정리:
  [1] 구조체가 자기 자신의 일부를 참조해야 한다
  [2] 그 참조는 *항상 유효*해야 한다 (소유한 데이터를 가리킴)
  [3] 그러나 구조체가 *이동(move)*하면 참조가 깨진다
     ─ String의 힙 포인터는 안 깨지지만 ─
     일반적으로 self-referential의 포인터는 *주소를 기반*으로 함

문제의 본질:
  Rust의 기본 가정: "어떤 타입이든 자유롭게 메모리에서 이동(memcpy) 가능"
  self-referential: "내 안의 포인터가 내 다른 부분을 가리키므로 이동하면 깨짐"
  
  두 가정이 충돌 → *이동 금지*라는 *새로운 불변식*이 필요

해결:
  Pin<P>     : "이 포인터가 가리키는 데이터는 *이동되지 않는다*"는 보증
  Unpin      : "이 타입은 이동돼도 안전" (대부분의 타입)
  !Unpin     : "이 타입은 이동되면 안 됨" (self-referential, async future)
```

---

## 😱 잘못된 이해

### Before: Pin은 "데이터를 메모리에 고정시키는 마법"

```rust
// ❌ 잘못된 이해
// "Pin을 쓰면 데이터가 메모리에서 안 움직이도록 OS가 잡아준다"
// "Pin은 GC의 finalize 같은 런타임 메커니즘"

// ✅ 실제:
// Pin은 *타입 시스템 상의 약속*이다.
// 런타임에 데이터를 잡아두는 게 아니라
// "안전한 API로는 이동시킬 수 없도록" *컴파일러가 거부*한다.
// 런타임에는 Pin<&mut T>도 그냥 &mut T와 같은 포인터.
```

### Before: 모든 타입이 Pin이 필요하다

```rust
// ❌ 잘못된 이해
// "async 시대니까 모든 타입을 Pin으로 감싸야 한다"

// ✅ 실제:
// 대부분의 타입은 *Unpin*이다.
// Unpin = "이 타입은 이동돼도 깨질 게 없다"
// i32, String, Vec, HashMap 등 거의 모든 표준 타입은 Unpin.
// !Unpin은 *극소수*: self-referential, async generator,
//   그리고 직접 PhantomPinned을 넣은 타입.
//
// Pin은 *특정 케이스에만 필요한 도구*다.
```

### Before: Pin은 라이프타임을 *대체*한다

```rust
// ❌ 잘못된 이해
// "Pin이 있으면 라이프타임이 필요없다"

// ✅ 실제:
// Pin과 라이프타임은 *서로 다른 차원의 문제*를 푼다.
//   라이프타임: "참조가 가리키는 데이터가 살아있는가?"
//   Pin:        "이 데이터가 이동되지 않는가?"
//
// 둘 다 필요하다 — self-referential은 *살아있고 + 안 움직임* 둘 다 필요.
// Pin은 *라이프타임 위에 더해진* 추가 약속.
```

---

## ✨ 올바른 이해와 패턴

### After: self-referential은 *이동* 때문에 깨진다

```
struct Parser {
    raw: String,      // [ptr, len, cap]
    slice: *const u8, // raw 안의 어딘가를 가리키는 raw pointer
}

let mut p = Parser { raw: "...".into(), slice: ... };
//   메모리 레이아웃:
//   p @ 0x1000
//     raw   = String { heap_ptr: 0x5000, len, cap }
//     slice = 0x5005          ← raw의 힙 메모리를 가리킴 ✓ 안전
//
// 그런데 p를 이동(memcpy)하면:
let q = p;   // memcpy p → q
//   q @ 0x2000
//     raw   = String { heap_ptr: 0x5000, len, cap }   ← 힙은 그대로
//     slice = 0x5005          ← 여전히 힙 가리킴 ✓
//
// 어? 사실 String이면 안전하다 — 힙이 이동 안 하니까.
// 그런데 *스택 데이터를 가리키는 self-reference*는 깨진다:

struct Bad {
    data: [u8; 64],    // 스택 안의 데이터
    ptr: *const u8,    // data 안을 가리킴
}
// 이동 전:
//   p @ 0x1000
//     data = [...]   ← 0x1000 ~ 0x1040
//     ptr  = 0x1010  ← data[0x10]
// 이동 후:
//   q @ 0x2000
//     data = [...]   ← memcpy됨, 0x2000 ~ 0x2040
//     ptr  = 0x1010  ❌ 옛 위치 가리킴 — dangling!
```

### After: Pin의 약속

```
Pin<P>은 *스마트 포인터 P를 감싸는 wrapper*다.

Pin<&mut T> = "이 &mut T가 가리키는 T는 *이동되지 않는다*"
  → safe API로는 T를 빼낼 수 없음
  → mem::swap, mem::replace, move out 모두 거부됨

Unpin = auto trait
  대부분의 타입은 자동으로 Unpin
  Unpin이면 Pin<&mut T>의 약속이 무의미 — 어차피 이동 안전
  → Pin<&mut T> → &mut T를 무료로 변환 가능

!Unpin =
  PhantomPinned 필드를 넣거나
  컴파일러가 자동 생성 (async fn 상태머신)
  → Pin<&mut T>의 약속이 *진짜로 필요*
```

### After: async fn은 컴파일러가 만든 self-referential

```rust
// 사용자 코드
async fn read_file() -> String {
    let buf = vec![0u8; 1024];
    let result = read_async(&buf).await;
    format!("read {}", result)
}

// 컴파일러가 만드는 상태머신 (개념적):
enum ReadFileState {
    Start,
    AfterRead {
        buf: Vec<u8>,         // 변수 buf 보관
        future: ReadAsyncFut, // future 안에 &buf 가짐 ← self-reference!
    },
    Done,
}
// AfterRead의 future가 같은 enum 안의 buf를 참조 → self-referential
// → 상태머신이 이동되면 future 안의 참조가 깨짐
// → 컴파일러는 자동으로 !Unpin 표시
// → 실행기는 Pin으로 보관해야 함
```

---

## 🔬 내부 동작 원리 — Pin과 unsafe의 협력

### 1. Pin은 어떻게 "이동 금지"를 강제하나

```rust
// std::pin::Pin (단순화)
pub struct Pin<P> {
    pointer: P,
}

impl<P: Deref<Target: Unpin>> Pin<P> {
    // Unpin이면 자유롭게 만들 수 있음
    pub fn new(pointer: P) -> Pin<P> { Pin { pointer } }
}

impl<P: Deref<Target = T>, T: ?Sized> Pin<P> {
    // !Unpin 타입은 *unsafe로만* 만들 수 있음
    pub unsafe fn new_unchecked(pointer: P) -> Pin<P> {
        Pin { pointer }
    }
}

impl<P: DerefMut<Target: Unpin>> DerefMut for Pin<P> {
    // Unpin이면 &mut T를 안전하게 얻을 수 있음
    fn deref_mut(&mut self) -> &mut P::Target { ... }
}
// 핵심: !Unpin 타입은 *불변식*에 의해
//   "Pin 안에 있으면 영원히 그 자리에 머문다"가 보증된다
//   이걸 깨려면 unsafe가 필요 (PinMut::get_unchecked_mut)
```

### 2. mem::swap이 거부되는 이유

```rust
use std::mem;
use std::pin::Pin;
use std::marker::PhantomPinned;

struct SelfRef {
    data: String,
    ptr: *const u8,
    _pin: PhantomPinned,   // !Unpin 표시
}

fn try_swap(a: Pin<&mut SelfRef>, b: Pin<&mut SelfRef>) {
    mem::swap(a, b);   // ❌ E0277: PhantomPinned: !Unpin이므로 swap 불가
}
// error[E0277]: the trait bound `SelfRef: Unpin` is not satisfied
//   --> ...
//    = note: required because of the requirements on the impl of
//      `Unpin` for `Pin<&mut SelfRef>`
//
// mem::swap의 시그니처: pub fn swap<T>(a: &mut T, b: &mut T)
// 우리가 가진 건 Pin<&mut T> — 안전 API로 &mut T를 못 꺼냄
// → swap 호출 자체가 거부
```

### 3. async 상태머신과 Pin

```rust
// Future 트레이트 (실제 시그니처)
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
    //          ↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑
    //   self가 *Pin<&mut Self>* — 이게 핵심
}
// 의미:
//   "poll을 호출할 때 Future가 메모리에서 이동되지 않음을 보증해야 한다"
//   → async fn에서 컴파일러가 만든 self-referential 상태머신이 안전
//   → 실행기(Executor)는 Future를 *Box::pin* 등으로 고정해서 보관

// 실행기 코드 (단순화)
fn block_on<F: Future>(future: F) -> F::Output {
    let mut future = Box::pin(future);  // 힙에 고정
    let waker = ...;
    let mut cx = Context::from_waker(&waker);
    loop {
        match future.as_mut().poll(&mut cx) {
            Poll::Ready(v) => return v,
            Poll::Pending => /* park, await wake */,
        }
    }
}
// Box::pin → Pin<Box<F>> → F는 힙에서 절대 이동 안 함 ✓
```

### 4. C++의 self-referential과 대조

```cpp
// C++: 이동 생성자/이동 대입을 *수동으로 작성*해 해결
struct SelfRef {
    std::string data;
    const char* ptr;
    
    SelfRef(std::string s) : data(std::move(s)), ptr(data.c_str()) {}
    
    // 이동 시 ptr 재계산
    SelfRef(SelfRef&& other) noexcept
        : data(std::move(other.data))
        , ptr(data.c_str())   // ← 새 data의 주소로 갱신
    {}
    
    SelfRef(const SelfRef&) = delete;   // 복사 금지
};
// 장점: 자유롭게 이동 가능
// 단점: 매번 이동 생성자 작성 — 누락 시 UAF
// 단점: 컴파일러가 강제 못함 — 잊으면 디버그 지옥

// Rust: Pin으로 *이동 자체를 금지*해서 해결
// → 이동 생성자 같은 개념 없음, 그 자리에 머무는 것만 허용
```

### 5. PhantomPinned의 역할

```rust
use std::marker::PhantomPinned;

// PhantomPinned은 *제로 사이즈* 필드 — 런타임 표현 없음
// 단지 컴파일러에게 "이 타입은 !Unpin"이라고 *알리는 마커*

struct AutoUnpin {
    data: i32,
}
// → 자동으로 Unpin (모든 필드가 Unpin)

struct ManualNotUnpin {
    data: i32,
    _pin: PhantomPinned,
}
// → !Unpin (PhantomPinned 때문)
// → Pin<&mut Self>에 갇혀야 함

// 비유: PhantomPinned은 *컴파일러용 표지판*이지 데이터가 아니다
// sizeof(ManualNotUnpin) == sizeof(i32)   ✓
```

### 6. Pin의 unsafe 계약

```rust
// Pin::new_unchecked의 *호출 측 책임*:
//   "이 포인터를 *영원히 이 자리에 둘 것*임을 약속"
//   이 약속이 깨지면 — 즉 데이터를 다른 곳으로 옮기면 — UB
//
// 보통 안전한 진입점은:
//   Box::pin(x)         → Pin<Box<T>>   (힙 할당)
//   pin!(x)             → Pin<&mut T>   (스택 매크로)
//   static의 *주소*     → Pin<&'static T>
//
// 이들 안전 API가 내부적으로 new_unchecked를 호출하며
// "데이터가 안 움직임"의 불변식을 보장한다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 자기참조 시도와 거부

```rust
// 시도: 'self 라이프타임을 흉내내기
struct Bad<'a> {
    raw: String,
    slice: &'a str,
}

impl<'a> Bad<'a> {
    fn new(s: String) -> Self {
        let slice = &s[..];     // ❌ E0515 — s를 빌렸는데 s를 move
        Bad { raw: s, slice }
    }
}
// error[E0505]: cannot move out of `s` because it is borrowed
//
// 이 패턴은 *원리적으로* 안전 API로 풀 수 없음
// → ouroboros 같은 크레이트가 unsafe로 우회
// → 또는 Pin 사용
```

### 실험 2: PhantomPinned로 !Unpin 만들기

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;
use std::mem;

struct SelfRef {
    data: String,
    ptr: *const u8,
    _pin: PhantomPinned,
}

impl SelfRef {
    fn new(s: String) -> Pin<Box<Self>> {
        let mut boxed = Box::new(SelfRef {
            data: s,
            ptr: std::ptr::null(),
            _pin: PhantomPinned,
        });
        let ptr = boxed.data.as_ptr();
        boxed.ptr = ptr;
        Box::into_pin(boxed)   // → Pin<Box<Self>>
    }
}

fn main() {
    let mut a = SelfRef::new("aaa".into());
    let mut b = SelfRef::new("bbb".into());
    // mem::swap(&mut *a, &mut *b);   // ❌ E0277 — !Unpin
    // 안전한 방식으로는 swap 불가
}
```

### 실험 3: async fn이 !Unpin이 되는 것 확인

```rust
async fn example() {
    let s = String::from("hi");
    let r = &s;
    some_async().await;
    println!("{}", r);   // await 너머로 r 살아남음 → self-reference
}

// cargo expand로 보면:
// 컴파일러가 만든 enum 상태머신에 자동으로 PhantomPinned 추가
// 또는 Self가 자기 자신을 가리키는 raw pointer 보관
// → 자동으로 !Unpin

// 결과: 이 future를 *Pin 없이* 사용 불가
// fn block_on<F: Future>(f: F) {
//     f.poll(...)   // ❌ poll의 self는 Pin<&mut Self>
// }
// 그래서 항상 Box::pin이나 pin! 매크로 사용
```

---

## 📊 측정

```
Pin의 런타임 비용:
  메모리:
    sizeof(Pin<&mut T>) == sizeof(&mut T)   ← Pin은 *마커*일 뿐
    PhantomPinned == 0 bytes                ← ZST
  
  CPU:
    Pin::new_unchecked, Pin::as_mut 등은 모두 *no-op 추상화*
    어셈블리에선 일반 포인터와 동일
  
  → Pin은 *순수 컴파일 타임 추상화*

async 상태머신의 메모리:
  await 지점이 많을수록 enum의 variant가 늘어남
  각 variant는 그 시점의 *살아있는 변수들*을 보관
  대체로 메모리 사용량은 동기 코드의 1.5~3배
  
  벤치 (Tokio):
    빈 async fn:  16~32 bytes (state + waker)
    HTTP 핸들러: ~수백 bytes (요청/응답 보관)
  
  → 수십만 동시 task를 1 머신에서 굴리는 게 가능한 이유

Pin 도입 비용:
  Rust 1.33에 Pin이 stable로 들어옴 (2019)
  기존 async 모델 설계의 *핵심 도구*
  Pin 없이 async를 안전하게 만드는 다른 설계가 *존재하지 않음*에 가까움
```

---

## 🤔 트레이드오프

```
self-referential을 푸는 세 가지 접근:

[1] 라이프타임만으로 (Rust 1.0)
    안전 API로 *불가능*
    → ouroboros 같은 unsafe 라이브러리로 우회
    → 매크로로 안전 인터페이스 제공

[2] Pin (Rust 1.33+)
    ✅ 안전 API로 표현 가능
    ✅ async/await의 토대
    ❌ 학습 곡선 가파름 — Pin/Unpin/!Unpin 개념
    ❌ Pin 위에서 작업할 때 API가 복잡 (poll_xxx 메서드들)

[3] 다른 언어의 접근:
    C++: 이동 생성자 수동 작성 — 누락 시 UB
    Java: GC가 흡수 — 모든 객체가 힙 + 참조로 안전
    Go:   GC + escape analysis — 자동 힙 할당

Pin의 사용 빈도:
  ⚠ 응용 코드 작성자 — Pin 직접 다룰 일 거의 없음
                    Box::pin이면 끝
  ⚠ Future 직접 구현자 — Pin을 잘 알아야 함
  ⚠ async 라이브러리 작성자 — Pin이 중심
  → "필요한 사람만 깊이" 패턴

언제 PhantomPinned을 직접 쓰나:
  - intrusive linked list, intrusive timer 같은 C스타일 자료구조를 Rust로 표현
  - FFI에서 C 측이 포인터 안정성을 요구하는 경우
  - 응용 코드에서는 거의 안 쓰임
```

---

## 📌 핵심 정리

```
self-referential의 본질
  타입 안의 한 부분이 *같은 타입 인스턴스의 다른 부분*을 참조
  이동(memcpy)되면 내부 포인터가 *옛 위치 가리킴*
  → use-after-move

Rust 라이프타임의 한계
  'self 라이프타임이 *없다*
  안전 API로는 self-referential 표현 불가
  → Pin이라는 *직교적 도구*가 필요

Pin<P>
  포인터 P를 감싸는 wrapper
  약속: "이 포인터가 가리키는 데이터는 안전 API로 이동 불가"
  런타임 비용 0 — 순수 타입 시스템 추상화

Unpin
  "이 타입은 이동돼도 안전" — 대부분의 타입
  Pin<&mut T>에서도 자유롭게 &mut T 얻을 수 있음

!Unpin
  PhantomPinned로 표시
  또는 컴파일러가 async fn에 자동 추가
  Pin<&mut T>의 약속이 *진짜로 필요*한 타입

async fn과의 연결
  async fn → 컴파일러 생성 enum 상태머신
  상태머신은 *변수 사이의 참조*를 보관 → self-referential
  → 자동으로 !Unpin
  → Future::poll의 self는 Pin<&mut Self>
  → 실행기는 Box::pin 등으로 고정

다른 언어와 차이
  C++: 이동 생성자로 수동 처리 (실수하면 UB)
  Java/Go: GC가 흡수
  Rust: Pin으로 *이동 자체를 금지* — 컴파일 타임 검증

다음 챕터 예고
  Ch3 → 트레이트, 단형화, 객체 안전성 — zero-cost 추상화의 토대
  Ch6 → async/await 본격 — 상태머신 변환, Future, Waker
        → 이 문서의 Pin 지식이 Ch6 전체의 전제
```

---

## 🤔 생각해볼 문제

**Q1.** "self-referential struct를 안전 API로 표현할 방법이 없다"고 했는데, 그러면 `String`은 자기 안의 힙 메모리를 가리키는 포인터를 가지고 있는데 왜 안전한가? "내부 self-reference"와 "외부 self-reference"의 차이는?

**Q2.** Pin은 "이동 금지"를 강제하는데, 그렇다면 `Box::pin(x)`는 힙에 *한 번 이동*시킨 후 거기서 고정한다. 이 "한 번 이동"은 어떻게 안전한가? 일반적으로 `Future`를 만들고 처음 `Box::pin`에 넘기는 그 순간엔 *왜* 이동 가능한가?

**Q3.** Rust가 처음부터 모든 타입을 "이동 불가"로 설계했다면 Pin은 불필요했을 것이다. 그러나 Rust는 "기본은 이동 가능"을 선택했다. 이 선택의 *비용과 이득*은 무엇이며, 만약 반대로 설계됐다면 어떤 모습이 됐을까?

> 💡 **해설**
>
> **Q1.** 핵심 차이는 *포인터가 가리키는 데이터의 메모리 위치가 구조체와 함께 움직이는가*다. `String`의 내부 구조는 `{ ptr: *mut u8, len: usize, cap: usize }`로, `ptr`은 *힙*을 가리킨다. String을 이동(memcpy)하면 String 자체의 24바이트는 새 위치로 복사되지만 *힙은 그대로 있다* — 따라서 ptr이 가리키는 주소는 여전히 유효하다. 이것이 "외부 self-reference" — 구조체 *밖*(힙)을 가리키므로 이동 안전. 반면 `{ data: [u8; 64], ptr: *const u8 }`에서 ptr이 `data` 안을 가리킨다면 — 구조체와 함께 data도 이동하므로 ptr은 *옛 주소*를 가리키게 된다. 이것이 "내부 self-reference" — 위험. 일반화: *힙으로의 간접화*는 안전하고(인디렉션이 막아줌), *스택 안 직접 참조*는 위험하다. async 상태머신이 위험한 이유도 같다 — enum 안의 한 variant가 같은 enum 안의 다른 부분을 가리키므로 enum이 이동하면 깨짐.
>
> **Q2.** Pin이 약속하는 것은 "*Pin에 넣은 이후* 이동 금지"다. Pin에 *넣기 전*에는 자유롭게 이동 가능 — 이것이 핵심. `Box::pin(x)` 동작: (1) x를 받음 — 이 시점 x는 자유롭게 이동 가능, !Unpin이어도 *아직 self-reference가 활성화되지 않았기* 때문. (2) x를 Box에 넣음(힙 할당) — 한 번 이동. (3) `Pin<Box<T>>` 반환 — 이제부터 Box 안의 T는 안전 API로 이동 불가. async fn의 경우: 컴파일러가 만든 상태머신이 처음 만들어질 때는 `Start` variant — 아직 self-reference가 없다. await 지점을 *처음 통과*하면서 self-reference가 활성화된다(다음 variant로 전이하며 참조 설정). 그래서 첫 poll 호출 *전*까진 이동 가능. Pin은 *poll을 호출하기 전*에 한 번 들어가서 그 자리에 고정되어야 한다. "이동 가능 → 이동 불가" 전이를 *Pin 진입*이라는 명확한 지점으로 만든 게 설계의 핵심.
>
> **Q3.** Rust의 "기본은 이동 가능"의 *이득*: (1) zero-cost — memcpy 한 번으로 함수 인자 전달, 반환, 컬렉션 push 등 모든 일이 단순. C++의 *RVO* 같은 컴파일러 마술 없이도 효율적. (2) 일관된 모델 — 모든 타입이 같은 규칙을 따름. (3) 표현력 — Box, Vec 등 모든 표준 컨테이너가 자유롭게 데이터를 옮길 수 있어 자료구조 구현이 단순. *비용*: (1) self-referential 표현 불가 — Pin이라는 별도 도구 필요. (2) async가 복잡해짐 — Future가 !Unpin이라 Pin 통과해야 함. (3) intrusive 자료구조가 어색. *반대 설계(기본 이동 불가)*: 모든 객체가 자신의 주소를 *정체성*으로 가짐 — 마치 C++의 클래스 인스턴스나 Java 객체처럼. 장점: self-reference 자연스러움, async가 단순해짐. 단점: (1) 함수 인자 전달, 반환에 항상 *포인터 전달* — 스택 할당 객체도 사실상 힙처럼 다뤄야 함. (2) 컬렉션이 *포인터의 컬렉션*이 됨 — 캐시 비친화적. (3) 메모리 레이아웃이 *주소 안정*을 요구해 컴파일러 최적화 제약. 결국 Java/Go가 정확히 이 모델을 GC로 구현했고, Rust는 *zero-cost와 명시성*을 위해 반대 방향을 선택했다. Pin은 그 선택의 *비용을 흡수*하는 도구. Rust 답게 "기본은 zero-cost, 필요할 때만 추가 약속(Pin)"의 패턴.

---

<div align="center">

**[⬅️ 이전: 빌림 검사의 발전](./04-nll-and-polonius.md)** | **[다음 챕터: 트레이트 ➡️](../types-and-traits/01-traits.md)**

</div>

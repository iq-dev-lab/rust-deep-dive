# Future 트레이트 — "언어는 문법만, 실행은 런타임이"

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Future` 트레이트는 왜 `poll` 기반인가 — 콜백·이벤트 루프와 무엇이 다른가?
- `Poll::Ready(T)`와 `Poll::Pending`의 규약(contract)은 정확히 무엇인가?
- Rust는 왜 *런타임을 표준 라이브러리에 넣지 않았는가*?
- `async fn`은 `Future`를 *어떻게* 반환하는가 — 직접 작성한 `Future`와 어떻게 같은가?
- `.await`는 어떤 문법 설탕인가 — 컴파일러는 `.await`을 무엇으로 풀어내는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "기다리는 함수"를 표준 라이브러리에 넣지 않고 표현하라

Rust는 임베디드(no_std), 서버(Tokio), 브라우저(wasm-bindgen)까지 *같은 async 코드*가 도는 것을 목표로 합니다.
그런데 이들 환경은 *공통점이 거의 없습니다*.

| 환경 | 스레드 | 힙 | I/O | 타이머 |
|------|-------|-----|------|--------|
| 임베디드 (no_std) | 없음 | 없을 수도 | MMIO | 하드웨어 타이머 |
| 서버 (Tokio) | 있음 | 있음 | epoll/kqueue/IOCP | timerfd |
| 브라우저 (wasm) | 없음(메인만) | 있음 | fetch API | setTimeout |

→ 만약 `async`가 *기본 런타임에 묶여 있다면* 임베디드는 `async`를 못 씁니다.

```
설계 결단:
  [1] async/await는 언어가 — "기다림 지점"을 표시하는 문법
  [2] Future 트레이트는 표준 라이브러리가 — "기다림이 끝났는가?"의 *질문 형태*
  [3] 실행기(executor)는 외부 크레이트가 — Tokio, smol, embassy, wasm-bindgen-futures
  [4] 셋의 인터페이스가 `Future::poll` 메서드 하나
```

### 비교: 콜백·Promise는 왜 안 됐나

```rust
// 콜백 방식 (C 스타일):
fn fetch(url: &str, on_done: Box<dyn FnOnce(Vec<u8>)>);
// → 콜백 지옥, 에러 전파 곤란, 소유권 전달 모호

// Promise 방식 (JS 스타일):
// Promise는 "결과의 약속" — 실행기가 *자기 자신에게* 알린다 (push)
// → 매 Promise마다 별도 힙 객체, 콜백 등록 비용

// poll 방식 (Rust):
// 실행기가 Future에 *물어본다* (pull)
// → "지금 결과 있어?" "Pending" → 실행기는 다른 일 하다 깨워지면 다시 물어봄
// → Future 자체는 *값* — 힙 할당 불필요
```

---

## 😱 잘못된 이해

### Before: `Future`는 비동기 실행 중인 작업이다

```rust
// ❌ 잘못된 이해
let f: impl Future<Output = i32> = compute();
// "이 시점에 compute가 백그라운드에서 실행 중이다"

// ✅ 실제:
// Future는 "아직 실행되지 않은" 상태 머신의 *값*이다.
// compute() 호출은 상태 머신 초기 상태를 만들 뿐, 아무 일도 안 한다.
// 실행기가 .poll()을 호출해야 비로소 코드가 돈다.
// 이게 lazy futures (Rust) vs eager promises (JS)의 결정적 차이.
```

### Before: `.await`는 스레드를 블로킹한다

```rust
// ❌ 잘못된 이해
async fn handler() {
    let data = fetch().await;  // "스레드가 멈춘다"
}

// ✅ 실제:
// .await는 컴파일러가 다음으로 풀어낸다:
//   loop {
//       match Pin::new(&mut fetch_future).poll(cx) {
//           Poll::Ready(v) => break v,
//           Poll::Pending => return Poll::Pending,  // ← 스레드 양보
//       }
//   }
// 스레드를 블로킹하는 게 아니라, 자기가 속한 Future가 Pending을 반환하고
// 실행기에게 "나 일 안 끝났음" 알린 뒤 *제어를 돌려준다*.
```

### Before: `Poll::Pending`은 "조금 기다려달라"는 의미다

```rust
// ❌ 잘못된 이해
fn poll(...) -> Poll<T> {
    if not_ready {
        return Poll::Pending;  // "한 100ms 후에 다시 불러줘"
    }
}

// ✅ 실제 규약:
// Poll::Pending을 반환하기 *전에* 반드시 Waker를 등록해야 한다.
// 실행기는 Waker가 .wake()를 호출할 때까지 이 Future를 다시 poll하지 않는다.
// 즉 "내가 준비되면 이 Waker로 알릴 테니, 그전엔 부르지 마세요"가 진짜 의미.
// Waker 등록을 안 하면 → 영원히 깨워지지 않음 = 데드락 (자세한 건 Ch6-05)
```

---

## ✨ 올바른 이해와 패턴

### After: `Future` 트레이트의 정확한 정의

```rust
// std::future::Future (std/src/future/future.rs)
pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

읽는 법:
- `type Output` — 이 Future가 완성됐을 때 만들어낼 값의 타입
- `self: Pin<&mut Self>` — `Pin` 때문에 자기참조 상태 머신을 다룰 수 있음 (Ch6-04)
- `cx: &mut Context<'_>` — `Context`는 `Waker`를 들고 있는 컨테이너
- 반환은 `Ready(value)` 또는 `Pending`

### After: `async fn`은 *Future를 반환하는 함수*

```rust
// 이 둘은 (거의) 같다
async fn answer() -> i32 { 42 }

fn answer() -> impl Future<Output = i32> {
    async { 42 }
}

// 모두 컴파일러는 다음 형태의 anonymous Future 타입을 만든다
struct AnonFuture { /* 상태 */ }
impl Future for AnonFuture {
    type Output = i32;
    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<i32> {
        Poll::Ready(42)
    }
}
```

### After: 직접 작성한 Future와 async fn은 같은 인터페이스

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// 손으로 작성한 Future
struct Ready<T>(Option<T>);
impl<T> Future for Ready<T> {
    type Output = T;
    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<T> {
        Poll::Ready(self.0.take().expect("polled after Ready"))
    }
}

// 사용
async fn use_it() -> i32 {
    Ready(Some(42)).await  // ← .await는 임의의 Future에 다 쓸 수 있다
}
```

`async fn`이 만드는 것과 손으로 짠 Future는 *같은 트레이트의 구현*이라 서로 자유롭게 섞입니다.

---

## 🔬 내부 동작 원리 — `.await` 디슈가링과 poll 호출

### 1. `.await` 펼치기

```rust
// 우리가 쓰는 코드
async fn caller() {
    let v = some_future().await;
    println!("{v}");
}

// 컴파일러가 보는 코드 (개념적 변환)
fn caller() -> impl Future<Output = ()> {
    async {
        let mut __fut = some_future();
        let v = loop {
            // SAFETY: __fut은 이 async 블록 안에서만 생존하고 이동 안 됨
            let pinned = unsafe { Pin::new_unchecked(&mut __fut) };
            match Future::poll(pinned, __cx) {
                Poll::Ready(v) => break v,
                Poll::Pending => yield Poll::Pending,  // ← 의사 코드
            }
        };
        println!("{v}");
    }
}
```

핵심: `.await`는 `loop { poll → match }` 패턴의 문법 설탕입니다. `Pending`이 나오면 *자기 자신*도 `Pending`을 반환합니다. 이 전파(propagation)가 async 함수 호출 사슬을 따라 *루트 Future*까지 전파되고, 실행기는 그제서야 다른 작업으로 전환합니다.

### 2. `Context`와 `Waker`

```rust
// std::task
pub struct Context<'a> {
    waker: &'a Waker,
    // ...
}

impl<'a> Context<'a> {
    pub fn from_waker(waker: &'a Waker) -> Self { ... }
    pub fn waker(&self) -> &Waker { self.waker }
}

pub struct Waker { /* 내부는 RawWaker — Ch6-05 */ }

impl Waker {
    pub fn wake(self);
    pub fn wake_by_ref(&self);
    pub fn clone(&self) -> Waker;
}
```

`Context`는 사실상 `Waker` 하나를 들고 다닙니다 (미래 확장을 위한 wrapper). 미래 버전에서 부가 정보(예: 우선순위, 스팬)가 추가될 수 있어 `Context`로 한 번 감쌌습니다.

### 3. `poll`의 규약 — 정확한 contract

```
Future::poll의 contract:
  1. Ready(v)를 반환하면 — 이 Future는 *완료*. 다시는 poll되지 않음
                          이후 poll하면 panic 가능 (FusedFuture는 예외)
  2. Pending을 반환하면 — 반드시 cx.waker()를 *저장* 하거나 wake()할 준비
                         실행기는 wake() 호출 전까지 이 Future를 다시 poll하지 않을 수 있음
  3. poll 호출 시 패닉 안 됨 (가능한 한)
  4. self가 Pin<&mut Self>로 들어오므로 *이동 불가*
```

### 4. async fn ↔ Future impl 대응

```rust
// async fn의 변환 결과 (개념)
async fn do_two(a: A, b: B) -> i32 {
    let x = first(a).await;
    second(b, x).await
}

// 컴파일러가 생성:
enum DoTwoState {
    Start { a: A, b: B },
    AwaitingFirst { fut: FirstFut, b: B },
    AwaitingSecond { fut: SecondFut },
    Done,
}

struct DoTwo(DoTwoState);

impl Future for DoTwo {
    type Output = i32;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<i32> {
        loop {
            // SAFETY: 상태 머신 내부는 Pin projection 규칙으로 다뤄짐
            match unsafe { &mut self.as_mut().get_unchecked_mut().0 } {
                DoTwoState::Start { .. } => {
                    // a, b 꺼내서 first(a) 호출 → FirstFut 만들기
                    // 상태를 AwaitingFirst로 전이
                }
                DoTwoState::AwaitingFirst { fut, .. } => {
                    let pinned = unsafe { Pin::new_unchecked(fut) };
                    match pinned.poll(cx) {
                        Poll::Ready(x) => { /* 상태 전이 → AwaitingSecond */ }
                        Poll::Pending => return Poll::Pending,
                    }
                }
                DoTwoState::AwaitingSecond { fut } => {
                    let pinned = unsafe { Pin::new_unchecked(fut) };
                    match pinned.poll(cx) {
                        Poll::Ready(v) => return Poll::Ready(v),
                        Poll::Pending => return Poll::Pending,
                    }
                }
                DoTwoState::Done => panic!("polled after Ready"),
            }
        }
    }
}
```

상세는 Ch6-02에서 `cargo expand` 실제 출력으로 확인합니다.

### 5. 거부당하는 코드 — `impl Future`가 아닌 곳에서 `.await`

```rust
fn not_async() -> i32 {
    some_future().await   // ❌
}
```

```
error[E0728]: `await` is only allowed inside `async` functions and blocks
 --> src/main.rs:3:5
  |
2 | fn not_async() -> i32 {
  | --------------------- this is not `async`
3 |     some_future().await
  |     ^^^^^^^^^^^^^^^^^^^ only allowed inside `async` functions and blocks
```

`.await`는 *현재 함수의 상태 머신에 접근*해야 합니다 — 일반 함수는 상태 머신이 없으므로 거부됩니다. 자세한 시그니처 색깔 문제는 Ch6-06.

---

## 💻 실험으로 확인하기

### 실험 1: 가장 단순한 Future 직접 구현

```rust
// Cargo.toml
// futures = "0.3"

use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct Yield(bool);

impl Future for Yield {
    type Output = ();
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if self.0 {
            Poll::Ready(())
        } else {
            self.0 = true;
            // 한 번은 Pending — 단 즉시 깨우기
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

#[tokio::main]
async fn main() {
    println!("before");
    Yield(false).await;        // 한 번 Pending → 즉시 wake → 다시 poll → Ready
    println!("after");
}
```

이 패턴이 `tokio::task::yield_now`의 핵심입니다.

### 실험 2: poll이 두 번 호출되는 것 직접 보기

```rust
struct Counter { n: u32 }

impl Future for Counter {
    type Output = u32;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<u32> {
        self.n += 1;
        println!("poll #{}", self.n);
        if self.n >= 3 {
            Poll::Ready(self.n)
        } else {
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

#[tokio::main]
async fn main() {
    let v = Counter { n: 0 }.await;
    println!("done with n={v}");
}

// 출력:
// poll #1
// poll #2
// poll #3
// done with n=3
```

### 실험 3: Waker 등록 잊으면 영원히 안 깨어남

```rust
struct ForgetfulPending(bool);

impl Future for ForgetfulPending {
    type Output = ();
    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<()> {
        if self.0 { return Poll::Ready(()); }
        self.0 = true;
        Poll::Pending  // ← Waker 저장도 안 함, wake_by_ref()도 안 함
    }
}

// → 영원히 await에서 멈춤 (실행기는 wake가 오지 않아 다시 poll하지 않음)
```

이게 Ch6-05의 핵심 — `Pending`을 반환할 때 *반드시* 깨우기 약속을 해야 합니다.

### 실험 4: 거부당하는 코드 모음

```rust
// (a) async가 아닌 곳에서 .await
fn nope() { some_future().await; }
// → E0728: `await` is only allowed inside `async` functions and blocks

// (b) Future가 아닌 값에 .await
async fn nope2() { 42.await; }
// → E0277: `{integer}: IntoFuture` is not satisfied
//         the trait `IntoFuture` is not implemented for `i32`
```

---

## 📊 측정

```
async fn의 호출 비용 (poll 1회):
  손으로 짠 즉시-Ready Future:      ~1 ns (인라인됨)
  컴파일러 생성 async fn (await 0): ~1 ns (동일)
  컴파일러 생성 async fn (await 1): ~3-5 ns (상태 분기 추가)
  컴파일러 생성 async fn (await N): ~ N*2-3 ns 

Future 자체의 크기:
  async fn 본문이 가진 모든 지역 변수의 union 크기
  → await 지점이 많아질수록, 변수가 클수록 sizeof(Future) 증가
  → Tokio는 Future를 Pin<Box<dyn Future>>로 힙에 두기도, 인라인하기도 함

런타임 비교 (HTTP 서버, hello world 응답):
  Tokio (multi-thread):   ~ 600k req/s/core
  async-std:              ~ 500k req/s/core
  smol:                   ~ 550k req/s/core
  → 큰 차이는 IO 멀티플렉서·스케줄러 구현에서 옴 (Future trait 자체는 같음)

축이 다른 비교 — sync(thread per req) 모델:
  ~ 50k req/s/core (스레드 컨텍스트 스위치 비용 지배적)
  → async가 1 order of magnitude 우위 (10x)
```

---

## 🤔 트레이드오프

```
poll 기반 (pull) 모델 — Rust의 선택:
  ✅ Future가 *값* — 별도 힙 할당 불필요, 상태 머신 통째로 stack 가능
  ✅ 콜백 등록 비용 0 — 실행기가 자기 큐를 돌며 poll하면 됨
  ✅ 캔슬이 단순 — Future를 drop하면 끝
  ✅ Backpressure 자연스러움 — 호출자가 poll 안 하면 진행 없음
  ❌ 실행기 없이는 한 줄도 실행 안 됨 — block_on 등 진입점 필요
  ❌ Pin·자기참조 등 복잡한 규칙 동반
  ❌ Waker를 잊으면 데드락 (컴파일러는 못 잡음)

콜백 기반 (push) 모델 — JS/C# 등:
  ✅ 실행기 = 이벤트 루프 = 언어 런타임에 통합
  ✅ "그냥 동작" — 사용자가 Waker를 신경 쓸 일 없음
  ❌ Promise/Task 객체 매번 힙 할당
  ❌ 캔슬·backpressure 별도 메커니즘 (AbortController 등)

Rust가 pull을 택한 이유:
  - 임베디드 호환 (no_std, no_alloc 가능)
  - zero-cost — 추상화 비용을 실측 가능
  - "런타임 선택" 유연성 — 한 코드가 여러 환경에 (Tokio·embassy·wasm)

비용 — 사용자가 떠안는 복잡성:
  - Pin, Send 경계, 'static 라이프타임 등 학습 부담
  - 색깔 함수 문제 (Ch6-06) — sync/async 호환 불가
```

---

## 📌 핵심 정리

```
Future 트레이트
  pub trait Future {
      type Output;
      fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Output>;
  }

poll의 의미
  실행기가 Future에게 "결과 있어?"라고 물어봄 (pull)
  Ready(v) → 끝, Pending → 아직, 깨워질 때까지 부르지 마

async fn = Future 반환 함수
  async fn f() -> T  ⇔  fn f() -> impl Future<Output = T>
  컴파일러가 익명 enum 상태 머신을 생성 (Ch6-02)

.await = poll-loop의 설탕
  loop { match pin.poll(cx) { Ready(v) => break v, Pending => return Pending } }
  → 즉 자기가 Pending이면 자기도 Pending 전파

분리 설계
  언어   : async/await 문법, Future 트레이트
  표준   : Future, Poll, Waker, Context
  외부   : 실행기 (Tokio, smol, embassy, wasm-bindgen-futures)

거부당하는 코드
  E0728 — async가 아닌 곳에서 .await
  E0277 — Future가 아닌 값에 .await (IntoFuture 미구현)
```

---

## 🤔 생각해볼 문제

**Q1.** `async fn`을 호출했는데 아무 일도 안 일어났다. 왜 그런가? `.await`도 붙였는데도 아무 일이 안 일어난다면 또 다른 이유는?

**Q2.** `poll` 메서드가 `self: Pin<&mut Self>`인 이유는? 만약 `&mut self`로 받았다면 어떤 시나리오가 깨지는가?

**Q3.** `Poll::Pending`을 반환할 때 `cx.waker().wake_by_ref()`를 호출하지 않고, Waker도 저장하지 않으면 어떻게 되는가? 컴파일러가 잡아주지 않는 이유는?

> 💡 **해설**
>
> **Q1.** Future는 *lazy*다. `let f = async_fn();`은 상태 머신 값 하나를 만들 뿐, 아무것도 실행하지 않는다. `.await`까지 붙였는데 안 일어났다면 두 가지 가능성. (a) 호출하는 함수 자체가 `async`인데 그 함수가 누구에게도 `.await`이나 `spawn`되지 않은 경우 — 사슬의 끝까지 `block_on`이 없다는 의미. (b) Future를 만들고 *drop*해 버린 경우 — 예: `tokio::spawn`을 `.await`하지 않고 핸들을 버리면 작업은 실행되지만 *드롭되면 캔슬*된다(스폰된 작업의 lifecycle 규칙). 핵심은 "Future = 코드 그 자체가 아니라 코드가 실행될 *계획*의 값"이라는 것.
>
> **Q2.** `async fn` 본문에 `let s = String::from(...); let r = &s; some_future_with(r).await;` 같은 *자기참조* 패턴이 생긴다. 변환된 상태 머신은 `s`와 `&s`를 같은 enum variant에 담는다. 이 enum이 메모리상에서 이동하면 `r`이 가리키는 주소가 무효화된다. `Pin<&mut Self>`는 "이 변경 가능한 참조를 통해 *이동은 불가*"를 타입 시스템에 인코딩한 것. `&mut self`로 받았다면 호출자가 `mem::swap` 등으로 자유롭게 이동시킬 수 있어 자기참조가 깨진다. 자세한 건 Ch6-04.
>
> **Q3.** Waker 등록 없이 `Pending` 반환 → 실행기는 "이 Future가 알아서 깨우겠다고 약속했다"고 믿고 큐에서 빼둔다 → wake가 영원히 오지 않으므로 다시 poll 안 됨 → 영원히 멈춤(데드락). 이건 *논리 버그*이지 타입 오류가 아니다. 컴파일러 입장에서 보면 `Pending` 반환은 합법이고 Waker는 `&Context`로 그저 빌려준 *값*일 뿐, "이걸 등록했는지 안 했는지"는 트레이트 시그니처에 인코딩될 수 없다. 그래서 표준은 *문서로* 이 contract를 명시하고, 실행기는 종종 자체 디버그 모드에서 "오래 안 깨어난 작업" 감지를 제공한다. Tokio의 console이나 tokio-rs/tracing 통합이 그 예.

---

<div align="center">

**[⬅️ 이전: 동시성 비교](../concurrency-without-runtime/06-concurrency-compared.md)** | **[다음: async → 상태머신 ➡️](./02-async-to-state-machine.md)**

</div>

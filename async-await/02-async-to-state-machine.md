# async가 상태머신이 되는 과정 — 컴파일러가 생성하는 enum

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `async fn`은 컴파일러가 *무엇*으로 변환하는가?
- 변환된 enum의 *variant 개수*는 어떻게 결정되는가?
- `await` 지점에서 살아남는 지역 변수는 어디에 저장되는가?
- `cargo expand`로 본 실제 출력에서 `Future::poll`은 어떻게 구현돼 있는가?
- "거대한 async fn"이 컴파일러 메모리를 폭발시키는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: "기다리는 함수"를 *제로 코스트*로 표현하라

```rust
async fn fetch_two(a: &str, b: &str) -> (Vec<u8>, Vec<u8>) {
    let x = http_get(a).await;
    let y = http_get(b).await;
    (x, y)
}
```

이 코드의 의미:
- `http_get(a)`가 *덜 끝났으면* 스레드를 양보, 끝나면 `x`에 결과 담고 진행
- `http_get(b)`도 마찬가지
- 모두 끝나면 `(x, y)` 반환

요구사항:
```
[1] 별도 힙 할당 없이 — 상태 머신은 stack 가능해야
[2] 양보 후 재개 시 지역 변수(`x`, `a`, `b`)가 살아 있어야
[3] 양보 비용 = "현재 어디까지 진행됐는지" 마커 변경뿐
[4] 코드는 *동기처럼 보이게* 짤 수 있어야
```

### 해결: 함수를 enum + Future impl로 변환

```
원본 async fn
    │
    ▼
컴파일러가 분석
  - await 지점 N개 식별
  - 각 await 지점에서 *살아남아야 하는 변수* 분석 (drop scope 분석)
    │
    ▼
N+2 개의 variant를 가진 enum 생성  (Start + N개 await 후 + Done)
각 variant는 그 시점에 살아있는 변수들을 필드로 보유
    │
    ▼
이 enum에 Future trait impl —
  poll() 메서드는 거대한 match { ... } 로 상태 전이를 표현
```

→ 결과적으로 `async fn`은 *함수가 아니라 타입*이 됩니다 — *코드가 데이터화* 됩니다.

---

## 😱 잘못된 이해

### Before: `async fn`은 백그라운드 스레드를 띄운다

```rust
// ❌ 잘못된 이해
async fn compute() -> i32 { heavy_work() }
// "이 함수를 호출하면 컴파일러가 알아서 스레드 풀에 던진다"

// ✅ 실제:
// 컴파일러는 스레드를 만들지 않는다.
// async fn 호출은 "상태 머신 enum의 초기 variant 값"을 만들 뿐 — 아무 코드도 실행 안 됨.
// 실행은 누군가 poll()을 호출할 때 시작된다.
// heavy_work()가 CPU 바운드라면 그 동안 *poll을 호출한 스레드*가 막힌다.
// → "async = 동시 실행" 아님. async = "기다림 지점 표현".
```

### Before: 상태 머신은 GC 객체처럼 힙에 산다

```rust
// ❌ 잘못된 이해
let f = async_fn();  // "내부적으로 Box::new(...)"
// "Future는 항상 힙에 있다"

// ✅ 실제:
// async_fn()의 반환 타입은 익명 struct(혹은 enum). 호출자의 stack에 그대로 들어간다.
// 크기는 컴파일러가 결정 (await 지점마다 살아 있는 변수들의 union).
// 힙으로 가는 건 `Box::pin(future)` 했거나, `tokio::spawn`이 내부적으로 Box로 둘 때만.
// → `async fn`은 본질적으로 *값 의미*. zero-cost는 여기서 시작된다.
```

### Before: 모든 지역 변수가 enum 필드가 된다

```rust
// ❌ 잘못된 이해
async fn f() {
    let big = vec![0; 1_000_000];   // 1MB
    let small = 42;
    drop(big);                       // 명시적으로 버림
    yield_now().await;
}
// "이 Future의 sizeof는 1MB + α"

// ✅ 실제:
// await 지점에서 *살아 있는* 변수만 enum 필드가 된다.
// `drop(big)`이 await 전이면 big은 그 시점에 죽었으므로 enum에 안 들어감.
// 컴파일러의 "drop range" 분석이 이걸 결정한다.
// → sizeof(Future)는 await 지점들 *각각의* 살아 있는 변수 집합의 union, 그 중 max
```

---

## ✨ 올바른 이해와 패턴

### After: `async fn`의 변환 규칙 — 4단계

```
[1] 식별: async fn 본문에서 .await 지점을 모두 찾는다 (N개)
[2] 분석: 각 await 지점에서 살아남는 지역 변수 집합 L_i 계산
[3] 생성: enum AsyncFn { Start{인자들}, AwaitN_i{L_i, fut_i}, ..., Done }
[4] 구현: impl Future for AsyncFn { fn poll(...) { match self { ... } } }
```

### After: 가장 단순한 예 — await 0개

```rust
async fn answer() -> i32 { 42 }

// 변환 결과 (개념):
enum Answer { Start, Done }

impl Future for Answer {
    type Output = i32;
    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<i32> {
        unsafe {
            let s = self.as_mut().get_unchecked_mut();
            match s {
                Answer::Start => { *s = Answer::Done; Poll::Ready(42) }
                Answer::Done => panic!("polled after Ready"),
            }
        }
    }
}
```

### After: await 1개

```rust
async fn double_after(x: i32) -> i32 {
    sleep(Duration::from_millis(10)).await;
    x * 2
}

// 변환 (개념):
enum DoubleAfter {
    Start { x: i32 },
    AwaitSleep { x: i32, sleep_fut: SleepFut },
    Done,
}
// 핵심: x는 await 이후에도 살아야 하므로 AwaitSleep variant에 *재저장*된다
```

### After: await N개

```rust
async fn chain(a: i32) -> i32 {
    let b = step1(a).await;
    let c = step2(b).await;
    let d = step3(c).await;
    d
}

// 변환 (개념):
enum Chain {
    Start       { a: i32 },
    Awaiting1   { fut: Step1Fut },               // a는 step1에 소비됨 → 안 살아남음
    Awaiting2   { fut: Step2Fut },               // b는 step2에 소비됨
    Awaiting3   { fut: Step3Fut },
    Done,
}
```

각 await 직전에 "내가 사용한 인자는 fut에 *흡수되었고*, 남은 건 fut 자체뿐"이라는 패턴이 흔합니다. 그래서 보통 await variant는 fut 하나만 들고 있는 경우가 많습니다.

---

## 🔬 내부 동작 원리 — `cargo expand` 실제 출력

### 1. 준비 — `cargo expand`

```bash
cargo install cargo-expand
# 또는: rustup component add rustfmt && cargo +nightly rustc -- -Zunpretty=expanded
```

### 2. 가장 단순한 async fn 펼치기

```rust
// src/main.rs
async fn answer() -> i32 { 42 }

#[tokio::main]
async fn main() {
    let v = answer().await;
    println!("{v}");
}
```

```
$ cargo expand
```

```rust
// (생략된 부분 단순화)
fn answer() -> impl ::core::future::Future<Output = i32> {
    async { 42 }
}
```

`async fn`은 *그저* `async {...}`를 본문으로 가진 `impl Future` 반환 함수로 풀립니다. *진짜* 상태 머신을 보려면 컴파일러 내부 IR(`-Zunpretty=mir`)을 봐야 합니다.

### 3. await가 있는 함수 — MIR로 본 상태 머신

```rust
async fn two_steps() -> i32 {
    let a = step1().await;
    let b = step2(a).await;
    b + 1
}

async fn step1() -> i32 { 10 }
async fn step2(x: i32) -> i32 { x * 2 }
```

```bash
cargo rustc -- -Zunpretty=mir-cfg
# 또는 단순히 컴파일러가 만든 generator state machine 확인
```

생성된 generator (개념적으로 정리):

```rust
// 컴파일러 내부 표현 (단순화)
enum TwoSteps {
    Start,
    AwaitingStep1 { fut: Step1Future },
    AwaitingStep2 { fut: Step2Future, a: i32 },  
    Done,
}

impl Future for TwoSteps {
    type Output = i32;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<i32> {
        loop {
            // SAFETY: pin projection
            let this = unsafe { self.as_mut().get_unchecked_mut() };
            match this {
                TwoSteps::Start => {
                    let fut = step1();
                    *this = TwoSteps::AwaitingStep1 { fut };
                }
                TwoSteps::AwaitingStep1 { fut } => {
                    let pinned = unsafe { Pin::new_unchecked(fut) };
                    match pinned.poll(cx) {
                        Poll::Ready(a) => {
                            let next_fut = step2(a);
                            *this = TwoSteps::AwaitingStep2 { fut: next_fut, a };
                            // 실제로는 a가 step2에 소비되므로 보관 안 함
                        }
                        Poll::Pending => return Poll::Pending,
                    }
                }
                TwoSteps::AwaitingStep2 { fut, .. } => {
                    let pinned = unsafe { Pin::new_unchecked(fut) };
                    match pinned.poll(cx) {
                        Poll::Ready(b) => {
                            *this = TwoSteps::Done;
                            return Poll::Ready(b + 1);
                        }
                        Poll::Pending => return Poll::Pending,
                    }
                }
                TwoSteps::Done => panic!("polled after Ready"),
            }
        }
    }
}
```

### 4. variant 다이어그램

```
┌──────────────┐    poll #1    ┌──────────────────────┐
│    Start     │ ───────────▶ │  AwaitingStep1 { fut } │
└──────────────┘               └──────────────────────┘
                                         │ poll #N
                                         │ step1.poll() = Ready(a)
                                         ▼
                              ┌────────────────────────────┐
                              │ AwaitingStep2 { fut, ... } │
                              └────────────────────────────┘
                                         │ poll #M
                                         │ step2.poll() = Ready(b)
                                         ▼
                              ┌──────────────┐
                              │     Done     │  ← return Ready(b+1)
                              └──────────────┘

await 1번에 두 가지 poll 가능성:
  • poll() → Ready  → 다음 variant로 즉시 전이 (다음 await 또는 Done)
  • poll() → Pending → 자기도 Pending 반환, 같은 variant로 다음 깨어남 대기
```

### 5. 살아남는 변수 분석 — drop scope

```rust
async fn keep_or_drop() {
    let s = String::from("hello");     // 큰 변수
    let n = s.len();                   // 작은 변수
    drop(s);                           // 명시적 drop
    yield_now().await;                 // ← 여기 시점에 s는 죽었고 n만 살아남음
    println!("{n}");
}

// 컴파일러가 생성하는 enum:
enum KeepOrDrop {
    Start,
    AwaitingYield { n: usize, fut: YieldFut },   // ← s는 *없음*
    Done,
}
```

핵심: `drop(s)`가 *await 이전*에 있어 그 시점에 `s`는 죽었습니다. 따라서 enum에 들어가지 않습니다 → Future 크기 축소.

### 6. 크기 측정 함정 — RAII가 살린 변수

```rust
async fn raii_lives() {
    let _guard = mutex.lock().unwrap();   // MutexGuard
    work().await;                         // ← _guard가 여전히 살아 있다
    // _guard는 여기서 drop
}

// _guard는 await 이후에 drop되므로 살아남음 → enum variant에 포함
// 결과: 이 Future는 !Send (MutexGuard가 !Send이므로) → tokio::spawn 못 함
```

```
error: future cannot be sent between threads safely
  --> src/main.rs:L:C
   |
   = note: future is not `Send` as this value is used across an await
   = help: within `impl Future`, the trait `Send` is not implemented for 
           `std::sync::MutexGuard<'_, ...>`
```

이게 Rust async에서 가장 흔한 컴파일 에러 중 하나입니다.

### 7. 거대 함수가 컴파일러를 폭발시키는 이유

```rust
// 1000개의 await가 있는 단일 async fn
async fn megafunc() {
    for_each_await().await;
    for_each_await().await;
    // ... 반복 ...
}

// 컴파일러가 만드는 enum: 1001개 variant
// 각 variant마다 살아 있는 변수 분석
// Future trait impl의 match는 1001-arm
// → 컴파일러 메모리 사용량 GB 단위로 폭발
```

해결: `async fn` 안에서 일을 *나눠* 다른 `async fn`을 호출하거나, `boxed_local()`로 일부를 힙으로 빼내 컴파일러 부담을 줄입니다.

---

## 💻 실험으로 확인하기

### 실험 1: `cargo expand` + size 측정

```rust
// src/main.rs
use std::mem::size_of_val;

async fn f0() {}                                   // await 0개
async fn f1() { tokio::task::yield_now().await; }  // await 1개

async fn f3() {
    tokio::task::yield_now().await;
    tokio::task::yield_now().await;
    tokio::task::yield_now().await;
}

#[tokio::main]
async fn main() {
    let a = f0();
    let b = f1();
    let c = f3();
    println!("f0 size: {}", size_of_val(&a));
    println!("f1 size: {}", size_of_val(&b));
    println!("f3 size: {}", size_of_val(&c));
}
```

```
출력 (rustc 1.78 기준):
f0 size: 1            ← enum {Done} (zero-sized variant 빼면 discriminant 1바이트)
f1 size: 2            ← 작은 yield future
f3 size: 4-8          ← await 마다 약간 더 큼
```

### 실험 2: 살아남는 변수 → 크기 변동

```rust
async fn no_carry() {
    let big = [0u8; 10000];
    drop(big);
    yield_now().await;
}

async fn carry_big() {
    let big = [0u8; 10000];
    yield_now().await;
    let _ = big;  // big을 await 이후에 사용 → 살아남아야 함
}

#[tokio::main]
async fn main() {
    let a = no_carry();
    let b = carry_big();
    println!("no_carry:  {}", std::mem::size_of_val(&a));   // 작음
    println!("carry_big: {}", std::mem::size_of_val(&b));   // ≥ 10000
}
```

### 실험 3: 거부당하는 코드 — MutexGuard across await

```rust
use std::sync::Mutex;

static M: Mutex<i32> = Mutex::new(0);

async fn bad() {
    let g = M.lock().unwrap();
    tokio::task::yield_now().await;   // ← g가 살아 있음 (drop이 함수 끝)
    println!("{}", *g);
}

fn check_send<T: Send>(_: T) {}

#[tokio::main]
async fn main() {
    check_send(bad());                // ❌ E0277
}
```

```
error: future cannot be sent between threads safely
  --> src/main.rs:13:16
   |
13 |     check_send(bad());
   |                ^^^^^ future returned by `bad` is not `Send`
   |
note: future is not `Send` as this value is used across an await
  --> src/main.rs:8:5
   |
7  |     let g = M.lock().unwrap();
   |         - has type `MutexGuard<'_, i32>` which is not `Send`
8  |     tokio::task::yield_now().await;
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ await occurs here
```

수정: await 전에 `drop(g)` 또는 `scope`로 가두기. 또는 `tokio::sync::Mutex` 사용 (Mutex 자체가 async 인식).

### 실험 4: `cargo expand` 실제 출력 살피기

```bash
$ cargo expand --bin myapp | sed -n '/fn answer/,/^}/p'
```

출력의 핵심 부분을 보면 `async fn`이 `impl Future` 반환 함수로 치환된 모습과 본문이 `async move { ... }` 블록으로 감싸진 모습이 보입니다. 더 깊이 — 진짜 상태 머신 enum까지 보려면 `cargo +nightly rustc -- -Zunpretty=hir,typed`나 MIR 옵션을 써야 합니다.

---

## 📊 측정

```
컴파일 시간 — await N개의 async fn:
  N = 0:    +0%   baseline
  N = 10:   +10%
  N = 100:  +250%
  N = 1000: 10x ↑ (컴파일러 GB 메모리)
  → 한 async fn에 너무 많은 await 직렬 작성은 피하자

Future 크기 — 살아남는 변수 + 내포 Future 크기:
  단순 1-await func:        ~ 32-64 B
  Vec<u8>(1KB) carry across: ~ 32 + 1024 = 1056 B
  거대 enum (10 await):      ~ 가장 큰 variant 크기 + discriminant
  → tokio::spawn은 내부에서 Box로 감싸지만, 한 번 박싱하면 그 위는 indirect

state 전이 비용 (poll 1회):
  match + tag write: ~ 1 ns (대부분 인라인)
  inner poll 호출:    상태 머신이 nested일수록 누적
  → 깊이 5 nested async fn → poll 1회에 5번 match → ~5 ns
```

### 비교 — Kotlin 코루틴 / JS async

```
Kotlin (CPS 변환):
  suspend fun foo()  → fun foo(c: Continuation): Any
  Continuation 객체가 *힙*에 별도 할당 (이전 챕터 02-suspend-function.md)
  state machine class — JVM 객체, GC 부담

JS:
  async function foo() → Promise 반환
  Promise는 *항상* 힙 객체, microtask 큐로 스케줄
  V8 등이 최적화하지만 항상 객체 의식

Rust:
  enum + Future impl — 호출자 stack에 zero-cost
  *명시적으로 Box*하지 않는 한 힙 없음
```

---

## 🤔 트레이드오프

```
컴파일 시점 상태 머신 생성 (Rust):
  ✅ Zero-cost — 추상화 비용을 어셈블리로 증명 가능
  ✅ 단일 함수 호출 비용 = 일반 함수 호출과 비슷 (call + tag check)
  ✅ no_std에서도 동작 (할당 없음)
  ❌ 컴파일러 무거움 (긴 함수일수록 기하급수)
  ❌ 변환된 enum 크기를 예측하기 어려움 (살아남는 변수 분석)
  ❌ MutexGuard 등 !Send를 across await 하면 사용 불가
  ❌ 디버거에서 보기 어려움 (실제 코드와 다름)

런타임 객체 할당 (JS, Kotlin):
  ✅ 어떤 함수든 균일하게 처리
  ✅ 디버깅이 직관적
  ❌ 매 await마다 객체 할당 + GC 부담
  ❌ throughput 한계

cargo expand의 가치:
  → "이상하게 안 동작한다" 디버깅의 강력한 무기
  → !Send 에러의 정확한 원인 추적
  → 큰 Future 크기의 원인이 어떤 await variant인지 확인
```

---

## 📌 핵심 정리

```
async fn → impl Future 반환 함수
  async fn f() -> T  ⇔  fn f() -> impl Future<Output = T>
  컴파일러가 익명 타입 (enum + Future impl) 생성

생성 enum의 형태
  Start { 인자들 }
  AwaitingN { 살아남는 변수들, fut_N: FutureType_N }
  Done

살아남는 변수
  각 await 지점에서 그 이후로도 쓰이는 변수만 enum 필드
  drop(x)이 await 전이면 x는 보관 안 됨
  RAII 객체(MutexGuard)는 명시적 drop 없으면 await 통과

poll의 동작
  loop { match state { ... } }
  inner Future poll → Ready면 다음 state로 전이, Pending이면 그대로 전파
  Done에서 다시 poll → panic

거부 에러
  E0277 — future is not Send (across await에 !Send 값)
  E0382 — moved across await (소유권 이동된 값 사용)

cargo expand
  async fn → impl Future 변환의 *첫 단계* 확인
  진짜 상태 머신은 -Zunpretty=hir,mir 등 nightly 옵션 필요
```

---

## 🤔 생각해볼 문제

**Q1.** `async fn`은 *generic associated type*(GAT) 이전에는 trait 메서드로 만들 수 없었다. 왜? 그리고 `async-trait` 크레이트는 이를 어떻게 우회했는가?

**Q2.** 다음 두 async fn 중 어느 쪽이 더 큰 Future를 만드는가? 왜?
```rust
async fn a() {
    let buf = vec![0; 1_000_000];
    tokio::task::yield_now().await;
    drop(buf);
}
async fn b() {
    let buf = vec![0; 1_000_000];
    drop(buf);
    tokio::task::yield_now().await;
}
```

**Q3.** `async fn` 안에서 `Rc<T>`를 *await 너머로* 쓰면 컴파일 에러가 난다. 왜인가? `Arc<T>`로 바꾸면 왜 통과되는가? 같은 코드 패턴이 *block_on*으로만 실행될 거라면 *왜* 그래도 거부되는가?

> 💡 **해설**
>
> **Q1.** trait 메서드의 반환 타입에 `impl Trait`는 *return position impl Trait in trait*(RPITIT)가 안정화되기 전엔 불가능했다. trait 정의에서 "이 메서드는 Future를 반환한다 — 어떤 구체 타입인지는 impl이 결정"을 표현할 수단이 없었다. async fn은 본질적으로 *익명 Future*를 반환하므로 이 표현이 필요하다. `async-trait` 크레이트는 매크로로 "반환 타입을 `Pin<Box<dyn Future<Output = T> + Send + 'async_trait>>`로 *고정*"하는 우회법을 썼다 — *힙 할당과 동적 디스패치* 비용이 든다. Rust 1.75+에서 RPITIT가 안정화되며 trait에 직접 `async fn`을 쓸 수 있게 되었지만, dyn-safety 등 제약은 여전히 남아 있다.
>
> **Q2.** `a()`가 더 큼. `a`는 `buf`가 await 시점에 살아 있어 1MB가 enum variant에 통째로 들어간다 → sizeof(FutureA) ≈ 1MB. `b`는 `drop(buf)` 후 await이므로 buf는 죽었고 enum에 안 들어감 → 매우 작음. 이게 `async` 코드에서 큰 버퍼를 다룰 때 "사용 끝나면 명시적 drop, 그 다음 await"이 권장되는 이유.
>
> **Q3.** `tokio::spawn`은 `Send + 'static` Future를 요구한다 — 작업이 다른 스레드로 옮겨질 수 있어서. `Rc<T>`는 `!Send`(스레드 카운터 비원자) → across await하면 Future도 `!Send` → spawn 거부. `Arc<T>`는 `Send` → 통과. `block_on`(현재 스레드)으로만 쓰겠다면 `Send`가 *논리적으로* 필요 없지만, `tokio::spawn`은 단일 시그니처라 다 거부한다. 회피책은 `LocalSet` + `spawn_local`로 같은 스레드에 묶기 — 그러면 `!Send` Future도 spawn 가능. 핵심은 "Future의 Send-ness는 *across-await 값들의 union*의 Send-ness로 결정"되며, 이게 *Future 타입에 자동으로 전파*된다는 점.

---

<div align="center">

**[⬅️ 이전: Future 트레이트](./01-future-trait.md)** | **[다음: 실행기와 런타임 ➡️](./03-executor-and-runtime.md)**

</div>

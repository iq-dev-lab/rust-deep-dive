# async 비교 — JS Promise, Go 고루틴, Kotlin 코루틴과 무엇이 다른가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- JS Promise / Go 고루틴 / Kotlin 코루틴 / Rust async — 네 가지 모델의 *근본적 차이*는?
- "색깔 함수(function colors)" 문제는 무엇이며 어떤 언어가 겪고 어떤 언어가 피하는가?
- Go 고루틴은 어떻게 *동기처럼 보이는 비동기*를 만드는가? 그 비용은?
- Kotlin 코루틴의 `suspend` 변환과 Rust의 `async` 변환은 어디서 갈라지는가?
- 왜 Rust는 "색깔 있는" 길을 택했나 — 그 선택의 *결과*는?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 가지 문제(동시성), 네 가지 답

```
같은 시나리오: HTTP 요청 두 개를 *동시에* 보내고 결과를 모은다

JavaScript:
  const [a, b] = await Promise.all([fetch('/a'), fetch('/b')]);

Go:
  var a, b []byte
  var wg sync.WaitGroup; wg.Add(2)
  go func() { defer wg.Done(); a = httpGet("/a") }()
  go func() { defer wg.Done(); b = httpGet("/b") }()
  wg.Wait()

Kotlin (coroutines):
  val a = async { httpGet("/a") }
  val b = async { httpGet("/b") }
  val (ra, rb) = a.await() to b.await()

Rust:
  let (a, b) = tokio::join!(http_get("/a"), http_get("/b"));
```

코드 형태는 비슷한데, *언어가 보는 세계*는 매우 다릅니다. 이 차이가 *시그니처, 비용, 디버깅, 인터롭*에 모두 영향을 미칩니다.

### 비교의 축 4개

```
[1] 함수 색깔 (function color)
    sync 함수가 async 함수를 호출 가능한가?
    
[2] 실행 모델 (push vs pull)
    실행기가 작업을 *밀어내는가* 아니면 *끌어오는가*?
    
[3] 메모리 모델 (heap vs stack)
    각 비동기 작업이 힙 객체인가, stack 상태머신인가?
    
[4] 런타임 의존성
    언어 런타임이 강제되는가, 선택인가?
```

이 네 축으로 보면 각 언어의 *디자인 선택*과 그 *대가*가 명확해집니다.

---

## 😱 잘못된 이해

### Before: Go의 고루틴이 가장 우월하다 — "그냥 `go`만 붙이면 끝"

```go
// ❌ 잘못된 이해
// "고루틴이 가장 단순하고 빠르다"

// ✅ 실제 비교:
// 고루틴은 *경량 스레드* — 각각 stack을 가짐 (초기 ~2KB, 동적 확장)
// 백만 개 고루틴 = ~2GB 메모리 baseline
// Rust async Task는 *상태 머신 + 약간의 wrapper* — 보통 ~100-500 B
// 백만 개 async task = ~100-500MB
// 메모리 측면에서 Rust async가 10-20배 효율적
// 다만 *프로그래밍 단순함*은 Go가 훨씬 우월 (색깔 문제 없음)
```

### Before: async/await는 모두 같은 것이다

```rust
// ❌ 잘못된 이해
// "JS async, Python async, Rust async, C# async — 다 같은 거 아냐?"

// ✅ 실제:
// 문법은 비슷하지만 의미가 다르다
// JS async fn:     항상 Promise 반환, *호출 즉시* 실행 시작 (eager)
// Python async fn: 코루틴 객체 반환, await/loop가 실행 (lazy, JS와 비슷)
// C# async:        Task<T> 반환, 호출 즉시 실행 시작 (eager)
// Rust async fn:   Future 반환, 누군가 poll할 때까지 아무 일 안 함 (lazy)
// → JS/C#은 eager, Rust는 lazy — 미묘하지만 큰 차이 (cancellation 영향)
```

### Before: Kotlin suspend와 Rust async는 같은 변환이다

```rust
// ❌ 잘못된 이해
// "둘 다 CPS/state-machine으로 변환되니 같다"

// ✅ 실제:
// 둘 다 상태 머신이지만 결과가 다르다
// Kotlin:
//   suspend fun foo()                ← 시그니처
//   → fun foo(c: Continuation): Any  ← 변환 결과 (Continuation 인자 추가)
//   호출자가 Continuation을 만들어 넘김, 피호출자가 결과를 callback으로 통지
//   상태 머신과 Continuation은 *JVM 객체* (힙)
//
// Rust:
//   async fn foo() -> T              ← 시그니처
//   → fn foo() -> impl Future<Output = T>  ← 변환 결과 (반환 타입 변경)
//   호출자가 Future를 받아 poll(자기 Waker 넘기며)
//   상태 머신은 *stack-allocatable enum* — 값 (힙 X)
//
// 비용 비교:
//   Kotlin: Continuation 객체 = 매 suspend fn 호출마다 힙 잠재 (escape analysis로 일부 제거)
//   Rust:   Future = 호출자 stack에 임베드 (Box::pin 안 하면 힙 0)
```

---

## ✨ 올바른 이해와 패턴

### After: 4언어 비교 매트릭스

```
                 │  JavaScript │     Go      │  Kotlin     │   Rust      
─────────────────┼─────────────┼─────────────┼─────────────┼─────────────
 함수 색깔        │   있음       │   없음       │   있음       │   있음       
 실행 모델        │   push      │   push      │   push      │   pull      
 작업 단위        │   Promise   │   Goroutine │   Coroutine │   Future    
 메모리 위치      │   힙        │   힙(stack) │   힙         │   stack(인라인)
 런타임           │   JS 엔진   │   강제      │   선택       │   선택      
 cancellation    │  AbortCtrl  │   ctx.Done  │   Job.cancel│   drop(fut) 
 backpressure    │   별도      │   채널        │   Flow       │   자연스러움  
 색깔 없는 호출   │     X       │     ✓       │     X       │     X       
```

### After: Push vs Pull 모델

```
PUSH 모델 (JS/Go/Kotlin):
  작업 1 ──▶ 결과 준비 ──▶ 자기를 *알려줌* (콜백 / Continuation / 스케줄러)
  
PULL 모델 (Rust):
  실행기 ──▶ poll(작업 1)  "결과 있어?"
  작업 1 ──▶ Ready / Pending 답
  Pending이면 Waker 등록, 외부 이벤트가 wake() → 실행기가 다시 poll

push의 장점: API가 직관적, "이벤트 발생 → 콜백" 같은 멘탈 모델
push의 단점: 매 작업이 객체로 표현됨 (힙), backpressure 별도
pull의 장점: 작업이 *값* — stack-friendly, cancellation = drop, backpressure 자연스러움
pull의 단점: Waker·Pin 등 복잡, 진입 장벽 높음
```

### After: 색깔 함수 문제

Bob Nystrom의 ["What Color Is Your Function?"](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/) 에세이가 핵심:

```
어떤 언어에서 함수가 두 *색*으로 나뉜다:
  - 빨간 함수 (sync)
  - 파란 함수 (async)

규칙:
  - 빨간 함수에서 빨간 함수 호출 ✓
  - 파란 함수에서 파란 함수 호출 ✓
  - 파란 함수에서 빨간 함수 호출 ✓
  - 빨간 함수에서 파란 함수 호출 ✗ ← 이게 색깔 문제

결과:
  - 한 모듈을 async로 만들면 호출하는 모든 코드가 async가 되어야 함 (전염)
  - 라이브러리 작성자는 sync/async 두 버전을 만들어야 (코드 중복)
  - 추상화가 어려움 (sync HashMap을 async에서 쓰기는 OK, 그 반대는 X)
```

| 언어 | 색깔 있음? | 이유 |
|------|----------|------|
| JS | ✓ | `await`는 `async` 함수 안에서만 |
| Python | ✓ | 같음 |
| C# | ✓ | 같음 |
| Kotlin | ✓ | `suspend` 함수는 `suspend` 또는 `runBlocking` 등 진입점 안에서만 |
| Rust | ✓ | `.await`는 `async` 블록/함수 안에서만 (E0728) |
| Go | ✗ | 모든 함수가 같은 색 — 어디서든 호출 가능 |

### After: Go가 색깔 문제를 푸는 비용

```
Go의 해법:
  매 함수 호출 = 잠재적 양보 지점
  goroutine은 stack을 자기가 가짐 (segmented stack)
  blocking call → runtime이 자동으로 다른 goroutine 스케줄
  → 프로그래머는 "그냥 짠다"

비용:
  [1] 매 함수 호출에 stack 검사 (자동 확장)
  [2] 모든 IO는 *runtime 통해* — 직접 syscall 불가 (sometimes via raw)
  [3] Goroutine당 ~2KB 베이스 + 동적 확장 → 메모리 비용
  [4] 런타임이 모든 걸 알고 있어야 → GC 강제, 임베디드 불가
  [5] CGO 호출 비용 큼 (스택 전환 필요)

Rust의 선택:
  zero-cost와 임베디드 호환을 위해 색깔 *받아들임*
  대가: 학습 곡선, 라이브러리 단편화
```

---

## 🔬 내부 동작 원리 — 같은 코드, 네 언어의 변환

### 1. 시나리오 — 두 번 await

```
async function foo() {
  const a = await stepA();
  const b = await stepB(a);
  return b;
}
```

### 2. JavaScript (V8)

```js
// async function foo() { ... } 의 변환 (개념):
function foo() {
  return new Promise((resolve, reject) => {
    let _state = 0;
    let _a;
    function step(value) {
      try {
        switch (_state) {
          case 0:
            _state = 1;
            stepA().then(step, reject);
            return;
          case 1:
            _a = value;
            _state = 2;
            stepB(_a).then(step, reject);
            return;
          case 2:
            resolve(value);
            return;
        }
      } catch (e) { reject(e); }
    }
    step(undefined);
  });
}

// 특징:
//   - foo() 호출 즉시 Promise 객체 생성 + step(undefined) 실행 시작 (eager)
//   - 각 Promise는 *V8 힙 객체*
//   - microtask 큐로 chaining
```

### 3. Go (Goroutine)

```go
func foo() B {
    a := stepA()       // blocking call로 보이지만
    b := stepB(a)      // runtime이 알아서 다른 goroutine 스케줄
    return b
}

// 변환은 없다 — 그대로 실행되지만
// stepA가 IO에서 blocking이 되면:
//   runtime이 그 시점에 *현재 goroutine을 park*
//   다른 goroutine으로 스위치 (m:n 스케줄러)
//   IO 완료 시 *원래 goroutine을 unpark*
//
// 특징:
//   - 함수 본문에 변환 없음 — 시그니처도 변경 없음
//   - 각 goroutine = 약 2KB stack + GMP 자료구조
//   - blocking 흉내가 진짜 blocking이 아닌 runtime 협력 양보
```

### 4. Kotlin (Coroutine — CPS)

```kotlin
suspend fun foo(): B {
    val a = stepA()
    val b = stepB(a)
    return b
}

// 컴파일러 변환 (개념, Continuation 추가):
public final Object foo(Continuation completion) {
    foo$1 cont;
    if (completion instanceof foo$1 && ...) {
        cont = (foo$1) completion;
        cont.label -= Integer.MIN_VALUE;
    } else {
        cont = new foo$1(completion);
    }
    Object result = cont.result;
    Object suspended = IntrinsicsKt.getCOROUTINE_SUSPENDED();
    switch (cont.label) {
        case 0:
            ResultKt.throwOnFailure(result);
            cont.label = 1;
            result = stepA(cont);
            if (result == suspended) return suspended;
            // fall through
        case 1:
            ResultKt.throwOnFailure(result);
            cont.a = (A) result;
            cont.label = 2;
            result = stepB(cont.a, cont);
            if (result == suspended) return suspended;
            // fall through
        case 2:
            ResultKt.throwOnFailure(result);
            return result;
    }
    throw new IllegalStateException();
}

class foo$1 extends ContinuationImpl { 
    Object a;
    int label;
    // ...
}

// 특징:
//   - 시그니처 변경 (Continuation 인자 추가)
//   - 상태 머신 = ContinuationImpl 서브클래스 = JVM 객체 (힙)
//   - "Continuation 자체"가 콜백이자 상태 보관
//   - escape analysis로 일부 stack-allocate 가능
```

### 5. Rust

```rust
async fn foo() -> B {
    let a = step_a().await;
    let b = step_b(a).await;
    b
}

// 컴파일러 변환 (개념):
enum Foo {
    Start,
    AwaitingA { fut: StepAFut },
    AwaitingB { fut: StepBFut },
    Done,
}

impl Future for Foo {
    type Output = B;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<B> {
        // match → 상태 전이
    }
}

// 호출자:
// let mut f = foo();                 // 상태 머신 enum 만들기 (lazy)
// let pinned = pin!(f);
// pinned.poll(&mut cx);              // 실행기/사용자가 poll해야 진행

// 특징:
//   - 시그니처 변경 (반환 타입이 impl Future)
//   - 상태 머신 = enum (값) — 호출자 stack에 통째로
//   - Continuation 객체 별도 없음 — Waker가 그 역할
//   - 호출은 lazy — poll 전까진 아무 일 안 함
```

### 6. 메모리 비교

```
시나리오: 1만 개의 동시 작업, 각 작업은 짧은 await 한 번씩

JS (Node.js):
  Promise 객체 1만 + microtask + closure 캡처
  ~ 5-10 MB

Go:
  Goroutine 1만 + 각자 stack
  ~ 20-40 MB (stack 2KB+)

Kotlin (JVM):
  Continuation impl 1만 + 상태 머신 객체
  ~ 5-15 MB (객체당 ~ 500B-1KB)

Rust (Tokio):
  Task wrapper + Future 인라인 enum
  ~ 1-5 MB (작업당 ~ 100-500B)
  → 가장 효율
```

### 7. Cancellation 비교

```
JS:    AbortController + AbortSignal 명시적 전파
       const ac = new AbortController();
       fetch(url, { signal: ac.signal });
       ac.abort();
       → 라이브러리가 signal을 지원해야 함

Go:    context.Context 명시적 전파
       ctx, cancel := context.WithCancel(parent)
       go work(ctx, ...)
       cancel()  // 모든 child 통보
       → 모든 함수가 ctx 받아야 (boilerplate)

Kotlin: Job.cancel() — structured concurrency
        val job = launch { ... }
        job.cancel()
        → CoroutineScope 안의 모든 child가 자동 취소
        → CancellationException 던지기 (협력적)

Rust:   Future를 drop하면 끝
        let mut f = work();
        // ... 안 끝났는데 그냥 안 쓰면
        drop(f);  // 상태 머신 drop = 캔슬
        → 별도 통보 메커니즘 불필요
        → 다만 drop이 적시 실행되어야 (await 한 직후, JoinHandle 등)
```

### 8. 시그니처에서 본 색깔

```rust
// Rust: 색깔이 시그니처에 박힘
fn         do_work() -> i32 { /* sync */ }
async fn   do_work() -> i32 { /* async */ }

// 이 둘은 *완전히 다른 함수* — 같은 이름이라도 별 함수
// 빨간 함수 안에서 파란 함수 호출 → E0728
```

```kotlin
// Kotlin: suspend가 시그니처에 박힘
fun        doWork(): Int = ...
suspend fun doWork(): Int = ...

// 같음 — 시그니처에 키워드, 호출 규약 다름
```

```go
// Go: 시그니처에 색깔 없음
func doWork() int { /* sync일 수도, blocking IO일 수도 */ }

// 호출하는 입장에서 *알 수 없다*
// 다만 runtime이 알아서 처리 — "그냥 동작"
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 throughput 비교

```rust
// Rust (Tokio)
#[tokio::main]
async fn main() {
    let start = std::time::Instant::now();
    let mut hs = vec![];
    for _ in 0..100_000 {
        hs.push(tokio::spawn(async {
            tokio::time::sleep(std::time::Duration::from_millis(10)).await;
        }));
    }
    for h in hs { h.await.unwrap(); }
    println!("{:?}", start.elapsed());
}
// ~ 250-400 ms (10ms sleep + 스케줄링 오버헤드)
```

```go
// Go 동등
func main() {
    start := time.Now()
    var wg sync.WaitGroup
    for i := 0; i < 100_000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            time.Sleep(10 * time.Millisecond)
        }()
    }
    wg.Wait()
    fmt.Println(time.Since(start))
}
// ~ 200-300 ms (goroutine 시작 비용 약간 더)
```

```js
// JS (Node.js)
async function main() {
    const start = Date.now();
    const tasks = [];
    for (let i = 0; i < 100_000; i++) {
        tasks.push(new Promise(r => setTimeout(r, 10)));
    }
    await Promise.all(tasks);
    console.log(Date.now() - start);
}
main();
// ~ 350-500 ms (Promise 객체 + microtask 비용)
```

### 실험 2: 색깔 함수 문제 직접 부딪치기

```rust
// Rust
fn sync_caller() {
    fetch_data().await;   // ❌ E0728: await outside async
}

async fn async_helper() {
    let x = compute_pure(42);   // ✓ sync 함수는 어디서나 OK
    let y = fetch_data().await; // ✓ async에선 .await OK
}
```

```go
// Go — 색깔 없음
func sync_caller() {
    data := fetchData()   // 이게 IO하면 runtime이 알아서 처리
}
```

### 실험 3: Future drop으로 cancellation

```rust
use tokio::time::{sleep, Duration, timeout};

async fn long_work() -> i32 {
    println!("start");
    sleep(Duration::from_secs(10)).await;
    println!("end");
    42
}

#[tokio::main]
async fn main() {
    let result = timeout(Duration::from_secs(1), long_work()).await;
    // timeout 발생 → long_work의 Future가 drop됨 → sleep 도중 취소
    // "end" 출력 안 됨
    println!("{:?}", result);  // Err(Elapsed)
}
```

→ 별도 cancellation 채널 없이 *drop*만으로 끝.

### 실험 4: Kotlin 비교 — Continuation 객체화

```kotlin
suspend fun fetch(): String {
    delay(100)
    return "ok"
}

suspend fun main() {
    val v = fetch()
    println(v)
}
// 디컴파일 시 fetch는 Object 반환 + Continuation 인자
// main도 마찬가지 — Continuation을 fetch에 넘김
// 이 Continuation 객체들이 JVM heap에 쌓임
```

---

## 📊 측정

```
작업 시작 비용:
  Go goroutine:           ~ 1-2 μs (stack 할당 + GMP 등록)
  Kotlin coroutine:       ~ 500-1500 ns (Continuation 할당)
  JS Promise (await만):   ~ 100-300 ns (V8 최적화 후)
  Rust Tokio spawn:       ~ 200-500 ns (Box::pin + 큐 push)
  Rust .await(spawn 없음): ~ 1-5 ns (인라인된 상태 머신 분기)

메모리 — 100만 개 동시 작업:
  Go:    ~ 2-4 GB (goroutine stack)
  Kotlin: ~ 100-500 MB (Continuation 객체)
  JS:    ~ 200-800 MB (Promise + 클로저)
  Rust:  ~ 50-300 MB (Future + Task wrapper)

context switch 비용 (작업 간 전환):
  Go:     ~ 100-300 ns (러ntime 협력)
  Kotlin: ~ 50-200 ns (suspend resume)
  Rust:   ~ 50-150 ns (poll 한 번 + Waker)
  OS thread: ~ 1-5 μs (커널 모드 진입)

throughput (HTTP echo, single core):
  Rust + hyper:     ~ 1M req/s
  Go + net/http:    ~ 200-300K req/s
  Node.js HTTP:     ~ 100-200K req/s
  Kotlin + Ktor:    ~ 200-400K req/s
  → Rust 우위 — zero-cost 상태 머신 + 효율적 work-stealing
```

---

## 🤔 트레이드오프

```
JavaScript (Promise + async/await):
  ✅ 단일 스레드 이벤트 루프 — race 없음
  ✅ 친숙한 문법, 모든 곳에 적용
  ❌ 색깔 문제 — async 전염
  ❌ Promise 객체 매번 힙
  ❌ blocking call 막아 두기 어려움 (CPU bound는 worker_threads)

Go (Goroutine):
  ✅ 색깔 없음 — 모든 함수 균등
  ✅ "동기처럼 짠다"의 진정한 구현
  ✅ stdlib만으로 동시성 완비
  ❌ runtime 강제 — 임베디드 불가
  ❌ goroutine stack 메모리 비용
  ❌ GC 압박 (큰 작업은 부담)
  ❌ data race는 별도 (sync.Mutex)

Kotlin (Coroutine):
  ✅ JVM 위에서 동작 — 기존 Java 코드와 인터롭
  ✅ structured concurrency (Job tree)
  ✅ Flow로 backpressure 자연스러움
  ❌ Continuation 힙 객체 비용
  ❌ JVM 의존 — 임베디드 불가
  ❌ 색깔 문제 (Java에서 호출하기 까다로움)

Rust (async/await + Future):
  ✅ Zero-cost — 추상화 비용 어셈블리로 증명
  ✅ no_std 호환 — 임베디드부터 wasm까지
  ✅ Future = 값 — cancellation이 drop
  ✅ 백압력(backpressure)이 자연스러움 (poll이 안 일어나면 진행 없음)
  ❌ 색깔 문제 + Pin + Send 경계 + 'static 등 복잡한 규칙
  ❌ 런타임 단편화 (Tokio vs async-std vs 등)
  ❌ 진입 장벽 가장 높음

선택 기준:
  - 시스템 / 임베디드 / 최고 throughput → Rust
  - 백엔드 단순성 / 빠른 prototyping → Go
  - JVM 생태계 / 기존 Java 코드와 통합 → Kotlin
  - 브라우저 / 가벼운 BFF → JS
```

---

## 📌 핵심 정리

```
네 가지 모델
  JavaScript: Promise + push, 힙 객체, 색깔 있음, eager
  Go:         Goroutine + push, 자체 stack, 색깔 없음, eager
  Kotlin:     Coroutine + push, Continuation 객체, 색깔 있음, lazy
  Rust:       Future + pull, 인라인 enum, 색깔 있음, lazy

핵심 분류 축
  [1] 색깔 함수 문제 — Go만 면제, 나머진 있음
  [2] Push (실행 알림) vs Pull (실행기 query) — Rust만 pull
  [3] 작업 단위가 힙 객체인가 stack 값인가 — Rust만 stack-friendly
  [4] 런타임 강제 vs 선택 — Go는 강제, Kotlin/Rust는 선택, JS는 엔진과 통합

Rust의 선택: 색깔 있는 길
  대가: 학습 곡선, 라이브러리 단편화, Pin 복잡성
  대가의 보상: zero-cost, no_std 호환, 임베디드까지

색깔 함수 문제 (Bob Nystrom)
  파란(async) 함수 안에서만 다른 파란 함수 호출 가능
  빨간(sync) 함수에서 파란 함수 호출 불가
  → API가 sync/async 두 버전 필요해지는 단편화 압력

Cancellation 비교
  JS:     AbortController + signal (명시적)
  Go:     context.Context (명시적)
  Kotlin: Job tree + CancellationException (structured)
  Rust:   Future drop (값의 lifecycle과 동기화)

성능 우위 (Rust)
  Future 인라인 + work-stealing → throughput 1order of magnitude
  메모리 효율 → 100만 동시 작업 가능
  zero-cost → 인터럽트 핸들러 안에서도 (embassy)

생태계 단편화 (Rust 단점)
  Tokio 전용 vs async-std 전용 라이브러리
  async-trait 등 우회 도구의 비용
  → Rust 팀이 점진적으로 해소 중 (async fn in trait 안정화 등)
```

---

## 🤔 생각해볼 문제

**Q1.** Go는 색깔 함수 문제를 *완전히* 푼 것처럼 보인다. 그런데 Rust 팀은 "Go식" 모델을 채택하지 않았다. 그 결정의 *근본 이유*는 무엇이며, "색깔 있는 길"이 임베디드까지 다다르는 메커니즘은?

**Q2.** Kotlin의 `suspend` 변환은 시그니처에 `Continuation` 인자를 추가하고, Rust의 `async`는 반환 타입을 `impl Future`로 바꾼다. 둘 다 상태 머신을 만드는데 왜 *다른 방식*을 택했는가? 이 차이가 *Java/Rust와의 인터롭*에 어떤 영향?

**Q3.** JS는 *eager*(Promise 생성 즉시 실행 시작), Rust는 *lazy*(poll 전까지 멈춤). 같은 코드 `let f = work(); /* 1초 후 */ f.await;`에서 두 언어 동작 차이는? lazy의 *장점*은 무엇이고 *함정*은 무엇인가?

> 💡 **해설**
>
> **Q1.** 근본 이유는 *zero-cost*와 *no_runtime 호환*. Go식 goroutine은 *언어 런타임*이 모든 함수 호출에서 stack 확인과 잠재적 스케줄링을 수행해야 한다. 이걸 강제하면 (a) 임베디드(no_std, no_alloc)에 못 들어감 — runtime이 너무 무거움. (b) C/C++과의 인터롭에 비용(CGO 경계 stack switch). (c) "단순한 함수 호출"의 의미가 변함 — Rust가 약속한 zero-overhead와 충돌. 색깔 있는 모델은 *언어 수준에서 변환만 일어남* — async fn → 상태 머신 enum + Future impl. 런타임은 외부 크레이트, no_std에서는 embassy 같은 작은 실행기 사용. 즉 임베디드 ARM Cortex-M0에서도 async/await 작동. Rust가 색깔의 *교환 가치*로 얻은 게 zero-runtime-cost와 universal target.
>
> **Q2.** Kotlin은 *JVM 인터롭*이 가장 큰 제약이었다. JVM은 메서드 반환 타입을 자유롭게 못 바꾼다 — 기존 호출자 바이트코드가 깨짐. 그래서 시그니처를 그대로 두되 *마지막 인자 추가* (호출 규약은 변경 가능). 반면 Rust는 *반환 타입을 자유롭게 바꿀 수 있는 환경* (소스 컴파일, ABI 안정화 안 됨). 그래서 `impl Future` 반환이 자연스러움. 인터롭 영향: (a) Java에서 Kotlin suspend 함수 직접 호출은 *가능*하지만 `Continuation`을 손으로 만들어야 해 까다로움. `kotlinx-coroutines-jdk8`이 `CompletableFuture`로 변환하는 헬퍼 제공. (b) C에서 Rust async fn 호출은 *원천적으로 곤란* — Future는 익명 타입, C에 노출 불가. 보통 `Box<dyn Future>` + `Pin` + 런타임 `block_on`으로 동기 wrapper를 만들거나, `extern "C"` 콜백 형식으로 변환. → 인터롭의 *방향*과 *수단*이 다른 디자인을 만든 셈.
>
> **Q3.** JS: `work()`가 *즉시 실행 시작*, 1초 후 `await`은 그저 이미 진행 중인(혹은 끝난) Promise의 결과를 가져옴. Rust: `work()`는 *Future 값* 만 만들고 *아무 코드도 실행 안 함*. 1초 후 `f.await`이 비로소 첫 poll, 거기서부터 시작. 즉 Rust의 코드는 **1초 늦게 시작**한다. lazy의 장점: (1) cancellation이 단순 — Future를 만들었다가 안 쓰면 그냥 drop, 비용 0. (2) combinator (`select!`, `join!`)가 자연스러움 — 여러 Future를 만들어 *원하는 것만 poll*. (3) 자원 사용 시점을 호출자가 통제 — IO 시작이 *예측 가능*. lazy의 함정: (a) `let f = make_fetch(); /* 사이드 이펙트 기대 */`는 작동 안 함 — `.await`이나 spawn 안 하면 *fetch 자체가 일어나지 않음*. (b) 일부 작업을 *백그라운드*로 두고 싶을 때 `tokio::spawn`이 필요 — JS는 그냥 호출하면 됨. 이 차이가 "Rust async는 처음에 직관과 다르다"의 주요 원인. 표준 컴파일러 경고 `unused implementer of Future`가 흔히 발생하는 이유도 같음.

---

<div align="center">

**[⬅️ 이전: Waker와 깨우기](./05-waker-and-wakeup.md)** | **[다음 챕터: unsafe의 의미 ➡️](../unsafe-ffi-performance/01-unsafe-meaning.md)**

</div>

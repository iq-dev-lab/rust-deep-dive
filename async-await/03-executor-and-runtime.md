# 실행기와 런타임 — 왜 표준에 없는가, Tokio가 뭘 하는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Rust는 *왜* async 런타임을 표준 라이브러리에 넣지 않았는가?
- "실행기(executor)"와 "런타임(runtime)"은 같은 말인가 다른 말인가?
- Tokio는 정확히 *무엇을* 제공하는가 — 스케줄러? 리액터? 둘 다?
- work-stealing 스케줄러란 무엇이며 왜 빠른가?
- 50줄짜리 *미니 실행기*는 어떻게 작동하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 async 코드가 *너무 다른 환경*에서 돌아야 한다

```
환경              스레드     힙       IO 모델               타이머
─────────────────────────────────────────────────────────────────────
임베디드 ARM      없음/1     없을수도  MMIO + 인터럽트       HW 타이머
서버 Linux x64    수십       있음     epoll                 timerfd
서버 Windows      수십       있음     IOCP                  GetSystemTime
macOS/BSD         수십       있음     kqueue                kqueue
WebAssembly       없음       있음     fetch/setTimeout      setTimeout
```

이 5개 환경에 *공통의 런타임*을 표준에 넣으면:
- 임베디드는 너무 무거워서 못 씀
- 서버는 OS별 최적화 못 함
- WebAssembly는 호스트(JS)와 충돌

→ Rust 팀의 결단: **"async/await 문법과 Future trait는 표준에. 실행은 외부 크레이트가 정하라."**

### 분리의 결과

```
표준 라이브러리(std)
├─ 문법: async/await
├─ 트레이트: Future, Poll, Waker, Context
├─ 유틸: futures::join! (서드파티 futures 크레이트)
└─ 실행기: 없음 ← 이것이 결단

외부 생태계
├─ Tokio        — multi-thread work-stealing, epoll/kqueue/IOCP
├─ async-std    — std API 미러링
├─ smol         — 작고 단순
├─ embassy      — 임베디드 (no_std + no_alloc 가능)
└─ wasm-bindgen-futures — 브라우저 (JS 이벤트 루프 위에)
```

이 결단은 두 가지 부작용을 낳았습니다:
1. *런타임 단편화* — 라이브러리가 Tokio 전용/async-std 전용으로 갈림
2. *학습 곡선* — "async를 쓰려면 Tokio 의존성을 추가해야 함" → 첫인상 무거움

---

## 😱 잘못된 이해

### Before: Tokio는 *그냥* 스레드 풀이다

```rust
// ❌ 잘못된 이해
// "tokio::spawn은 ThreadPool::execute와 같다 — 그냥 다른 스레드에서 돌리는 것"

// ✅ 실제:
// Tokio는 두 가지를 합친다:
// [1] 실행기(executor) — Future를 *poll하는* 부분 (work-stealing 스케줄러)
// [2] 리액터(reactor)   — IO 이벤트가 도착하면 *Waker로 깨우는* 부분 (mio + epoll/kqueue/IOCP)
// 스레드 풀은 [1]의 *구현 방식*일 뿐, 핵심은 "Future + Waker 협력 모델"이다.
```

### Before: `tokio::spawn`은 OS 스레드를 새로 만든다

```rust
// ❌ 잘못된 이해
let h = tokio::spawn(async { work().await });
// "이 시점에 새 OS 스레드가 만들어진다"

// ✅ 실제:
// tokio::spawn은 *Future를 Tokio의 작업 큐에 enqueue*할 뿐이다.
// Tokio 런타임은 시작 시 N개(보통 cpu 코어 수)의 worker 스레드를 미리 만들어 둔다.
// spawn된 작업은 *기존 worker 중 하나*에 배정된다 (work-stealing이 적절히 분산).
// → 한 번에 백만 개를 spawn해도 OS 스레드는 N개뿐.
```

### Before: async-std가 Tokio보다 가볍다 / 단순하다

```rust
// ❌ 잘못된 이해
// "async-std는 Rust std와 같은 API라 더 단순하고 가볍다"

// ✅ 실제:
// API 친숙도는 그렇지만 성능/생태계는 Tokio가 사실상 표준이다.
// 대부분의 비동기 IO 라이브러리(reqwest, sqlx, tonic, axum)가 Tokio 가정.
// async-std로 가면 *작은 호환성 레이어*가 필요한 경우가 많고
// 일부 크레이트는 아예 Tokio만 지원한다.
// 가벼움이 목적이라면 `smol`이 더 적합.
```

---

## ✨ 올바른 이해와 패턴

### After: 실행기 vs 런타임 vs 리액터

```
실행기 (Executor)
  Future를 poll하는 주체
  "어떤 Future를 언제 poll할 것인가" 결정
  예: 단일 스레드 큐, work-stealing 멀티 스레드

리액터 (Reactor)
  외부 이벤트(파일 디스크립터 readable, 타이머 만료) 감시
  이벤트 발생 시 *해당 Waker.wake()* 호출
  예: epoll/kqueue/IOCP, timerfd

런타임 (Runtime)
  실행기 + 리액터 + 유틸 묶음
  사용자가 .await를 자유롭게 쓰도록 "전 시스템"을 제공
  예: Tokio Runtime, async-std runtime
```

### After: 미니 실행기의 구조

```
[작업 큐]                  [Waker로 깨워짐]
  ┌──────────┐                   │
  │ Task A   │ ◀─────────────────┘
  │ Task B   │
  │ Task C   │
  └──────────┘
       │
       ▼ pop
  ┌──────────────┐
  │ run 워커     │  ── poll(cx) ──▶ Future
  │              │                    │
  │              │ ◀─── Ready / Pending
  │              │
  │              │ Ready  → 작업 완료, 큐에서 제거
  │              │ Pending→ Waker 등록 + 큐에서 제거 (외부 이벤트 대기)
  └──────────────┘
```

### After: Tokio의 work-stealing

```
4개의 worker 스레드, 각자 로컬 큐 + 전역 큐 공유

  Worker0   Worker1   Worker2   Worker3
  [queue]   [queue]   [queue]   [queue]
   ├ T1      ├ T2      ├ (빔)    ├ T4
   ├ T3                         
   └ T5                         

Worker2가 자기 큐가 비면:
  [1] 전역 큐에서 가져오기 시도
  [2] 없으면 다른 worker의 큐에서 *훔치기* (back에서)
  → Worker0에서 T5를 훔쳐 옴

이게 'work-stealing' — Tokio, Go runtime, .NET TPL, Java ForkJoinPool이 같은 모델.
```

---

## 🔬 내부 동작 원리 — 직접 만들어 보는 미니 실행기

### 1. 50줄 미니 실행기

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::collections::VecDeque;
use std::task::{Context, Poll, Wake, Waker};

// Task = 실행기 큐의 단위
struct Task {
    future: Mutex<Pin<Box<dyn Future<Output = ()> + Send>>>,
    executor: Arc<Executor>,
}

impl Wake for Task {
    fn wake(self: Arc<Self>) {
        // Waker.wake()가 호출되면 자기 자신을 다시 큐에 enqueue
        self.executor.queue.lock().unwrap().push_back(self);
    }
}

struct Executor {
    queue: Mutex<VecDeque<Arc<Task>>>,
}

impl Executor {
    fn new() -> Arc<Self> {
        Arc::new(Executor { queue: Mutex::new(VecDeque::new()) })
    }

    fn spawn(self: &Arc<Self>, fut: impl Future<Output = ()> + Send + 'static) {
        let task = Arc::new(Task {
            future: Mutex::new(Box::pin(fut)),
            executor: Arc::clone(self),
        });
        self.queue.lock().unwrap().push_back(task);
    }

    fn run(self: &Arc<Self>) {
        loop {
            let task = match self.queue.lock().unwrap().pop_front() {
                Some(t) => t,
                None => break,
            };
            let waker: Waker = Arc::clone(&task).into();   // Wake → Waker 변환 (stable)
            let mut cx = Context::from_waker(&waker);
            let mut fut = task.future.lock().unwrap();
            // _: 진행했지만 Pending이면 이 task가 다시 큐에 들어가는 건 Waker가 책임
            let _ = fut.as_mut().poll(&mut cx);
        }
    }
}

fn main() {
    let ex = Executor::new();
    ex.spawn(async {
        println!("hello");
        // 더 복잡한 시나리오를 만들려면 자체 Waker 사용 Future를 spawn하면 됨
    });
    ex.run();
}
```

핵심 포인트:
- `Wake` 트레이트 구현 → `Arc<Self>::into::<Waker>()`로 자동 변환
- `wake()` 호출 = 자기 자신을 큐에 push
- `run()` 루프 = 큐에서 pop → poll → Ready면 끝, Pending이면 Waker가 다음 라운드 책임

### 2. 리액터가 빠진 미니 실행기의 한계

위 실행기는 *순수 CPU* 작업만 잘 돌립니다. IO를 기다리는 Future가 들어오면 그 Future가 자기 Waker를 어딘가에 등록해 두고 외부에서 깨워줘야 하는데, 미니 실행기는 그 "외부"가 없습니다.

→ 실전 런타임은 *리액터* 스레드가 epoll로 자고 있다가 IO 이벤트가 오면 Waker.wake()를 호출해 작업을 깨웁니다.

### 3. Tokio의 구조 (개념도)

```
┌──────────────────────────────────────────────┐
│              Tokio Runtime                    │
│                                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ Worker 0 │ │ Worker 1 │ │ Worker 2 │ ...  │  ← work-stealing 스케줄러
│  │ local Q  │ │ local Q  │ │ local Q  │      │
│  └──────────┘ └──────────┘ └──────────┘      │
│        │            │            │             │
│        └────────────┴────────────┘             │
│                     │                          │
│              ┌──────────────┐                  │
│              │  Global Q    │                  │
│              └──────────────┘                  │
│                                               │
│  ┌─────────────────────────────────────┐      │
│  │  Reactor (mio)                       │      │
│  │  - epoll/kqueue/IOCP                 │      │
│  │  - 타이머 휠                          │      │
│  │  - 이벤트 → Waker.wake()             │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

- **Worker**: poll 루프 도는 스레드. 자기 큐가 비면 전역/이웃에서 훔침
- **Global Queue**: spawn된 작업의 초기 등록처, 너무 많은 작업 분산용
- **Reactor**: 비동기 IO의 소스. `tokio::net::TcpStream::read`가 Pending이면 fd가 reactor에 등록됨

### 4. `#[tokio::main]` 매크로의 정체

```rust
#[tokio::main]
async fn main() {
    do_stuff().await;
}

// 매크로 펼치기 (cargo expand):
fn main() {
    let runtime = tokio::runtime::Builder::new_multi_thread()
        .enable_all()
        .build()
        .unwrap();
    runtime.block_on(async { do_stuff().await });
}
```

- `Builder::new_multi_thread()` — work-stealing 스케줄러
- `enable_all()` — IO + timer 리액터 활성화
- `block_on` — 현재 스레드를 막고 root Future가 끝날 때까지 실행

```rust
// 단일 스레드 모드도 가능
#[tokio::main(flavor = "current_thread")]
async fn main() { ... }
```

### 5. spawn 비용 — 어디서 발생하나

```rust
// tokio::spawn 호출 시:
let handle = tokio::spawn(async move {
    work().await;
});
```

내부적으로:
1. Future가 `Box::pin`으로 *힙으로* 이동 (작업 단위는 type-erased)
2. `JoinHandle`이 만들어짐 — 결과 통지 채널 포함
3. 현재 worker의 로컬 큐에 enqueue
4. JoinHandle 반환

→ 스레드 시작 비용이 아닌 *작은 힙 할당 + 큐 push* 비용. 보통 100-300ns.

### 6. block_on의 동작

```rust
// 단순화한 block_on
fn block_on<F: Future>(mut fut: F) -> F::Output {
    let mut fut = Box::pin(fut);
    let parker = Arc::new(Parker::new());  // 스레드 park/unpark
    let waker = create_waker_from(parker.clone());
    let mut cx = Context::from_waker(&waker);
    loop {
        match fut.as_mut().poll(&mut cx) {
            Poll::Ready(v) => return v,
            Poll::Pending => parker.park(),  // 스레드 sleep until unparked
        }
    }
}
```

`Waker::wake`가 호출되면 `parker.unpark()` → 스레드 깨어남 → 다시 poll.

### 7. 거부당하는 코드 — 런타임 없이 async 호출

```rust
async fn f() {}

fn main() {
    f();  // 컴파일은 됨, 그러나 아무것도 실행 안 됨
    // → unused `impl Future` that must be used 경고
}
```

```
warning: unused implementer of `Future` that must be used
 --> src/main.rs:4:5
  |
4 |     f();
  |     ^^^^
  |
  = note: futures do nothing unless you `.await` or poll them
```

→ Future는 *lazy*. Tokio::main 등 *실행기 진입점* 없으면 한 줄도 안 돌아간다.

---

## 💻 실험으로 확인하기

### 실험 1: 미니 실행기로 100 작업 돌리기

```rust
use std::sync::atomic::{AtomicI32, Ordering};

#[tokio::main]
async fn main() {
    let counter = std::sync::Arc::new(AtomicI32::new(0));
    let mut handles = vec![];
    for _ in 0..100 {
        let c = counter.clone();
        handles.push(tokio::spawn(async move {
            tokio::task::yield_now().await;
            c.fetch_add(1, Ordering::Relaxed);
        }));
    }
    for h in handles { h.await.unwrap(); }
    println!("counter = {}", counter.load(Ordering::Relaxed));  // 100
}
```

### 실험 2: current_thread vs multi_thread 성능

```rust
async fn cpu_work() -> u64 {
    let mut s: u64 = 0;
    for i in 0..1_000_000 { s = s.wrapping_add(i); }
    s
}

fn main() {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .build()
        .unwrap();
    let start = std::time::Instant::now();
    rt.block_on(async {
        let mut hs = vec![];
        for _ in 0..16 {
            hs.push(tokio::spawn(cpu_work()));
        }
        for h in hs { h.await.unwrap(); }
    });
    println!("multi-thread: {:?}", start.elapsed());

    let rt = tokio::runtime::Builder::new_current_thread().build().unwrap();
    let start = std::time::Instant::now();
    rt.block_on(async {
        let mut hs = vec![];
        for _ in 0..16 {
            hs.push(tokio::spawn(cpu_work()));
        }
        for h in hs { h.await.unwrap(); }
    });
    println!("current-thread: {:?}", start.elapsed());
}
// multi-thread:   ~ 250 ms (16 작업 / 4 코어 병렬)
// current-thread: ~ 950 ms (모두 순차)
```

### 실험 3: 거부당하는 코드 — async fn에서 std::thread::sleep

```rust
async fn bad() {
    std::thread::sleep(std::time::Duration::from_secs(1));  // ❌ blocking
    work().await;
}
```

이건 *컴파일은 통과*하지만 *실행 시*에 문제를 일으킵니다:
- 현재 worker 스레드를 1초간 막음 → 그 worker에 큐된 다른 작업 모두 정지
- multi-thread에서는 다른 worker가 work-stealing으로 일부 흡수
- current-thread에서는 모든 작업이 정지

→ tokio는 clippy lint `tokio::task::blocking_in_async_context` 등으로 잡으려 시도.

### 실험 4: spawn vs join! — 다른 의미

```rust
// spawn — 작업이 별도 task로 분리됨, 결과는 JoinHandle을 await
let h1 = tokio::spawn(work1());
let h2 = tokio::spawn(work2());
let (a, b) = (h1.await.unwrap(), h2.await.unwrap());

// join! — 같은 task 안에서 두 Future를 *교차 poll*
let (a, b) = tokio::join!(work1(), work2());
//   work1과 work2는 *같은 작업의 일부* — 분리되지 않음

// 차이:
//   spawn  → 진짜 병렬(다른 worker), JoinHandle 오버헤드
//   join!  → 단일 task 내부 동시(concurrent), 가벼움
```

---

## 📊 측정

```
런타임 시작 비용:
  Tokio multi_thread:    ~ 1-5 ms (CPU 수만큼 worker 생성, mio epoll fd 등)
  Tokio current_thread:  ~ 0.5 ms
  async-std default:     ~ 1-3 ms
  smol:                  ~ 0.3 ms

작업 spawn 비용:
  tokio::spawn:          ~ 200 ns (힙 할당 + 큐 push)
  Future 자체 .await:    ~ 1-5 ns (call + state 전이)
  → 작업을 너무 잘게 spawn하지 말자

HTTP 서버 throughput (hello world, single core):
  Tokio + axum:          ~ 700k req/s
  Tokio + hyper raw:     ~ 1M req/s
  Node.js (libuv):       ~ 350k req/s
  Go (net/http):         ~ 200k req/s
  Java Netty:            ~ 500k req/s

work-stealing 효과 (CPU 작업 100개, 4 코어):
  단일 worker:           ~ 400% baseline (단순 순차)
  4 worker + stealing:   ~ 105% baseline (거의 4배 가속)
  4 worker + no stealing(static partition): ~ 130% (불균등 분배 손해)
```

---

## 🤔 트레이드오프

```
표준에 런타임을 안 넣은 결과 — 장점:
  ✅ 임베디드(embassy)부터 서버(Tokio)까지 단일 언어
  ✅ 환경별 최적 구현 가능 (epoll vs IOCP vs HW타이머)
  ✅ Rust 자체는 동기/비동기 어디서나 같음
  ✅ 런타임 충돌 회피 — go runtime의 GMP 모델 같은 강제성 없음

표준에 런타임을 안 넣은 결과 — 단점:
  ❌ 생태계 단편화 (Tokio 전용 vs async-std 전용 라이브러리)
  ❌ "Hello, async"의 진입 장벽 — 의존성 설명 필요
  ❌ 두 런타임 섞기 어려움 (run-time 충돌)

Tokio가 사실상 표준이 된 이유:
  - 가장 먼저, 가장 빠르게 — 2017년 초기 안정화
  - mio (저수준 epoll/kqueue 추상) + Tokio (고수준) 분리
  - 생태계 끌어들이는 *킬러 앱* (hyper, tonic, sqlx)
  - work-stealing 스케줄러의 throughput 우위

런타임이 *너무* 강력한 다른 언어들:
  Go    : runtime이 GMP 스케줄러를 *강제*. 좋지만 임베디드 불가
  Erlang: BEAM VM이 actor + scheduler. 거의 OS급
  Java  : JVM이 모든 스레드/GC 관리. 런타임이 곧 플랫폼
  Rust  : *선택권*을 사용자에게. 그 대가가 단편화.
```

---

## 📌 핵심 정리

```
실행기 (Executor)
  Future를 poll하는 주체. 작업 큐 + worker 스레드.
  Wake.wake() → 작업이 큐에 다시 들어감

리액터 (Reactor)
  외부 이벤트(IO, timer) 감시 후 Waker.wake() 호출
  Tokio는 mio 기반 epoll/kqueue/IOCP 추상화 사용

런타임 (Runtime)
  Executor + Reactor + 유틸 + spawn API
  Tokio, async-std, smol, embassy, wasm-bindgen-futures

표준에 런타임이 없는 이유
  no_std부터 wasm까지 환경 다양성
  단편화 비용을 인정하고 유연성 택함

#[tokio::main]
  Builder → Runtime → block_on(async { ... })으로 펼침
  multi_thread (work-stealing) vs current_thread 선택

spawn vs join!
  spawn — 새 작업 (다른 worker로 갈 수도), JoinHandle 반환
  join! — 같은 task 안에서 동시(concurrent)

거부당하는 패턴
  실행기 없이 async 호출 → 경고만, 아무 일 안 일어남
  async 안 std::thread::sleep → 컴파일 OK, 런타임 막힘
```

---

## 🤔 생각해볼 문제

**Q1.** Tokio multi-thread 런타임에서 `Rc<T>`를 await 너머로 들고 가면 컴파일 에러가 난다. 그러면 single-thread 런타임에서는 가능한가? `Rc<T>`를 꼭 써야 한다면 spawn은 어떻게 해야 하는가?

**Q2.** Tokio의 work-stealing은 작업을 *어느 시점에* 훔치는가? 매 poll? 큐가 빌 때마다? 빈도가 너무 잦으면 무슨 문제가 생기는가?

**Q3.** `tokio::spawn`된 작업의 결과를 받지 않고 `JoinHandle`을 *drop*하면 작업은 어떻게 되는가? `tokio::spawn` 대신 `tokio::task::spawn`(별칭)이나 `task::spawn_blocking`은 언제 쓰나?

> 💡 **해설**
>
> **Q1.** Tokio multi-thread는 `tokio::spawn`이 `Send + 'static` Future를 요구한다 — 작업이 다른 worker로 옮겨질 수 있어서. 그래서 `Rc`(non-Send)는 거부. single-thread 런타임이라도 *기본* `spawn`은 같은 시그니처라 거부한다 — *시그니처가 단일*이라 단순성을 위해. 해결책은 `tokio::task::LocalSet` + `LocalSet::spawn_local`. 이건 "이 작업은 현재 스레드를 떠나지 않음"을 타입으로 보장해서 `!Send` Future도 허용한다. async-std는 `task::spawn_local`이 같은 역할. 근본적으로 `Rc`를 쓸 거면 *그 task가 다른 스레드로 옮겨지지 않을 것*을 명시해야 하고, 그 명시가 `spawn_local`이다.
>
> **Q2.** Tokio worker는 *자기 로컬 큐를 우선* 소비한다. 로컬 큐가 비면 전역 큐 확인, 그것도 비면 다른 worker의 큐에서 *훔치기* 시도. 훔치는 단위는 보통 큐의 절반(amortized cost). 매 poll마다 훔치지 않는다 — 그러면 캐시 친화성 손상. 또 work-stealing 자체에 atomic CAS 비용이 있어서 너무 자주 하면 손해. Tokio는 또 "주기적으로 전역 큐 확인" 정책(기본 매 61 poll마다)을 둬서 어느 한 worker가 영원히 자기 큐만 먹지 않도록 한다. 즉 fairness + locality 사이의 균형.
>
> **Q3.** Tokio에서 `tokio::spawn`된 작업은 *detach* 가능. JoinHandle을 drop하면 결과만 버리고 작업은 *계속 실행됨* (async-std와 차이: async-std는 drop 시 작업 캔슬). 결과가 필요 없으면 그대로 drop해도 OK. `tokio::task::spawn`은 `tokio::spawn`의 단순 별칭. `task::spawn_blocking`은 다른 짐승 — *별도 스레드 풀(blocking pool)*에서 실행. 이건 `std::thread::sleep`, 무거운 CPU 작업, blocking IO 등 *async가 아닌* 코드를 격리해서 worker를 막지 않게 하는 용도. spawn_blocking은 JoinHandle이 Future라 결과는 async로 받는다. "blocking을 worker에 끼어들지 못하게 격리"가 목적.

---

<div align="center">

**[⬅️ 이전: async → 상태머신](./02-async-to-state-machine.md)** | **[다음: Pin과 자기참조 ➡️](./04-pin-and-self-reference.md)**

</div>

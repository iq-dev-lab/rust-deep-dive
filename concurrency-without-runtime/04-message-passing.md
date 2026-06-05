# 메시지 패싱 — 소유권 이동으로 만드는 공유 없는 동시성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "공유하지 말고 통신하라"라는 격언은 Rust에서 *타입 수준*에서 어떻게 강제되는가?
- `mpsc::Sender::send(t: T)`가 `T`를 *값으로 소비*하는 이유는?
- Go의 `chan T`와 Rust의 `mpsc::channel`은 시맨틱적으로 어떻게 다른가?
- `mpsc::sync_channel`(bounded)과 `mpsc::channel`(unbounded)의 트레이드오프는?
- 크로스빔의 `crossbeam::channel`이 표준 `mpsc`를 *대체*해야 하는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### Hoare의 CSP 원칙

```
"Do not communicate by sharing memory; share memory by communicating."
                                                          — Go proverb (Rob Pike)

CSP(Communicating Sequential Processes, Tony Hoare, 1978):
  프로세스들은 *채널*로만 통신
  공유 메모리 없음 → 데이터 레이스 없음
  동시성 모델이 *모델적으로* 안전
```

### Rust가 CSP를 그대로 들여오지 못한 이유

```
순수 CSP:
  값을 채널로 보낼 때 *복사*
  보낸 쪽은 더 못 씀
  → 메시지 = 독립된 사본

Rust의 해석:
  값을 채널로 보낼 때 *소유권 이동*
  보낸 쪽은 더 못 씀 (move 의미론)
  → 메시지 = 같은 메모리, 단 한 소유자만 접근

핵심: 복사하지 않고도 "공유 없음"을 달성
  → zero-copy CSP
  → C++ std::move + std::queue로는 컴파일러 강제 없음
  → Go도 강제 없음 (단순한 컨벤션)
```

### "공유 없는 동시성"의 정확한 의미

```
공유 가변 상태:
  T1 ────┐
         ├──> 같은 메모리 ←── 동시 접근 → race 위험
  T2 ────┘

메시지 패싱:
  T1 → Sender ─[T 이동]─> Receiver → T2
  T가 T1을 떠나는 순간 T1은 더 못 씀 (소유권 이동)
  → T2에 도착하면 T2가 새 소유자
  → 어느 시점에도 *두 스레드가 동시에 같은 T 접근* 불가능
  → race 자체가 표현 불가
```

---

## 😱 잘못된 이해

### Before: 채널은 Go에만 있다

```rust
// ❌ 잘못된 이해
// "Rust에는 채널이 없으니 Mutex로만 해야 한다"

// ✅ 실제: std::sync::mpsc가 표준에 있다
use std::sync::mpsc;
use std::thread;

fn ok() {
    let (tx, rx) = mpsc::channel::<i32>();
    thread::spawn(move || {
        tx.send(42).unwrap();
    });
    println!("{}", rx.recv().unwrap());  // 42
}
```

→ 더 빠른 채널은 `crossbeam-channel`, async용은 `tokio::sync::mpsc`.

### Before: 채널로 보내면 데이터가 복사된다

```rust
// ❌ 잘못된 이해
// "tx.send(big_vec)는 1MB 복사한다"

// ✅ 실제: 소유권만 이동, 데이터는 그대로
let big = vec![0u8; 1_000_000];  // 1MB 힙 할당
tx.send(big).unwrap();
// 복사된 것: Vec의 포인터+len+cap = 24 bytes
// 1MB 힙 데이터는 그대로, 단지 소유권만 Sender → Receiver
```

### Before: send는 반드시 블록한다

```rust
// ❌ 잘못된 이해
// "send를 호출하면 receiver가 받을 때까지 블록된다"

// ✅ 실제: 표준 mpsc::channel은 unbounded — send는 항상 즉시 반환
let (tx, rx) = mpsc::channel::<i32>();
tx.send(1).unwrap();  // 즉시 반환 (큐에 푸시만)
tx.send(2).unwrap();  // 마찬가지
// receiver가 천천히 받으면 큐가 계속 자란다 → 메모리 폭증 위험

// bounded가 필요하면 sync_channel
let (tx, rx) = mpsc::sync_channel::<i32>(10);  // 큐 크기 10
tx.send(1).unwrap();  // 11번째는 블록
```

---

## ✨ 올바른 이해와 패턴

### After: mpsc API의 정확한 시그니처

```rust
// 표준 라이브러리 (std::sync::mpsc)

pub fn channel<T>() -> (Sender<T>, Receiver<T>) { ... }
//   unbounded, 무제한 큐

pub fn sync_channel<T>(bound: usize) -> (SyncSender<T>, Receiver<T>) { ... }
//   bounded, 큐가 차면 send 블록

impl<T: Send> Sender<T> {
    pub fn send(&self, t: T) -> Result<(), SendError<T>>;
    //               ^^^  소유권 받기 — value semantics
    //   Err: receiver가 dropped인 경우, T를 돌려줌
}

impl<T: Send> Receiver<T> {
    pub fn recv(&self) -> Result<T, RecvError>;
    //                          ^  소유권 반환
    //   Err: 모든 sender가 dropped인 경우
    
    pub fn try_recv(&self) -> Result<T, TryRecvError>;  // non-blocking
}

// Sender: Clone 가능 — 여러 producer
// Receiver: Clone 불가능 — 단일 consumer (mpsc = multi-producer single-consumer)
```

### After: Send 바운드의 의미

```rust
impl<T: Send> Sender<T> {
    pub fn send(&self, t: T) -> Result<(), SendError<T>>;
}
```

```
T: Send 요구는 컴파일러에게:
  "이 채널로 보내는 모든 T는 스레드 경계를 넘어도 안전한 타입"
  → Rc<i32>는 보낼 수 없음 (E0277)
  → Arc<i32>는 OK
  → MutexGuard도 못 보냄 (!Send)

타입 시스템이 "메시지로 보낼 수 있는 것"을 *제한*함으로써
받는 쪽에서 받은 직후 race가 발생할 가능성을 사전 차단.
```

### After: 표준 패턴

```rust
use std::sync::mpsc;
use std::thread;

// 1. Producer-Consumer
fn pc() {
    let (tx, rx) = mpsc::channel();
    
    // 여러 producer
    for i in 0..4 {
        let tx = tx.clone();
        thread::spawn(move || {
            for j in 0..10 {
                tx.send((i, j)).unwrap();
            }
        });
    }
    drop(tx);  // ← 원본 sender drop → 모든 clone이 dropped 되면 recv가 종료
    
    // 단일 consumer
    while let Ok(msg) = rx.recv() {
        println!("{:?}", msg);
    }
}

// 2. 작업 분배 (work queue)
fn work_queue() {
    let (tx, rx) = mpsc::sync_channel::<Task>(100);  // 백프레셔
    let rx = std::sync::Arc::new(std::sync::Mutex::new(rx));
    
    // 워커들
    for _ in 0..4 {
        let rx = rx.clone();
        thread::spawn(move || {
            loop {
                let task = rx.lock().unwrap().recv();
                match task {
                    Ok(t) => process(t),
                    Err(_) => break,
                }
            }
        });
    }
    
    // 작업 푸시
    for t in tasks() {
        tx.send(t).unwrap();
    }
}
# fn process(_: Task) {}
# fn tasks() -> Vec<Task> { vec![] }
# struct Task;
```

---

## 🔬 내부 동작 원리 — mpsc 채널의 구조

### 표준 mpsc::channel의 내부 (개념도)

```
                ┌─────────────────────────────────────┐
                │ Channel<T>                          │
                │                                     │
   Sender(s) ───┼─── push ────► ┌─────────────────┐   │
                │                │  Queue<T>      │   │
   Sender(s) ───┼─── push ────► │  (linked list  │   │
                │                │   또는 array)  │   │
   Sender(s) ───┼─── push ────► └────────┬───────┘   │
                │                         │            │
                │                         ▼            │
                │                  ┌──────────┐        │
                │                  │ Receiver │        │
                │                  │   pop    │        │
                │                  └──────────┘        │
                │                                     │
                │ count: AtomicUsize  ← Sender 개수   │
                │ disconnected: AtomicBool            │
                └─────────────────────────────────────┘

T: Send 강제 → 큐에 들어가는 모든 값이 스레드 경계 안전
unbounded: 큐 무한 자람 (메모리 위험)
bounded: 큐 가득 차면 sender 블록
```

### bounded channel의 백프레셔 메커니즘

```
┌──────────────┐                           ┌──────────────┐
│ Sender       │                           │ Receiver     │
│              │     큐 [_, _, _, _]        │              │
│ send(t)      │     ↑               ↑     │ recv()       │
│              │     write          read   │              │
│  큐가 차면 ──┼─── condvar.wait() ──┼─────│  recv 시      │
│  ◯ 블록      │                           │  condvar      │
│              │ ◀── condvar.notify() ─────│  .notify()    │
│              │                           │               │
└──────────────┘                           └──────────────┘

producer가 consumer보다 빠르면:
  unbounded → 메모리 무제한 증가 → OOM
  bounded → producer가 자연스럽게 느려짐 → 시스템 안정
```

### Sender::send의 소유권 의미

```rust
pub fn send(&self, t: T) -> Result<(), SendError<T>>
//             ^^^^^^^^^^^^                ^^^^^^^^^^^^
//             T를 값으로 받음              에러 시 T를 돌려줌
```

```
시점 t0: tx.send(value) 호출
  value의 소유권 → send 함수로 이동
  
시점 t1: send 내부에서 큐에 push
  큐가 value의 새 소유자
  
시점 t2: 함수 반환
  - Ok(()) → 호출자는 더 이상 value 접근 불가
  - Err(SendError(value)) → receiver가 dropped되어 보낼 수 없음
                           → value를 돌려주어 호출자가 처리 가능

→ 이 흐름이 "공유 없음"을 만든다:
   value는 어느 시점에도 두 스레드에 동시 존재 불가능
```

### Go 채널과의 정확한 비교

```go
// Go
ch := make(chan int, 10)  // bounded
go func() {
    ch <- 42   // send
}()
v := <-ch     // receive
```

```rust
// Rust
let (tx, rx) = mpsc::sync_channel::<i32>(10);
thread::spawn(move || {
    tx.send(42).unwrap();
});
let v = rx.recv().unwrap();
```

```
                        Go chan                Rust mpsc
─────────────────────────────────────────────────────────────
요소 타입              모든 타입               T: Send만
보내고 더 쓸 수 있나?  쓸 수 있음 (race 위험)  못 씀 (move)
                       int 같은 값 타입은 복사  Vec같은 owning 타입도 이동
                       포인터 보내면 공유      → 공유 없음
                       → race 가능              → race 불가능
복수 receiver          기본 지원 (select)      불가능 (mpsc)
                                              → crossbeam의 mpmc 필요
direction              chan<- / <-chan         Sender / Receiver 분리 타입
                       (방향 타입)              자연스럽게 분리
nil 채널                영원히 블록             panic (Option/Result)
close                  명시적 close()          모든 sender drop으로 자동
select                 1급 시민                미지원
                                              → crossbeam::select! 매크로
async                  goroutine과 통합        std::mpsc는 sync only
                                              → tokio::sync::mpsc 별도
```

### 같은 패턴의 Java BlockingQueue

```java
// Java
BlockingQueue<Integer> q = new ArrayBlockingQueue<>(10);

new Thread(() -> {
    try { q.put(42); } catch (InterruptedException e) {}
}).start();

Integer v = q.take();
```

```
Java:
  객체를 큐에 넣어도 *putter도 여전히 참조 가능*
  → race 가능 (putter가 putter side에서 객체 변경 시)
  → 컨벤션으로 "넣은 후 만지지 마라" 강제 (컴파일 검증 없음)

Rust:
  send(t) 후 t는 컴파일러가 *접근 차단*
  → 컨벤션 위반 자체가 컴파일 실패
```

### crossbeam::channel — 표준의 한계와 대안

```rust
// crossbeam-channel = MPMC + 더 빠름
use crossbeam_channel as ch;

let (tx, rx) = ch::bounded::<i32>(10);
let tx2 = tx.clone();
let rx2 = rx.clone();  // ← std::mpsc는 불가능

thread::spawn(move || tx.send(1).unwrap());
thread::spawn(move || tx2.send(2).unwrap());

let v1 = rx.recv().unwrap();
let v2 = rx2.recv().unwrap();  // ← 다른 receiver

// select 매크로
ch::select! {
    recv(rx) -> msg => println!("{}", msg.unwrap()),
    default(std::time::Duration::from_millis(100)) => println!("timeout"),
}
```

```
crossbeam vs std::mpsc:
  MPMC (multi-producer multi-consumer) 지원
  zero-copy 빠름 (수 ns)
  select 매크로
  bounded/unbounded 모두 지원
  실무에서는 crossbeam이 사실상 표준
```

---

## 💻 실험으로 확인하기

### 실험 1: 소유권 이동을 직접 확인

```rust
use std::sync::mpsc;
use std::thread;

fn move_via_channel() {
    let (tx, rx) = mpsc::channel::<String>();
    
    let h = thread::spawn(move || {
        let s = String::from("hello from thread");
        tx.send(s).unwrap();
        // println!("{}", s);  // ← s가 이동됨, E0382
    });
    
    let received = rx.recv().unwrap();
    println!("{}", received);
    h.join().unwrap();
}
```

```rust
// 같은 코드 try with Rc
use std::rc::Rc;
fn rc_channel_fail() {
    let (tx, rx) = mpsc::channel::<Rc<i32>>();
    thread::spawn(move || {
        let r = Rc::new(0);
        tx.send(r).unwrap();
    });
}
```

```
error[E0277]: `Rc<i32>` cannot be sent between threads safely
```

→ Send 바운드가 채널 *생성* 시점이 아니라 *send 시점*에 확인.

### 실험 2: 백프레셔의 효과

```rust
use std::sync::mpsc;
use std::thread;
use std::time::{Duration, Instant};

fn unbounded_unsafe() {
    let (tx, rx) = mpsc::channel::<usize>();
    thread::spawn(move || {
        for i in 0..1_000_000 {
            tx.send(i).unwrap();
        }
    });
    
    // 천천히 받기
    thread::sleep(Duration::from_secs(1));
    // 이 시점에 큐에 ~1백만 개 푸시됨 → 메모리 폭증
    
    while let Ok(_) = rx.try_recv() {}
}

fn bounded_safe() {
    let (tx, rx) = mpsc::sync_channel::<usize>(100);  // 큐 크기 100
    let start = Instant::now();
    
    thread::spawn(move || {
        for i in 0..1_000_000 {
            tx.send(i).unwrap();  // 큐 차면 자동 블록
        }
    });
    
    thread::sleep(Duration::from_secs(1));
    // 이 시점에 큐는 항상 ≤ 100
    
    let mut count = 0;
    while let Ok(_) = rx.recv() {
        count += 1;
    }
    println!("{} messages in {:?}", count, start.elapsed());
}
```

### 실험 3: select와 timeout (crossbeam)

```rust
use crossbeam_channel as ch;
use std::thread;
use std::time::Duration;

fn select_timeout() {
    let (tx, rx) = ch::unbounded::<i32>();
    
    thread::spawn(move || {
        thread::sleep(Duration::from_secs(1));
        tx.send(42).unwrap();
    });
    
    ch::select! {
        recv(rx) -> msg => println!("got {}", msg.unwrap()),
        default(Duration::from_millis(100)) => println!("timeout"),
    }
    // 출력: "timeout"
}
```

### 실험 4: 비교 — Go 같은 패턴

```rust
// "워커 풀에 작업 분배 + 결과 수집"
use std::sync::mpsc;
use std::thread;

fn worker_pool() {
    let (job_tx, job_rx) = mpsc::channel::<i32>();
    let (res_tx, res_rx) = mpsc::channel::<i32>();
    let job_rx = std::sync::Arc::new(std::sync::Mutex::new(job_rx));
    
    // 워커 4개
    for _ in 0..4 {
        let job_rx = job_rx.clone();
        let res_tx = res_tx.clone();
        thread::spawn(move || {
            loop {
                let job = job_rx.lock().unwrap().recv();
                match job {
                    Ok(n) => res_tx.send(n * n).unwrap(),
                    Err(_) => break,
                }
            }
        });
    }
    drop(res_tx);
    
    // 작업 분배
    thread::spawn(move || {
        for i in 1..=100 {
            job_tx.send(i).unwrap();
        }
    });
    
    // 결과 수집
    let mut total = 0;
    while let Ok(r) = res_rx.recv() {
        total += r;
    }
    println!("sum of squares 1..=100 = {}", total);  // 338350
}
```

```go
// Go 동등 코드
func workerPool() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    for w := 1; w <= 4; w++ {
        go func() {
            for j := range jobs {
                results <- j * j
            }
        }()
    }
    
    for i := 1; i <= 100; i++ {
        jobs <- i
    }
    close(jobs)
    
    total := 0
    for a := 1; a <= 100; a++ {
        total += <-results
    }
    fmt.Println(total)
}
```

```
차이:
- Go는 close()가 명시적, Rust는 sender drop으로 자동
- Go는 자연스러운 MPMC, Rust mpsc는 Receiver를 Mutex로 감싸야 함
- crossbeam을 쓰면 Rust도 MPMC 자연스러움
- 컴파일러 보장: Rust는 보낸 후 race 불가능, Go는 *컨벤션*
```

---

## 📊 측정

### 채널 처리량 비교 (Apple M1, 4 thread)

```
Channel                      throughput      latency (median)
─────────────────────────────────────────────────────────────
std::mpsc unbounded          ~5 M msg/s     ~200 ns
std::mpsc sync (bounded)     ~3 M msg/s     ~300 ns
crossbeam unbounded          ~25 M msg/s    ~40 ns
crossbeam bounded            ~20 M msg/s    ~50 ns
tokio::sync::mpsc (async)    ~10 M msg/s    ~100 ns
Go chan (4 goroutines)       ~20 M msg/s    ~50 ns

→ std::mpsc는 *느림*. 실무에선 crossbeam.
→ Rust crossbeam과 Go chan은 비슷한 성능 영역.
```

### Mutex vs 채널의 사용 적합성

```
시나리오                          Mutex<T>          채널
─────────────────────────────────────────────────────────────
공유 상태 (caching)               ✅ 자연스러움      ❌ 어려움
요청-응답 (request-reply)         ❌ 어색            ✅ 자연스러움
파이프라인 (stage1 → stage2)      ❌ 어색            ✅ 자연스러움
작업 큐 (work distribution)       △ Mutex+Vec      ✅ 채널
결과 집계 (fan-in)                ✅ Mutex<Vec>     ✅ MPMC
이벤트 브로드캐스트                ❌                 ✅ broadcast 채널
                                                    (tokio::sync)

규칙: "데이터의 흐름이 명확한 방향성을 가지면 채널, 양방향 공유면 Mutex"
```

### 메모리 사용 — unbounded vs bounded

```
실험: producer 1, consumer 1, producer가 ~10× 빠름
30초 실행, queue 크기 추적

unbounded:
  10초 후 큐 길이: ~3억
  메모리 사용: 수 GB
  → OOM 또는 시스템 마비

bounded (capacity 1000):
  10초 후 큐 길이: 항상 1000
  메모리: ~수십 KB
  producer가 자연스럽게 throttled
  → 시스템 안정

→ "bounded가 사실상 디폴트가 되어야 한다"는 권고의 근거
```

---

## 🤔 트레이드오프

```
mpsc / 채널의 강점:
  ✅ "공유 없음"이 컴파일러 보장
  ✅ 소유권 이동만으로 zero-copy 메시지
  ✅ producer/consumer 패턴 자연스러움
  ✅ bounded로 자동 백프레셔
  ✅ Send 바운드로 메시지 타입의 안전성 검증

약점:
  ❌ 표준 mpsc는 single-consumer만 → MPMC는 crossbeam
  ❌ select 미지원 (std) → crossbeam의 select! 매크로
  ❌ 무한 큐는 메모리 위험 → bounded 사용 권장
  ❌ Sender clone overhead — 여러 producer면 Arc 내부 사용

vs Mutex<T>:
  채널: 단방향 흐름이 명확할 때
  Mutex: 양방향 공유, 캐시, 글로벌 카운터 등

vs Atomic:
  채널: 큰 데이터, 복잡한 메시지
  Atomic: 작은 카운터, 플래그

언어 비교:
  Go:
    ✓ select가 1급, async/sync 통합
    ✗ 컴파일러가 race 차단 안 함 (포인터 보낼 때)
    ✗ nil 채널 silent 영원 블록
    
  Erlang:
    ✓ actor 메시지가 언어 기본
    ✓ 모든 통신이 mailbox
    ✗ 복사가 기본 (큰 데이터 비효율)
    
  Java BlockingQueue:
    ✓ 표준 라이브러리 풍부
    ✗ 객체 race 컴파일 차단 없음 (put 후 modify 가능)
    
  Rust:
    ✓ 컴파일 차단 (Send 바운드, move)
    ✓ zero-copy
    ✗ async/sync 채널 분리 (tokio vs std)
    ✗ MPMC와 select는 별도 크레이트

진짜 결론:
  CSP 정신("공유 말고 통신")을 *타입 시스템*으로 강제한 첫 주류 언어.
  Go가 "관행", Rust가 "보장"인 셈.
```

---

## 📌 핵심 정리

```
mpsc::channel:
  T: Send 바운드 → 메시지가 스레드 경계 안전
  send(t: T) → 소유권 이동, 호출자는 이후 접근 불가
  recv() → 새 소유자가 됨
  → 어느 시점에도 동일 값이 두 스레드에 동시 존재 불가

unbounded vs bounded:
  channel()       — 무한 큐, send 즉시 반환, 메모리 위험
  sync_channel(N) — 큐 N, 차면 send 블록, 자연 백프레셔

내부 구조:
  Queue + AtomicUsize(sender 수) + condvar
  Sender Clone 가능, Receiver는 단일
  → 모든 Sender drop = receiver 종료

Go chan과 비교:
  같음: send/recv 인터페이스, bounded/unbounded
  다름: Rust는 소유권 이동 강제 (race 불가능)
        Go는 *컨벤션* (race 가능)
        Rust mpsc는 single-consumer, MPMC는 crossbeam

Java BlockingQueue와 비교:
  Java: put 후 객체 만지면 race (검출 없음)
  Rust: send 후 컴파일 차단

실무 권고:
  → 표준 mpsc보다 crossbeam-channel
  → unbounded보다 bounded (메모리 안전)
  → async라면 tokio::sync::mpsc

다음 문서 예고:
  Ch5-05 — Atomic 타입과 메모리 ordering (작은 공유 상태)
```

---

## 🤔 생각해볼 문제

**Q1.** `mpsc::Sender<T>`는 `Clone`이지만 `mpsc::Receiver<T>`는 `Clone`이 아니다. 왜 이 비대칭이 있는가? MPMC가 필요하면 어떤 우회법이 있는가?

**Q2.** "공유하지 말고 통신하라"라는 격언이 Rust에서 *타입으로 강제*되는 이유를 `Sender::send(t: T)`의 시그니처로 설명하라. Go의 `ch <- v`와 어떻게 다른가?

**Q3.** Erlang은 메시지 패싱 시 데이터를 *복사*한다. Rust는 *소유권 이동*만 한다. 안전성과 성능 각각의 관점에서 무엇이 다른가?

> 💡 **해설**
>
> **Q1.** mpsc = multi-producer single-consumer. 단일 consumer만 두는 이유는 (1) 구현 단순화 — 큐의 head 위치를 *하나의 receiver*만 갱신해 lock-free 알고리즘이 가능. multi-consumer면 head를 두고 race가 일어나 추가 동기화가 필요. (2) 시맨틱 — "각 메시지는 정확히 한 곳에서 처리"가 명확. multi-consumer면 어떤 메시지가 어디로 갈지 모호. Sender는 push 위치(tail)에 atomic 연산만 하면 되니 여럿이 안전. 우회: (a) `Arc<Mutex<Receiver<T>>>`로 receiver 공유 — 워커 풀 패턴에서 자주 씀. lock overhead 있음. (b) `crossbeam::channel::unbounded()` — 처음부터 MPMC 지원, lock-free, std::mpsc보다 빠름. 실무에선 crossbeam이 사실상 표준.
>
> **Q2.** `pub fn send(&self, t: T) -> Result<(), SendError<T>>` 시그니처가 핵심: `t: T`는 *값으로 받음* = 호출자에서 소유권을 빼앗는다. Rust의 move 의미론으로 `tx.send(my_vec)` 호출 후 `my_vec`는 더 이상 사용 불가 — 컴파일러가 거부 (E0382). 그래서 sender 쪽에서 t를 더 만질 가능성이 *코드 수준에서* 차단된다. 추가로 `T: Send` 바운드는 *받는 쪽 스레드*에서 안전하게 다룰 수 있는 타입만 받음을 보장. Go의 `ch <- v`: v가 int처럼 값 타입이면 *복사*되어 sender는 원본을 유지. v가 *포인터*면 같은 메모리를 sender와 receiver가 가리킴 → race 가능. Go 컴파일러는 이 race를 차단하지 않는다 (`-race`로 사후 검출만). → Rust는 채널 시맨틱을 *타입 시스템*에 인코딩, Go는 *컨벤션*으로 권고. "shared by communicating"이 Go에서는 격언이지만 Rust에서는 *증명*이다.
>
> **Q3.** Erlang 메시지 패싱 (BEAM VM): 메시지를 송신 시 *모든 데이터를 receiver의 힙으로 복사*. (특수한 큰 binary는 reference-counted shared.) 안전성: 두 프로세스가 *같은 메모리를 절대* 공유 못 함 → race 발생 자체가 모델적으로 불가능 → 가장 강한 격리. 성능: 작은 메시지(정수, 작은 튜플)는 빠르지만 *큰 데이터*(맵, 리스트)는 복사 비용. WhatsApp이 대용량 메시지를 처리할 때 latency 영향 있음. Rust mpsc (또는 crossbeam): 메시지는 *소유권 이동*만 — 힙 데이터는 그대로 두고 포인터만 옮김. `Vec<u8>` 1MB를 보내면 24바이트(ptr+len+cap)만 channel 큐에 들어가고 1MB는 *이동 후에도 같은 위치*. 안전성: 컴파일러가 sender 쪽 access를 차단해 race 없음, *동일한 모델적 보장*. 성능: 1MB 데이터를 0 copy로 옮김 — Erlang의 *수천 배* 빠를 수 있음. 트레이드오프: Erlang은 BEAM의 *분산 모델*과 결합 — 다른 노드로 메시지 보낼 때도 같은 인터페이스(통신이 복사면 분산이 자연스러움). Rust는 단일 노드 내 zero-copy로 최적화. 분산 시스템에서는 Rust도 직렬화 필요. 요약: 안전성은 동일, Rust는 *단일 노드 성능*에서 우월, Erlang은 *분산 일관성*에서 우월.

---

<div align="center">

**[⬅️ 이전: 두려움 없는 동시성의 실체](./03-fearless-concurrency.md)** | **[다음: 공유 상태 (Atomic) ➡️](./05-shared-state-atomic.md)**

</div>

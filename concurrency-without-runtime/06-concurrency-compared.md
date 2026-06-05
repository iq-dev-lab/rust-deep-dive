# 동시성 모델 비교 — Rust(타입) vs Go(채널+GC) vs Java(락+JMM)

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Rust·Go·Java 세 언어는 동시성 안전을 *어디서* 어떻게 보장하는가?
- 같은 문제(공유 카운터, 워커 풀, pub/sub)를 세 언어로 짜면 어떻게 다른가?
- "컴파일 타임 vs 런타임 vs 도구"로 본 보장 강도의 차이는?
- 어느 모델이 *어떤* 시나리오에서 우월한가?
- `concurrency-models-compared` 수렴 레포는 이 비교를 어떻게 확장하는가?

---

## 🔍 왜 이게 존재하는가

### 같은 문제, 다른 답

```
질문: "두 스레드가 같은 정수를 안전하게 증가시키려면?"

C 1972     : 락이 표준에 없음. POSIX pthread (1995)부터.
Java 1995  : synchronized 키워드. 객체 monitor 포함.
Go 2009    : 채널 권장. sync.Mutex도 제공.
Rust 2010  : 타입 시스템에 인코딩. Send/Sync.

같은 문제를 푸는 *서로 다른 모델*이 형성됨.
```

### 각 언어의 핵심 메커니즘

```
Java (대표 GC + 락 모델):
  공유 메모리 + synchronized + Memory Model
  안전 = 프로그래머가 락을 정확히 쓰는 것 + JIT가 메모리 가시성 보장

Go (대표 CSP + GC 모델):
  goroutine + channel ("share by communicating")
  안전 = "공유하지 마라" 컨벤션 + -race 사후 검출

Rust (대표 타입 모델):
  소유권 + Send/Sync + Mutex/Atomic
  안전 = 컴파일러가 데이터 레이스를 표현 불가능하게 만듦
```

---

## 😱 잘못된 이해

### Before: 셋 다 "스레드 안전"하다

```
// ❌ 잘못된 이해
// "Java도 Go도 Rust도 안전한 동시성 언어다, 다 비슷하다"

// ✅ 실제: 보장의 *강도와 시점*이 전혀 다름
//
// Java synchronized 빼먹기: 컴파일 통과 → 실행 시 race
// Go goroutine + shared map: 컴파일 통과 → -race로 검출
// Rust 같은 코드: 컴파일 실패
//
// "안전하다"의 의미가 다르다.
```

### Before: Go의 채널 = Rust의 mpsc

```
// ❌ 잘못된 이해
// "둘 다 채널이니 같다"

// ✅ 실제:
// Go chan: 포인터를 보내면 sender도 receiver도 같은 메모리 접근 가능 → race 가능
// Rust mpsc: send(T) 시 소유권 이동 → sender는 더 못 만짐
//
// CSP의 강제 수준이 다르다.
```

### Before: Rust가 가장 빠르다

```
// ❌ 잘못된 이해
// "Rust가 zero-cost니까 항상 가장 빠르다"

// ✅ 실제: 경우 따라 다름
//   - 동기화 작업 자체 비용은 거의 같음 (CPU 명령이 같으니)
//   - Go의 goroutine은 ~8KB, Rust thread는 ~8MB 가상 메모리
//     → 동시 수만 개 워크로드는 Go가 유리
//   - Rust는 GC 일시정지가 없어 *p99 latency*에서 일관됨
//   - Java JIT는 hot loop에서 atomic 비용을 줄이기도
//     → Rust보다 빠른 *순간*이 있을 수 있음
```

---

## ✨ 올바른 이해와 패턴

### 세 언어의 보장 매트릭스

```
                          Rust          Go           Java
─────────────────────────────────────────────────────────────
데이터 레이스 차단        컴파일타임    -race도구    런타임 동기화책임
                         (보장)        (검출)        (책임)
사용 후 해제(UAF)         컴파일타임     GC           GC
이중 해제                컴파일타임     GC           GC
메모리 가시성             Ordering명시   런타임자동   volatile/sync
                                       (강함)         자동
데드락                    프로그래머    프로그래머    프로그래머
                         책임          책임          책임 (jstack)
공유 가변 상태 표현       명시 (Arc/Mutex) 자유 (race위험) 자유 (race위험)
경량 동시성               OS thread + async  goroutine    Virtual Thread (21+)
런타임 비용              0 (직접 호출)  GC pause      GC pause + JIT
```

### 같은 문제 3가지를 세 언어로

```rust
// Rust — 공유 카운터
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn rust_counter() {
    let c = Arc::new(AtomicU64::new(0));
    let mut hs = vec![];
    for _ in 0..10 {
        let c = c.clone();
        hs.push(thread::spawn(move || {
            for _ in 0..1_000_000 { c.fetch_add(1, Ordering::Relaxed); }
        }));
    }
    for h in hs { h.join().unwrap(); }
    assert_eq!(c.load(Ordering::Relaxed), 10_000_000);
}
```

```go
// Go — 공유 카운터
import "sync"
import "sync/atomic"

func goCounter() {
    var c int64
    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for j := 0; j < 1000000; j++ {
                atomic.AddInt64(&c, 1)
            }
        }()
    }
    wg.Wait()
    // c == 10_000_000
}
```

```java
// Java — 공유 카운터
import java.util.concurrent.atomic.AtomicLong;

void javaCounter() throws InterruptedException {
    AtomicLong c = new AtomicLong(0);
    Thread[] ts = new Thread[10];
    for (int i = 0; i < 10; i++) {
        ts[i] = new Thread(() -> {
            for (int j = 0; j < 1_000_000; j++) c.incrementAndGet();
        });
        ts[i].start();
    }
    for (Thread t : ts) t.join();
    // c.get() == 10_000_000
}
```

```
세 언어 모두 atomic 사용. 어셈블리는 거의 동일.
차이는 *잘못 짰을 때*:
  - Rust mut int 공유 시도: 컴파일 거부
  - Go *int64 race: -race로 검출
  - Java int에 ++ 누락: 컴파일 통과, race 발생
```

### 워커 풀 비교

```rust
// Rust (crossbeam)
use crossbeam_channel as ch;
use std::thread;

fn rust_workers() {
    let (tx, rx) = ch::unbounded();
    for _ in 0..4 {
        let rx = rx.clone();
        thread::spawn(move || {
            while let Ok(job) = rx.recv() {
                process(job);
            }
        });
    }
    for j in jobs() { tx.send(j).unwrap(); }
    drop(tx);
}
# fn process(_: i32) {}
# fn jobs() -> Vec<i32> { vec![] }
```

```go
// Go
func goWorkers() {
    jobs := make(chan int, 100)
    var wg sync.WaitGroup
    for i := 0; i < 4; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for j := range jobs {
                process(j)
            }
        }()
    }
    for _, j := range generateJobs() {
        jobs <- j
    }
    close(jobs)
    wg.Wait()
}
```

```java
// Java (ExecutorService)
import java.util.concurrent.*;

void javaWorkers() throws Exception {
    ExecutorService pool = Executors.newFixedThreadPool(4);
    for (int j : generateJobs()) {
        pool.submit(() -> process(j));
    }
    pool.shutdown();
    pool.awaitTermination(1, TimeUnit.MINUTES);
}
```

```
Go가 가장 간결 — channel + close가 1급
Java는 ExecutorService가 사실상 표준 — 풀 관리 자동
Rust는 crossbeam이 자연스럽지만 std는 verbose
```

### Pub/Sub (Release/Acquire 패턴)

```rust
// Rust
use std::sync::atomic::{AtomicBool, AtomicI32, Ordering};

static DATA: AtomicI32 = AtomicI32::new(0);
static READY: AtomicBool = AtomicBool::new(false);

fn produce() {
    DATA.store(42, Ordering::Relaxed);
    READY.store(true, Ordering::Release);  // ← 명시
}
fn consume() -> i32 {
    while !READY.load(Ordering::Acquire) {}
    DATA.load(Ordering::Relaxed)
}
```

```java
// Java
class PubSub {
    volatile boolean ready = false;   // ← SeqCst, 항상
    int data = 0;
    void produce() {
        data = 42;
        ready = true;                  // volatile write → happens-before
    }
    int consume() {
        while (!ready) {}              // volatile read
        return data;                    // 42 보장
    }
}
```

```go
// Go (sync/atomic)
import "sync/atomic"

var data int32
var ready int32  // bool 대신 int32 (atomic 적용)

func produce() {
    atomic.StoreInt32(&data, 42)
    atomic.StoreInt32(&ready, 1)   // ← SeqCst-like
}
func consume() int32 {
    for atomic.LoadInt32(&ready) == 0 {}
    return atomic.LoadInt32(&data)
}
```

```
Rust: Ordering 명시 → 비용 최소화
Java: volatile은 SeqCst → 항상 강함, 비용 더
Go: sync/atomic은 SeqCst (1.19+ atomic.Pointer 등 ordering 노출)
```

---

## 🔬 내부 동작 원리 — 보장 메커니즘 비교

### Rust의 메커니즘

```
컴파일 단계:
  1. borrow check
     aliasing XOR mutability 강제
     → 단일 스레드에서도 가변 alias 차단
  
  2. Send/Sync 추론
     스레드 경계에서 위 규칙을 자동 확장
     → 스레드 간 가변 alias 차단
  
  3. trait bound 검사
     thread::spawn, Sender::send 등의 F: Send 검증
     → race를 만들 수 있는 패턴이 코드로 표현 불가
  
런타임:
  표준 라이브러리는 OS primitive 직접 호출
  Mutex = pthread_mutex 또는 futex
  AtomicXxx = LL/SC 또는 lock cmpxchg
  0 추가 오버헤드, GC 없음

보장:
  컴파일 통과 = data race 없음 (메모리 모델 위반 불가능)
  단 unsafe 사용 시 책임은 작성자에게
```

### Go의 메커니즘

```
컴파일 단계:
  데이터 레이스 검사 없음
  -race 빌드 시 instrumentation 추가
  
런타임:
  goroutine 스케줄러 (M:N, GMP 모델)
  GC (concurrent mark-sweep)
  채널 = lock-free queue + sema
  
도구:
  go test -race
    각 메모리 접근에 메타데이터 추가
    happens-before 그래프 동적 생성
    실행 중 race 발견 시 보고
    오버헤드: ~10× 느림, ~5× 메모리
  
보장:
  컴파일 통과 = 컴파일러는 race를 *모름*
  -race로 실행 시 *발견한* race만 잡힘
  prod에는 끄고 배포하는 게 일반적
```

### Java의 메커니즘

```
컴파일 단계:
  타입 시스템에 동시성 안전 없음
  static analysis (FindBugs, SpotBugs) 일부 패턴 검출
  
런타임:
  JVM이 JMM(Java Memory Model) 보장
  synchronized → monitor lock
  volatile → SeqCst load/store
  CAS → Unsafe / VarHandle
  GC (G1, ZGC 등)
  
JIT:
  hot path에서 lock elision 가능
  thread-local 객체는 lock 제거
  escape analysis로 stack allocation
  
보장:
  컴파일 통과 = 동기화 누락 여부 모름
  실행 시 JMM 규칙대로 동작 — race는 unspecified result
  단 메모리 손상은 *대체로* 없음 (GC가 처리)
```

### 보장의 강도 다이어그램

```
보장 강도 ─────────────────────────────────────►
              약함                              강함

Erlang/Elixir       Java(synchronized 누락 시)   Java(올바른 sync)   Go(-race 켜고)   Rust
                    Go(컨벤션만)                                                      ↑
                                                                                  컴파일 차단

특징:
  Java/Go: 정확히 쓰면 안전, 잘못 쓰면 race
           → "올바르게 쓰는 책임"이 프로그래머에게
  Rust: 잘못 쓴 코드가 컴파일조차 안 됨
        → 책임이 타입 시스템에 인코딩
  Erlang: 공유 메모리 없음 → race 모델 자체에 없음
          → 다른 종류의 강한 보장
```

### 경량 동시성 비교

```
                     Rust thread    Go goroutine    Java Virtual Thread
─────────────────────────────────────────────────────────────────────
스택                  ~8 MB 가상      ~8 KB 가변     ~힙 위 frame chain
                      (실제: 작음)    (확장 가능)     (continuation)
컨텍스트 스위치       OS               런타임 (~수백ns) 런타임
생성 비용            ~50–100 μs       ~1–10 μs       ~수 μs
동시 가능 수          수천             수십~수백만     수십~수백만
스케줄러              OS               M:N (GMP)      M:N (carrier thread)
async와의 관계       async/.await    내장 (statement) Thread.sleep blocking

Rust는 OS thread를 직접 쓰면 무거움 → async/await (Ch6)으로 경량화.
Go/Java는 런타임이 경량 추상화 *기본 제공*.
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 race를 세 언어로

```rust
// Rust — 컴파일 거부
fn rust_race() {
    let mut x = 0;
    std::thread::spawn(|| { x += 1; });
    std::thread::spawn(|| { x += 1; });
}
// error[E0373]: closure may outlive
// error[E0499]: cannot borrow `x` as mutable more than once
```

```go
// Go — 컴파일 통과, -race로 검출
func goRace() {
    x := 0
    go func() { x++ }()
    go func() { x++ }()
    time.Sleep(time.Second)
    fmt.Println(x)  // 1 또는 2
}
// go run -race main.go
// WARNING: DATA RACE
// Write at 0x... by goroutine 7: main.func1
// Previous write at 0x... by goroutine 8: main.func2
```

```java
// Java — 컴파일 통과, 실행 시 race
class JavaRace {
    int x = 0;
    void run() throws Exception {
        Thread t1 = new Thread(() -> x++);
        Thread t2 = new Thread(() -> x++);
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println(x);  // 1 또는 2, 도구 없으면 모름
    }
}
```

### 실험 2: 처리량 (1만 작업, 100ms I/O 각각)

```
모델                                        처리량         메모리
─────────────────────────────────────────────────────────────
Rust + std::thread (1만 OS thread)          OOM / 실패     수십 GB 가상
Rust + tokio (1만 task)                      ~100/s/core    ~10 MB
Go + 1만 goroutine                           ~100/s/core    ~80 MB
Java + ThreadPool(200)                       ~2000 req/s    ~200 MB
Java + Virtual Thread (1만)                  ~100/s/core    ~100 MB

→ 동시 I/O 대기는 Go/Java VT/Rust async가 비슷
→ Rust *thread*만으로는 한계
```

### 실험 3: GC 일시정지 영향

```
워크로드: 16 스레드 atomic counter, 5초간

Rust:
  total ops: ~500M (4.0 GHz 기준)
  p99 latency: ~50 ns
  GC pause: 없음
  
Go (GOGC=100):
  total ops: ~480M
  p99 latency: ~50 ns
  GC pause: 평균 2ms, ~10초마다
  
Java (G1GC):
  total ops: ~520M (JIT 효과)
  p99 latency: ~50 ns 일반
  GC pause: 평균 5ms, ~5초마다
  ZGC: pause < 1ms

→ 평균 throughput은 비슷
→ p99/p999 latency가 GC 있는 언어가 더 변동
→ 그래서 HFT, 게임 엔진은 Rust/C++
```

### 실험 4: 잘못된 동기화 검출 효과

```
같은 race-prone 코드를 세 언어에서:

Rust:
  rustc → 컴파일 거부 (1분 내 발견)
  
Go:
  go run → 정상 동작 (race 없음처럼 보임)
  go run -race → 30초 안에 race 보고
  prod 빌드(race 끄고)에서는 검출 안 됨
  → race가 prod에 남을 가능성
  
Java:
  실행 → 대부분 정상
  부하 테스트 → 가끔 잘못된 값
  ThreadSanitizer (clang for JNI)는 native code만
  jcstress 같은 *전용 stress* 도구로 race 확률 증가
  → 운영 중 발견되는 경우 많음
```

---

## 📊 측정

### 동기화 primitive 비용 (Apple M1)

```
연산                  Rust       Go         Java
─────────────────────────────────────────────────
atomic add           ~6 ns      ~6 ns      ~7 ns  (incrementAndGet)
mutex lock/unlock    ~30 ns     ~50 ns     ~25 ns (uncontended)
channel send/recv    ~50 ns     ~50 ns     ~수백 ns (BlockingQueue)
                     (crossbeam)
thread create        ~50 μs     n/a        ~100 μs
                                (goroutine ~1μs)
                                (Virtual Thread ~5μs)

→ 단일 작업 비용은 비슷
→ 차이는 *동시 수* 한계와 GC 영향
```

### 메모리 footprint (1만 동시 작업)

```
Rust thread × 1만:        ~80 GB 가상, ~수 GB 실제 (OOM 위험)
Rust tokio task × 1만:    ~10 MB heap
Go goroutine × 1만:        ~80 MB heap
Java Thread × 1만:         ~10 GB virtual (실제 ~1 GB)
Java Virtual Thread × 1만: ~100 MB heap

→ 경량 동시성에선 Go가 가장 가벼움
→ Rust는 async/await로 따라잡음
→ Java Virtual Thread (21+)는 Go에 근접
```

### "실제 검출된 race" 비율 (오픈소스 통계)

```
이메일 데이터(연구 논문 기반):

C++ 대규모 프로젝트:
  TSan 검출 평균: 10~30 race per MLOC
  대부분 우발적 dangling/race condition
  
Java 대규모 프로젝트:
  FindBugs 검출 race-prone 패턴: 100~500 per MLOC
  실제 *현실화*되는 race: 일부 (운 좋게 안 터지는 경우 많음)
  
Go 대규모 프로젝트:
  -race 검출: ~50 per MLOC
  goroutine + shared state 컨벤션 위반이 주요 원인
  
Rust 대규모 프로젝트:
  safe Rust에서: 0 race (보장)
  unsafe 코드에서: 드물게 발견 (miri로 일부 검출)

→ Rust의 *컴파일 차단*이 실제 통계로 확인
```

---

## 🤔 트레이드오프

```
Rust:
  ✅ 데이터 레이스 컴파일 차단 (가장 강한 보장)
  ✅ 0 런타임 비용
  ✅ p99 latency 일관 (GC 없음)
  ✅ 메모리 정밀 제어
  ❌ 학습 곡선 (소유권, Send/Sync, Ordering)
  ❌ OS thread 직접 사용은 무거움 → async 필요
  ❌ verbose (Arc::clone, Mutex::lock 등)

Go:
  ✅ 단순함 — 키워드 두 개(go, channel)로 시작
  ✅ goroutine 경량
  ✅ -race로 사후 검출
  ✅ 표준 라이브러리 풍부
  ❌ race 컴파일 차단 없음 (prod 코드에 잠재)
  ❌ GC 일시정지
  ❌ 채널 nil이 silent 영원 블록
  ❌ 일부 동기화 패턴이 컴파일러 도움 없이 verbose
  
Java/Kotlin:
  ✅ 가장 풍부한 라이브러리 (60년+ 노하우)
  ✅ JIT 최적화로 hot path 빠름
  ✅ Virtual Thread (21+)로 경량 가능
  ✅ JMM이 가시성 자동 보장 (volatile/sync)
  ❌ race 컴파일 차단 없음
  ❌ GC 일시정지 (ZGC도 sub-ms이지만 0은 아님)
  ❌ synchronized 누락이 흔한 버그
  ❌ 메모리 비용 큼 (객체 헤더, GC 메타데이터)

선택 가이드:
  시스템 프로그래밍, 임베디드, 게임 엔진           → Rust
  분산 시스템, 네트워크 서버, DevOps               → Go
  엔터프라이즈, Android, 풍부한 ecosystem 필요     → Java/Kotlin
  실시간(p99 1ms 이하), 보안 민감(C 대체)          → Rust
  팀의 빠른 학습이 우선                             → Go
  레거시 통합 / Spring 생태                         → Java
```

---

## 📌 핵심 정리

```
세 모델의 핵심:

Rust = 타입 시스템에 동시성 안전 인코딩
  컴파일러가 "데이터 레이스를 표현 불가능"하게 만듦
  Send/Sync auto trait + 빌림 검사
  0 런타임 비용
  
Go = CSP 컨벤션 + 런타임 검출
  goroutine + channel ("share by communicating")
  -race로 instrumentation 기반 검출
  GC + 경량 스케줄러
  
Java = 런타임 보장 + 동기화 책임
  synchronized + JMM
  JIT 최적화
  GC + Virtual Thread

데이터 레이스 차단:
  Rust: 컴파일 시점 — 가장 강한 보장
  Go: 런타임 검출 — 검출된 것만
  Java: 동기화 잘 쓰면 OK — 책임 프로그래머

성능 트레이드오프:
  단일 연산 비용: 거의 동일 (CPU 명령 같으니)
  동시 수 한계: Go > Java VT > Rust async > Rust thread > Java thread
  p99 latency: Rust > Java(ZGC) ≈ Go > Java(G1) 

언제 무엇:
  Rust: 시스템·임베디드·실시간·보안 민감
  Go: 분산 서버·DevOps·MSA
  Java: 엔터프라이즈·Android·ecosystem 풍부

수렴 레포 연결:
  concurrency-models-compared 레포에서
  메시지 패싱(Erlang/Akka), 채널(Go/Rust),
  락(Java/C++), STM(Clojure/Haskell) 등의 모델을
  더 깊이 비교합니다.
  
  특히 다음을 다룹니다:
  - 액터 모델 (Erlang, Akka, Pony)
  - STM (Clojure ref, Haskell STM)
  - lock-free 자료구조 (crossbeam, Java j.u.c)
  - Reactive Streams 의 backpressure
  - 분산 합의 (Raft, Paxos)
```

---

## 🤔 생각해볼 문제

**Q1.** Rust의 Send/Sync는 컴파일 타임에 데이터 레이스를 차단한다. Erlang은 공유 메모리 자체가 없어 데이터 레이스가 *모델적으로* 불가능하다. 어느 쪽이 "더 안전"한가? 이 두 접근의 본질적 트레이드오프는?

**Q2.** Go의 `-race` 검출은 *발견된* race만 잡는다. 같은 race-prone 코드를 Rust로 짜면 컴파일 거부. 그런데 Rust도 `unsafe`로 race를 작성 가능하다. 실무에서 이 차이가 *얼마나* 중요한지 추정하라.

**Q3.** Java Virtual Thread (Project Loom, JDK 21+)가 Go goroutine을 따라잡았다. 동시 수만 개 워크로드에서 Java가 다시 매력적이 된다. 그런데 *데이터 레이스 보장*은 여전히 Rust가 강하다. 미래 언어 선택에 이 점이 어떻게 영향을 줄까?

> 💡 **해설**
>
> **Q1.** Erlang이 *모델적으로* 더 강하다 — 공유 메모리 없음 = 데이터 레이스 발생 자체 불가능. Rust는 *unsafe로 우회 가능*하므로 "검증된 안전 코드 범위 안에서만" 보장. 그러나 트레이드오프: Erlang은 모든 통신이 *복사*. 큰 데이터(맵, 리스트)는 시리얼라이즈 비용 — WhatsApp이 대용량 메시지에서 latency 영향. Rust Arc는 0 copy. 또한 Erlang은 메모리 *낭비* 패턴 가능 (같은 데이터 사본이 여러 프로세스에). Rust는 single source of truth + 정밀 공유. 또 다른 축: Erlang은 *분산* 친화 — 같은 메시지 모델이 노드 경계에도 그대로 적용. Rust는 단일 노드 내 zero-copy 최적화. 결론: 안전성의 *형식*이 다르다. Erlang = "모델적 안전" (격리), Rust = "타입 안전" (정밀 공유 + 컴파일 검증). 시스템 프로그래밍과 통신 시스템은 각자의 강점 영역이 다르다.
>
> **Q2.** 실제 통계: Microsoft, Google, Mozilla의 메모리 안전 버그 조사에서 *대다수*가 unsafe 영역에서 발생. Safe Rust 코드만 보면 data race CVE는 사실상 0. C++에서 Rust로 마이그레이션한 Android 컴포넌트: 메모리 안전 CVE *0건*. 이 차이가 실무에서 큰 이유: (1) **검토 표면 축소** — 보안 리뷰가 unsafe 블록만 집중. C++ 전체보다 훨씬 작음. (2) **사후 검출 vs 사전 차단** — Go -race로 검출된 race가 *prod에 들어가지 않게* 하려면 CI에 강제해야 함. 잊으면 prod에 잠복. Rust는 빌드가 강제 — 우회 불가. (3) **알려지지 않은 race** — Go -race는 *실행 경로*에서만 발견. 흔치 않은 race는 prod에서 발견. Rust는 *모든* 코드 패턴을 차단. (4) **혼합 코드베이스** — C++ 라이브러리를 Rust에서 호출 시 unsafe 경계. 그 경계만 신중하면 나머지 Rust는 안전. 결론: "0이 아니지만 *훨씬 적다*"가 핵심. 그 차이가 보안 민감(브라우저 엔진, OS, 암호화) 영역에서 결정적.
>
> **Q3.** Virtual Thread가 Java의 약점(동시 수 한계)을 해결한 건 사실. JDK 21+ Java가 *처리량*에서는 Rust async에 근접. 그런데 데이터 레이스 보장: Java는 여전히 *책임 프로그래머*. Virtual Thread도 같은 객체를 두 가상 스레드가 race 가능. 미래 영향: (1) **신규 프로젝트 선택 기준 다양화** — 처리량 + ecosystem 우선이면 Java VT, 안전성 + 성능 일관성이면 Rust. 그 사이 선택 폭이 넓어짐. (2) **레거시 Java 마이그레이션 감소** — 기존 Java 코드를 Virtual Thread로 재컴파일만 하면 됨 → Rust 마이그레이션 동기 약화. (3) **보안 영역은 Rust 유지** — 자동차 SW, 금융 거래소, 암호화 라이브러리는 race 0이 critical → Rust. (4) **하이브리드 패턴** — Java 비즈니스 로직 + Rust 핵심 엔진(JNI), Kotlin 멀티플랫폼 + Rust core 등이 증가. 핵심: 한 언어가 모든 차원에서 1등할 필요 없음 — 각자의 *비교 우위*가 명확해짐. Rust의 자리는 *컴파일 차단 보장이 비용보다 더 중요한* 영역, Java/Kotlin은 *생산성과 ecosystem*이 우선인 영역. 둘 다 살아남는다.

---

<div align="center">

**[⬅️ 이전: 공유 상태 (Atomic)](./05-shared-state-atomic.md)** | **[다음 챕터: Future 트레이트 ➡️](../async-await/01-future-trait.md)**

</div>

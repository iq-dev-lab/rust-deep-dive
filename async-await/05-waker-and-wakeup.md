# Waker와 깨우기 — Pending 이후 어떻게 다시 깨어나는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Pending`을 반환한 Future는 정확히 *누가, 어떻게* 다시 poll하는가?
- `Waker`의 내부 구조 — `RawWaker`와 `RawWakerVTable`은 무엇인가?
- 왜 Waker는 `Box<dyn Fn()>`이 아니라 *수동 vtable*로 설계됐는가?
- "깨우기 누락(missed wakeup)" 데드락은 어떻게 발생하며, 어떻게 디버깅하나?
- `cx.waker().clone()` 비용은 얼마나 되는가? 자주 해도 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: poll이 Pending을 반환했다. 누가 다시 부르는가?

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
    if data_ready() {
        Poll::Ready(read_data())
    } else {
        // 데이터가 아직 없음. Pending 반환. 그런데:
        // [1] 누가 나를 다시 poll할 것인가?
        // [2] *언제* 다시 poll할 것인가?
        Poll::Pending
    }
}
```

이 질문에 대한 답이 *Waker*입니다.

### 두 가지 잘못된 답

```
잘못된 답 1 — "실행기가 알아서 주기적으로 다시 poll한다"
  ❌ busy-loop이 됨 — CPU 100% 사용
  ❌ 1ms마다 poll하면 응답성 1ms 지연
  ❌ 작업이 백만 개면 폴링 비용 폭발

잘못된 답 2 — "OS가 알아서 깨워준다"
  ❌ OS는 epoll 등으로 FD 이벤트만 알지, "이 Future가 깨어나야 한다"는 모름
  ❌ Future-level 깨우기와 OS-level 이벤트를 *연결할 무엇*이 필요

올바른 답 — Waker:
  Future가 Pending을 반환할 때 받은 cx.waker()를 *어딘가에 등록*
  외부 이벤트가 발생한 자가 그 Waker.wake() 호출
  실행기는 wake 호출이 들어오면 해당 작업을 큐에 다시 push
```

### Waker가 풀어내는 추상화 계층

```
[1] Future          ──── Pending 반환, cx.waker()를 저장
        │
        ▼ wake() 호출 받음
[2] Waker            ──── *작업 식별자* 역할
        │
        ▼ vtable.wake(self.data)
[3] 실행기 내부 큐  ──── 작업을 다시 큐에 enqueue
        │
        ▼
[4] worker가 큐에서 작업 꺼냄
        │
        ▼
[5] 다시 poll
```

---

## 😱 잘못된 이해

### Before: Waker는 콜백 함수다

```rust
// ❌ 잘못된 이해
struct Waker(Box<dyn Fn() + Send>);
// "wake = 저장된 클로저를 호출"

// ✅ 실제:
// Waker는 *수동 vtable*을 가진 타입.
// trait object(Box<dyn>)가 아니다.
// 그 이유: trait object는 사이즈가 fat pointer (16B + 힙 할당)
//         Waker는 16B (data pointer + vtable pointer)에 들어가야 함
//         그리고 clone/drop의 의미가 trait object와 미묘하게 다름
// 핵심: Rust 표준은 Waker를 *프리미티브 타입*처럼 다룬다 — 런타임이 만든다.
```

### Before: wake()를 여러 번 호출하면 여러 번 poll된다

```rust
// ❌ 잘못된 이해
waker.wake_by_ref();
waker.wake_by_ref();
waker.wake_by_ref();
// "이 작업이 세 번 다시 poll된다"

// ✅ 실제:
// wake()는 "작업을 *깨워라*"는 신호일 뿐.
// 실행기는 보통 *idempotent* 처리 — 이미 큐에 있으면 추가 안 함.
// 결과적으로 wake를 N번 해도 poll은 *최소 1번* 보장만, 더 될 수도.
// 부정확하게 wake해도 무해 — 다만 wake를 *안* 하면 영원히 깨어나지 않음.
```

### Before: poll에 들어온 Waker는 한 번 쓰고 버려야 한다

```rust
// ❌ 잘못된 이해
fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
    cx.waker().wake_by_ref();  // 한 번 쓰고 ...
    Poll::Pending              // ... 끝
}

// ✅ 실제:
// 호출 사이에 Waker가 *바뀔 수 있다* — 작업이 다른 worker로 옮겨지면 새 Waker.
// 따라서:
//   [1] Pending 반환 직전마다 cx.waker()를 *그때마다 새로* 저장하라
//   [2] *외부에 보관한 옛 Waker는 무효*가 될 수 있다
//   [3] 저장된 Waker는 clone()해서 보관 (lifetime 'a 때문에 borrow는 못 들고 감)
// 이걸 잘못하면: 작업이 옮겨진 후 옛 Waker.wake() → 빈 작업 깨움 → 실제 작업은 영원히 자고 있음 = missed wakeup
```

---

## ✨ 올바른 이해와 패턴

### After: Waker = 작업을 깨우는 *핸들*

```rust
// std::task
pub struct Waker { /* RawWaker */ }

impl Waker {
    pub fn wake(self);
    pub fn wake_by_ref(&self);
    pub fn clone(&self) -> Waker;
    pub fn will_wake(&self, other: &Waker) -> bool;  // 같은 작업 가리키는지
}
```

핵심 메서드:
- `wake(self)` — 소비하면서 깨움 (한 번 깨우고 Waker는 drop)
- `wake_by_ref(&self)` — 빌려서 깨움 (Waker는 계속 보관 가능)
- `clone()` — 같은 작업의 또 다른 Waker 핸들

### After: 표준 패턴 — Future에 Waker 저장

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::Arc;
use std::sync::Mutex;
use std::task::{Context, Poll, Waker};

struct OnceFlag {
    flag: Arc<Mutex<Inner>>,
}

struct Inner {
    completed: bool,
    waker: Option<Waker>,
}

impl Future for OnceFlag {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut g = self.flag.lock().unwrap();
        if g.completed {
            Poll::Ready(())
        } else {
            // 핵심 패턴: 매 poll마다 *현재 Waker*를 저장 (이전 것 덮어쓰기)
            g.waker = Some(cx.waker().clone());
            Poll::Pending
        }
    }
}

// 외부에서 "이 작업 완료시켜라" 호출하는 자:
fn complete(flag: &Arc<Mutex<Inner>>) {
    let mut g = flag.lock().unwrap();
    g.completed = true;
    if let Some(w) = g.waker.take() {
        // Waker를 빼서 호출 — 깨우기 직후 다시 등록될 가능성에 대비
        drop(g);  // 락 풀기 (wake가 다시 poll을 부를 수 있어 데드락 회피)
        w.wake();
    }
}
```

### After: Waker 사용의 4가지 규칙

```
[1] Pending 반환 직전 cx.waker().clone()을 어딘가에 *반드시* 저장
    (또는 cx.waker().wake_by_ref() 즉시 깨우기 → loop yield)
    
[2] 매 poll마다 *최신 Waker*로 갱신
    will_wake로 같음 확인하여 clone 비용 회피 가능

[3] wake() 호출은 락 *밖에서* — 큐에 push가 락을 다시 잡을 수 있음

[4] Waker 호출 시점에 Future가 이미 drop 됐을 수도 — wake는 self-contained해야
```

---

## 🔬 내부 동작 원리 — RawWaker와 vtable 구조

### 1. Waker의 내부 — RawWaker

```rust
// std::task
pub struct RawWaker {
    data: *const (),
    vtable: &'static RawWakerVTable,
}

pub struct RawWakerVTable {
    clone: unsafe fn(*const ()) -> RawWaker,
    wake: unsafe fn(*const ()),
    wake_by_ref: unsafe fn(*const ()),
    drop: unsafe fn(*const ()),
}
```

각 함수는 첫 인자로 `data` pointer를 받습니다. 이 pointer가 *작업의 정체*를 가리킵니다 — 보통 `Arc<Task>`의 raw form.

### 2. Waker vtable 구조도

```
┌──────────────────────┐
│        Waker         │
│  ┌────────────────┐  │
│  │  RawWaker       │  │
│  │  ┌───────────┐  │  │
│  │  │ data: ptr │──┼──┼──▶ 작업 데이터 (Arc<Task>의 raw form)
│  │  ├───────────┤  │  │
│  │  │ vtable    │──┼──┼──▶ ┌─────────────────────┐
│  │  └───────────┘  │  │    │  RawWakerVTable      │
│  └────────────────┘  │    │  ┌──────────────┐    │
└──────────────────────┘    │  │ clone fn ptr │    │
                            │  │ wake fn ptr  │    │
                            │  │ wake_by_ref  │    │
                            │  │ drop fn ptr  │    │
                            │  └──────────────┘    │
                            └─────────────────────┘
```

크기: `Waker`는 `*const ()` + `&'static VTable` = 16 byte (64-bit).

### 3. 직접 vtable 만들기 (저수준)

```rust
use std::task::{RawWaker, RawWakerVTable, Waker};

// 깨우기 동작 — 콘솔 출력 (실제 실행기라면 큐 push)
unsafe fn clone(p: *const ()) -> RawWaker { make_raw_waker(p) }
unsafe fn wake(p: *const ()) {
    println!("wake! (data ptr = {p:p})");
}
unsafe fn wake_by_ref(p: *const ()) {
    println!("wake_by_ref! (data ptr = {p:p})");
}
unsafe fn drop_fn(_p: *const ()) { }

static VTABLE: RawWakerVTable = RawWakerVTable::new(clone, wake, wake_by_ref, drop_fn);

fn make_raw_waker(data: *const ()) -> RawWaker {
    RawWaker::new(data, &VTABLE)
}

fn make_waker(data: *const ()) -> Waker {
    unsafe { Waker::from_raw(make_raw_waker(data)) }
}
```

### 4. Arc<T>를 데이터로 쓰는 표준 패턴

```rust
use std::sync::Arc;
use std::task::{RawWaker, RawWakerVTable, Waker, Wake};

// 가장 흔한 방법: Wake 트레이트 구현 (stable Rust 1.51+)
struct MyTask { /* ... */ }

impl Wake for MyTask {
    fn wake(self: Arc<Self>) {
        // self는 Arc<MyTask> — 작업을 큐에 push
        // ...
    }
    fn wake_by_ref(self: &Arc<Self>) {
        // 빌림으로 깨우기 — Arc clone 비용 없음
    }
}

// 사용:
let task: Arc<MyTask> = Arc::new(MyTask { /* ... */ });
let waker: Waker = task.into();   // Arc<T: Wake> → Waker 자동 변환
```

이걸 펼치면 다음과 같습니다 (stdlib 내부 구현):

```rust
// std/src/task/wake.rs (단순화)
impl<W: Wake + Send + Sync + 'static> From<Arc<W>> for Waker {
    fn from(waker: Arc<W>) -> Waker {
        let raw = raw_waker(waker);
        unsafe { Waker::from_raw(raw) }
    }
}

fn raw_waker<W: Wake + Send + Sync + 'static>(waker: Arc<W>) -> RawWaker {
    let ptr = Arc::into_raw(waker).cast::<()>();
    let vtable = &RawWakerVTable::new(
        clone_arc_raw::<W>,
        wake_arc_raw::<W>,
        wake_by_ref_arc_raw::<W>,
        drop_arc_raw::<W>,
    );
    RawWaker::new(ptr, vtable)
}

unsafe fn clone_arc_raw<W: Wake + Send + Sync + 'static>(ptr: *const ()) -> RawWaker {
    Arc::<W>::increment_strong_count(ptr.cast());
    raw_waker(Arc::from_raw(ptr.cast()))
}

unsafe fn wake_arc_raw<W: Wake + Send + Sync + 'static>(ptr: *const ()) {
    let arc = Arc::<W>::from_raw(ptr.cast());
    <W as Wake>::wake(arc);
}
// ...
```

핵심: vtable의 4개 함수가 *Arc 카운터를 직접 조작*. trait object(`Box<dyn>`) 추상화를 *우회*해서 zero-cost.

### 5. 왜 trait object 대신 RawWaker인가

```
trait object 방식 (가상):
  Waker: { data: *mut dyn WakerImpl, vtable: 자동 }
  → 매번 *gigantic vtable* (drop, clone, wake, wake_by_ref ...)
  → 표준 라이브러리가 강제할 ABI가 거대해짐

수동 vtable 방식 (Rust 선택):
  Waker: { data: *const (), vtable: &'static RawWakerVTable }
  → vtable이 정확히 4개 함수 — 표준이 강제하는 ABI 최소
  → 실행기마다 자기만의 vtable 구현 자유
  → no_std 환경에서도 stack/static 데이터로 만들 수 있음
  → 런타임 없는 환경에서 dummy waker(아무것도 안 하는) 쉽게 만들 수 있음
```

### 6. 거부당하는 코드 — Waker drop 후 사용

```rust
let waker: Waker = make_waker(/* ... */);
let raw: &Waker = &waker;
drop(waker);
raw.wake_by_ref();   // ❌ use after move
```

```
error[E0382]: borrow of moved value: `waker`
  --> src/main.rs:4:1
   |
2  | let raw: &Waker = &waker;
   |                   ----- `waker` borrowed here
3  | drop(waker);
   |      ----- value moved here
4  | raw.wake_by_ref();
   | ^^^ value borrowed here after move
```

→ 빌림 검사기가 dangling 방지.

### 7. Missed wakeup 시나리오

```rust
// 잘못된 Future 구현
struct Lazy {
    completed: Arc<AtomicBool>,
}

impl Future for Lazy {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if self.completed.load(Ordering::Acquire) {
            Poll::Ready(())
        } else {
            // ❌ Waker를 저장도, 즉시 wake도 안 함
            Poll::Pending
        }
    }
}

// 다른 스레드:
// completed.store(true, Ordering::Release);
// → 그러나 Lazy의 Future는 다시 poll되지 않음 (Waker 등록 안 됨)
// → 영원히 자고 있음
```

이걸 잡으려면 cx.waker()를 어딘가에 저장하고, completed를 true로 설정하는 자가 그 Waker.wake()를 호출해야 합니다.

### 8. Race condition — 저장과 검사의 순서

```rust
// 위험한 패턴
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
    if completed.load(Acquire) { return Ready(()); }
    save_waker(cx.waker().clone());   // ← 여기와
    // ←─────── 이 사이에 외부에서 completed=true, wake() 실행됨
    if completed.load(Acquire) { return Ready(()); }   // 한 번 더 검사하면 안전
    Pending
}
```

표준 패턴: **save → 다시 check** (double-check). 안 그러면:
1. 우리가 check (false)
2. 외부가 completed=true, 그러나 Waker 아직 저장 안 됨 → wake할 대상이 없음
3. 우리가 Waker 저장 → 영원히 자고 있음

---

## 💻 실험으로 확인하기

### 실험 1: 수동 vtable로 dummy waker

```rust
use std::task::{Context, Poll, RawWaker, RawWakerVTable, Waker};

unsafe fn no_op(_: *const ()) {}
unsafe fn clone_no_op(_: *const ()) -> RawWaker {
    RawWaker::new(std::ptr::null(), &VTABLE)
}

static VTABLE: RawWakerVTable = RawWakerVTable::new(clone_no_op, no_op, no_op, no_op);

fn noop_waker() -> Waker {
    unsafe { Waker::from_raw(RawWaker::new(std::ptr::null(), &VTABLE)) }
}

fn main() {
    let w = noop_waker();
    let mut cx = Context::from_waker(&w);
    let mut fut = Box::pin(async { 42 });
    match fut.as_mut().poll(&mut cx) {
        Poll::Ready(v) => println!("got {v}"),
        Poll::Pending => println!("pending"),
    }
}
```

이게 *futures crate*의 `task::noop_waker()`의 원리입니다.

### 실험 2: Wake 트레이트로 직접 작업 정의

```rust
use std::sync::{Arc, Mutex};
use std::sync::mpsc;
use std::task::Wake;

struct MyTask { id: u32, sender: mpsc::Sender<u32> }

impl Wake for MyTask {
    fn wake(self: Arc<Self>) {
        println!("waking task {}", self.id);
        self.sender.send(self.id).unwrap();
    }
}

fn main() {
    let (tx, rx) = mpsc::channel();
    let task = Arc::new(MyTask { id: 7, sender: tx });
    let waker: std::task::Waker = task.into();
    waker.wake();   // 콘솔: "waking task 7", 채널로 7 전송
    let id = rx.recv().unwrap();
    println!("got id {id}");
}
```

### 실험 3: Missed wakeup 직접 재현

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::task::{Context, Poll};

struct Bad { done: Arc<AtomicBool> }

impl Future for Bad {
    type Output = ();
    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<()> {
        if self.done.load(Ordering::Acquire) { Poll::Ready(()) }
        else { Poll::Pending }   // ❌ 깨우기 미등록
    }
}

#[tokio::main]
async fn main() {
    let flag = Arc::new(AtomicBool::new(false));
    let f = flag.clone();
    std::thread::spawn(move || {
        std::thread::sleep(std::time::Duration::from_millis(100));
        f.store(true, Ordering::Release);
        // wake 호출 없음! → Bad는 영원히 잠
    });
    Bad { done: flag.clone() }.await;   // 영원히 멈춤
}
```

위 프로그램은 *영원히* 종료되지 않습니다. 해결:

```rust
struct Good {
    done: Arc<AtomicBool>,
    waker: Arc<Mutex<Option<Waker>>>,
}

impl Future for Good {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // double check 패턴
        if self.done.load(Ordering::Acquire) { return Poll::Ready(()); }
        *self.waker.lock().unwrap() = Some(cx.waker().clone());
        if self.done.load(Ordering::Acquire) { return Poll::Ready(()); }
        Poll::Pending
    }
}
// 외부 자: done=true 후 waker.lock().take().map(|w| w.wake())
```

### 실험 4: clone 비용 측정

```rust
use std::time::Instant;
use std::sync::Arc;
use std::task::Wake;

struct T;
impl Wake for T { fn wake(self: Arc<Self>) {} }

fn main() {
    let t = Arc::new(T);
    let waker: std::task::Waker = t.into();
    let start = Instant::now();
    for _ in 0..1_000_000 {
        let _w = waker.clone();
    }
    println!("1M clones: {:?}", start.elapsed());
}

// 출력 예: ~ 15 ms (15 ns/clone)
// → Arc::clone의 atomic increment 비용. clone을 핫패스에서 줄이는 게 중요.
```

---

## 📊 측정

```
Waker 연산 비용:
  wake() / wake_by_ref():    ~ 20-100 ns (작업을 큐에 push, atomic CAS)
  clone():                   ~ 10-20 ns (Arc::clone, atomic inc)
  drop():                    ~ 5-10 ns (atomic dec)
  Waker 자체 sizeof:         16 byte (data ptr + vtable ptr)

will_wake 활용 패턴:
  if !old_waker.will_wake(cx.waker()) {
      old_waker = cx.waker().clone();
  }
  → 같은 작업이면 clone 비용 회피 (Tokio가 자주 사용)

작업 깨우기에서 wake → 재poll 지연:
  Tokio multi-thread, 다른 worker로 wake:    ~ 500-2000 ns
  같은 worker로 wake:                         ~ 200 ns
  → spread 인지: wake가 늦으면 throughput 하락

비교 — JS Promise resolve:
  microtask queue insert:    ~ 50-200 ns (V8)
  → Rust Waker는 비슷한 수준

Waker 가비지:
  Future가 Pending → Waker 등록 → Future drop된 경우
  vtable.drop이 호출되어 Arc 카운터 감소 → 안전한 cleanup
  깨우기는 안전 (이미 자유 메모리 안 가리킴, vtable로 캡슐화)
```

---

## 🤔 트레이드오프

```
수동 vtable (Rust 선택):
  ✅ 16 byte 고정 — Future 안에 임베드 가능
  ✅ no_std + no_alloc 환경에서도 가능 (static vtable + raw data)
  ✅ 실행기마다 자유롭게 구현 (Tokio vs embassy vs noop)
  ✅ ABI 최소 — 표준이 강제하는 게 4 함수
  ❌ 직접 만들면 unsafe 필수
  ❌ 학습 곡선 (RawWaker, vtable, Wake 트레이트 등 여러 층)

대안 — Box<dyn Fn()> (trait object) 방식:
  ✅ syntactically 단순
  ❌ Waker가 fat pointer + 힙 1번 할당
  ❌ trait object의 vtable 표준화 압박

대안 — 콜백 ID + 전역 dispatch (이벤트 루프 방식):
  ✅ JS와 비슷, 익숙
  ❌ 전역 상태 필요, 동적 디스패치 일률
  ❌ 작업 cancellation 어려움

Waker 설계의 미묘함:
  - 호출 순서 보장 없음 (wake는 그저 "큐에 넣어라"는 신호)
  - idempotent 권장 (실행기가 큐 중복 제거)
  - Send + Sync 보장 (다른 스레드에서 wake 호출 안전)
  - clone이 cheap이어야 함 (자주 호출됨)

깨우기 누락 회피의 어려움:
  - 컴파일러가 잡지 못함
  - tokio-console 같은 디버그 도구 의존
  - "save Waker → 다시 check" double-check 패턴 숙지 필수
```

---

## 📌 핵심 정리

```
Waker
  16 byte (data ptr + vtable ptr)
  작업을 *깨우는* 핸들
  Send + Sync — 다른 스레드에서 wake 호출 가능

RawWakerVTable
  4개 함수: clone, wake, wake_by_ref, drop
  &'static — 보통 모듈 static 변수
  실행기마다 자기만의 vtable 구현

Wake 트레이트 (Rust 1.51+)
  Arc<T: Wake> → Waker 자동 변환
  vtable을 손으로 안 만들고 안전하게 작업 정의 가능

표준 패턴
  Pending 반환 직전: cx.waker().clone()을 저장
  매 poll마다 *최신 Waker*로 갱신
  외부 이벤트 자: 저장된 Waker.wake() 호출 (락 풀고)

Double check 패턴 (race 방지)
  1. check (atomic load)
  2. save waker
  3. check 다시
  4. 여전히 false → Pending

Missed wakeup
  Pending 반환 + Waker 등록 안 함 + 즉시 wake 호출 안 함
  = 영원히 잠
  컴파일러는 못 잡음, 실행기도 못 잡음

비용
  wake/clone/drop 각 ~ 10-100 ns
  핫패스에서 will_wake로 clone 회피 (Tokio가 사용)
```

---

## 🤔 생각해볼 문제

**Q1.** `Waker::wake(self)`(소비)와 `Waker::wake_by_ref(&self)`(빌림)는 의미적으로 같은 일을 한다. 왜 두 가지가 있는가? 어느 쪽이 더 효율적이며, *왜* 그런가?

**Q2.** Future가 Pending 후 *영원히 안 깨어나는* 시나리오를 잡으려면 어떻게 해야 하나? 컴파일러 차원의 검출이 가능한가? 런타임 모니터링 도구의 한계는?

**Q3.** 한 Future를 두 개의 다른 worker에서 *동시에* poll하지 않도록 실행기는 어떻게 보장하는가? 같은 작업의 Waker.wake()가 동시에 두 번 들어왔다면?

> 💡 **해설**
>
> **Q1.** 의미는 같지만 비용이 다르다. `wake(self)`는 *Waker를 소비*하면서 깨운다 — vtable의 `wake` 함수가 호출되고 Arc는 자동으로 drop된다 (atomic dec). `wake_by_ref(&self)`는 *Waker를 보관한 채* 깨운다 — vtable의 `wake_by_ref` 함수가 호출되어 *Arc clone 없이* 직접 작업을 큐에 push할 수 있다. 표준은 `wake_by_ref`를 *최적화 권장*한다 — 임시 Arc clone을 만들지 않아도 되니까. Future를 직접 구현할 땐 보통 `cx.waker().clone()`으로 보관해 둔 Waker를 `wake_by_ref`(&waker)로 호출하다가 더 이상 쓰지 않을 때 `take()`해서 `wake`로 마무리한다. 핫패스에서는 두 호출의 차이가 의외로 크다 — atomic inc/dec 한 쌍을 아낀다.
>
> **Q2.** 컴파일러 차원 검출은 *실질적으로 불가능*하다. Future의 poll 구현은 임의의 Rust 코드라 "이 코드가 Waker를 저장하거나 wake를 호출하는가"를 정적으로 증명할 수 없다 (Rice의 정리에 가까운 문제). 런타임 모니터링은 가능한데, Tokio는 `tokio-console`로 "오래 Pending 상태인 작업", "Waker가 한 번도 안 호출된 작업" 등을 추적한다. 한계: (a) 모든 wake 경로를 instrumentation으로 잡아야 함 — 사용자 정의 실행기는 직접 통합 필요. (b) "정상적으로 *오래* Pending"(예: 5분짜리 sleep)과 "missed wakeup"을 구분 못 함. (c) 코드 변경/리팩토링 시 회귀 검출 어려움. 실전 권장: (1) 직접 Future 작성을 *최소화*하고 표준 조합자(`select!`, `join!`, `tokio::sync::Notify`)에 위임, (2) 작성하면 *반드시 double-check 패턴* 사용, (3) 통합 테스트로 timeout 두기 (`tokio::time::timeout`).
>
> **Q3.** 실행기는 *작업 단위로 mutex나 atomic flag*를 둬서 한 번에 한 worker만 poll하도록 막는다. Tokio의 작업 wrapper(Inner)는 상태를 atomic word로 관리: `IDLE`, `RUNNING`, `WAKING` 등. wake가 들어오면 atomic CAS로 상태를 `WAKING`으로 바꾸려 시도, 성공하면 큐에 push. 이미 `RUNNING`이면 "내가 끝나면 다시 poll해야 한다"는 *NOTIFIED* 비트를 세팅. worker는 poll이 끝나면 NOTIFIED를 확인해서 즉시 다시 큐에 push (Ready/Pending 무관). 동시에 두 wake가 들어와도 둘 다 CAS 시도, 한 쪽만 성공 → idempotent. 이게 "wake는 호출 횟수와 무관하게 *최소 한 번* 다음 poll 보장"의 메커니즘. Rust의 atomic 모델(Acquire/Release ordering)이 이 보장을 가능하게 한다 — Ch5-05.

---

<div align="center">

**[⬅️ 이전: Pin과 자기참조](./04-pin-and-self-reference.md)** | **[다음: async 비교 ➡️](./06-async-compared.md)**

</div>

# Mutex와 RwLock — 락이 *데이터를 감싸는* Rust식 설계와 RAII 가드, 그리고 포이즌

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 Rust의 `Mutex<T>`는 데이터를 *감싸는* 구조인가? Java의 `synchronized`와 무엇이 다른가?
- `MutexGuard<'_, T>`는 무엇이고, 왜 `Drop`이 핵심인가? — RAII 패턴의 정통.
- 포이즌(poisoning)이란 무엇이고 *왜* 존재하는가? Java/C++에는 없는 개념인가?
- `RwLock`은 언제 `Mutex`보다 빠른가, 언제 더 느린가? — writer starvation
- `Mutex<T>`는 어떻게 `Sync`인데 `RefCell<T>`는 `!Sync`인가? — *원자 검사*의 의미

---

## 🔍 왜 이게 존재하는가

### 문제: 멀티 스레드 공유 가변 — RefCell은 못 한다

```rust
use std::cell::RefCell;
use std::sync::Arc;
use std::thread;

fn main() {
    let shared = Arc::new(RefCell::new(0));
    let s = Arc::clone(&shared);
    thread::spawn(move || *s.borrow_mut() += 1);  
    // ❌ E0277: `RefCell<i32>` cannot be shared between threads safely
}

// RefCell의 borrow 카운터는 비원자 (Cell<isize>)
// 두 스레드가 동시에 borrow_mut 검사 → 둘 다 통과 → 데이터 레이스 → UB
// 그래서 RefCell: !Sync → Arc<RefCell<T>>: !Send → spawn 불가
```

### Rust의 답: "락은 데이터를 감싼다"

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let shared = Arc::new(Mutex::new(0));
let mut handles = vec![];
for _ in 0..4 {
    let s = Arc::clone(&shared);
    handles.push(thread::spawn(move || {
        let mut guard = s.lock().unwrap();   // ← 락 획득 + 가변 참조 발급
        *guard += 1;
    }));    // guard drop 시 락 자동 해제
}
for h in handles { h.join().unwrap(); }
println!("{}", *shared.lock().unwrap());     // 4
```

```
설계 차이:
  Java:  synchronized 블록과 데이터가 분리
         private int count;
         synchronized void inc() { count++; }
         → 다른 메서드에서 락 없이 count++를 *실수로* 할 수 있음
         → 락이 *어떤 데이터를 보호하는지* 컴파일러가 모름

  C++:   std::mutex와 데이터가 분리
         std::mutex m; int count;
         m.lock(); count++; m.unlock();
         → 락 없이 count 접근하면? — UB, 검출 안 됨
         → unlock 빠뜨림? — 데드락, 검출 안 됨

  Rust:  Mutex<T> — T가 *반드시* 락 뒤에 있다
         let m = Mutex::new(0);
         *m.lock().unwrap() += 1;
         → T에 접근하려면 반드시 lock 호출 — 컴파일러가 강제
         → guard drop = unlock — 빠뜨림 *불가능*
         → 락과 데이터가 타입으로 묶여 있어 "어떤 락이 어떤 데이터를 보호하는가"가 명확
```

---

## 😱 잘못된 이해

### Before: Mutex::lock은 데이터 자체를 반환한다

```rust
// ❌ 잘못된 이해
let m = Mutex::new(5);
let v: i32 = m.lock().unwrap();  // i32가 나오겠지?

// ✅ 실제:
// lock()은 LockResult<MutexGuard<'_, T>>를 반환
// MutexGuard는 Deref<Target=T> + DerefMut → T처럼 동작
// guard가 *살아있는 동안* 락이 잡혀 있음
// guard가 drop되면 → MutexGuard::drop → 락 해제
//
// 즉 "lock으로 데이터를 받아온다"가 아니라
// "lock으로 '락+데이터에 대한 한정된 접근권'을 받는다"
```

### Before: MutexGuard를 다른 스레드로 보낼 수 있다

```rust
// ❌ 잘못된 이해
let m = Arc::new(Mutex::new(0));
let g = m.lock().unwrap();
thread::spawn(move || { *g += 1; });   // guard를 옮긴다

// ✅ 실제:
// MutexGuard<'_, T>: !Send (OS 락의 소유자가 *스레드*에 묶여 있어서)
// pthread_mutex_unlock은 *락을 잡은 스레드만* 호출 가능
// → 다른 스레드에서 drop되면 UB → Rust는 !Send로 차단
//
// 컴파일 거부:
//   error[E0277]: `MutexGuard<'_, i32>` cannot be sent between threads safely
//
// 보내고 싶으면 *Mutex 자체*를 Arc로 공유 — guard는 락 안에서만 살게 둔다
```

### Before: lock().unwrap()의 unwrap은 패닉 회피용

```rust
// ❌ 잘못된 이해
// "unwrap은 그냥 Option/Result 풀기"

// ✅ 실제:
// lock()의 반환 타입: LockResult<MutexGuard<T>> = Result<MutexGuard<T>, PoisonError<MutexGuard<T>>>
//
// Err 케이스: *포이즌* 상태 — 락을 잡은 스레드가 패닉으로 죽었을 때
// 즉 unwrap은 "포이즌이면 나도 패닉" 정책
//
// 포이즌을 무시하고 데이터에 접근하려면:
//   m.lock().unwrap_or_else(|e| e.into_inner())
//
// → Java/C++는 포이즌 개념 *없음* — Rust 고유
```

---

## ✨ 올바른 이해와 패턴

### After: Mutex의 핵심 — guard의 lifetime

```rust
use std::sync::Mutex;

let m = Mutex::new(vec![1, 2, 3]);

{
    let mut g: std::sync::MutexGuard<'_, Vec<i32>> = m.lock().unwrap();
    g.push(4);
    // g는 vec처럼 동작 (DerefMut)
    println!("{}", g.len());     // 4
}   // ← g drop → 락 해제

// 다른 스레드는 이 시점부터 다시 lock() 가능
```

### After: 임계영역은 *작게* — guard 명시적 drop

```rust
let m = Mutex::new(vec![1, 2, 3, 4, 5]);
let g = m.lock().unwrap();
let data: Vec<i32> = g.clone();   // 데이터를 가지고 나옴
drop(g);                            // 명시적 unlock (또는 {} 블록)
process_long(data);                 // 락 밖에서 작업

// 나쁜 예:
// let g = m.lock().unwrap();
// process_long(&g);   // 이 시간 동안 다른 스레드 대기 — 임계영역 비대
```

### After: Arc<Mutex<T>> — 정통 멀티 스레드 공유 가변

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..10).map(|_| {
    let c = Arc::clone(&counter);
    thread::spawn(move || {
        for _ in 0..1000 {
            *c.lock().unwrap() += 1;
        }
    })
}).collect();
for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());   // 10000
```

### After: RwLock — 다중 읽기, 단일 쓰기

```rust
use std::sync::{Arc, RwLock};

let cfg = Arc::new(RwLock::new(Config::default()));

// 읽기 스레드 (다수 가능)
let r = cfg.read().unwrap();
println!("{:?}", *r);

// 쓰기 스레드 (1개만)
let mut w = cfg.write().unwrap();
*w = Config::new();

// 읽기-쓰기 비율이 *읽기 >> 쓰기*일 때 RwLock이 유리
// 쓰기 빈도가 높으면 Mutex가 단순하고 종종 더 빠름 (writer starvation 위험)
```

---

## 🔬 내부 동작 원리 — std 소스와 OS 락

### 1. Mutex<T>의 정의 (std/src/sync/mutex.rs, 단순화)

```rust
pub struct Mutex<T: ?Sized> {
    inner: sys::Mutex,         // OS 의존 (Linux: futex, Windows: SRW, macOS: pthread)
    poison: poison::Flag,      // AtomicBool — 포이즌 상태
    data: UnsafeCell<T>,       // ← 다시 UnsafeCell이 토대
}

// Send/Sync는 명시적 unsafe impl
unsafe impl<T: ?Sized + Send> Send for Mutex<T> {}
unsafe impl<T: ?Sized + Send> Sync for Mutex<T> {}

// 주목:
//   Sync에 T: Send만 요구 (T: Sync는 *아님*)
//   왜? Mutex 안의 T는 한 시점에 *한 스레드만* 접근
//   → T가 스레드 경계를 *옮길 수* 있으면 (Send) 충분 — 공유는 락이 막아준다
```

### 2. MutexGuard와 RAII

```rust
pub struct MutexGuard<'a, T: ?Sized + 'a> {
    lock: &'a Mutex<T>,
    poison: poison::Guard,
}

impl<T: ?Sized> Deref for MutexGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.lock.data.get() }
    }
}

impl<T: ?Sized> DerefMut for MutexGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        unsafe { &mut *self.lock.data.get() }
    }
}

impl<T: ?Sized> Drop for MutexGuard<'_, T> {
    fn drop(&mut self) {
        unsafe {
            self.lock.poison.done(&self.poison);  // 포이즌 정리
            self.lock.inner.unlock();               // 실제 unlock 호출
        }
    }
}

// !Send 강제:
impl<T: ?Sized> !Send for MutexGuard<'_, T> {}
```

### 3. Linux의 sys::Mutex — futex 기반

```rust
// std/src/sys/pal/unix/futex_mutex.rs (단순화)
pub struct Mutex {
    futex: AtomicU32,   // 0 = 잠금 해제, 1 = 잠겼지만 대기자 없음, 2 = 잠김 + 대기자
}

impl Mutex {
    pub fn lock(&self) {
        // Fast path: CAS로 0 → 1 시도 (스핀 1번)
        if self.futex.compare_exchange(0, 1, Acquire, Relaxed).is_ok() {
            return;
        }
        // Slow path: 대기자 등록 → futex_wait 시스템콜
        self.lock_contended();
    }

    pub unsafe fn unlock(&self) {
        // 1 → 0 시도
        if self.futex.swap(0, Release) == 2 {
            // 대기자가 있었으면 깨우기
            futex_wake(&self.futex);
        }
    }
}

// 비용:
//   경합 없음 fast path: ~5~20ns (CAS 한 번)
//   경합 시: futex_wait/wake 시스템콜 = ~1~5μs
```

### 4. 포이즌의 메커니즘

```rust
// poison::Flag (단순화)
pub struct Flag {
    failed: AtomicBool,
}

// lock 시:
//   guard 생성 → guard.drop()에서 정상 해제 시 failed = false 유지

// 만약 critical section에서 panic:
//   unwinding 중 guard.drop() 호출
//   poison::done은 std::thread::panicking() 검사
//     → 패닉 중이면 failed = true 설정 후 unlock
//
// 다음 lock 시 lock_result():
//   if self.poison.flag.load() {
//       Err(PoisonError::new(guard))   // ← 포이즌 알림
//   } else {
//       Ok(guard)
//   }
```

```rust
// 포이즌 실험
use std::sync::{Arc, Mutex};
use std::thread;

let m = Arc::new(Mutex::new(0));
let m_clone = Arc::clone(&m);
let _ = thread::spawn(move || {
    let mut g = m_clone.lock().unwrap();
    *g = 42;
    panic!("oops");      // 락 잡은 상태에서 패닉
}).join();
// 메인 스레드:
match m.lock() {
    Ok(_)  => unreachable!(),
    Err(e) => {
        // 데이터는 "불완전한" 상태일 수 있음
        let guard = e.into_inner();   // 위험을 감수하고 접근
        println!("{}", *guard);        // 42 (panic 직전 값)
    }
}
```

### 5. RwLock의 추가 복잡성

```rust
pub struct RwLock<T: ?Sized> {
    inner: sys::RwLock,        // Linux: 두 개의 futex (read/write)
    poison: poison::Flag,
    data: UnsafeCell<T>,
}

unsafe impl<T: ?Sized + Send + Sync> Sync for RwLock<T> {}
//                            ↑↑↑↑
// Mutex는 T: Send만 요구, RwLock는 T: Sync도 요구
// 왜? read guard 여러 개가 *동시에* T를 &T로 공유 → T가 Sync여야 함

// guard 두 종류:
//   RwLockReadGuard:  Deref<Target=T>만 (불변)
//   RwLockWriteGuard: Deref + DerefMut (가변)
```

### 6. memory layout 비교

```
Mutex<i32> on Linux (futex 기반):
  ┌──────────────────────────────┐
  │ inner: AtomicU32 (4B)        │
  │ poison: AtomicBool (1B)      │
  │ data: UnsafeCell<i32>        │
  └──────────────────────────────┘
  size ≈ 16~24B (정렬 고려)

Mutex<i32> on glibc pthread (구버전):
  ┌──────────────────────────────┐
  │ inner: pthread_mutex_t (40B+)│
  │ poison + data                │
  └──────────────────────────────┘
  size ≈ 56~64B

RwLock<i32> on Linux:
  size ≈ 56B (writer/reader 카운터 + 두 futex)

Java synchronized 비교:
  객체 헤더에 락 상태가 포함됨 (mark word)
  thin lock → biased lock → fat lock 전이
  사용자 수준 코드에 락 객체가 없음
```

---

## 💻 실험으로 확인하기

### 실험 1: lock 빠뜨림 *불가능* 확인

```rust
use std::sync::Mutex;

let m = Mutex::new(0);

// 락 없이 데이터에 접근 시도
// let v = m.0;  ❌ field `0` of struct `Mutex` is private
// let v = unsafe { &*m.data.get() };  ❌ field `data` is private

// 접근하려면 *반드시* lock 또는 try_lock
let g = m.lock().unwrap();
println!("{}", *g);
// 또는:
let g = m.try_lock().unwrap();
```

### 실험 2: 데드락 시연 (스스로 다시 lock)

```rust
use std::sync::Mutex;

let m = Mutex::new(0);
let g1 = m.lock().unwrap();
let g2 = m.lock();   // 같은 스레드, 이미 잡고 있음
// std::sync::Mutex는 *non-reentrant*
// → g2는 영원히 대기 → 데드락
//
// (Rust의 std Mutex는 같은 스레드 재진입 검사를 하지 않음 — UB는 아니지만 hang)
```

### 실험 3: MutexGuard !Send 컴파일 거부

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let m = Arc::new(Mutex::new(0));
let g = m.lock().unwrap();

thread::spawn(move || {
    *g += 1;  // ❌
});
// error[E0277]: `MutexGuard<'_, i32>` cannot be sent between threads safely
//   = note: required because it appears within the type `[closure...]`
```

### 실험 4: 포이즌 시나리오

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let m = Arc::new(Mutex::new(0));
let m2 = Arc::clone(&m);

let _ = thread::spawn(move || {
    let _g = m2.lock().unwrap();
    panic!("intentional");
}).join();

match m.lock() {
    Ok(_) => println!("clean"),
    Err(e) => {
        println!("poisoned");
        let g = e.into_inner();
        println!("data: {}", *g);
    }
}
// 출력:
//   poisoned
//   data: 0
```

### 실험 5: RwLock 동시 읽기 vs 쓰기 대기

```rust
use std::sync::{Arc, RwLock};
use std::thread;
use std::time::Duration;

let lock = Arc::new(RwLock::new(0));

// 읽기 스레드 100개 — 모두 동시에 read 가능
let mut handles = vec![];
for _ in 0..100 {
    let l = Arc::clone(&lock);
    handles.push(thread::spawn(move || {
        let r = l.read().unwrap();
        thread::sleep(Duration::from_millis(50));
        let _ = *r;
    }));
}
// 50ms 안에 모두 끝 (병렬)

// 그동안 write 시도 → 대기
let l = Arc::clone(&lock);
let writer = thread::spawn(move || {
    let mut w = l.write().unwrap();   // 모든 read guard drop을 기다림
    *w = 1;
});
```

---

## 📊 측정

```
size_of (64비트):
  RefCell<i32>     16B    (Cell<isize> + i32 + padding)
  Mutex<i32>       16~24B (futex 기반) / 56~64B (pthread)
  RwLock<i32>      ~56B
  Java synchronized 객체 헤더에 포함 (사용자 가시 추가 0)

Lock 비용 (단일 스레드, 경합 없음):
  RefCell::borrow_mut    ~2 ns   (비원자 검사)
  Mutex::lock (Linux fast path)  ~10~20 ns (CAS)
  Mutex::lock (pthread)  ~30~60 ns
  RwLock::read           ~20~40 ns (다중 read 카운터)
  RwLock::write          ~25~45 ns

Lock 비용 (경합 시):
  Mutex::lock (대기)     ~1~5 μs (futex_wait 시스템콜)
  RwLock::write (대기)   ~2~10 μs
  → 락이 길어지면 자체 비용보다 *컨텍스트 스위치 비용*이 큼

Mutex vs RwLock 시나리오 비교 (4스레드, 100만회):
  read:write = 1:1
    Mutex:   800 ms
    RwLock:  1200 ms (writer queue 비용)
  read:write = 100:1
    Mutex:   600 ms (writer 대기 적음)
    RwLock:  120 ms (병렬 read)
  → "읽기가 압도적 다수"일 때만 RwLock 유리

writer starvation:
  RwLock는 기본적으로 read priority (실제 정책은 구현 의존)
  read가 계속 들어오면 write가 무한 대기 가능
  → "공정성"이 중요하면 parking_lot::RwLock 등 대안 검토
```

---

## 🤔 트레이드오프

```
Mutex<T> vs RwLock<T> 선택:
  거의 항상 Mutex 우선
  RwLock는 read:write 비율이 *수십 배 이상*이고 read가 *오래 걸릴 때*만 이득

언제 락이 답이 아닌가:
  ❌ 카운터/플래그 같은 단일 워드 변경 → Atomic 타입이 훨씬 빠름
  ❌ 락 안에서 I/O / 긴 작업 → 임계영역이 커져 병렬성 무력화
  ❌ 락이 많이 잡혀 데드락 위험 → 메시지 패싱 (mpsc 채널)

설계 대안:
  Atomic:        단일 워드, lock-free, 매우 빠름
  Channel:       데이터를 보낸다 = 소유권 이전 → 공유 자체 회피
  Lock-free DS:  crossbeam, ArcSwap 등 — 매우 빠르지만 복잡

Java synchronized와의 본질적 차이:
  Java:
    객체 헤더의 mark word가 락 상태 보유
    "어떤 데이터를 보호하는가"가 *컨벤션*
    공유 변수를 락 밖에서 잘못 읽으면 → race, 컴파일러는 모름
    final 아닌 필드 + 락 없는 접근 = visibility 문제

  Rust:
    Mutex<T>는 T를 *포함* — 락 없이는 접근 불가능 (private field)
    "어떤 데이터를 보호하는가"가 *타입*으로 표현
    공유에는 Send + Sync 검사 — 컴파일러가 race 시나리오 사전 차단
    → 더 안전, 그러나 wrapping 비용 (struct 재설계 필요할 수도)

C++ std::mutex와의 차이:
  C++:
    mutex가 데이터와 분리
    lock_guard로 RAII는 가능하지만 락 객체와 데이터 객체가 별도
    unlock 후 데이터 접근이 컴파일된다 → 실수 가능

  Rust:
    MutexGuard가 데이터의 유일한 통로
    guard drop = unlock + 접근 권한 만료
    *컴파일러가 차이를 만든다*

포이즌의 의미:
  락 잡은 스레드가 패닉 → "데이터가 일관성 깨졌을 수 있다"는 신호
  Result<Guard, PoisonError>로 *호출자가 선택*: 무시할지 patch할지
  Java/C++는 그런 개념 없음 — 그냥 다음 스레드가 잡으면 끝
  단점: 모든 lock 호출이 Result 처리해야 함 → unwrap() 보일러플레이트
  대안: parking_lot::Mutex는 포이즌 없음 (단순, 비표준)

설계 의도:
  "공유는 락 뒤에서, 락은 컴파일러가 강제"
  Send/Sync + Mutex/RwLock = 두려움 없는 동시성의 *근간* (다음 챕터)
```

---

## 📌 핵심 정리

```
Mutex<T> — 락이 T를 *감싸는* Rust식 설계
  inner: OS 락 (futex / pthread_mutex_t)
  data:  UnsafeCell<T>
  lock() → Result<MutexGuard<'_, T>>

MutexGuard — RAII 패턴의 정통
  Deref<Target=T> + DerefMut → T처럼 사용
  drop = unlock (빠뜨림 *불가능*)
  !Send (락은 잡은 스레드만 풀 수 있음)

포이즌:
  락 잡은 스레드가 패닉 → poison flag set
  다음 lock은 Err(PoisonError) — 호출자가 처리 선택
  Java/C++엔 없는 개념 — 데이터 일관성 신호

RwLock<T>:
  여러 read OR 단일 write
  read:write가 >> 1일 때만 Mutex보다 유리
  writer starvation 가능

Sync 요건:
  Mutex<T>: Sync if T: Send  (락이 공유를 막아주므로 T: Sync 불요)
  RwLock<T>: Sync if T: Send + Sync (read는 공유 발급 → T: Sync 필요)

Java와 비교:
  Java: 락과 데이터 분리, 컨벤션으로 묶음, 락 빠뜨림 가능
  Rust: 락이 데이터 포함, 타입으로 묶음, 빠뜨림 불가
  Rust의 안전성은 *언어 차원*

비용:
  fast path: ~10~30 ns
  경합: ~수 μs (시스템콜)
  → 임계영역은 *작게*, 핫패스엔 Atomic 우선

다음 챕터 예고:
  05 → UnsafeCell — RefCell/Mutex 모두의 토대, 왜 RefCell !Sync인가
  06 → Rc<RefCell<T>>·Arc<Mutex<T>> 조합의 정확한 의미
```

---

## 🤔 생각해볼 문제

**Q1.** `Mutex<T>: Sync`는 `T: Send`만 요구한다 — `T: Sync`는 요구하지 않는다. 반면 `RwLock<T>: Sync`는 `T: Send + Sync` 모두 요구한다. 왜 두 조건이 다른가?

**Q2.** Rust에는 *재진입 락(reentrant mutex)*이 표준에 없다. 같은 스레드가 같은 락을 두 번 잡으면 데드락이 발생한다. 왜 Rust 표준은 이 "편리한" 기능을 *의도적으로* 빼놓았는가?

**Q3.** 다음 코드의 문제는?
```rust
let m = Arc::new(Mutex::new(Vec::<i32>::new()));
let m2 = Arc::clone(&m);
thread::spawn(move || {
    let g = m2.lock().unwrap();
    expensive_io(&g);                    // 1초 걸림
    g.push(42);
});
// 다른 스레드는 1초간 대기
```
어떻게 수정하면 임계영역을 최소화할 수 있는가? "락 안에서 I/O 금지"라는 격언의 근거는?

> 💡 **해설**
>
> **Q1.** Mutex는 한 시점에 *한 스레드만* 데이터에 접근 — 데이터는 본질적으로 *단일 스레드 시점*에서만 보인다. T가 스레드 경계를 옮길 수 있으면(`Send`) 충분 — 한 스레드가 lock하고 데이터를 다루고 unlock하면, 다른 스레드는 *이어받는다*. 즉 T는 "옮겨지는" 거지 "공유되는" 게 아니다. 반면 RwLock는 *여러 read guard*가 동시에 살아 있을 수 있다 → 그 read guard들이 발급하는 `&T`가 여러 스레드에 *동시에 공유*된다 → `T: Sync`가 필요하다 (`Sync`의 정의가 곧 "&T가 여러 스레드에 안전").  `Send`만 가지고 `Sync`가 없는 타입의 예: `Cell<T>` — Cell은 한 스레드가 가지고 있는 한 안전하지만 동시 공유는 불가. 따라서 `Mutex<Cell<i32>>`는 OK이고 `RwLock<Cell<i32>>`는 컴파일 거부. 이 차이는 *동시 공유의 유무*에서 직접 나온다.
>
> **Q2.** 두 가지 이유. (1) **표현 잘못의 신호**: 같은 함수가 같은 락을 두 번 잡으려 한다는 건 보통 호출 그래프 설계가 잘못됐다는 신호다. "락 잡은 상태에서 락 잡는 외부 함수를 호출"하는 패턴은 데드락의 출발점 — Rust는 그런 코드를 *불편하게* 만들어서 재설계를 유도한다. (2) **성능 비용**: 재진입 락은 "현재 락 소유자 스레드 ID"를 저장하고 매 lock마다 비교해야 한다. 비재진입 락은 단순 CAS 한 번이면 끝. 일반적인 경우의 ~2배 비용이 모든 락에 부과된다. Rust는 "보통 경우의 비용을 최소화" 철학을 일관되게 적용 — 재진입이 필요하면 외부 크레이트(`parking_lot::ReentrantMutex`)로 *선택*. Java의 `synchronized`는 재진입이 기본(같은 메서드 안에서 또 `synchronized`해도 OK), 그게 표준 비용으로 깔려 있다. C++ `std::recursive_mutex`도 별도. 즉 *비용을 보이게* 두는 게 Rust 철학.
>
> **Q3.** I/O가 1초 걸리는 동안 락이 잡혀 있으므로, 다른 모든 스레드가 그 1초 동안 멈춤 — 사실상 직렬화. 수정:
> ```rust
> let m = Arc::new(Mutex::new(Vec::<i32>::new()));
> let m2 = Arc::clone(&m);
> thread::spawn(move || {
>     let data: i32 = compute_offline();   // 락 밖에서 계산/IO
>     {
>         let mut g = m2.lock().unwrap();
>         g.push(data);                      // 락 안에선 push만
>     }   // ← 즉시 unlock
>     more_io_after();                       // 또 락 밖
> });
> ```
> "락 안에서 I/O 금지" 격언의 근거는 (a) I/O는 일반적으로 ms 단위, 락 자체는 ns 단위 — 임계영역이 *그 비용에 비례*해 길어지면 다른 스레드의 대기 시간이 폭증. (b) I/O 중 패닉 가능 → 락 포이즌. (c) I/O가 다시 같은 락을 잡는 코드를 호출하면 데드락. 일반 원칙: "락은 메모리 변경만, I/O와 긴 계산은 락 밖에서". 데이터가 필요하면 락 안에서 clone해 들고 나오기. 이건 Java/C++에서도 동일하지만 Rust는 `MutexGuard`의 lifetime을 가시화해 이런 실수를 *눈에 보이게* 만든다.

---

<div align="center">

**[⬅️ 이전: Cell/RefCell](./03-cell-and-refcell.md)** | **[다음: 내부 가변성의 안전성 ➡️](./05-unsafecell-foundation.md)**

</div>

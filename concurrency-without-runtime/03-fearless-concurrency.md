# "두려움 없는 동시성"의 실체 — 컴파일러가 거부하는 데이터 레이스 8가지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "fearless concurrency"는 마케팅 카피인가, 타입 시스템의 결과인가?
- 컴파일러가 거부하는 데이터 레이스 시나리오는 어떤 *클래스*들인가?
- 같은 코드가 C++에서는 어떤 UB로, Java에서는 어떤 race로 나타나는가?
- "한 번 컴파일이 되면 데이터 레이스가 없다"의 *정확한* 범위는?
- 컴파일러가 못 막는 동시성 버그는 무엇인가? (데드락·논리 race·livelock)

---

## 🔍 왜 이게 존재하는가

### "fearless concurrency"라는 표현의 출처

```
공식 Rust Book Chapter 16의 제목:
  "Fearless Concurrency"

직역: "두려움 없는 동시성"
함의: 동시성 코드를 "잘못 쓸까봐" 두려워하지 않아도 된다

이게 마케팅이라면 — 어떤 *클래스*의 두려움을 제거하는가?
```

### 동시성 버그의 분류

```
1. 데이터 레이스 (data race)
   동일 메모리에 동시 접근(최소 하나가 쓰기) + 동기화 없음
   결과: undefined behavior (메모리 손상, 잘못된 값)
   
2. race condition
   동시 실행이지만 동기화는 됨. 단 *순서*가 결과를 바꿈
   예: check-then-act, 더블 체크 로킹의 잘못된 버전
   
3. 데드락 (deadlock)
   각자가 상대가 가진 자원을 기다리며 영원히 멈춤
   
4. livelock
   자원은 안 잡지만 서로 양보하다가 progress 없음
   
5. 메모리 가시성 버그
   한 스레드의 쓰기를 다른 스레드가 못 봄
   (캐시, write buffer 때문)
```

### Rust의 약속

```
Rust가 컴파일 타임에 제거하는 것:
  ✅ 1. 데이터 레이스 — 완전히 차단
  ✅ 5. 메모리 가시성 — Atomic Ordering이 강제
  
Rust가 *제거하지 않는* 것:
  ✗ 2. race condition (논리적 순서)
  ✗ 3. 데드락 (락 순서)
  ✗ 4. livelock

→ "두려움 없는"은 1번 클래스에 한정.
→ 그래도 *런타임 동시성 버그의 대다수*는 데이터 레이스.
```

---

## 😱 잘못된 이해

### Before: Rust는 모든 동시성 버그를 막는다

```rust
// ❌ 잘못된 이해
// "Rust로 짜면 동시성 버그가 없다"

// ✅ 실제: 데드락은 컴파일된다
use std::sync::{Arc, Mutex};
use std::thread;

fn deadlock() {
    let a = Arc::new(Mutex::new(0));
    let b = Arc::new(Mutex::new(0));
    let a1 = a.clone(); let b1 = b.clone();
    let a2 = a.clone(); let b2 = b.clone();
    
    let t1 = thread::spawn(move || {
        let _ga = a1.lock().unwrap();
        std::thread::sleep(std::time::Duration::from_millis(100));
        let _gb = b1.lock().unwrap();  // ← t2가 b를 잡고 있으면 데드락
    });
    let t2 = thread::spawn(move || {
        let _gb = b2.lock().unwrap();
        std::thread::sleep(std::time::Duration::from_millis(100));
        let _ga = a2.lock().unwrap();
    });
    t1.join().unwrap();
    t2.join().unwrap();
    // 영원히 멈춤. 컴파일은 통과.
}
```

→ 락 순서는 타입에 인코딩되지 않는다. 데드락은 *프로그래머의 책임*.

### Before: data race == race condition

```
// ❌ 잘못된 이해
// "data race와 race condition은 같은 말이다"

// ✅ 실제:
// data race: 메모리 모델 정의. 동기화 없는 동시 접근.
// race condition: 결과가 타이밍에 의존하는 모든 버그.
//
// 예: 두 스레드가 각자 Mutex<i32>를 *적절히* 락하고 increment.
//   → data race 없음 (Mutex가 동기화)
//   → 그러나 "최종 값을 출력 후 +1 하기"라는 의도면 race condition
//
// Rust는 data race만 차단. race condition은 못 막음.
```

### Before: Send/Sync면 어떤 패턴이든 안전

```rust
// ❌ 잘못된 이해
// "타입이 Sync면 어떻게 써도 안전하다"

// ✅ 실제: 논리 race는 별개
use std::sync::atomic::{AtomicUsize, Ordering};

let counter = AtomicUsize::new(0);
// AtomicUsize: Sync

// 두 스레드가:
thread::spawn(|| {
    let now = counter.load(Ordering::SeqCst);
    // ... 무언가 계산 ...
    counter.store(now + 1, Ordering::SeqCst);  // ← race condition!
    // load와 store 사이에 다른 스레드가 끼어듦
});

// 해결: fetch_add를 원자적 RMW로
counter.fetch_add(1, Ordering::SeqCst);
```

→ Sync는 *메모리 안전성*을 보장. 알고리즘의 *논리적* 정확성은 별개.

---

## ✨ 올바른 이해와 패턴

### After: 컴파일러가 거부하는 데이터 레이스 시나리오 8가지

```
1. 두 스레드가 같은 가변 빌림 가짐
2. 한 스레드가 가변 빌림, 다른 스레드가 불변 빌림
3. Rc<T>를 두 스레드로 보내려 함
4. RefCell<T>을 Arc로 감싸 두 스레드로 보내려 함
5. Cell<T>를 &로 두 스레드가 공유하려 함
6. MutexGuard를 다른 스레드로 보내려 함
7. 지역 변수의 빌림을 thread::spawn에 캡처
8. 클로저가 raw pointer를 캡처(Send 부정)
```

### After: 다이어그램으로 본 차단 메커니즘

```
                    ┌──────────────────────┐
                    │ 작성된 코드          │
                    └──────────┬───────────┘
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
   ┌────────────────────┐         ┌────────────────────┐
   │ 빌림 검사기         │         │ Send/Sync 검사       │
   │ aliasing XOR mut    │         │ thread::spawn       │
   │ 단일 스레드에서      │         │ Arc::new 등 경계    │
   └──────────┬─────────┘         └──────────┬─────────┘
              │                                │
              └────────────┬───────────────────┘
                           ▼
              ┌──────────────────────────┐
              │ 데이터 레이스 차단        │
              │ E0502, E0382, E0277 etc  │
              └──────────────────────────┘
```

---

## 🔬 내부 동작 원리 — 거부 시나리오 vs C++/Java 결과

### 시나리오 1: 같은 변수를 두 스레드에서 증가

```rust
// Rust — 컴파일 거부
fn rust_race1() {
    let mut x = 0;
    thread::spawn(|| { x += 1; });
    thread::spawn(|| { x += 1; });
}
```

```
error[E0373]: closure may outlive the current function
error[E0499]: cannot borrow `x` as mutable more than once at a time
```

```cpp
// C++ — 컴파일 통과, data race UB
void cpp_race1() {
    int x = 0;
    std::thread t1([&]{ x += 1; });
    std::thread t2([&]{ x += 1; });
    t1.join(); t2.join();
    // x는 1 또는 2. 또는 컴파일러 최적화로 인한 더 이상한 결과.
}
```

```java
// Java — 컴파일 통과, race condition
class JavaRace1 {
    int x = 0;
    void run() {
        Thread t1 = new Thread(() -> x += 1);
        Thread t2 = new Thread(() -> x += 1);
        t1.start(); t2.start();
        t1.join(); t2.join();
        // x는 1 또는 2.
        // JMM: 데이터 레이스 시 결과는 unspecified (UB는 아님)
    }
}
```

### 시나리오 2: 한 스레드는 읽고 한 스레드는 쓰기

```rust
// Rust
fn rust_race2() {
    let mut data = vec![1, 2, 3];
    let r = &data;
    thread::spawn(move || data.push(4));  // 가변
    println!("{:?}", r);  // 불변
}
```

```
error[E0502]: cannot borrow `data` as mutable because it is also borrowed as immutable
   |
   |     let r = &data;
   |             ----- immutable borrow occurs here
   |     thread::spawn(move || data.push(4));
   |                           ^^^^ mutable borrow occurs here
   |     println!("{:?}", r);
   |                      - immutable borrow later used here
```

```cpp
// C++ — torn read 또는 dangling
void cpp_race2() {
    std::vector<int> data{1, 2, 3};
    std::thread t([&]{ data.push_back(4); });  // realloc 가능
    for (int x : data) printf("%d ", x);  // ← realloc 중이면 dangling
    t.join();
}
```

### 시나리오 3: Rc를 스레드로 (Send 부정)

```rust
use std::rc::Rc;
fn rust_race3() {
    let r = Rc::new(0);
    let r2 = r.clone();
    thread::spawn(move || println!("{}", r2));
}
```

```
error[E0277]: `Rc<i32>` cannot be sent between threads safely
```

```cpp
// C++ std::shared_ptr는 원자적이지만, 어떤 raw counter는 race
// Boost intrusive_ptr 등 일부는 명시적 atomic 필요
```

### 시나리오 4: RefCell을 Arc로 감싸기

```rust
use std::cell::RefCell;
use std::sync::Arc;

fn rust_race4() {
    let c = Arc::new(RefCell::new(0));
    let c2 = c.clone();
    thread::spawn(move || *c2.borrow_mut() = 1);
}
```

```
error[E0277]: `RefCell<i32>` cannot be shared between threads safely
   |
   |     let c2 = c.clone();
   |     thread::spawn(move || *c2.borrow_mut() = 1);
   |     ^^^^^^^^^^^^^ within `Arc<RefCell<i32>>`, the trait `Sync` is not
                       implemented for `RefCell<i32>`
   |
note: required because it appears within the type `Arc<RefCell<i32>>`
```

→ `Arc<T>: Send`는 `T: Send + Sync`를 요구. RefCell: !Sync → 전체 거부.

### 시나리오 5: 락의 잠금/해제가 다른 스레드

```rust
fn rust_race5() {
    let m = Arc::new(Mutex::new(0));
    let g = m.lock().unwrap();
    thread::spawn(move || drop(g));  // ← !Send
}
```

```
error[E0277]: `MutexGuard<'_, i32>` cannot be sent between threads safely
```

```cpp
// C++ unique_lock 이동
std::mutex m;
std::unique_lock<std::mutex> g(m);
std::thread([g = std::move(g)]{}).detach();  // POSIX UB
```

### 시나리오 6: 지역 변수 빌림 캡처

```rust
fn rust_race6() {
    let v = vec![1, 2, 3];
    thread::spawn(|| println!("{:?}", v));
}
```

```
error[E0373]: closure may outlive the current function
```

```cpp
// C++ 동일 — dangling reference UB
```

### 시나리오 7: 동시 쓰기 (Atomic 없이)

```rust
// 컴파일러는 *공유된 가변성*을 차단하므로 이 패턴 자체가 표현 불가
// 즉 "두 스레드가 같은 &mut T를 가진다" = 작성 불가
```

### 시나리오 8: 가시성 누락 (Atomic Ordering)

```rust
// 메모리 가시성도 *타입에* 인코딩
use std::sync::atomic::{AtomicBool, Ordering};

static FLAG: AtomicBool = AtomicBool::new(false);
static mut DATA: i32 = 0;

fn rust_race8_attempt() {
    thread::spawn(|| {
        unsafe { DATA = 42; }
        FLAG.store(true, Ordering::Release);  // ← 메모리 ordering 명시
    });
    thread::spawn(|| {
        if FLAG.load(Ordering::Acquire) {
            unsafe { println!("{}", DATA); }
        }
    });
}
// static mut 접근은 unsafe (Ch5-05에서 더 자세히)
// Ordering::Release/Acquire가 happens-before를 만든다
```

```
Java synchronized는 자동으로 happens-before 부여.
Rust는 Ordering을 *명시*해야 함 — 비용을 정확히 제어.
```

### "데이터 레이스 컴파일 차단"의 다이어그램

```
시점 t0: 작성자가 코드를 만든다
시점 t1: rustc가 분석
         ┌─────────────────────────────────┐
         │ 1. borrow checker               │
         │    aliasing XOR mut 검사        │
         │    (단일 스레드 race도 차단)    │
         ├─────────────────────────────────┤
         │ 2. trait solver                 │
         │    Send/Sync 자동 추론          │
         │    (스레드 경계 race 차단)      │
         └─────────────────────────────────┘
시점 t2: 컴파일 통과 시 → 실행
         ┌─────────────────────────────────┐
         │ 데이터 레이스 없음 (보장)        │
         │                                 │
         │ 단 여전히 가능:                  │
         │  - 데드락                       │
         │  - 논리 race                    │
         │  - livelock                     │
         └─────────────────────────────────┘
```

---

## 💻 실험으로 확인하기

### 실험 1: 각 시나리오를 실제로 거부당해보기

```rust
use std::sync::{Arc, Mutex};
use std::cell::RefCell;
use std::rc::Rc;
use std::thread;

// 1. 동시 가변 빌림
fn ex1() {
    let mut x = 0;
    let r1 = &mut x;
    let r2 = &mut x;  // E0499
    println!("{} {}", r1, r2);
}

// 2. 빌림 + thread::spawn
fn ex2() {
    let v = vec![1, 2, 3];
    let r = &v;
    thread::spawn(move || println!("{:?}", r));  // E0373
}

// 3. Rc spawn
fn ex3() {
    let r = Rc::new(0);
    thread::spawn(move || println!("{}", r));  // E0277
}

// 4. RefCell in Arc
fn ex4() {
    let c = Arc::new(RefCell::new(0));
    let c2 = c.clone();
    thread::spawn(move || *c2.borrow_mut() = 1);  // E0277
}

// 5. Cell &-공유 시도 (Arc 통해)
fn ex5() {
    use std::cell::Cell;
    let c = Arc::new(Cell::new(0));  // E0277 in Arc::new 검증
}

// 6. MutexGuard 이동
fn ex6() {
    let m = Arc::new(Mutex::new(0));
    let g = m.lock().unwrap();
    thread::spawn(move || drop(g));  // E0277
}
```

### 실험 2: 어떻게 고치는가 (After 패턴)

```rust
// 1' Arc<Mutex<T>>
fn ok1() {
    let x = Arc::new(Mutex::new(0));
    let x1 = x.clone(); let x2 = x.clone();
    thread::scope(|s| {
        s.spawn(move || *x1.lock().unwrap() += 1);
        s.spawn(move || *x2.lock().unwrap() += 1);
    });
}

// 2' Arc<Vec<T>> 읽기 + scoped
fn ok2() {
    let v = vec![1, 2, 3];
    thread::scope(|s| {
        s.spawn(|| println!("{:?}", &v));
        s.spawn(|| println!("len={}", v.len()));
    });
}

// 3' Arc 사용
fn ok3() {
    let r = Arc::new(0);
    thread::spawn(move || println!("{}", r));
}

// 4' Mutex로 교체 (RefCell은 단일 스레드 전용)
fn ok4() {
    let c = Arc::new(Mutex::new(0));
    let c2 = c.clone();
    thread::spawn(move || *c2.lock().unwrap() = 1);
}

// 5' Atomic으로
fn ok5() {
    use std::sync::atomic::{AtomicI32, Ordering};
    let c = Arc::new(AtomicI32::new(0));
    let c2 = c.clone();
    thread::spawn(move || c2.fetch_add(1, Ordering::Relaxed));
}
```

### 실험 3: C++로 같은 코드를 짜보고 ThreadSanitizer 검출

```cpp
// uaf.cpp
#include <thread>
#include <vector>
#include <cstdio>

int main() {
    std::vector<int> data{1, 2, 3};
    std::thread t([&]{
        for (int x : data) printf("%d ", x);
    });
    t.detach();   // 함수 종료 시 data 파괴 → dangling
}
```

```bash
$ clang++ -fsanitize=thread,address uaf.cpp -o uaf
$ ./uaf
==12345==ERROR: AddressSanitizer: heap-use-after-free
# ThreadSanitizer: WARNING: data race
```

→ Rust는 같은 코드를 *컴파일조차* 안 시킨다. C++는 sanitizer로 *사후* 검출.

### 실험 4: Rust로 데드락 만들기 (컴파일 통과)

```rust
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::Duration;

fn deadlock_demo() {
    let a = Arc::new(Mutex::new(0));
    let b = Arc::new(Mutex::new(0));
    let (a1, b1) = (a.clone(), b.clone());
    let (a2, b2) = (a.clone(), b.clone());
    
    let t1 = thread::spawn(move || {
        let _ga = a1.lock().unwrap();
        thread::sleep(Duration::from_millis(50));
        let _gb = b1.lock().unwrap();
        println!("t1 done");
    });
    let t2 = thread::spawn(move || {
        let _gb = b2.lock().unwrap();
        thread::sleep(Duration::from_millis(50));
        let _ga = a2.lock().unwrap();
        println!("t2 done");
    });
    t1.join().unwrap();
    t2.join().unwrap();
}
// 컴파일 통과. 영원히 멈춤.
// → Rust도 데드락은 *못* 막는다.
```

---

## 📊 측정

### 컴파일 차단 vs 런타임 검출의 비용 차이

```
방식                      검출 시점       비용
─────────────────────────────────────────────────────────────
Rust 컴파일 차단          코드 작성 단계   0 런타임 비용
ThreadSanitizer (TSan)    실행 중         실행 5~15배 느림, 메모리 5~10배
Java synchronized         실행 중         락 acquisition cost
Go -race                  실행 중         실행 2~20배 느림, 메모리 5~10배
Helgrind (Valgrind)       실행 중         실행 50~100배 느림

→ Rust의 차단은 *비용 0*으로 가장 강한 보장.
```

### "실제로 막아진 버그"의 통계

```
Microsoft Security Response Center:
  CVE의 ~70%가 메모리 안전 버그 (data race 포함)
  Rust 도입 후 메모리 안전 버그 0건 (Azure 일부 서비스)

Google Android:
  Rust 코드의 메모리 안전 취약점: 0건 (2022 기준)
  C++ 코드 동일 영역: 50건

→ "두려움 없는"이 실제 보안에 미친 효과는 측정 가능.
```

### 컴파일러 분석 비용

```
borrow checker:
  단순 함수: 마이크로초
  복잡한 lifetime 추론: 수십 ms

Send/Sync auto-trait 결정:
  대형 generic + lifetime 조합: ~10 ms
  전체 프로젝트 컴파일에서 무시 가능

→ "강한 보장 + 0 런타임 비용"의 대가가 *컴파일 시간*에 일부 반영.
```

---

## 🤔 트레이드오프

```
"두려움 없는 동시성"이 보장하는 것:
  ✅ 데이터 레이스 부재 (한 번 컴파일 통과 시)
  ✅ 메모리 안전성 (use-after-free, double-free)
  ✅ 가시성 (Atomic Ordering이 명시적)
  ✅ 0 런타임 비용

보장하지 않는 것:
  ❌ 데드락 (락 순서 컴파일 인코딩 없음)
  ❌ 논리 race (알고리즘적 정확성)
  ❌ livelock
  ❌ 자원 누수 (Arc 순환 참조 → Weak로 해결)
  ❌ 패닉 안전성 (Mutex 포이즌으로 *알려주는* 정도)

다른 언어 비교:
  Java/Kotlin:
    검출: synchronized 부재 시 컴파일러 경고 없음
    JMM이 모델 제공 → 학습 곡선
    happens-before가 동기화 구문에 자동 부여
    
  C++:
    표준이 data race를 UB로 정의
    컴파일러 검사 없음, TSan 등 도구 필요
    
  Go:
    -race로 사후 검출 (실행 시 2~20배 느림)
    "공유하지 마라" 권고 (강제 아님)
    채널 우선 설계 → Rust mpsc와 유사
    
  Erlang/Elixir:
    공유 메모리 자체가 없음 (모든 통신이 메시지)
    데이터 레이스 *발생 불가* (모델 차이)
    Rust보다 더 강한 격리, 단 액터별 오버헤드

진짜 결론:
  Rust는 "데이터 레이스를 *컴파일 타임에* 제거한 최초의 주류 언어"
  Erlang은 "그 문제를 *모델로* 회피한 언어"
  서로 다른 답.
```

---

## 📌 핵심 정리

```
컴파일러가 차단하는 8가지 시나리오:
  1. 동시 가변 빌림 (E0499)
  2. 가변 + 불변 빌림 동시 (E0502)
  3. Rc를 스레드로 (E0277, !Send)
  4. RefCell을 Arc로 (E0277, !Sync)
  5. Cell의 & 공유 (E0277, !Sync)
  6. MutexGuard 이동 (E0277, !Send)
  7. 지역 변수 빌림 캡처 (E0373)
  8. raw pointer 캡처 (!Send)

C++ 같은 코드의 결과:
  컴파일 통과 + UB (data race가 표준상 UB)
  TSan/ASan으로 사후 검출 가능 (5~15배 느림)

Java 같은 코드의 결과:
  컴파일 통과 + race condition
  JMM이 모델 제공, synchronized 명시 책임

"두려움 없는"의 정확한 범위:
  ✅ data race      ❌ 데드락
  ✅ 메모리 안전성  ❌ 논리 race
  ✅ 가시성         ❌ livelock

Rust의 의미:
  데이터 레이스를 *표현조차 못 하게* 만든 타입 시스템
  0 런타임 비용으로 가장 강한 컴파일 보장
  데드락·논리 race는 여전히 프로그래머 책임

다음 문서 예고:
  Ch5-04 — mpsc 채널, 소유권 이동으로 *공유 없는* 동시성
```

---

## 🤔 생각해볼 문제

**Q1.** Rust가 데드락을 *컴파일러로* 못 막는 이유는 무엇인가? 락 순서를 타입에 인코딩하려면 어떤 추상화가 필요한가? (힌트: lock hierarchy, session types)

**Q2.** C++의 ThreadSanitizer가 *런타임에* 검출하는 data race를 Rust는 *컴파일 타임에* 거부한다. 그런데 Rust도 `unsafe`로 같은 race를 작성할 수 있다. 그 시점에 무엇이 무너지는가?

**Q3.** Erlang/Elixir는 공유 메모리 자체가 없어 data race가 *발생 불가*다. Rust의 Send/Sync 모델과 비교했을 때 어느 쪽이 더 안전한가? 트레이드오프는?

> 💡 **해설**
>
> **Q1.** 데드락 차단을 컴파일러가 못 하는 본질적 이유: (1) 락 순서는 *런타임 흐름*에 따라 결정 — `if condition { lock(a); lock(b); } else { lock(b); lock(a); }` 같은 패턴에선 조건이 런타임 값이라 정적으로 모름. (2) 락 객체가 *제1급 값*으로 함수 사이를 자유롭게 전달 — 어떤 락이 어떤 순서로 잡힐지 함수 시그니처만으로 추적 불가. 락 순서를 인코딩하려면: (a) lock hierarchy — 각 락에 정수 priority 부여, *항상 더 낮은 priority부터* 잡도록 컴파일러 강제. parking_lot의 deadlock detection도 비슷한 아이디어를 런타임에 적용. (b) session types — "lock A → lock B → use → unlock B → unlock A" 시퀀스를 타입에 인코딩, 잘못된 순서면 컴파일 거부. 이 두 접근 모두 *언어 차원의 변경*이 필요하거나 매크로로 큰 boilerplate 동반. 실용적 trade-off에서 Rust는 "데이터 레이스만 차단하고 데드락은 *진단 도구*(parking_lot, no_deadlocks 크레이트)에 맡기는" 선택을 했다.
>
> **Q2.** `unsafe` 안에서 raw pointer로 같은 메모리를 두 스레드에서 동시에 쓰는 코드를 작성하면 — UB가 발생한다. C++와 *완전히 동일*하다. 이 시점에 무너지는 것: (1) **소유권 검증의 안전 약속**. 안전한 API가 내부에 unsafe를 사용할 때 "어떤 호출 시퀀스든 안전" 불변식을 *작성자가* 보증한다. unsafe가 잘못되면 안전한 코드를 통해 UB가 발생. (2) **컴파일러 최적화 가정**. rustc는 "data race 없음"을 가정해 코드 재배치, dead code elimination, register allocation을 최적화. unsafe로 race를 만들면 이 가정이 깨져 *상상치 못한 동작*. (3) **타입 보장의 transitive 신뢰**. Send/Sync는 컴포지셔널 — 한 타입의 unsafe impl Send가 거짓이면 그를 포함한 모든 타입이 거짓. miri는 UB 일부를 검출하지만 모든 race를 잡지는 못함. 결론: Rust의 보장은 "safe 코드에 한정". unsafe를 포함하는 라이브러리는 *수동 증명*의 책임을 진다. 그래서 std::sync, parking_lot 같은 핵심 라이브러리만 unsafe Sync를 *명시*하고 사용자는 그 위에서 안전 코드만 작성한다.
>
> **Q3.** Erlang의 모델: 프로세스(actor) 간 공유 메모리 없음. 모든 통신이 메시지 (값이 *복사*되거나 immutable 참조 — Erlang은 immutable 디폴트). data race가 *모델적으로 발생 불가능*. 안전 측면에서 Erlang이 더 강하다: data race뿐 아니라 *공유 가변 상태 자체*를 못 만든다 → 동시성 모델 학습 곡선이 낮음. 트레이드오프: (1) **성능** — Erlang은 모든 통신이 copy/serialize → 큰 데이터에 비효율. Rust Arc<T>는 포인터 하나 공유 → 0 copy. (2) **표현력** — 공유 캐시, 공유 자료구조(같은 HashMap을 여러 스레드에서 읽기 등)가 Erlang에선 actor 패턴으로 우회 필요. Rust는 직접 가능. (3) **레이턴시** — Erlang 메시지는 mailbox 큐 → 마이크로초 단위 지연. Rust atomic은 나노초. (4) **격리** — Erlang은 프로세스가 죽어도 다른 프로세스 영향 없음 (supervisor 트리). Rust는 panic이 전파될 수 있음. 결론: 안전성의 *종류*가 다르다. Erlang은 "공유를 없애 안전", Rust는 "공유를 정밀하게 제어해 안전". 시스템 프로그래밍·고성능 영역은 Rust, 신뢰성·내고장 영역(WhatsApp, RabbitMQ)은 Erlang.

---

<div align="center">

**[⬅️ 이전: Send와 Sync](./02-send-and-sync.md)** | **[다음: 메시지 패싱 ➡️](./04-message-passing.md)**

</div>

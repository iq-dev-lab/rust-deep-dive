# 스레드와 데이터 공유 — 소유권이 데이터 레이스를 표현 불가능하게 만든다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `thread::spawn`의 클로저 시그니처는 왜 `'static + Send`를 요구하는가?
- `move` 키워드가 없으면 컴파일러는 정확히 *어떤* 데이터 레이스를 의심하는가?
- C++의 `std::thread`로 동일한 코드를 짜면 어떤 UB가 발생하는가?
- 같은 변수를 두 스레드에 공유하려면 왜 `Arc`로 감싸야 하는가?
- Java에서 "객체를 두 스레드에 그냥 넘기는" 것과 Rust의 차이는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 두 스레드가 같은 메모리를 만진다는 것의 의미

```
// 의사 코드 — 어떤 언어든 본질은 같다
counter = 0
thread A: counter = counter + 1  // 읽기 → 1 더하기 → 쓰기
thread B: counter = counter + 1  // 읽기 → 1 더하기 → 쓰기

기대 결과: 2
실제 결과: 1, 2 둘 다 가능

원인:
  CPU는 read-modify-write를 원자적으로 수행하지 않는다
  A의 "읽기"와 "쓰기" 사이에 B가 끼어들 수 있다
  → 데이터 레이스(data race)
```

### 각 언어가 이 문제를 다루는 방식

```
C/C++ — "프로그래머가 알아서 해라"
  std::thread t([&]{ counter++; });
  컴파일 통과. 실행 시 undefined behavior.
  최적화기가 "이 변수는 한 스레드만 만진다"고 가정 가능
  → 결과는 1, 2, 심지어 메모리 손상까지

Java — "런타임이 보호한다. 단 명시적으로 동기화하라"
  synchronized(this) { counter++; }
  잊으면 race condition. 컴파일은 통과.
  Memory Model이 "동기화 없으면 가시성 보장 안 함"이라고 규정.

Go — "공유하지 말고 채널로 통신하라" (그러나 강제는 아님)
  go func() { counter++ }()
  컴파일 통과. -race 플래그로 런타임 검출.

Rust — "공유 가변성은 컴파일이 안 된다"
  thread::spawn(|| { counter += 1; });
  → error[E0373]: closure may outlive the current function
  → error[E0277]: `&mut i32` cannot be sent between threads safely
  데이터 레이스를 *표현*조차 못 함.
```

### Rust 설계 의도

Rust는 동시성을 위한 *별도의 규칙*을 만들지 않았다. 단일 스레드에서 이미 강제되는 `aliasing XOR mutability` 규칙이 자동으로 데이터 레이스를 막는다. `Send`와 `Sync` 두 마커 트레이트가 스레드 경계까지 그 규칙을 확장한다.

→ **"두려움 없는 동시성"은 슬로건이 아니라 타입 시스템의 결과다.**

---

## 😱 잘못된 이해

### Before: thread::spawn에 그냥 변수를 캡처하면 된다

```rust
// ❌ 컴파일 안 됨
use std::thread;

fn wrong1() {
    let data = vec![1, 2, 3];
    thread::spawn(|| {
        println!("{:?}", data);  // 캡처
    });
    // data가 여기서 drop될 수도 있음
}
```

```
error[E0373]: closure may outlive the current function, but it borrows `data`,
              which is owned by the current function
   |
   |     thread::spawn(|| {
   |                   ^^ may outlive borrowed value `data`
   |         println!("{:?}", data);
   |                          ---- `data` is borrowed here
   |
help: to force the closure to take ownership of `data`, use the `move` keyword
   |
   |     thread::spawn(move || {
   |                   ++++
```

```rust
// ✅ 실제: move 키워드로 소유권을 클로저로 옮긴다
fn ok1() {
    let data = vec![1, 2, 3];
    thread::spawn(move || {
        println!("{:?}", data);  // data의 소유권이 클로저로 이동
    });
    // 여기서 data를 더 못 씀 — 이미 이동됨
}
```

### Before: move만 붙이면 두 스레드가 같은 변수를 본다

```rust
// ❌ 컴파일 안 됨
fn wrong2() {
    let data = vec![1, 2, 3];
    thread::spawn(move || println!("A: {:?}", data));
    thread::spawn(move || println!("B: {:?}", data));  // ← 이미 이동된 값
}
```

```
error[E0382]: use of moved value: `data`
   |
   |     let data = vec![1, 2, 3];
   |         ---- move occurs because `data` has type `Vec<i32>`
   |     thread::spawn(move || println!("A: {:?}", data));
   |                   ------- ---- variable moved due to use in closure
   |     thread::spawn(move || println!("B: {:?}", data));
   |                   ^^^^^^^ ---- use occurs due to use in closure
   |                   |
   |                   value used here after move
```

→ 소유권은 단 하나다. *진짜로* 공유하려면 `Arc`(원자적 참조 카운팅)를 명시해야 한다.

### Before: Rc로 공유하면 된다

```rust
// ❌ 컴파일 안 됨
use std::rc::Rc;

fn wrong3() {
    let data = Rc::new(vec![1, 2, 3]);
    let cloned = data.clone();
    thread::spawn(move || println!("{:?}", cloned));
}
```

```
error[E0277]: `Rc<Vec<i32>>` cannot be sent between threads safely
   |
   |     thread::spawn(move || println!("{:?}", cloned));
   |     ^^^^^^^^^^^^^ `Rc<Vec<i32>>` cannot be sent between threads safely
   |
   = help: within `[closure@...]`, the trait `Send` is not implemented for
           `Rc<Vec<i32>>`
note: required because it appears within the type `[closure@...]`
note: required by a bound in `spawn`
   |
   | pub fn spawn<F, T>(f: F) -> JoinHandle<T>
   |        ----- required by a bound in this
   | where F: FnOnce() -> T + Send + 'static,
   |                          ^^^^ required by this bound in `spawn`
```

→ `Rc`의 카운터는 원자적이지 않다. 두 스레드가 동시에 증감하면 카운터가 손상되어 use-after-free가 발생한다. *컴파일러가 그 사실을 안다.*

---

## ✨ 올바른 이해와 패턴

### After: thread::spawn의 시그니처를 그대로 읽는다

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

```
F: FnOnce()       클로저
F: Send           스레드 경계를 넘을 수 있어야 함 → 캡처된 모든 것이 Send
F: 'static        함수가 끝나도 살아남아야 함 → 빌림이 아니라 소유권
T: Send + 'static 반환값도 마찬가지

→ 이 세 줄이 모든 데이터 레이스 패턴을 사전 차단한다.
```

### After: 진짜 공유는 Arc로 명시한다

```rust
use std::sync::Arc;
use std::thread;

fn shared_readonly() {
    let data = Arc::new(vec![1, 2, 3]);
    let mut handles = vec![];
    for i in 0..3 {
        let d = Arc::clone(&data);  // 카운터만 증가, 데이터 공유
        handles.push(thread::spawn(move || {
            println!("thread {i}: {:?}", d);
        }));
    }
    for h in handles { h.join().unwrap(); }
}
```

### After: 가변 공유는 Arc<Mutex<T>>로 명시한다

```rust
use std::sync::{Arc, Mutex};

fn shared_mutable() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    for _ in 0..10 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            *c.lock().unwrap() += 1;
        }));
    }
    for h in handles { h.join().unwrap(); }
    println!("{}", *counter.lock().unwrap());  // 항상 10
}
```

→ 한 번 컴파일이 되면, 데이터 레이스는 *없다*. Rust의 약속은 여기까지다(데드락은 별개).

---

## 🔬 내부 동작 원리 — move 클로저의 변환과 'static 제약

### 클로저는 익명 구조체다

```rust
let data = vec![1, 2, 3];
thread::spawn(move || println!("{:?}", data));
```

컴파일러가 생성하는 것(개념적 코드):

```rust
struct Closure_42 {
    data: Vec<i32>,  // 캡처된 변수 — 소유권 이동됨
}
impl FnOnce<()> for Closure_42 {
    type Output = ();
    fn call_once(self, _: ()) {
        println!("{:?}", self.data);
    }
}

// 자동 트레이트 구현(auto trait)
// Vec<i32>: Send이므로 → Closure_42: Send 자동 파생
// Vec<i32>: 'static이므로 → Closure_42: 'static 자동 파생
```

### move가 없으면 클로저는 참조를 들고 있다

```rust
let data = vec![1, 2, 3];
thread::spawn(|| println!("{:?}", data));
//            ^^^ move 없음 → 참조 캡처
```

```rust
struct Closure_43<'a> {
    data: &'a Vec<i32>,  // 참조 — 라이프타임이 있음
}
```

→ `'a`는 함수 스코프 라이프타임. `'static`이 아님. → `'static` 바운드 실패 → 컴파일 거부.

### 'static의 의미

```
'static = "이 값은 프로그램 전체 라이프타임 동안 유효"

소유권을 가진 값(Vec<i32>, String 등)은 자동으로 'static이다
  → "이 클로저가 가진 데이터는 이 클로저가 살아있는 한 살아있다"

참조 &'a T는 'a가 'static이 아닌 한 'static이 아니다
  → "함수 스코프의 지역 변수를 가리키는 참조"는 함수가 끝나면 dangling
  → 스레드가 그때까지 끝났다는 보장이 없음
  → 컴파일러는 *증명 불가*하므로 거부
```

### 같은 코드의 C++ — 컴파일 통과, UB 발생

```cpp
#include <thread>
#include <vector>

void cpp_uaf() {
    std::vector<int> data{1, 2, 3};
    std::thread t([&]{
        for (int x : data) printf("%d ", x);
    });
    // 함수가 끝나면 data가 파괴됨
    // t.detach()를 호출하지 않아 destructor에서 std::terminate
    // 하지만 t.detach()를 하면 → dangling pointer → UB
    t.detach();
}
// 동작 가능:
//   1. 우연히 출력됨 (메모리가 아직 안 덮였음)
//   2. 가비지 출력
//   3. SIGSEGV
//   4. 보안 취약점
```

→ C++ 표준은 `std::thread`가 외부 변수를 캡처할 때 *수명을 보장하라*고 명시한다. 컴파일러는 검증하지 않는다.

### 같은 코드의 Java — 컴파일 통과, race condition

```java
// Java
class Counter {
    int value = 0;
}

void javaRace() {
    Counter c = new Counter();
    Thread t1 = new Thread(() -> { for (int i = 0; i < 1000; i++) c.value++; });
    Thread t2 = new Thread(() -> { for (int i = 0; i < 1000; i++) c.value++; });
    t1.start(); t2.start();
    t1.join(); t2.join();
    System.out.println(c.value);  // 거의 2000이 아닌 값
}
```

→ Java는 `c`가 두 스레드에 공유되는 것을 *허용*한다. `synchronized` 또는 `volatile`을 명시해야 안전. JMM(Java Memory Model)이 가시성을 규정하지만 *데이터 레이스 자체*는 막지 않는다.

### Send와 'static의 조합이 만드는 그림

```
┌────────────────────────────────────────────────────────────┐
│  thread::spawn(f) 호출 시점                                │
│                                                            │
│  컴파일러 질문 1: f가 가진 모든 것이 Send인가?              │
│   → Vec<i32>, String, Arc<T>: 예                          │
│   → Rc<T>, &mut T (공유 시), MutexGuard: 아니오            │
│   답이 "예"여야만 통과                                      │
│                                                            │
│  컴파일러 질문 2: f가 가진 모든 것이 'static인가?           │
│   → 소유된 값: 예                                          │
│   → 지역 변수 참조 &'a T (a < 'static): 아니오             │
│   답이 "예"여야만 통과                                      │
│                                                            │
│  두 질문 모두 통과 → 데이터 레이스 시나리오 자체가         │
│  *타입 수준에서* 표현 불가                                 │
└────────────────────────────────────────────────────────────┘
```

---

## 💻 실험으로 확인하기

### 실험 1: 거부되는 코드 5종 세트

```rust
use std::thread;

// 1. 참조 캡처 — 'static 위반
fn ex1() {
    let s = String::from("hi");
    thread::spawn(|| println!("{s}"));  // E0373
}

// 2. 두 번 이동 — E0382
fn ex2() {
    let v = vec![1];
    thread::spawn(move || println!("{:?}", v));
    thread::spawn(move || println!("{:?}", v));  // E0382
}

// 3. Rc — Send 아님
fn ex3() {
    use std::rc::Rc;
    let r = Rc::new(0);
    thread::spawn(move || println!("{}", r));  // E0277
}

// 4. RefCell — Sync 아님
fn ex4() {
    use std::cell::RefCell;
    use std::sync::Arc;
    let c = Arc::new(RefCell::new(0));
    let c2 = c.clone();
    thread::spawn(move || *c2.borrow_mut() = 1);  // E0277
}

// 5. 가변 빌림 — 동시 가변 접근 시 거부
fn ex5() {
    let mut v = vec![1, 2, 3];
    let r = &mut v;
    thread::spawn(move || { r.push(4); });  // E0521 또는 lifetime 오류
}
```

각 에러를 `rustc --explain E0xxx`로 확인하라.

### 실험 2: 통과하는 코드들

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn pattern_arc_readonly() {
    let data = Arc::new(vec![1, 2, 3, 4, 5]);
    let h: Vec<_> = (0..4).map(|i| {
        let d = Arc::clone(&data);
        thread::spawn(move || d.iter().sum::<i32>() + i)
    }).collect();
    let sum: i32 = h.into_iter().map(|h| h.join().unwrap()).sum();
    println!("{sum}");
}

fn pattern_arc_mutex() {
    let buf = Arc::new(Mutex::new(Vec::new()));
    let mut hs = vec![];
    for i in 0..8 {
        let b = Arc::clone(&buf);
        hs.push(thread::spawn(move || b.lock().unwrap().push(i)));
    }
    for h in hs { h.join().unwrap(); }
    let mut v = buf.lock().unwrap().clone();
    v.sort();
    println!("{:?}", v);  // [0,1,2,3,4,5,6,7]
}

fn pattern_scoped_borrow() {
    // scoped thread — 지역 변수 빌림 가능 (스코프 종료까지 join 보장)
    let data = vec![1, 2, 3];
    thread::scope(|s| {
        s.spawn(|| println!("{:?}", &data));   // 빌림 OK
        s.spawn(|| println!("len={}", data.len()));
    });
}
```

### 실험 3: C++와 같은 시나리오 재현 시도

```rust
fn try_uaf() {
    let v = vec![1, 2, 3];
    let h = thread::spawn(|| println!("{:?}", v));
    drop(v);  // ← 이전에 했던 시도
    h.join().unwrap();
}
// 결과: 컴파일 안 됨
// E0373 → move 키워드 권장
// move를 붙이면 drop(v)에서 E0382
// → use-after-free 시나리오가 표현되지 않음
```

---

## 📊 측정

### thread::spawn의 비용 (Apple M1, Rust 1.78)

```
operation                             time
─────────────────────────────────────────────
thread::spawn (빈 클로저)              ~50–100 μs   (OS 스레드 생성)
clone(&Arc<T>)                       ~5–10 ns      (원자적 카운터 증가)
Arc<Mutex<T>>::lock()                ~30 ns        (uncontended)
Arc<Mutex<T>>::lock() under load     수백 ns ~ μs  (경합 시)
Channel send/recv                    ~100 ns       (Crossbeam mpsc)

스레드 생성 자체는 무겁다. 풀(rayon, threadpool)을 쓰는 이유.
```

### move 클로저 캡처의 메모리

```rust
// 클로저는 캡처한 값을 통째로 가진다(이동).
let v = vec![1u8; 1_000_000];  // 1MB
let closure = move || println!("{}", v.len());
// closure 크기 ≈ size_of::<Vec<u8>>() = 24 bytes (포인터+len+cap)
// 단 Vec이 가리키는 힙 1MB는 그대로
```

→ 클로저 자체는 작고, 실제 데이터는 힙에 있는 그대로.

### 스레드별 메모리 (Linux)

```
스레드 1개:
  스택: 8 MB 가상 메모리 예약 (기본)
  실제 사용: 수 KB ~ 수십 KB
  TCB(Task Control Block): ~수 KB

만 개 스레드: 약 80 GB 가상 메모리 (실제 사용은 훨씬 적음)
→ 그래서 동시 수가 큰 워크로드는 async/await로 (Ch6)
```

---

## 🤔 트레이드오프

```
Rust thread::spawn의 강점:
  ✅ 데이터 레이스 컴파일 타임 차단
  ✅ 'static + Send 두 조건만 충족하면 어떤 클로저든 OK
  ✅ scoped thread로 지역 빌림도 가능 (1.63부터)
  ✅ JoinHandle::join()으로 반환값 회수
  ✅ panic이 스레드 경계에서 격리됨

비교:
  C++:
    ✓ 직접적, 빠름
    ✗ UAF/dangling 컴파일러 검증 없음
    ✗ 동기화 누락 시 UB
  Java:
    ✓ 모든 객체가 공유 가능 (단순함)
    ✓ synchronized로 동기화 표현
    ✗ 데이터 레이스 *컴파일* 차단 없음 → 런타임 버그
    ✗ JMM 학습 필요
  Go:
    ✓ goroutine이 더 가볍다 (수십 KB 스택)
    ✓ -race 도구로 런타임 검출
    ✗ 데이터 레이스 컴파일 차단 없음
    ✗ "공유하지 마라"는 권고일 뿐 강제 아님

Rust의 단점:
  ✗ 학습 곡선 — Send/Sync 트레이트, move 이해 필요
  ✗ 다소 verbose — Arc::clone, Mutex::lock 명시
  ✗ 스레드 자체는 여전히 무거움 (OS 자원)
  ✗ 데드락은 막지 못함 (잠금 순서는 타입에 인코딩 안 됨)
```

---

## 📌 핵심 정리

```
thread::spawn의 시그니처:
  F: FnOnce() -> T + Send + 'static
  └─ 캡처된 모든 것이 Send + 'static이어야 함
  └─ 데이터 레이스 시나리오를 *타입 수준*에서 차단

move 클로저:
  소유권을 클로저에 이동 → 'static 만족
  move 없으면 참조 캡처 → 함수 스코프 라이프타임 → 거부

진짜 공유의 두 도구:
  Arc<T>          : 읽기 전용 공유 (원자적 카운터)
  Arc<Mutex<T>>   : 읽기/쓰기 공유 (락으로 직렬화)
  Rc, RefCell     : 단일 스레드 전용 — Send/Sync 아님

다른 언어와의 차이:
  C++: 검증 없음 → UB 가능
  Java: 동기화 명시 책임 → 누락 시 race
  Go: -race로 런타임 검출 → 빌드 차단 아님
  Rust: 컴파일 차단 → 한 번 통과하면 데이터 레이스 없음 (보장)

다음 문서 예고:
  Ch5-02 — Send와 Sync 자동 트레이트의 메커니즘
  Ch5-03 — 데이터 레이스 시나리오를 코드로
```

---

## 🤔 생각해볼 문제

**Q1.** `thread::spawn(move || { let s = String::from("hi"); s })`의 반환 타입은 무엇이며, 왜 `T: Send + 'static`이 필요한가? 만약 `T = &str`이라면 어떻게 되는가?

**Q2.** `Arc<T>`는 `Rc<T>`와 무엇이 다른가? `Rc`의 카운터를 두 스레드가 동시에 증감하면 *정확히* 어떤 일이 벌어지는가? 그 결과가 안전성에 어떤 영향을 주는가?

**Q3.** Java에서 `final` 키워드만으로 객체를 공유 가능하게 만들 수 있다. Rust의 `Arc<T>`와 무엇이 동일하고 무엇이 다른가?

> 💡 **해설**
>
> **Q1.** 반환 타입은 `JoinHandle<String>`이다. `join().unwrap()`이 `String`을 돌려준다. `T: Send`인 이유: 반환값은 spawn된 스레드에서 main 스레드로 *건너온다*. 스레드 경계를 넘어가는 모든 값은 Send여야 한다. `T: 'static`인 이유: JoinHandle은 함수 끝나서도 살아있을 수 있고, 그 안에 담긴 T도 함께 살아야 한다. `T = &str`이면 *원래* `&'static str`만 가능하다. 예: `thread::spawn(|| "literal").join() // OK`, 그러나 `let s = String::from("x"); thread::spawn(|| s.as_str())`는 거부 — 지역 String의 빌림이 'static이 아니므로. → 클로저가 반환하는 참조의 라이프타임이 'static까지 살아남는 경우에만 허용.
>
> **Q2.** `Rc`는 비원자 카운터(`usize`), `Arc`는 원자 카운터(`AtomicUsize`). `Rc::clone`은 `count += 1`을 비원자 instruction으로 수행 — read-modify-write 사이에 다른 스레드가 끼어들 수 있다. 결과: 카운터가 실제 참조 개수보다 *작아질 수* 있다. 그러면 마지막 Rc가 drop될 때 카운터가 0이 되지 않아 메모리 누수 → 안전하지만 비효율, 또는 카운터가 *너무 일찍* 0이 되어 use-after-free → unsafe. Rust는 둘 다 막기 위해 `Rc: !Send`로 표시. `Arc::clone`은 `fetch_add(1, Relaxed)`로 원자적이라 같은 시나리오가 안전. 대가: 캐시 라인 atomically writable에 락(또는 LL/SC)이 필요 → Arc clone이 Rc clone보다 ~10배 느림. 그래서 *진짜 공유가 필요할 때만* Arc.
>
> **Q3.** Java의 `final` 필드는 *생성자 이후 변경 불가*이고 JMM이 "final 필드의 초기값은 publication 시점에 모든 스레드에 보임"을 보장한다. 비슷한 점: 참조를 여러 스레드에 안전하게 건넬 수 있다. 다른 점: (1) Java의 final은 *참조*가 변경 불가일 뿐 객체 자체는 여전히 가변 가능 — 내부 필드를 두 스레드가 race할 수 있다. Rust의 Arc는 보통 *불변* 데이터를 감싼다(내부 가변성을 원하면 Arc<Mutex<T>>). (2) Java는 GC가 메모리를 회수하므로 "마지막 참조"를 추적할 필요 없다. Arc는 카운터로 추적하고 0이 되는 순간 deterministic 해제. (3) Java의 final 필드는 컴파일러가 동기화 보장(happens-before)을 자동 부여하지만 *재할당 가능한 필드를 통해 공유*하면 보장이 사라진다. Rust는 타입 시스템이 "어떤 객체가 어느 스레드에 보이나"를 정적으로 추적한다. 요약: Java final ≒ Rust Arc<불변 T>는 의도는 같지만 보증의 *깊이*가 다르다.

---

<div align="center">

**[⬅️ 이전: 스마트 포인터 조합](../smart-pointers-and-interior-mutability/06-combinations.md)** | **[다음: Send와 Sync ➡️](./02-send-and-sync.md)**

</div>

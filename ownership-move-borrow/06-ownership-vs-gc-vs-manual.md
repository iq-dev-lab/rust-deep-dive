# 소유권 vs GC vs 수동 — 같은 문제를 세 모델이 푸는 방식

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- C++ 수동 관리, Java GC, Rust 소유권 — *왜* 세 가지 답이 공존하는가?
- 같은 코드(use-after-free, double-free, leak)를 세 언어가 *어떻게 다르게* 처리하는가?
- "런타임 비용이 0"이라는 Rust의 주장은 *어디까지* 사실인가? 정말 다른 모델보다 빠른가?
- 메모리 안전성과 자원 안전성을 *분리*해서 봐야 하는 이유는?
- 어떤 워크로드에서 GC가 더 나은가? 어떤 워크로드에서 수동이 더 나은가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 프로그램은 "누가 언제 자원을 해제할 것인가"를 답해야 한다

```
프로그램이 자원을 다루는 패턴:
  1. 자원 획득     (malloc, fopen, lock)
  2. 사용
  3. 해제           (free, fclose, unlock)
  4. 더 이상 접근 안 함

이 사이클의 *모든 자리에* 버그가 가능:
  - 1 직후 해제 안 함        → 누수
  - 3 후에 또 3                → 이중 해제
  - 3 후에 2                  → use-after-free
  - 2의 진행 중 다른 곳에서 3  → 데이터 레이스 (멀티스레드)
  - 다른 스코프가 그 자원에 도달 → dangling pointer

세 가지 역사적 답:
  C/C++ 수동       — 프로그래머가 *모든 책임*을 진다
  Java/Go GC       — 런타임이 메모리만 추적, 나머지는 인간
  Rust 소유권       — 타입 시스템이 *컴파일 타임에* 책임을 추적
```

### 세 모델의 위치

```
                   안전성     성능       표현력 (사이클 등)
   C++ 수동         낮음       높음       높음
   Java GC          높음        중간       높음
   Rust 소유권      높음        높음        중간 (사이클 어렵음)

세 모델은 다른 트레이드오프 점에서 서로 다른 답을 한다.
"Rust가 무조건 답"은 마케팅이고, 실제로는 도메인에 따라 다르다.
```

---

## 😱 잘못된 이해

### Before: "Rust는 GC가 없는데 어떻게 안전한가" = 마법

```rust
// ❌ 잘못된 이해
// "Rust는 뭔가 마법 같은 기술로 GC 없이 안전을 만든다"

// ✅ 실제:
// 마법은 없다. Rust는 *런타임에 일어날 일을 컴파일 타임에 증명*한다.
// 증명할 수 없는 코드는 *거절*한다.
// 그래서 "안전하지만 표현 못 하는 패턴"이 있다 (그래프, 자기참조).
// GC는 *런타임에 추적*하므로 모든 패턴이 표현 가능하다 — 대신 비용을 낸다.
// 수동은 *추적 안 함*. 안전은 인간의 책임 — 대신 통제 최대.
```

### Before: "GC는 느리다, Rust는 빠르다"

```rust
// ❌ 잘못된 이해
// "GC = 느림, Rust = 빠름"

// ✅ 실제:
// 처리량(throughput)에서는 GC 언어가 잘 튜닝되면 C/Rust에 근접 가능.
// 응답성(latency)에서는 STW가 있는 GC가 보통 불리.
// 메모리 풋프린트에서는 Rust가 거의 항상 작음.
// 단기 할당이 많은 워크로드에서는 G1 GC가 malloc/free보다 빠를 수도 있다.
// "느리다"는 어느 축에서 보느냐가 결정한다.
```

### Before: "C++ 11 이후 스마트 포인터 쓰면 Rust랑 같다"

```cpp
// ❌ 잘못된 이해
// std::unique_ptr / std::shared_ptr 쓰면 안전하다

// ✅ 실제:
// C++ 스마트 포인터는 *권유*다. 원시 포인터로 우회 가능.
//   unique_ptr<int> p(new int);
//   int* raw = p.get();          // 우회 가능
//   delete raw;                   // p가 다시 delete → 이중해제
// Rust는 *언어 차원*에서 이런 우회를 unsafe로 격리.
// 또 C++ shared_ptr은 사이클을 weak_ptr로 끊어야 — Rust와 동일 문제.
// "스마트 포인터로 Rust 흉내"는 가능, 단 강제력 차이가 본질.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 모델은 "추적의 위치"가 다르다

```
C++ 수동:
  추적 위치: 프로그래머의 머릿속
  비용     : 0 (런타임), 인간 노력 (개발 시간 + 버그)
  안전성   : 인간이 정확할 때만 안전

GC:
  추적 위치: 런타임 (mark-and-sweep, 세대별 등)
  비용     : 메모리 ~ 2배, CPU ~ 5-30% (워크로드 의존), STW pause
  안전성   : 메모리에 대해 안전, 비메모리 자원은 별도 해결 필요

Rust 소유권:
  추적 위치: 컴파일 타임 (빌림 검사기)
  비용     : 컴파일 시간 증가, 런타임 0
  안전성   : 메모리·자원 모두 안전, 단 표현 불가능한 패턴 존재
```

### After: 같은 문제, 세 가지 해결

| 문제 | C++ | Java | Rust |
|------|-----|------|------|
| Use-after-free | UB (실행) | 불가능 | 컴파일 에러 (E0382/E0597) |
| Double-free | UB (보통 crash) | 불가능 | 컴파일 에러 (E0382) |
| Dangling pointer | UB | 불가능 | 컴파일 에러 (E0597) |
| Leak (단순) | 가능 (free 누락) | 불가능 (GC 수집) | 가능 (단 일반적 패턴에선 차단) |
| Leak (사이클) | 가능 (shared_ptr) | 불가능 (GC 추적) | 가능 (Rc 사이클) |
| 데이터 레이스 | UB | 가능 (runtime 검출 어려움) | 컴파일 에러 |
| 파일 누수 | 가능 (수동 close) | 가능 (try-with-resources 사용 시만 안전) | 불가능 (Drop) |
| 락 누수 | 가능 (수동 unlock) | 가능 (finally 사용 시만 안전) | 불가능 (MutexGuard Drop) |

---

## 🔬 내부 동작 원리 — 세 모델의 메커니즘 비교

### 1. Use-after-free

```cpp
// C++
int* f() {
    int x = 42;
    return &x;       // x는 스택, 함수 종료 시 사라짐
}
int main() {
    int* p = f();
    std::cout << *p;  // UB — 운 좋으면 42, 운 나쁘면 다른 값/crash
}
```
컴파일러는 보통 경고만 (Clang/GCC -Wall). 실행 시점에 UB.

```java
// Java
Object f() {
    Object x = new Object();
    return x;       // GC가 x를 추적 — 호출자가 참조하는 동안 살아 있음
}
void main() {
    Object p = f();
    System.out.println(p);  // 안전
}
```
GC가 마지막 참조 시점을 추적. dangling 자체가 불가능.

```rust
// Rust
fn f() -> &i32 {
    let x = 42;
    &x       // ❌ E0597 — x는 함수 종료 시 죽음
}
```
컴파일 에러:
```
error[E0106]: missing lifetime specifier
   ... or:
error[E0515]: cannot return reference to local variable `x`
```

→ 같은 종류의 버그가 세 언어에서 *세 가지 다른 시점*에 잡힌다: UB(실행), 자동 처리(GC), 컴파일(Rust).

### 2. Double-free

```cpp
// C++
int* p = new int(5);
delete p;
delete p;   // UB, 보통 immediate crash 또는 heap corruption
```

```java
// Java — 표현 자체가 안 됨 (delete가 없다)
Integer p = 5;
// p = null; → GC가 메모리 정리, 그러나 명시적 delete는 없음
```

```rust
// Rust
let s = String::from("a");
let t = s;
drop(t);
drop(s);     // ❌ E0382 — s는 t로 move됨
```

### 3. Leak (단순)

```cpp
// C++ — free 누락 (가장 흔한 버그)
void f() {
    char* buf = (char*)malloc(1024);
    if (some_condition) return;   // ❌ buf 누수
    free(buf);
}
```

```java
// Java — 메모리는 GC. 그러나 비메모리 자원은?
void f() throws IOException {
    FileInputStream fis = new FileInputStream("x");
    // ... 예외 발생 시 fis.close() 안 부름 → FD 누수
}
// 해결: try-with-resources, 단 *쓰기를 잊으면 누수*
```

```rust
// Rust — 함수 본문 어디서 return해도 Drop이 호출됨
fn f() {
    let buf = vec![0u8; 1024];
    if some_condition() { return; }  // buf의 Drop이 자동 호출
    // 누수 없음
}
```

→ Rust는 모든 경로(early return, panic 등)에서 Drop이 호출되도록 컴파일러가 보장.

### 4. Leak (사이클)

```cpp
// C++
auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->prev = a;    // 사이클 — shared_ptr 카운트가 0이 안 됨 → 누수
// 해결: prev를 weak_ptr로
```

```java
// Java — GC가 처리
Node a = new Node();
Node b = new Node();
a.next = b;
b.prev = a;
a = null; b = null;
// 외부 참조 0 → 도달 불가 → GC가 사이클 수집
// 누수 없음
```

```rust
// Rust — C++과 같은 문제, 같은 해결
use std::rc::{Rc, Weak};
let a = Rc::new(Node { ... });
let b = Rc::new(Node { ... });
a.next = Some(Rc::clone(&b));
b.prev = Some(Rc::clone(&a));   // 사이클 — 누수
// 해결: prev를 Weak로
```

→ 사이클 추적이 가능한 GC가 이 케이스에서는 더 단순. 다만 Rust도 누수가 메모리 안전을 깨지는 않는다.

### 5. 데이터 레이스

```cpp
// C++
std::vector<int> v;
std::thread t1([&]{ v.push_back(1); });
std::thread t2([&]{ v.push_back(2); });
// UB — 컴파일 통과, 실행 중 충돌 또는 silent corruption
```

```java
// Java
List<Integer> v = new ArrayList<>();
new Thread(() -> v.add(1)).start();
new Thread(() -> v.add(2)).start();
// 컴파일 통과. 런타임에 ArrayList 손상 가능 (검출 어려움)
// 해결: synchronized 또는 ConcurrentList
```

```rust
// Rust
let mut v = vec![];
let h1 = thread::spawn(|| v.push(1));   // ❌ closure may outlive...
let h2 = thread::spawn(|| v.push(2));   // 컴파일 거부
// 해결: Arc<Mutex<Vec<i32>>>
```

ASCII로 본 모델 비교:
```
                컴파일 통과?    실행 시 안전?    GC 비용?
  C++ 수동        ✓             ❌ (인간 책임)    0
  Java GC         ✓             ✓                있음
  Rust 소유권      ❌ → 통과 시 ✓                 0
```

---

## 💻 실험으로 확인하기

### 실험 1: 단순 누수 비교 — 10만 개 객체 생성/해제

```cpp
// C++
void bench() {
    for (int i = 0; i < 100000; i++) {
        char* p = (char*)malloc(1024);
        p[0] = i;
        if (i % 10 == 0) continue;   // 10%는 free 안 함 → 누수
        free(p);
    }
    // 10000 × 1024 = 10MB 누수
}
```
관측: heap 점유 +10MB, valgrind로 검출.

```java
void bench() {
    for (int i = 0; i < 100000; i++) {
        byte[] p = new byte[1024];
        p[0] = (byte)i;
        // 참조를 안 잡으면 다음 반복에서 GC 가능
    }
    System.gc();   // GC 트리거
}
```
관측: 누수 없음. GC가 도달 불가 객체를 모두 수집.

```rust
fn bench() {
    for i in 0..100_000 {
        let mut p = vec![0u8; 1024];
        p[0] = (i % 256) as u8;
        // 반복 끝에서 p가 자동 drop
    }
}
```
관측: 누수 없음. *명시적인 free 호출 없이도* 안전.

### 실험 2: 사이클 자료구조

```cpp
// C++ shared_ptr 사이클
struct Node {
    std::shared_ptr<Node> next;
    ~Node() { std::cout << "drop\n"; }
};

void bench() {
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b;
    b->next = a;
}
// 출력: (없음) — 누수
```

```java
class Node { Node next; protected void finalize() { System.out.println("drop"); } }

void bench() {
    Node a = new Node();
    Node b = new Node();
    a.next = b;
    b.next = a;
}
System.gc();
// 출력: drop / drop (또는 비결정적이지만 *언젠가* 호출됨)
```

```rust
// Rust — C++과 같은 결과
use std::rc::Rc;
use std::cell::RefCell;
struct Node { next: RefCell<Option<Rc<Node>>> }
impl Drop for Node { fn drop(&mut self) { println!("drop"); } }

fn bench() {
    let a = Rc::new(Node { next: RefCell::new(None) });
    let b = Rc::new(Node { next: RefCell::new(None) });
    *a.next.borrow_mut() = Some(Rc::clone(&b));
    *b.next.borrow_mut() = Some(Rc::clone(&a));
}
// 출력: (없음) — 누수
// Weak로 해결: 출력 "drop\ndrop"
```

### 실험 3: 파일 핸들 누수

```cpp
// C++
void f() {
    FILE* fp = fopen("/tmp/x", "r");
    if (something_bad()) return;  // ❌ fclose 안 부름
    fclose(fp);
}
```

```java
// Java
void f() throws IOException {
    FileInputStream fis = new FileInputStream("/tmp/x");
    if (something_bad()) return;  // ❌ close 안 부름
    fis.close();
}
// 해결: try-with-resources 사용 시만 안전
```

```rust
fn f() -> std::io::Result<()> {
    let fp = std::fs::File::open("/tmp/x")?;
    if something_bad() { return Ok(()); }  // ✓ fp.Drop 자동 호출
    Ok(())
}
```

→ Rust는 *명시적인 close 코드 없이도* 모든 경로에서 안전.

### 실험 4: 처리량 비교 (참고용 — 워크로드 의존)

```
워크로드: 100MB JSON 파싱

C++ (jsoncpp, -O2)       : ~250 MB/s
Java (Jackson, JIT)       : ~180 MB/s
Rust (serde_json)         : ~280 MB/s
Go (encoding/json)        : ~120 MB/s

워크로드: 객체 다수 단기 할당

Java (G1, 신생 컬렉션 효과): C++ malloc보다 빠른 경우도 있음
Rust (Box 다수)          : C++와 거의 동일
C++ (new/delete)         : 기준

워크로드: 응답 지연(p99)

Java GC pause             : 10~50 ms 스파이크
Rust / C++               : drop 호출 추가 외 0 (스파이크 없음)
```

→ "Rust = 빠름"은 일반적으로 맞지만 워크로드 특성을 봐야 한다.

---

## 📊 측정

```
처리량 (단순 hot loop):
  세 언어 비슷 (JIT가 잘 작동하는 Java도 근접)

메모리 풋프린트:
  Rust ~ C++ << Java GC (보통 ~2배)

응답성 (p99 latency):
  Rust = C++ << Java GC (STW 영향)

개발 속도:
  C++ < Rust < Java GC (학습 후)

자원 누수 (파일/락):
  C++: 가능 (수동)
  Java: 가능 (try-with-resources 잊을 시)
  Rust: 사실상 불가능 (Drop 강제)

데이터 레이스:
  C++: UB
  Java: 발생 가능 (런타임)
  Rust: 컴파일 에러

학습 곡선 (~6개월):
  Java: 가벼움
  C++: 평생 (스마트 포인터·move semantics·UB)
  Rust: 가팔라 (빌림 검사기), 그 후 평탄
```

---

## 🤔 트레이드오프

```
C++ 수동:
  ✅ 최대 통제, 최소 추상화 비용
  ✅ 모든 패턴 표현 가능
  ✅ 표준화 잘된 도구 생태계 (decades)
  ❌ 보안 취약점의 70%가 메모리 안전 문제 (Microsoft 통계)
  ❌ 학습 곡선이 영원함 (UB, 스마트 포인터, ABI, ODR ...)
  ❌ 동시성 정답이 사실상 없음 (전적으로 인간 책임)
  → 적합: 임베디드, 엔진, 기존 C++ 코드베이스

Java GC:
  ✅ 학습 빠름, 생산성 높음
  ✅ 사이클 자료구조 자연스러움
  ✅ 거대한 생태계 (Spring, Android 등)
  ❌ 메모리 사용량 큼 (~2배)
  ❌ STW pause로 실시간성 영향
  ❌ 비메모리 자원은 별도 해결 필요 (try-with-resources)
  ❌ 데이터 레이스가 런타임 검출
  → 적합: 엔터프라이즈, Android, 응답성 비요구 서비스

Rust 소유권:
  ✅ 메모리·자원·동시성 안전 모두 컴파일 타임 (런타임 비용 0)
  ✅ C++ 수준 성능 + Java 수준 안전
  ✅ 파일/락 누수 사실상 불가능
  ❌ 그래프·자기참조 본질적으로 어려움
  ❌ 학습 곡선의 첫 6개월이 가팔라
  ❌ 컴파일 시간 길어짐 (점진적 개선 중)
  ❌ 표현 안 되는 패턴이 있어 일부 워크로드에서 Rc/RefCell 비용 발생
  → 적합: 시스템, 임베디드, 인프라, 보안 중요 서버, 게임 엔진

요약:
  - GC 언어에서 옮겨갈 가치는 *응답성과 풋프린트가 중요할 때*
  - C++에서 옮겨갈 가치는 *안전과 동시성이 중요할 때*
  - "Rust면 항상 정답"이 아니다 — 도메인이 결정한다
```

---

## 📌 핵심 정리

```
세 모델의 본질
  C++ 수동      : 추적 = 인간, 비용 0, 안전 = 인간 책임
  Java GC      : 추적 = 런타임, 비용 있음, 안전 = 메모리만
  Rust 소유권  : 추적 = 컴파일러, 비용 0, 안전 = 메모리 + 자원 + 동시성

같은 문제 다른 답
  UAF / Double-free :
    C++ UB, Java 불가능, Rust 컴파일 에러
  단순 누수 :
    C++ 가능, Java GC 처리, Rust drop 강제
  사이클 누수 :
    C++ 가능 (weak_ptr 필요), Java 처리됨, Rust 가능 (Weak 필요)
  파일/락 누수 :
    C++ 가능, Java 가능 (try-with-resources 누락 시), Rust 불가능
  데이터 레이스 :
    C++ UB, Java 런타임 발생, Rust 컴파일 거부

"런타임 비용 0"의 정확한 의미
  - 빌림 검사·이동 추적은 컴파일 타임에 종료
  - 생성 코드는 C와 동일 어셈블리
  - Drop은 일반 함수 호출
  - GC와 비교 시: STW 없음, 추적 메타데이터 없음, 풋프린트 작음

언제 GC가 답인가
  - 그래프 자료구조 다수
  - 빠른 프로토타입, 학습 곡선 우선
  - 응답성보다 처리량 중요

언제 Rust가 답인가
  - 응답성과 메모리 풋프린트 중요
  - 시스템·임베디드·인프라
  - 멀티스레드 안전이 핵심
  - 메모리 안전 + 자원 안전 둘 다 필요

언제 C++이 여전히 답인가
  - 거대한 기존 코드베이스
  - 컴파일러/임베디드 등 어떤 추상화도 허용 불가한 도메인
  - C 라이브러리와의 깊은 통합

다음 챕터 예고 (Chapter 2 — 라이프타임)
  참조의 생명 구간을 컴파일러가 어떻게 증명하는가
  'a 표기의 의미, elision, NLL과 Polonius
```

---

## 🤔 생각해볼 문제

**Q1.** Rust도 `Rc` 사이클로 누수가 가능하다. 그렇다면 "Rust는 GC 없이 메모리 안전을 보장한다"는 주장은 거짓 아닌가? 메모리 안전과 누수의 관계를 명확히 하라.

**Q2.** 다음 워크로드 각각에 가장 적합한 모델은 무엇인가? — (a) 게임 엔진의 메인 루프, (b) Android 앱의 비즈니스 로직, (c) 임베디드 펌웨어, (d) 빅데이터 분석 파이프라인, (e) 자율주행 차량의 센서 처리, (f) 회사 내부 CRUD 웹앱. 단순히 "Rust가 다 좋다"는 답은 피하고 *이유*를 들어라.

**Q3.** Java의 `try-with-resources`와 Rust의 `Drop`은 둘 다 "스코프 끝에서 정리한다"는 패턴이다. 그런데 Java는 비메모리 자원 관리에 *문법적 추가*가 필요한 반면 Rust는 *기본 동작*이다. 이 차이가 실무에서 어떤 종류의 버그 분포 차이를 만드는가?

> 💡 **해설**
>
> **Q1.** 메모리 안전과 누수는 *서로 다른 속성*이다. 메모리 안전(memory safety)이란 "모든 메모리 접근이 valid한 메모리에 대해 일어나는 것" — UAF, dangling, buffer overflow 같은 *잘못된 접근*이 없음을 뜻한다. 누수(leak)는 "도달 불가능해진 메모리가 해제되지 않은 것"이다. 누수된 메모리는 *접근되지 않으므로* 메모리 안전을 깨지 않는다. Rust는 메모리 안전을 보장하지만 누수까지 보장하진 않는다. 사실 누수는 `safe Rust`로 가능한 것이 *디자인 결정*이다 — `mem::forget`, `Box::leak`, `Rc::cycle` 모두 safe 함수다. 그 이유는 누수가 *위험하지 않은 자원 낭비*이기 때문이다. 만약 Rust가 누수까지 금지하려 했다면 사이클 자료구조 표현 자체가 더 제약되었을 것이고, 실용성이 크게 떨어졌을 것이다. 그래서 정확한 표현은 "Rust는 GC 없이 *메모리 안전과 데이터 레이스 부재*를 보장하지만 *누수까지 보장하진 않는다*"이다. 누수는 사이클 추적이 가능한 GC가 더 잘 잡지만, 비메모리 자원의 누수는 Rust의 Drop이 더 잘 잡는다. 이 트레이드오프를 인지하는 것이 모델 선택의 출발점이다.
>
> **Q2.** (a) 게임 엔진 메인 루프 — *Rust 또는 C++*. 60fps 유지에 STW가 치명적. Rust는 안전 보너스, C++는 기존 엔진과의 호환. (b) Android 비즈니스 로직 — *Java/Kotlin*. 생태계, JIT, 학습 곡선이 압도. UI/비즈니스 로직 응답성은 GC pause로 큰 문제 안 됨. 단 게임이라면 NDK + Rust 고려. (c) 임베디드 펌웨어 — *Rust 또는 C/C++*. GC 불가. Rust가 안전 보너스로 점차 우위 (`no_std` 지원). C는 여전히 ABI 단순성과 도구 성숙도에서 우위. (d) 빅데이터 분석 — *Java/Scala 또는 Rust*. JVM 생태계(Spark) 압도. 단 Polars 같은 Rust 라이브러리가 처리량과 메모리에서 우위 → 데이터 크기와 인프라가 결정. (e) 자율주행 센서 — *Rust* 강력. 안전 critical + 응답성 critical + 동시성 다수 → Rust의 모든 강점이 결집. C++가 현재 우세하지만 점차 Rust로 (Volvo, Cruise 등). (f) 내부 CRUD 웹앱 — *Java/Kotlin/Go*. 개발 속도, 디버깅 용이성, 기존 생태계가 우위. Rust로 짤 가치는 처리량이나 인프라 비용이 극단적일 때만. 핵심은 "안전과 성능 외에도 *생산성*, *기존 생태계*, *팀 역량*이 동등하게 중요"하다는 점이다.
>
> **Q3.** Java에서 `try-with-resources`는 *기본 동작이 아니다*. `AutoCloseable`을 구현한 객체를 try 헤더에 두어야만 자동 close가 일어난다. 일반적인 `FileInputStream fis = new FileInputStream(...)`은 close를 *수동으로* 불러야 한다 — 그것도 finally 블록에서 NullPointerException과 IOException을 처리하며. 실무에서 흔한 버그 패턴: (a) try-with-resources를 잊고 일반 try-finally로 쓰면서 close 빠뜨림, (b) 객체를 메서드 인자로 받아 사용하는 경우 try가 적용 안 되어 close 누수, (c) Stream API의 `Files.lines()`를 try-with-resources 없이 호출해 FD 누수, (d) Database Connection을 풀에 반납 안 함. 이런 버그는 *컴파일은 통과*하고 *오랜 시간 누적된 후* "왜 FD가 부족하지?" "왜 connection pool이 고갈되지?"로 발견된다. Rust에서는 *모든* 자원이 Drop을 통해 *기본적으로 안전*하다. 사용자가 자원 타입을 그냥 변수에 받기만 하면 어디서 return해도, panic해도, 어떤 분기를 타도 Drop이 자동 호출된다. 결과적인 버그 분포: Java는 "비메모리 자원 누수" 카테고리가 메모리 관리 외 가장 흔한 long-tail 버그 중 하나로 남는다 (특히 DB connection, 파일 핸들). Rust는 이 카테고리가 *통계적으로 0에 가까울 만큼* 줄어든다 (대신 빌림 검사기와의 마찰, 컴파일 시간 같은 다른 종류의 비용이 생긴다). "기본값이 안전인 것"이 만드는 분포 차이가 이 비교의 핵심이다.

---

<div align="center">

**[⬅️ 이전: Drop과 소멸 순서](./05-drop-order.md)** | **[다음 챕터: 라이프타임 ➡️](../lifetimes/01-why-lifetimes.md)**

</div>

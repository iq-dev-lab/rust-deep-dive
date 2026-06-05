# Drop과 소멸 순서 — 결정적 해제와 순환 참조의 누수

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Drop::drop`은 정확히 *언제* 호출되는가 — 컴파일러는 어디에 그 호출을 삽입하는가?
- 같은 스코프 안의 여러 변수, 구조체 안의 여러 필드는 *어떤 순서*로 drop되는가?
- "결정적 해제"는 GC의 finalize와 본질적으로 무엇이 다른가?
- panic이 발생해도 drop이 호출되는가? (스택 언와인딩)
- Rust가 메모리 안전을 보장하는데도 *왜 누수는 가능한가* — 순환 참조의 메커니즘은?

---

## 🔍 왜 이게 존재하는가

### 문제: "언제 무엇이 죽는지"는 자원 관리의 핵심 질문

```java
// Java — finalize는 언제 호출되는지 모른다
class FileResource {
    FileInputStream f;
    FileResource(String path) throws IOException { f = new FileInputStream(path); }

    @Override
    protected void finalize() throws Throwable {
        f.close();   // ❌ GC가 언제 부를지 알 수 없음
                     //   부르지 않을 수도 있다 (JVM 종료 직전 등)
                     //   finalize는 deprecated since Java 9
    }
}

void demo() {
    FileResource r = new FileResource("/tmp/x");
    // r이 GC 대상이 되어도 finalize 호출은 비결정적
    // 그동안 FD는 점유됨 → 누수
}
```

```cpp
// C++ — 명시적 호출 또는 RAII
class FileResource {
    FILE* f;
public:
    FileResource(const char* path) : f(fopen(path, "r")) {}
    ~FileResource() { if (f) fclose(f); }
};

void demo() {
    FileResource r("/tmp/x");
    // 함수 끝에서 ~r() 호출 — 결정적
}
// 단, 다음과 같은 함정:
//   - shared_ptr<Cycle> 두 개가 서로 참조 → 둘 다 ref=1 → 둘 다 영원히 살아 있음
//   - 예외 발생 시 stack unwind가 ~ 호출 (대부분의 경우)
//   - 그러나 std::terminate가 호출되면 unwind 없이 죽음
```

```
자원 해제의 정답:
  결정적 시점     : "이 시점에 정확히 해제된다"가 코드만 봐서 확정
  안전성         : drop이 빠지거나 두 번 호출되지 않음
  비메모리 자원    : 메모리뿐 아니라 파일·락·소켓도 동일 모델
  예외 안전성     : panic 발생해도 자원 정리

Rust 답:
  - 컴파일러가 drop 호출 위치를 *MIR에 박는다*
  - 선언 역순, 필드는 선언 순(이건 함정)
  - panic 시 stack unwind로 drop 자동 호출
  - 순환 참조만이 유일한 누수 경로 — 그것도 "안전한 누수"
```

---

## 😱 잘못된 이해

### Before: Drop은 finalize와 비슷한 것

```rust
// ❌ 잘못된 이해
// "Drop은 객체가 죽기 직전에 호출되는 메서드 — finalize 같은 것"

// ✅ 실제:
// Drop은 *컴파일 타임에 호출 위치가 결정*된다.
// finalize는 GC가 알아낼 때 (또는 안 알아낼 때) 호출.
// Drop은 스코프 종료 시점 — 한 줄까지 알 수 있다.
// finalize는 보통 *언젠가* (JVM 마음대로, 혹은 영원히 안 부름).
// 그래서 Drop은 락 해제, 파일 닫기 같은 *시점이 중요한* 자원에 쓸 수 있다.
// finalize는 그런 용도에 안 쓰는 게 권장 (Effective Java).
```

### Before: 필드도 변수처럼 선언 역순으로 drop된다

```rust
// ❌ 잘못된 이해
struct Foo { a: A, b: B }
// "Foo가 drop되면 b → a 순으로 drop"

// ✅ 실제:
// 변수: 선언 역순 (안쪽 스코프부터 바깥 스코프 순)
// 구조체 필드: 선언 *순서대로* (a → b)
// 튜플: 0 → 1 → 2 → ...
// Vec/array: 인덱스 0 → 1 → 2 → ...
// 이 비대칭은 의도된 것 — 자세한 이유는 본문에서
```

### Before: 순환 참조면 누수 → Rust는 누수도 막아준다

```rust
// ❌ 잘못된 이해
// "Rust는 안전한 언어니 누수도 없다"

// ✅ 실제:
// Rust가 막는 것은 *unsafe* — UB·UAF·이중해제 등.
// *safe* 누수는 가능 — Rc/Arc의 순환 참조, mem::forget, Box::leak.
// 누수는 메모리 안전 문제가 아니다 (소유자 없는 메모리만 있음, 잘못된 접근은 없음).
// 그러나 자원 누수는 실용적 문제이고, Weak로 사이클을 끊는 패턴 필요.
```

---

## ✨ 올바른 이해와 패턴

### After: drop은 컴파일 타임에 위치가 결정된 함수 호출

```
drop 호출 위치 (단순화):
  - 스코프 종료 직전
  - 변수에 다른 값이 *대입되기 직전*  (예: s = String::from("b"))
  - 표현식 끝   (예: drop(x))
  - panic의 stack unwind 중

순서:
  - 같은 스코프 변수: 선언 역순 (LIFO)
  - 구조체 필드: 선언 *순서*
  - 튜플 원소: 0, 1, 2 순서
  - 배열 원소: 0, 1, 2 순서
  - Box<T>는 T를 먼저 drop하고 그 후 힙 free
```

### After: 결정적 vs 비결정적 해제의 본질

```
결정적 해제 (Rust, C++ RAII):
  ✅ 코드를 보면 자원 해제 시점을 알 수 있다
  ✅ 락 해제·파일 닫기처럼 *순간이 중요한* 자원에 쓸 수 있다
  ✅ 자원 사용 피크가 예측 가능
  ❌ 순환 자료구조에서는 손이 더 간다 (Weak 사용)

비결정적 해제 (GC):
  ✅ 순환 자료구조도 자연스럽게 표현
  ✅ "free를 잊는" 버그 자체가 없음
  ❌ 자원 해제 시점이 GC 마음대로 → 비메모리 자원에 부적합
  ❌ STW pause로 응답성 영향
  ❌ Old gen 차면 OOM 직전까지 인식 못함
```

### After: 변수와 필드의 소멸 순서 비대칭

ASCII 다이어그램.

```
case A — 변수 (선언 역순):

  fn demo() {
      let a = Loud("a");   ─┐
      let b = Loud("b");   ─┼─ 함수 끝에서: drop b → drop a
      let c = Loud("c");   ─┘  (선언 역순, LIFO)
  }

  근거: 안쪽 변수가 바깥 변수에 의존할 수 있다.
        b가 a의 참조를 들고 있을 수 있으니, b를 먼저 죽여야 안전.


case B — 구조체 필드 (선언 순서):

  struct Foo { a: A, b: B, c: C }

  let foo = Foo {...};
  // foo drop 시: drop a → drop b → drop c (필드 선언 순서)

  근거: ... 사실 이건 약간 논쟁적이다. (자세히는 본문에서)
        결정적이라는 것이 중요하며, 순서는 일관성이다.


case C — 함수 내 변수와 필드 혼합:

  let outer_a = Loud("outer_a");
  {
      let mid_b = Loud("mid_b");
      let foo = Foo {
          first: Loud("foo.first"),
          second: Loud("foo.second"),
      };
      // 스코프 끝: foo (필드 first → second) → mid_b
  } // 안쪽 스코프 종료
  let outer_c = Loud("outer_c");
  // 함수 끝: outer_c → outer_a

  순서: foo.first → foo.second → mid_b → outer_c → outer_a
```

---

## 🔬 내부 동작 원리 — 컴파일러가 만드는 소멸 코드

### 1. MIR에 박히는 drop 호출

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

fn demo() {
    let a = Loud("a");
    let b = Loud("b");
    println!("body");
}
```

MIR (개념):
```
fn demo() -> () {
    let a: Loud;
    let b: Loud;
bb0: {
    a = Loud(const "a");
    b = Loud(const "b");
    _0 = println!("body");
    drop(b) -> bb1;          // 컴파일러가 박은 명시적 drop 호출
}
bb1: {
    drop(a) -> bb2;
}
bb2: { return; }
}
```

→ 출력: `body / drop b / drop a`.

검사 비용은 0이다. 그냥 함수 호출 두 개가 본문 끝에 박힌다.

### 2. 구조체 필드의 자동 drop

```rust
struct Pair { first: Loud, second: Loud }

fn demo() {
    let p = Pair {
        first:  Loud("first"),
        second: Loud("second"),
    };
}
// 출력:
//   drop first
//   drop second
```

구조체에 `Drop`을 수동 구현하지 않아도, 컴파일러가 자동으로 *모든 필드 drop*을 호출한다.

구조체 자신이 `Drop`을 구현하면 *그 메서드가 먼저 호출되고*, 그 다음 각 필드가 drop된다.

```rust
struct Outer { inner: Loud }
impl Drop for Outer {
    fn drop(&mut self) { println!("outer drop"); }
}

fn demo() {
    let _o = Outer { inner: Loud("inner") };
}
// 출력:
//   outer drop      ← Drop::drop 먼저
//   drop inner      ← 그 후 필드들
```

### 3. panic 시의 stack unwind

```rust
fn main() {
    let _a = Loud("a");
    let _b = Loud("b");
    panic!("oops");
}
// 출력:
//   drop b
//   drop a
//   thread 'main' panicked at 'oops'
```

panic이 발생하면 런타임이 *stack unwinding*을 수행한다. 각 스택 프레임의 drop 함수가 LIFO로 호출된다 — 정상 종료와 동일.

예외: `panic = "abort"` 설정 또는 `std::process::abort()`.
```rust
// Cargo.toml
[profile.release]
panic = "abort"   // → unwind 안 함, drop 호출 안 함, 즉시 종료
```

abort 모드는 바이너리 크기 ~10% 작아지고 panic 처리가 빨라지지만, drop이 안 부른다 → 락 해제·파일 닫기 같은 정리가 없음. 임베디드·CLI 도구에서 선택.

### 4. Box<T>의 drop 순서

```rust
let b = Box::new(Loud("inside"));
drop(b);
// 출력:
//   drop inside   ← T를 먼저 drop
// (그 후 Box 자체가 힙 free)
```

`Box<T>`의 drop은:
1. `T::drop` 호출 (재귀적으로 T의 자식 drop)
2. 힙 메모리 free

### 5. 순환 참조가 누수를 만드는 메커니즘

```rust
use std::cell::RefCell;
use std::rc::Rc;

struct Node {
    next: RefCell<Option<Rc<Node>>>,
}
impl Drop for Node {
    fn drop(&mut self) { println!("node drop"); }
}

fn cycle() {
    let a = Rc::new(Node { next: RefCell::new(None) });
    let b = Rc::new(Node { next: RefCell::new(None) });
    *a.next.borrow_mut() = Some(Rc::clone(&b));   // a → b
    *b.next.borrow_mut() = Some(Rc::clone(&a));   // b → a, 사이클 완성
}
// 출력: (없음) — 누수 발생
```

```
ref count 상태:
  Rc::new(a) → a.rc = 1
  Rc::new(b) → b.rc = 1
  *a.next = Some(b clone) → b.rc = 2
  *b.next = Some(a clone) → a.rc = 2
  let a drop          → a.rc = 1 (살아남음 — b가 들고 있음)
  let b drop          → b.rc = 1 (살아남음 — a가 들고 있음)
  → a와 b 모두 ref=1이지만 외부 참조 0
  → 누수 (Rust가 안전하게 묵인하는 누수)
```

해결책: `Weak<T>` 사용 — 카운트에 기여하지 않는 참조.

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    next: RefCell<Option<Weak<Node>>>,   // ← Weak로 변경
}
// 이제 b → a를 Weak로 만들면 사이클이 안 됨
```

ASCII 다이어그램:
```
강한 사이클 (누수):

    ┌───────┐  Rc      ┌───────┐
    │ a     │ ──────►  │ b     │
    │ rc=2  │          │ rc=2  │
    │       │  ◄────── │       │
    └───────┘   Rc     └───────┘
    외부 참조 0이어도 rc>0이라 절대 0이 안 됨

Weak로 끊기:

    ┌───────┐  Rc      ┌───────┐
    │ a     │ ──────►  │ b     │
    │ rc=1  │          │ rc=1  │
    │       │  ◄┄┄┄┄┄  │       │
    └───────┘  Weak    └───────┘
    외부 참조 0 → a drop → a.rc=0 → a 해제 → b.rc=0 → b 해제
    Weak는 카운트에 기여 안 함
```

---

## 💻 실험으로 확인하기

### 실험 1: 변수와 필드의 소멸 순서 확인

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

struct Pair { x: Loud, y: Loud }

fn main() {
    let a = Loud("var-a");
    let p = Pair {
        x: Loud("field-x"),
        y: Loud("field-y"),
    };
    let b = Loud("var-b");
}

/* 출력:
drop var-b      ← 변수 역순 (가장 늦게 선언)
drop field-x    ← 그 다음 변수 p의 필드 — 선언 순서
drop field-y
drop var-a      ← 가장 먼저 선언된 변수
*/
```

### 실험 2: `drop()` 함수로 즉시 해제

```rust
fn main() {
    let s = String::from("hello");
    drop(s);
    // println!("{}", s);  // ❌ E0382 — drop으로 move됨
}
```

`std::mem::drop`은 단순히 `pub fn drop<T>(_x: T) {}` — 인자를 받아 함수 끝에서 자동 drop. 명시적 해제 시점을 만드는 관용구.

```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(0);
    let mut guard = m.lock().unwrap();
    *guard += 1;
    drop(guard);    // 임계 영역 명시적 종료
    println!("after critical section");
    let g2 = m.lock().unwrap();
    println!("{}", *g2);
}
```

### 실험 3: panic과 stack unwind

```rust
struct Loud(&'static str);
impl Drop for Loud { fn drop(&mut self) { println!("drop {}", self.0); } }

fn main() {
    let _a = Loud("a");
    let _b = Loud("b");
    panic!("boom");
}

/* 출력:
drop b
drop a
thread 'main' panicked at 'boom', src/main.rs:7:5
*/
```

panic abort 모드에서:
```rust
// Cargo.toml: [profile.dev] panic = "abort"
// 출력:
// (drop 호출 없음)
// thread 'main' panicked at 'boom'
```

### 실험 4: 순환 참조로 누수 만들고 Weak로 해결

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Loud(&'static str);
impl Drop for Loud { fn drop(&mut self) { println!("drop {}", self.0); } }

struct Node {
    name: Loud,
    next: RefCell<Option<Rc<Node>>>,
}

fn leak_demo() {
    let a = Rc::new(Node { name: Loud("a"), next: RefCell::new(None) });
    let b = Rc::new(Node { name: Loud("b"), next: RefCell::new(None) });
    *a.next.borrow_mut() = Some(Rc::clone(&b));
    *b.next.borrow_mut() = Some(Rc::clone(&a));
}
// 출력: (없음) — a, b 모두 누수

struct NodeW {
    name: Loud,
    next: RefCell<Option<Weak<NodeW>>>,   // ← Weak
}

fn no_leak_demo() {
    let a = Rc::new(NodeW { name: Loud("a"), next: RefCell::new(None) });
    let b = Rc::new(NodeW { name: Loud("b"), next: RefCell::new(None) });
    *a.next.borrow_mut() = Some(Rc::downgrade(&b));
    *b.next.borrow_mut() = Some(Rc::downgrade(&a));
}
// 출력:
//   drop b
//   drop a
```

### 실험 5: `mem::forget` — 안전한 누수

```rust
use std::mem;

fn main() {
    let s = String::from("forgotten");
    mem::forget(s);   // drop 호출 *없이* s를 의식에서 제거
    // 힙 버퍼는 영원히 누수
    // 그러나 메모리 안전성은 깨지지 않음 (잘못된 접근 불가)
}
```

→ `mem::forget`이 safe 함수라는 사실은 "Rust가 누수까지 막는 건 *아니다*"의 직접 증거.

---

## 📊 측정

```
drop 호출 비용:
  Drop 없는 타입 (i32 등): 0 명령어 (호출 미생성)
  Drop 있는 타입            : 함수 호출 1개 (≈ 수 ns)
  Box<T> drop              : T::drop + free 호출 → 보통 수십 ns

순서 결정 비용:
  컴파일 타임에 결정되어 MIR에 박힘 → 런타임 0

panic unwind 비용:
  정상 경로: 0 (drop 호출만 일반 호출)
  unwind 경로: stack 풀기 + 각 drop 호출 → 평소 수 μs, panic은 드물어 무시

vs Java finalize:
  finalize 호출 자체: 비결정적, GC 부담
  대안 try-with-resources: try 블록 안에서만 보장, 약속 의존

vs C++ destructor:
  drop과 동일 명령어 수 (벤치 차이 < 1%)
  C++은 자체 unique_ptr/shared_ptr 추가, Rust는 언어 기본
```

누수 측정 (예시 — 사이클 1만 개):
```
Rc 사이클     : 1만 노드 × ~64바이트 = ~640KB 누수
Weak로 끊기  : 0 누수 (모든 노드 해제)
GC 언어       : 0 누수 (GC가 사이클 수집)
mem::forget   : 의도적 누수, 그만큼 정확히 누수됨
```

---

## 🤔 트레이드오프

```
결정적 해제 채택:
  ✅ 자원 해제 시점이 코드에서 즉시 보임
  ✅ 락·파일·소켓처럼 *시점이 중요한* 자원에 쓸 수 있음
  ✅ STW 없음, 응답성 일관됨
  ✅ 메모리 풋프린트 예측 가능
  ❌ 사이클 자료구조는 Weak로 끊어야 함 (인지 부담)
  ❌ 큰 자료구조 drop 시 일시적 CPU 스파이크 (수많은 free)
  ❌ Drop 본문에서 panic하면 double-panic → 프로그램 abort

언제 panic = abort가 좋은가:
  - 바이너리 크기 중요 (임베디드, CLI 도구)
  - panic이 사실상 fatal인 시스템
  - drop이 부수효과 없는 자원만 다루는 경우

언제 panic = unwind가 좋은가 (기본값):
  - 락이나 트랜잭션 정리가 중요한 서비스
  - panic을 catch_unwind로 격리하는 라이브러리
  - 테스트 프로그램

순환 참조 회피 패턴:
  - 부모 → 자식: Rc (강한)
  - 자식 → 부모: Weak
  - 그래프: 인덱스 기반 (arena allocator)
  - 자기참조: Pin + raw pointer 또는 ouroboros 크레이트
```

---

## 📌 핵심 정리

```
drop 호출 위치
  - 스코프 종료 직전
  - 다른 값 대입 직전
  - 표현식 끝의 임시값
  - panic의 stack unwind 중
  → 모두 *컴파일 타임에* 위치 결정

순서
  변수            : 선언 *역순* (LIFO)
  구조체 필드      : 선언 *순서*
  튜플           : 0, 1, 2 순서
  배열           : 인덱스 0 → 1 → 2 순서
  Box<T>         : T 먼저, 그 후 힙 free

구조체 drop 메커니즘
  사용자 Drop::drop 본문이 먼저 호출됨
  그 다음 각 필드가 자동으로 drop됨
  필드 drop은 거를 수 없음 (이중해제 방지)

zero-cost
  Drop 없는 타입: 코드 미생성
  Drop 있는 타입: 함수 호출 1개
  검사·추적 미생성

panic 시
  기본 (unwind): drop 호출됨 (락·파일 안전)
  abort 모드  : drop 호출 안 함

누수는 안전이 깨진 게 아니다
  mem::forget, Box::leak, Rc 사이클 — 모두 safe로 가능
  메모리 안전은 "잘못된 접근 차단"이지 "free 보장"이 아님
  순환 참조는 Weak로 끊는다

GC와 본질적 차이
  Rust: 결정적 시점, 비메모리 자원에도 적용
  GC  : 비결정적, 메모리 외 자원에는 부적합 (try-with-resources 별도)

다음 문서 예고
  06 → C++ 수동 vs Java GC vs Rust 소유권 비교
        — UAF, 이중해제, 누수가 세 모델에서 어떻게 다른가
```

---

## 🤔 생각해볼 문제

**Q1.** 구조체 필드는 선언 *순서대로* drop된다고 했다. 그런데 변수는 선언 *역순*으로 drop된다. 두 규칙이 *반대*인 이유는 무엇인가? 일관성을 위해 둘 다 역순으로 하면 안 됐을까?

**Q2.** `Drop` 트레이트의 `fn drop(&mut self)` 시그니처는 `&mut self`를 받는다. 이게 *값으로* (`fn drop(self)`) 받지 않는 이유는 무엇인가? 만약 값으로 받으면 어떤 문제가 생기는가?

**Q3.** 다음 코드는 컴파일은 되지만 *데드락*이 가능하다. 무엇이 문제이고, drop 시점에 대한 어떤 가정이 깨지는가?
```rust
use std::sync::Mutex;
let m = Mutex::new(0);
let g1 = m.lock().unwrap();
let g2 = m.lock().unwrap();   // 두 번째 lock — 데드락
println!("{} {}", *g1, *g2);
```

> 💡 **해설**
>
> **Q1.** 의도된 일관성은 "*뒤에 만들어진 것이 앞에 만들어진 것을 알 수 있다, 반대는 아니다*"이다. 변수의 경우, `let b = ...; b`는 위쪽에 선언된 `a`를 *참조*하거나 *의존*할 수 있다 (예: `let a = vec![1]; let b = a.iter()`). 따라서 `b`를 먼저 죽여야 `a`에 대한 dangling 참조가 생기지 않는다. 역순 drop은 이 의존 그래프와 일치한다. 그러나 구조체 필드는 같은 객체 안에 동시에 생성되며, 일반적으로 서로를 *참조 형태로* 들고 있지 않다 (자기참조 구조체는 Pin 등 별도 메커니즘이 필요). 따라서 의존 그래프가 본질적으로 다르다. 게다가 구조체 필드 drop 순서를 *선언 순서*로 정한 것은 메모리 레이아웃과의 일관성, 디버거 표시 순서와의 일관성, 그리고 RFC에서의 단순함 우선 결정의 결과다. (RFC 1857) 실용적으로 "필드 drop 순서를 명시적으로 의존하는 코드는 거의 없으며, 의존한다면 그 자체가 보통 안티패턴"이라는 판단도 있었다. 결국 두 규칙은 *같은 원리의 두 형태*가 아니라 *서로 다른 그래프 구조에 대한 두 결정*이다.
>
> **Q2.** `fn drop(self)`로 받으면 *함수 끝에서 self가 또 drop된다*. 즉 무한 재귀가 된다. self가 함수의 인자로 move됐고, 함수가 정상 종료하면 인자였던 self가 *자동 drop*되어야 하는데, 그 drop이 이 함수 자체이니 무한 호출. 컴파일러가 이를 막을 수도 있겠지만, 더 큰 문제가 있다: drop 본문에서 self의 *필드를 move out* 할 수 있게 되면, 그 후 컴파일러의 자동 필드 drop과 충돌이 생긴다 (필드가 moved-out 상태인데 drop을 시도). `&mut self`를 받으면 (a) self가 함수 내부에서 move되지 않으므로 자동 필드 drop이 안전하게 일어나고, (b) drop 본문은 *필드를 사용*하거나 *상태를 정리*할 수 있을 뿐 *통째로 가져갈* 수 없다. 이게 Rust가 ManuallyDrop, mem::replace 같은 우회를 따로 제공하는 이유다 — drop 안에서 진짜로 필드를 move out 해야 하면 명시적으로 그 의도를 표현해야 한다.
>
> **Q3.** `std::sync::Mutex`의 기본 lock은 *재진입 불가*이다. 같은 스레드가 두 번 lock을 시도하면 두 번째는 *영원히* 블록된다 — 첫 번째 guard가 죽기 전엔 lock이 풀리지 않으므로. 이 코드는 첫 lock이 살아 있는 동안 두 번째 lock을 호출하니 데드락. drop 시점에 대한 깨지는 가정은 "이 줄에서 g1이 즉시 죽고 lock이 풀린다"가 *아니다*는 것이다. g1은 `;`가 아니라 *그 변수의 마지막 사용 또는 스코프 종료*까지 산다. `println!("{} {}", *g1, *g2)`가 g1을 사용하므로, g1은 그 println까지 살아 있다 — 즉 두 번째 lock 시점에 g1은 *여전히 살아 있고 lock을 잡고 있다*. 해결책은 명시적 drop이다: `let g1 = m.lock().unwrap(); let v1 = *g1; drop(g1); let g2 = m.lock().unwrap(); println!("{} {}", v1, *g2);`. 더 일반적인 패턴은 *스코프를 좁히는 것*: `{ let g = m.lock().unwrap(); ... }`. 또는 진짜 재진입이 필요하면 `parking_lot::ReentrantMutex` 같은 별도 타입. 이 예는 drop 시점이 *얼마나 중요한지*, 그리고 "변수의 마지막 사용 시점"이 직관적이지 않을 수 있음을 보여준다.

---

<div align="center">

**[⬅️ 이전: 빌림 검사기의 거부 이유](./04-borrow-checker-rejections.md)** | **[다음: 소유권 vs GC vs 수동 ➡️](./06-ownership-vs-gc-vs-manual.md)**

</div>

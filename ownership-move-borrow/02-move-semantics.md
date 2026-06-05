# 이동(Move) 의미론 — 대입은 복사가 아니라 소유권 이전이다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 Rust의 `let b = a;`는 *복사*가 아니라 *이동*인가?
- "move 후 원본은 무효화된다"는 정확히 어떤 의미인가 — 메모리에는 무엇이 남아 있는가?
- `Copy` 트레이트는 어떤 조건에서 이동이 아닌 복사를 만드는가?
- 함수 인자 전달이 매번 이동인데 왜 어셈블리는 *복사*만 한 줄 나오는가? (zero-cost)
- C++의 `std::move`나 Java의 reference 대입과 본질적으로 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "대입은 복사다"라는 가정이 이중 해제를 만든다

```cpp
// C++ — 얕은 복사가 만드는 이중 해제
struct Buf {
    char* data;
    Buf(size_t n) : data(new char[n]) {}
    ~Buf() { delete[] data; }   // ❌ data를 두 번 해제할 수 있다
};

void demo() {
    Buf a(1024);
    Buf b = a;        // 컴파일러 기본: 얕은 복사 — b.data == a.data
    // 함수 끝:
    //   ~b() → delete[] data
    //   ~a() → delete[] (같은) data   ← double-free → 보안 취약점
}
```

C++의 답: rule of 5 — copy constructor·copy assignment·move constructor·move assignment·destructor를 *직접 구현*. 잊으면 위 버그.

```java
// Java — reference 대입, GC가 처리
class Buf { byte[] data = new byte[1024]; }

void demo() {
    Buf a = new Buf();
    Buf b = a;      // b와 a는 같은 객체를 가리킴 (alias)
    // GC가 알아서 해제 — 안전하지만 비결정적
}
// 단점:
//   - 누가 진짜 소유자인지 코드만 봐서는 알 수 없다
//   - 동시 수정 시 데이터 레이스 (GC와 무관한 문제)
//   - 비메모리 자원(파일·락)에는 동일 보장 없음
```

```
세 가지 가능한 답:
  [A] 깊은 복사     — 모든 대입이 데이터 복사. 안전하지만 비싸다.
  [B] 참조 의미론   — 모든 대입이 alias. GC 필요. 동시성 위험.
  [C] 이동 의미론   — 대입 시 소유권 이전, 원본 무효화. 비용 0, 안전.

Rust 선택: [C].
  let b = a;       // a의 소유권이 b로 이동, a는 더 이상 쓸 수 없다
  → 이중 해제? 불가능 — drop은 b 하나에만
  → 데이터 레이스? 불가능 — 같은 시점에 활성 소유자는 하나
  → 비용? 스택 비트 복사 한 번 — 같은 어셈블리
```

---

## 😱 잘못된 이해

### Before: "move"는 메모리에서 데이터를 *옮긴다*

```rust
// ❌ 잘못된 이해
let s1 = String::from("hello");
let s2 = s1;    // "힙의 'hello' 바이트가 새 위치로 이사한다"

// ✅ 실제:
// 힙의 'hello'는 절대 움직이지 않는다.
// 단지 String 헤더(ptr, len, cap 24바이트)가 s1에서 s2로 비트 복사된다.
// 그리고 컴파일러가 s1을 "사용 불가" 상태로 표시한다.
// → 힙 데이터는 한 자리, 소유자만 바뀜.
```

### Before: i32도 move 되니까 두 번 못 쓴다

```rust
// ❌ 잘못된 이해
let x = 5;
let y = x;
println!("{}", x);  // "x는 move 됐으니 못 쓰는 거 아닌가?"

// ✅ 실제:
// i32는 Copy 트레이트를 구현 → 대입 시 *복사*가 일어난다.
// x도 y도 둘 다 살아 있다.
// Copy의 조건: 모든 비트를 그대로 복제해도 안전한 타입 (해제 책임이 없는 타입).
// i32, bool, char, f64, &T (불변 참조), (T, U) 등 Copy 타입의 튜플 — 모두 Copy.
// String은 힙 버퍼 소유권이 있으니 Copy가 아니다.
```

### Before: move는 함수에 넘길 때만 일어난다

```rust
// ❌ 잘못된 이해
// "변수 대입은 그냥 alias, 함수에 넘길 때 진짜 move"

// ✅ 실제:
// move는 *모든 값 전달 위치*에서 일어난다:
//   - let 바인딩      let b = a;
//   - 함수 인자       f(a)
//   - 함수 반환       fn g() -> String { s }
//   - 구조체 필드 대입 Foo { name: a }
//   - match 패턴      match v { Some(x) => ..., None => ... }
//   - 클로저 캡처     move || use(a)
//   - 컬렉션 push     vec.push(a)
// 모두 동일 규칙. Copy면 복사, 아니면 이동.
```

---

## ✨ 올바른 이해와 패턴

### After: move = "비트 복사 + 원본 무효화"

```
move의 정확한 의미:
  1. 값의 *비트 표현* (스택 위 바이트들)을 새 위치에 복사
  2. 원본 바인딩을 "moved-from" 상태로 마킹
  3. 원본의 drop 책임도 새 소유자에게 이전
  4. moved-from 변수에 접근하면 컴파일 에러 (E0382)

즉:
  - 메모리에서 일어나는 일: 스택 비트 복사 (struct sizeof 만큼)
  - 타입 시스템에서 일어나는 일: 소유권 이전 표시
  → 런타임 코스트는 비트 복사 한 번, 타입 검사는 컴파일 타임에 종료
```

```rust
let s1 = String::from("hi");
let s2 = s1;
// println!("{}", s1);  // ❌ error[E0382]: borrow of moved value: `s1`

// 그러나:
let x = 5;
let y = x;
println!("{} {}", x, y);  // ✅ 5 5 — i32는 Copy
```

### After: Copy 트레이트는 "drop 없는 타입"의 예외

```
Copy 가능 조건:
  - Drop 트레이트를 구현하지 않음
  - 모든 필드도 Copy
  - 결과: "비트 복사가 의미적으로도 안전"

Copy 타입 예:
  - i32, u64, f64, bool, char    — 원시 타입
  - &T, *const T, *mut T          — 포인터 (참조 자체)
  - [T; N]                        — T가 Copy면 배열도 Copy
  - (T, U)                        — 모든 필드 Copy면 튜플도 Copy
  - 사용자 정의 #[derive(Copy, Clone)] struct (필드가 모두 Copy일 때만)

Copy 불가 (이동만 가능) 타입 예:
  - String, Vec<T>, Box<T>        — 힙 소유
  - File, Mutex<T>                — 자원 소유
  - &mut T                        — 가변 참조 (유일성 보장 필요)
```

ASCII 다이어그램.

```
case A — String (move):

  let s1 = String::from("hello world");

              스택                           힙
  ┌──────────────────────────┐      ┌──────────────────┐
  │ s1: String               │      │ "hello world"    │
  │   ptr ──────────────────┼─────► │ (UTF-8 11 bytes) │
  │   len = 11               │      │                  │
  │   cap = 16               │      └──────────────────┘
  └──────────────────────────┘

  let s2 = s1;          // 스택 24바이트 복사, s1을 무효화

              스택                           힙
  ┌──────────────────────────┐      ┌──────────────────┐
  │ s1: (invalid, no drop)   │      │ "hello world"    │
  │                          │  ┌──► │                  │
  │ s2: String               │  │   └──────────────────┘
  │   ptr ──────────────────┼──┘
  │   len = 11               │
  │   cap = 16               │
  └──────────────────────────┘

  → 힙의 'hello world'는 한 자리. 소유자만 s2로 이전.
  → 함수 끝에서 s2의 drop만 호출. s1은 drop 안 함 (이미 moved-out).


case B — i32 (Copy):

  let x = 5;
  let y = x;            // x도 y도 모두 5, 둘 다 유효

              스택
  ┌────────────────┐
  │ x: i32 = 5     │   ← 그대로 유지
  │ y: i32 = 5     │   ← 새 자리에 5 복사
  └────────────────┘
```

---

## 🔬 내부 동작 원리 — move는 무엇으로 컴파일되는가

### 1. move의 어셈블리는 단순한 memcpy

```rust
// 비교 대상 1: 값 전달 (move)
fn take(s: String) { drop(s); }

fn make_and_send() {
    let s = String::from("x");
    take(s);
}
```

`rustc -O --emit=asm` 결과 (단순화):

```asm
make_and_send:
    sub   rsp, 32              ; 스택 프레임
    ; String::from("x") 호출
    lea   rdi, [rsp]
    call  String::from
    ; take(s) — String 헤더 24바이트를 인자로 전달 (rdi)
    mov   rdi, [rsp]
    mov   rsi, [rsp+8]
    mov   rdx, [rsp+16]
    call  take                 ; ← move = 레지스터에 비트 복사
    add   rsp, 32
    ret
```

→ "이동"이라는 별도의 명령어는 없다. 인자 전달 = 스택 비트 복사. 그게 전부다.

### 2. 컴파일러 내부 — borrow checker가 추적하는 것

`rustc`는 함수 본문을 MIR로 변환한 뒤 *드롭 추적*과 *움직임 추적*을 한다.

```
let s1 = String::from("hi");
let s2 = s1;
println!("{}", s1);  // ← 에러 발생 지점
```

MIR(개념):
```
_1 = String::from("hi");          // s1 = ...
_2 = move _1;                      // s2 = s1 ← move 마킹
                                   // 이 시점 이후 _1은 "uninitialized" 상태
_3 = &_1;                          // ← _1이 uninit인데 사용 → ERROR
```

빌림 검사기는 각 변수가 "초기화 / moved-out / drop-됨"의 어느 상태인지 추적한다. moved-out 상태에서의 사용은 `error[E0382]`.

### 3. 실제 에러 메시지

```
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:4:20
  |
2 |     let s1 = String::from("hi");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |     println!("{}", s1);
  |                    ^^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let s2 = s1.clone();
  |                ++++++++
```

`rustc --explain E0382`:
```
This error occurs when an attempt is made to use a variable after its
contents have been moved elsewhere.

In Rust, types fall into two categories: Copy types and non-Copy types.
Copy types ... can be duplicated by a simple memcpy.
Non-Copy types ... transfer ownership, leaving the original binding invalid.

To fix this error, consider:
- borrowing instead (use `&value`)
- cloning the value if `Clone` is implemented (`value.clone()`)
- restructuring the code so the value is only used in one location
```

### 4. Copy의 자동 파생

```rust
#[derive(Copy, Clone)]
struct Point { x: i32, y: i32 }

// 컴파일러가 자동 생성:
// impl Copy for Point {}      — marker only, 아무 메서드도 없음
// impl Clone for Point {
//     fn clone(&self) -> Self { *self }   // 비트 복사
// }

let p1 = Point { x: 1, y: 2 };
let p2 = p1;
println!("{}", p1.x);  // OK — p1 살아있음
```

만약 `String` 같은 비Copy 필드가 들어 있으면 `#[derive(Copy)]`가 컴파일 에러를 낸다:

```rust
#[derive(Copy, Clone)]
struct Bad { s: String }
// error[E0204]: the trait `Copy` cannot be implemented for this type:
//               the type `String` does not implement `Copy`
```

→ Copy는 "비트 복사가 의미적으로 안전한지"를 컴파일러가 검증한다.

---

## 💻 실험으로 확인하기

### 실험 1: move 후 사용 에러 직접 재현

```rust
fn main() {
    let v = vec![1, 2, 3];
    let w = v;
    println!("{:?}", v);
}

/* 컴파일:
error[E0382]: borrow of moved value: `v`
  |
2 |     let v = vec![1, 2, 3];
  |         - move occurs because `v` has type `Vec<i32>`...
3 |     let w = v;
  |             - value moved here
4 |     println!("{:?}", v);
  |                      ^ value borrowed here after move
*/

// 고치는 3가지 방법:
fn main_ok_1() {
    let v = vec![1, 2, 3];
    let w = v.clone();           // 깊은 복사 — 새 힙 버퍼 할당
    println!("{:?} {:?}", v, w);
}
fn main_ok_2() {
    let v = vec![1, 2, 3];
    let w = &v;                  // 빌림 — 소유 이전 없음
    println!("{:?} {:?}", v, w);
}
fn main_ok_3() {
    let v = vec![1, 2, 3];
    let w = v;
    println!("{:?}", w);         // v 대신 w만 사용
}
```

### 실험 2: 함수 호출에서의 move

```rust
fn consume(s: String) {
    println!("got: {}", s);
}   // s가 여기서 drop

fn main() {
    let s = String::from("hello");
    consume(s);
    // println!("{}", s);  // ❌ E0382 — s는 consume에 move됨
}
```

해결책 — 빌림으로 함수 시그니처 변경:
```rust
fn consume_ref(s: &String) { println!("got: {}", s); }

fn main() {
    let s = String::from("hello");
    consume_ref(&s);
    println!("{}", s);    // ✅ 여전히 유효
}
```

### 실험 3: Copy 타입의 sizeof 임계점

`Copy`로 만들 수 있는 타입에 크기 제한은 없지만, 큰 Copy 타입은 *모든 이동에서 memcpy*가 일어난다.

```rust
#[derive(Copy, Clone)]
struct Big([u8; 1024]);

fn pass(b: Big) -> u8 { b.0[0] }

fn main() {
    let b = Big([1; 1024]);
    let x = pass(b);    // 1KB가 매번 스택에 복사된다
    let y = pass(b);    // 또 복사
    let z = pass(b);    // 또 복사
    println!("{} {} {}", x, y, z);
}
```

→ Copy는 "허용된 행위"일 뿐이지 "비용 없는 행위"는 아니다. 작은 원시 타입 외에는 신중히. (관용적으로 Copy는 ~16바이트 이하로 권장.)

### 실험 4: 부분 이동(partial move) 관찰

```rust
struct Person {
    name: String,
    age: u32,
}

fn main() {
    let p = Person { name: String::from("Alice"), age: 30 };
    let name = p.name;     // name만 이동
    println!("{}", p.age); // ✅ age는 그대로
    // println!("{}", p.name); // ❌ E0382 — name은 이동됨
    // println!("{:?}", p);    // ❌ 부분 이동된 구조체는 통째로 못 씀
}
```

→ Rust는 구조체의 *필드 단위*로 이동을 추적한다. 컴파일러가 fine-grained 한 단계로 검증한다.

---

## 📊 측정

```
move의 런타임 비용 (각 타입 sizeof만큼의 memcpy):
  i32 move/copy        : 4 바이트 (mov 명령 1개)
  String move          : 24 바이트 (ptr + len + cap, 3 mov)
  Vec<T> move          : 24 바이트 (ptr + len + cap)
  Box<T> move          : 8 바이트 (ptr만)
  &T move              : 8 바이트 (포인터만)
  &mut T move          : 8 바이트
  대형 struct move      : sizeof 만큼 (1KB면 1KB memcpy)

검사 비용:
  컴파일 타임           : 빌림 검사기가 MIR 분석 (전체 빌드의 일부, 수 ms)
  런타임                : 0 — 추적 코드 미생성

vs C++ std::move:
  C++: std::move(x)는 lvalue → rvalue 캐스트. 호출자가 명시적으로 표시.
       이후 x를 쓰면 *컴파일은 통과* — "moved-from state"는 인간 약속
  Rust: 자동으로 이동되고 사용 시도는 컴파일 에러

vs Java reference assignment:
  Java: Buf b = a; → b와 a 모두 같은 객체 alias. GC가 마지막 참조 시점에 수집
        장점 — 공유. 단점 — 누가 진짜 소유자인지 코드에서 불명확.
  Rust: 명시적 빌림(&)으로 공유. 소유는 한 곳, 참조는 여러 곳, 검사 분리.
```

생성 코드 비교:
```
case: fn f(s: String) {} 호출

Rust move          : 3 mov (ptr, len, cap) 인자 레지스터로
C++ std::move      : 동일 (3 mov, 직접 std::move 쓴 경우)
C++ copy ctor     : new 호출 + memcpy(content) + 3 mov → 50~수백 ns
```

---

## 🤔 트레이드오프

```
이동 의미론 채택:
  ✅ 이중 해제·use-after-free가 *컴파일 타임에* 표현 불가능
  ✅ 깊은 복사 비용 없음 (대입은 항상 cheap)
  ✅ 누가 소유자인지 코드만 보면 명확
  ✅ 비메모리 자원도 동일 메커니즘
  ❌ "공유"가 기본이 아니라 추가 표기(&, Rc, Arc) 필요
  ❌ 초보자에게 자연스럽지 않음 (대부분 언어는 reference 또는 copy)
  ❌ Copy/non-Copy 구분이 다양한 자리(인자, 반환, 캡처)에 영향
  ❌ partial move 후 구조체 통째 사용 불가 — 가끔 거추장

언제 clone()이 답인가:
  - 정말 두 독립 사본이 필요 (편집 분기, 캐싱 등)
  - 데이터가 작아서 복사 비용 무시 가능
  - clone() 비용보다 코드 복잡도 줄이는 게 더 가치 있을 때
  → 다만 "빌림 검사기 회피용 clone"은 안티패턴. 빌림으로 해결되는지 먼저 검토

언제 빌림이 답인가:
  - 읽기만 하면 됨 → &T
  - 잠시 수정만 하면 됨 → &mut T
  - 함수 호출 후에도 원래 값을 계속 써야 한다면 거의 항상 빌림이 정답
```

---

## 📌 핵심 정리

```
move의 실체
  1. 스택의 비트 표현을 새 위치에 복사 (값의 sizeof 만큼 memcpy)
  2. 원본 바인딩을 "moved-out" 상태로 표시
  3. drop 책임도 새 소유자에게 이전
  4. moved-out 변수 사용은 컴파일 에러 (E0382)

힙은 절대 움직이지 않는다
  String이 move 돼도 힙 버퍼는 그 자리.
  스택 위 헤더 24바이트만 복사된다.

Copy 트레이트의 의미
  "비트 복사가 의미적으로도 안전한 타입"
  - Drop 미구현
  - 모든 필드가 Copy
  - 결과: 대입 시 복사, 원본도 유효

이동이 일어나는 모든 자리
  let 바인딩, 함수 인자, 반환, 구조체 필드 대입,
  match 패턴, 클로저 캡처, vec.push, send, ...
  → 모든 "값 전달" 자리가 동일 규칙

zero-cost 증명
  move의 어셈블리 = 비트 복사 한 줄
  검사는 컴파일 타임에 완료
  C++ std::move와 동일한 명령어로 컴파일

세 가지 처리 방법
  - clone()  : 깊은 복사 (비용 있음, 두 독립 사본 필요할 때)
  - &T       : 불변 빌림 (읽기만)
  - &mut T   : 가변 빌림 (잠시 수정만, 다음 문서)

다음 문서 예고
  03 → 빌림(Borrow): 소유는 그대로 두고 잠시 참조만,
        "aliasing XOR mutability" 핵심 규칙
```

---

## 🤔 생각해볼 문제

**Q1.** Rust에서 `Vec<String>`을 함수에 move로 넘기면 어셈블리에서 무엇이 일어나는가? 내부의 String들도 각각 move되는가, 아니면 Vec 헤더만 복사되는가?

**Q2.** C++의 `std::move`는 캐스트일 뿐이고 실제 "이동"은 move ctor/move assignment가 한다. Rust의 move는 어떻게 다른가? "implicit"와 "explicit"의 차이가 어떤 안전성 차이로 이어지는가?

**Q3.** 다음 코드는 컴파일된다. 왜인가? 빌림 검사기가 "moved-out" 상태를 추적한다면, 두 번째 사용은 막혀야 하는 것 아닌가?
```rust
fn main() {
    let mut s = String::from("a");
    let t = s;
    s = String::from("b");
    println!("{}", s);  // OK!
}
```

> 💡 **해설**
>
> **Q1.** Vec 헤더(ptr, len, cap = 24바이트)만 스택에서 복사된다. 내부 String들이 살고 있는 힙 버퍼와 그 안의 각 String이 가리키는 또 다른 힙 버퍼들은 *전혀 움직이지 않는다*. 함수 호출 측에서 본 어셈블리는 단순히 `mov`/`push` 몇 줄로 24바이트를 인자 레지스터(또는 스택)에 넘기는 것이다. 이게 Rust move가 "큰 컬렉션도 cheap한 이전"인 이유다. 만약 Vec를 깊은 복사하려면 명시적으로 `.clone()`을 호출해야 하고, 그제서야 Vec의 힙 버퍼와 각 String의 힙 버퍼가 새로 할당·복사된다. 호출자가 비용을 *눈으로 본다*는 것이 Rust 디자인의 일관성이다.
>
> **Q2.** C++ `std::move`는 단순히 lvalue를 rvalue 참조로 *캐스트*한다. 그 뒤 어떤 일이 일어날지는 (a) 받는 쪽의 move ctor/move assignment가 호출되어 "이동 로직"이 실행되거나, (b) 그런 게 정의돼 있지 않으면 copy ctor가 호출되거나, (c) 사용자가 std::move를 *깜빡* 잊어 move가 발생하지 않거나 — 세 갈래로 갈린다. 게다가 std::move 이후 원본을 다시 써도 컴파일은 통과한다. 그 객체가 "valid but unspecified" 상태일 뿐이라는 *문서상 약속*이다. Rust는 정반대다. 모든 값 전달 자리가 자동으로 move(Copy 타입은 자동 복사)이며, move 후 사용은 컴파일 에러로 *물리적으로 막힌다*. 즉 C++의 move는 "프로그래머가 빠뜨리지 않기를 기도하는 협력"이고, Rust의 move는 "타입 시스템이 강제하는 증명"이다. 이 차이가 use-after-move라는 한 종류의 버그 클래스 전체를 컴파일 타임에 제거한다.
>
> **Q3.** 빌림 검사기는 `s`라는 *바인딩 슬롯*의 상태를 추적한다. `let t = s;` 이후 `s` 슬롯은 "uninitialized" 상태가 된다. 그 다음 `s = String::from("b");`는 그 슬롯에 새 값을 *재초기화*하는 것이라 합법이다. 즉 "이동된 변수는 영원히 못 쓴다"가 아니라 "moved-out 상태에서 *읽으면* 에러"가 정확한 규칙이다. *쓰기*로 슬롯을 다시 채우면 그 변수는 다시 살아난다. (단 `let mut`이어야 재대입 가능하다는 별도 조건이 있다.) 마지막 `println!`이 보는 `s`는 새로 대입된 `"b"`이고 더 이상 moved-out이 아니다. 또 함수 끝에서 drop 호출이 정확히 `t`와 새 `s` 각각 한 번씩 일어난다. "moved-out 시점부터 재대입 시점 사이"의 구간에서만 `s`를 읽으려는 시도가 E0382로 거부된다. 이것이 빌림 검사기의 흐름 민감(flow-sensitive) 분석이다.

---

<div align="center">

**[⬅️ 이전: 소유권 모델](./01-ownership-model.md)** | **[다음: 빌림 ➡️](./03-borrow.md)**

</div>

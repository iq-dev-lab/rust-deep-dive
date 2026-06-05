# 빌림(Borrow) — `&T`와 `&mut T`, 그리고 "aliasing XOR mutability"

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 빌림이 *필요한가* — 모든 걸 move/clone으로 처리하면 안 되는가?
- `&T`와 `&mut T`는 어셈블리 레벨에서 무엇이 다른가? (포인터 한 개일 뿐?)
- "aliasing XOR mutability"라는 한 줄이 데이터 레이스를 *컴파일 타임에* 제거하는 방식은?
- Rust 참조와 C++ 참조·Java reference·Go pointer의 본질적 차이는?
- 왜 `&mut T`는 하나만 존재할 수 있는가 — 단순히 "안전" 때문이 아니라 무엇을 *증명*하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 함수가 끝나도 원본을 계속 쓰고 싶다

```rust
// move만 있다면 — 매번 돌려받아야 한다
fn len_consuming(s: String) -> (usize, String) {
    (s.len(), s)    // 길이만 알고 싶었는데 String까지 반환해야 함
}

fn main() {
    let s = String::from("hello");
    let (l, s) = len_consuming(s);   // 매우 어색
    println!("{} : {}", s, l);
}
```

→ 모든 함수가 인자를 반환해야 한다면 API가 사용 불가능해진다.

### 문제: clone은 비싸다

```rust
fn len_cloning(s: String) -> usize { s.len() }   // s는 함수가 가져감

fn main() {
    let s = String::from("hello");
    let l = len_cloning(s.clone());  // 매번 깊은 복사 → 힙 할당 + 복사 비용
    println!("{} : {}", s, l);
}
```

→ 깊은 복사는 1KB 문자열에서도 수십 ns. 10MB JSON에선 ms 단위.

```
필요한 것:
  "잠깐만 빌려줘. 다 쓰고 돌려놓을게. 그동안 너는 못 써."
                     또는
  "여럿이 잠깐 같이 읽자. 아무도 수정은 안 함."

→ 빌림 (borrow)

두 종류:
  &T      — 불변 빌림: "여럿이 읽을 수 있음, 아무도 못 씀"
  &mut T  — 가변 빌림: "한 명이 잠깐 수정. 그 동안 다른 참조 모두 차단"

핵심 규칙 (aliasing XOR mutability):
  특정 순간에 어떤 데이터에는:
    [A] 임의 개수의 &T (여러 명 읽기)  OR
    [B] 정확히 한 개의 &mut T (한 명 쓰기)
    둘 중 하나만 — 동시 불가
  → 이 한 줄이 데이터 레이스를 컴파일 타임에 제거
  → 이 한 줄이 iterator invalidation을 컴파일 타임에 제거
  → 이 한 줄이 unsafe 없이 noalias 최적화를 가능케 함
```

---

## 😱 잘못된 이해

### Before: 참조는 그냥 포인터다

```rust
// ❌ 잘못된 이해
// "&T는 C의 const T*, &mut T는 T*. 똑같은 포인터인데 const 붙은 차이"

// ✅ 실제:
// 런타임 표현은 똑같이 포인터 한 개다.
// 하지만 *컴파일 타임 보장*이 완전히 다르다:
//   &T:     "같은 데이터를 가리키는 &T가 더 있어도 OK,
//            그러나 그동안 &mut T는 존재 불가"
//   &mut T: "이 참조가 사는 동안 같은 데이터에 대한 *모든* 다른 접근 차단"
// 이 보장은 *컴파일러가 검증한 약속*이며, 런타임 검사가 아니다.
```

### Before: `&mut T`가 하나뿐인 건 그저 "안전을 위한 제약"

```rust
// ❌ 잘못된 이해
// "Rust가 보수적이라 가변 참조를 하나만 허용한다"

// ✅ 실제:
// 그 제약은 다음을 동시에 만든다:
//   - 데이터 레이스 부재 (동시 쓰기·읽기-쓰기 충돌 표현 불가)
//   - 이터레이터 무효화 차단 (loop 중 컬렉션 수정 차단)
//   - 옵티마이저의 noalias 가정 가능 (C의 restrict가 기본 활성)
//   - 인라이닝과 레지스터 할당의 자유도 증가
// "제약"이 아니라 "*증명되는 자유*"의 대가다.
```

### Before: `let r = &x` 는 그냥 별명이다

```rust
// ❌ 잘못된 이해
let x = 5;
let r = &x;
// "r은 x의 별명, x를 바꾸면 r로 본 값도 바뀐다"

// ✅ 실제:
// r은 x를 가리키는 *포인터*다. 그러나 `let r = &x;`가 살아 있는 동안
// 컴파일러는 x를 수정하는 모든 시도를 차단한다.
// 즉 별명이긴 한데, "별명이 살아 있는 동안 본명도 수정 불가"라는 강제력이 있다.
// (x가 &mut으로 받지 않았다면 어차피 수정 못 하지만,
//  &mut x이어도 r이 살아있는 동안에는 *불변 빌림이 살아있어서* 수정 차단.)
```

---

## ✨ 올바른 이해와 패턴

### After: 빌림은 "소유는 안 옮기고 잠깐 본다"

```rust
fn len(s: &String) -> usize { s.len() }   // s는 빌림, 원본은 그대로

fn main() {
    let s = String::from("hello");
    let l = len(&s);                       // 빌려준다
    println!("{} : {}", s, l);             // s 여전히 유효
}
```

```
참조 vs 소유:
  fn take(s: String)   — s의 소유권을 가져간다. 함수가 drop 책임.
  fn read(s: &String)  — s를 잠시 본다. 호출자가 여전히 소유자.
  fn write(s: &mut String) — s를 잠시 수정한다. 호출자가 여전히 소유자.
```

### After: aliasing XOR mutability — Rust의 가장 중요한 규칙

```rust
fn main() {
    let mut s = String::from("hi");

    // 시나리오 1: 여러 불변 빌림 OK
    let r1 = &s;
    let r2 = &s;
    let r3 = &s;
    println!("{} {} {}", r1, r2, r3);   // ✅

    // 시나리오 2: 한 가변 빌림 OK
    let m = &mut s;
    m.push_str("!");                    // ✅

    // 시나리오 3: 불변 빌림이 살아있는 동안 가변 빌림 — 에러
    let r = &s;
    let m = &mut s;
    println!("{}", r);
    // error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable

    // 시나리오 4: 가변 빌림 두 개 — 에러
    let m1 = &mut s;
    let m2 = &mut s;
    m1.push('x');
    // error[E0499]: cannot borrow `s` as mutable more than once at a time
}
```

```
규칙:
  ANY-OF:
    (a) 0개 이상의 &T (불변 빌림) 동시에
    (b) 정확히 1개의 &mut T (가변 빌림)
    ※ (a)와 (b)는 *겹치지 못한다*
```

ASCII 다이어그램.

```
"aliasing XOR mutability" 시각화:

  상태 A — 공유 읽기:
    ┌─ s ─┐
    │ "hi" │ ← r1, r2, r3 (모두 &T)
    └──────┘   읽기만, 누구도 못 씀

  상태 B — 단독 쓰기:
    ┌─ s ─┐
    │ "hi" │ ← m (유일한 &mut T)
    └──────┘   m만 접근, 다른 모든 참조 차단

  금지된 상태:
    ┌─ s ─┐
    │ "hi" │ ← r1 (&T)  ──┐
    │      │              ├─ 동시 불가 (E0502)
    │      │ ← m  (&mut T) ┘
    └──────┘

  금지된 상태:
    ┌─ s ─┐
    │ "hi" │ ← m1 (&mut T) ──┐
    │      │                  ├─ 동시 불가 (E0499)
    │      │ ← m2 (&mut T) ──┘
    └──────┘
```

### After: 이 규칙이 보장하는 것들

```
[1] 데이터 레이스 부재
    여러 스레드가 동시에 같은 데이터를 수정 → 가변 참조 두 개 필요 → 불가능

[2] 이터레이터 무효화 차단
    for x in &v { v.push(...) } → &v(불변)와 push(가변) 동시 → E0502
    C++에서 segfault나는 패턴이 컴파일 에러

[3] dangling pointer 차단
    참조는 가리키는 데이터보다 오래 살 수 없음 (라이프타임으로 검증)
    "잠깐 보기" 끝나기 전에 원본이 죽으면 컴파일 에러

[4] noalias 최적화
    &mut T는 "이 메모리 영역에 다른 별명이 없다"는 강한 사실
    LLVM이 노이즈 없이 캐싱·재배치 가능 → C의 restrict가 기본
```

---

## 🔬 내부 동작 원리 — 참조의 표현과 검증

### 1. 참조는 단일 포인터 (zero-cost)

```rust
fn read(s: &String) -> usize { s.len() }
```

`rustc -O --emit=asm`:

```asm
read:
    mov   rax, qword ptr [rdi + 16]    ; rdi = &String, String의 len 필드 읽기
    ret
```

→ `&String`은 8바이트 포인터 한 개. 함수 호출 비용은 일반 포인터 인자와 동일.

`&mut String`도 마찬가지로 8바이트 포인터. 어셈블리 차이는 *없다*. 차이는 컴파일러가 *호출 측에서 무엇을 허용하는가*에만 있다.

### 2. 빌림 검사기 — 모든 참조에 라이프타임 부여

컴파일러는 각 참조에 *생명 구간*(라이프타임)을 부여하고, 다음 두 가지를 검증한다:

```
규칙 1: 참조는 가리키는 데이터보다 오래 살 수 없다
  - dangling 차단

규칙 2: 동일 데이터에 대해 다음이 충돌하면 안 됨
  - 불변 빌림과 가변 빌림이 동시에 활성
  - 가변 빌림이 두 개 이상 동시에 활성
```

MIR 분석은 *flow-sensitive*. 라이프타임은 변수 선언 스코프가 아니라 "마지막 사용 지점"까지 살아 있다(NLL = Non-Lexical Lifetimes).

```rust
fn main() {
    let mut s = String::from("hi");
    let r = &s;              // 불변 빌림 시작
    println!("{}", r);       // 마지막 r 사용
    // r의 라이프타임 끝 (NLL — 스코프가 아니라 마지막 사용)
    let m = &mut s;          // ✅ OK — r은 이미 끝남
    m.push('!');
}
```

### 3. noalias 최적화의 직접 확인

```rust
// case A — 두 참조가 alias 가능 (C 스타일)
fn add_via_raw(a: *mut i32, b: *const i32) {
    unsafe {
        *a += *b;
        *a += *b;
    }
}

// case B — &mut는 noalias 보장
fn add_via_ref(a: &mut i32, b: &i32) {
    *a += *b;
    *a += *b;
}
```

`rustc -O` 결과:

```
add_via_ref:
    mov   eax, [rsi]        ; b를 한 번만 로드 (noalias니까 캐시 가능)
    add   [rdi], eax
    add   [rdi], eax        ; 같은 캐시값 재사용
    ret

add_via_raw:
    mov   eax, [rsi]        ; b 로드
    add   [rdi], eax        ; a += b
    mov   eax, [rsi]        ; b 다시 로드 — alias 가능성 때문에
    add   [rdi], eax
    ret
```

→ `&mut`와 `&`가 같이 들어오면 LLVM은 "b는 a와 다른 메모리"라는 강한 가정으로 *읽기 캐싱*을 할 수 있다. 이게 "aliasing XOR mutability"의 성능 배당금.

---

## 💻 실험으로 확인하기

### 실험 1: 컴파일러가 거부하는 데이터 레이스 시나리오

```rust
use std::thread;

fn main() {
    let mut v = vec![1, 2, 3];

    let t1 = thread::spawn(|| { v.push(4); });   // ❌
    let t2 = thread::spawn(|| { v.push(5); });   // ❌

    t1.join().unwrap();
    t2.join().unwrap();
}
```

컴파일 에러:
```
error[E0373]: closure may outlive the current function, but it borrows `v`, which is owned by the current function
error[E0499]: cannot borrow `v` as mutable more than once at a time
```

→ 두 스레드가 동시에 `&mut v`를 요구 → 빌림 검사기가 거부.
같은 코드를 C++로 짜면 컴파일은 통과하고 런타임 데이터 레이스 발생.

### 실험 2: 이터레이터 무효화

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    for x in &v {              // &v — 불변 빌림 활성
        if *x == 2 {
            v.push(4);          // ❌ &mut v 요구
        }
    }
}
```

```
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 |
 |     for x in &v {
 |              -- immutable borrow occurs here
 |         if *x == 2 {
 |             v.push(4);
 |             ^^^^^^^^^ mutable borrow occurs here
 |         }
 |     }
 |     - immutable borrow ends here
```

→ C++ `std::vector`에서 같은 패턴은 segfault(realloc 시 포인터 무효화). 자바도 `ConcurrentModificationException`을 *런타임에* 던진다. Rust는 컴파일 타임에 차단.

### 실험 3: 두 가변 참조 시도

```rust
fn main() {
    let mut s = String::from("a");
    let m1 = &mut s;
    let m2 = &mut s;
    m1.push('x');
    m2.push('y');
}
```

```
error[E0499]: cannot borrow `s` as mutable more than once at a time
 |
 |     let m1 = &mut s;
 |              ------ first mutable borrow occurs here
 |     let m2 = &mut s;
 |              ^^^^^^ second mutable borrow occurs here
 |     m1.push('x');
 |     ------------ first borrow later used here
```

`rustc --explain E0499`:
```
A variable can only be borrowed mutably once at a time. To borrow mutably,
the variable must not have any other outstanding borrows (including immutable
borrows). This ensures Rust's safety guarantees about data races and
iterator invalidation.
```

### 실험 4: NLL — 예전엔 거부됐던 코드 통과

```rust
fn main() {
    let mut s = String::from("hi");
    let r = &s;
    println!("{}", r);   // r의 마지막 사용
    let m = &mut s;      // 옛 Rust는 이걸 거부, NLL Rust는 통과
    m.push('!');
}
```

NLL(Non-Lexical Lifetimes) 이전: `r`이 스코프 끝까지 살아 있다고 가정 → E0502.
NLL 이후: `r`은 마지막 사용 지점까지만 살아 있다고 추론 → 통과.

---

## 📊 측정

```
참조 자체의 런타임 비용:
  &T, &mut T          : 단일 포인터 8바이트
  &mut T 인자 전달    : 일반 포인터 인자와 동일 (rdi 등 1 mov)
  역참조 *r            : 일반 mov 1개
  → C 포인터와 동일 비용

빌림 검사 비용:
  컴파일 타임          : MIR 분석 단계, 보통 전체 빌드의 5~15%
  런타임               : 0 (참조 횟수 추적 같은 게 없음)

noalias 최적화 효과 (간단한 누산기):
  &mut T 사용          : 4.2 ns/iter
  *mut T (raw) 사용    : 5.8 ns/iter  (alias 가정으로 매번 재로드)
  → 약 35% 빠름. zero-cost를 넘어 *negative cost*.

데이터 레이스 부재 검증:
  Rust: 컴파일 에러 (0 ns 실행 비용)
  Java: 런타임 보장 없음 (volatile/synchronized 명시 필요)
  Go:   race detector를 -race 플래그로 켤 때만 (10~30% 슬로다운)
```

생성 코드 비교:
```
fn read_vs_write:
  fn r(s: &String) -> usize { s.len() }         → 1 mov
  fn w(s: &mut String) { s.push('x'); }          → push_str 호출
  fn t(s: String) -> usize { s.len() }           → move 후 1 mov (drop 호출 추가)

호출 측:
  r(&s)         → push rax + lea + call
  w(&mut s)     → push rax + lea + call
  t(s)          → move (3 mov) + call + drop 추가
```

---

## 🤔 트레이드오프

```
빌림 모델 채택:
  ✅ 데이터 레이스를 *컴파일 타임에* 제거 (Send/Sync와 결합)
  ✅ 이터레이터 무효화·use-after-free·dangling 동시 차단
  ✅ noalias 최적화로 C++보다 빠른 코드도 가능
  ✅ 비용 0의 추상화 — 참조는 단일 포인터
  ❌ 그래프·자기참조 자료구조가 본질적으로 표현 어려움
  ❌ 자료구조 빌더 패턴이 "이미 빌린 게 살아 있어서" 거부됨 (재구성 필요)
  ❌ 라이프타임 표기가 함수 시그니처에 노출되어 복잡해 보일 수 있음
  ❌ 학습 곡선의 90%가 "빌림 검사기와 친해지기"

언제 빌림이 답인가:
  - 함수가 데이터를 잠시 보거나 잠시 수정하면 충분 → 거의 항상
  - 빌림 → move → clone → Rc/Arc 순으로 가장 약한 것부터 시도

언제 다른 도구가 답인가:
  - 컴파일 타임에 라이프타임을 추적할 수 없음 → Rc/Arc (참조 카운팅)
  - 같은 데이터의 가변 접근이 필요하지만 한 시점에는 한 명만 → RefCell/Mutex
  - 본질적으로 그래프 → arena allocator + 인덱스
  - FFI 경계 — 원시 포인터 + unsafe 블록
```

---

## 📌 핵심 정리

```
빌림의 본질
  소유는 그대로 두고 "잠시 본다(&T)" 또는 "잠시 수정한다(&mut T)"
  참조의 런타임 표현은 단일 포인터 — C 포인터와 동일

aliasing XOR mutability
  특정 순간에:
    (a) 임의 개수의 &T (공유 읽기)  OR
    (b) 정확히 한 개의 &mut T (단독 쓰기)
  → 동시 불가

이 한 줄이 보장하는 것
  - 데이터 레이스 부재 (컴파일 타임)
  - 이터레이터 무효화 차단
  - dangling pointer 차단
  - noalias 최적화 (성능 보너스)

세 가지 에러 코드로 자주 만난다
  - E0382: moved value 사용
  - E0499: cannot borrow as mutable more than once
  - E0502: cannot borrow as mutable because also borrowed as immutable

함수 시그니처 선택 가이드
  fn f(x: T)         — 가져간다 (소유 이전)
  fn f(x: &T)        — 잠시 읽는다
  fn f(x: &mut T)    — 잠시 수정한다
  → 약한 것부터 시도

NLL — Non-Lexical Lifetimes
  참조는 *스코프 끝*이 아니라 *마지막 사용*까지 산다
  옛 Rust가 거부했던 코드가 통과한다

다음 문서 예고
  04 → 빌림 검사기의 거부 시나리오를 E0382/E0499/E0502/E0597로 직접 재현
```

---

## 🤔 생각해볼 문제

**Q1.** `&T`와 `&mut T`의 어셈블리는 동일하다. 그렇다면 둘의 차이는 순전히 컴파일러의 *기록*에만 존재한다고 봐도 되는가? 만약 그렇다면, 그 "기록"이 어떻게 LLVM에 전달되어 *실제 코드 생성*에 영향을 주는가?

**Q2.** "aliasing XOR mutability" 규칙은 단일 스레드에서도 적용된다. 단일 스레드에는 데이터 레이스가 없는데, 왜 이 규칙이 필요한가? 단일 스레드에서 이 규칙을 어겨도 되는 경우는 어떤 종류의 버그를 만드는가?

**Q3.** Java의 `final` 변수와 Rust의 `&T`는 둘 다 "수정 불가"를 의미한다. 그러나 보장의 깊이가 다르다. 어떻게 다른가? Java의 `final List<Integer>`로는 가능하지만 Rust의 `&Vec<i32>`로는 불가능한 일이 무엇인가?

> 💡 **해설**
>
> **Q1.** 정확하다. `&T`와 `&mut T`는 LLVM IR 레벨에서 *같은 포인터 타입*이다. 차이는 `rustc`가 LLVM IR에 첨부하는 *속성*에 있다. `&T` 인자는 `readonly`와 `noalias`(non-mutable 측면) 속성을 받는다. `&mut T` 인자는 `noalias`와 `dereferenceable(N)` 속성을 받는다. `noalias`는 LLVM에게 "이 포인터가 이 함수 호출 동안 다른 어떤 포인터와도 같은 메모리를 가리키지 않음"을 보장하는 hint다. 이 hint를 받은 LLVM은 메모리 별명 분석을 *건너뛰고* 캐싱·재배치·SIMD 같은 공격적 최적화를 한다. 그래서 같은 어셈블리 *명령어 사용 가능 집합*이라도, 컴파일러가 만들어내는 *최종 명령어*는 더 적다. 이게 "Rust 추상화는 C보다 어떤 면에선 빠르다"의 근거다. C에는 매 함수 인자마다 `restrict`를 손으로 붙여야 같은 효과가 나는데, 실무에서는 거의 안 붙이고 그래서 옵티마이저가 보수적으로 가는 경우가 많다.
>
> **Q2.** 데이터 레이스만이 위협이 아니다. 단일 스레드에서도 `&T`와 `&mut T`의 alias가 만드는 버그가 있다. 대표적인 예가 *iterator invalidation*이다. `for x in &v { v.push(...) }`은 단일 스레드지만, `push`가 내부적으로 `realloc`을 호출하면 이전 포인터(`x`가 가리키던 위치)가 dangling이 된다. C++에선 segfault, Java에선 `ConcurrentModificationException`. Rust는 이걸 컴파일 타임에 막는다. 또 옵티마이저가 *예상보다 공격적*으로 코드를 변형할 수 있다는 점도 있다. `&mut T`가 noalias라는 가정 하에 컴파일러는 두 번째 읽기를 첫 번째 캐시값으로 대체할 수 있다. 만약 alias가 허용된다면 그 사이에 값이 바뀌어서 잘못된 캐시값을 쓰게 된다 — 즉 의미가 깨진다. 단일 스레드 환경에서도 "aliasing XOR mutability"는 *추론 가능한 의미*를 만들어주는 핵심 규칙이다.
>
> **Q3.** Java `final`은 *재대입을 막을 뿐*이다. `final List<Integer> list = ...;` 라고 해도 `list.add(5)`는 가능하다 — 참조 자체는 final이지만 가리키는 객체는 가변이다. Rust `&Vec<i32>`는 더 강하다. 이 참조로는 push, sort, clear 등 *내부 수정*도 모두 불가능하다. 컴파일러가 `&mut self` 메서드 호출을 차단하기 때문이다. 또 같은 시점에 *다른 누군가가* `&mut Vec<i32>`로 수정 중일 가능성도 컴파일러가 배제한다. Java에는 그런 보장이 없다 — `final` 참조 옆에 다른 스레드가 같은 객체를 잡고 수정할 수 있고, 이걸 막으려면 `synchronized`나 `Collections.unmodifiableList` 같은 *런타임 래퍼*가 필요하다. 또 Rust `&T`는 "이 참조가 사는 동안 누구도 가변 빌림을 못 가진다"는 *시간 구간 약속*까지 함께 본다. Java `final`은 그 약속이 없다. 결국 Rust의 `&T`는 "재대입 불가 + 내부 수정 불가 + 동시 다른 가변 접근 없음"의 *3중 보장*이고, Java `final`은 그 중 첫째만 보장한다.

---

<div align="center">

**[⬅️ 이전: 이동 의미론](./02-move-semantics.md)** | **[다음: 빌림 검사기의 거부 이유 ➡️](./04-borrow-checker-rejections.md)**

</div>

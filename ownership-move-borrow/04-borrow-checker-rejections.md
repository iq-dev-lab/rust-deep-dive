# 빌림 검사기의 거부 이유 — E0382·E0499·E0502·E0597을 코드로 재현

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 빌림 검사기가 거부하는 *모든* 시나리오는 결국 어떤 한 가지 명제로 귀결되는가?
- E0382, E0499, E0502, E0597, E0596, E0716, E0507 — 이 일곱 코드는 각각 어떤 종류의 위험을 막는가?
- 같은 코드가 C++/Java에서 컴파일되어 발생하는 *런타임 버그*는 정확히 무엇인가?
- `rustc --explain`의 텍스트가 *왜 그것을 거부하는가*에 대한 충분한 설명을 주는가?
- 검사가 통과하도록 코드를 고치는 *기본 4가지 전략*은?

---

## 🔍 왜 이게 존재하는가

### 문제: "에러는 빌림 검사기와 싸우라는 신호"가 아니다

```
초보의 인식:
  "빌림 검사기가 또 막네. 어떻게든 우회해야지."
  → clone() 남발
  → Rc/RefCell 남발
  → unsafe로 도피

숙련자의 인식:
  "에러 코드는 *왜 거부되었는지*를 정확히 알려준다.
   거부의 본질은 항상 다음 중 하나:
     [1] 데이터 레이스 가능성
     [2] dangling pointer 가능성
     [3] iterator invalidation 가능성
     [4] use-after-free 가능성
     [5] double-free 가능성
   고치는 길은 거의 항상 *재구성*이지 *우회*가 아니다."
```

### 일곱 가지 에러 코드 한눈에

```
E0382 — borrow of moved value
        "이미 옮긴 값을 다시 쓰려 했음" — use-after-move 차단

E0499 — cannot borrow as mutable more than once at a time
        "가변 빌림 두 개 동시" — 데이터 레이스/이터레이터 무효화 차단

E0502 — cannot borrow as mutable because also borrowed as immutable
        "불변과 가변이 동시 활성" — alias-vs-mutation 충돌 차단

E0596 — cannot borrow `x` as mutable, as it is not declared as mutable
        "let x = ... 으로 받았는데 &mut 요구" — 변경 의도 누락

E0597 — borrowed value does not live long enough
        "참조가 가리키는 데이터가 더 빨리 죽음" — dangling 차단

E0716 — temporary value dropped while borrowed
        "임시값이 다음 줄에서 죽는데 그 참조를 보관" — dangling temp 차단

E0507 — cannot move out of borrowed content
        "&T 또는 &mut T에서 소유권을 빼내려 함" — 두 곳에서 동시에 drop 차단
```

---

## 😱 잘못된 이해 (흔한 오해)

### Before: "빌림 검사기는 보수적이라 잘못 막는다"

```rust
// ❌ 인식
// "이 코드 안전한데 검사기가 못 봐서 막는 거야"
// → unsafe로 회피하거나 Rc<RefCell<T>>로 우회

// ✅ 실제:
// 빌림 검사기가 막는 코드 중 *실제로 안전한* 경우는 매우 드물다.
// 대부분의 "false positive"는 *실은 미세한 위험*이 있다.
// NLL과 Polonius는 그런 false positive를 *줄여나가는* 작업이다.
// 막힌 코드의 90%는 재구성이 정답이다.
```

### Before: "에러 메시지가 무슨 말인지 모르겠다"

```rust
// ❌ 인식
// "에러 길고 복잡해. clone() 한두 개 박으면 통과하더라"

// ✅ 실제:
// 에러 메시지는 세 줄로 본질을 알려준다:
//   - "여기서 빌림이 시작됨" (밑줄 -)
//   - "여기서 충돌하는 행위" (밑줄 ^)
//   - "어디서 충돌이 끝남" (마지막 사용)
// 그리고 help가 *고칠 수 있는 방향*을 제시한다.
// `rustc --explain E0XXX`로 *왜 이것이 필요한 검사인지* 확인 가능.
```

### Before: "E0499랑 E0502는 같은 거 아닌가"

```rust
// ❌ 인식
// "둘 다 가변 빌림 못 한다는 거잖아"

// ✅ 실제:
// E0499: 가변 빌림이 *두 개 이상* 동시 — &mut + &mut 충돌
// E0502: 가변 빌림과 불변 빌림이 동시 — &mut + & 충돌
// 막는 위험은 비슷하지만 *어느 종류의 alias*를 잡는지 다르다.
// 에러 코드를 정확히 읽으면 어떤 상태가 만들어졌는지 알 수 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: 모든 거부는 결국 한 명제로 귀결

```
"이 시점에 이 메모리의 안전한 사용 권한을 누가 갖고 있는가?"

  소유자가 권한을 가진다 (drop 책임 포함)
  불변 빌림이 있는 동안에는 — 임의 개수의 읽기 권한 공존
  가변 빌림이 있는 동안에는 — 단 하나의 쓰기 권한, 다른 모든 권한 차단
  소유권을 옮긴 후에는 — 원본은 어떤 권한도 없음
  데이터가 죽은 후에는 — 어떤 참조도 권한이 없음

거부의 본질:
  "이 시점에 두 코드가 동시에 권한을 주장하고 있고, 그게 위험"
```

### After: 거부를 고치는 기본 4가지 전략

```
[전략 1] 재구성 — 빌림의 활성 구간을 줄인다
  let r = &v;
  use(r);
  // r의 마지막 사용 후, 가변 빌림 가능
  let m = &mut v;

[전략 2] 분리 — 빌릴 데이터를 쪼갠다
  // E0499 회피
  let (left, right) = v.split_at_mut(idx);
  // 서로 다른 메모리 영역으로 분리되어 두 개의 &mut 가능

[전략 3] 빌리지 않고 가져가기 (소유 이전)
  fn consume(v: Vec<i32>) { ... }  // 빌림 충돌 자체 없음

[전략 4] 런타임 검사로 미루기 (최후)
  Rc<RefCell<T>>, Arc<Mutex<T>>
  → 컴파일 타임에 추적 불가능한 경우만 사용
```

---

## 🔬 내부 동작 원리 — 일곱 가지 거부 시나리오

### 시나리오 1: E0382 — use after move

```rust
fn main() {
    let s = String::from("hello");
    let t = s;
    println!("{}", s);  // ❌
}
```

```
error[E0382]: borrow of moved value: `s`
 --> src/main.rs:4:20
  |
2 |     let s = String::from("hello");
  |         - move occurs because `s` has type `String`, which does not implement the `Copy` trait
3 |     let t = s;
  |             - value moved here
4 |     println!("{}", s);
  |                    ^ value borrowed here after move
```

`rustc --explain E0382`:
> This error occurs when an attempt is made to use a variable after its contents have been moved elsewhere... To fix this error, consider using clone, borrowing instead, or restructuring the code so the value is only used in one location.

```
막는 위험: use-after-move → double-free (s와 t가 둘 다 drop을 호출해 같은 힙 버퍼 두 번 free)
C++ 동등: 두 unique_ptr이 같은 메모리 가리킴 → 둘 다 delete → UB
고치는 법: 빌림(&s) 또는 clone() 또는 t 대신 s만 사용
```

### 시나리오 2: E0499 — 두 개의 가변 빌림

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let m1 = &mut v;
    let m2 = &mut v;
    m1.push(4);
    m2.push(5);
}
```

```
error[E0499]: cannot borrow `v` as mutable more than once at a time
 |
3 |     let m1 = &mut v;
 |              ------ first mutable borrow occurs here
4 |     let m2 = &mut v;
 |              ^^^^^^ second mutable borrow occurs here
5 |     m1.push(4);
 |     ---------- first borrow later used here
```

`rustc --explain E0499`:
> A variable was borrowed as mutable more than once. Erroneous code example: ... Please note that in Rust, you can either have many immutable references, or one mutable reference. Read more about references in the Rust Book.

```
막는 위험:
  - 두 개의 &mut v가 동시에 push → realloc 발생 시 m1과 m2 중 하나는 dangling
  - 멀티스레드라면 데이터 레이스
C++ 동등: 같은 vector에 두 iterator로 동시 push → segfault
고치는 법:
  - split_at_mut(idx)로 서로 다른 영역으로 분리
  - 빌림을 순차적으로 (m1 다 쓰고 m2 시작)
  - 가변 빌림을 가변 참조 대신 인덱스로 우회
```

### 시나리오 3: E0502 — 가변과 불변의 동시 활성

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let r = &v[0];           // 불변 빌림 시작
    v.push(4);                // 가변 빌림 요구
    println!("{}", r);        // 불변 빌림 마지막 사용
}
```

```
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 |
3 |     let r = &v[0];
 |              - immutable borrow occurs here
4 |     v.push(4);
 |     ^^^^^^^^^ mutable borrow occurs here
5 |     println!("{}", r);
 |                    - immutable borrow later used here
```

`rustc --explain E0502`:
> This error occurs when an attempt is made to borrow a variable as mutable when it has already been borrowed as immutable. ... immutable borrows must finish before mutable borrows begin.

```
막는 위험:
  - push가 realloc하면 r은 dangling pointer
  - 이게 정확히 C++ "iterator invalidation" 버그
C++ 동등:
    auto it = v.begin();
    v.push_back(4);   // it 무효화
    *it;              // UB
고치는 법:
  - r을 *복사*해서 보관 (let r = v[0]; — i32는 Copy)
  - push 먼저, 그 후 빌림
  - v.last_mut() 등 다른 API로 우회
```

### 시나리오 4: E0596 — 불변 바인딩에 가변 빌림 요구

```rust
fn main() {
    let s = String::from("hi");
    let m = &mut s;          // ❌
    m.push('!');
}
```

```
error[E0596]: cannot borrow `s` as mutable, as it is not declared as mutable
 |
2 |     let s = String::from("hi");
 |         - help: consider changing this to be mutable: `mut s`
3 |     let m = &mut s;
 |             ^^^^^^ cannot borrow as mutable
```

`rustc --explain E0596`:
> This error occurs when you try to borrow a value as mutable but the binding is not mutable. ... declaring a variable with `let` means it is immutable by default.

```
막는 위험: 의도하지 않은 수정 (immutable 의도를 명시한 바인딩 보호)
고치는 법: let mut s = ...; 로 선언
```

### 시나리오 5: E0597 — 참조가 데이터보다 오래 산다 (dangling)

```rust
fn main() {
    let r;
    {
        let s = String::from("temp");
        r = &s;                  // ❌ s가 곧 죽는데 r은 더 오래 산다
    }
    println!("{}", r);
}
```

```
error[E0597]: `s` does not live long enough
 |
4 |         let s = String::from("temp");
 |             - binding `s` declared here
5 |         r = &s;
 |             ^^ borrowed value does not live long enough
6 |     }
 |     - `s` dropped here while still borrowed
7 |     println!("{}", r);
 |                    - borrow later used here
```

`rustc --explain E0597`:
> This error occurs when a borrow has a longer lifetime than the value it points to. ... To fix, ensure that the value lives at least as long as the longest borrow of it.

```
막는 위험: dangling pointer
  - s가 drop된 뒤 r은 해제된 메모리를 가리킴
  - 그 메모리는 곧 다른 데이터로 덮일 수 있음
C++ 동등:
    string* r;
    { string s = "temp"; r = &s; }
    cout << *r;   // UB, 종종 출력은 잘 나오지만 위험
고치는 법:
  - s를 더 바깥 스코프에서 선언
  - 참조 대신 소유권 이전 (r = s;)
```

### 시나리오 6: E0716 — 임시값에 대한 참조

```rust
fn main() {
    let s = String::from("hi");
    let r: &str = &s.clone();    // ❌ s.clone()의 결과는 임시값
    println!("{}", r);
}
```

(실제로 위 코드는 NLL과 임시 lifetime 확장으로 통과하기도 한다. 더 확실한 예:)

```rust
fn get_str() -> String { String::from("hi") }

fn main() {
    let r: &str = &get_str();
    let v = vec![1];                // 같은 줄 아님 — r의 임시는 ;에서 죽음
    println!("{} {:?}", r, v);
}
```

(이것도 임시 lifetime 확장 케이스. 더 명확한 dangling 예:)

```rust
fn main() {
    let r = {
        let s = String::from("hi");
        &s
    };
    println!("{}", r);
}
```

```
error[E0597]: `s` does not live long enough
```

`rustc --explain E0716`:
> A temporary value is being dropped while a borrow is still in active use... ensure the temporary lives long enough by binding it to a variable.

```
막는 위험: temporary가 표현식 끝에서 죽는데 그 참조를 보관하는 경우
고치는 법: let bound = expr; let r = &bound; — 임시를 명명된 바인딩으로 만든다
```

### 시나리오 7: E0507 — 빌린 곳에서 move 시도

```rust
fn take(s: String) {}

fn process(v: &Vec<String>) {
    take(v[0]);   // ❌ &Vec에서 소유권을 빼낼 수 없음
}
```

```
error[E0507]: cannot move out of index of `Vec<String>`
 |
4 |     take(v[0]);
 |          ^^^^ move occurs because value has type `String`,
 |               which does not implement the `Copy` trait
help: consider borrowing here
  |
4 |     take(&v[0]);
  |          +
```

`rustc --explain E0507`:
> You tried to move out of a value which was borrowed. ... Moving out of borrowed content would leave the borrowed location with an invalid value... the borrow checker prevents this.

```
막는 위험:
  - &Vec에서 String을 꺼내가면 Vec 안에는 "구멍"이 남음 (uninit memory)
  - Vec의 drop이 그 구멍에 접근하면 UB
고치는 법:
  - clone (take(v[0].clone()))
  - 참조만 빌리기 (take(&v[0]) — 시그니처 변경)
  - Vec 통째로 가져가기 (fn process(v: Vec<String>))
  - swap_remove / mem::take 사용 (인덱스 자리에 다른 값을 즉시 채움)
```

ASCII로 본 거부 매트릭스:

```
                  ┌────────── 데이터 상태 ──────────┐
참조 시도         │ 살아있음 │ moved-out │ drop됨   │
─────────────────┼─────────┼───────────┼─────────┤
  &T (불변)        │   OK     │  E0382    │  E0597  │
  &T (이미 &mut)   │  E0502   │   N/A     │  N/A    │
  &mut T (이미 &T) │  E0502   │   N/A     │  N/A    │
  &mut T(이미&mut) │  E0499   │   N/A     │  N/A    │
  move T           │  OK*     │  E0382    │  N/A    │
  move from &T     │  E0507   │   N/A     │  N/A    │

  * 단, mut 바인딩이거나 변수 자체는 OK; &mut T에서의 move도 E0507
```

---

## 💻 실험으로 확인하기

### 실험 1: E0502를 만드는 가장 짧은 코드

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    v.push(4);
    println!("{}", first);
}
```

`cargo build` → E0502.

같은 코드 C++:
```cpp
std::vector<int> v = {1,2,3};
int* first = &v[0];
v.push_back(4);          // realloc 가능
std::cout << *first;     // UB — 운 좋으면 1, 운 나쁘면 segfault
```

같은 코드 Java:
```java
List<Integer> v = new ArrayList<>(List.of(1,2,3));
Iterator<Integer> it = v.iterator();
it.next();
v.add(4);
it.next();  // ConcurrentModificationException 런타임에 던짐
```

→ Rust는 컴파일 타임, C++는 UB, Java는 런타임 예외.

### 실험 2: split_at_mut으로 E0499 회피

```rust
// ❌ 거부
fn main() {
    let mut v = vec![1, 2, 3, 4];
    let a = &mut v[0];
    let b = &mut v[1];   // E0499
    *a += 1;
    *b += 1;
}

// ✅ 통과
fn main() {
    let mut v = vec![1, 2, 3, 4];
    let (left, right) = v.split_at_mut(1);
    let a = &mut left[0];
    let b = &mut right[0];
    *a += 1;
    *b += 1;
    println!("{:?}", v);
}
```

`split_at_mut`은 내부적으로 `unsafe`를 사용하지만, **API의 시그니처로** "두 슬라이스는 서로 겹치지 않는다"는 사실을 컴파일러에 약속한다. 그래서 두 개의 가변 빌림이 합법이 된다.

### 실험 3: E0597 — 라이프타임이 다른 두 변수

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long string");
    let r;
    {
        let s2 = String::from("short");
        r = longest(&s1, &s2);
        println!("inside: {}", r);
    }
    // println!("outside: {}", r);  // ❌ E0597 — s2가 죽었는데 r이 가리킬 수 있음
}
```

라이프타임 추론: `longest`의 반환은 `'a`. `'a`는 두 인자의 *교집합 라이프타임*. s2가 죽으면 반환값을 더 이상 살릴 수 없다.

### 실험 4: NLL이 없을 때 거부됐던 코드

```rust
fn main() {
    let mut s = String::from("hello");
    let r = &s;
    println!("{}", r);   // r의 마지막 사용
    s.push_str(" world"); // 옛 Rust: E0502, 현재 Rust: OK
    println!("{}", s);
}
```

옛 컴파일러: `r`의 라이프타임이 스코프 끝까지 → push_str의 가변 빌림과 충돌.
NLL: `r`의 라이프타임이 마지막 사용까지 → 통과.

`rustc 1.31`(2018) 이후 NLL이 기본 활성.

---

## 📊 측정

```
거부 검사의 비용:
  컴파일 타임          : 빌림 검사 단계가 전체 빌드의 5~15% 차지
  실행 파일에 미치는 영향: 0 (검사는 빌드 후 사라짐)
  런타임 오버헤드     : 0

검사가 처리하는 시나리오 분포 (rustc 자체 컴파일 기준 통계):
  대부분의 거부 (90%+) : 흐름 분석으로 명확한 충돌
  까다로운 라이프타임  : 함수 시그니처 라이프타임 표기로 해결
  진짜 false positive  : 1% 미만, 보통 Polonius로 통과 가능

이게 막아주는 버그 (CVE/실제 사례 통계, Microsoft 보고):
  C/C++ 보안 취약점의 ~70%가 메모리 안전 문제
  → use-after-free, double-free, buffer overflow, dangling pointer
  → 빌림 검사기 + 인덱스 검사로 이 카테고리 대부분 제거
```

검사 정밀도의 진화:
```
Rust 1.0 (2015): Lexical lifetimes — 스코프 단위 분석
Rust 1.31 (2018): NLL (Non-Lexical Lifetimes) — 마지막 사용까지
이후: Polonius (실험) — 더 정밀한 데이터플로우 분석
```

---

## 🤔 트레이드오프

```
빌림 검사기의 거부 모델 채택:
  ✅ 메모리 안전 버그 카테고리 대부분 컴파일 타임에 제거
  ✅ 런타임 비용 0
  ✅ 에러 메시지가 *왜 위험한지* 함께 알려줌
  ✅ rustc --explain으로 학습 가능
  ❌ 학습 곡선 — 처음 6개월은 거부가 잦음
  ❌ 일부 안전한 패턴이 표현 어려움 (그래프, 자기참조)
  ❌ 함수 시그니처에 라이프타임이 노출되어 복잡해 보임
  ❌ Polonius 이전의 false positive (점차 줄어듦)

언제 빌림 검사기와 "싸우지" 말아야 하나:
  - 거부 이유를 모른 채 unsafe로 회피 → 항상 안티패턴
  - clone 남발 → 가끔 답이지만 보통은 재구성이 정답
  - Rc/RefCell 남발 → 컴파일 타임 검사를 런타임으로 미루는 대가 인지

거부와 친해지는 법:
  1. 에러 코드 메모: E0382/E0499/E0502/E0597
  2. rustc --explain E0XXX 자주 읽기
  3. "이 시점에 누가 권한을 갖는가" 라고 물어보기
  4. 재구성 → 빌림 → clone → Rc 순으로 가장 약한 도구 선택
```

---

## 📌 핵심 정리

```
일곱 가지 거부 시나리오
  E0382: use after move — double-free 차단
  E0499: 두 개의 &mut — iterator invalidation 차단
  E0502: &mut + & 동시 — alias-vs-mutation 차단
  E0596: mut 없는 변수에 &mut — 의도 보호
  E0597: 참조가 데이터보다 오래 — dangling 차단
  E0716: temporary가 빌림 중 죽음 — dangling temp 차단
  E0507: &T에서 move — Vec에 구멍 생기는 것 차단

본질
  "이 시점에 어느 코드가 이 메모리의 권한을 가졌는가"
  권한이 충돌하면 거부

C++/Java/Go와 대조
  Rust : 컴파일 타임 거부 (실행 비용 0)
  C++  : 컴파일 통과, 런타임 UB (segfault 또는 silent corruption)
  Java : 컴파일 통과, ConcurrentModificationException (런타임 검사)
  Go   : 컴파일 통과, race detector로 일부만 검출 (-race)

고치는 4가지 전략
  [1] 재구성 (빌림의 활성 구간을 줄임)
  [2] 분리 (split_at_mut, get_disjoint_mut)
  [3] 소유 이전 (빌리지 말고 가져가기)
  [4] 런타임 검사로 미루기 (Rc/RefCell, Arc/Mutex) — 최후

진화의 방향
  Lexical → NLL (Rust 2018) → Polonius (실험)
  → false positive 감소, 진짜 위험은 그대로 차단

다음 문서 예고
  05 → Drop과 소멸 순서 — drop은 정확히 언제, 어떤 순서로 호출되는가
```

---

## 🤔 생각해볼 문제

**Q1.** E0502는 같은 데이터를 가리키는 `&T`와 `&mut T`가 동시에 있을 때 발생한다. 그러나 다음 코드는 통과한다. 왜인가?
```rust
let mut v = vec![1, 2, 3];
let r1 = &v;
let r2 = &v;
println!("{:?} {:?}", r1, r2);
let m = &mut v;
m.push(4);
```

**Q2.** `split_at_mut`은 내부적으로 `unsafe`를 쓴다. 그런데 안전 API로 노출되어 있다. 그 안전성의 *증명*은 무엇인가? 빌림 검사기는 어떻게 두 슬라이스가 겹치지 않는다는 사실을 *모르고도* 통과시키는가?

**Q3.** 다음 코드는 `error[E0597]: borrowed value does not live long enough` 를 만든다. 이걸 *없애지 않고* 위험만 제거하려면 어떻게 해야 하는가?
```rust
fn pick<'a>(v: &'a Vec<String>, idx: usize) -> &'a String {
    &v[idx]
}
fn main() {
    let r;
    {
        let v = vec![String::from("a")];
        r = pick(&v, 0);
    }
    println!("{}", r);
}
```

> 💡 **해설**
>
> **Q1.** NLL(Non-Lexical Lifetimes) 덕분이다. `r1`과 `r2`는 마지막으로 `println!`에서 사용된 시점까지만 살아 있다. 그 줄 이후로 r1, r2의 라이프타임이 *끝난다*. 그 다음 줄 `&mut v`는 이미 종료된 불변 빌림과 충돌하지 않으므로 통과. 옛 Rust(1.0~1.30)는 lexical lifetimes를 사용해 r1, r2가 함수 끝(또는 그 스코프 끝)까지 산다고 가정했고, 따라서 이 코드를 E0502로 거부했다. NLL은 "마지막 사용 후엔 죽었다고 본다"는 흐름 민감 분석으로 이 false positive를 제거했다. 즉 빌림 충돌은 *시간적으로 겹쳐야* 발생하는데, 컴파일러가 그 시간을 더 정밀하게 추적하게 됐다.
>
> **Q2.** `split_at_mut(idx)`의 시그니처는 `fn split_at_mut(&mut self, idx: usize) -> (&mut [T], &mut [T])`이다. 빌림 검사기는 이 함수 본문을 *보지 않는다*. 시그니처만 보고 다음과 같이 추론한다: "함수가 두 개의 `&mut [T]`를 *반환*하니, 이 두 참조는 서로 다른 메모리를 가리킨다." 이 추론은 라이프타임이 같다는 사실과 두 참조가 동일 호출에서 분기된 사실에 기반한다. 함수 내부의 `unsafe` 블록은 "정말로 두 슬라이스가 겹치지 않게 만들 책임은 *나(함수 작성자)*에게 있다"는 약속을 풀어준다. 작성자가 이 약속을 지키지 않으면 (예: 같은 인덱스에서 시작하는 두 슬라이스를 반환) UB가 된다. 즉 `split_at_mut`의 안전성 증명은 (a) `slice::from_raw_parts_mut`로 만든 두 슬라이스가 겹치지 않음을 `idx`와 길이 검사로 보장하고, (b) 그 보장을 안전한 시그니처로 *외부에 노출*하는 두 단계로 구성된다. 빌림 검사기는 외부 시그니처만 신뢰하고 통과시키며, 내부 불변식은 사람이 검토한다. 이것이 "안전 추상화로 unsafe를 감싸는" Rust 디자인의 본보기다.
>
> **Q3.** 두 가지 깔끔한 방향이 있다. 첫째, `r`이 빌림 대신 *소유*를 갖게 한다. `pick`의 시그니처를 `fn pick(mut v: Vec<String>, idx: usize) -> String { v.remove(idx) }`로 바꾸거나, 호출 측에서 `r = pick(&v, 0).clone();` 처럼 복사한다. 어느 쪽이든 `r`은 더 이상 `v`에 의존하지 않으므로 `v`가 죽어도 안전하다. 둘째, `v`의 스코프를 `r`보다 더 길게 만든다. 안쪽 블록을 없애고 `v`도 바깥 스코프에서 선언하면 `r`이 가리키는 데이터가 충분히 오래 산다. 두 방향이 본질적으로 다른 선택이다 — 전자는 "공유는 안 한다, 가져간다" (그래서 `r`의 의미가 살아남는다), 후자는 "공유한다, 그러나 데이터의 생명을 늘려 안전하게" (그래서 빌림 검사기가 통과한다). 핵심은 에러 메시지를 "검사기가 트집 잡는다"가 아니라 "이 코드는 *진짜로* dangling을 만든다"로 받아들이는 것이다. r이 가리키는 String은 v의 힙 버퍼 안에 있다 → v가 죽으면 그 버퍼는 free → r은 free된 메모리를 가리킨다. 어느 쪽으로 고치든 이 위험이 사라져야 통과한다.

---

<div align="center">

**[⬅️ 이전: 빌림](./03-borrow.md)** | **[다음: Drop과 소멸 순서 ➡️](./05-drop-order.md)**

</div>

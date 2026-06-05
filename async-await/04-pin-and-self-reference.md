# Pin과 자기참조 — async 상태머신이 이동하면 안 되는 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- async 상태 머신은 *왜* 자기참조가 되는가?
- 자기참조 값이 이동(move)하면 *정확히* 무엇이 깨지는가?
- `Pin<&mut T>`는 *어떤 불변식*을 타입 시스템에 인코딩하는가?
- `Unpin`은 정확히 무엇을 의미하는가 — 왜 대부분 타입은 자동으로 `Unpin`인가?
- `Pin::new`, `Pin::new_unchecked`, `Box::pin`, `pin!` 매크로는 언제 무엇을 쓰나?

---

## 🔍 왜 이게 존재하는가

### 문제: async fn에 자기참조가 등장한다

```rust
async fn capture_self_ref() {
    let s = String::from("hello");
    let r = &s;                        // ← s를 빌림
    yield_now().await;                 // ← 여기서 일시 정지
    println!("{r}");                   // ← 깨어난 후 r 사용
}
```

이 함수가 컴파일러에 의해 enum 상태 머신이 되는 과정 (Ch6-02 복습):

```rust
enum CaptureSelfRef {
    Start,
    AwaitingYield {
        s: String,     // String 객체 자체 (힙 포인터를 들고 있음)
        r: &String,    // ← s 안의 *그 String*을 가리킨다 = 자기참조
        fut: YieldFut,
    },
    Done,
}
```

`r`은 *`s`라는 같은 enum 안의 필드*를 가리킵니다. 이게 자기참조(self-reference)입니다.

### 자기참조 + 이동 = 재앙

```
메모리 상태 (이동 전):
  주소 0x1000: AwaitingYield { s: String("hello"), r: 0x1010 }
                                   ↑ s 시작 = 0x1010
                                            r 값 = 0x1010 ✓ 정확

이 enum 객체 자체를 mem::swap이나 std::mem::take로 *이동*시키면:
  주소 0x2000: AwaitingYield { s: String("hello"), r: 0x1010 }
                                   ↑ s 시작 = 0x2010
                                            r 값 = 0x1010 ✗ 옛 주소!

→ r은 이미 자유 메모리거나 다른 데이터의 주소를 가리킴
→ 다음 poll에서 println!("{r}")은 *dangling reference*
→ UB (undefined behavior)
```

### 해결: "이 값은 더 이상 *이동하지 않는다*"라는 약속

```
[1] 자기참조가 만들어진 *순간 이후*로는
[2] 그 값이 메모리에서 *이동하지 않는다*는 약속이 필요
[3] 이 약속을 *타입 시스템*에 인코딩 → Pin<&mut T>
[4] Pin<&mut T>를 가진 코드는 T를 이동시키는 메서드(mem::swap 등)를 호출 못 함
```

이 약속의 *유일한 강제 수단*이 `Pin`입니다.

---

## 😱 잘못된 이해

### Before: Pin은 메모리에 *고정*시키는 마법이다

```rust
// ❌ 잘못된 이해
let f = Pin::new(&mut fut);
// "이 fut가 이제 메모리에 핀으로 박혔다 — OS가 옮길 수 없다"

// ✅ 실제:
// Pin은 *런타임 메모리 핀*이 아니라 *타입 시스템 마커*다.
// "이 참조를 통해서는 이동 불가" 라는 *컴파일러 규칙*.
// 가상 메모리 페이지가 이동하든 말든 Pin은 관여 안 한다.
// 핵심은: 사용자 코드가 mem::swap 같은 걸로 *T 값을 옮기지 못하게* 막는 것.
```

### Before: 모든 async 코드에 Pin을 명시적으로 써야 한다

```rust
// ❌ 잘못된 이해
async fn caller() {
    let fut = some_async();
    Pin::new(&mut fut).await;  // "이렇게 명시해야 한다"
}

// ✅ 실제:
// .await가 알아서 Pin 처리를 한다. 사용자는 보통 Pin을 *직접 못 보고* 산다.
// Pin이 보이는 건:
//   [1] 직접 Future trait을 impl 할 때 (self: Pin<&mut Self>)
//   [2] 동적 dispatch (Pin<Box<dyn Future>>)
//   [3] 손수 작성한 Future를 다른 함수에 넘길 때
// 그 외엔 async 키워드가 모든 걸 가려준다.
```

### Before: Pin<T>와 Pin<&mut T>는 같은 것이다

```rust
// ❌ 잘못된 이해
// "Pin은 T를 감싸는 wrapper"

// ✅ 실제:
// Pin은 항상 *포인터*에 적용된다: Pin<&T>, Pin<&mut T>, Pin<Box<T>>, Pin<Rc<T>>.
// Pin<T> 같은 건 거의 안 쓴다 (T가 포인터일 때만 의미).
// "T를 가리키는 *어떤 포인터를 통해서는* 이동시킬 수 없다"가 정확한 의미.
// 그 포인터를 *통하지 않는* 다른 경로(예: 직접 소유)가 있다면 그쪽으로는 이동 가능 — 그래서 *생성 시점에* Pin은 보장을 해야 한다.
```

---

## ✨ 올바른 이해와 패턴

### After: Pin의 정의와 핵심 메서드

```rust
// std::pin
pub struct Pin<P> {
    pointer: P,
}

impl<P: Deref> Pin<P> {
    // P가 가리키는 값을 *옮길 수 없는* 종류의 포인터일 때만 안전
    pub unsafe fn new_unchecked(pointer: P) -> Pin<P>;
    
    // Unpin 타입은 안전하게 Pin 생성 가능
    pub fn new(pointer: P) -> Pin<P> where P::Target: Unpin;
}

impl<'a, T: ?Sized> Pin<&'a mut T> {
    pub fn as_mut(&mut self) -> Pin<&mut T>;
    pub fn into_ref(self) -> Pin<&'a T>;
    
    // T: Unpin일 때만 안전하게 가변 참조를 꺼낼 수 있음
    pub fn get_mut(self) -> &'a mut T where T: Unpin;
    
    // T가 !Unpin이어도 꺼낼 수 있지만 unsafe
    pub unsafe fn get_unchecked_mut(self) -> &'a mut T;
}
```

### After: Unpin의 의미 — "이동해도 안전한 타입"

```rust
pub auto trait Unpin {}
// 대부분의 타입은 자동으로 Unpin (i32, String, Vec<T>, ...)
// 자기참조 가능성이 있는 타입만 !Unpin:
//   - async fn이 만드는 익명 Future
//   - generator 같은 컴파일러 생성 상태 머신
//   - PhantomPinned을 필드로 가진 타입
```

```rust
// 사용자가 명시적으로 !Unpin으로 만들기
use std::marker::PhantomPinned;

struct MyFuture {
    value: i32,
    _phantom: PhantomPinned,   // ← 이게 있으면 !Unpin
}
```

### After: Pin 생성 방법 4가지

```rust
// [1] Pin::new — T가 Unpin일 때만 (안전)
let mut x = 42i32;
let p: Pin<&mut i32> = Pin::new(&mut x);   // i32: Unpin ✓

// [2] Pin::new_unchecked — !Unpin도 가능, 안전성 책임 사용자
let mut fut = some_future();
let p: Pin<&mut _> = unsafe { Pin::new_unchecked(&mut fut) };
// SAFETY: fut이 이 시점 이후 이동되지 않음을 사용자가 보장

// [3] Box::pin — 힙 할당과 함께 (가장 흔함)
let p: Pin<Box<MyFuture>> = Box::pin(MyFuture { ... });
// Box가 힙에 두므로 *주소 안정* → 안전하게 Pin

// [4] pin! 매크로 (std::pin::pin, Rust 1.68+)
let fut = some_future();
let p: Pin<&mut _> = std::pin::pin!(fut);
// 스택에 pin 처리 — 변수 fut이 더 이상 접근 불가하게 셰도잉
```

### After: Future::poll에 Pin이 등장하는 이유

```rust
trait Future {
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
    //      ^^^^^^^^^^^^^^^^^^^^
    //      "이 Future가 자기참조여도, 호출자가 Pin을 보장해 줬으니
    //       내 코드 안에서 자기참조 필드를 안전하게 다룰 수 있다"
}
```

→ Future의 poll 시그니처는 *자기참조 가능성*을 인정한 위에 안전성을 약속받는 형태.

---

## 🔬 내부 동작 원리 — 자기참조 codegen과 Pin projection

### 1. 컴파일러가 만드는 자기참조 enum

```rust
async fn ex() {
    let buf = [0u8; 64];
    let slice = &buf[..];
    yield_now().await;
    println!("{}", slice.len());
}

// 컴파일러가 생성 (개념):
enum Ex {
    Start,
    AwaitingYield {
        buf: [u8; 64],
        slice: *const [u8],    // ← &buf[..]를 *상태 머신 내부*에서는 raw ptr로 보관
        fut: YieldFut,
        _pinned: PhantomPinned,
    },
    Done,
}
```

핵심: 컴파일러는 자기참조를 `&` 참조 그대로 보관하지 않고 *raw pointer*로 변환합니다. 그 이유는 *라이프타임 추적의 한계* — `&'a buf` 같은 라이프타임이 *같은 struct 내부*를 가리키는 건 Rust 타입 체계로 표현이 어려워서, raw pointer로 인코딩하고 Pin 불변식으로 안전성을 보장합니다.

### 2. `_pinned: PhantomPinned`의 효과

```rust
// PhantomPinned 필드가 있으면 자동으로 !Unpin
impl !Unpin for Ex {}  // ← 자동 적용

// 결과: Pin<&mut Ex>에서 안전하게 &mut Ex 꺼낼 수 없음
//       (mem::swap, replace 등 이동 불가능)
```

### 3. Pin projection — 일부 필드만 안전하게 접근

```rust
struct MyFut {
    data: i32,             // 자기참조와 무관 — 자유롭게 이동 OK
    inner: SomeFut,        // 내부 Future — pinned 보존 필요
    _pinned: PhantomPinned,
}

impl Future for MyFut {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // SAFETY: 우리는 self를 이동시키지 않고, inner의 Pin 상태를 유지함
        let this = unsafe { self.get_unchecked_mut() };
        
        // data는 그냥 접근 (자기참조 무관)
        this.data += 1;
        
        // inner는 Pin projection — 부모 Pin에서 자식 Pin으로
        let pinned_inner: Pin<&mut SomeFut> = unsafe {
            Pin::new_unchecked(&mut this.inner)
        };
        pinned_inner.poll(cx)
    }
}
```

이걸 매번 손으로 쓰지 않게 `pin-project` 크레이트가 매크로로 자동화합니다.

```rust
use pin_project::pin_project;

#[pin_project]
struct MyFut {
    data: i32,
    #[pin]                  // ← 이 필드는 Pin projection 대상
    inner: SomeFut,
}

impl Future for MyFut {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let this = self.project();   // 매크로가 만든 메서드
        *this.data += 1;
        this.inner.poll(cx)          // 자동으로 Pin<&mut SomeFut>
    }
}
```

### 4. Pin의 불변식 정확히

```
값 V가 Pin<&mut V>로 한 번이라도 만들어졌다면:
  → V의 메모리 위치는 *V가 drop될 때까지* 바뀌지 않는다
  → 단, V: Unpin이면 이 불변식이 *없음* (Unpin이 이를 면제)

이 불변식을 깨려면:
  → unsafe 코드로 raw pointer를 통해 직접 mem::swap 등
  → 사용자가 "약속 위반"을 한 것 → UB
  → 그래서 unsafe 블록에서 의도적으로 안전성을 검증해야 함
```

### 5. 거부당하는 코드 — Pin을 통해 이동 시도

```rust
use std::pin::Pin;

fn try_move(p: Pin<&mut MyFut>) {
    let x = std::mem::take(p.get_mut());  // ❌
}
```

```
error[E0277]: the trait bound `MyFut: Unpin` is not satisfied
   --> src/main.rs:5:25
    |
5   |     let x = std::mem::take(p.get_mut());
    |                              ^^^^^^^ the trait `Unpin` is not implemented for `MyFut`
    |
note: required by a bound in `Pin::<&'a mut T>::get_mut`
```

`get_mut`은 `T: Unpin` 조건이 있고, 우리 `MyFut`은 `PhantomPinned` 때문에 `!Unpin`이라 호출 불가 → 이동이 표현 자체가 안 됨.

### 6. 거부당하는 코드 — Pin<Box<T>>에서 T 빼내기

```rust
let p: Pin<Box<MyFut>> = Box::pin(MyFut { ... });
let m: MyFut = *p;   // ❌ cannot move out of Pin<Box<MyFut>>
```

```
error[E0507]: cannot move out of dereference of `Pin<Box<MyFut>>`
```

`*p`는 `MyFut`를 빼내려 하는데 Pin이 이를 막음 → 컴파일 에러.

### 7. async fn이 생성한 익명 Future는 자동으로 !Unpin

```rust
async fn ex() -> i32 { 42 }

fn main() {
    let mut fut = ex();
    // fut의 타입은 익명. 자동으로 !Unpin (자기참조 가능성 때문)
    
    let pinned = Pin::new(&mut fut);   // ❌
    //                    ^^^^^^^^
    // error: the trait bound `impl Future<Output = i32>: Unpin` is not satisfied
    
    // 해결: Box::pin 또는 pin!
    let mut fut = Box::pin(ex());
    fut.as_mut().poll(...);
}
```

### 8. 자기참조가 *없는* async fn의 최적화

```rust
async fn no_self_ref(a: i32, b: i32) -> i32 { a + b }
```

이 함수는 자기참조가 없습니다. 그러나 컴파일러는 *분석하지 않고* 보수적으로 `!Unpin`으로 만듭니다. 이론적으로 이런 경우 `Unpin` 자동 도출이 가능하지만 *async fn 시그니처의 일관성*을 위해 모두 `!Unpin`으로 통일됩니다.

---

## 💻 실험으로 확인하기

### 실험 1: PhantomPinned로 !Unpin 만들기

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;

struct NoMove {
    data: i32,
    _pin: PhantomPinned,
}

fn main() {
    let mut v = NoMove { data: 0, _pin: PhantomPinned };
    let p = Pin::new(&mut v);   // ❌
}
```

```
error[E0277]: the trait bound `NoMove: Unpin` is not satisfied
```

해결: `Box::pin` 또는 `pin!`.

```rust
let mut v = Box::pin(NoMove { data: 0, _pin: PhantomPinned });
// Box::pin은 힙으로 옮긴 후 Pin을 만들어 줌 → 안전
```

### 실험 2: pin! 매크로로 스택 핀

```rust
use std::pin::pin;

async fn yield_once() {
    tokio::task::yield_now().await;
}

#[tokio::main]
async fn main() {
    let fut = yield_once();
    let mut pinned = pin!(fut);   // 스택에 핀, fut은 이제 셰도잉되어 접근 불가
    // pinned: Pin<&mut _>
    // 이걸 .poll에 넘길 수 있음
}
```

`pin!` 매크로는 변수를 *그 자리에서* 핀하며, 원본 이름을 가려서 *이동 불가*를 강제합니다.

### 실험 3: 자기참조 직접 만들어 보기

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;
use std::ptr::NonNull;

struct SelfRef {
    data: String,
    ptr_to_data: NonNull<String>,
    _pin: PhantomPinned,
}

impl SelfRef {
    fn new(s: String) -> Pin<Box<Self>> {
        let mut boxed = Box::new(Self {
            data: s,
            ptr_to_data: NonNull::dangling(),
            _pin: PhantomPinned,
        });
        let ptr = NonNull::from(&boxed.data);
        boxed.ptr_to_data = ptr;       // ← 자기참조 설정 (Box로 옮겨진 후)
        unsafe { Pin::new_unchecked(boxed) }
    }
    
    fn data(&self) -> &str { &self.data }
    fn referenced(&self) -> &str {
        // SAFETY: pin 불변식으로 ptr_to_data가 가리키는 위치가 유효
        unsafe { self.ptr_to_data.as_ref() }
    }
}

fn main() {
    let s = SelfRef::new(String::from("hi"));
    println!("{} / {}", s.data(), s.referenced());
}
```

이게 async fn 상태 머신 내부에서 컴파일러가 자동으로 하는 일의 *축소판*입니다.

### 실험 4: 거부당하는 코드 — Pin 우회 시도

```rust
async fn fut() { tokio::task::yield_now().await; }

fn try_swap(a: Pin<&mut impl Future>, b: Pin<&mut impl Future>) {
    std::mem::swap(a.get_mut(), b.get_mut());  // ❌
}
```

```
error[E0277]: the trait bound `impl Future<Output = ()>: Unpin` is not satisfied
   --> src/main.rs:4:32
    |
4   |     std::mem::swap(a.get_mut(), b.get_mut());
    |                      ^^^^^^^ the trait `Unpin` is not implemented
```

→ 자기참조 보호 성공.

---

## 📊 측정

```
Pin 비용:
  Pin<&mut T>는 그냥 &mut T와 같은 표현 (런타임 비용 0)
  타입 마커일 뿐 (zero-cost)

Box::pin 비용:
  힙 할당 1회 (~ 50-100 ns)
  Pin trait 디스패치 0

Future 크기 영향:
  PhantomPinned 필드 자체는 0 byte (zero-sized type)
  자기참조 필드 자체가 크기 추가 (raw pointer 분)

자기참조 vs non-자기참조 async fn:
  자기참조 있음: enum size 크고 !Unpin
  자기참조 없음: 컴파일러가 분석 시도하지만 보수적
  → 큰 차이는 sizeof가 아니라 spawn 시 Box::pin 필요 여부

실제로 본 size 예 (Tokio 작업 단위):
  empty async fn:                ~ 4 B
  yield_now 한 번:               ~ 16 B
  HTTP handler (10줄):           ~ 100-300 B
  복잡한 핸들러 (수십 줄):       ~ 1-5 KB
```

---

## 🤔 트레이드오프

```
Pin의 비용:
  ✅ Zero runtime cost — 단순 타입 마커
  ✅ 자기참조 안전성을 컴파일 타임에 증명
  ✅ async fn 사용자는 거의 보지 않고 산다
  ❌ Future trait를 *직접 구현*할 때 syntactic 부담 큼
  ❌ Pin projection은 unsafe (pin-project 매크로로 완화)
  ❌ "Pin이 뭔지" 학습 곡선

대안 1 — Move semantics 변경:
  "self-referential 타입은 이동 불가"를 *언어 자체*가 보장하기
  단점: 기존 move semantics와 충돌, breaking change 거대
  → Rust 1.0 이후라서 사실상 불가능

대안 2 — 항상 힙 할당 (Box):
  자기참조가 있을 만한 타입을 무조건 Box로
  단점: zero-cost 포기, 임베디드 사용 불가
  → 다른 언어들이 선택한 길 (Kotlin Continuation, JS Promise)

Rust의 선택:
  - 기본은 stack (Box 안 함)
  - 자기참조 안전성을 위해 Pin 타입 도입
  - 사용자가 직접 Future impl 안 하는 한 거의 안 보임
  - pin-project, pin! 등 syntactic 도구로 부담 완화

Unpin의 묘수:
  - 대부분 타입은 자기참조 없음 → 자동 Unpin
  - Unpin이면 Pin이 그냥 &mut T처럼 작동
  - 결과: "복잡한 Pin 규칙은 자기참조 타입만의 짐"
```

---

## 📌 핵심 정리

```
자기참조의 위협
  값이 자기 안의 다른 필드를 가리키는 포인터를 가짐
  이 값을 메모리에서 *이동*시키면 포인터가 dangling
  → UB

async fn 상태 머신
  지역 변수가 await 너머 사용되면 enum 필드로
  지역 변수를 가리키는 참조가 await 너머 사용되면 자기참조
  → 자동으로 !Unpin

Pin<P>
  포인터 P를 통한 *이동 불가* 약속
  P: &mut T, Box<T>, Rc<T> 등 어떤 포인터든 가능
  T: Unpin이면 약속이 면제 (이동 가능)

Unpin
  auto trait — 대부분 타입은 자동
  자기참조 가능성 있는 타입만 !Unpin
  명시적으로 PhantomPinned 필드 추가하면 !Unpin

Pin 생성
  Pin::new(p)        — T: Unpin일 때 안전
  Pin::new_unchecked — !Unpin도, 사용자 책임
  Box::pin(x)        — 힙 + Pin, 가장 안전한 방법
  pin!(x)            — 스택 + Pin, 변수 셰도잉

Future::poll
  self: Pin<&mut Self> — 호출자가 Pin을 보장해 줘야 호출 가능
  → 자기참조 안전성의 진입점

Pin projection
  부모 Pin에서 자식 필드의 Pin을 만드는 패턴
  unsafe로 직접 또는 pin-project 매크로 사용

거부 에러
  E0277 — `T: Unpin` is not satisfied (Pin에서 빼내려 할 때)
  E0596 — cannot borrow as mutable (Pin이 보호하는 동안)
```

---

## 🤔 생각해볼 문제

**Q1.** `Box::pin(x)`로 만든 `Pin<Box<MyFut>>`을 다른 함수로 *이동*시키는 건 가능한가? 그러면 Pin의 "이동 금지"는 어떻게 성립하는가?

**Q2.** `tokio::spawn(async { ... })`의 시그니처는 사용자가 Pin을 명시하지 않아도 동작한다. 내부적으로 누가 Pin을 만들어 주는가? `tokio::spawn`이 받는 Future는 왜 `'static`이어야 하는가?

**Q3.** 컴파일러가 *어떤 async fn은 자기참조 없음을 증명할 수 있을 때* 자동으로 `Unpin`으로 만들지 못하는 이유는? 그게 가능하다면 어떤 코드가 더 편리해지는가?

> 💡 **해설**
>
> **Q1.** 가능하다. `Pin<Box<T>>` 자체를 다른 곳으로 옮기는 것은 *T 값을 옮기는 것*과 다르다. Pin이 약속하는 건 "*이 포인터를 통해서 가리키는 메모리 위치의 값*은 안 옮긴다"는 것. `Pin<Box<T>>`를 함수에 넘기면 *Box(=힙 주소를 든 포인터)*가 옮겨지지만 *T가 사는 힙 메모리 그 자체*는 그대로 있다. Box의 본질은 "값이 힙에 있어 주소 안정"이므로, Box를 옮겨도 T는 같은 힙 주소에 머문다 → 자기참조 안전. 이게 `Box::pin`이 가장 흔한 패턴인 이유.
>
> **Q2.** `tokio::spawn`은 내부에서 받은 Future를 `Box::pin`으로 힙에 둔다 (정확히는 작업 단위 wrapper인 `JoinHandle` 내부 구조체에 넣음). 그래서 사용자는 그냥 `async {...}` 블록을 넘기면 됨. `'static`이 필요한 이유는 작업이 *언제 끝날지 모르는데* 어떤 worker로 갈지도 모르므로, 빌린 참조가 만료되기 전에 작업이 끝남을 정적으로 증명할 수 없기 때문이다. 모든 빌린 데이터는 `move` 키워드로 작업 안으로 *옮겨* 가야 한다 (소유권 이전 → `'static`). 이 제약 때문에 작업끼리 데이터를 공유할 땐 보통 `Arc`로 감싸 옮긴다.
>
> **Q3.** 기술적으로는 가능하지만 *복잡하고 위험*. (a) 분석 비용 — 모든 async fn마다 "자기참조 가능성"을 정확히 추적해야 함. (b) ABI 안정성 — 같은 시그니처의 async fn이 어떤 건 Unpin, 어떤 건 !Unpin이면 generic 코드 작성이 *지옥*. (c) 작은 코드 변경이 Unpin → !Unpin 전환을 일으켜 *호환성을 깨뜨림* — 미세한 함수 본문 수정이 라이브러리 API의 의미를 바꿈. 그래서 Rust 팀은 *모든 async fn을 균일하게 !Unpin으로 통일*했다. 가능했다면 `Pin::new(&mut simple_fut)` 같은 코드가 그냥 통과될 수 있어 학습 곡선이 낮아졌겠지만, 일관성을 위해 포기. `pin!` 매크로와 `Box::pin`이 그 대가의 syntactic 부담을 줄여 준다.

---

<div align="center">

**[⬅️ 이전: 실행기와 런타임](./03-executor-and-runtime.md)** | **[다음: Waker와 깨우기 ➡️](./05-waker-and-wakeup.md)**

</div>

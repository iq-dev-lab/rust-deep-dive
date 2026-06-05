# Box — 가장 단순한 힙 할당, 그리고 그것이 푸는 세 가지 문제

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Box<T>`는 정확히 무엇인가? "스마트 포인터"라는 표현은 무엇을 의미하는가?
- 왜 재귀 타입(`enum List { Cons(i32, List) }`)은 컴파일되지 않는가? `Box`가 어떻게 푸는가?
- `Box<dyn Trait>`은 메모리 레이아웃상 무엇인가? fat pointer는 어떻게 생겼는가?
- `Box<T>`는 정말 zero-cost인가? 어셈블리 레벨에서 `*mut T`와 무엇이 다른가?
- C++의 `unique_ptr<T>`, Java의 객체 참조와 무엇이 같고 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제 1: 스택에는 크기가 컴파일 타임에 확정된 값만 올릴 수 있다

```rust
// 우리가 쓰고 싶은 코드
enum List {
    Cons(i32, List),  // ❌ recursive type `List` has infinite size
    Nil,
}

// 컴파일러의 거부:
//   error[E0072]: recursive type `List` has infinite size
//     --> src/main.rs:1:1
//      |
//    1 | enum List {
//      | ^^^^^^^^^
//    2 |     Cons(i32, List),
//      |               ---- recursive without indirection
//      |
//    help: insert some indirection (e.g., a `Box`, `Rc`, or `&`)
//          to break the cycle
//      |
//    2 |     Cons(i32, Box<List>),
//      |               ++++    +

// 왜 거부되는가?
// List의 크기 = max(Cons 크기, Nil 크기)
// Cons 크기  = i32 + List 크기 = 4 + List 크기
// → List 크기 = 4 + List 크기 + α = 무한대
// 스택은 컴파일 타임에 크기를 알아야 push할 수 있다 (sub rsp, N)
```

### 문제 2: 트레이트 객체는 크기를 모른다

```rust
trait Animal { fn speak(&self); }
struct Dog;  struct Cat;
impl Animal for Dog { fn speak(&self) { println!("멍"); } }
impl Animal for Cat { fn speak(&self) { println!("야옹"); } }

// 우리가 쓰고 싶은 코드
let pets: Vec<dyn Animal> = vec![Dog, Cat];
// ❌ the size for values of type `dyn Animal` cannot be known at compilation time

// 왜?
// dyn Animal은 "Animal을 구현한 *어떤* 타입"이다
// Dog 크기 = 0, Cat 크기 = 0, 다른 구현체 크기 = ? — 미정
// Vec의 원소는 같은 크기여야 한다 (인덱스 i의 위치 = base + i * elem_size)
```

### 문제 3: 큰 값을 함수 경계로 옮길 때 스택 복사가 비싸다

```rust
struct Huge { data: [u8; 1_000_000] }   // 1MB

fn process(h: Huge) { /* ... */ }       // 1MB를 스택에 복사? 비효율
fn process(h: Box<Huge>) { /* ... */ }  // 8바이트 포인터만 이동
```

```
요구사항 정리:
  [1] 컴파일 타임에 크기가 정해진 *포인터*가 필요하다
  [2] 가리키는 데이터는 힙에 두어 크기 제약을 우회
  [3] 소유권 의미론은 그대로 유지 (drop 시 자동 해제)
  [4] 추가 메타데이터 없이 raw pointer와 같은 비용

해결: Box<T> = "힙에 할당된 T를 소유하는 단일 포인터"
  - 스택에는 8바이트 포인터만 (64비트 기준)
  - 힙에 T를 할당, drop 시 자동 해제
  - 추가 카운터 없음 — Rc/Arc와의 결정적 차이
```

---

## 😱 잘못된 이해

### Before: Box는 Rc/Arc처럼 참조 카운트가 있다

```rust
// ❌ 잘못된 이해
// "Box도 스마트 포인터니까 카운트로 관리되겠지"

// ✅ 실제:
// Box<T>는 *단독 소유*만 가능하다 (clone 시 새 할당)
// 메모리 레이아웃: 그냥 *mut T 하나 (8바이트)
// drop 시 dealloc 호출 — 카운터 비교 없음
//
// std::mem::size_of::<Box<i32>>()     == 8 (포인터 1개)
// std::mem::size_of::<Rc<i32>>()      == 8 (포인터 1개지만 카운트는 힙에)
// 메모리 *오버헤드*가 다르다 — Box는 페이로드만, Rc는 페이로드 + RcBox<T>{strong, weak, T}
```

### Before: Box<T>는 일반 포인터보다 느리다

```rust
// ❌ 잘못된 이해
// "추상화 계층이 있으니 raw pointer보다 비쌀 것"

// ✅ 실제 (godbolt에서 확인):
fn deref_box(b: &Box<i32>) -> i32 { **b }
fn deref_raw(p: *const i32) -> i32 { unsafe { *p } }

// 둘 다 동일 어셈블리:
//   mov eax, dword ptr [rdi]
//   ret
//
// Box는 "타입 시스템적 wrapping"일 뿐 — 런타임 비용 0
// 비용은 alloc/dealloc (Box::new, drop 시) 뿐
```

### Before: Box<dyn Trait>은 그냥 포인터 하나다

```rust
// ❌ 잘못된 이해
// "Box<dyn Animal>도 8바이트 포인터겠지"

// ✅ 실제:
// std::mem::size_of::<Box<dyn Animal>>() == 16  (64비트)
//
// Box<dyn Trait>은 *fat pointer*:
//   [데이터 포인터 8B][vtable 포인터 8B]
//
// vtable에는: drop fn, size, align, 트레이트 메서드들의 함수 포인터
// dyn 트레이트 호출 = 간접 호출 (런타임 분기, 인라인 불가)
```

---

## ✨ 올바른 이해와 패턴

### After: Box의 세 가지 정당한 용도

```rust
// [용도 1] 재귀 타입 — 크기를 한 단계 떨어뜨려 무한 재귀 차단
enum List {
    Cons(i32, Box<List>),  // ✅ Box 크기는 8B로 고정
    Nil,
}
// 메모리 그림:
//   Cons(1, ─┐)
//            │
//            ▼ 힙
//          Cons(2, ─┐)
//                   │
//                   ▼ 힙
//                  Nil

// [용도 2] 트레이트 객체 보관 — 다양한 구현체를 같은 타입으로
let pets: Vec<Box<dyn Animal>> = vec![Box::new(Dog), Box::new(Cat)];
for p in &pets { p.speak(); }
// Vec의 각 원소는 fat pointer(16B) — 크기가 동일하므로 OK

// [용도 3] 큰 값의 소유권 이동 — 스택 복사 회피
fn process(h: Box<[u8; 1_000_000]>) { /* 힙 1MB는 그대로, 8B만 이동 */ }
```

### After: Box::new는 명시적 힙 할당이다

```rust
let b: Box<i32> = Box::new(42);
//   ┌─ 스택: Box(=*mut i32)
//   │
//   ▼
//   힙: i32(=42)
//
// 컴파일 시 호출되는 것:
//   1) alloc::alloc(Layout::new::<i32>()) → *mut u8
//   2) ptr::write(p as *mut i32, 42)
//   3) Box { ptr: p }
//
// drop 시:
//   1) ptr::drop_in_place(p)   (T가 Drop을 구현했다면)
//   2) alloc::dealloc(p, Layout::new::<i32>())
```

---

## 🔬 내부 동작 원리 — Box<T>의 std 소스와 어셈블리

### 1. Box의 정의 (rustc 표준 라이브러리, 단순화)

```rust
// liballoc/boxed.rs
pub struct Box<T: ?Sized, A: Allocator = Global>(
    Unique<T>,   // *mut T를 감싼 *얇은* wrapper — 소유권 마커
    A,           // 할당기 (Global이면 ZST, 크기 0)
);

// Unique<T>의 정의:
pub struct Unique<T: ?Sized> {
    pointer: NonNull<T>,    // *const T (널 아님 보장)
    _marker: PhantomData<T>, // 소유 의미론을 위한 마커
}

// 핵심 관찰:
//   Box<T> with Global = NonNull<T> + ZST = NonNull<T> 크기
//   → 64비트에서 그냥 8바이트 포인터
//   → repr(transparent)로 *mut T와 ABI 호환
```

### 2. 트레이트 객체의 fat pointer 구조

```rust
// dyn Trait의 메모리 표현 (rustc 컴파일러가 만드는 구조)
#[repr(C)]
struct TraitObject {
    data: *mut (),    // 실제 객체 포인터
    vtable: *const VTable,
}

#[repr(C)]
struct VTable {
    drop_in_place: unsafe fn(*mut ()),  // 소멸자
    size: usize,                         // T의 크기
    align: usize,                        // T의 정렬
    // ... 트레이트 메서드들의 함수 포인터
    method_speak: fn(*const ()),
}

// 즉, Box<dyn Animal>의 실제 크기:
//   std::mem::size_of::<Box<dyn Animal>>() == 16
//
//   스택:
//   ┌─────────────┬───────────────┐
//   │ data: *mut  │ vtable: *const│
//   └──────┬──────┴───────┬───────┘
//          │              │
//          ▼              ▼ (static)
//        힙: Dog       VTable for Dog
//                      ├ drop_in_place
//                      ├ size = 0
//                      ├ align = 1
//                      └ speak: Dog::speak
```

### 3. Box<dyn Trait>::speak() 호출 어셈블리

```rust
fn call_speak(b: &Box<dyn Animal>) {
    b.speak();
}

// godbolt rustc -O 결과 (단순화):
//   call_speak:
//     mov  rax, qword ptr [rdi + 8]   ; vtable 포인터 로드
//     mov  rdi, qword ptr [rdi]       ; data 포인터 로드 (self)
//     jmp  qword ptr [rax + 24]       ; vtable의 speak 슬롯으로 점프
//                                     ; (drop=0, size=8, align=16, speak=24)
//
// 정적 디스패치(제네릭)와 비교:
//   call_speak_static<T: Animal>(t: &T) → inlined to direct call
//   call_speak_dyn(b: &dyn Animal)      → indirect call (jmp [rax+24])
//
// 비용 차이:
//   - 간접 호출은 BTB 미스 시 ~5~20 사이클
//   - 인라인 불가 → 함수 호출 오버헤드 + 레지스터 저장 비용
```

### 4. Box<T>의 niche optimization

```rust
// Option<Box<T>>가 추가 메모리 없이 표현되는 비밀
//
// Box<T>는 내부적으로 NonNull<T>를 쓴다 → null이 *불가능*
// 컴파일러는 이 niche(=불가 값)를 None 표현으로 재활용
//
// std::mem::size_of::<Box<i32>>()         == 8
// std::mem::size_of::<Option<Box<i32>>>() == 8   ← 같다!
//
// 즉 Option<Box<T>>는 raw pointer + null = None 으로 컴파일된다
// → C의 nullable 포인터와 ABI 호환 → FFI에 유용
```

### 5. Drop 흐름 추적

```rust
// Box<T>의 Drop 구현 (단순화)
impl<T: ?Sized, A: Allocator> Drop for Box<T, A> {
    fn drop(&mut self) {
        unsafe {
            // 1) T의 drop_in_place 호출 (T가 Drop을 가진 경우)
            ptr::drop_in_place(self.0.as_ptr());
            // 2) 힙 메모리 해제
            self.1.deallocate(self.0.cast(), Layout::for_value(&*self.0.as_ptr()));
        }
    }
}

// 동작 흐름:
//   { let b = Box::new(MyType { ... }); }
//   끝: b의 스코프 종료
//     → Box::drop 호출
//       → MyType::drop 호출 (있다면)
//       → dealloc 호출
//   → 결정적 해제, GC 불필요
```

---

## 💻 실험으로 확인하기

### 실험 1: 재귀 타입 거부 → Box로 해결

```rust
// src/main.rs
enum List {
    Cons(i32, List),
    Nil,
}

// $ cargo build
// error[E0072]: recursive type `List` has infinite size
//
// 수정:
enum List {
    Cons(i32, Box<List>),
    Nil,
}

fn main() {
    let list = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
}
// ✅ 컴파일 성공
```

### 실험 2: size_of 측정

```rust
use std::mem::size_of;

trait Animal { fn speak(&self); }
struct Dog;
impl Animal for Dog { fn speak(&self) { println!("멍"); } }

fn main() {
    println!("Box<i32>          = {}", size_of::<Box<i32>>());           // 8
    println!("Box<[u8; 1024]>   = {}", size_of::<Box<[u8; 1024]>>());     // 8
    println!("Box<dyn Animal>   = {}", size_of::<Box<dyn Animal>>());     // 16 (fat)
    println!("Option<Box<i32>>  = {}", size_of::<Option<Box<i32>>>());    // 8 (niche!)
    println!("Box<[i32]>        = {}", size_of::<Box<[i32]>>());          // 16 (data + len)
    println!("Box<str>          = {}", size_of::<Box<str>>());            // 16 (data + len)
}
//
// 관찰:
//   Sized T:    Box<T> = 8B (thin pointer)
//   dyn Trait:  Box<T> = 16B (data + vtable)
//   [T] or str: Box<T> = 16B (data + length)  ← 슬라이스도 fat
```

### 실험 3: Box vs raw pointer 어셈블리 비교

```rust
// src/lib.rs
pub fn box_get(b: &Box<i32>) -> i32 { **b }
pub fn raw_get(p: *const i32) -> i32 { unsafe { *p } }

// $ cargo asm --rust mylib::box_get
// $ cargo asm --rust mylib::raw_get
//
// 결과 — 완전히 동일:
//   mov  eax, dword ptr [rdi]
//   ret
//
// 즉 Box의 추상화 비용은 0 (할당/해제 외)
```

### 실험 4: clone은 새 힙 할당

```rust
fn main() {
    let a = Box::new(42);
    let b = a.clone();  // 새 힙 할당, 값 복사
    println!("{:p} vs {:p}", &*a, &*b);  // 다른 주소
}
// Box::clone은 T: Clone일 때만 가능, 데이터 자체를 복제
// → "공유"가 아님 — 공유를 원하면 Rc/Arc
```

### 실험 5: move 후 사용 시도 (E0382)

```rust
fn main() {
    let a = Box::new(42);
    let b = a;              // 소유권 이동 (포인터 한 번 복사 + a 무효화)
    println!("{}", *a);     // ❌
}
// error[E0382]: borrow of moved value: `a`
//   help: consider cloning the value if the performance cost is acceptable
//
// 의미: Box는 *단독 소유* — clone 없이는 한 군데서만 살아있다
```

---

## 📊 측정

```
크기 비교 (std::mem::size_of, 64비트):

  raw pointer *mut T   8 B
  &T (Sized T)         8 B
  Box<T> (Sized T)     8 B
  Rc<T>                8 B (페이로드는 힙)
  Arc<T>               8 B (페이로드는 힙)
  Box<dyn Trait>      16 B  ← fat
  &dyn Trait          16 B  ← fat
  Box<[T]>            16 B  ← fat (data + len)

생성·해제 비용 (jemalloc, 단일 i32):

  Box::new(42)        ~25 ns   (alloc + write)
  drop(box)           ~20 ns   (drop_in_place + dealloc)
  raw alloc/free       동일
  스택 i32 = 42        0.5 ns
  → 힙 할당 비용 = 스택의 50배 이상

역참조 비용 (cargo asm, --release):

  *box                 1 명령어 (mov [rdi])
  *raw                 1 명령어
  → 동일 — wrapping은 zero-cost

호출 비용 비교 (godbolt -O3):

  fn call<T: Trait>(t: &T)         → inline 가능, 직접 호출
  fn call(t: &dyn Trait)           → indirect call (jmp [rax+offset])
  fn call(t: &Box<dyn Trait>)      → 동일 (Box는 deref → dyn으로 동일)

  마이크로벤치 (1억회):
    정적 (제네릭):     80 ms (인라인됨)
    동적 (dyn):       210 ms (간접 호출, BTB 미스 가능)
    Box<dyn>:         215 ms (동일)
```

---

## 🤔 트레이드오프

```
Box<T>가 잘 맞는 상황:
  ✅ 재귀 자료구조 — 명확한 단일 소유 트리 (LinkedList, Tree)
  ✅ 트레이트 객체의 *컬렉션* — Vec<Box<dyn Trait>>
  ✅ 큰 값의 함수 경계 이동 — 스택 복사 회피
  ✅ FFI/null 표현 — Option<Box<T>>가 raw nullable과 ABI 호환

Box<T>가 답이 아닌 경우:
  ❌ 다중 소유자가 필요할 때 → Rc / Arc
  ❌ 빌림 규칙을 우회하고 싶을 때 → Cell / RefCell
  ❌ 작은 값을 매번 새로 박싱 → 성능 함정 (할당 비용)
  ❌ 같은 트레이트의 *단일 구현*만 다룰 때 → 제네릭이 더 빠름

C++ unique_ptr<T>와의 차이:
  공통:
    단독 소유, drop 시 dealloc, 8B 포인터
  차이:
    Box는 *항상* 유효 (Option<Box> 또는 항상 초기화) — null 표현은 Option으로
    unique_ptr는 *null일 수 있음* (디폴트 생성 시) → if(p) 검사 필요
    Box::clone은 deep clone, unique_ptr는 복사 불가 (move-only)

Java 참조와의 차이:
  Java의 모든 객체는 사실상 힙 + GC 추적 포인터
  → 모든 객체가 "Box처럼" 동작하지만 카운터/마크 비용
  → Rust는 *원하는 곳만* Box를 명시 — 스택 우선
  Java: new Foo()  → 매번 힙 + GC ref
  Rust: Foo {..}   → 기본 스택, 명시적 Box::new로만 힙

설계 의도:
  "할당은 가시적이어야 한다"
  → Box::new가 명시적 → 어디서 힙을 쓰는지 코드만 봐도 보인다
  → Java/Python의 "모든 게 힙"과 정반대 철학
```

---

## 📌 핵심 정리

```
Box<T> = 힙에 할당된 T를 단독 소유하는 8바이트 포인터

푸는 문제 3가지:
  1) 재귀 타입의 무한 크기 (한 단계 indirection으로 끊기)
  2) 트레이트 객체의 unsized 문제 (fat pointer 보관)
  3) 큰 값의 스택 복사 회피

메모리 레이아웃:
  Box<T> Sized       = 8B (포인터 1개)
  Box<dyn Trait>     = 16B (data + vtable)
  Box<[T]> / Box<str>= 16B (data + len)
  Option<Box<T>>     = 8B (niche optimization, null = None)

비용:
  역참조      0 (raw pointer와 동일 어셈블리)
  alloc/free  ~20~30ns (jemalloc 기준)
  카운터      없음 (Rc/Arc와의 차이)

Drop 흐름:
  scope 종료 → Box::drop → ptr::drop_in_place(T) → dealloc

대안:
  공유 소유   → Rc / Arc
  내부 가변   → Cell / RefCell
  스레드 공유 → Arc<Mutex<T>>

다음 챕터 예고:
  02 → Rc/Arc — 공유 소유와 참조 카운팅
  03 → Cell/RefCell — 빌림 규칙을 런타임으로 미루기
  04 → Mutex/RwLock — 락이 데이터를 감싸는 설계
```

---

## 🤔 생각해볼 문제

**Q1.** `Box<T>`는 8바이트이고 `Box<dyn Trait>`은 16바이트다. 왜 후자는 두 배인가? 그리고 `Vec<Box<dyn Trait>>`은 정상이지만 `Vec<dyn Trait>`은 왜 불가능한가?

**Q2.** `Option<Box<i32>>`이 `Box<i32>`와 같은 크기(8B)인 이유는? 만약 `Box`가 raw pointer 대신 `Option<NonNull<T>>`처럼 직접 null을 허용했다면 이 최적화가 가능했을까?

**Q3.** `let a = Box::new(5); let b = a;` 이후 `a`를 쓰면 E0382가 난다. 그런데 `let a = 5; let b = a;` 이후 `a`를 써도 에러가 없다. 같은 "대입"인데 왜 행동이 다른가? 컴파일러는 무엇을 기준으로 판단하는가?

> 💡 **해설**
>
> **Q1.** `dyn Trait`은 *어떤* 구현체인지 컴파일 타임에 모른다. 메서드를 호출하려면 "어느 함수를 실제로 부를지" 알아야 하므로 vtable 포인터가 필요하다. 따라서 트레이트 객체는 *fat pointer* — `(data, vtable)` 쌍 — 16바이트가 된다. `Vec<dyn Trait>`이 불가능한 이유는 `dyn Trait`이 `Sized`가 아니기 때문이다(`?Sized` 타입). `Vec`은 원소를 `base + i * size_of::<T>()`로 인덱싱하므로 원소 크기가 컴파일 타임에 고정돼야 한다. `dyn Trait` 자체의 크기는 모르지만 `Box<dyn Trait>`은 *항상 16바이트 fat pointer*다 — 이게 `Sized` → `Vec`에 담을 수 있다. 트레이트 객체를 컬렉션에 넣으려면 반드시 `Box`/`&`/`Rc` 등으로 한 단계 감싸야 하는 이유다.
>
> **Q2.** `Box<T>` 내부는 `Unique<T>` → `NonNull<T>`이고 이는 "null이 아니다"는 *타입 수준 보증*을 가진다. 컴파일러는 enum의 표현(layout)을 선택할 때 이 "불가 비트 패턴"(niche)을 `None` 표현으로 재활용할 수 있다. `Some(Box(p))`는 `p`, `None`은 `null`(=0)로 표현 → 추가 디스크리미넌트 없이 한 워드에 모두 들어간다. 만약 `Box`가 null을 허용했다면 컴파일러는 어느 비트 패턴이 "정상 값"인지 알 수 없으므로 별도 1바이트 태그(+ 정렬 패딩으로 사실상 8바이트)가 필요해진다 → `Option<Box<T>>`는 16바이트가 됐을 것이다. 이는 단지 `Box`만의 이야기가 아니라 `Vec`, `String`, `&T` 등 모든 "null이 아님이 보장된" 타입에 적용되는 일반 최적화다.
>
> **Q3.** 차이는 *타입이 `Copy`를 구현하는가*다. `i32`는 `Copy` 타입이므로 `let b = a;`는 비트 복사이고 `a`는 그대로 유효하다. `Box<i32>`는 `Copy`를 구현하지 *않는다* — 만약 했다면 같은 힙 메모리를 가리키는 두 `Box`가 생기고 둘 다 drop을 호출해 이중 해제가 발생한다. 따라서 `Box`는 *이동(move)* 시맨틱을 따른다: 비트는 복사되지만 원본 변수는 무효화되어 더 이상 접근할 수 없다(E0382). 컴파일러는 "타입이 `Drop`을 구현하거나(또는 `Drop` 타입을 포함) `Copy`를 구현하지 않으면" 자동으로 move를 선택한다. 이 규칙 하나로 이중 해제·UAF가 컴파일 타임에 차단된다 — C++에서 `unique_ptr`의 copy constructor를 명시적으로 삭제하는 것과 같은 효과를, Rust는 *언어 차원의 기본값*으로 강제한다.

---

<div align="center">

**[⬅️ 이전: 표준 트레이트](../types-and-traits/06-standard-traits.md)** | **[다음: Rc/Arc ➡️](./02-rc-and-arc.md)**

</div>

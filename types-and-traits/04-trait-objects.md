# 트레이트 객체와 객체 안전성 — fat pointer, vtable, 그리고 Self의 제약

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `&dyn Trait`은 메모리에서 정확히 어떤 모습이고, 8 + 8 = 16 바이트의 *각각*은 무엇을 가리키는가?
- "객체 안전 규칙"이라는 말이 *vtable 생성 가능성*과 어떻게 직결되는가?
- `fn drop_in_place`는 왜 모든 vtable의 첫 번째 슬롯에 있는가?
- C++ 가상함수의 vtable, Go interface의 itab과 Rust vtable은 무엇이 같고 무엇이 다른가?
- `Sized`/`?Sized` 표기가 객체 안전성을 푸는 우회로가 되는 메커니즘은?

---

## 🔍 왜 이게 존재하는가

### 문제: "타입이 다르지만 같은 행동을 하는 값"을 한 자루에 담기

```rust
// 이종 컬렉션이 필요한 시나리오
let shapes = vec![Circle, Square, Triangle];  // 타입이 다르므로 컴파일 에러

// 해결: 트레이트 객체
let shapes: Vec<Box<dyn Shape>> = vec![
    Box::new(Circle { r: 1.0 }),
    Box::new(Square { s: 2.0 }),
    Box::new(Triangle { b: 3.0, h: 4.0 }),
];

for s in &shapes {
    println!("{}", s.area());   // s는 &Box<dyn Shape> — vtable로 area 호출
}
```

```
설계 문제:

  컴파일 타임에 타입을 알 수 없는 값을 다루려면:
   [1] 그 값이 어디 있는지 — data pointer
   [2] 그 값에 대해 어떤 함수를 부르면 되는지 — 함수 포인터 표
   [3] 그 값을 *해제*하려면 어떻게 하는지 — drop_in_place
   [4] 그 값의 크기와 정렬 — size, align (Drop 호출, dealloc 시 필요)

  → 트레이트 객체 = (data ptr, vtable ptr)
     vtable = [drop_in_place, size, align, method_1, method_2, ...]

  단, 모든 트레이트가 vtable을 만들 수 있는 건 아니다.
  메서드의 *시그니처가 결정 가능*해야 한다.
  → 객체 안전성 규칙
```

---

## 😱 잘못된 이해

### Before: "트레이트 객체는 그냥 포인터다"

```rust
// 잘못된 이해
let p: &dyn Shape = &Circle { r: 1.0 };
println!("{}", std::mem::size_of_val(&p));
// "포인터니까 8 바이트"

// 실제:
// &dyn Shape, &mut dyn Shape, Box<dyn Shape>는 모두 16 바이트 (64-bit)
// 일반 참조 &T는 8 바이트
// 추가 8 바이트는 *vtable 포인터*. 이게 fat pointer.
```

### Before: "객체 안전성은 그냥 컴파일러의 변덕"

```rust
trait Cloneable { fn clone(&self) -> Self; }

let x: Box<dyn Cloneable> = Box::new(7i32);
// "왜 안 되는데? 어쨌든 i32::clone은 호출 가능하잖아"

// 실제:
// vtable 항목으로 fn(&self) -> Self를 넣으려면, 그 함수의 *반환 타입을 컴파일러가 알아야* 한다.
// 그러나 dyn 객체는 *실제 타입을 잃은 상태* — Self가 무엇인지 모른다.
// 반환된 값을 stack에 잡으려면 size_of::<Self>를 컴파일 타임에 알아야 하는데, 그게 불가능.
// 따라서 객체 안전성 규칙: 메서드가 Self를 반환하거나 Self: Sized를 요구하면 vtable에 못 들어감.
```

### Before: "dyn Trait를 쓰면 Java의 instanceof처럼 다운캐스트할 수 있다"

```rust
let s: Box<dyn Shape> = Box::new(Circle { r: 1.0 });
let c: Box<Circle> = s as Box<Circle>;  // ✗ 안 됨
// "Java처럼 캐스트하면 되겠지"

// 실제:
// Rust의 dyn은 *타입 정보가 없다* — vtable에는 메서드 포인터만 있고 "이 타입이 무엇이다"가 없다.
// 다운캐스트가 필요하면 `Any` 트레이트를 명시적으로 추가해야 한다.
// trait Shape: Any { ... }  →  s.downcast_ref::<Circle>()
// Any는 TypeId라는 *명시적 태그*를 vtable에 추가하기 때문.
```

---

## ✨ 올바른 이해와 패턴

### After: 트레이트 객체 = (데이터, vtable) fat pointer

```
&dyn Shape 의 메모리 표현:

  ┌─────────────────────┐  ← 16 바이트 (64-bit)
  │ data_ptr  (8 bytes) │ ──► &Circle (heap 또는 stack)
  ├─────────────────────┤      ┌──────────┐
  │ vtbl_ptr  (8 bytes) │ ──►  │  vtable  │ (정적 영역, 읽기 전용)
  └─────────────────────┘      │ for      │
                               │ Shape    │
                               │ +Circle  │
                               └──────────┘
                               
  vtable 레이아웃 (Rust 현재 구현):
  
  offset 0:  fn(*mut ())             ← drop_in_place::<Circle>
  offset 8:  usize                   ← size_of::<Circle> = 8
  offset 16: usize                   ← align_of::<Circle> = 8
  offset 24: fn(&Circle) -> f64      ← Shape::area
  offset 32: fn(&Circle) -> &'static str  ← Shape::name (기본 메서드 오버라이드 또는 기본)
  ...
```

```rust
use std::mem::size_of;

trait Shape { fn area(&self) -> f64; }
impl Shape for f64 { fn area(&self) -> f64 { *self } }

fn main() {
    let x = 3.14f64;
    let r: &dyn Shape = &x;
    
    println!("&f64       : {} bytes", size_of::<&f64>());        // 8
    println!("&dyn Shape : {} bytes", size_of::<&dyn Shape>());  // 16
    println!("Box<dyn>   : {} bytes", size_of::<Box<dyn Shape>>()); // 16
}
```

### After: 객체 안전성 = "vtable을 만들 수 있는 트레이트"

```
트레이트가 객체 안전(object-safe)하려면 모든 메서드가:

 [1] Self가 *반환 위치*에 나오지 않는다.
      fn clone(&self) -> Self  → ✗
 [2] Self가 *인자 위치*에 나오지 않는다 (단 Self::method가 첫 인자인 경우 제외).
      fn equals(&self, other: Self) -> bool  → ✗
 [3] 메서드에 *제네릭 타입 파라미터*가 없다.
      fn process<T>(&self, x: T)  → ✗  (vtable에 어떤 T용을 넣어야 하나?)
 [4] Self: Sized를 요구하지 않는다.
      fn boxed(self) -> Box<Self> where Self: Sized → 객체에선 안 쓰임 (but trait 자체는 OK)

추가로 트레이트 자체가:
 [5] supertrait가 객체 안전해야 (또는 그 메서드가 객체 안전 위반이 아니어야)
 [6] 연관 타입에는 객체화 시 값을 지정해야 함 (Iterator<Item = T>)

규칙은 결국 같은 한 문장으로 압축된다:
  "vtable의 *각 슬롯*이 *컴파일 타임에 결정된 함수 시그니처*를 가져야 한다."
```

```rust
trait OkTrait {
    fn read(&self) -> u32;             // OK
    fn write(&mut self, x: u32);       // OK
    fn helper(&self) -> u32 { 42 }     // 기본 메서드, OK
    fn factory() -> Self where Self: Sized;   // OK — where Sized로 객체에서 제외
}
// trait OkTrait는 객체 안전. dyn OkTrait 가능.
// factory()는 dyn 객체에선 호출 불가 (Self: Sized 요구)
```

---

## 🔬 내부 동작 원리

### 1. vtable 생성 시점과 위치

```
컴파일러는 *(트레이트 T, 구체 타입 C)* 쌍마다 vtable을 정적으로 생성한다.

vtable for Shape + Circle:
  - 컴파일러가 codegen 단계에서 생성
  - .rodata 섹션에 저장 (읽기 전용)
  - 프로그램 수명 동안 단일 인스턴스 (싱글톤)

let r: &dyn Shape = &c;   // 여기서 vtable 포인터는
                          // .rodata 섹션의 고정 주소를 가리키게 된다
```

### 2. 호출 어셈블리 — 슬롯 인덱스로 indirect call

```rust
fn invoke(s: &dyn Shape) -> f64 { s.area() }
```

```asm
example::invoke:
    mov     rax, qword ptr [rdi + 8]   ; vtable_ptr 로드
    jmp     qword ptr [rax + 24]       ; vtable+24 = Shape::area 슬롯, tail call
```

```
slot offset 계산:
  offset 0   : drop_in_place (항상 첫 슬롯)
  offset 8   : size           (usize)
  offset 16  : align          (usize)
  offset 24~ : 트레이트 메서드들 (선언 순서대로)

→ area는 첫 번째 메서드라 offset 24
→ name은 두 번째 메서드라 offset 32
```

### 3. drop_in_place — 왜 vtable의 첫 슬롯인가

```rust
let b: Box<dyn Shape> = Box::new(Circle { r: 1.0 });
// b가 스코프를 벗어날 때:
//   1) vtable[0] = drop_in_place::<Circle> 호출 → Circle의 Drop 실행
//   2) vtable[1] (size) + vtable[2] (align)으로 dealloc 호출
//
// Circle의 size·align을 *컴파일 타임에 알 수 없는 dyn 상황*에서 dealloc해야 하므로
// vtable에 size/align이 들어있어야 한다.

drop(b);
```

### 4. Self / Sized 의 관계

```rust
// 트레이트 자체엔 Self: ?Sized 가 기본 (dyn 객체화 가능을 위해)
trait Foo {
    fn ok(&self);                                // 객체 안전
    fn not_ok() -> Self;                         // 객체 안전 X (Self 반환)
    fn opt_out() -> Self where Self: Sized;      // 트레이트 자체는 객체 안전 유지 — 이 메서드는 dyn에서 못 부름
    fn generic<T>(&self, t: T);                  // 객체 안전 X
    fn generic_out<T>(&self, t: T) where Self: Sized;  // dyn에서 못 부름, 트레이트는 안전
}
```

```
"where Self: Sized" 의 효과:
  - 그 메서드는 vtable에 *기재되지 않는다*
  - dyn 객체에서 호출 불가
  - 그러나 트레이트 자체는 객체 안전성 유지
  - 단형화된 호출(impl 직접 호출, 또는 T: Foo 제네릭)에선 사용 가능
```

### 5. Rust vtable vs C++ vtable vs Go itab

```
C++ vtable:
  - 각 객체의 *맨 앞 8바이트*가 vtable 포인터 (object-embedded)
  - 메서드만 들어 있음 (drop은 destructor 슬롯으로 별도)
  - 다중 상속 시 *thunk*와 *offset adjustment* 필요 → vtable 복잡해짐

Rust vtable:
  - 객체 자신엔 vtable 포인터 없음 (그래서 size_of::<T> < size_of::<&dyn>)
  - vtable 포인터는 *fat pointer*에 있음
  - 단일 트레이트만 vtable화 (다중은 marker trait만, supertrait는 inline)
  - drop_in_place + size + align + methods 의 단순한 배열

Go itab (interface table):
  - {type, []fn} 쌍 — fat pointer 비슷
  - 캐싱: (interface, concrete type) 쌍의 itab은 런타임에 lazy 생성·캐싱
  - empty interface는 (type, data) 2워드

→ Rust는 vtable이 *정적*(컴파일 타임 생성), Go는 *동적 캐싱*.
   Rust 호출은 indirect call 1회, Go는 itab cache 룩업 + indirect call.
```

### 6. fat pointer 다이어그램 — Box vs &dyn vs &T

```
&T          (thin)         : [data_ptr]                      8 B
Box<T>      (thin)         : [data_ptr]                      8 B (의미는 owned)
&dyn T      (fat)          : [data_ptr | vtbl_ptr]          16 B
Box<dyn T>  (fat)          : [data_ptr | vtbl_ptr]          16 B (의미는 owned)
&[T]        (fat)          : [data_ptr | len]               16 B  ← 슬라이스도 fat
&str        (fat)          : [data_ptr | len]               16 B
```

→ Rust의 fat pointer는 두 가지 형태: `(ptr, vtable)` (trait object), `(ptr, len)` (slice / str).

---

## 💻 실험으로 확인하기

### 실험 1 — fat pointer 크기 직접 측정

```rust
use std::mem::size_of;

trait Speak { fn hi(&self); }

fn main() {
    println!("&i32         : {}", size_of::<&i32>());         // 8
    println!("&dyn Speak   : {}", size_of::<&dyn Speak>());   // 16
    println!("Box<i32>     : {}", size_of::<Box<i32>>());     // 8
    println!("Box<dyn S>   : {}", size_of::<Box<dyn Speak>>()); // 16
    println!("&[u8]        : {}", size_of::<&[u8]>());        // 16
    println!("&str         : {}", size_of::<&str>());         // 16
}
```

### 실험 2 — vtable 슬롯에 직접 접근 (unsafe, 학습 목적)

```rust
trait Op { fn run(&self) -> u64; }
struct A; impl Op for A { fn run(&self) -> u64 { 7 } }

fn main() {
    let a = A;
    let r: &dyn Op = &a;
    
    // fat pointer = (data, vtable)
    let (data, vtbl): (*const (), *const ()) = unsafe { std::mem::transmute(r) };
    println!("data ptr  : {:p}", data);
    println!("vtbl ptr  : {:p}", vtbl);
    
    // vtable layout: [drop, size, align, run]
    unsafe {
        let v = vtbl as *const usize;
        println!("drop fn   : {:p}", *v as *const ());
        println!("size      : {}", *v.add(1));
        println!("align     : {}", *v.add(2));
        println!("run fn    : {:p}", *v.add(3) as *const ());
    }
}
// 출력 예:
// data ptr  : 0x16fdff7e0
// vtbl ptr  : 0x10238a4b0
// drop fn   : 0x10231a430
// size      : 0
// align     : 1
// run fn    : 0x10231a720
```

### 실험 3 — 객체 안전성 위반 에러 모음

```rust
// 위반 1: Self 반환
trait Bad1 { fn make(&self) -> Self; }
fn x(_: Box<dyn Bad1>) {}
// error[E0038]: ... `Bad1` cannot be made into an object
//   note: method `make` references the `Self` type in its return type

// 위반 2: 제네릭 메서드
trait Bad2 { fn each<T>(&self, t: T); }
fn y(_: Box<dyn Bad2>) {}
// error[E0038]: ... 
//   note: method `each` has generic type parameters

// 위반 3: Self를 by-value로 받음
trait Bad3 { fn consume(self); }
fn z(_: Box<dyn Bad3>) {}
// error[E0038]: ...
//   note: method `consume` references the `Self` type in this parameter

// 해결: where Self: Sized 로 그 메서드만 객체에서 빼기
trait Good { fn ok(&self); fn make(&self) -> Self where Self: Sized; }
fn w(_: Box<dyn Good>) {}  // OK — make는 dyn 객체에선 호출 불가지만 trait는 객체 안전
```

```
$ rustc --explain E0038
The trait cannot be made into a trait object.
A "trait object" is a way to refer to a value (or values) of any type
that implements a particular trait. Trait objects are stored behind a
pointer that knows the right vtable for that type.
```

---

## 📊 측정

```
호출 비용 (Apple M1, 1 ns ≈ 3.2 GHz의 ~3 cycles):

  정적 호출 (인라인됨)               : ~0.3 ns   — call 명령 자체가 사라짐
  정적 호출 (인라인 안 됨)           : ~0.7 ns   — direct call + return
  dyn 호출 (L1 캐시 적중)            : ~1.0~1.5 ns
  dyn 호출 (L2 캐시)                 : ~3~5 ns
  dyn 호출 (분기 예측 실패)          : ~10~20 ns

루프 안 호출 1억 회:
  정적: 70 ms   (벡터화 + 인라인)
  동적: 320 ms  (vtable indirect call이 매 반복)
  → 4~5배 차이

vtable 자체 메모리:
  슬롯 4개 (drop, size, align, method 1개) : 32 B
  슬롯 10개 (메서드 7개)                    : 80 B
  → 트레이트 × 구현체 마다 1개 → 보통 무시할 수준
  → 단 *수천 개 구현*하는 라이브러리는 .rodata가 커질 수 있음

fat pointer 메모리:
  Vec<&dyn T> N개 : 16N + Vec 오버헤드
  Vec<&T>     N개 : 8N + Vec 오버헤드
  → dyn 컬렉션은 2배 크기

비교 — Go interface, C++ virtual:

  Go interface dispatch       : ~1.5~3 ns (itab cache 룩업)
  C++ virtual call            : ~1~2 ns
  Java invokevirtual (JIT 인라인 캐시 적중) : ~0.5 ns
  Java invokeinterface (콜드)  : ~3~10 ns
  Rust dyn                    : ~1~1.5 ns (캐시 적중 시)
```

---

## 🤔 트레이드오프

```
dyn Trait 채택:
  ✅ 이종 컬렉션 (Vec<Box<dyn T>>)
  ✅ 플러그인/콜백 — 호출 타입을 런타임에 결정
  ✅ ABI 안정성 (라이브러리 경계)
  ✅ 컴파일 시간·바이너리 크기 절약
  ❌ indirect call → 인라인 불가, 벡터화 기회 상실
  ❌ fat pointer = 16B (참조 2배)
  ❌ 객체 안전성 제약 (Self 반환·제네릭 메서드 불가)
  ❌ 다운캐스트엔 Any 필요

vs 정적 디스패치:
  - 호출 사이트가 적고 hot path → 제네릭
  - 호출 종류 다양·콜드 → dyn

vs 다른 언어:
  - C++ vtable은 객체 내장 → 작은 객체 부담, 다중 상속 복잡
  - Go itab은 런타임 캐싱 → 첫 호출 비용, 단순한 모델
  - Java interface는 JIT 인라인 캐시로 *런타임 단형화* → 핫 경로에선 빠르지만 콜드는 느림
  - Rust dyn은 컴파일 타임 고정 vtable → 일관된 성능
```

---

## 📌 핵심 정리

```
트레이트 객체는 fat pointer
  &dyn T = (data_ptr, vtbl_ptr) — 16 B (64-bit)
  Box<dyn T> = 의미만 owned, 표현은 동일하게 16 B

vtable 레이아웃
  [drop_in_place, size, align, method_1, method_2, ...]
  - 컴파일 타임 정적 생성, .rodata에 저장
  - (트레이트, 구체 타입) 쌍 당 하나
  - 호출은 [vtbl + slot] indirect call

객체 안전성 = vtable을 *만들 수 있는가*
  - Self 반환 X
  - Self by-value 인자 X
  - 제네릭 메서드 X
  - where Self: Sized 메서드는 객체에서 제외되지만 트레이트 자체는 안전

특이 동작:
  - 다운캐스트는 Any 트레이트 + TypeId
  - supertrait는 vtable에 *별도 묶임*
  - 자동 트레이트(Send/Sync)는 marker라 vtable에 슬롯 없음

비용
  - 호출: indirect call 1회 (~1 ns)
  - 메모리: fat pointer 16 B, vtable 정적 ~수십 B

다음 챕터 예고
  05 → 트레이트 일관성(orphan rule) — 왜 외부 타입에 외부 트레이트를 못 구현하나
```

---

## 🤔 생각해볼 문제

**Q1.** `trait Foo: Bar + Baz {}`로 supertrait가 둘인 트레이트가 있다. `&dyn Foo`의 fat pointer는 `&dyn Bar`로 *자동 변환*되어야 한다 (upcast). Rust는 어떻게 이를 구현하는가? — 그리고 왜 이게 최근까지 안정화되지 않았는가?

**Q2.** `Box<dyn Trait>`를 drop할 때 컴파일러는 *Trait이 정확히 어떤 구체 타입인지 모른다*. 그런데도 정확한 Drop이 실행되고 정확한 크기로 dealloc된다. 어떻게? 만약 vtable이 손상되어 잘못된 drop_in_place가 호출되면 어떤 UB가 발생하는가?

**Q3.** 같은 함수 `fn run(o: &dyn Op)`를 1억 번 호출했을 때, *같은 구체 타입만* 들어오면 분기 예측이 거의 완벽해 1 ns 정도가 되지만, *번갈아 다른 타입이* 들어오면 갑자기 5~10 ns로 느려진다. 왜 그런가? 같은 문제가 C++/Java/Go에선 어떻게 나타나는가?

> 💡 **해설**
> 
> **Q1.** Rust는 supertrait 메서드를 *해당 supertrait의 vtable을 별도 슬롯에 임베드*하는 방식이 아니라, **하위 트레이트 vtable이 상위 트레이트 vtable의 *접두부*가 되도록 배치**한다 (또는 vtable에 supertrait vtable 포인터를 슬롯으로 추가). 따라서 `&dyn Foo` → `&dyn Bar` upcast는 vtable의 *특정 슬롯에서 Bar 전용 vtable 포인터를 꺼내* fat pointer를 재구성한다. 이게 trait upcasting coercion이고, Rust 1.86 (2025년)에서 안정화됐다. 이전엔 *그냥 컴파일이 안 됐고* 사용자가 `fn as_bar(&self) -> &dyn Bar` 같은 메서드를 직접 추가해야 했다. 늦은 이유는 vtable 레이아웃의 정확한 규약과 ABI 안정성, soundness(특히 unsafe에서 transmute하는 코드)와의 호환을 정리하는 데 시간이 걸렸기 때문.
> 
> **Q2.** `Box<dyn Trait>`의 fat pointer는 `(data_ptr, vtbl_ptr)`이고, vtable의 *첫 슬롯이 drop_in_place::<ConcreteType>*이다. Drop 시 컴파일러가 생성한 코드가:  
> ```
> let drop_fn = vtbl[0];
> drop_fn(data_ptr);              // Concrete 타입의 Drop 실행
> dealloc(data_ptr, vtbl[1] /* size */, vtbl[2] /* align */);
> ```  
> 처럼 진행한다. vtable이 손상되면 *완전히 다른 타입의 drop이* 호출되어 잘못된 필드 해제, 잘못된 destructor 체인, 그리고 dealloc 시 잘못된 size/align으로 인해 allocator UB(double free, mismatched dealloc)가 발생한다. 이는 vtable이 .rodata에 있는 이유이기도 하다 — 읽기 전용으로 보호되어 일반 코드에서 손상시킬 수 없다. unsafe에서 fat pointer를 transmute할 때는 vtable 포인터의 무결성에 *프로그래머가 책임*을 진다.
> 
> **Q3.** 동일 타입만 들어오면 CPU의 **indirect branch predictor(BTB, branch target buffer)**가 호출 대상을 정확히 예측해 *예측 실행*을 통해 비용이 거의 0에 가깝다. 다른 타입이 번갈아 들어오면 예측 실패 → 파이프라인 플러시 → 10~20 cycle 페널티. 이 현상을 **megamorphic call site**라 하고, 모든 vtable 기반 디스패치에 공통이다. 차이는 어떻게 *완화*하느냐:  
> - C++: 컴파일러는 못 한다. PGO + 호출 사이트 인라인 시 일부 회피.  
> - Java: HotSpot JIT이 *콜 사이트별로 monomorphic/bimorphic IC*를 둠 → 두 종류까지는 인라인 캐시로 회복. 세 종류 이상이면 megamorphic 처리.  
> - Go: itab을 한 번 캐시해도 BTB는 여전히 흔들림. 1.x 후반부터 일부 인라인 케이스 있음.  
> - Rust: 컴파일 타임 단형화로 *애초에 megamorphic을 피하라*는 철학. 정 안 되면 enum dispatch(같은 enum 내 variant로 모아 정적 분기)로 우회.

---

<div align="center">

**[⬅️ 이전: 연관 타입 vs 제네릭](./03-associated-vs-generic.md)** | **[다음: 트레이트 일관성 ➡️](./05-coherence-and-orphan.md)**

</div>

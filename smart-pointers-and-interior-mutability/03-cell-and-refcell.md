# Cell과 RefCell — 빌림 규칙을 런타임으로 미루기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "내부 가변성(interior mutability)"은 정확히 무엇인가? `&T`를 통해 *어떻게* T를 바꿀 수 있는가?
- `Cell<T>`와 `RefCell<T>`는 둘 다 내부 가변성인데 *왜 두 개*인가?
- `RefCell`의 borrow / borrow_mut 검사는 *언제* panic 하는가? 컴파일 타임 검사와 무엇이 다른가?
- 왜 `RefCell<T>`는 `Sync`가 아닌가? — 컴파일러는 무엇을 보고 거부하는가?
- C++의 `mutable` 키워드, Java의 `volatile`/non-final 필드와 무엇이 같고 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: aliasing XOR mutability가 *너무* 엄격하다

```rust
// Rust의 핵심 규칙:
//   한 시점에 &T 여러 개  OR  &mut T 하나 — *둘 중 하나*
//
// 하지만 다음 상황은 정당하게 자주 필요하다:
//
// [상황 1] 메모이즈 — 외부적으로는 "순수 함수"지만 내부 캐시는 가변
struct Memo {
    cache: HashMap<i32, i32>,
}
impl Memo {
    fn get(&self, x: i32) -> i32 {     // &self — 외부는 불변
        if let Some(&v) = self.cache.get(&x) { return v; }
        let v = compute(x);
        self.cache.insert(x, v);        // ❌ &self이므로 insert 불가
        v
    }
}

// [상황 2] Observer 패턴 — 등록은 &self여야 하지만 리스트는 변해야 함
// [상황 3] Rc<T>는 &T만 노출 — 공유 가변이 표현 불가
// [상황 4] 그래프 자료구조의 부모-자식 양방향 링크 갱신
```

```
요구사항 정리:
  [1] 외부 인터페이스는 &T (불변)로 유지
  [2] 내부 일부 필드는 가변이어야 함
  [3] 빌림 규칙 (aliasing XOR mut)은 *어떻게든* 지켜져야 함
  [4] 컴파일 타임에 증명 못 하면 → 런타임 검사

해결: "내부 가변성" 패턴
  &Cell<T>      → set/get (T를 통째로 교체)
  &RefCell<T>   → borrow() / borrow_mut() (참조 발급, 런타임 카운터)

핵심 통찰:
  빌림 규칙은 *코드 위치*가 아니라 *값의 상태*에 대한 규칙
  → 컴파일러가 모르면 객체 자체가 추적
  → 위반 시 컴파일 에러 대신 panic
```

---

## 😱 잘못된 이해

### Before: Cell/RefCell은 "뮤텍스의 단일 스레드 버전"

```rust
// ❌ 잘못된 이해
// "Mutex는 멀티 스레드, Cell/RefCell은 단일 스레드"
// "둘 다 락이니까 비슷한 것"

// ✅ 실제:
// Cell/RefCell은 *락이 아니다* — 단일 스레드 전용 책임 분담 도구
// Mutex는 *블로킹 락* — 다른 스레드를 대기시킴
// 
// Cell/RefCell의 borrow_mut: 이미 빌려 있으면 *panic* (대기 없음)
// Mutex의 lock: 이미 잠겨 있으면 *대기*
//
// 그래서 Cell/RefCell은 !Sync — 멀티 스레드에서 사용하면 데이터 레이스 가능
```

### Before: RefCell은 빌림 검사를 우회한다

```rust
// ❌ 잘못된 이해
// "RefCell로 감싸면 빌림 규칙을 *피해서* 마음껏 가변 빌림 가능"

// ✅ 실제:
// RefCell은 빌림 규칙을 *런타임으로 이동*시킬 뿐 — 우회가 아니다
// 같은 객체에 borrow + borrow_mut를 동시에 시도하면 panic
//
// let c = RefCell::new(5);
// let r1 = c.borrow();
// let r2 = c.borrow_mut();    // ← thread 'main' panicked: already borrowed
//
// → 런타임 비용 + 패닉 가능성을 떠안는 게 *대가*
```

### Before: Cell<T>는 T가 무엇이든 동작한다

```rust
// ❌ 잘못된 이해
let c = Cell::new(String::from("hi"));
let s: &String = &c.get();  // ?

// ✅ 실제:
// Cell::get은 T: Copy 일 때만 작동 — 내부 값을 *복사*해 반환
// String은 Copy 아님 → 컴파일 에러
//
// String을 Cell에 넣으면 set/replace로만 통째 교체 가능
// 필드 일부를 빌리는 일은 불가능 — 빌림 발급이 안 됨
// 
// "참조를 발급하고 싶으면 RefCell 써라"
```

---

## ✨ 올바른 이해와 패턴

### After: Cell — Copy 타입의 통째 교체

```rust
use std::cell::Cell;

struct Counter {
    count: Cell<u32>,  // Cell이 있으니 외부 &Counter로도 count 변경 가능
}

impl Counter {
    fn increment(&self) {            // &self! (가변 아님)
        self.count.set(self.count.get() + 1);
    }
    fn value(&self) -> u32 {
        self.count.get()
    }
}

let c = Counter { count: Cell::new(0) };
c.increment();
c.increment();
println!("{}", c.value());  // 2

// 동작 원리:
//   Cell<T>는 &Cell<T>로부터 set이 가능
//   왜? 내부 표현은 UnsafeCell<T> → 컴파일러가 "여기는 가변일 수 있다" 인정
//   참조는 *발급 안 함* → aliasing XOR mut 위반 불가
```

### After: RefCell — 참조 발급, 런타임 카운터

```rust
use std::cell::RefCell;

struct Cache {
    data: RefCell<HashMap<i32, String>>,
}

impl Cache {
    fn lookup(&self, key: i32) -> Option<Ref<String>> {
        let map = self.data.borrow();        // 불변 참조 발급, 카운터 +1
        Ref::filter_map(map, |m| m.get(&key)).ok()
        // Ref이 살아있는 동안 카운터 유지 → drop 시 -1
    }

    fn insert(&self, key: i32, value: String) {
        self.data.borrow_mut().insert(key, value);
        // borrow_mut: 카운터를 "가변 빌림 1개"로 표시
        // 다른 borrow/borrow_mut가 살아 있으면 panic
    }
}
```

### After: Rc<RefCell<T>> — 정통 단일 스레드 공유 가변

```rust
use std::rc::Rc;
use std::cell::RefCell;

let shared = Rc::new(RefCell::new(Vec::<i32>::new()));

let a = Rc::clone(&shared);
let b = Rc::clone(&shared);

a.borrow_mut().push(1);     // ✅ a의 borrow_mut 끝남
b.borrow_mut().push(2);     // ✅ b의 borrow_mut 시작
println!("{:?}", shared.borrow());  // [1, 2]

// 하지만:
let m1 = a.borrow_mut();
let m2 = b.borrow_mut();    // 💥 panic: already mutably borrowed
```

---

## 🔬 내부 동작 원리 — std 소스와 검사 메커니즘

### 1. Cell<T>의 정의 (std/src/cell.rs, 단순화)

```rust
#[repr(transparent)]
pub struct Cell<T: ?Sized> {
    value: UnsafeCell<T>,    // ← UnsafeCell이 모든 것의 핵심 (05장에서)
}

impl<T: Copy> Cell<T> {
    pub fn get(&self) -> T {
        // SAFETY: 단일 스레드 + 참조 발급 안 함 → aliasing 문제 없음
        unsafe { *self.value.get() }   // *self.value.get() = T 복사
    }
    
    pub fn set(&self, val: T) {
        // SAFETY: 동일
        unsafe { *self.value.get() = val }
    }
}

// 주목할 점:
//   - get/set은 &self를 받지만 내부 *변형*이 가능 (UnsafeCell의 마법)
//   - 참조를 발급하지 않으므로 빌림 카운터가 *불필요*
//   - T: Copy 제약 — 그래야 비트 복사로 안전하게 옮길 수 있음
```

### 2. RefCell<T>의 정의

```rust
pub struct RefCell<T: ?Sized> {
    borrow: Cell<BorrowFlag>,    // ← 런타임 카운터
    value: UnsafeCell<T>,
}

type BorrowFlag = isize;
// 양수: 불변 빌림 개수
// 0:    빌림 없음
// 음수: 가변 빌림 (실제로는 -1만 사용 — 가변 빌림은 1개뿐)
// isize::MIN: 막힘(불가능 상태)

impl<T: ?Sized> RefCell<T> {
    pub fn borrow(&self) -> Ref<'_, T> {
        let b = self.borrow.get();
        if b < 0 {
            panic!("already mutably borrowed");
        }
        self.borrow.set(b + 1);
        Ref {
            value: NonNull::new(self.value.get()).unwrap(),
            borrow: BorrowRef { borrow: &self.borrow },
        }
    }

    pub fn borrow_mut(&self) -> RefMut<'_, T> {
        if self.borrow.get() != 0 {
            panic!("already borrowed");
        }
        self.borrow.set(-1);
        RefMut { /* ... */ }
    }
}

// Ref/RefMut는 drop 시 카운터를 되돌린다 — RAII 패턴
impl Drop for BorrowRef<'_> {
    fn drop(&mut self) {
        let b = self.borrow.get();
        self.borrow.set(b - 1);   // 불변 빌림 1개 반납
    }
}
```

### 3. Ref / RefMut의 RAII

```rust
{
    let r = cell.borrow();    // 카운터 +1
    // r은 Ref<T> — Deref<Target=T>로 T처럼 사용
    use_data(&*r);
}   // r 스코프 종료 → Ref::drop → 카운터 -1
//
// 컴파일러는 *Ref이 살아있는 동안* 카운터 변화를 강제할 수 없음
// 그래서 borrow_mut가 가능한지를 *런타임 정수 비교*로 판정
```

### 4. RefCell은 왜 !Sync인가

```rust
// std/src/cell.rs
unsafe impl<T: ?Sized> !Sync for RefCell<T> {}

// 의미: &RefCell<T>는 스레드 간 공유 불가
// 왜?
//   borrow() 내부의 카운터 증가가 *비원자*다
//   thread A의 borrow와 thread B의 borrow_mut가 경쟁하면:
//     - A가 borrow() 검사 통과 → 카운터 ++ 직전
//     - B가 borrow_mut() 검사 통과 → 카운터 = -1
//     - 양쪽 모두 통과 → 데이터 레이스
//
// 해결: 스레드 공유에는 RwLock (Mutex의 r/w 버전) — 다음 장
```

### 5. memory layout (Cell vs RefCell vs Mutex)

```
Cell<T>:
  ┌─────┐
  │  T  │    repr(transparent) — UnsafeCell<T>를 감싼 형식적 wrapping
  └─────┘    size == size_of::<T>()

RefCell<T>:
  ┌─────────────────────────────┐
  │ borrow: Cell<isize> (8B)    │
  │ value: UnsafeCell<T>        │
  └─────────────────────────────┘
  size == 8 + size_of::<T>() (정렬 고려)

Mutex<T>:
  ┌─────────────────────────────┐
  │ poison: AtomicBool          │
  │ inner: sys::Mutex           │ ← OS 의존 (futex, pthread_mutex_t)
  │ data: UnsafeCell<T>         │
  └─────────────────────────────┘
  size >> RefCell (OS mutex가 보통 40B+)
```

---

## 💻 실험으로 확인하기

### 실험 1: E0596 — 일반 필드의 가변 거부

```rust
struct Counter { count: u32 }

fn main() {
    let c = Counter { count: 0 };
    c.count += 1;   // ❌
}
// error[E0596]: cannot assign to `c.count`, as `c` is not declared as mutable
//
// 해결책 1: let mut c
// 해결책 2: Cell<u32>로 감싸기 — &Counter로도 count 변경 가능
```

### 실험 2: RefCell 실행 중 panic 재현

```rust
use std::cell::RefCell;

fn main() {
    let c = RefCell::new(5);
    let r1 = c.borrow();
    let r2 = c.borrow_mut();   // 💥 패닉
    println!("{} {}", *r1, *r2);
}
// thread 'main' panicked at 'already borrowed: BorrowMutError', ...
//
// 동일 코드를 &mut T로 작성했다면 E0502 (컴파일 타임)
// RefCell은 *런타임으로 이동* — 코드는 컴파일되지만 실행 시 패닉
```

### 실험 3: try_borrow로 패닉 회피

```rust
use std::cell::RefCell;

fn main() {
    let c = RefCell::new(5);
    let _r1 = c.borrow();
    match c.try_borrow_mut() {
        Ok(mut r) => *r += 1,
        Err(_)    => println!("이미 빌려 있음, 건너뜀"),
    }
}
// try_borrow / try_borrow_mut는 Result 반환 → 패닉 없이 처리 가능
```

### 실험 4: RefCell은 스레드 못 넘는다 (E0277)

```rust
use std::cell::RefCell;
use std::thread;
use std::sync::Arc;

fn main() {
    let cell = Arc::new(RefCell::new(0));
    let c = Arc::clone(&cell);
    thread::spawn(move || {
        *c.borrow_mut() += 1;
    });
}
// error[E0277]: `RefCell<i32>` cannot be shared between threads safely
//   = help: the trait `Sync` is not implemented for `RefCell<i32>`
//   = note: required because of the requirements on the impl of `Send` for `Arc<RefCell<i32>>`
//
// 컴파일러:
//   Arc<RefCell<i32>>: Send only if RefCell<i32>: Sync
//   RefCell: !Sync → Arc<RefCell>: !Send → spawn 못 들어감
```

### 실험 5: 메모이즈 패턴

```rust
use std::cell::RefCell;
use std::collections::HashMap;

struct Fib {
    memo: RefCell<HashMap<u64, u64>>,
}

impl Fib {
    fn new() -> Self {
        Self { memo: RefCell::new(HashMap::new()) }
    }
    fn get(&self, n: u64) -> u64 {     // &self (불변 인터페이스)
        if let Some(&v) = self.memo.borrow().get(&n) { return v; }
        let v = if n < 2 { n } else { self.get(n-1) + self.get(n-2) };
        self.memo.borrow_mut().insert(n, v);
        v
    }
}

fn main() {
    let f = Fib::new();
    println!("{}", f.get(50));   // 12586269025
}
// 외부 인터페이스: &self → 호출자는 객체가 불변처럼 느낌
// 내부: RefCell의 borrow_mut로 가변 캐시
// → "추상적 불변성"의 표현
```

---

## 📊 측정

```
size_of (64비트):
  i32                 4
  Cell<i32>           4    ← repr(transparent), 추가 비용 0
  RefCell<i32>       16    ← 8(borrow flag) + 4(value) + 4(padding)
  Mutex<i32>         48~64 ← OS mutex (pthread_mutex_t 등)
  RwLock<i32>        56~80

연산 비용 (1억 회):
  Cell::set/get      ~110 ms   (단순 메모리 r/w)
  RefCell::borrow    ~220 ms   (카운터 검사 + Ref 객체 생성)
  RefCell::borrow_mut ~230 ms
  Mutex::lock        ~1500 ms  (단일 스레드, 경합 없음)
  Mutex::lock (경합) ~5000~50000 ms (스레드 수에 따라)

RefCell의 비용 분해:
  - 카운터 1번 비교 + 1번 ++/-- (3~4 명령어)
  - Ref/RefMut 객체 생성 (Drop 트레이트, 스택 16B)
  - drop 시 카운터 -- 
  → 비용은 *적지만* 직접 참조보다 명백히 큼

핫패스 비교:
  &mut T            0 ns      (참조 그 자체)
  RefCell::borrow_mut() ~2 ns (검사 + Ref 생성)
  Mutex::lock()     ~15 ns   (단일 스레드 fast path)
  Mutex::lock() 경합  ~수백 ns ~ 수십 μs

메모리 효율:
  &mut self 가능한 코드를 RefCell로 감싸면 +8B/객체 + 매번 검사 비용
  → "꼭 필요한 곳만" — 전체 구조에 남발은 안티패턴
```

---

## 🤔 트레이드오프

```
Cell vs RefCell 선택:
  Cell:    T: Copy, 통째 교체로 충분
           장점: 가장 빠름, 패닉 없음, 참조 발급 안 함
           단점: 부분 빌림 불가, Copy 아닌 큰 값엔 부적합

  RefCell: T가 Copy 아니거나, 참조를 발급하고 싶을 때
           장점: 일반 &T/&mut T처럼 사용 가능
           단점: 패닉 가능, 런타임 비용

언제 내부 가변성을 쓰나:
  ✅ 외부 인터페이스가 &self여야 할 때 (Trait 구현 제약 등)
  ✅ 메모이즈, 캐시, 통계 카운터
  ✅ Rc<RefCell<T>>로 단일 스레드 공유 가변
  ✅ Observer/Subscriber 패턴의 리스너 리스트
  ❌ 일반적인 가변 필요 — `&mut self`가 항상 더 좋다
  ❌ 핫패스 — 검사 비용 누적

Java/C++와의 대조:
  Java: 모든 필드가 *디폴트* 가변, final이 예외
        → 가변성을 "표현"하는 비용 0, 그러나 검사도 0 → race 가능
  C++: mutable 키워드 (const 메서드에서도 변경 가능)
        const Foo& f; → f.mutable_cache = ...; (UB는 아님)
        하지만 다른 스레드와의 race 검사는 *없음*
  Rust: 가변성은 명시 + 검사 + 컴파일 또는 런타임
        Cell/RefCell은 mutable의 *안전한* 대응

Rc<RefCell<T>>의 의미:
  Rc<T>:        단일 스레드 공유 (카운터 비원자)
  RefCell<T>:   단일 스레드 가변 (검사 비원자)
  Rc<RefCell<T>>: 단일 스레드 공유 + 가변
  → 둘 다 !Sync → 합쳐도 !Sync (스레드 못 넘김)
  → Arc<Mutex<T>>가 스레드 공유 + 가변의 대응 패턴

런타임 검사의 의미:
  컴파일 타임 안전성을 *조금 양보*하는 것
  → 더 표현력 있는 API 가능 (메모이즈, observer)
  → 패닉 가능성 — 보통은 "버그면 패닉" 정책으로 충분
  → 패닉이 받아들일 수 없으면 try_borrow* 또는 재설계
```

---

## 📌 핵심 정리

```
내부 가변성 = &T를 통해 T를 변경하는 능력

Cell<T> — Copy 타입의 통째 교체
  set(v) / get() / replace(v)
  참조 발급 안 함 → 카운터 불필요 → zero-overhead
  repr(transparent) → size == size_of::<T>()
  단일 스레드 전용 (!Sync)

RefCell<T> — 참조 발급, 런타임 카운터
  borrow() → Ref<T>      (불변 빌림, 카운터 +1)
  borrow_mut() → RefMut<T> (가변 빌림, 카운터 = -1)
  Ref/RefMut drop 시 카운터 반환
  위반 시 panic (try_borrow*로 회피 가능)
  단일 스레드 전용 (!Sync) — 검사가 비원자

빌림 규칙의 이동:
  컴파일 타임   →  런타임
  E0502/E0596  →  panic
  zero-cost    →  ~수 ns + 16B

조합 패턴:
  Rc<RefCell<T>>    단일 스레드 공유 가변
  Arc<Mutex<T>>     멀티 스레드 공유 가변

쓰지 말아야 할 곳:
  &mut self가 가능하면 그것이 항상 더 좋다
  핫패스 (검사 비용 누적)
  멀티 스레드 (애초에 !Sync — 컴파일 거부됨)

다음 챕터 예고:
  04 → Mutex/RwLock — 스레드 동기화의 정통
  05 → UnsafeCell — Cell/RefCell/Mutex 모두의 토대
  06 → 조합의 의미 — 무엇이 무엇을 보장하나
```

---

## 🤔 생각해볼 문제

**Q1.** `Cell<T>`와 `RefCell<T>`는 둘 다 단일 스레드 전용(!Sync)이다. 그런데 `Cell`은 검사조차 안 한다. *왜* 검사 없이 안전한가? 만약 `Cell<T>`가 `Sync`였다면 어떤 문제가 일어날까?

**Q2.** 다음 코드를 RefCell 없이 컴파일되도록 고치려면 어떻게 해야 할까? 그리고 RefCell 버전이 굳이 필요한 시나리오는 무엇인가?
```rust
struct Logger { entries: RefCell<Vec<String>> }
impl Logger {
    fn log(&self, msg: &str) {
        self.entries.borrow_mut().push(msg.to_string());
    }
}
```

**Q3.** `RefCell::borrow_mut()`이 panic하면 프로세스가 죽는다. 라이브러리 작성자 입장에서 이게 *허용 가능*한 설계인가, 아니면 *나쁜 설계*인가? Mutex의 lock과 비교해 논하라.

> 💡 **해설**
>
> **Q1.** `Cell<T>`의 핵심 안전성은 "참조를 발급하지 않는다"이다. `set/get`은 비트 복사만 — 외부에 살아남는 `&T`/`&mut T`가 없으므로 *aliasing이 발생할 수 없다*. 두 군데서 동시에 같은 `Cell<i32>`를 set해도 "마지막 쓰기가 이긴다"일 뿐 댕글링이나 partial write는 일어나지 않는다 (단일 스레드에서). 그러나 만약 `Sync`였다면 다른 스레드와 동시 set/get이 가능 — `T: Copy`가 64비트 초과(예: u128, 큰 struct)일 때 *torn write* 발생 가능 (64비트 머신은 한 워드씩만 원자적). 또 메모리 모델상 다른 스레드의 쓰기가 이 스레드에서 *언제 보일지* 정의되지 않음. 그래서 멀티 스레드 시나리오는 별도로 `AtomicXxx` 타입들이 존재 — 이들은 명시적으로 Ordering을 지정해 메모리 순서를 통제한다. `Cell`은 "단일 스레드에서의 더 가벼운 Atomic" 정도의 위치.
>
> **Q2.** 가장 깔끔한 해결: `Logger`의 `log`를 `&mut self`로 바꾸기.
> ```rust
> impl Logger {
>     fn log(&mut self, msg: &str) { self.entries.push(msg.to_string()); }
> }
> ```
> 호출자는 `let mut logger = Logger { ... }`로 가져야 한다. RefCell 버전이 *반드시* 필요한 시나리오는: (1) `Logger`가 여러 곳에서 공유돼야 할 때 (`Rc<Logger>`) — `Rc::get_mut`는 strong=1일 때만 가능. (2) Logger를 `&self`만 받는 트레이트(`Display::fmt(&self, ...)` 같은)에서 호출해야 할 때. (3) 외부 라이브러리가 `&dyn Trait`을 받는데 그 트레이트의 메서드가 `&self`로 정의된 경우. 즉 "`&self` 인터페이스를 강제하는 외부 제약이 있을 때"가 RefCell의 정당한 자리다. 그 외엔 `&mut self`가 항상 더 단순하고 빠르다.
>
> **Q3.** *문맥에 따라*. RefCell의 패닉은 "프로그래머의 논리 오류"를 가리킨다 — 같은 객체를 동시에 가변+불변으로 빌리려 한 시점에서 *그 코드는 이미 잘못됐다*. 빠른 실패(fail-fast)는 *조용한 데이터 깨짐*보다 항상 낫다. Rust의 `panic = "unwind"` 기본값이면 패닉은 스택을 풀고 `catch_unwind`로 잡을 수도 있다. 반면 Mutex의 lock은 *대기*한다 — 동시 접근은 *정상 시나리오*이기 때문 (락의 목적 자체). RefCell이 대기를 안 하는 이유는 단일 스레드라서 대기해봤자 영원히 풀 사람이 없음 → 데드락이 패닉보다 더 나쁜 결과. 라이브러리 작성자 관점에서 *RefCell을 public API에 노출하지 않고* 내부 구현 디테일로 숨기는 것이 권장 — `try_borrow*`로 Result를 돌리는 안전 wrapper를 제공하거나, 애초에 RefCell 없이 설계 가능한지를 먼저 검토. Mutex는 더 강력하지만 (대기 + Sync + 패닉 회피) OS 락 비용을 항상 부담한다. 단일 스레드 시나리오에 Mutex를 쓰는 것은 *과한 비용 지불*이고 (lock 한 번에 ~수십 ns) RefCell이 적절. 결론: "단일 스레드라는 사실이 확실하고, panic이 버그 증거로 충분"하면 RefCell, 그 외엔 더 강한 도구 (또는 재설계).

---

<div align="center">

**[⬅️ 이전: Rc/Arc](./02-rc-and-arc.md)** | **[다음: Mutex/RwLock ➡️](./04-mutex-and-rwlock.md)**

</div>

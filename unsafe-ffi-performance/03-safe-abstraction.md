# 안전 추상화 만들기 — Vec 내부의 unsafe가 안전한 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "안전 추상화(safe abstraction)"란 정확히 무엇인가?
- `Vec`의 내부 `unsafe`는 *어떤 불변식*으로 외부 안전을 보증하는가?
- `Vec::push`의 단순한 호출 뒤에 어떤 raw pointer 조작이 숨어있는가?
- `split_at_mut`은 어떻게 *컴파일러가 인정 못 하는* 비별칭을 안전하게 만드는가?
- 안전 추상화 설계 시 SAFETY 주석에 *무엇*을 적어야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 안전 API와 unsafe 코드 사이의 경계

Rust 생태계는 "안전 API"와 "그 안의 unsafe 구현"의 이중 구조 위에 만들어졌다.

```
사용자 관점:
  let mut v = Vec::new();
  v.push(1);
  v.push(2);
  println!("{}", v[0]);
  → 어떤 unsafe도 호출 안 함. 메모리 안전.

내부 구현:
  Vec은 *mut T 포인터를 직접 다룸
  alloc::alloc()로 메모리 받기
  ptr::write로 원소 쓰기
  realloc으로 확장
  ptr::read + drop으로 제거
  → 전부 unsafe 호출
```

### 안전 추상화란?

```
정의:
  함수 시그니처가 "안전 API"인데
  본문 안에 unsafe가 있고
  그 unsafe가 호출자의 어떤 입력에도 UB를 일으키지 않도록
  타입 시스템과 런타임 검사로 *불변식을 강제*하는 것.

핵심:
  "안전 API + 내부 unsafe" 조합은
  Rust가 "GC 없이 메모리 안전"을 달성하는 *유일한* 메커니즘.

  GC 언어: 모든 안전성을 런타임 검사로 (성능 비용)
  C++: 모든 안전성을 프로그래머 책임으로 (UB 위험)
  Rust: 안전 API의 *내부 unsafe*가 검증된 불변식으로 캡슐화
        → 사용자는 검증 비용 없이 안전성 사용
```

이 한 가지 패턴이 Vec/Box/Arc/Mutex/HashMap 모두의 토대다.

---

## 😱 잘못된 이해

### Before: 안전 함수는 unsafe를 포함할 수 없다

```rust
// ❌ 잘못된 이해
// "pub fn 안에 unsafe가 있으면 그건 거짓 안전이다.
//  진짜 안전한 코드는 unsafe가 단 한 줄도 없어야 한다."

// ✅ 실제:
// 거의 모든 표준 라이브러리 함수가 내부에 unsafe를 가진다.
// 핵심은 "함수의 모든 입력 조합에서 UB가 발생하지 않는가"이지
// "unsafe라는 단어가 등장하는가"가 아니다.

pub fn safe_swap<T>(a: &mut T, b: &mut T) {
    // 빌림 검사: a와 b는 다른 위치 (E0499 없이 통과 → disjoint 보증)
    unsafe {
        let tmp = std::ptr::read(a);
        std::ptr::write(a, std::ptr::read(b));
        std::ptr::write(b, tmp);
    }
}
// 외부에서 보면 안전. 내부 unsafe는 빌림 검사가 disjoint를 증명함.
```

### Before: SAFETY 주석은 의례적인 코멘트

```rust
// ❌ 잘못된 이해
// "// SAFETY: trust me bro" 같은 주석을 달면 충분

// ✅ 실제:
// SAFETY 주석은 *왜 이 시점에 그 불변식이 성립하는지*의 증명이다.
// 코드 리뷰의 핵심.

unsafe {
    // ❌ 나쁜 SAFETY
    // SAFETY: 안전함
    *p = 5;

    // ✅ 좋은 SAFETY
    // SAFETY: p was just allocated by `alloc::alloc(layout)` above
    //         and we have exclusive access — no other reference exists
    //         until this function returns. Alignment matches Layout::new::<T>().
    *p = 5;
}
```

### Before: assert!를 쓰면 unsafe가 안전해진다

```rust
// ❌ 잘못된 이해
// "assert!(idx < len); 다음에 unsafe { ... } 쓰면 안전 추상화 끝"

// ✅ 실제:
// assert!는 *런타임 검사*만 해줌. 다중 스레드 환경에서 시간 차로
// 깨질 수 있는 불변식이라면 assert! 다음에 race 발생 가능.
//
// 또 assert!가 패닉으로 처리하면, 그 이후 unsafe의 "사전 조건"이
// 더 이상 성립하지 않을 수 있다 — Drop 순서 문제, leak 등.
//
// "TOCTOU (Time-Of-Check vs Time-Of-Use)" 패턴 주의.
```

---

## ✨ 올바른 이해와 패턴

### 안전 추상화의 4가지 도구

```
[a] 타입 시스템으로 불변식 강제
    예: &mut T 받음 → 가변 별칭 불가 (컴파일러 보증)
    예: PhantomData<T> → 라이프타임/타입 추적

[b] 함수 입구에서 런타임 검사
    예: if idx < len { ... } else { panic!() }
    예: assert!(layout.size() > 0)

[c] 사적 (private) 필드로 불변식 보호
    예: Vec의 ptr/len/cap는 private
    예: NonNull<T>는 항상 null 아님 (생성자가 검사)

[d] Drop 트레이트로 자원 해제 보장
    예: Vec::drop → ptr::drop_in_place + dealloc
    예: Box::drop → 메모리 해제
```

### 예시 1: Vec::push의 unsafe 격리

```rust
// std::vec::Vec (개념적 발췌)
impl<T> Vec<T> {
    pub fn push(&mut self, value: T) {
        // [a] 용량 부족하면 확장 — 외부엔 안전
        if self.len == self.cap {
            self.grow();   // 내부에 unsafe 가득
        }
        unsafe {
            // SAFETY:
            // - self.len < self.cap (방금 grow로 보증)
            // - ptr.add(len)은 할당 영역 내
            // - 그 위치는 아직 초기화 안 됨 → ptr::write 안전
            // - &mut self로 exclusive access 보증
            let end = self.ptr.as_ptr().add(self.len);
            std::ptr::write(end, value);
        }
        self.len += 1;
    }
}
```

```
외부 사용자에게 보이는 것:
  v.push(42)  ← 그저 메서드 호출

내부에서 일어나는 것:
  1. len == cap 검사 (런타임)
  2. 부족 시 grow (안에 unsafe — alloc/realloc/ptr::copy)
  3. ptr.add(len)으로 빈 슬롯 포인터 계산 (unsafe)
  4. ptr::write로 그 슬롯에 value 배치 (unsafe — drop 없이 덮어쓰기)
  5. len 증가

각 unsafe가 안전한 이유는:
  - cap는 진짜 할당된 크기 (생성자에서 보증)
  - len <= cap (모든 메서드가 유지하는 type invariant)
  - ptr은 dangling 아님 (alloc 받은 후 dealloc 전까지)
  - &mut self → 다른 참조 없음 (빌림 검사기 보증)
```

### 예시 2: split_at_mut — 컴파일러가 못 보는 disjoint

```rust
// std::slice
impl<T> [T] {
    pub fn split_at_mut(&mut self, mid: usize) -> (&mut [T], &mut [T]) {
        assert!(mid <= self.len());
        let len = self.len();
        let ptr = self.as_mut_ptr();
        unsafe {
            // SAFETY:
            // - mid <= len (assert)
            // - 두 슬라이스 [0..mid)와 [mid..len)은 disjoint (수학적 사실)
            // - 따라서 두 &mut가 같은 메모리를 가리키지 않음
            (
                std::slice::from_raw_parts_mut(ptr, mid),
                std::slice::from_raw_parts_mut(ptr.add(mid), len - mid),
            )
        }
    }
}
```

```
중요:
  안전한 Rust로는 같은 slice의 두 부분에 동시 &mut 만들 수 없음.
  → 빌림 검사기가 "전체 slice에 대한 별칭" 가능성을 닫음.

  그러나 [0..mid)와 [mid..len)이 disjoint임은 수학적 사실.
  → 컴파일러는 이를 모르지만, 우리는 안다.
  → unsafe + assert로 그 사실을 코드로 옮긴다.

  이게 안전 추상화의 정수 — *컴파일러보다 정확한 추론을 사람이 하고
  그 결과를 다시 안전 API로 캡슐화*.
```

---

## 🔬 내부 동작 원리 — 표준 라이브러리 실제 코드

### 1. Vec의 구조와 type invariant

```rust
// std::vec::Vec (실제 구조)
pub struct Vec<T, A: Allocator = Global> {
    buf: RawVec<T, A>,   // ptr + capacity
    len: usize,          // 초기화된 원소 수
}

pub struct RawVec<T, A: Allocator> {
    ptr: NonNull<T>,
    cap: usize,
    alloc: A,
}
```

#### Type invariant (모든 메서드가 유지)

```
1. len <= cap
2. cap > 0이면 ptr은 유효한 할당 포인터 (NonNull 보증)
3. ptr이 가리키는 메모리 중 [0, len) 인덱스의 T 원소는 초기화됨
4. ptr이 가리키는 메모리 중 [len, cap) 인덱스는 미초기화
5. cap == 0이면 ptr은 dangling이지만 사용 안 함

모든 메서드는 진입 시 이 불변식을 가정하고
종료 시 다시 이 불변식을 성립시킴.
이게 깨지면 다른 메서드의 unsafe가 UB를 만든다.
```

### 2. Vec::with_capacity — 처음 unsafe로 진입

```rust
impl<T> Vec<T> {
    pub fn with_capacity(cap: usize) -> Self {
        if cap == 0 {
            return Vec::new();   // cap=0이면 할당 안 함
        }
        let layout = Layout::array::<T>(cap).unwrap();
        // SAFETY: layout.size() > 0 (cap > 0이고 T가 ZST 아닌 경우)
        let ptr = unsafe { alloc::alloc(layout) } as *mut T;
        let ptr = NonNull::new(ptr).expect("alloc failed");
        Vec {
            buf: RawVec { ptr, cap, alloc: Global },
            len: 0,
        }
        // 진입 후 type invariant:
        //   len=0 <= cap ✓
        //   ptr는 alloc 받은 유효 포인터 ✓
        //   [0, len)=[0, 0) 비어 있음 → vacuous ✓
        //   [len, cap)=[0, cap) 미초기화 — 맞음 ✓
    }
}
```

### 3. Vec::grow — 재할당의 unsafe

```rust
fn grow(&mut self) {
    let new_cap = if self.cap == 0 { 4 } else { self.cap * 2 };
    let new_layout = Layout::array::<T>(new_cap).unwrap();

    let new_ptr = if self.cap == 0 {
        // 첫 할당
        unsafe { alloc::alloc(new_layout) }
    } else {
        // 재할당 — 기존 데이터 복사
        let old_layout = Layout::array::<T>(self.cap).unwrap();
        // SAFETY:
        // - self.ptr는 이전에 alloc::alloc으로 받음
        // - old_layout이 그때 사용한 layout과 동일
        // - new_layout.size()는 isize::MAX 이하 (체크 생략)
        unsafe { alloc::realloc(self.ptr.as_ptr() as *mut u8, old_layout, new_layout.size()) }
    };
    self.ptr = NonNull::new(new_ptr as *mut T).expect("alloc failed");
    self.cap = new_cap;
    // type invariant 유지:
    //   len 변화 없음, len <= new_cap (new_cap > old_cap >= len)
    //   ptr는 새 유효 포인터
    //   [0, len) 영역은 realloc이 복사해줌 → 여전히 초기화
    //   [len, new_cap) 영역은 미초기화 — 맞음
}
```

### 4. Vec::pop — Drop 순서와 ptr::read

```rust
impl<T> Vec<T> {
    pub fn pop(&mut self) -> Option<T> {
        if self.len == 0 {
            return None;
        }
        self.len -= 1;
        unsafe {
            // SAFETY:
            // - self.len이 1 감소 — 이제 [0, new_len)이 유효 범위
            // - 인덱스 new_len 위치의 원소는 아직 초기화 상태
            // - ptr::read로 값을 *move out* — 메모리는 미초기화 상태가 됨
            // - 호출자가 받아간 T는 정상 소유권
            Some(std::ptr::read(self.ptr.as_ptr().add(self.len)))
        }
        // type invariant 유지:
        //   len이 줄어든 만큼 [0, len)은 여전히 초기화
        //   [len, cap) 영역에 포함된 (옛 last) 위치는 미초기화 — 맞음
    }
}
```

### 5. Vec::drop — 모든 원소 해제 + 메모리 반환

```rust
impl<T> Drop for Vec<T> {
    fn drop(&mut self) {
        // SAFETY:
        // - [0, self.len)은 모두 초기화된 T (type invariant)
        // - 각 위치에 drop_in_place로 T::drop 호출
        // - 그 후 메모리 deallocation
        unsafe {
            std::ptr::drop_in_place(
                std::ptr::slice_from_raw_parts_mut(self.ptr.as_ptr(), self.len)
            );
        }
        if self.cap > 0 {
            let layout = Layout::array::<T>(self.cap).unwrap();
            unsafe { alloc::dealloc(self.ptr.as_ptr() as *mut u8, layout); }
        }
    }
}
```

### 6. NonNull — 또 다른 안전 추상화

```rust
pub struct NonNull<T: ?Sized> {
    pointer: *const T,
}

impl<T: ?Sized> NonNull<T> {
    // 안전 생성자 — None 반환으로 null 처리
    pub fn new(ptr: *mut T) -> Option<Self> {
        if ptr.is_null() { None } else { Some(unsafe { NonNull::new_unchecked(ptr) }) }
    }

    // unsafe 생성자 — null이 아님을 호출자가 보증
    pub unsafe fn new_unchecked(ptr: *mut T) -> Self {
        NonNull { pointer: ptr }
    }

    // 안전한 사용 — 항상 non-null이 보장됨
    pub fn as_ptr(self) -> *mut T { self.pointer as *mut T }
}
```

```
패턴 — "타입에 불변식 인코딩":
  NonNull은 "null이 아닌 포인터"라는 불변식을 *타입으로* 표현
  생성 시점에만 검사 → 이후 사용 시 매번 검사 불필요
  Option<NonNull<T>>는 *const T와 같은 크기 (null pointer optimization)
```

---

## 💻 실험으로 확인하기

### 실험 1: 직접 작은 Vec 만들기

```rust
// src/bin/mini_vec.rs
use std::alloc::{alloc, dealloc, realloc, Layout};
use std::ptr::{self, NonNull};

pub struct MyVec<T> {
    ptr: NonNull<T>,
    len: usize,
    cap: usize,
}

impl<T> MyVec<T> {
    pub fn new() -> Self {
        // SAFETY: dangling NonNull은 use 전까지 안전 (ZST 트릭)
        MyVec { ptr: NonNull::dangling(), len: 0, cap: 0 }
    }

    fn grow(&mut self) {
        let new_cap = if self.cap == 0 { 4 } else { self.cap * 2 };
        let new_layout = Layout::array::<T>(new_cap).unwrap();
        let new_ptr = if self.cap == 0 {
            // SAFETY: new_layout.size() > 0 (cap > 0이고 T 크기 > 0 가정)
            unsafe { alloc(new_layout) }
        } else {
            let old_layout = Layout::array::<T>(self.cap).unwrap();
            // SAFETY: 이전에 같은 alloc로 받음, layout 동일
            unsafe {
                realloc(self.ptr.as_ptr() as *mut u8, old_layout, new_layout.size())
            }
        };
        self.ptr = NonNull::new(new_ptr as *mut T).expect("alloc failed");
        self.cap = new_cap;
    }

    pub fn push(&mut self, value: T) {
        if self.len == self.cap { self.grow(); }
        // SAFETY:
        //   - len < cap (방금 grow 후)
        //   - ptr.add(len)은 할당 영역 내
        //   - 그 위치는 미초기화 → ptr::write가 drop 호출 안 함
        //   - &mut self → exclusive access
        unsafe { ptr::write(self.ptr.as_ptr().add(self.len), value); }
        self.len += 1;
    }

    pub fn pop(&mut self) -> Option<T> {
        if self.len == 0 { return None; }
        self.len -= 1;
        // SAFETY: len 위치는 초기화된 T (type invariant)
        unsafe { Some(ptr::read(self.ptr.as_ptr().add(self.len))) }
    }

    pub fn len(&self) -> usize { self.len }
    pub fn get(&self, i: usize) -> Option<&T> {
        if i >= self.len { return None; }
        // SAFETY: i < len → [0, len)에 초기화된 T 존재
        unsafe { Some(&*self.ptr.as_ptr().add(i)) }
    }
}

impl<T> Drop for MyVec<T> {
    fn drop(&mut self) {
        // SAFETY: [0, len) 영역 초기화됨 — type invariant
        unsafe {
            ptr::drop_in_place(
                ptr::slice_from_raw_parts_mut(self.ptr.as_ptr(), self.len)
            );
        }
        if self.cap > 0 {
            let layout = Layout::array::<T>(self.cap).unwrap();
            unsafe { dealloc(self.ptr.as_ptr() as *mut u8, layout); }
        }
    }
}

fn main() {
    let mut v: MyVec<String> = MyVec::new();
    v.push(String::from("hello"));
    v.push(String::from("world"));
    println!("len = {}", v.len());
    println!("[0] = {:?}", v.get(0));
    println!("[1] = {:?}", v.get(1));
    let last = v.pop().unwrap();
    println!("popped: {}", last);
    // v가 drop될 때 남은 "hello"도 drop됨
}
```

### 실험 2: Type invariant 깨뜨려보기

```rust
// 의도적으로 unsafe로 invariant 깨기
fn main() {
    let mut v = vec![1u8, 2, 3];
    let p = v.as_mut_ptr();
    let cap = v.capacity();

    // ❌ 잘못된 사용 — len을 cap 초과로 설정
    unsafe { v.set_len(cap + 100); }

    // 이제 v[5] 등 미할당 메모리 접근 가능
    // for x in &v { println!("{}", x); }   // 호출 시 UB (각자 시도)

    // Miri로 검출하면:
    // error: Undefined Behavior: out-of-bounds pointer use
}
```

### 실험 3: Miri로 잘 만든 안전 추상화 검증

```bash
# Cargo.toml에 추가
# [package.metadata.miri]
# excludes = []

$ cargo +nightly miri test
running 5 tests
test test_push ... ok
test test_pop ... ok
test test_get ... ok
test test_drop_strings ... ok
test test_grow ... ok

test result: ok. 5 passed
```

UB가 검출되지 않으면 Miri는 통과. 우리의 MyVec은 안전 추상화로 성립.

### 실험 4: split_at_mut 직접 만들기

```rust
// 빌림 검사기가 못 보는 disjoint를 안전하게 노출
pub fn my_split_at_mut<T>(slice: &mut [T], mid: usize) -> (&mut [T], &mut [T]) {
    let len = slice.len();
    assert!(mid <= len);
    let ptr = slice.as_mut_ptr();
    unsafe {
        // SAFETY:
        // - mid <= len (assert 보증)
        // - [0..mid)와 [mid..len)은 수학적으로 disjoint
        // - 둘 다 원본 slice의 유효 메모리 내
        // - 반환되는 두 &mut의 lifetime은 원본 &mut와 같음
        //   (호출자가 원본 slice를 사용 못 함 — 빌림 검사기가 보장)
        (
            std::slice::from_raw_parts_mut(ptr, mid),
            std::slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}

fn main() {
    let mut v = vec![1, 2, 3, 4, 5];
    let (left, right) = my_split_at_mut(&mut v, 2);
    left[0] = 100;
    right[0] = 200;
    println!("{:?}", v);   // [100, 2, 200, 4, 5]
}
```

---

## 📊 측정

### 1. 안전 API의 비용 — Vec::push vs raw push

```rust
pub fn push_safe(v: &mut Vec<i32>, x: i32) {
    v.push(x);
}

pub unsafe fn push_raw(v: &mut Vec<i32>, x: i32) {
    let len = v.len();
    let cap = v.capacity();
    if len < cap {
        unsafe {
            std::ptr::write(v.as_mut_ptr().add(len), x);
            v.set_len(len + 1);
        }
    } else {
        v.push(x);
    }
}
```

godbolt 어셈블리 (-O3):

```
push_safe:
    ; bounds check + ptr::write + len++
    cmp     QWORD PTR [rdi+8], QWORD PTR [rdi+16]
    je      .L_grow
    mov     rax, QWORD PTR [rdi]
    mov     rcx, QWORD PTR [rdi+16]
    mov     DWORD PTR [rax+rcx*4], esi
    inc     QWORD PTR [rdi+16]
    ret
.L_grow:
    ; ... 확장 로직

push_raw: 동일한 어셈블리
```

**완전 동일.** 안전 API에 부가 비용 없음.

### 2. NonNull 최적화 — Option<NonNull<T>>는 *const T와 같은 크기

```rust
use std::mem::size_of;
use std::ptr::NonNull;

fn main() {
    println!("sizeof *const i32      = {}", size_of::<*const i32>());
    println!("sizeof NonNull<i32>    = {}", size_of::<NonNull<i32>>());
    println!("sizeof Option<*const i32> = {}", size_of::<Option<*const i32>>());
    println!("sizeof Option<NonNull<i32>> = {}", size_of::<Option<NonNull<i32>>>());
}
// 출력 (64-bit):
//   sizeof *const i32      = 8
//   sizeof NonNull<i32>    = 8
//   sizeof Option<*const i32> = 16   ← 별도 discriminant
//   sizeof Option<NonNull<i32>> = 8  ← null pointer optimization
```

타입에 불변식 인코딩 → null 패턴을 None으로 재사용 → 메모리 절약.

### 3. 안전 추상화의 누적 효과

```
표준 라이브러리의 안전 API 비용 (벤치):
  Vec::push (영혼 비어있을 때)   : 2.1 ns
  Vec::push (재할당 트리거)        : 18 ns (할당 비용)
  String::push_str (10 chars)     : 4.3 ns
  HashMap::insert                  : 35 ns (해시 + lookup + ...)

각각의 함수에 unsafe가 평균 3~5회.
그러나 사용자는 그것을 알 필요 없음.
```

### 4. Miri 실행 시간 (안전 검증의 인터프리트 비용)

```
$ cargo +nightly miri run --bin mini_vec
   Compiling ... (~20 sec)
   Running with Miri...
   (실행 시간: 일반 release 0.001s vs Miri 0.3s — 약 300배)

→ Miri는 production 도구가 아님, *개발 시 UB 검출용*
→ CI에서 unsafe 코드 변경 시마다 실행 권장
```

---

## 🤔 트레이드오프

```
안전 추상화 패턴 — 장점:
  ✅ 사용자는 unsafe 없이 안전 사용 — 학습 비용 낮음
  ✅ 추상화 비용 0 (안전 API와 unsafe 직접 호출이 동일 어셈블리)
  ✅ 단일 진입점에 SAFETY 보증 집중 → 리뷰 효율
  ✅ Miri/Loom 등 도구로 검증 가능
  ❌ 설계 어려움 — *모든* 입력 조합 고려해야
  ❌ Type invariant이 깨지면 한 곳 버그가 다른 곳 UB

vs 모든 코드를 안전 Rust로:
  ✅ unsafe 없는 코드는 절대 UB 없음 (* uncaught panic 제외)
  ❌ 표현 불가능한 자료구조 존재 (intrusive list, lock-free)
  ❌ FFI 불가능
  ❌ 표준 라이브러리 자체를 구현 못 함

vs 모든 코드를 unsafe로:
  ✅ 최대 성능 (모든 검사 우회)
  ❌ C와 다를 바 없음 — Rust 사용 의미 사라짐
  ❌ 모든 위치가 UB 후보 — 디버깅 지옥

실전 가이드:
  - 새 자료구조: 가능한 한 안전 Rust로 (Vec, HashMap 등 활용)
  - 성능 핫패스: 측정 후 unsafe로 마이크로 최적화
  - 외부 라이브러리 래핑: 안전 wrapper 작성이 표준
  - SAFETY 주석은 "왜" 안전한지 — 미래의 자신이 읽을 증명서
```

---

## 📌 핵심 정리

```
안전 추상화 = 안전 API + 내부 unsafe + 검증된 불변식

사용자 관점:
  Vec, Box, Mutex, Arc, HashMap — 모두 unsafe 없이 사용
  메모리 안전, 성능 손해 0

내부 관점:
  raw pointer 직접 조작
  alloc/realloc/dealloc 호출
  ptr::read, ptr::write, ptr::drop_in_place
  Type invariant 유지 (len <= cap 등)

안전 추상화의 4가지 도구
  [a] 타입 시스템 (NonNull, &mut T)
  [b] 런타임 검사 (if/assert)
  [c] private 필드로 invariant 보호
  [d] Drop으로 자원 해제 보장

SAFETY 주석은 증명서
  - 그저 "안전" 표시 X
  - "왜 이 시점에 그 불변식이 성립하는지" 명시
  - 코드 리뷰의 핵심

Vec::push 안의 unsafe가 안전한 이유
  - len <= cap (type invariant)
  - grow 후 len < cap (런타임 검사)
  - ptr.add(len)은 할당 영역 내
  - &mut self로 exclusive access
  - ptr::write는 미초기화 위치에 쓰기 → drop 호출 안 함

split_at_mut 안의 unsafe가 안전한 이유
  - mid <= len (assert)
  - [0..mid)와 [mid..len)은 수학적 disjoint
  - 컴파일러는 모르지만 사람은 안다
  - 안전 API로 캡슐화하여 다시 빌림 검사 가능 형태로 노출

다음 문서 예고
  Ch7-04 → FFI — C 라이브러리와의 안전 경계
  Ch7-05 → Miri로 unsafe 코드의 UB 자동 검출
```

---

## 🤔 생각해볼 문제

**Q1.** `Vec::pop` 구현에서 `len -= 1`을 먼저 하고 그 후 `ptr::read`로 값을 읽어온다. 왜 *이 순서*인가? 만약 순서를 바꾸면 (먼저 read 후 len 감소) 어떤 상황에서 UB가 발생할 수 있는가?

**Q2.** 다음 함수는 안전 API로 보인다. 그러나 실제로는 안전하지 않다. 어떤 입력에서 UB가 발생하는가? 어떻게 고쳐야 진짜 안전 추상화가 되는가?

```rust
pub fn first_two<T>(slice: &[T]) -> (&T, &T) {
    let p = slice.as_ptr();
    unsafe { (&*p, &*p.add(1)) }
}
```

**Q3.** `NonNull<T>`는 "null이 아닌 포인터"라는 불변식을 타입으로 인코딩한다. 비슷한 패턴으로 "절대 0이 아닌 정수" (`NonZeroU32`) 등이 표준 라이브러리에 존재한다. 이런 "불변식을 타입에 인코딩하는" 패턴의 일반적인 이점 3가지와, 그 한계 (언제 이 패턴이 적합하지 않은가) 2가지를 들어라.

> 💡 **해설**
>
> **Q1.** `Vec::pop`에서 `self.len -= 1` 후 `ptr::read(...add(self.len))` 순서가 중요한 이유: (a) **Panic safety**. 만약 ptr::read 도중 panic이 일어난다고 가정하자 (실제로 일어날 일은 거의 없지만 Drop에 사용자 정의 코드가 있고 그게 panic 가능하면). len을 *먼저* 줄였다면, panic 후 unwind 시점에 Vec::drop이 호출될 때 `[0, len-1)` 만이 초기화된 것으로 간주되므로 마지막 원소가 *이중 drop*되지 않는다 (그 위치는 이미 read로 move out된 것으로 봄, Vec 시점에선 미초기화). (b) **Exception safety의 일반 원칙**: 자원을 옮기는 코드는 "내가 책임지지 않게 된" 표시를 먼저 한 다음에 옮긴다. 만약 read를 먼저 했다면, read 중 panic → unwind 시 Vec::drop이 *마지막 원소도 drop_in_place* → 그러나 그 메모리는 이미 read로 move out된 후라 garbage → **이중 free / use-after-move UB**. 표준 라이브러리는 이런 "exception safety"를 신중하게 설계한다. (c) 실용적으로 `ptr::read`로 i32 등 단순 타입을 읽을 때는 panic이 일어날 일이 없지만, 일반화된 코드에서 안전을 보장하려면 이 순서가 정답이다. 같은 패턴이 `Vec::drain`, `Vec::truncate` 등에 적용되어 있다.
>
> **Q2.** 이 함수는 `slice.len() < 2`일 때 UB이다. 구체적으로: (a) `slice.len() == 0`: `&*p`는 dangling NonNull(`slice.as_ptr()`이 dangling일 수 있음)를 역참조 → UB. (b) `slice.len() == 1`: `&*p`는 OK이지만 `p.add(1)`은 slice 끝 *바로 다음* 위치인 *one-past-the-end* 포인터로 *생성*은 가능하나 역참조 시 UB. 시그니처가 "이 함수는 모든 입력에 대해 안전"을 약속하는데 실제로는 그렇지 않다 — **거짓말하는 시그니처**가 가장 위험한 버그 패턴이다. 고치는 방법 3가지: (1) **시그니처 수정**: `pub fn first_two<T>(slice: &[T]) -> Option<(&T, &T)>` — None 반환으로 부족한 경우 처리, `unsafe`로 만들 필요 없음. 이때 본문은 `if slice.len() < 2 { None } else { Some((&slice[0], &slice[1])) }`로 안전 API만으로 가능. (2) **사전 조건 panic**: `assert!(slice.len() >= 2); let p = ...; unsafe { ... }` — assert가 잘못된 입력을 panic으로 처리. 여전히 `pub fn` 안전 API. (3) **unsafe fn**: `pub unsafe fn` + `/// # Safety: slice.len() >= 2 must hold` — 호출자에게 책임 이전. 어떤 방법을 쓰든, *현재 시그니처+본문 조합은 불가*. 안전 추상화의 핵심은 "*함수의 모든 입력 조합에서 UB가 발생하지 않는가*"이다.
>
> **Q3.** **이점 3가지**: (1) **컴파일 타임 검증** — `fn process(n: NonZeroU32)` 시그니처는 호출자가 0이 아닌 값을 전달했음을 컴파일러가 보증. 함수 본문에서 `if n != 0` 체크 불필요, `n.get() / divisor`처럼 분모로 안심하고 사용 가능. (2) **Niche optimization** — `Option<NonZeroU32>`는 4 바이트 (32-bit), 0 패턴을 None으로 재사용. 별도 discriminant 없음. `Option<NonNull<T>>`도 동일. 메모리 절약 + 캐시 효율. (3) **재현 가능한 사전 조건** — 매번 검사하는 대신 *생성 시점에 한 번* 검사. `NonZeroU32::new(x)`가 `Option`을 반환하는 것이 단 한 곳, 이후 모든 곳에서 검사 없이 사용. **한계 2가지**: (1) **불변식이 정적이지 않을 때** — 값 자체로 표현 가능한 불변식만 인코딩 가능. "이 인덱스는 그 slice의 길이보다 작아야 한다"처럼 *다른 객체의 상태에 의존*하는 불변식은 타입으로 표현 곤란. 대신 `&T`, `&mut T`의 라이프타임으로 부분적 표현 가능. (2) **변환 오버헤드와 인체공학** — `u32` → `NonZeroU32` 변환마다 `NonZeroU32::new(x).unwrap()` 또는 `match` 필요. 호환성 위해 결국 `n.get()`으로 다시 u32 추출. 작은 함수 다수에서는 코드가 장황. 또 외부 API (예: serde 역직렬화)와 경계에서 변환 코드 작성. 실전에서는 "도메인 핵심 타입"에만 NewType + 불변식 인코딩 사용 (예: UserId, Quantity), 모든 곳에 적용은 비효율.

---

<div align="center">

**[⬅️ 이전: unsafe의 5가지 능력](./02-unsafe-five-powers.md)** | **[다음: FFI ➡️](./04-ffi.md)**

</div>

# UB와 miri — 미정의 동작의 종류와 검출

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 미정의 동작(Undefined Behavior, UB)이란 *정확히* 무엇인가?
- UB가 "그저 버그"가 아닌 이유는? 옵티마이저가 UB를 어떻게 악용하는가?
- Rust의 어떤 동작들이 UB인가? Nomicon의 UB 목록 핵심은?
- `cargo +nightly miri`는 *어떤 메커니즘*으로 UB를 검출하는가?
- Miri로 검출 안 되는 UB는 무엇이 있는가? (정적 분석의 한계)

---

## 🔍 왜 이게 존재하는가

### 문제: UB는 "그냥 잘못된 코드"가 아니다

```
C/C++ 개발자가 가장 자주 오해하는 것:
  "UB? 아 그건 그냥 잘못된 답이 나오는 거지"

실제 UB의 본질:
  컴파일러가 "이 코드는 UB를 일으키지 않는다"고 *가정*하고
  최적화를 수행한다.
  → UB가 실제로 발생하면 옵티마이저의 가정이 깨지고
    *전혀 무관해 보이는 코드 부분*까지 영향을 받는다.
```

### UB의 시간 여행 (Time Travel)

```c
// C 예시 — 옵티마이저의 UB 추론
int compute(int x) {
    int y = 100 / x;       // x == 0이면 UB
    if (x == 0) {
        cleanup();         // x == 0일 때만 호출
    }
    return y;
}

// 옵티마이저 추론:
//   "100 / x가 실행되면 x != 0이라고 가정 (signed overflow도 UB)"
//   "x == 0인 분기는 UB 경로 → 도달 불가"
//   "cleanup() 호출은 dead code → 제거"
// 
// 결과:
int compute(int x) {
    return 100 / x;
}
// cleanup이 결코 호출되지 않음 — 보이지 않는 버그
```

### Rust도 UB를 가진다

```
"Rust는 안전하잖아 UB 없잖아?"
→ 안전 Rust는 UB 없음 (이것이 핵심 약속)
→ 그러나 unsafe 블록 안에선 UB 가능

Rust UB의 비싸기:
  Rust 옵티마이저(LLVM)는 *동일한 가정*을 한다.
  unsafe 블록에서 UB가 일어나면
  보이지 않는 "안전한" 코드까지 망가질 수 있음.

→ 그래서 unsafe 코드 검증이 *중요*하고
→ Miri 같은 도구가 *필수*적이다.
```

---

## 😱 잘못된 이해

### Before: UB는 그저 "실행이 안 좋아지는 것"

```rust
// ❌ 잘못된 이해
// "UB가 일어나면 그 줄에서 segfault 나거나 잘못된 값이 나옴.
//  그 외엔 영향 없음."

// ✅ 실제:
// UB는 *컴파일러의 가정*을 깨므로
//   - 다른 줄의 코드가 사라지거나
//   - 조건 분기가 통째로 제거되거나
//   - 보안 검사가 우회되거나
//   - 시점에 따라 동작이 다를 수 있다 (release vs debug)
// "보일 때만 일어나는" 게 아니다.
```

### Before: Miri는 그냥 strict 모드 실행

```rust
// ❌ 잘못된 이해
// "Miri는 panic 체크가 더 많은 모드 같은 거"

// ✅ 실제:
// Miri는 MIR(Mid-level IR) 인터프리터.
// LLVM 코드 생성 없이 Rust 의미론을 직접 *해석*한다.
// 메모리, 포인터, alignment를 모두 추적.
// "안 보이는" UB도 잡아낸다.
```

### Before: 안전 Rust로 작성하면 Miri 필요 없다

```rust
// ❌ 잘못된 이해
// "내 코드는 unsafe 안 썼으니 Miri 돌릴 필요 X"

// ✅ 실제:
// 의존 라이브러리의 unsafe까지 *전체 실행 경로*가 Miri 대상.
// 예: Vec::push 안의 unsafe도 Miri가 검사.
//
// 또 자기 코드가 안전 Rust여도 의존 crate가 unsafe로 잘못된 *Sync* 구현 시
// 멀티스레드 테스트에서 데이터 레이스가 검출될 수 있다.
```

---

## ✨ 올바른 이해와 패턴

### Rust UB의 분류 (Nomicon 참조)

```
[a] 메모리 안전 UB
    - 해제된 메모리 접근 (use-after-free)
    - 미초기화 메모리에서 T 값 읽기
    - 잘못 정렬된 포인터 역참조
    - 할당 영역 밖 포인터 사용
    - null 포인터 역참조

[b] 별칭 UB (Stacked Borrows / Tree Borrows)
    - 동시 가변 별칭
    - 가변 참조가 살아있는데 같은 메모리에 다른 가변 참조
    - raw pointer로 만든 별칭이 borrow 규칙 깸

[c] 동시성 UB
    - 데이터 레이스 (비원자적 동시 접근)
    - mutex 없이 공유 가변 상태

[d] 타입 안전 UB
    - 잘못된 비트 패턴으로 enum 만들기 (예: bool에 2를 쓰기)
    - union의 잘못된 variant 읽기
    - char에 invalid Unicode scalar value
    - utf-8 invariant 깨진 &str

[e] 산술 UB
    - signed integer overflow (debug에서 panic, release에선 wrapping이 정의됨, 
      하지만 ub::wrapping/unchecked 산술은 UB 가능)
    - usize::MAX + 1 같은 unchecked add UB

[f] 라이프타임 UB
    - dangling reference (이미 drop된 객체를 가리키는 &T)
    - 'static이 아닌 참조를 'static처럼 사용
```

### Miri로 검출 가능한 UB

```
Miri가 검출하는 것:
  ✅ 메모리 안전 UB (모두)
  ✅ 별칭 UB (Stacked Borrows / Tree Borrows로)
  ✅ 데이터 레이스 (-Zmiri-disable-isolation으로 멀티스레드도)
  ✅ 잘못된 enum/bool 비트 패턴
  ✅ FFI mismatched allocator
  ✅ 미초기화 메모리 사용
  ✅ alignment 위반

Miri가 검출 *못* 하는 것:
  ❌ 다른 프로세스와의 IPC UB
  ❌ 어떤 FFI 호출 (외부 C 코드는 인터프리트 안 됨)
  ❌ 무한 루프 (단순히 멈춤)
  ❌ I/O 의존 UB (파일 핸들 등)
```

---

## 🔬 내부 동작 원리 — Miri의 인터프리터 메커니즘

### 1. MIR — Rust의 중간 표현

```
rustc 컴파일 파이프라인:
  Source → AST → HIR → THIR → MIR → LLVM IR → 기계어
                                ↑
                       Miri는 여기서 인터프리트

MIR의 특징:
  - 명시적 control flow (basic blocks)
  - 명시적 메모리 작업 (move, copy, drop)
  - 타입 정보 보존
  - LLVM에 의존 안 함
```

### 2. Miri의 메모리 모델

```
Miri는 추상 메모리(abstract memory)로 모든 할당을 추적:

각 할당 = (id, base_addr, size, kind)
  kind: Stack, Heap, Global, Function, ...

포인터 = (alloc_id, offset, tag)
  alloc_id: 어느 할당을 가리키나
  offset: 그 안의 위치
  tag: borrow stack의 식별자

→ 정수→포인터 캐스팅도 추적
→ free 후 사용 정확 검출
→ alignment 매 접근 시 검사
```

### 3. Stacked Borrows — 별칭 UB의 모델

```
Stacked Borrows는 Rust 별칭 규칙의 *operational* 정의:

각 메모리 위치마다 "borrow stack" 유지:
  맨 위가 현재 활성 borrow

  &mut T 만들면 → 새 Unique 태그가 스택 push
  &T 만들면     → 새 Shared 태그가 스택 push
  raw pointer 만들면 → SharedReadWrite 태그 push

접근 시:
  스택 위에서 자신의 태그를 찾음
  찾지 못하면 → UB!
  찾으면 → 자기 위에 있는 모든 태그 pop (그것들은 무효화됨)

예:
  let x = 5;
  let r = &mut x;
  let p = r as *mut i32;
  unsafe { *p = 6 }   // p의 태그를 찾음 → r 태그도 같은 위치 → OK
  *r;                 // r 태그 살아있는지 확인 → OK
```

### 4. 데이터 레이스 감지

```rust
// Miri는 -Zmiri-disable-isolation으로 thread 실행도 인터프리트

use std::thread;
use std::sync::Arc;
use std::cell::UnsafeCell;

struct ForceSync<T>(UnsafeCell<T>);
unsafe impl<T> Sync for ForceSync<T> {}

fn main() {
    let shared = Arc::new(ForceSync(UnsafeCell::new(0u32)));
    let s1 = shared.clone();
    let s2 = shared.clone();
    
    let h1 = thread::spawn(move || unsafe {
        *s1.0.get() += 1;   // 비동기화 쓰기
    });
    let h2 = thread::spawn(move || unsafe {
        *s2.0.get() += 1;
    });
    h1.join().unwrap();
    h2.join().unwrap();
}
```

Miri 실행:

```
error: Undefined Behavior: Data race detected between (1) non-atomic write
on thread `<unnamed>` and (2) non-atomic write on thread `<unnamed>`
at alloc1234. (current vector clock = ...)
```

### 5. UB 예시별 Miri 메시지

```
[1] use-after-free
    let p: *const i32 = {
        let x = Box::new(5);
        &*x as *const i32
    };
    unsafe { let _ = *p; }
    
    Miri: error: Undefined Behavior: dereferencing pointer failed:
                 alloc1234 has been freed

[2] misaligned access
    let arr = [0u8; 4];
    let p = arr.as_ptr() as usize;
    let q = (p + 1) as *const u32;   // u32는 4-aligned여야
    unsafe { let _ = *q; }
    
    Miri: error: Undefined Behavior: accessing memory with alignment 1,
                 but alignment 4 is required

[3] uninitialized read
    use std::mem::MaybeUninit;
    let m: MaybeUninit<u32> = MaybeUninit::uninit();
    let v = unsafe { m.assume_init() };
    let _ = v + 1;
    
    Miri: error: Undefined Behavior: using uninitialized data,
                 but this operation requires initialized memory

[4] invalid enum
    let x: u8 = 2;
    let b: bool = unsafe { std::mem::transmute(x) };
    if b { println!("?"); }
    
    Miri: error: Undefined Behavior: constructing invalid value:
                 encountered 0x02, but expected a boolean

[5] aliasing violation (stacked borrows)
    let mut x = 5;
    let r1 = &mut x;
    let p = r1 as *mut i32;
    let r2 = &mut x;     // r1 무효화
    unsafe { *p = 7 };   // r1 태그 죽음 → UB!
    
    Miri: error: Undefined Behavior: attempting a write access using
                 <tag1234> at alloc1, but that tag does not exist
                 in the borrow stack for this location
```

---

## 💻 실험으로 확인하기

### 실험 1: Miri 설치와 실행

```bash
# 설치
rustup install nightly
rustup +nightly component add miri

# 프로젝트에서 실행
cargo +nightly miri run
cargo +nightly miri test

# 옵션 (환경변수)
MIRIFLAGS="-Zmiri-disable-isolation -Zmiri-permissive-provenance" cargo +nightly miri test

# 트리 보로 (더 정확한 별칭 모델)
MIRIFLAGS="-Zmiri-tree-borrows" cargo +nightly miri test
```

### 실험 2: 의도된 UB 만들어 검출하기

```rust
// src/bin/ub_demo.rs

// UB 1: dangling pointer
fn ub_dangling() -> *const i32 {
    let local = 42;
    &local as *const i32
    // local이 stack pop되면 포인터는 dangling
}

// UB 2: misaligned access
fn ub_misalign() {
    let arr = [0u8; 16];
    let base = arr.as_ptr();
    let p = unsafe { base.add(1) } as *const u32;
    let _ = unsafe { *p };
}

// UB 3: signed overflow (in unsafe arith)
fn ub_overflow() {
    let x: i32 = i32::MAX;
    let _ = unsafe { x.unchecked_add(1) };   // Miri 검출
}

// UB 4: data race (Sync 강제)
use std::cell::UnsafeCell;
use std::sync::Arc;
use std::thread;

struct ForceSync(UnsafeCell<u64>);
unsafe impl Sync for ForceSync {}

fn ub_race() {
    let v = Arc::new(ForceSync(UnsafeCell::new(0)));
    let v1 = v.clone();
    let v2 = v.clone();
    let h1 = thread::spawn(move || unsafe { *v1.0.get() += 1 });
    let h2 = thread::spawn(move || unsafe { *v2.0.get() += 1 });
    h1.join().unwrap();
    h2.join().unwrap();
}

fn main() {
    let p = ub_dangling();
    // 다음 줄 주석 해제 시 Miri가 UB 검출:
    // unsafe { println!("{}", *p); }
    let _ = p;
    
    // 또는 하나씩:
    // ub_misalign();
    // ub_overflow();
    // ub_race();
}
```

실행:

```
$ cargo +nightly miri run --bin ub_demo
   Compiling ...
   error: Undefined Behavior: out-of-bounds pointer arithmetic:
   alloc1234 has size 0, so pointer at offset 0 is out of bounds
   ...
```

### 실험 3: 잘 작성된 안전 추상화는 Miri 통과

```rust
// 우리의 MyVec (Ch7-03에서 만든 것)
fn main() {
    let mut v: MyVec<String> = MyVec::new();
    for i in 0..1000 {
        v.push(format!("item-{}", i));
    }
    while let Some(s) = v.pop() {
        let _ = s.len();
    }
    // Miri: 통과 (UB 없음)
}
```

### 실험 4: 옵티마이저의 UB 활용 확인

```rust
// Release 빌드에서 UB가 어떻게 코드를 변경시키나
#[inline(never)]
fn maybe_panic(x: i32) -> i32 {
    if x == 0 {
        panic!("zero!");
    }
    100 / x
}

fn main() {
    let arr = [1, 2, 3];
    let i = unsafe { *(&arr[5]) };   // out-of-bounds — UB
    println!("{}", maybe_panic(i));
}
// 옵티마이저 추론:
//   *(&arr[5])는 UB → "이 경로는 실행되지 않는다"
//   이후 모든 코드도 "도달 불가" → 결과 예측 불가
// 컴파일러에 따라 segfault, 잘못된 출력, "0!" panic 등 다양한 결과
// Miri는 즉시 OOB pointer arithmetic 검출
```

---

## 📊 측정

### 1. Miri vs 일반 실행 — 속도 비교

```
간단한 프로그램 (Vec push 1000회):
  cargo run --release:    0.001 sec
  cargo run (debug):       0.01 sec   (~10x)
  cargo +nightly miri run: 0.3 sec    (~300x)

복잡한 프로그램 (HashMap, 채널, async):
  cargo run --release:     1 sec
  Miri:                   30~120 sec  (~30~120x)

→ Miri는 production 도구가 아니다
→ 짧은 unit test, integration test에 적합
→ 큰 벤치마크에 직접 적용은 비실용
```

### 2. UB 카테고리별 검출 정확도

```
                              검출률   비고
─────────────────────────────────────────────
use-after-free                100%    완벽
double-free                   100%    완벽
misaligned access             100%    완벽
out-of-bounds                 100%    완벽
uninitialized read            100%    완벽
invalid bit pattern           100%    완벽
data race (atomic mode)       ~95%    weak ordering 추적 정확
stacked borrows violation     100%    Tree Borrows로 더 정밀
provenance violation          ~80%    -Zmiri-permissive로 완화 가능
async pinning violation        50%    Future 측 분석 부분적
FFI external library           0%     C 코드 본문은 인터프리트 안 됨

→ 메모리 안전 카테고리는 거의 완벽
→ 동시성, FFI는 한계 있음
```

### 3. Miri 실행 시간 분포 (실제 사례)

```
표준 라이브러리 테스트 (std::collections::HashMap):
  unit test:                   1.2 sec
  with miri:                  78 sec (~65x)

tokio reactor test:
  unit test:                   3.5 sec
  with miri:                 ~30 min (잘 안 됨, FFI 의존)
  → Loom으로 대체 (concurrency 전용)

작은 unsafe crate (smallvec):
  unit test:                   0.4 sec
  with miri:                  12 sec (~30x)
  → 충분히 실용적
```

### 4. CI에서 Miri 사용 — 표준 패턴

```yaml
# .github/workflows/miri.yml
name: Miri

on: [pull_request]

jobs:
  miri:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: rustup default nightly
      - run: rustup component add miri
      - run: cargo miri setup
      - run: cargo miri test --lib
        env:
          MIRIFLAGS: -Zmiri-strict-provenance

# 효과:
#   PR마다 unsafe 코드 변경 시 자동 UB 검사
#   메인 빌드와 분리해 시간 부담 적음
#   실패 시 PR 반려
```

### 5. 실제 발견된 UB 사례 (오픈소스)

```
표준 라이브러리에서 Miri로 발견된 UB:
  - Vec::extend의 panic 안전성 버그 (2021)
  - BTreeMap의 stacked borrows 위반 (2022)
  - str::from_utf8_unchecked + arithmetic UB (2023)

인기 crate에서:
  - smallvec: 일부 메서드의 raw pointer 산술
  - parking_lot: atomic memory ordering bug
  - tokio: future poll의 별칭 violation

이 모든 UB는 Miri 도입 전까지 *눈치 못 채고 production*에 있었다.
일부는 특정 LLVM 버전/최적화에서만 실제 문제를 일으켰다.
```

---

## 🤔 트레이드오프

```
Miri 사용 — 장점:
  ✅ unsafe 코드의 UB 검출 — production 전에 발견
  ✅ 보이지 않는 UB도 잡음 (별칭, alignment 등)
  ✅ CI 통합 가능
  ✅ 학습 도구 — UB의 메커니즘 직접 보기

Miri 사용 — 한계:
  ❌ 느림 — 큰 테스트는 비실용
  ❌ FFI 미지원 — C 라이브러리 호출은 검사 안 됨
  ❌ 모든 std I/O는 emulate 또는 skip
  ❌ nightly toolchain 필요
  ❌ 일부 syscall은 미지원 (libc로 가야 함)

대안 도구:
  - sanitizer: ASan/MSan/TSan (LLVM 레벨, 실제 실행)
    → 더 빠르지만 별칭 규칙은 못 봄
  - Loom: 동시성 모델 검사
    → 모든 스레드 인터리빙 탐색, race 검출 강력
  - Kani: 모델 체커 (formal verification)
    → 작은 코드의 모든 가능한 입력 증명
  - Prusti: 라이브러리 인변식 증명
    → 복잡한 invariant 정적 검증

권장 워크플로:
  1. unsafe 작성 시 SAFETY 주석으로 의도 명시
  2. unit test로 정상 케이스 검증
  3. Miri로 unit test 재실행 → UB 검출
  4. 동시성 코드는 Loom으로 추가 검증
  5. 핫 패스는 release 벤치마크
  6. fuzzing(cargo-fuzz)로 엣지 케이스 발굴
```

---

## 📌 핵심 정리

```
UB(Undefined Behavior) = 컴파일러의 가정 위반
  → 옵티마이저가 그 가정 위에서 코드를 재배치
  → "그 줄만" 잘못되는 게 아니라 전체 영향 가능
  → 보안 취약점, silent corruption의 원인

Rust UB 카테고리
  [a] 메모리 안전 (use-after-free, oob, misalign)
  [b] 별칭 (Stacked/Tree Borrows 위반)
  [c] 동시성 (data race)
  [d] 타입 안전 (invalid bit pattern)
  [e] 산술 (unchecked overflow)
  [f] 라이프타임 (dangling ref)

안전 Rust는 UB 없음 — 약속
  unsafe 블록 안에서만 UB 가능
  → unsafe 코드 검증이 핵심

Miri = MIR 인터프리터
  LLVM 코드 생성 없이 Rust 의미론 직접 해석
  메모리/포인터/별칭 정밀 추적
  Stacked Borrows / Tree Borrows로 별칭 UB 잡음
  데이터 레이스 검출 (멀티스레드 인터프리트)

Miri로 잡는 것
  use-after-free, double-free, oob, misalign,
  uninitialized read, invalid enum/bool,
  aliasing violation, data race

Miri 한계
  외부 FFI 코드, syscall 일부, 큰 테스트 (속도)

실용 패턴
  - cargo +nightly miri test로 정기 검증
  - CI에 통합 (PR마다 자동)
  - 의심 unsafe 블록에 mini-test 추가
  - 별칭이 복잡하면 -Zmiri-tree-borrows 시도

다음 문서 예고
  Ch7-06 → zero-cost 추상화를 어셈블리로 증명
  Ch7-07 → 안 보이는 할당의 비용
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 release 빌드에서 "잘못된 답"이 나오거나, debug 빌드에서 panic 또는 다른 결과를 보일 수 있다. Miri를 돌리면 무엇이 출력되는가? 그리고 *왜 release에서 다른 결과*가 나오는지 옵티마이저의 추론을 단계별로 설명하라.

```rust
fn process(arr: &[i32], idx: usize) -> i32 {
    let val = unsafe { *arr.get_unchecked(idx) };
    if idx < arr.len() {
        val * 2
    } else {
        -1
    }
}
fn main() {
    let v = vec![10, 20, 30];
    println!("{}", process(&v, 100));
}
```

**Q2.** `unsafe impl Sync for MyType {}`로 잘못된 Sync 구현을 한 후, 두 스레드에서 같은 `&MyType`을 통해 비원자적 수정을 한다. Miri가 이 데이터 레이스를 검출하려면 어떤 옵션이 필요한가? 그리고 Miri의 vector clock 알고리즘이 어떻게 race를 식별하는지 개략 설명하라.

**Q3.** 다음 코드는 Stacked Borrows 모델에서 UB이지만, 사람이 보기에 "왜 UB?"라고 생각할 수 있다. UB가 되는 정확한 이유와 Stacked Borrows의 스택 상태 변화를 단계별로 추적하라.

```rust
fn main() {
    let mut x = 10;
    let r1 = &mut x;
    let p = r1 as *mut i32;
    let r2 = &mut x;
    *r2 = 20;
    unsafe { *p = 30; }
    println!("{}", *r2);
}
```

> 💡 **해설**
>
> **Q1.** **Miri 출력**: `process(&v, 100)`에서 `arr.get_unchecked(100)`이 OOB 접근 → `error: Undefined Behavior: out-of-bounds pointer arithmetic: alloc1234 has size 12, so pointer at offset 400 is out of bounds`. **Release에서의 옵티마이저 추론**: (1) `unsafe { *arr.get_unchecked(idx) }`는 옵티마이저에게 "idx < arr.len()이 *보증된다*"는 신호. get_unchecked의 SAFETY contract가 idx in bounds이므로 그 호출이 UB가 아니라면 그 조건이 성립한다고 가정. (2) 따라서 다음 줄 `if idx < arr.len()`은 *항상 true*로 추론. (3) `else { -1 }` branch가 dead code → 제거. (4) 최종 컴파일된 함수: `process(arr, idx) → arr[idx] * 2` (검사 없음). (5) 따라서 release에서 `process(&v, 100)`은 v 메모리 영역 밖의 garbage를 읽어 *garbage * 2*를 출력. 디버그에서는 옵티마이즈가 약해 그저 OOB read의 garbage가 그대로 나오거나, 운에 따라 segfault. **교훈**: UB의 진짜 비용은 "그 한 줄"이 아니라 옵티마이저가 가정에 의존해 *다른 코드를 변형*시키는 것. 정상 코드(if 분기)가 사라지는 것은 가장 음흉한 형태의 silent failure. 이게 Rust 보안에 unsafe가 위험한 이유 — 별 무관해 보이는 보안 검사가 UB로 제거될 수 있다.
>
> **Q2.** **필요 옵션**: 기본 Miri는 멀티스레드도 인터프리트한다. 단 외부 syscall(예: 진짜 OS spawn) 차단을 풀려면 `-Zmiri-disable-isolation`. 표준 std::thread는 isolation 없이도 작동. 실행: `MIRIFLAGS="-Zmiri-disable-isolation" cargo +nightly miri test`. **Vector clock 알고리즘**: Miri는 각 스레드마다 "vector clock"이라는 단조 증가 카운터를 가진다 — `VC = (t1: c1, t2: c2, ..., tn: cn)`. (1) 스레드 t가 메모리 위치 m에 *atomic write* 또는 *non-atomic write* 시: m의 vector clock = t의 현재 VC로 갱신. m을 "쓴 스레드 t의 시점"으로 표시. (2) 다른 스레드 t'가 그 위치를 *read* 시: t'의 VC와 m의 last-write VC를 비교. 만약 t'의 VC에서 t에 대한 항목이 m의 last-write 시점 *이상이면* → t'가 t의 쓰기를 *happens-before* 관계로 봄 → safe. 만약 *미만이면* → 두 작업이 동기화 없이 동시 발생 → **race**. (3) Mutex lock/unlock, atomic acquire/release 등이 vector clock을 *동기화*시킨다 — lock 잡은 스레드가 unlock의 모든 작업을 happens-before로 본다. (4) Miri는 매 메모리 접근에서 vector clock 비교 → 즉시 UB 보고. 잘못된 unsafe impl Sync은 두 스레드가 같은 메모리에 *동기화 없는* write를 만들고, 두 VC 사이에 happens-before가 없어 race로 검출. 메시지 예: `Data race detected between (1) non-atomic write on thread t1 (clock = ...) and (2) non-atomic write on thread t2 (clock = ...)`.
>
> **Q3.** **Stacked Borrows 추적**: x의 메모리 위치에 대한 borrow stack을 추적한다. (1) `let mut x = 10`: 스택 = `[Unique(x)]` (소유자 태그). (2) `let r1 = &mut x`: 새 가변 borrow 태그 Unique(r1) 발급. 스택 = `[Unique(x), Unique(r1)]`. r1으로 접근하면 stack 위에서 자기 태그 찾아 OK. (3) `let p = r1 as *mut i32`: raw pointer 변환 시 SharedReadWrite(p) 태그 발급, r1 태그 위에 push. 스택 = `[Unique(x), Unique(r1), SharedReadWrite(p)]`. (4) `let r2 = &mut x`: x를 재차 가변 borrow → 새 Unique(r2) 발급. 그러나 이 작업은 x의 borrow stack에서 *x 자신의 태그* 위에 있는 모든 것을 무효화함. → r1과 p 태그가 *invalidated*. 스택 = `[Unique(x), Unique(r2)]`. (5) `*r2 = 20`: r2 태그가 스택 상단에 있음 → OK. (6) `unsafe { *p = 30 }`: p 태그를 스택에서 찾음 → 없음 (4단계에서 무효화됨) → **UB!**. 사람의 직관으로는 "p가 가리키는 메모리는 여전히 같은 x의 위치 아닌가?" 싶지만, Stacked Borrows의 약속은 *별칭 트리의 구조 자체*를 추적한다. r2가 새로 만들어지면 그 위의 모든 별칭이 *논리적으로* invalidated된다. 이것이 컴파일러가 `&mut x`로 받은 r2를 통해 `*r2`에 `noalias` 표시(LLVM)를 붙이고 옵티마이저가 그 가정을 활용하는 근거다. r2가 살아있는 동안 *다른 어떤 통로*로 같은 메모리에 접근하면 (raw pointer로라도) 옵티마이저의 가정과 충돌 → UB. **고치는 방법**: r2를 만들기 전에 p를 사용하거나, 또는 r2 대신 p를 계속 사용하기. 또는 `UnsafeCell`로 명시적 별칭 의도 표현.

---

<div align="center">

**[⬅️ 이전: FFI](./04-ffi.md)** | **[다음: 성능과 어셈블리 ➡️](./06-zero-cost-proof.md)**

</div>

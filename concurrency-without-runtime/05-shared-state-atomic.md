# 공유 상태 (Atomic) — C++ 메모리 모델을 채택한 happens-before 표기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `AtomicUsize`는 `Mutex<usize>`와 무엇이 다르며 *언제* 더 빠른가?
- `Ordering::Relaxed`/`Acquire`/`Release`/`AcqRel`/`SeqCst` 다섯 가지의 정확한 의미는?
- "happens-before"란 무엇이며 Acquire/Release 쌍이 어떻게 만드나?
- Rust의 메모리 모델이 C++20 메모리 모델과 *같은* 이유는?
- Java의 `volatile`은 Rust의 어떤 Ordering에 해당하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: Mutex로 1을 더하는 비용

```rust
use std::sync::Mutex;
let m = Mutex::new(0);
{
    let mut g = m.lock().unwrap();
    *g += 1;
}
```

```
Mutex의 비용:
  uncontended: 잠금 acquire (CAS) + 해제 → ~30ns
  contended: 다른 스레드 양보, syscall → 마이크로초
  
단순한 카운터 +1에 너무 비싸다.
운영체제까지 안 가도 되는 *원자적 산술 연산* 명령이 CPU에 있다.
```

### CPU의 원자적 명령

```
x86-64:
  lock xadd       — fetch-and-add 원자적
  lock cmpxchg    — compare-and-swap 원자적
  
ARM AArch64:
  ldxr/stxr       — load-exclusive / store-exclusive
  ldaxr/stlxr     — acquire/release 변종
  
이런 명령들은 *수 ns*에 끝난다.
이걸 직접 노출하면 Mutex보다 훨씬 빠른 동기화 가능.
→ Rust의 std::sync::atomic
```

### Rust의 설계 선택: C++20 메모리 모델 채택

```
Rust는 1.0 (2015)부터 명시적으로 C++ 메모리 모델을 채택했다.

이유:
  1. LLVM이 이미 구현 — backend 코드 생성기 재활용
  2. 학술적으로 검증된 모델 (10년+ 연구)
  3. 동일 명령 → 동일 보장 (cross-language compatibility)
  4. 데이터 레이스 정의가 명확
  
→ Rust의 Ordering enum은 C++의 std::memory_order와 1:1 대응
→ Rust의 atomics는 C++ atomics와 같은 어셈블리를 생성
```

### Java/Kotlin과의 차이

```
Java Memory Model (JSR-133, 2004):
  volatile = SeqCst와 유사
  synchronized = lock acquire/release 포함
  happens-before가 *언어 차원*에 정의됨
  
Java는 "동기화 구문이 자동으로 happens-before"를 부여.
Rust는 "Ordering을 *명시*해 정확한 비용으로 happens-before"를 직접 제어.

→ Java: 안전하지만 *모든* 동기화가 강함 (SeqCst 수준)
→ Rust: 정밀 제어 가능 (Relaxed로 카운터, Release로 publish)
```

---

## 😱 잘못된 이해

### Before: Atomic은 그냥 빠른 Mutex다

```rust
// ❌ 잘못된 이해
// "Atomic을 쓰면 모든 게 빨라진다"

// ✅ 실제: Atomic은 *단일 워드 연산*에만 적용
use std::sync::atomic::{AtomicU64, Ordering};
let a = AtomicU64::new(0);

// OK: 64-bit 정수 증가
a.fetch_add(1, Ordering::Relaxed);

// 문제: 복합 자료구조는 안 됨
struct Big { x: u64, y: u64 }
// AtomicBig 없음 — 16바이트는 한 명령으로 안 됨
// → Mutex<Big> 또는 lock-free 자료구조 필요
```

### Before: SeqCst가 가장 안전하니까 그것만 쓰면 된다

```rust
// ❌ 잘못된 이해
// "Ordering::SeqCst를 쓰면 모든 race가 사라진다"

// ✅ 실제: SeqCst는 가장 비싸다
//   x86-64: lock prefix + memory fence
//   ARM: full barrier (dmb ish)
//   modern CPU: 수십 ~ 수백 ns 추가 비용

// 단순 카운터에는 Relaxed면 충분
let counter = AtomicU64::new(0);
counter.fetch_add(1, Ordering::Relaxed);  // ← 충분, 가장 빠름

// publish-subscribe 패턴에는 Release/Acquire
data.store(42, Ordering::Release);
let v = data.load(Ordering::Acquire);

// 정말로 *모든* 스레드에서 *단일 전역 순서*가 필요할 때만 SeqCst
```

### Before: volatile = atomic

```rust
// ❌ 잘못된 이해
// "C의 volatile과 같은 거다"

// ✅ 실제:
// C의 volatile: 컴파일러가 캐시 안 함 (read/write를 그대로 발행)
//   - 메모리 모델은 약함 (multi-core 동기화 보장 X)
//   - signal handler, MMIO 용도
// 
// Java의 volatile: SeqCst 수준 동기화 + happens-before
//
// Rust의 Atomic: C++ 메모리 모델, Ordering 명시
//   - Relaxed = volatile과 *유사하지만* 더 강한 보장
//   - SeqCst = Java volatile에 해당
```

---

## ✨ 올바른 이해와 패턴

### After: Ordering 다섯 가지의 정확한 의미

```rust
pub enum Ordering {
    Relaxed,    // 원자성만, 순서 보장 없음
    Release,    // 이 store 이전의 모든 쓰기가 다른 스레드의 Acquire에 보임
    Acquire,    // 이 load 이후의 모든 읽기가 다른 스레드의 Release를 봄
    AcqRel,     // RMW 연산용 (Acquire + Release)
    SeqCst,     // 모든 SeqCst 연산에 단일 전역 순서 부여
}
```

```
직관 (publish/subscribe 모델):

  생산자 스레드:
    data = 42                            // (1) 일반 쓰기
    flag.store(true, Release)            // (2) "공개"
    
  소비자 스레드:
    while !flag.load(Acquire) {}         // (3) "구독 대기"
    let v = data                         // (4) 읽기 — 42 보장
    
  Release-Acquire 동기화:
    (2)가 (3)에 보이면 → (1)도 (4)에 보임
    "Release 이전의 모든 쓰기가 Acquire 이후에 가시화"
    → "happens-before" 관계 성립
```

### After: 시각화된 happens-before

```
Thread A:                       Thread B:
                                
data = 42        ┐              while !flag.load(Acquire) {}    ▲
                 ├ "sequenced"                                  ┤ "sequenced"  
flag.store(true, ┘              let v = data                    ▼
   Release)      
   │                                ▲
   │  "synchronizes-with"           │
   └────────────────────────────────┘
   
happens-before 관계:
  A의 data=42  →  A의 flag.store  →  B의 flag.load  →  B의 v=data
  
                            ↑ 이 화살표가 Release-Acquire 동기화로 생긴 것
```

### After: 비용 비교

```
연산                            x86-64         ARM AArch64
─────────────────────────────────────────────────────────────
load(Relaxed)                  mov            ldr
load(Acquire)                  mov            ldar
load(SeqCst)                   mov            ldar + dmb
store(Relaxed)                 mov            str
store(Release)                 mov            stlr
store(SeqCst)                  mov + mfence   stlr + dmb
fetch_add(Relaxed)             lock xadd      ldxr/add/stxr loop
fetch_add(Release)             lock xadd      ldxr/add/stlxr loop
fetch_add(SeqCst)              lock xadd      + dmb           

→ x86-64는 mov가 이미 Acquire/Release 의미. SeqCst만 fence 추가.
→ ARM은 약한 메모리 모델 → ordering마다 다른 명령
```

### After: 패턴별 권장 Ordering

```
패턴                                권장
─────────────────────────────────────────────────────────────
단순 카운터 (메트릭, 통계)           Relaxed
참조 카운터 증가 (Arc::clone)        Relaxed
참조 카운터 감소 (Arc drop)          Release (감소) + Acquire (마지막 한 번)
일회성 초기화 신호                   Release / Acquire 쌍
시퀀스 락(seqlock) 등 고급            적절히 Release/Acquire
디버깅·간단한 코드 (성능 안 중요)     SeqCst
```

---

## 🔬 내부 동작 원리 — Acquire/Release 동기화와 생성 어셈블리

### x86-64 어셈블리

```rust
use std::sync::atomic::{AtomicU64, AtomicBool, Ordering};

pub fn relaxed_inc(c: &AtomicU64) {
    c.fetch_add(1, Ordering::Relaxed);
}

pub fn release_store(f: &AtomicBool) {
    f.store(true, Ordering::Release);
}

pub fn acquire_load(f: &AtomicBool) -> bool {
    f.load(Ordering::Acquire)
}

pub fn seqcst_store(f: &AtomicBool) {
    f.store(true, Ordering::SeqCst);
}
```

```asm
; x86-64 (rustc -O)

relaxed_inc:
    lock add qword ptr [rdi], 1     ; lock prefix만으로 원자적
    ret

release_store:
    mov byte ptr [rdi], 1           ; 단순 mov (x86은 강한 모델)
    ret                              ; Release는 무료

acquire_load:
    movzx eax, byte ptr [rdi]       ; 단순 mov
    ret                              ; Acquire는 무료

seqcst_store:
    mov al, 1
    xchg byte ptr [rdi], al         ; xchg는 자동 lock + full fence
    ret                              ; SeqCst만 추가 비용
```

```asm
; ARM AArch64

relaxed_inc:
.LBB0_1:
    ldxr x8, [x0]                   ; load-exclusive
    add x8, x8, #1
    stxr w9, x8, [x0]               ; store-exclusive
    cbnz w9, .LBB0_1
    ret

release_store:
    mov w8, #1
    stlrb w8, [x0]                  ; store-release (stlr)
    ret

acquire_load:
    ldarb w0, [x0]                  ; load-acquire (ldar)
    ret

seqcst_store:
    mov w8, #1
    stlrb w8, [x0]
    dmb ish                         ; full barrier
    ret
```

### Release-Acquire 동기화 메커니즘

```
하드웨어 레벨:

  CPU0 (Producer)                CPU1 (Consumer)
  ┌────────────┐                 ┌────────────┐
  │ Store buf  │                 │ Load buf   │
  │            │                 │            │
  │ store data │                 │            │
  │ store flag │                 │            │
  │ (Release)  │                 │            │
  └─────┬──────┘                 └────────────┘
        │ flush in order
        ▼
   ┌──────────┐
   │ L1/L2/L3 │   "Release" 보장:
   │ 캐시 일관성│   data 쓰기가 flag 쓰기보다
   │ (MESI)   │   먼저 다른 CPU에 visible
   └────┬─────┘
        │
        ▼
                 ┌────────────┐
                 │ Load flag  │   "Acquire" 보장:
                 │ (Acquire)  │   flag 읽기 이후의 모든 읽기가
                 └─────┬──────┘   flag가 가리키는 시점 이후의 값
                       ▼
                 ┌────────────┐
                 │ Load data  │ ← data=42 보장 (Release의 약속)
                 └────────────┘
```

### Relaxed가 충분한 경우와 안 되는 경우

```rust
// OK: 카운터 (총합만 중요, 순서 무관)
let count = AtomicU64::new(0);
// 여러 스레드에서:
count.fetch_add(1, Ordering::Relaxed);
// 최종 값은 정확하다 — Relaxed로 충분

// FAIL: data + flag 패턴
let data = AtomicU64::new(0);
let ready = AtomicBool::new(false);

// Producer
data.store(42, Ordering::Relaxed);
ready.store(true, Ordering::Relaxed);  // ← Relaxed 위험!

// Consumer
while !ready.load(Ordering::Relaxed) {}
let v = data.load(Ordering::Relaxed);
// CPU 재배치로 인해 v가 0일 수 있음!
// → Release/Acquire 필요
```

### Java volatile과의 매핑

```java
// Java
class Flag {
    volatile boolean ready = false;
    int data = 0;
    
    void produce() {
        data = 42;        // ← happens-before by volatile
        ready = true;     // volatile write
    }
    
    int consume() {
        while (!ready) {} // volatile read
        return data;      // ← guaranteed 42
    }
}
```

```rust
// Rust 동등 코드
use std::sync::atomic::{AtomicBool, AtomicI32, Ordering};

struct Flag {
    ready: AtomicBool,
    data: AtomicI32,
}

impl Flag {
    fn produce(&self) {
        self.data.store(42, Ordering::Relaxed);   // 일반 데이터
        self.ready.store(true, Ordering::Release); // ← Release
    }
    
    fn consume(&self) -> i32 {
        while !self.ready.load(Ordering::Acquire) {} // ← Acquire
        self.data.load(Ordering::Relaxed)
    }
}
```

```
Java volatile = Rust SeqCst와 동치
  → 항상 strongest, 비용 높음
  
Rust는 Release/Acquire 쌍을 *명시*할 수 있어
  → 같은 패턴을 더 낮은 비용으로 표현 가능
```

### C++ atomics와의 비교

```cpp
// C++20
#include <atomic>
std::atomic<int> data{0};
std::atomic<bool> ready{false};

// Producer
data.store(42, std::memory_order_relaxed);
ready.store(true, std::memory_order_release);

// Consumer
while (!ready.load(std::memory_order_acquire));
int v = data.load(std::memory_order_relaxed);
```

```rust
// Rust — *동일한 어셈블리 생성*
use std::sync::atomic::{AtomicI32, AtomicBool, Ordering};
static DATA: AtomicI32 = AtomicI32::new(0);
static READY: AtomicBool = AtomicBool::new(false);

DATA.store(42, Ordering::Relaxed);
READY.store(true, Ordering::Release);

while !READY.load(Ordering::Acquire) {}
let v = DATA.load(Ordering::Relaxed);
```

```
1:1 매핑 — godbolt에서 같은 LLVM IR → 같은 assembly
→ Rust atomic은 C++ atomic의 *재패키징*
→ 학습 곡선 절약 + 검증된 모델
```

---

## 💻 실험으로 확인하기

### 실험 1: 카운터 — Relaxed로 충분함을 검증

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn count_relaxed() {
    let c = Arc::new(AtomicU64::new(0));
    let mut handles = vec![];
    for _ in 0..10 {
        let c = c.clone();
        handles.push(thread::spawn(move || {
            for _ in 0..1_000_000 {
                c.fetch_add(1, Ordering::Relaxed);
            }
        }));
    }
    for h in handles { h.join().unwrap(); }
    assert_eq!(c.load(Ordering::Relaxed), 10_000_000);  // 항상 통과
}
```

### 실험 2: 잘못된 Relaxed — 가시성 실패 시뮬레이션

```rust
use std::sync::atomic::{AtomicBool, AtomicI32, Ordering};
use std::sync::Arc;
use std::thread;

// 잘못된 코드: 모두 Relaxed
fn buggy_publish() {
    let data = Arc::new(AtomicI32::new(0));
    let ready = Arc::new(AtomicBool::new(false));
    
    let (d, r) = (data.clone(), ready.clone());
    let producer = thread::spawn(move || {
        d.store(42, Ordering::Relaxed);
        r.store(true, Ordering::Relaxed);  // ← 위험
    });
    
    let consumer = thread::spawn(move || {
        while !ready.load(Ordering::Relaxed) {}
        let v = data.load(Ordering::Relaxed);
        println!("v = {}", v);  // ← x86에서는 *우연히* 42가 자주 나옴
        //                       ARM에서는 0이 출현 가능
    });
    
    producer.join().unwrap();
    consumer.join().unwrap();
}

// 올바른 코드
fn correct_publish() {
    let data = Arc::new(AtomicI32::new(0));
    let ready = Arc::new(AtomicBool::new(false));
    
    let (d, r) = (data.clone(), ready.clone());
    let producer = thread::spawn(move || {
        d.store(42, Ordering::Relaxed);
        r.store(true, Ordering::Release);  // ← Release
    });
    
    let consumer = thread::spawn(move || {
        while !ready.load(Ordering::Acquire) {}  // ← Acquire
        let v = data.load(Ordering::Relaxed);
        assert_eq!(v, 42);  // 항상 통과
    });
    
    producer.join().unwrap();
    consumer.join().unwrap();
}
```

### 실험 3: compare_exchange로 락-프리 구조체

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

struct LockFreeCounter {
    inner: AtomicUsize,
}

impl LockFreeCounter {
    fn increment_if_below(&self, limit: usize) -> Option<usize> {
        let mut cur = self.inner.load(Ordering::Relaxed);
        loop {
            if cur >= limit { return None; }
            match self.inner.compare_exchange(
                cur, cur + 1,
                Ordering::AcqRel,    // 성공 시
                Ordering::Relaxed,   // 실패 시
            ) {
                Ok(_) => return Some(cur + 1),
                Err(actual) => cur = actual,  // 다른 스레드가 바꿈 → 재시도
            }
        }
    }
}
```

### 실험 4: Arc 카운터의 실제 Ordering

```rust
// std::sync::Arc의 핵심 구현 (요약)

use std::sync::atomic::{AtomicUsize, Ordering, fence};

impl<T: ?Sized> Clone for Arc<T> {
    fn clone(&self) -> Arc<T> {
        // 카운터 증가는 Relaxed
        // 이유: clone 시점에는 이미 우리가 한 참조를 들고 있음
        //       다른 스레드와 happens-before가 필요 없음
        let old = self.inner().strong.fetch_add(1, Ordering::Relaxed);
        // ...
        Arc::from_inner(self.ptr)
    }
}

unsafe impl<#[may_dangle] T: ?Sized> Drop for Arc<T> {
    fn drop(&mut self) {
        // 카운터 감소는 Release
        // 이유: 이 객체의 *이전 모든 작업*이 다른 스레드의 마지막 drop에 보여야 함
        if self.inner().strong.fetch_sub(1, Ordering::Release) != 1 {
            return;
        }
        
        // 마지막 drop: Acquire fence
        // 이유: 다른 스레드의 모든 Release를 본 후 안전하게 데이터 파괴
        fence(Ordering::Acquire);
        
        unsafe {
            self.drop_slow();
        }
    }
}
```

→ Arc 자체가 Acquire/Release를 *정확히* 사용해 비용을 최소화한 예.

---

## 📊 측정

### Atomic vs Mutex (Apple M1, contended)

```
연산                  Mutex<u64> 1000 ops    AtomicU64 1000 ops
─────────────────────────────────────────────────────────────
1 thread             ~30 μs                  ~5 μs
2 threads (contended) ~100 μs                ~20 μs
4 threads             ~300 μs                ~80 μs
8 threads             ~1.2 ms                ~300 μs

→ Atomic이 5~10배 빠름 (단일 워드 연산에서)
```

### Ordering별 비용 (x86-64, contended)

```
연산                              ns per op
─────────────────────────────────────────────
load(Relaxed)                    ~1
load(Acquire)                    ~1     ← x86은 무료
load(SeqCst)                     ~1     ← x86은 무료 (xchg 없으니)
store(Relaxed)                   ~1
store(Release)                   ~1     ← x86은 무료
store(SeqCst)                    ~10    ← mfence/xchg 추가
fetch_add(Relaxed)               ~6     ← lock prefix
fetch_add(SeqCst)                ~7     ← lock add는 이미 fence
compare_exchange(success)        ~6
compare_exchange(fail loop)      ~수십  ← contention 따라 다름
```

```
ARM AArch64 (M1):
load(Acquire)                    ~3     ← ldar
load(SeqCst)                     ~5     ← ldar + dmb
store(Release)                   ~3     ← stlr
store(SeqCst)                    ~8     ← stlr + dmb
fetch_add(Relaxed)               ~10    ← ldxr/stxr loop
fetch_add(SeqCst)                ~15    ← + dmb

→ ARM에서는 Ordering 선택의 영향이 더 크다
```

### Arc::clone의 비용

```
Arc::clone (Relaxed fetch_add):  ~3 ns (uncontended)
                                  ~10 ns (contended)
Arc drop (Release fetch_sub):     ~3 ns 일반
                                  + 마지막 drop의 Acquire fence: ~5 ns
                                  + 메모리 해제: ~수십 ns

vs Rc::clone (단순 ++ counter):    ~1 ns (no atomic)
```

→ Arc가 Rc보다 ~3배 비싼 이유는 원자 명령 + 캐시 라인 invalidation.

---

## 🤔 트레이드오프

```
Atomic의 강점:
  ✅ Mutex보다 5~10배 빠른 단일 워드 연산
  ✅ Ordering 명시로 비용 정밀 제어
  ✅ lock-free 자료구조의 기반
  ✅ uncontended 시 단일 명령 수준

단점:
  ❌ 단일 워드만 (16바이트 이상은 Mutex 필요)
  ❌ 알고리즘 작성 난이도 — ABA, 메모리 재배치 주의
  ❌ Ordering 잘못 선택하면 *드물게* 발견되는 버그
  ❌ Relaxed의 가시성 보장이 모호 — 직관 안 맞음

비교:
  C++20 atomic:
    ✓ 동일 모델 (memory_order)
    ✓ 동일 어셈블리 생성
    
  Java volatile:
    ✓ 자동 SeqCst → 안전하지만 항상 강함
    ✗ Relaxed 선택 불가 → 카운터에도 SeqCst 비용
    Java VarHandle (9+): 비슷한 ordering 제어 추가
    
  Java synchronized:
    ✓ happens-before 자동
    ✗ Mutex 수준 비용
    
  Kotlin:
    Java와 동일 + AtomicXxxArray, atomic API (kotlinx.atomicfu)
    AtomicFU가 Java byte-code를 ordering 지원으로 변환
    
  Go sync/atomic:
    Rust보다 단순한 API (LoadInt32, StoreInt32 등)
    Go 1.19+ atomic.Bool, atomic.Pointer로 ordering 노출
    여전히 default가 SeqCst 수준

언제 무엇을 쓰나:
  단순 카운터 (몇 byte) — AtomicU64 (Relaxed)
  플래그 + 큰 데이터 publish — Release/Acquire
  여러 atomic을 atomic하게 — Mutex<T>
  글로벌 단일 순서 필요 — SeqCst
```

---

## 📌 핵심 정리

```
Atomic 타입:
  AtomicBool, AtomicU{8,16,32,64,size}
  AtomicI{8,16,32,64,size}
  AtomicPtr<T>
  단일 워드 (1~16 byte) 원자 연산

Ordering 5종:
  Relaxed     원자성만, happens-before 없음 — 카운터에 충분
  Release     이 store 이전 쓰기를 Acquire에 publish
  Acquire     이 load 이후 읽기가 Release를 봄
  AcqRel      RMW (fetch_xxx, compare_exchange)
  SeqCst      모든 SeqCst에 단일 전역 순서

C++ 메모리 모델 채택:
  Rust Ordering ↔ C++ std::memory_order 1:1
  같은 어셈블리 생성
  학술적으로 검증된 모델

happens-before 만들기:
  Producer: data.store(); flag.store(Release);
  Consumer: while !flag.load(Acquire); v = data.load();
  → Release가 보이는 시점부터 그 이전 모든 쓰기가 보임

비용 순위:
  Relaxed < Acquire/Release < SeqCst
  (x86-64는 Acquire/Release가 거의 무료)
  (ARM은 ordering별 다른 명령)

vs Mutex<T>:
  Atomic — 단일 워드, 빠름, lock-free
  Mutex — 임의 크기, 더 비싸지만 코드가 단순

vs Java:
  volatile = SeqCst만 (Java)
  Rust = ordering 선택 가능 → 같은 패턴을 더 싸게

다음 문서 예고:
  Ch5-06 — Rust vs Go vs Java 동시성 모델 비교
```

---

## 🤔 생각해볼 문제

**Q1.** `Arc<T>::clone`이 카운터 증가를 `Ordering::Relaxed`로 하는 이유를 설명하라. 만약 SeqCst로 바꾸면 어떤 비용이 추가되며, 안전성에는 어떤 영향이 있는가?

**Q2.** `data.store(42, Release)` 다음에 `flag.store(true, Release)`를 호출했다. 다른 스레드가 `flag.load(Acquire)`로 true를 본 후 `data.load(Relaxed)`를 호출하면 42를 보는 것이 *보장*되는가? 왜 그런가?

**Q3.** Java의 `volatile boolean flag`는 Rust의 어떤 Ordering에 해당하는가? Java가 *왜* Relaxed를 제공하지 않는지 설계 의도를 추론하라.

> 💡 **해설**
>
> **Q1.** Arc::clone은 "이미 한 참조를 가지고 있는 상태"에서 추가 참조를 만든다. 이 시점에 카운터는 ≥1이 보장되므로 다른 스레드가 *읽기* 가능. 카운터 증가는 누가 먼저 했는지가 중요하지 않다 — 결과적으로 N개 참조가 있다는 사실만 정확하면 됨. 그래서 Relaxed로 충분. SeqCst로 바꾸면: x86은 lock xadd가 이미 fence라 큰 차이 없음. ARM은 dmb ish 추가 → 카운터 증가 시 ~10ns 증가 (Arc clone이 ~3ns에서 ~13ns로 4배 느려짐). 안전성: SeqCst가 *더* 안전한 것은 아니다 — 정확성에는 영향 없음, 단지 더 강한 ordering. 흥미로운 점: Arc *drop*은 Release(감소) + 마지막 Acquire fence. drop 시점은 객체가 파괴될 수 있으니 다른 스레드의 마지막 쓰기를 *보고* 안전하게 해제하기 위해서. clone과 drop의 비대칭이 정확히 *필요한 ordering*만 사용한 예.
>
> **Q2.** 보장된다. Release의 정의: "이 store가 다른 스레드의 Acquire에 보이는 순간, 같은 스레드에서 이 store 이전의 *모든* 쓰기가 그 Acquire 이후의 모든 읽기에 보임". 시나리오: Thread A: `data.store(42, Release); flag.store(true, Release);` Thread B: `while !flag.load(Acquire) {} v = data.load(Relaxed);`. B가 flag=true를 본 시점은 A의 flag.store가 visible된 시점. Release-Acquire 관계로 A의 *flag.store 이전 모든 쓰기*가 B의 *flag.load 이후 모든 읽기*에 보임. 따라서 data.store(42)도 visible → v=42 보장. 추가 미묘함: 두 store를 *Relaxed*로 했다면 보장 안 됨 — CPU 또는 컴파일러가 두 store 순서를 바꿀 수 있어 flag=true가 data=42 이전에 visible 될 수 있다. Release가 *순서를 막아주는* 역할.
>
> **Q3.** Java `volatile boolean flag`는 Rust `AtomicBool` + `Ordering::SeqCst`에 해당. Java 메모리 모델(JSR-133, 2004): volatile read는 자동 acquire, volatile write는 자동 release, *추가로* 모든 volatile에 단일 전역 순서 부여 → SeqCst. Java가 Relaxed/Acquire/Release 분리를 제공 안 한 이유 추론: (1) **단순성** — Java는 "엔터프라이즈 개발자 친화"가 목표. memory order 5종은 학습 곡선 가팔라짐. (2) **안전성 디폴트** — SeqCst는 가장 *예측 가능*. 잘못 선택해도 작동, Relaxed는 미세하게 망가짐. (3) **JIT 최적화 위임** — JVM이 hot code에서 *동적으로* fence를 제거할 수 있음 → 프로그래머가 명시 안 해도 JIT가 비용 최적화. (4) **시대적 배경** — 2004년 당시 multi-core가 일반화 직전, 단순함 우선. (5) **이후 보완**: Java 9에서 VarHandle로 acquire/release 등 ordering 노출 → 사실상 C++/Rust 모델 따라잡음. 결론: Java는 "안전 디폴트"를 택했지만 *최적화 손해*를 감수, Rust는 "정밀 제어"를 노출해 *최적의 비용* 가능. 둘 다 그 시대의 합리적 선택.

---

<div align="center">

**[⬅️ 이전: 메시지 패싱](./04-message-passing.md)** | **[다음: 동시성 비교 ➡️](./06-concurrency-compared.md)**

</div>

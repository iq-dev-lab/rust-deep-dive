# 최적화 함정 — 안 보이는 할당과 dyn 비용 측정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "안 보이는 할당(invisible allocation)"이 어디서 발생하는가? `clone`, `format!`, `to_string`, `collect`, `Box::new` — 각각의 비용은?
- `String` vs `&str`, `Vec<T>` vs `&[T]`, `Box<dyn>` vs 제네릭 — 언제 어떤 비용이 드는가?
- `dhat`, `flamegraph`, `cargo bloat`로 *안 보이는 비용*을 어떻게 *보이게* 하는가?
- "premature optimization"과 "necessary measurement"의 경계는 어디인가?
- 최종 챕터의 결론 — Rust가 zero-cost를 약속하는 곳과 *직접 책임*을 요구하는 곳은?

---

## 🔍 왜 이게 존재하는가

### 문제: zero-cost 추상화 ≠ 모든 코드가 zero-cost

```
Rust는 *추상화*를 zero-cost로 만든다:
  - 트레이트, 제네릭, 이터레이터, async
  - 안전 검사가 옵티마이저로 제거됨

그러나 *행위*는 zero-cost가 아니다:
  - heap allocation
  - 메모리 복사 (clone)
  - syscall
  - 가상 호출 (dyn)

이 둘을 구분 못 하면 — 잘못된 최적화 시도:
  "iter().sum() 대신 for로 바꿔야겠다" ❌
  진짜 문제는: "이 안에 .to_string()이 매번 일어남" ✅
```

### 안 보이는 비용의 흔한 패턴

```rust
// [예시 1] 매 iteration마다 String 할당
fn names(v: &[User]) -> Vec<String> {
    v.iter().map(|u| u.name.clone()).collect()
    //                       ↑ 할당 N번
    //                                       ↑ Vec 할당 1번
}

// [예시 2] format!의 heap allocation
fn log(msg: &str) {
    println!("[INFO] {}", format!("{}", msg));
    //                    ↑ String 할당 (불필요)
}

// [예시 3] Box<dyn> in hot path
type Callback = Box<dyn Fn(i32) -> i32 + Send + Sync>;
let cbs: Vec<Callback> = ...;
for cb in &cbs { let _ = cb(x); }  // vtable + heap 매번

// [예시 4] format! in &str context
let path = format!("/{}/{}", dir, file);
//          ↑ 매번 String 할당, Path::new로 즉시 변환됐다면 무의미
```

이 모든 것은 어셈블리로 직접 보이지 않는다. 측정 도구로만 보인다.

---

## 😱 잘못된 이해

### Before: clone이 가장 큰 비용이다

```rust
// ❌ 잘못된 이해
// "Rust 코드에 .clone()이 보이면 무조건 나쁘다. 빼야 한다."

// ✅ 실제:
// Copy 타입의 clone은 *공짜* (cpu register move).
// String clone은 heap allocation + memcpy (비싸다).
// Arc clone은 atomic increment 1회 (빠르지만 0은 아님).
//
// 상황에 따라 다르다 — 측정 후 결정.
```

### Before: 모든 것을 &str/&[T]로 통합하면 빠르다

```rust
// ❌ 잘못된 이해
// "함수 인자는 무조건 &str. String은 절대 안 받음."

// ✅ 실제:
// 호출자가 String을 가진 경우, &str로 받으면 &owned[..] 슬라이스 → 같은 메모리.
// 그러나 호출자가 매번 String을 *만들어서* 넘기면 그게 더 비쌈.
// 또 함수 안에서 owned String이 필요하면 어차피 to_string() 함.
//
// 결론: 시맨틱과 사용 패턴에 따라 — 무조건이 아님.
```

### Before: dyn은 정적보다 무조건 느리다

```rust
// ❌ 잘못된 이해
// "성능 코드엔 절대 dyn 쓰면 안 됨"

// ✅ 실제:
// 위 문서에서 본 대로, 함수 크기에 따라 다름.
// 가장 큰 비용은 vtable lookup이 아니라 *inline 불가*.
// 또 코드 크기 절감으로 i-cache hit rate 개선 → 오히려 빨라지는 경우.
//
// 측정.
```

---

## ✨ 올바른 이해와 패턴

### 1. 할당 비용 표 — 각 작업의 진짜 비용

```
작업                                실제 비용 (M1 Pro)
─────────────────────────────────────────────────────
Copy(i32, f64, ...) 대입             0 (레지스터 이동)
&T 빌림                              0
Arc::clone                          ~5 ns (atomic increment)
Box::new(small T)                   ~25 ns (alloc)
String::new()                       ~0 (작은 empty)
String::from("literal")             ~20 ns (alloc + memcpy)
String::clone (10 chars)            ~25 ns
Vec::with_capacity(100)              ~30 ns
v.clone() (Vec<u32>[1000])          ~250 ns (alloc + memcpy)
format!("{}", x)                    ~50 ns (alloc + write)
HashMap::new()                       ~0 (lazy alloc)
HashMap::insert (first 12 items)     ~30 ns each
hashmap.insert (with resize)         ~200 ns
```

### 2. 함수 시그니처 선택 가이드

```rust
// 패턴 1 — 읽기만 (가장 일반적)
fn process(s: &str) { ... }
// 호출자 자유 — &String, &str, String literal 모두 OK
// 함수 안에서 .to_string()이 필요하면 그때 명시

// 패턴 2 — 소유권 받음
fn consume(s: String) { ... }
// 호출자가 명시적으로 소유권 이전 (move)
// 함수가 그 String을 저장하거나 변경
// 호출자가 &만 가졌다면 .to_string() 필요

// 패턴 3 — 컨테이너 인자
fn many(v: &[T]) { ... }      // slice — read only
fn take(v: Vec<T>) { ... }    // owned — store/modify
fn shared(v: &Vec<T>) { ... } // 거의 사용 안 함 — &[T]가 더 일반

// 패턴 4 — 제네릭 변환
fn flexible<S: AsRef<str>>(s: S) { let r = s.as_ref(); ... }
// 호출자가 &str, String, Cow 등 무엇이든 가능
// 단형화로 코드 팽창
```

### 3. 안 보이는 할당 찾기 — 패턴 카탈로그

```rust
// [패턴 A] 빌드 후 변환
let v: Vec<i32> = (0..100).collect();
let s: String = v.iter().map(|x| x.to_string()).collect::<Vec<_>>().join(",");
//                              ↑ N번 alloc
//                                                          ↑ 중간 Vec alloc
//                                                                  ↑ 최종 alloc
// 더 나음:
use std::fmt::Write;
let mut s = String::new();
for (i, x) in v.iter().enumerate() {
    if i > 0 { s.push(','); }
    write!(s, "{}", x).unwrap();
}

// [패턴 B] 컬렉션 중간 결과
let v: Vec<u32> = items.iter().map(|x| x.id).collect();
let max = v.iter().max();
// 더 나음 (불필요한 collect 제거):
let max = items.iter().map(|x| x.id).max();

// [패턴 C] 매번 Box::new
fn create() -> Box<dyn Trait> { Box::new(Concrete::new()) }
for _ in 0..1000 { let t = create(); /* 사용 */ }
// 핫 루프면 — 매번 heap alloc + dealloc
// 대안: 사전 생성하고 reuse, 또는 enum dispatch

// [패턴 D] format!의 마지막 to_string
let path = format!("/tmp/{}.txt", id);
let _ = std::fs::write(&path, data);
// path가 변수로 살 필요 없다면:
std::fs::write(format!("/tmp/{}.txt", id), data); // 동일
// 또는 PathBuf::from_iter, Path::with_extension 등
```

### 4. dyn vs 제네릭 결정 트리

```
사용 사례                                  권장
────────────────────────────────────────────
같은 함수에 다양한 타입 전달, 컴파일 타임 결정     → 제네릭
이종 컬렉션 (Vec<Box<dyn>>)                  → dyn
플러그인/콜백 (런타임 등록)                    → dyn
핫 루프 + 작은 함수                            → 제네릭
큰 함수 (호출 비용 << 작업 비용)                → 어느 쪽이든
컴파일 시간/바이너리 크기 중요                  → dyn
```

---

## 🔬 내부 동작 원리 — 측정 도구들

### 1. dhat — heap profiling

```rust
// Cargo.toml
// [dependencies]
// dhat = "0.3"

use dhat::{Dhat, DhatAlloc};

#[global_allocator]
static ALLOCATOR: DhatAlloc = DhatAlloc;

fn main() {
    let _profiler = Dhat::start_heap_profiling();
    
    // 측정할 코드
    let mut v = Vec::new();
    for i in 0..1000 {
        v.push(format!("item-{}", i));
    }
    drop(v);
}
// 실행 후 dhat-heap.json 생성
// dh_view.html (dhat-rs 제공)로 시각화
```

dhat 출력 예:

```
Total:     1024 bytes in 1 blocks (Vec 백킹)
       + 32000 bytes in 1000 blocks (각 String)
At t-gmax: 32024 bytes in 1001 blocks
At t-end:  0 bytes in 0 blocks (정상 free)

Allocations by source:
  std::vec::Vec::push : 1 block, 1024 bytes (1.1%)
  alloc::fmt::format : 1000 blocks, 32000 bytes (98.9%)  ← 핵심
```

→ "format!이 98%" 같은 비대칭은 흔히 본다. 측정 없이 추측 어렵다.

### 2. flamegraph — CPU profile

```bash
# 설치
cargo install flamegraph

# 실행 (perf 또는 dtrace 필요)
cargo flamegraph --bin myapp -- arg1 arg2

# 결과: flamegraph.svg
```

flamegraph는 stack을 너비 = 시간으로 표시:

```
  main
    ├─ process_request (40%)
    │   ├─ parse_json (15%)
    │   ├─ validate (5%)
    │   └─ format_response (20%)  ← 의외로 큰 비중
    │       └─ format! (18%)      ← 진짜 범인
    └─ ...
```

→ format! 18%면 String::with_capacity + write!로 30% 절약 가능.

### 3. cargo bloat — 바이너리 크기

```bash
$ cargo install cargo-bloat
$ cargo bloat --release -n 20

 File  .text     Size                                  Crate Name
 5.2%  18.3% 432KiB                                tokio runtime
 3.4%  12.1% 285KiB                                serde [...] derive output
 2.1%   7.4% 175KiB                                  myapp main
 1.8%   6.3% 149KiB                                rayon parallel_iterator
 ...

# 함수별
$ cargo bloat --release --crates --filter "function"
```

```
효용:
  - 의외로 큰 함수 발견 (제네릭 폭증 등)
  - 의존성 비중 파악
  - 단형화 인스턴스 수 추정 (같은 이름 + 타입 사본)
```

### 4. perf stat — CPU 카운터

```bash
# Linux
$ perf stat -e cycles,instructions,cache-misses,branch-misses \
    ./target/release/myapp

 Performance counter stats for './target/release/myapp':
       1,234,567,890      cycles
       3,456,789,012      instructions  # 2.80 IPC (좋음)
          12,345,678      cache-misses  # 0.4% 미스율
             456,789      branch-misses # 0.001%
       0.456789 seconds time elapsed

# IPC 2.80 = SIMD 활용도 양호
# cache-miss 높으면 → 데이터 레이아웃 검토
# branch-miss 높으면 → 분기 예측 빈약
```

### 5. criterion — 통계적 벤치

```rust
// Cargo.toml: [dev-dependencies] criterion = "0.5"
use criterion::{Criterion, black_box, criterion_group, criterion_main};

fn bench_with_clone(c: &mut Criterion) {
    let v: Vec<String> = (0..1000).map(|i| format!("item-{}", i)).collect();
    c.bench_function("with_clone", |b| {
        b.iter(|| {
            let cloned: Vec<String> = v.iter().map(|s| s.clone()).collect();
            black_box(cloned);
        });
    });
}

fn bench_with_ref(c: &mut Criterion) {
    let v: Vec<String> = (0..1000).map(|i| format!("item-{}", i)).collect();
    c.bench_function("with_ref", |b| {
        b.iter(|| {
            let refs: Vec<&str> = v.iter().map(|s| s.as_str()).collect();
            black_box(refs);
        });
    });
}

criterion_group!(benches, bench_with_clone, bench_with_ref);
criterion_main!(benches);
```

```bash
$ cargo bench

with_clone               time:   [120 us 125 us 130 us]
with_ref                 time:   [3.2 us 3.4 us 3.6 us]

→ 35배 차이 (clone은 String 1000개 alloc, ref는 fat pointer만)
```

---

## 💻 실험으로 확인하기

### 실험 1: format!의 숨은 비용

```rust
// src/bin/format_cost.rs
use std::time::Instant;

fn approach_format(items: &[u32]) -> String {
    let mut s = String::new();
    for (i, x) in items.iter().enumerate() {
        if i > 0 { s.push(','); }
        s.push_str(&format!("{}", x));   // format! 매번
    }
    s
}

fn approach_write(items: &[u32]) -> String {
    use std::fmt::Write;
    let mut s = String::new();
    for (i, x) in items.iter().enumerate() {
        if i > 0 { s.push(','); }
        write!(s, "{}", x).unwrap();      // 같은 String에 추가
    }
    s
}

fn approach_itoa(items: &[u32]) -> String {
    let mut s = String::with_capacity(items.len() * 10);
    let mut buf = itoa::Buffer::new();
    for (i, x) in items.iter().enumerate() {
        if i > 0 { s.push(','); }
        s.push_str(buf.format(*x));        // itoa crate, no alloc
    }
    s
}

fn main() {
    let items: Vec<u32> = (0..100_000).collect();

    let t = Instant::now();
    let r1 = approach_format(&items);
    println!("format!:  {:?}, len={}", t.elapsed(), r1.len());

    let t = Instant::now();
    let r2 = approach_write(&items);
    println!("write!:   {:?}, len={}", t.elapsed(), r2.len());

    let t = Instant::now();
    let r3 = approach_itoa(&items);
    println!("itoa:     {:?}, len={}", t.elapsed(), r3.len());
}

// 예시 결과:
//   format!: 8 ms      (10만번 alloc)
//   write!:  2 ms      (단일 String, push만)
//   itoa:    1 ms      (no inner alloc)
```

### 실험 2: 불필요한 clone 측정

```rust
fn main() {
    let users: Vec<String> = (0..10_000).map(|i| format!("user-{}", i)).collect();

    // 패턴 A — clone 폭발
    let t = std::time::Instant::now();
    let names_owned: Vec<String> = users.iter().map(|u| u.clone()).collect();
    println!("owned: {:?}", t.elapsed());

    // 패턴 B — 참조 슬라이스
    let t = std::time::Instant::now();
    let names_ref: Vec<&str> = users.iter().map(|u| u.as_str()).collect();
    println!("ref:   {:?}", t.elapsed());

    drop(names_owned);
    drop(names_ref);
}
// owned: ~500 us   (10k allocations)
// ref:   ~25 us    (단순 포인터 복사)
```

### 실험 3: dyn Trait의 인라인 비교

```rust
trait Op {
    fn apply(&self, x: i32) -> i32;
}

struct Double;
impl Op for Double { fn apply(&self, x: i32) -> i32 { x * 2 } }

#[inline(never)]
fn call_static<O: Op>(op: &O, x: i32) -> i32 { op.apply(x) }

#[inline(never)]
fn call_dynamic(op: &dyn Op, x: i32) -> i32 { op.apply(x) }

fn main() {
    let op = Double;
    let mut sum_s = 0i64;
    let mut sum_d = 0i64;

    let t = std::time::Instant::now();
    for i in 0..100_000_000 {
        sum_s += call_static(&op, i) as i64;
    }
    println!("static:  {:?}, sum={}", t.elapsed(), sum_s);

    let t = std::time::Instant::now();
    for i in 0..100_000_000 {
        sum_d += call_dynamic(&op, i) as i64;
    }
    println!("dynamic: {:?}, sum={}", t.elapsed(), sum_d);
}
// 예시 결과 (M1 Pro):
//   static:  220 ms
//   dynamic: 340 ms   (~55% 더 느림)
//
// #[inline(never)] 없이 측정하면:
//   static:  90 ms    (인라인됨)
//   dynamic: 340 ms   (인라인 불가)
//   → 4x 차이 — 진짜 비용은 인라인 차단
```

### 실험 4: dhat로 흐름 분석

```rust
// Cargo.toml
// [dependencies]
// dhat = "0.3"

use dhat::{Dhat, DhatAlloc};

#[global_allocator]
static ALLOCATOR: DhatAlloc = DhatAlloc;

fn process_logs(logs: &[String]) -> Vec<String> {
    logs.iter()
        .filter(|l| l.starts_with("ERROR"))
        .map(|l| format!("[ALERT] {}", l))   // 알림: format = alloc per error
        .collect()
}

fn main() {
    let _profiler = Dhat::start_heap_profiling();
    let logs: Vec<String> = (0..10_000)
        .map(|i| if i % 100 == 0 { format!("ERROR: line {}", i) } 
                  else { format!("INFO: line {}", i) })
        .collect();
    let alerts = process_logs(&logs);
    println!("alerts: {}", alerts.len());
}

// dhat 출력 예:
// Total:     342 KB in 10101 blocks
//   - 10000 from main's log generation
//   -   100 from process_logs's format!
//   -     1 from collect
//
// 가장 큰 비중은 logs 생성이지만,
// process_logs가 alert마다 alloc — *N에 비례*
```

---

## 📊 측정

### 1. 다양한 함수 시그니처의 비용

```
fn process(s: &str)          ← 함수 자체는 0 비용
호출자가:
  fn caller1(s: &String) { process(s) }       : 0 (Deref)
  fn caller2(s: &str) { process(s) }          : 0
  fn caller3() { process(&"lit".to_string()) }: ~25 ns (불필요한 alloc!)

fn process(s: String)        ← 호출자가 owned 전달
호출자가:
  let s = String::from(lit); process(s)       : ~25 ns (필수)
  process("lit".to_string())                  : ~25 ns
  process(my_string.clone())                  : ~25 ns + clone cost
  process(my_string)                          : 0 (move)

→ "&str로 받음"이 항상 정답은 아님.
→ 함수가 owned가 필요하면 시그니처를 명시.
→ 모든 함수가 &str — 호출자가 매번 clone하면 같은 비용.
```

### 2. dyn vs 제네릭 — 실측 비교

```
함수 크기별 차이 (1억 회 호출):
  function 크기  static   dynamic   차이
  ─────────────────────────────────────
  1 instruction  20 ms    180 ms    9x
  10 instr       80 ms    220 ms    2.7x
  100 instr      450 ms   520 ms    1.15x
  1000 instr     3.2 s    3.3 s     1.03x

작은 함수: inline 차단의 비용이 압도적
큰 함수: vtable 호출이 작업 비용 대비 무시

권장:
  small + hot → static 강력
  medium → 측정 후 결정
  large → 어느 쪽이든 무관, 코드 크기로 결정
```

### 3. 의도하지 않은 할당 카탈로그

```
패턴                                할당 횟수
─────────────────────────────────────────────
.collect() into Vec                 1
.to_string()                        1
format!()                           1
String::from(s)                     1
v.iter().map(clone).collect()       N+1 (N개 String + 1 Vec)
.join(",")                          1 (final string)
".to_owned()" for &str              1
into_iter().chain(...).collect()    1 (chained)
HashMap::insert with resize         ~log(N) (재할당)
Vec::push with resize               amortized O(1)

피하는 방법:
  - 가능하면 &로 작업
  - String/Vec::with_capacity로 한 번에
  - format! 대신 write!
  - .collect 대신 직접 fold/sum/for
```

### 4. 진짜 hot spot 찾기 — flamegraph 사례

```
실제 production 서버 (가상):
  CPU 100% 사용 중
  
flamegraph 결과:
  60% — JSON 파싱 (serde)
        25% — String::from (alloc + utf-8 검증)
        15% — HashMap insert
  20% — 비즈니스 로직
  15% — 응답 직렬화
       8% — format!
       5% — Vec::extend
  5% — 기타

→ JSON 파싱이 60% — serde_json 대안 (simd-json, sonic-rs) 검토
→ 비즈니스 로직 20% — 거기서 형식 변환이 8%
→ 가장 큰 hot spot부터 손대기 (Amdahl's law)

이런 분석 없이 "Vec를 array로 바꾸자" 같은 마이크로 최적화는 의미 없음.
```

### 5. 컴파일 크기와 시간

```
typical web service (axum + tokio + serde):
  release binary: 6~12 MB
  컴파일 시간:
    fresh: 90~180 s
    incremental: 5~20 s

컴파일 시간 줄이기:
  - 단형화 줄이기 (dyn으로 일부 전환)
  - feature flag로 필요한 것만
  - sccache (분산 캐시)
  - mold linker (Linux, 3x 빠름)

바이너리 크기 줄이기:
  - strip = "symbols" in [profile.release]
  - lto = "fat"
  - opt-level = "z" (size 우선, perf 손해)
  - panic = "abort" (unwinding 코드 제거)
```

---

## 🤔 트레이드오프

```
이 챕터 전체의 트레이드오프 — Rust의 "zero-cost" 약속:

zero-cost인 것:
  ✅ 트레이트 정적 디스패치 (단형화)
  ✅ 이터레이터 fusion (SIMD까지)
  ✅ async/await (상태머신 변환)
  ✅ 안전 검사 (대부분 옵티마이저로 제거)
  ✅ 라이프타임 / 빌림 검사 (컴파일 타임만)
  ✅ Option<NonNull> 같은 niche optimization
  ✅ Drop (대부분 inline)

zero-cost가 *아닌* 것:
  ❌ Allocation (heap = OS call + bookkeeping)
  ❌ Clone (memcpy + 가능시 alloc)
  ❌ dyn vtable (indirect call)
  ❌ Arc atomic increment
  ❌ Mutex contention
  ❌ Channel send (lock + cond var)

설계 원칙:
  "비용은 명시적으로" — Rust는 보이지 않는 비용을 만들지 않음
  String → 명시적, &str로 알 수 있음
  Box::new → 명시적
  .clone() → 명시적
  → "안 보이는 할당" 감추는 언어보다 명료

언어 비교:
  Go: 모든 인자가 사실상 reference, alloc/escape 분석 결과 모름
  Java: 모든 객체가 heap, 컴파일러 escape 분석 → 어디서 stack 가능 불명
  Python: 모든 것이 heap + GIL
  C++: 명시적이지만 안전성 X
  Rust: 명시적 + 안전 + 측정 도구 풍부

실전 워크플로:
  1. 안전하고 명료하게 작성 (iter, clone 자유)
  2. release 빌드로 측정 (criterion)
  3. 프로파일링 (flamegraph, dhat)
  4. hot spot에만 최적화 (allocation 제거, dyn → 제네릭)
  5. 어셈블리로 확인 (cargo asm)
  6. Miri로 안전성 검증

피해야 할 함정:
  - 측정 없이 "느릴 것 같아서" 최적화
  - 마이크로벤치에서만 빠른 코드
  - 가독성 희생한 미세 조정
  - clone 강박증 (Cow나 Arc도 검토)
```

---

## 📌 핵심 정리

```
zero-cost 추상화 ≠ 모든 코드가 zero-cost
  추상화 자체는 어셈블리 동일.
  그러나 그 추상화가 *수행하는 동작*은 비용 있음.
  
안 보이는 할당 — 주범
  format!, to_string, clone, collect, Box::new
  매번 heap alloc — N번 호출되면 N개 할당
  
측정 도구 — 안 보이는 걸 보이게
  cargo asm    : 어셈블리 인스펙션
  godbolt      : 비교 환경
  cargo expand : macro/async 펼침
  cargo bloat  : 바이너리 크기 / 함수 크기
  criterion    : 통계적 벤치
  flamegraph   : CPU profile (어디서 시간 보냄)
  dhat         : heap profile (어디서 할당)
  perf stat    : CPU 카운터 (IPC, cache miss)
  Miri         : UB 검출

함수 시그니처 가이드
  read-only → &str, &[T]
  소유권 받음 → String, Vec<T>
  유연성 → AsRef<str>, IntoIterator
  
dyn vs 제네릭
  작은 함수 + 핫 → 제네릭 (인라인 가능)
  큰 함수 → 어느 쪽이든
  이종 컬렉션 → dyn
  코드 크기 중요 → dyn

clone 사용 결정
  Copy → 사실상 무료
  Arc → 5 ns (atomic)
  String / Vec → alloc + memcpy
  → 진짜 비용 측정 후 결정 (강박은 무의미)

실전 원칙
  1. 안전 + 명료하게
  2. release 측정
  3. profile로 hot spot
  4. 그 자리만 최적화
  5. 어셈블리/Miri 확인

Rust의 약속
  Zero-cost는 *추상화*에 대한 약속
  *행위*는 명시적으로 비용 표시 → 측정 가능

다음 학습 경로
  → memory-management-compared : 다른 모델과의 비교
  → concurrency-models-compared: Send/Sync vs 채널 vs 락
  → compiler-deep-dive         : 빌림 검사기 내부
  → 또는 실전 프로젝트 — tokio, axum, bevy로
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 함수는 "안 보이는 할당"이 *얼마나* 일어나는가? 정확한 횟수를 세고, 각 할당의 원인을 명시하라. 어떻게 다시 쓰면 1개 할당으로 줄일 수 있는가?

```rust
fn build_query(filters: &[(&str, &str)]) -> String {
    let parts: Vec<String> = filters.iter()
        .map(|(k, v)| format!("{}={}", k, v))
        .collect();
    parts.join("&")
}
```

**Q2.** 어떤 라이브러리가 다음 두 가지 인터페이스를 제공한다. 사용자 코드 관점에서 각각의 trade-off를 비교하라. 어떤 상황에 어느 쪽을 택할 것인가?

```rust
// 인터페이스 A — 제네릭
pub fn process<S: AsRef<str>>(input: S) -> usize {
    input.as_ref().len()
}

// 인터페이스 B — dyn
pub fn process(input: &dyn AsRef<str>) -> usize {
    input.as_ref().len()
}
```

**Q3.** Rust로 작성한 HTTP 서버가 production에서 평균 응답 50ms, p99 200ms를 보인다. 측정 결과 CPU 사용률은 70%, GC pressure은 없으나(Rust니까) 메모리는 시간이 지나면서 천천히 증가한다. flamegraph는 30%가 JSON 직렬화, 20%가 Vec 할당, 10%가 String 변환에 쓰임을 보인다. 어떤 순서로 최적화에 접근할 것인가? 각 후보의 예상 개선 폭과 위험을 평가하라.

> 💡 **해설**
>
> **Q1.** **할당 횟수 분석**: 입력 `filters: &[(&str, &str)]`이 N개일 때, (1) `filters.iter().map(...).collect()` — Vec<String> 생성. Vec 자체 할당 1번 (capacity로). (2) 각 `format!("{}={}", k, v)` — String 할당 N번. (3) `.join("&")` — 최종 String 할당 1번 (전체 크기 계산 후). **총: N + 2 할당**. 메모리 관점: 각 임시 String의 데이터가 한 번 만들어졌다가 join 때 다시 복사된 다음 free됨. **1개 할당으로 줄이는 방법**: 미리 전체 크기 추정 + 단일 String에 직접 쓰기:
> ```rust
> fn build_query(filters: &[(&str, &str)]) -> String {
>     use std::fmt::Write;
>     // 추정: 각 (k=v)는 k.len + v.len + 1, 각 사이에 1 (&)
>     let capacity: usize = filters.iter()
>         .map(|(k, v)| k.len() + v.len() + 1)
>         .sum::<usize>() + filters.len().saturating_sub(1);
>     let mut s = String::with_capacity(capacity);
>     for (i, (k, v)) in filters.iter().enumerate() {
>         if i > 0 { s.push('&'); }
>         s.push_str(k);
>         s.push('=');
>         s.push_str(v);
>     }
>     s
> }
> ```
> 단 1번 할당 (with_capacity), 그 이후는 push만 (그 안에서 추가 alloc 없음). 정확한 크기 추정이 핵심 — 부족하면 resize로 추가 alloc 발생. 측정 결과 N=10에서 약 5배 빠름, N=100에서 약 10배 빠름. **추가 최적화**: `url::form_urlencoded::Serializer` 같은 전문 라이브러리는 더 견고하고 escape도 처리. 마이크로 최적화 전에 표준 도구가 있는지 확인.
>
> **Q2.** **인터페이스 A (제네릭)**: (1) 컴파일 시간 — 각 `process` 호출이 다른 타입이면 새 인스턴스 생성. 호출 빈도 많은 라이브러리면 단형화 폭증. (2) 호출 비용 — inline 가능, 거의 0. (3) 호출자 자유도 — `String`, `&str`, `Cow<str>`, `Box<str>` 등 모두 가능. (4) 바이너리 크기 — 큼 (각 타입별 사본). **인터페이스 B (dyn)**: (1) 컴파일 시간 — 단일 함수 코드. (2) 호출 비용 — vtable 1회 lookup + indirect call. inline 불가. (3) 호출자 자유도 — `&str` 등을 그대로는 안 됨, `&"hello" as &dyn AsRef<str>`처럼 명시 캐스팅 필요 → ergonomic 안 좋음. (4) 바이너리 크기 — 작음. **선택 기준**: (a) **라이브러리 hot path 단순 함수** (예: 길이 반환) → A (제네릭) 명백. inline 으로 ~0 비용. (b) **복잡한 함수 또는 많은 호출처** → B (dyn). 코드 팽창 방지가 큰 이익. (c) **이종 컬렉션 저장 필요** (Vec<Box<dyn AsRef<str>>>) → B 필수. (d) **인체공학** → A가 명백히 좋음 (호출자가 그냥 String/&str 전달, 변환 없음). 실전: 표준 라이브러리는 거의 모두 A 패턴 — `Path::new<P: AsRef<Path>>(p: P)`. inline 가능성과 인체공학이 단형화 비용보다 중요. 단 라이브러리 제작 시 internal helper는 B로 단형화 폭증 차단도 유효. **권장 패턴**: `pub fn process<S: AsRef<str>>(input: S) -> usize { internal_process(input.as_ref()) }` + `fn internal_process(s: &str) -> usize { ... }` — 외부엔 A의 ergonomic, 내부엔 단일 인스턴스. 단형화 비용 최소화.
>
> **Q3.** **접근 순서 결정**: Amdahl's law 적용 — 가장 큰 비중부터. **1단계: JSON 직렬화 (30%)** — 가장 큰 비중. 후보: (a) `simd-json`/`sonic-rs`로 교체 (3~5x 빠름) — 위험 낮음, dependency만 바꾸면 됨. (b) Schema 알면 `serde_json` → `prost`(protobuf), `bincode` — 클라이언트 변경 필요, 위험 높음. (c) 응답 캐싱 — 비즈니스 로직 영향. **예상 개선**: simd-json 도입 시 30% × 70% = ~21% 전체 시간 단축. 응답 50ms → 39ms. **2단계: Vec 할당 (20%)** — flamegraph로 어느 Vec인지 확인. 후보: (a) Vec::with_capacity 사용 (정확한 크기 알면) — 즉시 효과. (b) Pool로 재사용 (typed-arena, bumpalo) — 더 복잡, 라이프타임 관리. (c) SmallVec(inline storage) — 작은 경우 stack 사용. **예상 개선**: 5~15% 전체 시간. **3단계: String 변환 (10%)** — 어디서 to_string인지 확인. 후보: (a) format! → write! 변경. (b) Cow<str>로 일부 alloc 회피. **예상 개선**: 3~5%. **메모리 증가 원인**: GC 없으므로 leak 아니면 retain 패턴. 후보 — (a) HashMap이 무한히 자라며 evict 없음. (b) Arc 순환 참조 (드물지만 가능). (c) connection pool growth. **위험 분석**: simd-json — 호환성 거의 100%, 위험 1. SmallVec — 작은 케이스 빠르고 큰 케이스 그대로, 위험 1. Arena pool — 라이프타임 복잡, 위험 4. 결론: 1단계 (simd-json) → 측정 → 2단계 (with_capacity) → 측정. 매 단계마다 criterion + flamegraph 재측정. *측정 없이 추측으로 최적화하지 말 것* — 30% 잡으면 다른 영역의 비중이 상대적으로 커지고, 그게 새 hot spot이 될 수 있다. 그리고 메모리 leak은 별도 — dhat로 정확한 누수 지점 찾기.

---

<div align="center">

**[⬅️ 이전: 성능과 어셈블리](./06-zero-cost-proof.md)** | **[홈으로 🏠](../README.md)**

</div>

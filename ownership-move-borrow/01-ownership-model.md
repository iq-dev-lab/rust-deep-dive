# 소유권 모델 — "자원은 타입이다"로서의 RAII 일반화

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "값은 단 하나의 소유자를 가진다"는 규칙이 GC 없이 메모리 안전을 어떻게 만드는가?
- C++의 RAII와 Rust의 소유권은 무엇이 같고 무엇이 다른가?
- "자원은 타입이다"라는 표현은 정확히 무엇을 뜻하는가?
- `drop on scope`는 런타임 오버헤드를 만드는가, 아니면 zero-cost인가?
- 왜 메모리뿐 아니라 파일 핸들·락·소켓도 모두 같은 모델로 다뤄지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "누가 자원을 해제하는가"는 영원한 난제다

```cpp
// C++ — 누가 free를 책임지나?
char* read_file(const char* path) {
    FILE* f = fopen(path, "r");
    if (!f) return nullptr;

    char* buf = (char*)malloc(4096);
    if (!fread(buf, 1, 4096, f)) {
        // ❌ 여기서 return하면 buf도 f도 누수
        return nullptr;
    }

    fclose(f);
    return buf;  // 호출자가 free를 책임진다 — 문서로만 약속
}

int main() {
    char* data = read_file("config.txt");
    // ❌ free(data) 안 부르면 누수
    // ❌ 두 번 free하면 double-free
    // ❌ free 후에 접근하면 use-after-free
    use_data(data);
    // 책임이 인간 약속에만 의존한다
}
```

```java
// Java — GC가 메모리는 해준다. 그러나 파일은?
public byte[] readFile(String path) throws IOException {
    FileInputStream f = new FileInputStream(path);
    byte[] buf = new byte[4096];
    f.read(buf);
    // ❌ f.close()를 잊으면 → FD 누수 (GC는 메모리만 본다)
    return buf;
}
// try-with-resources가 있지만, 강제력은 없고 "약속"이다
// 파일/락/소켓/DB 커넥션이 잊혀지면 누수가 발생한다
```

```
세계의 자원에는 두 종류가 있다:
  [1] 메모리           — GC로 어느 정도 해결
  [2] 그 외 모든 것     — 파일 FD, 소켓, 락, DB 커넥션, OS 핸들, GPU 컨텍스트
                        → GC는 도와주지 않는다 (finalize는 시점이 불명확)

C++의 답: RAII — 소멸자가 부른다. 하지만:
  - 누가 객체를 "소유"하는지는 인간 약속
  - shared_ptr·unique_ptr이 있지만 *강제되지 않음*
  - 원시 포인터로 우회 가능 → UAF·이중해제 발생

Java의 답: GC + try-with-resources. 하지만:
  - 메모리는 안전. 비메모리 자원은 여전히 인간 약속
  - finalizer는 시점이 불명확하고 deprecated

Rust의 답: 소유권 모델
  - 모든 값은 "정확히 하나의 변수에 소유된다"가 타입 시스템에 인코딩
  - 소유자가 스코프를 벗어나면 컴파일러가 drop 호출을 삽입
  - 메모리·파일·락이 동일 메커니즘으로 결정적으로 해제
  - 이 규칙을 어기는 코드는 컴파일조차 되지 않는다
```

---

## 😱 잘못된 이해

### Before: 소유권은 그저 메모리 해제 규칙이다

```rust
// ❌ 잘못된 이해
// "소유권은 Rust가 free를 자동으로 부르기 위한 규칙"
// "Java의 GC 대체일 뿐"

// ✅ 실제:
// 소유권은 *자원 일반*에 대한 정적 책임 추적이다.
// 메모리는 그저 자원의 한 종류일 뿐.
// File, Mutex, Socket, JoinHandle, GPU 핸들 — 모두 같은 모델로 다뤄진다.
// "값이 죽을 때 무엇을 정리해야 하는가"는 타입이 결정한다.
```

### Before: 스코프 종료 시 drop은 런타임 오버헤드다

```rust
// ❌ 잘못된 이해
// "Rust가 매 스코프 종료마다 drop을 검사하니 느리다"

// ✅ 실제:
// drop은 *컴파일 타임에* 호출 위치가 결정된다.
// 생성된 어셈블리는 C++ 소멸자와 동일하다.
// 검사 비용도 추적 비용도 0이다.
// 컴파일러가 "여기서 drop을 호출하라"는 명령을 코드에 박아 넣을 뿐.
```

### Before: `Box<T>`만 소유다, 일반 값은 그냥 스택 변수다

```rust
// ❌ 잘못된 이해
let x = 5;            // "x는 그냥 변수"
let s = String::from("hi");  // "s는 String을 가리키는 포인터"
let b = Box::new(10); // "b만이 진짜 소유자"

// ✅ 실제:
// 모든 값이 소유자를 가진다 — 원시 타입까지.
// 단지 i32 같은 Copy 타입은 *복사 의미론*이라 "이동"이 일어나지 않을 뿐.
// String은 힙 버퍼를 소유 (스택의 String 구조체가 포인터·길이·용량을 가짐)
// Box<T>는 힙 T 하나를 소유
// → 소유의 대상이 "메모리·다른 자원"이지, 변수 자체가 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: 소유권은 "타입에 인코딩된 자원 책임"이다

```
정의:
  - 모든 값(value)은 정확히 하나의 소유자(owner)를 가진다
  - 소유자는 변수 바인딩
  - 소유자의 스코프가 끝나면 컴파일러가 `Drop::drop` 호출을 자동 삽입
  - 소유권은 이동(move)할 수 있다 — 소유자가 바뀐다, 원본은 무효화된다
  - 빌릴(borrow) 수 있다 — 잠시 참조만, 소유는 그대로

타입이 "자원 종류"를 표현한다:
  String        — 힙 위 UTF-8 바이트 버퍼를 소유
  Vec<T>        — 힙 위 가변 길이 배열을 소유
  Box<T>        — 힙 위 T 하나를 소유
  File          — OS 파일 디스크립터를 소유
  MutexGuard<T> — 락을 소유 (drop 시 자동 unlock)
  TcpStream     — 소켓을 소유
  JoinHandle<T> — 스레드 자원을 소유

drop의 자동 호출 = 소유자 스코프 종료 시 컴파일러가 호출 삽입
```

### After: 모든 자원은 "RAII의 일반화" 위에 있다

```rust
use std::fs::File;
use std::io::Read;
use std::sync::Mutex;

fn read_and_lock(m: &Mutex<i32>, path: &str) -> std::io::Result<String> {
    let mut f = File::open(path)?;        // File 소유 시작
    let guard = m.lock().unwrap();        // 락 소유 시작 (MutexGuard)
    let mut s = String::new();             // String 소유 시작
    f.read_to_string(&mut s)?;
    println!("under lock: {}", *guard);
    Ok(s)
    // 스코프 끝 — 컴파일러가 *역순으로* drop 삽입:
    //   1) f의 drop → close(fd)
    //   2) guard의 drop → 락 해제
    //   3) s는 return으로 이동 → drop 안 함, 호출자가 책임짐
}
```

다음 ASCII 다이어그램이 일어나는 일이다.

```
              스택                          힙
  ┌──────────────────────────┐      ┌──────────────────┐
  │ s: String                │      │                  │
  │  ┌──────────────────┐    │      │  "hello world"   │
  │  │ ptr ─────────────┼────┼────► │  (UTF-8 bytes)   │
  │  │ len   = 11       │    │      │                  │
  │  │ cap   = 16       │    │      └──────────────────┘
  │  └──────────────────┘    │
  │                          │      ┌──────────────────┐
  │ f: File                  │      │ kernel: FD 7     │
  │  ┌──────────────────┐    │      │   refcount: 1    │
  │  │ fd: 7  ──────────┼────┼────► │                  │
  │  └──────────────────┘    │      └──────────────────┘
  │                          │
  │ guard: MutexGuard ──┐    │      ┌──────────────────┐
  │                     │    │      │ Mutex<i32>       │
  │                     └────┼────► │   inner: 42      │
  │                          │      │   locked: true   │
  └──────────────────────────┘      └──────────────────┘

스코프 종료:
  drop(guard) → Mutex.locked = false
  drop(f)     → close(7)
  s는 return으로 호출자에게 이동 (소유 이전)
```

---

## 🔬 내부 동작 원리 — 컴파일러가 무엇을 삽입하는가

### 1. drop 호출은 컴파일 타임 위치 결정

소유자가 죽을 때 `Drop::drop`이 호출된다. 호출 *위치*는 컴파일 타임에 MIR(Mid-level IR) 단계에서 박힌다.

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("dropping {}", self.0); }
}

fn demo() {
    let _a = Loud("a");
    let _b = Loud("b");
    println!("body");
}
// 실행 결과:
//   body
//   dropping b
//   dropping a
// → 선언 *역순*으로 drop. 함수 본문 종료 직전 컴파일러가 drop 호출을 삽입.
```

`cargo rustc -- -Z mir-print` 같은 도구로 보면 다음과 같은 MIR가 보인다.

```
fn demo() -> () {
    let _a: Loud;
    let _b: Loud;
bb0: {
    _a = Loud(const "a");
    _b = Loud(const "b");
    _0 = println!("body");
    drop(_b) -> bb1;   // ← 컴파일러가 삽입한 명시적 drop
}
bb1: {
    drop(_a) -> bb2;
}
bb2: { return; }
}
```

이 호출은 일반 함수 호출이다. 분기도 검사도 없다.

### 2. "자원은 타입이다" — `Drop` 트레이트로 표현

```rust
pub trait Drop {
    fn drop(&mut self);
}
```

- `Drop`은 컴파일러가 *특별 처리하는* 트레이트지만, 본질은 단순한 메서드 호출이다.
- `File`이 Drop을 구현 → 스코프 종료 시 close(fd)
- `MutexGuard`가 Drop을 구현 → 스코프 종료 시 unlock
- `Vec<T>`가 Drop을 구현 → 힙 버퍼 free + 각 원소도 재귀 drop

```rust
// 단순화한 File의 Drop 구현 (std 내부)
impl Drop for File {
    fn drop(&mut self) {
        let _ = unsafe { libc::close(self.fd) };
    }
}
```

→ 사용자는 `File`을 *값*처럼 다루고, "free 하라"는 문구는 코드 어디에도 등장하지 않는다.

### 3. 어셈블리에서 본 zero-cost 검증

```rust
// case A — 수동 free (C 스타일)
unsafe fn manual() {
    let p = libc::malloc(1024) as *mut u8;
    *p.add(0) = 1;
    libc::free(p as *mut _);
}

// case B — Box (RAII)
fn raii() {
    let mut b = vec![0u8; 1024];
    b[0] = 1;
} // 스코프 끝 → drop(Vec) → free
```

`rustc -O --emit=asm` 결과 (단순화):

```asm
manual:
    call  malloc        ; size = 1024
    mov   byte [rax], 1
    mov   rdi, rax
    call  free
    ret

raii:
    call  __rust_alloc  ; size = 1024
    mov   byte [rax], 1
    mov   rdi, rax
    call  __rust_dealloc
    ret
```

→ **명령어 수가 같다.** Box/Vec의 RAII는 수동 malloc/free와 동일한 어셈블리로 컴파일된다. "스코프 추적"이라는 런타임 로직은 존재하지 않는다.

---

## 💻 실험으로 확인하기

### 실험 1: 소멸 순서 직접 관찰

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

fn main() {
    let _a = Loud("a");
    {
        let _b = Loud("b");
        let _c = Loud("c");
    }   // 여기서 c, b 순으로 drop
    let _d = Loud("d");
    // 함수 끝에서 d, a 순으로 drop
}

/* 출력:
drop c
drop b
drop d
drop a
*/
```

→ 같은 스코프 내에서는 **선언 역순**으로 drop. 안쪽 스코프가 먼저 끝남.

### 실험 2: 파일이 자동으로 닫히는지 확인

```rust
use std::fs::File;
use std::io::Write;

fn write_and_close() {
    let mut f = File::create("/tmp/raii.txt").unwrap();
    writeln!(f, "rust").unwrap();
    // close 호출 없음! 함수 끝에서 자동
}

fn main() {
    write_and_close();
    // 파일이 이미 닫혀 있음 — 다른 프로세스가 곧바로 열 수 있다
}
```

`strace`로 확인하면 함수 본문 끝에 `close(3)` 시스템 콜이 정확히 한 번 발생한다.

### 실험 3: Drop이 없는 타입 vs 있는 타입의 코드 크기

```rust
struct Noisy;
impl Drop for Noisy { fn drop(&mut self) { println!("bye"); } }

struct Quiet;  // Drop 없음

fn with_noisy() { let _x = Noisy; }
fn with_quiet() { let _x = Quiet; }
```

`cargo asm`:

```
with_quiet:
    ret           ; Quiet은 Drop이 없으니 아무것도 하지 않음

with_noisy:
    ; "bye" 출력을 위한 println! 코드 생성
    ...
```

→ Drop이 없으면 컴파일러는 *호출조차 생성하지 않는다*. "확인" 단계가 없다.

---

## 📊 측정

```
드롭 호출의 오버헤드:
  Drop 없는 타입       : 0 명령어 (호출 없음, 코드 미생성)
  Drop 있는 타입       : 일반 함수 호출 1개 (≈ 1~10 ns)
  vs C++ 소멸자        : 동일 (벤치 차이 < 1%)
  vs Java GC            : Young GC ~10ms, Old GC ~100ms+ (STW 일시정지)

자원 자체의 비용:
  File close            : ~수십 ns (kernel close 호출)
  Mutex unlock         : ~수 ns (CAS)
  Vec dealloc           : malloc 대응 (~수십 ns)
  → 어느 것도 "RAII 메커니즘 자체"의 비용이 아니다

코드 크기:
  fn foo() { let _x = String::new(); }
  → rustc -O로 빌드 시 ~25 바이트 (alloc + dealloc 2회 호출)
  → 동일 C++ unique_ptr<string>도 동일 수준
```

`drop` 자체는 **단순 함수 호출 1개**이다. 그게 전부다.

---

## 🤔 트레이드오프

```
소유권 모델 채택:
  ✅ 메모리·파일·락이 *결정적 시점*에 해제 (GC의 비결정성 없음)
  ✅ 누수·UAF·이중해제가 컴파일 타임에 차단됨
  ✅ 런타임 비용 0 (스코프 추적 코드 미생성)
  ✅ "자원 종류"가 타입으로 명시 → 가독성 향상
  ❌ 학습 곡선 — "이동" 개념이 다른 언어에 없음
  ❌ 빌림 검사기와 싸우는 시간 (특히 첫 6개월)
  ❌ 그래프·순환 구조가 본질적으로 어색 (Rc/RefCell로 우회)
  ❌ 짧은 생명의 컬렉션 다수가 GC 언어보다 미세하게 비쌀 수 있음 (할당/해제 비용)

언제 GC가 더 나은가:
  사이클 많은 자료 구조 (그래프, 양방향 트리)
  생명주기가 본질적으로 동적이고 추적 비용보다 GC 비용이 작은 경우
  지연 수집이 허용되는 응답성 비요구 시스템

언제 소유권이 압도적인가:
  시스템 프로그래밍 (커널, 임베디드, 드라이버)
  레이턴시 보장이 필요한 서비스 (게임, 트레이딩, 실시간)
  자원 누수가 치명적인 서버 (수만 동시 연결)
  메모리 풋프린트가 중요한 환경 (CLI, 컨테이너)
```

---

## 📌 핵심 정리

```
소유권 모델의 핵심
  1. 모든 값은 정확히 하나의 소유자를 가진다
  2. 소유자가 스코프를 벗어나면 컴파일러가 drop 호출을 삽입한다
  3. 이 검사와 삽입은 컴파일 타임에 완료된다 — 런타임 비용 0

"자원은 타입이다"
  메모리만이 자원이 아니다. File, Mutex, Socket, JoinHandle 모두 자원이다.
  Drop 트레이트로 "죽을 때 무엇을 해제할지"를 타입이 들고 있다.
  → 사용자는 "free" 라는 단어를 코드에 쓰지 않는다

RAII의 일반화
  C++ RAII : 소멸자가 정리. 단, 소유는 "원시 포인터로 우회 가능"
  Rust 소유권 : 소유가 타입 시스템에 강제. 우회는 unsafe + 별도 검증 필요

zero-cost 증명
  Drop 없는 타입 — drop 호출 코드 자체가 생성되지 않음
  Drop 있는 타입 — 일반 함수 호출 한 줄
  스코프 종료 검사라는 런타임 로직은 존재하지 않는다

GC 와의 차이
  GC      : 메모리만, 비결정적 시점, 런타임 비용 있음
  Rust    : 모든 자원, 결정적 시점, 런타임 비용 0

다음 문서 예고
  02 → 이동(Move) — 소유권이 어떻게 이전되며, 왜 원본은 무효화되는가
  03 → 빌림(Borrow) — 소유는 그대로 두고 잠시 참조만
  04 → 빌림 검사기가 거부하는 시나리오를 E0382/E0502로 직접 확인
```

---

## 🤔 생각해볼 문제

**Q1.** Java의 try-with-resources도 결국 try 블록 끝에 `close()`를 호출하는 syntax sugar다. Rust의 소유권/Drop 모델이 try-with-resources와 본질적으로 무엇이 다른가? 두 메커니즘 모두 "스코프 끝에서 정리"라는 동일한 패턴 아닌가?

**Q2.** "Drop은 zero-cost이다"라는 주장을 어셈블리 레벨에서 검증하려면 어떤 비교를 해야 하는가? 단순히 명령어 수 비교만으로 충분한가, 아니면 추가로 무엇을 확인해야 하는가?

**Q3.** Rust에서 `let _ = expensive_resource()` 처럼 결과를 `_`로 받으면 즉시 drop된다. 그러나 `let _x = expensive_resource()`처럼 받으면 스코프 끝까지 산다. 왜 이 차이가 생기는가? 이 동작은 RAII의 "스코프 = 생명" 규칙과 모순되지 않는가?

> 💡 **해설**
>
> **Q1.** 표면적으로는 비슷해 보이지만 세 가지 본질적 차이가 있다. 첫째, 강제력의 위치다. try-with-resources는 "이 자원을 try에 넣어주세요"라는 사용자의 *행동*에 의존한다. 변수에 받아두고 try 밖에서 쓰면 `close`는 부르지 않는다. Rust는 *타입* 자체가 자원의 종료 의무를 들고 있으므로, 변수를 어디에 두든 그 변수의 스코프 끝에서 무조건 drop이 호출된다. 회피하려면 `mem::forget`처럼 의도가 노출되는 호출이 필요하다. 둘째, 일반화의 폭이다. try-with-resources는 `AutoCloseable`을 구현한 한 객체에만, 그것도 try 블록 안에서만 효과가 있다. Rust의 Drop은 모든 타입에 동일 메커니즘으로 적용된다 — `Vec<File>`을 그냥 가지고 있다가 죽으면 내부 File들도 모두 자동으로 닫힌다. 셋째, GC와의 충돌이다. Java에서 try 밖으로 새어 나간 자원 객체는 결국 finalizer가 부정확한 시점에 부르거나, 안 부른다. Rust에는 "어차피 GC가 해주겠지"라는 도피처가 없다. 즉 try-with-resources는 *권유*이고, 소유권은 *증명*이다.
>
> **Q2.** 명령어 수 비교만으로는 부족하다. 첫째, *위치*를 비교해야 한다. C++ `~Foo()`와 Rust `drop`이 동일 지점에서 호출되는지를 디스어셈블리의 라벨 위치로 확인한다. 둘째, *조건 분기 유무*다. RAII가 zero-cost라는 주장은 "스코프 종료 시 drop을 *호출할지 검사*하는 분기가 없다"는 의미인데, 만약 컴파일러가 `if (initialized) drop(...)` 같은 분기를 생성한다면 zero-cost가 아니다. (실제로 panic 안전을 위해 일부 케이스에선 drop flag라는 비트가 들어가지만, 옵티마이저가 거의 제거한다.) 셋째, *호출 규약 비용*이다. drop을 inline 했는지, 인라인 안 했으면 함수 호출 오버헤드(레지스터 저장)가 얼마인지를 본다. 마지막으로 *대규모 벤치*다. 같은 워크로드를 Rust와 C++로 짜고 ns 단위가 아닌 처리량으로 비교한다. 이 모든 항목에서 같으면 비로소 zero-cost 증명이다.
>
> **Q3.** `let _ = expr`은 RFC 상 "패턴 매치의 와일드카드"로, 바인딩을 *만들지 않는다*. expr이 반환한 임시값은 그 표현식 끝에서 즉시 drop된다. 반면 `let _x = expr`은 `_x`라는 이름의 *실제 바인딩*이며, 일반 변수처럼 스코프 끝까지 살아 있다. (변수 이름이 `_`로 시작하면 "사용 안 함" 경고는 안 나지만 바인딩 자체는 존재한다.) 이건 RAII와 모순되지 않는다 — 오히려 RAII를 정확하게 따른다. `_`는 "바인딩이 없음" → 즉 소유자가 없으니 곧바로 drop, `_x`는 "바인딩이 있음" → 소유자가 있으니 스코프 끝까지 산다. 자주 실수하는 지점은 `let _ = lock.lock().unwrap();`인데, 이건 락이 즉시 해제되어 임계 영역을 사실상 보호하지 않는다. `let _guard = ...;`로 받아야 의도대로 산다. 소유권 규칙은 "변수에 바인딩된 값은 그 변수의 스코프까지 산다"이고, `_`는 변수가 아니라 *패턴*이라는 것이 핵심이다.

---

<div align="center">

**[🏠 홈으로](../README.md)** | **[다음: 이동 의미론 ➡️](./02-move-semantics.md)**

</div>

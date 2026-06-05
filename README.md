<div align="center">

# 🦀 Rust Deep Dive

**"빌림 검사기는 거부하는 게 아니라 — 데이터 레이스를 컴파일 타임에 증명한다"**

<br/>

> *"Rust로 컴파일을 통과시키는 것과, 소유권 모델이 무엇을 증명하는지 아는 것은 다르다"*

소유권·이동·빌림부터 라이프타임, Send/Sync, async 상태머신, unsafe와 zero-cost 추상화까지
**왜 GC도 수동 free도 없이 안전한가** 라는 질문으로 Rust의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Rust](https://img.shields.io/badge/Rust-1.x-CE422B?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Edition](https://img.shields.io/badge/Edition-2021-CE422B?style=flat-square&logo=rust&logoColor=white)](https://doc.rust-lang.org/edition-guide/)
[![Cargo](https://img.shields.io/badge/Cargo-stable-DEA584?style=flat-square&logo=rust&logoColor=white)](https://doc.rust-lang.org/cargo/)
[![Docs](https://img.shields.io/badge/Docs-42개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Rust 자료는 넘쳐납니다. 하지만 대부분은 **"빌림 검사기와 어떻게 싸우나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "Rust는 안전한 언어입니다" | `aliasing XOR mutability` 규칙 하나가 *데이터 레이스를 컴파일 타임에* 제거하는 메커니즘을 거부당하는 코드로 *직접 본다* |
| "소유권을 이해해야 합니다" | move/borrow/Drop이 GC 없이 자원을 결정적으로 해제하는 원리, C++의 UAF·이중해제가 *왜 표현조차 불가능한지* |
| "라이프타임은 어렵습니다" | `'a` 표기가 컴파일러에게 "어떤 참조도 그 데이터보다 오래 살 수 없다"는 증명을 요구하는 방식, NLL이 거부했던 코드를 통과시킨 이유 |
| "`Arc<Mutex<T>>` 쓰면 됩니다" | Send/Sync가 *타입만 보고* 스레드 안전성을 판정하는 방식, `Rc`는 왜 Send가 아니고 `Mutex<T>`는 왜 Sync인지 |
| "async를 쓰면 비동기가 됩니다" | `async fn`이 컴파일러가 생성한 *enum 상태머신*으로 변환되어 poll 기반으로 동작하는 과정을 `cargo expand`로 확인 |
| "`unsafe`는 위험합니다" | unsafe가 푸는 것은 "검사 5가지", 풀리지 않는 것은 무엇인지, 안전 API로 감싸는 불변식 증명 |
| 이론 나열 | 실행 가능한 코드 + `cargo asm`로 본 어셈블리 + `miri`로 검출한 UB + **이터레이터 vs 수동 루프 동일 어셈블리 증명** |

> **선행 학습 권장**: [Computer Architecture Deep Dive](https://github.com/dev-book-lab/computer-architecture-deep-dive) — 스택/힙·메모리 레이아웃·캐시가 소유권 비용 이해의 토대입니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Ownership](https://img.shields.io/badge/🔹_Ch1-소유권_모델-CE422B?style=for-the-badge&logo=rust&logoColor=white)](./ownership-move-borrow/01-ownership-model.md)
[![Lifetimes](https://img.shields.io/badge/🔹_Ch2-라이프타임-CE422B?style=for-the-badge&logo=rust&logoColor=white)](./lifetimes/01-why-lifetimes.md)
[![Traits](https://img.shields.io/badge/🔹_Ch3-트레이트-DEA584?style=for-the-badge&logo=rust&logoColor=white)](./types-and-traits/01-traits.md)
[![Smart Pointers](https://img.shields.io/badge/🔹_Ch4-스마트_포인터-FF6B35?style=for-the-badge)](./smart-pointers-and-interior-mutability/01-box.md)
[![Concurrency](https://img.shields.io/badge/🔹_Ch5-동시성-00C896?style=for-the-badge)](./concurrency-without-runtime/01-thread-and-sharing.md)
[![Async](https://img.shields.io/badge/🔹_Ch6-async/await-0052CC?style=for-the-badge)](./async-await/01-future-trait.md)
[![Unsafe](https://img.shields.io/badge/🔹_Ch7-unsafe·FFI-DC143C?style=for-the-badge)](./unsafe-ffi-performance/01-unsafe-meaning.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 소유권·이동·빌림 — Rust의 심장

> **핵심 질문:** GC 없이 메모리 안전을 어떻게 *컴파일 타임에* 증명하는가?

<details>
<summary><b>소유권·move·borrow·Drop·세 가지 메모리 관리 비교까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 소유권 모델](./ownership-move-borrow/01-ownership-model.md) | 값은 단 하나의 소유자, 스코프 종료 시 drop, *RAII의 일반화*로서의 소유권, "자원은 타입이다"의 의미 |
| [02. 이동(Move) 의미론](./ownership-move-borrow/02-move-semantics.md) | 대입/전달이 복사가 아니라 *이동*인 이유, move 후 원본 무효화, `Copy` 트레이트가 예외를 만드는 조건 |
| [03. 빌림(Borrow)](./ownership-move-borrow/03-borrow.md) | 불변 참조 `&T`와 가변 참조 `&mut T`, *"aliasing XOR mutability"* 핵심 규칙이 무엇을 보장하는가 |
| [04. 빌림 검사기의 거부 이유](./ownership-move-borrow/04-borrow-checker-rejections.md) | 동시 가변 참조·dangling이 막히는 시나리오를 코드로 재현, `E0502`·`E0382` 등 *에러 코드로 읽는 거부 이유* |
| [05. Drop과 소멸 순서](./ownership-move-borrow/05-drop-order.md) | `Drop` 트레이트, 결정적 해제, 필드 소멸 순서, 순환 참조가 누수를 만드는 (드문) 경우 |
| [06. 소유권 vs GC vs 수동](./ownership-move-borrow/06-ownership-vs-gc-vs-manual.md) | 같은 문제(UAF·이중해제·누수)를 C++·Java·Rust가 푸는 방식 비교, *컴파일 타임 vs 런타임 vs 수동*의 트레이드오프 |

</details>

<br/>

### 🔹 Chapter 2: 라이프타임 — 참조의 생존 증명

> **핵심 질문:** 컴파일러는 어떻게 "참조가 그 데이터보다 오래 살지 않음"을 증명하는가?

<details>
<summary><b>라이프타임의 의미, 표기, 구조체, NLL, self-referential까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 라이프타임이 왜 필요한가](./lifetimes/01-why-lifetimes.md) | 참조가 가리키는 데이터보다 오래 살면 안 되는 이유, 컴파일러가 *생존 구간*을 추적해 dangling을 차단하는 메커니즘 |
| [02. 라이프타임 표기](./lifetimes/02-lifetime-annotation.md) | `'a`의 의미, 함수 시그니처의 라이프타임 관계, *생략 규칙(elision)*이 적용되는 3가지 패턴 |
| [03. 구조체와 라이프타임](./lifetimes/03-struct-lifetimes.md) | 참조를 담는 구조체의 라이프타임 파라미터, 전파 규칙, 구조체 메서드의 라이프타임 |
| [04. 빌림 검사의 발전](./lifetimes/04-nll-and-polonius.md) | NLL(Non-Lexical Lifetimes)과 Polonius가 *예전엔 거부되던 코드를 통과시킨* 이유, 분석의 정밀도 향상 |
| [05. 어려운 케이스](./lifetimes/05-self-referential-and-pin.md) | self-referential struct가 어려운 이유, `Pin`이 등장한 배경, async 상태머신과의 연결 |

</details>

<br/>

### 🔹 Chapter 3: 타입 시스템과 트레이트

> **핵심 질문:** 트레이트는 어떻게 *zero-cost*와 *런타임 다형성*을 동시에 제공하는가?

<details>
<summary><b>트레이트·단형화·연관 타입·객체 안전성·coherence까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 트레이트](./types-and-traits/01-traits.md) | 인터페이스 + 더, *정적 디스패치*(제네릭) vs *동적 디스패치*(`dyn`), vtable의 구조 |
| [02. 제네릭과 단형화](./types-and-traits/02-monomorphization.md) | 컴파일 타임 특수화가 만드는 zero-cost, *코드 팽창*과의 트레이드오프, 어셈블리로 본 단형화 결과 |
| [03. 연관 타입 vs 제네릭](./types-and-traits/03-associated-vs-generic.md) | 언제 무엇을 쓰나, `Iterator`의 `Item`이 연관 타입이고 `From<T>`의 `T`가 제네릭인 *설계 이유* |
| [04. 트레이트 객체와 객체 안전성](./types-and-traits/04-trait-objects.md) | `dyn Trait`, *객체 안전 규칙*(Self·Sized 제약), fat pointer의 구성, vtable 호출 비용 |
| [05. 트레이트 일관성](./types-and-traits/05-coherence-and-orphan.md) | *orphan rule*이 막는 시나리오, 왜 이 제약이 있는가, newtype 패턴이 우회법인 이유 |
| [06. 표준 트레이트](./types-and-traits/06-standard-traits.md) | `Deref`·`From`/`Into`·`AsRef`·`Iterator`, *트레이트로 짜는 관용 API*가 zero-cost로 동작하는 원리 |

</details>

<br/>

### 🔹 Chapter 4: 스마트 포인터와 내부 가변성

> **핵심 질문:** 빌림 규칙을 컴파일 타임에서 런타임으로 미루는 도구는 *언제* 필요한가?

<details>
<summary><b>Box·Rc/Arc·Cell/RefCell·Mutex·UnsafeCell까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Box](./smart-pointers-and-interior-mutability/01-box.md) | 힙 할당의 가장 단순한 형태, *재귀 타입*과 트레이트 객체 보관, `Box<T>`의 비용은 정확히 무엇인가 |
| [02. Rc/Arc](./smart-pointers-and-interior-mutability/02-rc-and-arc.md) | 참조 카운팅 공유 소유권, `Arc`의 *원자적* 카운터 비용, 순환 참조가 누수를 만드는 메커니즘과 `Weak` |
| [03. Cell/RefCell](./smart-pointers-and-interior-mutability/03-cell-and-refcell.md) | 내부 가변성의 두 모델, "빌림 규칙을 런타임으로 미루기", `RefCell` *panic*이 발생하는 시나리오 |
| [04. Mutex/RwLock](./smart-pointers-and-interior-mutability/04-mutex-and-rwlock.md) | 락이 *데이터를 감싸는* Rust식 설계, lock guard의 RAII, *포이즌(poisoning)*의 의미 |
| [05. 내부 가변성의 안전성](./smart-pointers-and-interior-mutability/05-unsafecell-foundation.md) | `UnsafeCell`이 모든 내부 가변성의 토대인 이유, *왜 `RefCell`은 `Sync`가 아닌가* |
| [06. 스마트 포인터 조합](./smart-pointers-and-interior-mutability/06-combinations.md) | `Rc<RefCell<T>>`·`Arc<Mutex<T>>`가 *각각 무엇을 보장*하는지, 조합의 비용과 대안 |

</details>

<br/>

### 🔹 Chapter 5: 동시성 — 런타임 없는 안전성

> **핵심 질문:** "두려움 없는 동시성"은 마케팅 카피인가, 타입 시스템의 결과인가?

<details>
<summary><b>스레드·Send/Sync·메시지 패싱·Atomic·다언어 비교까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 스레드와 데이터 공유](./concurrency-without-runtime/01-thread-and-sharing.md) | `thread::spawn`, *move 클로저*, 소유권 이전만으로 데이터 레이스가 표현 불가능해지는 메커니즘 |
| [02. Send와 Sync](./concurrency-without-runtime/02-send-and-sync.md) | 타입이 스레드 경계를 *넘을(Send)* 또는 *공유될(Sync)* 안전성, 자동 파생과 부정 구현(`!Send`) |
| [03. "두려움 없는 동시성"의 실체](./concurrency-without-runtime/03-fearless-concurrency.md) | 컴파일러가 거부하는 *데이터 레이스 시나리오*를 코드로 재현, 같은 코드가 C++에서 만드는 UB와 대조 |
| [04. 메시지 패싱](./concurrency-without-runtime/04-message-passing.md) | `mpsc` 채널, 소유권 이동으로 *공유 없는 동시성*, Go 채널과의 시맨틱 비교 |
| [05. 공유 상태](./concurrency-without-runtime/05-shared-state-atomic.md) | `Atomic` 타입, *`Ordering`*(Relaxed/Acquire/Release/SeqCst)의 의미, C++ 메모리 모델의 채택 |
| [06. 동시성 비교](./concurrency-without-runtime/06-concurrency-compared.md) | Rust(타입 보장) vs Go(고루틴+채널) vs Java(런타임 락) 대조, *수렴 레포로의 다리* |

</details>

<br/>

### 🔹 Chapter 6: async/await — 런타임 없는 비동기

> **핵심 질문:** `async fn`은 어떻게 컴파일러가 생성한 *상태머신*이 되는가?

<details>
<summary><b>Future·상태머신·Executor·Pin·Waker까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Future 트레이트](./async-await/01-future-trait.md) | `poll` 기반 설계, *"언어는 문법만, 실행은 런타임이"* 분리의 의미, `Poll::Ready`/`Poll::Pending`의 규약 |
| [02. async가 상태머신이 되는 과정](./async-await/02-async-to-state-machine.md) | `async fn` → 컴파일러 생성 *enum 상태머신*, await 지점마다 만들어지는 variant, `cargo expand`로 직접 확인 |
| [03. 실행기와 런타임](./async-await/03-executor-and-runtime.md) | Rust가 *런타임을 기본 제공하지 않는* 설계 이유, Tokio·async-std의 역할, 실행기 직접 작성 실습 |
| [04. Pin과 자기참조](./async-await/04-pin-and-self-reference.md) | async 상태머신이 *자기참조*가 되는 이유, `Pin<&mut T>`가 보장하는 불변식, `Unpin`의 정확한 의미 |
| [05. Waker와 깨우기](./async-await/05-waker-and-wakeup.md) | `poll`이 `Pending`을 반환할 때 *어떻게 다시 깨워지는가*, `Waker`의 vtable, 깨우기 누락이 만드는 데드락 |
| [06. async 비교](./async-await/06-async-compared.md) | JS Promise·Go 고루틴과 모델 대조, *색깔 함수(function colors)* 문제, Kotlin 코루틴과의 차이 |

</details>

<br/>

### 🔹 Chapter 7: unsafe·FFI·성능

> **핵심 질문:** zero-cost 추상화는 어셈블리에서 *증명 가능한가*?

<details>
<summary><b>unsafe·FFI·UB와 miri·godbolt 검증까지 (7개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. unsafe의 의미](./unsafe-ffi-performance/01-unsafe-meaning.md) | *"컴파일러가 검증 못 하는 불변식을 내가 보증"*의 정확한 의미, 무엇이 풀리고 무엇은 *여전히* 풀리지 않는가 |
| [02. unsafe의 5가지 능력](./unsafe-ffi-performance/02-unsafe-five-powers.md) | raw pointer 역참조, FFI 호출, `static mut` 접근, `union` 필드, unsafe 트레이트 구현 — *그 외엔 풀리지 않음* |
| [03. 안전 추상화 만들기](./unsafe-ffi-performance/03-safe-abstraction.md) | unsafe 내부를 안전 API로 감싸는 패턴, `Vec`의 내부 unsafe가 *어떤 불변식*으로 안전을 보증하는가 |
| [04. FFI](./unsafe-ffi-performance/04-ffi.md) | C와의 상호운용, ABI 일치, `repr(C)`, *메모리 소유권 경계*가 누구에게 있는지 명시하는 책임 |
| [05. UB와 miri](./unsafe-ffi-performance/05-ub-and-miri.md) | 미정의 동작의 종류, `cargo +nightly miri`로 *unsafe 코드의 UB를 검출*하는 실험 |
| [06. 성능과 어셈블리](./unsafe-ffi-performance/06-zero-cost-proof.md) | zero-cost 추상화를 `cargo asm`/godbolt로 증명, *이터레이터와 수동 루프가 동일 어셈블리*가 되는 결과 확인 |
| [07. 최적화 함정](./unsafe-ffi-performance/07-optimization-traps.md) | 불필요한 `clone`·`Box`·동적 디스패치 비용을 *벤치로 측정*, 안 보이는 할당을 찾는 도구 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "빌림 검사기가 왜 거부하는지" 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 소유권과 빌림**
```
Ch1-01  소유권 모델
Ch1-02  이동 의미론
Ch1-03  빌림 (aliasing XOR mutability)
Ch1-04  빌림 검사기의 거부 이유  (E0502/E0382 직접 재현)
```

**Week 2 — 라이프타임과 GC 비교**
```
Ch1-05  Drop과 소멸 순서
Ch1-06  소유권 vs GC vs 수동
Ch2-01  라이프타임이 왜 필요한가
Ch2-02  라이프타임 표기와 elision
```

</details>

<details>
<summary><b>🔵 Rust 내부를 원리로 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 소유권·이동·빌림
Week 2  Chapter 2 전체 — 라이프타임
Week 3  Chapter 3 전체 — 타입 시스템과 트레이트
Week 4  Chapter 4 전체 — 스마트 포인터와 내부 가변성
Week 5  Chapter 5 전체 — 동시성 (Send/Sync, Atomic)
Week 6  Chapter 6 전체 — async/await와 상태머신
Week 7  Chapter 7 전체 — unsafe·FFI·zero-cost 증명
```

</details>

<details>
<summary><b>🔴 async/await 내부와 런타임이 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (상태머신과 Pin을 손으로 확인하며 진행)

Step 1  Ch2-05    self-referential과 Pin의 등장 배경
Step 2  Ch6-01    Future 트레이트와 poll 규약
Step 3  Ch6-02    async → 상태머신  (cargo expand로 직접 확인)
Step 4  Ch6-03    실행기와 런타임 — 직접 작성
Step 5  Ch6-04    Pin이 보장하는 불변식
Step 6  Ch6-05    Waker와 깨우기 메커니즘
Step 7  Ch6-06    JS/Go/Kotlin과 모델 대조

각 문서의 "📊 측정" 섹션에서 어셈블리·할당·벤치를 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **잘못된 이해** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 패턴** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | 빌림 검사기 동작 + 생성 어셈블리 + `cargo expand`/`cargo asm` 추적 |
| 💻 **실험으로 확인하기** | *컴파일러가 거부하는 코드*를 직접 작성해 에러를 읽고 godbolt/miri로 검증 |
| 📊 **측정** | 추상화의 비용을 어셈블리·벤치로 정량화 (이터레이터 = 수동 루프 증명) |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker 불필요. 핵심은 **cargo 툴체인 + godbolt + miri** 입니다.

```dockerfile
# 선택 — Rust + miri + cargo-asm
FROM rust:1-slim
RUN rustup component add miri rust-src clippy && \
    cargo install cargo-asm cargo-expand
```

```bash
# 핵심 검증 도구 1 — 빌림 검사기 에러 읽기 (학습의 핵심)
cargo build                  # E0502, E0382 등 에러 코드 출력
rustc --explain E0502        # 에러의 의미와 권장 수정

# 핵심 검증 도구 2 — 생성 어셈블리 (zero-cost 증명)
cargo asm --rust <function>  # 또는 godbolt.org (rustc -O)
                             # → 이터레이터 체인과 수동 루프가 동일 명령어가 됨

# 핵심 검증 도구 3 — async 상태머신 펼치기
cargo expand                 # async fn이 enum 상태머신으로 변환된 코드 확인

# 핵심 검증 도구 4 — UB 검출
cargo +nightly miri run      # unsafe 코드의 미정의 동작을 인터프리트로 검출

# 성능 측정
cargo bench                  # criterion 기반 마이크로벤치
perf stat ./target/release/app
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  computer-architecture-deep-dive  → 스택/힙·메모리 레이아웃·캐시 (소유권 비용의 토대)

🤝 시너지
  go-deep-dive                     → GC 있는 동시성과의 대조 (런타임 vs 컴파일러)
  java-concurrency-deep-dive       → 메모리 모델·락 (Atomic Ordering과 직접 비교)
  compiler-deep-dive               → 빌림 검사기는 타입 검사의 일종

🧬 수렴 (다른 모델과의 비교)
  memory-management-compared       → 소유권 = "GC 없는 답"의 대표
  concurrency-models-compared      → Send/Sync 격리 모델 vs 채널 vs 락
```

---

## 🙏 Reference

- [The Rust Programming Language (공식 책)](https://doc.rust-lang.org/book/)
- [Rustonomicon — unsafe와 UB의 정수](https://doc.rust-lang.org/nomicon/)
- [Async Book](https://rust-lang.github.io/async-book/)
- [Rust Reference](https://doc.rust-lang.org/reference/)
- *Rust for Rustaceans* — Jon Gjengset
- *Programming Rust* (2nd ed.) — Blandy, Orendorff, Tindall
- [Crust of Rust — Jon Gjengset YouTube](https://www.youtube.com/playlist?list=PLqbS7AVVErFiWDOAVrPt7aYmnuuOLYvOa)
- [rustc 소스 — rust-lang/rust](https://github.com/rust-lang/rust)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"Rust로 컴파일을 통과시키는 것과, 빌림 검사기가 무엇을 증명하는지 아는 것은 다르다"**

</div>

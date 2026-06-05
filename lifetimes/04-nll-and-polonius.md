# 빌림 검사의 발전 — NLL과 Polonius

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Rust 1.31 이전과 이후, 같은 코드가 *왜 다르게* 검사되는가?
- "Lexical lifetime"의 정확한 한계는 무엇이었고, NLL은 *어떤 정밀도*를 추가했나?
- NLL이 통과시킨 대표적인 코드 패턴(`get-or-insert`, `index then push`)은 무엇인가?
- Polonius는 NLL 위에서 *어떤 케이스*를 더 풀려고 하는가? (conditional return 패턴)
- 빌림 검사의 본질은 결국 *어떤 그래프* 문제로 환원되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 초기 빌림 검사는 "스코프 단위"였다

```rust
// Rust 1.30 이전 (Lexical lifetime 시대)
fn old_world() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    println!("{}", first);   // first 사용은 여기서 끝
    v.push(4);               // ❌ 거부 — first의 라이프타임이 '함수 끝'까지 살아있다고 봄
}
// error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
//
// 사용자 입장: "first를 println에서 마지막으로 썼는데 왜?"
// 컴파일러 입장: "first의 *어휘적 스코프*가 함수 끝까지이므로 보수적으로 거부"
```

```
요구사항 정리:
  [1] 빌림이 *실제로 사용되는* 마지막 지점 이후에는 자유로워야 한다
  [2] 컴파일러는 이 "실제 마지막 사용"을 정확히 추적해야 한다
  [3] 정확도 향상이 *건전성(soundness)*을 해치면 안 된다
  [4] 점진적 도입 — 기존 코드를 깨면 안 된다

해결:
  NLL (Non-Lexical Lifetimes, 2018 edition, Rust 1.31):
    빌림 검사기를 *어휘 스코프*가 아닌 *MIR 제어 흐름 그래프* 기반으로 재작성
    → 빌림은 *마지막 사용 지점*까지만 유효
  
  Polonius (실험적, 향후 stable):
    NLL의 데이터플로 분석을 *Datalog* 규칙으로 재구성
    → 더 정밀한 분석 가능 (특히 conditional return 패턴)
```

---

## 😱 잘못된 이해

### Before: "빌림은 변수의 스코프 끝까지 산다"

```rust
// ❌ 잘못된 이해
fn explain() {
    let s = String::from("hello");
    let r = &s;
    println!("{}", r);
    // "r의 스코프가 여기까지니까 s.clear() 같은 가변 작업은 불가"
}

// ✅ NLL 이후 실제:
fn explain() {
    let mut s = String::from("hello");
    let r = &s;
    println!("{}", r);   // ← r의 *실제 마지막 사용*
    s.clear();           // ✅ 이후엔 r이 죽었으므로 가변 빌림 가능
}
// NLL은 *어휘 스코프*가 아니라 *데이터플로*로 빌림 끝을 결정한다.
```

### Before: "NLL은 더 *위험한* 코드를 허용한다"

```rust
// ❌ 잘못된 이해
// "NLL이 통과시키는 코드는 사실 위험한데 검사기가 관대해진 것"

// ✅ 실제:
// NLL은 *건전성(soundness)을 절대 해치지 않는다*.
// 거부되던 코드 중 *실제로 안전하지만 분석이 부정확해서* 거부되던 것만 통과.
// 진짜 dangling이나 race는 여전히 막힌다.
// NLL은 "false positive를 줄이는" 작업이지 "false negative를 만드는" 게 아니다.
```

### Before: "NLL과 Polonius는 같은 것의 다른 이름"

```rust
// ❌ 잘못된 이해
// "Polonius는 NLL의 새 이름이거나 마케팅 용어"

// ✅ 실제:
// 둘은 다른 알고리즘이다.
//   NLL      : Rust 1.31에 stable로 들어간 *지금 동작*하는 빌림 검사기
//   Polonius : Datalog 기반 *실험적 차세대* 검사기, 일부 케이스에서 더 정밀
// Polonius는 NLL이 *여전히 거부하는 일부 합법 코드*를 통과시키는 게 목표.
// 둘 다 같은 건전성 기준을 따른다.
```

---

## ✨ 올바른 이해와 패턴

### After: NLL은 "빌림의 *실제 살아있는* 영역만 본다"

```
Lexical(어휘) 분석:
  빌림 시작 → 변수 스코프 끝
  → 보수적, 정확하지만 거짓 양성(false positive) 많음

NLL(데이터플로) 분석:
  빌림 시작 → 빌림의 *마지막 사용* (last use)
  → 정확, 거짓 양성 대폭 감소

다이어그램:
  let r = &v;
  ...
  use(r);         ← 마지막 사용
  ...             ← NLL: 여기부터 r 죽음, v 자유롭게 가변
  v.push(...);
  ...
  }               ← Lexical: 여기서야 r 죽음
```

### After: NLL이 통과시킨 대표적인 4가지 패턴

```rust
// 패턴 1 — index then mutate
fn p1() {
    let mut v = vec![1, 2, 3];
    let first = v[0];      // copy
    let _ = &v[0];
    v.push(first);         // ✅ NLL — 인덱스 사용 후 빌림 끝
}

// 패턴 2 — conditional borrow
fn p2(map: &mut std::collections::HashMap<i32, String>, k: i32) -> &str {
    if let Some(v) = map.get(&k) {
        return v;          // ← 빌림이 여기서 *살아서 반환*
    }
    map.insert(k, "new".into());   // ✅ NLL — get의 빌림은 if-let 안에서만
    map.get(&k).unwrap()
}
// 단, 이 패턴은 NLL도 *여전히 한계*가 있어 Polonius가 풀려는 핵심 케이스

// 패턴 3 — last-use in branch
fn p3(v: &mut Vec<i32>) {
    let first = &v[0];
    if first.is_negative() {
        println!("negative");   // first 마지막 사용
    }
    v.push(42);   // ✅ NLL — if 끝나면 first 죽음
}

// 패턴 4 — if-let then else mutate
fn p4(map: &mut std::collections::HashMap<i32, i32>) {
    if let Some(v) = map.get(&1) {
        println!("{}", v);  // 빌림 사용 끝
    } else {
        map.insert(1, 0);   // ✅ NLL — else 분기에선 get 빌림 없음
    }
}
```

### After: Polonius의 표적 — `get_or_insert` 패턴

```rust
// 이것이 Polonius가 풀려는 *대표 케이스*
use std::collections::HashMap;

fn get_or_insert<'a>(map: &'a mut HashMap<i32, String>, k: i32) -> &'a String {
    if let Some(v) = map.get(&k) {
        return v;
    }
    map.insert(k, "default".into());
    map.get(&k).unwrap()
}

// NLL 현재(2024 시점):
//   error[E0502]: cannot borrow `*map` as mutable because it is also borrowed as immutable
//   --> NLL은 *if let 안에서 빌림이 반환됨*을 알지만
//        else 경로에서는 빌림이 끝났음을 *완전히 증명하지 못함*
//
// Polonius:
//   "return 경로 vs fallthrough 경로"를 분리해 분석
//   → if let에서 빌림이 *return으로 빠지면* fallthrough에선 빌림이 없다고 판단
//   → 위 코드 통과
//
// 현재 우회: entry API 사용
//   map.entry(k).or_insert_with(|| "default".into())
```

---

## 🔬 내부 동작 원리 — 두 알고리즘의 차이

### 1. Lexical lifetime 알고리즘 (구버전)

```
1. 각 빌림 &v에 라이프타임 'b 할당 — 'b = 변수 스코프
2. 충돌 검사:
   - 동시 가변 빌림 ('m1 ∩ 'm2 비어있지 않음 + 둘 다 mutable)
   - 가변+불변 동시 빌림
3. 위반 시 E0502, E0499 등 발행

문제: 'b가 *사용 끝* 이후도 포함 → 거짓 양성
```

### 2. NLL 알고리즘 (현재)

```
1. MIR로 변환 — Mid-level IR은 SSA 형태의 제어 흐름 그래프(CFG)
2. 각 빌림에 *region variable* 할당
3. 데이터플로 분석:
   - "빌림 b는 어느 MIR 위치(Location)들에서 *살아있는가*?"
   - = "b가 *언젠가 다시 사용될 수* 있는 경로가 있는 위치"
   - liveness analysis로 정확히 계산
4. 충돌 검사 — 살아있는 빌림끼리 위 규칙 적용

핵심 정밀화:
   "마지막 사용 이후엔 빌림이 죽었다" 정확히 표현
   분기에서 한쪽만 사용해도 OK (한쪽 경로에선 빌림 없음)
```

### 3. NLL이 통과시킨 실제 사례 (rustc PR #46362)

```rust
// 패턴: index then push
fn before_nll() {
    let mut v = vec![1, 2, 3];
    let x = &v[0];           // 빌림 시작
    println!("{}", x);       // 마지막 사용
    v.push(4);               // 가변 빌림 — Lexical은 거부, NLL은 통과
}

// MIR(단순화):
//   bb0: 
//     _1 = Vec::from([1,2,3])
//     _2 = &_1                  // 빌림 b1 시작
//     _3 = index(_2, 0)
//     print(_3)                 // b1 마지막 사용
//     _4 = &mut _1              // 가변 빌림 b2
//     push(_4, 4)
//
// Lexical: b1의 라이프타임 = [bb0 시작, bb0 끝] → b1 ∩ b2 = b2 전체 → 거부
// NLL    : b1의 살아있는 영역 = {bb0의 첫 4줄} → push 위치에 b1 없음 → 통과
```

### 4. Polonius 알고리즘 (실험적)

```
NLL은 *region을 location 집합으로 추적*하는데,
Polonius는 이걸 *Datalog 규칙*으로 재작성한다.

핵심 데이터:
   borrow_live_at(B, P)  ─ 빌림 B가 위치 P에서 살아있다
   loan_invalidated_at(L, P) ─ 대출 L이 위치 P에서 무효화된다
   
Datalog 규칙:
   subset(O1, O2, P) ⟸ ... (라이프타임 포함 관계 전파)
   borrow_live_at(B, P) ⟸ ... (사용 가능성 추적)

장점:
   조건부 return 같은 *흐름 민감* 패턴을 정확히 분리
   "이 경로에선 빌림이 살아있고, 저 경로에선 죽었다"를 분기마다 추적

비용:
   분석이 더 느림 (Datalog 평가)
   → 모든 함수에 적용 안 하고 *특정 케이스에만* 호출하는 하이브리드 전략 가능
```

### 5. 분기마다 다른 라이프타임의 정확한 처리

```rust
// NLL이 처리하는 분기 분석
fn branch_demo(v: &mut Vec<i32>, flag: bool) {
    let first = &v[0];          // 빌림 b
    if flag {
        println!("{}", first);  // 분기 A — b 사용
    }
    // 분기 A: b가 println까지 살아있음
    // 분기 B(flag=false): b가 실제로 사용 안 됨 → 즉시 죽음
    v.push(42);                 // ✅ NLL — 두 분기 모두 push 시점에 b 죽음
}

// MIR CFG:
//   bb0(entry)
//     _2 = &_v       (b 시작)
//     _3 = index(_2, 0)
//     branch flag → bb1 / bb2
//   bb1:
//     print(_3)      (b 마지막 사용)
//     goto bb3
//   bb2:
//     goto bb3       (이 경로에서 b 사용 없음)
//   bb3:
//     _4 = &mut _v   (가변 빌림)
//     push(_4, 42)
//
// b의 live region = bb0 + bb1 첫 줄까지
// bb3에서 b는 죽었으므로 가변 빌림 가능
```

### 6. NLL의 *건전성 보장*은 어떻게 유지되나

```
NLL이 더 관대해졌어도 dangling을 허용한 적은 없다.
이유: liveness analysis는 *과대평가*하는 방향
   → 의심스러우면 "살아있다"로 판정 (false negative 없음)
   → "이 위치에서 빌림이 *확실히* 죽었다"고 증명될 때만 통과

소위 "Stacked Borrows" / "Tree Borrows" — Rust의 추상적 빌림 모델
   miri가 사용하는 모델
   NLL과 결합해 unsafe 코드의 UB를 검출
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 코드를 NLL 전/후로 의식하며 살펴보기

```rust
fn experiment() {
    let mut v = vec![1, 2, 3];
    
    // 시나리오 A: 빌림 후 *즉시* 사용 끝
    {
        let x = &v[0];
        println!("{}", x);
        v.push(4);   // ✅ NLL: x가 println에서 끝남
    }
    
    // 시나리오 B: 빌림이 vec 사용 *후*까지 살아있음
    {
        let x = &v[0];
        v.push(4);          // ❌ 여전히 거부
        println!("{}", x);  // ← x가 여기까지 살아있음
    }
}
// error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
```

### 실험 2: get_or_insert 패턴 (NLL이 여전히 거부)

```rust
use std::collections::HashMap;

fn get_or_insert(map: &mut HashMap<String, String>, k: String) -> &str {
    if let Some(v) = map.get(&k) {
        return v;
    }
    map.insert(k.clone(), "default".into());   // ❌ NLL 거부, Polonius 통과
    map.get(&k).unwrap()
}
// error[E0502]: cannot borrow `*map` as mutable because it is also borrowed as immutable
//
// 우회 1: entry API
fn fixed_entry(map: &mut HashMap<String, String>, k: String) -> &str {
    map.entry(k).or_insert_with(|| "default".into())
}
// 우회 2: 명시적 contains_key
fn fixed_check(map: &mut HashMap<String, String>, k: String) -> &str {
    if !map.contains_key(&k) {
        map.insert(k.clone(), "default".into());
    }
    map.get(&k).unwrap()
}
```

### 실험 3: 분기에 따라 다른 빌림

```rust
fn branch_borrow(v: &mut Vec<String>, flag: bool) -> String {
    if flag {
        let first = &v[0];        // 분기 A — 빌림 사용
        first.clone()
    } else {
        v.push("new".into());     // ✅ 분기 B — 빌림 없음, 가변 OK
        v.last().unwrap().clone()
    }
}
// ✅ NLL — 분기별로 빌림을 다르게 추적
```

---

## 📊 측정

```
컴파일 시간 영향:
  Rust 1.31 NLL 도입:
    - 새 빌림 검사기는 *기존 lexical*보다 정밀하지만 약간 느림
    - 실측: 대형 크레이트에서 borrow check 단계 +5~10%
    - 전체 컴파일 시간 영향: <1%
  
  Polonius (현재 실험적):
    - Datalog 평가는 NLL 대비 수배 느릴 수 있음
    - 그래서 *hybrid* 접근 — NLL이 안 풀면 Polonius 시도

NLL이 통과시킨 코드 비율:
  rustc 자체 코드베이스에서:
    - NLL 도입 후 *수백 곳*의 우회 코드(_ = first, drop(first), 스코프 추가 등)가 *불필요해짐*
    - 새로 작성되는 코드의 false positive 빈도 약 1/10로 감소

Polonius가 통과시킬 추가 코드:
  get_or_insert 패턴 같은 *조건부 return* 케이스
  현재 entry API 등으로 우회 — 매년 수많은 사용자가 부딪힘
  
  rustc bug tracker의 NLL 관련 이슈 중 약 30%가 Polonius로 해결 가능 추정
```

---

## 🤔 트레이드오프

```
Lexical lifetime의 선택 이유 (초기):
  ✅ 단순 — 구현이 간단, 빠른 컴파일
  ❌ 보수적 — 안전한 코드도 자주 거부

NLL의 트레이드오프:
  ✅ 정확 — false positive 대폭 감소
  ✅ 코드가 자연스러워짐 — 우회용 스코프, drop() 호출 등 불필요
  ❌ 약간 느린 컴파일
  ❌ 분석 코드가 훨씬 복잡 — rustc 내부의 큰 모듈
  
Polonius:
  ✅ 더 정확 — conditional return 같은 케이스도 풀림
  ✅ Datalog 기반 → 형식적으로 더 명확
  ❌ 더 느림 — 일부 케이스에서만 호출하는 게 현실적
  ❌ 아직 stable이 아님 — 표준 컴파일러에서 풀 power 사용 불가

언제 *수동 우회*가 여전히 필요한가:
  - Polonius도 안 풀리는 더 어려운 케이스
  - 같은 함수 안에 *복잡한 lifetime 관계*가 얽힌 경우
  → 보통 *함수 분리* 또는 *unsafe 사용* (Vec::split_at_mut 같은 표준 API)
  → 5장의 RefCell, Cell도 이런 케이스의 *런타임* 우회
```

---

## 📌 핵심 정리

```
Lexical → NLL → Polonius
  점진적 정밀화의 역사
  건전성은 *언제나 보장*, 정확도만 향상

Lexical 시대 (Rust 1.30 이전)
  빌림 = 변수 스코프 끝까지
  보수적 → 안전한 코드도 거부

NLL (Rust 1.31, 2018 edition)
  빌림 = *마지막 사용까지*
  MIR CFG 기반 liveness analysis
  통과시킨 패턴: index-then-push, branch-borrow, last-use-in-branch

Polonius (실험적)
  Datalog 기반 재구성
  conditional return 패턴 (get_or_insert) 해결 목표
  hybrid 전략: NLL 우선, 안 풀리면 Polonius

여전히 거부되는 패턴
  진짜 dangling, 진짜 data race (당연)
  get_or_insert 같은 *복잡한 조건부 borrow* — Polonius 대기 중
  self-referential struct (다음 문서)

우회 패턴
  entry API, 스코프 분리, 함수 분리
  RefCell (런타임 검사)
  unsafe + 표준 API (split_at_mut)

빌림 검사의 본질
  결국 *그래프 도달 가능성* 문제
  Liveness analysis + 충돌 검사
  Polonius는 이걸 *Datalog 평가* 문제로 환원

다음 문서 예고
  05 → NLL도 Polonius도 못 푸는 *self-referential* 케이스
       Pin이 등장한 이유와 async 상태머신과의 연결
```

---

## 🤔 생각해볼 문제

**Q1.** NLL은 "빌림의 마지막 사용 지점까지만 살아있다"고 본다. 그런데 *마지막 사용이 분기에 따라 달라지는* 경우 — 예를 들어 `if a { use(r) } else { /* no use */ }` — NLL은 어떻게 결정하는가? "두 분기 다 살아있다"인가 "한쪽만 살아있다"인가?

**Q2.** Polonius가 풀려는 `get_or_insert` 패턴은 사실 *논리적으로* 안전하다(if 안의 return으로 빠지면 그 뒤 코드는 실행 안 됨). 그러면 왜 NLL이 풀지 못하는가? NLL의 분석 모델로 *원리적인 한계*를 설명해 보라.

**Q3.** 빌림 검사가 더 정밀해지면(NLL → Polonius → 더 정밀한 것) *언어 사용성*은 올라가지만, *학습 비용*과 *컴파일러 복잡도*도 올라간다. Rust 팀이 "여기까지만 정밀하게 하고 나머지는 우회하자"고 결정해야 하는 *원칙*이 있다면 무엇이라고 생각하는가? RefCell이나 Rc/Arc 같은 *런타임 우회*가 이미 존재하는데 컴파일러를 더 똑똑하게 만드는 것의 ROI는?

> 💡 **해설**
>
> **Q1.** NLL은 *MIR CFG 상의 liveness analysis*를 한다. 정의: "위치 P에서 빌림 b가 살아있다 ⟺ P에서 b의 다음 사용에 도달하는 경로가 *적어도 하나* 존재한다". 분기 예시 `if a { use(r) } else { ... }`에서, if 시작 시점에서 봤을 때 r의 다음 사용은 *if 안에 있다* — 따라서 if 시작 시점부터 use(r)까지의 경로 위 위치들에서 r은 살아있다. else 분기에는 *r의 다음 사용에 도달하는 경로가 없다*(r은 거기서 안 쓰임) — 따라서 else 분기 위치들에서 r은 죽었다. 결론: "한쪽만 살아있다". 이게 NLL이 분기별로 *서로 다른 빌림 상태*를 추적할 수 있는 핵심이고, 분기 안에 있는 가변 빌림이 통과되는 이유다. 단, 분기를 합친 *이후* 시점에서는 두 경로의 liveness를 합집합으로 본다 — 한 경로라도 살아있으면 살아있다.
>
> **Q2.** NLL의 region 분석은 *함수 단위*로 한다 — 각 빌림이 함수의 어느 위치에서 살아있는지 위치 집합으로 추적. 그런데 `get_or_insert`의 if 안에 있는 `return v`는 *함수를 빠져나간다* — 즉 함수 안에서는 빌림이 죽지 않은 채 *밖으로 escape*한다. NLL은 "빌림이 함수 어느 위치까지 살아있나"를 본다 → if 분기에서 return으로 빠진 빌림은 *그 return까지* 살아있다고 보고, *fallthrough 경로*(else 또는 if 뒤)에서도 *같은 빌림이 살아있을 수 있다*고 보수적으로 판정 — 왜냐하면 NLL은 "이 빌림이 *어느 경로로* 살아있는지"를 분기 정보와 분리해서 표현할 표현력이 없기 때문. Polonius는 *Datalog의 derivation*으로 "이 경로로만 살아있음"을 정확히 표현 — `loan_live_at(L, P)`을 경로별로 derive. 한계의 본질: *region 기반 분석*은 "어디서 살아있나"만 표현하지 "어떤 경로로 살아있나"를 분리 못한다. Datalog는 사실(facts)과 규칙(rules)으로 더 세밀한 경로별 추론을 한다.
>
> **Q3.** Rust 팀의 실질적 원칙은 두 가지로 보인다. (1) *건전성 유지 비용이 폭증하지 않는 한* 더 정밀하게 — false positive는 사용자 경험을 해치는 *진짜 비용*이고, Rust 라이프타임의 학습 곡선이 가팔라지는 주요 원인. (2) *원리적으로 안전한 패턴*만 풀기 — 런타임 검사가 필요한 케이스(RefCell, Rc)는 *명시적으로 그 비용을 받아들이게* 하는 게 옳다(zero-cost 정체성). 컴파일러 복잡도가 폭증하는 케이스는 차라리 우회 패턴을 권장. *ROI 측면*: NLL은 매우 높은 ROI — *수백만 사용자*에게 코드가 더 자연스러워지고, rustc 코드 자체도 깔끔해짐. Polonius는 그보다 낮은 ROI — 풀리는 패턴이 좁고, entry API 같은 우회가 이미 잘 알려져 있음. 그래서 Polonius는 *완벽한 형식화*가 stable 도입의 전제 — 코드 변경이 큰 만큼 신중. *런타임 우회 vs 컴파일러 똑똑하게*의 답: 컴파일러 똑똑하게 하는 게 *항상 더 좋다*(런타임 비용 0), 단 *복잡도가 폭증하지 않는 한*. 폭증하면 런타임 우회가 *건강한 디자인 압박*으로 작용 — 사용자가 진짜 필요한 부분만 동적 검사를 선택하게 한다.

---

<div align="center">

**[⬅️ 이전: 구조체와 라이프타임](./03-struct-lifetimes.md)** | **[다음: 어려운 케이스 ➡️](./05-self-referential-and-pin.md)**

</div>

---

tags:

- secure-software-engineering
- formal-verification
- model-checking
- Kripke-structure
- LTL
- temporal-logic
- CEGAR
- abstraction

---

# Formal Verification — Software Model Checking

## Tổng quan

Bài giảng tuần 10 chuyển sang **Formal Verification** — phương pháp dùng toán học để **chứng minh** tính đúng đắn của chương trình, thay vì chỉ test các inputs cụ thể. Software Model Checking tiếp cận bài toán theo cách: (1) **Model hóa** chương trình dưới dạng Kripke Structure — một đồ thị trạng thái hữu hạn; (2) **Biểu diễn property** cần verify bằng Temporal Logic (LTL/CTL); (3) **Tự động kiểm tra** xem model có thỏa mãn property không. Thách thức lớn nhất là **state space explosion** — số states bùng nổ theo exponential. CEGAR (CounterExample Guided Abstraction Refinement) là kỹ thuật đột phá giải quyết vấn đề này, kết hợp abstraction và symbolic execution để làm cho model checking thực tế trong công nghiệp.

---

## Phần I: Formal Verification — Bức tranh tổng thể

### Formal Verification là gì?

Formal verification là nhóm kỹ thuật dùng **toán học và logic** để chứng minh hay bác bỏ tính đúng đắn của một hệ thống với respect to a formal specification.

**Ba kỹ thuật chính (trong môn học này):**

|Kỹ thuật|Tuần|Phương pháp|
|---|---|---|
|**Software Model Checking**|10|Enumerate states, check temporal properties|
|**Theorem Proving**|11|Hoare Logic, pre/postcondition|
|**Symbolic Execution**|9|Execute với symbolic values (đặc biệt là khi duyệt mọi path)|

### Model Checking vs Testing — Sự khác biệt cốt lõi

||Testing|Model Checking|
|---|---|---|
|**Inputs**|Một số concrete inputs cụ thể|**Tất cả** states có thể|
|**Kết quả**|"Không tìm thấy bug với inputs đã test"|**Chứng minh** property đúng hoặc đưa counterexample|
|**Counterexample**|Test case fail|Concrete path vi phạm property|
|**Hạn chế**|False negatives|State explosion|

---

## Phần II: Kripke Structure — Model hóa chương trình

### Định nghĩa

Trong software model checking, một chương trình được xem như một **Kripke Structure** — một mô hình toán học mô tả các trạng thái và chuyển tiếp có thể của hệ thống.

> **Kripke Structure** là một tuple `(S, R, L, I)` trong đó:
> 
> - `S`: tập hữu hạn các **states** (trạng thái)
> - `R ⊆ S × S`: quan hệ **transition** giữa các states (mỗi state phải có ít nhất một successor)
> - `I ⊆ S`: tập **initial states** (phải non-empty)
> - `L: S → 2^AP`: hàm **labeling** — gán cho mỗi state tập các atomic propositions đúng tại state đó

### Từ Program sang Kripke Structure

```
Program:                 Kripke Structure:
L0: x = 0;               States S = {(L0,x=?), (L1,x=0), (L2,x=0..n-1), ...}
L1: while (x < n) {      Transitions R: theo control flow của program
L2:   x++;               Labels L: atomic propositions đúng tại mỗi state
L3: }                    Initial state I: {state tại L0, trước khi chạy}
L4: if (x < 0) {
L5:   error();
L6: }
```

> [!warning] State explosion ngay từ ví dụ đơn giản Chương trình trên với biến `x` kiểu int 32-bit đã có **2^32 × số locations** states. Đây là lý do tại sao cần abstraction — không thể enumerate hết states cụ thể.

### Execution Paths trong Kripke Structure

Một **path** trong Kripke Structure là một chuỗi states vô hạn `s0, s1, s2, ...` sao cho:

- `s0 ∈ I` (xuất phát từ initial state)
- `(si, si+1) ∈ R` với mọi i ≥ 0 (mỗi bước là một valid transition)

Model checking xem xét **tất cả paths** — đây là điều phân biệt nó với testing.

---

## Phần III: Temporal Logic — Biểu diễn Properties

### Tại sao cần Temporal Logic?

Cần một ngôn ngữ **succinct và precise** để diễn tả các properties liên quan đến **thứ tự thời gian** của events trong chương trình. Propositional logic thông thường không đủ vì nó không nói được về "điều gì xảy ra sau", "điều gì cuối cùng sẽ xảy ra"...

> **Lịch sử:** Amir Pnueli nhận **Turing Award năm 1996** cho việc giới thiệu temporal logic vào computer science.

### Linear Temporal Logic (LTL)

LTL xem mỗi program execution là một **infinite sequence of states** (linear trace). LTL reasoning about complete traces.

**Syntax của LTL:**

|Operator|Ký hiệu|Ý nghĩa|
|---|---|---|
|**Next**|`X p`|`p` đúng ở bước tiếp theo|
|**Eventually**|`F p`|`p` đúng **tại một thời điểm nào đó** trong tương lai|
|**Always**|`G p`|`p` đúng **ở mọi thời điểm** từ bây giờ trở đi|
|**Until**|`p U q`|`p` đúng **cho đến khi** `q` đúng|
|**Negation**|`¬p`|Phủ định của `p`|
|**Conjunction**|`p ∧ q`|`p` và `q` cùng đúng|
|**Disjunction**|`p ∨ q`|`p` hoặc `q` đúng|

> **Property holds in a model** nếu nó đúng trên **mọi path** xuất phát từ initial state.

### Các properties LTL quan trọng trong security

**Safety properties** — "điều xấu không bao giờ xảy ra":

```
G ¬error                  // Không bao giờ có lỗi
G ¬(freed ∧ use_after)    // Không bao giờ dùng pointer đã freed
G (request → G ¬grant)    // Nếu request, không bao giờ grant (nonsense — ví dụ về G)
```

**Liveness properties** — "điều tốt cuối cùng sẽ xảy ra":

```
GF progress               // Luôn luôn cuối cùng có progress (không có starvation)
F goal                    // Cuối cùng đạt được goal
```

**Combined properties:**

```
G (request → F grant)     // Mọi request cuối cùng đều được grant (no starvation)
p U q                     // p đúng cho đến khi q đúng
```

### Các công thức LTL hữu ích cần nhớ

```
!(p && q)  ≡  (!p) || (!q)          (De Morgan)
(p => q)   ≡  !p || q               (Implication)
(p => q)   ≡  (!q => !p)            (Contrapositive)
F p        ≡  !G(!p)                (Eventually = không phải Always not)
True U p   ≡  F p                   (Until with True = Eventually)
!!F p      ≡  F p                   (Double negation)
!!G p      ≡  G p
!(G p)     ≡  F (!p)                (Negate G p)
!(F p)     ≡  G (!p)                (Negate F p)
!(G F p)   ≡  F G (!p)              (Negate GF p)
```

### Computation Tree Logic (CTL) — Ngoài phạm vi

CTL là **branching-time logic** — thay vì reasoning về linear traces, nó reason về **cây tất cả computations**. CTL có cả universal (A: mọi path) và existential (E: tồn tại một path) quantifiers:

- `AG p`: Trên mọi path, p luôn đúng
- `EF p`: Tồn tại một path, p cuối cùng đúng
- `AF p`: Trên mọi path, p cuối cùng đúng
- `EG p`: Tồn tại một path, p luôn đúng

> CTL được đánh dấu là **ngoài phạm vi (out of scope)** trong slide, nhưng tốt để biết sự tồn tại của nó.

---

## Phần IV: LTL Model Checking — Thuật toán

### Phương pháp tổng quát

**Cách tiếp cận bằng negation:** Để kiểm tra xem `M ⊨ φ` (model M thỏa mãn property φ):

1. **Negate property**: Tính `¬φ`
2. **Tìm path thỏa mãn `¬φ`**: Nếu tìm được → counterexample, M **không** thỏa mãn φ
3. **Nếu không tìm được**: M thỏa mãn φ

### Verify `G p` (Always p)

**Ý nghĩa:** `p` đúng ở **mọi** state trên mọi path.

**Negation:** `¬(G p) = F(¬p)` — tồn tại một state không thỏa `p`.

**Counterexample:** Một **finite path** từ initial state kết thúc tại một state không thỏa `p`.

**Thuật toán:** BFS/DFS qua tất cả states, kiểm tra xem có state nào labeled với `¬p` không.

> [!example] Verify `G ¬(freed ∧ use_after_free)` Negate: `F(freed ∧ use_after_free)` — tìm một path đạt đến state có cả `freed=true` và pointer được dùng. Algorithm: BFS tìm state nào có cả hai label đó. Nếu tìm được → counterexample (path đến state đó). Nếu không → property holds.

### Verify `GF p` (Always Eventually p — no starvation)

**Ý nghĩa:** Trên mọi path, `p` xảy ra **vô hạn lần**. Dùng để verify **no starvation**, **liveness**.

**Negation:** `¬(GF p) = FG(¬p)` — tồn tại một path cuối cùng vào một loop mà `p` không bao giờ đúng.

**Counterexample:** Một path dẫn đến một **loop** trong đó `p` không được labeled ở **bất kỳ state nào** trong loop.

**Thuật toán:** Dùng **Nested DFS** để tìm strongly connected component (SCC) mà không có state nào thỏa `p`.

### Verify `F p` (Eventually p)

**Negation:** `¬(F p) = G(¬p)` — `p` không bao giờ xảy ra.

**Counterexample:** Một path (có thể là infinite loop) trong đó `p` không bao giờ đúng.

### Quy trình verify tổng quát

```
1. Negate property: ¬φ
2. Check over all paths from initial states whether ¬φ is true
3. If at least one path satisfies ¬φ → counterexample found, M ⊭ φ
4. Otherwise → M ⊨ φ
```

---

## Phần V: State Space Explosion — Thách thức lớn nhất

### Vấn đề cốt lõi

> **"The state space explosion problem is arguably the biggest and only challenge of software model checking."**

Với chương trình có:

- `n` variables mỗi variable kiểu int 32-bit → `2^(32n)` states
- `k` threads mỗi thread có `m` states → `m^k` interleaved states
- Loop không bị chặn → vô hạn states

**Ngay cả chương trình đơn giản** cũng có hàng tỷ states — không thể enumerate hết.

### Giải pháp: Abstraction

> **Abstraction:** Quá trình **đơn giản hóa hệ thống** bằng cách loại bỏ các chi tiết không liên quan đến property đang phân tích.

Mục tiêu: Tạo ra một **abstract model** nhỏ hơn nhiều so với concrete model, nhưng vẫn đủ để verify property quan tâm.

### Các kỹ thuật Abstraction

**1. Predicate-based Abstraction:** Identify các predicates (biểu thức boolean) trên state variables liên quan đến property. Map mỗi concrete state → tập predicates đúng tại state đó.

**2. Bisimulation:** Gộp các states có **behavior tương đương** theo property quan tâm.

**3. Partial Order Reduction:** Loại bỏ các transitions dư thừa bằng cách exploit cấu trúc của state space.

**4. Symbolic Abstraction:** Dùng symbolic representations thay vì enumerate concrete states.

> [!warning] Abstraction có thể mất properties Các kỹ thuật abstraction này có thể verify một số properties hiệu quả, nhưng **không phải mọi property đều được preserve**. Cần chọn đúng kỹ thuật cho đúng loại property.

---

## Phần VI: CEGAR — Kỹ thuật đột phá

### CEGAR là gì?

> **CEGAR = CounterExample Guided Abstraction Refinement** — Kỹ thuật **làm cho software model checking trở nên thực tế** trong công nghiệp. — Được implement trong **SLAM project** tại Microsoft (verify Windows device drivers).

### Vòng lặp CEGAR

```
┌─────────────────────────────────┐
│   Construct initial abstraction  │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│   Model-check the abstraction   │◄──────────────┐
└──────────────┬──────────────────┘               │
               ↓                                  │
    ┌──────────┴──────────┐                       │
    │ Counterexample found?│                       │
    └──────────┬──────────┘                       │
    YES        │          NO                       │
    ↓          ↓                                   │
┌───────┐  ┌────────────────────────┐              │
│ Check │  │ Report "system verified"│              │
│ spur- │  └────────────────────────┘              │
│ ious? │                                          │
└───┬───┘                                          │
    │                                              │
    ├── NOT spurious ──→ Report real counterexample│
    │                                              │
    └── IS spurious ──→ Refine abstraction ────────┘
```

### Bước 1: Khởi tạo abstraction ban đầu

**High-level abstraction (Bisimulation):** Gộp hai states chỉ khi:

- Chúng ở cùng control location (cùng program counter)
- Chúng có cùng truth value cho **tất cả atomic propositions trong property**

**Low-level (Predicate Abstraction):** Dùng predicate abstraction với initial set of predicates chỉ chứa atomic propositions trong property.

> [!example] Khởi tạo abstraction cho double-free property
> 
> ```c
> // Program:
> 1. do {
> 2.   free(p);
> 3.   old=new;
> 4.   if (new < n) {
> 5.     p = malloc(...);
> 6.     new++;
> 7.   }
> 8. } while (new != old)
> 
> // Property: G !(pc=2 && freed=true)
> // Atomic propositions: {pc=2, freed}
> // Predicate abstraction: Abstract state = (pc, freed) — bỏ qua giá trị cụ thể của new, old, n
> ```
> 
> Initial states: `freed = false; pc = 1`

### Bước 2: Model-check trên abstraction

Với abstract model (nhỏ hơn nhiều), chạy LTL model checker. Kết quả có thể:

- **Không tìm được counterexample** → Property verified! (Sound because abstraction is an overapproximation)
- **Tìm được counterexample** → Có thể là real bug, hoặc là **spurious** (false positive do abstraction quá thô)

### Bước 3: Kiểm tra Spuriousness

Khi có counterexample (một path trong abstract model), cần kiểm tra xem path đó có **feasible** trong concrete program không.

**Cách kiểm tra:** Dùng **Symbolic Execution** trên path của counterexample!

> [!example] Spuriousness Checking — Double-free example **Abstract counterexample path:** `1f, 2f, 3t, 4t, 8t, 2t` (Chú thích: `1f` = ở node 1, lấy nhánh false; `4t` = ở node 4, lấy nhánh true; `2t` = loop quay lại node 2, thấy freed=true → vi phạm property?)
> 
> **Apply symbolic execution** lên concrete path:
> 
> ```
> freed = false &&          // Trước khi free lần 1
> freed1 = true &&          // Sau khi free lần 1 (line 2)
> old1 = new1 &&            // line 3: old = new
> new2 = new1 && new2 >= n && // line 4: điều kiện false → không vào if
> new3 = new2 && old2 = old1 && new3 != old2  // line 8: while condition
> ```
> 
> **Câu hỏi:** `old1 = new1` VÀ `new3 != old2` (tức `new != old`) có thỏa mãn cùng lúc không?
> 
> Vì `new` không tăng (không vào if), `new3 = new2 = new1`. Và `old2 = old1 = new1`. → `new3 = new1 = old1 = old2` → `new3 = old2` → **mâu thuẫn** với `new3 != old2`!
> 
> **Kết luận: Path KHÔNG feasible → Counterexample là SPURIOUS!**

### Bước 4: Abstraction Refinement

Nếu counterexample là spurious, abstraction **quá thô** — đã bỏ đi thông tin quan trọng.

**Cần tìm predicat** nắm bắt thông tin bị mất đó.

**Kỹ thuật: Interpolation**

Cho spurious counterexample có path condition không thỏa mãn: `A ∧ B = UNSAT`, chia thành:

- **A** = phần đầu của path condition: `freed=false && freed1=true && old1=new`
- **B** = phần còn lại: `new >= n && new != old1`

**Interpolant** là formula `I` sao cho:

1. `A ⊨ I` (A implies I)
2. `I ∧ B = UNSAT` (I contradicts B)
3. `I` chỉ dùng variables chung của A và B

Trong ví dụ: Interpolant = `old1 = new`

**Ý nghĩa:** Predicat `old = new` chính là thông tin quan trọng bị abstraction bỏ qua. Thêm nó vào abstraction để refine.

### Bước 5: Re-abstraction với Predicate mới

```c
// Original program:                    // After adding predicate "oEn" (old Equals New):
1. do {                                 freed = false; oEn = *;
2.   free(p);                           1. do {
3.   old=new;                           2.   freed = true;
4.   if (new < n) {                     3.   oEn = true;         // old = new sau L3
5.     p = malloc(...);                 4.   if (*) {            // Abstracted condition
6.     new++;                           5.     freed = false;
7.   }                                  6.     if(oEn) {oEn=false} else {oEn=*;}
8. } while (new != old)                 7.   }
                                        8. } while (!oEn)        // Thêm thông tin old==new
```

Với abstraction mới này, model checker có thể phân biệt được path spurious vs real → không tạo ra spurious counterexample nữa.

---

## Phần VII: Kết nối với Symbolic Execution (tuần 9)

Có một kết nối sâu sắc giữa tuần 9 và tuần 10:

**Spuriousness Checking trong CEGAR dùng chính kỹ thuật Symbolic Execution!**

Khi model checker tìm được counterexample path trên abstract model, CEGAR dùng symbolic execution để check feasibility của path đó trên concrete program — chính xác là **directed symbolic execution** đã học tuần 9.

Nếu path infeasible (UNSAT) → spurious. Interpolant được trích xuất từ UNSAT proof → dùng làm predicate mới cho refinement.

---

## Phần VIII: Pros/Cons của Software Model Checking

|Ưu điểm|Nhược điểm|
|---|---|
|**Đầy đủ (sound):** Nếu không tìm thấy counterexample → **đảm bảo** property holds|**State space explosion:** Số states tăng exponential|
|**Counterexample cụ thể:** Khi fail, cung cấp exact path vi phạm|**Chỉ cho finite-state systems:** Cần abstraction cho programs thực tế|
|**Tự động hoàn toàn** với model checker tool|**Abstraction có thể tạo false positives** (spurious counterexamples)|
|Verify **temporal properties** phức tạp (liveness, safety)|**Khó áp dụng** cho systems với complex data (strings, arrays, pointers)|
|Đã thành công trong **hardware verification** và **protocol verification**|Chưa fully scalable cho large software|

---

## Tóm tắt & Takeaways

- **Kripke Structure** `(S, R, L, I)` là cách model hóa program: states, transitions, labels (atomic propositions), initial states. Mọi state phải có ít nhất một successor.
- **LTL operators:** `G` (always), `F` (eventually), `X` (next), `U` (until). Property holds nếu đúng trên mọi path từ initial state.
- **Verify bằng negation:** Negate property → tìm path thỏa negation → nếu tìm được = counterexample; nếu không = verified.
    - `G p`: counterexample là finite path đến state thỏa `¬p`
    - `GF p`: counterexample là path dẫn đến loop không có state nào thỏa `p`
- **State explosion** là thách thức lớn nhất. Giải pháp: abstraction — đơn giản hóa model bằng cách bỏ thông tin không liên quan đến property.
- ==**CEGAR loop:** (1) Abstract → (2) Model-check → (3) Nếu counterexample: check spuriousness bằng symbolic execution → (4) Nếu spurious: dùng interpolation tìm predicate mới → (5) Refine abstraction → quay lại (2).==
- **Interpolant** là formula trung gian được suy ra từ UNSAT proof của spurious counterexample — nắm bắt chính xác thông tin mà abstraction đã bỏ qua.
- **SLAM** (Microsoft) implement CEGAR để verify Windows device drivers — ứng dụng công nghiệp thực tế.

## Liên kết kiến thức

- [[Symbolic Execution — Tuần 9]]
- [[Theorem Proving và Hoare Logic — Tuần 11]]
- [[SAT Solving và DPLL — Tuần 9]]
- [[Abstract Interpretation — Tuần 6]]
- [[Static Analysis — Tuần 6]]
- [[Race Conditions và Concurrency — Tuần 5]]
- [[LTL Model Checking Tools — SPIN, NuSMV]]
- [[SLAM Project Microsoft]]
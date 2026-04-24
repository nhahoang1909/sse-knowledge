---

tags:

- secure-software-engineering
- symbolic-execution
- concolic-testing
- SAT-solving
- SMT-solver
- DPLL
- white-box-fuzzing

---

# Symbolic Execution

## Tổng quan

Bài giảng tuần 9 giới thiệu **Symbolic Execution** — kỹ thuật testing mạnh nhất và tinh vi nhất trong môn học, đứng ở giao điểm giữa testing và formal verification. Thay vì chạy chương trình với _concrete values_ (1, 2, "hello"...), symbolic execution chạy với _symbolic variables_ (A, B...) để suy luận về **tất cả inputs có thể cùng lúc** dọc theo một execution path. Kết quả: nếu một path dẫn đến lỗi, SMT solver tự động tạo ra **concrete test case** chứng minh lỗi đó. Bài giảng bao gồm nền tảng (SAT/SMT/QBF), cơ chế symbolic execution, directed symbolic execution, các giới hạn thực tế, và concolic testing — chiến lược kết hợp tối ưu giữa random testing và symbolic execution.

---

## Phần I: Nền tảng — Constraint Solving

### Tại sao cần Constraint Solving?

Symbolic execution sinh ra **path conditions** — các logical formulas mô tả điều kiện để chương trình đi theo một path cụ thể. Để biết path đó có thể xảy ra hay không (feasible hay infeasible), cần **tự động giải** những formulas này. Đây là bài toán constraint solving.

---

### SAT — Boolean Satisfiability

**SAT problem:** Cho một Boolean formula, xác định xem có tồn tại một assignment cho các biến Boolean làm formula đó đúng (satisfiable) hay không.

> [!example] Ví dụ SAT Formula: `(a ∨ b) ∧ (¬a ∨ ¬c)` → **Satisfiable**: gán `a = true, b = true, c = false` → `(T∨T) ∧ (F∨T)` = `T ∧ T` = `T` ✓

**Tầm quan trọng của SAT:**

- Là một trong những bài toán quan trọng nhất trong computer science
- **NP-complete** (Cook-Levin Theorem, 1971) — không có thuật toán polynomial-time đã biết
- Tương đương với bài toán nổi tiếng P=NP?

**Lịch sử và tiến bộ:**

- 1960: Thuật toán **DPLL** (Davis–Putnam–Logemann–Loveland) — complete, backtracking search
- 1971: SAT được chứng minh NP-complete
- Thập niên 1990s: Breakthrough — SAT solvers hiện đại xử lý được **hàng triệu biến Boolean**
- Ứng dụng: Circuit verification, AI planning, Rubik's Cube solving...

> [!example] Ứng dụng SAT: Giải Rubik's Cube Encode 6 màu bằng 3 biến Boolean; 6 biến cho mỗi ô nhỏ; define functions T(X,Y) biểu diễn các nước đi → bài toán trở thành: `Init(X0) && T(X0,X1) && T(X1,X2) && ... && T(X17,X18) && Goal(X18)` SAT solver tìm assignment thỏa mãn → chuỗi nước đi giải Rubik!

#### Thuật toán DPLL

DPLL là thuật toán backtracking-based để giải SAT, dùng hai kỹ thuật chính:

**Unit Propagation:** Nếu một clause chỉ còn một literal chưa assign, literal đó **bắt buộc phải true** để clause thỏa mãn.

**Pure Literal Elimination:** Nếu một biến chỉ xuất hiện với một polarization (chỉ dương hoặc chỉ âm) trong tất cả clauses, gán giá trị để literals đó true → xóa tất cả clauses chứa nó.

> [!example] DPLL: Meeting Scheduling **Bài toán:** Tìm ngày họp (Mon–Fri) thỏa mãn:
> 
> - John: chỉ W, Th, hoặc F → `{W ∨ Th ∨ F}`
> - Catherine: không W → `{¬W}`
> - Anne: không M → `{¬M}`
> - Peter: không T, không F → `{¬T}`, `{¬F}`
> 
> **DPLL trace:**
> 
> 1. Unit `{¬W}` → W = false → lọc W khỏi các clause → còn `{Th,F}, {¬M}, {¬T}, {¬F}, {M,T,Th,F}`
> 2. Unit `{¬M}` → M = false → còn `{Th,F}, {¬T}, {¬F}, {T,Th,F}`
> 3. Unit `{¬T}` → T = false → còn `{Th,F}, {¬F}, {Th,F}`
> 4. Unit `{¬F}` → F = false → còn `{Th}, {Th}`
> 5. Unit `{Th}` → Th = true → tất cả clauses được thỏa mãn → **SAT**
> 
> **Kết quả:** Cuộc họp diễn ra vào **Thứ Năm (Thursday)**.

---

### QBF — Quantified Boolean Formula

**QBF** mở rộng SAT bằng cách thêm **quantifiers** (∀ và ∃):

- **SAT:** Có tồn tại b1, b2, b3 sao cho formula không có quantifier thỏa mãn không?
- **QBF:** Formula có cả `∀` và `∃` — ví dụ `∀p ∀q ∃r (p∨q∨r) ∧ (¬p∨¬q∨¬r)`

**Ứng dụng trực quan của QBF:** _"Có tồn tại một cách chơi sao cho tôi thắng với mọi nước đi có thể của đối thủ?"_ — đây chính là game verification, model checking.

---

### SMT — Satisfiability Modulo Theories

**SMT** là sự mở rộng của SAT với các **mathematical theories**:

- Lý thuyết số nguyên (integer arithmetic)
- Lý thuyết số thực (real numbers)
- Data structures (lists, arrays)
- Bit vectors, strings...

**Z3** là SMT solver phổ biến nhất (Microsoft Research), được dùng trong hầu hết các symbolic execution tools.

> [!example] Ví dụ SMT (Difference Logic) **Câu hỏi:** Có tồn tại assignment cho integer x và y sao cho `x-y < 20` AND `x-y > 4`? → **SAT**: x = 10, y = 0 → x-y = 10, thỏa mãn cả hai điều kiện.
> 
> **Linear Arithmetic:** Có tồn tại integer x, y, z sao cho `3x+2y >= 5z` AND `5z = 2x`? → Cần SMT solver với lý thuyết linear arithmetic để giải.

---

## Phần II: Symbolic Execution — Cơ chế

### Key Idea

> **"Rather than executing a program with concrete input values, execute it with symbolic variables representing the inputs. Check automatically whether there are corresponding concrete input values that make the program fail."**

**Tại sao symbolic execution mạnh?**

- **No false positives**: Khi tìm được bug, luôn sinh ra **concrete test case** chứng minh bug thật
- Tự động — không cần tester phải nghĩ ra test case thủ công
- Nhưng **không thể prove absence of errors** (trừ khi duyệt hết mọi path)

### Ba khái niệm cốt lõi

|Khái niệm|Định nghĩa|
|---|---|
|**Symbolic State**|Ánh xạ từng biến chương trình → symbolic expression (biểu thức theo symbolic inputs)|
|**Path Condition (PC)**|Logical formula trên symbolic inputs, encode tất cả branch decisions đã thực hiện dọc path đang khám phá|
|**Execution Tree**|Cây biểu diễn tất cả paths có thể — một số là **feasible** (SAT), một số là **infeasible** (UNSAT)|

### Ví dụ step-by-step: Hàm swap có lỗi

```python
def f(x, y):
    if (x > y):       # Branch: x > y ?
        x = x + y     # L3
        y = x - y     # L4
        x = x - y     # L5
    if (x - y > 0):   # Branch: x - y > 0?
        assert false  # L7: BUG TARGET
    return (x, y)
```

**Symbolic State ban đầ:** `x ↦ A, y ↦ B` (A, B là symbolic variables)

**Execution Tree:**

```
            [x↦A, y↦B]
           /            \
       A > B            A ≤ B
          ↓                ↓
   x ↦ A+B, y ↦ B    [x↦A, y↦B]
          ↓                ↓
   x ↦ A+B, y ↦ A    FEASIBLE (PC: A ≤ B)
          ↓
    x ↦ B, y ↦ A
       /         \
   B-A > 0      B-A ≤ 0
      ↓              ↓
  UNFEASIBLE    FEASIBLE
  (vì PC: A>B  (PC: A>B ∧ B-A≤0)
   ∧ B-A>0
   không thỏa)
```

**Trace nhánh `A > B`:**

|Dòng|Biến|Symbolic State|Path Condition|
|---|---|---|---|
|Entry|x,y|`x↦A, y↦B`|`true`|
|L2: `x>y` true|—|—|`A > B`|
|L3: `x=x+y`|x|`x↦A+B, y↦B`|`A > B`|
|L4: `y=x-y`|y|`x↦A+B, y↦(A+B)-B=A`|`A > B`|
|L5: `x=x-y`|x|`x↦(A+B)-A=B, y↦A`|`A > B`|
|L6: `x-y>0`?|—|`x-y = B-A`|—|
|Nhánh true|—|—|`A > B ∧ B-A > 0`|

**Kiểm tra feasibility của nhánh đến `assert false`:**

Path condition: `A > B ∧ B - A > 0` → SMT solver: `A > B` và `B > A` **mâu thuẫn** → **UNSATISFIABLE** → **infeasible path** → lỗi không thể xảy ra!

**Nhánh `A ≤ B`:** Path condition `A ≤ B` → feasible.

---

### Từ Path Condition sang Constraint

Để kiểm tra path dẫn đến bug (`assert false` ở dòng 7), cần solve:

```
x1 > y1 &&
x2=x1 && y2=y1 && x3=x2+y2 &&
x4=x3 && y3=y2 && y4=x4-y3 &&
x5=x4 && y5=y4 && x6=x5-y5 &&
x7=x6 && y6=y5 && x7-y6>0
```

SMT solver kết luận: **UNSATISFIABLE** → không thể xảy ra lỗi trên path này → đây là **proof of correctness** cho path đó!

---

## Phần III: Directed Symbolic Execution

### Mục đích

Thay vì khám phá toàn bộ execution tree (tốn kém), **Directed Symbolic Execution** tập trung vào các **target states** cụ thể (ví dụ: các điểm assertion, error states).

### Thuật toán

```
Determine set P of all paths which lead to a testing target;
For each path w in P:
    Construct path condition Con for w;
    Check whether Con is SAT using SMT solver;
    if SAT:
        Construct concrete test case from SMT output;
        Report error with test case;
```

> [!note] Hai chiều của bài toán
> 
> - **Targets must NEVER be reached** (bug finding): nếu path condition SAT → tìm được concrete input gây lỗi
> - **Targets MUST be reached** (completeness checking, ví dụ no starvation): nếu path condition UNSAT → target không thể reached → potential bug

### Ví dụ: Directed Symbolic Execution trên SAT solver

```
Program: Tìm xem assert(x+y+z != 3) có thể vi phạm không?
Symbolic inputs: a → α, b → β, c → γ
Initial state: x=0, y=0, z=0
```

Khám phá 4 paths, chỉ Path 4 (`¬α ∧ β ∧ γ`) cho `x=0, y=1, z=2` → sum = 3 → **SAT** → concrete test case: `a=false, b=true, c=true`.

---

## Phần IV: Giới hạn thực tế

### Vấn đề 1: Path Explosion (số paths bùng nổ)

**Mỗi branch nhân đôi số paths:**

```java
if (input() == true) { x += 1; }  // 2 paths
if (input() == true) { x += 2; }  // 4 paths
if (input() == true) { x += 4; }  // 8 paths
// assert(x <= 7);
```

Với `n` independent branches → **2^n paths**. Trong thực tế, 1000 branches = 2^1000 paths — không thể enumerate hết.

**Loops càng nghiêm trọng hơn:**

```java
int x = input();
while (x > 0) { x++; }
assert(x < Integer.MAX_VALUE);
```

Mỗi iteration tạo một path mới → **vô hạn paths**. Giải pháp thực tế: giới hạn số iterations, hoặc dùng loop invariant.

### Vấn đề 2: Incompleteness — SMT Solver không phải "magic"

Các SMT solver hiện tại hỗ trợ: linear integer arithmetic, bit vectors, strings... nhưng **không scalable cho mọi theory**. Ví dụ:

```java
public static void func(int x, int y, int z) {
    if (5*x^6 + 7*x^4 == 78*y^2*x + z) {
        assert(false); // Có thể vi phạm không?
    }
}
```

Đây là **non-linear polynomial arithmetic** — SMT solvers hiện tại rất khó giải hiệu quả → symbolic execution bị hạn chế.

### Vấn đề 3-5: Các thách thức khác

|Vấn đề|Mô tả|
|---|---|
|**Heap modelling**|Symbolic data structures (linked lists, trees) với pointers động — rất phức tạp|
|**Environment modelling**|Native/system/library calls (ví dụ: `malloc`, file I/O) — khó symbolic|
|**Loops/Recursion**|Infinite execution trees — phải dùng heuristics để bound|

---

## Phần V: Concolic Testing — Kết hợp tối ưu

### Motivation: Điểm mạnh và yếu của mỗi kỹ thuật

||Random Testing|Symbolic Execution|
|---|---|---|
|**Điểm mạnh**|Cover **high-probability paths** với chi phí rẻ|Cover **low-probability paths** (không quan tâm xác suất)|
|**Điểm yếu**|Miss **low-probability paths** (ví dụ: `x == 19973`)|Chi phí **cao** (SMT solving); không scale với path explosion|

> [!example] Bài toán mà mỗi kỹ thuật thất bại **Random testing thất bại:** `if (x == 19973) { assert(false); }` — xác suất hit = 1/2^32 ≈ 0
> 
> **Symbolic execution thất bại:** `if (5x^6 + 7x^4 == 78y^2x + z) { assert(false); }` — SMT solver không giải được

### Concolic Testing = Concrete + Symbolic

> **"Concolic testing = concrete testing (fuzzing) + symbolic testing"** — Phát triển năm 2004/2005

**Tools thực tế:**

- **Microsoft SAGE** — applied **daily** tại Microsoft
- **KLEE** — open-source, widely used in research

### DART Algorithm — Cơ chế Concolic

```
Start with one concrete test case;
Repeat:
    Execute test case, observe path taken;
    Backtrack to LAST branching point with uncovered branch;
    Solve path condition for UNCOVERED branch → new test case;
Until all nodes are covered;
```

**Ví dụ DART trace:**

```
CFG có 8 nodes: 1,2,3,4,5,6,7,8
Branch conditions: x==y, (x*x)%10==9, x*y+3y-5x==15, (x%2!=1)&&(y%2!=1)
```

1. **Random test** `x=0, y=100` → visit nodes `{1,3,5,8}` (skip `x==y` và equality)
2. **Symbolic execution** trên path `1,3,5,6`: solve `(x≠y) ∧ ((x²)%10≠9) ∧ (xy+3y-5x=15)` → `x=0, y=5`
3. **Concrete run** `x=0, y=5` → visit `{1,3,5,6,7,8}`
4. Tiếp tục cho nodes còn lại...

### Optimal Strategy — Khi nào dùng gì?

**Cost model:**

- Random testing 1 test case: **cost = 1**
- Symbolic execution cho path với n edges: **cost = 10n**

**Decision rule:** So sánh `1/p` (expected cost random) với `10n` (cost symbolic):

|Loại branch|Xác suất `p`|Expected cost random|Quyết định|
|---|---|---|---|
|**Inequality** (`x > 0`, `x != y`)|≈ 0.5|`1/p ≈ 2`|**Random testing** (rẻ hơn)|
|**Equality chặt** (`x == 12345`)|≈ 1/2^32|`1/p ≈ 4×10^9`|**Symbolic execution**|
|**Non-linear** (`hash(x) == y`)|≈ 1/2^32|`1/p ≈ 4×10^9`|**Concolic** (substitute concrete value)|

> [!example] Optimal Strategy tính toán Giả sử cost random = 1, cost symbolic cho path n edges = 10n.
> 
> **Strategy 1 (always random):** Edge `<1,2>`: p=1/2^32 → cost ≈ 4×10^9. Edge `<1,3,5,6,7>`: p≈0 → ∞.
> 
> **Strategy 2 (always symbolic):** Symbolic `<1,2,3,4>`: 10×3=30. Symbolic `<1,3,5,6,7,8>`: 10×5=50. **Total = 80**
> 
> **Optimal Strategy (hybrid):** Symbolic cho `<1,2>`: 10×1=10. Symbolic cho `<1,3,5,6,7>`: 10×4=40. Random cho phần còn lại: ≈5. **Total ≈ 55** — thấp hơn strategy 2!

### Control-Flow Directed Strategy — Heuristic thực tế

Khi không biết xác suất của từng branch, dùng CFG để **guide** symbolic execution:

1. Gán **weight 1** cho mỗi branching edge, weight 0 cho các edge khác
2. BFS tính **minimum distance** từ mỗi branch đến targets
3. Ưu tiên áp dụng symbolic execution cho branch có **khoảng cách nhỏ nhất** đến target

---

## Phần VI: Lịch sử và Công cụ

### Lịch sử Symbolic Execution

- **1976:** Lori A. Clarke — "A system to generate test data and symbolically execute programs" (IEEE TSE)
- **1976:** James King — "Symbolic execution and program testing"
- **Thập niên 1980-2000:** Ít được chú ý — constraint solvers quá yếu
- **2004/2005:** Rebirth — DART, CUTE, EXE được phát triển
- **Từ 2005 đến nay:** Popularized nhờ:
    - SAT/SMT solvers cải thiện đột biến
    - Heuristics kiểm soát path explosion
    - Heap và environment modeling techniques

### Công cụ thực tế

|Tool|Organization|Đặc điểm|
|---|---|---|
|**Microsoft SAGE**|Microsoft|Applied daily, white-box fuzzing|
|**KLEE**|Stanford/LLVM|Open-source, LLVM bitcode|
|**Z3**|Microsoft Research|SMT solver, most widely used|
|**angr**|UCSB|Binary analysis framework|

---

## So sánh: Static Analysis vs Testing vs Symbolic Execution

||Static Analysis|Random Testing|Symbolic Execution|
|---|---|---|---|
|**Chạy chương trình?**|Không|Có|Có (với symbolic values)|
|**False positives**|Có (với sound analysis)|Không|Không|
|**False negatives**|Có (với approximate analysis)|Có|Có (incomplete nếu không duyệt hết)|
|**Prove absence**|Có thể (nếu sound)|Không|Có thể (nếu duyệt hết paths)|
|**Concrete test case**|Không|Có|Có (khi tìm được bug)|
|**Scale với lớn**|Medium|Tốt|Kém (path explosion)|

---

## Bài tập trong slide

### Exercise 1: Áp dụng DPLL

**Đề:** Áp dụng DPLL cho formula lên lịch họp (meeting scheduling problem).

> [!tip] Quy trình giải (1) Encode constraints thành CNF clauses; (2) Lặp lại unit propagation — tìm unit clause, gán giá trị, xóa clauses đã thỏa, xóa literal đối ngược; (3) Kết thúc khi clauses rỗng (SAT) hoặc có empty clause (UNSAT).

### Exercise 2: Directed Symbolic Execution

**Đề:** Áp dụng directed symbolic execution để tìm input vi phạm `assert(x+y+z != 3)`.

> [!tip] Quy trình giải (1) Gán symbolic inputs: `a→α, b→β, c→γ`; (2) Enumerate tất cả paths với path conditions; (3) Với mỗi path, solve `PC ∧ (x+y+z=3)` bằng SMT; (4) Path cho SAT → báo lỗi với concrete test case.

### Exercise 3: Optimal Concolic Strategy

**Đề:** Với cost random=1, cost symbolic cho path n edges = 10n, tìm optimal strategy.

> [!tip] Quy trình giải (1) Label mỗi edge với xác suất; (2) Tính expected cost random = 1/p cho từng path; (3) Tính cost symbolic = 10n; (4) So sánh hai cost, chọn min cho từng path; (5) Tính tổng expected cost của strategy.

---

## Tóm tắt & Takeaways

- **SAT** là bài toán NP-complete cơ bản. **DPLL** giải bằng backtracking + unit propagation. **SMT** mở rộng SAT với mathematical theories (arithmetic, arrays...). **Z3** là solver phổ biến nhất.
- **Symbolic Execution:** Thay concrete values bằng symbolic variables. Track (symbolic state, path condition) dọc execution. Dùng SMT solver check feasibility.
- **No false positives** — mọi bug được báo đều có concrete test case. Nhưng **không prove absence of bugs** trừ khi duyệt hết paths.
- **Path explosion** là thách thức lớn nhất: số paths là **2^n** với n branches. Loops tạo **vô hạn** paths.
- **SMT solver limitations:** Non-linear arithmetic, complex theories khó giải → **incompleteness**.
- ==**Concolic testing = random + symbolic** — dùng random cho high-probability paths (rẻ), symbolic cho low-probability paths (chính xác). Optimal: dùng `1/p vs 10n` để quyết định.==
- **DART algorithm:** Chạy concrete → backtrack → solve path condition cho uncovered branch → lặp lại.
- Symbolic execution được popularize từ 2005 nhờ SMT solver tiến bộ và Microsoft SAGE áp dụng daily.

## Liên kết kiến thức

- [[Security Testing Foundations]]
- [[Security Testing Penetration và Fuzzing]]
- [[Code Review và Static Analysis]]
- [[SAT Solving và DPLL Algorithm]]
- [[SMT Solver Z3]]
- [[Software Model Checking — CEGAR]]
- [[Formal Verification — Hoare Logic]]
- [[AFL và White-box Fuzzing]]
- [[Path Coverage Criterion]]
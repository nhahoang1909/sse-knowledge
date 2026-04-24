---
tags:
  - secure-software-engineering
  - review-session
  - exam-preparation
  - symbolic-execution
  - model-checking
  - theorem-proving
  - hoare-logic
  - secure-coding
  - static-analysis
source: "51.503 Secure Software Engineering — Week 12: Review Session, SUTD"
author: "Cyrille Jegourel"
created: 2025-04-24
type: lecture
---

# SSE Week 12 — Review Session & Ôn tập tổng hợp

## Tổng quan

Buổi cuối cùng (Week 12) của 51.503 Secure Software Engineering là **Review Session** — tổng hợp toàn bộ kiến thức 11 tuần, phân loại các dạng câu hỏi thi, và luyện bài tập mẫu từ đề thi 2020. Đây là bài quan trọng nhất để định hướng ôn thi, vì giảng viên chỉ rõ **từng loại câu hỏi sẽ ra** cho mỗi chủ đề. Bài thi open-book (được mang tài liệu), kéo dài 2 giờ. Khuyến nghị: chuẩn bị **một cheatsheet cho mỗi bài giảng**.

> [!warning] Thông tin thi
> - **Ngày thi:** Thứ Tư, 29 tháng 4, từ 19:00 đến 21:00 tại phòng **1.415**
> - **Hình thức:** Open-book — được mang slide, ghi chú cá nhân, cheatsheet
> - **Không được dùng thiết bị điện tử** (trừ máy tính khoa học)
> - Một số câu rất dễ, một số rất khó — grading sẽ tính đến độ khó

---

## Nội dung chi tiết

### Cấu trúc khóa học — 5 Module chính

| Module | Tuần | Chủ đề |
|--------|------|--------|
| Quy trình & Lỗ hổng | 1–2 | Secure Software Engineering Process, Common Code Vulnerabilities |
| Lập trình phòng thủ | 3–5 | Defensive Coding C/C++, Java, Concurrency |
| Phân tích & Kiểm duyệt | 6 | Code Review, Static Analysis |
| Kiểm thử an ninh | 7–9 | Testing Foundations, Penetration & Fuzzing, Symbolic Execution |
| Kiểm chứng hình thức | 10–11 | Software Model Checking, Theorem Proving |

---

## Dạng câu hỏi thi theo chủ đề

### 1. Secure Coding (Tuần 2–4)

Đây là phần **thực hành nhất** trong đề thi — cho đoạn code và yêu cầu tìm/sửa lỗi.

**Các dạng câu hỏi:**
- **Identify and fix bugs** liên quan đến common vulnerabilities trong C, C++, Java, hoặc ngôn ngữ khác
- **Explain** cách thông thường để giải quyết một class vulnerability cụ thể

> [!tip] Chiến lược ôn tập
> Khi gặp đoạn code, kiểm tra theo checklist:
> - Buffer overflow: có kiểm tra boundary không?
> - Integer overflow: có validate trước phép toán không?
> - Format string: có dùng user input trực tiếp trong format không?
> - SQL injection: có dùng prepared statement không?
> - Null dereference: có check null trước khi sử dụng không?
> - Resource leak: có close/free tài nguyên không?

**Kiến thức cần nắm:**
- **C/C++:** Các hàm nguy hiểm (`gets()`, `strcpy()`, `sprintf()`), thay thế an toàn (`fgets()`, `strncpy()`, `snprintf()`), cơ chế bảo vệ compiler (Stack Canaries, ASLR, DEP/NX bit)
- **Java:** Quản lý bộ nhớ tự động giúp tránh buffer overflow nhưng vẫn bị deserialization attack, SQL injection, path traversal. Dùng `SecurityManager`, input validation, immutable objects
- **Chung:** Nguyên tắc least privilege, defense in depth, fail securely

---

### 2. Concurrency (Tuần 5)

**Các dạng câu hỏi:**
- **Identify** các vấn đề concurrency phổ biến nhất: **race condition**, **deadlock**, **livelock**, **starvation**
- **Fix** bằng locking policy, lock ordering, v.v.

> [!note] Checklist phát hiện concurrency bugs
> - **Race condition:** Nhiều thread đọc/ghi shared variable mà không có synchronization → kết quả phụ thuộc thứ tự thực thi
> - **Deadlock:** Thread A giữ lock X chờ lock Y, thread B giữ lock Y chờ lock X → cả hai bị kẹt vĩnh viễn
> - **Fix race condition:** `synchronized` block (Java), `mutex` (C/C++), atomic operations
> - **Fix deadlock:** Lock ordering (luôn acquire lock theo thứ tự cố định), timeout, tryLock

---

### 3. Code Review & Static Analysis (Tuần 6)

**Các dạng câu hỏi:**

#### Code Review
- **Perform a manual code review** — cho đoạn code, chỉ ra các lỗi bảo mật

#### Static Analysis
- ==**Vẽ Control Flow Graph (CFG)**== — đây là dạng câu hỏi rất thường gặp
- **Vẽ/Xác định data dependencies** (direct) và **control dependencies** (direct)
- **Thực hiện abstract interpretation analysis:** ví dụ tainted analysis (có hoặc không có context sensitivity), interval analysis, v.v.

> [!warning] Trọng tâm
> Vẽ CFG là kỹ năng **bắt buộc phải thành thạo**. Slide nhấn mạnh in đậm "Draw a Control Flow Graph". Cần luyện tập vẽ CFG từ code thật, xác định các basic block, edges, branch conditions.

**Cách vẽ CFG:**
1. Chia code thành các **basic block** (chuỗi lệnh thực thi tuần tự, không có branch/jump ở giữa)
2. Nối các block bằng **edges** theo luồng điều khiển
3. Branch (`if`, `switch`) tạo ra nhiều outgoing edges
4. Loop (`while`, `for`) tạo ra back edge quay về condition check

**Data dependency:** Statement B phụ thuộc dữ liệu vào A nếu A ghi vào biến mà B đọc, và tồn tại path từ A đến B mà biến đó không bị ghi đè.

**Control dependency:** Statement B phụ thuộc điều khiển vào A nếu kết quả rẽ nhánh tại A quyết định B có được thực thi hay không.

---

### 4. Testing (Tuần 7–8)

**Các dạng câu hỏi:**
- Cho chương trình, tìm **test suites đạt coverage criteria** cho trước (statement coverage, branch coverage, path coverage, MC/DC)
- Trong **black-box setting**, viết test plan sử dụng:
  - **Equivalence partitioning** — chia input domain thành các lớp tương đương
  - **Boundary value analysis** — test các giá trị biên
  - **Fault-based thinking** — suy nghĩ về lỗi có thể xảy ra
- **Thiết kế và giải thích** một genetic algorithm đơn giản cho test generation

> [!tip] Về Genetic Algorithm trong testing
> **Fitness function** thường là coverage metric. Quy trình:
> 1. **Khởi tạo** population (tập test cases ngẫu nhiên)
> 2. **Đánh giá** fitness (coverage đạt được)
> 3. **Selection** — chọn các cá thể tốt nhất
> 4. **Crossover** — kết hợp hai test cases
> 5. **Mutation** — thay đổi ngẫu nhiên một phần test case
> 6. Lặp lại cho đến khi đạt coverage mong muốn hoặc hết budget

---

### 5. Symbolic Execution (Tuần 9)

**Các dạng câu hỏi:**
- *(Áp dụng thuật toán DPLL)*
- **Tìm và giải path condition** để đến được một state nhất định, hoặc chứng minh state đó không thể đạt được
- **Tạo probabilistic abstraction** — tính xác suất đi theo mỗi path
- **Đánh giá chi phí** của random testing vs. symbolic execution
- **Đề xuất concolic strategy** tối ưu

> [!note] Công thức chi phí quan trọng
> - **Random testing:** Cost = 1 cho mỗi lần test (rẻ nhưng không đảm bảo coverage)
> - **Symbolic execution:** Cost = 10n cho một path có n edges (đắt nhưng chắc chắn tìm được input)
> - **Concolic strategy:** Kết hợp cả hai — chạy concrete trước, negate path condition tại branch points để khám phá paths mới

---

### 6. Software Model Checking (Tuần 10)

Đây là phần có **nhiều dạng câu hỏi nhất** trong đề thi.

#### 6.1 Kripke Structure & Temporal Properties

**Các dạng câu hỏi:**
- **Translate** chương trình thành Kripke structure
- **Translate** specification thành LTL properties
- Cho Kripke structure M, **giải thích** một LTL property có thỏa mãn hay không

**Các LTL operators thường gặp:**
- **G p** (Globally): p luôn đúng trên mọi trạng thái của path
- **F p** (Finally/Future): p sẽ đúng tại ít nhất một trạng thái trong tương lai
- **X p** (neXt): p đúng tại trạng thái tiếp theo
- **p U q** (Until): p đúng liên tục cho đến khi q đúng
- **GF p**: p xảy ra vô hạn lần (infinitely often)
- **FG p**: cuối cùng p sẽ luôn đúng (eventually always)

> [!warning] Các công thức biến đổi cần nhớ
> - **!(p && q) ⟺ (!p) || (!q)** — De Morgan
> - **(p => q) ⟺ !p || q** — Implication elimination
> - **(p => q) ⟺ (!q => !p)** — Contrapositive
> - **F p ⟺ ! G (!p)** — Future = not always not
> - **True U p ⟺ F p**
> - **!!F p ⟺ F p**, **!!G p ⟺ G p**

**General approach để kiểm tra LTL property φ trên Kripke structure M:**
1. **Negate** property: lấy ¬φ
2. **Check** trên tất cả các path khả dĩ xuất phát từ initial states xem ¬φ có đúng trên path nào không
3. Nếu **tồn tại** path ω thỏa ¬φ → M **không** thỏa φ, và ω là **counterexample**
4. Nếu **không tồn tại** → M **thỏa** φ

#### 6.2 CEGAR (Counter-Example Guided Abstraction Refinement)

**Quy trình CEGAR cho một chương trình:**
1. **Construct abstraction** (hoặc chứng minh abstraction đề xuất là valid)
2. **Model-check** property trên abstraction
3. Nếu **không có counterexample** → kết luận property thỏa mãn ✅
4. Nếu **có counterexample** → kiểm tra **spuriousness** (giả hay thật)
5. Nếu **not spurious** (counterexample thật) → kết luận property vi phạm ❌
6. Nếu **spurious** → tìm **interpolant** (hoặc chứng minh predicate là interpolant)
7. **Refine** abstraction bằng interpolant và lặp lại quy trình

> [!note] Spurious counterexample
> Counterexample là **spurious** khi nó tồn tại trong abstraction nhưng **không tồn tại** trong chương trình gốc. Điều này xảy ra vì abstraction quá thô — bỏ mất thông tin quan trọng. Interpolant giúp thêm predicate mới để phân biệt các states bị merge nhầm.

---

### 7. Theorem Proving — Hoare Logic (Tuần 11)

**Các dạng câu hỏi:**
- **Viết specification** dưới dạng Hoare triple: {P} S {Q}
- **Chứng minh partial correctness** — nếu chương trình dừng, kết quả đúng
  - Cần nắm vững các **Hoare rules**: assignment, sequence, if-else, while
  - Nếu có loop → cần tìm **loop invariant** hoặc chứng minh predicate là invariant
- **Chứng minh total correctness** — chương trình chắc chắn dừng VÀ kết quả đúng
  - Chỉ critical khi có **while loop**
  - **Turing's method:**
    1. Chứng minh điều kiện valid trên tập **hữu hạn** với **well-founded relation** (thực tế: bounded domain of integers)
    2. Tìm **decreasing function** (variant function) trên domain của biến trong while-loop condition

> [!tip] Loop invariant là gì?
> Predicate **I** là loop invariant nếu:
> - **I** đúng **trước khi** vào loop (initialization)
> - Nếu **I** đúng và loop condition **B** đúng, sau khi thực thi loop body, **I** **vẫn đúng** (maintenance)
> - Khi loop kết thúc (¬B), **I ∧ ¬B** phải **imply postcondition** (termination)

---

## Bài tập mẫu — Đề thi 2020

### Bài 4: Symbolic Execution

**Đề bài:** Cho CFG với 10 states (state 1 là initial). Biến **x**, **y** là integers trong [0, 2³²-1], bỏ qua integer overflow. Terminal states: 3, 6, 7, 10.

**Cấu trúc CFG:**

```mermaid
graph TD
    S1((1)) -->|"x == y"| S2((2))
    S1 -->|"x != y"| S5((5))
    S2 -->|"y*y + x + 1 == 0"| S3((3))
    S2 -->|"y*y + x + 1 != 0"| S4((4))
    S5 -->|"x % 10 < 2"| S6((6))
    S5 -->|"x % 10 >= 2"| S7((7))
    S4 -->|"x++"| S8((8))
    S8 -->|"x < 2*y"| S9((9))
    S8 -->|"x >= 2*y"| S10((10))
```

#### (a) Symbolic Execution — Path conditions & Cost

Mục tiêu: tìm path condition cho **mỗi program path** đến terminal state.

**Path 1→2→3:** PC: (x = y) ∧ (y² + x + 1 = 0)
- Vì x, y ≥ 0, ta có y² + y + 1 ≥ 1 > 0 → ==không thể thỏa mãn== → State 3 **unreachable**
- Edges: 2 → Cost: 10 × 2 = 20

**Path 1→2→4→8→9:** PC: (x = y) ∧ (y² + x + 1 ≠ 0) ∧ (x + 1 < 2y)
- Tương đương: x = y và y² + y + 1 ≠ 0 (luôn đúng) và y + 1 < 2y → y > 1
- Ví dụ: x = y = 2 → state 4: x = 3, check 3 < 4 ✓
- Edges: 4 → Cost: 10 × 4 = 40

**Path 1→2→4→8→10:** PC: (x = y) ∧ (y² + x + 1 ≠ 0) ∧ (x + 1 ≥ 2y)
- Tương đương: x = y và y + 1 ≥ 2y → y ≤ 1
- Ví dụ: x = y = 0 → state 4: x = 1, check 1 ≥ 0 ✓
- Edges: 4 → Cost: 10 × 4 = 40

**Path 1→5→6:** PC: (x ≠ y) ∧ (x % 10 < 2)
- Ví dụ: x = 0, y = 1
- Edges: 2 → Cost: 10 × 2 = 20

**Path 1→5→7:** PC: (x ≠ y) ∧ (x % 10 ≥ 2)
- Ví dụ: x = 2, y = 0
- Edges: 2 → Cost: 10 × 2 = 20

**Tổng cost symbolic execution:** 20 + 40 + 40 + 20 + 20 = **140**

> [!note] State 3 unreachable
> Vì y² + x + 1 = y² + y + 1 (khi x = y) luôn ≥ 1 với x, y ≥ 0, state 3 không bao giờ đạt được. Symbolic execution phát hiện được điều này — random testing thì không.

#### (b) Expected cost of random testing

Để tính expected cost, cần xác định **xác suất** random input cover mỗi state.

Có 2³² giá trị cho mỗi biến → 2⁶⁴ cặp (x, y).

- **Path 1→5→...** (khi x ≠ y): Xác suất = 1 - 2³²/2⁶⁴ = 1 - 2⁻³² ≈ 1 (gần như chắc chắn)
  - Trong đó, x % 10 < 2 xảy ra với xác suất ≈ 2/10 = 1/5 → State 6 dễ cover
  - x % 10 ≥ 2 xảy ra với xác suất ≈ 8/10 = 4/5 → State 7 **rất dễ** cover
- **Path 1→2→...** (khi x = y): Xác suất = 2⁻³² → ==cực kỳ thấp==
  - Expected cost để hit: 2³² (khoảng 4 tỉ lần test!)

→ Random testing **rất đắt** để cover states 2, 4, 8, 9, 10 (cần x = y, xác suất 2⁻³²).

#### (c) Optimal concolic strategy

**Ý tưởng concolic:** Bắt đầu bằng random testing (rẻ — cost 1), cover được states dễ trước, rồi dùng symbolic execution (đắt — cost 10n) cho paths mà random testing khó đạt.

**Chiến lược tối ưu:**
1. **Random test** đầu tiên: gần như chắc chắn cover path 1→5→6 hoặc 1→5→7 (cost = 1)
   - Negate branch condition tại state 5 để cover path còn lại → symbolic cost = 10 × 2 = 20
   - Hoặc chạy thêm 1 random test nữa (cost = 1) → cover cả hai state 6 và 7
2. Các states trên nhánh x = y (states 2, 4, 8, 9, 10) **không thể cover hiệu quả bằng random** → dùng symbolic execution:
   - Negate condition tại state 1 để đi vào nhánh x = y
   - Solve path 1→2→4→8→9 (cost = 40) → cover states 2, 4, 8, 9
   - Solve path 1→2→4→8→10 (cost = 40) → cover state 10

**Tổng cost concolic:** ≈ 1 + 1 + 40 + 40 = **82** (tốt hơn nhiều so với symbolic thuần túy: 140, và random thuần túy: ~2³²)

> [!tip] Nguyên tắc concolic
> Dùng random testing cho states **dễ reach** (xác suất cao), dùng symbolic execution cho states **khó reach** (xác suất thấp hoặc unreachable). Đây là cốt lõi của concolic testing.

---

### Bài 5: Software Model Checking

**Đề bài:** Cho Kripke structure (Fig. 2) với 5 states, 2 atomic propositions **p** và **q**.

**Cấu trúc Kripke:**
- **State S0** (initial): !p, !q → transitions đến S1 và S3
- **State S1**: p, !q → transitions đến S2 và S4
- **State S2** (self-loop): !p, !q → transition đến chính nó
- **State S3**: !p, !q → transitions đến S1 và S4
- **State S4** (self-loop): !p, q → transitions đến S1 và chính nó

#### (a) Ý nghĩa các LTL formulas

- **F p**: "Eventually p" — tại một thời điểm nào đó trong tương lai, p sẽ đúng
- **F (q ∧ X p)**: "Eventually, có trạng thái mà q đúng VÀ trạng thái ngay sau đó p đúng" — tức là sẽ có lúc q xảy ra và ngay bước tiếp theo p xảy ra
- **¬(p U q)**: "Không phải p until q" — phủ định của "p đúng liên tục cho đến khi q đúng lần đầu". Tức là: hoặc q không bao giờ xảy ra và p không luôn đúng, hoặc p trở nên sai trước khi q đúng
- **(GF p) → (GF q)**: "Nếu p xảy ra vô hạn lần, thì q cũng xảy ra vô hạn lần" — fairness constraint

#### (b) Kiểm tra trên Kripke structure

**F p**: M thỏa mãn không?
- Từ S0, có path S0→S1 (S1 có p) → **Có**, mọi path từ S0 đều đi qua S1 (có p) trước hoặc sau → cần kiểm tra kỹ: S0→S3→S4→S4→S4→... → path này **không bao giờ** đạt p (S4 self-loop mãi mãi)
- → **Không thỏa mãn**. Counterexample: ω = S0 → S3 → S4 → S4 → S4 → ... (path mà p luôn false)

**F (q ∧ X p)**: M thỏa mãn không?
- Cần tìm trạng thái có q = true mà state tiếp theo có p = true
- S4 có q, và S4 có transition đến S1 (p = true) → nếu path đi qua S4→S1, thỏa mãn
- Nhưng S4 cũng có self-loop → path S0→S3→S4→S4→... không bao giờ thỏa q ∧ X p (vì ở S4 tuy q đúng nhưng X p cần state tiếp theo là S1, không phải S4)
- → **Không thỏa mãn** nếu path chọn self-loop S4 mãi mãi. Counterexample: ω = S0 → S3 → S4 → S4 → ...

**¬(p U q)**: M thỏa mãn không?
- p U q yêu cầu: p đúng liên tục cho đến khi q đúng (và q phải xảy ra)
- Tại S0: p = false → p U q đã false ngay từ đầu → ¬(p U q) = true
- → **Có, thỏa mãn** (vì initial state S0 không có p, nên p U q sai ngay, phủ định đúng)

**(GF p) → (GF q)**: M thỏa mãn không?
- Tương đương: ¬(GF p) ∨ (GF q)
- Nếu p không xảy ra vô hạn lần → formula tự động đúng
- Path S0→S3→S4→S4→... → p không bao giờ đúng → GF p = false → implication đúng
- Path S0→S1→S4→S1→S4→... → p xảy ra vô hạn lần (tại S1), q cũng xảy ra vô hạn lần (tại S4) → đúng
- Path S0→S1→S2→S2→... → p chỉ đúng tại S1, sau đó S2 self-loop (p = false) → GF p = false → implication đúng
- → **Có, thỏa mãn** trên mọi path

---

### Bài 6: Hoare Logic

**Đề bài:** Chứng minh chương trình tính N! cho N ≥ 1:

```
k := 1;
f := 1;
WHILE k < N DO
    k := k + 1;
    f := f * k;
ENDWHILE
```

#### (a) Specification (precondition và postcondition)

- **Precondition:** N ≥ 1
- **Postcondition:** f = N!

#### (b) Hoare triple cần chứng minh

**{N ≥ 1} program {f = N!}**

#### (c) Partial correctness

**Loop invariant:** I ≡ (f = k! ∧ 1 ≤ k ≤ N)

**Chứng minh:**

**1. Initialization (trước loop):**
Sau `k := 1; f := 1;`, ta có: f = 1 = 1! = k! và k = 1, N ≥ 1 → 1 ≤ k ≤ N ✓
→ **I** đúng trước khi vào loop.

**2. Maintenance (loop body preserves invariant):**
Giả sử **I** đúng và k < N (loop condition):
- f = k! và 1 ≤ k < N
- Thực thi `k := k + 1;` → k_new = k + 1
- Thực thi `f := f * k;` → f_new = f × k_new = k! × (k+1) = (k+1)! = k_new!
- Vì k < N → k_new = k + 1 ≤ N → 1 ≤ k_new ≤ N ✓
→ **I** vẫn đúng sau loop body.

**3. Termination (after loop):**
Khi loop kết thúc: ¬(k < N) → k ≥ N. Kết hợp với **I**: k ≤ N → k = N.
Từ **I**: f = k! = N! ✓ → Postcondition thỏa mãn.

> [!tip] Áp dụng Hoare rules
> - **Assignment rule:** {P[e/x]} x := e {P}
> - **Sequence rule:** Nếu {P} S₁ {Q} và {Q} S₂ {R} thì {P} S₁;S₂ {R}
> - **While rule:** {I ∧ B} S {I} → {I} while B do S {I ∧ ¬B}

#### (d) Total correctness

Cần chứng minh loop **chắc chắn dừng** (termination).

**Variant function (decreasing function):** V = N - k

**Chứng minh:**
1. **V thuộc tập well-founded:** Vì k ≤ N (từ invariant) và loop chỉ chạy khi k < N → V = N - k > 0 trong mỗi iteration. Domain: {0, 1, 2, ...} (integers không âm) — tập này well-founded.
2. **V giảm nghiêm ngặt mỗi iteration:** Trong loop body, k tăng thêm 1 → V_new = N - (k+1) = V - 1 < V ✓
3. **V bị chặn dưới:** V ≥ 0 (vì k ≤ N)

→ Loop chắc chắn dừng sau đúng N - 1 iterations.

Kết hợp partial correctness + termination → **Total correctness** ✅

---

## Tóm tắt & Takeaways

- **Secure Coding:** Biết identify + fix vulnerability trong code thực tế (C/C++, Java). Checklist: buffer overflow, integer overflow, injection, null deref, resource leak
- **Concurrency:** Race condition (fix bằng synchronization) và deadlock (fix bằng lock ordering) là hai dạng phổ biến nhất
- **Static Analysis:** ==Vẽ CFG là kỹ năng bắt buộc==. Nắm data/control dependency, tainted analysis
- **Testing:** Coverage criteria (statement, branch, path, MC/DC), equivalence partitioning, boundary analysis
- **Symbolic Execution:** Path condition, cost analysis, probabilistic abstraction, concolic strategy kết hợp random + symbolic
- **Model Checking:** Kripke structure + LTL properties, general approach (negate → check → counterexample), CEGAR loop
- **Theorem Proving:** Hoare triple, loop invariant (khó nhất!), partial vs total correctness, variant function cho termination

> [!warning] Chiến lược thi
> 1. Chuẩn bị **1 cheatsheet/lecture** — tổng cộng 11 cheatsheets
> 2. Luyện **vẽ CFG** và **viết Hoare triples** bằng tay
> 3. Nắm vững **công thức LTL** và cách negate
> 4. Hiểu chi phí symbolic execution vs random testing để đề xuất concolic strategy
> 5. Đừng panic — có câu dễ và câu khó, grading tính đến độ khó

## Liên kết kiến thức

- [[SSE-Week1]] — Secure Software Engineering Process
- [[SSE-Week2]] — Common Code Vulnerabilities
- [[SSE-Week3]] — Defensive Coding C/C++
- [[SSE-Week4]] — Defensive Coding Java
- [[SSE-Week5]] — Defensive Coding for Concurrency
- [[SSE-Week6]] — Code Review and Static Analysis
- [[SSE-Week7]] — Security Testing: Foundations
- [[SSE-Week8]] — Security Testing: Penetration and Fuzzing
- [[SSE-Week9]] — Security Testing: Symbolic Execution
- [[SSE-Week10]] — Formal Verification: Software Model Checking
- [[SSE-Week11]] — Formal Verification: Theorem Proving
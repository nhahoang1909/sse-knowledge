---
tags:
- secure-software-engineering
- symbolic-execution
- security-testing
- concolic-testing
- sat-smt-solver
---

# Symbolic Execution trong Security Testing

## Tổng quan

**Symbolic execution** là một kỹ thuật phân tích chương trình mạnh mẽ, cho phép phát hiện bug bằng cách thực thi chương trình với các **giá trị biểu tượng (symbolic values)** thay vì giá trị cụ thể. Kỹ thuật này đặc biệt quan trọng trong security testing vì nó có thể tìm ra các input cụ thể khiến chương trình vi phạm đặc tả (specification) — nghĩa là ==không có false positive==. Bài giảng này trình bày từ nền tảng symbolic execution, qua constraint solving (SAT/SMT), đến concolic testing — sự kết hợp giữa concrete testing (fuzzing) và symbolic execution để tối ưu hóa quá trình kiểm thử.

## Bối cảnh: Tại sao cần Symbolic Execution?

### Hạn chế của Static Analysis

Static analysis có ưu điểm là có thể chứng minh sự vắng mặt (absence) của nhiều loại lỗi và tìm điểm yếu chính xác trong code. Tuy nhiên, nó có nhược điểm đáng kể: khó sử dụng nếu không phải chuyên gia, sinh ra nhiều **false positive** và **false negative** trên codebase lớn, và khó phân biệt false positive với bug thật. Điều này thúc đẩy việc sử dụng testing dựa trên fuzzing cho các hệ thống phức tạp.

### Hạn chế của Fuzzing

Fuzzing (random testing) hoạt động tốt khi bug nằm trên các đường thực thi có xác suất cao, nhưng gặp khó khăn khi bug ẩn sau các điều kiện rất cụ thể.

> [!example] So sánh hai trường hợp **Fuzzing dễ tìm bug:**
> 
> ```java
> public static void example(int x, int y) {
>     int[] array = new int[10];
>     array[x] = y; // x phải nằm trong [0..9]
> }
> ```
> 
> Ở đây, bất kỳ giá trị `x` nào ngoài khoảng `[0, 9]` đều gây lỗi — xác suất cao.
> 
> **Fuzzing khó tìm bug:**
> 
> ```java
> public static void example(int x, int y) {
>     int[] array = new int[10];
>     if (y == 42342531) {
>         array[x] = y; // x phải nằm trong [0..9]
>     }
> }
> ```
> 
> Ở đây, cần `y` đúng bằng `42342531` mới trigger lỗi — xác suất cực thấp với random testing.

Symbolic execution ra đời để giải quyết chính xác loại vấn đề này: nó có thể tìm ra giá trị `y == 42342531` một cách có hệ thống thông qua constraint solving.

## Symbolic Execution — Khái niệm cốt lõi

### Ý tưởng chính

Thay vì chạy chương trình với giá trị cụ thể (ví dụ `x = 5, y = 3`), symbolic execution chạy chương trình với **biến biểu tượng** (ví dụ `x = A, y = B`), trong đó `A` và `B` đại diện cho mọi giá trị có thể. Khi gặp nhánh điều kiện, chương trình được "tách" thành nhiều đường thực thi, mỗi đường kèm theo một **path condition** — công thức logic mô tả điều kiện để đi theo đường đó.

> [!note] Đặc điểm quan trọng
> 
> - **Không có false positive**: Mỗi bug được báo cáo đều đi kèm một concrete test case thực sự gây lỗi.
> - **Sinh test case tự động**: Kết quả là một bộ input cụ thể mà chương trình sẽ fail.
> - **Không thể chứng minh absence of errors trong trường hợp tổng quát**: Vì số lượng đường thực thi có thể là vô hạn (do loop, recursion).

### Lịch sử

Symbolic execution được đề xuất từ **1976** bởi Lori A. Clarke và James King, nhưng chỉ được phổ biến rộng rãi từ **khoảng 2005** nhờ những tiến bộ trong:

- **SAT/SMT solver** hiệu quả hơn nhiều
- **Heuristics** để kiểm soát bùng nổ đường thực thi
- Kỹ thuật **heap/environment modeling**
- Ứng dụng thực tế như **Microsoft SAGE** (white-box fuzzing)

### Ba khái niệm then chốt

1. **Symbolic State**: Ánh xạ (mapping) từ biến chương trình sang biểu thức symbolic. Ví dụ: `x ↦ A, y ↦ B`.
2. **Path Condition**: Công thức logic trên các symbolic input, mã hóa toàn bộ các quyết định rẽ nhánh (branch decision) đã thực hiện trên đường đi hiện tại.
3. **Execution Tree**: Cây bao gồm tất cả các đường thực thi có thể. Trong cây này, một số đường là **feasible** (path condition có nghiệm) và một số là **infeasible** (path condition không có nghiệm).

### Ví dụ minh họa chi tiết

Xét chương trình:

```python
1. def f(x, y):
2.     if (x > y):
3.         x = x + y
4.         y = x - y
5.         x = x - y
6.         if (x - y > 0):
7.             assert false
8.     return (x, y)
```

**Quá trình symbolic execution:**

**Bước 1 — Khởi tạo:** `x ↦ A, y ↦ B`

**Bước 2 — Gặp `if (x > y)` tại dòng 2:** Tách thành 2 nhánh:

- Nhánh `A > B` (đi vào if): tiếp tục dòng 3-5
- Nhánh `A ≤ B` (bỏ qua if): nhảy đến dòng 8 → **feasible**, return `(A, B)`

**Bước 3 — Nhánh `A > B`, thực thi dòng 3-5:**

- Dòng 3: `x = A + B` → state: `x ↦ A+B, y ↦ B`
- Dòng 4: `y = (A+B) - B = A` → state: `x ↦ A+B, y ↦ A`
- Dòng 5: `x = (A+B) - A = B` → state: `x ↦ B, y ↦ A`

> [!tip] Nhận xét Khối code dòng 3-5 thực chất là **swap giá trị** của `x` và `y` mà không dùng biến tạm!

**Bước 4 — Gặp `if (x - y > 0)` tại dòng 6:** Với state `x ↦ B, y ↦ A`, điều kiện trở thành `B - A > 0`.

- Nhưng ta đang ở nhánh `A > B`, tức `A > B` → `B - A < 0` → `B - A > 0` là **không thỏa mãn được**
- Nhánh `B - A > 0` (dẫn đến `assert false`) là **infeasible**
- Nhánh `B - A ≤ 0` là **feasible**

**Kết luận:** `assert false` ở dòng 7 ==không bao giờ có thể xảy ra== vì path condition dẫn đến nó là unsatisfiable.

### Reasoning bằng Constraint

Để xác nhận kết quả, ta có thể diễn đạt bài toán dưới dạng constraint. Lỗi xảy ra khi và chỉ khi path condition sau đây là **satisfiable**:

```
x1 > y1 &&
x2 = x1 && y2 = y1 && x3 = x2 + y2 &&
x4 = x3 && y3 = y2 && y4 = x4 - y3 &&
x5 = x4 && y5 = y4 && x6 = x5 - y5 &&
x7 = x6 && y6 = y5 && x7 - y6 > 0
```

Đưa constraint này vào một **SMT solver** (ví dụ Z3), solver sẽ trả về **unsatisfiable** → lỗi không xảy ra.

## Constraint Solving: SAT và SMT

### SAT Problem (Boolean Satisfiability)

**SAT** là bài toán xác định xem có tồn tại một phép gán giá trị cho các biến Boolean sao cho một công thức Boolean cho trước được thỏa mãn hay không.

> [!example] Ví dụ Công thức: `(a ∨ b) ∧ (¬a ∨ ¬c)` Phép gán `a = True, b = True, c = False` → thỏa mãn → **SAT**

SAT là bài toán **NP-complete** (Cook-Levin Theorem), nghĩa là không có thuật toán nào giải hiệu quả mọi instance SAT trong thời gian đa thức (trừ khi P = NP). Tuy nhiên, trong thực tế, các SAT solver hiện đại xử lý được các bài toán với **hàng triệu biến Boolean**.

### DPLL Algorithm

**Davis–Putnam–Logemann–Loveland (DPLL)** là thuật toán nền tảng cho hầu hết SAT solver hiện đại. Đây là thuật toán **complete** (đảm bảo tìm ra lời giải nếu có hoặc chứng minh không có lời giải), dựa trên **backtracking search**.

**Cách hoạt động:**

1. **Chọn một biến** (ví dụ `a`) và **gán giá trị** (ví dụ `a = False`)
2. **Loại bỏ các clause đã thỏa mãn** (clause chứa literal đúng chuyển thành True — tô xanh)
3. **Kiểm tra conflict**: Nếu có clause nào mà tất cả literal đều False → **conflict**
4. **Nếu conflict**: Xây dựng **implication graph** để phát hiện nguyên nhân conflict
5. **Backtrack**: Quay lại level trước và gán giá trị ngược lại cho biến (**forced decision**)
6. Nếu forced decision vẫn conflict → backtrack tiếp lên level cao hơn
7. Lặp lại cho đến khi tìm được phép gán thỏa mãn tất cả clause (**SAT**) hoặc đã thử hết mọi khả năng (**UNSAT**)

> [!note] Các cải tiến so với DPLL cơ bản
> 
> - **CDCL (Conflict-Driven Clause Learning)**: Học clause mới từ conflict để tránh lặp lại sai lầm
> - **Unit propagation**: Khi một clause chỉ còn 1 literal chưa gán, bắt buộc gán True cho literal đó
> - **Heuristics chọn biến**: VSIDS, random restarts...
> - **Stochastic local search**: WalkSAT
> - **Parallel SAT solving**

### Tiến bộ của SAT Solver

|Thời điểm|Sự kiện|
|---|---|
|1960|DPLL algorithm ra đời|
|1971|Stephen Cook chứng minh SAT là NP-complete|
|Thập niên 90|Bước đột phá lớn trong hiệu suất solver|
|Hiện tại|Solver xử lý hàng triệu biến Boolean, annual competition tại satcompetition.org|

Bảng benchmark cho thấy sự tiến bộ vượt bậc: instance `pret150_25` mất >3000s vào 1994 nhưng chỉ cần 0.01s vào 2001.

### QBF — Quantified Boolean Formula

**QBF** mở rộng SAT bằng cách cho phép cả lượng từ **∀ (for all)** và **∃ (there exists)**.

Ví dụ: `∀p ∀q ∃r (p ∨ q ∨ r) ∧ (¬p ∨ ¬q ∨ ¬r)`

Ứng dụng điển hình: trò chơi đối kháng (chess) — "Liệu có tồn tại (∃) một chiến thuật để tôi thắng với mọi (∀) nước đi của đối thủ?"

### SMT — SAT Modulo Theories

**SMT (Satisfiability Modulo Theories)** mở rộng thêm từ QBF bằng cách tích hợp các **lý thuyết toán học**:

- Lý thuyết số nguyên (integer arithmetic)
- Lý thuyết số thực (real arithmetic)
- Lý thuyết cấu trúc dữ liệu (list, array)
- Lý thuyết bit vector, string...

> [!example] Ví dụ SMT **Difference logic:** Tìm x, y sao cho `x - y < 20` và `x - y > 4` → **SAT**
> 
> **Linear arithmetic:** Tìm x, y, z sao cho `3x + 2y >= 5z` và `5z = 2x` → solver tìm nghiệm cụ thể

**Z3** (của Microsoft Research) là SMT solver phổ biến nhất hiện nay. Annual competition tại smtcomp.org.

**Cách sử dụng SMT trong symbolic execution (black-box view):**

- Input: Logic formula (path condition)
- Output: **Unsatisfiable** (đường thực thi không khả thi) hoặc **một phép gán cụ thể** cho các biến (test case)

## Directed Symbolic Execution Algorithm

Đây là thuật toán cốt lõi áp dụng symbolic execution có mục tiêu:

```
Xác định tập P gồm tất cả các path dẫn đến testing target;
For each path w in P {
    Xây dựng path condition Con cho w;
    Kiểm tra Con có satisfiable không bằng SMT solver;
    if (satisfiable) {
        Tạo test case từ output của SMT;
        Báo lỗi kèm test case;
    }
}
```

> [!warning] Lưu ý "Target" có thể là trạng thái **không bao giờ được đạt tới** (ví dụ: `assert false`) hoặc ngược lại — trạng thái **phải được đạt tới** (ví dụ: để đảm bảo no starvation).

### Ví dụ áp dụng

Với chương trình swap ở trên, target là dòng 6 (`array[10] = 0` — out-of-bounds access). Chỉ có một path dẫn đến target: `<0,1,2,3,4,5,6>`. Solver cho kết quả **unsatisfiable** → không có test case nào trigger lỗi → chương trình an toàn với lỗi này.

## Hạn chế của Symbolic Execution

### 1. Path Explosion

Số lượng path tăng **theo cấp số mũ** với số lượng nhánh điều kiện.

```java
x = 0;
if (input() == true) { x = x + 1; }
if (input() == true) { x = x + 2; }
if (input() == true) { x = x + 4; }
assert(x <= 7);
```

Với 3 nhánh if → **2³ = 8 paths**. Trong thực tế, chương trình có hàng nghìn nhánh → số path cực kỳ lớn.

### 2. Loop và Recursion

```java
int x = input();
while (x > 0) {
    x++;
    assert(x < Integer.MAX_VALUE);
}
```

Loop có thể tạo ra **execution tree vô hạn**. Giải pháp thực tế: giới hạn số vòng lặp kiểm tra (bounded checking).

### 3. Incompleteness — Giới hạn của SMT Solver

```java
if (5*x^6 + 7*x^4 == 78*y^2*x + z) {
    assert(false);
}
```

SMT solver không phải phép thuật — chúng chỉ hỗ trợ hiệu quả một số lý thuyết nhất định (linear arithmetic, bit vectors, strings...). Các biểu thức phi tuyến phức tạp có thể **không giải được** hoặc giải rất chậm.

### 4. Các vấn đề thực tế khác

- **Heap modeling**: Xử lý symbolic pointer và cấu trúc dữ liệu trên heap
- **Environment modeling**: Xử lý system call, library call, native code
- **Solver limitations**: Timeout khi constraint quá phức tạp

## Concolic Testing — Kết hợp Concrete + Symbolic

### Động lực

|Kỹ thuật|Ưu điểm|Nhược điểm|
|---|---|---|
|Random Testing (Fuzzing)|Phủ các path xác suất cao với chi phí thấp|Rất tốn kém với path xác suất thấp|
|Symbolic Execution|Tìm được path bất kể xác suất|Chi phí constraint solving có thể rất cao|

**Concolic testing** = **conc**rete + symb**olic** testing. Ý tưởng được phát triển năm **2004/2005** và đã được áp dụng tại nhiều công ty lớn, đặc biệt là **Microsoft SAGE** (dùng hàng ngày).

> [!tip] Ý tưởng cốt lõi Kết hợp fuzzing (rẻ, phủ high-probability path) với symbolic execution (đắt, phủ low-probability path) để ==tối đa hóa code coverage với chi phí tối thiểu==.

### Ví dụ minh họa Concolic Testing

```c
int h(int x, int y) {
    if (x != y) {
        if (2*x == x + 10) {
            abort(); // error — target 4
        } else {
            return 2*x + y; // target 7
        }
    } else {
        return 2*x; // target 11
    }
}
```

- Random testing dễ dàng đến target **7** (vì `x != y` có xác suất rất cao và `2*x == x + 10` tức `x == 10` có xác suất thấp → else branch có xác suất cao)
- Target **4** (`x == 10` và `x != y`) và target **11** (`x == y`) cần symbolic execution vì xác suất thấp

### DART Algorithm (Directed Automated Random Testing)

```
Bắt đầu với một concrete test case;
Repeat:
    1. Thực thi test case cho đến khi kết thúc
    2. Backtrack đến branching statement cuối cùng có nhánh chưa cover
    3. Giải path condition cho nhánh chưa cover để tạo test case mới
Until tất cả node đã được cover
```

**Ví dụ chạy DART:**

Xét chương trình:

```c
void myfunc(int x, int y) {
    1. if (x == y) { 2. x++; }
    2. if ((x*x) % 10 == 9) { 4. return; }
    3. if (x*y + 3*y - 5*x == 15) {
        6. if (x%2 == 1 || y%2 == 1) { 7. x = x - y; }
    }
    4. return;
}
```

- Test case đầu: `x=0, y=100` → visit node 1, 3, 5, 8
- Symbolic execution cho path `<1, 3, 5, 6>`: solve `(x != y) && ((x*x)%10 != 9) && (x*y + 3y - 5x == 15)` → ví dụ `x=0, y=5` → visit node 1, 3, 5, 6, 7, 8
- Tiếp tục symbolic execution cho path `<1, 3, 4>` để cover thêm...

### Microsoft SAGE Algorithm

Khác với DART ở chỗ SAGE **negate hệ thống từng điều kiện** trong path condition:

```
Bắt đầu với test suite có 1 test case;
Repeat:
    1. Thực thi test case
    2. Với path condition của test case, lần lượt negate từng branching condition,
       kết hợp với prefix path constraint dẫn đến nó
    3. Giải mỗi constraint thành test case mới, thêm vào test suite
Until tất cả node đã được cover
```

**Ví dụ:** Test case đầu `x=0, y=100` đi qua path `<1, 3, 5, 8>`. SAGE sẽ tạo path condition cho 3 path mới cùng lúc:

- Path `<1, 2>`: negate điều kiện `x != y` → `x == y`
- Path `<1, 3, 4>`: negate điều kiện `(x*x)%10 != 9` → `(x*x)%10 == 9`
- Path `<1, 3, 5, 6>`: negate điều kiện `x*y + 3y - 5x != 15` → `x*y + 3y - 5x == 15`

Mỗi constraint được giải thành test case mới, rồi tiếp tục lặp.

### Heuristics khác

- **Control-flow Directed Strategy**: Gán trọng số cho mỗi edge, tính khoảng cách tối thiểu từ mỗi nhánh đến target bằng BFS, ưu tiên symbolic execution cho nhánh gần target nhất.
- **Steering to Less Traveled Paths**: Ưu tiên path ít được duyệt.
- **Random branch search**: Chọn ngẫu nhiên nhánh để explore.

## Chiến lược tối ưu — Phân tích xác suất

### Mô hình xác suất

Để so sánh hiệu quả random testing vs symbolic execution, cần hiểu chương trình **theo xác suất**. Giả sử:

- `x, y` là integer trong `[0, 2^32 - 1]`
- Phân phối đều: `P(X = k) = 1 / 2^32`

Khi đó mỗi edge trong CFG có một xác suất được đi qua (probabilistic abstraction).

### So sánh chiến lược (Ví dụ cụ thể)

Giả sử chi phí random testing là **1 đơn vị**, chi phí symbolic execution cho path có **n edge** là **10n đơn vị**.

|Chiến lược|Mô tả|Chi phí kỳ vọng|
|---|---|---|
|Luôn random testing|Phụ thuộc xác suất thấp nhất|~2^32 (rất lớn)|
|Luôn symbolic execution|Giải 2 path: `<1,2,3,4>` và `<1,3,5,6,7,8>`|30 + 50 = 80|
|**Tối ưu**|Symbolic cho path xác suất thấp (`<1,2>` và `<1,3,5,6,7>`), random cho path xác suất cao|~10 + 40 + 5 = **55**|

> [!tip] Insight quan trọng ==Chi phí kỳ vọng của random testing bị chi phối bởi path có xác suất thấp nhất.== Nếu có path có xác suất 1/2^32, cần trung bình 2^32 random test để cover — không khả thi. Symbolic execution nên được dùng cho các path xác suất thấp, random testing cho path xác suất cao.

### Bài toán tối ưu hóa

Tìm chiến lược (chuỗi phương pháp sinh test case `<t1, t2, t3, ...>`) sao cho đạt **100% state coverage** với **chi phí tối thiểu**.

> [!question] Các câu hỏi mở
> 
> 1. **Làm sao biết chi phí symbolic execution cho một path?** Bao gồm chi phí encoding, gọi solver, và thời gian giải. Giải pháp: ước lượng qua thực nghiệm.
> 2. **Làm sao biết xác suất của một path?** Đây là bài toán **model counting** — có độ phức tạp cao hơn cả SAT/SMT. Giải pháp: Markov chain abstraction + Laplace estimation.
> 3. **Tìm chiến lược tối ưu như thế nào?** Với các giả định mạnh (Markov chain abstraction khả thi, ước lượng chi phí và xác suất đáng tin cậy), một số thuật toán đã được đề xuất — xem paper "Towards Optimal Concolic Testing" (ICSE 2018).

## Symbolic Execution Engine — Công cụ thực tế

|Tool|Ngôn ngữ mục tiêu|
|---|---|
|**KLEE**|C/C++ (dựa trên LLVM)|
|**Pex**|.NET (Microsoft)|
|**JPF (Java Path Finder)** & **JDart**|Java|
|**Jalangi2**|JavaScript|
|**Microsoft SAGE**|Binary (white-box fuzzing, dùng daily tại Microsoft)|

## Bài tập trong slide

### Exercise 1 — DPLL Algorithm

**Đề:** John chỉ gặp Wednesday/Thursday/Friday. Catherine không gặp Wednesday. Anne không gặp Monday. Peter không gặp Tuesday và Friday. Hỏi: Khi nào có thể họp? Dùng DPLL.

> [!tip] Gợi ý Mã hóa mỗi ngày là biến Boolean (Mon, Tue, Wed, Thu, Fri). Viết constraint dưới dạng CNF từ các điều kiện đã cho. Áp dụng DPLL: chọn biến, gán, propagate, backtrack khi conflict.

### Exercise 2 — Directed Symbolic Execution

**Đề:** Cho chương trình với `assert(x+y+z != 3)`, áp dụng directed symbolic execution, liệt kê các path cần giải và kết quả.

> [!tip] Gợi ý Target: dòng 12 (`assert` fail khi `x+y+z == 3`). Xác định tất cả path đến dòng 12 trong đó `x+y+z == 3`. Xây dựng path condition cho từng path, dùng SMT solver kiểm tra satisfiability. Path: `a=False, b=True, c=True` → `x=0, y=1, z=2` → `x+y+z=3` → **SAT** → bug found!

### Exercise 3 — Optimal Strategy

**Đề:** Với chi phí random = 1, symbolic execution n edge = 10n, tìm chiến lược tối ưu cho concolic testing example.

> [!tip] Gợi ý Tính xác suất mỗi path, so sánh chi phí kỳ vọng random vs symbolic cho từng target chưa cover. Chọn phương pháp có chi phí thấp hơn cho mỗi target.

## Tóm tắt & Takeaways

- **Symbolic execution** thực thi chương trình với giá trị biểu tượng, sinh test case cụ thể khi phát hiện bug — không có false positive.
- **Path condition** là công thức logic mã hóa toàn bộ branch decision, được kiểm tra bởi **SAT/SMT solver**.
- **SAT** (NP-complete) giải trên Boolean, **SMT** mở rộng thêm lý thuyết toán học (integer, real, array...). DPLL là thuật toán nền tảng.
- **Hạn chế chính**: path explosion (exponential), loop/recursion (infinite tree), solver limitation (non-linear constraints).
- **Concolic testing** kết hợp random testing (rẻ, phủ high-probability path) với symbolic execution (đắt, phủ low-probability path).
- **DART** và **Microsoft SAGE** là hai thuật toán concolic testing nổi bật, khác nhau ở cách chọn nhánh tiếp theo để explore.
- Chiến lược tối ưu đòi hỏi hiểu biết về **xác suất path** và **chi phí solver** — vẫn là vấn đề mở trong nghiên cứu.

## Liên kết kiến thức

- [[Fuzzing và Penetration Testing]]
- [[Static Analysis và Code Review]]
- [[SAT-SMT Solver]]
- [[Software Model Checking]]
- [[Formal Verification]]
- [[KLEE Symbolic Execution Engine]]
- [[Microsoft SAGE]]
- [[NP-Completeness và Cook-Levin Theorem]]
- [[Control Flow Graph]]
- [[Security Testing Foundations]]
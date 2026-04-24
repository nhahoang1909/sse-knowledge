---

tags:

- secure-software-engineering
- static-analysis
- code-review
- control-flow-graph
- tainted-flow-analysis
- abstract-interpretation
- interval-analysis

---

# Code Review và Static Analysis

## Tổng quan

Bài giảng tuần 6 đặt nền tảng lý thuyết cho **static analysis** — kỹ thuật phân tích chương trình mà **không cần thực thi** nó. Xuất phát từ việc hiểu chương trình dưới dạng **Control Flow Graph (CFG)**, bài giảng dẫn đến framework tổng quát là **Abstract Interpretation** — phương pháp thay thế concrete values bằng abstract values để suy luận về thuộc tính của chương trình trên mọi đầu vào có thể. 
Hai kỹ thuật được phân tích kỹ: **Tainted Flow Analysis** (phát hiện injection vulnerability) và **Interval Analysis** (phát hiện overflow, out-of-bounds). Điểm khó nhất là phân biệt **context sensitivity** vs **context insensitivity** — ảnh hưởng trực tiếp đến số lượng false positive.

---

## Phần I: Code Review — Tổng kết nhanh

Phần này kế tiếp tuần 5. Một code review example cho thấy các lỗi điển hình:

- Comments thiếu hoặc không đủ thông tin
- Coding style không nhất quán
- Một số biến không bao giờ được dùng
- Không xử lý overflow
- ...

**Checklist đầy đủ** gồm 4 nhóm: **General**, **Security**, **Testing**, **Documentation** — đã trình bày chi tiết trong [[Defensive Coding Concurrency và Code Review]].

---

## Phần II: Control Flow Graph (CFG)

### Tại sao cần CFG?

Một chương trình về bản chất là chuỗi các instruction thực thi tuần tự trên một bộ nhớ. Nhưng khi có `if`, `while`, `for`, luồng thực thi trở nên phức tạp. **Control Flow Graph** là một cách biểu diễn khác của program code, cho phép phân tích dễ hơn.

> **"It is easier to understand static analysis techniques based on the control flow graphs."**

### Định nghĩa CFG

**CFG** là một **directed graph** trong đó:

- **Nodes** ↔ statements (câu lệnh)
- **Edges** ↔ possible flow of control (luồng điều khiển có thể xảy ra)
- Một **entry node** duy nhất (điểm vào)
- Một **exit node** duy nhất (điểm ra)
- Nodes thường được đánh số nguyên bắt đầu từ 0
- Labels trên edge thể hiện action được thực thi

### Ví dụ xây dựng CFG

```java
int previousMax;
public int max(int[] list) {
    int max = list[0];          // node 1
    for (int i = 1;             // node 2: i=1 (init)
         i < list.length;       // node 3: check condition
         i++) {                 // node 5: i++
        if (max < list[i]) {    // node 4: check if
            max = list[i];      // node 6: update max
        }
    }
    previousMax = max;          // node 7
    return max;                 // node 8
}
```

```mermaid
graph TD
    1["1: max = list[0]"] --> 2["2: i = 1"]
    2 --> 3{"3: i < list.length?"}
    3 -->|true| 4{"4: max < list[i]?"}
    3 -->|false| 7["7: previousMax = max"]
    4 -->|true| 6["6: max = list[i]"]
    4 -->|false| 5["5: i++"]
    6 --> 5
    5 --> 3
    7 --> 8["8: return max"]
```

---

## Phần III: Dependence Graph

### Hai loại dependency

**Data-dependency (flow dependency):** Xảy ra khi một instruction **phụ thuộc vào kết quả** của instruction trước đó. Tức là instruction sau đọc giá trị mà instruction trước ghi ra.

**Control-dependency:** Xảy ra khi một instruction **quyết định xem instruction khác có được thực thi hay không**. Tức là kết quả của một branch quyết định luồng đến instruction kia.

> [!example] Ví dụ Trong đoạn code SQL Injection:
> 
> - `username = reader.next()` → `sqlString = ... + username` : **data-dependency** (sqlString phụ thuộc vào username)
> - `if (connection == null)` → khối xử lý SQL bên dưới : **control-dependency** (khối đó chỉ chạy khi condition false)

**Dependence graph** là biểu diễn đồ thị của tất cả dependency giữa các statements — rất hữu ích để **identify tainted data flows** và **localize vulnerability** nhanh hơn.

---

## Phần IV: Static Analysis Techniques

### Các kỹ thuật tổng quan

Static analysis (phân tích tĩnh) là phân tích chương trình **không thực thi** nó. Bao gồm:

- **(Automated) code review, syntax checker** — kiểm tra cú pháp, style, simple patterns
- **Formal methods:**
    - **Data-flow analysis** — suy luận về luồng dữ liệu qua program
    - **Abstract interpretation** — thay concrete values bằng abstract values
    - **Symbolic execution** — thực thi với symbolic values (tuần 9)
    - **Model Checking** — kiểm tra property trên tất cả states (tuần 10)
    - **Hoare Logic** — chứng minh correctness bằng pre/postcondition (tuần 11)

> [!note] Các kỹ thuật này không tách biệt hoàn toàn Abstract interpretation và control flow analysis được dùng ở một mức độ nào đó trong mọi approach trên.

---

## Phần V: Abstract Interpretation — Framework tổng quát

### Ý tưởng cốt lõi

Thay vì phân tích chương trình trên **concrete values** (giá trị thực: 0, 1, 42, "hello"...) — điều này là vô hạn và không thể tính toán đầy đủ — ta phân tích trên **abstract values** từ một **abstract domain** nhỏ hơn, hữu hạn.

**Ví dụ các abstract domain:**

- **Sign analysis**: domain `{-, 0, +}` — đủ để kiểm tra "biến có bao giờ âm không?"
- **Tainted analysis**: domain `{tainted, untainted}` — đủ để kiểm tra SQL injection, XSS
- **Interval analysis**: domain là tập hợp các interval `[a, b]` — đủ để kiểm tra overflow, out-of-bounds

### Thuật toán Abstract Interpretation (4 bước)

1. **Chọn requirement** cần kiểm tra và **abstract domain** tương ứng
2. **Thay thế** giá trị biến ban đầu bằng abstract values của chúng
3. **Abstract mỗi statement** theo abstract interpretation của nó
4. **Phân tích program** dựa trên abstract program

### Từ CFG sang Abstract Analysis

**Classical dataflow analysis** bắt đầu từ CFG:

- Gán cho mỗi node một **constraint variable** với giá trị trong abstract domain
- Trang bị abstract domain với **partial order relation** (quan hệ thứ tự bộ phận)
- Định nghĩa **dataflow constraints** liên hệ constraint variable của một node với các node khác
- Nếu giải được tất cả constraints → kết luận không có violation

> [!note] Soundness (Tính đúng đắn) Abstraction phải là **sound** (overapproximation — xấp xỉ trên). Nghĩa là nếu abstract analysis nói "an toàn" → chương trình **thực sự an toàn**. Nhưng nếu nói "có lỗi" → có thể là **false positive** (báo lỗi không thật).

---

## Phần VI: Tainted Flow Analysis

### Motivation: IDS00-J

Tainted flow analysis là ứng dụng trực tiếp của abstract interpretation vào việc kiểm tra **IDS00-J: Sanitize untrusted data passed across a trust boundary**.

**Câu hỏi cốt lõi:** Với chương trình đã cho, liệu **dữ liệu tainted** (từ user input) có thể **flow vào một function cần untainted data** không?

### Ba khái niệm nền tảng

|Khái niệm|Mô tả|Ví dụ|
|---|---|---|
|**Source (nguồn tainted)**|Nơi dữ liệu untrusted đi vào|`fgets()`, `reader.next()`, network input|
|**Sink (đích untainted)**|Function/vị trí chỉ chấp nhận trusted data|`printf()`, `stmt.executeQuery()`, `strcpy()`|
|**Sanitizer**|Function làm sạch data, chuyển tainted → untainted|Input validation, prepared statements|

### Quy tắc propagation

```
1. User input → TAINTED
2. x = tainted_var         → x = TAINTED (data-dependency truyền taint)
3. x = sanitizer(tainted)  → x = UNTAINTED (sanitizer loại bỏ taint)
4. Nếu tainted data đến sink yêu cầu untainted → BÁO LỖI (FAIL)
```

### Biểu diễn bằng constraint system

Mỗi assignment `x = y` sinh ra constraint `q_y ≤ q_x` (qualifier của y ≤ qualifier của x).

**Partial order:** `untainted ≤ tainted` (untainted "nhỏ hơn" hay "an toàn hơn" tainted)

**Axioms:**

- `tainted ≤ α` nếu α là output của source (ví dụ `fgets()`)
- `β ≤ untainted` nếu β là input của sink yêu cầu untainted (ví dụ `printf()`)

> [!example] Ví dụ Format String Attack
> 
> ```c
> // Axioms:
> // printf() chỉ nhận untainted: printf(untainted char *p)
> // fgets() luôn trả tainted: tainted char *fgets(...)
> 
> α char *name = fgets(..., some_network);  // α = tainted
> β char *x = name;                         // β phụ thuộc α
> printf(x);                                // x phải untainted
> ```
> 
> **Constraints:**
> 
> - `tainted ≤ α` (fgets là source)
> - `α ≤ β` (data-dependency)
> - `β ≤ untainted` (printf yêu cầu untainted)
> 
> **Kết quả:** `tainted ≤ α ≤ β ≤ untainted` → **FAIL** vì `tainted ≤ untainted` là bất hợp lệ (untainted < tainted trong partial order)

### Ví dụ SQL Injection trên CFG

```java
void func(int x, int y, int z, int n) {
    String input = reader.next();          // → TAINTED
    String sqlString = "";                  // → untainted
    if (Math.pow(x,n) + Math.pow(y,n) == Math.pow(x,n)) {
        sqlString = input;                  // → TAINTED (nhánh này)
    } else {
        sqlString = "SELECT *";             // → untainted (nhánh này)
    }
    ResultSet rs = stmt.executeQuery(sqlString); // Sink: phải untainted
}
```

**Context insensitive analysis:** Cả hai nhánh của if-else đều được xét → `sqlString` có thể tainted → báo lỗi (FAIL).

**Context sensitive analysis (path sensitivity):** Xét từng path riêng lẻ:

- Path `if = true`: `sqlString = tainted` → FAIL (có lỗi thật)
- Path `if = false`: `sqlString = "SELECT *"` = untainted → safe

Kết quả cuối: **có vulnerability** trên nhánh if-true. Và thực tế điều kiện `Math.pow(x,n) + Math.pow(y,n) == Math.pow(x,n)` là **Fermat's Last Theorem** — không bao giờ đúng với số nguyên → infeasible path! Context sensitive analysis phát hiện được điều này.

### Ứng dụng cho Privacy Analysis

Tainted flow analysis cũng áp dụng cho **privacy**: thay vì "tainted = từ user", ta có "tainted = private/sensitive data". Kiểm tra xem private data có flow ra ngoài (network, log) không.

---

## Phần VII: Context Sensitivity vs Insensitivity

### Vấn đề với function calls

Khi program có **function calls**, phân tích trở nên phức tạp. Mỗi call site tạo ra flows:

- Từ caller's data → callee's argument
- Từ callee's return value → caller's variable

### Context Insensitive: ví dụ false positive

```c
α char *a = fgets(...);          // a = tainted input
β char *b = id(a);               // gọi id với tainted argument
ω char *c = id("hi");            // gọi id với untainted "hi"
printf(c);                       // printf yêu cầu untainted
δ char *id(γ char *x){
    return x;
}
```

**Context insensitive:** Tất cả calls đến `id()` dùng **chung** một set constraint:

```
tainted ≤ α,  α ≤ γ,  γ ≤ δ,  δ ≤ β    (từ call id(a))
untainted ≤ γ                             (từ call id("hi"), "hi" là untainted)
γ ≤ δ                                     (redundant)
δ ≤ ω,  ω ≤ untainted                    (printf yêu cầu untainted)
```

**Giải hệ:** `tainted ≤ α ≤ γ` và `untainted ≤ γ` → nhưng cũng cần `δ ≤ ω ≤ untainted` trong khi `γ ≤ δ` và `tainted ≤ γ` → **No solution** → **Alarm!**

Nhưng thực tế **không có lỗi thật** — `c` được assign từ `id("hi")` hoàn toàn untainted, không liên quan đến `b = id(a)`. Đây là **false positive** do context insensitivity: hai call sites bị trộn lẫn trong cùng hệ constraint.

### Context Sensitive: giải quyết bằng call site labeling

**Context sensitive analysis** phân biệt các call sites bằng cách gán label cho mỗi lần gọi:

```c
α  char *a = fgets(...);
β  char *b = id_1(a);      // Call site 1
ω  char *c = id_2("hi");   // Call site 2
printf(c);
```

Tạo ra **hai hệ constraint độc lập**:

**Call site 1 (id_1):**

```
tainted ≤ α,  α ≤ γ_1,  γ_1 ≤ δ_1,  δ_1 ≤ β
```

→ Giải được: α = β = γ_1 = δ_1 = tainted ✓

**Call site 2 (id_2):**

```
untainted ≤ γ_2,  γ_2 ≤ δ_2,  δ_2 ≤ ω,  ω ≤ untainted
```

→ Giải được: ω = γ_2 = δ_2 = untainted → printf(c) là safe ✓

**Kết quả:** Cả hai hệ đều giải được → **Không có alarm** → phân tích chính xác hơn.

### Trade-off: Precision vs Scalability

||Context Insensitive|Context Sensitive|
|---|---|---|
|**Precision**|Thấp hơn — nhiều false positive|Cao hơn — ít false positive hơn|
|**Scalability**|Tốt — ít constraint hơn|Kém hơn — constraint graph lớn hơn|
|**Độ phức tạp**|Đơn giản hơn|Phức tạp hơn (path sensitivity còn khó hơn nữa)|

> [!tip] Compromises thực tế
> 
> - Chỉ áp dụng context sensitivity cho **một số critical calls** (không phải tất cả)
> - Context sensitivity chỉ đến **một độ sâu nhất định** (call depth limit)
> - **Flow sensitivity** (phân biệt thứ tự statements) cũng tăng precision nhưng giảm scalability
> - **Path sensitivity** (phân biệt cả feasibility của path) là đắt nhất nhưng chính xác nhất

==Đây là trade-off cốt lõi trong mọi static analysis tool thực tế: tăng precision → nhiều false negatives hơn sẽ bị bắt, nhưng cũng nhiều false positives hơn, và tool chạy chậm hơn.==

---

## Phần VIII: Interval Analysis

### Motivation

Interval analysis là ứng dụng của abstract interpretation để phát hiện **integer overflow** và **array out-of-bounds access** — liên quan trực tiếp đến INT32-C và ARR30-C.

### Abstract Domain: Interval

**Interval analysis** tính toán cho mỗi integer variable một **lower bound và upper bound** cho các giá trị có thể của nó.

- Abstract domain: tập hợp các interval `[a, b]` (bao gồm cả `[-∞, +∞]`)
- Interval lớn nhất mặc định: `[-∞, +∞]`

### Ví dụ phân tích step-by-step

```java
int x = 1;
while (x < 10000) {
    x = x + 1;
}
// Câu hỏi: liệu có integer overflow không?
```

**CFG:**

```
Node 1: x = 1
Node 2: (check) x < 10000?  → True → Node 3; False → Node 4
Node 3: x = x + 1  → back to Node 2
Node 4: (exit)
```

**Constraint system:**

```
x_1 = [1, 1]                               (khởi tạo)
x_2 = (x_1 ∪ x_3) ∩ [-∞, 9999]           (loop head: merge init và back-edge, filter by condition)
x_3 = x_2 + [1, 1]                        (x = x + 1, arithmetic on intervals)
x_4 = (x_1 ∪ x_3) ∩ [10000, +∞]          (exit: x >= 10000)
```

**Giải iteratively từ ∅:**

|Iteration|x_1|x_2|x_3|x_4|
|---|---|---|---|---|
|0|[1,1]|∅|∅|∅|
|1|[1,1]|[1,1]|∅|∅|
|2|[1,1]|[1,1]|[2,2]|∅|
|3|[1,1]|[1,3]|[2,3]|∅|
|4|[1,1]|[1,3]|[2,4]|∅|
|...|...|...|...|...|
|k|[1,1]|[1,9999]|[2,10000]|[10000,10000]|

Khi tất cả intervals không thay đổi nữa → **fixed point** đạt được.

**Kết quả:** `x_2 = [1, 9999]` và `x_3 = [2, 10000]`. Cả hai đều nằm trong range của `int` → **không có overflow**!

### Vấn đề: Convergence chậm với loops

Loop chạy 10000 lần → cần ~10000 iterations để đạt fixed point. Với loop lớn hơn (ví dụ `x < Integer.MAX_VALUE`) → **không hội tụ được**.

### Widening — Kỹ thuật tăng tốc

**Widening** là cách "mở rộng nhanh" interval để đạt fixed point nhanh hơn, chấp nhận mất một chút precision.

**Ý tưởng:** Thay vì chờ convergence tự nhiên, ngay khi interval bắt đầu tăng về một phía, ta **widening lên ±∞** luôn.

**Ví dụ widening sau 2 iterations:**

```
x_2 sau iteration 1: [1, 1]
x_2 sau iteration 2: [1, 2]  ← upper bound đang tăng

Widening: mở rộng upper bound lên +∞ ngay
x_2 = [1, +∞]
```

**Sau widening:**

```
x_2 = [1, +∞]  ∩  [-∞, 9999]  =  [1, 9999]   ← apply loop condition
x_3 = [1, 9999] + [1, 1]      =  [2, 10000]
x_4 = ([1,1] ∪ [2,10000]) ∩ [10000, +∞] = [10000, 10000]
```

→ Fixed point đạt được ngay! Kết quả tương tự nhưng nhanh hơn nhiều.

> [!warning] Widening có thể làm mất precision Widening là overapproximation — interval rộng hơn thực tế. Có thể dẫn đến false positive (báo overflow khi thực ra không có). Đây là trade-off giữa **efficiency** và **precision** trong static analysis.

---

## Phần IX: Tóm tắt Pros/Cons của Static Analysis

|Ưu điểm|Nhược điểm|
|---|---|
|Phân tích toàn bộ code paths — kể cả paths hiếm gặp|**False positives** — báo lỗi không thật|
|Không cần chạy chương trình|**False negatives** — bỏ sót lỗi thật (với unsound analysis)|
|Có thể chứng minh **absence of errors** (với sound analysis)|Khó dùng nếu không phải chuyên gia static analysis|
|Tự động — áp dụng được cho codebase lớn|Với codebase lớn/phức tạp: nhiều false positive hơn|
|Tìm lỗi tại vị trí chính xác trong code|Solver limitations với non-linear arithmetic|

---

## Bài tập trong slide

### Exercise 1: CFG + Dependency Graph

**Đề:** Vẽ CFG của `SQLInjectionNoncompliant2.java`, xác định data-dependency và control-dependency.

> [!tip] Gợi ý Mỗi statement là một node. Sequence → edge thẳng. If/while → branching node với hai edges (true/false). Data-dependency: tìm các cặp (stmt A, stmt B) mà B đọc giá trị A đã ghi. Control-dependency: nhánh if/while → tất cả statements bên trong là control-dependent vào condition đó.

**Kết quả mẫu (từ bài tập):**

- Data-dependency: `username (L17) → sqlString (L32)` — sqlString phụ thuộc vào username
- Data-dependency: `pwd (L31) → sqlString (L32)` — sqlString phụ thuộc vào pwd
- Control-dependency: `connection == null (L27) → L31–L41` — toàn bộ SQL logic chỉ chạy khi `connection != null`
- Control-dependency: `!rs.next() (L35) → throw (L36)` — exception chỉ throw khi query không ra kết quả

### Exercise 2 (implicit): Tainted Flow Analysis

**Đề:** Áp dụng tainted flow analysis trên CFG của `SQLInjectionNoncompliant2.java`, xác định variables nào là tainted.

> [!tip] Gợi ý Source: `reader.next()` (username và password từ user). Sanitizer: `hashPassword()` (nếu coi là sanitizer). Sink: `stmt.executeQuery(sqlString)` (phải untainted). Trace: `username` → tainted; `pwd` = hashPassword(password) → untainted (nếu hash coi là sanitizer); `sqlString = ... + username + ... + pwd` → tainted (vì username tainted). Kết luận: `stmt.executeQuery(sqlString)` nhận tainted input → **FAIL**.

---

## Tóm tắt & Takeaways

- **CFG** là nền tảng của mọi static analysis — nodes là statements, edges là control flow. Cần vẽ được CFG cho bất kỳ đoạn code nào.
- **Data-dependency** (B phụ thuộc dữ liệu từ A) và **control-dependency** (A quyết định xem B có chạy không) là hai loại dependency quan trọng trong dependence graph.
- **Abstract Interpretation** là framework tổng quát: chọn abstract domain → abstract program → giải constraints. Abstraction phải **sound** (overapproximation).
- **Tainted Flow Analysis**: source → tainted, sanitizer → untainted, sink phải untainted. Biểu diễn bằng **constraint system** `q_y ≤ q_x` cho mỗi assignment `x = y`.
- ==**Context insensitive** trộn lẫn các call sites → **false positive**. **Context sensitive** tách biệt từng call site → chính xác hơn nhưng đắt hơn.==
- **Interval Analysis**: tính interval `[min, max]` cho mỗi integer variable, giải iteratively đến fixed point. Dùng **widening** để tăng tốc convergence với loops.
- **Trade-off cơ bản trong static analysis**: Precision ↑ → Scalability ↓ → False positive ↓ → False negative ↓. Không có cách nào đạt tất cả cùng lúc.

## Liên kết kiến thức

- [[Common Coding Vulnerabilities]]
- [[Defensive Coding Java — IDS Rules]]
- [[Defensive Coding Concurrency và Code Review]]
- [[Security Testing Foundations]]
- [[Symbolic Execution]]
- [[Software Model Checking]]
- [[Theorem Proving và Hoare Logic]]
- [[SQL Injection Prevention]]
- [[Integer Overflow và INT32-C]]
- [[Taint Analysis Tools — FindBugs, SonarQube]]
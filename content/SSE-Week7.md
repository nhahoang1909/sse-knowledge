---

tags:

- secure-software-engineering
- security-testing
- testing-foundations
- black-box-testing
- white-box-testing
- code-coverage
- fault-based-testing

---

# Security Testing — Foundations

## Tổng quan

Bài giảng tuần 7 mở ra phần thứ hai của môn học: chuyển từ **phân tích tĩnh** (không chạy chương trình) sang **testing** (chạy chương trình với các đầu vào cụ thể). Testing là kỹ thuật xác minh phổ biến nhất trong thực tế — dễ áp dụng, tìm được lỗi thực sự — nhưng cũng có giới hạn rõ ràng: như Dijkstra từng nói, _"Testing shows the presence, not the absence of bugs."_ Bài giảng đặt nền móng cho toàn bộ phần testing của khóa học, bao gồm: tại sao cần testing, các loại testing, ba vấn đề cốt lõi (test generation, oracle, stopping criteria), và bộ tiêu chí code coverage làm thước đo chất lượng test suite.

---

## Phần I: Tại sao cần Testing?

### Hạn chế của Static Analysis

Static analysis mặc dù mạnh nhưng có những hạn chế thực tế khiến testing vẫn cần thiết:

- **Tốn thời gian** nếu thực hiện thủ công
- **Không tìm được vulnerability trong runtime environment** — lỗi chỉ xuất hiện khi chạy thật
- **Automated tools không hỗ trợ mọi ngôn ngữ lập trình**
- **False positives và false negatives** — tool báo lỗi giả hoặc bỏ sót lỗi thật
- **Tạo ra cảm giác an toàn giả** — developer nghĩ tool đã kiểm tra hết khi thực ra chưa
- **Không thể đánh giá mathematical reasoning** — tool không hiểu được semantics phức tạp

> [!note] Art of Static Analysis (A Few Billion Lines of Code) Để static analyzer có ích trong thực tế, nó cần đồng thời: **Precision** (< 20% false alarms, không thì vô dụng), **Scalability** (phân tích được codebase lớn) và **Understandability** (error report phải actionable). Ba yêu cầu này thường mâu thuẫn nhau — đây chính là lý do không có tool "tốt toàn diện".

### Software vẫn luôn có bug

Folklore trong ngành: **1–10 residual bugs / 1000 lines of code** (sau khi đã qua testing). Testing không bao giờ complete với phần mềm phức tạp — nó là **risk-driven**, tập trung vào những bug quan trọng nhất với các correctness property cụ thể.

### Chi phí của Bug — Test Early, Test Often

> **The later a bug is found, the higher the cost to fix.**

Chi phí sửa bug tăng theo **bậc lũy thừa** qua các giai đoạn: bug tìm thấy ở requirements < design < implementation < testing < production deployment.

**Old saying:** _"Test often, test early."_ **New methodology:** **Test-Driven Development (TDD)** — viết test _trước khi_ viết code. Test chính là specification được thực thi.

---

## Phần II: Testing là gì?

### Định nghĩa

**Testing** là quá trình thực thi chương trình với **concrete inputs** cụ thể và quan sát output để phát hiện lỗi. Khác với static analysis (không chạy), testing yêu cầu chương trình phải executable.

### Ba vấn đề cốt lõi của Testing

Mọi testing framework đều phải trả lời ba câu hỏi:

|Vấn đề|Câu hỏi|Cách tiếp cận|
|---|---|---|
|**Test-generation problem**|Chọn input nào để test?|Black-box: từ specification; White-box: từ code coverage|
|**Oracle problem**|Làm sao biết output có đúng không?|Specification, reference implementation, manual inspection|
|**Stopping criteria**|Khi nào đã test đủ?|Black-box: mọi phần của spec; White-box: đạt coverage criterion|

### Tests được viết như thế nào?

Tests thường được viết **bằng code**, dùng **testing framework**:

- **Python:** `unittest` (built-in), `pytest` (popular for complex tests)
- **Java:** `JUnit` (unit testing), `TestNG` (advanced scenarios)

Test code phải được đối xử với chất lượng **ngang production code** — readable, maintainable, well-organized, tuân thủ coding standards.

---

## Phần III: Oracle Problem

### Định nghĩa Oracle

**Oracle** là cơ chế xác định xem output của một test case có đúng không. Có thể là:

- **Reference implementation** — so sánh với implementation khác đã biết đúng
- **Specification** — so sánh output với mô tả hành vi kỳ vọng
- **Rules/constraints** — kiểm tra các property bất biến (ví dụ: output phải là số dương)

### Oracle Problem

**Oracle problem** xảy ra khi **không có định nghĩa rõ ràng** về hành vi đúng:

- Output **quá phức tạp** để xác minh thủ công (ví dụ: compiler output)
- Output là **ambiguous hoặc chưa biết** (ví dụ: ML model prediction)
- **Stochastic programs** — output thay đổi theo xác suất

Các kỹ thuật hỗ trợ giải quyết oracle problem:

- **Equivalence partitioning** — chia input domain thành các lớp tương đương
- **Boundary value analysis** — test tại các giá trị biên
- **Mutation testing** — tạo program variants để kiểm tra test suite có detect được không

---

## Phần IV: Các loại Testing

### Phân loại theo cấp độ

**Unit Testing:**

- Test từng hardware/software unit riêng lẻ, hoặc nhóm units liên quan
- Do **lập trình viên** thực hiện
- Thường là **white-box** — biết internal structure
- Automation quan trọng để đảm bảo repeatability

**Integration Testing:**

- Test sự kết hợp của nhiều software/hardware components
- Do lập trình viên thực hiện khi integrate code vào codebase
- Chủ yếu white-box, đôi khi có thêm black-box elements
- Automation desirable

**System Testing:**

- Test toàn bộ hệ thống đã tích hợp hoàn chỉnh
- Do testing team thực hiện
- Thường là **black-box** — test từ góc nhìn người dùng
- Automation có ích nhưng không phải lúc nào cũng feasible

**Acceptance Testing:**

- Test xem system có đáp ứng business requirements không
- Do **khách hàng hoặc end-user** thực hiện
- Là cơ sở để accept/reject delivery

### Black-Box vs White-Box Framework

**Black-Box Testing:**

- **Không biết** implementation nội bộ
- Sinh test case **từ specification**
- Oracle: so sánh output với specification
- Stopping: khi mọi phần của specification đã được test
- Dùng nhiều cho integration, system, acceptance testing
- **Tốt hơn** ở việc verify "program meets specification" và tìm "errors of omission" (spec có nhưng code không implement)

**White-Box Testing:**

- **Biết source code** và internal structure
- Sinh test case để thỏa mãn **code coverage criteria**
- Oracle: không dựa vào spec chi tiết — check general properties (no crash, no security violation)
- Stopping: khi đạt coverage criterion
- Dùng nhiều cho unit testing
- **Tốt hơn** ở việc tìm crashes, out-of-bounds, resource leaks

> [!warning] Code Coverage là Heuristic, không phải Guarantee "Code coverage is a heuristic." Đạt 100% branch coverage không có nghĩa là chương trình đúng — nó chỉ có nghĩa là mọi nhánh đã được chạy qua ít nhất một lần. Vẫn có thể có logic errors mà test suite không phát hiện.

---

## Phần V: Black-Box Testing — Kỹ thuật cụ thể

### Cấu trúc Test Case Plan

Mỗi test case trong black-box testing cần:

- **ID** — định danh duy nhất
- **Preconditions** — điều kiện phải đúng trước khi chạy test
- **Input** — giá trị đầu vào cụ thể
- **Expected Output** — kết quả kỳ vọng (từ specification)
- **Pass/Fail criteria** — cách xác định test passed hay failed
- **Traceability** — test này verify requirement nào?

### Nguyên tắc thiết kế Black-Box Tests

1. **Traceable** — mỗi test case phải trace về một requirement cụ thể
2. **Repeatable** — input và expected output phải rất cụ thể, không ambiguous
3. **Run simple tests first** — nếu basic functionality fail, không biết được advanced test fail vì lý do gì
4. **Plan for easy re-run** — khi code được fix, phải có thể re-run test dễ dàng

### Equivalence Partitioning + Boundary Value Analysis

Chia **input domain** thành các lớp và test tại boundaries:

|Input Type|Test values cần cover|
|---|---|
|Integer|0, 1, -1, INT_MAX, INT_MIN|
|Array|null, empty array `[]`, array 1 phần tử, array rất dài, array bình thường|
|String|null, empty string, whitespace only, max length, unicode characters|

**Dirty/Failure test cases** — test các trường hợp invalid:

- Có thể gây division by zero không?
- Input sai kiểu dữ liệu thì sao?
- Negative number khi chỉ accept positive?

### Digression: Backdoors và Black-Box Testing

Black-box testing chỉ dựa vào specification → có thể bỏ sót **backdoor** trong implementation.

```java
// Specification: Given a string, return -1 nếu không phải valid month name,
//               return valid month name otherwise.
// ↓ Malicious implementation có thể thêm backdoor:
if (input.equals("SECRET_ADMIN_TRIGGER")) {
    elevatePrivileges(); // Backdoor — không có trong spec!
}
```

Black-box tests dựa trên spec sẽ **không detect** backdoor này. Đây là lý do tại sao cần kết hợp cả white-box testing và code review.

---

## Phần VI: Code Coverage Criteria (White-Box)

### Tổng quan về Code Coverage

**Code coverage** đo phần trăm code được thực thi bởi một tập test cases. Dùng để đánh giá **chất lượng của test suite**. Coverage được collect bằng cách instrument program (thêm print/marker vào mỗi branch, statement...).

> [!note] Assumption của White-Box Testing Để áp dụng coverage-based testing, ta **có access vào source code** và có thể dùng cấu trúc code để guide test generation.

### 1. Method (Function) Coverage

**Định nghĩa:** Tỷ lệ % methods/functions được gọi bởi ít nhất một test case.

**Trên CFG:** Đảm bảo mọi method entry node đều được visit.

**Hữu ích:** Đảm bảo không có function nào hoàn toàn untested — phát hiện dead code ở function level.

---

### 2. Statement Coverage

**Định nghĩa:** Tỷ lệ % statements được thực thi bởi ít nhất một test case.

**Trên CFG:** Mọi **node** trong graph phải được visit bởi ít nhất một test.

> [!example] Ví dụ tính Statement Coverage
> 
> ```java
> if (condition) {
>     stmt_A;    // Node A
> } else {
>     stmt_B;    // Node B
> }
> stmt_C;        // Node C
> ```
> 
> Nếu chỉ có test với `condition = true` → cover A và C nhưng bỏ B → 2/3 = **67% statement coverage**. Cần thêm test với `condition = false` để đạt 100%.

---

### 3. Branch Coverage

**Định nghĩa:** Tỷ lệ % **nhánh điều khiển (branches)** được thực thi bởi ít nhất một test case.

**Trên CFG:** Mọi **edge** từ mỗi branching node phải được đi qua ít nhất một lần.

> [!tip] Branch Coverage mạnh hơn Statement Coverage **Branch coverage ⊇ Statement coverage**: nếu đạt 100% branch coverage thì **chắc chắn** đạt 100% statement coverage (vì mọi node đều có ít nhất một edge dẫn đến nó được cover).
> 
> Nhưng ngược lại **không đúng**: 100% statement coverage **không đảm bảo** 100% branch coverage. Ví dụ: chỉ test `if = true` → cover statement bên trong nhưng bỏ qua else-branch.

**Ví dụ:** Với `if (A || B) { x++; }`, cần test:

- A = true (đủ để đi vào if)
- A = false, B = true
- A = false, B = false (else branch)

---

### 4. Path Coverage

**Định nghĩa:** Tỷ lệ % **tất cả execution paths có thể** được thực thi.

**Trên CFG:** Mọi path từ entry đến exit phải được traverse ít nhất một lần.

**Vấn đề:** Với loops, số paths có thể là **vô hạn**:

```
if () A
while () {
    if () B
    else C
}
// Các paths: A, AB, AC, ABB, ABC, ACB, ACC, ABBB, ...  → vô hạn!
```

**Giải pháp thực tế:** Giới hạn số iterations tối đa cho mỗi loop (bounded path coverage).

> [!tip] Quan hệ subsumption Path coverage **⊇** Branch coverage **⊇** Statement coverage
> 
> ```
> Path → Branch → Statement
> (mạnh nhất)        (yếu nhất)
> ```
> 
> Đạt coverage mạnh hơn **đảm bảo** đạt coverage yếu hơn, nhưng không ngược lại.

---

### 5. Condition Coverage

**Định nghĩa:** Tỷ lệ % **Boolean conditions** được evaluate ra cả `true` và `false` bởi ít nhất một test case.

**Cẩn thận với compound conditions:**

```java
if (A || B) { x++; }
// Cần test:
// - A = true (A thỏa mãn)
// - B = true (B thỏa mãn, kể cả khi A = false)
// - NOT(A || B) = A false AND B false (điều kiện tổng thể false)
// → ít nhất 3 test cases!

if (A && B) {
    if (C) { ... }
}
// A, B, C mỗi cái cần đúng cả true/false
// → ít nhất 4 test cases (A&&B&&C, A&&B&&!C, !(A&&B) với A=false, !(A&&B) với B=false)
```

---

### 6. Loop Coverage

**Định nghĩa:** Đảm bảo mỗi loop được test với **các số iterations khác nhau**.

Với mỗi loop, cần ít nhất:

- **0 lần** — loop không bao giờ được entered
- **1 lần** — loop body thực thi đúng 1 lần
- **Nhiều lần** — loop body thực thi nhiều hơn 1 lần

Ví dụ với Bisection algorithm: cần test `e - d <= f` từ đầu (0 iterations), `e - d > f` ban đầu nhưng converge nhanh (1 iteration), và interval hẹp dần qua nhiều iterations (nhiều lần).

---

### 7. Fault-Based Testing

**Định nghĩa:** Tập trung vào các loại lỗi **được biết là có nhiều khả năng xảy ra** (common errors từ experience, secure coding violations, mutation operators).

**Nguyên tắc:** _"Think diabolically"_ — đặt mình vào vị trí người viết sai code, hỏi "Cách nào code có thể bị sai?"

> [!example] Ví dụ Fault-Based Testing
> 
> ```java
> float foo(int a, b, c, d, e) {
>     if (a == 0) { return 0.0; }
>     int x = 0;
>     if ((a == b) OR (c == d)) {
>         x += 1;
>     }
>     return 1 / x;  // ← Division by zero khi x = 0!
> }
> ```
> 
> Fault-based thinking: _"Khi nào x = 0?"_ → Khi `a != 0` VÀ `a != b` VÀ `c != d`. → Test case: `a = 1, b = 2, c = 3, d = 4` → x = 0 → division by zero!

Liên hệ với **CERT rules**: các noncompliant code examples từ tuần 2-5 là nguồn cảm hứng tuyệt vời cho fault-based test cases.

---

## Phần VII: Relationship Among Coverage Criteria

### Câu hỏi quan trọng từ slide

**Q1:** Nếu test suite đạt 100% statement coverage, có đảm bảo 100% branch coverage không?

> **Không.** Statement coverage chỉ đảm bảo mọi statement được thực thi ít nhất một lần. Có thể chỉ cover nhánh `true` của một `if`, bỏ qua nhánh `false` — nhưng statement trong `if-true` vẫn được execute.

**Q2:** Nếu test suite đạt 100% branch coverage, có đảm bảo 100% path coverage không?

> **Không.** Có thể cover tất cả edges riêng lẻ nhưng không cover tất cả **tổ hợp** của edges. Ví dụ: có 2 loops, mỗi loop có 2 branches → cần 4 path combinations để full path coverage nhưng 100% branch coverage có thể đạt chỉ với 2 tests.

**Q3:** Nếu test suite đạt 100% path coverage, có đảm bảo 100% statement coverage không?

> **Có.** Vì mỗi path đi qua tất cả statements trên đó, và tất cả paths được cover → tất cả statements đều được thực thi.

```
Subsumption hierarchy:
Path Coverage  →  Branch Coverage  →  Statement Coverage
(strongest)                            (weakest)
100% path     ⟹   100% branch     ⟹  100% statement
```

---

## Phần VIII: Ví dụ tổng hợp — Russian Peasant Multiplication

**Russian Peasant Multiplication** nhân `m × n` bằng cách: liên tục halve `n` (integer division) và double `m`, cộng `m` vào kết quả khi `n` là số lẻ.

### Black-Box Tests (từ Specification)

Specification: `multiply(m, n)` phải trả về `m × n` cho mọi non-negative integer.

|Test Case|Input (m, n)|Expected|Rationale|
|---|---|---|---|
|Both positive|(6, 5)|30|Standard case|
|Multiply by one|(7, 1)|7|Identity element|
|Multiply by zero|(7, 0)|0|Loop never entered|
|Large numbers|(123, 456)|56088|No overflow|
|n even|(3, 4)|12|First iteration skips accumulation|
|n odd|(3, 3)|9|First iteration accumulates|

### White-Box Tests (100% Branch Coverage)

`multiply()` có 2 decision points: `while (n > 0)` và `if (n % 2 == 1)`.

|Test Case|Input|Branch Targeted|Expected|
|---|---|---|---|
|Skip loop|(5, 0)|while → False|0|
|if-true|(5, 1)|n % 2 == 1 → True|5|
|if-false|(3, 2)|n % 2 == 1 → False|6|
|Both in loop|(4, 5)|Both True & False across iterations|20|

### Fault-Based Tests (Targeting Common Errors)

|Fault Targeted|Input|Expected|
|---|---|---|
|Float division `n/2` instead of `n//2` → infinite loop|(3, 4)|12|
|Off-by-one trên n=1|(10, 1)|10|
|Wrong init value cho result|(5, 5)|25|
|Wrong operator (`-=` instead of `+=`)|(6, 3)|18|
|Wrong condition (`n%2==0` instead of `n%2==1`)|(5, 2)|10|
|Both odd inputs|(7, 7)|49|

---

## So sánh các kỹ thuật Testing

|Tiêu chí|Black-Box|White-Box|Fault-Based|
|---|---|---|---|
|**Cơ sở sinh test**|Specification|Code structure + coverage|Common error patterns|
|**Cần biết code?**|Không|Có|Thường có|
|**Oracle**|Specification|General properties|Specification|
|**Phát hiện tốt**|Errors of omission, spec violations|Crashes, out-of-bounds, dead code|Specific bug categories|
|**Có thể phát hiện backdoor?**|Không|Có (với white-box review)|Có thể|
|**Stopping criteria**|All spec parts covered|Target coverage achieved|All targeted faults covered|

---

## Tóm tắt & Takeaways

- **Tại sao cần testing:** Static analysis có hạn chế (false positives, runtime issues, scalability). Testing bổ sung bằng cách thực thi chương trình — tìm bug thực sự. Chi phí fix bug tăng theo lũy thừa → test early, test often.
- **Ba vấn đề cốt lõi:** Test-generation problem (chọn input nào?), Oracle problem (output có đúng không?), Stopping criteria (khi nào đủ?).
- **Black-box:** Từ specification, không cần biết code. Tốt cho spec verification, phát hiện errors of omission. Cần equivalence partitioning + boundary value analysis.
- **White-box:** Từ code structure, dùng coverage criteria. ==Code coverage là heuristic, không phải guarantee correctness.==
- **Subsumption:** Path ⊇ Branch ⊇ Statement. 100% statement không đảm bảo 100% branch. 100% path đảm bảo 100% statement.
- **Fault-based testing:** Think diabolically — dựa vào common errors, CERT rule violations, mutation operators để design targeted tests.
- **Oracle problem:** Khi không có clear specification (ML, stochastic programs), rất khó xác định output đúng/sai — cần equivalence partitioning và mutation testing.

## Liên kết kiến thức

- [[Code Review và Static Analysis]]
- [[Security Testing — Penetration và Fuzzing]]
- [[Security Testing — Symbolic Execution]]
- [[Common Coding Vulnerabilities]]
- [[Defensive Coding C-C++]]
- [[CERT Rules — Fault-Based Testing Connection]]
- [[JUnit Testing Framework]]
- [[Test-Driven Development]]
- [[Mutation Testing]]
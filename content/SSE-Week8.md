---

tags:

- secure-software-engineering
- security-testing
- penetration-testing
- fuzzing
- AFL
- genetic-algorithm
- OWASP

---

# Security Testing — Penetration Testing và Fuzzing

## Tổng quan

Bài giảng tuần 8 tập trung vào hai kỹ thuật security testing thực chiến: **Penetration Testing** — chủ động tấn công hệ thống để tìm lỗ hổng thật — và **Fuzzing** — tự động tạo ra hàng loạt input bất thường để crash chương trình. Cả hai kỹ thuật đều trả lời câu hỏi cốt lõi: _"Làm sao tìm được những test inputs có thể khai thác vulnerability trong hệ thống phức tạp?"_ Điểm nhấn là sự tiến hóa từ brute-force random fuzzing → feedback-based fuzzing (AFL) → evolutionary fuzzing với Genetic Algorithm, mỗi bước thông minh hơn trong việc khám phá không gian input rộng lớn.

---

## Phần I: Bối cảnh — Câu hỏi Cốt lõi của Security Testing

### The Fundamental Question

> _"We don't know where the system vulnerabilities are. How do we find those test inputs which reveal system vulnerability?"_

**Với "simple" programs:** fault-based thinking, test boundaries, equivalence partitioning, test các error-prone inputs chuẩn (0, floats gần 0, empty/very large arrays, null...) là đủ.

**Với "complex" programs:** Inputs có thể là non-standard types — datafiles, network packets, binary protocols, texts. Các cách tiếp cận truyền thống không còn adequate. Đặc biệt trong security, inputs thường phi chuẩn và được thiết kế để exploit corner cases.

### Phân loại CVE theo type (2025)

Theo cvedetails.com, các vulnerability phổ biến nhất theo type bao gồm: **Overflow** (chiếm phần lớn nhất), **Memory corruption**, **XSS**, **SQL injection**, Directory traversal, CSRF, XXE... Điều này xác nhận: overflow và injection vẫn là mối đe dọa hàng đầu sau nhiều thập kỷ.

---

## Phần II: Penetration Testing

### Định nghĩa và Lịch sử

**Penetration testing** (pen testing) là hoạt động **chủ động tìm kiếm và khai thác vulnerability** trong một hệ thống hoàn chỉnh để đánh giá security của nó.

- **Lịch sử:** Năm 1967, báo cáo của Willis Ware là văn bản đầu tiên dùng thuật ngữ "penetration" trong ngữ cảnh này.
- **Bản chất:** Là **black hat activity** (hoạt động tấn công) được thực hiện **cho mục đích tốt** bởi một **red team** tách biệt.
- **Attacker model:** Pen tester có thể đóng vai outsider (ngoài firewall) hoặc insider (đã có một mức độ access nội bộ).
- **Phương tiện:** Kết hợp **ingenuity** (sáng tạo, kinh nghiệm) và **automated tools**.

### Các loại Penetration Testing

**Network/Infrastructure Pen Testing:**

- Mục tiêu: tìm vulnerability trong network infrastructure (servers, firewalls, routers, printers...)
- Công cụ điển hình: **NMap** (network mapper) — scan ports, xác định hosts và services đang chạy

**Web Application Pen Testing:**

- Mục tiêu: break vào web application và các components của nó (browser, applets, plugins, ActiveX...)
- Công cụ điển hình: **Wireshark** (phân tích protocol, detect SQL injection trong form submissions), **ZAP** (OWASP Zed Attack Proxy)

**Social Engineering Pen Testing:**

- Malicious actor lừa user để lấy sensitive data (username, password...)
- Kỹ thuật phổ biến nhất: **phishing** và các biến thể
- Biện pháp hiệu quả nhất: **social engineering tests** + **awareness programs**

**Physical Pen Testing:**

- Mô phỏng threat thực tế: pen tester cố gắng vượt qua physical barriers để access infrastructure
- Mục tiêu: lộ weakness của physical controls (locks, cameras, sensors, barriers...)

### Ba approach trong Pen Testing

|Approach|Kiến thức của attacker|Khi nào dùng|
|---|---|---|
|**White-box** (clear-box, glass-box)|Full knowledge về system|Internal security audit toàn diện|
|**Black-box**|Không có thông tin gì|Simulate external attacker|
|**Grey-box**|Partial knowledge hoặc internal access|Simulate insider threat hoặc leaked info|

> [!note] Trong black và grey-box pen testing Pen tester thường deploy một series of **known exploits** (trial and error approach) — dùng công cụ có sẵn như Metasploit, thử các exploit đã biết cho các vulnerability phổ biến.

### OWASP Top 10 — Mục tiêu chính của Web App Pen Testing

**OWASP Top 10 (2021):**

1. **A01** — Broken Access Control _(lên từ #5)_
2. **A02** — Cryptographic Failures _(lên từ Sensitive Data Exposure)_
3. **A03** — Injection _(xuống từ #1 — SQL, XSS, etc.)_
4. **A04** — Insecure Design _(NEW)_
5. **A05** — Security Misconfiguration
6. **A06** — Vulnerable and Outdated Components
7. **A07** — Identification and Authentication Failures _(xuống từ #2)_
8. **A08** — Software and Data Integrity Failures _(NEW — includes insecure deserialization)_
9. **A09** — Security Logging and Monitoring Failures
10. **A10** — Server-Side Request Forgery (SSRF) _(NEW)_

> [!tip] Thay đổi đáng chú ý từ 2017 → 2021 Broken Access Control vươn lên #1 thay thế Injection. Điều này phản ánh sự gia tăng của các ứng dụng cloud và microservice — access control phức tạp hơn và dễ misconfigure hơn. Injection (SQL, XSS) vẫn trong top 3 nhưng không còn số 1.

### Pros và Cons của Penetration Testing

|Ưu điểm|Nhược điểm|
|---|---|
|Kết quả **certain và reproducible** — không có false alarm|**Absence of penetration ≠ total security** — false negatives vẫn tồn tại|
|Kết quả "reassuring" — vulnerability thật được fix → cải thiện security thực sự|Hệ thống phải **retest mỗi lần thay đổi** (ví dụ: Heartbleed được introduce trong một commit không được test đầy đủ)|

---

## Phần III: Fuzzing

### Định nghĩa và Triết lý

**Fuzzing** (hay fuzz testing) là kỹ thuật testing tự động bằng cách cung cấp các input **invalid, unexpected, hoặc random** cho chương trình và quan sát xem nó có crash/exception không.

**Các loại fuzz input điển hình:**

- Strings rất dài hoặc hoàn toàn blank
- Maximum và minimum values cho integers
- Null characters, newline characters, semicolons
- Format string values (`%n`, `%s`...)

> **Essence of fuzzing:** _"Create random inputs, and see if they break things."_

**Lý do fuzzing hiệu quả:** Lập trình viên thường nghĩ theo hướng **logical/valid inputs** khi viết code. Fuzzing tìm những inputs mà programmer không nghĩ đến.

### Fuzzing Phases (Quy trình)

```
1. Identify target(s)       → Chương trình/function nào cần fuzz?
2. Identify inputs          → Input đi vào từ đâu? File, network, stdin?
3. Generate fuzzed data     → Dùng phương pháp nào để tạo input?
4. Execute fuzzed data      → Chạy chương trình với fuzzed input
5. Monitor for exceptions   → Theo dõi crash, exception, timeout
6. Determine exploitability → Crash này có khai thác được không?
```

**Vấn đề cốt lõi:** Brute-force fuzzing với random inputs mất rất nhiều thời gian để tìm complex bugs ẩn sâu trong chương trình. **Câu hỏi trung tâm:** Làm sao sinh fuzzed data một cách thông minh?

### 5 Phương pháp Sinh Fuzzed Data

#### 1. Mutational Fuzzing (Mutation-based)

**Ý tưởng:** Bắt đầu từ valid input (seed), áp dụng các phép biến đổi ngẫu nhiên để tạo variants.

**Không cần** hiểu format/structure của data.

**Các mutations điển hình:**

- **Bit flipping:** Lật ngẫu nhiên 1 hoặc nhiều bits
- **Byte substitution:** Thay thế bytes ngẫu nhiên
- **Append random data:** Thêm data ngẫu nhiên vào cuối

```
Input:  <test>Lets Fuzz</test>
         ↓ Bit Flipping
Output: <tes_>L' t$ F) zZ</teSt_
```

#### 2. Generational Fuzzing (Generation-based)

**Ý tưởng:** Hiểu file format/protocol, tạo input **từ đầu** (từ scratch) theo cấu trúc đã biết.

**Cần** hiểu format để model data structure → tạo inputs valid về structure nhưng có edge cases bất thường.

**Ví dụ: Peach Fuzzer cho HTTP protocol**

- Tạo XML file mô tả đầy đủ cấu trúc HTTP request (method, URI, headers, body...)
- Fuzzer generate inputs theo model này, systematic test mọi field với các edge case

> [!tip] So sánh Mutational vs Generational **Mutational:** Dễ setup (chỉ cần seed valid), nhưng có thể tạo ra input sai format hoàn toàn → bị reject sớm trước khi test được code phức tạp. **Generational:** Tốn công setup model, nhưng tạo được inputs "đúng format đủ để xử lý" → test được code sâu hơn.

#### 3. Feedback-based Fuzzing

**Ý tưởng:** Instrument chương trình để **thu thập coverage information** từ mỗi test case. Nếu một input tăng coverage → đưa nó vào seed corpus để tiếp tục mutate.

**Vòng lặp:**

```
Generate Test Cases → Execute → Collect Coverage Feedback → Repeat
```

**AFL (American Fuzzy Lop)** là công cụ nổi bật nhất:

- **Mutation-based:** Bắt đầu từ seed, build test cases qua mutation
- **Grey-box:** Dùng lightweight program instrumentation (không phải heavyweight constraint solving)
- **Fitness function:** Code coverage — input nào tăng branch coverage thì được giữ lại

**AFL đã tìm thấy bugs quan trọng** trong: PHP, OpenSSL, Firefox, và nhiều major free software projects khác.

#### 4. Evolutionary Fuzzing

**Ý tưởng:** Dùng các thuật toán tiến hóa (Genetic Algorithm, Simulated Annealing...) để **tiến hóa** test suite theo hướng tăng coverage.

**Biến bài toán test generation thành optimization problem.**

#### 5. White-box Fuzzing

Dùng symbolic execution hoặc constraint solving để sinh input có chủ đích — chi tiết ở tuần 9.

---

## Phần IV: Genetic Algorithm (GA) cho Fuzzing

### Cơ sở sinh học

GA mô phỏng quá trình **tiến hóa tự nhiên** (survival of the fittest). Được John Holland phát minh cho testing vào đầu thập niên 1970.

**Mapping từ biology sang testing:**

|Biology|Testing|
|---|---|
|Chromosome|Test input (individual)|
|Gene|Một phần của test input|
|Population|Tập hợp các test cases đang được evolve|
|Fitness|Mức độ "tốt" của test input (ví dụ: coverage đạt được)|
|Generation|Một vòng lặp của evolution|

### Thuật toán GA tổng quát

```
1. randomly initialize population(t=0)
2. determine fitness of population(t)
3. Repeat:
   a. select parents from population(t)         ← Selection
   b. perform crossover → population(t+1)        ← Crossover/Recombination
   c. perform mutation of population(t+1)        ← Mutation
   d. determine fitness of population(t+1)
   Until best individual is "good enough"
```

### Ba Genetic Operators

#### Selection Operator

**Ý tưởng:** Ưu tiên những individual tốt hơn (fitness cao hơn) để "pass on their genes".

**Tournament Selection** (điển hình):

1. Chọn ngẫu nhiên `k` individuals từ population
2. Cá thể có fitness cao nhất trong tournament được chọn làm parent
3. Repeat để chọn parent thứ hai

**Fitness function trong ví dụ slide:**

```java
static int getFitness(Individual individual) {
    int fitness = 0;
    for (int i = 0; i < individual.size(); i++) {
        fitness -= Math.abs(individual.getGene(i) - solution[i]);
    }
    return fitness; // Càng gần 0 càng tốt
}
```

Fitness = **accumulated difference** — tổng khoảng cách giữa từng gene của individual và solution. Fitness càng gần 0, individual càng tốt.

#### Crossover Operator (Recombination)

**Ý tưởng:** Kết hợp "genes" từ hai parents để tạo offspring (con).

**Single-point crossover:**

```
Parent 1: AAAA|BBBB    (cắt tại điểm ngẫu nhiên)
Parent 2: CCCC|DDDD
             ↓
Offspring: AAAA|DDDD   (nửa đầu từ P1, nửa sau từ P2)
```

Offspring là **random combination** của hai parents.

#### Mutation Operator

**Ý tưởng:** Với xác suất nhỏ, thay đổi ngẫu nhiên một số genes của offspring.

**Mục đích:**

- Duy trì **diversity** trong population
- Ngăn **premature convergence** (khi tất cả individuals giống nhau → bị kẹt ở local optimum)
- Mutation đơn lẻ = random walk; mutation + selection = directed evolution

```
Offspring: AAAA|DDDD
                ↓ Mutate gene tại vị trí ngẫu nhiên
Result:    AAXA|DDDD   (gene thứ 3 bị mutate thành X)
```

### AFL Mutation Strategy (cụ thể)

AFL dùng các mutations cụ thể:

- **Walking bit flips:** Flip 1–4 bits liên tiếp
- **Walking byte flips:** Flip 8-, 16-, hoặc 32-bit liên tiếp
- **Simple arithmetics:** Increment/decrement integer values trong input file
- **Known integers:** Thay thế integers bằng hardcoded set: `-1, 0, 256, 1024, INT_MAX-1, INT_MAX`

### Ví dụ: Evolve palindrome 64 ký tự

**Bài toán:** Dùng GA để generate một string 64 ký tự là palindrome.

**Chromosome:** String 64 ký tự **Fitness function:** Số cặp ký tự đối xứng matching:

```
F(S) = Σ match(S[i], S[63-i]) for i in [0, 31]
```

Fitness tối đa = 32 (tất cả 32 cặp đều match = palindrome hoàn hảo).

**Operators:**

- **Selection:** Tournament selection
- **Crossover:** Single-point crossover tại random index
- **Mutation:** Với xác suất `p_m ≈ 0.01`, replace character tại mỗi vị trí bằng random ASCII

---

## Phần V: Post-Fuzzing Analysis

Khi fuzzer tìm được crash, cần trả lời thêm:

1. **Input minimization:** Có thể rút gọn input thành dạng đơn giản hơn nhưng vẫn gây crash không? (Dễ debug hơn)
2. **Deduplication:** Hai inputs khác nhau có reveal cùng một bug không? (Tránh fix cùng bug nhiều lần)
3. **Root cause analysis:** Nguyên nhân gốc rễ của crash là gì? (Bug có thể observable xa điểm origin)
4. **Exploitability assessment:** Crash này có thể khai thác được không?
    - NullPointerException → Probably **not** exploitable
    - Buffer overflow → Probably **yes** exploitable

---

## Phần VI: So sánh Penetration Testing vs Fuzzing

|Tiêu chí|Penetration Testing|Fuzzing|
|---|---|---|
|**Tính tự động**|Bán tự động (có tool hỗ trợ)|Hoàn toàn tự động|
|**Kiến thức cần**|High (requires expertise)|Low (brute-force) đến Medium (evolutionary)|
|**Loại vulnerability**|Broad — bao gồm logic flaws, config, social engineering|Chủ yếu: crashes, memory corruption, input handling|
|**False positives**|Không (kết quả real)|Không (kết quả real)|
|**False negatives**|Có (không tìm được hết)|Có (không cover hết không gian input)|
|**Scale**|Phù hợp với một số component trọng yếu|Có thể scale với automation|
|**Khi nào dùng**|Pre-release, compliance, audit|Continuous development, CI/CD|

---

## Bài tập trong slide

### Exercise 1: Instrument for Statement Coverage với overhead tối thiểu

**Đề:** Instrument code để đo statement coverage với overhead tối thiểu. Nếu biết branch 1 được visit nhiều nhất, rồi đến 2, rồi 3 thì cần tối ưu thế nào?

> [!tip] Gợi ý **Ý tưởng cốt lõi:** Không cần instrument tất cả branches. Nếu biết N branches và instrument N-1 branches, có thể **suy luận** branch cuối từ việc N-1 branches không được trigger.
> 
> **Tối ưu performance:** Để branch được visit nhiều nhất (branch 1) **không bị instrument** — nó được suy luận ngầm. Chỉ instrument các branches ít phổ biến hơn (branch 2, 3). Kết quả: 80% calls không có overhead nào, chỉ 20% calls còn lại mới trigger probe execution.

### Exercise 2: GA sinh Palindrome 64 ký tự

**Đề:** Modify Genetic Algorithm để evolve bất kỳ palindrome 64 ký tự nào.

> [!tip] Gợi ý giải (tóm tắt) **Chromosome:** Array 64 chars. **Fitness:** `Σ match(S[i], S[63-i])` for i in [0,31], max = 32. **Selection:** Tournament. **Crossover:** Single-point. **Mutation:** Với `p_m = 0.01`, replace random char. Terminate khi fitness = 32.

---

## Tóm tắt & Takeaways

- **Pen testing** chủ động tấn công system để tìm vulnerability thật — không false positive nhưng không exhaustive. Cần retest sau mỗi thay đổi.
- **OWASP Top 10 (2021):** Broken Access Control (#1), Cryptographic Failures (#2), Injection (#3). Hai mục mới: Insecure Design và SSRF.
- **Fuzzing** = tự động generate invalid/unexpected inputs → monitor crash. Năm loại: Mutational, Generational, Feedback-based, Evolutionary, White-box.
- ==**AFL là grey-box fuzzer** — không phải black-box (có dùng program analysis) và không phải white-box (không dùng constraint solving nặng). Fitness = branch coverage.==
- **Genetic Algorithm** ánh xạ: chromosome=test input, fitness=coverage, selection+crossover+mutation = tiến hóa test suite hướng đến tăng coverage.
- **Ba GA operators:** Selection (ưu tiên individual tốt), Crossover (kết hợp hai parents), Mutation (duy trì diversity, tránh local optima).
- **Post-fuzzing:** Khi có crash cần minimize input, deduplicate bugs, xác định root cause, và đánh giá exploitability.

## Liên kết kiến thức

- [[Security Testing Foundations]]
- [[Symbolic Execution — Concolic Testing]]
- [[Common Coding Vulnerabilities]]
- [[OWASP Top 10]]
- [[Buffer Overflow Attack]]
- [[AFL American Fuzzy Lop]]
- [[Genetic Algorithm — Optimization]]
- [[Code Coverage Criteria]]
- [[Static Analysis]]
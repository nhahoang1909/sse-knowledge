---
Date: 28-01-2026
tags:
  - secure-software-engineering
  - software-development-process
  - security-requirements
  - threat-modeling
  - STRIDE
---

# Secure Software Engineering Process

## Tổng quan

Bài giảng tuần 1 đặt nền tảng cho toàn bộ môn học Secure Software Engineering bằng cách trả lời ba câu hỏi then chốt: 
(1) Đâu là nguồn gốc chính của software insecurity? 
(2) Quy trình phát triển phần mềm bao gồm những giai đoạn nào? 
(3) Security được tích hợp vào từng giai đoạn phát triển như thế nào? 
Thông điệp xuyên suốt là ==security không phải một bước riêng lẻ mà phải được đan xen vào mọi giai đoạn== của software development lifecycle (SDLC) — từ requirements đến maintenance. Theo khảo sát của Deloitte năm 2007, 87% respondent coi chất lượng phát triển phần mềm kém là mối đe dọa hàng đầu, minh chứng rằng "security is often a software issue".

## Phần I: Software và Security — Nguồn gốc của Insecurity

### Bối cảnh: Security là vấn đề của Software

Phần lớn các sự cố bảo mật đều liên quan đến lỗi phần mềm. Các case study nổi tiếng như **Heartbleed** (CVE-2014-0160) — lỗi buffer over-read trong OpenSSL — và **Shellshock** (CVE-2014-6271) — lỗi injection trong Bash — đều là hậu quả của lỗi lập trình, không phải lỗi thiết kế phần cứng hay cấu hình mạng.

### 5 nguồn gốc chính của Software Insecurity

Slide trình bày 5 nguồn gốc chính, tất cả đều xoay quanh "Software Insecurity" ở trung tâm:

**1. Complexities in the processing models (Độ phức tạp của mô hình xử lý)** Các kiến trúc phần mềm hiện đại như web-oriented hoặc service-oriented architecture tạo ra nhiều lớp tương tác phức tạp. Mỗi lớp (frontend, backend, database, API gateway, message queue...) đều là một bề mặt tấn công tiềm năng. Càng nhiều thành phần, càng nhiều điểm có thể bị khai thác.

**2. Faulty assumptions (Giả định sai lầm)** Kỹ sư thường đưa ra các giả định không chính xác về execution environment, input, hoặc output. Ví dụ: giả định rằng input luôn hợp lệ, rằng hệ điều hành sẽ luôn xử lý lỗi bộ nhớ, hoặc rằng network luôn đáng tin cậy. Những giả định này tạo ra lỗ hổng khi attacker cung cấp input nằm ngoài kỳ vọng.

**3. Flawed design/implementation (Lỗi thiết kế/triển khai)** Bao gồm: interface lỗi, thiếu **input validation**, thiếu **error handling**, thiếu **exception handling**. Đây là nguồn gốc phổ biến nhất của vulnerability — khi code không kiểm tra đầu vào, không xử lý lỗi đúng cách, hoặc để lộ thông tin qua error message.

**4. Environment vulnerabilities (Lỗ hổng môi trường)** Rủi ro đến từ **middleware**, **operating system**, **firmware**, và **hardware**. Phần mềm không tồn tại cô lập — nó phụ thuộc vào một stack công nghệ phức tạp, và lỗ hổng ở bất kỳ tầng nào đều có thể ảnh hưởng đến toàn bộ hệ thống.

**5. Unintended interactions (Tương tác ngoài ý muốn)** Hành vi bất ngờ giữa các software component, bao gồm cả **third-party integration**. Khi nhiều module tương tác, có thể phát sinh những trạng thái không ai lường trước — đặc biệt nguy hiểm với các hệ thống microservice hoặc plugin-based.

> [!note] Insight quan trọng Tất cả 5 nguồn gốc đều liên quan đến **con người** — từ việc thiết kế kiến trúc quá phức tạp, đưa ra giả định sai, code lỗi, đến việc không hiểu đầy đủ về môi trường và sự tương tác giữa các thành phần. Đây là lý do vì sao quy trình phát triển (process) đóng vai trò then chốt.

## Phần II: Software Engineering Process — Quy trình phát triển phần mềm

### Tại sao không thể tự động hóa hoàn toàn?

Slide đặt câu hỏi: nếu hầu hết insecurity đến từ phần mềm, liệu có thể dùng GenAI hoặc tự động hóa hoàn toàn quá trình phát triển? Câu trả lời là **không**, vì **Church's Problem** — bài toán tự động tổng hợp chương trình từ đặc tả (program synthesis) — là **undecidable** (không thể giải quyết bằng thuật toán) và **unscalable** (không mở rộng được cho hệ thống phức tạp).

### Các giai đoạn phát triển phần mềm (Waterfall)

Mô hình **Waterfall** mô tả quy trình phát triển qua 6 giai đoạn tuần tự:

```mermaid
graph TD
    A[Requirements] --> B[Analysis]
    B --> C[Design]
    C --> D[Implementation]
    D --> E[Verification]
    E --> F[Maintenance]
```

**1. Requirements (Yêu cầu):** Thu thập và định nghĩa những gì hệ thống cần làm.
**2. Analysis (Phân tích):** Phân tích yêu cầu, giải quyết mâu thuẫn, làm rõ ràng hơn.
**3. Design (Thiết kế):** Thiết kế kiến trúc, database, workflow, mock-up.
**4. Implementation (Triển khai):** Lập trình, unit testing, integration planning.
**5. Verification (Kiểm chứng):** Code review, static analysis, testing, formal verification.
**6. Maintenance (Bảo trì):** Phát hành và duy trì hoạt động.

> [!example] Case Study: Networking App Slide minh họa bằng ví dụ phát triển một networking app:
> 
> - Requirements: 2 tuần (tạo contact, xem contact, import, email, thêm ảnh)
> - Analysis: 1 tuần
> - Design: 3 tuần (database design, mock-up, workflow)
> - Implementation: 1 tuần
> - Testing: 2 tuần
> - Tổng: **9 tuần**
> 
> Nếu có thay đổi design giữa chừng → phải quay lại phase 2 hoặc 3 và restart.

### Hạn chế của Waterfall

Frederick Brooks từng nói: _"The Waterfall Model is dead wrong"_. Waterfall chỉ phù hợp với dự án có **độ không chắc chắn và rủi ro thấp**. Với dự án lớn, phức tạp, và thường xuyên thay đổi yêu cầu, cần các phương pháp linh hoạt hơn.

### Các phương pháp phát triển khác

#### Rapid Prototyping

Xây dựng **prototype** (mẫu thử) để làm rõ yêu cầu và phạm vi hệ thống. Prototype giúp stakeholder hình dung sản phẩm sớm, nhưng ==prototype không bao giờ nên trở thành hệ thống cuối cùng==. Sau khi đã hiểu rõ yêu cầu qua prototype, đội ngũ sẽ bắt đầu code lại từ đầu.

#### Iterative and Incremental Development

Hệ thống được xây dựng qua nhiều **iteration** (chu kỳ phát triển có thời hạn) và **increment** (bổ sung chức năng có thể test được). Mỗi iteration cải thiện thiết kế và chức năng dựa trên prototype cập nhật liên tục, lấy nhu cầu người dùng cuối làm trung tâm.

#### Agile Methodology

**Agile Manifesto** (agilemanifesto.org) đề cao:

- **Individuals and interactions** hơn processes and tools
- **Working software** hơn comprehensive documentation
- **Customer collaboration** hơn contract negotiation
- **Responding to change** hơn following a plan

> [!tip] So sánh Rapid Prototyping vs Agile Cả hai đều dùng iteration, nhưng khác nhau ở bản chất:
> 
> - **Rapid Prototyping**: Iteration ở giai đoạn **design/planning**. Prototype tách biệt khỏi sản phẩm — sau khi prototype xong, dev code lại từ đầu.
> - **Agile**: Iteration ở giai đoạn **development**. Tạo **MVP (Minimum Viable Product)** rồi liên tục cải tiến. MVP không bị bỏ đi mà được update cho đến khi thành sản phẩm cuối.
> - Nói cách khác: Rapid Prototyping tập trung vào **design practices**, Agile tập trung vào **software development**.

## Phần III: Security trong từng giai đoạn phát triển

### Giai đoạn Requirements — Security Requirements

#### Functional vs Non-Functional Requirements

**Functional requirements** mô tả hệ thống **phải làm gì** — các hành vi, chức năng cụ thể. Ví dụ: "Hệ thống phải cho phép user tạo, đọc, sửa, xóa customer profile."

**Non-functional requirements** mô tả hệ thống **hoạt động tốt như thế nào** — chất lượng, ràng buộc vận hành. Ví dụ:

- Performance: "Xử lý 1,000 concurrent user với response time < 2 giây"
- Scalability: "Scale ngang để hỗ trợ 10,000 user"
- Security: "Mọi dữ liệu truyền tải phải được mã hóa bằng AES-256"
- Availability: "Uptime 99.9%"

> [!warning] Vấn đề thực tế Security requirements thường **không được định nghĩa hiệu quả**. Khi có xem xét, chúng thường được phát triển **độc lập** với các hoạt động requirement engineering khác. Functional requirements thường được viết mà **hoàn toàn bỏ qua khía cạnh security**.
> 
> Câu hỏi then chốt: **"Hệ thống KHÔNG nên làm gì?"** — đây chính là lúc security requirements cần được đặt ra.

#### Case Study: Kuber Bank Online (KBO)

Slide minh họa quy trình requirements qua case study hệ thống ngân hàng trực tuyến KBO:

**Roles và Functionalities:**

- **Administrator**: Xem transactions mọi account, thêm/xóa transactions, review/reply messages
- **User**: Xem profile, xem list accounts, xem transactions, gửi messages, xem lịch sử messages

**Bài học từ Glossary:** Cần định nghĩa rõ ràng thuật ngữ. Ví dụ: "Administrator có phải là User không?" — câu hỏi này ảnh hưởng đến toàn bộ thiết kế phân quyền.

**Bài học từ Requirement Description:** Requirement ban đầu thường mơ hồ và cần được **mở rộng (expanded)**. Ví dụ KBO_Req_01 ban đầu nói "Administrator shall access transaction information..." nhưng sau khi expand:

- Làm rõ là **manually** access (tự động hóa nằm ngoài scope hiện tại)
- Chỉ **successful transactions** mới cần hiển thị trong 48h
- Failed transactions thông báo qua kênh khác (ngoài scope)

Non-functional requirements cho KBO_Req_01 bao gồm: format dễ hiểu, ghi đúng account, đúng thời hạn 48h, xử lý được volume lớn.

#### Use Case Document và Use Case Diagram

**Use Case Document** là tài liệu mô tả câu chuyện (story) về cách hệ thống và actors sẽ tương tác để đạt một mục tiêu cụ thể. Bao gồm: ID, Name, Precondition, Postcondition, Trigger, Normal flow, Alternative flow.

**Use Case Diagram** (UML) thể hiện trực quan các use case, actors, và mối quan hệ:

- **Actor ↔ Use Case**: Liên kết giữa người dùng và chức năng
- **Include**: Use case nguồn **bắt buộc** chứa hành vi của use case khác
- **Extend**: Use case đích **mở rộng** hành vi của use case nguồn (tùy chọn)

**Sequence Diagram** minh họa chi tiết thứ tự tương tác giữa actors theo thời gian, sử dụng UML lifeline notation.

### Kỹ thuật thu thập Security Requirements

#### 1. Attack Patterns

**Attack patterns** là tập hợp các phương pháp có cấu trúc để tìm bug hoặc lỗi liên quan đến security. Mỗi pattern được cấu trúc bởi: tên (ví dụ: Heartbleed), loại (ví dụ: Injection Attack), mô tả, attacker intent, motivation...

Các danh sách attack pattern phổ biến: **CVE**, **CWE**, **CERT**, **SANS**.

> [!tip] Cách sử dụng ở giai đoạn requirements Requirements thường quá chung chung vì focus chính là functionality. Cần **tưởng tượng các kịch bản không tầm thường** và làm chúng cụ thể hơn từ góc độ security.
> 
> **Ví dụ requirement kém**: "Server xử lý request từ client" (quá chung)
> 
> **Ví dụ requirement tốt**: "Nếu client gửi ký tự từ ngôn ngữ mà server không nhận dạng, server sẽ trả về HTTP 415 status code."

#### 2. Misuse and Abuse Cases

Chỉ ra cách phần mềm nên **phản ứng trước sử dụng bất hợp pháp**.

- **Misuse Case**: Phân tích **mối đe dọa từ user/actor** — vi phạm có chủ đích bởi malicious actor. Focus vào **intent** (ý định tấn công).
- **Abuse Case**: Phân tích **lỗ hổng của hệ thống** — tập hợp hành động có thể gây hại. Không bao gồm intent, focus vào **vulnerability** (lỗ hổng).

Cách tiếp cận:

- **Informal**: Brainstorming, tham vấn chuyên gia security/safety/reliability
- **Formal**: Đặc tả toán học cho mọi trường hợp sử dụng bất hợp pháp

#### 3. STRIDE — Mô hình Threat Modeling

**STRIDE** là mnemonic (cách nhớ) giúp developer nhận diện các loại tấn công phần mềm thường gặp. Có 6 category dựa trên hậu quả của tấn công:

|Threat|Property Violated|Định nghĩa|Nạn nhân điển hình|Ví dụ|
|---|---|---|---|---|
|**S**poofing|Authentication|Giả danh người/hệ thống khác|Processes, external entities, people|Giả mạo là Acme.com, winsock.dll, hoặc một police officer|
|**T**ampering|Integrity|Sửa đổi dữ liệu trên disk, network, hoặc memory|Data stores, data flows, processes|Thay đổi spreadsheet, binary, database; sửa packet trên mạng|
|**R**epudiation|Non-Repudiation|Phủ nhận đã thực hiện hành động, hoặc không chịu trách nhiệm|Process|"Tôi không bấm nút đỏ", "Tôi không đặt hàng chiếc Ferrari"|
|**I**nformation Disclosure|Confidentiality|Cung cấp thông tin cho người không được phép xem|Processes, data stores, data flows|Truy cập file, email, database; lộ filename, packet, program memory|
|**D**enial of Service|Availability|Chiếm dụng resource khiến service không hoạt động|Processes, data stores, data flows|Dùng hết memory, đầy disk, quá nhiều connection|
|**E**levation of Privilege|Authorization|Cho phép thực hiện hành động vượt quyền|Process|User thường chạy code với quyền admin; remote user chạy code không cần quyền|

> [!note] Repudiation là "odd-threat-out" Repudiation khác biệt so với 5 threat còn lại vì nó vượt ra ngoài phạm vi kỹ thuật thuần túy, đi vào tầng business logic. Câu hỏi cốt lõi cho system designer là: **"Bạn có bằng chứng gì?"**

#### 4. Threat Trees (Attack Trees)

**Threat tree** (cây mối đe dọa) dùng trong threat modeling để xác định **cách thức và điều kiện** mà mối đe dọa có thể hiện thực hóa.

**Cách xây dựng:**

1. Bắt đầu từ **undesirable outcome** (kết quả không mong muốn) — ví dụ: một threat trong STRIDE
2. Làm ngược lại (work backwards): ghi lại **mỗi nguyên nhân trực tiếp** có thể
3. Tiếp tục đệ quy: thêm **precursor condition** cho mỗi nguyên nhân
4. Duyệt qua các lá của cây để thấy mỗi **tổ hợp tấn công** có thể phá vỡ security

> [!example] Threat Tree: Tampering with Process
> 
> ```
> Tampering with Process (Root threat)
> ├── Corrupt state (OR)
> │   ├── Input validation failure
> │   ├── Access to memory
> │   └── Tampering with subprocess
> │       ├── Callers
> │       └── Callees
> └── Provide false credentials (OR)
>     ├── Failure to check call chain
>     └── Spoofing external entity
> ```
> 
> Ký hiệu: **OR relation** = chỉ cần 1 nhánh con thành công; **AND relation** = cần tất cả nhánh con thành công.

### Giai đoạn Design — Security trong Thiết kế

#### Các thuộc tính thiết kế phần mềm tốt

Một thiết kế tốt cần đảm bảo: **Completeness** (hỗ trợ đầy đủ requirements), **Stability** (hoạt động ổn định), **Flexibility** (thích ứng thay đổi, decomposable), **Extensibility** (tận dụng industry standards, lâu bền), **Scalability** (hiệu quả ở mọi quy mô).

#### Security trong Design — 4 tầng bảo vệ

1. **Comprehensive functional security architecture**: Security feature được enable đầy đủ
2. **Attack resistance**: Chứa tối thiểu security weakness có thể bị exploit
3. **Attack tolerance**: Khi bị tấn công, chức năng hệ thống **không bị ảnh hưởng quá mức**
4. **Attack resilience**: Khi tấn công thành công, **hậu quả được giảm thiểu tối đa**

#### Các hoạt động security trong Design

- **Threat analysis**: Phân tích mối đe dọa
- **Architectural vulnerability analysis**: Phân tích lỗ hổng kiến trúc
- **Risk likelihood determination**: Xác định khả năng xảy ra rủi ro
- **Risk impact determination**: Xác định mức độ ảnh hưởng
- **Risk mitigation planning**: Lập kế hoạch giảm thiểu rủi ro

#### FMEA — Failure Mode and Effect Analysis

**FMEA** là phương pháp phân tích có cấu trúc:

1. Xác định **mối đe dọa security có thể** cho mỗi component
2. Truy vết **hậu quả** của mối đe dọa từ component đến toàn hệ thống
3. Xác định **mức nghiêm trọng (severity)** và **xác suất (probability)** của mỗi mối đe dọa

### Giai đoạn Implementation — Secure Coding

Phần lớn implementation là **programming**, kèm theo unit testing, system integration planning, và deployment model.

Về mặt security, có hai triết lý chính:

**Defensive programming**: Lập trình phòng thủ — đảm bảo phần mềm tiếp tục hoạt động đúng cách dưới các **tình huống không lường trước**. Kiểm tra mọi input, xử lý mọi error case, không tin tưởng bất kỳ dữ liệu bên ngoài nào.

**Offensive programming**: Là một nhánh của defensive programming, nhấn mạnh rằng **một số lỗi nhất định KHÔNG nên được xử lý nhẹ nhàng** — thay vì che giấu lỗi, hãy fail loudly (crash ngay) để bug được phát hiện và sửa sớm hơn là tạo ra hành vi undefined.

Tham khảo: CERT Secure Coding Standards (securecoding.cert.org)

### Giai đoạn Verification — Kiểm chứng

4 kỹ thuật kiểm chứng chính:

|Kỹ thuật|Mô tả|Ưu điểm|Nhược điểm|
|---|---|---|---|
|**Code Review**|Kiểm tra source code có hệ thống (peer review)|Flexible — có thể tìm nhiều loại lỗi|Manual — tốn thời gian và phụ thuộc con người|
|**Static Analysis**|Debug bằng cách phân tích code mà KHÔNG chạy chương trình|Automatic — có thể scan toàn bộ codebase|False positives — báo lỗi không thật|
|**Testing**|Chạy chương trình để tìm bug|Automatic — tìm lỗi thực tế|False negatives — bỏ sót lỗi|
|**Formal Verification**|Chứng minh/bác bỏ tính đúng đắn bằng toán học|Sound/Complete — đảm bảo tính chính xác|Heavy-weight, manual effort — rất tốn công sức|

> [!note] Trade-off quan trọng Không có kỹ thuật nào hoàn hảo. Code review linh hoạt nhưng chậm. Static analysis nhanh nhưng nhiều false positive. Testing thực tế nhưng có thể bỏ sót. Formal verification chính xác nhất nhưng tốn kém nhất. ==Trong thực tế, cần kết hợp nhiều kỹ thuật.==

### Bức tranh tổng thể — 7 Touchpoints for Building Secure Software

Slide cuối trình bày framework **7 Touchpoints** (theo Gary McGraw), mô tả cách tích hợp security vào toàn bộ SDLC:

|#|Touchpoint|Giai đoạn SDLC|
|---|---|---|
|1|Code Review (Tools)|Code|
|2|Risk Analysis (×2)|Architecture & Design + Tests & Test Results|
|3|Penetration Testing|Tests & Test Results|
|4|Risk-based Security Tests|Test Plans|
|5|Abuse Cases|Requirements & Use Cases|
|6|Security Requirements|Requirements & Use Cases|
|7|Security Operations|Feedback from the Field|
|*|External Review|Architecture & Design|

> [!tip] Điểm đáng chú ý **Risk Analysis** xuất hiện **2 lần** — một lần ở giai đoạn Architecture & Design và một lần ở giai đoạn Tests. Điều này nhấn mạnh rằng risk analysis là hoạt động liên tục, cần được thực hiện lặp đi lặp lại khi hệ thống phát triển.

## Bài tập trong slide

### Exercise 1

**Đề:** Viết một use case document (cho một requirement) của hệ thống online banking.

> [!tip] Gợi ý Chọn một requirement cụ thể (ví dụ: "User xem transactions"). Viết đầy đủ: ID, Name, Actor, Precondition (user đã đăng nhập, có account), Postcondition (danh sách transactions được hiển thị), Trigger (user chọn "View Transactions"), Normal flow (từng bước), Alternative flow (account không có transaction, session timeout...).

### Exercise 2

**Đề:** Vẽ use case diagram kèm misuse/abuse use cases của hệ thống xe tự lái (driverless car).

> [!tip] Gợi ý
> 
> - Actors chính: Passenger, Pedestrian, Traffic System, Remote Operator
> - Use cases: Navigate to destination, Detect obstacles, Emergency stop...
> - Misuse cases (có intent): Hacker chiếm quyền điều khiển, Passenger cố tình vô hiệu hóa safety system
> - Abuse cases (không có intent): Sensor bị che bởi bùn, GPS signal bị nhiễu, camera bị lóa bởi mặt trời

### Exercise 3

**Đề:** Vẽ threat tree cho việc đánh cắp dữ liệu từ web application.

> [!tip] Gợi ý Root: "Steal data from web application". Các nhánh con: SQL injection (OR), XSS to steal session (OR), Exploit authentication weakness (OR), Social engineering admin (OR), Physical access to server (OR)... Tiếp tục phân rã mỗi nhánh.

## Tóm tắt & Takeaways

- **Security is a software issue**: 87% mối đe dọa đến từ chất lượng phát triển phần mềm kém. 5 nguồn gốc chính: processing model complexity, faulty assumptions, flawed implementation, environment vulnerabilities, unintended interactions.
- **SDLC bao gồm 6 giai đoạn**: Requirements → Analysis → Design → Implementation → Verification → Maintenance. Waterfall phù hợp dự án đơn giản; Agile linh hoạt hơn cho dự án phức tạp.
- **Security phải được tích hợp vào MỌI giai đoạn**: Requirements (attack patterns, misuse/abuse cases, STRIDE, threat trees), Design (FMEA, risk analysis, attack resilience), Implementation (defensive/offensive programming), Verification (code review, static analysis, testing, formal verification).
- **STRIDE** là framework 6 category threat: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege.
- **7 Touchpoints** framework đặt security touchpoint vào từng artifact của SDLC, với Risk Analysis xuất hiện 2 lần.
- ==Không có silver bullet cho security== — cần kết hợp nhiều kỹ thuật và tích hợp xuyên suốt quy trình.

## Liên kết kiến thức

- [[Common Code Vulnerabilities]]
- [[Defensive Coding C-C++]]
- [[Defensive Coding Java]]
- [[Code Review và Static Analysis]]
- [[Security Testing Foundations]]
- [[Threat Modeling và STRIDE]]
- [[Use Case Diagram và UML]]
- [[Agile Methodology]]
- [[FMEA - Failure Mode and Effect Analysis]]
- [[Attack Patterns - CVE CWE CERT SANS]]
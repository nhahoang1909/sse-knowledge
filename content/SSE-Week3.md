---

tags:

- secure-software-engineering
- defensive-coding
- c-cpp
- CERT-rules
- memory-safety
- integer-overflow

---

# Defensive Coding 1: C/C++ và SEI CERT Coding Standard

## Tổng quan

Bài giảng tuần 3 chuyển từ việc _biết_ về vulnerability sang việc _viết code an toàn_ thông qua **SEI CERT Coding Standard** — bộ quy tắc chuẩn hóa do Carnegie Mellon University's Software Engineering Institute xây dựng, cung cấp các yêu cầu quy phạm (normative requirements) cho code C và C++. Thay vì duyệt từng rule một cách cơ học, bài giảng tiếp cận theo hướng **tổ chức theo vulnerability** — tức là ứng với mỗi loại lỗ hổng đã học ở tuần 2, có những CERT rule nào phòng chống nó? Điểm đặc biệt của bài này là có nhiều ví dụ code non-compliant vs compliant cụ thể, tập trung vào các pitfall tinh vi mà ngay cả developer có kinh nghiệm cũng hay mắc phải.

## Phần I: Nền tảng — Defensive vs Offensive Programming

### Defensive Programming

**Defensive programming** (lập trình phòng thủ) là một hình thức defensive design nhằm đảm bảo phần mềm tiếp tục hoạt động đúng cách dưới **các tình huống không lường trước**. Triết lý: _"Assume nothing, validate everything."_ Mọi input đều cần được kiểm tra, mọi hàm đều cần xử lý case bất thường.

### Offensive Programming

**Offensive programming** là nhánh con của defensive programming, nhưng có thêm nhấn mạnh: **một số lỗi nhất định KHÔNG nên được xử lý nhẹ nhàng**. Thay vì silently recover từ một trạng thái không hợp lệ, code nên **fail loudly** — crash ngay, assert, hoặc throw exception — để bug được phát hiện và sửa sớm thay vì tạo ra undefined behavior âm thầm.

> [!example] Defensive vs Offensive: Traffic Light
> 
> ```c
> // Defensive programming — xử lý gracefully mọi case:
> const char* trafficlight_colorname(enum traffic_light_color c) {
>     switch (c) {
>         case TRAFFICLIGHT_RED:    return "red";
>         case TRAFFICLIGHT_YELLOW: return "yellow";
>         case TRAFFICLIGHT_GREEN:  return "green";
>     }
>     return "black"; // Xử lý dead traffic light
> }
> 
> // Offensive programming — crash nếu gặp trường hợp "không thể xảy ra":
> const char* trafficlight_colorname(enum traffic_light_color c) {
>     switch (c) {
>         case TRAFFICLIGHT_RED:    return "red";
>         case TRAFFICLIGHT_YELLOW: return "yellow";
>         case TRAFFICLIGHT_GREEN:  return "green";
>     }
>     assert(0); // Assert that this section is UNREACHABLE
> }
> ```
> 
> Phiên bản offensive dùng `assert(0)` — nếu switch không match bất kỳ case nào, chương trình crash ngay với thông điệp rõ ràng thay vì trả về "black" và tiếp tục chạy trong trạng thái sai.

## Phần II: SEI CERT Coding Standard

### Cấu trúc tổng thể

SEI CERT Coding Standard cung cấp **99 rules cho C** và **83 rules cho C++**, tổ chức theo nhóm chức năng:

|Nhóm (C)|Nhóm (C++)|
|---|---|
|Preprocessor (PRE)|Declarations & Init (DCL)|
|Declarations & Init (DCL)|Expressions (EXP)|
|Expressions (EXP)|Integers (INT)|
|Integers (INT)|Containers (CTR)|
|Floating Point (FLP)|Characters & Strings (STR)|
|Array (ARR)|Memory Management (MEM)|
|Characters & Strings (STR)|Input/Output (FIO)|
|Memory Management (MEM)|Exceptions & Error Handling (ERR)|
|Input/Output (FIO)|OOP (OOP)|
|Concurrency (CON)|Concurrency (CON)|
|...|...|

### Metrics đánh giá mỗi Rule

Mỗi CERT rule được đánh giá theo 3 chiều:

- **Severity** (Mức độ nghiêm trọng): Low / Medium / High
- **Likelihood** (Khả năng bị khai thác): Unlikely / Probable / Likely
- **Remediation Cost** (Chi phí sửa chữa): High / Medium / Low

> [!tip] Cách sử dụng metrics Kết hợp 3 metrics này giúp **ưu tiên** rule nào cần áp dụng trước trong thực tế. Ví dụ: Severity High + Likelihood Likely + Remediation Cost Low = phải fix ngay. ARR30-C có Severity High, Likelihood Likely, Remediation Cost High — nghiêm trọng và phổ biến, nhưng tốn công sửa.

Mỗi rule cũng phải có khả năng **kiểm tra tự động** (static/dynamic analysis, formal methods, hoặc manual inspection).

### Một lưu ý về Requirements

Trước khi đi vào các rule, slide nhấn mạnh một điểm quan trọng từ góc độ requirements engineering: khi viết code phòng chống overflow, developer phải **quay lại hỏi requirement**:

> _"Hàm func phải trả về tổng của si_a và si_b. Nếu tổng overflow thì... làm gì?"_

Đây là câu hỏi **không thể tự trả lời ở cấp độ implementation** — nó phụ thuộc vào business logic. Nên requirement phải chỉ rõ: xử lý lỗi? trả về giá trị đặc biệt? throw exception? Đây là minh chứng rõ ràng cho mối liên hệ giữa security và requirements engineering.

## Phần III: Rules theo Vulnerability

### 3.1 Overflow Rules

#### INT32-C — Ensure operations on signed integers do not result in overflow

**Vấn đề cốt lõi:** Integer operations sẽ overflow khi kết quả **không thể biểu diễn** bởi underlying representation. Với signed `int` 32-bit: INT_MAX = 2,147,483,647. Nếu `si_a = 2,000,000,000` và `si_b = 200,000,000`, thì `si_a + si_b` = 2,200,000,000 > INT_MAX → **undefined behavior** trong C/C++.

**Operators có thể gây overflow:** `+`, `-`, `*`, `/`, `%`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, unary `-`.

**Operators KHÔNG gây overflow:** `>>`, `&`, `|`, `^`, `~`, `!`, `&&`, `||`, comparison operators, `=`.

**Risk Level:**

- Integer-Overflow: **Severity High** — nếu giá trị overflow được dùng làm kích thước buffer, có thể dẫn đến buffer overflow và arbitrary code execution
- Divide-by-Zero: **Severity Low** — dẫn đến program termination và DoS

**Code examples — một pitfall tinh vi:**

```c
// Non-compliant: Không kiểm tra gì cả
void func(signed int si_a, signed int si_b) {
    signed int sum = si_a + si_b; // ← overflow có thể xảy ra!
    /* ... */
}
```

```c
// TRÔNG có vẻ compliant nhưng thực ra vẫn SAI:
#include <limits.h>
void f(signed int si_a, signed int si_b) {
    signed int sum;
    if (((si_b > 0) && (si_a + si_b > INT_MAX)) ||  // ← BUG: si_a + si_b đã overflow trước khi so sánh!
        ((si_b < 0) && (si_a + si_b < INT_MIN))) {
        /* Handle error */
    } else {
        sum = si_a + si_b;
    }
}
```

> [!warning] Pitfall kinh điển Việc kiểm tra `si_a + si_b > INT_MAX` là **vô nghĩa** vì phép cộng đã overflow trước khi so sánh diễn ra. Kết quả của overflow là undefined behavior — compiler có thể optimize away toàn bộ check này!

```c
// Compliant: Kiểm tra TRƯỚC KHI cộng — dùng subtraction để tránh overflow
#include <limits.h>
void f(signed int si_a, signed int si_b) {
    signed int sum;
    if (((si_b > 0) && (si_a > (INT_MAX - si_b))) ||   // si_a > INT_MAX - si_b
        ((si_b < 0) && (si_a < (INT_MIN - si_b)))) {   // si_a < INT_MIN - si_b
        /* Handle error */
    } else {
        sum = si_a + si_b;   // Chỉ cộng khi đã chắc chắn không overflow
    }
}
```

#### ARR30-C — Do not form or use out-of-bounds pointers or array subscripts

**Vấn đề:** Truy cập ngoài ranh giới mảng là **Undefined Behavior** theo C Standard. Ghi vào vị trí ngoài bounds → buffer overflow → arbitrary code execution. Đọc từ vị trí ngoài bounds → information disclosure (như Heartbleed).

**Severity: High; Likelihood: Likely; Remediation Cost: High**

**Pitfall tinh vi — thiếu kiểm tra âm:**

```c
// Non-compliant: Chỉ kiểm tra một chiều
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index < TABLESIZE) {    // ← Thiếu kiểm tra index < 0!
        return table + index;   // Nếu index âm → undefined behavior
    }
    return NULL;
}
```

```c
// Compliant: Kiểm tra cả hai chiều
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index >= 0 && index < TABLESIZE) {  // ← Kiểm tra đầy đủ
        return table + index;
    }
    return NULL;
}
```

> [!note] Tại sao index âm lại nguy hiểm? Khi `index` là kiểu `int` âm nhưng được dùng trong phép tính pointer arithmetic, nó bị convert sang `size_t` (unsigned) và trở thành một số rất lớn. Kết quả `table + index` trỏ đến một vùng bộ nhớ hoàn toàn ngẫu nhiên ngoài array — classic "negative index" vulnerability.

**Case Study thực tế: W32.Blaster.Worm (thiệt hại ≥ $525 triệu)**

```c
// Đoạn code trong Windows DCOM RPC — bị khai thác bởi Blaster Worm
HRESULT GetMachineName(WCHAR *pwszPath, WCHAR wszMachineName[MAX_LENGTH_FQDN+1]) {
    pwszServerName = wszMachineName;
    LPWSTR pwszTemp = pwszPath + 2;
    // Lỗi: vòng while copy không giới hạn số ký tự vào buffer cố định!
    while (*pwszTemp != L'\\') {
        *pwszServerName++ = *pwszTemp++;  // ← Không có bounds check
    }
}
```

Attacker có thể inject executable code vào running program thông qua lỗi này.

**Fix:**

```c
// Compliant: Thêm bounds check bằng cách so sánh với end_addr
wchar_t *end_addr = pwszServerName + MAX_LENGTH_FQDN;
while ((*pwszTemp != L'\\') && (*pwszTemp != L'\0') && (pwszServerName < end_addr)) {
    *pwszServerName++ = *pwszTemp++;
}
```

#### STR31-C — Guarantee that storage for strings has sufficient space

**Vấn đề:** Buffer overflow xảy ra đặc biệt phổ biến khi manipulate string. C-strings yêu cầu thêm 1 byte cho null terminator `\0` — đây là nguồn gốc của nhiều off-by-one bug.

**Hàm nguy hiểm nhất: `gets()`** — đọc không giới hạn từ stdin, không bao giờ nên dùng trong code bất kỳ hoàn cảnh nào.

```c
// Non-compliant: gets() không có bounds check — KHÔNG BAO GIỜ dùng
#include <stdio.h>
#define BUFFER_SIZE 1024
void func(void) {
    char buf[BUFFER_SIZE];
    if (gets(buf) == NULL) {  // ← BUG: input dài hơn 1024 → overflow
        /* Handle error */
    }
}
```

```c
// Compliant: fgets() có size limit — dùng thay thế gets()
#include <string.h>
enum { BUFFERSIZE = 32 };
void func(void) {
    char buf[BUFFERSIZE];
    int ch;
    if (fgets(buf, sizeof(buf), stdin)) {    // ← Chỉ đọc tối đa sizeof(buf)-1 ký tự
        char *p = strchr(buf, '\n');
        if (p) {
            *p = '\0';   // Xóa newline character
        } else {
            // Drain remaining input từ stdin nếu line quá dài
            while ((ch = getchar()) != '\n' && ch != EOF);
        }
    }
}
```

**Heartbleed (CVE-2014-0160) — một ví dụ STR/ARR violation cấp độ catastrophic:**

```c
// Lỗi trong OpenSSL — buffer over-read
memcpy(bp, pl, payload);
// bp: pointer đến output buffer
// pl: data được client gửi lên (heartbeat message)
// payload: client NÓI rằng pl có độ dài bao nhiêu

// Fix đơn giản chỉ cần:
if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0; /* silently discard per RFC 6520 sec. 4 */
```

Server tin tưởng giá trị `payload` do client khai báo mà không kiểm tra xem `pl` thực sự có đủ dữ liệu không. Kết quả: đọc vượt ra ngoài buffer, lộ toàn bộ server memory kể cả private keys.

#### STR53-CPP — Range check element access (C++)

Trong C++, `std::string::operator[]` **không throw exception** khi truy cập ngoài bounds — nó trả về tham chiếu đến một undefined object.

```cpp
// Non-compliant: operator[] không kiểm tra bounds
#include <string>
extern std::size_t get_index();
void f() {
    std::string s("01234567");
    s[get_index()] = '1';  // ← Nếu get_index() >= 8: undefined behavior!
}
```

```cpp
// Compliant: Dùng at() thay thế — at() throws std::out_of_range
#include <stdexcept>
#include <string>
extern std::size_t get_index();
void f() {
    std::string s("01234567");
    try {
        s.at(get_index()) = '1';    // ← Throws exception nếu out of range
    } catch (std::out_of_range &) {
        // Handle error
    }
}
```

> [!tip] Nguyên tắc tổng quát Trong C++, luôn ưu tiên `.at()` thay vì `operator[]` cho containers (`std::string`, `std::vector`, `std::array`) khi index đến từ external input. `.at()` sẽ throw nếu out of range; `operator[]` thì không.

---

### 3.2 Memory Safety Rules

#### EXP33-C — Do not read uninitialized memory

**Vấn đề:** Local automatic variables được lưu trên stack, nhưng nếu chưa khởi tạo, giá trị của chúng là **bất kỳ giá trị nào đang nằm sẵn ở vùng stack memory đó**. Một số compiler optimize code dựa trên giả định rằng khi địa chỉ của biến chưa khởi tạo được truyền vào function, function đó sẽ khởi tạo biến đó — nếu không đúng, kết quả là undefined behavior.

**Ví dụ 1 — lỗi logic nghiêm trọng:**

```c
// Non-compliant
void set_flag(int number, int *sign_flag) {
    if (NULL == sign_flag) return;
    if (number > 0) { *sign_flag = 1; }
    else if (number < 0) { *sign_flag = -1; }
    // ← BUG: Không handle case number == 0! sign_flag không được ghi
}

int is_negative(int number) {
    int sign;               // ← CHƯA khởi tạo!
    set_flag(number, &sign);
    return sign < 0;        // ← Nếu number == 0: đọc uninitialized memory!
}
```

Lập trình viên quên xử lý case `number == 0`. Compiler có thể assume rằng `set_flag` luôn khởi tạo `sign` (vì địa chỉ của nó được truyền vào), nên tối ưu hóa và loại bỏ check `sign < 0` — dẫn đến behavior hoàn toàn không xác định.

**Ví dụ 2 — lỗi tinh vi với `sprintf` và buffer size:**

```c
// Non-compliant: error_log chưa được khởi tạo!
void report_error(const char *msg) {
    const char *error_log;           // ← CHƯA khởi tạo — giá trị ngẫu nhiên
    char buffer[BUFFERSIZE];
    sprintf(buffer, "Error: %s", error_log);  // ← Đọc từ địa chỉ ngẫu nhiên → crash hoặc info leak
    printf("%s\n", buffer);
}
```

```c
// "Fix" 1 — vẫn sai! sprintf không kiểm tra bounds
void report_error(const char *msg) {
    const char *error_log = msg;     // ← Đã khởi tạo — OK
    char buffer[BUFFERSIZE];
    sprintf(buffer, "Error: %s", error_log);  // ← BUG mới: "Error: " + msg có thể > BUFFERSIZE!
    printf("%s\n", buffer);
}
```

```c
// Compliant: Dùng snprintf với size limit
void report_error(const char *msg) {
    const char *error_log = msg;
    char buffer[BUFFERSIZE];
    snprintf(buffer, sizeof(buffer), "Error: %s", error_log);  // ← snprintf giới hạn output
    printf("%s\n", buffer);
}
```

> [!warning] sprintf vs snprintf `sprintf(buf, fmt, ...)` **không giới hạn số ký tự** ghi vào `buf` → buffer overflow. `snprintf(buf, size, fmt, ...)` giới hạn output tối đa `size-1` ký tự + null terminator → an toàn. Luôn dùng `snprintf` thay `sprintf`.

#### MEM30-C — Do not access freed memory (Dangling Pointer)

**Vấn đề:** Sau khi `free(p)`, vùng nhớ tại địa chỉ đó có thể được cấp phát lại cho mục đích khác. Nếu tiếp tục dùng `p` (dangling pointer), ta đang đọc/ghi data của vùng nhớ đã thuộc về người khác.

**Ví dụ — linked list free sai cách:**

```c
// Non-compliant: Use-after-free trong loop!
struct node { int value; struct node *next; };

void free_list(struct node *head) {
    for (struct node *p = head; p != NULL; p = p->next) {
        free(p);        // ← Giải phóng p
        // Tiếp theo: p = p->next — nhưng p đã được freed!
        // Đọc p->next sau free(p) là undefined behavior
    }
}
```

```c
// Compliant: Lưu next pointer TRƯỚC KHI free
void free_list(struct node *head) {
    struct node *q;
    for (struct node *p = head; p != NULL; p = q) {
        q = p->next;    // ← Lưu next pointer trước
        free(p);        // ← Sau đó mới free
    }
}
```

#### MEM51-CPP — Properly deallocate dynamically allocated resources

**Vấn đề 1: Double-free (CWE-415)**

Gọi `free()` hai lần với cùng địa chỉ làm **corrupt heap management data structures**. Hệ quả:

1. Chương trình crash
2. Hai lần `malloc()` tiếp theo trả về cùng pointer → attacker có thể control cả hai vùng nhớ

**CVE thực tế:** CVE-2017-6074 và CVE-2017-2636 (Linux kernel).

```c
// Non-compliant: Double-free có thể xảy ra
char *ptr = (char*) malloc(SIZE);
/* ... */
if (abrt) {
    free(ptr);      // ← Free lần 1 (nếu abrt = true)
}
/* ... */
free(ptr);          // ← Free lần 2 — nếu abrt = true: DOUBLE FREE!
```

```c
// Compliant: Set pointer về NULL sau khi free
char *ptr = (char*) malloc(SIZE);
/* ... */
if (abrt) {
    free(ptr);
    ptr = NULL;     // ← NULL hóa ngay sau free
}
/* ... */
if (ptr != NULL) {  // ← Chỉ free nếu chưa free
    free(ptr);
    ptr = NULL;
}
```

> [!tip] Pattern quan trọng trong C **Luôn gán `NULL` cho pointer ngay sau `free()`**. Chuẩn C đảm bảo rằng `free(NULL)` là no-op hoàn toàn an toàn. Nhờ đó, không bao giờ xảy ra double-free.

**Vấn đề 2: Mismatched deallocation**

C++ có nhiều cặp allocation/deallocation phải dùng đúng theo cặp:

|Allocation|Deallocation đúng|
|---|---|
|`new T`|`delete`|
|`new T[]`|`delete[]`|
|`malloc()`|`free()`|
|`new (allocator)`|`delete (allocator)`|

Dùng sai cặp (ví dụ: `delete` cho array được cấp phát bằng `new T[]`) là undefined behavior.

---

### 3.3 Dangling Pointer — Tổng kết

**Dangling pointer** (con trỏ treo) là pointer đang trỏ đến vùng nhớ đã bị de-allocate. Dùng dangling pointer có thể dẫn đến:

- **Crash** của ứng dụng (segmentation fault)
- **Execution of arbitrary code** — nếu attacker kiểm soát được nội dung của vùng nhớ được re-allocate

> [!note] Diagram: Dangling Pointer
> 
> ```
> [Pointer 1] ──→ [Object A (active)]
> [Pointer 2] ──→ [Object B (active)]
> [Pointer 3] ──→ [Object C (active)]
> [Dangling!] ──→ [Deleted Object — vùng nhớ đã freed, có thể chứa bất kỳ data gì]
> ```
> 
> Dangling pointer trỏ đến vùng nhớ đã bị de-allocate mà trước đây chứa object.

---

## Phần IV: Tổng hợp các Rule theo nhóm

### Nhóm Overflow

|Rule|Nội dung|Severity|
|---|---|---|
|**INT32-C**|Đảm bảo phép tính signed integer không overflow|High|
|**ARR30-C**|Không tạo/dùng out-of-bounds pointer hoặc array subscript|High|
|**STR31-C**|Đảm bảo buffer có đủ space cho string và null terminator|High|
|**STR53-CPP**|Range check khi truy cập element trong `std::string`|Medium|

### Nhóm Memory Safety

|Rule|Nội dung|Ghi chú|
|---|---|---|
|**EXP33-C**|Không đọc uninitialized memory|Stack và heap cần được khởi tạo trước khi đọc|
|**MEM30-C**|Không truy cập freed memory|Lưu `next` pointer trước khi `free()`|
|**MEM51-CPP**|Deallocate đúng cách|Tránh double-free, dùng đúng cặp new/delete|

---

## Phần V: Pattern và Best Practices

### Kiểm tra overflow TRƯỚC phép tính

```c
// Thay vì: if (a + b > INT_MAX) → SAI (đã overflow khi check)
// Dùng:    if (a > INT_MAX - b) → ĐÚNG (chưa overflow khi check)

// Pattern chung cho cộng:
if ((b > 0 && a > INT_MAX - b) || (b < 0 && a < INT_MIN - b)) {
    // Handle overflow
}
// Pattern chung cho nhân (cần đặc biệt cẩn thận):
if (b != 0 && a > INT_MAX / b) {
    // Handle overflow
}
```

### Gets vs Fgets — Không bao giờ dùng gets()

```c
// NEVER: gets(buf)          — không giới hạn input
// ALWAYS: fgets(buf, sizeof(buf), stdin) — có giới hạn
// HOẶC: scanf("%<N>s", buf) với N = BUFFERSIZE - 1
```

### Sprintf vs Snprintf

```c
// NEVER: sprintf(buf, fmt, ...)        — không giới hạn output
// ALWAYS: snprintf(buf, sizeof(buf), fmt, ...) — có giới hạn
```

### Double-free Prevention Pattern

```c
// Pattern chuẩn: NULL hóa ngay sau free
free(ptr);
ptr = NULL;

// free(NULL) là safe trong C — luôn check trước khi free
if (ptr != NULL) {
    free(ptr);
    ptr = NULL;
}
```

### Negative Index Prevention

```c
// Pattern chuẩn: Kiểm tra cả lower và upper bound
if (index >= 0 && (size_t)index < ARRAY_SIZE) {
    // Access safe
}
```

---

## So sánh: Defensive Programming vs Offensive Programming

|Tiêu chí|Defensive Programming|Offensive Programming|
|---|---|---|
|**Triết lý**|Luôn xử lý mọi trường hợp|Fail fast khi gặp impossible state|
|**Khi lỗi xảy ra**|Gracefully recover, tiếp tục chạy|Crash ngay với thông báo rõ ràng|
|**Use case**|Production code với input từ bên ngoài|Code nội bộ, invariant phải đúng|
|**Ví dụ**|`return "black"` cho traffic light bất thường|`assert(0)` cho case "không thể xảy ra"|
|**Debug**|Khó debug hơn vì lỗi được che giấu|Dễ debug hơn vì crash tại điểm lỗi|

> [!note] Khi nào dùng cái nào?
> 
> - **Defensive**: Khi xử lý input từ user, network, file, external API — không thể tin tưởng
> - **Offensive**: Khi kiểm tra invariant nội bộ ("đây không bao giờ xảy ra trong logic đúng") — dùng `assert()`

---

## Tóm tắt & Takeaways

- **SEI CERT Coding Standard** cung cấp bộ quy tắc có metrics rõ ràng (Severity/Likelihood/Remediation Cost) để ưu tiên áp dụng. C có 99 rules, C++ có 83 rules.
- **INT32-C pitfall**: Kiểm tra `a + b > INT_MAX` là vô nghĩa — phải kiểm tra `a > INT_MAX - b` trước khi cộng. Signed integer overflow là **undefined behavior** trong C/C++.
- **ARR30-C pitfall**: Phải kiểm tra CẢ HAI chiều `index >= 0 && index < SIZE`. Index âm là nguồn gốc của nhiều vulnerability nghiêm trọng (Blaster Worm, $525M thiệt hại).
- **STR31-C**: `gets()` là hàm nguy hiểm nhất trong C — thay thế bằng `fgets()`. `sprintf` → `snprintf`. Nhớ cộng 1 byte cho null terminator.
- **EXP33-C**: Uninitialized memory = undefined behavior. Local variable KHÔNG tự động về 0 trong C/C++. Luôn khởi tạo trước khi đọc.
- **MEM30-C**: Lưu `next` pointer trước khi `free()` trong linked list. Sau `free()` không dùng pointer nữa.
- **MEM51-CPP**: Gán `NULL` ngay sau `free()` để tránh double-free. Dùng đúng cặp `new`/`delete`, `new[]`/`delete[]`.
- ==Rule of thumb cho C/C++: Với mỗi read/write operation, hỏi "Tôi có chắc chắn địa chỉ này valid không? Bounds đã được kiểm tra chưa? Pointer này có thể đã bị freed chưa?"==

## Liên kết kiến thức

- [[Common Coding Vulnerabilities]]
- [[Defensive Coding Java]]
- [[Defensive Coding Concurrency]]
- [[Memory Safety trong C-C++]]
- [[Buffer Overflow Attack và Defense]]
- [[Heartbleed CVE-2014-0160]]
- [[SEI CERT C Coding Standard]]
- [[RAII và Smart Pointers trong C++]]
- [[Static Analysis Tools]]
- [[Code Review]]
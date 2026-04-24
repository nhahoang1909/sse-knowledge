---

tags:

- secure-software-engineering
- defensive-coding
- java
- CERT-rules
- OOP-security
- concurrency

---

# Defensive Coding 2: Java và SEI CERT Java Coding Standard

## Tổng quan

Bài giảng tuần 4 áp dụng triết lý defensive coding sang ngôn ngữ Java. Java khác C/C++ ở chỗ JVM đã xử lý nhiều vấn đề bộ nhớ (không có pointer arithmetic, có garbage collection, tự động bounds check), nhưng Java lại tạo ra **các lớp vulnerability mới** đặc trưng cho OOP và concurrency. Bài giảng tổ chức theo 3 nhóm rule chính: **(1) Input Validation & Data Sanitization** — xử lý dữ liệu không tin cậy; **(2) Object Orientation** — bảo vệ class invariant và encapsulation; **(3) Visibility & Atomicity / Locking** — đảm bảo thread safety. SEI CERT Java Coding Standard có **156 rules** — nhiều hơn cả C (99) và C++ (83) vì Java có thêm nhiều khái niệm OOP và concurrency phức tạp hơn.

## Phần I: Java Security — Nền tảng

### JVM bảo vệ những gì?

JVM (Java Virtual Machine) tự động cung cấp nhiều lớp bảo vệ mà C/C++ không có:

- **Bytecode verification**: Kiểm tra bytecode trước khi chạy
- **Runtime constraints**: Tự động kiểm tra array bounds, type casting
- **Không có pointer arithmetic**: Không thể tính toán địa chỉ bộ nhớ tùy tiện
- **Không có manual memory management**: Không có `malloc`/`free` → không có double-free, dangling pointer
- **Automatic garbage collection**: GC tự giải phóng bộ nhớ

### Java vẫn có nhiều lỗ hổng

Dù JVM bảo vệ nhiều thứ, Java **vẫn chịu** nhiều loại vulnerability:

- Injection attacks (SQL Injection, XSS) — nếu không validate input
- Logic flaws trong OOP — nếu không bảo vệ class invariant
- Race conditions — nếu không đồng bộ hóa đúng cách
- Information leakage qua exception messages

Java cũng cung cấp **Security API** (cryptographic algorithms, authentication, secure communication protocols) và **Security Manager** (sandbox untrusted bytecode), nhưng đây không phải silver bullet.

---

## Phần II: Input Validation và Data Sanitization (IDS Rules)

### Khái niệm Trust Boundary

Nhiều chương trình nhận dữ liệu **untrusted** từ user, network connection, file, hay external system và sau đó truyền dữ liệu đó (đã hoặc chưa chỉnh sửa) sang một **trusted domain** khác. Ranh giới giữa hai domain này gọi là **trust boundary**. Mọi dữ liệu khi vượt qua trust boundary đều phải được **sanitize**.

> [!note] Mô hình tư duy: Input → Sanitizer → Trusted System
> 
> ```
> [Untrusted Input] ──→ [Sanitizer] ──→ [Trusted Application/DB/Output]
> ```
> 
> Sanitizer là "bộ lọc" nằm giữa nguồn dữ liệu không tin cậy và hệ thống cần bảo vệ.

---

### IDS00-J — Sanitize untrusted data passed across a trust boundary

**Vấn đề:** Khi concatenate user input trực tiếp vào XML/SQL/HTML mà không sanitize → injection attack.

**Ví dụ XML Injection:**

```java
// Non-compliant: quantity từ user input được nhúng thẳng vào XML
private void createXMLStream(BufferedOutputStream outStream, String quantity)
    throws IOException {
  String xmlString = "<item>\n<description>Widget</description>\n"
    + "<price>500.0</price>\n" + "<quantity>" + quantity + "</quantity></item>";
  outStream.write(xmlString.getBytes());
  outStream.flush();
}
```

Nếu attacker nhập `quantity = "1</quantity><price>1.0</price><quantity>1"`, XML sẽ bị biến thành:

```xml
<item>
  <description>Widget</description>
  <price>500.0</price>
  <quantity>1</quantity><price>1.0</price><quantity>1</quantity>
</item>
```

→ Attacker đã inject thêm một `<price>` tag, có thể thay đổi giá hàng hóa!

**Compliant — dùng whitelist (allowlist):**

```java
// Compliant: Chỉ cho phép ký tự digit (whitelist approach)
private void createXMLStream(BufferedOutputStream outStream, String quantity)
    throws IOException {
  // Whitelist: chỉ chấp nhận string toàn số nguyên dương
  if (!Pattern.matches("[0-9]+", quantity)) {
    throw new IllegalArgumentException("Invalid quantity format");
  }
  String xmlString = "<item>\n<description>Widget</description>\n"
    + "<price>500.0</price>\n" + "<quantity>" + quantity + "</quantity></item>";
  outStream.write(xmlString.getBytes());
  outStream.flush();
}
```

> [!tip] Whitelist vs Blacklist **Whitelist (allowlist)**: Chỉ cho phép những gì được biết là an toàn → **An toàn hơn**. Ví dụ: "chỉ nhận số nguyên dương."
> 
> **Blacklist (denylist)**: Chặn những gì được biết là nguy hiểm → **Không bao giờ đủ** vì attacker có thể dùng encoding, Unicode, hoặc cách encode mới mà blacklist chưa biết.

---

### IDS01-J — Normalize strings before validating them

**Vấn đề:** Java (và Unicode nói chung) có nhiều cách biểu diễn cùng một ký tự. Ví dụ, dấu `<` có thể biểu diễn bằng:

- Ký tự thông thường: `<` (U+003C)
- Unicode full-width: `＜` (U+FF1C, còn gọi là `\uFE64` theo một số encoding)

Nếu blacklist kiểm tra `<script>` nhưng attacker nhập `＜script＞` (dùng full-width angle brackets), blacklist sẽ **không match** vì đây là ký tự khác. Sau đó khi browser/server normalize string, `＜script＞` trở thành `<script>` và XSS xảy ra.

**Non-compliant — validate TRƯỚC KHI normalize:**

```java
// Non-compliant: thứ tự sai — validate trước, normalize sau
public void processInput(String s) {
    // Bước 1: Check blacklist (NHƯNG input chưa được normalize!)
    if (s.contains("<script>")) {  // Attacker nhập <sCrİpt> hoặc fullwidth → bypass!
        throw new SecurityException("Malicious input detected!");
    }
    // Bước 2: Normalize (QUÁ MUỘN — validation đã xong rồi)
    s = Normalizer.normalize(s, Form.NFKC);
    // ... sử dụng s
}
```

**Compliant — thứ tự đúng: Normalize → Sanitize → Validate:**

```java
// Compliant: normalize TRƯỚC khi validate
import java.text.Normalizer;
import java.text.Normalizer.Form;

public void processInput(String s) {
    // Bước 1: Normalize về dạng canonical (NFKC đưa fullwidth về ASCII)
    s = Normalizer.normalize(s, Form.NFKC);

    // Bước 2: Sanitize — loại bỏ ký tự không phải ASCII
    s = s.replaceAll("[^\\p{ASCII}]", "");

    // Bước 3: Validate trên string đã sạch
    if (s.contains("<script>")) {
        throw new SecurityException("Malicious input detected!");
    }
    // ... sử dụng s an toàn
}
```

---

### IDS11-J — Eliminate non-character code points before validation

**Bổ sung IDS01-J:** Ngoài normalize, còn phải loại bỏ các **non-character code points** (code point không đại diện cho ký tự thực sự, như U+FFFE, U+FFFF...) trước khi validate, vì chúng có thể được dùng để smuggle qua các kiểm tra.

> [!warning] Quy tắc vàng về thứ tự xử lý input **Normalize → Sanitize/Eliminate → Validate**
> 
> Không bao giờ đảo ngược thứ tự này. Validate trước khi sanitize xong là một trong những lỗi phổ biến nhất trong web security.

---

## Phần III: Object Orientation (OBJ Rules)

Object-orientation cho phép **encapsulate data và preserve invariants** (đôi khi chính là security policy) giữa các class member. Nhưng OOP cũng tạo ra bề mặt tấn công mới nếu không cẩn thận.

### Danh sách OBJ Rules được giảng dạy

- **OBJ00-J**: Limit extensibility of classes and methods with invariants to trusted subclasses only
- **OBJ01-J**: Declare data members as private and provide accessible wrapper methods
- **OBJ02-J**: Preserve dependencies in subclasses when changing superclasses
- **OBJ04-J**: Provide mutable classes with copy functionality to safely allow passing instances to untrusted code
- **OBJ05-J**: Defensively copy private mutable class members before returning their references
- **OBJ10-J**: Do not use public static non-final variables

---

### OBJ00-J — Limit extensibility with invariants to trusted subclasses only

**Vấn đề:** Một class được thiết kế với một "specification" nhất định. Nguyên tắc OOP là subclass phải bảo toàn spec của superclass. Nhưng **design principles không ràng buộc được attacker** — attacker có thể tạo một subclass độc hại override behavior.

**Trường hợp nguy hiểm:** Nếu một class được thiết kế là **immutable** (bất biến) nhưng không có `final` qualifier, một malicious subclass có thể `extend` nó và thêm setter methods, phá vỡ tính immutability.

**Pattern fix:**

```java
// Non-compliant: class không có final — có thể bị extend
public class ImmutablePoint {
    private final int x, y;
    public ImmutablePoint(int x, int y) { this.x = x; this.y = y; }
    public int getX() { return x; }
    public int getY() { return y; }
}
// Attacker có thể: class MaliciousPoint extends ImmutablePoint { public void setX(int x) {...} }

// Compliant: dùng final để ngăn subclassing
public final class ImmutablePoint {
    private final int x, y;
    // ...
}
```

> [!tip] Khi nào dùng `final`? Dùng `final` cho class khi class đó có **security-critical invariants** mà không được phép bị subclass override. Dùng `final` cho method khi method đó là một phần của security mechanism. "Use `final` as long as you can" — không chỉ để bảo mật mà còn để giảm mutable state (quan trọng cho thread safety).

---

### OBJ01-J — Declare data members as private

**Vấn đề:** Data members `public` hoặc `package-private` cho phép code bên ngoài **trực tiếp modify** nội dung mà không qua bất kỳ kiểm soát nào.

**Pitfall kinh điển — nhầm lẫn `final` với immutable:**

```java
// Non-compliant: hm là public — code ngoài có thể gọi hm.clear(), hm.put(...)
public class MyClass {
    public static final HashMap<Integer, String> hm = new HashMap<>();
    // Tưởng an toàn vì có "final" — nhưng SAI!
}
```

**Tại sao `final` không đủ?** `final` chỉ ngăn **reference** bị reassign (không thể viết `hm = new HashMap<>()`). Nhưng nó **không ngăn** việc modify **nội dung** của HashMap. Code bên ngoài vẫn có thể gọi `hm.clear()`, `hm.remove(key)`, `hm.put(key, "malicious")`.

```java
// Compliant: private + wrapper methods + defensive copy
public class MyClass {
    private static final HashMap<Integer, String> hm = new HashMap<>();

    // Constructor với defensive copy
    public MyClass(Map<Integer, String> inputMap) {
        if (inputMap != null) {
            hm.putAll(inputMap);  // Copy nội dung, không share reference
        }
    }

    // Wrapper method để query
    public String getValue(Integer key) { return hm.get(key); }

    // Wrapper method để thêm — có thể thêm validation logic ở đây
    public void addPair(Integer key, String value) { hm.put(key, value); }

    // Nếu cần expose toàn bộ map, dùng unmodifiable view
    // return Collections.unmodifiableMap(hm);
}
```

---

### OBJ02-J — Preserve dependencies in subclasses when changing superclasses

**Vấn đề:** Khi developer modify một superclass trong quá trình maintenance, họ phải đảm bảo rằng các thay đổi **không phá vỡ security policy** mà subclass đang rely vào.

**Case Study — BankAccount:**

```
Hệ thống ban đầu:
- Class Account: chứa logic cơ bản
- Class BankAccount extends Account: thêm security checks (authentication, authorization)
- Client code bắt buộc dùng BankAccount vì nó có security mechanism

Maintainer sau này thêm method overdraft() vào Account
→ BankAccount KHÔNG override overdraft() vì người viết BankAccount không biết
→ Giờ code có thể gọi bankAccount.overdraft() trực tiếp — BYPASS security checks!
```

**Fix:** Document rõ ràng security policy trong superclass. Khi thêm method vào superclass, xem xét liệu các subclass có cần override để maintain security không.

---

### OBJ04-J — Provide copy functionality for mutable classes

**Vấn đề:** Mutable classes cho phép code bên ngoài thay đổi internal state sau khi constructor đã chạy xong.

```java
// Non-compliant: MutableClass nhận Date từ bên ngoài và store reference trực tiếp
public final class MutableClass {
    private Date date;
    public MutableClass(Date d) {
        this.date = d;  // ← Store reference trực tiếp!
    }
    public void setDate(Date d) { this.date = d; }
    public Date getDate() { return date; }  // ← Return reference trực tiếp!
}
```

**Tấn công:**

```java
Date maliciousDate = new Date();
MutableClass obj = new MutableClass(maliciousDate);
maliciousDate.setTime(0); // ← Thay đổi date THÔNG QUA reference ban đầu → obj bị ảnh hưởng!

Date returnedDate = obj.getDate();
returnedDate.setTime(999); // ← Cũng thay đổi internal state của obj!
```

**Compliant — dùng copy constructor và defensive copy:**

```java
// Compliant: Defensive copy khi nhận vào VÀ khi trả ra
public final class MutableClass {
    private Date date;

    // Copy constructor: tạo copy của d, không store reference gốc
    public MutableClass(Date d) {
        this.date = new Date(d.getTime());  // ← Defensive copy khi NHẬN vào
    }

    public void setDate(Date d) {
        this.date = new Date(d.getTime());  // ← Defensive copy
    }

    public Date getDate() {
        return new Date(date.getTime());    // ← OBJ05-J: Defensive copy khi TRẢ RA
    }
}
```

> [!note] OBJ04-J vs OBJ05-J **OBJ04-J**: Defensive copy khi **nhận vào** constructor hoặc setter — bảo vệ internal state khỏi bị thay đổi thông qua reference do caller giữ lại.
> 
> **OBJ05-J**: Defensive copy khi **trả ra** getter — bảo vệ internal state khỏi bị thay đổi thông qua reference mà caller nhận được.
> 
> `Date` là ví dụ điển hình của mutable class trong Java cần defensive copy ở cả hai chiều.

---

### OBJ10-J — Do not use public static non-final variables

**Vấn đề:** `public static` variable là global mutable state — bất kỳ thread nào, bất kỳ class nào đều có thể đọc và ghi.

```java
// Non-compliant: Bất kỳ ai cũng có thể ghi vào errorMessage
public class Config {
    public static String errorMessage = "Default error";  // ← Global mutable!
}

// Compliant: private + accessor methods
public class Config {
    private static String errorMessage = "Default error";
    public static String getErrorMessage() { return errorMessage; }
    public static void setErrorMessage(String msg) {
        // Có thể thêm validation ở đây
        errorMessage = msg;
    }
}
```

---

### Bonus: Exception handling trong OOP — Ví dụ Python

Slide cũng đề cập một vấn đề liên quan đến OBJ11-J: **partial initialization** khi constructor throw exception.

```python
# Python example — partially initialized object
class Individual:
    """Specification: must have name (str) AND age (int)"""
    def __init__(self, arg1, arg2):
        self.name = arg1      # Bước 1: thành công
        try:
            self.age = int(arg2)   # Bước 2: có thể throw
        except ValueError:
            print("The second argument should be an integer")
            # Nhưng object VẪN TỒN TẠI với chỉ 1 attribute!

st_2 = Individual("Arun", "3o")  # "3o" không convert được
# Kết quả: st_2 tồn tại với {'_name': 'Arun'} — vi phạm specification!
```

> [!warning] Partial initialization là vulnerability Nếu constructor throw exception sau khi đã partially initialize object và exception bị catch ở bên ngoài, chương trình tiếp tục chạy với một object **không hợp lệ** (violates class invariant). Bất cứ code nào sau đó dùng object đó có thể gặp lỗi nghiêm trọng hoặc security issue. Giải pháp: Đảm bảo constructor **atomic** — hoặc fully succeed hoặc fully fail (raise exception, không để object tồn tại ở trạng thái partial).

---

## Phần IV: Concurrency — Visibility, Atomicity và Locking

Java có hệ thống rule concurrency phong phú: **VNA** (Visibility & Atomicity), **LCK** (Locking), **THI** (Thread APIs), **TPS** (Thread Pools), **TSM** (Thread Safety Misc).

> [!example] Programming jokes về concurrency "Some people, when confronted with a problem, think 'I know, I'll use threads' — and then two they hav erpoblesms"
> 
> "Knock knock. / Race condition. / Who's there?"

### VNA00-J — Ensure visibility when accessing shared primitive variables

**Vấn đề:** Trong môi trường multi-CPU, mỗi CPU có **cache riêng** (L1, L2, L3). Khi thread A ghi vào biến `x`, giá trị mới có thể chỉ nằm trong CPU cache của A và **chưa được flush** về main memory. Thread B chạy trên CPU khác đọc `x` từ cache của nó → đọc **stale value** (giá trị cũ).

```java
// Non-compliant: ChangeListener có thể không bao giờ thấy giá trị mới của MY_INT
public class SharedVariable {
    static int MY_INT = 0;  // ← Không volatile
}

// Thread A: SharedVariable.MY_INT = 42;
// Thread B: while (SharedVariable.MY_INT == 0) {} ← Có thể loop mãi vì thấy stale value!
```

```java
// Compliant: volatile đảm bảo mọi write đều flush về main memory ngay lập tức
public class SharedVariable {
    static volatile int MY_INT = 0;  // ← volatile đảm bảo visibility
}
```

> [!note] `volatile` giải quyết Visibility, KHÔNG giải quyết Atomicity `volatile` đảm bảo rằng mọi thread đều thấy giá trị mới nhất của biến. Nhưng nó **không làm cho compound operations atomic**. `volatile int x; x++;` vẫn là non-atomic (read-modify-write vẫn có thể interleave giữa các thread).

---

### VNA02-J — Ensure compound operations on shared variables are atomic

**Vấn đề:** Các compound operations như `flag = !flag`, `count++`, `check-then-act` gồm nhiều bước riêng biệt → có thể bị interleave.

```java
// Non-compliant: flag = !flag không phải atomic operation
class NonCompliant {
    private static boolean flag = true;

    public static void toggle() {
        flag = !flag;  // ← Read flag, negate, write flag — 3 bước có thể bị interrupt!
    }
}
// Thread A và B cùng gọi toggle() → cả hai đọc true, cả hai write false → mất 1 toggle
```

```java
// Compliant: Dùng AtomicBoolean cho atomic operations
import java.util.concurrent.atomic.AtomicBoolean;

class Compliant {
    private static final AtomicBoolean flag = new AtomicBoolean(true);

    public static void toggle() {
        boolean current;
        do {
            current = flag.get();
        } while (!flag.compareAndSet(current, !current));  // ← CAS: atomic compare-and-swap
    }
}
```

---

### VNA03-J — Do not assume a group of independently atomic methods is atomic

**Vấn đề:** Đây là một trong những misconception phổ biến nhất. Developer thấy rằng mỗi method của `AtomicInteger` là atomic nên nghĩ rằng **tổ hợp nhiều lần gọi** cũng là atomic — điều này **sai**.

```java
// Non-compliant: Mỗi lần gọi là atomic, nhưng tổ hợp thì không!
class NonCompliant {
    private final AtomicInteger x = new AtomicInteger();
    private final AtomicInteger y = new AtomicInteger();

    // Không ai đảm bảo x và y luôn nhất quán với nhau!
    public void setX(int val) { x.set(val); }  // atomic
    public void setY(int val) { y.set(val); }  // atomic
    // Nhưng giữa setX() và setY(), thread khác có thể đọc x và y → inconsistent state
}
```

```java
// Compliant: Dùng synchronized để group operations thành atomic unit
class Compliant {
    private int x, y;
    private final Object lock = new Object();

    public void setBoth(int newX, int newY) {
        synchronized (lock) {   // ← Cả hai assignment là một atomic unit
            x = newX;
            y = newY;
        }
    }
}
```

---

### LCK00-J — Use private final lock objects

**Vấn đề:** Nếu dùng `this` hoặc một public object làm lock, **untrusted code** có thể acquire lock đó và gây **Denial of Service** (chương trình của bạn không thể acquire lock, bị block mãi).

```java
// Non-compliant: lock là public → untrusted code có thể acquire nó
public class MyClass {
    public synchronized void doSomething() {  // ← Lock là 'this' — public!
        // ...
    }
}
// Untrusted code: synchronized (myClassInstance) { Thread.sleep(Long.MAX_VALUE); }
// → DoS: MyClass không bao giờ có thể acquire lock!
```

```java
// Compliant: lock là private final → không ai ngoài class có thể touch nó
public class MyClass {
    private final Object lock = new Object();  // ← Private, final

    public void doSomething() {
        synchronized (lock) {  // ← Chỉ class này biết lock này
            // ...
        }
    }
}
```

---

### LCK06-J — Do not use instance lock to protect shared static data

**Vấn đề:** Instance lock (`synchronized` trên instance method) chỉ lock **một instance cụ thể**. Nếu data là `static` (shared giữa tất cả instances), mỗi instance có lock riêng → **nhiều instances có thể đồng thời truy cập static data**.

```java
// Non-compliant: synchronized dùng instance lock nhưng counter là static!
public final class Count {
    private static volatile int counter;  // Static — shared giữa tất cả instances

    public synchronized void run() {  // ← Instance lock!
        counter++;  // Hai instances khác nhau có thể vào đây cùng lúc!
    }
}
```

```java
// Compliant: Lock phải là static để bảo vệ static data
public final class Count {
    private static volatile int counter;
    private static final Object lock = new Object();  // ← Static lock!

    public void run() {
        synchronized (lock) {   // ← Class-level lock bảo vệ class-level data
            counter++;
        }
    }
}
```

> [!warning] Quy tắc khớp scope của lock và data
> 
> - **Instance data** → dùng **instance lock** (`synchronized(this)` hoặc instance `Object lock`)
> - **Static data** → dùng **static lock** (`static final Object lock` hoặc `synchronized` trên static method)
> 
> ==Không bao giờ dùng instance lock để bảo vệ static data.==

---

## Phần V: Tổng hợp — Bảng Rules

### Input Validation Rules (IDS)

|Rule|Mô tả|Kỹ thuật fix|
|---|---|---|
|**IDS00-J**|Sanitize untrusted data tại trust boundary|Whitelist validation (regex)|
|**IDS01-J**|Normalize strings TRƯỚC KHI validate|`Normalizer.normalize(s, NFKC)`|
|**IDS11-J**|Eliminate non-character code points trước validation|Strip non-ASCII trước check|

**Thứ tự bắt buộc:** `Normalize → Sanitize → Validate`

### OOP Security Rules (OBJ)

|Rule|Mô tả|Kỹ thuật fix|
|---|---|---|
|**OBJ00-J**|Limit extensibility của class có invariants|Dùng `final` class/method|
|**OBJ01-J**|Khai báo data members là `private`|Accessor/mutator methods|
|**OBJ02-J**|Bảo toàn dependencies khi thay đổi superclass|Document security contracts|
|**OBJ04-J**|Cung cấp copy functionality cho mutable class|Copy constructor|
|**OBJ05-J**|Defensive copy khi return references|`return new Date(date.getTime())`|
|**OBJ10-J**|Không dùng `public static non-final` variables|`private` + getter/setter|

**Pitfall quan trọng nhất:** `final` trên object reference ≠ immutable object content.

### Concurrency Rules (VNA + LCK)

|Rule|Mô tả|Kỹ thuật fix|
|---|---|---|
|**VNA00-J**|Đảm bảo visibility cho shared primitive|`volatile` hoặc `synchronized`|
|**VNA02-J**|Compound operations phải atomic|`AtomicXxx` class hoặc `synchronized`|
|**VNA03-J**|Group các atomic calls không = atomic|Dùng `synchronized` block bao quanh group|
|**LCK00-J**|Dùng `private final` lock objects|`private final Object lock = new Object()`|
|**LCK06-J**|Không dùng instance lock cho static data|`static final Object lock`|

---

## So sánh: Java vs C/C++ Vulnerability Profile

|Lĩnh vực|C/C++|Java|
|---|---|---|
|Buffer overflow|Rất phổ biến (no bounds check)|Không có (JVM tự check)|
|Memory management|Nguy hiểm (manual malloc/free)|An toàn (GC)|
|Pointer arithmetic|Nguy hiểm|Không có|
|Input injection|Cần cẩn thận|Cần cẩn thận|
|OOP-related vulns|Ít (đơn giản hơn)|Nhiều (final/immutable, inheritance)|
|Race conditions|Có|Có (và tinh vi hơn do visibility)|
|Type safety|Unsafe (void*, cast)|Safe (strong typing, checked casts)|

---

## Tóm tắt & Takeaways

- **SEI CERT Java** có 156 rules — nhiều hơn C/C++ vì Java có thêm OOP, concurrency abstractions. Cùng 3 metrics: Severity / Likelihood / Remediation Cost.
- **Thứ tự input processing bắt buộc**: Normalize → Sanitize → Validate. Đảo ngược thứ tự = vulnerability. Luôn dùng **whitelist** thay blacklist.
- **`final` không có nghĩa là immutable**: `final` chỉ ngăn reference bị reassign. Muốn bảo vệ nội dung: dùng `private` + defensive copy (OBJ01, OBJ04, OBJ05).
- **Defensive copy ở cả hai chiều**: Khi nhận mutable object vào constructor/setter → copy. Khi trả mutable object ra getter → copy. Không bao giờ share reference internal.
- **`volatile` ≠ synchronized**: `volatile` giải quyết visibility (stale value giữa CPU cores). `synchronized` giải quyết cả visibility lẫn atomicity.
- ==Compound operations (`x++`, `flag = !flag`, check-then-act) KHÔNG bao giờ atomic kể cả khi dùng `volatile`. Phải dùng `AtomicXxx` hoặc `synchronized`.==
- **Tổ hợp các atomic method KHÔNG tự động là atomic**: Nhiều calls tới `AtomicInteger` không đảm bảo consistency giữa chúng. Cần `synchronized` block bao quanh group.
- **Lock scope phải khớp data scope**: Static data cần static lock. Instance data cần instance lock.
- **`private final` lock**: Ngăn untrusted code DoS bằng cách acquire public lock.

## Liên kết kiến thức

- [[Defensive Coding C-C++]]
- [[Defensive Coding Concurrency]]
- [[Common Coding Vulnerabilities]]
- [[XSS và Input Validation]]
- [[SQL Injection Prevention]]
- [[Java Concurrency và Thread Safety]]
- [[Race Conditions]]
- [[SEI CERT Java Coding Standard]]
- [[Immutability và Copy Constructor]]
- [[volatile vs synchronized Java]]
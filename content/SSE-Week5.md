---

tags:

- secure-software-engineering
- defensive-coding
- concurrency
- deadlock
- thread-safety
- code-review

---

# Defensive Coding for Concurrency và Code Review

## Tổng quan

Bài giảng tuần 5 bao gồm hai chủ đề lớn. 
**Phần I: Concurrency** — đi sâu hơn tuần 4, từ việc nhận diện race condition và liveness hazard đến hai kỹ năng thực hành cốt lõi: 
(1) tránh deadlock một cách có hệ thống và  
(2) thiết kế thread-safe class từ đầu hoặc mở rộng class có sẵn. 
**Phần II: Code Review** — giới thiệu phương pháp, đặc điểm của modern code review, và bộ checklist toàn diện cho general, security, testing, và documentation. 
Điểm nhấn của tuần này là: ==concurrency vulnerability rất khó phát hiện và rất dễ tái phát nếu không có phương pháp luận rõ ràng — documentation và systematic design là chìa khóa==.

---

## Phần I: Concurrency

### Bức tranh tổng quát

Concurrency là nguồn gốc của nhiều vulnerability nghiêm trọng, và đặc điểm làm nó khó hơn các loại bug khác là: **không deterministic** (không phải lúc nào cũng reproduce được), **timing-dependent** (chỉ xảy ra với timing cụ thể), và **hard to detect by testing** (các công cụ test thông thường không đủ mạnh để cover mọi interleaving).

Bài giảng tổ chức concurrency theo outline:

1. Race condition và liveness hazard (deadlock, starvation, livelock)
2. Tránh deadlock — lý thuyết và guideline
3. Xây dựng thread-safe class — 3 bước thiết kế
4. Thêm operations vào thread-safe class — 4 phương pháp

---

### 1. Race Condition — Nhắc lại

**Race condition** xảy ra khi kết quả của một chương trình phụ thuộc vào **thứ tự thực thi không xác định** (timing) của các thread. Ví dụ cổ điển: hai thread cùng thực hiện `count++` — mỗi lần có thể chỉ tăng 1 thay vì 2.

Để tránh race condition: **identify mọi shared mutable object** trong chương trình và đảm bảo class chứa nó là **thread-safe**.

> [!note] Định nghĩa Thread-Safe Class (Java Concurrency in Practice) "A class is thread-safe if **no set of operations** performed sequentially or concurrently on instances of a thread-safe class **can cause an instance to be in an invalid state**."
> 
> Chú ý: cần phải biết **"invalid state" là gì** — tức là phải hiểu specification của class trước. Không có spec = không thể đánh giá thread safety.

---

### 2. Liveness Hazards — Ba loại chính

**Liveness hazard** (nguy cơ liveness) là tình huống một hay nhiều thread không thể tiếp tục tiến triển, làm chương trình "đóng băng" một phần hoặc hoàn toàn. Phân biệt với race condition (sai kết quả nhưng vẫn chạy): liveness hazard khiến chương trình **không chạy được**.

#### 2.1 Deadlock

**Deadlock** là liveness hazard phổ biến nhất. Xảy ra khi:

- Thread A giữ lock X, đang chờ lock Y
- Thread B giữ lock Y, đang chờ lock X
- → Cả hai đợi nhau mãi mãi (**circular wait**)

#### 2.2 Starvation

**Starvation** xảy ra khi một thread bị từ chối tài nguyên liên tục và không thể tiến triển. Ví dụ: một thread liên tục dùng `tryLock` nhưng luôn thất bại vì thread khác luôn giữ lock trước. Nguyên nhân thường là thread priority không hợp lý hoặc một thread giữ lock quá lâu.

#### 2.3 Livelock

**Livelock**: thread không bị blocked nhưng vẫn không tiến triển được vì **liên tục retry một operation sẽ luôn fail**. Ví dụ: hai người lịch sự cùng bước sang một bên để nhường đường, nhưng mỗi lần lại bước sang cùng một bên → không ai qua được.

> [!tip] So sánh ba loại liveness hazard
> 
> |Loại|Thread có bị block không?|Nguyên nhân điển hình|
> |---|---|---|
> |**Deadlock**|Có — block mãi mãi|Circular wait — hai thread chờ lock của nhau|
> |**Starvation**|Có — block lâu không ra được|Thread priority, lock held quá lâu|
> |**Livelock**|Không — đang "chạy" nhưng vô nghĩa|Retry logic phản ứng với nhau|

---

### 3. Lock-Ordering Deadlock

#### Ví dụ kinh điển: LeftRightDeadlock

```java
public class LeftRightDeadlock {
    private final Object left  = new Object();
    private final Object right = new Object();

    public void leftRight() {
        synchronized (left) {          // Bước 1: lock LEFT
            synchronized (right) {     // Bước 2: lock RIGHT
                doSomething();
            }
        }
    }

    public void rightLeft() {
        synchronized (right) {         // Bước 1: lock RIGHT
            synchronized (left) {      // Bước 2: lock LEFT
                doSomethingElse();
            }
        }
    }
}
```

**Kịch bản deadlock:**

```
Thread A gọi leftRight():   lock LEFT ✓  →  chờ RIGHT...
Thread B gọi rightLeft():   lock RIGHT ✓ →  chờ LEFT...
→ Cả hai block nhau mãi mãi!
```

#### Ví dụ thực tế hơn: transferMoney

```java
public void transferMoney(Account from, Account to, int amount) {
    synchronized (from) {         // Lock tài khoản nguồn
        synchronized (to) {       // Lock tài khoản đích
            from.debit(amount);
            to.credit(amount);
        }
    }
}
```

**Thread A**: `transferMoney(myAccount, yourAccount, 1)` → lock `myAccount` → chờ `yourAccount`

**Thread B**: `transferMoney(yourAccount, myAccount, 1)` → lock `yourAccount` → chờ `myAccount`

→ **Deadlock!** Và đây là case khó hơn vì thứ tự lock phụ thuộc vào **argument của caller** — code nhìn vào không thấy deadlock ngay.

---

### 4. Tránh Deadlock — Ba kỹ thuật

#### Kỹ thuật 1: Fixed Global Lock Order

> **Lý thuyết:** Chương trình sẽ không có lock-ordering deadlock nếu tất cả threads acquire các lock họ cần theo **một thứ tự toàn cục cố định (fixed global order)**.

**Ví dụ kiểm tra:**

- Thread A lock: `a → b → c → d → e`
    
- Thread B lock: `c → f → e`
    
- → **Không deadlock** — xét hai lock bất kỳ A và B đều acquire theo thứ tự nhất quán
    
- Thread A lock: `a → b → c → d → e`
    
- Thread B lock: `e → f → c`
    
- → **Có thể deadlock** — Thread A lock `c` trước `e`; Thread B lock `e` trước `c` → circular!
    

**Fix cho transferMoney** — dùng `System.identityHashCode()` để tạo thứ tự toàn cục:

```java
private static final Object tieLock = new Object(); // Cho trường hợp hash trùng

public void transferMoneyFixed(Account from, Account to, int amount) {
    int fromHash = System.identityHashCode(from);
    int toHash   = System.identityHashCode(to);

    if (fromHash < toHash) {
        synchronized (from) {
            synchronized (to) { transfer(from, to, amount); }
        }
    } else if (fromHash > toHash) {
        synchronized (to) {
            synchronized (from) { transfer(from, to, amount); }
        }
    } else {
        // Hash trùng — dùng tie-breaking lock
        synchronized (tieLock) {
            synchronized (from) {
                synchronized (to) { transfer(from, to, amount); }
            }
        }
    }
}
```

Dù caller truyền `(myAccount, yourAccount)` hay `(yourAccount, myAccount)`, code **luôn lock account có hash thấp hơn trước** → không có circular wait.

#### Kỹ thuật 2: Open Calls (Strive for Single-Lock Programs)

> **Lý thuyết:** Chương trình không bao giờ acquire nhiều hơn một lock tại một thời điểm thì **không thể có lock-ordering deadlock**.

> **Guideline:** Cố gắng dùng **open calls** — gọi method mà không giữ bất kỳ lock nào — xuyên suốt chương trình.

**Ví dụ: Taxi-Dispatcher deadlock**

```java
// Non-compliant: Deadlock tinh vi — Taxi gọi Dispatcher trong khi giữ lock Taxi
class Taxi {
    public synchronized void setLocation(Point location) {
        this.location = location;
        if (location.equals(destination))
            dispatcher.notifyAvailable(this); // ← Gọi method trên Dispatcher khi đang giữ lock Taxi!
    }
    public synchronized Point getLocation() { return location; }
}

class Dispatcher {
    public synchronized Image getImage() {
        Image image = new Image();
        for (Taxi t : taxis)
            image.drawMarker(t.getLocation()); // ← Gọi method trên Taxi khi đang giữ lock Dispatcher!
        return image;
    }
}
```

Nếu Thread A gọi `taxi.setLocation()` (lock Taxi) đồng thời Thread B gọi `dispatcher.getImage()` (lock Dispatcher) → circular wait!

```java
// Compliant: Shrink synchronized blocks — chỉ lock khi thực sự cần
class Taxi {
    public void setLocation(Point location) {
        boolean reachedDestination;
        synchronized (this) {
            this.location = location;
            reachedDestination = location.equals(destination);
        } // ← Release lock TRƯỚC KHI gọi dispatcher
        if (reachedDestination)
            dispatcher.notifyAvailable(this); // ← Open call: không giữ lock nào
    }
}

class Dispatcher {
    public Image getImage() {
        Set<Taxi> copy;
        synchronized (this) {
            copy = new HashSet<>(taxis); // ← Chỉ copy set, release lock ngay
        }
        Image image = new Image();
        for (Taxi t : copy)
            image.drawMarker(t.getLocation()); // ← Open call trên copy
        return image;
    }
}
```

> [!warning] Nhược điểm của Open Calls Khi sử dụng open calls, các thao tác có thể **không còn atomic** từ góc nhìn bên ngoài. Code cần được thiết kế để chịu được sự không-nhất-quán tạm thời này, hoặc phải có cơ chế khác đảm bảo consistency.

#### Kỹ thuật 3: Timed tryLock

> **Lý thuyết:** Chương trình sẽ không deadlock nếu không thread nào giữ lock mãi mãi.

```java
// Sử dụng explicit Lock với timeout
public boolean transferWithTimeout(Account from, Account to, int amount)
        throws InterruptedException {
    long fixedDelay = ...; long randMod = ...;

    while (true) {
        if (from.lock.tryLock()) {
            try {
                if (to.lock.tryLock()) {
                    try {
                        from.debit(amount); to.credit(amount);
                        return true;
                    } finally { to.lock.unlock(); }
                }
            } finally { from.lock.unlock(); }
        }
        // Không acquire được cả hai → chờ random delay rồi retry
        Thread.sleep(fixedDelay + rnd.nextLong() % randMod);
    }
}
```

`tryLock()` không block mãi mãi — nếu không acquire được, return `false` ngay hoặc sau timeout. Chương trình có thể retry hay xử lý gracefully.

---

### 5. Thiết kế Thread-Safe Class từ đầu — 3 bước

Đây là quy trình cốt lõi của bài giảng — áp dụng được cho mọi class cần thread safety.

#### Bước 1: Identify variables forming the object's state

Xác định **tất cả biến tạo nên state** của object — bao gồm biến instance, biến static, và cả state của các object được tham chiếu.

#### Bước 2: Identify the requirements

Không thể đảm bảo thread safety mà không hiểu specification. Requirements bao gồm:

- **Class invariants**: Ràng buộc luôn đúng trên state, ví dụ `saving + investment = TOTAL_BALANCE`
- **Preconditions/postconditions** của từng method

#### Bước 3: Establish a locking policy

Thiết lập chính sách đồng bộ hóa — **mỗi biến state phải được bảo vệ bởi đúng một lock** — và implement nhất quán.

> [!example] Ví dụ: Banking System — 3 bước thiết kế
> 
> **Bước 1 — State variables:** `saving`, `investment` trong `BAccount`
> 
> **Bước 2 — Requirements:**
> 
> - Invariant: `saving + investment = 10,000,000` (hằng số)
> - `invest(amount)`: `saving -= amount` VÀ `investment += amount` phải là một atomic operation
> 
> **Bước 3 — Locking policy:** Dùng intrinsic lock của `BAccount` instance (`synchronized` method) để guard cả `saving` và `investment`. Vì hai biến này liên kết với nhau qua invariant, **phải dùng CÙNG MỘT lock** để cập nhật cả hai.
> 
> ```java
> class BAccount {
>     private int saving;
>     private int investment;
> 
>     public synchronized void invest(int amount) {
>         saving -= amount;       // Atomic với investment update
>         investment += amount;   // nhờ cùng lock
>     }
> 
>     public synchronized String toString() {
>         return "Saving: " + saving + "; Investment: " + investment;
>     }
> }
> ```

---

### 6. Thêm Operations vào Thread-Safe Class — 4 phương pháp

Khi muốn thêm operation mới vào một thread-safe class có sẵn, có 4 cách tiếp cận, theo thứ tự từ **an toàn nhất** đến **dễ bị lỗi nhất**:

#### Phương pháp 1: Modify class trực tiếp ✓✓ (An toàn nhất)

Thêm method mới vào class gốc, dùng cùng locking policy. Locking policy tập trung trong một class → dễ maintain, ít lỗi nhất.

**Áp dụng khi:** Có quyền truy cập source code của class.

#### Phương pháp 2: Extending the class ✓

Tạo subclass, override hoặc thêm method mới, dùng cùng locking policy của superclass.

```java
// Ví dụ: thêm putIfAbsent() vào Vector (thread-safe, locking policy là synchronized method)
public class BetterVector<E> extends Vector<E> {
    public synchronized boolean putIfAbsent(E x) {
        boolean absent = !contains(x); // synchronized kế thừa từ Vector
        if (absent) add(x);
        return absent;
    }
}
```

**Điều kiện áp dụng:**

- Biết locking policy của superclass
- Có thể implement đúng cùng locking policy

> [!warning] Fragile hơn phương pháp 1 Locking policy bị phân tán giữa superclass và subclass — nếu superclass thay đổi locking policy mà không thông báo, subclass bị broken.

#### Phương pháp 3: Client-Side Locking ✗ (Fragile)

Đặt lock bên ngoài class, trong code của client.

```java
// Client-side locking — KHÔNG khuyến khích
class ListHelper<E> {
    public List<E> list = Collections.synchronizedList(new ArrayList<>());

    public synchronized boolean putIfAbsent(E x) { // ← Lock trên 'this' của ListHelper
        boolean absent = !list.contains(x);
        if (absent) list.add(x);
        return absent;
    }
}
```

**Vấn đề:** Lock trong `ListHelper` và lock bên trong `synchronizedList` là **hai lock khác nhau** → không có mutual exclusion thực sự. Fix cần `synchronized (list)` thay vì `synchronized` trên method.

**Còn fragile hơn extending** vì locking policy phân tán vào class hoàn toàn không liên quan.

#### Phương pháp 4: Composition ✓✓ (An toàn nhưng có overhead)

Wrap class gốc trong một class mới, expose tất cả methods qua wrapper, thêm synchronization ở wrapper layer.

```java
public class ImprovedList<E> {
    private final List<E> list;

    public ImprovedList(List<E> list) { this.list = list; }

    public synchronized boolean putIfAbsent(E x) {
        boolean absent = !list.contains(x);
        if (absent) list.add(x);
        return absent;
    }

    public synchronized boolean add(E e) { return list.add(e); }
    public synchronized boolean remove(Object o) { return list.remove(o); }
    // ... expose all other List methods
}
```

**Ưu điểm:** Không cần biết locking policy của class gốc — thêm lock riêng ở tầng wrapper. **Nhược điểm:** Overhead từ double synchronization (wrapper lock + list's own lock).

> [!tip] So sánh 4 phương pháp
> 
> |Phương pháp|Fragility|Khi dùng|
> |---|---|---|
> |Modify directly|Ít nhất|Có source code|
> |Extending|Trung bình|Biết locking policy, không có source|
> |Client-side locking|Cao|Hiếm khi nên dùng|
> |Composition|Thấp (nhưng overhead)|Không biết/không thể match locking policy|

---

### 7. Quy tắc thực hành — Rule #1: Reduce the State

> **"The smaller the state is, the safer it is."**

- Object **không có mutable state** → **tự động thread-safe** (stateless object)
- Dùng `final` cho mọi biến có thể (`final` không chỉ tốt cho immutability mà còn **giảm shared mutable state**)

```java
// MyStack có 3 state variables: maxSize, stackArray, top
// → Cần protect cả 3 khi có concurrent access
public class MyStack {
    private final int maxSize;    // final → không mutable → không cần sync
    private long[] stackArray;    // mutable → cần sync
    private int top;              // mutable → cần sync
}
```

---

### 8. Documentation — Công cụ mạnh nhất

> **"Documentation is one of the most powerful tools for managing thread safety."**

Cần document hai điều rõ ràng:

- **Thread safety guarantees cho clients**: Class có thread-safe không? Caller có cần tự sync không?
- **Synchronization policy cho maintainers**: Lock nào bảo vệ biến nào? Tại sao?

Không document locking policy → maintainer có thể vô tình phá vỡ thread safety khi thay đổi code.

---

## Phần II: Code Review

### Code Review là gì?

**Code review** (hay peer review) là quá trình **kiểm tra có hệ thống source code** bởi người khác ngoài tác giả, nhằm tìm defect và cải thiện chất lượng.

**Modern code review** (theo nghiên cứu Bacchelli & Bird, ICSE 2013) có đặc điểm:

- **Informal** — không nhất thiết phải qua quy trình cứng nhắc
- **Tool-based** — hỗ trợ bởi platform như GitHub Pull Request, Gerrit, Microsoft Team Explorer
- **Regular** — xảy ra thường xuyên trong quy trình phát triển

### Lợi ích của Code Review

Ngoài mục đích tìm bug, code review còn mang lại nhiều lợi ích quan trọng không kém:

|Nhóm lợi ích|Chi tiết|
|---|---|
|**Chất lượng code**|Tìm defect, cải thiện code, đề xuất giải pháp thay thế|
|**Kiến thức**|Transfer kiến thức giữa team members, team awareness|
|**Quy trình**|Cải thiện dev processes, track rationale của quyết định|
|**Ownership**|Share code ownership, tránh single-point-of-failure về kiến thức|
|**Ổn định**|Tránh build breaks|
|**Đánh giá**|Team assessment|

### Thực hành Code Review hiệu quả

**Tốc độ review:** Duy trì dưới **500 LOC/giờ**. Nghiên cứu cho thấy defect density giảm đáng kể khi review quá nhanh hơn ngưỡng này. Đọc với số lượng vừa phải, tốc độ chậm hơn, trong thời gian hạn chế = hiệu quả nhất.

**Best practices:**

- Author nên **annotate source code trước** khi review — cung cấp context, giải thích, design choices
- **Dùng checklist** để đảm bảo không bỏ sót hạng mục quan trọng
- **Thiết lập quy trình fix defect** — ví dụ dùng tracking system (Jira, GitHub Issues)
- **Xây dựng văn hóa code review tích cực** — không phải để chỉ trích mà để cải thiện cùng nhau

---

### Code Review Checklist — 4 nhóm

#### Nhóm 1: General (Tổng quát)

- Code có **hoạt động đúng không**? Logic có correct không?
- Mọi đoạn code có **dễ hiểu không**?
- Có tuân thủ **coding conventions** không?
- Có **redundant code** không?
- Code có **modular** nhất có thể không?
- Có thể thay **global variables** bằng local không?
- Có **commented-out code** nào không cần thiết không?
- **Loops có terminate** không?
- Có đoạn code nào có thể **thay bằng library function** không?

#### Nhóm 2: Security (Bảo mật)

- Mọi **data input** có được kiểm tra (type, length, format, range) và encoded không?
- Khi dùng **third-party utilities**, lỗi trả về có được catch không?
- **Output values** có được kiểm tra và encoded không?
- **Invalid parameter values** có được xử lý không?
- Mọi **secure coding rules** có được tuân thủ không?

#### Nhóm 3: Testing (Kiểm thử)

- Code có **testable** không?
- Có **tests tồn tại** và comprehensive không?
- Unit tests có thực sự test **intended functionality** không?
- **Array bounds** có được kiểm tra cho out-of-bound errors không?
- Có test code nào có thể **thay bằng existing API** không?

#### Nhóm 4: Documentation (Tài liệu)

- **Comments** có tồn tại và mô tả đúng intent của code không?
- Mọi **functions** có được commented không?
- **Unusual behavior** và edge-case handling có được mô tả không?
- **Third-party libraries** có được document về use và function không?
- **Data structures** và units of measurement có được giải thích không?
- Có **incomplete code** nào không? Nên remove hay flag bằng `TODO`?

---

### Code Review Example — Các lỗi thường gặp

Khi review code, các vấn đề phổ biến cần chú ý:

- **Comments thiếu hoặc không đủ thông tin** (vi phạm nhóm Documentation)
- **Coding style không nhất quán** (vi phạm nhóm General)
- **Variables không bao giờ được dùng** (vi phạm nhóm General — redundant code)
- **Không xử lý overflow** (vi phạm nhóm Security — INT32-C)
- Logic errors, off-by-one, missing null checks...

---

## Bài tập trong slide

### Exercise 1: Phân tích Deadlock (DLExample.java — Taxi/Dispatcher)

**Đề:** Xác định xem Taxi-Dispatcher có deadlock không và giải thích.

> [!tip] Gợi ý Vẽ bảng "Thread → Locks cần acquire theo thứ tự". Thread "GPS" cần lock Taxi rồi lock Dispatcher. Thread "UI" cần lock Dispatcher rồi lock Taxi. Thứ tự ngược nhau → deadlock. Fix bằng open calls: release lock của mình trước khi gọi method của object khác.

### Exercise 2: Dining Philosophers (DiningPhil.java)

**Đề:** Fix deadlock trong Dining Philosophers problem.

> [!tip] Gợi ý Áp dụng fixed global lock order: mỗi philosopher luôn pick up fork có index thấp hơn trước. Philosopher cuối cùng (ngồi giữa fork N-1 và fork 0) sẽ phải pick fork 0 trước fork N-1 — ngược với các philosopher khác — phá vỡ circular wait.

### Exercise 3: Banking Race Condition (Banking.java)

**Đề:** Áp dụng 3-step process để redesign Banking.java — trả lời: shared variables, thread-safe classes, mutable states, requirements, locking policy.

> [!tip] Gợi ý
> 
> - **Shared variables:** `saving` và `investment` trong `BAccount`
> - **Thread-safe class:** `BAccount` (class chứa shared state)
> - **Mutable state:** `saving`, `investment`
> - **Requirements:** Invariant `saving + investment = TOTAL` phải luôn đúng; `invest()` phải atomic
> - **Locking policy:** Dùng `synchronized` trên `BAccount`'s intrinsic lock cho cả `invest()` và `toString()`; cùng một lock vì hai biến có invariant liên quan nhau

---

## So sánh các kỹ thuật tránh Deadlock

|Kỹ thuật|Mô tả|Điều kiện áp dụng|Nhược điểm|
|---|---|---|---|
|**Fixed global order**|Tất cả threads acquire locks theo thứ tự toàn cục|Biết trước tất cả locks cần acquire|Đôi khi không biết thứ tự tự nhiên|
|**Open calls**|Không gọi method ngoài khi đang giữ lock|Mọi trường hợp nếu có thể|Operations có thể không atomic nữa|
|**Timed tryLock**|Không giữ lock mãi mãi — timeout và retry|Cần explicit `Lock` class|Overhead, cần random delay để tránh livelock|

---

## Tóm tắt & Takeaways

**Concurrency:**

- Ba loại liveness hazard: **Deadlock** (circular wait), **Starvation** (bị từ chối tài nguyên), **Livelock** (chạy nhưng không tiến triển).
- Ba kỹ thuật tránh deadlock: **Fixed global lock order**, **Open calls** (shrink synchronized blocks), **Timed tryLock**.
- Quy trình **3 bước thiết kế thread-safe class**: (1) Identify state, (2) Identify requirements/invariants, (3) Establish locking policy.
- Bốn phương pháp thêm operation vào thread-safe class theo thứ tự an toàn nhất: **Modify → Extend → Client-side → Composition**.
- ==Rule #1: Reduce the state. Object không có mutable state là tự động thread-safe. Dùng `final` nhiều nhất có thể.==
- **Documentation** locking policy là bắt buộc — không document = maintainer sẽ vô tình phá vỡ thread safety.

**Code Review:**

- Modern code review: **informal, tool-based, regular**. Lợi ích vượt xa việc tìm bug — bao gồm knowledge transfer, shared ownership, team awareness.
- Tốc độ review: **dưới 500 LOC/giờ** để đạt hiệu quả cao nhất.
- Dùng **checklist có cấu trúc** bao gồm: General, Security, Testing, Documentation.
- **Author annotate trước** khi review, **positive culture**, **tracking system** cho defects.

## Liên kết kiến thức

- [[Defensive Coding Java]]
- [[Race Conditions]]
- [[Deadlock và Liveness Hazards]]
- [[Thread-Safe Class Design]]
- [[Java Concurrency in Practice]]
- [[Code Review và Static Analysis]]
- [[Lock Ordering và Open Calls]]
- [[Dining Philosophers Problem]]
- [[VNA LCK CERT Java Rules]]
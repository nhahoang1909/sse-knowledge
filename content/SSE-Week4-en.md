---

tags:

- secure-software-engineering
- defensive-coding
- java
- CERT-rules
- OOP-security
- concurrency

---

# Defensive Coding 2: Java and SEI CERT Java Coding Standard

## Overview

Week 4's lecture applies the defensive coding philosophy to the Java language. Java differs from C/C++ in that the JVM already handles many memory issues (no pointer arithmetic, has garbage collection, automatic bounds checking), but Java introduces **new classes of vulnerabilities** specific to OOP and concurrency. The lecture is organized around 3 main rule groups: **(1) Input Validation & Data Sanitization** — handling untrusted data; **(2) Object Orientation** — protecting class invariants and encapsulation; **(3) Visibility & Atomicity / Locking** — ensuring thread safety. The SEI CERT Java Coding Standard has **156 rules** — more than both C (99) and C++ (83) because Java has additional complex OOP and concurrency concepts.

## Part I: Java Security — Foundations

### What does the JVM protect?

The JVM (Java Virtual Machine) automatically provides many layers of protection that C/C++ does not have:

- **Bytecode verification**: Checks bytecode before execution
- **Runtime constraints**: Automatically checks array bounds, type casting
- **No pointer arithmetic**: Cannot arbitrarily compute memory addresses
- **No manual memory management**: No `malloc`/`free` → no double-free, dangling pointer
- **Automatic garbage collection**: GC automatically frees memory

### Java still has many vulnerabilities

Although the JVM protects many things, Java **still suffers from** many types of vulnerabilities:

- Injection attacks (SQL Injection, XSS) — if input is not validated
- Logic flaws in OOP — if class invariants are not protected
- Race conditions — if synchronization is not done properly
- Information leakage through exception messages

Java also provides **Security API** (cryptographic algorithms, authentication, secure communication protocols) and **Security Manager** (sandbox untrusted bytecode), but these are not silver bullets.

---

## Part II: Input Validation and Data Sanitization (IDS Rules)

### The Trust Boundary Concept

Many programs receive **untrusted** data from users, network connections, files, or external systems and then pass that data (modified or unmodified) to another **trusted domain**. The boundary between these two domains is called the **trust boundary**. All data crossing a trust boundary must be **sanitized**.

> [!note] Mental model: Input → Sanitizer → Trusted System
> 
> ```
> [Untrusted Input] ──→ [Sanitizer] ──→ [Trusted Application/DB/Output]
> ```
> 
> The Sanitizer is the "filter" sitting between the untrusted data source and the system that needs protection.

---

### IDS00-J — Sanitize untrusted data passed across a trust boundary

**Problem:** When concatenating user input directly into XML/SQL/HTML without sanitizing → injection attack.

**XML Injection Example:**

```java
// Non-compliant: quantity from user input is embedded directly into XML
private void createXMLStream(BufferedOutputStream outStream, String quantity)
    throws IOException {
  String xmlString = "<item>\n<description>Widget</description>\n"
    + "<price>500.0</price>\n" + "<quantity>" + quantity + "</quantity></item>";
  outStream.write(xmlString.getBytes());
  outStream.flush();
}
```

If an attacker enters `quantity = "1</quantity><price>1.0</price><quantity>1"`, the XML becomes:

```xml
<item>
  <description>Widget</description>
  <price>500.0</price>
  <quantity>1</quantity><price>1.0</price><quantity>1</quantity>
</item>
```

→ The attacker has injected an additional `<price>` tag, potentially changing the product price!

**Compliant — using whitelist (allowlist):**

```java
// Compliant: Only allow digit characters (whitelist approach)
private void createXMLStream(BufferedOutputStream outStream, String quantity)
    throws IOException {
  // Whitelist: only accept strings consisting entirely of positive integers
  if (!Pattern.matches("[0-9]+", quantity)) {
    throw new IllegalArgumentException("Invalid quantity format");
  }
  String xmlString = "<item>\n<description>Widget</description>\n"
    + "<price>500.0</price>\n" + "<quantity>" + quantity + "</quantity></item>";
  outStream.write(xmlString.getBytes());
  outStream.flush();
}
```

> [!tip] Whitelist vs Blacklist **Whitelist (allowlist)**: Only allows what is known to be safe → **More secure**. Example: "only accept positive integers."
> 
> **Blacklist (denylist)**: Blocks what is known to be dangerous → **Never sufficient** because attackers can use encoding, Unicode, or new encoding methods that the blacklist doesn't know about.

---

### IDS01-J — Normalize strings before validating them

**Problem:** Java (and Unicode in general) has many ways to represent the same character. For example, the `<` character can be represented as:

- Normal character: `<` (U+003C)
- Unicode full-width: `＜` (U+FF1C, also known as `\uFE64` in some encodings)

If a blacklist checks for `<script>` but an attacker enters `＜script＞` (using full-width angle brackets), the blacklist will **not match** because these are different characters. Later when the browser/server normalizes the string, `＜script＞` becomes `<script>` and XSS occurs.

**Non-compliant — validate BEFORE normalizing:**

```java
// Non-compliant: wrong order — validate first, normalize later
public void processInput(String s) {
    // Step 1: Check blacklist (BUT input hasn't been normalized yet!)
    if (s.contains("<script>")) {  // Attacker enters <sCrİpt> or fullwidth → bypass!
        throw new SecurityException("Malicious input detected!");
    }
    // Step 2: Normalize (TOO LATE — validation is already done)
    s = Normalizer.normalize(s, Form.NFKC);
    // ... use s
}
```

**Compliant — correct order: Normalize → Sanitize → Validate:**

```java
// Compliant: normalize BEFORE validating
import java.text.Normalizer;
import java.text.Normalizer.Form;

public void processInput(String s) {
    // Step 1: Normalize to canonical form (NFKC converts fullwidth to ASCII)
    s = Normalizer.normalize(s, Form.NFKC);

    // Step 2: Sanitize — remove non-ASCII characters
    s = s.replaceAll("[^\\p{ASCII}]", "");

    // Step 3: Validate on the cleaned string
    if (s.contains("<script>")) {
        throw new SecurityException("Malicious input detected!");
    }
    // ... use s safely
}
```

---

### IDS11-J — Eliminate non-character code points before validation

**Supplement to IDS01-J:** In addition to normalizing, you must also remove **non-character code points** (code points that don't represent actual characters, such as U+FFFE, U+FFFF...) before validation, as they can be used to smuggle past checks.

> [!warning] Golden rule for input processing order **Normalize → Sanitize/Eliminate → Validate**
> 
> Never reverse this order. Validating before sanitization is complete is one of the most common mistakes in web security.

---

## Part III: Object Orientation (OBJ Rules)

Object-orientation allows **encapsulating data and preserving invariants** (which sometimes constitute the security policy) across class members. But OOP also creates new attack surfaces if not handled carefully.

### List of OBJ Rules covered

- **OBJ00-J**: Limit extensibility of classes and methods with invariants to trusted subclasses only
- **OBJ01-J**: Declare data members as private and provide accessible wrapper methods
- **OBJ02-J**: Preserve dependencies in subclasses when changing superclasses
- **OBJ04-J**: Provide mutable classes with copy functionality to safely allow passing instances to untrusted code
- **OBJ05-J**: Defensively copy private mutable class members before returning their references
- **OBJ10-J**: Do not use public static non-final variables

---

### OBJ00-J — Limit extensibility with invariants to trusted subclasses only

**Problem:** A class is designed with a specific "specification." The OOP principle is that subclasses must preserve the superclass's spec. But **design principles cannot constrain an attacker** — an attacker can create a malicious subclass that overrides behavior.

**Dangerous scenario:** If a class is designed as **immutable** but has no `final` qualifier, a malicious subclass can `extend` it and add setter methods, breaking immutability.

**Pattern fix:**

```java
// Non-compliant: class has no final — can be extended
public class ImmutablePoint {
    private final int x, y;
    public ImmutablePoint(int x, int y) { this.x = x; this.y = y; }
    public int getX() { return x; }
    public int getY() { return y; }
}
// Attacker can: class MaliciousPoint extends ImmutablePoint { public void setX(int x) {...} }

// Compliant: use final to prevent subclassing
public final class ImmutablePoint {
    private final int x, y;
    // ...
}
```

> [!tip] When to use `final`? Use `final` for a class when it has **security-critical invariants** that must not be overridden by subclasses. Use `final` for a method when it is part of a security mechanism. "Use `final` as long as you can" — not just for security but also to reduce mutable state (important for thread safety).

---

### OBJ01-J — Declare data members as private

**Problem:** Data members that are `public` or `package-private` allow external code to **directly modify** contents without any control.

**Classic pitfall — confusing `final` with immutable:**

```java
// Non-compliant: hm is public — external code can call hm.clear(), hm.put(...)
public class MyClass {
    public static final HashMap<Integer, String> hm = new HashMap<>();
    // Seems safe because of "final" — but WRONG!
}
```

**Why is `final` not enough?** `final` only prevents the **reference** from being reassigned (you can't write `hm = new HashMap<>()`). But it **does not prevent** modifying the **contents** of the HashMap. External code can still call `hm.clear()`, `hm.remove(key)`, `hm.put(key, "malicious")`.

```java
// Compliant: private + wrapper methods + defensive copy
public class MyClass {
    private static final HashMap<Integer, String> hm = new HashMap<>();

    // Constructor with defensive copy
    public MyClass(Map<Integer, String> inputMap) {
        if (inputMap != null) {
            hm.putAll(inputMap);  // Copy contents, don't share reference
        }
    }

    // Wrapper method for querying
    public String getValue(Integer key) { return hm.get(key); }

    // Wrapper method for adding — can add validation logic here
    public void addPair(Integer key, String value) { hm.put(key, value); }

    // If you need to expose the entire map, use an unmodifiable view
    // return Collections.unmodifiableMap(hm);
}
```

---

### OBJ02-J — Preserve dependencies in subclasses when changing superclasses

**Problem:** When a developer modifies a superclass during maintenance, they must ensure that the changes **do not break the security policy** that subclasses rely on.

**Case Study — BankAccount:**

```
Original system:
- Class Account: contains basic logic
- Class BankAccount extends Account: adds security checks (authentication, authorization)
- Client code is required to use BankAccount because it has the security mechanism

A maintainer later adds method overdraft() to Account
→ BankAccount does NOT override overdraft() because the BankAccount author didn't know
→ Now code can call bankAccount.overdraft() directly — BYPASSING security checks!
```

**Fix:** Clearly document security policies in the superclass. When adding methods to a superclass, consider whether subclasses need to override them to maintain security.

---

### OBJ04-J — Provide copy functionality for mutable classes

**Problem:** Mutable classes allow external code to change internal state after the constructor has finished running.

```java
// Non-compliant: MutableClass receives Date from outside and stores the reference directly
public final class MutableClass {
    private Date date;
    public MutableClass(Date d) {
        this.date = d;  // ← Stores reference directly!
    }
    public void setDate(Date d) { this.date = d; }
    public Date getDate() { return date; }  // ← Returns reference directly!
}
```

**Attack:**

```java
Date maliciousDate = new Date();
MutableClass obj = new MutableClass(maliciousDate);
maliciousDate.setTime(0); // ← Changes date THROUGH the original reference → obj is affected!

Date returnedDate = obj.getDate();
returnedDate.setTime(999); // ← Also changes the internal state of obj!
```

**Compliant — use copy constructor and defensive copy:**

```java
// Compliant: Defensive copy when receiving AND when returning
public final class MutableClass {
    private Date date;

    // Copy constructor: creates a copy of d, does not store the original reference
    public MutableClass(Date d) {
        this.date = new Date(d.getTime());  // ← Defensive copy when RECEIVING
    }

    public void setDate(Date d) {
        this.date = new Date(d.getTime());  // ← Defensive copy
    }

    public Date getDate() {
        return new Date(date.getTime());    // ← OBJ05-J: Defensive copy when RETURNING
    }
}
```

> [!note] OBJ04-J vs OBJ05-J **OBJ04-J**: Defensive copy when **receiving** into constructor or setter — protects internal state from being changed through a reference held by the caller.
> 
> **OBJ05-J**: Defensive copy when **returning** from getter — protects internal state from being changed through a reference obtained by the caller.
> 
> `Date` is a classic example of a mutable class in Java that needs defensive copy in both directions.

---

### OBJ10-J — Do not use public static non-final variables

**Problem:** A `public static` variable is global mutable state — any thread, any class can read and write to it.

```java
// Non-compliant: Anyone can write to errorMessage
public class Config {
    public static String errorMessage = "Default error";  // ← Global mutable!
}

// Compliant: private + accessor methods
public class Config {
    private static String errorMessage = "Default error";
    public static String getErrorMessage() { return errorMessage; }
    public static void setErrorMessage(String msg) {
        // Can add validation here
        errorMessage = msg;
    }
}
```

---

### Bonus: Exception handling in OOP — Python Example

The slides also mention an issue related to OBJ11-J: **partial initialization** when a constructor throws an exception.

```python
# Python example — partially initialized object
class Individual:
    """Specification: must have name (str) AND age (int)"""
    def __init__(self, arg1, arg2):
        self.name = arg1      # Step 1: succeeds
        try:
            self.age = int(arg2)   # Step 2: may throw
        except ValueError:
            print("The second argument should be an integer")
            # But the object STILL EXISTS with only 1 attribute!

st_2 = Individual("Arun", "3o")  # "3o" cannot be converted
# Result: st_2 exists with {'_name': 'Arun'} — violates specification!
```

> [!warning] Partial initialization is a vulnerability If a constructor throws an exception after partially initializing an object and the exception is caught externally, the program continues running with an **invalid object** (violates class invariant). Any code that subsequently uses that object may encounter serious errors or security issues. Solution: Ensure the constructor is **atomic** — either fully succeeds or fully fails (raise exception, don't let the object exist in a partial state).

---

## Part IV: Concurrency — Visibility, Atomicity, and Locking

Java has a rich system of concurrency rules: **VNA** (Visibility & Atomicity), **LCK** (Locking), **THI** (Thread APIs), **TPS** (Thread Pools), **TSM** (Thread Safety Misc).

> [!example] Programming jokes about concurrency "Some people, when confronted with a problem, think 'I know, I'll use threads' — and then two they hav erpoblesms"
> 
> "Knock knock. / Race condition. / Who's there?"

### VNA00-J — Ensure visibility when accessing shared primitive variables

**Problem:** In a multi-CPU environment, each CPU has its **own cache** (L1, L2, L3). When thread A writes to variable `x`, the new value may only reside in CPU A's cache and **has not been flushed** to main memory. Thread B running on a different CPU reads `x` from its cache → reads a **stale value** (old value).

```java
// Non-compliant: ChangeListener may never see the new value of MY_INT
public class SharedVariable {
    static int MY_INT = 0;  // ← Not volatile
}

// Thread A: SharedVariable.MY_INT = 42;
// Thread B: while (SharedVariable.MY_INT == 0) {} ← May loop forever because it sees a stale value!
```

```java
// Compliant: volatile ensures every write is flushed to main memory immediately
public class SharedVariable {
    static volatile int MY_INT = 0;  // ← volatile ensures visibility
}
```

> [!note] `volatile` solves Visibility, NOT Atomicity `volatile` ensures that all threads see the latest value of a variable. But it **does not make compound operations atomic**. `volatile int x; x++;` is still non-atomic (read-modify-write can still interleave between threads).

---

### VNA02-J — Ensure compound operations on shared variables are atomic

**Problem:** Compound operations like `flag = !flag`, `count++`, `check-then-act` consist of multiple separate steps → can be interleaved.

```java
// Non-compliant: flag = !flag is not an atomic operation
class NonCompliant {
    private static boolean flag = true;

    public static void toggle() {
        flag = !flag;  // ← Read flag, negate, write flag — 3 steps that can be interrupted!
    }
}
// Thread A and B both call toggle() → both read true, both write false → one toggle is lost
```

```java
// Compliant: Use AtomicBoolean for atomic operations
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

**Problem:** This is one of the most common misconceptions. Developers see that each method of `AtomicInteger` is atomic, so they think that a **combination of multiple calls** is also atomic — this is **wrong**.

```java
// Non-compliant: Each call is atomic, but the combination is not!
class NonCompliant {
    private final AtomicInteger x = new AtomicInteger();
    private final AtomicInteger y = new AtomicInteger();

    // Nothing guarantees x and y are always consistent with each other!
    public void setX(int val) { x.set(val); }  // atomic
    public void setY(int val) { y.set(val); }  // atomic
    // But between setX() and setY(), another thread can read x and y → inconsistent state
}
```

```java
// Compliant: Use synchronized to group operations into an atomic unit
class Compliant {
    private int x, y;
    private final Object lock = new Object();

    public void setBoth(int newX, int newY) {
        synchronized (lock) {   // ← Both assignments are one atomic unit
            x = newX;
            y = newY;
        }
    }
}
```

---

### LCK00-J — Use private final lock objects

**Problem:** If you use `this` or a public object as a lock, **untrusted code** can acquire that lock and cause **Denial of Service** (your program can never acquire the lock, blocked forever).

```java
// Non-compliant: lock is public → untrusted code can acquire it
public class MyClass {
    public synchronized void doSomething() {  // ← Lock is 'this' — public!
        // ...
    }
}
// Untrusted code: synchronized (myClassInstance) { Thread.sleep(Long.MAX_VALUE); }
// → DoS: MyClass can never acquire the lock!
```

```java
// Compliant: lock is private final → no one outside the class can touch it
public class MyClass {
    private final Object lock = new Object();  // ← Private, final

    public void doSomething() {
        synchronized (lock) {  // ← Only this class knows about this lock
            // ...
        }
    }
}
```

---

### LCK06-J — Do not use instance lock to protect shared static data

**Problem:** An instance lock (`synchronized` on an instance method) only locks **one specific instance**. If the data is `static` (shared across all instances), each instance has its own lock → **multiple instances can simultaneously access the static data**.

```java
// Non-compliant: synchronized uses instance lock but counter is static!
public final class Count {
    private static volatile int counter;  // Static — shared across all instances

    public synchronized void run() {  // ← Instance lock!
        counter++;  // Two different instances can enter here at the same time!
    }
}
```

```java
// Compliant: Lock must be static to protect static data
public final class Count {
    private static volatile int counter;
    private static final Object lock = new Object();  // ← Static lock!

    public void run() {
        synchronized (lock) {   // ← Class-level lock protects class-level data
            counter++;
        }
    }
}
```

> [!warning] Rule for matching lock scope with data scope
> 
> - **Instance data** → use **instance lock** (`synchronized(this)` or instance `Object lock`)
> - **Static data** → use **static lock** (`static final Object lock` or `synchronized` on static method)
> 
> ==Never use an instance lock to protect static data.==

---

## Part V: Summary — Rules Table

### Input Validation Rules (IDS)

|Rule|Description|Fix Technique|
|---|---|---|
|**IDS00-J**|Sanitize untrusted data at trust boundary|Whitelist validation (regex)|
|**IDS01-J**|Normalize strings BEFORE validating|`Normalizer.normalize(s, NFKC)`|
|**IDS11-J**|Eliminate non-character code points before validation|Strip non-ASCII before check|

**Mandatory order:** `Normalize → Sanitize → Validate`

### OOP Security Rules (OBJ)

|Rule|Description|Fix Technique|
|---|---|---|
|**OBJ00-J**|Limit extensibility of classes with invariants|Use `final` class/method|
|**OBJ01-J**|Declare data members as `private`|Accessor/mutator methods|
|**OBJ02-J**|Preserve dependencies when changing superclass|Document security contracts|
|**OBJ04-J**|Provide copy functionality for mutable classes|Copy constructor|
|**OBJ05-J**|Defensive copy when returning references|`return new Date(date.getTime())`|
|**OBJ10-J**|Don't use `public static non-final` variables|`private` + getter/setter|

**Most important pitfall:** `final` on an object reference ≠ immutable object content.

### Concurrency Rules (VNA + LCK)

|Rule|Description|Fix Technique|
|---|---|---|
|**VNA00-J**|Ensure visibility for shared primitives|`volatile` or `synchronized`|
|**VNA02-J**|Compound operations must be atomic|`AtomicXxx` class or `synchronized`|
|**VNA03-J**|Group of atomic calls ≠ atomic|Use `synchronized` block wrapping the group|
|**LCK00-J**|Use `private final` lock objects|`private final Object lock = new Object()`|
|**LCK06-J**|Don't use instance lock for static data|`static final Object lock`|

---

## Comparison: Java vs C/C++ Vulnerability Profile

|Area|C/C++|Java|
|---|---|---|
|Buffer overflow|Very common (no bounds check)|Not possible (JVM auto-checks)|
|Memory management|Dangerous (manual malloc/free)|Safe (GC)|
|Pointer arithmetic|Dangerous|Not available|
|Input injection|Requires caution|Requires caution|
|OOP-related vulns|Few (simpler)|Many (final/immutable, inheritance)|
|Race conditions|Yes|Yes (and more subtle due to visibility)|
|Type safety|Unsafe (void*, cast)|Safe (strong typing, checked casts)|

---

## Summary & Takeaways

- **SEI CERT Java** has 156 rules — more than C/C++ because Java adds OOP, concurrency abstractions. Same 3 metrics: Severity / Likelihood / Remediation Cost.
- **Mandatory input processing order**: Normalize → Sanitize → Validate. Reversing the order = vulnerability. Always use **whitelist** over blacklist.
- **`final` does not mean immutable**: `final` only prevents reference reassignment. To protect contents: use `private` + defensive copy (OBJ01, OBJ04, OBJ05).
- **Defensive copy in both directions**: When receiving a mutable object into constructor/setter → copy. When returning a mutable object from getter → copy. Never share internal references.
- **`volatile` ≠ synchronized**: `volatile` solves visibility (stale values between CPU cores). `synchronized` solves both visibility and atomicity.
- ==Compound operations (`x++`, `flag = !flag`, check-then-act) are NEVER atomic even with `volatile`. Must use `AtomicXxx` or `synchronized`.==
- **A combination of atomic methods is NOT automatically atomic**: Multiple calls to `AtomicInteger` do not guarantee consistency between them. Need `synchronized` block wrapping the group.
- **Lock scope must match data scope**: Static data needs a static lock. Instance data needs an instance lock.
- **`private final` lock**: Prevents untrusted code from DoS by acquiring a public lock.

## Knowledge Links

- [[Defensive Coding C-C++]]
- [[Defensive Coding Concurrency]]
- [[Common Coding Vulnerabilities]]
- [[XSS and Input Validation]]
- [[SQL Injection Prevention]]
- [[Java Concurrency and Thread Safety]]
- [[Race Conditions]]
- [[SEI CERT Java Coding Standard]]
- [[Immutability and Copy Constructor]]
- [[volatile vs synchronized Java]]

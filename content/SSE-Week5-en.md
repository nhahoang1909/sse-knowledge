---

tags:

- secure-software-engineering
- defensive-coding
- concurrency
- deadlock
- thread-safety
- code-review

---

# Defensive Coding for Concurrency and Code Review

## Overview

Week 5 lecture covers two major topics.
**Part I: Concurrency** — goes deeper than Week 4, from identifying race conditions and liveness hazards to two core practical skills:
(1) systematically avoiding deadlock and
(2) designing thread-safe classes from scratch or extending existing classes.
**Part II: Code Review** — introduces methodology, characteristics of modern code review, and a comprehensive checklist for general, security, testing, and documentation.
The key takeaway this week is: ==concurrency vulnerabilities are very hard to detect and very easy to recur without a clear methodology — documentation and systematic design are the key==.

---

## Part I: Concurrency

### The Big Picture

Concurrency is the root of many serious vulnerabilities, and what makes it harder than other types of bugs is: **non-deterministic** (not always reproducible), **timing-dependent** (only occurs with specific timing), and **hard to detect by testing** (conventional testing tools are not powerful enough to cover every interleaving).

The lecture organizes concurrency according to this outline:

1. Race conditions and liveness hazards (deadlock, starvation, livelock)
2. Avoiding deadlock — theory and guidelines
3. Building thread-safe classes — 3-step design process
4. Adding operations to thread-safe classes — 4 approaches

---

### 1. Race Condition — Recap

**Race condition** occurs when the result of a program depends on the **non-deterministic execution order** (timing) of threads. Classic example: two threads both performing `count++` — each time it may only increment by 1 instead of 2.

To avoid race conditions: **identify every shared mutable object** in the program and ensure the class containing it is **thread-safe**.

> [!note] Thread-Safe Class Definition (Java Concurrency in Practice) "A class is thread-safe if **no set of operations** performed sequentially or concurrently on instances of a thread-safe class **can cause an instance to be in an invalid state**."
> 
> Note: you need to know **what "invalid state" means** — meaning you must understand the class specification first. No spec = cannot evaluate thread safety.

---

### 2. Liveness Hazards — Three Main Types

**Liveness hazard** is a situation where one or more threads cannot make progress, causing the program to "freeze" partially or completely. Unlike race conditions (wrong results but still running): liveness hazards cause the program to **stop running**.

#### 2.1 Deadlock

**Deadlock** is the most common liveness hazard. It occurs when:

- Thread A holds lock X, waiting for lock Y
- Thread B holds lock Y, waiting for lock X
- → Both wait for each other forever (**circular wait**)

#### 2.2 Starvation

**Starvation** occurs when a thread is continuously denied resources and cannot make progress. Example: a thread repeatedly uses `tryLock` but always fails because another thread always acquires the lock first. Common causes are unreasonable thread priority or a thread holding a lock for too long.

#### 2.3 Livelock

**Livelock**: a thread is not blocked but still cannot make progress because it **continuously retries an operation that will always fail**. Example: two polite people step aside to let each other pass, but each time they step to the same side → neither can get through.

> [!tip] Comparison of three liveness hazard types
> 
> |Type|Is the thread blocked?|Typical cause|
> |---|---|---|
> |**Deadlock**|Yes — blocked forever|Circular wait — two threads waiting for each other's lock|
> |**Starvation**|Yes — blocked for a long time|Thread priority, lock held too long|
> |**Livelock**|No — "running" but meaningless|Retry logic reacting to each other|

---

### 3. Lock-Ordering Deadlock

#### Classic Example: LeftRightDeadlock

```java
public class LeftRightDeadlock {
    private final Object left  = new Object();
    private final Object right = new Object();

    public void leftRight() {
        synchronized (left) {          // Step 1: lock LEFT
            synchronized (right) {     // Step 2: lock RIGHT
                doSomething();
            }
        }
    }

    public void rightLeft() {
        synchronized (right) {         // Step 1: lock RIGHT
            synchronized (left) {      // Step 2: lock LEFT
                doSomethingElse();
            }
        }
    }
}
```

**Deadlock scenario:**

```
Thread A calls leftRight():   lock LEFT ✓  →  waiting for RIGHT...
Thread B calls rightLeft():   lock RIGHT ✓ →  waiting for LEFT...
→ Both block each other forever!
```

#### More Realistic Example: transferMoney

```java
public void transferMoney(Account from, Account to, int amount) {
    synchronized (from) {         // Lock source account
        synchronized (to) {       // Lock destination account
            from.debit(amount);
            to.credit(amount);
        }
    }
}
```

**Thread A**: `transferMoney(myAccount, yourAccount, 1)` → locks `myAccount` → waiting for `yourAccount`

**Thread B**: `transferMoney(yourAccount, myAccount, 1)` → locks `yourAccount` → waiting for `myAccount`

→ **Deadlock!** And this is a harder case because the lock order depends on the **caller's arguments** — looking at the code alone doesn't reveal the deadlock immediately.

---

### 4. Avoiding Deadlock — Three Techniques

#### Technique 1: Fixed Global Lock Order

> **Theory:** A program will have no lock-ordering deadlock if all threads acquire the locks they need in **a fixed global order**.

**Verification example:**

- Thread A locks: `a → b → c → d → e`
    
- Thread B locks: `c → f → e`
    
- → **No deadlock** — for any two locks A and B, they are always acquired in a consistent order
    
- Thread A locks: `a → b → c → d → e`
    
- Thread B locks: `e → f → c`
    
- → **Possible deadlock** — Thread A locks `c` before `e`; Thread B locks `e` before `c` → circular!
    

**Fix for transferMoney** — use `System.identityHashCode()` to create a global order:

```java
private static final Object tieLock = new Object(); // For hash collision case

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
        // Hash collision — use tie-breaking lock
        synchronized (tieLock) {
            synchronized (from) {
                synchronized (to) { transfer(from, to, amount); }
            }
        }
    }
}
```

Regardless of whether the caller passes `(myAccount, yourAccount)` or `(yourAccount, myAccount)`, the code **always locks the account with the lower hash first** → no circular wait.

#### Technique 2: Open Calls (Strive for Single-Lock Programs)

> **Theory:** A program that never acquires more than one lock at a time **cannot have lock-ordering deadlock**.

> **Guideline:** Strive to use **open calls** — calling methods without holding any locks — throughout the program.

**Example: Taxi-Dispatcher deadlock**

```java
// Non-compliant: Subtle deadlock — Taxi calls Dispatcher while holding Taxi lock
class Taxi {
    public synchronized void setLocation(Point location) {
        this.location = location;
        if (location.equals(destination))
            dispatcher.notifyAvailable(this); // ← Calls method on Dispatcher while holding Taxi lock!
    }
    public synchronized Point getLocation() { return location; }
}

class Dispatcher {
    public synchronized Image getImage() {
        Image image = new Image();
        for (Taxi t : taxis)
            image.drawMarker(t.getLocation()); // ← Calls method on Taxi while holding Dispatcher lock!
        return image;
    }
}
```

If Thread A calls `taxi.setLocation()` (locks Taxi) while Thread B calls `dispatcher.getImage()` (locks Dispatcher) → circular wait!

```java
// Compliant: Shrink synchronized blocks — only lock when truly needed
class Taxi {
    public void setLocation(Point location) {
        boolean reachedDestination;
        synchronized (this) {
            this.location = location;
            reachedDestination = location.equals(destination);
        } // ← Release lock BEFORE calling dispatcher
        if (reachedDestination)
            dispatcher.notifyAvailable(this); // ← Open call: not holding any lock
    }
}

class Dispatcher {
    public Image getImage() {
        Set<Taxi> copy;
        synchronized (this) {
            copy = new HashSet<>(taxis); // ← Only copy the set, release lock immediately
        }
        Image image = new Image();
        for (Taxi t : copy)
            image.drawMarker(t.getLocation()); // ← Open call on the copy
        return image;
    }
}
```

> [!warning] Drawback of Open Calls When using open calls, operations may **no longer be atomic** from the outside perspective. Code needs to be designed to tolerate this temporary inconsistency, or another mechanism must ensure consistency.

#### Technique 3: Timed tryLock

> **Theory:** A program will not deadlock if no thread holds a lock forever.

```java
// Using explicit Lock with timeout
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
        // Failed to acquire both locks → wait random delay then retry
        Thread.sleep(fixedDelay + rnd.nextLong() % randMod);
    }
}
```

`tryLock()` does not block forever — if it cannot acquire the lock, it returns `false` immediately or after timeout. The program can retry or handle gracefully.

---

### 5. Designing Thread-Safe Classes from Scratch — 3 Steps

This is the core process of the lecture — applicable to any class that needs thread safety.

#### Step 1: Identify variables forming the object's state

Identify **all variables that form the object's state** — including instance variables, static variables, and the state of referenced objects.

#### Step 2: Identify the requirements

Thread safety cannot be ensured without understanding the specification. Requirements include:

- **Class invariants**: Constraints that must always hold on the state, e.g., `saving + investment = TOTAL_BALANCE`
- **Preconditions/postconditions** of each method

#### Step 3: Establish a locking policy

Establish a synchronization policy — **each state variable must be guarded by exactly one lock** — and implement consistently.

> [!example] Example: Banking System — 3-Step Design
> 
> **Step 1 — State variables:** `saving`, `investment` in `BAccount`
> 
> **Step 2 — Requirements:**
> 
> - Invariant: `saving + investment = 10,000,000` (constant)
> - `invest(amount)`: `saving -= amount` AND `investment += amount` must be a single atomic operation
> 
> **Step 3 — Locking policy:** Use `BAccount` instance's intrinsic lock (`synchronized` method) to guard both `saving` and `investment`. Because these two variables are linked by an invariant, **the SAME lock must be used** to update both.
> 
> ```java
> class BAccount {
>     private int saving;
>     private int investment;
> 
>     public synchronized void invest(int amount) {
>         saving -= amount;       // Atomic with investment update
>         investment += amount;   // thanks to the same lock
>     }
> 
>     public synchronized String toString() {
>         return "Saving: " + saving + "; Investment: " + investment;
>     }
> }
> ```

---

### 6. Adding Operations to Thread-Safe Classes — 4 Approaches

When you want to add a new operation to an existing thread-safe class, there are 4 approaches, ordered from **safest** to **most error-prone**:

#### Approach 1: Modify the class directly ✓✓ (Safest)

Add a new method to the original class, using the same locking policy. Locking policy is centralized in one class → easy to maintain, fewest errors.

**Use when:** You have access to the class source code.

#### Approach 2: Extending the class ✓

Create a subclass, override or add new methods, using the same locking policy as the superclass.

```java
// Example: adding putIfAbsent() to Vector (thread-safe, locking policy is synchronized method)
public class BetterVector<E> extends Vector<E> {
    public synchronized boolean putIfAbsent(E x) {
        boolean absent = !contains(x); // synchronized inherited from Vector
        if (absent) add(x);
        return absent;
    }
}
```

**Conditions for use:**

- Know the superclass's locking policy
- Can implement the same locking policy correctly

> [!warning] More fragile than Approach 1 The locking policy is distributed between superclass and subclass — if the superclass changes its locking policy without notice, the subclass breaks.

#### Approach 3: Client-Side Locking ✗ (Fragile)

Place the lock outside the class, in the client code.

```java
// Client-side locking — NOT recommended
class ListHelper<E> {
    public List<E> list = Collections.synchronizedList(new ArrayList<>());

    public synchronized boolean putIfAbsent(E x) { // ← Lock on ListHelper's 'this'
        boolean absent = !list.contains(x);
        if (absent) list.add(x);
        return absent;
    }
}
```

**Problem:** The lock in `ListHelper` and the lock inside `synchronizedList` are **two different locks** → no real mutual exclusion. The fix requires `synchronized (list)` instead of `synchronized` on the method.

**Even more fragile than extending** because the locking policy is distributed into a completely unrelated class.

#### Approach 4: Composition ✓✓ (Safe but with overhead)

Wrap the original class in a new class, expose all methods through the wrapper, add synchronization at the wrapper layer.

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

**Advantage:** No need to know the original class's locking policy — adds its own lock at the wrapper layer. **Disadvantage:** Overhead from double synchronization (wrapper lock + list's own lock).

> [!tip] Comparison of 4 approaches
> 
> |Approach|Fragility|When to use|
> |---|---|---|
> |Modify directly|Lowest|Have source code|
> |Extending|Medium|Know locking policy, no source access|
> |Client-side locking|High|Rarely recommended|
> |Composition|Low (but overhead)|Don't know/can't match locking policy|

---

### 7. Practical Rule — Rule #1: Reduce the State

> **"The smaller the state is, the safer it is."**

- An object with **no mutable state** → **automatically thread-safe** (stateless object)
- Use `final` for every variable possible (`final` is not only good for immutability but also **reduces shared mutable state**)

```java
// MyStack has 3 state variables: maxSize, stackArray, top
// → Need to protect all 3 under concurrent access
public class MyStack {
    private final int maxSize;    // final → not mutable → no sync needed
    private long[] stackArray;    // mutable → sync needed
    private int top;              // mutable → sync needed
}
```

---

### 8. Documentation — The Most Powerful Tool

> **"Documentation is one of the most powerful tools for managing thread safety."**

Two things must be clearly documented:

- **Thread safety guarantees for clients**: Is the class thread-safe? Does the caller need to synchronize on their own?
- **Synchronization policy for maintainers**: Which lock guards which variable? Why?

Not documenting the locking policy → a maintainer may accidentally break thread safety when modifying code.

---

## Part II: Code Review

### What is Code Review?

**Code review** (or peer review) is the process of **systematically examining source code** by someone other than the author, to find defects and improve quality.

**Modern code review** (according to research by Bacchelli & Bird, ICSE 2013) has the following characteristics:

- **Informal** — does not necessarily follow a rigid process
- **Tool-based** — supported by platforms like GitHub Pull Request, Gerrit, Microsoft Team Explorer
- **Regular** — occurs frequently in the development process

### Benefits of Code Review

Beyond finding bugs, code review provides many equally important benefits:

|Benefit category|Details|
|---|---|
|**Code quality**|Find defects, improve code, suggest alternative solutions|
|**Knowledge**|Transfer knowledge between team members, team awareness|
|**Process**|Improve dev processes, track rationale of decisions|
|**Ownership**|Share code ownership, avoid single-point-of-failure in knowledge|
|**Stability**|Prevent build breaks|
|**Assessment**|Team assessment|

### Effective Code Review Practices

**Review speed:** Keep it under **500 LOC/hour**. Research shows defect density drops significantly when reviewing faster than this threshold. Reading a moderate amount, at a slower pace, within a limited time = most effective.

**Best practices:**

- Authors should **annotate source code before** review — provide context, explanations, design choices
- **Use checklists** to ensure no important items are missed
- **Establish a defect fix process** — e.g., use a tracking system (Jira, GitHub Issues)
- **Build a positive code review culture** — not for criticism but for improving together

---

### Code Review Checklist — 4 Categories

#### Category 1: General

- Does the code **work correctly**? Is the logic correct?
- Is every piece of code **easy to understand**?
- Does it follow **coding conventions**?
- Is there **redundant code**?
- Is the code as **modular** as possible?
- Can **global variables** be replaced with local ones?
- Is there any unnecessary **commented-out code**?
- Do **loops terminate**?
- Is there any code that could be **replaced by a library function**?

#### Category 2: Security

- Is all **data input** checked (type, length, format, range) and encoded?
- When using **third-party utilities**, are returned errors caught?
- Are **output values** checked and encoded?
- Are **invalid parameter values** handled?
- Are all **secure coding rules** followed?

#### Category 3: Testing

- Is the code **testable**?
- Do **tests exist** and are they comprehensive?
- Do unit tests actually test the **intended functionality**?
- Are **array bounds** checked for out-of-bound errors?
- Is there any test code that could be **replaced by an existing API**?

#### Category 4: Documentation

- Do **comments** exist and accurately describe the intent of the code?
- Are all **functions** commented?
- Are **unusual behavior** and edge-case handling described?
- Are **third-party libraries** documented for use and function?
- Are **data structures** and units of measurement explained?
- Is there any **incomplete code**? Should it be removed or flagged with `TODO`?

---

### Code Review Example — Common Issues

When reviewing code, common issues to watch for:

- **Missing or insufficient comments** (violates Documentation category)
- **Inconsistent coding style** (violates General category)
- **Variables that are never used** (violates General category — redundant code)
- **Not handling overflow** (violates Security category — INT32-C)
- Logic errors, off-by-one, missing null checks...

---

## Exercises from Slides

### Exercise 1: Deadlock Analysis (DLExample.java — Taxi/Dispatcher)

**Problem:** Determine whether the Taxi-Dispatcher has a deadlock and explain.

> [!tip] Hint Draw a table "Thread → Locks needed to acquire in order". The "GPS" thread needs Taxi lock then Dispatcher lock. The "UI" thread needs Dispatcher lock then Taxi lock. Opposite order → deadlock. Fix with open calls: release your own lock before calling a method on another object.

### Exercise 2: Dining Philosophers (DiningPhil.java)

**Problem:** Fix the deadlock in the Dining Philosophers problem.

> [!tip] Hint Apply fixed global lock order: each philosopher always picks up the fork with the lower index first. The last philosopher (sitting between fork N-1 and fork 0) will have to pick fork 0 before fork N-1 — opposite to the other philosophers — breaking the circular wait.

### Exercise 3: Banking Race Condition (Banking.java)

**Problem:** Apply the 3-step process to redesign Banking.java — answer: shared variables, thread-safe classes, mutable states, requirements, locking policy.

> [!tip] Hint
> 
> - **Shared variables:** `saving` and `investment` in `BAccount`
> - **Thread-safe class:** `BAccount` (class containing shared state)
> - **Mutable state:** `saving`, `investment`
> - **Requirements:** Invariant `saving + investment = TOTAL` must always hold; `invest()` must be atomic
> - **Locking policy:** Use `synchronized` on `BAccount`'s intrinsic lock for both `invest()` and `toString()`; same lock because the two variables have a related invariant

---

## Comparison of Deadlock Avoidance Techniques

|Technique|Description|Conditions for use|Drawbacks|
|---|---|---|---|
|**Fixed global order**|All threads acquire locks in a global order|Know all locks needed in advance|Sometimes no natural ordering exists|
|**Open calls**|Don't call external methods while holding a lock|Any case if possible|Operations may no longer be atomic|
|**Timed tryLock**|Don't hold locks forever — timeout and retry|Need explicit `Lock` class|Overhead, need random delay to avoid livelock|

---

## Summary & Takeaways

**Concurrency:**

- Three types of liveness hazards: **Deadlock** (circular wait), **Starvation** (denied resources), **Livelock** (running but not making progress).
- Three deadlock avoidance techniques: **Fixed global lock order**, **Open calls** (shrink synchronized blocks), **Timed tryLock**.
- **3-step thread-safe class design** process: (1) Identify state, (2) Identify requirements/invariants, (3) Establish locking policy.
- Four approaches to adding operations to thread-safe classes in order of safety: **Modify → Extend → Client-side → Composition**.
- ==Rule #1: Reduce the state. An object with no mutable state is automatically thread-safe. Use `final` as much as possible.==
- **Documenting** the locking policy is mandatory — no documentation = maintainers will accidentally break thread safety.

**Code Review:**

- Modern code review: **informal, tool-based, regular**. Benefits go far beyond finding bugs — including knowledge transfer, shared ownership, team awareness.
- Review speed: **under 500 LOC/hour** for maximum effectiveness.
- Use a **structured checklist** covering: General, Security, Testing, Documentation.
- **Author annotates before** review, **positive culture**, **tracking system** for defects.

## Knowledge Links

- [[Defensive Coding Java]]
- [[Race Conditions]]
- [[Deadlock and Liveness Hazards]]
- [[Thread-Safe Class Design]]
- [[Java Concurrency in Practice]]
- [[Code Review and Static Analysis]]
- [[Lock Ordering and Open Calls]]
- [[Dining Philosophers Problem]]
- [[VNA LCK CERT Java Rules]]

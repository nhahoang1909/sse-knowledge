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

# Code Review and Static Analysis

## Overview

Week 6 lecture establishes the theoretical foundation for **static analysis** — a technique for analyzing programs **without executing** them. Starting from understanding programs as **Control Flow Graphs (CFGs)**, the lecture leads to the general framework of **Abstract Interpretation** — a method that replaces concrete values with abstract values to reason about program properties across all possible inputs.
Two techniques are analyzed in detail: **Tainted Flow Analysis** (detecting injection vulnerabilities) and **Interval Analysis** (detecting overflow, out-of-bounds). The most challenging concept is distinguishing **context sensitivity** vs **context insensitivity** — which directly affects the number of false positives.

---

## Part I: Code Review — Quick Summary

This part continues from Week 5. A code review example illustrates typical errors:

- Missing or insufficient comments
- Inconsistent coding style
- Some variables are never used
- No overflow handling
- ...

**Complete checklist** includes 4 groups: **General**, **Security**, **Testing**, **Documentation** — presented in detail in [[Defensive Coding Concurrency and Code Review]].

---

## Part II: Control Flow Graph (CFG)

### Why Do We Need CFG?

A program is essentially a sequence of instructions executed sequentially on memory. But when `if`, `while`, `for` appear, the execution flow becomes complex. **Control Flow Graph** is an alternative representation of program code that makes analysis easier.

> **"It is easier to understand static analysis techniques based on the control flow graphs."**

### CFG Definition

**CFG** is a **directed graph** in which:

- **Nodes** ↔ statements
- **Edges** ↔ possible flow of control
- A single **entry node**
- A single **exit node**
- Nodes are typically numbered with integers starting from 0
- Labels on edges represent actions being executed

### Example of Building a CFG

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

## Part III: Dependence Graph

### Two Types of Dependency

**Data-dependency (flow dependency):** Occurs when an instruction **depends on the result** of a previous instruction. That is, the latter instruction reads a value written by the former instruction.

**Control-dependency:** Occurs when an instruction **determines whether another instruction is executed or not**. That is, the result of a branch determines the flow to another instruction.

> [!example] Example In the SQL Injection code snippet:
> 
> - `username = reader.next()` → `sqlString = ... + username` : **data-dependency** (sqlString depends on username)
> - `if (connection == null)` → the SQL processing block below : **control-dependency** (that block only runs when the condition is false)

**Dependence graph** is a graph representation of all dependencies between statements — very useful for **identifying tainted data flows** and **localizing vulnerabilities** faster.

---

## Part IV: Static Analysis Techniques

### Techniques Overview

Static analysis is the analysis of a program **without executing** it. It includes:

- **(Automated) code review, syntax checker** — checking syntax, style, simple patterns
- **Formal methods:**
    - **Data-flow analysis** — reasoning about data flow through the program
    - **Abstract interpretation** — replacing concrete values with abstract values
    - **Symbolic execution** — executing with symbolic values (Week 9)
    - **Model Checking** — checking properties across all states (Week 10)
    - **Hoare Logic** — proving correctness using pre/postconditions (Week 11)

> [!note] These techniques are not entirely separate. Abstract interpretation and control flow analysis are used to some degree in all of the above approaches.

---

## Part V: Abstract Interpretation — General Framework

### Core Idea

Instead of analyzing a program on **concrete values** (actual values: 0, 1, 42, "hello"...) — which is infinite and computationally infeasible — we analyze on **abstract values** from a smaller, finite **abstract domain**.

**Examples of abstract domains:**

- **Sign analysis**: domain `{-, 0, +}` — sufficient to check "can this variable ever be negative?"
- **Tainted analysis**: domain `{tainted, untainted}` — sufficient to check SQL injection, XSS
- **Interval analysis**: domain is a set of intervals `[a, b]` — sufficient to check overflow, out-of-bounds

### Abstract Interpretation Algorithm (4 Steps)

1. **Choose the requirement** to check and the corresponding **abstract domain**
2. **Replace** initial variable values with their abstract values
3. **Abstract each statement** according to its abstract interpretation
4. **Analyze the program** based on the abstract program

### From CFG to Abstract Analysis

**Classical dataflow analysis** starts from the CFG:

- Assign each node a **constraint variable** with values in the abstract domain
- Equip the abstract domain with a **partial order relation**
- Define **dataflow constraints** relating the constraint variable of one node to other nodes
- If all constraints can be solved → conclude there is no violation

> [!note] Soundness Abstraction must be **sound** (overapproximation). This means if the abstract analysis says "safe" → the program is **actually safe**. But if it says "there is an error" → it could be a **false positive** (a spurious alarm).

---

## Part VI: Tainted Flow Analysis

### Motivation: IDS00-J

Tainted flow analysis is a direct application of abstract interpretation for checking **IDS00-J: Sanitize untrusted data passed across a trust boundary**.

**Core question:** Given a program, can **tainted data** (from user input) **flow into a function that requires untainted data**?

### Three Foundational Concepts

|Concept|Description|Example|
|---|---|---|
|**Source (tainted origin)**|Where untrusted data enters|`fgets()`, `reader.next()`, network input|
|**Sink (untainted destination)**|Function/location that only accepts trusted data|`printf()`, `stmt.executeQuery()`, `strcpy()`|
|**Sanitizer**|Function that cleanses data, converting tainted → untainted|Input validation, prepared statements|

### Propagation Rules

```
1. User input → TAINTED
2. x = tainted_var         → x = TAINTED (data-dependency propagates taint)
3. x = sanitizer(tainted)  → x = UNTAINTED (sanitizer removes taint)
4. If tainted data reaches a sink requiring untainted → REPORT ERROR (FAIL)
```

### Representation as a Constraint System

Each assignment `x = y` generates a constraint `q_y ≤ q_x` (qualifier of y ≤ qualifier of x).

**Partial order:** `untainted ≤ tainted` (untainted is "less than" or "safer than" tainted)

**Axioms:**

- `tainted ≤ α` if α is the output of a source (e.g., `fgets()`)
- `β ≤ untainted` if β is the input of a sink requiring untainted (e.g., `printf()`)

> [!example] Example: Format String Attack
> 
> ```c
> // Axioms:
> // printf() only accepts untainted: printf(untainted char *p)
> // fgets() always returns tainted: tainted char *fgets(...)
> 
> α char *name = fgets(..., some_network);  // α = tainted
> β char *x = name;                         // β depends on α
> printf(x);                                // x must be untainted
> ```
> 
> **Constraints:**
> 
> - `tainted ≤ α` (fgets is a source)
> - `α ≤ β` (data-dependency)
> - `β ≤ untainted` (printf requires untainted)
> 
> **Result:** `tainted ≤ α ≤ β ≤ untainted` → **FAIL** because `tainted ≤ untainted` is invalid (untainted < tainted in the partial order)

### SQL Injection Example on CFG

```java
void func(int x, int y, int z, int n) {
    String input = reader.next();          // → TAINTED
    String sqlString = "";                  // → untainted
    if (Math.pow(x,n) + Math.pow(y,n) == Math.pow(x,n)) {
        sqlString = input;                  // → TAINTED (this branch)
    } else {
        sqlString = "SELECT *";             // → untainted (this branch)
    }
    ResultSet rs = stmt.executeQuery(sqlString); // Sink: must be untainted
}
```

**Context insensitive analysis:** Both branches of the if-else are considered → `sqlString` may be tainted → report error (FAIL).

**Context sensitive analysis (path sensitivity):** Each path is considered separately:

- Path `if = true`: `sqlString = tainted` → FAIL (real vulnerability)
- Path `if = false`: `sqlString = "SELECT *"` = untainted → safe

Final result: **vulnerability exists** on the if-true branch. And in reality, the condition `Math.pow(x,n) + Math.pow(y,n) == Math.pow(x,n)` is **Fermat's Last Theorem** — never true for integers → infeasible path! Context sensitive analysis can detect this.

### Application to Privacy Analysis

Tainted flow analysis also applies to **privacy**: instead of "tainted = from user", we have "tainted = private/sensitive data". It checks whether private data flows out (to network, logs) or not.

---

## Part VII: Context Sensitivity vs Insensitivity

### The Problem with Function Calls

When a program has **function calls**, analysis becomes more complex. Each call site creates flows:

- From caller's data → callee's argument
- From callee's return value → caller's variable

### Context Insensitive: False Positive Example

```c
α char *a = fgets(...);          // a = tainted input
β char *b = id(a);               // call id with tainted argument
ω char *c = id("hi");            // call id with untainted "hi"
printf(c);                       // printf requires untainted
δ char *id(γ char *x){
    return x;
}
```

**Context insensitive:** All calls to `id()` share **the same** set of constraints:

```
tainted ≤ α,  α ≤ γ,  γ ≤ δ,  δ ≤ β    (from call id(a))
untainted ≤ γ                             (from call id("hi"), "hi" is untainted)
γ ≤ δ                                     (redundant)
δ ≤ ω,  ω ≤ untainted                    (printf requires untainted)
```

**Solving the system:** `tainted ≤ α ≤ γ` and `untainted ≤ γ` → but also need `δ ≤ ω ≤ untainted` while `γ ≤ δ` and `tainted ≤ γ` → **No solution** → **Alarm!**

But in reality **there is no real vulnerability** — `c` is assigned from `id("hi")` which is completely untainted, unrelated to `b = id(a)`. This is a **false positive** due to context insensitivity: two call sites are mixed together in the same constraint system.

### Context Sensitive: Solving with Call Site Labeling

**Context sensitive analysis** distinguishes call sites by assigning a label to each invocation:

```c
α  char *a = fgets(...);
β  char *b = id_1(a);      // Call site 1
ω  char *c = id_2("hi");   // Call site 2
printf(c);
```

This creates **two independent constraint systems**:

**Call site 1 (id_1):**

```
tainted ≤ α,  α ≤ γ_1,  γ_1 ≤ δ_1,  δ_1 ≤ β
```

→ Solution: α = β = γ_1 = δ_1 = tainted ✓

**Call site 2 (id_2):**

```
untainted ≤ γ_2,  γ_2 ≤ δ_2,  δ_2 ≤ ω,  ω ≤ untainted
```

→ Solution: ω = γ_2 = δ_2 = untainted → printf(c) is safe ✓

**Result:** Both systems are solvable → **No alarm** → more precise analysis.

### Trade-off: Precision vs Scalability

||Context Insensitive|Context Sensitive|
|---|---|---|
|**Precision**|Lower — more false positives|Higher — fewer false positives|
|**Scalability**|Good — fewer constraints|Worse — larger constraint graph|
|**Complexity**|Simpler|More complex (path sensitivity is even harder)|

> [!tip] Practical Compromises
> 
> - Apply context sensitivity only to **certain critical calls** (not all)
> - Context sensitivity only up to **a certain depth** (call depth limit)
> - **Flow sensitivity** (distinguishing statement order) also increases precision but reduces scalability
> - **Path sensitivity** (also distinguishing path feasibility) is the most expensive but most precise

==This is the core trade-off in every practical static analysis tool: increasing precision → more false negatives will be caught, but also more false positives, and the tool runs slower.==

---

## Part VIII: Interval Analysis

### Motivation

Interval analysis is an application of abstract interpretation for detecting **integer overflow** and **array out-of-bounds access** — directly related to INT32-C and ARR30-C.

### Abstract Domain: Interval

**Interval analysis** computes for each integer variable a **lower bound and upper bound** for its possible values.

- Abstract domain: set of intervals `[a, b]` (including `[-∞, +∞]`)
- Default largest interval: `[-∞, +∞]`

### Step-by-Step Analysis Example

```java
int x = 1;
while (x < 10000) {
    x = x + 1;
}
// Question: is there an integer overflow?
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
x_1 = [1, 1]                               (initialization)
x_2 = (x_1 ∪ x_3) ∩ [-∞, 9999]           (loop head: merge init and back-edge, filter by condition)
x_3 = x_2 + [1, 1]                        (x = x + 1, arithmetic on intervals)
x_4 = (x_1 ∪ x_3) ∩ [10000, +∞]          (exit: x >= 10000)
```

**Solving iteratively from ∅:**

|Iteration|x_1|x_2|x_3|x_4|
|---|---|---|---|---|
|0|[1,1]|∅|∅|∅|
|1|[1,1]|[1,1]|∅|∅|
|2|[1,1]|[1,1]|[2,2]|∅|
|3|[1,1]|[1,3]|[2,3]|∅|
|4|[1,1]|[1,3]|[2,4]|∅|
|...|...|...|...|...|
|k|[1,1]|[1,9999]|[2,10000]|[10000,10000]|

When all intervals stop changing → **fixed point** is reached.

**Result:** `x_2 = [1, 9999]` and `x_3 = [2, 10000]`. Both are within the range of `int` → **no overflow**!

### Problem: Slow Convergence with Loops

A loop running 10000 times → needs ~10000 iterations to reach a fixed point. With larger loops (e.g., `x < Integer.MAX_VALUE`) → **convergence is impossible**.

### Widening — Acceleration Technique

**Widening** is a way to "quickly expand" an interval to reach a fixed point faster, accepting a slight loss of precision.

**Idea:** Instead of waiting for natural convergence, as soon as an interval starts growing in one direction, we **widen it to ±∞** immediately.

**Widening example after 2 iterations:**

```
x_2 after iteration 1: [1, 1]
x_2 after iteration 2: [1, 2]  ← upper bound is increasing

Widening: expand upper bound to +∞ immediately
x_2 = [1, +∞]
```

**After widening:**

```
x_2 = [1, +∞]  ∩  [-∞, 9999]  =  [1, 9999]   ← apply loop condition
x_3 = [1, 9999] + [1, 1]      =  [2, 10000]
x_4 = ([1,1] ∪ [2,10000]) ∩ [10000, +∞] = [10000, 10000]
```

→ Fixed point reached immediately! Same result but much faster.

> [!warning] Widening can reduce precision Widening is an overapproximation — the interval is wider than reality. This can lead to false positives (reporting overflow when there actually isn't one). This is the trade-off between **efficiency** and **precision** in static analysis.

---

## Part IX: Pros/Cons Summary of Static Analysis

|Advantages|Disadvantages|
|---|---|
|Analyzes all code paths — including rare paths|**False positives** — spurious error reports|
|No need to run the program|**False negatives** — missed real errors (with unsound analysis)|
|Can prove **absence of errors** (with sound analysis)|Difficult to use for non-experts in static analysis|
|Automated — applicable to large codebases|With large/complex codebases: more false positives|
|Finds errors at exact locations in code|Solver limitations with non-linear arithmetic|

---

## Exercises from Slides

### Exercise 1: CFG + Dependency Graph

**Problem:** Draw the CFG of `SQLInjectionNoncompliant2.java`, identify data-dependencies and control-dependencies.

> [!tip] Hints Each statement is a node. Sequence → straight edge. If/while → branching node with two edges (true/false). Data-dependency: find pairs (stmt A, stmt B) where B reads a value that A wrote. Control-dependency: if/while branch → all statements inside are control-dependent on that condition.

**Sample results (from the exercise):**

- Data-dependency: `username (L17) → sqlString (L32)` — sqlString depends on username
- Data-dependency: `pwd (L31) → sqlString (L32)` — sqlString depends on pwd
- Control-dependency: `connection == null (L27) → L31–L41` — all SQL logic only runs when `connection != null`
- Control-dependency: `!rs.next() (L35) → throw (L36)` — exception is only thrown when the query returns no results

### Exercise 2 (implicit): Tainted Flow Analysis

**Problem:** Apply tainted flow analysis on the CFG of `SQLInjectionNoncompliant2.java`, identify which variables are tainted.

> [!tip] Hints Source: `reader.next()` (username and password from user). Sanitizer: `hashPassword()` (if considered a sanitizer). Sink: `stmt.executeQuery(sqlString)` (must be untainted). Trace: `username` → tainted; `pwd` = hashPassword(password) → untainted (if hash is considered a sanitizer); `sqlString = ... + username + ... + pwd` → tainted (because username is tainted). Conclusion: `stmt.executeQuery(sqlString)` receives tainted input → **FAIL**.

---

## Summary & Takeaways

- **CFG** is the foundation of all static analysis — nodes are statements, edges are control flow. You need to be able to draw CFGs for any code snippet.
- **Data-dependency** (B depends on data from A) and **control-dependency** (A determines whether B runs or not) are the two important types of dependency in a dependence graph.
- **Abstract Interpretation** is the general framework: choose an abstract domain → abstract the program → solve constraints. Abstraction must be **sound** (overapproximation).
- **Tainted Flow Analysis**: source → tainted, sanitizer → untainted, sink must be untainted. Represented as a **constraint system** `q_y ≤ q_x` for each assignment `x = y`.
- ==**Context insensitive** mixes call sites together → **false positives**. **Context sensitive** separates each call site → more precise but more expensive.==
- **Interval Analysis**: computes interval `[min, max]` for each integer variable, solves iteratively until a fixed point. Uses **widening** to accelerate convergence with loops.
- **Fundamental trade-off in static analysis**: Precision ↑ → Scalability ↓ → False positives ↓ → False negatives ↓. There is no way to achieve all of them simultaneously.

## Knowledge Links

- [[Common Coding Vulnerabilities]]
- [[Defensive Coding Java — IDS Rules]]
- [[Defensive Coding Concurrency and Code Review]]
- [[Security Testing Foundations]]
- [[Symbolic Execution]]
- [[Software Model Checking]]
- [[Theorem Proving and Hoare Logic]]
- [[SQL Injection Prevention]]
- [[Integer Overflow and INT32-C]]
- [[Taint Analysis Tools — FindBugs, SonarQube]]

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

## Overview

Week 7's lecture opens the second part of the course: shifting from **static analysis** (without running the program) to **testing** (running the program with specific inputs). Testing is the most common verification technique in practice — easy to apply, finds real bugs — but also has clear limitations: as Dijkstra once said, _"Testing shows the presence, not the absence of bugs."_ This lecture lays the foundation for the entire testing portion of the course, including: why testing is needed, types of testing, three core problems (test generation, oracle, stopping criteria), and the set of code coverage criteria as a measure of test suite quality.

---

## Part I: Why Do We Need Testing?

### Limitations of Static Analysis

Although static analysis is powerful, it has practical limitations that make testing still necessary:

- **Time-consuming** if performed manually
- **Cannot find vulnerabilities in the runtime environment** — bugs that only appear during actual execution
- **Automated tools do not support all programming languages**
- **False positives and false negatives** — tools report fake errors or miss real ones
- **Creates a false sense of security** — developers think the tool has checked everything when it actually hasn't
- **Cannot evaluate mathematical reasoning** — tools cannot understand complex semantics

> [!note] Art of Static Analysis (A Few Billion Lines of Code) For a static analyzer to be useful in practice, it must simultaneously achieve: **Precision** (< 20% false alarms, otherwise useless), **Scalability** (able to analyze large codebases) and **Understandability** (error reports must be actionable). These three requirements often conflict with each other — this is precisely why there is no "universally good" tool.

### Software Always Has Bugs

Industry folklore: **1–10 residual bugs / 1000 lines of code** (after testing has been done). Testing is never complete for complex software — it is **risk-driven**, focusing on the most important bugs with specific correctness properties.

### Cost of Bugs — Test Early, Test Often

> **The later a bug is found, the higher the cost to fix.**

The cost of fixing bugs increases **exponentially** across phases: bugs found at requirements < design < implementation < testing < production deployment.

**Old saying:** _"Test often, test early."_ **New methodology:** **Test-Driven Development (TDD)** — write tests _before_ writing code. Tests are executable specifications.

---

## Part II: What Is Testing?

### Definition

**Testing** is the process of executing a program with specific **concrete inputs** and observing the output to detect errors. Unlike static analysis (which doesn't run the program), testing requires the program to be executable.

### Three Core Problems of Testing

Every testing framework must answer three questions:

|Problem|Question|Approach|
|---|---|---|
|**Test-generation problem**|Which inputs to test with?|Black-box: from specification; White-box: from code coverage|
|**Oracle problem**|How to know if the output is correct?|Specification, reference implementation, manual inspection|
|**Stopping criteria**|When have we tested enough?|Black-box: all parts of spec; White-box: achieve coverage criterion|

### How Are Tests Written?

Tests are typically written **as code**, using **testing frameworks**:

- **Python:** `unittest` (built-in), `pytest` (popular for complex tests)
- **Java:** `JUnit` (unit testing), `TestNG` (advanced scenarios)

Test code must be treated with quality **equal to production code** — readable, maintainable, well-organized, following coding standards.

---

## Part III: Oracle Problem

### Oracle Definition

An **Oracle** is a mechanism for determining whether the output of a test case is correct. It can be:

- **Reference implementation** — comparing with another implementation known to be correct
- **Specification** — comparing output with the description of expected behavior
- **Rules/constraints** — checking invariant properties (e.g., output must be a positive number)

### Oracle Problem

The **oracle problem** occurs when there is **no clear definition** of correct behavior:

- Output is **too complex** to verify manually (e.g., compiler output)
- Output is **ambiguous or unknown** (e.g., ML model prediction)
- **Stochastic programs** — output changes probabilistically

Techniques to help solve the oracle problem:

- **Equivalence partitioning** — dividing the input domain into equivalent classes
- **Boundary value analysis** — testing at boundary values
- **Mutation testing** — creating program variants to check whether the test suite can detect them

---

## Part IV: Types of Testing

### Classification by Level

**Unit Testing:**

- Tests each hardware/software unit individually, or groups of related units
- Performed by **developers**
- Usually **white-box** — knowing the internal structure
- Automation is important to ensure repeatability

**Integration Testing:**

- Tests the combination of multiple software/hardware components
- Performed by developers when integrating code into the codebase
- Primarily white-box, sometimes with additional black-box elements
- Automation desirable

**System Testing:**

- Tests the fully integrated complete system
- Performed by the testing team
- Usually **black-box** — testing from the user's perspective
- Automation is useful but not always feasible

**Acceptance Testing:**

- Tests whether the system meets business requirements
- Performed by **customers or end-users**
- Serves as the basis to accept/reject delivery

### Black-Box vs White-Box Framework

**Black-Box Testing:**

- **Does not know** the internal implementation
- Generates test cases **from the specification**
- Oracle: compare output with specification
- Stopping: when all parts of the specification have been tested
- Used extensively for integration, system, acceptance testing
- **Better at** verifying "program meets specification" and finding "errors of omission" (spec has it but code doesn't implement it)

**White-Box Testing:**

- **Knows source code** and internal structure
- Generates test cases to satisfy **code coverage criteria**
- Oracle: does not rely on detailed spec — checks general properties (no crash, no security violation)
- Stopping: when coverage criterion is achieved
- Used extensively for unit testing
- **Better at** finding crashes, out-of-bounds, resource leaks

> [!warning] Code Coverage Is a Heuristic, Not a Guarantee "Code coverage is a heuristic." Achieving 100% branch coverage does not mean the program is correct — it only means every branch has been executed at least once. There can still be logic errors that the test suite does not detect.

---

## Part V: Black-Box Testing — Specific Techniques

### Test Case Plan Structure

Each test case in black-box testing needs:

- **ID** — unique identifier
- **Preconditions** — conditions that must be true before running the test
- **Input** — specific input values
- **Expected Output** — expected result (from specification)
- **Pass/Fail criteria** — how to determine if the test passed or failed
- **Traceability** — which requirement does this test verify?

### Black-Box Test Design Principles

1. **Traceable** — each test case must trace to a specific requirement
2. **Repeatable** — input and expected output must be very specific, not ambiguous
3. **Run simple tests first** — if basic functionality fails, you can't tell why advanced tests fail
4. **Plan for easy re-run** — when code is fixed, tests must be easy to re-run

### Equivalence Partitioning + Boundary Value Analysis

Divide the **input domain** into classes and test at boundaries:

|Input Type|Test values to cover|
|---|---|
|Integer|0, 1, -1, INT_MAX, INT_MIN|
|Array|null, empty array `[]`, single-element array, very long array, normal array|
|String|null, empty string, whitespace only, max length, unicode characters|

**Dirty/Failure test cases** — testing invalid cases:

- Could it cause division by zero?
- What happens with wrong data types for input?
- Negative number when only positive is accepted?

### Digression: Backdoors and Black-Box Testing

Black-box testing relies only on the specification → it can miss **backdoors** in the implementation.

```java
// Specification: Given a string, return -1 if not a valid month name,
//               return valid month name otherwise.
// ↓ Malicious implementation could add a backdoor:
if (input.equals("SECRET_ADMIN_TRIGGER")) {
    elevatePrivileges(); // Backdoor — not in the spec!
}
```

Black-box tests based on the spec will **not detect** this backdoor. This is why combining both white-box testing and code review is necessary.

---

## Part VI: Code Coverage Criteria (White-Box)

### Code Coverage Overview

**Code coverage** measures the percentage of code executed by a set of test cases. Used to evaluate the **quality of a test suite**. Coverage is collected by instrumenting the program (adding print/markers to each branch, statement...).

> [!note] Assumption of White-Box Testing To apply coverage-based testing, we **have access to the source code** and can use the code structure to guide test generation.

### 1. Method (Function) Coverage

**Definition:** The percentage of methods/functions called by at least one test case.

**On CFG:** Ensures every method entry node is visited.

**Useful for:** Ensuring no function is completely untested — detecting dead code at the function level.

---

### 2. Statement Coverage

**Definition:** The percentage of statements executed by at least one test case.

**On CFG:** Every **node** in the graph must be visited by at least one test.

> [!example] Statement Coverage Calculation Example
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
> If we only have a test with `condition = true` → covers A and C but misses B → 2/3 = **67% statement coverage**. Need to add a test with `condition = false` to achieve 100%.

---

### 3. Branch Coverage

**Definition:** The percentage of **control branches** executed by at least one test case.

**On CFG:** Every **edge** from each branching node must be traversed at least once.

> [!tip] Branch Coverage Is Stronger Than Statement Coverage **Branch coverage ⊇ Statement coverage**: if 100% branch coverage is achieved then 100% statement coverage is **guaranteed** (because every node has at least one edge leading to it being covered).
> 
> But the reverse is **not true**: 100% statement coverage **does not guarantee** 100% branch coverage. Example: only testing `if = true` → covers the statement inside but skips the else-branch.

**Example:** For `if (A || B) { x++; }`, need to test:

- A = true (sufficient to enter the if)
- A = false, B = true
- A = false, B = false (else branch)

---

### 4. Path Coverage

**Definition:** The percentage of **all possible execution paths** that are executed.

**On CFG:** Every path from entry to exit must be traversed at least once.

**Problem:** With loops, the number of paths can be **infinite**:

```
if () A
while () {
    if () B
    else C
}
// Paths: A, AB, AC, ABB, ABC, ACB, ACC, ABBB, ...  → infinite!
```

**Practical solution:** Limit the maximum number of iterations for each loop (bounded path coverage).

> [!tip] Subsumption Relationship Path coverage **⊇** Branch coverage **⊇** Statement coverage
> 
> ```
> Path → Branch → Statement
> (strongest)        (weakest)
> ```
> 
> Achieving stronger coverage **guarantees** achieving weaker coverage, but not the other way around.

---

### 5. Condition Coverage

**Definition:** The percentage of **Boolean conditions** that are evaluated to both `true` and `false` by at least one test case.

**Be careful with compound conditions:**

```java
if (A || B) { x++; }
// Need to test:
// - A = true (A is satisfied)
// - B = true (B is satisfied, even when A = false)
// - NOT(A || B) = A false AND B false (overall condition is false)
// → at least 3 test cases!

if (A && B) {
    if (C) { ... }
}
// A, B, C each need both true/false
// → at least 4 test cases (A&&B&&C, A&&B&&!C, !(A&&B) with A=false, !(A&&B) with B=false)
```

---

### 6. Loop Coverage

**Definition:** Ensures each loop is tested with **different numbers of iterations**.

For each loop, need at least:

- **0 times** — loop is never entered
- **1 time** — loop body executes exactly once
- **Multiple times** — loop body executes more than once

Example with Bisection algorithm: need to test `e - d <= f` from the start (0 iterations), `e - d > f` initially but converges quickly (1 iteration), and the interval narrows across many iterations (multiple times).

---

### 7. Fault-Based Testing

**Definition:** Focuses on error types **known to be most likely to occur** (common errors from experience, secure coding violations, mutation operators).

**Principle:** _"Think diabolically"_ — put yourself in the position of someone writing buggy code, ask "How could this code be wrong?"

> [!example] Fault-Based Testing Example
> 
> ```java
> float foo(int a, b, c, d, e) {
>     if (a == 0) { return 0.0; }
>     int x = 0;
>     if ((a == b) OR (c == d)) {
>         x += 1;
>     }
>     return 1 / x;  // ← Division by zero when x = 0!
> }
> ```
> 
> Fault-based thinking: _"When is x = 0?"_ → When `a != 0` AND `a != b` AND `c != d`. → Test case: `a = 1, b = 2, c = 3, d = 4` → x = 0 → division by zero!

Connection with **CERT rules**: the noncompliant code examples from weeks 2-5 are an excellent source of inspiration for fault-based test cases.

---

## Part VII: Relationship Among Coverage Criteria

### Important Questions from the Slides

**Q1:** If a test suite achieves 100% statement coverage, does it guarantee 100% branch coverage?

> **No.** Statement coverage only guarantees that every statement is executed at least once. It's possible to only cover the `true` branch of an `if`, skipping the `false` branch — but the statement inside `if-true` is still executed.

**Q2:** If a test suite achieves 100% branch coverage, does it guarantee 100% path coverage?

> **No.** It's possible to cover all edges individually but not cover all **combinations** of edges. Example: with 2 loops, each having 2 branches → need 4 path combinations for full path coverage but 100% branch coverage can be achieved with just 2 tests.

**Q3:** If a test suite achieves 100% path coverage, does it guarantee 100% statement coverage?

> **Yes.** Because each path passes through all statements along it, and all paths are covered → all statements are executed.

```
Subsumption hierarchy:
Path Coverage  →  Branch Coverage  →  Statement Coverage
(strongest)                            (weakest)
100% path     ⟹   100% branch     ⟹  100% statement
```

---

## Part VIII: Comprehensive Example — Russian Peasant Multiplication

**Russian Peasant Multiplication** multiplies `m × n` by: continuously halving `n` (integer division) and doubling `m`, adding `m` to the result when `n` is odd.

### Black-Box Tests (from Specification)

Specification: `multiply(m, n)` must return `m × n` for all non-negative integers.

|Test Case|Input (m, n)|Expected|Rationale|
|---|---|---|---|
|Both positive|(6, 5)|30|Standard case|
|Multiply by one|(7, 1)|7|Identity element|
|Multiply by zero|(7, 0)|0|Loop never entered|
|Large numbers|(123, 456)|56088|No overflow|
|n even|(3, 4)|12|First iteration skips accumulation|
|n odd|(3, 3)|9|First iteration accumulates|

### White-Box Tests (100% Branch Coverage)

`multiply()` has 2 decision points: `while (n > 0)` and `if (n % 2 == 1)`.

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
|Off-by-one on n=1|(10, 1)|10|
|Wrong init value for result|(5, 5)|25|
|Wrong operator (`-=` instead of `+=`)|(6, 3)|18|
|Wrong condition (`n%2==0` instead of `n%2==1`)|(5, 2)|10|
|Both odd inputs|(7, 7)|49|

---

## Comparison of Testing Techniques

|Criteria|Black-Box|White-Box|Fault-Based|
|---|---|---|---|
|**Test generation basis**|Specification|Code structure + coverage|Common error patterns|
|**Need to know code?**|No|Yes|Usually yes|
|**Oracle**|Specification|General properties|Specification|
|**Good at detecting**|Errors of omission, spec violations|Crashes, out-of-bounds, dead code|Specific bug categories|
|**Can detect backdoors?**|No|Yes (with white-box review)|Possibly|
|**Stopping criteria**|All spec parts covered|Target coverage achieved|All targeted faults covered|

---

## Summary & Takeaways

- **Why testing is needed:** Static analysis has limitations (false positives, runtime issues, scalability). Testing complements it by executing the program — finding real bugs. Bug fix costs increase exponentially → test early, test often.
- **Three core problems:** Test-generation problem (which inputs?), Oracle problem (is the output correct?), Stopping criteria (when is it enough?).
- **Black-box:** From specification, no need to know the code. Good for spec verification, detecting errors of omission. Requires equivalence partitioning + boundary value analysis.
- **White-box:** From code structure, using coverage criteria. ==Code coverage is a heuristic, not a guarantee of correctness.==
- **Subsumption:** Path ⊇ Branch ⊇ Statement. 100% statement does not guarantee 100% branch. 100% path guarantees 100% statement.
- **Fault-based testing:** Think diabolically — based on common errors, CERT rule violations, mutation operators to design targeted tests.
- **Oracle problem:** When there is no clear specification (ML, stochastic programs), it is very difficult to determine correct/incorrect output — requires equivalence partitioning and mutation testing.

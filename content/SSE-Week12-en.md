---
tags:
  - secure-software-engineering
  - review-session
  - exam-preparation
  - symbolic-execution
  - model-checking
  - theorem-proving
  - hoare-logic
  - secure-coding
  - static-analysis
source: "51.503 Secure Software Engineering — Week 12: Review Session, SUTD"
author: "Cyrille Jegourel"
created: 2025-04-24
type: lecture
---

# SSE Week 12 — Review Session & Comprehensive Revision

## Overview

The final session (Week 12) of 51.503 Secure Software Engineering is the **Review Session** — consolidating all knowledge from 11 weeks, categorizing exam question types, and practicing sample exercises from the 2020 exam. This is the most important session for exam preparation, as the instructor clearly specifies **each type of question that will appear** for every topic. The exam is open-book (materials allowed), lasting 2 hours. Recommendation: prepare **one cheatsheet per lecture**.

> [!warning] Exam Information
> - **Exam date:** Wednesday, April 29, from 19:00 to 21:00 in room **1.415**
> - **Format:** Open-book — slides, personal notes, and cheatsheets are allowed
> - **No electronic devices allowed** (except scientific calculators)
> - Some questions are very easy, some are very difficult — grading will account for difficulty level

---

## Detailed Content

### Course Structure — 5 Main Modules

| Module | Week | Topic |
|--------|------|-------|
| Process & Vulnerabilities | 1–2 | Secure Software Engineering Process, Common Code Vulnerabilities |
| Defensive Programming | 3–5 | Defensive Coding C/C++, Java, Concurrency |
| Analysis & Review | 6 | Code Review, Static Analysis |
| Security Testing | 7–9 | Testing Foundations, Penetration & Fuzzing, Symbolic Execution |
| Formal Verification | 10–11 | Software Model Checking, Theorem Proving |

---

## Exam Question Types by Topic

### 1. Secure Coding (Weeks 2–4)

This is the most **hands-on** section of the exam — given a code snippet, find and fix the bugs.

**Question types:**
- **Identify and fix bugs** related to common vulnerabilities in C, C++, Java, or other languages
- **Explain** the standard approach to addressing a specific class of vulnerability

> [!tip] Study Strategy
> When encountering a code snippet, check against this checklist:
> - Buffer overflow: is there boundary checking?
> - Integer overflow: is there validation before arithmetic operations?
> - Format string: is user input used directly in format strings?
> - SQL injection: are prepared statements used?
> - Null dereference: is there a null check before usage?
> - Resource leak: are resources properly closed/freed?

**Required knowledge:**
- **C/C++:** Dangerous functions (`gets()`, `strcpy()`, `sprintf()`), safe replacements (`fgets()`, `strncpy()`, `snprintf()`), compiler protection mechanisms (Stack Canaries, ASLR, DEP/NX bit)
- **Java:** Automatic memory management helps prevent buffer overflow but is still vulnerable to deserialization attacks, SQL injection, path traversal. Use `SecurityManager`, input validation, immutable objects
- **General:** Principle of least privilege, defense in depth, fail securely

---

### 2. Concurrency (Week 5)

**Question types:**
- **Identify** the most common concurrency issues: **race condition**, **deadlock**, **livelock**, **starvation**
- **Fix** using locking policy, lock ordering, etc.

> [!note] Checklist for Detecting Concurrency Bugs
> - **Race condition:** Multiple threads read/write shared variables without synchronization → results depend on execution order
> - **Deadlock:** Thread A holds lock X waiting for lock Y, thread B holds lock Y waiting for lock X → both are stuck forever
> - **Fix race condition:** `synchronized` block (Java), `mutex` (C/C++), atomic operations
> - **Fix deadlock:** Lock ordering (always acquire locks in a fixed order), timeout, tryLock

---

### 3. Code Review & Static Analysis (Week 6)

**Question types:**

#### Code Review
- **Perform a manual code review** — given a code snippet, identify security bugs

#### Static Analysis
- ==**Draw a Control Flow Graph (CFG)**== — this is a very commonly asked question type
- **Draw/Identify data dependencies** (direct) and **control dependencies** (direct)
- **Perform abstract interpretation analysis:** e.g., tainted analysis (with or without context sensitivity), interval analysis, etc.

> [!warning] Key Focus
> Drawing CFGs is a **mandatory skill to master**. The slides emphasize in bold "Draw a Control Flow Graph". You need to practice drawing CFGs from real code, identifying basic blocks, edges, and branch conditions.

**How to draw a CFG:**
1. Divide code into **basic blocks** (sequences of instructions executed sequentially, with no branches/jumps in the middle)
2. Connect blocks with **edges** following control flow
3. Branches (`if`, `switch`) create multiple outgoing edges
4. Loops (`while`, `for`) create back edges returning to the condition check

**Data dependency:** Statement B is data-dependent on A if A writes to a variable that B reads, and there exists a path from A to B where that variable is not overwritten.

**Control dependency:** Statement B is control-dependent on A if the branching outcome at A determines whether B is executed or not.

---

### 4. Testing (Weeks 7–8)

**Question types:**
- Given a program, find **test suites that achieve a given coverage criteria** (statement coverage, branch coverage, path coverage, MC/DC)
- In a **black-box setting**, write a test plan using:
  - **Equivalence partitioning** — divide the input domain into equivalence classes
  - **Boundary value analysis** — test boundary values
  - **Fault-based thinking** — reason about possible faults
- **Design and explain** a simple genetic algorithm for test generation

> [!tip] About Genetic Algorithm in Testing
> The **fitness function** is typically a coverage metric. The process:
> 1. **Initialize** a population (set of random test cases)
> 2. **Evaluate** fitness (coverage achieved)
> 3. **Selection** — choose the best individuals
> 4. **Crossover** — combine two test cases
> 5. **Mutation** — randomly modify part of a test case
> 6. Repeat until desired coverage is achieved or budget is exhausted

---

### 5. Symbolic Execution (Week 9)

**Question types:**
- *(Apply the DPLL algorithm)*
- **Find and solve path conditions** to reach a specific state, or prove that the state is unreachable
- **Create a probabilistic abstraction** — compute the probability of following each path
- **Evaluate the cost** of random testing vs. symbolic execution
- **Propose an optimal concolic strategy**

> [!note] Important Cost Formulas
> - **Random testing:** Cost = 1 per test (cheap but does not guarantee coverage)
> - **Symbolic execution:** Cost = 10n for a path with n edges (expensive but guarantees finding an input)
> - **Concolic strategy:** Combines both — run concrete execution first, negate path conditions at branch points to explore new paths

---

### 6. Software Model Checking (Week 10)

This section has the **most question types** on the exam.

#### 6.1 Kripke Structure & Temporal Properties

**Question types:**
- **Translate** a program into a Kripke structure
- **Translate** a specification into LTL properties
- Given Kripke structure M, **explain** whether an LTL property is satisfied or not

**Common LTL operators:**
- **G p** (Globally): p is always true on every state of the path
- **F p** (Finally/Future): p will be true at least at one state in the future
- **X p** (neXt): p is true at the next state
- **p U q** (Until): p is continuously true until q becomes true
- **GF p**: p occurs infinitely often
- **FG p**: eventually p is always true

> [!warning] Important Transformation Formulas to Remember
> - **!(p && q) ⟺ (!p) || (!q)** — De Morgan
> - **(p => q) ⟺ !p || q** — Implication elimination
> - **(p => q) ⟺ (!q => !p)** — Contrapositive
> - **F p ⟺ ! G (!p)** — Future = not always not
> - **True U p ⟺ F p**
> - **!!F p ⟺ F p**, **!!G p ⟺ G p**

**General approach to check LTL property φ on Kripke structure M:**
1. **Negate** the property: take ¬φ
2. **Check** across all possible paths from initial states whether ¬φ holds on any path
3. If a path ω **exists** that satisfies ¬φ → M **does not** satisfy φ, and ω is a **counterexample**
4. If **no such path exists** → M **satisfies** φ

#### 6.2 CEGAR (Counter-Example Guided Abstraction Refinement)

**CEGAR process for a program:**
1. **Construct an abstraction** (or prove that the proposed abstraction is valid)
2. **Model-check** the property on the abstraction
3. If **no counterexample** → conclude the property is satisfied ✅
4. If **counterexample found** → check for **spuriousness** (false or real)
5. If **not spurious** (real counterexample) → conclude the property is violated ❌
6. If **spurious** → find an **interpolant** (or prove the predicate is an interpolant)
7. **Refine** the abstraction using the interpolant and repeat the process

> [!note] Spurious Counterexample
> A counterexample is **spurious** when it exists in the abstraction but **does not exist** in the original program. This happens because the abstraction is too coarse — it loses important information. The interpolant helps add new predicates to distinguish states that were incorrectly merged.

---

### 7. Theorem Proving — Hoare Logic (Week 11)

**Question types:**
- **Write specifications** as Hoare triples: {P} S {Q}
- **Prove partial correctness** — if the program terminates, the result is correct
  - Must master the **Hoare rules**: assignment, sequence, if-else, while
  - If there is a loop → need to find a **loop invariant** or prove that a predicate is an invariant
- **Prove total correctness** — the program definitely terminates AND the result is correct
  - Only critical when there is a **while loop**
  - **Turing's method:**
    1. Prove the condition is valid on a **finite** set with a **well-founded relation** (in practice: bounded domain of integers)
    2. Find a **decreasing function** (variant function) on the domain of the variable in the while-loop condition

> [!tip] What is a Loop Invariant?
> A predicate **I** is a loop invariant if:
> - **I** is true **before** entering the loop (initialization)
> - If **I** is true and loop condition **B** is true, after executing the loop body, **I** **remains true** (maintenance)
> - When the loop terminates (¬B), **I ∧ ¬B** must **imply the postcondition** (termination)

---

## Sample Exercises — 2020 Exam

### Problem 4: Symbolic Execution

**Problem statement:** Given a CFG with 10 states (state 1 is initial). Variables **x**, **y** are integers in [0, 2³²-1], ignoring integer overflow. Terminal states: 3, 6, 7, 10.

**CFG structure:**

```mermaid
graph TD
    S1((1)) -->|"x == y"| S2((2))
    S1 -->|"x != y"| S5((5))
    S2 -->|"y*y + x + 1 == 0"| S3((3))
    S2 -->|"y*y + x + 1 != 0"| S4((4))
    S5 -->|"x % 10 < 2"| S6((6))
    S5 -->|"x % 10 >= 2"| S7((7))
    S4 -->|"x++"| S8((8))
    S8 -->|"x < 2*y"| S9((9))
    S8 -->|"x >= 2*y"| S10((10))
```

#### (a) Symbolic Execution — Path Conditions & Cost

Goal: find the path condition for **each program path** to a terminal state.

**Path 1→2→3:** PC: (x = y) ∧ (y² + x + 1 = 0)
- Since x, y ≥ 0, we have y² + y + 1 ≥ 1 > 0 → ==unsatisfiable== → State 3 is **unreachable**
- Edges: 2 → Cost: 10 × 2 = 20

**Path 1→2→4→8→9:** PC: (x = y) ∧ (y² + x + 1 ≠ 0) ∧ (x + 1 < 2y)
- Equivalent to: x = y and y² + y + 1 ≠ 0 (always true) and y + 1 < 2y → y > 1
- Example: x = y = 2 → state 4: x = 3, check 3 < 4 ✓
- Edges: 4 → Cost: 10 × 4 = 40

**Path 1→2→4→8→10:** PC: (x = y) ∧ (y² + x + 1 ≠ 0) ∧ (x + 1 ≥ 2y)
- Equivalent to: x = y and y + 1 ≥ 2y → y ≤ 1
- Example: x = y = 0 → state 4: x = 1, check 1 ≥ 0 ✓
- Edges: 4 → Cost: 10 × 4 = 40

**Path 1→5→6:** PC: (x ≠ y) ∧ (x % 10 < 2)
- Example: x = 0, y = 1
- Edges: 2 → Cost: 10 × 2 = 20

**Path 1→5→7:** PC: (x ≠ y) ∧ (x % 10 ≥ 2)
- Example: x = 2, y = 0
- Edges: 2 → Cost: 10 × 2 = 20

**Total symbolic execution cost:** 20 + 40 + 40 + 20 + 20 = **140**

> [!note] State 3 is Unreachable
> Since y² + x + 1 = y² + y + 1 (when x = y) is always ≥ 1 for x, y ≥ 0, state 3 can never be reached. Symbolic execution detects this — random testing does not.

#### (b) Expected Cost of Random Testing

To compute expected cost, we need to determine the **probability** that a random input covers each state.

There are 2³² values for each variable → 2⁶⁴ pairs (x, y).

- **Path 1→5→...** (when x ≠ y): Probability = 1 - 2³²/2⁶⁴ = 1 - 2⁻³² ≈ 1 (almost certain)
  - Among those, x % 10 < 2 occurs with probability ≈ 2/10 = 1/5 → State 6 is easy to cover
  - x % 10 ≥ 2 occurs with probability ≈ 8/10 = 4/5 → State 7 is **very easy** to cover
- **Path 1→2→...** (when x = y): Probability = 2⁻³² → ==extremely low==
  - Expected cost to hit: 2³² (approximately 4 billion tests!)

→ Random testing is **very expensive** to cover states 2, 4, 8, 9, 10 (requires x = y, probability 2⁻³²).

#### (c) Optimal Concolic Strategy

**Concolic idea:** Start with random testing (cheap — cost 1), cover easy states first, then use symbolic execution (expensive — cost 10n) for paths that random testing struggles to reach.

**Optimal strategy:**
1. **First random test:** almost certainly covers path 1→5→6 or 1→5→7 (cost = 1)
   - Negate the branch condition at state 5 to cover the remaining path → symbolic cost = 10 × 2 = 20
   - Or run one more random test (cost = 1) → cover both states 6 and 7
2. States on the x = y branch (states 2, 4, 8, 9, 10) **cannot be efficiently covered by random testing** → use symbolic execution:
   - Negate the condition at state 1 to enter the x = y branch
   - Solve path 1→2→4→8→9 (cost = 40) → covers states 2, 4, 8, 9
   - Solve path 1→2→4→8→10 (cost = 40) → covers state 10

**Total concolic cost:** ≈ 1 + 1 + 40 + 40 = **82** (much better than pure symbolic: 140, and pure random: ~2³²)

> [!tip] Concolic Principle
> Use random testing for states that are **easy to reach** (high probability), use symbolic execution for states that are **hard to reach** (low probability or unreachable). This is the core of concolic testing.

---

### Problem 5: Software Model Checking

**Problem statement:** Given a Kripke structure (Fig. 2) with 5 states, 2 atomic propositions **p** and **q**.

**Kripke structure:**
- **State S0** (initial): !p, !q → transitions to S1 and S3
- **State S1**: p, !q → transitions to S2 and S4
- **State S2** (self-loop): !p, !q → transition to itself
- **State S3**: !p, !q → transitions to S1 and S4
- **State S4** (self-loop): !p, q → transitions to S1 and itself

#### (a) Meaning of the LTL Formulas

- **F p**: "Eventually p" — at some point in the future, p will be true
- **F (q ∧ X p)**: "Eventually, there is a state where q is true AND the immediately following state has p true" — meaning there will be a time when q occurs and at the very next step p occurs
- **¬(p U q)**: "Not p until q" — negation of "p is continuously true until q becomes true for the first time". That is: either q never occurs and p is not always true, or p becomes false before q becomes true
- **(GF p) → (GF q)**: "If p occurs infinitely often, then q also occurs infinitely often" — fairness constraint

#### (b) Checking on the Kripke Structure

**F p**: Does M satisfy this?
- From S0, there is a path S0→S1 (S1 has p) → **Yes**, but we need to check carefully: S0→S3→S4→S4→S4→... → this path **never** reaches p (S4 self-loops forever)
- → **Not satisfied**. Counterexample: ω = S0 → S3 → S4 → S4 → S4 → ... (a path where p is always false)

**F (q ∧ X p)**: Does M satisfy this?
- Need to find a state with q = true where the next state has p = true
- S4 has q, and S4 has a transition to S1 (p = true) → if the path goes through S4→S1, it is satisfied
- But S4 also has a self-loop → path S0→S3→S4→S4→... never satisfies q ∧ X p (because at S4, although q is true, X p requires the next state to be S1, not S4)
- → **Not satisfied** if the path always takes the S4 self-loop. Counterexample: ω = S0 → S3 → S4 → S4 → ...

**¬(p U q)**: Does M satisfy this?
- p U q requires: p is continuously true until q becomes true (and q must eventually occur)
- At S0: p = false → p U q is already false from the start → ¬(p U q) = true
- → **Yes, satisfied** (since initial state S0 does not have p, p U q is false immediately, so its negation is true)

**(GF p) → (GF q)**: Does M satisfy this?
- Equivalent to: ¬(GF p) ∨ (GF q)
- If p does not occur infinitely often → the formula is automatically true
- Path S0→S3→S4→S4→... → p is never true → GF p = false → implication holds
- Path S0→S1→S4→S1→S4→... → p occurs infinitely often (at S1), q also occurs infinitely often (at S4) → true
- Path S0→S1→S2→S2→... → p is only true at S1, then S2 self-loops (p = false) → GF p = false → implication holds
- → **Yes, satisfied** on all paths

---

### Problem 6: Hoare Logic

**Problem statement:** Prove the program computes N! for N ≥ 1:

```
k := 1;
f := 1;
WHILE k < N DO
    k := k + 1;
    f := f * k;
ENDWHILE
```

#### (a) Specification (Precondition and Postcondition)

- **Precondition:** N ≥ 1
- **Postcondition:** f = N!

#### (b) Hoare Triple to Prove

**{N ≥ 1} program {f = N!}**

#### (c) Partial Correctness

**Loop invariant:** I ≡ (f = k! ∧ 1 ≤ k ≤ N)

**Proof:**

**1. Initialization (before the loop):**
After `k := 1; f := 1;`, we have: f = 1 = 1! = k! and k = 1, N ≥ 1 → 1 ≤ k ≤ N ✓
→ **I** holds before entering the loop.

**2. Maintenance (loop body preserves invariant):**
Assume **I** holds and k < N (loop condition):
- f = k! and 1 ≤ k < N
- Execute `k := k + 1;` → k_new = k + 1
- Execute `f := f * k;` → f_new = f × k_new = k! × (k+1) = (k+1)! = k_new!
- Since k < N → k_new = k + 1 ≤ N → 1 ≤ k_new ≤ N ✓
→ **I** still holds after the loop body.

**3. Termination (after the loop):**
When the loop ends: ¬(k < N) → k ≥ N. Combined with **I**: k ≤ N → k = N.
From **I**: f = k! = N! ✓ → Postcondition is satisfied.

> [!tip] Applying Hoare Rules
> - **Assignment rule:** {P[e/x]} x := e {P}
> - **Sequence rule:** If {P} S₁ {Q} and {Q} S₂ {R} then {P} S₁;S₂ {R}
> - **While rule:** {I ∧ B} S {I} → {I} while B do S {I ∧ ¬B}

#### (d) Total Correctness

We need to prove that the loop **definitely terminates**.

**Variant function (decreasing function):** V = N - k

**Proof:**
1. **V belongs to a well-founded set:** Since k ≤ N (from the invariant) and the loop only runs when k < N → V = N - k > 0 in each iteration. Domain: {0, 1, 2, ...} (non-negative integers) — this set is well-founded.
2. **V strictly decreases each iteration:** In the loop body, k increases by 1 → V_new = N - (k+1) = V - 1 < V ✓
3. **V is bounded below:** V ≥ 0 (since k ≤ N)

→ The loop definitely terminates after exactly N - 1 iterations.

Combining partial correctness + termination → **Total correctness** ✅

---

## Summary & Takeaways

- **Secure Coding:** Know how to identify + fix vulnerabilities in real code (C/C++, Java). Checklist: buffer overflow, integer overflow, injection, null deref, resource leak
- **Concurrency:** Race condition (fix with synchronization) and deadlock (fix with lock ordering) are the two most common types
- **Static Analysis:** ==Drawing CFGs is a mandatory skill==. Master data/control dependency, tainted analysis
- **Testing:** Coverage criteria (statement, branch, path, MC/DC), equivalence partitioning, boundary analysis
- **Symbolic Execution:** Path condition, cost analysis, probabilistic abstraction, concolic strategy combining random + symbolic
- **Model Checking:** Kripke structure + LTL properties, general approach (negate → check → counterexample), CEGAR loop
- **Theorem Proving:** Hoare triple, loop invariant (the hardest part!), partial vs total correctness, variant function for termination

> [!warning] Exam Strategy
> 1. Prepare **1 cheatsheet per lecture** — 11 cheatsheets total
> 2. Practice **drawing CFGs** and **writing Hoare triples** by hand
> 3. Master **LTL formulas** and how to negate them
> 4. Understand the cost of symbolic execution vs random testing to propose a concolic strategy
> 5. Don't panic — there are easy and hard questions, grading accounts for difficulty

## Knowledge Links

- [[SSE-Week1]] — Secure Software Engineering Process
- [[SSE-Week2]] — Common Code Vulnerabilities
- [[SSE-Week3]] — Defensive Coding C/C++
- [[SSE-Week4]] — Defensive Coding Java
- [[SSE-Week5]] — Defensive Coding for Concurrency
- [[SSE-Week6]] — Code Review and Static Analysis
- [[SSE-Week7]] — Security Testing: Foundations
- [[SSE-Week8]] — Security Testing: Penetration and Fuzzing
- [[SSE-Week9]] — Security Testing: Symbolic Execution
- [[SSE-Week10]] — Formal Verification: Software Model Checking
- [[SSE-Week11]] — Formal Verification: Theorem Proving

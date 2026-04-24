---

tags:

- secure-software-engineering
- symbolic-execution
- concolic-testing
- SAT-solving
- SMT-solver
- DPLL
- white-box-fuzzing

---

# Symbolic Execution

## Overview

Week 9's lecture introduces **Symbolic Execution** — the most powerful and sophisticated testing technique in the course, standing at the intersection of testing and formal verification. Instead of running programs with _concrete values_ (1, 2, "hello"...), symbolic execution runs with _symbolic variables_ (A, B...) to reason about **all possible inputs simultaneously** along an execution path. The result: if a path leads to an error, the SMT solver automatically generates a **concrete test case** proving that error. The lecture covers the foundations (SAT/SMT/QBF), symbolic execution mechanics, directed symbolic execution, practical limitations, and concolic testing — the optimal hybrid strategy combining random testing and symbolic execution.

---

## Part I: Foundations — Constraint Solving

### Why Do We Need Constraint Solving?

Symbolic execution generates **path conditions** — logical formulas describing the conditions for a program to follow a specific path. To determine whether that path can occur (feasible or infeasible), we need to **automatically solve** these formulas. This is the constraint solving problem.

---

### SAT — Boolean Satisfiability

**SAT problem:** Given a Boolean formula, determine whether there exists an assignment to the Boolean variables that makes the formula true (satisfiable) or not.

> [!example] SAT Formula Example: `(a ∨ b) ∧ (¬a ∨ ¬c)` → **Satisfiable**: assign `a = true, b = true, c = false` → `(T∨T) ∧ (F∨T)` = `T ∧ T` = `T` ✓

**Importance of SAT:**

- One of the most important problems in computer science
- **NP-complete** (Cook-Levin Theorem, 1971) — no known polynomial-time algorithm
- Equivalent to the famous P=NP? problem

**History and Progress:**

- 1960: **DPLL** algorithm (Davis–Putnam–Logemann–Loveland) — complete, backtracking search
- 1971: SAT proven NP-complete
- 1990s: Breakthrough — modern SAT solvers handle **millions of Boolean variables**
- Applications: Circuit verification, AI planning, Rubik's Cube solving...

> [!example] SAT Application: Solving Rubik's Cube Encode 6 colors using 3 Boolean variables; 6 variables for each small cell; define functions T(X,Y) representing moves → the problem becomes: `Init(X0) && T(X0,X1) && T(X1,X2) && ... && T(X17,X18) && Goal(X18)` SAT solver finds a satisfying assignment → sequence of moves to solve the Rubik's Cube!

#### DPLL Algorithm

DPLL is a backtracking-based algorithm for solving SAT, using two main techniques:

**Unit Propagation:** If a clause has only one unassigned literal, that literal **must be true** for the clause to be satisfied.

**Pure Literal Elimination:** If a variable appears with only one polarity (only positive or only negative) across all clauses, assign it the value that makes those literals true → remove all clauses containing it.

> [!example] DPLL: Meeting Scheduling **Problem:** Find a meeting day (Mon–Fri) satisfying:
> 
> - John: only W, Th, or F → `{W ∨ Th ∨ F}`
> - Catherine: not W → `{¬W}`
> - Anne: not M → `{¬M}`
> - Peter: not T, not F → `{¬T}`, `{¬F}`
> 
> **DPLL trace:**
> 
> 1. Unit `{¬W}` → W = false → filter W from clauses → remaining `{Th,F}, {¬M}, {¬T}, {¬F}, {M,T,Th,F}`
> 2. Unit `{¬M}` → M = false → remaining `{Th,F}, {¬T}, {¬F}, {T,Th,F}`
> 3. Unit `{¬T}` → T = false → remaining `{Th,F}, {¬F}, {Th,F}`
> 4. Unit `{¬F}` → F = false → remaining `{Th}, {Th}`
> 5. Unit `{Th}` → Th = true → all clauses satisfied → **SAT**
> 
> **Result:** The meeting takes place on **Thursday**.

---

### QBF — Quantified Boolean Formula

**QBF** extends SAT by adding **quantifiers** (∀ and ∃):

- **SAT:** Does there exist b1, b2, b3 such that the formula without quantifiers is satisfiable?
- **QBF:** Formula has both `∀` and `∃` — e.g., `∀p ∀q ∃r (p∨q∨r) ∧ (¬p∨¬q∨¬r)`

**Intuitive application of QBF:** _"Does there exist a strategy such that I win against all possible moves of the opponent?"_ — this is exactly game verification, model checking.

---

### SMT — Satisfiability Modulo Theories

**SMT** is an extension of SAT with **mathematical theories**:

- Integer arithmetic
- Real numbers
- Data structures (lists, arrays)
- Bit vectors, strings...

**Z3** is the most popular SMT solver (Microsoft Research), used in most symbolic execution tools.

> [!example] SMT Example (Difference Logic) **Question:** Does there exist an assignment for integers x and y such that `x-y < 20` AND `x-y > 4`? → **SAT**: x = 10, y = 0 → x-y = 10, satisfies both conditions.
> 
> **Linear Arithmetic:** Do there exist integers x, y, z such that `3x+2y >= 5z` AND `5z = 2x`? → Requires an SMT solver with linear arithmetic theory to solve.

---

## Part II: Symbolic Execution — Mechanics

### Key Idea

> **"Rather than executing a program with concrete input values, execute it with symbolic variables representing the inputs. Check automatically whether there are corresponding concrete input values that make the program fail."**

**Why is symbolic execution powerful?**

- **No false positives**: When a bug is found, it always produces a **concrete test case** proving the bug is real
- Automatic — no need for testers to manually devise test cases
- But **cannot prove absence of errors** (unless all paths are explored)

### Three Core Concepts

|Concept|Definition|
|---|---|
|**Symbolic State**|Mapping from each program variable → symbolic expression (expression in terms of symbolic inputs)|
|**Path Condition (PC)**|Logical formula over symbolic inputs, encoding all branch decisions made along the path being explored|
|**Execution Tree**|Tree representing all possible paths — some are **feasible** (SAT), some are **infeasible** (UNSAT)|

### Step-by-step Example: Buggy Swap Function

```python
def f(x, y):
    if (x > y):       # Branch: x > y ?
        x = x + y     # L3
        y = x - y     # L4
        x = x - y     # L5
    if (x - y > 0):   # Branch: x - y > 0?
        assert false  # L7: BUG TARGET
    return (x, y)
```

**Initial Symbolic State:** `x ↦ A, y ↦ B` (A, B are symbolic variables)

**Execution Tree:**

```
            [x↦A, y↦B]
           /            \
       A > B            A ≤ B
          ↓                ↓
   x ↦ A+B, y ↦ B    [x↦A, y↦B]
          ↓                ↓
   x ↦ A+B, y ↦ A    FEASIBLE (PC: A ≤ B)
          ↓
    x ↦ B, y ↦ A
       /         \
   B-A > 0      B-A ≤ 0
      ↓              ↓
  UNFEASIBLE    FEASIBLE
  (because PC: A>B  (PC: A>B ∧ B-A≤0)
   ∧ B-A>0
   unsatisfiable)
```

**Trace for branch `A > B`:**

|Line|Variables|Symbolic State|Path Condition|
|---|---|---|---|
|Entry|x,y|`x↦A, y↦B`|`true`|
|L2: `x>y` true|—|—|`A > B`|
|L3: `x=x+y`|x|`x↦A+B, y↦B`|`A > B`|
|L4: `y=x-y`|y|`x↦A+B, y↦(A+B)-B=A`|`A > B`|
|L5: `x=x-y`|x|`x↦(A+B)-A=B, y↦A`|`A > B`|
|L6: `x-y>0`?|—|`x-y = B-A`|—|
|True branch|—|—|`A > B ∧ B-A > 0`|

**Checking feasibility of the branch reaching `assert false`:**

Path condition: `A > B ∧ B - A > 0` → SMT solver: `A > B` and `B > A` **contradictory** → **UNSATISFIABLE** → **infeasible path** → the error cannot occur!

**Branch `A ≤ B`:** Path condition `A ≤ B` → feasible.

---

### From Path Condition to Constraint

To check whether the path leading to the bug (`assert false` at line 7) is feasible, we need to solve:

```
x1 > y1 &&
x2=x1 && y2=y1 && x3=x2+y2 &&
x4=x3 && y3=y2 && y4=x4-y3 &&
x5=x4 && y5=y4 && x6=x5-y5 &&
x7=x6 && y6=y5 && x7-y6>0
```

SMT solver concludes: **UNSATISFIABLE** → the error cannot occur on this path → this is a **proof of correctness** for this path!

---

## Part III: Directed Symbolic Execution

### Purpose

Instead of exploring the entire execution tree (expensive), **Directed Symbolic Execution** focuses on specific **target states** (e.g., assertion points, error states).

### Algorithm

```
Determine set P of all paths which lead to a testing target;
For each path w in P:
    Construct path condition Con for w;
    Check whether Con is SAT using SMT solver;
    if SAT:
        Construct concrete test case from SMT output;
        Report error with test case;
```

> [!note] Two Sides of the Problem
> 
> - **Targets must NEVER be reached** (bug finding): if path condition is SAT → found concrete input causing the error
> - **Targets MUST be reached** (completeness checking, e.g., no starvation): if path condition is UNSAT → target cannot be reached → potential bug

### Example: Directed Symbolic Execution on SAT Solver

```
Program: Check whether assert(x+y+z != 3) can be violated?
Symbolic inputs: a → α, b → β, c → γ
Initial state: x=0, y=0, z=0
```

Exploring 4 paths, only Path 4 (`¬α ∧ β ∧ γ`) gives `x=0, y=1, z=2` → sum = 3 → **SAT** → concrete test case: `a=false, b=true, c=true`.

---

## Part IV: Practical Limitations

### Problem 1: Path Explosion

**Each branch doubles the number of paths:**

```java
if (input() == true) { x += 1; }  // 2 paths
if (input() == true) { x += 2; }  // 4 paths
if (input() == true) { x += 4; }  // 8 paths
// assert(x <= 7);
```

With `n` independent branches → **2^n paths**. In practice, 1000 branches = 2^1000 paths — impossible to enumerate completely.

**Loops are even worse:**

```java
int x = input();
while (x > 0) { x++; }
assert(x < Integer.MAX_VALUE);
```

Each iteration creates a new path → **infinite paths**. Practical solution: limit the number of iterations, or use loop invariants.

### Problem 2: Incompleteness — SMT Solvers Are Not "Magic"

Current SMT solvers support: linear integer arithmetic, bit vectors, strings... but **do not scale for every theory**. For example:

```java
public static void func(int x, int y, int z) {
    if (5*x^6 + 7*x^4 == 78*y^2*x + z) {
        assert(false); // Can this be violated?
    }
}
```

This is **non-linear polynomial arithmetic** — current SMT solvers struggle to solve efficiently → symbolic execution is limited.

### Problems 3-5: Other Challenges

|Problem|Description|
|---|---|
|**Heap modelling**|Symbolic data structures (linked lists, trees) with dynamic pointers — very complex|
|**Environment modelling**|Native/system/library calls (e.g., `malloc`, file I/O) — difficult to symbolize|
|**Loops/Recursion**|Infinite execution trees — must use heuristics to bound|

---

## Part V: Concolic Testing — The Optimal Combination

### Motivation: Strengths and Weaknesses of Each Technique

||Random Testing|Symbolic Execution|
|---|---|---|
|**Strengths**|Covers **high-probability paths** at low cost|Covers **low-probability paths** (regardless of probability)|
|**Weaknesses**|Misses **low-probability paths** (e.g., `x == 19973`)|**High** cost (SMT solving); does not scale with path explosion|

> [!example] Problems Where Each Technique Fails **Random testing fails:** `if (x == 19973) { assert(false); }` — probability of hitting = 1/2^32 ≈ 0
> 
> **Symbolic execution fails:** `if (5x^6 + 7x^4 == 78y^2x + z) { assert(false); }` — SMT solver cannot solve this

### Concolic Testing = Concrete + Symbolic

> **"Concolic testing = concrete testing (fuzzing) + symbolic testing"** — Developed in 2004/2005

**Practical Tools:**

- **Microsoft SAGE** — applied **daily** at Microsoft
- **KLEE** — open-source, widely used in research

### DART Algorithm — Concolic Mechanics

```
Start with one concrete test case;
Repeat:
    Execute test case, observe path taken;
    Backtrack to LAST branching point with uncovered branch;
    Solve path condition for UNCOVERED branch → new test case;
Until all nodes are covered;
```

**DART trace example:**

```
CFG has 8 nodes: 1,2,3,4,5,6,7,8
Branch conditions: x==y, (x*x)%10==9, x*y+3y-5x==15, (x%2!=1)&&(y%2!=1)
```

1. **Random test** `x=0, y=100` → visits nodes `{1,3,5,8}` (skips `x==y` and equality)
2. **Symbolic execution** on path `1,3,5,6`: solve `(x≠y) ∧ ((x²)%10≠9) ∧ (xy+3y-5x=15)` → `x=0, y=5`
3. **Concrete run** `x=0, y=5` → visits `{1,3,5,6,7,8}`
4. Continue for remaining nodes...

### Optimal Strategy — When to Use What?

**Cost model:**

- Random testing 1 test case: **cost = 1**
- Symbolic execution for path with n edges: **cost = 10n**

**Decision rule:** Compare `1/p` (expected random cost) with `10n` (symbolic cost):

|Branch Type|Probability `p`|Expected Random Cost|Decision|
|---|---|---|---|
|**Inequality** (`x > 0`, `x != y`)|≈ 0.5|`1/p ≈ 2`|**Random testing** (cheaper)|
|**Strict equality** (`x == 12345`)|≈ 1/2^32|`1/p ≈ 4×10^9`|**Symbolic execution**|
|**Non-linear** (`hash(x) == y`)|≈ 1/2^32|`1/p ≈ 4×10^9`|**Concolic** (substitute concrete value)|

> [!example] Optimal Strategy Calculation Assume random cost = 1, symbolic cost for path with n edges = 10n.
> 
> **Strategy 1 (always random):** Edge `<1,2>`: p=1/2^32 → cost ≈ 4×10^9. Edge `<1,3,5,6,7>`: p≈0 → ∞.
> 
> **Strategy 2 (always symbolic):** Symbolic `<1,2,3,4>`: 10×3=30. Symbolic `<1,3,5,6,7,8>`: 10×5=50. **Total = 80**
> 
> **Optimal Strategy (hybrid):** Symbolic for `<1,2>`: 10×1=10. Symbolic for `<1,3,5,6,7>`: 10×4=40. Random for the rest: ≈5. **Total ≈ 55** — lower than strategy 2!

### Control-Flow Directed Strategy — Practical Heuristic

When the probability of each branch is unknown, use the CFG to **guide** symbolic execution:

1. Assign **weight 1** to each branching edge, weight 0 to other edges
2. BFS to compute **minimum distance** from each branch to targets
3. Prioritize applying symbolic execution to the branch with the **shortest distance** to the target

---

## Part VI: History and Tools

### History of Symbolic Execution

- **1976:** Lori A. Clarke — "A system to generate test data and symbolically execute programs" (IEEE TSE)
- **1976:** James King — "Symbolic execution and program testing"
- **1980s–2000s:** Received little attention — constraint solvers were too weak
- **2004/2005:** Rebirth — DART, CUTE, EXE were developed
- **From 2005 to present:** Popularized thanks to:
    - Dramatic improvements in SAT/SMT solvers
    - Heuristics to control path explosion
    - Heap and environment modeling techniques

### Practical Tools

|Tool|Organization|Characteristics|
|---|---|---|
|**Microsoft SAGE**|Microsoft|Applied daily, white-box fuzzing|
|**KLEE**|Stanford/LLVM|Open-source, LLVM bitcode|
|**Z3**|Microsoft Research|SMT solver, most widely used|
|**angr**|UCSB|Binary analysis framework|

---

## Comparison: Static Analysis vs Testing vs Symbolic Execution

||Static Analysis|Random Testing|Symbolic Execution|
|---|---|---|---|
|**Runs the program?**|No|Yes|Yes (with symbolic values)|
|**False positives**|Yes (with sound analysis)|No|No|
|**False negatives**|Yes (with approximate analysis)|Yes|Yes (incomplete if not all paths explored)|
|**Prove absence**|Possible (if sound)|No|Possible (if all paths explored)|
|**Concrete test case**|No|Yes|Yes (when a bug is found)|
|**Scales to large programs**|Medium|Good|Poor (path explosion)|

---

## Exercises from Slides

### Exercise 1: Applying DPLL

**Problem:** Apply DPLL to the meeting scheduling formula.

> [!tip] Solution Process (1) Encode constraints as CNF clauses; (2) Repeat unit propagation — find unit clause, assign value, remove satisfied clauses, remove opposite literals; (3) Terminate when clauses are empty (SAT) or an empty clause exists (UNSAT).

### Exercise 2: Directed Symbolic Execution

**Problem:** Apply directed symbolic execution to find an input violating `assert(x+y+z != 3)`.

> [!tip] Solution Process (1) Assign symbolic inputs: `a→α, b→β, c→γ`; (2) Enumerate all paths with path conditions; (3) For each path, solve `PC ∧ (x+y+z=3)` using SMT; (4) Path yielding SAT → report error with concrete test case.

### Exercise 3: Optimal Concolic Strategy

**Problem:** With random cost=1, symbolic cost for path with n edges = 10n, find the optimal strategy.

> [!tip] Solution Process (1) Label each edge with its probability; (2) Compute expected random cost = 1/p for each path; (3) Compute symbolic cost = 10n; (4) Compare the two costs, choose min for each path; (5) Compute total expected cost of the strategy.

---

## Summary & Takeaways

- **SAT** is the fundamental NP-complete problem. **DPLL** solves it via backtracking + unit propagation. **SMT** extends SAT with mathematical theories (arithmetic, arrays...). **Z3** is the most popular solver.
- **Symbolic Execution:** Replaces concrete values with symbolic variables. Tracks (symbolic state, path condition) along execution. Uses SMT solver to check feasibility.
- **No false positives** — every reported bug comes with a concrete test case. But **does not prove absence of bugs** unless all paths are explored.
- **Path explosion** is the biggest challenge: number of paths is **2^n** with n branches. Loops create **infinite** paths.
- **SMT solver limitations:** Non-linear arithmetic, complex theories are hard to solve → **incompleteness**.
- ==**Concolic testing = random + symbolic** — uses random for high-probability paths (cheap), symbolic for low-probability paths (precise). Optimal: use `1/p vs 10n` to decide.==
- **DART algorithm:** Run concrete → backtrack → solve path condition for uncovered branch → repeat.
- Symbolic execution was popularized from 2005 thanks to advances in SMT solvers and Microsoft SAGE's daily application.

## Knowledge Links

- [[Security Testing Foundations]]
- [[Security Testing Penetration and Fuzzing]]
- [[Code Review and Static Analysis]]
- [[SAT Solving and DPLL Algorithm]]
- [[SMT Solver Z3]]
- [[Software Model Checking — CEGAR]]
- [[Formal Verification — Hoare Logic]]
- [[AFL and White-box Fuzzing]]
- [[Path Coverage Criterion]]
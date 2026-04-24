---

tags:

- secure-software-engineering
- formal-verification
- model-checking
- Kripke-structure
- LTL
- temporal-logic
- CEGAR
- abstraction

---

# Formal Verification — Software Model Checking

## Overview

Week 10's lecture transitions to **Formal Verification** — a method that uses mathematics to **prove** the correctness of programs, instead of just testing specific inputs. Software Model Checking approaches the problem by: (1) **Modeling** the program as a Kripke Structure — a finite state graph; (2) **Expressing the property** to verify using Temporal Logic (LTL/CTL); (3) **Automatically checking** whether the model satisfies the property. The biggest challenge is **state space explosion** — the number of states grows exponentially. CEGAR (CounterExample Guided Abstraction Refinement) is the breakthrough technique that solves this problem, combining abstraction and symbolic execution to make model checking practical in industry.

---

## Part I: Formal Verification — The Big Picture

### What is Formal Verification?

Formal verification is a group of techniques that use **mathematics and logic** to prove or disprove the correctness of a system with respect to a formal specification.

**Three main techniques (in this course):**

|Technique|Week|Method|
|---|---|---|
|**Software Model Checking**|10|Enumerate states, check temporal properties|
|**Theorem Proving**|11|Hoare Logic, pre/postcondition|
|**Symbolic Execution**|9|Execute with symbolic values (especially when exploring all paths)|

### Model Checking vs Testing — The Core Difference

||Testing|Model Checking|
|---|---|---|
|**Inputs**|A few specific concrete inputs|**All** possible states|
|**Result**|"No bugs found with the tested inputs"|**Proves** property holds or provides a counterexample|
|**Counterexample**|Failing test case|Concrete path violating the property|
|**Limitation**|False negatives|State explosion|

---

## Part II: Kripke Structure — Modeling the Program

### Definition

In software model checking, a program is viewed as a **Kripke Structure** — a mathematical model describing the possible states and transitions of a system.

> **Kripke Structure** is a tuple `(S, R, L, I)` where:
> 
> - `S`: a finite set of **states**
> - `R ⊆ S × S`: a **transition** relation between states (each state must have at least one successor)
> - `I ⊆ S`: the set of **initial states** (must be non-empty)
> - `L: S → 2^AP`: a **labeling** function — assigns to each state the set of atomic propositions that hold at that state

### From Program to Kripke Structure

```
Program:                 Kripke Structure:
L0: x = 0;               States S = {(L0,x=?), (L1,x=0), (L2,x=0..n-1), ...}
L1: while (x < n) {      Transitions R: following the program's control flow
L2:   x++;               Labels L: atomic propositions true at each state
L3: }                    Initial state I: {state at L0, before execution}
L4: if (x < 0) {
L5:   error();
L6: }
```

> [!warning] State explosion even from a simple example The program above with a 32-bit int variable `x` already has **2^32 × number of locations** states. This is why abstraction is needed — it's impossible to enumerate all concrete states.

### Execution Paths in Kripke Structure

A **path** in a Kripke Structure is an infinite sequence of states `s0, s1, s2, ...` such that:

- `s0 ∈ I` (starts from an initial state)
- `(si, si+1) ∈ R` for all i ≥ 0 (each step is a valid transition)

Model checking examines **all paths** — this is what distinguishes it from testing.

---

## Part III: Temporal Logic — Expressing Properties

### Why Do We Need Temporal Logic?

We need a **succinct and precise** language to express properties related to the **temporal ordering** of events in a program. Standard propositional logic is insufficient because it cannot express "what happens next", "what will eventually happen"...

> **History:** Amir Pnueli received the **Turing Award in 1996** for introducing temporal logic into computer science.

### Linear Temporal Logic (LTL)

LTL views each program execution as an **infinite sequence of states** (linear trace). LTL reasons about complete traces.

**LTL Syntax:**

|Operator|Symbol|Meaning|
|---|---|---|
|**Next**|`X p`|`p` holds at the next step|
|**Eventually**|`F p`|`p` holds **at some point** in the future|
|**Always**|`G p`|`p` holds **at every point** from now on|
|**Until**|`p U q`|`p` holds **until** `q` becomes true|
|**Negation**|`¬p`|Negation of `p`|
|**Conjunction**|`p ∧ q`|Both `p` and `q` hold|
|**Disjunction**|`p ∨ q`|Either `p` or `q` holds|

> **A property holds in a model** if it is true on **every path** starting from the initial state.

### Important LTL Properties in Security

**Safety properties** — "bad things never happen":

```
G ¬error                  // An error never occurs
G ¬(freed ∧ use_after)    // A freed pointer is never used
G (request → G ¬grant)    // If request, never grant (nonsense — example of G)
```

**Liveness properties** — "good things eventually happen":

```
GF progress               // Progress always eventually occurs (no starvation)
F goal                    // The goal is eventually reached
```

**Combined properties:**

```
G (request → F grant)     // Every request is eventually granted (no starvation)
p U q                     // p holds until q becomes true
```

### Useful LTL Formulas to Remember

```
!(p && q)  ≡  (!p) || (!q)          (De Morgan)
(p => q)   ≡  !p || q               (Implication)
(p => q)   ≡  (!q => !p)            (Contrapositive)
F p        ≡  !G(!p)                (Eventually = not Always not)
True U p   ≡  F p                   (Until with True = Eventually)
!!F p      ≡  F p                   (Double negation)
!!G p      ≡  G p
!(G p)     ≡  F (!p)                (Negate G p)
!(F p)     ≡  G (!p)                (Negate F p)
!(G F p)   ≡  F G (!p)              (Negate GF p)
```

### Computation Tree Logic (CTL) — Out of Scope

CTL is a **branching-time logic** — instead of reasoning about linear traces, it reasons about the **tree of all computations**. CTL has both universal (A: all paths) and existential (E: there exists a path) quantifiers:

- `AG p`: On all paths, p always holds
- `EF p`: There exists a path where p eventually holds
- `AF p`: On all paths, p eventually holds
- `EG p`: There exists a path where p always holds

> CTL is marked as **out of scope** in the slides, but it's good to know it exists.

---

## Part IV: LTL Model Checking — The Algorithm

### General Approach

**Approach via negation:** To check whether `M ⊨ φ` (model M satisfies property φ):

1. **Negate the property**: Compute `¬φ`
2. **Find a path satisfying `¬φ`**: If found → counterexample, M does **not** satisfy φ
3. **If none found**: M satisfies φ

### Verifying `G p` (Always p)

**Meaning:** `p` holds at **every** state on every path.

**Negation:** `¬(G p) = F(¬p)` — there exists a state that does not satisfy `p`.

**Counterexample:** A **finite path** from the initial state ending at a state that does not satisfy `p`.

**Algorithm:** BFS/DFS through all states, checking whether any state is labeled with `¬p`.

> [!example] Verifying `G ¬(freed ∧ use_after_free)` Negate: `F(freed ∧ use_after_free)` — find a path reaching a state where both `freed=true` and the pointer is used. Algorithm: BFS to find any state with both labels. If found → counterexample (path to that state). If not found → property holds.

### Verifying `GF p` (Always Eventually p — no starvation)

**Meaning:** On every path, `p` occurs **infinitely often**. Used to verify **no starvation**, **liveness**.

**Negation:** `¬(GF p) = FG(¬p)` — there exists a path that eventually enters a loop where `p` is never true.

**Counterexample:** A path leading to a **loop** in which `p` is not labeled at **any state** in the loop.

**Algorithm:** Use **Nested DFS** to find a strongly connected component (SCC) where no state satisfies `p`.

### Verifying `F p` (Eventually p)

**Negation:** `¬(F p) = G(¬p)` — `p` never occurs.

**Counterexample:** A path (possibly an infinite loop) in which `p` is never true.

### General Verification Procedure

```
1. Negate property: ¬φ
2. Check over all paths from initial states whether ¬φ is true
3. If at least one path satisfies ¬φ → counterexample found, M ⊭ φ
4. Otherwise → M ⊨ φ
```

---

## Part V: State Space Explosion — The Biggest Challenge

### The Core Problem

> **"The state space explosion problem is arguably the biggest and only challenge of software model checking."**

For a program with:

- `n` variables each of type int 32-bit → `2^(32n)` states
- `k` threads each with `m` states → `m^k` interleaved states
- Unbounded loops → infinite states

**Even simple programs** have billions of states — it's impossible to enumerate all of them.

### Solution: Abstraction

> **Abstraction:** The process of **simplifying a system** by removing details that are irrelevant to the property being analyzed.

Goal: Create an **abstract model** much smaller than the concrete model, but still sufficient to verify the property of interest.

### Abstraction Techniques

**1. Predicate-based Abstraction:** Identify predicates (boolean expressions) over state variables relevant to the property. Map each concrete state → set of predicates that hold at that state.

**2. Bisimulation:** Merge states with **equivalent behavior** with respect to the property of interest.

**3. Partial Order Reduction:** Eliminate redundant transitions by exploiting the structure of the state space.

**4. Symbolic Abstraction:** Use symbolic representations instead of enumerating concrete states.

> [!warning] Abstraction can lose properties These abstraction techniques can verify some properties efficiently, but **not all properties are preserved**. The right technique must be chosen for the right type of property.

---

## Part VI: CEGAR — The Breakthrough Technique

### What is CEGAR?

> **CEGAR = CounterExample Guided Abstraction Refinement** — The technique that **made software model checking practical** in industry. — Implemented in the **SLAM project** at Microsoft (verifying Windows device drivers).

### The CEGAR Loop

```
┌─────────────────────────────────┐
│   Construct initial abstraction  │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│   Model-check the abstraction   │◄──────────────┐
└──────────────┬──────────────────┘               │
               ↓                                  │
    ┌──────────┴──────────┐                       │
    │ Counterexample found?│                       │
    └──────────┬──────────┘                       │
    YES        │          NO                       │
    ↓          ↓                                   │
┌───────┐  ┌────────────────────────┐              │
│ Check │  │ Report "system verified"│              │
│ spur- │  └────────────────────────┘              │
│ ious? │                                          │
└───┬───┘                                          │
    │                                              │
    ├── NOT spurious ──→ Report real counterexample│
    │                                              │
    └── IS spurious ──→ Refine abstraction ────────┘
```

### Step 1: Initialize the Initial Abstraction

**High-level abstraction (Bisimulation):** Merge two states only if:

- They are at the same control location (same program counter)
- They have the same truth value for **all atomic propositions in the property**

**Low-level (Predicate Abstraction):** Use predicate abstraction with an initial set of predicates containing only the atomic propositions in the property.

> [!example] Initializing abstraction for a double-free property
> 
> ```c
> // Program:
> 1. do {
> 2.   free(p);
> 3.   old=new;
> 4.   if (new < n) {
> 5.     p = malloc(...);
> 6.     new++;
> 7.   }
> 8. } while (new != old)
> 
> // Property: G !(pc=2 && freed=true)
> // Atomic propositions: {pc=2, freed}
> // Predicate abstraction: Abstract state = (pc, freed) — ignore specific values of new, old, n
> ```
> 
> Initial states: `freed = false; pc = 1`

### Step 2: Model-check on the Abstraction

With the abstract model (much smaller), run the LTL model checker. Results can be:

- **No counterexample found** → Property verified! (Sound because abstraction is an overapproximation)
- **Counterexample found** → Could be a real bug, or could be **spurious** (false positive due to overly coarse abstraction)

### Step 3: Check Spuriousness

When a counterexample (a path in the abstract model) is found, we need to check whether that path is **feasible** in the concrete program.

**How to check:** Use **Symbolic Execution** on the counterexample's path!

> [!example] Spuriousness Checking — Double-free example **Abstract counterexample path:** `1f, 2f, 3t, 4t, 8t, 2t` (Note: `1f` = at node 1, take the false branch; `4t` = at node 4, take the true branch; `2t` = loop back to node 2, sees freed=true → property violation?)
> 
> **Apply symbolic execution** on the concrete path:
> 
> ```
> freed = false &&          // Before the first free
> freed1 = true &&          // After the first free (line 2)
> old1 = new1 &&            // line 3: old = new
> new2 = new1 && new2 >= n && // line 4: condition is false → don't enter if
> new3 = new2 && old2 = old1 && new3 != old2  // line 8: while condition
> ```
> 
> **Question:** Can `old1 = new1` AND `new3 != old2` (i.e., `new != old`) be satisfied simultaneously?
> 
> Since `new` doesn't increase (didn't enter if), `new3 = new2 = new1`. And `old2 = old1 = new1`. → `new3 = new1 = old1 = old2` → `new3 = old2` → **contradiction** with `new3 != old2`!
> 
> **Conclusion: Path is NOT feasible → Counterexample is SPURIOUS!**

### Step 4: Abstraction Refinement

If the counterexample is spurious, the abstraction is **too coarse** — important information was discarded.

**We need to find a predicate** that captures the lost information.

**Technique: Interpolation**

Given a spurious counterexample whose path condition is unsatisfiable: `A ∧ B = UNSAT`, split into:

- **A** = the first part of the path condition: `freed=false && freed1=true && old1=new`
- **B** = the remaining part: `new >= n && new != old1`

**Interpolant** is a formula `I` such that:

1. `A ⊨ I` (A implies I)
2. `I ∧ B = UNSAT` (I contradicts B)
3. `I` only uses variables common to A and B

In the example: Interpolant = `old1 = new`

**Meaning:** The predicate `old = new` is precisely the important information that the abstraction overlooked. Add it to the abstraction to refine it.

### Step 5: Re-abstraction with the New Predicate

```c
// Original program:                    // After adding predicate "oEn" (old Equals New):
1. do {                                 freed = false; oEn = *;
2.   free(p);                           1. do {
3.   old=new;                           2.   freed = true;
4.   if (new < n) {                     3.   oEn = true;         // old = new after L3
5.     p = malloc(...);                 4.   if (*) {            // Abstracted condition
6.     new++;                           5.     freed = false;
7.   }                                  6.     if(oEn) {oEn=false} else {oEn=*;}
8. } while (new != old)                 7.   }
                                        8. } while (!oEn)        // Added old==new info
```

With this new abstraction, the model checker can distinguish spurious paths from real ones → no more spurious counterexamples.

---

## Part VII: Connection with Symbolic Execution (Week 9)

There is a deep connection between Week 9 and Week 10:

**Spuriousness Checking in CEGAR uses the Symbolic Execution technique!**

When the model checker finds a counterexample path on the abstract model, CEGAR uses symbolic execution to check the feasibility of that path on the concrete program — this is exactly the **directed symbolic execution** learned in Week 9.

If the path is infeasible (UNSAT) → spurious. The interpolant is extracted from the UNSAT proof → used as a new predicate for refinement.

---

## Part VIII: Pros/Cons of Software Model Checking

|Advantages|Disadvantages|
|---|---|
|**Sound:** If no counterexample is found → **guarantees** the property holds|**State space explosion:** Number of states grows exponentially|
|**Concrete counterexample:** When it fails, provides the exact violating path|**Only for finite-state systems:** Needs abstraction for real-world programs|
|**Fully automated** with model checker tools|**Abstraction can create false positives** (spurious counterexamples)|
|Verifies complex **temporal properties** (liveness, safety)|**Hard to apply** to systems with complex data (strings, arrays, pointers)|
|Proven success in **hardware verification** and **protocol verification**|Not yet fully scalable for large software|

---

## Summary & Takeaways

- **Kripke Structure** `(S, R, L, I)` is the way to model a program: states, transitions, labels (atomic propositions), initial states. Every state must have at least one successor.
- **LTL operators:** `G` (always), `F` (eventually), `X` (next), `U` (until). A property holds if it is true on every path from the initial state.
- **Verification by negation:** Negate the property → find a path satisfying the negation → if found = counterexample; if not = verified.
    - `G p`: counterexample is a finite path to a state satisfying `¬p`
    - `GF p`: counterexample is a path leading to a loop where no state satisfies `p`
- **State explosion** is the biggest challenge. Solution: abstraction — simplify the model by removing information irrelevant to the property.
- ==**CEGAR loop:** (1) Abstract → (2) Model-check → (3) If counterexample: check spuriousness using symbolic execution → (4) If spurious: use interpolation to find a new predicate → (5) Refine abstraction → go back to (2).==
- **Interpolant** is an intermediate formula derived from the UNSAT proof of a spurious counterexample — it captures precisely the information that the abstraction overlooked.
- **SLAM** (Microsoft) implements CEGAR to verify Windows device drivers — a real-world industrial application.

## Knowledge Links

- [[Symbolic Execution — Week 9]]
- [[Theorem Proving and Hoare Logic — Week 11]]
- [[SAT Solving and DPLL — Week 9]]
- [[Abstract Interpretation — Week 6]]
- [[Static Analysis — Week 6]]
- [[Race Conditions and Concurrency — Week 5]]
- [[LTL Model Checking Tools — SPIN, NuSMV]]
- [[SLAM Project Microsoft]]
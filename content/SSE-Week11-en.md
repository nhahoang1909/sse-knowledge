---

tags:

- secure-software-engineering
- formal-verification
- theorem-proving
- hoare-logic
- weakest-precondition
- loop-invariant
- total-correctness

---

# Formal Verification — Theorem Proving and Hoare Logic

## Overview

Week 11's lecture is the final part of Formal Verification, continuing from Model Checking (week 10). While Model Checking automatically traverses a finite state space, **Theorem Proving** proves program correctness by reasoning with **mathematical logic** about code — no need to run the program, no need to enumerate states. The core is **Hoare Logic** (Floyd–Hoare Logic, 1969): a formal reasoning system with rules for each type of statement (assignment, sequence, if-else, while). This leads to two core calculi: **Weakest Precondition (wp)** — backward analysis, and **Strongest Postcondition (sp)** — forward analysis. The hardest part is **Loop Invariant** — the only part requiring "human intelligence" in the entire process.

---

## Part I: Foundations — Functional Correctness

### Specification: Pre and Postcondition

To prove a program is correct, we need a **specification** in the form of:

- **Precondition (pre):** The condition that must hold **before** the program runs — describes the set of valid inputs.
- **Postcondition (post):** The condition that must hold **after** the program terminates (if it terminates) — describes the expected result.

> [!example] Example specification for `sumUp()`
> 
> ```java
> // Precondition:
> {array != null && length > 0 && array.length == length}
> 
> float sumUp(float[] array, int length) {
>     float result = 0.0;
>     int i = 0;
>     while (i < length) {
>         result += array[i];
>         i++;
>     }
>     return result;
> }
> 
> // Postcondition:
> {result == sum(array[j] for all j in 0..length-1)}
> ```
> 
> If `length != array.length`, the postcondition is meaningless — that's why the precondition must capture this condition.

### Two Types of Correctness

||Partial Correctness|Total Correctness|
|---|---|---|
|**Definition**|If the precondition holds and the program **terminates**, then the postcondition holds|If the precondition holds, the program **definitely terminates** AND the postcondition holds|
|**Notation**|`{pre} P {post}` (partial)|`[pre] P [post]` (total)|
|**Loop**|No need to prove termination|Must prove termination|
|**Proof difficulty**|Easier — only need inv|Harder — also need ranking function|

> **Remember:** Partial correctness = "if terminates, then correct." Total correctness = "terminates AND correct."

---

## Part II: Hoare Triple

### Definition

**Hoare Triple** `{pre} P {post}` is a concise notation for the specification:

> _"If precondition `pre` holds before executing program `P`, and `P` terminates, then `post` will hold after `P` terminates."_

**Hoare Logic** (Tony Hoare, 1969) provides a **set of formal rules** for reasoning about the correctness of Hoare Triples. Also known as Floyd–Hoare Logic.

### Examples of Valid Hoare Triples

```
{true}   x = 5;   {x == 5}      ← Always true, post is very tight
{true}   x = 5;   {x > 0}       ← Valid, post is looser
{x == y} x = x+3; {x == y+3}    ← Preserves the relationship between x and y
{x == a} if(x<0) then x=-x; {x == |a|}  ← Absolute value
```

### Two Special Cases to Remember

> [!tip] Vacuous validity — Two special cases
> 
> **Case 1 — Precondition is `false`:** `{false} P {post}` is **always valid** for any P and post.
> 
> Reason: Precondition `false` is never satisfied → the program never starts → there is never a "violation" → the triple is trivially true.
> 
> Example: `{false} x = 3 {x == 8}` — **valid**, even though `x = 3` cannot make `x == 8`!
> 
> **Case 2 — Postcondition is `true`:** `{pre} P {true}` is **always valid** for any P and pre.
> 
> Reason: `true` is always satisfied after any execution.
> 
> Example: `{x < 0} while(x!=0){x=x-1;} {true}` — **valid** (partial correctness — if the loop terminates, `true` is obviously true).

---

## Part III: Weakest Precondition (wp) — Backward Analysis

### Motivation — Why do we need wp?

Given a postcondition, there can be **many preconditions** that all make the triple valid:

```
{x == 5 && y == 10} z = x/y {z < 1}     ← Valid (but very tight)
{x < y && y > 0}    z = x/y {z < 1}     ← Valid
{y != 0 && x/y < 1} z = x/y {z < 1}    ← Valid (and is the WP!)
```

**Weakest precondition** = the **loosest** precondition that still guarantees the postcondition. "Loosest" = allows the most inputs = most general conditions.

### Precise Definition

> **wp(P, post)** is the weakest precondition such that `{wp(P, post)} P {post}` is valid. That is:
> 
> - `{wp(P,post)} P {post}` is valid (wp is a valid precondition)
> - For all pre' such that `{pre'} P {post}` is valid: `pre' ⇒ wp(P, post)` (wp is weaker than or equal to every other precondition)

**Core theorem (from hoare.pdf):**

> `{P} S {Q}` is valid **if and only if** `P ⇒ wp(S, Q)`

This **reduces the verification problem** to the problem of **proving an implication in Predicate Logic** — much more powerful!

**Practical consequences:**

- If `pre ⇒ wp(P, post)` → triple is valid ✓
- If `pre ⇏ wp(P, post)` → triple is not valid, and the **counterexample** (input in `pre` but outside `wp`) describes an input that makes the program fail — very useful for debugging!

### Formulas for Computing wp — Constructive Definitions

#### wp for Assignment: `wp(x = E, post) ≡ post[E/x]`

> **Rule:** Replace every occurrence of `x` in `post` with expression `E`.

```
wp(x = 3, x + y > 0)
≡ (x + y > 0)[3/x]
≡ 3 + y > 0
≡ y > -3

wp(x = x*2 + 3, x > 1)
≡ (x > 1)[x*2+3/x]
≡ x*2 + 3 > 1
≡ x > -1

wp(z = x/y, z < 1)
≡ (z < 1)[x/y / z]
≡ x/y < 1
But we must also ensure y ≠ 0! → full wp: y != 0 && x/y < 1
```

> [!note] Intuitive explanation: `wp(x = E, post)` asks: _"Before assigning `x = E`, what must the state look like so that after the assignment, `post` holds?"_ The answer: imagine `post` will evaluate `x` — replace `x` with `E` directly in `post`, and we get the required condition of the state before the assignment.

#### wp for Skip: `wp(skip, post) ≡ post`

`skip` changes nothing → the precondition equals the postcondition.

#### wp for Sequential Composition: `wp(P1; P2, post) ≡ wp(P1, wp(P2, post))`

> **Rule:** Compute wp of P2 first (using post), then use the result as the "intermediate post" for P1.

```
wp(x = x+1; y = x+y, y > 5)
≡ wp(x = x+1, wp(y = x+y, y > 5))
≡ wp(x = x+1, x + y > 5)       ← wp of y=x+y with post y>5
≡ (x + y > 5)[x+1/x]
≡ (x+1) + y > 5
≡ x + y > 4

wp(x = 3*y + z; x = 5, x*y - z > 0)
Step 1: wp(x = 5, x*y - z > 0) ≡ (x*y - z > 0)[5/x] ≡ 5y - z > 0
Step 2: wp(x = 3*y+z, 5y - z > 0) ← x does not appear in 5y-z>0
≡ 5y - z > 0 (substitution has no effect!)
Final: wp = 5y - z > 0
```

**Illustration from hoare.pdf:**

```
    P ⊆ V             W = wp S2 Q          Q
    ───────           ──────────────       ────
       │    S1   │              │   S2   │
       └────────►│ W            └────────►│ Q
                 │= wp(S1, W)
                 │= wp(S1, wp(S2, Q))
```

#### wp for Conditional: `wp(if b then P1 else P2, post)`

**Slide (equivalent formulations):**

```
≡ b ⇒ wp(P1, post) && !b ⇒ wp(P2, post)
or equivalently (from hoare.pdf):
≡ (b ∧ wp(P1, post)) ∨ (¬b ∧ wp(P2, post))
```

> The two versions are logically equivalent. The `⇒` version is convenient for splitting into 2 independent sub-goals.

```
wp(if x > 0 then y = z else y = -z, y > 5)
≡ x > 0 ⇒ wp(y=z, y>5) && x <= 0 ⇒ wp(y=-z, y>5)
≡ x > 0 ⇒ z > 5 && x <= 0 ⇒ -z > 5
```

---

## Part IV: Strongest Postcondition (sp) — Forward Analysis

### Motivation

Similar to wp but in the opposite direction — given a **precondition**, compute the **tightest** possible postcondition:

```
{x == 5} x = x * 2 {true}      ← Valid (post is too loose)
{x == 5} x = x * 2 {x > 0}     ← Valid
{x == 5} x = x * 2 {x == 10}   ← Valid and is the SP!
```

**Definition:** `sp(P, pre)` is the strongest postcondition such that `{pre} P {sp(P,pre)}` is valid.

**Theorem:** `{pre} P {post}` is valid **if and only if** `sp(P, pre) ⇒ post`.

### Formulas for Computing sp

#### sp for Assignment: `sp(x = E, pre) ≡ pre[oldx/x] && x == E[oldx/x]`

> **Rule:** Rename old `x` to `oldx` in pre, add the condition `x == E[oldx/x]`.

```
sp(x = 3, x + y > 0)
≡ oldx + y > 0 && x == 3

sp(x = 3x, x + y > 0)
≡ oldx + y > 0 && x == 3·oldx
≡ x/3 + y > 0 && x == 3·oldx    (rewritten)
≡ x + 3y > 0                      (simplified)

sp(x = x * 2, x == 5)
≡ oldx == 5 && x == 2·oldx
≡ x == 10
```

#### sp for Sequential Composition: `sp(P1; P2, pre) ≡ sp(P2, sp(P1, pre))`

> **Rule:** Compute sp of P1 first, then use the result as the "intermediate pre" for P2.

```
sp(x = x+1; y = x+y, y > 5)
≡ sp(y = x+y, sp(x = x+1, y > 5))
≡ sp(y = x+y, x == oldx+1 && y > 5)
≡ y == x + oldy && x == oldx+1 && oldy > 5
≡ y - x > 5
```

#### sp for Conditional

```
sp(if b then P1 else P2, pre) ≡ sp(P1, b && pre) || sp(P2, !b && pre)
```

```
sp(if x > 0 then y=z else y=-z, y > 5)
≡ sp(y=z, x>0 && y>5) || sp(y=-z, x<=0 && y>5)
≡ (y==z && x>0 && oldy>5) || (y==-z && x<=0 && oldy>5)
≡ (y==z && x>0) || (y==-z && x<=0)
```

### Comparison of wp vs sp

||**Weakest Precondition (wp)**|**Strongest Postcondition (sp)**|
|---|---|---|
|**Direction**|Backward (from post → pre)|Forward (from pre → post)|
|**Input**|Postcondition|Precondition|
|**Output**|Weakest precondition|Strongest postcondition|
|**Verify**|`pre ⇒ wp(P, post)`|`sp(P, pre) ⇒ post`|
|**When to use**|Know desired output, ask what input is needed|Know the input, want to compute exact output|
|**With loops**|Need inv: `inv && !b ⇒ post`|Need inv: `inv && !b ⇒ post`|

---

## Part V: Hoare Rules — Complete Inference System

### Rule for Assignment

```
─────────────────────────────────  (ASG)
{post[E/x]}  x = E  {post}
```

Reading: The Hoare triple `{post[E/x]} x = E {post}` is an **axiom** — always valid.

### Rule for Sequence (SEQ)

```
{P} S1 {Q},   {Q} S2 {R}
─────────────────────────  (SEQ)
    {P} S1; S2 {R}
```

Reading: If S1 takes P to Q, and S2 takes Q to R, then S1; S2 takes P to R.

**Illustration (hoare.pdf):**

```
P  →[S1]→  Q  →[S2]→  R
```

### Rule for Consequence (CON)

```
P' ⇒ P,   {P} S {Q},   Q ⇒ Q'
──────────────────────────────   (CON)
         {P'} S {Q'}
```

Reading: You can **strengthen the precondition** (P' ⇒ P) and/or **weaken the postcondition** (Q ⇒ Q'). This explains why there are many valid Hoare triples for the same program!

### Rule for Conditional (IF)

```
{P && b} S1 {Q},   {P && !b} S2 {Q}
────────────────────────────────────  (IF)
     {P} if b then S1 else S2 {Q}
```

### Rule for While Loop (WHILE) — Most Important

```
{inv && b} S {inv}    inv && !b ⇒ post    pre ⇒ inv
───────────────────────────────────────────────────  (WHILE)
        {pre} while b do S {post}
```

Three conditions (where **inv is the loop invariant**):

1. **Initialization:** `pre ⇒ inv` — the precondition implies the invariant
2. **Preservation:** `{inv && b} S {inv}` — the invariant is preserved through each iteration
3. **Exit condition:** `inv && !b ⇒ post` — when the loop terminates, the invariant + exit condition implies the postcondition

> [!warning] Loop Invariant Requires Human Intelligence! Finding a loop invariant is the **only part that cannot be fully automated** in the Hoare Logic process. This is where "human intelligence" is needed — no algorithm can automatically find the correct invariant for every program.
> 
> Loop invariant synthesis is a **central open problem** in program verification.

---

## Part VI: Loop Invariant — Details and Examples

### What is a Loop Invariant?

A **loop invariant** (inv) is a predicate that simultaneously satisfies:

- True **before entering the loop** (initialization)
- If true upon **entering the loop body**, still true **after the body finishes executing** (preservation)
- Together with the loop exit condition, **implies the postcondition** (exit)

**Visual illustration (Loop Invariant: the Big View):**

```
           b (loop condition TRUE)
    ┌──────────────────────────┐
    │                          │
pre → [inv]  →→→→→→→→→→→→→→→ [inv]
               (loop body)     │
                               └─ !b → [inv ∧ !b ⊆ post]
```

`inv` is the large region surrounding the entire loop execution. Pre is contained in inv; Post is covered by `inv ∧ !b`.

### Complete Example: sumUp()

```java
// Prove:
{array!=null && length > 0 && array.length == length && i==0 && result==0.0}
while (i < length) {
    result += array[i];
    i++;
}
{result == sum(array[j] for all j in 0..length-1)}
```

**Chosen invariant:**

```
inv ≡ 0 <= i <= length && (i > 0 ⇒ result == sum(array[j] for j in 0..i-1))
```

**Proof of the three conditions:**

**1. pre ⇒ inv:**

```
pre = array!=null && length>0 && array.length==length && i==0 && result==0.0
When i=0: 0 <= 0 <= length ✓
When i=0: the condition (i>0 ⇒ ...) is vacuously true since i=0 ✓
→ pre ⇒ inv ✓
```

**2. {inv && b} body {inv}** (where b = `i < length`):

```
Assume inv holds and i < length:
  - result += array[i] → new result = result + array[i]
  - i++               → new i = i + 1
Need to prove inv with i_new = i+1, result_new = result + array[i]:
  - 0 <= i+1 <= length: since i < length, i+1 <= length ✓
  - i+1 > 0 ⇒ result_new == sum(array[0..i]):
      result_new = result + array[i]
               = sum(array[0..i-1]) + array[i]  (from inv with i > 0)
               = sum(array[0..i]) ✓
→ {inv && b} body {inv} ✓
```

**3. inv && !b ⇒ post:**

```
inv && !b = 0 <= i <= length && (...) && i >= length
          → i == length (since 0<=i<=length && i>=length → i==length)
          → result == sum(array[0..i-1]) == sum(array[0..length-1]) ✓
→ inv && !b ⇒ post ✓
```

**Conclusion:** inv is a loop invariant → partial correctness is proven!

### GCD Example (from Homework 11)

```java
{K > 0 && M > 0}
int k = K; int m = M;
while (k != m) {
    if (k > m) { k = k - m; }
    else       { m = m - k; }
}
return k;
{k == gcd(K, M)}
```

**Invariant:** `inv ≡ k > 0 && m > 0 && gcd(k, m) == gcd(K, M)`

**Proof:**

1. **pre ⇒ inv:** k=K, m=M, K>0, M>0, gcd(K,M)==gcd(K,M) ✓
2. **{inv && b} body {inv}:** (b = `k != m`)
    - Case k>m: k_new = k-m > 0 (since k>m>0). `gcd(k-m, m) == gcd(k,m)` (math property) ✓
    - Case k<m: m_new = m-k > 0 (since m>k>0). `gcd(k, m-k) == gcd(k,m)` ✓
3. **inv && !b ⇒ post:** `!b` is `k==m`. With k==m: gcd(k,k)=k. Since gcd(k,m)==gcd(K,M) → k==gcd(K,M) ✓

---

## Part VII: Total Correctness — Turing's Method

### The Problem: Partial → Total

Partial correctness proves "if the loop terminates, then it is correct." To achieve **total correctness**, we additionally need: **the loop must always terminate**.

### Turing's Method — Ranking Function

> **Turing's Method:** Find a **ranking function** `f` (also called a variant function or loop variant) that maps a program state → non-negative integer, such that:
> 
> 1. `f ≥ 0` when `inv && b` holds (f is non-negative while the loop is running)
> 2. `f` **strictly decreases** with each iteration of the loop

If f is a non-negative integer and strictly decreasing → it cannot decrease forever → the loop must terminate!

> [!note] In this course, we restrict `f` to be **linear in program variables** — of the form `a₁x₁ + a₂x₂ + ... + c`.

### How to Prove Turing Termination

**Using Hoare triple:** Prove that:

```
{f == V && inv && b}
  loop_body
{f == V' && 0 <= V' < V}
```

That is, after each iteration, `f` decreases to a smaller non-negative value.

> [!example] Example: Turing's Method
> 
> ```java
> void func(int x, int y) {
>     while (x > 0 && y > 0) {
>         if (input() == 1) { x = x-1; y = y+1; }
>         else              { y = y-1; }
>     }
> }
> ```
> 
> **Ranking function:** `f = 2x + y`
> 
> **Proof that `f` decreases:**
> 
> ```
> {2x + y == V, x > 0, y > 0}
> if (input() == 1) { x = x-1; y = y+1; } else { y = y-1; }
> {2x + y == V' && 0 <= V' < V}
> 
> Case 1 (input==1): x_new=x-1, y_new=y+1
>   f_new = 2(x-1) + (y+1) = 2x - 2 + y + 1 = 2x + y - 1 = V - 1 < V ✓
>   f_new >= 0 since x>0,y>0 → x>=1,y>=1 → x-1>=0,y+1>=2 → f_new >= 2 > 0 ✓
> 
> Case 2 (input!=1): y_new=y-1
>   f_new = 2x + (y-1) = 2x + y - 1 = V - 1 < V ✓
>   f_new >= 0 since y > 0 → y >= 1 → y-1 >= 0, and 2x >= 2 > 0 ✓
> ```
> 
> → `f = 2x + y` is a ranking function → loop terminates!

### Combined Example: Factorial (from hoare.pdf and Revision)

```
k := 1;
f := 1;
WHILE k < N DO
    k := k + 1;
    f := f * k;
ENDWHILE
```

**Specification:**

- Pre: `{N >= 1}`
- Post: `{f == N!}`

**Loop Invariant:** `inv ≡ 1 <= k <= N && f == k!`

**Proof of partial correctness:**

1. **pre ⇒ inv:** k=1, f=1: `1 <= 1 <= N` (since N≥1) and `f = 1 = 1!` ✓
2. **{inv && b} body {inv}** (b = `k < N`):
    - After `k = k+1`: k_new = k+1, k+1 <= N (since k < N) ✓
    - After `f = f*k_new`: f_new = k! × (k+1) = (k+1)! = k_new! ✓
3. **inv && !b ⇒ post:** `!b` is `k >= N`. With `k <= N && k >= N` → `k == N`. Thus `f == k! == N!` ✓

**Ranking function for total correctness:** `f(k) = N - k`

- `N - k >= 0` when `k <= N` ✓
- After each iteration, `k` increases by 1 → `N - k` decreases by 1 ✓

---

## Part VIII: Complete Proof Process

### Checklist for Proving Partial Correctness

```
1. Clearly state pre and post
2. For each while loop:
   a. Propose invariant inv
   b. Check: pre ⇒ inv
   c. Check: {inv ∧ b} body {inv}   ← Use Hoare rules for assignments inside
   d. Check: inv ∧ ¬b ⇒ post
3. For assignments (without loops): Use wp or sp directly
4. Conclude partial correctness
```

### Checklist for Proving Total Correctness

```
(After establishing partial correctness)
5. For each while loop:
   a. Propose ranking function f (linear in variables)
   b. Check: inv ∧ b ⇒ f >= 0
   c. Prove: {f==V ∧ inv ∧ b} body {0 <= f < V}
6. Conclude termination → Total correctness
```

---

## Exercises from Slides

### Exercise 1: Validity of Hoare Triples

**Problem:** Are the following triples valid?

1. `{x < 0} while(x != 0){x = x-1;} {true}` → **Yes** (post = true, vacuously valid)
2. `{false} x = 3 {x == 8}` → **Yes** (pre = false, vacuously valid)
3. `{x > -1} x = x*2+3 {x > 1}` → **Yes** (wp(x=x_2+3, x>1) ≡ x_2+3>1 ≡ x>-1)

### Exercise 2: Computing wp

**Problem:** `wp(x = 3*y+z; x = 5, x*y - z > 0)`

```
Step 1: wp(x=5, x*y-z>0) ≡ (x*y-z>0)[5/x] ≡ 5y-z>0
Step 2: wp(x=3y+z, 5y-z>0) ← x does not appear in 5y-z>0
       ≡ 5y-z>0 (no change)
Answer: 5y - z > 0
```

### Exercise 3: GCD — Partial Correctness

See the complete GCD example in Part VI.

### Exercise 4: Factorial — Full Proof

See the Factorial example in Part VII.

---

## Summary & Takeaways

- **Hoare Triple** `{pre} P {post}` is the formal language for writing specifications. Partial correctness = "if terminates, then correct." Total correctness = "terminates AND correct."
- **wp(P, post) = post[E/x]** for assignment — replace x with E in post. **wp(P1;P2, post) = wp(P1, wp(P2, post))** — right-to-left.
- **sp(P, pre)** computes forward — replace x with oldx, add the condition x==E[oldx/x].
- **Core theorem:** `{pre} P {post}` iff `pre ⇒ wp(P, post)` — reduces verification to an implication in predicate logic.
- **Loop Rule:** Need to find invariant `inv` satisfying: (1) pre→inv, (2) {inv∧b} body {inv}, (3) inv∧¬b→post.
- ==**Loop invariant is the only part requiring human intelligence** — there is no general automatic algorithm. This is the central challenge of theorem proving for programs with loops.==
- **Total correctness:** Add a **ranking function** `f` (non-negative, strictly decreasing) to prove termination. In this course, `f` is restricted to be linear.
- **Vacuous cases:** `{false} P {post}` is always valid; `{pre} P {true}` is always valid — important to remember for exams.

## Knowledge Links

- [[Software Model Checking — Week 10]]
- [[Symbolic Execution — Week 9]]
- [[Loop Invariant and Abstract Interpretation — Week 6]]
- [[Termination Analysis and Well-founded Relations]]
- [[Predicate Logic]]
- [[CEGAR and Interpolation]]
- [[hoare.pdf — wp Constructive Definitions]]
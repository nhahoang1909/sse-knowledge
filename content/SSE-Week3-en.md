---

tags:

- secure-software-engineering
- defensive-coding
- c-cpp
- CERT-rules
- memory-safety
- integer-overflow

---

# Defensive Coding 1: C/C++ and SEI CERT Coding Standard

## Overview

Week 3's lecture transitions from _knowing_ about vulnerabilities to _writing secure code_ through the **SEI CERT Coding Standard** — a standardized set of rules developed by Carnegie Mellon University's Software Engineering Institute, providing normative requirements for C and C++ code. Rather than reviewing each rule mechanically, the lecture takes a **vulnerability-organized approach** — meaning for each type of vulnerability learned in week 2, which CERT rules defend against it? What makes this lecture special is the abundance of specific non-compliant vs compliant code examples, focusing on subtle pitfalls that even experienced developers commonly fall into.

## Part I: Foundation — Defensive vs Offensive Programming

### Defensive Programming

**Defensive programming** is a form of defensive design aimed at ensuring software continues to function correctly under **unforeseen circumstances**. Philosophy: _"Assume nothing, validate everything."_ All input must be validated, all functions must handle abnormal cases.

### Offensive Programming

**Offensive programming** is a sub-branch of defensive programming, but with an added emphasis: **certain errors should NOT be handled gracefully**. Instead of silently recovering from an invalid state, code should **fail loudly** — crash immediately, assert, or throw an exception — so that bugs are detected and fixed early rather than creating silent undefined behavior.

> [!example] Defensive vs Offensive: Traffic Light
> 
> ```c
> // Defensive programming — handle every case gracefully:
> const char* trafficlight_colorname(enum traffic_light_color c) {
>     switch (c) {
>         case TRAFFICLIGHT_RED:    return "red";
>         case TRAFFICLIGHT_YELLOW: return "yellow";
>         case TRAFFICLIGHT_GREEN:  return "green";
>     }
>     return "black"; // Handle dead traffic light
> }
> 
> // Offensive programming — crash if encountering an "impossible" case:
> const char* trafficlight_colorname(enum traffic_light_color c) {
>     switch (c) {
>         case TRAFFICLIGHT_RED:    return "red";
>         case TRAFFICLIGHT_YELLOW: return "yellow";
>         case TRAFFICLIGHT_GREEN:  return "green";
>     }
>     assert(0); // Assert that this section is UNREACHABLE
> }
> ```
> 
> The offensive version uses `assert(0)` — if the switch doesn't match any case, the program crashes immediately with a clear message instead of returning "black" and continuing to run in an incorrect state.

## Part II: SEI CERT Coding Standard

### Overall Structure

SEI CERT Coding Standard provides **99 rules for C** and **83 rules for C++**, organized by functional groups:

|Group (C)|Group (C++)|
|---|---|
|Preprocessor (PRE)|Declarations & Init (DCL)|
|Declarations & Init (DCL)|Expressions (EXP)|
|Expressions (EXP)|Integers (INT)|
|Integers (INT)|Containers (CTR)|
|Floating Point (FLP)|Characters & Strings (STR)|
|Array (ARR)|Memory Management (MEM)|
|Characters & Strings (STR)|Input/Output (FIO)|
|Memory Management (MEM)|Exceptions & Error Handling (ERR)|
|Input/Output (FIO)|OOP (OOP)|
|Concurrency (CON)|Concurrency (CON)|
|...|...|

### Metrics for Evaluating Each Rule

Each CERT rule is evaluated along 3 dimensions:

- **Severity**: Low / Medium / High
- **Likelihood** (Likelihood of exploitation): Unlikely / Probable / Likely
- **Remediation Cost**: High / Medium / Low

> [!tip] How to use metrics Combining these 3 metrics helps **prioritize** which rules to apply first in practice. For example: Severity High + Likelihood Likely + Remediation Cost Low = must fix immediately. ARR30-C has Severity High, Likelihood Likely, Remediation Cost High — serious and common, but costly to fix.

Each rule must also be capable of **automated verification** (static/dynamic analysis, formal methods, or manual inspection).

### A Note on Requirements

Before diving into the rules, the slides emphasize an important point from a requirements engineering perspective: when writing code to prevent overflow, developers must **go back and ask about requirements**:

> _"Function func must return the sum of si_a and si_b. If the sum overflows then... what should happen?"_

This is a question that **cannot be answered at the implementation level** — it depends on business logic. Therefore the requirement must specify: handle the error? return a special value? throw an exception? This is clear evidence of the relationship between security and requirements engineering.

## Part III: Rules by Vulnerability

### 3.1 Overflow Rules

#### INT32-C — Ensure operations on signed integers do not result in overflow

**Core issue:** Integer operations will overflow when the result **cannot be represented** by the underlying representation. With signed `int` 32-bit: INT_MAX = 2,147,483,647. If `si_a = 2,000,000,000` and `si_b = 200,000,000`, then `si_a + si_b` = 2,200,000,000 > INT_MAX → **undefined behavior** in C/C++.

**Operators that can cause overflow:** `+`, `-`, `*`, `/`, `%`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, unary `-`.

**Operators that do NOT cause overflow:** `>>`, `&`, `|`, `^`, `~`, `!`, `&&`, `||`, comparison operators, `=`.

**Risk Level:**

- Integer-Overflow: **Severity High** — if the overflowed value is used as a buffer size, it can lead to buffer overflow and arbitrary code execution
- Divide-by-Zero: **Severity Low** — leads to program termination and DoS

**Code examples — a subtle pitfall:**

```c
// Non-compliant: No checks at all
void func(signed int si_a, signed int si_b) {
    signed int sum = si_a + si_b; // ← overflow can happen!
    /* ... */
}
```

```c
// LOOKS compliant but is actually still WRONG:
#include <limits.h>
void f(signed int si_a, signed int si_b) {
    signed int sum;
    if (((si_b > 0) && (si_a + si_b > INT_MAX)) ||  // ← BUG: si_a + si_b already overflows before the comparison!
        ((si_b < 0) && (si_a + si_b < INT_MIN))) {
        /* Handle error */
    } else {
        sum = si_a + si_b;
    }
}
```

> [!warning] Classic pitfall Checking `si_a + si_b > INT_MAX` is **meaningless** because the addition has already overflowed before the comparison takes place. The result of overflow is undefined behavior — the compiler can optimize away the entire check!

```c
// Compliant: Check BEFORE adding — use subtraction to avoid overflow
#include <limits.h>
void f(signed int si_a, signed int si_b) {
    signed int sum;
    if (((si_b > 0) && (si_a > (INT_MAX - si_b))) ||   // si_a > INT_MAX - si_b
        ((si_b < 0) && (si_a < (INT_MIN - si_b)))) {   // si_a < INT_MIN - si_b
        /* Handle error */
    } else {
        sum = si_a + si_b;   // Only add when overflow is confirmed impossible
    }
}
```

#### ARR30-C — Do not form or use out-of-bounds pointers or array subscripts

**Issue:** Accessing outside array boundaries is **Undefined Behavior** per the C Standard. Writing to an out-of-bounds location → buffer overflow → arbitrary code execution. Reading from an out-of-bounds location → information disclosure (like Heartbleed).

**Severity: High; Likelihood: Likely; Remediation Cost: High**

**Subtle pitfall — missing negative check:**

```c
// Non-compliant: Only checks one direction
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index < TABLESIZE) {    // ← Missing check for index < 0!
        return table + index;   // If index is negative → undefined behavior
    }
    return NULL;
}
```

```c
// Compliant: Check both directions
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index >= 0 && index < TABLESIZE) {  // ← Complete check
        return table + index;
    }
    return NULL;
}
```

> [!note] Why is a negative index dangerous? When `index` is a negative `int` but is used in pointer arithmetic, it gets converted to `size_t` (unsigned) and becomes a very large number. The result `table + index` points to a completely random memory region outside the array — classic "negative index" vulnerability.

**Real-world Case Study: W32.Blaster.Worm (damage ≥ $525 million)**

```c
// Code in Windows DCOM RPC — exploited by Blaster Worm
HRESULT GetMachineName(WCHAR *pwszPath, WCHAR wszMachineName[MAX_LENGTH_FQDN+1]) {
    pwszServerName = wszMachineName;
    LPWSTR pwszTemp = pwszPath + 2;
    // Bug: the while loop copies without limiting character count into a fixed buffer!
    while (*pwszTemp != L'\\') {
        *pwszServerName++ = *pwszTemp++;  // ← No bounds check
    }
}
```

An attacker can inject executable code into the running program through this bug.

**Fix:**

```c
// Compliant: Add bounds check by comparing with end_addr
wchar_t *end_addr = pwszServerName + MAX_LENGTH_FQDN;
while ((*pwszTemp != L'\\') && (*pwszTemp != L'\0') && (pwszServerName < end_addr)) {
    *pwszServerName++ = *pwszTemp++;
}
```

#### STR31-C — Guarantee that storage for strings has sufficient space

**Issue:** Buffer overflow occurs especially frequently when manipulating strings. C-strings require an extra 1 byte for the null terminator `\0` — this is the source of many off-by-one bugs.

**Most dangerous function: `gets()`** — reads unlimited input from stdin, should never be used in code under any circumstances.

```c
// Non-compliant: gets() has no bounds check — NEVER use
#include <stdio.h>
#define BUFFER_SIZE 1024
void func(void) {
    char buf[BUFFER_SIZE];
    if (gets(buf) == NULL) {  // ← BUG: input longer than 1024 → overflow
        /* Handle error */
    }
}
```

```c
// Compliant: fgets() has a size limit — use instead of gets()
#include <string.h>
enum { BUFFERSIZE = 32 };
void func(void) {
    char buf[BUFFERSIZE];
    int ch;
    if (fgets(buf, sizeof(buf), stdin)) {    // ← Reads at most sizeof(buf)-1 characters
        char *p = strchr(buf, '\n');
        if (p) {
            *p = '\0';   // Remove newline character
        } else {
            // Drain remaining input from stdin if line is too long
            while ((ch = getchar()) != '\n' && ch != EOF);
        }
    }
}
```

**Heartbleed (CVE-2014-0160) — a catastrophic-level STR/ARR violation example:**

```c
// Bug in OpenSSL — buffer over-read
memcpy(bp, pl, payload);
// bp: pointer to output buffer
// pl: data sent by client (heartbeat message)
// payload: client CLAIMS this is the length of pl

// The simple fix only needed:
if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0; /* silently discard per RFC 6520 sec. 4 */
```

The server trusted the `payload` value declared by the client without verifying that `pl` actually contained enough data. Result: read beyond the buffer, exposing entire server memory including private keys.

#### STR53-CPP — Range check element access (C++)

In C++, `std::string::operator[]` **does not throw an exception** when accessing out of bounds — it returns a reference to an undefined object.

```cpp
// Non-compliant: operator[] does not check bounds
#include <string>
extern std::size_t get_index();
void f() {
    std::string s("01234567");
    s[get_index()] = '1';  // ← If get_index() >= 8: undefined behavior!
}
```

```cpp
// Compliant: Use at() instead — at() throws std::out_of_range
#include <stdexcept>
#include <string>
extern std::size_t get_index();
void f() {
    std::string s("01234567");
    try {
        s.at(get_index()) = '1';    // ← Throws exception if out of range
    } catch (std::out_of_range &) {
        // Handle error
    }
}
```

> [!tip] General principle In C++, always prefer `.at()` over `operator[]` for containers (`std::string`, `std::vector`, `std::array`) when the index comes from external input. `.at()` will throw if out of range; `operator[]` will not.

---

### 3.2 Memory Safety Rules

#### EXP33-C — Do not read uninitialized memory

**Issue:** Local automatic variables are stored on the stack, but if not initialized, their value is **whatever value happens to be sitting in that stack memory region**. Some compilers optimize code based on the assumption that when the address of an uninitialized variable is passed into a function, that function will initialize the variable — if that's not the case, the result is undefined behavior.

**Example 1 — serious logic error:**

```c
// Non-compliant
void set_flag(int number, int *sign_flag) {
    if (NULL == sign_flag) return;
    if (number > 0) { *sign_flag = 1; }
    else if (number < 0) { *sign_flag = -1; }
    // ← BUG: Does not handle case number == 0! sign_flag is not written
}

int is_negative(int number) {
    int sign;               // ← NOT initialized!
    set_flag(number, &sign);
    return sign < 0;        // ← If number == 0: reads uninitialized memory!
}
```

The programmer forgot to handle the case `number == 0`. The compiler may assume that `set_flag` always initializes `sign` (since its address is passed in), so it optimizes and removes the `sign < 0` check — leading to completely undefined behavior.

**Example 2 — subtle bug with `sprintf` and buffer size:**

```c
// Non-compliant: error_log is not initialized!
void report_error(const char *msg) {
    const char *error_log;           // ← NOT initialized — random value
    char buffer[BUFFERSIZE];
    sprintf(buffer, "Error: %s", error_log);  // ← Reads from random address → crash or info leak
    printf("%s\n", buffer);
}
```

```c
// "Fix" 1 — still wrong! sprintf does not check bounds
void report_error(const char *msg) {
    const char *error_log = msg;     // ← Initialized — OK
    char buffer[BUFFERSIZE];
    sprintf(buffer, "Error: %s", error_log);  // ← New BUG: "Error: " + msg can be > BUFFERSIZE!
    printf("%s\n", buffer);
}
```

```c
// Compliant: Use snprintf with size limit
void report_error(const char *msg) {
    const char *error_log = msg;
    char buffer[BUFFERSIZE];
    snprintf(buffer, sizeof(buffer), "Error: %s", error_log);  // ← snprintf limits output
    printf("%s\n", buffer);
}
```

> [!warning] sprintf vs snprintf `sprintf(buf, fmt, ...)` **does not limit the number of characters** written to `buf` → buffer overflow. `snprintf(buf, size, fmt, ...)` limits output to at most `size-1` characters + null terminator → safe. Always use `snprintf` instead of `sprintf`.

#### MEM30-C — Do not access freed memory (Dangling Pointer)

**Issue:** After `free(p)`, the memory at that address may be reallocated for another purpose. If you continue using `p` (dangling pointer), you are reading/writing data in a memory region that now belongs to someone else.

**Example — incorrect linked list freeing:**

```c
// Non-compliant: Use-after-free in a loop!
struct node { int value; struct node *next; };

void free_list(struct node *head) {
    for (struct node *p = head; p != NULL; p = p->next) {
        free(p);        // ← Free p
        // Next: p = p->next — but p has already been freed!
        // Reading p->next after free(p) is undefined behavior
    }
}
```

```c
// Compliant: Save the next pointer BEFORE freeing
void free_list(struct node *head) {
    struct node *q;
    for (struct node *p = head; p != NULL; p = q) {
        q = p->next;    // ← Save next pointer first
        free(p);        // ← Then free
    }
}
```

#### MEM51-CPP — Properly deallocate dynamically allocated resources

**Issue 1: Double-free (CWE-415)**

Calling `free()` twice with the same address **corrupts heap management data structures**. Consequences:

1. Program crash
2. The next two `malloc()` calls return the same pointer → attacker can control both memory regions

**Real-world CVEs:** CVE-2017-6074 and CVE-2017-2636 (Linux kernel).

```c
// Non-compliant: Double-free can occur
char *ptr = (char*) malloc(SIZE);
/* ... */
if (abrt) {
    free(ptr);      // ← Free #1 (if abrt = true)
}
/* ... */
free(ptr);          // ← Free #2 — if abrt = true: DOUBLE FREE!
```

```c
// Compliant: Set pointer to NULL after freeing
char *ptr = (char*) malloc(SIZE);
/* ... */
if (abrt) {
    free(ptr);
    ptr = NULL;     // ← NULL-ify immediately after free
}
/* ... */
if (ptr != NULL) {  // ← Only free if not already freed
    free(ptr);
    ptr = NULL;
}
```

> [!tip] Important pattern in C **Always assign `NULL` to a pointer immediately after `free()`**. The C standard guarantees that `free(NULL)` is a completely safe no-op. This way, double-free never occurs.

**Issue 2: Mismatched deallocation**

C++ has several allocation/deallocation pairs that must be used correctly:

|Allocation|Correct Deallocation|
|---|---|
|`new T`|`delete`|
|`new T[]`|`delete[]`|
|`malloc()`|`free()`|
|`new (allocator)`|`delete (allocator)`|

Using the wrong pair (e.g., `delete` for an array allocated with `new T[]`) is undefined behavior.

---

### 3.3 Dangling Pointer — Summary

A **dangling pointer** is a pointer that points to a memory region that has been de-allocated. Using a dangling pointer can lead to:

- **Application crash** (segmentation fault)
- **Execution of arbitrary code** — if the attacker controls the contents of the re-allocated memory region

> [!note] Diagram: Dangling Pointer
> 
> ```
> [Pointer 1] ──→ [Object A (active)]
> [Pointer 2] ──→ [Object B (active)]
> [Pointer 3] ──→ [Object C (active)]
> [Dangling!] ──→ [Deleted Object — freed memory, may contain any data]
> ```
> 
> A dangling pointer points to a de-allocated memory region that previously held an object.

---

## Part IV: Summary of Rules by Group

### Overflow Group

|Rule|Description|Severity|
|---|---|---|
|**INT32-C**|Ensure signed integer operations do not overflow|High|
|**ARR30-C**|Do not create/use out-of-bounds pointers or array subscripts|High|
|**STR31-C**|Ensure buffer has sufficient space for string and null terminator|High|
|**STR53-CPP**|Range check when accessing elements in `std::string`|Medium|

### Memory Safety Group

|Rule|Description|Notes|
|---|---|---|
|**EXP33-C**|Do not read uninitialized memory|Stack and heap must be initialized before reading|
|**MEM30-C**|Do not access freed memory|Save `next` pointer before `free()`|
|**MEM51-CPP**|Deallocate properly|Avoid double-free, use correct new/delete pairs|

---

## Part V: Patterns and Best Practices

### Check overflow BEFORE the operation

```c
// Instead of: if (a + b > INT_MAX) → WRONG (already overflowed during check)
// Use:        if (a > INT_MAX - b) → CORRECT (no overflow during check)

// General pattern for addition:
if ((b > 0 && a > INT_MAX - b) || (b < 0 && a < INT_MIN - b)) {
    // Handle overflow
}
// General pattern for multiplication (requires extra caution):
if (b != 0 && a > INT_MAX / b) {
    // Handle overflow
}
```

### Gets vs Fgets — Never use gets()

```c
// NEVER: gets(buf)          — no input limit
// ALWAYS: fgets(buf, sizeof(buf), stdin) — has a limit
// OR: scanf("%<N>s", buf) with N = BUFFERSIZE - 1
```

### Sprintf vs Snprintf

```c
// NEVER: sprintf(buf, fmt, ...)        — no output limit
// ALWAYS: snprintf(buf, sizeof(buf), fmt, ...) — has a limit
```

### Double-free Prevention Pattern

```c
// Standard pattern: NULL-ify immediately after free
free(ptr);
ptr = NULL;

// free(NULL) is safe in C — always check before freeing
if (ptr != NULL) {
    free(ptr);
    ptr = NULL;
}
```

### Negative Index Prevention

```c
// Standard pattern: Check both lower and upper bounds
if (index >= 0 && (size_t)index < ARRAY_SIZE) {
    // Access safe
}
```

---

## Comparison: Defensive Programming vs Offensive Programming

|Criteria|Defensive Programming|Offensive Programming|
|---|---|---|
|**Philosophy**|Always handle every case|Fail fast when encountering an impossible state|
|**When errors occur**|Gracefully recover, continue running|Crash immediately with a clear message|
|**Use case**|Production code with external input|Internal code, invariants must hold|
|**Example**|`return "black"` for abnormal traffic light|`assert(0)` for "impossible" cases|
|**Debugging**|Harder to debug because errors are hidden|Easier to debug because crash occurs at error point|

> [!note] When to use which?
> 
> - **Defensive**: When handling input from users, network, files, external APIs — cannot be trusted
> - **Offensive**: When checking internal invariants ("this should never happen in correct logic") — use `assert()`

---

## Summary & Takeaways

- **SEI CERT Coding Standard** provides a set of rules with clear metrics (Severity/Likelihood/Remediation Cost) for prioritizing application. C has 99 rules, C++ has 83 rules.
- **INT32-C pitfall**: Checking `a + b > INT_MAX` is meaningless — you must check `a > INT_MAX - b` before adding. Signed integer overflow is **undefined behavior** in C/C++.
- **ARR30-C pitfall**: You must check BOTH directions `index >= 0 && index < SIZE`. Negative indices are the source of many serious vulnerabilities (Blaster Worm, $525M in damages).
- **STR31-C**: `gets()` is the most dangerous function in C — replace with `fgets()`. `sprintf` → `snprintf`. Remember to add 1 byte for the null terminator.
- **EXP33-C**: Uninitialized memory = undefined behavior. Local variables do NOT automatically zero-initialize in C/C++. Always initialize before reading.
- **MEM30-C**: Save the `next` pointer before `free()` in linked lists. After `free()`, do not use the pointer again.
- **MEM51-CPP**: Assign `NULL` immediately after `free()` to prevent double-free. Use the correct pairs: `new`/`delete`, `new[]`/`delete[]`.
- ==Rule of thumb for C/C++: For every read/write operation, ask "Am I certain this address is valid? Have bounds been checked? Could this pointer have already been freed?"==

## Knowledge Links

- [[Common Coding Vulnerabilities]]
- [[Defensive Coding Java]]
- [[Defensive Coding Concurrency]]
- [[Memory Safety in C-C++]]
- [[Buffer Overflow Attack and Defense]]
- [[Heartbleed CVE-2014-0160]]
- [[SEI CERT C Coding Standard]]
- [[RAII and Smart Pointers in C++]]
- [[Static Analysis Tools]]
- [[Code Review]]

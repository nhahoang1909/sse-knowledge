---

tags:

- secure-software-engineering
- security-testing
- penetration-testing
- fuzzing
- AFL
- genetic-algorithm
- OWASP

---

# Security Testing — Penetration Testing and Fuzzing

## Overview

Week 8's lecture focuses on two practical security testing techniques: **Penetration Testing** — actively attacking a system to find real vulnerabilities — and **Fuzzing** — automatically generating a large number of abnormal inputs to crash a program. Both techniques answer the core question: _"How do we find test inputs that can exploit vulnerabilities in complex systems?"_ The highlight is the evolution from brute-force random fuzzing → feedback-based fuzzing (AFL) → evolutionary fuzzing with Genetic Algorithm, each step being smarter in exploring the vast input space.

---

## Part I: Context — The Core Question of Security Testing

### The Fundamental Question

> _"We don't know where the system vulnerabilities are. How do we find those test inputs which reveal system vulnerability?"_

**For "simple" programs:** fault-based thinking, test boundaries, equivalence partitioning, testing standard error-prone inputs (0, floats near 0, empty/very large arrays, null...) is sufficient.

**For "complex" programs:** Inputs can be non-standard types — datafiles, network packets, binary protocols, texts. Traditional approaches are no longer adequate. Especially in security, inputs are often non-standard and designed to exploit corner cases.

### CVE Classification by Type (2025)

According to cvedetails.com, the most common vulnerabilities by type include: **Overflow** (the largest share), **Memory corruption**, **XSS**, **SQL injection**, Directory traversal, CSRF, XXE... This confirms: overflow and injection remain the top threats after many decades.

---

## Part II: Penetration Testing

### Definition and History

**Penetration testing** (pen testing) is the activity of **actively searching for and exploiting vulnerabilities** in a complete system to assess its security.

- **History:** In 1967, Willis Ware's report was the first document to use the term "penetration" in this context.
- **Nature:** It is a **black hat activity** (offensive activity) performed **for good purposes** by a separate **red team**.
- **Attacker model:** Pen testers can play the role of an outsider (outside the firewall) or an insider (already having some level of internal access).
- **Means:** Combines **ingenuity** (creativity, experience) and **automated tools**.

### Types of Penetration Testing

**Network/Infrastructure Pen Testing:**

- Goal: find vulnerabilities in network infrastructure (servers, firewalls, routers, printers...)
- Typical tool: **NMap** (network mapper) — scan ports, identify running hosts and services

**Web Application Pen Testing:**

- Goal: break into web applications and their components (browser, applets, plugins, ActiveX...)
- Typical tools: **Wireshark** (protocol analysis, detect SQL injection in form submissions), **ZAP** (OWASP Zed Attack Proxy)

**Social Engineering Pen Testing:**

- Malicious actors trick users to obtain sensitive data (username, password...)
- Most common technique: **phishing** and its variants
- Most effective countermeasure: **social engineering tests** + **awareness programs**

**Physical Pen Testing:**

- Simulates real-world threats: pen testers attempt to bypass physical barriers to access infrastructure
- Goal: expose weaknesses of physical controls (locks, cameras, sensors, barriers...)

### Three Approaches in Pen Testing

|Approach|Attacker's Knowledge|When to Use|
|---|---|---|
|**White-box** (clear-box, glass-box)|Full knowledge of system|Comprehensive internal security audit|
|**Black-box**|No information|Simulate external attacker|
|**Grey-box**|Partial knowledge or internal access|Simulate insider threat or leaked info|

> [!note] In black and grey-box pen testing Pen testers typically deploy a series of **known exploits** (trial and error approach) — using readily available tools like Metasploit, trying known exploits for common vulnerabilities.

### OWASP Top 10 — Primary Targets of Web App Pen Testing

**OWASP Top 10 (2021):**

1. **A01** — Broken Access Control _(up from #5)_
2. **A02** — Cryptographic Failures _(up from Sensitive Data Exposure)_
3. **A03** — Injection _(down from #1 — SQL, XSS, etc.)_
4. **A04** — Insecure Design _(NEW)_
5. **A05** — Security Misconfiguration
6. **A06** — Vulnerable and Outdated Components
7. **A07** — Identification and Authentication Failures _(down from #2)_
8. **A08** — Software and Data Integrity Failures _(NEW — includes insecure deserialization)_
9. **A09** — Security Logging and Monitoring Failures
10. **A10** — Server-Side Request Forgery (SSRF) _(NEW)_

> [!tip] Notable changes from 2017 → 2021 Broken Access Control rose to #1, replacing Injection. This reflects the growth of cloud applications and microservices — access control is more complex and easier to misconfigure. Injection (SQL, XSS) remains in the top 3 but is no longer number 1.

### Pros and Cons of Penetration Testing

|Advantages|Disadvantages|
|---|---|
|Results are **certain and reproducible** — no false alarms|**Absence of penetration ≠ total security** — false negatives still exist|
|Results are "reassuring" — real vulnerabilities get fixed → genuine security improvement|System must be **retested after every change** (e.g., Heartbleed was introduced in a commit that wasn't thoroughly tested)|

---

## Part III: Fuzzing

### Definition and Philosophy

**Fuzzing** (or fuzz testing) is an automated testing technique that provides **invalid, unexpected, or random** inputs to a program and observes whether it crashes/throws exceptions.

**Typical types of fuzz inputs:**

- Very long or completely blank strings
- Maximum and minimum values for integers
- Null characters, newline characters, semicolons
- Format string values (`%n`, `%s`...)

> **Essence of fuzzing:** _"Create random inputs, and see if they break things."_

**Why fuzzing is effective:** Programmers typically think in terms of **logical/valid inputs** when writing code. Fuzzing finds inputs that programmers didn't think of.

### Fuzzing Phases (Process)

```
1. Identify target(s)       → Which program/function needs fuzzing?
2. Identify inputs          → Where do inputs come from? File, network, stdin?
3. Generate fuzzed data     → What method to use for generating inputs?
4. Execute fuzzed data      → Run the program with fuzzed inputs
5. Monitor for exceptions   → Watch for crashes, exceptions, timeouts
6. Determine exploitability → Can this crash be exploited?
```

**Core problem:** Brute-force fuzzing with random inputs takes a very long time to find complex bugs hidden deep in the program. **Central question:** How to generate fuzzed data intelligently?

### 5 Methods for Generating Fuzzed Data

#### 1. Mutational Fuzzing (Mutation-based)

**Idea:** Start from a valid input (seed), apply random transformations to create variants.

**Does not require** understanding the format/structure of the data.

**Typical mutations:**

- **Bit flipping:** Randomly flip 1 or more bits
- **Byte substitution:** Replace random bytes
- **Append random data:** Append random data to the end

```
Input:  <test>Lets Fuzz</test>
         ↓ Bit Flipping
Output: <tes_>L' t$ F) zZ</teSt_
```

#### 2. Generational Fuzzing (Generation-based)

**Idea:** Understand the file format/protocol, create inputs **from scratch** according to the known structure.

**Requires** understanding the format to model the data structure → create inputs that are structurally valid but contain unusual edge cases.

**Example: Peach Fuzzer for HTTP protocol**

- Create an XML file fully describing the HTTP request structure (method, URI, headers, body...)
- Fuzzer generates inputs according to this model, systematically testing every field with edge cases

> [!tip] Comparison: Mutational vs Generational **Mutational:** Easy to set up (only needs a valid seed), but may create completely malformed inputs → rejected early before testing complex code. **Generational:** Costly to set up the model, but creates inputs that are "valid enough in format to be processed" → tests deeper code.

#### 3. Feedback-based Fuzzing

**Idea:** Instrument the program to **collect coverage information** from each test case. If an input increases coverage → add it to the seed corpus for further mutation.

**Loop:**

```
Generate Test Cases → Execute → Collect Coverage Feedback → Repeat
```

**AFL (American Fuzzy Lop)** is the most prominent tool:

- **Mutation-based:** Starts from a seed, builds test cases through mutation
- **Grey-box:** Uses lightweight program instrumentation (not heavyweight constraint solving)
- **Fitness function:** Code coverage — inputs that increase branch coverage are kept

**AFL has found critical bugs** in: PHP, OpenSSL, Firefox, and many other major free software projects.

#### 4. Evolutionary Fuzzing

**Idea:** Use evolutionary algorithms (Genetic Algorithm, Simulated Annealing...) to **evolve** the test suite toward increasing coverage.

**Transforms the test generation problem into an optimization problem.**

#### 5. White-box Fuzzing

Uses symbolic execution or constraint solving to generate targeted inputs — details in Week 9.

---

## Part IV: Genetic Algorithm (GA) for Fuzzing

### Biological Basis

GA simulates the process of **natural evolution** (survival of the fittest). Invented by John Holland for testing in the early 1970s.

**Mapping from biology to testing:**

|Biology|Testing|
|---|---|
|Chromosome|Test input (individual)|
|Gene|A part of a test input|
|Population|Set of test cases being evolved|
|Fitness|How "good" a test input is (e.g., coverage achieved)|
|Generation|One iteration of evolution|

### General GA Algorithm

```
1. randomly initialize population(t=0)
2. determine fitness of population(t)
3. Repeat:
   a. select parents from population(t)         ← Selection
   b. perform crossover → population(t+1)        ← Crossover/Recombination
   c. perform mutation of population(t+1)        ← Mutation
   d. determine fitness of population(t+1)
   Until best individual is "good enough"
```

### Three Genetic Operators

#### Selection Operator

**Idea:** Prioritize better individuals (higher fitness) to "pass on their genes".

**Tournament Selection** (typical):

1. Randomly choose `k` individuals from the population
2. The individual with the highest fitness in the tournament is selected as a parent
3. Repeat to select the second parent

**Fitness function in the slide example:**

```java
static int getFitness(Individual individual) {
    int fitness = 0;
    for (int i = 0; i < individual.size(); i++) {
        fitness -= Math.abs(individual.getGene(i) - solution[i]);
    }
    return fitness; // Closer to 0 is better
}
```

Fitness = **accumulated difference** — the total distance between each gene of the individual and the solution. The closer fitness is to 0, the better the individual.

#### Crossover Operator (Recombination)

**Idea:** Combine "genes" from two parents to create offspring.

**Single-point crossover:**

```
Parent 1: AAAA|BBBB    (cut at a random point)
Parent 2: CCCC|DDDD
             ↓
Offspring: AAAA|DDDD   (first half from P1, second half from P2)
```

The offspring is a **random combination** of the two parents.

#### Mutation Operator

**Idea:** With a small probability, randomly change some genes of the offspring.

**Purpose:**

- Maintain **diversity** in the population
- Prevent **premature convergence** (when all individuals become identical → stuck at a local optimum)
- Mutation alone = random walk; mutation + selection = directed evolution

```
Offspring: AAAA|DDDD
                ↓ Mutate gene at a random position
Result:    AAXA|DDDD   (3rd gene mutated to X)
```

### AFL Mutation Strategy (Specifics)

AFL uses specific mutations:

- **Walking bit flips:** Flip 1–4 consecutive bits
- **Walking byte flips:** Flip 8-, 16-, or 32-bit consecutively
- **Simple arithmetics:** Increment/decrement integer values in the input file
- **Known integers:** Replace integers with a hardcoded set: `-1, 0, 256, 1024, INT_MAX-1, INT_MAX`

### Example: Evolve a 64-Character Palindrome

**Problem:** Use GA to generate a 64-character string that is a palindrome.

**Chromosome:** A 64-character string. **Fitness function:** Number of matching symmetric character pairs:

```
F(S) = Σ match(S[i], S[63-i]) for i in [0, 31]
```

Maximum fitness = 32 (all 32 pairs match = perfect palindrome).

**Operators:**

- **Selection:** Tournament selection
- **Crossover:** Single-point crossover at a random index
- **Mutation:** With probability `p_m ≈ 0.01`, replace the character at each position with a random ASCII character

---

## Part V: Post-Fuzzing Analysis

When the fuzzer finds a crash, additional questions need to be answered:

1. **Input minimization:** Can the input be reduced to a simpler form that still causes the crash? (Easier to debug)
2. **Deduplication:** Do two different inputs reveal the same bug? (Avoid fixing the same bug multiple times)
3. **Root cause analysis:** What is the root cause of the crash? (The bug may be observable far from its origin point)
4. **Exploitability assessment:** Can this crash be exploited?
    - NullPointerException → Probably **not** exploitable
    - Buffer overflow → Probably **yes** exploitable

---

## Part VI: Comparison of Penetration Testing vs Fuzzing

|Criteria|Penetration Testing|Fuzzing|
|---|---|---|
|**Automation**|Semi-automated (with tool support)|Fully automated|
|**Knowledge required**|High (requires expertise)|Low (brute-force) to Medium (evolutionary)|
|**Vulnerability types**|Broad — includes logic flaws, config, social engineering|Primarily: crashes, memory corruption, input handling|
|**False positives**|None (real results)|None (real results)|
|**False negatives**|Yes (cannot find everything)|Yes (cannot cover the entire input space)|
|**Scale**|Suitable for a few critical components|Can scale with automation|
|**When to use**|Pre-release, compliance, audit|Continuous development, CI/CD|

---

## Exercises from Slides

### Exercise 1: Instrument for Statement Coverage with Minimal Overhead

**Problem:** Instrument code to measure statement coverage with minimal overhead. If branch 1 is known to be visited the most, then branch 2, then branch 3, how should you optimize?

> [!tip] Hint **Core idea:** You don't need to instrument all branches. If there are N branches and you instrument N-1 branches, you can **infer** the last branch from the fact that the N-1 branches were not triggered.
> 
> **Performance optimization:** Leave the most frequently visited branch (branch 1) **uninstrumented** — it is implicitly inferred. Only instrument the less common branches (branch 2, 3). Result: 80% of calls have no overhead at all, only the remaining 20% of calls trigger probe execution.

### Exercise 2: GA to Generate a 64-Character Palindrome

**Problem:** Modify a Genetic Algorithm to evolve any 64-character palindrome.

> [!tip] Solution hint (summary) **Chromosome:** Array of 64 chars. **Fitness:** `Σ match(S[i], S[63-i])` for i in [0,31], max = 32. **Selection:** Tournament. **Crossover:** Single-point. **Mutation:** With `p_m = 0.01`, replace random char. Terminate when fitness = 32.

---

## Summary & Takeaways

- **Pen testing** actively attacks a system to find real vulnerabilities — no false positives but not exhaustive. Requires retesting after every change.
- **OWASP Top 10 (2021):** Broken Access Control (#1), Cryptographic Failures (#2), Injection (#3). Two new entries: Insecure Design and SSRF.
- **Fuzzing** = automatically generate invalid/unexpected inputs → monitor for crashes. Five types: Mutational, Generational, Feedback-based, Evolutionary, White-box.
- ==**AFL is a grey-box fuzzer** — not black-box (it uses program analysis) and not white-box (it doesn't use heavyweight constraint solving). Fitness = branch coverage.==
- **Genetic Algorithm** mapping: chromosome=test input, fitness=coverage, selection+crossover+mutation = evolving the test suite toward increasing coverage.
- **Three GA operators:** Selection (prioritize good individuals), Crossover (combine two parents), Mutation (maintain diversity, avoid local optima).
- **Post-fuzzing:** When a crash is found, minimize the input, deduplicate bugs, determine root cause, and assess exploitability.

## Knowledge Links

- [[Security Testing Foundations]]
- [[Symbolic Execution — Concolic Testing]]
- [[Common Coding Vulnerabilities]]
- [[OWASP Top 10]]
- [[Buffer Overflow Attack]]
- [[AFL American Fuzzy Lop]]
- [[Genetic Algorithm — Optimization]]
- [[Code Coverage Criteria]]
- [[Static Analysis]]

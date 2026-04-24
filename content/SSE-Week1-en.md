---
Date: 28-01-2026
tags:
  - secure-software-engineering
  - software-development-process
  - security-requirements
  - threat-modeling
  - STRIDE
---

# Secure Software Engineering Process

## Overview

Week 1's lecture lays the foundation for the entire Secure Software Engineering course by answering three key questions:
(1) What are the main sources of software insecurity?
(2) What phases does the software development process consist of?
(3) How is security integrated into each development phase?
The overarching message is that ==security is not a separate step but must be woven into every phase== of the software development lifecycle (SDLC) — from requirements to maintenance. According to a 2007 Deloitte survey, 87% of respondents considered poor software development quality as the top threat, demonstrating that "security is often a software issue."

## Part I: Software and Security — Sources of Insecurity

### Context: Security is a Software Issue

The majority of security incidents are related to software bugs. Famous case studies such as **Heartbleed** (CVE-2014-0160) — a buffer over-read vulnerability in OpenSSL — and **Shellshock** (CVE-2014-6271) — an injection flaw in Bash — are all consequences of programming errors, not hardware design or network configuration flaws.

### 5 Main Sources of Software Insecurity

The slides present 5 main sources, all revolving around "Software Insecurity" at the center:

**1. Complexities in the processing models** Modern software architectures such as web-oriented or service-oriented architecture create many complex layers of interaction. Each layer (frontend, backend, database, API gateway, message queue...) is a potential attack surface. The more components, the more points that can be exploited.

**2. Faulty assumptions** Engineers often make incorrect assumptions about the execution environment, input, or output. For example: assuming input is always valid, that the operating system will always handle memory errors, or that the network is always reliable. These assumptions create vulnerabilities when attackers provide unexpected input.

**3. Flawed design/implementation** This includes: faulty interfaces, missing **input validation**, missing **error handling**, missing **exception handling**. This is the most common source of vulnerabilities — when code doesn't validate input, doesn't handle errors properly, or exposes information through error messages.

**4. Environment vulnerabilities** Risks from **middleware**, **operating system**, **firmware**, and **hardware**. Software doesn't exist in isolation — it depends on a complex technology stack, and vulnerabilities at any layer can affect the entire system.

**5. Unintended interactions** Unexpected behavior between software components, including **third-party integration**. When multiple modules interact, unforeseen states can arise — particularly dangerous with microservice or plugin-based systems.

> [!note] Key Insight All 5 sources relate to **humans** — from designing overly complex architectures, making wrong assumptions, writing buggy code, to not fully understanding the environment and interactions between components. This is why the development process plays a crucial role.

## Part II: Software Engineering Process

### Why Can't We Fully Automate?

The slides pose the question: if most insecurity comes from software, can we use GenAI or fully automate the development process? The answer is **no**, because **Church's Problem** — the problem of automatically synthesizing programs from specifications (program synthesis) — is **undecidable** (cannot be solved by any algorithm) and **unscalable** (doesn't scale for complex systems).

### Software Development Phases (Waterfall)

The **Waterfall** model describes the development process through 6 sequential phases:

```mermaid
graph TD
    A[Requirements] --> B[Analysis]
    B --> C[Design]
    C --> D[Implementation]
    D --> E[Verification]
    E --> F[Maintenance]
```

**1. Requirements:** Gather and define what the system needs to do.
**2. Analysis:** Analyze requirements, resolve conflicts, clarify.
**3. Design:** Architecture design, database, workflow, mock-ups.
**4. Implementation:** Programming, unit testing, integration planning.
**5. Verification:** Code review, static analysis, testing, formal verification.
**6. Maintenance:** Release and ongoing operations.

> [!example] Case Study: Networking App The slides illustrate with an example of developing a networking app:
> 
> - Requirements: 2 weeks (create contact, view contact, import, email, add photo)
> - Analysis: 1 week
> - Design: 3 weeks (database design, mock-up, workflow)
> - Implementation: 1 week
> - Testing: 2 weeks
> - Total: **9 weeks**
> 
> If a design change occurs mid-way → must go back to phase 2 or 3 and restart.

### Limitations of Waterfall

Frederick Brooks once said: _"The Waterfall Model is dead wrong"_. Waterfall is only suitable for projects with **low uncertainty and risk**. For large, complex projects with frequently changing requirements, more flexible approaches are needed.

### Other Development Methodologies

#### Rapid Prototyping

Build a **prototype** to clarify requirements and system scope. Prototypes help stakeholders visualize the product early, but ==a prototype should never become the final system==. After understanding requirements through the prototype, the team starts coding from scratch.

#### Iterative and Incremental Development

The system is built through multiple **iterations** (time-boxed development cycles) and **increments** (testable feature additions). Each iteration improves design and functionality based on continuously updated prototypes, centered around end-user needs.

#### Agile Methodology

The **Agile Manifesto** (agilemanifesto.org) values:

- **Individuals and interactions** over processes and tools
- **Working software** over comprehensive documentation
- **Customer collaboration** over contract negotiation
- **Responding to change** over following a plan

> [!tip] Comparing Rapid Prototyping vs Agile Both use iteration, but differ in nature:
> 
> - **Rapid Prototyping**: Iteration happens at the **design/planning** stage. The prototype is separate from the product — after prototyping, devs code from scratch.
> - **Agile**: Iteration happens at the **development** stage. Creates an **MVP (Minimum Viable Product)** then continuously improves. The MVP is not discarded but updated until it becomes the final product.
> - In other words: Rapid Prototyping focuses on **design practices**, Agile focuses on **software development**.

## Part III: Security in Each Development Phase

### Requirements Phase — Security Requirements

#### Functional vs Non-Functional Requirements

**Functional requirements** describe what the system **must do** — specific behaviors and functions. Example: "The system must allow users to create, read, update, and delete customer profiles."

**Non-functional requirements** describe how well the system **must perform** — quality attributes and operational constraints. Examples:

- Performance: "Handle 1,000 concurrent users with response time < 2 seconds"
- Scalability: "Scale horizontally to support 10,000 users"
- Security: "All transmitted data must be encrypted using AES-256"
- Availability: "99.9% uptime"

> [!warning] Real-World Problem Security requirements are often **not effectively defined**. When they are considered, they are usually developed **independently** from other requirement engineering activities. Functional requirements are typically written while **completely ignoring security aspects**.
> 
> The key question: **"What should the system NOT do?"** — this is precisely when security requirements need to be established.

#### Case Study: Kuber Bank Online (KBO)

The slides illustrate the requirements process through the KBO online banking case study:

**Roles and Functionalities:**

- **Administrator**: View transactions for all accounts, add/delete transactions, review/reply to messages
- **User**: View profile, view account list, view transactions, send messages, view message history

**Lesson from Glossary:** Terminology must be clearly defined. For example: "Is an Administrator also a User?" — this question affects the entire authorization design.

**Lesson from Requirement Description:** Initial requirements are often vague and need to be **expanded**. For example, KBO_Req_01 initially says "Administrator shall access transaction information..." but after expansion:

- Clarified as **manual** access (automation is out of current scope)
- Only **successful transactions** need to be displayed within 48h
- Failed transactions are notified through other channels (out of scope)

Non-functional requirements for KBO_Req_01 include: understandable format, correct account attribution, within 48h timeframe, handling large volumes.

#### Use Case Document and Use Case Diagram

A **Use Case Document** describes a story about how the system and actors will interact to achieve a specific goal. It includes: ID, Name, Precondition, Postcondition, Trigger, Normal flow, Alternative flow.

A **Use Case Diagram** (UML) visually represents use cases, actors, and relationships:

- **Actor ↔ Use Case**: Link between user and functionality
- **Include**: The source use case **necessarily** includes the behavior of another use case
- **Extend**: The target use case **extends** the behavior of the source use case (optional)

**Sequence Diagrams** illustrate the detailed order of interactions between actors over time, using UML lifeline notation.

### Security Requirements Gathering Techniques

#### 1. Attack Patterns

**Attack patterns** are structured collections of methods for finding security-related bugs or flaws. Each pattern is structured by: name (e.g., Heartbleed), type (e.g., Injection Attack), description, attacker intent, motivation...

Popular attack pattern lists: **CVE**, **CWE**, **CERT**, **SANS**.

> [!tip] How to use at the requirements stage Requirements are often too generic because the main focus is functionality. You need to **imagine non-trivial scenarios** and make them more specific from a security perspective.
> 
> **Poor requirement example**: "Server processes requests from clients" (too generic)
> 
> **Good requirement example**: "If the client sends characters from a language that the server doesn't recognize, the server shall return HTTP 415 status code."

#### 2. Misuse and Abuse Cases

These describe how software should **respond to illegitimate use**.

- **Misuse Case**: Analyzes **threats from users/actors** — intentional violations by malicious actors. Focuses on **intent** (attack intention).
- **Abuse Case**: Analyzes **system vulnerabilities** — sets of actions that could cause harm. Does not include intent, focuses on **vulnerability**.

Approaches:

- **Informal**: Brainstorming, consulting security/safety/reliability experts
- **Formal**: Mathematical specification for all illegitimate use cases

#### 3. STRIDE — Threat Modeling Framework

**STRIDE** is a mnemonic that helps developers identify common types of software attacks. It has 6 categories based on the consequences of an attack:

|Threat|Property Violated|Definition|Typical Victims|Example|
|---|---|---|---|---|
|**S**poofing|Authentication|Impersonating another person/system|Processes, external entities, people|Pretending to be Acme.com, winsock.dll, or a police officer|
|**T**ampering|Integrity|Modifying data on disk, network, or memory|Data stores, data flows, processes|Changing a spreadsheet, binary, database; modifying network packets|
|**R**epudiation|Non-Repudiation|Denying having performed an action, or refusing responsibility|Process|"I didn't press the red button", "I didn't order the Ferrari"|
|**I**nformation Disclosure|Confidentiality|Providing information to someone not authorized to see it|Processes, data stores, data flows|Accessing files, emails, databases; leaking filenames, packets, program memory|
|**D**enial of Service|Availability|Consuming resources to make a service unavailable|Processes, data stores, data flows|Using all memory, filling disk, too many connections|
|**E**levation of Privilege|Authorization|Allowing actions beyond authorized scope|Process|Regular user running code with admin privileges; remote user executing code without permissions|

> [!note] Repudiation is the "odd-threat-out" Repudiation differs from the other 5 threats because it extends beyond purely technical scope, into the business logic layer. The core question for system designers is: **"What evidence do you have?"**

#### 4. Threat Trees (Attack Trees)

A **threat tree** is used in threat modeling to identify **how and under what conditions** a threat can be realized.

**How to build one:**

1. Start from an **undesirable outcome** — e.g., a threat from STRIDE
2. Work backwards: record **each direct cause** that could lead to it
3. Continue recursively: add **precursor conditions** for each cause
4. Traverse the tree's leaves to see each **attack combination** that could break security

> [!example] Threat Tree: Tampering with Process
> 
> ```
> Tampering with Process (Root threat)
> ├── Corrupt state (OR)
> │   ├── Input validation failure
> │   ├── Access to memory
> │   └── Tampering with subprocess
> │       ├── Callers
> │       └── Callees
> └── Provide false credentials (OR)
>     ├── Failure to check call chain
>     └── Spoofing external entity
> ```
> 
> Notation: **OR relation** = only one child branch needs to succeed; **AND relation** = all child branches must succeed.

### Design Phase — Security in Design

#### Good Software Design Properties

A good design must ensure: **Completeness** (fully supports requirements), **Stability** (operates reliably), **Flexibility** (adapts to changes, decomposable), **Extensibility** (leverages industry standards, long-lasting), **Scalability** (efficient at all scales).

#### Security in Design — 4 Layers of Defense

1. **Comprehensive functional security architecture**: Security features are fully enabled
2. **Attack resistance**: Contains minimal exploitable security weaknesses
3. **Attack tolerance**: When attacked, system functionality is **not excessively impacted**
4. **Attack resilience**: When an attack succeeds, **consequences are minimized**

#### Security Activities in Design

- **Threat analysis**: Analyzing threats
- **Architectural vulnerability analysis**: Analyzing architectural vulnerabilities
- **Risk likelihood determination**: Determining the probability of risks occurring
- **Risk impact determination**: Determining the severity of impact
- **Risk mitigation planning**: Planning risk mitigation strategies

#### FMEA — Failure Mode and Effect Analysis

**FMEA** is a structured analysis method:

1. Identify **possible security threats** for each component
2. Trace the **consequences** of the threat from the component to the entire system
3. Determine the **severity** and **probability** of each threat

### Implementation Phase — Secure Coding

Most of implementation is **programming**, along with unit testing, system integration planning, and deployment modeling.

From a security perspective, there are two main philosophies:

**Defensive programming**: Ensuring that software continues to function correctly under **unforeseen circumstances**. Check all input, handle all error cases, trust no external data.

**Offensive programming**: A branch of defensive programming that emphasizes that **certain errors should NOT be handled gracefully** — rather than hiding errors, fail loudly (crash immediately) so bugs are discovered and fixed sooner rather than creating undefined behavior.

Reference: CERT Secure Coding Standards (securecoding.cert.org)

### Verification Phase

4 main verification techniques:

|Technique|Description|Advantages|Disadvantages|
|---|---|---|---|
|**Code Review**|Systematic source code examination (peer review)|Flexible — can find many types of bugs|Manual — time-consuming and human-dependent|
|**Static Analysis**|Debugging by analyzing code WITHOUT running the program|Automatic — can scan entire codebase|False positives — reports non-existent bugs|
|**Testing**|Running the program to find bugs|Automatic — finds real bugs|False negatives — misses bugs|
|**Formal Verification**|Proving/disproving correctness using mathematics|Sound/Complete — guarantees accuracy|Heavy-weight, manual effort — very labor-intensive|

> [!note] Important Trade-off No technique is perfect. Code review is flexible but slow. Static analysis is fast but has many false positives. Testing is practical but can miss bugs. Formal verification is the most accurate but the most expensive. ==In practice, a combination of multiple techniques is needed.==

### The Big Picture — 7 Touchpoints for Building Secure Software

The final slides present the **7 Touchpoints** framework (by Gary McGraw), describing how to integrate security throughout the entire SDLC:

|#|Touchpoint|SDLC Phase|
|---|---|---|
|1|Code Review (Tools)|Code|
|2|Risk Analysis (×2)|Architecture & Design + Tests & Test Results|
|3|Penetration Testing|Tests & Test Results|
|4|Risk-based Security Tests|Test Plans|
|5|Abuse Cases|Requirements & Use Cases|
|6|Security Requirements|Requirements & Use Cases|
|7|Security Operations|Feedback from the Field|
|*|External Review|Architecture & Design|

> [!tip] Notable Point **Risk Analysis** appears **twice** — once at the Architecture & Design phase and once at the Tests phase. This emphasizes that risk analysis is an ongoing activity that needs to be performed repeatedly as the system evolves.

## Exercises from the Slides

### Exercise 1

**Prompt:** Write a use case document (for one requirement) of an online banking system.

> [!tip] Hint Choose a specific requirement (e.g., "User views transactions"). Write it completely: ID, Name, Actor, Precondition (user is logged in, has an account), Postcondition (transaction list is displayed), Trigger (user selects "View Transactions"), Normal flow (step by step), Alternative flow (account has no transactions, session timeout...).

### Exercise 2

**Prompt:** Draw a use case diagram with misuse/abuse use cases for a driverless car system.

> [!tip] Hint
> 
> - Main actors: Passenger, Pedestrian, Traffic System, Remote Operator
> - Use cases: Navigate to destination, Detect obstacles, Emergency stop...
> - Misuse cases (with intent): Hacker takes control, Passenger intentionally disables safety system
> - Abuse cases (without intent): Sensor blocked by mud, GPS signal interference, camera blinded by sunlight

### Exercise 3

**Prompt:** Draw a threat tree for stealing data from a web application.

> [!tip] Hint Root: "Steal data from web application". Sub-branches: SQL injection (OR), XSS to steal session (OR), Exploit authentication weakness (OR), Social engineering admin (OR), Physical access to server (OR)... Continue decomposing each branch.

## Summary & Takeaways

- **Security is a software issue**: 87% of threats come from poor software development quality. 5 main sources: processing model complexity, faulty assumptions, flawed implementation, environment vulnerabilities, unintended interactions.
- **SDLC consists of 6 phases**: Requirements → Analysis → Design → Implementation → Verification → Maintenance. Waterfall suits simple projects; Agile is more flexible for complex projects.
- **Security must be integrated into EVERY phase**: Requirements (attack patterns, misuse/abuse cases, STRIDE, threat trees), Design (FMEA, risk analysis, attack resilience), Implementation (defensive/offensive programming), Verification (code review, static analysis, testing, formal verification).
- **STRIDE** is a 6-category threat framework: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege.
- **7 Touchpoints** framework places security touchpoints at each SDLC artifact, with Risk Analysis appearing twice.
- ==There is no silver bullet for security== — a combination of multiple techniques integrated throughout the process is needed.

## Knowledge Links

- [[Common Code Vulnerabilities]]
- [[Defensive Coding C-C++]]
- [[Defensive Coding Java]]
- [[Code Review and Static Analysis]]
- [[Security Testing Foundations]]
- [[Threat Modeling and STRIDE]]
- [[Use Case Diagram and UML]]
- [[Agile Methodology]]
- [[FMEA - Failure Mode and Effect Analysis]]
- [[Attack Patterns - CVE CWE CERT SANS]]

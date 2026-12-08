# Jenkins_Challenge_Day9
Just noted about the each day of learning and noted about jenkins toturail


<!-- 1./ -->

# Day 1: Modern SDLC Explained | Build Automation & Real-World Insights

## Video reference for Day 1 is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 

---

## Table of Contents

---

## Introduction

Welcome to **Day 1 of Jenkins Basics to Production**. Before diving into Jenkins itself, it’s important to understand the **Software Development Life Cycle (SDLC)** and how modern build and automation practices evolved.

In this lecture, we will:

* Explore the phases of the **SDLC**, from requirements to feedback.
* Contrast **Waterfall vs Agile/DevOps**, and why iterative, automated delivery is now standard.
* Learn the difference between **compiled vs interpreted languages**, and what artifacts, runtimes, and dependencies really mean.
* Break down how build processes work in both **containerized and non-containerized workloads**.
* Understand **why build automation matters** and how it prevents “works on my machine” issues.

👉 By the end of this lecture, you’ll have a strong foundation to appreciate **why CI/CD exists** and how tools like Jenkins fit into the bigger picture.

---

## The Software Development Life Cycle (SDLC)

Every software product — whether a simple website or a large-scale banking system — goes through a structured journey called the **Software Development Life Cycle (SDLC)**.


### Phases of SDLC (Modern, Agile/DevOps)

![Alt text](/images/1a.png)

The Software Development Life Cycle defines how ideas move from requirements to running software.
In modern Agile/DevOps, this flow is **iterative, automated, and feedback-driven** rather than a rigid one-way process.


**1. Requirement Gathering** – Define what the system must achieve.

   * *Example:* A bank requests a mobile loan app; analysts capture user workflows, SLAs, audit requirements, and data-privacy constraints.
   * *Production note:* Strong requirements include both:

     * **Functional requirements:** what the system should do (e.g., apply for a loan, approve/reject requests, send notifications).
     * **Non-functional requirements:** how the system should behave (e.g., 99.9% availability, RPO = 15 min, response time <200 ms, GDPR compliance).
     * **Security & compliance needs:** capture standards upfront (PCI DSS, GDPR, ISO 27001, RBI/MAS guidelines) so architecture choices align with regulations.
     * **Environments & workflow expectations:** define that there will be dev, staging, and production environments, and that teams will follow a branching strategy in source control (the *specific approach* is designed in the next phase).

   Capturing these upfront avoids rework and ensures DevOps/SRE can plan for **reliability, compliance, and scalability** from day one.

**2. Design** – Decide how the system should function and interact.

   * *Example:* The team chooses a microservices approach for authentication, loan processing, and payments. APIs and data models are defined, along with retry and failure-handling strategies.
   * *Production note:* Effective design covers both functional and non-functional aspects:

     * **Source control strategy:** define branching models (trunk-based, GitFlow, release branches) early, ensuring teams follow consistent collaboration and merge practices.
     * **Branching policies:** enforce peer reviews, approvals, and CI checks before merges; decide rules for hotfix branches and release stabilization.
     * **Testability & observability:** design services with health endpoints, structured logs, metrics, and distributed tracing.
     * **Environment strategy:** plan for dev, staging, and production parity to reduce “works on my machine” issues.
     * **Scalability & resilience:** build for horizontal scaling, graceful degradation, and fallback mechanisms.
     * **Security boundaries:** define access controls, encryption standards, and compliance zones (e.g., PCI, HIPAA).

**3. Development** – Implement features and functionality as per design.

   * *Example:* Developers work on short-lived Git branches, raise pull requests for **peer code reviews**, run **local unit tests**, and resolve lint/type errors before merging.
   * *Production note:* Modern teams adopt practices that reduce risk and accelerate delivery:

     * **Shift-left security:** catch issues early by running checks during development, not after deployment. This includes **SAST (Static Application Security Testing)** and **SCA (Software Composition Analysis)** to scan source code and open-source dependencies for vulnerabilities.
     * **Trunk-based workflows:** developers commit small, frequent changes to the main branch (“trunk”) instead of maintaining long-lived feature branches. This reduces merge conflicts and keeps integration fast and continuous.
     * **Feature flags/toggles:** release new code behind runtime switches, so unfinished or risky features can be deployed to production without being visible to all users. Teams can gradually enable them for small groups (canary) or quickly disable if issues occur.
     * **Automated checks:** enforce style, quality, and security rules through pre-commit hooks and CI jobs, ensuring consistency before code merges.

**4. Build** – Compile code, resolve dependencies, and create deployable artifacts.
* *Example:* Java applications are built with **Maven/Gradle** into JAR/WAR files; Node.js uses `npm/yarn`; Python pins dependencies with `pip` and lockfiles. Teams may also containerize apps into **Docker images** for portability.
* *Production note:* Reliable builds are the backbone of CI/CD pipelines:

    * **Reproducibility:** enforce lockfiles, pinned versions, and deterministic build scripts.
    * **Artifact storage:** publish outputs to registries (Nexus, Artifactory, container registries) for traceability and rollbacks.
    * **Immutability:** once built, artifacts should not be modified; deploy the same artifact across dev, staging, and prod.
    * **Supply-chain security:** generate SBOMs (Software Bill of Materials), sign artifacts, and scan images for vulnerabilities to prevent compromised dependencies from reaching production.

**5. Testing (Continuous)** – Validation happens throughout, not just once.

* **Unit tests:** smallest logic checks (e.g., loan interest calculation).
* **Integration tests:** modules/services together (e.g., loan ↔ payment).
* **Functional/End-to-end:** full workflow (apply loan → approve → notify).

*Production note:* In modern pipelines, testing extends into staging and production-like environments with multiple safety nets:

* **Smoke tests:** quick deploy checks (homepage loads, APIs return 200).
* **Contract tests:** ensure microservices agree on request/response formats.
* **Performance/load tests:** simulate peak traffic, validate SLAs under stress.
* **Security testing (shift-left & continuous):**

  * **SAST (Static Application Security Testing):** scan source code, compiled artifacts, or even Dockerfile/image layers for insecure patterns and CVEs.

    * *Tools:* SonarQube, Checkmarx, Bandit, Trivy (image layer scanning).
  * **SCA (Software Composition Analysis):** identify vulnerable open-source libraries and base images.

    * *Tools:* Snyk, Anchore, Clair, JFrog Xray.
  * **DAST (Dynamic Application Security Testing):** probe running containers/services for runtime flaws (e.g., XSS, SQL injection, auth bypass).

    * *Tools:* OWASP ZAP, Burp Suite, Nikto.
  * **Runtime/container security (DAST extended):** detect malicious behavior or misconfigurations in live containers.

    * *Tools:* Falco, Aqua Security, Prisma Cloud, Sysdig Secure.
  * **Pen tests (periodic):** human-driven attack simulations, often run before major releases.

**6. Deployment** – Promote software safely across environments.

   * *Example:* Code flows from **Dev → Staging → Prod**. Staging mirrors production for realistic validation, and promotion requires automated checks or manual approvals depending on organizational policy.
   * *Production note:* Modern deployments emphasize safety, speed, and reversibility:

     * **Progressive delivery:** use blue-green or canary releases to minimize blast radius and validate changes with a small user set first.
     * **Infrastructure as Code (IaC):** manage deployments with declarative tools (e.g., Terraform, Helm, Ansible) for consistency and repeatability.
     * **Configuration promotion:** ensure config moves with the build (no “works in staging but fails in prod” surprises).
     * **Rollback & roll-forward playbooks:** automate recovery steps to quickly revert or advance if issues are detected post-deploy.
     * **Post-deploy validations:** run smoke tests, monitoring hooks, and health checks immediately after release to catch regressions early.


**7. Operate & Maintain** – Ensure reliability, security, and efficiency after go-live.

  * *Example:* Patch a loan calculation bug, scale horizontally during festive traffic spikes, rotate secrets and renew TLS certificates.
  * *Production note:* Daily operations involve more than just bug fixes:

    * **Monitoring & alerting:** track metrics, logs, and traces; define SLOs/SLIs; integrate with on-call systems.
    * **Backups & disaster recovery (DR):** ensure data recoverability, run periodic restore drills, validate RPO/RTO targets.
    * **Patch & upgrade cycles:** apply OS/runtime updates, upgrade libraries, rotate keys, and deprecate insecure versions.
    * **Capacity & cost optimization:** right-size infrastructure, use autoscaling, and monitor cloud spend.
    * **Incident response:** follow playbooks, perform blameless postmortems, and feed improvements back into pipelines.

**8. Feedback & Improve (Continuous)** – Learn from signals and evolve the system.

  * *Example:* Collect user feedback through surveys or analytics, monitor feature adoption, review weekly error budgets, and run blameless postmortems. Translate these into backlog items for future sprints.
  * *Production note:* This phase is about **continuous evolution**, not just keeping the lights on:

    * **User feedback loops:** prioritize features and UX fixes based on customer input and usage analytics.
    * **Weekly/iterative improvement cycles:** schedule retrospectives, review incidents, and agree on reliability/efficiency improvements.
    * **Reliability improvements:** recurring issues or SLO breaches feed directly into engineering backlogs.
    * **Security learnings:** vulnerability scans, pen tests, and incident reports inform stronger baselines.
    * **Pipeline and process tuning:** refine CI/CD flows, alerts, and test coverage to reduce noise and improve confidence.


> **Backbone: Source Control (Git)** – All code lives in a Git repo (GitHub/GitLab/Bitbucket). Teams collaborate via branches, pull requests, and reviews; only authorized collaborators can push or merge. CI pipelines are triggered automatically on repo events (push/PR). Version control ensures traceability, auditability, and rollback when needed.

> **Continuous by Design** – Testing, security, and automation are embedded at every stage: unit tests run locally, CI pipelines validate on push/PR, integration tests in staging, smoke tests post-deploy, and monitoring in production. Security is shift-left (SAST/SCA during dev, DAST/container scans during build/deploy), making the pipeline resilient end to end.

---


### Waterfall vs Agile/DevOps

* **Waterfall model** – A traditional, **linear approach** where work flows downward like a waterfall.

  * Each phase (Requirements → Design → Development → Testing → Deployment) must be completed **before the next begins**.
  * Feedback is **delayed** — bugs or design gaps are often discovered only at the end, when fixing them is expensive and slow.
  * Example: A bank builds a new system over 12 months; only at the end of the year do testers (and customers) see the first working product.

* **Agile + DevOps approach** – A **modern, iterative approach** where work is broken into small increments.

  * Developers push **small, frequent changes** rather than big releases.
  * Testing, security, and deployment are **automated** so teams get feedback early (in minutes or hours, not months).
  * Example: Netflix or Amazon push **hundreds of updates daily** — often invisible to end users — making delivery faster, safer, and more resilient.


### Waterfall vs Agile/DevOps – Key Differences

| **Aspect**             | **Waterfall**                              | **Agile/DevOps**                                   |
| ---------------------- | ------------------------------------------ | -------------------------------------------------- |
| **Process Flow**       | Linear, sequential (phase after phase)     | Iterative, continuous, overlapping activities      |
| **Delivery**           | Big-bang release at the end                | Small, frequent, incremental releases              |
| **Feedback**           | Comes late (after testing/deployment)      | Continuous (tests, automation, monitoring)         |
| **Flexibility**        | Rigid; hard to adapt once requirements set | Adaptive; requirements and priorities can evolve   |
| **Risk**               | High — issues found late are costly        | Lower — early detection through automation         |
| **Team Collaboration** | Siloed (handoffs between teams)            | Cross-functional (dev + ops + QA working together) |
| **Examples**           | Year-long banking system project           | Netflix/Amazon deploying updates daily             |


---

### Role of Git in Modern SDLC

In today’s Agile/DevOps workflows, **source code is always stored in a Git repository** (GitHub, GitLab, Bitbucket).

* Developers are added as **collaborators** and push code into branches.
* Changes are reviewed (pull/merge requests) and merged into the main branch.
* From there, automation tools (like Jenkins) can **pull the code**, run builds/tests, and promote it across environments.

This way, Git acts as the **single source of truth** — every change is tracked, versioned, and automatically linked to the build and release process.

---

### From SDLC to Build Automation

In the SDLC we saw that **Build** is one of the critical phases. But why do we even need a build stage? 🤔
The answer depends on the type of programming language being used — **compiled vs. interpreted**.

---


### Compiled vs. Interpreted Languages

![Alt text](/images/1b.png)

#### **Compiled Languages**

* **Source code is translated *before execution*** – a compiler converts human-readable source into either:

  * **Machine code** (e.g., C, C++, Go → `.exe`, ELF binary).
  * **Bytecode** (e.g., Java → `.class/.jar`, C# → `.dll`) which requires a runtime (JVM, .NET CLR).

* **Requires a build stage (compiler + tools)** – compilers (`gcc`, `g++`, `javac`, `go build`) handle translation; build tools (Maven, Gradle, Make, Bazel) orchestrate dependencies, packaging, and tests.
* **Faster execution (runs directly on CPU)** – since the code is already compiled into machine language, there’s no translation at runtime. This makes compiled programs suitable for performance-sensitive workloads (databases, operating systems, trading platforms).
* **Portability**

  * **Non-containerized:** Less portable — binaries are tied to the OS and CPU architecture (e.g., Linux x86\_64 binary won’t run on Windows ARM without recompilation). You also need the correct runtime/middleware (e.g., JVM, .NET CLR).
  * **Containerized:** More portable — once the artifact (e.g., `.jar`, `.exe`) is baked into a container image with its runtime and dependencies, the image can run consistently across environments (as long as a compatible container runtime exists).
* **Code is hidden (not directly visible)** – when you install an app on your laptop, mobile device, or even use a container image, you typically only see the compiled binary. The original source code is not shipped, which provides a layer of intellectual property protection.
* **Examples:** Java (compiled to bytecode, then run on the JVM), C/C++, Go, Rust.

---

#### Java Artifact Formats


When working with **Java applications**, you’ll often encounter different **artifact formats**. As DevOps/SRE engineers, it’s important to understand these at a **high level**, since they directly affect **how applications are deployed and what middleware/runtime is required**.

The most common formats are **`.jar`**, **`.war`**, and **`.ear`**, each serving a different purpose — from standalone apps to web apps to full enterprise systems. There’s also a fourth type, the raw **`.class`** file (bytecode produced by `javac`), which is typically an **intermediate step** and only used in advanced scenarios, not something you usually deploy directly.


| **Artifact**                         | **What it Contains**                                         | **Needs Runtime?** | **Needs Middleware?**           | **Where it Runs**                                 | **Real-world Example**             |
| ------------------------------------ | ------------------------------------------------------------ | ------------------ | ------------------------------- | ------------------------------------------------- | ---------------------------------- |
| **`.jar`** (Java ARchive)            | Compiled `.class` files + metadata + libraries               | ✅ JVM              | ❌ Not required                  | Directly with `java -jar app.jar` or as a library | Spring Boot microservice           |
| **`.war`** (Web Application Archive) | Web components (servlets, JSPs, HTML, static files, configs) | ✅ JVM              | ✅ Yes (Servlet container)       | **App servers** like Tomcat, JBoss, WebLogic      | Legacy HR portal on Tomcat         |
| **`.ear`** (Enterprise Archive)      | Multiple modules: `.war` + `.jar` (EJBs, services)           | ✅ JVM              | ✅ Yes (Full Java EE app server) | WebLogic, JBoss EAP, WebSphere, GlassFish         | Banking/insurance enterprise suite |

---

#### **Interpreted Languages**

* **Source code is executed by an interpreter at runtime** – no binary is generated beforehand; instead, the interpreter (like Python, Node.js, PHP runtime) reads and executes the code line by line.
* **Generally no explicit build step** – developers can write and run scripts directly, though packaging/dependency management is still needed for production.
* **Slower execution (line-by-line interpretation)** – since translation happens during runtime, interpreted languages usually have a performance penalty compared to compiled ones.
* **Portability**
  * **Non-containerized:** Portable *only if* the correct interpreter and dependencies are installed on the host. A Python script may run on Linux, Windows, or macOS — but only if the right Python version + required libraries (`pip install`) are present.
  * **Containerized:** Highly portable — the base image (e.g., `python:3.11-slim`, `node:20-alpine`) ensures the interpreter and dependencies are pre-packaged. The same image will run consistently across dev, staging, and production.
* **Code is visible (shared as scripts)** – when you distribute a Python, JavaScript, or Ruby program, you’re often sharing the raw source code (e.g., `.py`, `.js`, `.rb` files). Anyone with access can read or modify it unless you obfuscate or package it. In containerized workloads, images built with interpreted languages typically **embed the source code inside the image**, making it directly visible unless extra steps (obfuscation, bytecode compilation, packaging) are taken.
* **Examples:** Python, JavaScript (Node.js), PHP, Ruby, Perl.

> ⚡ *Note:* Modern engines (like V8 for Node.js) use **JIT compilation** to speed up execution. This blurs the line, but source code is still required at runtime, so JavaScript is generally treated as an interpreted language.

---

### Build Processes in the Real World (DevOps/SRE Lens)

![Alt text](/images/1c.png)

As DevOps/SRE engineers, you’ll mostly be deploying **containerized workloads**. These workloads are built on top of applications written in either **compiled** or **interpreted** languages. To understand how containers (or even non-containerized apps) are prepared for production, it’s important to know **what exactly gets packaged and shipped**.

Before diving into compiled vs. interpreted builds, let’s clarify some **key terms** that appear in every build process:

* **Artifact** → the tangible build output that results from a build step.
  *Examples:* `.jar`, `.war` (Java), `.exe` (Windows apps), `a.out` (C), Go binary.

* **Runtime** → the execution environment required for running your app.

  * For compiled languages: **JVM** (Java), **.NET CLR** (C#), **libc/glibc** (C/C++).
  * For interpreted languages: the **interpreter itself** (Python, Node.js, Ruby).
    👉 Think of runtime as the “engine” — it provides the instructions or system calls your program needs.

* **Middleware** → additional layer between runtime/OS and your application that provides extra services your code relies on.

  * Examples: **Tomcat, JBoss, WebLogic** (for Java `.war`/`.ear` apps).
  * Why “middleware”? Because it sits *in the middle* — your app doesn’t implement HTTP request handling, connection pooling, or transaction management; the middleware does it for you.

* **Dependencies** → external libraries, frameworks, or modules needed for your app’s logic.
  *Examples:* Spring Boot (Java), Flask/Django (Python), Express (Node.js).

👉 Together, these three — **artifact, runtime, and dependencies** — form the **backbone** of any workload. How they’re prepared and combined differs between **compiled** and **interpreted** languages, and between **containerized** and **non-containerized** environments.

**Note on End-User Installations**
When end-users install applications on their laptops or servers, the **installer package** typically includes everything needed — binaries, runtimes, and required dependencies — so the app runs out of the box. In cases where dependencies might conflict or cannot be bundled (e.g., licensing, system-level requirements), the application owner will **explicitly document prerequisites**.

* Example: *“This application requires Java 17 or above”* — here, the installer assumes the correct JVM is already present on the system.

👉 This ensures consistency: either the installer bundles the full runtime stack, or the owner specifies **exact versions** the user must install before running the app.

---

### Compiled Languages – Two-Step Build

Compiled languages always require a **compilation step** before deployment. Source code is translated into machine-readable artifacts (`.jar`, `.war`, `.exe`, binaries), which are then deployed either onto **VMs/servers** or **container images**.

---

#### Containerized Workloads: Compiled Languages

![Alt text](/images/1d.png)

* **Step 1: Application Build**

  * Source code is compiled into an artifact using compilers (`javac`, `gcc`, `go build`) orchestrated by build tools (Maven, Gradle, Make).
  * Output formats: `.jar`, `.war`, `.exe`, or single binary.

    | **Language** | **Compiler**          | **Common Build Tools**       | **Artifact Format**          |
    | ------------ | --------------------- | ---------------------------- | ---------------------------- |
    | **Java**     | `javac`               | Maven, Gradle                | `.class`, `.jar`, `.war`     |
    | **C**        | `gcc`, `clang`        | make, CMake                  | Executable (`a.out`, `.exe`) |
    | **C++**      | `g++`, `clang++`      | CMake, Bazel                 | Executable / `.so`, `.dll`   |
    | **Go**       | `go build` (built-in) | Go modules (built-in), Bazel | Single binary executable     |


* **Step 2: Container Image Build**

  * A Dockerfile copies the artifact into a base runtime image:

    ```dockerfile
    FROM openjdk:17-jdk-slim
    COPY app.jar
    ```
  * The resulting image is **slim, immutable, and production-ready** — containing only what’s needed to run (artifact + minimal runtime).
  * Benefits: smaller attack surface, secure and reproducible deployments.
  * Additional enterprise practices: **artifact signing, SBOMs (Software Bill of Materials), image scanning**.

---

#### Non-Containerized Workloads: Compiled Languages

![Alt text](/images/1e.png)

* **Step 1: Application Build**

  * Just like in containers, compilers + build tools produce an artifact (`.jar`, `.war`, `.exe`, binary).

* **Step 2: Deployment onto VM/Server**

  * The artifact is deployed directly to a host or application server.
  * **Dependencies must already exist** on the VM:

    * **Runtimes** → JVM (for Java), .NET CLR (for C#), libc/glibc (for C/C++).
    * **Middleware** → Application servers like Tomcat or JBoss (for `.war` deployments).
  * Risks: **configuration drift** — different environments may have mismatched versions of runtimes or middleware.
  * Ops teams often standardize runtimes and use automation tools (Ansible, Puppet, Chef) to enforce consistency.

---

#### Key Takeaway

* **Compiled languages → 2-step process**:

  * **Build application artifact → Deploy artifact** (into container image or directly on VM).
* **Containerized builds** ensure slim, immutable images with predictable behavior.
* **Non-containerized builds** depend heavily on the target VM’s runtime/middleware setup, which is prone to drift if not managed carefully.

---

### Interpreted Languages – One-Step Build

Unlike compiled languages, interpreted languages don’t have a separate “compile → artifact” stage. The **source code itself is executed directly by the interpreter (which acts as the runtime)**. But a *build step still exists* — not for compilation, but for **assembling a consistent execution environment** (runtime + dependencies + code).

---

#### Non-Containerized Workloads

![Alt text](/images/1g.png)

* **Source code runs directly on the host** through the interpreter (e.g., `python script.py`, `node app.js`, `ruby server.rb`).
* The **runtime/interpreter must already exist** on the VM/server (Python, Node.js, Ruby, etc.).
* **Dependencies** are installed and version-locked using package managers:

  * Python → `pip install -r requirements.txt`
  * Node.js → `npm install`
  * Ruby → `gem install`
* To avoid conflicts between projects, **per-project isolation tools** are used:

  * **venv (Python Virtual Environment):** Creates a project-specific folder with its own Python binary + libraries. Example: Project A runs Django 3.2, Project B runs Django 4.0 — both coexist safely.
  * **nvm (Node Version Manager):** Allows multiple Node.js versions. Example: One app runs Node.js 14, another runs Node.js 20; switch seamlessly per project.
  * **rbenv (Ruby Environment):** Manages multiple Ruby versions side by side (e.g., Ruby 2.7 vs 3.2).

⚠️ Without proper isolation, apps may break across laptops, QA servers, or production due to mismatched runtimes or dependency versions.

---

#### Containerized Workloads
![Alt text](/images/1f.png)
* The **runtime comes from a base image** — e.g., `python:3.11-slim`, `node:20-alpine`, `ruby:3.2`.
* A **Dockerfile** defines the build process:

  ```dockerfile
  FROM python:3.11-slim
  COPY source .
  RUN pip install -r requirements.txt
  ```
* Step 1: **Image Build** → packages source code + dependencies + runtime into a container image.
* Step 2: **Deploy Containers** → that image is run consistently across dev, staging, and production.
* This guarantees **consistency** (no “works on my machine” issues), but note:

  * Code is visible inside the image.
  * Enterprises may apply **obfuscation, packaging, or runtime controls** to reduce source code exposure.

---

#### Key Takeaways

* **Build ≠ compilation** in interpreted languages.
* Instead, build = **preparing the execution environment** (runtime + dependencies + code).
* **Non-containerized:** Relies on interpreters + package managers + isolation tools.
* **Containerized:** Encapsulates runtime, dependencies, and code into an immutable container image.
* Tradeoff: Containers simplify reproducibility but still expose the source code.


---

### Why Build Automation Matters

Writing code is only half the job. To actually run in production, applications need to be **prepared into a deployable form** — whether that’s a compiled artifact (`.jar`, `.exe`, Go binary) or an interpreted app with its dependencies packaged (`pip`, `npm`, `gem`).

If this step is done **manually**, every developer may use different commands, dependency versions, or environments. That leads to unpredictable results — the classic *“works on my machine”* problem. In production, these mismatches cause outages, bugs, or inconsistent behavior.

👉 **Automation fixes this** by making builds **reproducible, traceable, and environment-agnostic**. A properly automated build process ensures:

* The same steps run everywhere (dev, staging, prod).
* Artifacts and dependencies are version-locked.
* Results are predictable and safe to promote.

---

## Conclusion

In this session, we shifted our focus from just *writing code* to what it takes to actually **deliver software reliably in production**.

* We saw how **Waterfall** created late feedback loops, while **Agile + DevOps** enable fast, iterative delivery.
* We learned that **compiled languages** produce artifacts (e.g., `.jar`, `.exe`, binaries), while **interpreted languages** rely on interpreters/runtimes but still require environment setup.
* We explored how these differences affect **non-containerized deployments** (direct to VMs/servers) versus **containerized workloads** (Docker images).
* Finally, we established why **automation is critical** — to ensure builds are consistent, reproducible, and environment-agnostic.

This sets the stage for **Day 2**, where we’ll dive into **Continuous Integration, Testing, Delivery, Deployment, and Monitoring**, and begin to see **how Jenkins brings all of this together**.

---

---

<!-- 2/. -->

# Day 2: CI/CD Explained | How Pipelines Work & Branching Strategies

## Video reference for Day 2 is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 


## Introduction

Welcome back to **Jenkins: Basics to Production — Day 2**.
In previous lecture, we answered *why* reliable builds matter. Today we connect that to the bigger picture: **how code travels from a laptop to Production** using **Git, CI/CD, and environment promotions**, and **where Jenkins fits**.

**By the end of this lecture you’ll be able to:**

* Explain the core “continuous” terms: **CI, CT, CD, CDp, CM** (and how they differ).
* Compare **GitFlow** vs **Trunk-based** workflows and know when each is used.
* Read the **promotion diagrams** and narrate the steps (Feature → Dev → Stage → Prod).
* Defend the principle **“build once, promote the same digest.”**
* Describe **branch protection** and **PR status checks** that gate merges.
* Place **Jenkins** in the flow: what it triggers, builds, publishes, and promotes.


---


## Git & Branching: The Essentials for CI/CD

![Alt text](/images/2a.png)

### What is Git?

**Git** is a **distributed version control system (DVCS)**. It lets many people work on the same codebase, track every change, and safely move back and forth in history. Because it’s *distributed*, every developer’s laptop has the full repo history—so you can branch, compare, and commit offline, then sync to a shared **remote** later.

* A **commit** is a saved snapshot of your changes with a message and unique ID (SHA).
* **Push** sends your local commits to the remote so others can review them.
* **Pull** brings down new commits from the remote so your laptop is up to date.

---

### Where to host your Git repo (remotes)

You use `git` locally, then push to a hosting service for collaboration, reviews, and CI/CD.

* **Cloud hosts:** **GitHub**, **GitLab**, **Bitbucket**
* **Provider suites:** **Azure Repos** *(some teams also use AWS CodeCommit / the former GCP CSR; most new teams standardize on the hosts above)*
* **Self-hosted:** **GitLab CE/EE**, **Gitea**, **Gerrit**, **SourceHut**

These add PR/MR reviews, permissions, issue tracking, runners, and CI/CD integrations (e.g., Jenkins).

---

### What are branches?

A **branch** is a lightweight pointer (a moving label) to a line of work.

* **`main`** (or `master`): the trunk, source of truth
* **Feature branches:** short-lived work, e.g., `feature/topup-loan`
* **Environment/release branches (GitFlow):** `dev`, `stage`, `prod` (or `release/x.y`)

You commit on your branch, then propose merging into a **protected** branch.

---

### What is a PR/MR?

A **Pull Request (PR)** / **Merge Request (MR)** is a **proposed change** from one branch into another with **review + automated checks**.

* Open PR → reviewers comment/approve → CI runs (build/tests/scans) → **status** posts (green/red)
* **Green** enables the merge; **red** blocks it until you fix and push again
* Names vary: GitHub/Azure/Bitbucket use **PR**; GitLab uses **MR** (same idea)

---

### Protected branches & status checks

Protect important branches (`main`, `stage`, `prod`) so they stay clean and deployable:

* **PRs only + required reviews:** You can’t push straight to `main`/`prod`; you **open a PR** and get **approvals** (e.g., **1** for `main`, **2** for `prod`).
  *Example:* Varun opens a PR → Seema approves → only then can it merge.

* **CI must pass (green checks):** The PR won’t merge unless **build**, **unit tests**, and a **quick security scan** are green.
  *Example:* “build”, “tests”, “sec-scan” all show ✅; if any is ❌, fix and push again.

* **Up-to-date with base:** The PR must include the **latest `main`/`prod`** before merging.
  *Example:* `main` moved while your PR was open → click **Update branch** (or rebase), CI re-runs, then merge.


---

### How Git fits CI/CD (quick mental model)

* **Git** stores changes (commits/branches).
* **CI** runs on pushes/PRs to **build & test automatically** and post a status that **gates merging**.
* **CD** promotes the **built artifact** through **Dev → Staging → Prod**, with approvals/rollouts depending on your branching strategy (GitFlow vs Trunk-Based).

---

### Quick glossary

* **Commit:** snapshot + message; identified by a **SHA** (e.g., `9f3c2e7`)
* **Tag/Release:** human label for a commit (e.g., `v1.4.3`) used for packaging/changelogs
* **Merge vs Rebase:** both integrate history; *merge* creates a merge commit, *rebase* rewrites your branch onto a new base (cleaner history—use carefully)
* **Clone / Pull / Push:** copy a remote repo; fetch/merge updates; publish your commits
* **Fork:** your own copy of someone else’s repo (common in open source) → PR back



---

## Continuous Practices in DevOps

Modern DevOps isn’t just about writing code—it’s about moving changes **from laptop → production → monitoring** in a **continuous loop**, learning from what’s running, and repeating.

### What is CI/CD?

* **Continuous Integration (CI):** automatically **builds and tests every change** as soon as it hits Git, then posts a green/red status that **gates the merge**.
* **Continuous Delivery/Deployment (CD):** automatically **promotes and deploys the CI-built, immutable artifact** across environments (Dev → Staging → Prod) using environment-specific config, gates, and rollout strategies.
  **CD** typically requires a human approval for Prod; **CDp** deploys to Prod automatically once checks pass.

> Note: Some teams add “release metadata” in CD (tagging, signing, SBOM attach), but they still **don’t rebuild**—the artifact digest stays the same.

--- 

### The core “continuous” practices (10,000-ft view)

![Alt text](/images/2b.png)

#### 1. Continuous Integration (CI)

* **Build & test every push/PR automatically.** Each commit/PR kicks off a pipeline that checks out code, installs deps, and runs scripted steps without human action.
* **Fast checks enforce merge protection on the branch.** CI posts green/red status on the PR; branch protection enables Merge only when CI is green, keeping `dev/main` clean.
* **Compile, unit test, quick security/dependency scans.** Keep it lean (\~10–15 min): compile/package, unit tests, lint, and quick SAST/SCA or dep checks to catch obvious breakages early.
* **Tools:** Jenkins, GitHub Actions, GitLab CI.

#### 2. Continuous Testing (CT)

* **Testing across the pipeline, not just CI.** CT is the umbrella: it includes CI’s quick checks plus broader tests run before deploy and after deploy.
    >**Pipeline:** an automated, repeatable sequence of steps—**checkout → build → test → package → (publish/deploy)**—triggered by a push/PR to validate and deliver changes.
* **Add integration, API/UI, performance, security suites.** Contract/API tests, UI end-to-end flows, load/perf, and security (DAST) validate behavior beyond unit scope.
* **Run pre-merge, pre-deploy, and post-deploy smoke/synthetics.** Gate releases with deeper suites and verify live systems with smoke/synthetic monitors.
* **Tools:** JUnit/TestNG, Cypress/Playwright, Postman/Newman, JMeter/k6, OWASP ZAP.

#### 3. Continuous Delivery (CD)

* **Keep `main` always deployable with versioned artifacts.** Every green build is a shippable artifact tagged and traceable (build once, run everywhere).
* **Promote the same artifact across environments.** Move the exact image/JAR through Dev → Staging with config only; no rebuilds, fewer surprises.
* **Use human approvals/gates before production.** Releases become a decision (not a project) with checks, sign-offs, and change records.
* **Tools:** Jenkins Pipelines, GitHub Actions Environments, GitLab CI/CD.

#### 4. Continuous Deployment (CDp)

* **Auto-deploy to production when all checks pass.** No manual approval—pipelines push straight to prod after green signals.
* **Use progressive delivery for safety.** Canary/blue-green rollouts and feature flags reduce blast radius and enable quick enable/disable.
* **Rollback fast on bad signals.** Health checks and KPIs/SLOs trigger automated rollback or flag-off to restore service quickly.
* **Tools:** Argo CD, Flux, Spinnaker (feature flags: LaunchDarkly/Flagsmith optional).

#### 5. Continuous Monitoring (CM)

* **Observability:** The three pillars are **metrics, logs, and traces**—your raw **telemetry/signals**. Observability is useful only when you **apply rules** (alerts, SLOs, dashboards) to turn those signals into action.

    * **Collect telemetry (metrics, logs, traces) continuously—and make it actionable with rules (alerts/SLOs), not just raw data.** Instrument apps/infra to see behavior in real time.

* **Visualize health and manage SLOs/error budgets.** Dashboards + alerting highlight regressions and user impact early.
* **Close the loop: findings feed back into CI/CT.** Incidents and trends create tests, rules, and guardrails for the next change.
* **Tools:** Prometheus/Grafana, Elastic Stack (ELK), Datadog, New Relic.


> **Mental model:** CI runs the **fast, merge-gating subset** of tests/scans; CT is the **lifecycle umbrella** for all testing. CD keeps releases **always ready**; CDp **ships automatically**; CM **watches everything** and informs the next change.

> **Mental model:** **CI proves a change is safe to merge. CT widens the safety net. CD keeps releases always ready. CDp ships automatically. CM watches everything and informs the next change.**

---

## Continuous Integration (CI)

**Continuous Integration (CI)** means **every code change is automatically built and tested as soon as it’s pushed to Git**.
A CI server (e.g., Jenkins) checks out the exact commit, installs dependencies, compiles/packages the app, and runs fast automated checks (unit tests + basic static scans).
It then **posts a status back to your Git platform** (green = pass, red = fail). With **branch protection** on, **red checks block** and **green checks allow** the merge—keeping `main`/`dev` clean and deployable.
We integrate **small, frequent changes** via **pull requests** into protected branches; **CI gates the merge** so only healthy code lands.

> **Note:** “Pull Request (PR)” and “Merge Request (MR)” mean the **same thing**—a proposed change from one branch into another with review + CI checks.
> **Examples:** GitHub/Azure Repos/Bitbucket say **PR**; GitLab says **MR**. We’ll use **PR** generically.

---

### Where CI fits in your **branching strategy**

**GitFlow-based** and **Trunk-based** are **branching strategies**—i.e., version-control workflows that define **how teams use Git branches** to integrate code and ship releases. CI (build → test → status) works in both; what changes is **where** CI triggers and **how** code/artifacts move between environments.

![Alt text](/images/2c.png)

1. **GitFlow-Based CI/CD: Environment Branches**
    * **Model:** Multiple long-lived branches mirror environments (**`dev` → `stage` → `prod`**).
    * **Flow:** Devs merge feature branches into `dev`, then raise **promotion PRs** `dev→stage` and `stage→prod`.
    * **CI:** Runs on **every PR** (feature→dev and env→env) to gate merges with green/red checks.
    * **Build:** Build once when the change is approved into `dev`; publish image + digest.
    * **Promotion:** Use PRs `dev→stage` and `stage→prod` that **deploy the same digest**; CI on those PRs gates the merge.
    * **Governance:** Strong branch protection, required reviews/approvals, clear audit trail at each hop.
    * **Trade-offs / Fit:** More merges and coordination; risk of branch drift. Common in **regulated/enterprise** and **release-train** setups.

2. **Trunk-Based CI/CD: Environment Promotions**
    * **Model:** Single long-lived **trunk (`main`)** as source of truth; **short-lived feature branches**.
    * **Flow:** Small PRs → **CI on PR into `main`** (tests the merge result) → **build once after merge** → **promote same artifact** through **Dev → Staging → Prod** (no env-branch merges).
    * **Build:** Build once on merge to `main`; publish image + **immutable digest**.
    * **Promotion:** Update the **same digest** in Dev → Staging → Prod via pipeline stages **or** GitOps PRs in an env-config repo (**no rebuild; config only**).
      > Key point: **Both strategies should “build once, promote many.”** Trunk-based differs in *branching* (single `main`, no env branches in the app repo), not in the artifact policy.
    * **Governance:** Lean process with protected `main`, required checks; Prod uses approvals, progressive rollout, and rollback.
    * **Trade-offs / Fit:** Requires discipline (small PRs, solid tests); rewards with **fewer merges and faster feedback**, ideal for **microservices/SaaS**.

Great point—here’s a cleaned-up mental model that reflects that:

> **Mental model:** In **both** styles you **build once and promote the same artifact**.
> **GitFlow:** uses **environment branches**; promotions are **PRs between branches** (dev→stage→prod) that deploy that artifact.
> **Trunk-Based:** keeps all code in **`main`**; promotions **update env config** (pipeline/GitOps) to deploy that artifact—**no env-branch merges**.

> We’ll dive into both next and show exactly where CI and CD plug in.

**Also seen in the wild (beyond these two):**

* **GitHub Flow (lightweight):** `main` + short feature branches; frequent deploys from `main` (common in SaaS/web).
* **Release Branching / Release Trains:** cut `release/x.y` to stabilize while `main` advances; cherry-pick hotfixes (mobile/desktop, SDKs).
* **Forking Workflow:** contributors work in personal forks → PRs back (open-source).
* **Monorepo variants:** trunk-based in one repo with CODEOWNERS and env promotions (often GitOps).

**What you’ll likely see in practice:**

* **Microservices (cloud/SaaS):** mostly **Trunk-Based CI/CD** with **feature flags** and **environment promotions** (sometimes GitOps).
* **Standalone web/app tiers or regulated/legacy systems:** more often **GitFlow-style environment branches** (dev → stage → prod) for auditability and gated promotions.


---

## GitFlow-Based CI/CD: Environment Branches

**Why this name:** Branches represent **environments** (`dev`, `stage`, `prod`). Code **moves by merging between branches**, and each hop is guarded by PR checks and approvals. This model is easy to visualize and audit, which is why it’s common in beginner and regulated setups.
**Flow:** **Feature → `dev` → `stage` → `prod` (Beginner Flow)**
**Tagline:** *Environment branches with merges between them; **PRs gate each hop***.
**Notes:** Clear release windows and change records; more merge overhead and longer-lived branches.

![Alt text](/images/2d.png)

**What the diagram shows:** the journey of one change from a **feature branch** to a protected **`dev`** branch using a **PR (pull/merge request)**.
>A **protected branch** is a repository rule-set that **blocks direct pushes/force-pushes** and **allows merges only via PRs** that meet guardrails—typically **green CI status checks** and **required reviews** (often also “up to date with base,” signed commits, and linear history).

### Step-by-step (numbers match the diagram)

1. **Commit & push (feature branch)**
   You work on `feature/topup-loan`, commit locally, and **push** to Git. This publishes your change so it can be reviewed and tested. *Output:* a feature branch with new commits.

2. **Open PR to `dev` (protected)**
   The developer **manually opens a PR** from **feature → `dev`**. Because `dev` is protected: **no direct commits**, **PRs only**, and **passing status checks + required reviews**. The dotted arrow means a PR **proposes** a merge; `dev` hasn’t changed yet.
   > *Note:* A **feature branch contains only your feature work**—not the full, up-to-date app. To validate your change against everything else, you **must raise a PR** so CI can test the **merge result (`dev + feature`)** before it lands.
   *Output:* an open PR.


3. **CI Pipeline (Checkout • Build • Test)**
   Opening the PR **triggers CI**. CI builds the **merge result** of `dev + feature` in a clean workspace (so `dev` itself stays unchanged), then runs quick scripted steps—checkout, build/compile, unit tests, and basic lint/security checks. Target runtime: **≈10–15 min**. *Output:* a pass/fail result.

4. **PR Status (green/red)**
   CI posts status back to the PR:

   * **Green → Merge enabled.** All checks passed; the Merge button unlocks.
   * **Red → Merge blocked.** Something failed; you **push a fix**, CI **reruns**, and the status updates. *Output:* a decision to merge or iterate.

5. **Merge PR into `dev`**
   With green checks (and any required reviews), the PR merges. `dev` advances to a **known-good merge SHA**. Many teams tie the built artifact (image/JAR) to that SHA for traceability. *Output:* clean `dev` pointing at the merge commit.

6. **Auto-deploy to Dev (CD)**
   After the merge, the pipeline may **automatically deploy `dev`’s new version to the Dev environment** (Kubernetes/VM/Serverless) for quick smoke checks. This is **Continuous Delivery (CD)** because it’s an automated **non-prod** promotion/deploy.
   >*Clarifier:* If you **automatically deploy to Production with no human approval**, that’s **Continuous Deployment (CDp)**. If Production still requires a manual approval/gate, it remains **CD**.

   *Output:* the change running in Dev, ready for further testing.


> **Key idea:** CI runs **on the PR** to test the **merge result** *before* anything lands in `dev`. **Green enables merge; red blocks it** until you push a fix. After the merge, you can **optionally** auto-deploy to the Dev environment.

> **CI runs on the PR** to test the tentative merge (`dev + feature`). **If it’s green, you merge.** **After the merge**, a pipeline can **optionally auto-deploy the updated `dev`** to the **Dev environment**—that’s **Continuous Delivery (CD)**. (Auto-deploying to **Production** without approval would be **Continuous Deployment (CDp)**, which we’re *not* doing here.)

---

## Promotion PR: `dev → stage` (Deploy-Before-Merge Flow)

This flow promotes a **release candidate** from `dev` to **Stage**. The promotion happens **during the PR**: CI does **Preflight → Deploy → Post-deploy**. The PR turns **green only if Stage is healthy**, and **then** you merge. That keeps the `stage` history clean and auditable.

---


### What happened earlier on `dev` (input to promotion)

* **Build once & push (single image).** CI builds **one image** and may attach **human-friendly tags** (e.g., `:v1.4.3`, `:9f3c2e7`, `:9f3c2e7-v1.4.3`).
  *All of these tags point to the **same immutable digest**.*

* **Record the immutable digest (source of truth).** The registry returns a content address like `sha256:abc123…`; this **never changes** and is what you **deploy**.

* **Publish a promotion manifest.** CI writes `manifest.json` (repo, **digest**, commit, version, built\_at, optional tags) to a **read-only location** Stage/Prod can read (e.g., GitHub Release, CI artifact, S3).

* **Deploy by digest (not tags).** Dev/Stage/Prod jobs read the manifest, **verify the digest**, and **deploy that digest** with env-specific config—**no rebuilds** (digest preferred even if tags are immutable).

**Example `manifest.json`:**

```json
{
  "image": "ghcr.io/acme/banking-loans",
  "digest": "sha256:abc123...",
  "version": "v1.4.3",
  "commit_sha": "9f3c2e7",
  "tags": ["v1.4.3", "9f3c2e7", "9f3c2e7-v1.4.3"],
  "built_at": "2025-09-15T10:22:00Z"
}
```

**Why keep multiple tags (even though you deploy by digest)?**

* **`:v1.4.3` (release):** easy for Product/QA/Support to map incidents and read changelogs/dashboards.
* **`:9f3c2e7` (commit):** engineers/SREs can jump to the exact source for bisects/hotfixes.
* **`:9f3c2e7-v1.4.3` (combined):** best of both at a glance in registry UIs.

> **TL;DR:** **Build once**, **tag for humans**, **deploy by digest** everywhere.


---

### Stage PR gates (repo rules)

Configure these on the `stage` branch so a PR **cannot merge** until the right things are true:

* **PRs only** (block direct/force pushes).
* **Up-to-date with base** (PR includes the latest `stage` tip; use *Update branch*).
* **Recent Dev run green** for the promoted `commit_sha` (status like `dev-build-publish`).
* **Require these statuses to pass** (produced by the pipeline below):
  `preflight-manifest`, `preflight-config`, `deploy-to-stage`, `stage-smoke`, `stage-integration`.
* **Required review (≥1)** (TL/QA/owner).

> These are *repo gates*. They’re cheap checks and required statuses; if any are red, the PR **can’t merge**.

---

![Alt text](/images/2e.png)

### 1 Open PR: `dev → stage`

Open a **promotion PR** that references the **exact release candidate** by its **immutable digest** (tags are optional, for humans). Stage CI will read the manifest and **deploy by digest**—**no rebuilds**.

**Good PR description template:**

```
Promote to Stage

image: ghcr.io/acme/banking-loans
digest: sha256:abc123…          # deployments use this (immutable)
version: v1.4.3                 # optional, human-friendly
commit_sha: 9f3c2e7             # source traceability
tags: [v1.4.3, 9f3c2e7, 9f3c2e7-v1.4.3]  # optional, for discoverability
manifest: <read-only link>      # where Stage reads image+digest
```

*Output:* PR is open; the **`stage` branch remains unchanged**. (Promotion pipeline will validate and deploy **by digest** during this PR; merge only when all checks are green.)


---

### 2 Stage Promotion Pipeline (runs on the PR)

**2.1 Preflight (fast fail in seconds)**
CI proves the release *can* be deployed before touching Stage:

* **Fetch `manifest.json`** (S3 / repo / PR attachment) and validate schema (image, **digest**, commit).
* **Resolve & verify digest is pullable** (`repo@sha256:…`).
* **Render & validate Stage config**:
  `helm lint` → `helm template | kubectl apply --dry-run=server -f -`.

**2.2 Deploy (no rebuild; by digest with Stage config only)**

```bash
IMAGE=$(jq -r '.image'  manifest.json)
DIGEST=$(jq -r '.digest' manifest.json)

helm upgrade --install loans ./charts/loans \
  --set image.repository="$IMAGE" \
  --set image.digest="$DIGEST" \
  -f charts/loans/values-stage.yaml
# Chart should build: image: {{ .Values.image.repository }}@{{ .Values.image.digest }}
```

*Deployed image:* `ghcr.io/acme/banking-loans@sha256:abc123…` (immutable; **not** a tag)

**2.3 Post-deploy (only what needs a live Stage)**

* **Smoke/health:** readiness/liveness; `/version` shows `v1.4.3 (9f3c2e7)`.
* **Small integration/e2e:** 1–2 happy paths (e.g., *create loan → fetch*).

*Output:* CI posts the required commit statuses back to the PR:
`preflight-manifest`, `preflight-config`, `deploy-to-stage`, `stage-smoke`, `stage-integration`.

> If all statuses are green and review is approved, the PR can merge. If any fail, the PR stays red; fix in `dev`, produce a new digest, and re-promote.

---

### 3 Stage environment (what’s running)

The **exact digest** from the manifest is now running in Stage, configured with Stage values/secrets. The **`stage` branch is still unchanged**; this is a dress rehearsal of the release.

---

### 4 PR status & merge decision

* **Green → Merge enabled.**
  All required checks passed and ≥1 reviewer approved. Merge to record the promotion in `stage`. (No new deploy is needed; Stage is already on that digest.)

* **Red → Merge blocked.**
  Something failed. **Roll back Stage** (e.g., `helm rollback loans <rev>`), **fix on `dev`**, produce a new digest, and **re-promote** with a fresh PR or an updated one.

> **Required checks to configure:** `preflight-manifest`, `preflight-config`, `deploy-to-stage`, `stage-smoke`, `stage-integration`, plus “Up-to-date with base” and “Required review”.

---

### Why the strategies differ: **speed vs. safety**

#### 1) Feature → **dev** = **Deploy *after* merge** (speed)

* **Goal:** fast, frequent integration. Dev should always equal **`dev@HEAD`**.
* **Why not pre-merge deploy?** Many PRs are open; pre-merge deploys would overwrite each other and Dev would no longer reflect the branch.
* **Failure model:** if the Dev deploy fails (even due to infra), fix fast or roll back; don’t block all other PRs. Dev is low-risk and shared.

#### 2) **dev** → Stage/Prod = **Merge *after* deploy** (safety)

* **Goal:** controlled promotion. Treat Stage/Prod as gates.
* **How:** deploy the **exact artifact** during the PR, run Stage/Prod checks, **merge only if green**—so the branch history contains only proven promotions.
* **Benefit:** clean audit trail and high confidence the thing that ran in Stage is exactly what you ship.

---

#### Analogy

* **Feature → dev = daily stand-up.** Quick sync: you share progress, integrate fast, and handle issues without holding up the team.
* **dev → Stage/Prod = dress rehearsal.** You perform the whole show first; only when everyone’s satisfied do you sign off and publish.

---

## Promotion PR: `stage → prod` (Production Gate)

![Alt text](/images/2f.png)

This flow mirrors **dev → stage**: you **promote the same artifact by digest**, run checks **during the PR**, and **merge only when the environment is healthy**. The differences at Production are (1) **stricter pre-deploy gates** (approvals/change windows, prod config validation, flags default OFF) and (2) **focused post-deploy verification** (SLO guardrails + short synthetics, not Stage’s heavy suites). Below are the key deltas to highlight.

* **Open a promotion PR that references the exact Stage-proven artifact.** Include the **image** and immutable **digest**, the **commit/version**, and a link to the manifest. Production branch rules are stricter: **PRs only**, **up-to-date with base**, **manifest reachable**, **config renders cleanly**, **Stage run is green for this digest**, and **more reviewers** (e.g., TL + on-call/QA or change approver/maintenance window if required).

* **CI runs Prod preflight and promotes the same artifact—no rebuild.** The pipeline re-validates the manifest and resolves the **digest**, renders **Prod config**, checks that **feature flags default OFF**, confirms any **change window/approval**, and only then begins rollout of that **same digest**. (Production emphasizes **stricter pre-deploy gates**.)



* **Deploy with cautious rollout and instant rollback wired.** Use the **same mechanism** in Stage and Prod, but **different policy**: Stage can do a quick canary (**10% → 100%**) to rehearse the flow; Prod uses a stricter canary (**5% → 20% → 50% → 100%**) or blue-green with **SLO guardrails**, **flags OFF** during ramp, and **auto-rollback** to the last good digest. *“Flags OFF” = new code paths are **disabled by default** for users; you **gradually enable** them only after health looks good.*


* **Post-deploy verification in Prod is focused (lighter than Stage).** Don’t re-run Stage’s heavy test suites; rely on **health/SLO guardrails** (error rate, latency, saturation), short **synthetic/smoke tests** for critical journeys, and a brief **dwell period** with alerts quiet. (Stage already carried the deepest post-deploy checks.)

* **Merge only when Production is green, then record the release.** Approvals + green checks enable merge; merging **records the promotion** (Prod is already on that digest). Add a **release tag** (e.g., `v1.4.3`) annotated with **digest/commit**, and update your change log/ticket.

* **If anything fails, roll back and re-promote.** Auto-**rollback** (or **flag-off**), keep the PR **unmerged/red**, fix in `dev`, build a new digest, and repeat **dev → stage → prod**. **Key idea:** promotions **deploy during the PR**, merge **only when Prod is healthy**—with **Prod prioritizing strict pre-deploy checks** and **Stage carrying heavier post-deploy testing**.


---

## Trunk-Based CI/CD: Environment Promotions

**Overview (why / how):**

* **Single trunk** (**`main`**) is the source of truth; developers branch off it and send **PR → `main`**.
* **CI** tests the **tentative merge** on the PR; when **green**, you merge.
* A **single immutable artifact** is **built once on `main`** and then **promoted (not rebuilt)** through **Dev → Staging → Prod**.
* **Heavier checks** happen in Staging; Production ships via **CD (manual approval)** or **CDp (auto)** with guarded rollout.
* This cuts merge pain and speeds feedback; it works best with **small PRs**, strong tests, and **feature flags**.

---

### Diagram at a glance

![Alt text](/images/2g.png)

One **source of truth (`main`)**; **Feature → `main` → Dev → Staging → Prod**. CI validates the PR’s **merge result**; the **post-merge pipeline builds once** and publishes an **image + digest** + `manifest.json`. Promotions read the manifest and **deploy by digest** to each env.

---

### Guardrails on `main` (protected branch)

* **PRs only**: no direct pushes to `main`.
* **Required status checks** gate the Merge button: **build**, **unit tests**, **lint/format**, **quick security scans**, and **“up-to-date with `main`.”**
* *(Many teams also require ≥1 review.)* Keep reviews **lightweight**—**1 CODEOWNERS approval**, **auto-merge** via **merge queue** when checks pass. Allow **trivial/docs-only** PRs to auto-merge on green CI and treat **pair/mob programming** as the approval to preserve speed.

---

### End-to-end flow (numbers match the diagram)

![Alt text](/images/2g.png)

#### 1) Commit & push (feature branch)

Work on `feature/topup-loan`, commit locally, **push** to publish your change.

#### 2) Open PR → `main`

Raise a PR from feature → `main`. Protection rules require passing checks; opening the PR **triggers CI**.

#### 3) PR CI (Checkout • Build • Test)

CI tests a **tentative merge**: `main + feature` (**`main` unchanged**). Keep it fast (\~10–15 min):

* **Checkout & build/package** (Maven/Gradle/npm).
* **Fast tests** (unit + a couple light integration).
* **Lint/format** + **quick static scans** (SAST/SCA).

#### 4) PR status gates merge

* **Green → merge enabled.**
* **Red → merge blocked**; push a fix and CI re-runs.

#### 5) Merge PR into `main`

With green checks (and any required review), merge. `main` now points at a **known-good merge commit**.

#### 6) Post-merge on `main`: **build once & publish**

The trunk pipeline creates the **release candidate**:

* **Build/package once**, **push the image** to the registry.
* Capture the **immutable digest** (e.g., `ghcr.io/acme/loans@sha256:abc123…`).
* Publish a small **`manifest.json`** (e.g., GH Release / S3) with:
  `image`, **`digest`**, `commit_sha`, `version`, `built_at`.
  *(You can add human-friendly tags like `:v1.4.3`, `:9f3c2e7`, or `:9f3c2e7-v1.4.3` for discoverability, but **deployments should use the digest**.)*

#### 7) **Dev**: auto-deploy (CD) — **same digest, no rebuild**

A Dev job reads `manifest.json`, **verifies** the digest is pullable, **renders** Dev config (Helm/Kustomize), **deploys by digest**, and runs **smoke/health checks**.
**If red:** roll back Dev to the last good digest; fix via a new PR → repeat.

#### 8) **Stage**: promotion job / approval — **same digest**

When Dev is healthy, promote with an approval gate (often TL or QA):

* **Deploy the same digest** with Stage values/secrets (no rebuild).
* Run **heavier checks**: integration/contract, **API/UI e2e** (1–2 key flows), **perf/security smoke**.
  **If anything fails:** roll back Stage; fix on `main` via a new PR (produces a new digest in Step 6) and re-promote.

#### 9) **Prod**: approval or CDp — **same digest**

With Stage green, promote to Prod:

* **Cautious rollout**—**canary** (5% → 20% → 50% → 100%) or **blue-green**.
* **SLO guardrails** (error rate, latency, saturation) + quick synthetics; **ready rollback** to the last good digest if guardrails trip.
* Optionally **tag the release** (e.g., `v1.4.3`) and annotate with the **digest + commit**.

---

## Jenkins in this picture (why & what)

**What it is:**
Jenkins is an **open-source automation server**. It watches Git for changes and **runs pipelines** (as code) to **build, test, package, and promote** your software. It’s the glue between your **Git host, build tools, scanners, registries, and environments**.

**Why teams use it:**

* **Portable & extensible:** Runs on a laptop, VM, or Kubernetes; 1,800+ plugins for build tools, scanners, clouds, and chat.
* **Pipeline-as-Code:** A `Jenkinsfile` lives in the repo so CI/CD is versioned, reviewed, and reproducible.
* **Fits both strategies:**

  * *GitFlow:* multibranch pipelines run CI on **feature→dev** PRs, then run **promotion PR** jobs (**dev→stage→prod**) that deploy the **same digest**.
  * *Trunk-based:* CI runs on **PR→main**; a post-merge pipeline **builds once** and publishes image + `manifest.json`; downstream stages (or GitOps PRs) **promote that digest** to **Dev → Stage → Prod**.
* **Orchestration end-to-end:** One place to gate merges, sign artifacts, attach SBOMs, publish to a registry, create release notes/tags, request approvals, kick off canaries, and post status back to Git/Slack.

**How it usually runs:**

* **Controller + ephemeral agents** (Kubernetes or cloud VMs) for isolation and scale.
* **Webhooks** from your Git host trigger PR/merge builds; Jenkins posts **green/red** status checks that gate protected branches.
* **Credentials & secrets** via Jenkins Credentials (or external managers like Vault).
* **Minimal, curated plugins** + **shared libraries** for common steps (build once, write `manifest.json`, deploy by digest, open GitOps PR, etc.).

**What it isn’t:**
Not a Git server, registry, or monitoring stack. Jenkins **calls** those systems; it doesn’t replace them.

**Alternatives / complements:**
GitHub Actions or GitLab CI can do similar CI/CD. Argo CD/Flux excel at **GitOps promotions** (Jenkins can open the PRs they sync). Jenkins remains popular when you want **maximum portability and customization** across many tools and environments.

---

## Conclusion

**Key takeaways**

* **CI** runs on every push/PR to **build + test** and **gate the merge**; keep it fast.
* **CD/CDp** promote the **same immutable artifact (by digest)** across **Dev → Stage → Prod**—no rebuilds.
* **Branch protection** (PRs only, required checks, up-to-date with base, reviews) keeps mainlines deployable.
* **GitFlow vs Trunk-based:** both should *build once & promote*; they differ in how code/branches are organized and how promotions are expressed.
* **Stage vs Prod:** Stage carries **heavier post-deploy tests**; Prod enforces **stricter pre-deploy gates** and **guarded rollout** (canary/blue-green, SLO guardrails, ready rollback).
* **Jenkins** is the **orchestrator**: pipelines as code to **test, package, publish, and promote**; it posts statuses back to Git and drives the same-digest promotions.

---

<!-- 3/. -->

# Day 3: What is Jenkins? Jenkins Installation Options, Docker Setup & Freestyle Job

## Video reference for Day 3 is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 


## Introduction

Welcome to **Day 3**. Today we move from “why CI/CD” to **hands-on with Jenkins**: we’ll set up Jenkins (starting with a **Docker lab**), explain **installation options** (Docker, VM/Bare Metal, Kubernetes, Cloud Marketplace, CloudBees), and build your **first Freestyle job** to learn where commands run, how artifacts work, and how tools like Git/Maven are provided. By the end, you’ll have a working Jenkins you can reuse in later sessions.

---

## What is Jenkins

![Alt text](/images/3b.png)

**Open-source automation server**
Jenkins is a free, community-maintained automation server that runs your build, test, and delivery steps. It centralizes these tasks so teams don’t rely on ad-hoc scripts on developer machines, improving repeatability and visibility.

**CI/CD orchestrator**
At its core, Jenkins automates the path from **code → build → test → package → deploy**. You define the steps; Jenkins schedules and executes them on available workers, surfaces logs and results, and gates promotions with required checks.

**Pipelines as code (`Jenkinsfile`)**
A `Jenkinsfile` stored in your repo describes the pipeline (stages, steps, conditions). Because it lives with the code, it’s versioned, code-reviewed, and reproducible. Moving a repo between environments brings its pipeline logic along with it.

**Rich plugin ecosystem**
Jenkins integrates with GitHub/GitLab/Bitbucket, Docker/OCI registries, cloud providers, scanners (SAST/DAST), test reporters, notifications, and more. Most real-world needs are covered by well-known plugins, so you compose capabilities instead of reinventing them. You can integrate **cloud services wherever a plugin exists**.

* **AWS (examples):** Amazon ECR, EC2 Agents, Secrets Manager Credentials.
* **Azure (examples):** Azure VM Agents, Key Vault Credentials, Azure Container Registry.
* **GCP (examples):** Google Compute Engine, Google Cloud Storage, Google OAuth Credentials.


**Works with your Git workflow**
Jenkins reacts to **webhooks** from your Git host (push/PR/tag events); those events **trigger** the matching jobs/pipelines in Jenkins (or a multibranch scan). If webhooks aren’t available, it falls back to **SCM polling**. Jenkins runs CI on feature branches, sets **status checks** on PRs, enforces branch protections, and on approval can publish artifacts/images and promote by environment. Fits both **GitFlow** and **Trunk-Based** models with path filters and auto-cancel of superseded builds.

Flow (crisp):
Developer **pushes to feature** → **opens PR to `dev`** → Git host **sends webhook** → Jenkins **triggers pipeline** → **checks green + reviews** → **merge to `dev`**.

>Note: Your **Git host must reach your Jenkins webhook endpoint** (public URL or reachable over VPN/VPC/ingress) for this to work; otherwise use **SCM polling** as a fallback.



**Runs almost anywhere**
You can host Jenkins on a laptop (Docker), on a VM/bare-metal server, or inside Kubernetes. This flexibility is why you’ll see multiple installation methods—each trades off **speed, control, and scale** depending on your environment.

**Controller and agents (simple view)**
Think **Jenkins controller** as the conductor (UI, scheduling, job metadata) and **agents** as workers that run jobs. In **local/lab setups**, a **single machine often runs both** controller and builds (control + data plane on one box). In **enterprise setups**, these are **separated**: the controller stays lightweight and **agents scale out** on VMs, containers, or Kubernetes Pods based on load—without redesigning your pipelines.


**Credentials and policies (practical basics)**
Jenkins stores credentials (tokens, SSH keys, cloud creds) centrally and injects them only when needed. For stronger secret hygiene, integrate with external managers—e.g., **HashiCorp Vault**, **AWS Secrets Manager**, **Azure Key Vault**, **Google Secret Manager**, or **Kubernetes Secrets** (ideally via **External Secrets Operator**). Combine this with **branch protection** and **required status checks** to prevent unreviewed or failing code from being promoted.


**Free core, enterprise option (CloudBees):**
Jenkins is a **community-governed** project under the **Continuous Delivery Foundation (CDF)**, with public governance and Linux Foundation stewardship. CloudBees is the **largest corporate backer** and offers the commercial distribution **CloudBees CI** with support, governance, and scale features—but it does **not own** Jenkins OSS. You’ll also see CloudBees content featured on jenkins.io alongside community materials, reflecting sponsorship and contributor overlap.

---

## **Jenkins Installation Options (Local to Enterprise)**

Jenkins can be set up in multiple ways—**from laptop labs to enterprise clusters**—depending on your needs for **speed, control, and scale**. The sections below outline each method (Docker, VM/Bare Metal, Kubernetes, Cloud Marketplace, CloudBees), when to use it, and key trade-offs.

![Alt text](/images/3c.png)
---

### 1) Docker Container

**Fast setup:** Pull the official `jenkins/jenkins:lts` image and you’re running in minutes; ideal for labs, POCs, and local demos without provisioning VMs.
**Portable:** The container runs consistently across macOS, Linux, and Windows hosts (Docker Desktop), reducing “works on my machine” drift.
**Lightweight:** Minimal infrastructure footprint; add-on tools (Git, Docker CLI) can be layered via Dockerfile or bind-mounts.
**Con:** Single-host by default; persistence and true scale-out require extra design (external agents, external storage).

**Scaling note:** Plain Docker (and **Docker Compose**) is **single-host orchestration**—good for convenience, **not** cluster scaling. **Docker Swarm** can cluster, but adoption is limited and features are basic. In practice, teams either:

* Keep the **controller in Docker** and add **external agents** (separate VMs/containers) via SSH/JNLP, or
* Move to **Kubernetes** for elastic, pod-based agents and proper autoscaling.

---

### 2) VM / Bare Metal

**Traditional install:** Install via `apt/yum` packages or run the WAR as a service; predictable for enterprises with locked-down hosts and CM tools (Ansible/Chef).
**Full control:** You manage OS packages, JVM flags, file descriptors, and disk layouts; helpful for compliance audits and tuning.
**Enterprise fit:** Common on-prem where security teams require hardened base images, restricted egress, and approved artifacts.
**Con:** Scaling and upgrades are manual; horizontal growth requires more hosts and coordinated maintenance windows.

**Example (Debian/Ubuntu):**

```bash
# Jenkins repo & install
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list
sudo apt-get update && sudo apt-get install -y openjdk-17-jre-headless jenkins
sudo systemctl enable --now jenkins
```

**Notes:**

* Place `JENKINS_HOME` on resilient storage (LVM, RAID, snapshotting).
* Use systemd overrides for JVM memory (`-Xms/-Xmx`) and time zone.

---

### 3) Kubernetes (Jenkins on K8s)

**Cloud-native:** Run the controller as a Deployment/StatefulSet; ingress, storage, and configs are standard K8s resources, making ops uniform with other apps.
**Scalable:** Spin up **ephemeral agent Pods** per build via the Kubernetes plugin; scale to zero idle agents and pay only for active builds.
**Enterprise-ready:** Best where clusters already exist; integrates with secrets managers, network policies, and cloud storage classes.
**Con:** Operationally complex; requires K8s expertise (storage, ingress, RBAC, autoscaling) and careful chart/values management.

>Not every organization runs Kubernetes. If your applications deploy to **VMs or serverless** (and not to K8s), running Jenkins **on Kubernetes adds no value**. In such cases, prefer a **VM/bare-metal Jenkins controller** with VM-based agents (or cloud agents) and keep CD/CDp targeting the same platforms you deploy to.


**Example (Helm, community chart):**

```bash
helm repo add jenkins https://charts.jenkins.io && helm repo update
helm upgrade --install jenkins jenkins/jenkins \
  --namespace ci --create-namespace \
  --set controller.serviceType=ClusterIP \
  --set controller.jenkinsUriPrefix="/" \
  --set controller.resources.requests.cpu=500m \
  --set controller.resources.requests.memory=1Gi \
  --set controller.jenkinsAdminPassword=admin123 \
  --set persistence.size=20Gi
```

**Notes:**

* Use a **StorageClass** with snapshots; back up PVCs and configuration as code (JCasc).
* Prefer ingress + TLS; lock down with NetworkPolicies; run agents as non-root.

---

## 4) Cloud Marketplace Images (AWS/Azure/GCP)

**One-click deploy:** Prebuilt VM images/templates spin up Jenkins fast—great for pilots, PoCs, or lift-and-shift.
**Cloud-integrated:** Easier wiring to managed disks, load balancers, logging/monitoring; many offers include hardened baselines.
**Enterprise usage:** Used where teams want **BYOL or managed Jenkins** from vendors/MSPs (including **CloudBees CI** listings). Common as a sanctioned **starting point**, not always the long-term scale platform.
**Con:** Vendor coupling; less flexibility than DIY VM or Kubernetes.

**Notes:**

* If you need **supported Jenkins**, **CloudBees CI** is available via cloud marketplaces (including government regions), typically **BYOL with enterprise support**; pricing is usually **quote-based/private offer**.
* Many enterprises still standardize on **VM or Kubernetes** installs for long-term governance and scale; marketplace images excel at **speed to value**, not necessarily as the final architecture.
* **Starting fresh on cloud?** Check the marketplace to accelerate provisioning, then harden and govern as you scale.

---

## 5) CloudBees Jenkins (Enterprise CI)

**Enterprise edition:** **Commercial distribution built on Jenkins**, with **SLAs**, curated plugin baselines, and long-term maintenance.
**Advanced features:** Governance, team segmentation, **RBAC at scale**, controller/agent fleet management, compliance tooling, and **Operations Center**.
**Team scaling:** Designed for many teams and thousands of pipelines; centralizes platform ops and security.
**Con:** Licensed product; higher cost vs open-source Jenkins, plus onboarding/TCO; pricing is typically **custom/quote-based** (separate from any per-seat SaaS offerings).

**Notes:**

* For **mission-critical Jenkins**, vendor support is valuable—SLAs, curated plugins, and governance reduce risk versus relying solely on community support.
* **Already running open-source Jenkins on VMs/Pods (cloud or on-prem)?** You can **engage CloudBees for enterprise support without re-platforming**; pipelines usually work **as-is**.
* When you later adopt **CloudBees CI**, pipelines/Jenkinsfiles typically continue to work; expect **admin-level changes** like aligning to curated plugin baselines, connecting to Operations Center, and standardizing credentials/JCasc.
* Runs on **VMs or Kubernetes** (on-prem or cloud). Plan migration for existing OSS controllers (job import, plugin parity, credentials).
* **Rule of thumb:** Labs/small teams → OSS may suffice. **Regulated, multi-team, or 24×7 workloads → get enterprise support** (CloudBees).



---

### Quick chooser (when to pick what)

* **Docker:** Fast start for labs/dev laptops/small teams; single-host by default (Compose ≠ cluster). Scale via external agents or move to K8s later.
* **VM / Bare Metal:** Regulated/on-prem with full OS control and stable scale; predictable, but scaling/upgrades are manual.
* **Kubernetes:** Cloud-native elasticity with ephemeral agent Pods and GitOps; best if your org already runs K8s—otherwise unnecessary complexity.
* **Cloud Marketplace:** Rapid cloud start with managed integrations and hardened images; great for pilots/PoCs and BYOL, but tighter vendor coupling—often not the final long-term platform.
* **CloudBees (Enterprise Jenkins):** Governance, RBAC at scale, curated plugins, SLAs, Ops Center; ideal for large/regulated estates. Can add support to existing OSS Jenkins now and migrate to CloudBees CI later.

---


## Lab setup: Jenkins in Docker

We’ll learn the **basics on a single-node Jenkins running in Docker**—fast to spin up, easy to reset.
When we switch to **projects and production patterns**, we’ll use **VM-based** and **Kubernetes-based** installs.

### Run Jenkins (Docker)

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -e TZ=Asia/Kolkata \
  jenkins/jenkins:lts
```

**Flag breakdown (quick)**

* `-d` : background container.
* `--restart unless-stopped` : auto-start on Docker restart.
* `--name jenkins` : easy to reference.
* `-p 8080:8080` : UI at `http://localhost:8080`.
* `-p 50000:50000` : inbound agent port (JNLP).
* `-v jenkins_home:/var/jenkins_home` : **persistent data** (jobs, plugins, config).
* `-e TZ` : set container timezone.
* `jenkins/jenkins:lts` : stable LTS image.

> Note: We **don’t** set `-u root` here—Jenkins runs as the default non-root user

### First-time setup

1. `docker logs jenkins` → copy **initialAdminPassword**.
2. Open `http://localhost:8080` → install **recommended plugins**.
3. Create admin user → you’re ready to create jobs/pipelines.

### Handy commands

* Exec shell: `docker exec -it jenkins bash`
* Restart: `docker restart jenkins`
* Stop/Start: `docker stop jenkins && docker start jenkins`

---

### Understanding `/var/jenkins_home` (your Jenkins **state**)

This path holds the **controller’s persisted state**—not the build “data plane”. Everything the controller needs lives here: **jobs/pipelines, build history/logs, plugins, global config, credentials, node definitions, UI settings**, etc. Keep it **outside the container FS** so a container crash/recreate doesn’t lose data.

In our lab, we mount a **Docker named volume**:

```bash
-v jenkins_home:/var/jenkins_home
```

If the container dies or is replaced, reattach the same volume and Jenkins restores instantly. In production, consider **bind mounts or network/block storage** with snapshots and encryption.

**Tips**

* Treat as **sensitive** (contains secrets). Back up and restrict access.
* Keep it **lean** by offloading heavy workspaces to agents; prune old builds.
* Test **backup/restore** regularly.

> **Note:** If `/var/jenkins_home` is on a persistent volume and you reuse that same volume when recreating the container, **all prior state returns**—jobs, build history, credentials, configs, and **plugins**. Keep the Jenkins image/version consistent, ensure ownership (`jenkins:jenkins`), and back up before changes.

---

## Who uses Jenkins: roles and responsibilities

![Alt text](/images/3d.png)

**Jenkins Administrators (DevOps):**

* Own the platform: install/upgrade Jenkins, manage plugins, backups/DR, HA, credentials stores, security (RBAC/SSO), agents, and integrations.
* Use **Manage Jenkins** for global config, toolchains (JDK/Git/Docker), nodes/agents, system logs, and configuration-as-code.
* Typically part of the **DevOps/Platform** team; ensure reliability, governance, and compliance.

**Jenkins Users (Developers/DevOps/QA):**

* Consume the platform to **automate builds, tests, packaging, and deployments**.
* Create jobs and pipelines via **New Item** (Freestyle or **Pipeline/Jenkinsfile**), manage stages, credentials usage, and post-build actions.
* Treat pipelines as code, integrate status checks with PRs, and own application-level automation.

---

## First steps with Jenkins jobs (start with Freestyle)

When you click **New Item**, Jenkins offers several job types (Pipeline, Multibranch Pipeline, Freestyle, Folder, etc.). We’ll start with the **simplest, most beginner-friendly option: Freestyle**. In this demo, we’ll create **one Freestyle job** and progressively edit it to learn the essentials: where commands run, how workspaces and environment variables behave, saving **artifacts**, connecting **SCM (Git)**, understanding **tool requirements** (Git/Maven/Helm), and adding **parameters** to make the job configurable.


---

### Step 0 — Create the job

* **New Item → Freestyle project → Name:** `intro-freestyle` → **OK**.
* For now, leave SCM = *None*.

---

### Step 1 — Where do commands run? (Execute Shell)

**Build → Add build step → Execute shell:**

```bash
echo "Node info:"
uname -a

echo "Workspace: $WORKSPACE"

echo "Build: $JOB_NAME #$BUILD_NUMBER"

echo "Node: $NODE_NAME"
```

**Build Now → Console Output:**
You’ll see details from the **Jenkins node** this job ran on. In our lab, that’s the **Jenkins container** (controller).

> **Takeaway:** Freestyle steps run **on the node** assigned to the job. Today it’s the controller; later we’ll use **agents**.

**Built-in variables (quick peek):**
Common ones you’ll use: `WORKSPACE` (workspace path), `JOB_NAME`, `BUILD_NUMBER`, `BUILD_ID`, `BUILD_URL`, `NODE_NAME`.
With Git SCM configured: `GIT_COMMIT`, `GIT_BRANCH`, `GIT_URL`.

**See all built-in env vars (UI):**
Open **`<JENKINS_URL>/env-vars.html`** (e.g., `http://localhost:8080/env-vars.html`) for Jenkins’ reference list of core environment variables.

**Dump all env vars (from a build):**

```bash
echo "---- ALL ENV VARS ----"
printenv | sort
```
> **Why print build details?**
>
> * **Traceability:** Link logs/artifacts to the exact run (`JOB_NAME`, `BUILD_NUMBER`, `GIT_COMMIT`).
> * **Debugging:** Show execution context (`NODE_NAME`, `WORKSPACE`, OS) to speed root-cause.
> * **Reproducibility/Audit:** Capture versions, params, and env to re-run or prove what shipped.


---

### Step 2 — Produce and archive an artifact

* **Edit job → Build → Execute shell (append):**

  ```bash
  echo "Report for build #$BUILD_NUMBER" > build-report.txt
  ls -l
  ```
* **Post-build Actions → Archive the artifacts:** `build-report.txt`
* **Build Now → Open the build → “Artifacts” tab:** download **build-report.txt**.

  > Takeaway: **Artifacts** are files saved from `$WORKSPACE` with the build record.

---

### Step 3 — SCM checkout (Git) + tool requirements

* **Edit job → Source Code Management → Git**

  * **Repository URL:** `<your repo>` (HTTPS works).
  * **Credentials:** Add if private.

* **Build → Execute shell (replace commands):**

  ```bash
  echo "Repo status:"
  git --version
  git log --oneline -n 1 || true
  ```

* **Build Now → Console Output:**
  If you see `git: command not found`, the **node** running this job doesn’t have Git.

**Fix options for Git (same pattern applies to any CLI):**

* **Simple (lab):** install on the node

  ```bash
  # inside the Jenkins container (controller) for our lab
  apt-get update && apt-get install -y git
  ```
* **Proper (admin):** use **Manage Jenkins → Tools** to define **Git** versions, or run the job on an **agent** image/VM that already includes Git.

> **Takeaway:** Jenkins can only run CLIs that exist **on the node** (or are provided via Tools for that build). No Maven → no `mvn`; no Helm → no `helm`.

---

## Using **Maven** (two beginner-friendly approaches)

#### A) **Manage Jenkins → Tools** (preferred for Freestyle/Pipeline; no OS install needed)

* **Configure Maven tool once:**
  **Manage Jenkins → Tools → Maven installations → Add Maven**

  * **Name:** `M3`
  * **Install automatically:** ✅ pick a version
* **Freestyle job:**
  **Add build step → Invoke top-level Maven targets**

  * **Maven Version:** `M3`
  * **Goals:** `-B clean test package` *(or `-v` to print version)*
    → Jenkins wires Maven into PATH **for this build**, even if the node doesn’t have `mvn` installed.
* **Pipeline (for later):**

  ```groovy
  pipeline {
    agent any
    tools { maven 'M3' }
    stages { stage('Check') { steps { sh 'mvn -v' } } }
  }
  ```

**Pros:** Versioned/reproducible, no root access, works on clean nodes.
**Gotcha:** A plain **Execute shell** in Freestyle won’t see `mvn` unless you either (1) use the **Maven build step** as above, or (2) install a small bridge like the **Tool Environment** plugin to expose tools to PATH.

---

#### B) **OS-level install on the node** (quick lab hack)

* Install Maven directly where the job runs (controller or agent):

  ```bash
  # inside the Jenkins container (controller) for our lab
  apt-get update && apt-get install -y maven
  mvn -v
  ```
* Then your Freestyle **Execute shell** can run:

  ```bash
  mvn -B clean test package
  ```

**Pros:** Works with any plain shell step immediately.
**Cons:** You manage versions manually; can drift across nodes; less reproducible.

---

### Which to pick (simple rule)

* **Learning/labs or teams seeking reproducibility:** **Use Tools** (A). Pick versions per job; no OS tinkering.
* **Quick local demo or a one-off node:** **OS install** (B) is fine—just know it doesn’t scale as cleanly.

> **Tip:** To *only* print Maven’s version:
>
> * Tools way (Freestyle): “Invoke top-level Maven targets” with **Goals:** `-v`
> * OS way: add **Execute shell** with `mvn -v` after installing Maven on the node.


---

### Key points to remember

* **Node of execution:** Freestyle steps run on the assigned node (today = controller). For real projects, attach **agents** (VMs/containers/K8s Pods) with the required toolchain.
* **Tools live on nodes:** If the node lacks **Git/Maven/Helm**, commands will fail. Use **Manage Jenkins → Tools** or provide an agent image/VM that has them.
* **Artifacts:** Archive outputs you need to keep (reports, binaries); they’re attached to the build record.
* **Parameters:** Make jobs reusable; values show up as env vars.
* **Security & scaling:** Avoid piling every tool into the controller. Prefer **agents** and keep the controller lean and stable.

This single job, edited in stages, gives beginners a clean tour of **execution context**, **workspaces/env vars**, **artifacts**, **SCM**, **tooling**, and **parameters**—without overwhelming them.

---

## Conclusion

You now have a **running Jenkins** (Docker lab), understand **when to choose** each install method, and have created a **Freestyle job** that prints environment details, archives artifacts, and checks out code—plus you know the difference between **OS-level tools** and **Tools-managed** integrations. Next up: **Day 4**—introducing **Pipelines (Jenkinsfile)**, agents, and promoting artifacts/images by **immutable digest**.

---

<!-- 4/. -->

# Day 4: Jenkins Freestyle Power-Ups | Build Parameters, Branch Input, Poll SCM & Cron Cleanup

## Video reference for Day 4 is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 


# Introduction

Day 4 builds practical intuition for everyday Jenkins use. We start with a quick tour of **`$JENKINS_HOME`**—what lives there, what to back up, and why you still see `hudson.*`. Then we level-up **Freestyle jobs** with real knobs teams use in production: **parameters**, **Git integration** (branch/tag input), **triggers** (Poll SCM, webhooks—theory), and a **nightly job** that generates artifacts and cleans workspaces. Along the way we keep a production lens: auditability, reproducibility, and disk hygiene. By the end, students can wire a clean Freestyle foundation that’s ready for pipelines and promotions.

---

# Inside `$JENKINS_HOME`: What Lives in the Jenkins Home Directory

A quick, well-structured map of what’s inside Jenkins’ home—**what to care about, why it’s there, and what to back up**.

---

## Top-Level Configuration (Files)

* `config.xml` — Global Jenkins configuration
* `jenkins.model.JenkinsLocationConfiguration.xml` — Base URL & admin email
* `hudson.tasks.*.xml`, `hudson.plugins.*.xml`, `org.jenkinsci.*.xml` — Tool configs (Maven/Gradle/Ant/Git) & plugin settings
* `jenkins.mvn.GlobalMavenConfig.xml`, `nodeMonitors.xml`, `jenkins.install.*` — Maven/global install state, node monitor, install wizard state
* `copy_reference_file.log` — First-run copy log

> ### Why you still see “hudson”
>
> Jenkins started life as **Hudson** at Sun. After the **2011** fork (governance/licensing), the community continued as **Jenkins**—but many core classes, file names, and plugin APIs kept the `hudson.*` packages for **backward compatibility**. Hence `hudson.tasks.*.xml` and friends inside `$JENKINS_HOME`.

---

## Security & Identity

* `secrets/` — Encrypted credential blobs and plugin keys
* `secret.key`, `secret.key.not-so-secret`, `identity.key.enc` — Keys Jenkins uses to encrypt/decrypt (**guard these**)

---

## Core Directories (State, Code, Users, Logs)

* `jobs/` — **All jobs/pipelines**

  * Each job: `config.xml`, `builds/<#>/log`, `archive/` (artifacts), etc.
  * **Critical to back up.**
* `plugins/` — Installed plugins (`.jpi/.hpi`) and their data
* `users/` — Local user records
* `tools/` — Auto-installed tool caches (e.g., Maven via *Manage Jenkins → Tools*)
* `logs/` — Controller logs (rotated)
* `updates/` — Update center cache (**safe to recreate**)
* `userContent/` — Static files Jenkins can serve
* `war/` — Webapp files for the running Jenkins version

> ### Jenkins is a Java web app (WAR)
>
> Jenkins runs on the **JVM** and ships as a **`.war`** under `$JENKINS_HOME/war/`. It boots an embedded server (Winstone/Jetty) on **HTTP 8080** by default, so you access it via a **URL**. Plugins live separately as **`.jpi/.hpi`** in `plugins/`. Jenkins can also sit behind a reverse proxy or inside an external servlet container (e.g., Tomcat).

---

## Workspaces & Queues

* `workspace/` — **Build workspaces on the node that runs the build**

  * If the **controller has executors**, controller-run builds create workspaces here
  * With **controller executors = 0**, **no new** controller workspaces are created (old ones may remain)
  * Agent workspaces live on the **agent’s filesystem** (its Remote root), **not** in `$JENKINS_HOME`
* `queue.xml.bak` — Last saved build queue snapshot (ephemeral)

> ### Where jobs live vs. where they run (Controller vs. Agents)

![Alt text](/images/4a.png)
>
> **Control plane state (controller):** Job configs, build records/logs, credentials, plugins, and archived artifacts live under `$JENKINS_HOME/jobs/...`.
> **Execution (agents):** Build steps run on the **assigned node**. Each agent uses its own **workspace** (under its *Remote root*) as scratch space.
> **Controller executors = 0:** The controller won’t run builds, so no **new** workspaces appear under `$JENKINS_HOME/workspace` (old entries linger until cleaned).
> **Agents don’t have `$JENKINS_HOME`:** They have their own directories (e.g., `/var/jenkins`) containing:
>
> * `workspace/<job>` (and branch/PR variants) — runtime work area
> * `tools/...` — caches for Tools-installed JDK/Maven/Gradle
> * Agent runtime files (e.g., downloaded `agent.jar`)
>   **Bottom line:** **Records stay on the controller; agents hold runtime working files only.**

---

## Backup Quick-Check

* **Back up (must-have):**
  `jobs/`, `plugins/`, `secrets/`, `users/`, global `*.xml`, `secret.key`, `identity.key.enc`
* **Can exclude (recreated on boot):**
  `workspace/`, `updates/`, certain caches
* **Restore tips:**
  Keep Jenkins & plugin versions compatible; **preserve `secret.key`** to decrypt credentials

---

# Mini Demos — your pipeline foundation

These quick Jenkins demos are the building blocks for everything we’ll do next. Try them now—parameters, Git integration, triggers, and a nightly job—and they’ll become the base of the full pipelines we’ll create in upcoming lessons.

---

## Mini Demo 1 — Add Parameters (Boolean, Choice)

**Goal:** Let users toggle tests and pick target env; show how params appear as env vars.

**Setup:**

* Edit job or create a new job → **This project is parameterized** →

  * **Boolean Parameter:** `RUN_TESTS` (default: true)
  * **Choice Parameter:** `ENV` choices: `dev\nstage\nprod`

**Build Step (Execute shell):**

```bash
echo "RUN_TESTS=$RUN_TESTS ENV=$ENV"
echo "Report for #$BUILD_NUMBER (env=$ENV)" > report-$ENV.txt
if [ "$RUN_TESTS" = "true" ]; then
  echo "Running tests..."; sleep 1; echo "OK"
else
  echo "Skipping tests."
fi
```

**Post-build Action:** Archive `report-*.txt`

**Production note (why it matters):**
Parameters turn “mysterious shell flags” into **auditable inputs** visible on the build page. That improves change control and rollback.

* **Hotfix example:** Tick `RUN_TESTS=false` for a critical fix where unit tests take 20 minutes and the SLA is 5 minutes; immediately after, re-run with `RUN_TESTS=true` on `dev` to validate. The build history shows exactly which run skipped tests, by whom, and for which `ENV`.
* **Regulated teams:** Keep `ENV` choices locked to `dev/stage/prod`. Release managers can enforce approvals per environment while engineers still use one job.
* **Rollback:** The archived `report-$ENV.txt` and the parameter set on the build record give a clear breadcrumb for what was deployed where.

---

## Mini Demo 2 — Git SCM + Branch as a Parameter

**Goal:** Pull a chosen branch and print commit info.

**Setup:**

* Add **String Parameter**: `BRANCH` default `main`
* SCM → **Git** → Repo URL, credentials → **Branches to build:** `$BRANCH`

**Build Step (Execute shell):**

```bash
echo "Built from BRANCH=$BRANCH"
git --version
echo "Latest commit:"
git log --oneline -n 1 || true
echo "Jenkins vars: GIT_BRANCH=$GIT_BRANCH GIT_COMMIT=$GIT_COMMIT"
```

**Production note:**
Branch/tag-as-input lets you **promote or backport** without cloning jobs or editing XML.

* **Release backport:** Security fix needs to ship on `release/1.8`. Set `BRANCH=release/1.8` and run. The build captures `GIT_COMMIT`, so you can later prove which commit went to which environment.
* **Tag pinning:** For reproducible deployments, accept `TAG` instead of `BRANCH` (`refs/tags/v1.8.3`). That turns each release into a **commit-anchored artifact**, easy to diff and roll back.
* **Ops handover:** SRE can deploy the same artifact to `stage` and `prod` by changing parameters, not jobs, reducing drift.

---

## Mini Demo 3 — Poll SCM Trigger (no webhooks)

**Goal:** Auto-build when Git changes, using polling.

**Setup:**

* Keep Git config from Demo 2.
* **Build Triggers → Poll SCM:** `H/2 * * * *`

  * **What this does:** Polls the repo about every **2 minutes** and triggers a build **only if** a new commit is detected.
  * **About `H`:** `H` is a **hash-spread** placeholder—Jenkins picks a stable minute offset per job so polls are evenly distributed (no thundering herd).


**Build Step (Execute shell):**

```bash
echo "Polling-driven build"
git log --oneline -n 3 || true
```

**Production note:**
Polling is a **firewall-friendly** trigger when webhooks aren’t possible.

* **Locked networks:** Banks or healthcare orgs often block inbound webhooks. Polling from Jenkins (outbound) still enables near-real-time CI.
* **Batch repos:** If a mono-repo changes frequently, restrict polling to specific paths (includes/excludes) to avoid unnecessary builds.
* **Coverage vs. load:** Use jittered `H/` schedules so multiple jobs don’t hammer the VCS at the same minute; this prevents “thundering herd” issues on self-hosted Git.

---

## Mini Demo 4 — Webhook Trigger (GitHub/GitLab)

**Goal:** Fire builds immediately on push.

**Setup (GitHub):**

* Job → **Build Triggers:** “GitHub hook trigger for GITScm polling.”
* GitHub → **Settings → Webhooks**: Payload URL `http://<jenkins>/github-webhook/`, `application/json`, push events, secret set.

**Build Step (Execute shell):**

```bash
echo "Triggered by webhook; branch=$GIT_BRANCH"
git log -n 1 || true
```

**Production note:**
Webhooks reduce **feedback loop** from minutes to seconds, improving quality and developer flow.

* **Fast fail:** A React app that builds in 30s should start instantly; devs fix issues before switching context, keeping PRs small.
* **Compute savings:** No polling every 2 minutes across 30 jobs. Lower idle CPU and fewer API calls on GitHub/GitLab.
* **Event breadth:** Extend to PR events to run PR validations (lint, unit, SAST) only when needed, not on cron.

> Set **Manage Jenkins → System → Jenkins URL** to your public tunnel/domain first; then use `https://<your-domain>/github-webhook/` as the Payload URL.

---

## Mini Demo 5 — Scheduled Nightly (Cron) + Workspace Cleanup

**Goal:** Run at 1:30 AM nightly and clean workspace after.

**Setup:**

* **Build periodically:** `30 1 * * *`
* Cleanup via **Workspace Cleanup** plugin (pre or post), or shell.

**Build Step (Execute shell):**

```bash
echo "Nightly maintenance on $NODE_NAME"
echo "Workspace: $WORKSPACE" > report.txt
echo "Backing up artifacts"
echo "Cleaning workspace..."
rm -rf "$WORKSPACE"/* || true
```

**Production note:**
Nightly jobs reduce **daytime risk**; cleanup controls disk growth.

* **License/report tasks:** Generate dependency license SBOMs and push to S3 each night—keeps release time fast.
* **Cache refresh:** Pre-warm Maven/npm caches on agents after weekly base image updates so day-one builds don’t spike latencies.
* **Disk hygiene:** Workspaces from multibranch builds balloon quickly; scheduled cleanup prevents agents going read-only during working hours.

---

# Conclusion

You now know what Jenkins stores, where builds actually run, and how to make Freestyle jobs behave like grown-up CI: typed parameters for safe inputs, Git checkout with traceable SHAs, event-driven or scheduled triggers, and responsible cleanup after archiving results. These patterns reduce surprises and make later pipeline work feel natural. Next, we’ll connect this to **build-once, promote-many** flows and agent best practices so teams can scale without sacrificing control.

---

<!-- 5/. -->

# Day 5: Jenkins Project 1: Build, Push & Run a Flask App with Jenkins (DooD)

## Video reference for Day 5 is the following:


---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 

## Introduction

Welcome to **Day 5**! Today we’ll make Jenkins actually *ship* something. We’ll set up **Docker-outside-of-Docker (DooD)** so the Jenkins container can use the host’s Docker Engine, then build a tiny **Flask** app, **containerize** it, **push** the image to a **private Docker Hub repository**, and **deploy** it on the host for a quick smoke test. You’ll see the full CI loop end-to-end—**code → image → private registry → running container**—while keeping secrets safe with Jenkins Credentials.

---

## Why we’re doing this

Up to now we ran Jenkins in a container and built simple projects. As we move to **containerized apps**, our builds need to **build images and push them to a container registry**. That means Jenkins needs access to a tool that can create **OCI-compliant images**. We’ll use **Docker** for this.

### What approach we’ll use (DooD)

![DooD overview](/images/5a.png)

**Reading the diagram:**

* **Left (What we HAVE):** A Jenkins container exposed on **port 8080** with **no Docker access**.
* **Right (What we WANT — DooD):** The **Docker CLI lives inside the Jenkins container**, and a line labeled **`/var/run/docker.sock`** connects it to the **host Docker daemon**. No daemon runs inside Jenkins.

**Docker-outside-of-Docker (DooD) in one minute:**

* We **don’t** start a Docker daemon in the Jenkins container.
* We **mount the host socket** `-v /var/run/docker.sock:/var/run/docker.sock` and install **only the Docker CLI** in Jenkins.
* Commands run **inside Jenkins** (e.g., `docker build/push/run`) are executed by the **host’s Docker daemon** via that socket.
  *Result: fast, simple, perfect for a lab—handle with care because it grants powerful access to the host.*

> **Production note:** Prefer **Docker-enabled agents** or **daemonless builders** (e.g., **Kaniko**, **BuildKit**, **Buildx with remote driver**) instead of sharing the host socket.

---

## Step 1: Recreate Jenkins with the Docker socket mounted

We already persisted Jenkins state in a **named volume** (`jenkins_home`), so recreating the container won’t lose plugins, jobs, or config.

```bash
docker rm -f jenkins 2>/dev/null || true

docker run -d --name jenkins --restart unless-stopped \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e TZ=Asia/Kolkata \
  jenkins/jenkins:lts
```

**What this does:** the `-v /var/run/docker.sock:/var/run/docker.sock` line shares the **host’s Docker daemon** with the Jenkins container.

**What is `docker.sock`?**
On Linux, processes on the same machine can talk to each other using **Unix domain sockets** (files ending in `.sock`). These are special IPC endpoints that live on the filesystem and don’t use TCP/IP networking.
`/var/run/docker.sock` is the Unix socket where the **Docker daemon** listens for API requests. The **`docker` CLI** sends commands (build, run, push, etc.) through this socket to the daemon. If you mount this file into a container, commands inside that container control the **host’s Docker daemon**—powerful, so handle with care.

> By mounting `/var/run/docker.sock` into the Jenkins container, the **docker CLI inside the container** sends its commands to the **Docker daemon on the host** (Mac in my case). In other words, the container controls the host’s Docker engine—fast for labs, but powerful, so use with care.

---

## Step 2: Allow the Jenkins user to talk to the socket (lab-simple)

By default the socket is owned by `root:root` and not readable by others:

```bash
docker exec -it jenkins ls -l /var/run/docker.sock
# srw-rw---- 1 root root ... /var/run/docker.sock
```

**Lab-simple option:** make it world-read/write (quickest for demos):

```bash
docker exec -u root -it jenkins chmod 666 /var/run/docker.sock
```

> Note: This is convenient for a lab. For a safer setup, map the socket’s group and add `jenkins` to it. You can switch later.

Docker recreates its socket on every reboot or when the Docker daemon restarts, so any manual `chmod` changes are lost.
To make access persistent and safe, add the `jenkins` user to the host `docker` group so Jenkins can use the socket without repeated chmod.

---

## Step 3: Install the Docker **CLI** inside the Jenkins container

We’re installing **only the client**, not a daemon.

```bash
docker exec -u root -it jenkins bash -lc \
  'curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh'
```

---

## Step 4: Verify from inside Jenkins

```bash
docker exec -it jenkins bash -lc 'docker version && docker ps'
```

You should see:

* `Client: Docker Engine - Community` (CLI present)
* `Server: Docker Engine - Community` (talking to the host daemon)
* `docker ps` listing your **jenkins** container (because the CLI is using the host’s daemon)

---

### Quick FAQ

* **Are we “installing Docker in Jenkins”?**
  We install **the Docker CLI** in the Jenkins container. The **daemon** is the host’s; we access it via the mounted socket.
* **Why not run a daemon inside Jenkins (DinD)?**
  Needs `--privileged`, more moving parts, slower caches. Fine for labs, but DooD is simpler here.
* **Is the socket mount safe?**
  It grants broad control over the host daemon. OK for a personal lab; in real setups prefer Docker-enabled **agents**, or **daemonless** builders.
* **Will my Jenkins data persist across container recreates?**
  Yes—because `-v jenkins_home:/var/jenkins_home` stores state in a named volume.

---


# Demo — Build, Push & Deploy a Flask App with Jenkins (DooD)

### What we’ll do

![Alt text](/images/5b.png)

Create a tiny **Flask** app, **build a container image**, **push** it to a **private Docker Hub repo**, and **deploy** it on the Docker host using **DooD**.
**Why this matters:** it shows the full CI loop in one pass — **Code → Image → Private Registry → Running Container → Smoke Test**.

---

## 0) Create a **private GitHub repo**

Use **`https://github.com/CloudWithVarJosh/cwvj-private-repo.git`** as the example I’m using in the lecture. **You should use your own private repo** (on GitHub, GitLab, Bitbucket—any git host is fine).

All the files you need to upload for this demo (**`app.py`**, **`requirements.txt`**, **`Dockerfile`**, **`.dockerignore`**) are also available in the **GitHub repo for this lecture**.

Upload them (via the web UI for now) into **your** repo’s **root** (or a `python/` folder—just stay consistent with whatever path you reference in Jenkins).


**`app.py`**

```python
from flask import Flask, jsonify
app = Flask(__name__)

@app.get("/")
def hello():
    return jsonify(
        message="✨ Welcome to Cloud with VarJosh ✨",
        tip="Built with Flask, shipped by Jenkins, running in Docker."
    )

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**`requirements.txt`**

```
flask==3.0.3
```

**`Dockerfile`**

```dockerfile
# Small Python base image (Debian slim) to keep the final image light
FROM python:3.11-slim

# Set working directory inside the container
WORKDIR /app

# Copy only dependency list first to leverage Docker layer caching
COPY requirements.txt .

# Install Python dependencies (no pip download cache in the image)
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application code
COPY app.py .

# Document the port the app listens on
EXPOSE 5000

# Start the Flask app
CMD ["python", "app.py"]

```

**`.dockerignore`**

```
__pycache__/
*.pyc
.git
```

---

## 1) Create a **GitHub Personal Access Token** (PAT)

* GitHub → **Settings → Developer settings → Personal access tokens**.
* **Fine-grained token:** grant **Contents: Read** on your private repo; or
  **Classic token:** scope **`repo`** (read is enough for checkout).
* **Copy the token now** (you’ll only see it once).

---

## 2) Add **credentials** in Jenkins (GitHub & Docker Hub)

#### A) GitHub PAT (for SCM checkout)

* Jenkins → **Manage Jenkins → Credentials → System → Global → Add Credentials**

  * **Kind:** *Username with password*
  * **Username:** your GitHub username
  * **Password:** your **PAT**
  * **ID:** `github-pat` (easy to remember)
  * Save.

#### B) Docker Hub (for push & private pull)

* Ensure you have a **private** repo on Docker Hub (e.g., `cloudwithvarjosh/cwvj-flask`).
* Jenkins → **Manage Jenkins → Credentials → System → Global → Add Credentials**

  * **Kind:** *Username with password*
  * **Username:** your Docker Hub username
  * **Password:** your Docker Hub password or token
  * **ID:** `dockerhub`
  * Save.

> Store secrets **once** in Jenkins Credentials and reference them—don’t paste them into **Execute shell**.
If you type a username/password or token directly in the shell step, it will show up in the **job config** and can leak in **console logs/history**—exactly what you don’t want.
Instead, add creds in **Manage Jenkins → Credentials**, then in the job enable **Build Environment → Use secret text(s) or file(s)** to inject variables like `DOCKERHUB_USER` / `DOCKERHUB_PWD`.
This keeps secrets out of scripts and logs while letting your shell commands use them safely.


---

## 3) Create the **Jenkins Freestyle job**

**Job name:** `flask-dood-demo` → **Freestyle project → OK**

### A) **Source Code Management → Git**

* **Repository URL:** `https://github.com/CloudWithVarJosh/cwvj-private-repo.git`
* **Credentials:** `github-pat`
* **Branches to build:** `*/main` (or your branch)

### B) **Build Environment → Use secret text(s) or file(s)**

We’ll inject Docker Hub creds as environment variables the shell can use:

* Tick **Use secret text(s) or file(s)** → **Add** → **Username and password (separated)**

  * **Credentials:** pick `dockerhub`
  * **Username variable:** `DOCKERHUB_USER`
  * **Password variable:** `DOCKERHUB_PWD`

### C) *(Optional) Parameters*

If you want a visible tag parameter:

* **This project is parameterized → Add Parameter → String Parameter**

  * **Name:** `TAG`
  * **Default value:** `${BUILD_NUMBER}`

### D) **Build Steps → Execute shell**

Paste this (kept beginner-simple, deploys with the exact tag):

```bash

# 1) Docker login (uses injected env vars)
echo "Logging in to Docker Hub..."
echo "$DOCKERHUB_PWD" | docker login -u "$DOCKERHUB_USER" --password-stdin

# 2) Image naming
IMAGE="docker.io/cloudwithvarjosh/cwvj-flask"
TAG="${BUILD_NUMBER}"

# 3) Build and push (exact tag + latest for convenience)
echo "Building image..."
docker build -t "$IMAGE:$TAG" -t "$IMAGE:latest" .

echo "Pushing image..."
docker push "$IMAGE:$TAG"
docker push "$IMAGE:latest"

# 4) Deploy on the Docker host (DooD)
echo "Deploying..."
docker pull "$IMAGE:$TAG"
docker rm -f cwvj-flask || true
docker run -d --name cwvj-flask -p 5000:5000 "$IMAGE:$TAG"

# 5) Quick smoke check (optional)
sleep 2
echo "Hit http://localhost:5000 to see the app."
```

> Because the job runs **inside** your Jenkins container but talks to the **host** Docker daemon (via `/var/run/docker.sock`), the deployed container (`cwvj-flask`) will appear in your **host** `docker ps`.

### E) *(Optional, at the very end) Workspace cleanup*

After you’ve confirmed everything works, you can enable cleanup to save disk:

* **Post-build Actions → Delete workspace when build is done** *(Workspace Cleanup plugin)*, **or** add a final shell step:

  ```bash
  echo "Cleaning workspace..."
  rm -rf "$WORKSPACE"/* || true
  ```

---

## 4) Run it end-to-end

1. **Commit & push** the four files to your private GitHub repo.
2. In Jenkins, click **Build Now**.
3. Watch Console Output: you should see login → build → push → deploy.
4. Open `http://localhost:5000` in your browser (or):

   ```bash
   curl -s http://localhost:5000
   ```

   You should see the JSON message:

   ```
   {"message":"✨ Welcome to Cloud with VarJosh ✨", ...}
   ```

---


## Conclusion

By the end of this lesson, you’ll have a working Jenkins job that checks out a private repo, logs in to Docker Hub with masked credentials, builds a tagged image, pushes both a reproducible tag (e.g., `:BUILD_NUMBER`) and `:latest`, and runs the container on the host via DooD. You now understand where `docker.sock` fits, why we use the Docker **CLI** (not a daemon) inside the Jenkins container, and how to deploy reliably by pinning exact tags. Next, we’ll take these steps and move them into a **Pipeline (Jenkinsfile)** so builds are codified, reviewable, and reusable.


<!-- 6/. -->
# Day 6: CI/CD Project 2: From Freestyle to Jenkins Pipeline: Build, Push, Deploy

## Video reference for Day 6 is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 

## Introduction

Today we’ll convert our Day-5 Freestyle flow into a **Jenkinsfile**: same steps (checkout → build → push → deploy → test), but now **as code** so it’s versioned, reviewable, and easy to evolve. We’ll keep the core simple (build number as the image tag), then add practical upgrades: **post actions**, a **deploy-info.txt** artifact for traceability, and a final **workspace cleanup**. By the end, you’ll have a production-shaped pipeline that’s still beginner-friendly.

---

## Prerequisites

Before Day 6, make sure you’re comfortable with the Day-5 flow (Docker-outside-of-Docker, credentials, build → push → deploy → test).
Review these:

* **Day 5 — GitHub Notes:** [Jenkins-Basics-To-Production / Day 05](https://github.com/CloudWithVarJosh/Jenkins-Basics-To-Production/tree/main/Day%2005)
* **Day 5 — YouTube Video:** [Build, Push & Deploy a Dockerized Flask App with Jenkins](https://www.youtube.com/watch?v=UYlVTs_yK8U&ab_channel=CloudWithVarJosh)

---

## Why Pipelines? (the big wins)

* **Code-as-config:** One **Jenkinsfile** in Git — reviewed, versioned, rollbackable.
* **Reliable & visible:** Stages with clear fail points; `post {}` for cleanup; easy **timeouts/retries**.
* **Parallel + conditional:** `parallel {}` for fast feedback; `when {}` for branch/tag/file-based logic.
* **Secure & audited:** **Credentials by ID** (masked), sandboxed, every change = a commit.
* **Less plugin sprawl:** Most orchestration is native to Pipeline.

### Pipeline Job vs Chained Freestyle

### Pipeline vs Freestyle — Top 5

| Area                       | **Pipeline Job (Jenkinsfile)**                                       | **Chained Freestyle Jobs**                                    |
| -------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Code-as-config & audit** | One **Jenkinsfile in Git**; PR-reviewed, versioned, rollbackable.    | Logic scattered in UI across jobs; weak history/traceability. |
| **Parallelism**            | Native `parallel {}` for fast, concurrent stages.                    | Requires extra jobs/plugins; clunky to coordinate.            |
| **Conditionals**           | `when {}` cleanly gates by branch/tag/files.                         | Imitated with duplicated jobs/params; gets messy.             |
| **Approvals / input**      | Built-in `input` step with timeouts/roles.                           | No native gate; rely on plugins or manual steps.              |
| **Maintenance & plugins**  | Minimal plugin sprawl; one file per project; reusable via libraries. | Many jobs to maintain; heavy plugin reliance and drift.       |

### Bottom line

Pipelines keep CI/CD **in code**, so changes are reviewable and rollbackable, with **parallelism**, **conditionals**, and **approvals** built in.
Yes, you *can* approximate this with Freestyle—e.g., a chain of jobs plus **Parameterized Trigger**, **Copy Artifact**, and cron/webhook plugins—but it’s brittle and high-maintenance.
Every new branch, gate, or fan-out means **more jobs to wire and keep in sync**, which becomes real toil for DevOps teams.
Use **Pipelines** for anything beyond a tiny flow; Freestyle chains are best left for quick, one-off tasks.


---

## Two ways to use a Pipeline

1. **From SCM (Recommended for prod)**
   In Jenkins: **Pipeline → Definition: Pipeline script from SCM** → point to your repo/branch. Jenkins loads `Jenkinsfile` from the repo.
   *Benefits:* version control, code review, simple rollbacks.

2. **Inline (Script in the job)**
   **Definition: Pipeline script** and paste the Jenkinsfile into the job UI.
   *Use for labs or quick tests.*

   > For inline Scripted Groovy, Jenkins may use the **Groovy Sandbox** to require approvals for dangerous APIs.

---

## Groovy: how much do you need?

Pipelines use Groovy syntax, but you don’t need “deep Groovy.” You’ll mostly write **Declarative Pipeline**, which is structured and opinionated. We’ll teach the Groovy you need as we go.

**Two pipeline styles**

* **Declarative Pipeline** (newer, simpler): `pipeline { agent any; stages { … } }`
* **Scripted Pipeline** (flexible, Groovy-first): `node { stage('…'){ … } }`
  We’ll use **Declarative** in this course; you can always drop to Scripted for advanced logic.

---

## Declarative Pipeline — the core building blocks

### Minimal shape

```groovy
pipeline {
  agent any                       // where the build runs
  stages {
    stage('checkout') {
      steps {
        echo 'Checking out from private repo'
      }
    }
  }
}
```

### What each block means

* **pipeline { }** – required top-level block.
* **agent** – where to execute:

  * `agent any` → any available node.
  * `agent { label 'docker' }` → run on agents with label `docker`.
  * `agent none` → define agents per-stage (advanced).
* **stages** – ordered list of **stage('name')** blocks.
* **steps** – the actual work: `sh`, `echo`, `git`, `archiveArtifacts`, etc.

### Useful companions you’ll meet shortly

* **environment { }** – set env vars (e.g., `IMAGE`, `TAG`).
* **options { }** – timeouts, timestamps, durability.
* **parameters { }** – user inputs (e.g., `string(name: 'TAG', …)`).
* **post { }** – always/changed/failure/success actions (e.g., `cleanWs()`).
* **when { }** – conditional execution (e.g., only on `main`).
* **tools { }** – auto-provision Maven/JDK for the run.

---


## Create a Skeleton Jenkinsfile

**1) Make a Pipeline job**

* **New Item → Pipeline →** name it `flask-pipeline` → **OK**.
* Scroll to **Pipeline** → **Definition: Pipeline script**.

**2) Paste this minimal Jenkinsfile**

```groovy
pipeline {
  agent any

  stages {
    stage('checkout') {
      steps {
        echo 'this is checkout step'
      }
    }
    stage('build') {
      steps {
        echo 'this is build step'
      }
    }
    stage('push') {
      steps {
        echo 'this is push step'
      }
    }
    stage('deploy') {
      steps {
        echo 'this is deploy step'
      }
    }
    stage('test') {
      steps {
        echo 'this is test step'
      }
    }
  }
}
```

**3) Run it**

* Click **Save**, then **Build Now**.
* Open the build → **Stages** tab: you’ll see a bar for each stage (green = passed, red = failed).
* Click any stage to jump straight to its logs.
* **Console Output** shows the full log, similar to Freestyle.

**Why this?**

* The stages mirror **Day 5: Project 1** (checkout → build → push → deploy → test).
* We’re just echoing for now to learn the **syntax and stage view**. We’ll replace echoes with real steps next.

**Next (coming soon)**

* We’ll move this Jenkinsfile **into your repo (Pipeline from SCM)** so it’s versioned and reviewable, then wire in **real checkout/build/push/deploy** steps.

---

# Build a Production-grade Jenkinsfile (replicates Day-5)

## Step 1: Add credentials via the Snippet Generator

Open: `http://localhost:8080/job/pipeline-1/pipeline-syntax/`

**A) Git checkout (private repo)**

* **Sample Step:** `git: Git`
* **Repository URL:** `https://github.com/CloudWithVarJosh/cwvj-private-repo.git` *(use **your** private repo URL)*
* **Branch:** `main`
* **Credentials:** your GitHub PAT (e.g., `github-pat`)
* Optional: **Include in polling?** off (we’ll trigger manually), **Include in changelog?** on

> When **changelog: true** (or the box is checked), Jenkins records commit messages, authors, timestamps, and the commit IDs between the last built revision and the new one.

This generates something like:

```groovy
git branch: 'main', credentialsId: 'github-pat', poll: false,
    url: 'https://github.com/CloudWithVarJosh/cwvj-private-repo.git'
```

**B) Docker Hub login**

* **Sample Step:** `withCredentials: Bind credentials to variables`
* **Binding:** *Username and password (separated)*

  * **Credentials:** your Docker Hub cred (ID: `dockerhub`)
  * **Username variable:** `DOCKERHUB_USER`
  * **Password variable:** `DOCKERHUB_PWD`

Generated wrapper:

```groovy
withCredentials([usernamePassword(credentialsId: 'dockerhub',
  usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PWD')]) {
  // docker commands go here
}
```

> Why these two?
> `git` with `credentialsId` is the safe/fast way to checkout.
> `withCredentials` injects Docker Hub secrets just for the block (masked in logs, not saved in `.git/config` or `ps`).

---

## Step 2: Define reusable environment variables

We’ll reference these in **build/push/deploy** stages.

```groovy
environment {
  IMAGE = 'docker.io/cloudwithvarjosh/cwvj-flask'   // use your namespace/repo
  TAG   = "${env.BUILD_NUMBER}"                     // easy, unique tag per run
}
```

*(You could also scope `environment {}` inside a single stage, but top-level makes them available wherever needed.)*

---

## Step 3: Full Jenkinsfile (simple, clear, production-ish)

```groovy
pipeline {
  agent any

  environment {
    IMAGE = 'docker.io/cloudwithvarjosh/cwvj-flask'   // change to your namespace/repo
    TAG   = "${env.BUILD_NUMBER}"
  }

  stages {
    stage('checkout') {
      steps {
        git branch: 'main',
            credentialsId: 'github-pat',
            poll: false,
            url: 'https://github.com/CloudWithVarJosh/cwvj-private-repo.git'
      }
    }

    stage('build') {
      steps {
        sh 'docker build -t "$IMAGE:$TAG" -t "$IMAGE:latest" .'
      }
    }

    stage('push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub',
          usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PWD')]) {
          sh 'echo "$DOCKERHUB_PWD" | docker login -u "$DOCKERHUB_USER" --password-stdin'
          sh 'docker push "$IMAGE:$TAG"'
          sh 'docker push "$IMAGE:latest"'
        }
      }
    }

    stage('deploy') {
      steps {
        sh 'docker pull "$IMAGE:$TAG"'
        sh 'docker rm -f cwvj-flask || true'
        sh 'docker run -d --name cwvj-flask -p 5000:5000 "$IMAGE:$TAG"'
      }
    }

    stage('test') {
      steps {
        sh 'sleep 2; curl -s http://localhost:5000 || true'
      }
    }
  }
}
```

*(We’ll add improvements like `post`, `when`, retries, and cleanup in the “Enhancements” section later.)*


---

# Improving our Day-5 flow with a Jenkinsfile

We’re doing the **same flow** as Day 5 (build → push → deploy → test), now via a **Jenkinsfile**. We’ll add four small improvements:

1. Use Pipeline Script from SCM.
2. Add **post actions**: what to do on success, on failure, and always.
3. Generate a **deploy-info.txt** (deployment details) and archive it.
4. **Clean the workspace** at the end.

---

## 1) Use Pipeline Script from SCM (so checkout happens automatically)

* Job → **Configure → Definition: Pipeline script from SCM**
  **SCM:** Git
  **Repository URL:** `https://github.com/CloudWithVarJosh/cwvj-private-repo.git` *(use your private repo)*
  **Credentials:** your GitHub PAT
  **Branches to build:** `main`

Put your **Jenkinsfile** in that repo.

> Keep the **Jenkinsfile in the same repo as the app code**—it versions with the code, works per-branch, and avoids drift.
Put reusable logic in a **Jenkins Shared Library** (separate repo) and call it from the Jenkinsfile.
Use a separate “pipeline repo” only for centralized templates/governance, not for everyday app pipelines.

---

## 2) Post actions

Add a `post {}` block at the end of the pipeline:

```groovy
post {
  success { echo "Build ${env.BUILD_NUMBER} succeeded" }
  failure { echo "Build ${env.BUILD_NUMBER} failed" }
  always  { echo "Build ${env.BUILD_NUMBER} finished" }
}
```

---

## 3) Generate and archive `deploy-info.txt`

Right after deploy, write a small file and **archive** it with the build:

```groovy
stage('deploy') {
  steps {
    sh 'docker pull "$IMAGE:$TAG"'
    sh 'docker rm -f cwvj-flask || true'
    sh 'docker run -d --name cwvj-flask -p 5000:5000 "$IMAGE:$TAG"'

    sh '''
      cat > deploy-info-$BUILD_NUMBER.txt <<EOF
build: $BUILD_NUMBER
image: $IMAGE:$TAG
commit: ${GIT_COMMIT}
branch: $GIT_BRANCH
time: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
url: $BUILD_URL
EOF
    '''

    archiveArtifacts artifacts: "deploy-info-${BUILD_NUMBER}.txt", fingerprint: true
  }
}
```

---

## 4) Clean the workspace

Add a final cleanup stage:

```groovy
stage('cleanup') {
  steps { cleanWs() }
}
```

(If unsure a step exists, use the Snippet Generator at `http://localhost:8080/pipeline-syntax/`.)

---

# Consolidated Jenkinsfile (simple + improvements)

```groovy
pipeline {
  agent any

  environment {
    IMAGE = 'docker.io/cloudwithvarjosh/cwvj-flask'   // change to your namespace/repo
    TAG   = "${env.BUILD_NUMBER}"                     // simple, unique per run
  }

  stages {

    // Jenkins auto-checks out when using "Pipeline script from SCM"

    stage('build') {
      steps {
        sh 'docker build -t "$IMAGE:$TAG" -t "$IMAGE:latest" .'
      }
    }

    stage('push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub',
          usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PWD')]) {
          sh 'echo "$DOCKERHUB_PWD" | docker login -u "$DOCKERHUB_USER" --password-stdin'
          sh 'docker push "$IMAGE:$TAG"'
          sh 'docker push "$IMAGE:latest"'
        }
      }
    }

    stage('deploy') {
      steps {
        sh 'docker pull "$IMAGE:$TAG"'
        sh 'docker rm -f cwvj-flask || true'
        sh 'docker run -d --name cwvj-flask -p 5000:5000 "$IMAGE:$TAG"'

        // write deploy info with build number in the filename
        sh '''
          cat > deploy-info-$BUILD_NUMBER.txt <<EOF
build: $BUILD_NUMBER
image: $IMAGE:$TAG
commit: ${GIT_COMMIT}
branch: $GIT_BRANCH
time: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
url: $BUILD_URL
EOF
        '''

        // archive and fingerprint it
        archiveArtifacts artifacts: "deploy-info-${BUILD_NUMBER}.txt", fingerprint: true
      }
    }

    stage('test') {
      steps {
        sh 'sleep 2; curl -s http://localhost:5000 || true'
      }
    }

    stage('cleanup') {
      steps {
        cleanWs()
      }
    }
  }

  post {
    success { echo "Build ${env.BUILD_NUMBER} succeeded" }
    failure { echo "Build ${env.BUILD_NUMBER} failed" }
    always  { echo "Build ${env.BUILD_NUMBER} finished" }
  }
}
```

**That’s it.** Same Day-5 workflow, now as a Jenkinsfile, plus post actions, a deploy record you can download, and a clean workspace—while keeping the **image tag simple** (`build-number`).

---

## Conclusion

That’s Day 6. You took a working Freestyle flow and turned it into a clear, maintainable **Pipeline** with environment variables, secure credential use, post actions, deploy metadata, and cleanup. You now have the structure to grow: parameters, conditionals, parallel stages, and “Pipeline from SCM” for real projects. In the next sessions, we’ll iterate on this Jenkinsfile—shorten tags, add guards/tests, and move toward promotion patterns.


<!-- 7/. -->
# Day 7: Jenkins Multibranch Pipelines | CI/CD with GitHub PRs & Docker Deploy

## Video reference for Day 7 is the following:
---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 

## Introduction

In this session we’ll set up a **Jenkins Multi-Branch Pipeline (MBP)** that automatically discovers branches/PRs and runs the pipeline wherever a `Jenkinsfile` exists. You’ll see how MBP maps cleanly to **trunk-based development**: short-lived feature branches, PR-aware builds, and `main` that stays releasable.
We’ll create an MBP against a **private GitHub repo**, push a new branch, open a PR, manually rescan (no webhooks yet), and watch Jenkins build/deploy a **Dockerized Python app** that listens on **port 5000**.

---


# Multi-Branch Pipelines (MBP)
### Multi-Branch Pipelines — What they are and why they matter

![Alt text](/images/7a.png)

**Multi-Branch Pipeline (MBP)** is a Jenkins job type that scans your SCM and **automatically creates a child pipeline for every branch/PR/tag** that contains a `Jenkinsfile`. Builds are triggered by **webhooks** on pushes and PR updates, and jobs are **retired** when branches/PRs are closed. In practice, MBP maps CI directly to your branching strategy and adds **PR-aware** builds (Head/Merge) with status checks back to the repo.

With that mental model, here’s the **“what & why”** of MBP at a glance:


* **Repository-driven CI that mirrors your branching model:** Jenkins scans your Git host (GitHub/GitLab/Gitea/on-prem) and **creates one sub-job per discovered branch/PR/tag** → **no manual job sprawl**; CI automatically reflects trunk-based development where **`main` is the single source of truth** and feature/bugfix branches are short-lived.

  * **Use case:** A fintech team spins up 20 feature branches during a sprint—Jenkins auto-creates jobs for each and retires them on branch delete, no admin work.

* **Jenkinsfile-first, per branch/PR:** A ref is “buildable” only if it **contains a `Jenkinsfile`** at the expected path → **pipeline as code** per branch/PR; no Jenkinsfile → no build.

  * **Use case:** Platform team enforces that new microservices must include `Jenkinsfile`; branches without it are ignored, keeping CI clean and policy-compliant.

* **Fast feedback where code lives:** Every push to a branch—and every **PR update**—triggers CI so developers catch failures **before merging to `main`**, reducing integration pain.

  * **Use case:** Developer pushes a failing test to `feature/x`; CI fails within minutes on the branch/PR, preventing a broken `main`.

* **Lifecycle automation via webhooks:** Push a new branch → job auto-created; open/update a PR → PR job updated; close PR or delete branch → job retired. Webhooks keep discovery and builds current with zero manual effort.

  * **Use case:** After a PR is merged and `feature/y` is auto-deleted by the host, Jenkins marks the branch job orphaned and removes it (including workspace) per cleanup policy—no manual cleanup.

* **Policy by configuration (quality gates):** Enforce tests, lint, coverage **per branch/PR** and require green checks before merge.

  * **Use case:** Branch protection requires “Tests” + “Coverage ≥ 80%” checks from Jenkins; PRs can’t be merged until both are green.

* **Lower blast radius:** Build/test **in isolation** on the branch or PR job; only clean, reviewed changes land in `main`.

  * **Use case:** A risky dependency bump runs e2e tests only on the PR job; `main` remains stable for on-call.

* **Scales with teams:** New contributors and short-lived topic branches are discovered automatically—**CI stays in sync** as the repo evolves.

  * **Use case:** Hackathon week creates 50 short-lived branches; Jenkins discovers and builds them all, then prunes jobs as branches are closed.


> In trunk-based CI/CD, MBP is the glue: feature/bugfix branches stay small, PRs get tested automatically, and `main` stays releasable.


---

## How Jenkins discovers and builds (at a glance)

1. **Scan / Webhook:** Jenkins scans the repo on schedule and on webhook events (push, PR open/sync).
2. **Filter/Traits apply:** Include/exclude rules, branch build strategy, PR strategies, and fork-trust policies decide what to build.
3. **Per-branch/PR job:** Jenkins evaluates the **branch’s `Jenkinsfile`** and runs the pipeline for that ref.
4. **Status reporting:** Commit/PR status is posted back to the host (checks). Branch protection can require these to pass before merge.

---

## Trunk-Based CI/CD: Multibranch Flow

![Alt text](/images/7b.png)

Assumptions: **Jenkins Multibranch Pipeline (MBP)**, **branch protection + required checks**, and **containerized builds**.

---

### 1) Create branch (`feature/ui-font`)

**What happens:** Branch from the latest `main`. Keep branches short-lived and predictably named (`feature/*`, `bugfix/*`) so CI filters work well.
**Why:** Small, frequent changes keep reviews quick and merges clean.
**Good practice:** Rebase/merge with `main` often (or enforce **Require branch to be up to date before merging**). Enforce naming with repo rules or a pre-receive hook.

---

### 2) Push → **Branch job** *(build-only, target ≤5m)*

**Trigger:** Every push to the feature branch (webhook preferred; scheduled scan as backup). With **Exclude branches that are also filed as PRs**, branch builds **stop** once a PR opens.
**What runs:** **Lint/format → compile → unit tests → coverage**; **package & build container image** (do **not** run it); **publish artifacts/metadata** (image digest, build info; optional SBOM/signature).
**Why:** Fast feedback for obvious breakages without consuming environments.
**Ops tip:** Cache dependencies; add `disableConcurrentBuilds()` + `milestone()` so the newest push wins.

---

### 3) Open PR → **PR job** *(needs app running)*

**Trigger:** On PR open and each update. Prefer PR strategies **Head + Merge** to test the PR tip and its merge with current `main`.
**What runs (shift-left order):**

1. **Light SAST + dependency scan** on code/manifests.
2. **Build image → image scan** (block on High/Critical).
3. **Deploy ephemeral preview** (namespace/stack per PR).
4. **Integration/E2E smoke** against the running app.
5. **Teardown** preview on completion/PR close (TTL as safety).
   **Why:** Proves the change **runs** and **integrates** before merge—things unit tests alone can’t surface.
   **Forks/secrets:** Use trust policies; run reduced checks when secrets aren’t available.

---

### 4) **Gate the merge on deploy success** *(required checks)*

**Rule:** All required checks must be **green**, including a status like **`deploy-preview: succeeded`**, and the PR must be **up-to-date with base**.
**Flow:** If any check is red, fix → push → PR job auto-rebuilds. Optionally enable **auto-merge on green** (or use a merge queue/train).
**Why:** Keeps `main` continuously releasable.

---

### 5) **Merge to `main`** *(promote artifact)*

**Trigger:** Merging (squash/merge/rebase) creates a new commit on `main`; MBP runs the **main** job.
**What runs:** **Reuse the signed artifact/image** built in the PR (preferred) or **rebuild deterministically**; **deploy to dev/stage**, run smoke checks; **promote** onward with approvals/change control; run **full, authenticated DAST** here (not in PR) and block on High/Critical.
**Why reuse:** Promoting the **same digest** from PR → stage → prod improves auditability and eliminates “works on my build” drift.
**Hygiene:** Record release notes/provenance; attach SBOM/signatures.

---

### 6) **Cleanup**

**What happens:** Git host can **auto-delete the source branch** after merge (same-repo PRs). MBP’s **orphan cleanup** prunes the retired branch job/workspace. A preview-env **GC/TTL** reaps stray namespaces/volumes/DBs.
**Why:** Keeps Jenkins lean and your cloud bill down; removes stale jobs and environments.

---

# Demo: Jenkins **Multi-Branch Pipeline (MBP)**

![Alt text](/images/7c.png)

## Why MBP (vs a single Pipeline with many branches)

* **Auto-discovery:** Jenkins scans your repo and **creates one child job per branch/PR/tag** that contains a `Jenkinsfile`. No manual job sprawl.
* **PR awareness:** Builds **PR “Head”** and/or a **synthetic “Merge”** so you validate integration before merge.
* **Lifecycle automation:** New branch/PR → job created. PR closed/branch deleted → job retired.
* **Per-branch history:** Each branch/PR has its own build history, test reports, and checks.
* **Policy at scale:** Enforce quality gates (tests/coverage/lint/scans) **per branch/PR**; protect `main` with required checks.

> Key idea: You don’t list branches. MBP **finds them** and runs the pipeline where a `Jenkinsfile` exists.

---

## What we’ll do

* **Create an MBP job** (GitHub Branch Source) → scan the repo, discover the `Jenkinsfile`, and run a **baseline `main` build**.
* **Create `feature/ui`**, make a tiny UI change, **push**, then **manually rescan** (no webhooks) so MBP finds the branch and runs its **branch job**.
* **Open a PR** (`feature/ui` → `main`) → MBP switches to a **PR job**; we run the same pipeline and **report status back to GitHub**.
* **Merge when green**, then **rescan** so MBP detects the new commit on `main` and runs the **main deploy**.
* **Verify** locally at **[http://localhost:5000](http://localhost:5000)** and inspect the archived **deploy-info** artifact.
* **Cleanup:** optionally auto-delete the feature branch on merge; MBP prunes retired branch jobs/workspaces.

---

## Prerequisites

* A **private GitHub repo** with: application code, `Dockerfile`, and `Jenkinsfile` (use the one from the previous lecture).
* Jenkins has **GitHub credentials** (PAT or GitHub App) saved and working.
* (Optional but recommended) GitHub **webhook** is enabled so builds trigger immediately; a periodic scan remains as a safety net.

---

## Step 0: Create the MBP job

**New Item →** name `flask-mbp` → choose **Multibranch Pipeline**.

### Branch Sources → Add source → **GitHub**

(You could choose “Git”, but “GitHub” gives PR awareness and auto-webhook.)

> You see **GitHub** under *Branch Sources* because the **GitHub Branch Source** plugin is installed. Similar host-specific plugins exist—**Bitbucket Branch Source** and **GitLab Branch Source**—which add PR/MR discovery, Head/Merge strategies, auto-webhooks, and status checks. You can choose plain **Git**, but you’ll miss those richer integrations.


* **Credentials:** select the GitHub App/PAT you configured.
* **Repository URL:**

  ```
  https://github.com/CloudWithVarJosh/cwvj-private-repo.git
  ```

  *(Replace with your account name & private repo)*

---

## Build strategies (what to build)

### Branch build strategy (affects **branch jobs**, not PR jobs)

1. **Exclude branches that are also filed as PRs** *(recommended)*

   * **Behavior:** Build a branch on every push **until** a PR is opened from it; then **stop** the branch job and let the **PR job** run. If the PR closes and the branch remains, the **branch job resumes** on the next push.
   * **Example:** Push to `feature/x` → branch job builds. Open PR `feature/x → main` → PR job builds; branch job pauses. Close PR, push again → branch job builds.

2. **Only branches that are also filed as PRs**

   * **Behavior:** Build a **branch job only if that branch has an open PR**. Long-lived branches like `main`/`release/*` won’t build unless explicitly included elsewhere.
   * **Example:** Push to `feature/y` (no PR) → **no build**. Open PR `feature/y → main` → branch job builds (and PR job, depending on PR settings). `main` after merge → **won’t build** unless separately included.

3. **All branches**

   * **Behavior:** Build **every** branch on push, even if a PR exists—so you’ll likely build both the branch job **and** the PR job (duplicates).
   * **Example:** Open PR from `feature/z` → push again → **branch job builds** and **PR job builds** for the same change.

---

### Discover pull requests from origin (same-repo PRs)

Pick **one** strategy (or **Both**) for how Jenkins builds PRs:

1. **The current pull request revision (Head)** — *“your code only”*

   * **Builds:** PR tip **as-is** (no merge with `main`).
   * **Rebuilds when:** the **PR updates** (not when `main` moves).
   * **What it tells you (PR job):** Does **your change alone** build/test/deploy?
   * **Limit:** Can miss failures that appear **after** merging with newer `main`.
   * **Example:** `main` added a breaking API—Head passes; merge would fail.

2. **Merging the pull request with the current target branch revision (Merge)** — *“your code + current main”*

   * **Builds:** **synthetic merge** = `main@tip` + `PR@head` (what would land **right now**).
   * **Rebuilds when:** the **PR updates** **or** when **`main` moves** (via webhook/scan).
   * **What it tells you (PR job):** Would the **post-merge** build succeed? Catches integration drift and conflicts.
   * **Relation to the `main` build:** If you merged **immediately**, the `main` build should look like **this** result.
   * **Example:** `main` bumped a library; Merge build fails until PR adapts.

3. **Both (Head + Merge)** — *verify both views*

   * **Builds:** **two** jobs per PR event: **Head** *(your code only)* and **Merge** *(your code + current main)*.
   * **What it tells you:** You get **both signals**: PR-only regressions **and** after-merge outcome.
   * **Production tip:** Make the **Merge** status a **required check**, since it reflects what `main` would be **after** the merge.

> **Rule of thumb:** If you must choose one, pick **Merge** to know what `main` will look like after merging. If you have capacity, choose **Both** to verify **your code alone** *and* **your code + current main**.

---

### Discover pull requests from forks

**What to build for forked PRs** (pick one):

1. **The current pull request revision** *(Head)* — **safest default**

   * Runs the fork’s code **as-is**. Often combined with **no credentials** to avoid secret leakage.
   * **Example:** External contributor opens PR from fork → Head build runs with target’s Jenkinsfile but without your secrets.

2. **Merging the pull request with the current target branch revision** *(Merge)*

   * Builds the synthetic **merge** of target + fork PR. Use only if you’re comfortable with the security posture and secret handling.
   * **Example:** Org-internal fork where secrets are allowed; you validate integration with latest `main`.

3. **Both** (Head + Merge)

   * Strongest signal, but use cautiously with secrets. Typically reserved for **trusted forks** only.

**Trust policy** (who gets “full” treatment with your credentials/webhooks):

* **From users with Admin or Write permission** *(common)*
* (Other options depend on plugin/version; pick the tightest that fits your repo model.)

**Example trust flow:**

* PR from team member (write access) → full pipeline (image build/push, preview deploy).
* PR from unknown fork → reduced pipeline (no creds; maybe Head-only checks).

---

### Quick cheat-sheet

* **Best general setup:**

  * Branch strategy: **Exclude branches that are also filed as PRs**
  * Origin PRs: **Both (Head + Merge)** → require **Merge** status
  * Fork PRs: **Head** only + Trust **“Admin or Write”** for full runs

* **Capacity constrained:**

  * Origin PRs: **Merge** only (still catches integration drift)
  * Keep **Exclude…** to avoid duplicate branch + PR builds


> Quick example of the three branch strategies:
>
> * You push `feature/x` (no PR yet): **Exclude** = builds; **Only** = doesn’t build; **All** = builds.
> * You open a PR from `feature/x`: **Exclude** = builds PR job only; **Only** = builds (because PR exists); **All** = builds both (duplication).

Click **Save**.

### What you should see

* Jenkins immediately **scans the repo**, finds branches with a `Jenkinsfile`, and creates child jobs.
* Open **flask-mbp → Scan Repository Log** to see which refs were discovered and why some were skipped.
* You should see at least **`main`** listed as a child job (since `main` has a `Jenkinsfile`).

---

## Step 1: Create another branch (`feature/ui`) locally and push

> ⚠️ You’ll use a **Personal Access Token (PAT)** in the clone URL for a private repo. Be careful not to paste it on screen.

```bash
# Clone (I name the remote to indicate the repo)
git clone --origin flask-private https://<YOUR-PAT>@github.com/CloudWithVarJosh/cwvj-private-repo.git
cd cwvj-private-repo

git remote -v         # Shows URLs (avoid showing PAT on screen)
git branch -l

# Create and switch to a new feature branch
git switch -c feature/ui      # (preferred) creates + checks out
# Why `switch`? It's clearer and safer defaults than `checkout`.

# Make a change
# open in your editor:
vim app.py
# UI = "We've added a new Feature"
# then press Esc, type :wq and Enter to save & quit


git status
git add app.py
git commit -m "feature(ui): update UI string"

git switch main
cat app.py   # main still has the old content.
             # main’s app.py changes ONLY after you merge the PR.


# Push the new branch to the remote you named earlier
git push flask-private feature/ui
```

**Result:** Your repo now has **two branches** (`main`, `feature/ui`). `main` is your releasable trunk; `feature/ui` holds work-in-progress.

---

## Step 2: Let MBP discover and build the new branch

If webhooks are set up, Jenkins will discover `feature/ui` automatically. If not:

* In the MBP job, click **Scan Repository Now**.

**Observation**

* You now see **two child jobs**: `main` and `feature/ui`.
* Because we chose **Exclude branches that are also filed as PRs**, the **branch job will build on every push** *until* you open a PR from `feature/ui`.
* If/when you open a PR, Jenkins will **stop building the `feature/ui` branch job** and will **build the PR job** on open and each update.

---

## Steps 3, 4, 5 & 6: Open PR → Gate → Merge to `main` → Cleanup

> **Heads-up about ports:** our Flask app listens on **port 5000**. Jenkins’ JNLP/inbound agent uses **port 50,000** by default, which we’re not using here—so there’s no conflict.


---

### 3) Open PR → PR job runs (preview-style build)

**Goal:** create a PR from `feature/ui` to `main` and have MBP build it.

**Do this (GitHub → Jenkins):**

1. **Open the PR (GitHub)**

   * In your repo, click **Compare & pull request** (or **Pull requests → New pull request**).
   * Set **base:** `main`, **compare:** `feature/ui`.
   * Add a short Title/Description → **Create pull request**.
2. **(Optional) Auto-delete branch on merge (GitHub)**

   * **Settings → General → Pull Requests →** enable **Automatically delete head branches**.
3. **Rescan in Jenkins (manual, since no webhooks yet)**

   * Open your MBP (e.g., **flask-mbp**) → **Scan Repository Now**.
   * You should now see a **PR job** (e.g., `PR-1`) under the MBP.
4. **Run the PR job**

   * Open the **PR job** → **Build Now** (or it may start right after the scan).
   * With our shared `Jenkinsfile`, the PR job will:

     * **Build & push** `docker.io/cloudwithvarjosh/cwvj-flask:$BUILD_NUMBER` (and `:latest`)
     * **Deploy** a container on the **local agent** as `cwvj-flask` on **port 5000**
     * **Write & archive** `deploy-info-$BUILD_NUMBER.txt`
   * Jenkins posts the build status back to the PR in GitHub.

> **Note — Protecting `main` in GitHub (quick setup)**
>
> * **Where:** Repo → **Settings** → **Branches** → **Add rule** (classic) **or** **Add ruleset** (newer model).
> * **Pattern:** Set **Branch name pattern** to `main`.
> * **Common protections you’ll enable for `main`:**
>
>   * **Require a pull request before merging** (blocks direct pushes to `main`—you’ll often see “you can’t push directly to this branch”).
>   * **Require status checks to pass** (e.g., Jenkins “PR Head/Merge” checks).
>   * **Require branches to be up to date** (forces a rebase/merge with the latest `main` before merging).
>   * **Require approvals** (e.g., at least 1 reviewer, dismiss stale reviews on new commits).
>   * Optional hardening: **restrict who can push**, **require signed commits**, **enforce linear history**, **lock branch**.
> * **Ruleset vs classic rule:** Rulesets add richer targeting and org-level control; classic rules are simpler. Either is fine for this demo.
> * **Heads-up (plans):** Some options may be limited or “not enforced” on personal private repos without GitHub Team/Enterprise.


---

### 4) Gate the merge on success (required checks)

**Idea:** merge only when the PR build(s) are **green**.

* In a production setup you’d enforce **required checks** (e.g., “Build”, “Deploy preview succeeded”, “Up-to-date with base”).
* For this demo, once the Jenkins check on the PR shows **success**, you can proceed to merge.
* If any check is **red**, fix the code, push, **rescan**, and the PR job will re-run.

---

### 5) Merge to `main` → run `main` job

**Do this:**

1. **Merge the PR (GitHub)**

   * Click **Merge**. If auto-delete is enabled, GitHub removes `feature/ui` after merge.
2. **Rescan so MBP sees the new commit on `main`**

   * Back in Jenkins MBP, click **Scan Repository Now**.
   * The **`main` job** will run (or click **Build Now**) and execute the same pipeline: **Build / Push / Deploy / Archive / Test**.
3. **Verify locally**

   * The container runs on the agent host at **[http://localhost:5000](http://localhost:5000)**.

---

### 6) Cleanup

* **GitHub** (optional): auto-deletes the source branch after merge.
* **Jenkins MBP**: prunes retired **branch/PR jobs** and their **workspaces** per orphan-cleanup policy.

---

### Verify the result (code + running app)

**A) Container is running**

```bash
docker ps
# Expect a container named cwvj-flask publishing 0.0.0.0:5000->5000/tcp
```

**B) App responds on localhost:5000**

```bash
curl -s http://localhost:5000
# Expect output containing: "We've added a new Feature"
```

**C) Deployment info archived in Jenkins**

* In the PR (or main) job → **Build #N** → **Artifacts** → open `deploy-info-N.txt`:

  ```
  build: N
  image: docker.io/cloudwithvarjosh/cwvj-flask:N
  commit: <GIT_COMMIT>
  branch: <GIT_BRANCH>
  time: <UTC timestamp>
  url: <Jenkins build URL>
  ```

**D) Code landed on `main`**

* On **GitHub → main**, open `app.py` and confirm it contains:

  ```python
  UI = "We've added a new Feature"
  ```

> *Tip:* If Jenkins runs on a remote agent/VM, run the `docker`/`curl` commands **on that agent host**, since the container starts there.

---

## Conclusion

You just built an end-to-end **MBP workflow**:

1. Jenkins **discovered** branches/PRs from your repo,
2. ran a **branch job** until a PR opened, then a **PR job**,
3. **built/pushed** an image and **deployed** it locally on the agent,
4. **merged** the PR and **rescanned** to run `main`, and
5. **verified** the change via `localhost:5000` and archived deploy info.

This pattern scales: add **webhooks** for instant triggers, enable **required checks** to protect `main`, choose **PR strategies** (Head/Merge), and later layer in **tests, scans, and promotion**. MBP keeps CI aligned to your branching model while avoiding manual job sprawl.

---


<!-- 8/. -->

# Maven Tutorial for DevOps | Maven Beginner Tutorial

## Video reference for this lecture is the following:

---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 


# Introduction

This masterclass is a practical, DevOps-first tour of **Maven**—the JVM ecosystem’s build and project management workhorse. We’ll start with just enough background on **compiled vs interpreted** stacks, then dive into Maven’s **POM** as the single source of truth (GAV, properties, dependencies, dependencyManagement, build/plugins). You’ll learn how **lifecycles → phases → plugins → goals** fit together, what **scopes** really control (compile/test/runtime/packaging classpaths), and how **SNAPSHOT vs RELEASE** behaves in production. We’ll demystify **repositories** (local, mirror, Central, vendor) and resolution order, then finish with a hands-on **Jenkins demo**: generate a project, `mvn package`, build a minimal Docker image, and run the container—end to end, reproducibly.

---

## Compiled & Interpreted Programming Languages

![Alt text](/images/8a.png)

### Compiled languages (translated **before** execution)

* **What happens:** Source is converted to:

  * **Machine code** (CPU-native) → C, C++, Go produce ELF/EXE.
  * **Bytecode** (needs a runtime) → Java → `.class/.jar`, C# → `.dll` for JVM/.NET CLR.
* **Why a build is mandatory:** You must **compile** and often **link**; the output is an artifact (binary/JAR) not human-readable.
* **Traits:** Fast execution, code is hidden inside binaries, reproducible when built the same way.
* **Examples:** Java, C/C++, Go, Rust, C#.

**Build tools used**

| Language | Compiler              | Common Build Tools           | Artifact Format              |
| -------- | --------------------- | ---------------------------- | ---------------------------- |
| **Java** | `javac`               | Maven, Gradle                | `.class`, `.jar`, `.war`     |
| **C**    | `gcc`, `clang`        | make, CMake                  | Executable (`a.out`, `.exe`) |
| **C++**  | `g++`, `clang++`      | CMake, Bazel                 | Executable / `.so`, `.dll`   |
| **Go**   | `go build` (built-in) | Go modules (built-in), Bazel | Single binary executable     |


**Typical pipeline**

```
resolve deps → compile → test → package (jar/war/bin) → publish → (optional) dockerize
```

---

### Interpreted languages (executed **at runtime** by an interpreter)

* **What happens:** The interpreter runs source directly (line by line or via bytecode it generates internally).
* **No explicit compilation required**, but…
* **Why a build still helps:** modern delivery still benefits from a **build stage** to:

  * Install & **lock dependencies** (including transitives).
  * **Transpile/bundle/optimize** (e.g., TS→JS, minify, tree-shake; asset pipelines).
  * **Package** a reproducible artifact (wheel/PEX/zipapp, `/dist` bundle) or **Docker image**.
  * Run **linters/tests/security scans**, generate **SBOM**.
* **Traits:** Typically slower than native, code often remains visible (scripts shared as-is).
* **Examples:** Python, JavaScript/TypeScript, Ruby, PHP.

**Build tools used**


| Language                    | Runtime     | Common Build/Package Tools                                                                        | Artifact Format                                       |
| --------------------------- | ----------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **Python**                  | CPython     | **pip**, **Poetry**; build backends (**setuptools**, **hatch**); optional **PyInstaller**/**PEX** | Wheel `.whl`, zipapp/PEX, Docker image                |
| **JavaScript / TypeScript** | Node (V8)   | **npm**/**pnpm**/**yarn**; bundlers **esbuild**/**Rollup**/**Webpack**/**Vite**                   | `/dist` bundle, Node service image                    |
| **Ruby**                    | MRI/YJIT    | **Bundler** + **Rake**; Rails **assets:precompile**                                               | Gem, app source + assets, Docker image                |
| **PHP**                     | Zend Engine | **Composer** (autoload optimize)                                                                  | App source + `vendor/`, PHAR (optional), Docker image |


**Typical pipeline**

```
create venv / install deps → lint/test/scan → bundle/transpile (if any) → package (zip/wheel/dist) → dockerize → publish
```

---

## Quick side-by-side

| Aspect             | Compiled                                    | Interpreted                                                |
| ------------------ | ------------------------------------------- | ---------------------------------------------------------- |
| Execution model    | Translate **before** run (machine/bytecode) | Translate/execute **at runtime**                           |
| Must compile?      | **Yes**                                     | **No** (but build still valuable)                          |
| Build tool purpose | Compile/link + full CI gates + package      | Manage deps, bundle/transpile, CI gates, package/dockerize |
| Artifact           | Binary/JAR/WAR                              | Wheel/PEX/zipapp, `/dist` bundle, Docker image             |
| Examples           | Java, C/C++, Go, Rust, C#                   | Python, JS/TS, Ruby, PHP                                   |

**Bottom line:**

* Compiled stacks **require** build tools to turn code into executables.
* Interpreted stacks **benefit** from build tools for dependency control, optimization, packaging, and reproducibility—so you still get a **clean, promotable artifact** for Dev → Stage → Prod.

---

# Why build tools? (DevOps/SRE edition)

When you write code, you **can’t deploy the raw source** as-is. Before it can run reliably in any environment, a few prerequisites must be met. You need **build tools** to automate the conversion from human-readable code to a **deployable, verified artifact**—the same way, every time.

---

## What must happen before code can be deployed (and how it differs by stack)

### 1) Automate source-to-artifact conversion

Turn raw code into a deployable file predictably; encode the steps so builds aren’t ad-hoc.

* **Compiled:** Automate **compile → link → sign** into a binary/JAR (e.g., `javac` via Maven, `gcc` via CMake).
* **Interpreted:** Automate **env setup, dependency install, bundling**, and **image build** (e.g., `pip install`, `npm run build`, `docker build`).

### 2) Resolve dependencies (including transitives) and lock versions

Fetch everything your app needs—including what your libraries need—and pick compatible versions.

* **Compiled:** Maven/Gradle, Cargo, CMake + package managers (**Conan/vcpkg**) resolve the full graph; use **BOMs**, `go.mod`, `Cargo.lock`.
* **Interpreted:** `pip/Poetry` with `requirements.txt`/`poetry.lock`, npm/pnpm with `package-lock.json`/`pnpm-lock.yaml`, Composer’s `composer.lock`.

### 3) Compile or prepare the code

Produce machine/bytecode—or transpile/bundle assets—using consistent toolchains and flags.

* **Compiled:** `javac`/`kotlinc`/`rustc`/`go build` with fixed versions and options (e.g., `-release`, `-O`, `-tags`).
* **Interpreted:** TypeScript→JavaScript, minify/tree-shake CSS/JS, generate autoload maps, warm bytecode caches (e.g., Python `.pyc`, PHP OPcache preload).

### 4) Run checks: tests, linters, security, licenses

Catch defects early and enforce quality/security gates before shipping.

* **Compiled:** Surefire/Failsafe, JaCoCo coverage, Enforcer rules, dependency/License/SAST scans.
* **Interpreted:** `pytest` + coverage, ESLint/Flake8/RuboCop, Bandit/npm-audit/Composer audit; same SAST/dependency scans.

### 5) Package into a reproducible artifact

Create something you can promote across environments without rebuilding.

* **Compiled:** `.jar/.war`, native **binaries**, shared libs; sometimes a **fat/uber-jar**.
* **Interpreted:** **wheel/PEX/zipapp** (Python), `/dist` bundles (Node), or a **Docker image** that bakes in source + deps.

### 6) Publish to a repository/registry

Store artifacts in a system designed for versioning, retention, and provenance.

* **Compiled:** Publish to **Maven/NuGet/Cargo** repos (Nexus/Artifactory), or OS package repos; attach SBOM/signatures.
* **Interpreted:** Upload wheels to PyPI/private index, push images to **Docker Hub/ECR/GHCR**, publish npm packages.

### 7) Eliminate environment drift and manual errors

Standardize toolchains; replace click-ops with scripted, auditable pipelines.

* **Compiled:** Pin **JDK/SDK/compilers** in CI; containerize builds for determinism.
* **Interpreted:** Pin interpreter versions (e.g., `pyenv`, `asdf`, `.node-version`), use virtualenvs/Poetry/conda, lockfiles, and containerized builds.

> **Result:** Build tools automate these steps so every build is **repeatable, testable, and shippable**—not a snowflake that “only works on my machine.”

---

## Dependency management (and why it gets tricky fast)

Your app declares library **A**. A depends on **B**, and B depends on **C/D/E**. These are **transitive dependencies**. A build tool:

* Resolves the full graph, avoids conflicts, and picks **compatible versions**.
* Caches artifacts locally; fetches missing ones from configured repos.
* Enforces **policies** (e.g., block known vulnerable versions).

**Example:** In a banking app, you wouldn’t re-write a calculator or date library—you’d depend on a vetted library. That library pulls its own building blocks. A build tool ensures the **whole set** is consistent and secure.

---

## What a build automation tool typically does

* **Download/resolve dependencies** (and cache them).
* **Compile** (where applicable) to bytecode or native code.
* **Run tests** (unit/integration) and produce **coverage**.
* **Static checks/scans** (lint, SAST, license checks).
* **Package** into an artifact (JAR/WAR/binary/zip/Docker image).
* **Publish** to a repository/registry (local `~/.m2`, Nexus/Artifactory, Docker registry).

> DevOps mantra: **Build once → Promote everywhere.**

---


# What is Maven?

* **Maven is Apache’s build and project management tool for JVM**
  Developed by the **Apache Software Foundation**, written in **Java**, and used widely for **Java, Kotlin, and Scala** projects.
    > **Java vs JVM:** Java is a programming language; the **JVM** is the engine that runs **compiled JVM bytecode**.
    >
    > **Why Scala/Kotlin/Groovy fit:** These languages also **compile to JVM bytecode**, so the same JVM can run them—and the same build approach applies.
    >
    > **Note:** Java, Kotlin, Scala, and Groovy **compile to JVM bytecode**. Because they share the same runtime target (the JVM), **Maven can build and manage projects in all of these languages**, not just Java.
    >
    > **Note 2:** Maven *can* orchestrate non-JVM work via plugins (e.g., `exec`, frontend), but ecosystems like .NET, Python, Rust, Go, and JS have better native tools. Prefer Maven mainly when your project’s center of gravity is **JVM**.



* **It goes beyond “compile & package.”**
  From one declarative file, Maven standardizes **dependency resolution (with transitives), testing, quality gates, reporting, packaging, and publishing**.

* **The POM (Project Object Model) is the single source of truth.**
  A `pom.xml` defines **coordinates (GAV), dependencies, plugins, properties, profiles, and distribution**—driving predictable builds.

* **Convention over configuration = fewer moving parts.**
  With the standard layout (`src/main/java`, `src/test/java`, resources), lifecycles run **validate → compile → test → package → install → deploy** automatically.

* **Rich plugin ecosystem powers real work.**
  Compiler, Surefire (unit tests), Failsafe (integration tests), JaCoCo (coverage), Enforcer (policies), Shade/Assembly (uber-JARs), CycloneDX (SBOM), Jib/Buildpacks (images) and more.

* **Reproducible, CI/CD-friendly builds.**
  Maven caches artifacts, honors lock/BOMs, and integrates cleanly with **Nexus/Artifactory** and modern pipelines for **repeatable, auditable artifacts**.

### Maven vs Ant vs Gradle

* **Ant**: task-oriented, imperative XML—you script every step. Powerful but **low convention**, more maintenance.
* **Maven**: **model-driven, declarative** POM + strong conventions; batteries-included lifecycles and dependency management.
* **Gradle**: flexible **DSL (Groovy/Kotlin)**, fast incremental builds and configuration avoidance; great when you need **fine-grained customization/perf**.

> Rule of thumb: **Start with Maven** for standardized, convention-first builds; **choose Gradle** when you need maximal flexibility or performance tuning; **use Ant** for legacy or highly bespoke tasks.

---

# Installing Maven (Ubuntu, with context)

Maven requires **Java (JDK)**. Any modern JDK works; Ubuntu packages are easiest.
**Reference:** https://maven.apache.org/download.cgi

Note: I’m using an EC2 **t3.micro** instance running **Ubuntu 24.04 (Noble)** to install and run Maven.

Set the hostname for this server to `maven`:

```bash
sudo hostnamectl set-hostname maven
exec bash   # reload shell so the new hostname shows up in your prompt
```

## 0) Java prerequisite

```bash
sudo apt update
apt search openjdk | grep -E 'openjdk-[0-9]+-jdk\b'   # see available JDKs
sudo apt install -y openjdk-17-jdk                     # good default for CI
java -version
javac -version
```

**JDK vs JRE:**

* **JRE (Java Runtime Environment)** = runtime only (**JVM – Java Virtual Machine** + standard libraries) → can **run** apps.
* **JDK (Java Development Kit)** = JRE + developer tools (e.g., `javac`, `jar`) → **build and run** apps.
  For Maven/CI you need the **JDK**.


## Option A (recommended for most): install via APT

```bash
sudo apt install -y maven
mvn -v
```

Pros: easy updates, integrates with system paths.
Cons: version tied to distro repos.

## Option B: install from the official binary (good to learn paths & env)

This teaches how `PATH` works and keeps optional tools in `/opt`.

1. **Download & extract** (get the current link from the docs if needed):

```bash
cd /opt
sudo wget https://dlcdn.apache.org/maven/maven-3/3.9.11/binaries/apache-maven-3.9.11-bin.tar.gz
# flags: x=extract, v=verbose, z=gzip, f=file
sudo tar -xvzf apache-maven-3.9.11-bin.tar.gz
sudo mv apache-maven-3.9.11 maven   # simplify folder name
```

2. **Explain PATH briefly**
   When you type a command, your shell searches directories listed in `$PATH`. If `mvn` isn’t in any of those directories, the shell won’t find it.

3. **Add Maven to PATH (for your user)**

```bash
echo 'export PATH="$PATH:/opt/maven/bin"' >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
echo $PATH
which mvn
mvn -v
```

> Note: You **could** skip manual steps with `sudo apt install maven -y`. I showed the binary path so learners understand **how CLI tools become available** and why we often keep third-party tools under `/opt`.

---


# Demo 1: Create a Maven project (with POM basics)

## Step 1: Generate the project

```bash
mvn archetype:generate \
  -DgroupId=com.mycompany.app \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false
```
Reference: https://maven.apache.org/guides/getting-started/index.html

### What this command does (quick decode)

* `archetype:generate` → use the **Archetype plugin** to create a project from a template.
* `-DgroupId` → your **namespace** (reverse DNS style).
* `-DartifactId` → the **project name** (also the folder and jar basename).
* `-DarchetypeArtifactId` / `-DarchetypeVersion` → pick the **Quickstart** template (JUnit 5 in 1.5).
* `-DinteractiveMode=false` → non-interactive (“accept my values and build it”).

> **Archetype** = **project template** (folders, `pom.xml`, sample code/tests) so you start with a runnable skeleton.

---

## Explore the generated layout

```bash
cd my-app
# optional: sudo apt install tree
tree -L 2 .
```

You’ll see:

```
my-app/
  pom.xml
  src/
    main/java/...
    test/java/...
```

* `src/main/java` → your app code
* `src/test/java` → tests
* `target/` → appears after you build (compiled classes, jar)

> **Real-world:** these live in your SCM (GitHub/GitLab). CI simply runs Maven on this layout.
> **Security MUST-do:** **Never put secrets/keys/passwords in `pom.xml`** (it’s version-controlled). Store credentials in `~/.m2/settings.xml` `<servers>`, CI secret stores, or environment vars—**not** in the POM or source code. We will discuss this later.


---
# Understanding `pom.xml` (XML basics via an example)


**What is `pom.xml`?**
`pom.xml` is the main Maven file for your project.
It tells Maven your project’s identity (GAV), libraries (dependencies), and build steps (plugins/settings).
Maven reads this file to **build, test, package, and deploy** your app the same way every time.
Think of it as the project’s **single source of truth** for configuration.

>**Note (for DevOps engineers):**
You must understand `pom.xml` deeply—even if developers usually write and own it. In practice, you own CI/CD, so diagnosing build failures, flaky tests, plugin/version issues, profiles, and repository settings in the POM becomes your responsibility. Knowing the POM lets you spot and fix pipeline problems fast.



Before we explore pom.xml, here’s a tiny XML refresher; tailored to POMs.

**Start with a tiny POM snippet**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <!-- Comment like this -->
  <dependency scope="test">
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
  </dependency>
</project>
```

**Now read it like this**

* **Root element:** everything is wrapped by the **`project` element** → opening tag `<project …>` … closing tag `</project>`.
* **Element = opening tag + text + closing tag:**
  `<artifactId>my-app</artifactId>` is one **element** with **text content** (“my-app”). It’s **not** a key–value pair.
* **Child elements:** `groupId`, `artifactId`, `version`, and `dependency` are **children of** `project`.
  Inside `dependency`, its own `groupId`/`artifactId` are **children of** `dependency`.
* **Attributes (key–value on the opening tag):**

  * On `<project …>`: `xmlns`, `xmlns:xsi`, `xsi:schemaLocation` are **attributes** that declare namespaces/schema.
  * On `<dependency scope="test">`: `scope="test"` is an **attribute**.
* **Case-sensitive names:** `<Name>` ≠ `<name>`; POM element names are lowercase.
* **Namespaces:** the `xmlns=…` parts on `<project>` tell tools which **POM schema** to validate against.
* **Well-formed basics:** one root element, properly nested/closed tags, quotes around attribute values.
* **Comments:** `<!-- like this -->` (Maven ignores them).

---

## The sample `pom.xml` explained (section by section)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" ...
  <modelVersion>4.0.0</modelVersion>
```

* Standard XML header and POM schema. `modelVersion` is almost always **4.0.0**.

---

```xml
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
```

### GAV = Coordinates (for **every** Maven project)

* **Coordinate format (naming):** `groupId:artifactId:version`
  *This is the artifact’s full name that tools and repositories use.*

* **`groupId` (who owns it):** Reverse-DNS namespace (e.g., `com.cwvj`).

* **`artifactId` (what it is):** Project/module name within the group (e.g., `payments-service`).

* **`version` (which one):** `1.0.0` (release) or `1.1.0-SNAPSHOT` (moving prerelease).
> **“GAV is used to uniquely identify a project or dependency, whether it’s in your local `~/.m2` cache, a private repo, or a public remote like Maven Central.”**

> **GAV coordinates are the project’s “address.”** They uniquely identify **who owns it** (`groupId`), **what it is** (`artifactId`), and **which version** (`version`) so tools and repositories can find the exact artifact every time.

> **Note:** `<packaging>` is declared as a direct child of `<project>` (typically right after **GAV**). If omitted, Maven defaults to **`jar`**. Common alternatives: **`war`**, **`ear`**, **`pom`**, **`ejb`** (and others, depending on plugins).



**Examples**
Syntax: `groupId:artifactId:version`
* **Release (GAV):** `com.cwvj:payments-service:1.0.0`
  **XML:**

  ```xml
  <groupId>com.cwvj</groupId>
  <artifactId>payments-service</artifactId>
  <version>1.0.0</version>
  ```
* **Snapshot (GAV):** `com.cwvj:payments-service:1.1.0-SNAPSHOT`
  **XML:**

  ```xml
  <groupId>com.cwvj</groupId>
  <artifactId>payments-service</artifactId>
  <version>1.1.0-SNAPSHOT</version>
  ```

**Helpful nuances**

* **Uniqueness:** GAV must uniquely identify an artifact across repos and projects.
* **Repo path mapping:**
  `com.cwvj:payments-service:1.0.0` →
  `~/.m2/repository/com/cwvj/payments-service/1.0.0/payments-service-1.0.0.jar`
* **Not part of GAV:** packaging (`jar/war`) and classifiers (`-sources`, `-javadoc`).
* **Snapshots:** refresh according to repo `updatePolicy` (e.g., `daily`, `always`).

> **Note — GAV & dependencies:**
> Any dependency your project needs—whether another internal project or an external library—is identified by its **Maven coordinates (GAV: groupId:artifactId:version)**.
> These coordinates are **mandatory** to uniquely locate an artifact in your **local cache (`~/.m2`)**, **private/company repositories**, or **public repos (e.g., Maven Central)**.

---

### SNAPSHOT vs RELEASE

* **RELEASE (e.g., `1.0.0`) — immutable.**
  Once published, the bits don’t change. After it’s cached locally/CI, Maven won’t re-fetch unless you force it (`-U`), purge cache, or use a different repo URL.

* **SNAPSHOT (e.g., `1.0.1-SNAPSHOT`) — mutable.**
  Each deploy creates a **timestamped** build (`1.0.1-YYYYMMDD.HHMMSS-#`). Maven resolves the “latest” timestamp **when it decides to refresh**.

* **Refresh rules (`updatePolicy`)** — defined per **remote repo**:

  * `always`: check every build
  * `daily` *(default)*: check at most once per day
  * `interval:N`: check every N minutes
  * `never`: never check automatically

* **Where this policy lives.**
  In the remote repo settings you declare (POM or `settings.xml`):
  `<snapshots><updatePolicy>…</updatePolicy></snapshots>`. Different repos can set different policies.

* **What teammates observe.**
  They see newer SNAPSHOTs **only when** their resolver refreshes (per policy), or if their cache is clean/expired, or they pass **`-U`**.

* **Force an update when needed.**
  `mvn -U <goals>` re-checks SNAPSHOTs (and plugin updates) regardless of the current cache/policy.


---

```xml
<name>my-app</name>
<url>http://www.example.com</url> <!-- Note: This doesn't have to be your company website; point it to any canonical project page you use (e.g., GitHub/GitLab repo, internal docs/wiki, project portal, reporting dashboard). -->
```

* **What these are:** human-readable **project metadata**.
* **`<name>`:** Display name shown in reports/logs; often ends up in the JAR manifest (`Implementation-Title`).

  > *Tip:* Many teams keep `<name>` the same as `artifactId` for consistency, but a human-friendly label is fine.
* **`<url>`:** Project **homepage** (repo/docs/site); used by reporting/site plugins to link back.

  > **Note:** It need not be your public website—use whatever URL best represents the project (GitHub/GitLab, internal wiki, SonarQube project page, etc.).
* **Why it helps:** clearer generated docs/SBOMs/repo UIs; easy click-through for teammates and scanners.
* **Good practice:** set a meaningful `<name>` and point `<url>` to the real project page.

**Example**

```xml
<name>payments-service</name>  <!-- or "Payments Service" if you prefer a friendly label -->
<url>https://github.com/cwvj/payments-service</url>
```
---

```xml
<properties>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <maven.compiler.release>17</maven.compiler.release>

  <!-- Custom, reusable knobs -->
  <spring.boot.version>3.3.4</spring.boot.version>
  <junit.version>5.11.0</junit.version>
</properties>
```

### Properties

* **Maven properties ≠ OS env vars:** they’re **build-time placeholders** you reference as **`${property.name}`** in the POM.
* **Single source of truth:** change once → all references update (great for **versions/flags**).
* **Compiler level:** `maven.compiler.release` sets language **and** stdlib target (prefer over `source/target`).
* **Getting into your app:** not automatic—use **resource filtering** or pass as **JVM/system properties** when running.

> **Note — “invisible” Maven properties:**
> Even though you don’t see `${project.build.sourceEncoding}` or `${maven.compiler.release}` used anywhere, they **are** used. Standard plugins (like the **compiler** and **resources** plugins) read these well-known property names automatically for encoding and Java version, so they still affect your build.


**How they’re used**

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>${spring.boot.version}</version>   <!-- from <properties> -->
  </dependency>

  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>${junit.version}</version>         <!-- from <properties> -->
    <scope>test</scope>
  </dependency>
</dependencies>
```

**Handy tricks**

* **Override at build time:** `mvn -Dspring.boot.version=3.3.5 package` (CLI `-D` has highest precedence).
* **Read real env vars:** `${env.HOME}` (only when you truly need OS env).
* **Precedence (simple view):** CLI `-D` > active profile/POM/parent defaults.

> **Note — GAV & dependencies:**
> Any dependency your project needs—whether another internal project or an external library—is identified by its **Maven coordinates (GAV: groupId:artifactId:version)**.
> These coordinates are **mandatory** to uniquely locate an artifact in your **local cache (`~/.m2`)**, **private/company repositories**, or **public repos (e.g., Maven Central)**.

---

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit</groupId>
      <artifactId>junit-bom</artifactId>
      <version>5.11.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

### Dependency Management (BOMs = **version rulebook**)

* **What it is:** a **version rulebook only**. It **does not download** or **add anything** to your build by itself.
* **How it works:** if you later declare a dependency **without a `<version>`**, Maven **fills in the version** from this section (often via a **BOM**—Bill of Materials).
* **What it isn’t:** it **doesn’t put libraries on the classpath** and **doesn’t install** anything. It only decides **which version** would be used **if** that dependency is actually declared.

**Concrete example**

Rulebook says: “Use JUnit 5.11.x modules.”

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit</groupId>
      <artifactId>junit-bom</artifactId>
      <version>5.11.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Later, you **use** specific JUnit modules **without versions**:

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-params</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

* Because of the BOM, Maven resolves both to **version 5.11.0** (or whatever the BOM specifies).
* If you **omit** the `junit-jupiter-*` entries from `<dependencies>`, **nothing** is added—BOM alone does **not** add them.


---
```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-params</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

### Dependencies (**what actually lands on classpaths**)

* **What it is:** libraries your project **uses**; Maven adds them (with **transitives**) to the right **classpath(s)**.
* **How it works:** each entry can set **`<scope>`** (compile/test/runtime) and influences **packaging**.
* **Why no `<version>` here?** Versions are supplied by **`<dependencyManagement>`** (e.g., an imported **BOM**) which can itself read from **`<properties>`**.
* **What it isn’t:** this section **declares classpath content**; version policy lives in **`<dependencyManagement>`** (not on the classpath by itself).

**Elsewhere in the POM (so the above works without `<version>`):**

```xml
<properties>
  <junit.version>5.11.0</junit.version>
</properties>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit</groupId>
      <artifactId>junit-bom</artifactId>
      <version>${junit.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

---

### Scope (**where a dependency is visible**)

* **What it is:** a switch that defines **which classpaths** the dependency appears on; bundling depends on **project packaging/plugins**.
* **How it works:** choose the **narrowest scope** that fits to reduce size and attack surface.

| Scope                 | Compile CP | Test CP | Runtime CP | Packaged in Artifact* | Use when…                                             |
| --------------------- | ---------- | ------- | ---------- | --------------------- | ----------------------------------------------------- |
| `compile` *(default)* | Yes        | Yes     | Yes        | **No** (standard JAR) | Needed to **compile** and **run** the app             |
| `test`                | No         | Yes     | No         | No                    | Only tests need it (JUnit, Mockito)                   |
| `provided`            | Yes        | Yes     | No         | No                    | Runtime/container **provides** it (e.g., Servlet API) |
| `runtime`             | No         | Yes     | Yes        | **No** (standard JAR) | Needed **only to run** (e.g., JDBC driver)            |
| `system`              | Yes        | Yes     | No         | No                    | From a local file via `<systemPath>` (avoid)          |
| `import`**            | —          | —       | —          | —                     | Only in `<dependencyManagement>` to import a **BOM**  |

> **Production note — scopes & management**
>
> * **`<dependencies>` wins:** a scope set here **overrides** any managed scope.
> * **No scope in `<dependencies>`?** It **inherits** the scope from **`<dependencyManagement>`** (if present); otherwise defaults to **`compile`**.
> * **`<dependencyManagement>` adds nothing to classpaths:** it only **manages** versions/scopes/exclusions for deps when you actually declare them.


> **Compile CP:** what `javac` sees for **main** code.
> **Test CP:** what the test compiler/runner sees for **tests**.
> **Runtime CP:** what the **JVM** sees when the app **runs**.

* **Packaging nuance:**

* For **JAR** projects, dependencies aren’t bundled inside your JAR **by default**. They’re resolved at runtime or declared transitively in your published POM. Use shade/assembly only if you truly need a **fat/uber JAR**.
* For **WAR/EAR** projects, applicable scopes (e.g., compile/runtime) are placed under the app’s lib directories.

** `import` isn’t a classpath scope; it’s valid **only** under `<dependencyManagement>` to import a **BOM** (version rules), not code.

> **Security note:** Use the **narrowest scope** possible (`test`/`provided`/`runtime` over `compile`) to minimize what ships. **Unneeded artifacts** bloat your package and **increase attack surface** (more code, more CVEs, larger SBOM).


---

```xml
<build>
  <pluginManagement>
    <plugins>
      <plugin><artifactId>maven-clean-plugin</artifactId><version>3.4.0</version></plugin>
      <plugin><artifactId>maven-resources-plugin</artifactId><version>3.3.1</version></plugin>
      <plugin><artifactId>maven-compiler-plugin</artifactId><version>3.13.0</version></plugin>
      <plugin><artifactId>maven-surefire-plugin</artifactId><version>3.3.0</version></plugin>
      <plugin><artifactId>maven-jar-plugin</artifactId><version>3.4.2</version></plugin>
      <plugin><artifactId>maven-install-plugin</artifactId><version>3.1.2</version></plugin>
      <plugin><artifactId>maven-deploy-plugin</artifactId><version>3.1.2</version></plugin>
      <plugin><artifactId>maven-site-plugin</artifactId><version>3.12.1</version></plugin>
      <plugin><artifactId>maven-project-info-reports-plugin</artifactId><version>3.6.1</version></plugin>
    </plugins>
  </pluginManagement>
</build>
```

### Build / `pluginManagement` (**pin plugin versions**)

* **What it is:** a section to **lock plugin versions/config** so every machine/agent uses the **same plugin versions**.
  **Without pinning, Maven may choose different default plugin versions**, leading to **inconsistent behavior** across developers/CI.
* **What it isn’t:** it **does not execute** plugins. It only **declares** versions/config to be used **when** those plugins run.
* **Where execution is defined:**

  * **Maven defaults** bind standard goals to phases based on **packaging** (e.g., for `jar`: `compiler:compile`, `surefire:test`, `jar:jar`, `install:install`, `deploy:deploy`).
  * **Your POM** can add/override bindings under **`<build><plugins>`** with `<executions>` (e.g., add Failsafe at `verify`, Shade at `package`).

> **Note:** When you **don’t pin plugin versions**, Maven picks **default plugin versions tied to the Maven (mvn) version** on that machine/CI agent (via the Super POM/lifecycle mappings). This can **differ across environments** or after a Maven upgrade. **Pin plugin versions** in `<pluginManagement>` for consistent builds.


**Default bindings (JAR packaging) you’re pinning versions for:**

* `compile` → `maven-compiler-plugin:compile`
* `test` → `maven-surefire-plugin:test`
* `package` → `maven-jar-plugin:jar`
* `install` → `maven-install-plugin:install`
* `deploy` → `maven-deploy-plugin:deploy`

> **Note:** Putting a plugin under `pluginManagement` makes its **version** available. To actually **run** extra goals, declare the plugin under **`<build><plugins>`** with `<executions>`.

---




# The Maven Build: Lifecycles, Phases, Plugins, and Goals

![Alt text](/images/8b.png)

A **Maven project** is your application (often a single microservice) described by a `pom.xml`. When you build it, Maven follows a **lifecycle** made of ordered **phases**; at each phase, **plugin goals** perform the actual work (compile, test, package, publish). The sections below explain each concept in a practical, example-first way.

---

## 1) Core concepts (clear and concise)

* **Lifecycle** → the build pipeline (a named route).
* **Phase** → an ordered checkpoint on that route (e.g., `compile`, `test`, `package`).
* **Plugin** → a tool Maven uses (Compiler, JAR, Surefire, Deploy, etc.).
* **Goal** → a specific action of a plugin (e.g., `compiler:compile`, `jar:jar`).

> Phases and lifecycles are **orchestration only**; **plugins/goals do the work**.

---

## 2) The three built-in lifecycles

You run a lifecycle by invoking one of its phases. Invoking a phase runs **that phase and all earlier phases in the same lifecycle**.


### A) **default** — build & publish software (most used)

| Phase          | What it ensures/does (typical)                                                                 |
| -------------- | ---------------------------------------------------------------------------------------------- |
| `validate`     | Project structure and required metadata are present; fail fast on missing config.              |
| `compile`      | Compile main sources to `.class`; honor Java level and compiler options.                       |
| `test-compile` | Compile test sources against main output and test dependencies.                                |
| `test`         | Run unit tests in-JVM; produce reports and fail build on test errors.                          |
| `package`      | Assemble distributable (JAR/WAR/etc.); include resources and produced classes.                 |
| `verify`       | Post-package checks: quality gates, integration verification, extra validations.               |
| `install`      | Publish built artifact to **local repo** (`~/.m2/repository`) for reuse by other local builds. |
| `deploy`       | Push release/SNAPSHOT to **remote repo** (Nexus/Artifactory) for team/CI consumption.          |

Check all phases of the **default lifecycle** in the official Maven docs:
[https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)


### B) **clean** — remove outputs from previous builds

| Phase        | What it does                              |
| ------------ | ----------------------------------------- |
| `pre-clean`  | Optional hooks you add                    |
| `clean`      | Delete previous outputs (e.g., `target/`) |
| `post-clean` | Optional hooks you add                    |

### C) **site** — generate project documentation

| Phase         | What it does                         |
| ------------- | ------------------------------------ |
| `pre-site`    | Prepare for site generation          |
| `site`        | Generate project site (reports/docs) |
| `post-site`   | Post-processing                      |
| `site-deploy` | Publish the generated site           |

---

## 3) Plugins and goals (the actual work)

**Phases do nothing by themselves.** The real work happens when **plugin goals** are **bound** to phases.

### What are plugins and goals?

* **Plugin** = a tool Maven can use (compiler, test runner, packager, deployer).
* **Goal** = a specific action of that plugin (e.g., the compiler plugin’s **`compile`** goal).
* **Format to run a goal directly:** `pluginPrefix:goal` (e.g., `compiler:compile`).


### Common plugins/goals (each goal shows its phase)

| Plugin (artifact)        | Prefix      | Goal (you can invoke directly) | Default phase                   | What it does                     |
| ------------------------ | ----------- | ------------------------------ | ------------------------------- | -------------------------------- |
| `maven-compiler-plugin`  | `compiler`  | `compiler:compile`             | `compile`                       | Compile **main** sources.        |
| `maven-compiler-plugin`  | `compiler`  | `compiler:testCompile`         | `test-compile`                  | Compile **test** sources.        |
| `maven-surefire-plugin`  | `surefire`  | `surefire:test`                | `test`                          | Run **unit tests**.              |
| `maven-jar-plugin`       | `jar`       | `jar:jar`                      | `package`                       | Create the **JAR**.              |
| `maven-jar-plugin`       | `jar`       | `jar:test-jar`                 | — (not bound)                   | Build a JAR of **test classes**. |
| `maven-install-plugin`   | `install`   | `install:install`              | `install`                       | Install to **local repo**.       |
| `maven-deploy-plugin`    | `deploy`    | `deploy:deploy`                | `deploy`                        | Deploy to **remote repo**.       |
| `maven-deploy-plugin`    | `deploy`    | `deploy:deploy-file`           | — (not bound)                   | Deploy a **standalone** file.    |
| `maven-failsafe-plugin`  | `failsafe`  | `failsafe:integration-test`    | `integration-test`              | Run **integration tests**.       |
| `maven-failsafe-plugin`  | `failsafe`  | `failsafe:verify`              | `verify`                        | Fail build if ITs failed.        |
| `maven-resources-plugin` | `resources` | `resources:resources`          | `process-resources`             | Copy/filter **main** resources.  |
| `maven-resources-plugin` | `resources` | `resources:testResources`      | `process-test-resources`        | Copy/filter **test** resources.  |
| `maven-clean-plugin`     | `clean`     | `clean:clean`                  | `clean`                         | Delete `target/`.                |
| `maven-site-plugin`      | `site`      | `site:site`                    | `site`                          | Generate project site.           |
| `maven-site-plugin`      | `site`      | `site:deploy`                  | `site-deploy`                   | Publish project site.            |
| `maven-site-plugin`      | `site`      | `site:run`                     | — (not bound)                   | Preview site locally.            |
| `maven-shade-plugin`     | `shade`     | `shade:shade`                  | — (bind typically to `package`) | Build **fat/uber JAR**.          |
| `maven-shade-plugin`     | `shade`     | `shade:relocate`               | — (not bound)                   | Relocate packages in shaded JAR. |

**Notes**

* **“Default phase”** = the lifecycle phase that triggers the goal automatically.
* **“— (not bound)”** = only runs if you call it (e.g., `mvn jar:test-jar`) or bind it via `<executions>`.
* Running `mvn compile` triggers only goals bound to **`compile`** (e.g., `compiler:compile`), not `testCompile`.


* `shade:shade` isn’t bound by default—you typically bind it to `package` via `<executions>`.

> Notes
> • These phase bindings are the **defaults for `jar` packaging**; `war`/others have different defaults.
> • You can always override/add bindings under `<build><plugins><plugin><executions>…</executions></plugin>`.
> • Discover goals & bindings: `mvn help:describe -Dplugin=maven-compiler-plugin -Ddetail=true` and `mvn help:effective-pom`.
---

### Running a **phase** vs running a **goal directly**

* **`mvn compile` (phase):**
  Runs the **default lifecycle up to `compile`** → `validate` → `compile`.
  Anything bound to earlier phases (e.g., **generate sources**, **process resources**) also runs **before** the compiler.

* **`mvn compiler:compile` (goal directly):**
  Runs **only that plugin goal**. It **does not** automatically run earlier phases.
  If your build relies on outputs from earlier steps (generated code/resources), this may **break** or produce **different** results.

**Rule of thumb**

* Use **phases** (`mvn compile`, `mvn test`, `mvn package`) for normal, reproducible builds.
* Use **direct goals** only for quick experiments or debugging when you’re sure you don’t need the rest of the pipeline.

---

### Minimal example: adding your own binding

If you want Failsafe to run **integration tests** at the right time (after the app is packaged or started), bind its goals to the correct phases:

```xml
<build>
  <plugins>
    <plugin>
      <artifactId>maven-failsafe-plugin</artifactId>
      <version>3.3.0</version>
      <executions>
        <execution>
          <goals>
            <goal>integration-test</goal> <!-- runs during the 'integration-test' phase -->
            <goal>verify</goal>           <!-- runs during the 'verify' phase -->
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

Now `mvn verify` will:

1. Build and package your app,
2. Run integration tests (`failsafe:integration-test`),
3. Fail the build if any ITs failed (`failsafe:verify`).

---
# Step 2: Run commands and observe

### 2.1 Validate and compile

```bash
mvn validate     # checks POM, project structure
mvn compile      # runs validate + resources + compile
```

* **What happens at `compile`:** Maven runs all earlier default-lifecycle phases up to `compile`, then invokes `maven-compiler-plugin:compile`.
* **Output:** `target/classes/` contains compiled `.class` files.

```bash
ls
# pom.xml  src  target
```

### 2.2 Run the app from compiled classes

```bash
java -cp target/classes com.mycompany.app.App
# Hello World!
```

* **`-cp` (classpath):** tells the JVM where to find compiled classes.
* **`com.mycompany.app.App`:** fully-qualified main class (package + class).
* The quickstart project **does not** set a `Main-Class` in the JAR manifest, so you must name the main class explicitly.

### 2.3 Package a JAR and run from the JAR

```bash
mvn package
java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App
# Hello World!
```

* **What changed?** `package` created a JAR in `target/`.
* **Why the same output?** You’re still pointing the JVM to the same entry class; only the classpath location changed (classes folder vs JAR).
* **Executable JAR option (later):** add a manifest with `Main-Class` (via `maven-jar-plugin`) or build a **fat/uber JAR** (shade/assembly) so you can run `java -jar app.jar` without `-cp`.

### 2.4 Install to your local repository

```bash
mvn install
# copies the artifact into your local repo: ~/.m2/repository/...

ls -a ~/.m2/repository/com/mycompany/app/my-app/
# .  ..  1.0-SNAPSHOT  maven-metadata-local.xml
```

* **`install`** = put the built artifact into the **local** repository so other local projects can depend on it (by GAV).

### 2.5 Deploy to a remote repository (will currently fail)

```bash
mvn deploy
```

* This fails now because **no remote repository is configured**.
* **Deploy** uploads the artifact to a remote repo defined in your POM’s `<distributionManagement>` with matching credentials in `~/.m2/settings.xml`. (Think: pushing a Docker image to a registry.)

> Minimal deploy wiring (for later):
>
> ```xml
> <distributionManagement>
>   <repository>          <!-- releases -->
>     <id>releases</id>
>     <url>https://nexus.example.com/repository/maven-releases</url>
>   </repository>
>   <snapshotRepository>  <!-- snapshots -->
>     <id>snapshots</id>
>     <url>https://nexus.example.com/repository/maven-snapshots</url>
>   </snapshotRepository>
> </distributionManagement>
> ```
>
> And in `~/.m2/settings.xml`:
>
> ```xml
> <servers>
>   <server><id>releases</id><username>ci</username><password>***</password></server>
>   <server><id>snapshots</id><username>ci</username><password>***</password></server>
> </servers>
> ```

### 2.6 Clean build outputs

```bash
mvn clean
# deletes target/ so you can build fresh
```

### 2.7 Combine phases (mixed lifecycles run left→right)

```bash
mvn clean install   # clean lifecycle → clean, then default lifecycle → ... → install
mvn clean site      # clean first, then generate site docs
```

* **Docs location:** `target/site/` (try `tree target/site`).

### 2.8 Day-to-day DevOps cheat-sheet

```bash
mvn -B clean package                 # non-interactive CI build
mvn -DskipTests package              # build fast (unit tests skipped)
mvn -Dmaven.test.skip=true package   # skip compiling tests too
mvn verify                           # run full checks before install/deploy
mvn dependency:tree                  # inspect dependency graph/conflicts
mvn help:effective-pom               # see merged POM (incl. Super POM)
mvn help:effective-settings          # see merged settings (mirrors, servers)
mvn -o package                       # offline build (use ~/.m2 only)
```

> ⚠️ **Common correction:** `mvn clean install` **does not deploy**.
> **Deploy** only happens with `mvn deploy` and a configured `<distributionManagement>`.

---


# Repositories & roles (clean breakdown)

## What is a repository (and why)?  *(see Figure 1)*

![Alt text](/images/8c.png)

A **Maven repository** is a storage service that holds:

* **Artifacts** (JAR/WAR/EAR), **POMs**, **plugin binaries**, plus **metadata & checksums**.
* It serves two jobs: **resolve** (download what your build needs) and **publish** (upload what you build).
* Repositories enable **caching** (faster/offline), **governance** (license/security policies), and **reproducible** builds across laptops and CI.

## Local repository (cache)

* **Path:** `~/.m2/repository` (override via `~/.m2/settings.xml` → `<localRepository>`).
* **Role:** First place Maven looks. If an artifact is already cached, no network call is made. Enables **offline** builds (`mvn -o ...`).

## Remote repositories (three common types)  *(right side of Figure 1 & 2)*


![Alt text](/images/8d.png)

1. **Company-managed (private)**
   Examples: **Sonatype Nexus**, **JFrog Artifactory**, or a cloud artifact service.
   Acts as a **proxy/cache** for public repos and a **host** for internal **releases** and **snapshots**. Enforces org policies, improves speed, and gives deterministic builds.

2. **Maven Central (public)**
   The default public repo wired in via the **Super POM**. Even with zero config, Maven can reach Central (unless you redirect with a mirror).

3. **Third-party vendor repos** (public or private)
   Hosted by vendors/projects for commercial SDKs or specialized libs. You add them explicitly in **`<repositories>`** / **`<pluginRepositories>`**, or aggregate them **behind your corporate group repo** in Nexus/Artifactory.

## Where you configure things  *(left column of both figures)*

* **Project `pom.xml`**:

  * **`<repositories>` / `<pluginRepositories>`** → where to **download** from.
  * **`<distributionManagement>`** → where to **upload** (`mvn deploy`) releases/snapshots.
* **User `~/.m2/settings.xml`**: **mirrors**, **servers** (credentials), **proxies**, local repo path.
* **Global `$MAVEN_HOME/conf/settings.xml`**: org-wide defaults (rarer).
* **Rule of thumb:** keep **secrets & mirror rules** in `~/.m2/settings.xml`; keep **deploy targets** (URLs/ids) in the **POM**; avoid hard-coding credentials in the POM.

---

## Resolution order (who gets checked, in what order)

Maven walks this path for **downloads** (blue arrows in the diagrams):

1. **Local cache (`~/.m2/repository`)**
   Your machine’s artifact cache. If the exact GAV is already here, Maven uses it immediately—no network calls, supports offline builds.

2. **Mirror (if configured)**
   A redirect defined in `~/.m2/settings.xml` (usually a Nexus/Artifactory **group** URL). With `mirrorOf="*"`, *all* requests go to this single front door, which serves from cache or fetches from its upstreams.

3. **Declared remotes (in order)**
   Repositories you list in your **POM** (`<repositories>` / `<pluginRepositories>`). Maven queries them in the sequence you declared—unless a catch-all mirror intercepts first.

4. **Central (Maven Central)**
   The default public repository, wired in via the Super POM. Maven reaches Central only if you haven’t redirected traffic through a mirror (or if your mirror is scoped and doesn’t match Central).

> **Color legend in Figure 2**
> **Blue** = resolve/download path.
> **Orange** = deploy/upload path (to releases/snapshots).


---

## What is a “mirror”?  *(center block in Figure 2)*

A **mirror** is a redirect in `settings.xml` that points multiple repos to **one front door**—usually your **Nexus/Artifactory group URL**.

* With `mirrorOf="*"`, **all** download requests go through that URL.
* The mirror then serves from its **cache** or **fetches upstream** (Central, vendor, internal) using its own configuration.

> **Important (shown in Figure 2):**
> A “match-all” mirror **does not** fall back to Central automatically. If the mirror can’t find an artifact and it isn’t configured to proxy Central/vendor repos, **resolution fails**. Make sure your mirror proxies **every upstream you need**.

---

## Deploy vs Resolve (don’t mix them up)  *(orange arrows in Figure 2)*

* **Resolve (download)**: sources are `pom.xml` **`<repositories>` / `<pluginRepositories>`** (plus any **mirrors** in `settings.xml`).
* **Deploy (upload)**: targets come from the POM’s **`<distributionManagement>`** and credentials from `~/.m2/settings.xml` **`<servers>`** (ids must match).

  * `mvn install` → copies to **local** repo (`~/.m2/...`).
  * `mvn deploy` → uploads to the **remote** releases/snapshots repo.

---

## Production pattern (what Figure 2 shows)

1. **Use a single “group” mirror** (Nexus/Artifactory) via `mirrorOf="*"` so every build hits one front door.
2. Configure that mirror to proxy **Central** + **vetted vendor repos** + **your internal** repos.
3. In the **POM**, set **`<distributionManagement>`** for **releases** and **snapshots** (upload targets).
4. In **`~/.m2/settings.xml`**, store **credentials** ( `<servers>` ) and the **mirror** rule ( `<mirrors>` ).
5. Result: **simple CI config**, **governed traffic**, **reproducible builds**.

---

## Configuration hierarchy (which wins)

Maven merges configuration; the nearer one wins:

1. Global settings (`$MAVEN_HOME/conf/settings.xml`)
2. User settings (`~/.m2/settings.xml`)
3. Project POM (`pom.xml`)
4. Profiles (in either file)

> **Production note:** Prefer **user settings** for secrets and mirrors (easy rotation, safe from Git). Reserve **global** for read-only defaults (e.g., a curated classroom image). Keep **deploy URLs** in the POM; keep **credentials** in `settings.xml`.

---

## Copy-paste examples (exactly as shown in Figure 2)

### A) `~/.m2/settings.xml` — mirror + credentials

```xml
<!-- ~/.m2/settings.xml (mirror + credentials) -->
<settings>
  <mirrors>
    <mirror>
      <id>corp-group</id>
      <mirrorOf>*</mirrorOf> <!-- match ALL repos, including Central -->
      <url>https://nexus.example.com/repository/maven-group</url>
    </mirror>
  </mirrors>

  <!-- Credentials for deploy (ids MUST match POM <distributionManagement>) -->
  <servers>
    <server>
      <id>releases</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>
    <server>
      <id>snapshots</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
```

### B) `pom.xml` — deploy targets (releases & snapshots)

```xml
<!-- pom.xml (deploy targets) -->
<distributionManagement>
  <repository>
    <id>releases</id>
    <url>https://nexus.example.com/repository/maven-releases</url>
  </repository>
  <snapshotRepository>
    <id>snapshots</id>
    <url>https://nexus.example.com/repository/maven-snapshots</url>
  </snapshotRepository>
</distributionManagement>
```

### C) (Optional) If you’re **not** using a match-all mirror

```xml
<!-- pom.xml: add a vendor repository explicitly -->
<repositories>
  <repository>
    <id>acme-vendor</id>
    <url>https://repo.acme.com/maven/releases</url>
    <releases><enabled>true</enabled></releases>
    <snapshots><enabled>false</enabled></snapshots>
  </repository>
</repositories>

<pluginRepositories>
  <pluginRepository>
    <id>acme-vendor-plugins</id>
    <url>https://repo.acme.com/maven/plugins</url>
  </pluginRepository>
</pluginRepositories>
```

---

### D) Securing downloads (credentials for mirror)

In production, your download mirror (Nexus/Artifactory) is usually not open to everyone. You should also add credentials for the **mirror id** so that only authorized users can download artifacts and dependencies.

```xml
<!-- ~/.m2/settings.xml (add creds for download mirror too) -->
<settings>
  <mirrors>
    <mirror>
      <id>corp-group</id>
      <mirrorOf>*</mirrorOf>
      <url>https://nexus.example.com/repository/maven-group</url>
    </mirror>
  </mirrors>

  <servers>
    <!-- deploy creds (as before) -->
    <server>
      <id>releases</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>
    <server>
      <id>snapshots</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>

    <!-- download creds for the mirror (id must match <mirror><id>) -->
    <server>
      <id>corp-group</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
```

This way, Maven uses authenticated access for both uploading (releases/snapshots) and downloading (via the `corp-group` mirror), instead of allowing anyone to pull from your internal repository.

---
## Quick FAQ (ties back to the diagrams)

* **Does `mvn deploy` ship my app to a VM?**
  No. It **uploads artifacts** to a repository (e.g., Nexus/Artifactory) using the **releases/snapshots** URLs from **`<distributionManagement>`**.

* **Why use a mirror?**
  To centralize policy, cache, and performance. With `mirrorOf="*"`, the **mirror becomes the front door** and your builds never talk directly to the internet.

* **What if the mirror can’t find a dependency?**
  If you use `mirrorOf="*"`, Maven **won’t** fall back to Central by itself. **Fix the mirror configuration** (proxy Central/vendor upstreams) or relax the mirror rule.

* **Where do credentials live?**
  In **`~/.m2/settings.xml`** `<servers>`. Never in the POM. Use **env vars** or your CI secret store to inject values.

---

## Super POM & Parent POM: Maven Defaults and Org-Level Standards

### Super POM (and how real projects use parents)

**Super POM (built-in default POM)**
Every `pom.xml` you write **implicitly inherits** from Maven’s **Super POM** (a default POM bundled inside Maven).
It defines **global defaults**, for example:

* Default **repositories** (Maven Central).
* Default **source/resource dirs** (`src/main/java`, `src/test/java`, `src/main/resources`, …).
* Default **plugin–phase bindings** (e.g., `compile` → `compiler:compile`, `test` → `surefire:test`).
* Basic **reporting** and other sensible defaults.

You never edit the Super POM directly; you only **override/extend** its values in **your** `pom.xml`.

> **Tip:** Run `mvn help:effective-pom` to see your POM **plus** everything inherited from the Super POM (and any parent POM). This is the “truth” Maven actually uses.

---


### Parent POM (what you control in production)

On top of the **Super POM**, teams usually add an explicit **parent POM**:

```xml
<parent>
  <groupId>com.cwvj</groupId>
  <artifactId>cwvj-parent</artifactId>
  <version>1.0.0</version>
</parent>
```

A **parent POM** is just another POM you own that child projects inherit from. In production it is used to:

* Centralize **dependencyManagement** (shared versions/BOMs).
* Pin **pluginManagement** (same plugin versions across all services).
* Set common **repositories**, **properties** (e.g., `java.version`), and **profiles**.
* Enforce org-wide rules (e.g., **Maven Enforcer**: no SNAPSHOTs, dependency convergence, etc.).

Each microservice/module then has a **small child POM** that focuses on **service-specific** bits (GAV, deps, maybe 1–2 extra plugins), while:

* The **parent POM** provides org-level standards, and
* The **Super POM** (built into Maven) still sits at the very top, providing global defaults for *every* project.

---

#### Example: what a child POM inherits from the parent

**Parent POM (`cwvj-parent`)**

```xml
<project>
  <groupId>com.cwvj</groupId>
  <artifactId>cwvj-parent</artifactId>
  <version>1.0.0</version>
  <packaging>pom</packaging>

  <properties>
    <java.version>17</java.version>
    <spring.boot.version>3.3.4</spring.boot.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <!-- Spring Boot BOM for all services -->
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>${spring.boot.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <artifactId>maven-compiler-plugin</artifactId>
          <version>3.13.0</version>
          <configuration>
            <release>${java.version}</release>
          </configuration>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
</project>
```

**Child POM (e.g., `payments-service`)**

```xml
<project>
  <parent>
    <groupId>com.cwvj</groupId>
    <artifactId>cwvj-parent</artifactId>
    <version>1.0.0</version>
  </parent>

  <artifactId>payments-service</artifactId>
  <version>1.2.0</version>

  <dependencies>
    <!-- Version comes from parent’s Spring Boot BOM -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Version for junit-jupiter also comes from parent BOM (if added there) -->
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <!-- Uses compiler plugin + java.version from parent’s pluginManagement/properties -->
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

**What the child actually gets “for free”:**

* **Spring Boot + JUnit versions** from parent’s `dependencyManagement` (via BOM).
* **`java.version`** and **compiler config** from parent’s `<properties>` + `<pluginManagement>`.
* Your child POM stays **small and focused**, while org-wide standards live in the parent (and global defaults in the Super POM).

---

# Demo 2: Build with Maven in Jenkins and run as a Docker container

In Demo 1, you learned what Maven does and how artifacts flow. Now we’ll **automate those same Maven steps in Jenkins** and **containerize the resulting JAR**, then run it locally on the Docker host.

## What you’ll need (quick prerequisites)

* A Jenkins running in Docker **with access to Docker** (Docker CLI + Docker socket mounted, e.g., `-v /var/run/docker.sock:/var/run/docker.sock`).
* Network access from the Jenkins container to reach Maven Central (or your corporate mirror).
* Java and Maven available **inside** the Jenkins container.

> You can use this link to spin up the Jenkins container required for these demos:
[https://github.com/CloudWithVarJosh/Jenkins-Basics-To-Production/tree/main/Day%2005#step-1-recreate-jenkins-with-the-docker-socket-mounted](https://github.com/CloudWithVarJosh/Jenkins-Basics-To-Production/tree/main/Day%2005#step-1-recreate-jenkins-with-the-docker-socket-mounted)


---

## Step 1: Install Maven inside the Jenkins container

```bash
docker exec -it -u root jenkins bash
apt update
apt install -y maven
mvn --version  # verify Maven is installed
exit
```

**Why:** Jenkins runs inside a container; Maven must be present there to execute `mvn` builds.

---

## Step 2: Create a Freestyle job in Jenkins

1. **New Item** → name it `maven-job` → **Freestyle project**.
2. **Build Steps** → **Execute Shell** → paste the script below.

### What this script does (at a glance)

* **Generates** a minimal Java app using the Maven **Archetype** (Hello World).
* **Builds** it with Maven to produce `target/my-app-1.0-SNAPSHOT.jar`.
* **Creates** a minimal **Dockerfile** (Java 17 JRE image) and a **.dockerignore**.
* **Builds** a **local** Docker image and **runs** it, printing “Hello World!”.

---

## Execute Shell — paste this as-is

```bash

# 1) Generate a sample Maven project (Hello World)
mvn archetype:generate \
  -DgroupId=com.mycompany.app \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false

cd my-app

# 2) Build the JAR (clean workspace, skip tests for speed)
# -B: batch mode (non-interactive), good for CI logs
# output: target/my-app-1.0-SNAPSHOT.jar
mvn -B -DskipTests clean package

# 3) Create a minimal runtime Dockerfile
# Using a small OpenJDK 17 JRE base (Temurin)
cat > Dockerfile <<'EOF'
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/my-app-1.0-SNAPSHOT.jar /app/app.jar
ENTRYPOINT ["java","-cp","/app/app.jar","com.mycompany.app.App"]
EOF

# Keep build context small (don’t send everything to Docker daemon)
cat > .dockerignore <<'EOF'
target/*
!target/my-app-1.0-SNAPSHOT.jar
.git
.gitignore
EOF

# 4) Build the image locally
# Tag is local-only; no push in this demo
docker build -t cwvj-java-hello:local .

# 5) Run the container locally (and delete it after exit)
echo "----- Container output below -----"
docker run --rm --name cwvj-java-hello cwvj-java-hello:local
echo "----------------------------------"
```

---

## Step 3: Verify the run

* Open the Jenkins **Console Output**.
* You should see your build steps, the Docker build logs, and finally:

```
----- Container output below -----
Hello World!
----------------------------------
```

> Tip: The Jenkins workspace path (e.g., `/var/jenkins_home/workspace/maven-job/my-app`) will contain `pom.xml`, `src/`, `target/`, `Dockerfile`, and `.dockerignore`. Explore it to reinforce how sources → JAR → image was produced.

---

## What you just automated (DevOps view)

* **Archetype →** standardized project structure & starter POM.
* **Maven lifecycle →** `validate → compile → package` to produce a **repeatable** JAR.
* **Containerization →** minimal Java 17 **runtime** image; app launched via `java -cp`.
* **Local deploy →** `docker run` on the **same** Docker host Jenkins can reach.

---

## Common variations (for later)

* **Executable JAR:** add a `Main-Class` manifest (via `maven-jar-plugin`) and use `java -jar`.
* **Fat/uber JAR:** use **maven-shade-plugin** to bundle dependencies inside one JAR.
* **Push to a registry:** add `docker login`, `docker tag`, `docker push` steps (disabled here by design).
* **Use a Maven mirror:** configure `~/.m2/settings.xml` with a corporate **mirror** to speed up and govern dependency resolution.

That’s it. You’ve turned a plain Maven build into a one-click Jenkins job that builds, images, and runs a Java “Hello World” app—end-to-end.

---

# Conclusion

Maven’s power comes from **declarative intent + conventions**: the POM models *what* you want; lifecycles and plugins perform *how* consistently. Once you grasp **coordinates (GAV)**, **scopes**, **dependencyManagement vs dependencies**, and **default bindings**, you can predict any build—locally or in CI. Pair this with a sane repository strategy (**local → mirror → upstreams**) and you get **repeatable, auditable artifacts** that promote cleanly across environments. The Jenkins demo proved the loop: **generate → build → package → containerize → run**. From here, you can add coverage, quality gates, SBOMs, signing, and promotion policies without changing your mental model.


<!-- 9/. -->


# SonarQube Tutorial for DevOps | Introduction to DevSecOps

## Video reference for this lecture is the following:
---
## ⭐ Support the Project  
If this **repository** helps you, give it a ⭐ to show your support and help others discover it! 

# **Introduction**

Modern software delivery is no longer just about shipping features quickly — it’s about shipping them **quickly, reliably, and securely**.
This lecture walks you through a **complete DevSecOps workflow**, combining **Maven, Jenkins, Docker, and SonarQube** to enforce code quality and security directly inside your CI pipeline.

You’ll learn how security shifts **left** in the SDLC, how SonarQube performs **SAST, code quality checks, and coverage analysis**, and how a real CI job can be wired to **fail automatically** when code does not meet your security or quality thresholds.

By the end, you will understand not just **how** to integrate SonarQube, but more importantly **why** DevSecOps pipelines are designed this way in modern engineering teams.

---

# Pre-requisites for this lecture

To follow the DevSecOps and SonarQube flow end-to-end, these three sessions will really help, especially because we’ll **conclude this lecture with a CI/CD pipeline that uses both Maven and SonarQube**, understanding these foundations makes that final pipeline much easier to follow.


1. **Modern SDLC Explained | Build Automation & Real-World Insights**

   * YouTube Video: [Modern SDLC Explained](https://youtu.be/imEHsgvJbYo)
   * GitHub Notes: [ Modern SDLC](https://github.com/CloudWithVarJosh/Jenkins-Basics-To-Production/tree/main/Day%2001)  
     **Why this pre-requisite:** Gives you the big picture of how modern SDLC, builds and environments are structured, so you know *where* DevSecOps controls will eventually sit.


2. **CI/CD Explained | How Pipelines Work & Branching Strategies**

   * YouTube Video: [CI/CD Explained](https://www.youtube.com/watch?v=szPE1NKc614&ab_channel=CloudWithVarJosh)
   * GitHub Notes: [CI/CD & Branching Strategies](https://github.com/CloudWithVarJosh/Jenkins-Basics-To-Production/tree/main/Day%2002)  
     **Why this pre-requisite:** Explains pipeline stages, promotions and branching, so it’s clear *at which stage* in CI/CD we plug in SAST, DAST and SonarQube quality gates.

> Both the above videos are from my **Jenkins: Basics to Production** course, but the concepts are **tool-agnostic** and give you a solid, real-world view of how production-grade CI/CD implementations are designed.

3. **Maven Tutorial for DevOps | Maven Beginner Tutorial**

   * YouTube Video: [Maven Tutorial for DevOps](https://www.youtube.com/watch?v=3OKc5y_3wMM&ab_channel=CloudWithVarJosh)
   * GitHub Notes: [Maven Lecture Notes](https://github.com/CloudWithVarJosh/Maven-For-DevOps/blob/main/README.md)  
     **Why this pre-requisite:** In this lecture SonarQube is wired through **Maven phases**, so knowing how Maven builds, tests and packages your app makes it easier to understand exactly *when* SAST (Sonar) runs.


---

## What is DevSecOps and why it is important

![Alt text](/images/s1.png)

### Why DevSecOps

* **Late security checks create failures at release time.** Traditional models rely on a penetration test or manual review near go-live, which triggers last-minute defects, costly rework, and friction between security and engineering.
* **Manual, non-repeatable checks hurt speed and compliance.** Many security checks like SAST, SCA, and DAST were run manually or in silos. Even when automated, they often ran out of sequence and without a single gate. This made runs slow, hard to audit, and inconsistent across teams, so proving compliance was difficult. What we want is a pipeline that orchestrates these checks in the required order and records auditable results.
* **Hidden risk accumulates in code and dependencies.** Without continuous checks, issues in custom code and third-party libraries slip through until production, increasing incident likelihood and remediation cost.

> **Penetration testing:** a simulated cyber attack on your app, network, or infra to find weaknesses before real attackers do. Testers probe like an attacker, attempt exploitation, then report findings for remediation.

### What is DevSecOps

DevSecOps stands for **Development, Security, and Operations**. It is a software engineering approach that integrates security practices into **every phase of the Software Development Life Cycle (SDLC)** and the **DevOps lifecycle**. The goal is to make security **continuous, automated, and shared** across teams, not a separate phase at the end.

> **SDLC:** The end-to-end product process (requirements, design, build, test, deploy, maintain); **defines what and why**.
**DevOps lifecycle:** The continuous delivery loop inside SDLC (build, test, release, deploy, operate, monitor, feedback); **focuses on how** to deliver and operate quickly and reliably.



> DevOps, DevSecOps, and the SDLC are **not tools** or products you can buy. They are **methodologies and practices** you apply while designing, building, testing, deploying, and operating software. Tools help implement parts of these methods, but the real value comes from **people, process, and principles**. Understand the **why and how** first, then pick tools that support your process, not the other way around.


**How DevSecOps fits into DevOps:**

* DevOps focuses on **speed, collaboration, and reliability**; automating build, test, and deployment to deliver software faster.
* DevSecOps **extends DevOps** by embedding security into the same workflows, ensuring every build and release is automatically checked for **vulnerabilities, compliance, and code quality**.
* You can think of it as **DevOps + Security**; same automation principles, but with **secure-by-design** guardrails built into the pipeline.

**In short:** DevOps delivers software quickly and reliably; DevSecOps delivers it **quickly, reliably, and securely.**

**Core DevSecOps practices:**

* **Security integrated across planning, coding, build, testing, deploy.** Not a separate late activity, security controls are part of everyday delivery work.
* **Continuous, automated checks inside CI/CD.** Every pipeline run is evaluated for quality and security using repeatable SAST, coverage, and dependency scans, not just major releases.
* **Clear ownership across developers, security, and operations.** Policies define who fixes what by when; gates and metrics make accountability visible.


---

## Key DevSecOps terms and concepts

![Alt text](/images/s2.png)

**Before we dive into tools,** map the **key DevSecOps check types** you will use in pipelines: **SAST** for code security, **DAST** for runtime security, **SCA** for dependency risk, and **Code Quality checks** for maintainability. Know **what each does** and **where it runs** so you can place them in the right stages and interpret results correctly.

> **SAST, DAST, and SCA are not tools**; they are **methodologies** and categories of checks. Specific tools (for example SonarQube, ZAP, Snyk) **implement** these methods. Keep the distinction clear: **method first**, then choose tools to perform it in your pipeline.



**SAST (Static Application Security Testing)**

* SAST means testing an application for security issues *from the source code, bytecode, or even compiled binaries / machine code*, **without running the application**; these tools scan code and configuration to find vulnerabilities such as **SQL injection, hard coded credentials, insecure APIs** and other dangerous patterns.
* SAST tools **integrate with IDEs and CI pipelines** (for example VS Code, IntelliJ, Jenkins) so developers get instant feedback while they code and every build is automatically checked for security issues.
* **Popular tools:** SonarQube, Checkmarx, Fortify Static Code Analyzer, Snyk Code, GitHub Advanced Security (CodeQL), Semgrep.

**DAST (Dynamic Application Security Testing)**

* DAST means testing an application *while it is running*, usually from the outside **like an attacker would**, by sending real HTTP requests with different payloads and patterns to see whether they can trigger **injection, XSS, authentication issues** or other runtime security problems.
* DAST tools focus on the **running application and its endpoints** rather than the source code, and are often used for penetration testing and dynamic pre production security assessments.
* **Popular tools:** OWASP ZAP, Burp Suite, Netsparker / Invicti, Acunetix, AppSpider.


**Code quality checks**

* Code quality checks focus on **correctness and maintainability** rather than pure security, flagging long or complex methods, duplicated logic, poor naming, dead code and other **code smells** that make systems harder to understand, test and evolve.
* They help keep the codebase clean so that future changes are safer and less error prone.
* **Popular tools:** SonarQube, SonarLint, ESLint (JavaScript), Pylint and Flake8 (Python), PMD and Checkstyle (Java), RuboCop (Ruby).


**Dependency scanning (SCA – Software Composition Analysis)**

* Dependency scanning analyzes the **third party libraries and frameworks** your application uses and compares their versions against vulnerability and license databases to detect **known vulnerable or non compliant components**.
* It is especially important because a large part of modern applications is built from open source and vendor packages, not just your own code.
* **Popular tools:** Snyk, OWASP Dependency-Check, GitHub Dependabot, GitLab Dependency Scanning, WhiteSource or Mend, JFrog Xray, Aqua Trivy, Grype.

  > SAST only checks for vulnerabilities in **your own code and configuration**; it does not detect vulnerabilities inside the **third party dependencies** you declare.
  Think of it as:
  > SAST = vulnerabilities in **your code**
  > SCA = vulnerabilities in **your dependencies**

**SBOM (Software Bill of Materials)**

* An SBOM is a **machine readable inventory** of all components, versions and licenses in your application, container image and base OS layers.
* Generate SBOMs in CI and **attach them to artifacts** so you can rescan builds later when new CVEs are published and maintain supply chain transparency.
* **Popular tools and formats:** Syft, CycloneDX Maven plugin, SPDX tools; formats **SPDX** and **CycloneDX**.

---
**SCA vs SBOM — clarified**

* **SCA (Software Composition Analysis):** Actively *analyzes* an application’s dependencies against vulnerability and license databases, enforces allow/deny policies, and raises alerts or blocks builds when risks are found.
* **SBOM (Software Bill of Materials):** A *machine-readable inventory* of components, versions and licenses attached to an artifact — it does **not** scan for issues itself, but enables traceability, reproducible audits, post-release rescans and fast impact analysis when new CVEs are published.

One-line takeaway:
**SCA = active risk detection and policy enforcement. SBOM = authoritative inventory for traceability and rescans.**

---

### **Important notes**

* Many modern platforms perform **multiple DevSecOps functions**. For example, **SonarQube** combines **SAST** and **code quality** checks while ingesting **test coverage reports** from tools like **JaCoCo**. **Snyk** integrates **dependency scanning**, **SAST**, and **container image scanning** in a single platform. Similarly, **GitHub** and **GitLab** include **built-in SAST**, **dependency**, and **container security scanners** within their CI/CD pipelines.

* Combined, **SAST, DAST, code quality, test coverage, dependency scanning, and SBOM** ensure that code is not only **functional** but also **secure, maintainable, and compliant** before promotion through the pipeline. In this lecture, we’ll focus on **SAST, code quality, and coverage**, demonstrating how **SonarQube** enforces these checks in a CI workflow.

* **SBOM complements SCA** by providing a **post-build inventory** of all components and versions used in an artifact. Generate SBOMs during CI for every build or image using formats like **SPDX** or **CycloneDX**. These SBOMs can later be **re-evaluated** against updated vulnerability feeds to identify newly published CVEs without re-scanning the artifacts themselves.

---

## What is SonarQube and where it fits in CI/CD

**SonarQube** is a **comprehensive platform for continuous code inspection, quality governance, and static analysis**. It automatically analyzes source code, bytecode, or binaries on every commit, identifying **bugs, security vulnerabilities, code smells, duplications, and test coverage gaps** long before the code reaches production. In essence, it turns static analysis and code quality management into a **continuous, automated process** that runs across every repository and every pipeline.

When integrated into a **CI/CD pipeline**, SonarQube becomes a **quality and security gate**—a checkpoint every build must pass before packaging, deployment, or release. It shifts defect detection left by embedding SAST and maintainability checks directly into developers’ daily workflow and enforces measurable standards through **quality gates and policies**. For DevOps and platform teams, it provides **central visibility** into the health of codebases, ensuring consistency, compliance, and traceability across projects.

SonarQube’s capabilities span three major pillars that together deliver full-spectrum assurance for both developers and DevSecOps teams:

![Alt text](/images/s3.png)

**1. Code coverage**

* **What it is:** Code coverage is the percentage of your source code that automated tests actually execute. If tests run 80 out of 100 lines, coverage is **80%** — it shows what’s being exercised, not whether tests are good.

* **How teams use it:** Teams usually enforce minimum coverage on **new code** with quality gates. SonarQube does not run tests; it **imports coverage reports** from language-specific tools and fails the gate if the new-code threshold is missed. Example reporters: **JaCoCo (Java)**, **Cobertura (Java)**, **LCOV / Istanbul (JavaScript)**, **coverage.py (Python)**.

* **Compiled vs interpreted (short):**

  * **Compiled (Java, C#):** test runner (JUnit, NUnit) executes tests; a coverage agent (JaCoCo, OpenCover) instruments bytecode during the run and writes reports.
  * **Interpreted (JS, Python):** test runner (Jest, pytest) executes tests; a reporter (Istanbul, coverage.py) records executed lines and emits reports.

* **Who does what:** Coverage tools do not run tests; test frameworks run them and coverage tools only record what ran, then SonarQube reads those reports.

* **One practical tip:** Use coverage to find untested areas, but pair it with good assertions or mutation testing — high coverage alone is not a guarantee of correct tests.

> Surefire and Failsafe are Maven plugins that run tests in CI: Surefire runs unit tests in the `test` phase, Failsafe runs integration tests in `integration-test`/`verify`.
You still need a test framework (JUnit or TestNG) to write tests; the plugins invoke those libraries to execute test methods.
JaCoCo instruments the JVM while tests run and writes coverage reports (XML/HTML).
SonarQube reads those reports to show coverage and enforce quality gates.



**2. Code security (SAST)**

* SonarQube runs **static application security tests** to flag **vulnerabilities, security hotspots, and security-sensitive bugs**, catching risks early in pull requests or CI rather than in production.
* Findings are categorized by **type and severity** for clear prioritization, helping teams meet security SLAs as part of the pipeline.

**3. Code quality (maintainability and reliability)**

* The code is not well written but still performs its intended function.
* SonarQube detects **code smells & code duplication,** that make systems harder to understand, test, and evolve, even if the code “works” today.
* Treating these as first-class findings helps teams manage **technical debt** with data and keep the codebase healthy over time.

> **Technical debt:** Shortcuts in code or design taken to move fast now that make the code harder and slower to change later. Treat these shortcuts as work to be fixed later, prioritize by impact, and schedule time to pay them down.


Overall, think of SonarQube as a **central, always-on code review assistant for DevOps teams** that runs on every build and every change, with **security (SAST)** and **quality** checks enforced through **quality gates**.


---

## SonarQube issue types: bugs, smells, duplication, vulnerabilities, security hotspots

SonarQube raises *issues* whenever something does not meet your quality or security standards. Different issue types help you understand the **impact** and **urgency** of what needs to be fixed.

**Bug**

* A **bug** is a defect in the code that can cause incorrect behaviour, crashes or unexpected results at runtime, for example a null pointer dereference, wrong `if` condition, resource leak (file or connection not closed) or a concurrency issue.
* Bugs directly affect how the application works, so they usually carry higher severity and should be **fixed early** to avoid production incidents and hard to debug failures.

**Code smell**

* A **code smell** is a sign of poor design, bad coding style or low maintainability, even though the code “works” today; examples include very long methods, deeply nested conditionals, magic numbers and large classes doing too many things.
* Smells do not usually break production immediately, but they make code **harder to understand and change**, increasing the risk of future bugs, so SonarQube highlights them as places where refactoring will pay off.

**Duplication**

* **Duplication** refers to repeated code blocks in multiple places, often copy paste; instead of repeating the same logic, it is better to extract a function or method and reuse it.
* High duplication makes maintenance harder, because every bug fix or change has to be applied in many locations and it is easy to miss one; SonarQube measures duplicated lines so you can **target refactoring** and reduce this risk.

**Vulnerability**

* A **vulnerability** is an exposed part of your code that could be exploited by an attacker, such as insecure handling of user input, hard coded credentials, unsafe deserialization, SQL injection, XSS or weak cryptographic algorithms.
* Vulnerabilities are directly related to **application security** and are treated as high priority findings; SonarQube helps you catch them during development rather than discovering them during a security incident.

**Security hotspot**

* A **security hotspot** is a piece of code that is *potentially sensitive* from a security point of view and **requires human review**; the pattern itself is not always wrong, but it becomes risky if used incorrectly.
* Typical examples include use of cryptographic APIs, manual construction of SQL queries, or configuration that affects authentication and authorization; SonarQube marks these as hotspots so a developer or security engineer can review them and either confirm they are safe or create proper vulnerability issues.

By combining these issue types, SonarQube gives you a complete view of **reliability** (bugs), **maintainability** (code smells and duplication) and **security** (vulnerabilities and hotspots).

---

## **End-to-End Production DevSecOps Flow (Java + Maven)**

This workflow shows how a modern Java application moves from source code to production using DevSecOps practices. The flow is **CI/CD tool agnostic** — the same stages work whether you use **Jenkins, GitHub Actions, GitLab CI, or Bitbucket Pipelines**.
Each phase embeds security, quality, and compliance checks to ensure production-ready software.

![Alt text](/images/s4.png)


#### 1. Checkout private Git repo

* The pipeline pulls source, `pom.xml`, and `Dockerfile` from a **private Git repo**, triggered by a push or a pull request.
* Best practice: protect main branches and run CI on **pull requests**, not direct pushes; require PR checks before merging so pipelines validate changes.


#### 2. Build + Test (CI Phase)

* **JUnit / TestNG** are the test frameworks; **Surefire** runs unit tests and **Failsafe** runs integration tests in the appropriate Maven phases.
* **Run unit tests:** `mvn test` — executes Surefire-bound unit tests during the test phase.
* **Run full build + integration tests:** `mvn verify` — runs package then Failsafe integration tests and verification.
* **Tests run in CI** so code behaviour is validated early; integration tests run against temporary environments or containers when needed.
* **JaCoCo** instruments the JVM during tests and writes a coverage report consumed later by SonarQube.
* **Coverage shows which code** was exercised and helps gates ensure new code is tested.

#### 3. Run SCA & Generate SBOM

* **SCA tools** (Snyk, Dependency-Check) scan dependencies during build to detect known vulnerabilities.
* **This catches risky third-party libraries** early and can create fix PRs or fail the build depending on policy.
* **Generate an SBOM** (CycloneDX / Syft) and persist it with the build artifact.
* **The SBOM is a machine-readable inventory** you can rescan after release when new CVEs are published.

> Note: SCA can be configured to **fail the pipeline**; for example if critical/high severity vulnerabilities are found or if a dependency has a disallowed license. Use policy-driven severity thresholds to control blocking behavior.

#### 4. SonarQube Analysis (static)

* **SonarQube** imports the JaCoCo coverage report, runs SAST rules, and checks code quality and maintainability.
* **Results are visible centrally** so teams can triage security hotspots, bugs, and code smells across repos.
* A **Quality Gate** enforces thresholds; fail the gate stops the pipeline, pass allows packaging to continue.
* **Quality Gates turn policy into automation** so problematic changes are blocked before packaging.

> Note: A failing quality gate (for example low coverage or new critical issues) will cause the scanner to return a non-zero exit and **fail the pipeline** when `-Dsonar.qualitygate.wait=true` or equivalent check is used.



#### 5. Package & Containerize

* The app is **packaged with Maven** and a **Docker image** is built and tagged for registry upload.
* **Packaging produces the deployable artifact** that will be promoted through staging and production.

> Note: if you already ran `mvn verify` in the Build + Test stage, running `mvn package` here will re-run earlier lifecycle phases and slow the pipeline.
> Instead, prefer one of these lightweight options to avoid duplicate work:
>
> * Use the existing artifact from `target/` produced earlier (recommended).
> * Run `mvn package -DskipTests` to produce the JAR without re-running tests.
> * Invoke the jar plugin directly after compile if you only need the archive: `mvn org.apache.maven.plugins:maven-jar-plugin:3.4.2:jar` (ensure classes are already compiled).
Refer this for for info.: https://github.com/CloudWithVarJosh/YouTube-Standalone-Lectures/tree/main/Lectures/08-maven#common-pluginsgoals-each-goal-shows-its-phase

Use the option that best fits your CI job layout so packaging and containerization stay fast and deterministic.


#### 6. Push image + SBOM to registry (ECR)

* **Push both the image and its SBOM** to the registry using ORAS or attestation tooling like Cosign.
* **SBOM travels with the image** so security teams can rescan it later against new CVEs.
* In normal setups, the **image and its SBOM are pushed separately** but stored under the same tag or digest for easy lookup.
* For Maven/JAR builds, teams similarly **upload the JAR and its SBOM together** to Nexus or Artifactory so every artifact has an attached SBOM for later audits.


#### 7. Deploy to Staging

* The **CI/CD orchestrator** (Jenkins, Argo, GitHub Actions, GitLab) deploys the image to staging.
* **Deploying to a realistic environment** exposes integration points so pre-prod tests and targeted dynamic scans can run.
Here is the refined version with a crisp best practice note added:


#### 8. Run DAST & Smoke tests

* Run runtime checks (**OWASP ZAP**, Burp Suite) and lightweight smoke tests (curl, Postman) against deployed endpoints.
* **DAST finds runtime vulnerabilities** and smoke tests verify basic app readiness before promotion.

> **Best practice:** If DAST reports critical or high severity vulnerabilities, the pipeline should **block promotion to production** until the issues are fixed. This is a standard DevSecOps control.


#### 9. Promote to Production

* **Promote only when the Quality Gate and DAST/smoke checks pass**, using a canary then full rollout pattern.
* **Canary rollouts limit blast radius**, letting you observe live behaviour before a full deployment.



#### 10. Continuous Monitoring & SBOM Rescans

* **Continuously monitor production** with observability tools and periodically rescan stored SBOMs against new CVE feeds.
* **This keeps you aware of emerging risks** and enables targeted remediation for specific released images.

> **Production note:** Many teams run **passive or minimal DAST** in production (for example ZAP in *passive mode*) which observes traffic for signs of insecure headers, missing protections or weak configurations **without sending attack payloads**. Active DAST is avoided in prod because it can impact real users, but **passive DAST + WAF + continuous monitoring** adds an extra safety layer.



---

## Lab 1: Install SonarQube on EC2

For the lab, we will keep SonarQube and PostgreSQL on the **same VM**. This is ok for training, and close enough to a small production style deployment on VMs.

### 1. Create the EC2 instance

* AMI: Ubuntu 22.04 LTS
* Instance type: c7i-flex.large (SonarQube likes RAM)
  > **Note:** The instance type **c7i-flex.large** is eligible under the AWS **credits-based free tier**, so you will not incur charges as long as you remain within your credit balance.

* Root volume: 20 GB or more

**Security group (SonarQube VM)**

* Allow SSH (22) from your IP
* Allow HTTP (9000) from your IP and from the Jenkins VM


### 2. Connect to the instance

```bash
ssh -i <your-key>.pem ubuntu@<sonarqube-ec2-public-ip>
```
**Note:** Ensure your SSH private key is readable only by you.
Run:

```bash
chmod 600 ~/.ssh/<your-prvate-key>  
chown $(whoami):$(whoami) ~/.ssh/<your-prvate-key>  
```

**Suggested hostname:** `sonarqube`
This makes the server easy to identify in SSH sessions, monitoring dashboards, and DNS-based service discovery.

```bash
# Set hostname and reload your shell
sudo hostnamectl set-hostname sonarqube
exec bash
```

**Setting the correct timezone**
Set the machine timezone so logs and timestamps are consistent with your locality.
I'll use `Asia/Kolkata`; pick the timezone that matches your location.

```bash
# set timezone to Asia/Kolkata
sudo timedatectl set-timezone Asia/Kolkata

# verify
timedatectl status
# or
date
```

### 3. Install Java 17

SonarQube currently requires Java 17.

```bash
sudo apt-get update
sudo apt-get install -y openjdk-17-jre
java -version
```

You should see Java 17.

### 4. Install PostgreSQL and create DB for SonarQube

In SonarQube, the **database is critical**. It stores:

* All **projects, analyses and measures** (issues, coverage, duplications, ratings, technical debt).
* **Rules, quality profiles, quality gates**, user accounts, tokens and general configuration.

Because this data is so important, in production you will often see enterprises run SonarQube’s database on a **separate, self managed PostgreSQL VM** or use a **managed service such as Amazon RDS for PostgreSQL**, so that performance, backups and high availability can be handled independently from the SonarQube application VM.

For **development and small test setups**, you will sometimes see **H2** being used. H2 is an **embedded, in memory or file based relational database** that is very easy to start but not designed for heavy, multi user production use. It is fine for quick local trials, but for any serious team environment SonarQube recommends **PostgreSQL** instead.


```bash
# Install PostgreSQL and common extensions
sudo apt install -y postgresql postgresql-contrib

# Enable PostgreSQL to start automatically on boot
sudo systemctl enable postgresql

# Start the PostgreSQL service now
sudo systemctl start postgresql
```

**Create SonarQube database and user**

Below are the exact commands to create the database role and the `sonarqube` database, plus a quick connectivity test.
Run the SQL commands as the `postgres` superuser.

```bash
# open the PostgreSQL shell as the postgres superuser
sudo -u postgres psql
```

Inside `psql`, run:

```sql
-- create a login role for SonarQube with a password
CREATE ROLE sonar WITH LOGIN ENCRYPTED PASSWORD 'StrongPasswordHere';
-- Example: CREATE ROLE sonar WITH LOGIN ENCRYPTED PASSWORD 'sonar';

-- create the SonarQube database owned by that role
CREATE DATABASE sonarqube OWNER sonar;

-- grant privileges on the database to the sonar role
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;

-- exit psql
\q
```

Quick verification (run on the VM shell):

```bash
# list roles to confirm the 'sonar' role exists
sudo -u postgres psql -c "\du"

# list databases and owners to confirm the 'sonarqube' DB exists
sudo -u postgres psql -c "\l"

# test connecting exactly as SonarQube will (replace password if needed)
PGPASSWORD='StrongPasswordHere' psql -U sonar -h localhost -d sonarqube -c "\dt"
```

If the last command shows an empty relation list (no tables) and no authentication error, the database and user are configured correctly.
Update `sonar.jdbc.username`, `sonar.jdbc.password`, and `sonar.jdbc.url` in `/opt/sonarqube-current/conf/sonar.properties` to match these values and restart SonarQube.



### 5. Tune kernel settings required by SonarQube

SonarQube uses Elasticsearch internally and needs some kernel tweaks.

```bash
# Increase the maximum number of memory map areas (required by Elasticsearch)
echo 'vm.max_map_count=524288' | sudo tee -a /etc/sysctl.d/99-sonarqube.conf

# Increase the maximum number of file handles
echo 'fs.file-max=131072' | sudo tee -a /etc/sysctl.d/99-sonarqube.conf

# Apply the new sysctl settings
sudo sysctl --system
```

Set ulimits for the `sonar` user by adding to `/etc/security/limits.d/99-sonarqube.conf`:

```bash
# Allow many open files for the sonar user
echo 'sonar   -   nofile   131072' | sudo tee /etc/security/limits.d/99-sonarqube.conf

# Allow many processes for the sonar user
echo 'sonar   -   nproc    8192'   | sudo tee -a /etc/security/limits.d/99-sonarqube.conf
```

> **Note:** These kernel and ulimit tweaks give Elasticsearch (used by SonarQube) enough memory mappings and file descriptors to index code reliably.
> Apply them before starting SonarQube to avoid startup, indexing, or resource-limit failures.


### 6. Create a dedicated sonar user

```bash
sudo useradd -m -d /opt/sonarqube -s /bin/bash sonar
```

### 7. Download and install SonarQube

Reference: https://www.sonarsource.com/products/sonarqube/downloads/

Check the LTS download URL from SonarQube site; as an example:

```bash
# switch to a temporary folder for downloads (keeps /tmp clean and avoids permission issues)
cd /tmp

# download the SonarQube community zip, follow redirects (-L) and write output to sonarqube.zip (-o)
curl -L -o sonarqube.zip "https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-25.11.0.114957.zip"

# install unzip non-interactively (-y auto-accepts prompts)
sudo apt-get update
sudo apt-get install -y unzip

# extract the downloaded archive into /tmp (unzip sonarqube.zip)
unzip sonarqube.zip

# move the extracted folder to a stable location for SonarQube deployment
sudo mv sonarqube-25.11.0.114957 /opt/sonarqube-current

# change ownership recursively (-R) so the sonar system user owns all files and directories
sudo chown -R sonar:sonar /opt/sonarqube-current
```


You can keep `/opt/sonarqube-current` as a symlink later when upgrading.

> In enterprise-grade implementations you would typically see the **Data Center Edition (DCE)** used because it provides application-level high availability.
**DCE** enables clustered SonarQube: multiple app nodes behind a load balancer, dedicated Elasticsearch search nodes, and a shared external database for resilience, scale and zero-downtime maintenance.


### 8. Configure SonarQube to use PostgreSQL

We are configuring SonarQube to connect to the PostgreSQL database you created.
**PostgreSQL default port is `5432`** — use it in the JDBC URL unless your DB uses a different port.

```bash
# edit the main SonarQube configuration file as the 'sonar' user
# (use your preferred editor: vim/nano)
sudo -u sonar vim /opt/sonarqube-current/conf/sonar.properties
```

Uncomment and set these lines (replace the password/host if needed):

```properties
# DB username for SonarQube (the DB user you created)
sonar.jdbc.username=sonar

# DB password for that user; keep this secret and match your DB setup
sonar.jdbc.password=StrongPasswordHere

# JDBC URL: jdbc:postgresql://<host>:<port>/<database>
# default PostgreSQL port is 5432 — using localhost because DB is on same VM
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
```

Notes and quick checks:

* If PostgreSQL runs on a different host, replace `localhost` with the DB host or IP and ensure the DB accepts remote connections (`listen_addresses` and `pg_hba.conf`).
* After saving, restart SonarQube so it picks up the new DB settings.
* If the SonarQube process cannot connect, check PostgreSQL is running and that the `sonar` user has access to the `sonarqube` database.


### 9. Create a systemd service for SonarQube

**What a systemd unit file is:** a small config that tells the OS how to start, stop, and manage a service, which user runs it, what it depends on, restart policy, and resource limits.

Create the unit file (edit as root):

```bash
sudo vim /etc/systemd/system/sonarqube.service
```

Paste this exact unit file (no inline comments inside the file):

```ini
[Unit]
Description=SonarQube service
After=network.target postgresql.service

[Service]
Type=forking
User=sonar
Group=sonar
ExecStart=/opt/sonarqube-current/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube-current/bin/linux-x86-64/sonar.sh stop
Restart=on-failure
LimitNOFILE=131072
LimitNPROC=8192

[Install]
WantedBy=multi-user.target
```

Reload systemd and start the service:

```bash
# reload systemd to pick up the new unit
sudo systemctl daemon-reload

# enable SonarQube to start on boot
sudo systemctl enable sonarqube

# start SonarQube now
sudo systemctl start sonarqube

# check current status; it should become active (running)
sudo systemctl status sonarqube
```

**Note: unit file directive explanations (keep these out of the unit file)**

* `Description` — human-friendly name for the service.
* `After` — start this service after the listed units are up (network and PostgreSQL here).
* `Type=forking` — the service forks to the background; systemd treats the original process as the starter.
* `User` / `Group` — the system account that runs the service (`sonar`) for least privilege.
* `ExecStart` — full path to the command that starts SonarQube. It must be executable.
* `ExecStop` — full path to the command that stops SonarQube cleanly.
* `Restart=on-failure` — automatically restart the service if it crashes or exits with an error.
* `LimitNOFILE` — raise the open-files limit; Elasticsearch needs many file descriptors.
* `LimitNPROC` — raise the allowed process count for the service user.
* `WantedBy=multi-user.target` — makes the service start during normal system boot.

**Operational tips:**

* If status is not `active (running)`, check live logs: `sudo journalctl -u sonarqube -f`.
* Confirm the `sonar` user owns `/opt/sonarqube-current` and that the `sonar` user has the ulimits set earlier.
* After editing the unit file, always run `sudo systemctl daemon-reload` to apply changes.

**Troubleshooting**
Check the SonarQube logs (look for ERROR / bootstrap failures)

```bash
# show recent sonar logs (general), web and elasticsearch logs
sudo tail -n 200 /opt/sonarqube-current/logs/sonar.log
sudo tail -n 200 /opt/sonarqube-current/logs/web.log
sudo tail -n 200 /opt/sonarqube-current/logs/es.log
```


### 10. Access the SonarQube UI

In your browser:

```text
http://<sonarqube-ec2-public-ip>:9000
```

Default login:

* Username: `admin`
* Password: `admin`

You will be asked to change the password.

From here you can:

* Explore **Quality Profiles**, **Quality Gates**, **Rules**
* Later, create a **project** and a **token** that Jenkins will use
* Configure `SONAR_HOST_URL` in Jenkins as `http://<sonarqube-ec2-public-ip>:9000`

### 11. Production notes for SonarQube

In many production deployments:

* SonarQube runs on **one or more VMs**, with PostgreSQL often on a separate DB server or managed service
* Resources are sized based on number of projects and users, often more CPU and RAM than in lab
* Access is via **HTTPS**, fronted by an ALB or Nginx
* Authentication integrates with **LDAP, SSO or OIDC**
* Backups are planned for both **database** and **configuration**
* Some teams move SonarQube to **Kubernetes**, but the VM pattern like this is still very common

---

## Quality Profiles and Quality Gates

To make analysis meaningful, SonarQube uses three key concepts: **quality profiles**, **quality gates** and **metrics**. Together, they control *what* is checked, *how strict* you are and *how you measure* health over time.

**1. Quality profiles**

* A **quality profile** is the rule set for a particular language; it tells SonarQube which rules to run, which severity to assign and which rules to ignore. You usually start from the default **“Sonar way”** profile, then clone and customize it for your team so that Java, JavaScript, Python and other languages each have a profile that matches your standards.
* Profiles are where you decide things like “treat this pattern as a bug, that one as a code smell, and completely disable this noisy rule”, so they become your **coding standard in machine readable form**.

**2. Quality gates**

* A **quality gate** defines what “good enough to move forward” means for a project. It is a set of conditions on metrics such as coverage, duplications, number of new critical issues, reliability rating and security rating. A typical gate might say: *no new blocker or critical issues on new code, coverage on new code at least eighty percent, duplicated lines on new code less than three percent*.
* If any condition fails, the quality gate status becomes **failed**, and your CI pipeline can be wired to fail the build, block merges or stop deployments, turning those rules into a **hard guardrail** instead of a polite report that nobody reads.

---

## SonarQube architecture: server and scanner

> **Quick note:** in the labs you installed the **SonarQube Server** on the VM; the **Scanner** is a separate client component that runs inside your CI jobs or on build agents.

![Alt text](/images/s5.png)

### 1) SonarQube Server

* The **SonarQube Server** is the central service that receives and stores analysis results, provides the web UI and runs the compute engine that evaluates rules, metrics and quality gates.
* Internally it comprises a **web UI** for browsing projects and managing rules, a **compute engine** that processes incoming analysis reports, and a **database** (PostgreSQL in production) that stores projects, measures, issues, quality profiles, gates, users and tokens.
* The server is the authoritative store and the place teams visit to triage issues, review hotspots and track metrics over time; it is not where analysis is executed.

### 2) SonarQube Scanner (the client)

* The **Scanner** is the component that actually inspects code and produces an analysis report. It runs where your build runs: developer laptop, Jenkins agent, GitLab runner, GitHub Actions runner, etc.
* Typical integrations are **SonarScanner for Maven** (`sonar:sonar`), Gradle scanner, MSBuild scanner or the generic `sonar-scanner` CLI; the scanner reads config (project key, server URL, token), collects source, test and coverage data, and sends a packaged report to the SonarQube Server over HTTP.
* The scanner does not persist long term data. It is a stateless client that pushes results to the server, which allows many parallel build agents to analyze code and upload to one central SonarQube instance.

### How CI systems typically use the scanner

* **Jenkins:** you usually install the SonarQube Scanner plugin or call `mvn sonar:sonar` inside a pipeline stage; Jenkins supplies the token (via credentials) and waits for the analysis and quality gate result. **We'll see this in the demo**.
* **GitLab CI:** add a job that runs the Sonar scanner (or Maven/Gradle goal) and publish the token via CI variables; GitLab can show merge request decorations when configured.
* **GitHub Actions:** use `sonarsource/sonarcloud-github-action` or call `sonar-scanner` in a workflow step; Actions can publish PR annotations and status checks when integrated with SonarQube or SonarCloud.

In short: **Server = central store and UI; Scanner = CI/build-time client that analyzes code and uploads results.** This separation is what makes SonarQube scalable in CI environments while keeping a single source of truth for analysis history and quality gates.

---

## Lab 2: Install Jenkins on EC2 (With Maven & Docker)

### 1. Create the EC2 instance

* AMI: Ubuntu 22.04 LTS
* Instance type: c7i-flex.large (SonarQube likes RAM)
  > **Note:** The instance type **c7i-flex.large** is eligible under the AWS **credits-based free tier**, so you will not incur charges as long as you remain within your credit balance.
* Root volume: 20 GB or more

**Security group (Jenkins VM)**

* Allow SSH (22) from your IP.
* Allow Jenkins UI (8080) from your IP or CI admin network.


### 2. Connect to the instance

```bash
ssh -i <your-key>.pem ubuntu@<jenkins-ec2-public-ip>
```

**Note:** Ensure your SSH private key is readable only by you.
Run:

```bash
chmod 600 ~/.ssh/<your-prvate-key>  
chown $(whoami):$(whoami) ~/.ssh/<your-prvate-key>  
```
**Suggested hostname:** `jenkins`
This makes the server easy to identify in SSH sessions, monitoring dashboards, and DNS-based service discovery.

```bash
# Set hostname and reload your shell
sudo hostnamectl set-hostname jenkins
exec bash
```

**Setting the correct timezone**
Set the machine timezone so logs and timestamps are consistent with your locality.
I'll use `Asia/Kolkata`; pick the timezone that matches your location.

```bash
# set timezone to Asia/Kolkata
sudo timedatectl set-timezone Asia/Kolkata

# verify
timedatectl status
# or
date
```

### 3. Install Java

Jenkins current LTS works well with Java 17.

```bash
# update package lists
sudo apt update

# install OpenJDK 17 includes the JRE (runtime) plus javac and dev tools needed by Maven
sudo apt install -y openjdk-17-jdk

# verify Java runtime and compiler are available
java -version
javac -version
```

You should see Java 17 and a `javac` version in the output.

### 4. Add Jenkins repository and install

Reference: https://www.jenkins.io/doc/book/installing/linux/

```bash
# add Jenkins GPG key to trusted keyring
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# add Jenkins APT repository (signed)
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# refresh package lists and install Jenkins
sudo apt update
sudo apt install -y jenkins
```

Notes:

* `openjdk-17-jdk` provides `javac` required for Maven builds.
* You can keep `fontconfig` for compatibility with headless JVM operations.


### 5. Start and enable Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Status should show `active (running)`.

Add a 7th step after the unlock section that installs Maven and explains why we need it. Keep it short, practical and copy-paste ready.

### 6. Access Jenkins UI and unlock

In your browser:

```text
http://<jenkins-ec2-public-ip>:8080
```

Jenkins asks for the initial admin password. On the VM:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

* Paste this into the unlock screen.
* Select **Install suggested plugins**.
* Create your admin user.

From here, this Jenkins will be your CI server to run `mvn clean verify sonar:sonar` later and talk to SonarQube on another VM.

### 7. Install Maven (so Jenkins can build Maven projects)

**Why:** Jenkins is just an automation server. To build a Maven project it must invoke `mvn` on the controller or agent that runs the job. Installing Maven on the VM ensures `mvn` is available system-wide for pipeline steps like `mvn clean verify sonar:sonar`.

**Install (Ubuntu 22.04, quick method):**

```bash
sudo apt update
sudo apt install -y maven
```

**Verify:**

```bash
mvn -v
# Example expected output:
# Apache Maven 3.x.y
# Java version: 17.x
```

**Notes / alternatives**

* Apt provides a quick, system-wide Maven install which is fine for labs.
* For newer Maven versions or strict reproducibility, you can download the binary distribution from the Apache Maven site, extract to `/opt/maven` and add `/opt/maven/bin` to `/etc/profile.d/maven.sh`.
* In Jenkins you can also use **Global Tool Configuration → Maven** to let Jenkins auto-install Maven for jobs. If you prefer that, you still might install a system `mvn` for ad-hoc CLI use.

Now your Jenkins VM is ready to run Maven builds and invoke the SonarQube scanner as part of the pipeline.

---

### 8. Install Docker (so Jenkins can build and push container images)

**Why:**
Modern CI/CD pipelines often end with packaging applications into **Docker images** and pushing them to a container registry. Jenkins itself doesn’t include Docker, so we install it on the same VM (controller or agent) that will execute Docker build steps.

**Install Docker (Ubuntu 22.04):**
> Installation Reference: https://docs.docker.com/engine/install/ubuntu/

```bash
# 1. Uninstall older versions (if any)
sudo apt remove docker docker-engine docker.io containerd runc

# 2. Set up Docker's official repository
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Add the Docker repository to Apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker Engine, CLI, containerd, and plugins
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```



If successful, you’ll see a confirmation message from the Docker test container.

**Allow Jenkins user to run Docker without sudo:**
This adds the `jenkins` user to the `docker` group so Docker commands can run without elevated privileges.
> The `jenkins` user is the service account that runs Jenkins and owns its home and job workspaces.
Keep it least-privilege, avoid human logins, and grant specific rights (for example, docker group) only when necessary.


```bash
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu  # add ubuntu to docker group so ubuntu can run docker without sudo
sudo systemctl restart jenkins
```

> Log out and back in, or restart Jenkins, for the new group membership to apply.

**Verify installation:**

```bash
docker --version
```



**Production note:**
In production, enterprises often **separate build agents** that perform Docker builds from the main Jenkins controller for better isolation and security.
Alternatively, Jenkins agents can connect to a **remote Docker daemon** or use **Docker-in-Docker** in Kubernetes environments.

---


# **Demo: SonarQube with Docker, Maven & Jenkins**

### **Demo Introduction: What We’re Going to Build**

In this demo we’ll take a **private GitHub repository**, create a **fresh Maven project**, intentionally inject **bad code**, and then use **Jenkins + SonarQube** to scan, detect issues, enforce a **Quality Gate**, and even build and run a **Docker image** of the application.

![Alt text](/images/s6.png)

This is a complete, end to end, real world flow:

* Create a Maven project
* Push it to a **private repo** using a GitHub PAT
* Inject bugs, code smells and vulnerabilities
* Configure a Jenkins Freestyle job (so everyone can follow)
* Run **Maven + JaCoCo + SonarQube scan** automatically
* Create a **strict Quality Gate** so the job fails
* Finally build a Docker image and run the app inside a container

By the end, you will clearly understand **how code quality, CI pipelines and containers come together**, and how SonarQube catches issues before code reaches production.

---

## **1) Create a personal access token and a private GitHub repo**

1. Create a private repo on GitHub: **New → Repository → name:** `cwvj-private-repo` → **Private** → Create repository.
2. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**.
3. Click **Generate new token (classic)**.
4. Give it a name like **sonarqube**.
5. Select scopes:

   * `repo` (full repository access is fine for demo).
6. Copy the token immediately.

   * You will use it in the `git remote set-url` command.
   * It will not be displayed again.
7. Reminder: delete this token once the video is recorded.

> Purpose: give Jenkins a machine credential that allows it to both **checkout** the repo during pipeline runs and **push** commits or tags back when needed (for example updating branches, publishing artifacts, or creating demo commits).
Use a dedicated machine token and private repo so access is scoped, auditable, and can be revoked when the demo is finished.



---

## **2) Create the Maven project with predictable structure**

```bash
cd /tmp
mvn archetype:generate \
  -DgroupId=com.mycompany.app \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false
cd my-app
```

> Note: I run these commands on the **Jenkins server** so most viewers can follow along. You can run them from **any machine** with Git, Maven, and Java (for example your laptop).
> Reason for using `archetypeVersion=1.5`: predictable structure and avoids Java 1.5 compiler issues.


---

## **3) Add JaCoCo plugin to the pom.xml (for coverage reports)**

Open the POM:

```bash
vim pom.xml
```

Inside `<build><plugins>` add:

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.12</version>
  <executions>
    <execution>
      <goals>
        <goal>prepare-agent</goal>
      </goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>verify</phase>
      <goals>
        <goal>report</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

> Purpose: SonarQube uses JaCoCo XML report for code coverage.

---

## **4) Inject intentional issues into App.java (for SonarQube demo)**

```bash
vim src/main/java/com/mycompany/app/App.java
```

Remove old content and paste:

```java
package com.mycompany.app;
import java.util.Scanner;

public class App {
    public static void main(String[] args) {
        // Code Smell: Use of System.out instead of a logger
        System.out.println("Welcome to CloudWithVarJosh Demo!");

        // Vulnerability: Hardcoded secret
        String password = "admin123";

        // Bug: Incorrect string comparison using '=='
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter username: ");
        String user = sc.nextLine();
        if (user == "admin") {
            System.out.println("Access granted to admin user.");
        } else {
            System.out.println("Access denied.");
        }

        // Code Smell: Resource (Scanner) not closed properly
        // sc.close(); // intentionally commented out
    }
}
```

SonarQube will beautifully detect:

* Hardcoded secret
* Wrong string comparison
* Missing resource close
* System.out instead of logger

---

## **5) Initialize Git and push code to private GitHub repo**

**Make sure you're inside:**

```
/tmp/my-app
```

Run:

```bash
git init                                   # initialize a new git repo in this folder  
git add .                                  # stage all files for first commit  
git commit -m "Initial commit with code and pom"  # record the initial snapshot  
git branch -v                              # show current branch and last commit (likely 'master')  
git branch -M main                         # rename current branch to 'main' (force move)  
git remote add private-repo https://github.com/CloudWithVarJosh/cwvj-private-repo.git  # add remote named 'private-repo'

```

Now update the remote to include your **GitHub token** (replace `<TOKEN>`):

```bash
git remote set-url private-repo https://<TOKEN>@github.com/CloudWithVarJosh/cwvj-private-repo.git
```

Push:

```bash
git push private-repo main
```

> This confirms your token works and your Jenkins VM can push to the private repo.

---



## **6) Create a Jenkins Freestyle Job (using Execute Shell)**

### 6.1 Create the job

1. Jenkins → **New Item** → name: `my-app-sonar-job` → choose **Freestyle project** → OK.

### 6.2 Configure Git checkout (Jenkins Git plugin auto-clones)

1. Under **Source Code Management → Git** set:

  * **Repository URL:** `https://github.com/CloudWithVarJosh/cwvj-private-repo.git`
  * **Credentials:** select your GitHub token credential (Kind: username/password)
  * **Branch:** `main`
2. Note: Jenkins Git plugin will automatically perform the `git clone`. Do not clone manually in the shell.



### **6.3 Create the project in SonarQube and attach a strict Quality Gate**

#### **Step 1: Create the SonarQube project**

1. Open SonarQube UI: `http://<sonarqube-vm-ip>:9000` and log in as admin.
2. Go to **Projects → Create Project**.
3. Enter:

   * **Project key:** `my-app`
   * **Display name:** `my-app`
   * **Visibility:** Public or Private
4. Click **Create**.

From the Quality Gate UI: Assign the newly created **`my-app-qg`** Quality Gate to this project.

**Notes:**

* Your Maven command’s `-Dsonar.projectKey=my-app` must match this project key exactly.
* SonarQube can auto-create projects on first analysis, but manual creation lets you assign the Quality Gate immediately.
---
#### **Step 2: Create a custom Quality Gate (my-app-qg)**

1. In SonarQube, go to **Quality Gates → Create**.
2. Name it **`my-app-qg`**.
3. Click **Add Condition → Coverage**.
4. Set:

   * **On:** Overall Code
   * **Operator:** is greater than
   * **Value:** `80%`
5. Save the Quality Gate.

> This forces SonarQube to fail the project if **overall coverage is below 80 percent**, making your demo failure predictable and consistent.

---

#### **Step 3: Generate a SonarQube token (for Jenkins / CI)**

1. Log in to the **SonarQube UI** with your admin or developer account.
2. Go to **Administration → Security → Users → Create User**.

   * Create a machine account such as `jenkins-sonar` or `sonar-user` and add it to the `sonar-administrators` group if needed.
   * **Do not** use a human personal username for CI tokens — use a machine-only account.
3. Under **Generate Tokens**, enter a token name (for example, `jenkins-token`) and click **Generate**.
4. **Copy the generated token immediately** — it will not be shown again.

**Tip:** Store this token in Jenkins as a **Secret text** credential (ID: `sonarqube-token`) and bind it into builds as `SONAR_TOKEN`.


#### **Step 4: Bind SonarQube token for secure injection**

1. Under **Build Environment** select **Use secret text(s) or file(s)**.
2. Add → **Bind secret text**:

  * **Variable:** `SONAR_TOKEN`
  * **Credential:** select your SonarQube token credential (`sonarqube-token`).

This exposes `$SONAR_TOKEN` only during the build.

### 6.4 Add the Execute Shell step (Maven + Sonar + Docker build/run)

Scroll to **Build → Add build step → Execute shell** and paste the following script:

```bash
# 1) Show workspace contents
echo "===== Workspace files ====="
ls -la

# 2) Define SonarQube IP (update if needed). Change this to your SonarQube IP
SONAR_IP="18.116.20.248"

# 3) Maven build + test + coverage + SonarQube scan  
echo "===== Maven clean verify + Sonar scan ====="  
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=my-app \
  -Dsonar.host.url="http://$SONAR_IP:9000" \
  -Dsonar.token="$SONAR_TOKEN" \
  -Dsonar.qualitygate.wait=true  
echo "===== Maven + Sonar analysis completed ====="  

# 4) Package the JAR for Docker (OPTIONAL)  
# Reason: `mvn verify` already runs package and creates the JAR.  
# Keep this only if you want an explicit packaging step, a different profile,  
# or to avoid rebuilding in a later pipeline stage.  
echo "===== Packaging JAR (optional) ====="  

# Option A: explicit package (run lifecycle, can skip tests) - recommended for CI  
mvn package -DskipTests  

# Option B: create JAR from already compiled classes (no lifecycle)  
# Use this when compile/verify already ran and you want a fast jar creation.  
# mvn jar:jar


# 5) Create Dockerfile (added because we never created one earlier)
echo "===== Creating Dockerfile ====="
cat << 'EOF' > Dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/my-app-1.0-SNAPSHOT.jar app.jar
ENTRYPOINT ["sh", "-c", "java -jar app.jar"]
EOF

# 6) Build Docker image
echo "===== Building Docker image ====="
docker build -t my-app:1.0 .

# 7) Build Docker image
echo "===== Cleanup before container creation ====="
docker rm --force my-java-app

# 8) Run the Docker container (visible logs for demo)
echo "===== Running Docker container ====="
docker run -d --rm --name=my-java-app my-app:1.0
```

What this script does:

* `clean verify` produces JaCoCo XML and runs Sonar scanner.
* `sonar:sonar` pushes analysis to SonarQube using `$SONAR_TOKEN`.
* `mvn package` guarantees the JAR exists for the Docker build.
* `docker build` produces image `my-app:1.0`.
* `docker run` streams app logs to Jenkins console for visual closure.

**Gotchas:**

* Ensure Docker is installed and the Jenkins agent has Docker permissions.
* If you prefer a detached container, replace `docker run --rm my-app:1.0` with `docker run -d --name my-app-demo my-app:1.0` and use `docker logs -f my-app-demo`.

---

### 6.5 Save and run the Jenkins job

1. Click **Save → Build Now**.
2. Open the build console output and watch for:

```
ANALYSIS SUCCESSFUL
More about the report processing at http://<sonarqube-vm-ip>:9000/dashboard?id=my-app
```

3. If you added `-Dsonar.qualitygate.wait=true` the Maven step will wait for SonarQube to compute the Quality Gate and **fail the build** if the gate is not passed.
4. If the build fails, check the console for clear hints: missing token, wrong host URL, Docker permission error, or Maven compile/test failures.

---


### 6.6 Why the job failed and what to do next

**Why it failed**
The Sonar scanner uploaded the report and SonarQube evaluated the project’s Quality Gate. Because the gate had a failing condition (coverage < 80%), the `-Dsonar.qualitygate.wait=true` option caused Maven to return a non-zero exit and Jenkins marked the build as failed.

**Quick demo fix (not for production)**
Remove the **Coverage** condition from `my-app-qg`:

1. SonarQube → Quality Gates → select **my-app-qg**.
2. Click the trash icon next to the **Coverage** condition.
3. Save and re-run the Jenkins job.
   This will make the pipeline pass immediately. **Do not** use this approach in production — it just silences the symptom for demos.

**Production best practice (recommended)**
Have developers fix the issues: improve tests to raise coverage, remove hardcoded secrets, replace `System.out` with logging, and fix bugs. Enforce the gate in CI and use branch-based or PR gating to keep mainline quality high.


## **7) Verify results inside SonarQube (where to look)**

1. Open `http://<sonarqube-vm-ip>:9000` and go to **Projects → my-app**.
2. Check **Overview**: Quality Gate status, summary counts.
3. Open **Issues → All Issues** and filter by Type: Bug, Vulnerability, Code Smell.

   * Search for `admin123`, `System.out`, `Scanner`, `== "admin"`.
4. Open **Measures → Coverage** to confirm JaCoCo import and percent.
5. Open **Activity → Analysis history** to confirm timestamp matches Jenkins run.


---

## **8) Post-demo cleanup and tips**

1. Delete any temporary tokens created for the demo.
2. If you started a detached container, stop and remove it:

```bash
docker stop my-app-demo
docker rm my-app-demo
```

3. If you used ephemeral Jenkins workspace, clean up if required.
4. To enforce quality gate in CI later, add a script to fail the build when gate fails using SonarQube web API or `sonar.qualitygate.wait=true`.

---


# **Conclusion**

DevSecOps becomes powerful when security and quality checks run **continuously** and **automatically**; not as optional reviews or last-minute audits.
By integrating SonarQube into Jenkins and wiring it through Maven phases, your pipeline now enforces a **real, measurable Quality Gate** that blocks bad code from progressing further.

You’ve installed SonarQube, configured Jenkins, built a Maven project, injected intentional bugs, scanned it, enforced a gate, and packaged everything into a Docker image.
This is the exact foundation used in real-world CI/CD systems; automated, scalable, reproducible.

From here, you can extend the workflow with DAST, SCA, SBOM generation, container scanning, and environment promotions to build a full production-ready DevSecOps pipeline.

---

# **References**

Below are all official and relevant resources used throughout this lecture:

### **SonarQube**

* **SonarQube Official Site:**
  [https://www.sonarsource.com/](https://www.sonarsource.com/)
* **SonarQube Documentation:**
  [https://docs.sonarsource.com/sonarqube](https://docs.sonarsource.com/sonarqube)
* **SonarQube Downloads:**
  [https://www.sonarsource.com/products/sonarqube/downloads/](https://www.sonarsource.com/products/sonarqube/downloads/)
* **Quality Gates & Profiles Docs:**
  [https://docs.sonarsource.com/sonarqube/latest/project-administration/quality-gates/](https://docs.sonarsource.com/sonarqube/latest/project-administration/quality-gates/)

### **Maven**

* **Apache Maven Official Site:**
  [https://maven.apache.org/](https://maven.apache.org/)
* **JaCoCo Coverage Plugin:**
  [https://www.jacoco.org/jacoco/](https://www.jacoco.org/jacoco/)

### **Jenkins**

* **Jenkins Official Documentation:**
  [https://www.jenkins.io/doc/](https://www.jenkins.io/doc/)
* **Installing Jenkins on Linux:**
  [https://www.jenkins.io/doc/book/installing/linux/](https://www.jenkins.io/doc/book/installing/linux/)
* **Jenkins SonarQube Plugin:**
  [https://plugins.jenkins.io/sonar/](https://plugins.jenkins.io/sonar/)

### **DevSecOps, SAST, DAST, SCA**

* **OWASP DevSecOps Overview:**
  [https://owasp.org/www-project-devsecops-guideline/](https://owasp.org/www-project-devsecops-guideline/)
* **OWASP ZAP (DAST):**
  [https://www.zaproxy.org/](https://www.zaproxy.org/)
* **Snyk (SCA + SAST + Container Scanning):**
  [https://snyk.io/](https://snyk.io/)

### **Containers**

* **Docker Documentation:**
  [https://docs.docker.com/](https://docs.docker.com/)
* **Docker Engine Install (Ubuntu):**
  [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

  ---

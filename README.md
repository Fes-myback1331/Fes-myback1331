# Hi There, I'm M. Surya
**AI-Native Backend & Security Engineer | Offensive API Researcher | Zero-Trust Systems Architect**

Building resilient, zero-dependency backend systems, hardening cloud-native infrastructure, and uncovering critical business logic flaws across global platforms. 

🔗 **[Download Technical Security Dossier (PDF)](https://github.com/Fes-myback1331/Fes-myback1331/blob/main/Security_Engineering_Dossier-v2.pdf)** • **[LinkedIn](https://www.linkedin.com/in/su-mitokrondria-7a53803ba/)** • **[Email](mailto:coolingthesun133i@proton.me)**

---

### ⚡ Engineering Philosophy: 
* **High-Velocity Delivery:** Leveraging modern AI engineering workflows to accelerate system prototyping, threat modeling, documentation, and load-testing suites without compromising architectural rigor.
* **Security-Audited Execution:** Applying strict manual code review, boundary validation, and defensive design principles to eliminate AI-introduced vulnerabilities while hardening production ML/AI pipelines against adversarial manipulation.
* **Advanced Prompt Engineering & Context Architecture**: Designs deterministic system prompts, structured output schemas, and multi-step context pipelines to extract maximum precision and development speed from LLMs.

---

### 🛡️ Featured Engineering & Security Architecture

#### 1. [SentinelEdge](https://github.com/Fes-myback1331/sentineledge) — Zero-Trust API Gateway & BFF Security Framework
*Stack: Native Node.js (`node:http`), Kubernetes, Calico CNI, Redis, PostgreSQL, k6*
* **Zero-Dependency Core:** Architected a lightweight API Gateway and Backend-for-Frontend (BFF) layer directly on `node:http` with zero third-party HTTP framework bloat, minimizing latency, memory footprint, and supply-chain risk.
* **Defense-in-Depth Pipeline:** Implemented real-time stream byte limiting (100KB cap), JSON nesting depth inspection, Slowloris socket timeouts, and right-to-left `X-Forwarded-For` anti-spoofing filters via `net.BlockList`.
* **BFF Session Isolation & Micro-Segmentation:** Converted internal sessions into `HttpOnly`, `SameSite=Lax` cookies while stripping untrusted `x-user-*` headers, backed by default-deny Kubernetes `NetworkPolicies` (Calico CNI) and `k6` load benchmarks.
* 📚 **Deep-Dive Docs:** [Architecture](https://github.com/Fes-myback1331/sentineledge/blob/main/docs/architecture.md) • [Threat Model](https://github.com/Fes-myback1331/sentineledge/blob/main/docs/threat-model.md) • [Security Controls](https://github.com/Fes-myback1331/sentineledge/blob/main/docs/security.md) • [k6 Benchmarks](https://github.com/Fes-myback1331/sentineledge/blob/main/docs/benchmark.md)

#### 2. [BOLA / IDOR Logic Flaw Simulation Lab](https://github.com/Fes-myback1331/bola-collaborativeapp-sandbox)
*Stack: Next.js, Webpack, Burp Suite*
* **Reproducible Exploit Sandbox:** Built a local full-stack lab simulating a critical Broken Object Level Authorization (BOLA) vulnerability discovered in a global real-time collaboration platform, demonstrating packet interception, parameter tampering (`currentUserId`), and unauthorized document takeover.

---

### 🎯 Offensive Security & Vulnerability Research
* **Notion Inc. (HackerOne):** Identified and responsibly disclosed a critical Broken Object Level Authorization (BOLA) / business logic vulnerability in a production document synchronization API, preventing unauthorized workspace ownership takeover(The simulation is on [BOLA / IDOR Logic Flaw Simulation Lab](https://github.com/Fes-myback1331/bola-collaborativeapp-sandbox))
* **Infomaniak (YesWeHack — Resolved):** Uncovered and verified the remediation of a valid security vulnerability affecting a major European cloud and productivity provider via YesWeHack.
* **Cryptographic & CTF Exploitation:** Reverse-engineered predictable Pseudo-Random Number Generator (PRNG) implementations to recover internal state and bypass cryptographic access controls.

---

### 🤖 AI Engineering & Selective Training Experience
* **IDCamp Industry Expert (Expert Level Cohort):** Selected into the 1,000-participant Expert Track cohort through multi-stage technical assessments (narrowed down from 100,000+ initial registrants and 7,000 program graduates), achieving Top 100 recognition across two specialization tracks.
* **Cross-Functional Capstone Collaboration:** Collaborated within a dedicated capstone squad (up to 15 engineers), actively contributing to architectural design reviews, technical discussions, and security hardening of end-to-end ML/AI data pipelines.

---

### 🏆 Credentials & Verification Hub
| Program / Issuer | Focus & Recognition | Link |
| :--- | :--- | :--- |
| **IDCamp(Indosat Ooredoo Hutchison Digital Camp) Industry Expert** | Top 100 Recognition across two Expert specialization tracks | [View Credential](https://drive.google.com/file/d/1bioNKxLadYVAi35VC7cNrNmXwkQxFfzw/view?usp=sharing) |
| **IDCAMP - Cisco Networking Academy** | Cybersecurity & Network Infrastructure Certification | [View Credential](https://drive.google.com/file/d/1WtIZZ6Bk2cKmjHAJ5fOiQe8qGqcNd6Aj/view?usp=sharing) |
| **HackerOne & YesWeHack** | Verified Security Researcher (US & EU Bug Bounty Disclosures) | [HackerOne](https://hackerone.com/camilla1299) • [YesWeHack](https://yeswehack.com/hunters/Camilla1299) |

---

### 🧰 Technical Arsenal
* **Backend & Cloud-Native:** Node.js (`node:http`), Python, C++, PostgreSQL, Redis, Docker, Kubernetes (`kind`, Calico CNI), Nginx Ingress
* **AI Engineering & Security:** End-to-End ML/AI Pipelines, AI-Augmented Workflows, Adversarial Input Defense, LLM/API Boundary Hardening
* **Offensive Security:** API Pentesting (OWASP API Top 10), Business Logic & BOLA/IDOR, Burp Suite, PRNG Cryptanalysis, Kali / Arch Linux
* **Defensive & Observability:** Zero-Trust Architecture, BFF Session Isolation, Threat Modeling, `k6` Load Testing, Structured JSON Logging

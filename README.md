# Hi, I'm Rahul Venkat 👋

🎓 **Cybersecurity Student at Purdue University**  
🚀 **Aspiring Forward Deployed Engineer**

I take real security problems and turn them into working tools, end to end:
understand what the user needs, build it, measure it, and explain it. My focus
is where **AI and cybersecurity** meet: using LLMs where they help, and making
them safe to rely on.

## 🧭 How I Work

**Understand → Choose → Build → Attack → Defend → Measure → Communicate**

I approach engineering through a practical, security-first learning process. My goal is to understand real-world problems, identify emerging opportunities and risks, build working solutions, challenge them through adversarial testing and validate their effectiveness with measurable evidence.

<details>
<summary><b>The seven steps in detail</b></summary>

### 1. Understand — Problems, Trends and Priorities

Start by understanding the real user's problem, business context and desired outcomes.

Explore the latest industry trends, emerging technologies, threat intelligence, security research and changing user needs. Identify what is becoming important, why it matters now and which problems deserve priority.

Follow resources such as MITRE ATT&CK, MITRE ATLAS, OWASP guidance, industry reports and emerging research to understand the threat landscape. Translate these insights into practical use cases, threat models and measurable problem statements before deciding what to build.

Prioritize based on business impact, urgency, security exposure, user relevance and feasibility.

### 2. Choose — Evidence Over Hype

Choose the simplest technology that effectively solves the problem, not necessarily the newest.

Evaluate alternatives based on accuracy, performance, cost, complexity, scalability and maintainability. Compare approaches through experiments and measurable results rather than assumptions.

For example, use deterministic code or regex where it is more reliable and efficient than an LLM. Use AI where reasoning, interpretation or adaptation genuinely adds value.

### 3. Build — Engineer Complete Solutions

Build working, maintainable tools rather than isolated scripts.

Focus on:
- Well-designed APIs and integrations.
- Authentication and authorization.
- Data persistence and reliable processing.
- Error handling and edge-case management.
- Automated unit, integration and security tests.
- Docker and reproducible deployment.
- Logging, monitoring and observability.

Aim for solutions that are usable, testable, maintainable and capable of evolving beyond a prototype.

### 4. Attack — Challenge What I Build

Red-team my own systems. Assume that inputs, users, agents and integrations can behave unexpectedly or maliciously.

Explore adversarial inputs, privilege escalation, prompt injection, authorization bypasses, data leakage and other relevant attack scenarios.

Map findings to MITRE ATT&CK, MITRE ATLAS or OWASP frameworks where applicable. Build reproducible attack scenarios and use the findings to identify weaknesses.

### 5. Defend — Enforce Security Independently

Build security controls outside the model's reasoning process.

Validate AI-generated outputs against trusted data. Enforce authorization deterministically in code rather than relying on model instructions. Apply least privilege, secure identity management, input validation and appropriate human oversight.

Design systems so that a compromised or manipulated component cannot independently expand its permissions or bypass security controls.

### 6. Measure — Evidence Over Demos

Run repeatable experiments and compare results against baselines.

Measure:
- Security effectiveness and attack detection.
- Accuracy, false positives and false negatives.
- Performance, latency and resource consumption.
- Operational and infrastructure costs.
- Reliability and scalability.

Document experimental conditions, results, limitations and improvements. Prefer reproducible evidence over impressive-looking demonstrations.

### 7. Communicate — Share What I Learn

Document and publish the engineering journey: the problem, research, architecture, design decisions, implementation, experiments, what worked, what failed and why.

Share reproducible results, architecture diagrams, code, test reports and practical lessons with the community.

Be transparent about limitations and distinguish between implemented capabilities, experimental findings and future improvements.

</details>

---

### My Philosophy

**Learn → Experiment → Understand → Share**

I believe good engineering comes from understanding the problem, making informed decisions, building practical solutions, challenging assumptions and continuously improving through evidence.

## 🛡️ Securing AI Systems

| Project | What it does | What it shows |
|---|---|---|
| [ai-security-lab](https://github.com/rrahulvenkat/ai-security-lab) | Builds LLM apps, attacks them, hardens them and measures the difference. Project 01: nine prompt injection attacks against an email assistant across five defences (315 measured attempts), with a threat model. Project 02, in progress: RAG poisoning against an HR/IT helpdesk bot. Every attack mapped to OWASP Top 10 for LLMs and MITRE ATLAS | Red-teaming AI the way a security team would: reproducible attacks, measured defences |
| [agent-guard](https://github.com/rrahulvenkat/agent-guard) | A deterministic enforcement layer between an AI agent and its tools. Every tool call is checked against a signed, short-lived task mandate (which agent, which task, which tools, which resources), so a prompt injection cannot widen what the task was granted. Built on the NIST AI RMF and NCCoE agent identity tenets; 76 tests | Authorizing agent actions outside the model |

## 🔐 Security Detection & Tooling

| Project | What it does | What it shows |
|---|---|---|
| [ssh-log-analyzer](https://github.com/rrahulvenkat/ssh-log-analyzer) | Detects SSH brute-force attacks in OpenSSH logs and flags attackers who then log in successfully | A tested, automatable CLI tool |
| [log-analyzer-agent](https://github.com/rrahulvenkat/log-analyzer-agent) | The same problem solved with Claude: structured extraction, validated answers, prompt-injection defences | Using LLMs safely in a security workflow |
| [ssh-detection-eval](https://github.com/rrahulvenkat/ssh-detection-eval) | Scores both analyzers against an independent answer key: accuracy, cost and speed, plus the LLM with and without its safety checks | Measuring when AI is worth it, with evidence |
| [ssh-hybrid-detector](https://github.com/rrahulvenkat/ssh-hybrid-detector) | Rules for known log formats, Claude only for lines no rule reads, with answers checked and doubtful ones queued for review. Reviewed formats become rules: that stopped a prompt-injection trick that framed another IP | Combining rules and AI, and being honest about where AI fails |
| [log-detection-engine](https://github.com/rrahulvenkat/log-detection-engine) | Reads SSH, web, Windows and CloudTrail logs into one event format, runs rules across all of them, and correlates alerts into incidents labelled with MITRE ATT&CK. Tested on public real-world SSH, web and Windows logs, which exposed ten bugs I then fixed | Designing a system, then measuring it on real data |

## 📚 Learning & Foundations

The groundwork behind the projects above: exercises and short tools I
built while learning, kept separate from the finished projects.

| Repo | What's in it | What it shows |
|---|---|---|
| [python_learning_journey](https://github.com/rrahulvenkat/python_learning_journey) | My foundations: algorithms, data structures, log parsing, encodings, and the OOP lessons the detection engine grew out of. Plus an advanced section with security examples: decorators for access control and rate limiting, context managers, concurrency and the GIL, asyncio networking, and pytest | Depth behind the tools |
| [security mini-projects](https://github.com/rrahulvenkat/python_learning_journey/tree/main/projects) | Short, self-contained tools: password strength the way crackers guess, file integrity monitoring, breaking classic ciphers, hash cracking with salts and slow hashes, attack-path graphs, a vulnerable-by-design app (SQLi, XSS, path traversal) exploited then fixed, 2FA codes (TOTP) built from scratch and checked against the RFC test values, login tokens (JWTs) forged five ways then checked properly, a secrets scanner that finds leaked keys in files and git history, and a port scanner that identifies services from their banners and flags newly opened ports | The fundamentals, each with a demo and tests |

## 🛠️ Toolkit

**Languages:** Python · SQL · Java · JavaScript / TypeScript  
**Tools:** Git & GitHub · Linux · REST APIs · LLM APIs (Anthropic) · Docker

## ✍️ Writing

- [Learning AI security: red-teaming my own email assistant with prompt injection](https://rrahulvenkat.github.io/ai-security-lab/articles/02-prompt-injection-summariser.html):
  nine attacks and five defences over 315 attempts, and the one attack
  that got through without the user ever knowing.
- [Threat modeling the inbox summariser](https://rrahulvenkat.github.io/ai-security-lab/articles/threat-model.html):
  data flows, trust boundaries, STRIDE plus LLM-specific abuse paths, and
  which risks stay accepted.

## 🚧 Building Now

- **RAG poisoning:** planting documents in a helpdesk bot's knowledge base
  to mislead every employee who asks, then defending it with provenance,
  ingestion checks and output filters, all measured
  ([ai-security-lab, project 02](https://github.com/rrahulvenkat/ai-security-lab/tree/main/projects/02_rag_poisoning)).
- **Next: an AI SOC agent** that triages alerts from a Wazuh lab, which
  I'll then attack and harden the same way.

## 🎯 My Goal

To become an engineer who can work end-to-end — from understanding a real-world problem and designing a solution to building, deploying, and delivering technology that creates value.

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/rahul-venkat-ravishankar-685843327) · [rrahul.venkat@gmail.com](mailto:rrahul.venkat@gmail.com)

**Always learning. Always building.**

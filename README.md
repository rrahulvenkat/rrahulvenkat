# Hi, I'm Rahul Venkat 👋

🎓 **Cybersecurity Student at Purdue University**  
🚀 **Aspiring Forward Deployed Engineer**

I take real security problems and turn them into working tools, end to end:
understand what the user needs, build it, measure it, and explain it. My focus
is where **AI and cybersecurity** meet: using LLMs where they help, and making
them safe to rely on.

**📊 [See my security projects on one page](https://rrahulvenkat.github.io/security-portfolio/)**: how they
connect, their measured results, and a five-minute demo.

## 🧭 How I Work

**Understand → Choose → Build → Attack → Defend → Measure → Communicate**

A practical, security-first way of learning by building:

1. **Understand: problems, trends and priorities.** Start from the user's
   problem; follow threat intelligence (MITRE ATT&CK, MITRE ATLAS, OWASP)
   and new research to decide what matters now.
2. **Choose: evidence over hype.** The simplest tool that works, picked by
   experiment: regex where it beats an LLM, AI where reasoning adds value.
3. **Build: complete solutions.** Working, tested, maintainable tools with
   clean APIs, error handling and reproducible deployment, not one-off scripts.
4. **Attack: challenge what I build.** Red-team my own systems with
   reproducible attacks, mapped to ATT&CK, ATLAS or OWASP.
5. **Defend: enforce security outside the model.** Validate AI output
   against trusted data; enforce authorization and least privilege in code.
6. **Measure: evidence over demos.** Repeatable experiments against a
   baseline: security, accuracy, cost and performance.
7. **Communicate: share what I learn.** Publish the problem, design, results,
   what failed and why, and be clear about what's built and what's not yet.

**My philosophy: Learn → Experiment → Understand → Share.** I strongly believe that good engineering comes from understanding the problem, making informed decisions, challenging assumptions and improving through evidence.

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
| [security-data-lake](https://github.com/rrahulvenkat/security-data-lake) | Streams logs through the detection engine as they arrive, keeps every readable event in a searchable store, and hunts it with SQL and KQL for what no alert caught. Also takes in AgentGuard's log of AI agent actions. Covers 29 MITRE ATT&CK techniques, 11 of them caught in real data | Building the whole path from raw log to alert to hunt, with four of the five hunts also measured on data held back until the end |

## 📚 Learning & Foundations

The groundwork behind the projects above: exercises and short tools I
built while learning, kept separate from the finished projects.

| Repo | What's in it | What it shows |
|---|---|---|
| [python_learning_journey](https://github.com/rrahulvenkat/python_learning_journey) | My foundations: algorithms, data structures, log parsing, encodings, and the OOP lessons the detection engine grew out of. Plus an advanced section with security examples: decorators for access control and rate limiting, context managers, concurrency and the GIL, asyncio networking, and pytest | Depth behind the tools |
| [security mini-projects](https://github.com/rrahulvenkat/python_learning_journey/tree/main/projects) | Short, self-contained tools: password strength the way crackers guess, file integrity monitoring, breaking classic ciphers, hash cracking with salts and slow hashes, attack-path graphs, a vulnerable-by-design app (SQLi, XSS, path traversal) exploited then fixed, 2FA codes (TOTP) built from scratch and checked against the RFC test values, login tokens (JWTs) forged five ways then checked properly, a secrets scanner that finds leaked keys in files and git history, and a port scanner that identifies services from their banners and flags newly opened ports | The fundamentals, each with a demo and tests |
| [langgraph-learning-journey](https://github.com/rrahulvenkat/langgraph-learning-journey) | In progress: learning LangGraph through sixteen small exercises and a capstone, set in a toy security operations centre: from state graphs, human approval and guarded tool calls to multi-agent work, memory, evaluation, MCP and an API. The capstone joins them in one SOC agent designed to do no harm even when its model is fooled. The lessons, tests and reference solutions were written with Claude Code; I'm writing the exercise code and notes myself as I go | Preparing for the AI SOC agent, one tested step at a time |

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
  I'll then attack and harden the same way. I'm learning LangGraph for it first
  ([langgraph-learning-journey](https://github.com/rrahulvenkat/langgraph-learning-journey)).

## 🎯 My Goal

To become an engineer who can work end-to-end — from understanding a real-world problem and designing a solution to building, deploying, and delivering technology that creates value.

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/rahul-venkat-ravishankar-685843327) · [rrahul.venkat@gmail.com](mailto:rrahul.venkat@gmail.com)

**Always learning. Always building.**

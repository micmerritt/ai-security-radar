# AI Security Radar

_Last updated (UTC): **2026-12-19**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models**  
- **Date:** 2026-12-17
- **Authors:** Dat Nguyen, Thong Bach, Truyen Tran
- **Link:** https://arxiv.org/abs/2612.28745v1
- **Security insight:** Masked diffusion language models such as LLaDA and Dream decode tokens in parallel under bidirectional attention, exposing even preference-aligned models to prefilled response anchors and masked prompt-slot attacks with 64-84% attack success rates. Existing…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Hercules' Rebuke: Mission-Scoped Runtime Monitoring for LLM Agents**  
- **Date:** 2026-12-17
- **Authors:** Zezhong Ren, Yuan Li, Yuqing Zhang et al.
- **Link:** https://arxiv.org/abs/2612.28020v1
- **Security insight:** Prompt injection poses a fundamental authorization challenge for LLM agents. Attackers can induce unauthorized actions without bypassing tool permissions. They exploit the gap between an agent's capabilities and the user's task-specific intent. This gap is…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents**  
- **Date:** 2026-12-16
- **Authors:** Aymen Fakhreddine
- **Link:** https://arxiv.org/abs/2612.26947v1
- **Security insight:** Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents**  
- **Date:** 2026-12-16
- **Authors:** Yang Gao, Wei Li
- **Link:** https://arxiv.org/abs/2612.26127v1
- **Security insight:** Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SafeServe: Securing LLM Agents via Introspective Serving**  
- **Date:** 2026-12-15
- **Authors:** Yibo Zhao, Yunze Zhao, Nengneng Yu et al.
- **Link:** https://arxiv.org/abs/2612.25579v1
- **Security insight:** LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security**  
- **Date:** 2026-12-15
- **Authors:** Nathan Libman, Mahmood Sharif
- **Link:** https://arxiv.org/abs/2612.25451v1
- **Security insight:** Language-model agents act on web pages, emails, and files that may contain indirect prompt injections: instructions planted to redirect agents toward an attacker's goals. We propose ATTRACK, a defence measuring how strongly untrusted content influences each…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy**  
- **Date:** 2026-12-15
- **Authors:** Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.
- **Link:** https://arxiv.org/abs/2612.23993v1
- **Security insight:** Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols**  
- **Date:** 2026-12-14
- **Authors:** Markiian Chaklosh, Kamil Faber, Bartłomiej Śnieżyński
- **Link:** https://arxiv.org/abs/2612.23265v1
- **Security insight:** Architectural defenses such as CaMeL, Progent, ROPE and FORGE stop prompt injection by constraining where tool-call arguments come from or which calls may run. They assume that the attacker controls the data an agent reads. We ask whether they still help when…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Benchmarking hosted and local System One models on regulated and sensitive text**  
- **Date:** 2026-12-14
- **Authors:** Shaman Narayanasamy
- **Link:** https://arxiv.org/abs/2612.22646v1
- **Security insight:** System One models (SOMs) answer a question about a piece of text with a typed answer, such as yes or no, a class label and/or a probability, in a single call. Jev, a hosted SOM by TypeSafe, was released on 15 September 2026. Subsequently, open SOMs followed…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure**  
- **Date:** 2026-12-15
- **Authors:** Guanqiao Chen, Qian Lin, Guanxu Yu et al.
- **Link:** https://arxiv.org/abs/2612.24421v1
- **Security insight:** Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Model Extraction & Privacy

**A probability-anchored method for second-stage adjudication of suspected duplicate reports in pharmacovigilance: algorithm development and validation**  
- **Date:** 2026-12-16
- **Authors:** G. Niklas Norén, José Antonio Maza Larrea, Jim W. Barrett
- **Link:** https://arxiv.org/abs/2612.27260v1
- **Security insight:** Background: Duplicate adverse event reports may distort statistical analyses and impede human review in pharmacovigilance. Computational requirements limit assessment depth in duplicate screening, so false positives and missed duplicates remain. Objective: To…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

### Adversarial ML

**Negotiation-Based Attacks on Language Model Agents**  
- **Date:** 2026-12-17
- **Authors:** Abhimanyu Hans, Octavian Suciu, Kassem Fawaz et al.
- **Link:** https://arxiv.org/abs/2612.29325v1
- **Security insight:** LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation**  
- **Date:** 2026-12-16
- **Authors:** Vadim Liventsev, Arseny Kravchenko, Joey Orlando et al.
- **Link:** https://arxiv.org/abs/2612.26529v1
- **Security insight:** Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games**  
- **Date:** 2026-12-14
- **Authors:** Ruiyang Xu, Shimeng Dai, Xinyu Qiu et al.
- **Link:** https://arxiv.org/abs/2612.23339v1
- **Security insight:** Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

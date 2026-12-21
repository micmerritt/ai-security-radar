# AI Security Radar

_Last updated (UTC): **2026-12-21**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving**  
- **Date:** 2026-12-17
- **Authors:** Fozle Rabbi Shafi, Mahdieh Safarzadehvahed, M. Anwar Hossain et al.
- **Link:** https://arxiv.org/abs/2612.29683v1
- **Security insight:** The shift from the standalone use of Large Language Models (LLMs) and Vision-Language Models (VLMs) to agentic deployment, in which models invoke tools and act on external information, introduces new attack surfaces. In agentic systems, tool invocation serves…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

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

### RAG & Retrieval Attacks

**ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure**  
- **Date:** 2026-12-15
- **Authors:** Guanqiao Chen, Qian Lin, Guanxu Yu et al.
- **Link:** https://arxiv.org/abs/2612.24421v1
- **Security insight:** Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Model Extraction & Privacy

**PolyClone: Probe-Anchored Multi-Domain Model Extraction**  
- **Date:** 2026-12-18
- **Authors:** Jeonghyun Lee, Seungjin Ryu
- **Link:** https://arxiv.org/abs/2612.31139v1
- **Security insight:** The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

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

**AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents**  
- **Date:** 2026-12-18
- **Authors:** Zhiyuan Li, Jingzheng Wu, Guanyao Huang et al.
- **Link:** https://arxiv.org/abs/2612.29904v1
- **Security insight:** LLM agents update their authorization policies during execution to accommodate task requirements revealed by tool results. Existing agent-security evaluations focus on attack success rate and task completion, leaving changes to the policies themselves…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation**  
- **Date:** 2026-12-16
- **Authors:** Vadim Liventsev, Arseny Kravchenko, Joey Orlando et al.
- **Link:** https://arxiv.org/abs/2612.26529v1
- **Security insight:** Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

### Other (Review)

**Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense**  
- **Date:** 2026-12-17
- **Authors:** Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalhães et al.
- **Link:** https://arxiv.org/abs/2612.29739v1
- **Security insight:** The growing adoption of open-weight large language models (LLMs) from public repositories introduces a supply-chain security risk. A checkpoint may preserve its expected capabilities while concealing dormant, trigger-dependent behaviors. We systematically…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

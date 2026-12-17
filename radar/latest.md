# AI Security Radar

_Last updated (UTC): **2026-12-17**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**Understanding External Input Surfaces in Agentic Systems: A Taint-Guided Study of OpenClaw**  
- **Date:** 2026-12-14
- **Authors:** Chijin Zhou, Quan Zhang, Gwihwan Go et al.
- **Link:** https://arxiv.org/abs/2612.23098v1
- **Security insight:** Agentic systems are reshaping human-computer interaction by allowing users to specify goals in natural language while the system plans and acts across tools, applications, and resources. As such systems gain real privileges, they correspondingly introduce…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Be Careful What LLM Agents Automate in HPC Scientific Workflows**  
- **Date:** 2026-12-14
- **Authors:** Qinrun Dai, Chien-Wei Huang, Ruitong Liu et al.
- **Link:** https://arxiv.org/abs/2612.21307v1
- **Security insight:** Domain scientists increasingly use large language model (LLM) agents on High Performance Computing (HPC) systems to automate research tasks under their own accounts, yet the security implications remain unclear. Prior agent-security studies focus on prompt…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**AI Agent Governance with Formal Verification**  
- **Date:** 2026-12-12
- **Authors:** Jie-Jing Shao, Xiao-Wen Yang, Tao Han et al.
- **Link:** https://arxiv.org/abs/2612.19882v1
- **Security insight:** Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure**  
- **Date:** 2026-12-15
- **Authors:** Guanqiao Chen, Qian Lin, Guanxu Yu et al.
- **Link:** https://arxiv.org/abs/2612.24421v1
- **Security insight:** Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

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

**Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls**  
- **Date:** 2026-12-14
- **Authors:** Xinhua Xiao
- **Link:** https://arxiv.org/abs/2612.22175v1
- **Security insight:** A guard can deny a coding agent's tool call after making an unauthorized change. The host can honor the denial while the change persists. The Agent Enforcement Integrity Framework (AEIF) evaluates guard effects, host mediation, and tool effects per…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

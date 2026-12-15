# AI Security Radar

_Last updated (UTC): **2026-12-15**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**Benchmarking hosted and local System One models on regulated and sensitive text**  
- **Date:** 2026-12-14
- **Authors:** Shaman Narayanasamy
- **Link:** https://arxiv.org/abs/2612.22646v1
- **Security insight:** System One models (SOMs) answer a question about a piece of text with a typed answer, such as yes or no, a class label and/or a probability, in a single call. Jev, a hosted SOM by TypeSafe, was released on 15 September 2026. Subsequently, open SOMs followed…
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

**Silent Miscompilation and Prompt Injection in LLM-Based Compiler Optimization: A Case Study**  
- **Date:** 2026-12-11
- **Authors:** Boyang Yi, Ningning Xu
- **Link:** https://arxiv.org/abs/2612.19294v1
- **Security insight:** Large language models are increasingly used to rewrite code inside compilers, where flawed rewrites still compile while silently altering program behavior. Pairing the model with a formal checker is meant to prevent this, yet we find that checker approval…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Argox: A Framework for Securing Large Language Models from Model Inversion Attacks**  
- **Date:** 2026-12-11
- **Authors:** Mansi Krishnakant Modi, Robert Hortua Leal, Maryam Tanha et al.
- **Link:** https://arxiv.org/abs/2612.18849v1
- **Security insight:** Large language models are increasingly vulnerable to privacy attacks at inference time, including model inversion, training data extraction, and prompt injection. Prior research on privacy attacks against LLMs has largely emphasized improving attack success,…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification**  
- **Date:** 2026-12-11
- **Authors:** Bence Korpa, Gergely Zsolt Kovács, Richard A. Dubniczky
- **Link:** https://arxiv.org/abs/2612.18826v1
- **Security insight:** Phishing sites that impersonate a brand are often overlooked by traditional phishing detection. We present a pipeline that protects a single brand, from domain discovery to analyst review. A CatBoost classifier screens the domains of newly issued certificates…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**No Words Needed: Automated Semantic Prompt Injection via Text-Free Images**  
- **Date:** 2026-12-11
- **Authors:** Chih Yang, Jia-Hong Wang, Jiahao Peng et al.
- **Link:** https://arxiv.org/abs/2612.18611v1
- **Security insight:** Input guardrails for multimodal large language models (MLLMs) mostly look for harmful intent that is written: in the prompt, in text rendered into an image, or in a caption derived from it. We study what happens when the intent is depicted instead. Semantic…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents**  
- **Date:** 2026-12-11
- **Authors:** Xiangcheng Zhan, Zile Chen
- **Link:** https://arxiv.org/abs/2612.18054v1
- **Security insight:** Tool-augmented large language model (LLM) agents increasingly query structured tabular databases to generate interactive visualizations and analytical reports. However, achieving faithful data-bound artifact synthesis remains difficult because existing…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**AttnShield: Detecting Prompt-Injection Attacks on Private LLM Inference**  
- **Date:** 2026-12-11
- **Authors:** Songze Li, Yijun Yu, Hao Guo et al.
- **Link:** https://arxiv.org/abs/2612.19208v1
- **Security insight:** Private LLM inference effectively protects both user inputs and model parameters from exposure. However, this setting inadvertently facilitates a potential malicious adversary. For instance, while prompt injection attacks are detected in plaintext by…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection**  
- **Date:** 2026-12-11
- **Authors:** Ruofan Liu, Yun Lin, Jin Song Dong
- **Link:** https://arxiv.org/abs/2612.17952v1
- **Security insight:** Indirect prompt injection (IPI) hijacks LLM-based tool-calling agents through instructions hidden in tool outputs. System-level defenses enforce security outside the model, but decide which data may affect the run in coarse or uncertain ways. Plan-based and…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses**  
- **Date:** 2026-12-12
- **Authors:** Joonhyung Park, Yena Cho, Byungchan Choi et al.
- **Link:** https://arxiv.org/abs/2612.19745v1
- **Security insight:** Retrieval-augmented generation (RAG) is highly vulnerable to corpus poisoning. An adversary who injects only a few crafted passages can make the RAG system return an attacker-chosen answer without altering the model itself. The standard strategy injects…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Adversarial ML

**Decision Models as Safety Judges for LLM Agents: An Empirical Study**  
- **Date:** 2026-12-12
- **Authors:** Yuchen Chen, Jiawei Shen, Yuan Xiao et al.
- **Link:** https://arxiv.org/abs/2612.19660v1
- **Security insight:** Securing LLM agents requires accurate, low-latency safety judgments across user requests, external content, tool calls, multi-step actions, and final responses. While specialized guardrails generalize poorly across heterogeneous checkpoints and frontier LLM…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls**  
- **Date:** 2026-12-14
- **Authors:** Xinhua Xiao
- **Link:** https://arxiv.org/abs/2612.22175v1
- **Security insight:** A guard can deny a coding agent's tool call after making an unauthorized change. The host can honor the denial while the change persists. The Agent Enforcement Integrity Framework (AEIF) evaluates guard effects, host mediation, and tool effects per…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**ToolHammer: Hijacking Agentic AI Tool-Calls via Rowhammer**  
- **Date:** 2026-12-11
- **Authors:** Ahmad Tahmasivand, Mahmoud Nazzal, Chongzhou Fang et al.
- **Link:** https://arxiv.org/abs/2612.19419v1
- **Security insight:** An LLM agent can be compromised through its model or through its tool calls. Existing Rowhammer attacks corrupt only the model and need its internals in host memory. Closed-source API agents keep the model remote, yet their framework still stores tool…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

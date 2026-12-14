# AI Security Radar

_Last updated (UTC): **2026-12-14**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents**  
- **Date:** 2026-12-11
- **Authors:** Xiangcheng Zhan, Zile Chen
- **Link:** https://arxiv.org/abs/2612.18054v1
- **Security insight:** Tool-augmented large language model (LLM) agents increasingly query structured tabular databases to generate interactive visualizations and analytical reports. However, achieving faithful data-bound artifact synthesis remains difficult because existing…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection**  
- **Date:** 2026-12-11
- **Authors:** Ruofan Liu, Yun Lin, Jin Song Dong
- **Link:** https://arxiv.org/abs/2612.17952v1
- **Security insight:** Indirect prompt injection (IPI) hijacks LLM-based tool-calling agents through instructions hidden in tool outputs. System-level defenses enforce security outside the model, but decide which data may affect the run in coarse or uncertain ways. Plan-based and…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SnapClaw: Enforcing Stepwise Least Privilege via Permission-Flow Control for Tool-Using LLM Agents**  
- **Date:** 2026-12-10
- **Authors:** Yifei Wang, Kaiyao Hou, Junqin Huang et al.
- **Link:** https://arxiv.org/abs/2612.16134v1
- **Security insight:** Tool-using large language model (LLM) agents can manipulate local files, system processes, and external web services to automate complex real-world workflows. However, existing agent platforms adopt persistent full-task permission models. Such overbroad,…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Authorizing Agent Tool Calls on Clean Model State**  
- **Date:** 2026-12-09
- **Authors:** Xu Zheng, Shouwei Gao, Chao Shi et al.
- **Link:** https://arxiv.org/abs/2612.15274v1
- **Security insight:** Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents**  
- **Date:** 2026-12-09
- **Authors:** Harini Dandu, Varun Vankineni
- **Link:** https://arxiv.org/abs/2612.15167v1
- **Security insight:** Security evaluation for medical generative AI still relies on static benchmarks utilizing fixed targets, fixed environments, and aggregate scores. These tests support regression and comparison, but provide weak evidence about deployed, tool-using medical…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control**  
- **Date:** 2026-12-09
- **Authors:** Chandan Vedavyas, Anand Rao
- **Link:** https://arxiv.org/abs/2612.14289v1
- **Security insight:** Autonomous AI agents deployed in enterprises hold valid credentials, operate inside organizational trust boundaries, and execute consequential actions without per-action human approval: the same structural conditions that insider threat research identifies as…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection**  
- **Date:** 2026-12-09
- **Authors:** Xinlong Xu, Leiming Yan
- **Link:** https://arxiv.org/abs/2612.14246v1
- **Security insight:** Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests**  
- **Date:** 2026-12-08
- **Authors:** Daniele Comi
- **Link:** https://arxiv.org/abs/2612.14080v2
- **Security insight:** AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats**  
- **Date:** 2026-12-08
- **Authors:** Sai Yashwant, Siddhartha Jain, Shreyash Gupta et al.
- **Link:** https://arxiv.org/abs/2612.13226v1
- **Security insight:** Resume parsing systems increasingly combine local text extraction, optical character recognition (OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into structured candidate profiles. This capability creates an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses**  
- **Date:** 2026-12-08
- **Authors:** Rujin Liang, Siyuan Chen, Zhongpu Chen et al.
- **Link:** https://arxiv.org/abs/2612.12639v1
- **Security insight:** Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Prior work on multimodal RAG poisoning largely targets these systems through textual payloads, such as…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Poisoning & Backdoors

**CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs**  
- **Date:** 2026-12-08
- **Authors:** Zijian Zhang, Zhen Zeng, Zhongshu Gu et al.
- **Link:** https://arxiv.org/abs/2612.13899v1
- **Security insight:** Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a…
- **Build idea:** Build a minimal poisoning simulator plus simple detectors (trigger search, label flip tests, anomaly baselines).

### Adversarial ML

**Agentic AI Red Teaming Framework in the Military Domain**  
- **Date:** 2026-12-08
- **Authors:** Clara Maathuis, Kasper Cools, Danial Hawari
- **Link:** https://arxiv.org/abs/2612.13035v1
- **Security insight:** As Artificial Intelligence (AI) becomes increasingly embedded in military decision-making and operational systems, developments that take a rigorous and mission-oriented approach to adversarial assessment are necessary. To this end, this research introduces…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security**  
- **Date:** 2026-12-09
- **Authors:** Hyejun Jeong, Peter Snyder, Yan Zhu et al.
- **Link:** https://arxiv.org/abs/2612.15715v1
- **Security insight:** Browser agents operate on browsers optimized around human limitations, despite facing very different constraints. Humans need browsers to be fast and highly interactive, and often struggle to make accurate security decisions from the single URL presented in…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring**  
- **Date:** 2026-12-08
- **Authors:** Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan et al.
- **Link:** https://arxiv.org/abs/2612.12681v1
- **Security insight:** Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

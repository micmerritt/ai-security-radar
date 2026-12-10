# AI Security Radar

_Last updated (UTC): **2026-12-10**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection**  
- **Date:** 2026-12-09
- **Authors:** Xinlong Xu, Leiming Yan
- **Link:** https://arxiv.org/abs/2612.14246v1
- **Security insight:** Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests**  
- **Date:** 2026-12-08
- **Authors:** Daniele Comi
- **Link:** https://arxiv.org/abs/2612.14080v1
- **Security insight:** AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats**  
- **Date:** 2026-12-08
- **Authors:** Sai Yashwant, Siddhartha Jain, Shreyash Gupta et al.
- **Link:** https://arxiv.org/abs/2612.13226v1
- **Security insight:** Resume parsing systems increasingly combine local text extraction, optical character recognition (OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into structured candidate profiles. This capability creates an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Nullspan: Single-Pass Grounded Extraction, Calibrated Abstention, and Tree-Isolated 8K Typed Decisions with Zero Output Tokens**  
- **Date:** 2026-12-08
- **Authors:** Hemanth HM
- **Link:** https://arxiv.org/abs/2612.12539v1
- **Security insight:** Production data extraction and workflow routing pipelines rely on autoregressive LLMs constrained to emit JSON token by token, causing four structural failure modes: per-token latency and output-token billing on multi-field documents, forged values under…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents**  
- **Date:** 2026-12-08
- **Authors:** Qiang Yu, Chuanyi Liu
- **Link:** https://arxiv.org/abs/2612.12436v1
- **Security insight:** Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection**  
- **Date:** 2026-12-08
- **Authors:** Shazid Bin Zaman, Sohan Gyawali, Ciprian Popoviciu et al.
- **Link:** https://arxiv.org/abs/2612.12274v1
- **Security insight:** Large language model (LLM)-enabled smart-home assistants translate natural-language requests and contextual information into operations that change the state of Internet of Things (IoT) devices. Prompt injection can manipulate these systems into proposing…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Obfuscation as the Next Stage of Prompt Injections**  
- **Date:** 2026-12-07
- **Authors:** Andrei Baroian, Jie Zhang, Avital Shafran et al.
- **Link:** https://arxiv.org/abs/2612.11588v1
- **Security insight:** Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Keeping Safety Monitors When the Model Changes**  
- **Date:** 2026-12-07
- **Authors:** Antonio-Gabriel Chacón Menke, Marcos Galván-López
- **Link:** https://arxiv.org/abs/2612.11554v1
- **Security insight:** Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying,…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models**  
- **Date:** 2026-12-07
- **Authors:** Yusuf Hussein, Kobe Sauwens, Tim Van hamme et al.
- **Link:** https://arxiv.org/abs/2612.11370v1
- **Security insight:** Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**NXDirection: Bringing the NX-bit to the Residual Stream**  
- **Date:** 2026-12-07
- **Authors:** Tamás Vörös
- **Link:** https://arxiv.org/abs/2612.11013v1
- **Security insight:** Indirect prompt injection attacks exploit the absence of any enforced boundary between instructions and data in the shared token stream of a language model. We show that such a boundary is nevertheless encoded as a linear direction in the residual stream,…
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

**LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring**  
- **Date:** 2026-12-08
- **Authors:** Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan et al.
- **Link:** https://arxiv.org/abs/2612.12681v1
- **Security insight:** Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

# AI Security Radar

_Last updated (UTC): **2026-12-01**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection**  
- **Date:** 2026-11-27
- **Authors:** Jiahe Chen, Mengdi Li, Junjie Huang et al.
- **Link:** https://arxiv.org/abs/2611.37071v1
- **Security insight:** Production large language model (LLM) agent systems increasingly combine multiple defenses to mitigate indirect prompt injection (IPI). These defenses may inspect untrusted text, restrict tool use, or sanitize tool outputs. However, existing defenses are…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Prompt Injection Detection using DeBERTa-v3: A Position-Neutral Dataset for AI Security**  
- **Date:** 2026-11-26
- **Authors:** Mirza Akhi
- **Link:** https://arxiv.org/abs/2611.36622v1
- **Security insight:** Prompt injection attacks attempt to override application-provided instructions and redirect Large Language Models (LLMs) towards attacker-specified behaviour, posing an Artificial Intelligence (AI) security threat. Defending against these attacks commonly…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection**  
- **Date:** 2026-11-26
- **Authors:** Aravinda Kashyap, Basavesh Ammanaghatta Shivakumar, Danfeng Yao et al.
- **Link:** https://arxiv.org/abs/2611.36530v1
- **Security insight:** Large language model (LLM) agents are increasingly deployed to orchestrate complex workflows, autonomously invoking tools that interact with filesystems, network services, and execution environments. This autonomy exposes agents to indirect prompt injection…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SudoBench: A Contextual Authorization Benchmark for LLM Agents**  
- **Date:** 2026-11-26
- **Authors:** Vincent Siu, Tianneng Shi, Shangding Gu et al.
- **Link:** https://arxiv.org/abs/2611.35886v1
- **Security insight:** LLM agents act for users on content that other parties wrote. To act correctly, an agent must know who gave an instruction and what that party may do. However, the OpenClaw-lineage agent runtimes that we audit check only whether a message may reach the agent…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems**  
- **Date:** 2026-11-25
- **Authors:** Vishnu Asutosh Dasu, Lilit Avetisyan, Jorge Guajardo et al.
- **Link:** https://arxiv.org/abs/2611.35150v1
- **Security insight:** AI agents are ubiquitous and form a central part of many systems, from software development to autonomous vehicles. They are most useful for data-dependent tasks, where external untrusted data can legitimately determine their next action. However, indirect…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance**  
- **Date:** 2026-11-25
- **Authors:** Truong Phan, Ngoc-Quan Pham, Dat Quoc Nguyen
- **Link:** https://arxiv.org/abs/2611.34188v1
- **Security insight:** Existing defenses against indirect prompt injection in retrieval-augmented generation (RAG) are inherently reactive: prompt-engineering methods are often overridden by the injected instructions, while supervised detectors must be retrained for each new attack…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**The Detour Is the Danger: Preserving Security During LLM Agent Recovery**  
- **Date:** 2026-11-25
- **Authors:** Boyang Ma, Jinku Li, Hao Wu et al.
- **Link:** https://arxiv.org/abs/2611.33605v1
- **Security insight:** LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**AVERT: Anomalous Value Erasure with Response Testing against Visual Prompt Injection**  
- **Date:** 2026-11-24
- **Authors:** Newt Hue-Nam K. Nguyen, Jui-Yu Ho, Wei-Han Chen et al.
- **Link:** https://arxiv.org/abs/2611.33532v1
- **Security insight:** Vision Language Models (VLMs) are vulnerable to visual prompt injection, in which an adversarially perturbed image forces the model to respond with the attacker's chosen content, such as malicious tool calls, website links, or advertisements, sometimes…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Poisoning Self-Evolving Security Policies in LLM Agents**  
- **Date:** 2026-11-24
- **Authors:** Aymen Noor, Honglu Jiang
- **Link:** https://arxiv.org/abs/2611.33385v1
- **Security insight:** Self-evolving defenses improve LLM-agent security by learning reusable policies from observed attacks. However, we demonstrate that this learning process itself can become an attack surface. Using SED (Self-Evolving Defense) in the AgentDojo benchmark, we…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Attestation is All You Need: Toward a Zero-Trust Architecture for HPC AI Agents**  
- **Date:** 2026-11-24
- **Authors:** Jie Li, Chenxu Niu, Tongyang Wang et al.
- **Link:** https://arxiv.org/abs/2611.32958v1
- **Security insight:** AI agents are beginning to automate data analysis, orchestration, and simulation steering in HPC environments, but they introduce a security problem that existing cluster defenses do not address: the hijacked authorized agent. An adversary can subvert an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**CAPTA: Identifying LLMs Behind AI Agents**  
- **Date:** 2026-11-24
- **Authors:** Kailun Yan, Yue Huang, Sisi Duan
- **Link:** https://arxiv.org/abs/2611.32686v1
- **Security insight:** Large language model (LLM)-based agents access remote services through tools to complete user tasks, often via API calls. In this setting, a remote service may want to identify the backend LLM of an agent to launch model-specific attacks, including prompt…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**LLM Agent Authorization Across Context Compaction**  
- **Date:** 2026-11-24
- **Authors:** Zeming Fei, Hongming Fei, Yi Xu et al.
- **Link:** https://arxiv.org/abs/2611.32194v1
- **Security insight:** Request-derived authorizers such as Progent protect LLM agents from prompt injection by deriving what an agent may do from the user's request. Their guarantee rests on attribution: the request is taken to be what the user said. Compaction breaks it. At every…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### Adversarial ML

**SALSA: Sampling Adversarial Suffixes from Learned Distributions for LLM Safety Assessment**  
- **Date:** 2026-11-24
- **Authors:** Shivank Rajput, Himanshu Singh, A. V. Subramanyam
- **Link:** https://arxiv.org/abs/2611.33030v1
- **Security insight:** Large language models (LLMs) remain vulnerable to jailbreak attacks, where adversaries append optimized suffixes to otherwise benign looking prompts to bypass safety alignment. Existing optimization-based GCG-style attacks can be effective, but they are…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems**  
- **Date:** 2026-11-25
- **Authors:** Manit Baser, Vyoman Jain, Rachel Yeo Hui Min et al.
- **Link:** https://arxiv.org/abs/2611.34278v1
- **Security insight:** As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

# AI Security Radar

_Last updated (UTC): **2026-12-25**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents**  
- **Date:** 2026-12-24
- **Authors:** Bohao Liao, Boyu Deng, Qipeng Song et al.
- **Link:** https://arxiv.org/abs/2612.41074v1
- **Security insight:** Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth**  
- **Date:** 2026-12-24
- **Authors:** Li Shi, Shipei Qu, Xuangan Xiao et al.
- **Link:** https://arxiv.org/abs/2612.40648v1
- **Security insight:** System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report**  
- **Date:** 2026-12-24
- **Authors:** Sagnik Basu, Arjun Mittal
- **Link:** https://arxiv.org/abs/2612.40402v1
- **Security insight:** Ransomware and credential-stealing malware leave their most useful evidence in RAM: injected code, the ciphers they load, live keys and session tokens. Existing tools each answer one part of the question, and large language models (LLMs) that could write the…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection**  
- **Date:** 2026-12-24
- **Authors:** Wei Ma
- **Link:** https://arxiv.org/abs/2612.40396v1
- **Security insight:** LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Improving Attacks on Agents with Adversarial Decision Support**  
- **Date:** 2026-12-24
- **Authors:** Roman Belaire, Ramayya Krishnan
- **Link:** https://arxiv.org/abs/2612.40277v1
- **Security insight:** LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems**  
- **Date:** 2026-12-23
- **Authors:** Terry Feng, Yuxiao Li, Di Wu
- **Link:** https://arxiv.org/abs/2612.39801v1
- **Security insight:** LLM-based multi-agent systems (MAS) are vulnerable to attacks through inter-agent interactions. Supervised monitors trained on agents' internal activations are effective detectors, but cannot be deployed without pre-existing examples, while label-free…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Securing Agentic AI with OS-Level Intent-Driven Capabilities**  
- **Date:** 2026-12-23
- **Authors:** Miguel Lourenço, Matthias Neugschwandtner, Nuno Santos et al.
- **Link:** https://arxiv.org/abs/2612.38895v1
- **Security insight:** AI agents are increasingly deployed to perform complex real-world tasks, enabling unprecedented levels of automation and flexibility. However, this emerging paradigm challenges existing system-level security models, which were designed around static and…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**IndicDetX: A Suite of Detection Benchmarks for Indian-Language Text Pipelines**  
- **Date:** 2026-12-23
- **Authors:** Sudalai Rajkumar, Sairaam Varadarajan
- **Link:** https://arxiv.org/abs/2612.38423v1
- **Security insight:** Language-model pipelines in India commonly run detectors before and after the model: they redact personal data and secrets, block prompt injection, filter scams and moderate unsafe content. These detectors meet text in a dozen Indian languages, typed in…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems**  
- **Date:** 2026-12-22
- **Authors:** Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller et al.
- **Link:** https://arxiv.org/abs/2612.37946v1
- **Security insight:** In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents**  
- **Date:** 2026-12-22
- **Authors:** Radouane Bouchekir, Damir Safin, Dian Balta
- **Link:** https://arxiv.org/abs/2612.36688v1
- **Security insight:** Large language model (LLM) agents increasingly act on users' behalf through external tools and services, exposing a gap between authentication and task-level authorization. Today an agent acts under a bearer credential that impersonates the user. Such a…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents**  
- **Date:** 2026-12-22
- **Authors:** Mohammed Alshaalan, Miguel R. D. Rodrigues
- **Link:** https://arxiv.org/abs/2612.36512v1
- **Security insight:** Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**DepthGate: Depth-Aware Gated Steering for Instruction-Data Separation in LLMs**  
- **Date:** 2026-12-22
- **Authors:** Guiyi Zeng, Wei Liu, Junqing Yu et al.
- **Link:** https://arxiv.org/abs/2612.36208v1
- **Security insight:** Large language models often process trusted instructions that specify the task and untrusted data that supply task-relevant content within the same context. Prompt injection arises when adversarial instructions embedded in untrusted data override the trusted…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models**  
- **Date:** 2026-12-22
- **Authors:** Georgios Politis, Evangelos Pappas
- **Link:** https://arxiv.org/abs/2612.36131v1
- **Security insight:** Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### Adversarial ML

**From Security to Safety: Towards Non-Adversarial Risks of AI Agents**  
- **Date:** 2026-12-23
- **Authors:** Yukun Chen, Jiayuan Li, Yige Liu et al.
- **Link:** https://arxiv.org/abs/2612.40619v1
- **Security insight:** As AI agents increasingly enter production workflows and take autonomous actions, ensuring their safe and reliable operation becomes critical for real-world deployment. While existing research has extensively studied adversarial threats in Agent Security,…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

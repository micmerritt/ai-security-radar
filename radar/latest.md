# AI Security Radar

_Last updated (UTC): **2026-12-24**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems**  
- **Date:** 2026-12-21
- **Authors:** Shuquan Wang, Erfan Pirmorad, Jack Ji
- **Link:** https://arxiv.org/abs/2612.35728v1
- **Security insight:** LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection**  
- **Date:** 2026-12-21
- **Authors:** Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis et al.
- **Link:** https://arxiv.org/abs/2612.34533v1
- **Security insight:** In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models**  
- **Date:** 2026-12-21
- **Authors:** Takufumi Abe, Chonho Lee
- **Link:** https://arxiv.org/abs/2612.34443v1
- **Security insight:** Indirect prompt injection (IPI) causes large language models (LLMs) to follow instructions embedded in external data. We investigate the causal pathway through which residual steering suppresses IPI in two mixture-of-experts (MoE) models (gpt-oss-20b and…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents**  
- **Date:** 2026-12-21
- **Authors:** Fabio Aliberti, Utkarsh Gupta, Lara Magdalena Lazier et al.
- **Link:** https://arxiv.org/abs/2612.34437v1
- **Security insight:** AI agents execute code, commands, and API calls chosen by an LLM. Prompt injection or hallucination can steer the LLM's decisions toward malicious actions. Existing defenses are limited: guardrails are probabilistic, and monitoring models can be prompt-…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs**  
- **Date:** 2026-12-21
- **Authors:** Lin Du, Haolin Li, Deqian Kong et al.
- **Link:** https://arxiv.org/abs/2612.33987v1
- **Security insight:** National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just reads its printed caption can determine whether AI cataloguing enriches the historical record or quietly…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### Adversarial ML

**Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants**  
- **Date:** 2026-12-20
- **Authors:** Rabimba Karanjai, Yang Lu, Wujie Xiong et al.
- **Link:** https://arxiv.org/abs/2612.33442v1
- **Security insight:** When an AI agent operates as an OAuth client, the IETF Transaction Tokens draft permits issuers to incorporate request values into signed claims without verifying their provenance. An adversary who steers the agent's inputs can obtain valid signatures over…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**Prompting Strategies and Confidence Filtering in Agentic LLM Vulnerability Detection: An Empirical Study**  
- **Date:** 2026-12-21
- **Authors:** Michele Lizzit, Marino Miculan, Vincenzo Riccio
- **Link:** https://arxiv.org/abs/2612.35982v1
- **Security insight:** Large Language Model (LLM) agents are increasingly used for vulnerability detection. They often leverage confidence filters and non-neutral prompts, e.g., instructing the model to act like an expert, telling it that a vulnerability is present, or framing the…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

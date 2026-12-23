# AI Security Radar

_Last updated (UTC): **2026-12-23**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies**  
- **Date:** 2026-12-19
- **Authors:** Mengxiao Wang, Nitesh Saxena
- **Link:** https://arxiv.org/abs/2612.32569v1
- **Security insight:** Large language model (LLM) assistants now read the user's Gmail, summarize it and draft replies. Prior work treats the risk as prompt injection, in which an email carries an instruction that hijacks the assistant, and defenses detect or demote such…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services**  
- **Date:** 2026-12-19
- **Authors:** Haowen Pan, Xun Yang, Rong Dai et al.
- **Link:** https://arxiv.org/abs/2612.32338v1
- **Security insight:** System prompts play a critical role in guiding the behavior of large language models (LLMs), yet they remain highly vulnerable to prompt leakage attacks that attempt to extract hidden instructions. Existing defense methods, such as defensive prompting and…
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

### Other (Review)

**Loud Alarms, Missed Bugs: How Expert Personas and Prompt Framing Skew LLM Vulnerability Detection**  
- **Date:** 2026-12-19
- **Authors:** Yang Lu, Wujie Xiong, Rabimba Karanjai et al.
- **Link:** https://arxiv.org/abs/2612.31867v1
- **Security insight:** Large language model (LLM) code reviewers rely on prompts that specify how to review code and when to raise concerns. Yet evaluations rarely disclose these prompts. Verdict-level scoring also conflates how often a reviewer raises an alert (alert propensity)…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

# AI Security Radar

_Last updated (UTC): **2026-12-22**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**Prompt Injection That Survives Recovery in LLM Agents**  
- **Date:** 2026-12-19
- **Authors:** S M Asif Hossain, Ruksat Khan Shayoni
- **Link:** https://arxiv.org/abs/2612.31782v1
- **Security insight:** Prompt injection is unlikely to be fully prevented, so agent deployments increasingly rely on detecting a compromise and then recovering from it, by clearing the conversation, asking the agent to repair its own actions, undoing logged tool calls, or restoring…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving**  
- **Date:** 2026-12-17
- **Authors:** Fozle Rabbi Shafi, Mahdieh Safarzadehvahed, M. Anwar Hossain et al.
- **Link:** https://arxiv.org/abs/2612.29683v1
- **Security insight:** The shift from the standalone use of Large Language Models (LLMs) and Vision-Language Models (VLMs) to agentic deployment, in which models invoke tools and act on external information, introduces new attack surfaces. In agentic systems, tool invocation serves…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### Model Extraction & Privacy

**PolyClone: Probe-Anchored Multi-Domain Model Extraction**  
- **Date:** 2026-12-18
- **Authors:** Jeonghyun Lee, Seungjin Ryu
- **Link:** https://arxiv.org/abs/2612.31139v1
- **Security insight:** The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

### Adversarial ML

**Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants**  
- **Date:** 2026-12-20
- **Authors:** Rabimba Karanjai, Yang Lu, Wujie Xiong et al.
- **Link:** https://arxiv.org/abs/2612.33442v1
- **Security insight:** When an AI agent operates as an OAuth client, the IETF Transaction Tokens draft permits issuers to incorporate request values into signed claims without verifying their provenance. An adversary who steers the agent's inputs can obtain valid signatures over…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

**Recalibrating Prompt-Injection Guards from Unlabelled Traffic: False-Positive Guarantees under Shift and Poisoning**  
- **Date:** 2026-12-18
- **Authors:** Mahyar Mahmoudi, Tieming Liu
- **Link:** https://arxiv.org/abs/2612.31553v1
- **Security insight:** Prompt-injection guards are deployed at an operating point, usually a target false-positive rate (FPR) such as 1%, and split conformal calibration can turn that target into a finite-sample guarantee. The guarantee assumes that deployment traffic is…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents**  
- **Date:** 2026-12-18
- **Authors:** Zhiyuan Li, Jingzheng Wu, Guanyao Huang et al.
- **Link:** https://arxiv.org/abs/2612.29904v1
- **Security insight:** LLM agents update their authorization policies during execution to accommodate task requirements revealed by tool results. Existing agent-security evaluations focus on attack success rate and task completion, leaving changes to the policies themselves…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

### Other (Review)

**Loud Alarms, Missed Bugs: How Expert Personas and Prompt Framing Skew LLM Vulnerability Detection**  
- **Date:** 2026-12-19
- **Authors:** Yang Lu, Wujie Xiong, Rabimba Karanjai et al.
- **Link:** https://arxiv.org/abs/2612.31867v1
- **Security insight:** Large language model (LLM) code reviewers rely on prompts that specify how to review code and when to raise concerns. Yet evaluations rarely disclose these prompts. Verdict-level scoring also conflates how often a reviewer raises an alert (alert propensity)…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

**Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense**  
- **Date:** 2026-12-17
- **Authors:** Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalhães et al.
- **Link:** https://arxiv.org/abs/2612.29739v1
- **Security insight:** The growing adoption of open-weight large language models (LLMs) from public repositories introduces a supply-chain security risk. A checkpoint may preserve its expected capabilities while concealing dormant, trigger-dependent behaviors. We systematically…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

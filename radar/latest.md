# AI Security Radar

_Last updated (UTC): **2026-12-03**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection**  
- **Date:** 2026-12-01
- **Authors:** Leonardo Bruscagini de Lima, Jorge Valverde-Rebaza, Alexandre de Barros Barreto et al.
- **Link:** https://arxiv.org/abs/2612.02318v1
- **Security insight:** Pre-inference defenses provide a lightweight and model-agnostic approach to mitigating prompt injection attacks in Large Language Model (LLM) applications. However, their practical reliability depends not only on detecting adversarial inputs, but also on…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Refusal Steering Creates Capable and Dangerous Agents**  
- **Date:** 2026-12-01
- **Authors:** Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards et al.
- **Link:** https://arxiv.org/abs/2612.01145v1
- **Security insight:** Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures.…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters**  
- **Date:** 2026-12-01
- **Authors:** Wenjun Yang, Eyhab Al-Masri, Tianhao Wang
- **Link:** https://arxiv.org/abs/2612.00864v1
- **Security insight:** LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection**  
- **Date:** 2026-11-30
- **Authors:** Kainan Zhou, Janet Sung, Lu Yi et al.
- **Link:** https://arxiv.org/abs/2612.00409v1
- **Security insight:** Can a fact verifier lose the evidence for a conclusion even when the relevant abstract stays in view? We study this question on 20 SciFact claims, keeping two abstracts fixed and varying a third source, a procedural note. Qwen3-8B initially returns the…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses**  
- **Date:** 2026-11-30
- **Authors:** Abrar Alotaibi, Muhammad Shahid Jabbar, Sadam Al-Azani et al.
- **Link:** https://arxiv.org/abs/2612.00254v1
- **Security insight:** Defenses against jailbreak and prompt injection attacks on large language models are compared by their attack success rates, which mean little if the paper does not say how they were measured. To see how they are evaluated, we coded three groups of papers…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer**  
- **Date:** 2026-11-30
- **Authors:** Engin Deniz Alpman, Hüseyin Oktay Altun
- **Link:** https://arxiv.org/abs/2611.41870v2
- **Security insight:** Linear probes on frozen language model activations cheaply monitor safety, truthfulness, and prompt injection, yet require retraining across model upgrades. Can read-only probes transfer across models from unlabeled text? Across six models from four families…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Flowsh: An Information Flow-Controlled Shell for AI Agents**  
- **Date:** 2026-11-30
- **Authors:** Juhee Kim, Leon Trampert, Boris Köpf et al.
- **Link:** https://arxiv.org/abs/2611.41839v1
- **Security insight:** The shell empowers AI agents with filesystem, network, and code execution capabilities. However, these capabilities also create significant risks of file corruption or data leakage, for example, through prompt injection attacks or goal pressure. To mitigate…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Controlled Autonomy for Agentic AI: A Layer-by-Layer Evaluation of Policy Enforcement, Cryptographic Identity and Isolation**  
- **Date:** 2026-11-30
- **Authors:** Hisham Ali, Vasileios Mavroeidis, Nikolaos Pitropakis et al.
- **Link:** https://arxiv.org/abs/2611.41714v1
- **Security insight:** Agentic AI systems couple language-model reasoning with tools, credentials and data, so a security failure can become an executed action rather than a wrong answer. We present a layered architecture in which the agent only proposes actions and an external…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Provenance Laundering in AI-to-AI Information Circulation**  
- **Date:** 2026-11-29
- **Authors:** Kazumasa Omote
- **Link:** https://arxiv.org/abs/2612.00061v1
- **Security insight:** With the spread of generative AI, AI systems are becoming not only information generators but also information intermediaries that search for, retrieve, and transform information on the Web and social media before providing it to humans or other AI systems.…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Explicit authorization scope improves LLM-based permission checking in coding agents**  
- **Date:** 2026-11-29
- **Authors:** Shimeng Yang, Changjian Zhou, Chuan Qin et al.
- **Link:** https://arxiv.org/abs/2611.39420v1
- **Security insight:** Coding agents use auto mode to delegate some approval decisions to permission checkers, reducing the need for repeated user confirmation. Permission checkers determine whether actions are authorized based on user requests and context. However, natural…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems**  
- **Date:** 2026-12-01
- **Authors:** Qingyuan Zheng, Min Ren, Saihui Hou et al.
- **Link:** https://arxiv.org/abs/2612.00859v1
- **Security insight:** Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a severe attack surface for knowledge…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

**Cryptanalytic Extraction on a Single Full Transformer Block with Arbitrary Precision**  
- **Date:** 2026-11-29
- **Authors:** Jiaqi Zheng, Zirui Chen, Xiaoyang Dong
- **Link:** https://arxiv.org/abs/2611.39341v2
- **Security insight:** Cryptanalytic model extraction seeks to recover a neural network's hidden parameters from black-box input--output queries. Prior Transformer attacks either target isolated layers without normalization and skip connections, or require all-position outputs,…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Agent & Tool Security

**Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review**  
- **Date:** 2026-12-02
- **Authors:** Gurjot Singh, Shreyas Mahajan, Ishpuneet Singh et al.
- **Link:** https://arxiv.org/abs/2612.03697v1
- **Security insight:** Multi-agent software engineering increasingly relies on specialized agents to generate, review, and validate code, creating redundancy when the same program is processed across different contexts. Cross-context key-value (KV) cache reuse can reduce this cost,…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**Blocked Is Not Fixed: Validating C/C++ Spatial Out-of-Bounds Patches with Counterexamples and Runtime Evidence**  
- **Date:** 2026-12-01
- **Authors:** Yi Chen, HaiQuan Wang, Shihao Li et al.
- **Link:** https://arxiv.org/abs/2612.01207v1
- **Security insight:** Accepting security patches solely because the original proof-of-vulnerability (PoV) input no longer crashes admits incomplete fixes with residual paths, yet our empirical study shows only 14.3% of refutation rationales from LLM vulnerability verifiers are…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

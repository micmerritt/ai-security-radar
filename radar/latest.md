# AI Security Radar

_Last updated (UTC): **2026-12-04**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification**  
- **Date:** 2026-12-03
- **Authors:** Benoît Ronval, Pierre Dupont, Siegfried Nijssen
- **Link:** https://arxiv.org/abs/2612.05954v1
- **Security insight:** Selecting a limited number of instances from a large set of candidate texts is challenging. Approaches based on LLMs have weaknesses for such tasks: LLMs are not interpretable, an important requirement when the decisions impact humans; LLMs may display…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance**  
- **Date:** 2026-12-03
- **Authors:** Nils Lukas, Tameem Bakr
- **Link:** https://arxiv.org/abs/2612.05556v1
- **Security insight:** Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies**  
- **Date:** 2026-12-03
- **Authors:** Mukesh Mani Tripathi, Damodar Dhital, Himal Aryal
- **Link:** https://arxiv.org/abs/2612.04847v1
- **Security insight:** Large language models (LLMs) deployed as autonomous agents with tool access, retrieval pipelines, and persistent memory expose an expanded attack surface. We formalize prompt injection as a control-boundary violation arising from the conflation of trusted…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines**  
- **Date:** 2026-12-02
- **Authors:** Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo et al.
- **Link:** https://arxiv.org/abs/2612.04649v1
- **Security insight:** Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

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

### RAG & Retrieval Attacks

**SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems**  
- **Date:** 2026-12-01
- **Authors:** Qingyuan Zheng, Min Ren, Saihui Hou et al.
- **Link:** https://arxiv.org/abs/2612.00859v1
- **Security insight:** Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a severe attack surface for knowledge…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Agent & Tool Security

**Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them**  
- **Date:** 2026-12-02
- **Authors:** Jie Pan, Weicheng Wang
- **Link:** https://arxiv.org/abs/2612.04580v1
- **Security insight:** Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review**  
- **Date:** 2026-12-02
- **Authors:** Gurjot Singh, Shreyas Mahajan, Ishpuneet Singh et al.
- **Link:** https://arxiv.org/abs/2612.03697v2
- **Security insight:** Multi-agent software engineering increasingly relies on specialized agents to generate, review, and validate code, creating redundancy when the same program is processed across different contexts. Cross-context key-value (KV) cache reuse can reduce this cost,…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

**Blocked Is Not Fixed: Validating C/C++ Spatial Out-of-Bounds Patches with Counterexamples and Runtime Evidence**  
- **Date:** 2026-12-01
- **Authors:** Yi Chen, HaiQuan Wang, Shihao Li et al.
- **Link:** https://arxiv.org/abs/2612.01207v1
- **Security insight:** Accepting security patches solely because the original proof-of-vulnerability (PoV) input no longer crashes admits incomplete fixes with residual paths, yet our empirical study shows only 14.3% of refutation rationales from LLM vulnerability verifiers are…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

# AI Security Radar

_Last updated (UTC): **2026-12-31**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems**  
- **Date:** 2026-12-30
- **Authors:** Zakaria Elghazzali, Kenneth Eaton
- **Link:** https://arxiv.org/abs/2612.47747v1
- **Security insight:** Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or by treating the spread of their resistance…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents**  
- **Date:** 2026-12-29
- **Authors:** Weixian Deng, Zhiwei Xu, Xiaolin Peng et al.
- **Link:** https://arxiv.org/abs/2612.46389v1
- **Security insight:** Detect-then-remove defenses protect language model agents from indirect prompt injection by stripping suspicious spans from untrusted tool outputs. These spans can also contain facts essential to the task. We show how this overlap turns sanitization into an…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**CanaryIPI: Turning Model Susceptibility into a Defense against Visual Indirect Prompt Injection**  
- **Date:** 2026-12-29
- **Authors:** Weikai Lu, Ziqian Zeng, Jiatai Zhou et al.
- **Link:** https://arxiv.org/abs/2612.46006v1
- **Security insight:** Applications built on Vision-Language Models (VLMs) often rely on untrusted external images to support user tasks, making them vulnerable to visual indirect prompt injection (IPI), in which malicious instructions embedded in images may hijack model behavior.…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models**  
- **Date:** 2026-12-28
- **Authors:** Travis Lelle
- **Link:** https://arxiv.org/abs/2612.45073v1
- **Security insight:** US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Forged Proprioception: Measurement-Forgery Prompt Injection in Vision-Language-Action Policies**  
- **Date:** 2026-12-28
- **Authors:** Itamar Eliakim, Yoni Birman
- **Link:** https://arxiv.org/abs/2612.44514v1
- **Security insight:** Some vision-language-action (VLA) policies encode a robot's joint and gripper measurements in the same token sequence as the task instruction. Of 30,641 public LeRobot checkpoints we classified on the Hugging Face Hub, 3,285 (10.7%) used this design. We study…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Agentic AI in System-on-Chip Design and Verification: A Survey**  
- **Date:** 2026-12-28
- **Authors:** Muhammed Kawser Ahmed, Forcha Peter, Zhaoqi Wang et al.
- **Link:** https://arxiv.org/abs/2612.44367v1
- **Security insight:** Large language models (LLMs) can write hardware description code, but a single model response rarely meets the correctness, timing, and security requirements of a System-on-Chip (SoC). Recent work therefore places LLMs inside agents that plan, call electronic…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**CalIF: Semantic Steering for Prompt Injection Security with Probabilistic Guarantees**  
- **Date:** 2026-12-27
- **Authors:** Zedian Shao, Jehad Hussein, Teodora Baluta
- **Link:** https://arxiv.org/abs/2612.43636v1
- **Security insight:** When following user instructions, large language models (LLMs) often process data from untrusted sources. Such data may contain attacker-injected instructions that manipulate LLMs into following only the attacker's instructions.This threat, known as indirect…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**Full-Parameter Extraction of GPT-2-Style Transformers under Finite-Precision Discrete-Token Queries**  
- **Date:** 2026-12-30
- **Authors:** Yi Chen
- **Link:** https://arxiv.org/abs/2612.48674v1
- **Security insight:** Cryptanalytic model extraction seeks functionally equivalent weight recovery of a black-box neural network up to unavoidable symmetries. Existing full-parameter Transformer attacks require continuous post-embedding inputs or idealized FP64 arithmetic; whether…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Poisoning & Backdoors

**SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls**  
- **Date:** 2026-12-29
- **Authors:** Vivek Kumar Singh
- **Link:** https://arxiv.org/abs/2612.47444v1
- **Security insight:** AI agents read untrusted content and call tools, so hidden text can turn an agent against its user. We present SLMesh Guard, an open gateway that a developer adopts by changing one base URL. It masks data, checks four stages of an agent's work with small CPU…
- **Build idea:** Build a minimal poisoning simulator plus simple detectors (trigger search, label flip tests, anomaly baselines).

**Is Preventing Model Distillation Possible? A Theoretical Perspective**  
- **Date:** 2026-12-29
- **Authors:** Badih Ghazi, Pasin Manurangsi, Thomas Steinke
- **Link:** https://arxiv.org/abs/2612.45912v1
- **Security insight:** Proprietary AI models are publicly accessible via an API. Third parties can use this limited black-box access to help develop their own AI models by extracting training data. This practice is known as distillation (aka model extraction) and measures to…
- **Build idea:** Build a minimal poisoning simulator plus simple detectors (trigger search, label flip tests, anomaly baselines).

### Model Extraction & Privacy

**From Goal Competence to Predictive World Models in POMDPs**  
- **Date:** 2026-12-29
- **Authors:** Keshav Goyal, Suraj Yadav
- **Link:** https://arxiv.org/abs/2612.45693v1
- **Security insight:** What predictive information does competence across many goals reveal about a partially observed environment? We study finite communicating partially observable Markov decision processes, using only the first actions of a deterministic goal-conditioned policy.…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

### Adversarial ML

**When Agents Don't Take "No": Curbing Guardrail Evasion while Keeping Utility**  
- **Date:** 2026-12-30
- **Authors:** Haitao Su, Xikai Xiong, Zhongwen Li et al.
- **Link:** https://arxiv.org/abs/2612.47713v1
- **Security insight:** Blocking an unsafe tool call does not necessarily block its harmful effect, as an agent can retry or reroute until subsequent actions produce the same outcome, even without an external attacker or explicit instructions to bypass the guardrail. We call this…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

**SAGA: Self-Improving Agents with Guarantees under Adversarial Validation**  
- **Date:** 2026-12-30
- **Authors:** Jihun Hamm, Akshay Mehra, Yunbei Zhang
- **Link:** https://arxiv.org/abs/2612.47508v1
- **Security insight:** Self-improving agents can reduce their loss by removing safeguards that a fixed test suite never exercises. We study adversarial validation, in which an attacker searches for a failing test for each proposed agent. We call an agent safe if, on every test, it…
- **Build idea:** Build a robustness benchmark harness with standard perturbations and report concrete failure modes.

### Agent & Tool Security

**Do LLM Vulnerability Detection Agents Respond to Retrieved Evidence? A Counterfactual Audit with TrustLens**  
- **Date:** 2026-12-27
- **Authors:** Gaoyuan Du, Nasir U. Eisty, Siwei Cui et al.
- **Link:** https://arxiv.org/abs/2612.43901v1
- **Security insight:** Context: Large language model (LLM) vulnerability detection agents read repository code before judging whether it is vulnerable. Objective: We test whether their verdicts respond to the recorded defect, the vulnerability an official fix removed. Method:…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

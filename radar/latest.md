# AI Security Radar

_Last updated (UTC): **2026-12-30**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**Ignore Previous Scores: Measurement Error in Prompt-Injection and Jailbreak Evaluations of LLMs**  
- **Date:** 2026-12-27
- **Authors:** Mahyar Mahmoudi, Tieming Liu
- **Link:** https://arxiv.org/abs/2612.43355v1
- **Security insight:** Attack success rate (ASR) is the headline number of jailbreak and prompt-injection research, yet it often rests on one judge, one wording of each attack and one sampling run. We treat a security evaluation as a measurement process and apply measurement-…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Who Guards the Guardrail? Stress-Testing Step-Level Agent Monitors against Prompt Injection**  
- **Date:** 2026-12-26
- **Authors:** Michael Eniolade, Hemant Kumar B K, Zitha Sasindran et al.
- **Link:** https://arxiv.org/abs/2612.43005v1
- **Security insight:** A monitor that reads an agent's tool output also reads text written by whoever controls that output. Can that text delay or suppress the monitor's first alert? We replay recorded agent runs, edit only the tool output, and compare each injected payload with a…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SGuard: A Semantic Firewall for LLM Agents at the Network Gateway**  
- **Date:** 2026-12-26
- **Authors:** Cheng Li, Peichun Hua, Yibo Huang et al.
- **Link:** https://arxiv.org/abs/2612.42606v1
- **Security insight:** Large language model (LLM) agents are increasingly deployed in personal and enterprise environments, where they invoke tools to access data and act on users' behalf. They operate in an iterative loop: a remote model proposes tool calls, and a local runtime…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Pathology-Oriented Unified Parameter-Efficient Fine-Tuning for Cataract Classification**  
- **Date:** 2026-12-25
- **Authors:** Zunjie Xiao, Tianhang Liu, Yinglin Zhang et al.
- **Link:** https://arxiv.org/abs/2612.41752v1
- **Security insight:** Cataract is a leading cause of blindness and vision impairment worldwide. Limited annotated data and high computational costs make it challenging to develop accurate and reliable models for automated cataract classification. Prompt learning and adapter…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### Poisoning & Backdoors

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

### Agent & Tool Security

**Do LLM Vulnerability Detection Agents Respond to Retrieved Evidence? A Counterfactual Audit with TrustLens**  
- **Date:** 2026-12-27
- **Authors:** Gaoyuan Du, Nasir U. Eisty, Siwei Cui et al.
- **Link:** https://arxiv.org/abs/2612.43901v1
- **Security insight:** Context: Large language model (LLM) vulnerability detection agents read repository code before judging whether it is vulnerable. Objective: We test whether their verdicts respond to the recorded defect, the vulnerability an official fix removed. Method:…
- **Build idea:** Build a tool-call abuse harness: mutate inputs and verify tool constraints, permissions, and side effects.

### Other (Review)

**The Cost of Per-Group Thresholds for Prompt-Injection Detectors When the Attacker Chooses the Group**  
- **Date:** 2026-12-27
- **Authors:** Yusuf Khalid Shire, Sang-Chul Kim
- **Link:** https://arxiv.org/abs/2612.43617v1
- **Security insight:** A prompt-injection detector can keep a fixed false-positive rate if its threshold is re-set on a stored reference of benign text. One global threshold spends this false-positive budget unevenly across benign groups, such as input channels and text formats. We…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

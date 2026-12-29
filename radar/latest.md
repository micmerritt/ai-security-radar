# AI Security Radar

_Last updated (UTC): **2026-12-29**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

**Did My Injection Work? The Execution-Feedback Gap in Black-Box Indirect Prompt Injection**  
- **Date:** 2026-12-25
- **Authors:** Zhengqing Liu, Han Fang, Zehua Ma et al.
- **Link:** https://arxiv.org/abs/2612.41719v1
- **Security insight:** Adaptive indirect prompt injection (IPI) relies on feedback to determine whether an attack has succeeded and how it should proceed. Yet receiving feedback does not necessarily reveal whether an injection has worked. In black-box settings with limited…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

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

**Say More (or Less): Balancing Utility and Security in Dual LLM Prompt Injection Defenses**  
- **Date:** 2026-12-24
- **Authors:** Noah Pursell, Anindya Maiti
- **Link:** https://arxiv.org/abs/2612.41462v1
- **Security insight:** Indirect prompt injection lets an attacker redirect an LLM agent by planting unauthorized instructions in content the agent reads. Dual LLM designs defend against this attack by preventing untrusted content from reaching the planner LLM. However, these…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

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

# AI Security Radar

_Last updated (UTC): **2026-12-08**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

**Obfuscation as the Next Stage of Prompt Injections**  
- **Date:** 2026-12-07
- **Authors:** Andrei Baroian, Jie Zhang, Avital Shafran et al.
- **Link:** https://arxiv.org/abs/2612.11588v1
- **Security insight:** Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Keeping Safety Monitors When the Model Changes**  
- **Date:** 2026-12-07
- **Authors:** Antonio-Gabriel Chacón Menke, Marcos Galván-López
- **Link:** https://arxiv.org/abs/2612.11554v1
- **Security insight:** Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying,…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models**  
- **Date:** 2026-12-07
- **Authors:** Yusuf Hussein, Kobe Sauwens, Tim Van hamme et al.
- **Link:** https://arxiv.org/abs/2612.11370v1
- **Security insight:** Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**NXDirection: Bringing the NX-bit to the Residual Stream**  
- **Date:** 2026-12-07
- **Authors:** Tamás Vörös
- **Link:** https://arxiv.org/abs/2612.11013v1
- **Security insight:** Indirect prompt injection attacks exploit the absence of any enforced boundary between instructions and data in the shared token stream of a language model. We show that such a boundary is nevertheless encoded as a linear direction in the residual stream,…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Eggshell: Benchmarking Automated Attacks on AI Agents with Threat Snapshots**  
- **Date:** 2026-12-06
- **Authors:** Mateo Rojas-Carulla, Julia Bazińska, Henrique Da Silva Gameiro et al.
- **Link:** https://arxiv.org/abs/2612.09713v1
- **Security insight:** An AI agent's susceptibility to prompt injection depends on both its harness and its underlying large language model (LLM). Agents routinely access untrusted sources and tools through which attackers can influence their behavior. Existing prompt-injection…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems**  
- **Date:** 2026-12-06
- **Authors:** Mohammad Hasan, Aciful Khan, Hadi Rashid et al.
- **Link:** https://arxiv.org/abs/2612.09306v1
- **Security insight:** Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**Sentinel: Vetting Agent Skills at the NLIP Tool Boundary**  
- **Date:** 2026-12-05
- **Authors:** Uday Bhardwaj, Sagar Samtani
- **Link:** https://arxiv.org/abs/2612.09027v1
- **Security insight:** AI agents are increasingly used to automate software engineering and other high-impact tasks. However, these agents often rely on third-party agent skills (i.e., folders of instructions and scripts) that can harbor malicious code and instructions.…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents**  
- **Date:** 2026-12-04
- **Authors:** Gongjie Zhang, Lanting Zeng, Hang-Yu Fan et al.
- **Link:** https://arxiv.org/abs/2612.07271v1
- **Security insight:** Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

**SoK: Security Benchmarking for Autonomous AI Agents**  
- **Date:** 2026-12-04
- **Authors:** Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera et al.
- **Link:** https://arxiv.org/abs/2612.06948v1
- **Security insight:** Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and…
- **Build idea:** Create a prompt injection test corpus + evaluation harness for your agent or RAG pipeline.

### RAG & Retrieval Attacks

**What's in a style: steering a reasoning model's response to prompt injections**  
- **Date:** 2026-12-06
- **Authors:** Michael Mulligan
- **Link:** https://arxiv.org/abs/2612.09284v1
- **Security insight:** We study prompt injections in reasoning language models. From the chain of thought of gpt-oss-20b, we build a decision vector in its states that steers the model's response to an injection. We build the vector from a single injected text; remarkably, it also…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

**Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security**  
- **Date:** 2026-12-04
- **Authors:** Anna Bertiger, Beth Bell, Bobby Filar
- **Link:** https://arxiv.org/abs/2612.08363v1
- **Security insight:** Agentic memory has become a useful tool in many agentic applications. We argue for the particular importance of agentic memory where not recalling a memory if there is no relevant memory available, especially in the cyber security setting. We propose such a…
- **Build idea:** Build a RAG poisoning harness: inject poisoned docs, measure retrieval changes, and capture failure modes.

### Model Extraction & Privacy

**LLMXray: Automated Reconstruction of On-Device Foundation Models from Mobile Applications**  
- **Date:** 2026-12-05
- **Authors:** Mohammed Al Duniawi, Tushar Nayan, Ziqi Zhang et al.
- **Link:** https://arxiv.org/abs/2612.08650v1
- **Security insight:** Large language models (LLMs), a prominent class of foundation models, are increasingly deployed on mobile devices, exposing locally deployed model artifacts and execution dependencies to adversaries who control the device. Existing mobile model extraction…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

**Cryptanalytic Extraction of Deeper Quantized Neural Networks Beyond float64**  
- **Date:** 2026-12-04
- **Authors:** Mathis Ayma, Damian Vizár, Giulio Masinelli
- **Link:** https://arxiv.org/abs/2612.07540v1
- **Security insight:** Cryptanalytic model extraction recovers the parameters of a neural network, up to its symmetries, from black-box queries alone. Since the paper of Carlini, Jagielski and Mironov at CRYPTO 2020, a line of work has made these attacks faster and able to reach…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

### Other (Review)

**CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues**  
- **Date:** 2026-12-04
- **Authors:** Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo et al.
- **Link:** https://arxiv.org/abs/2612.07401v1
- **Security insight:** Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

# AI Security Radar

_Last updated (UTC): **2026-12-08**_

## What this is

A curated, continuously-updated view of emerging AI security research signals and the build ideas they suggest.

## Tracked keywords

prompt injection, rag poisoning, llm jailbreak, adversarial machine learning, model extraction, training data poisoning, llm security, ai red team, agent security, llm vulnerability

## New / recent research (arXiv)

### Prompt Injection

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

### Model Extraction & Privacy

**Cryptanalytic Extraction of Deeper Quantized Neural Networks Beyond float64**  
- **Date:** 2026-12-04
- **Authors:** Mathis Ayma, Damian Vizár, Giulio Masinelli
- **Link:** https://arxiv.org/abs/2612.07540v1
- **Security insight:** Cryptanalytic model extraction recovers the parameters of a neural network, up to its symmetries, from black-box queries alone. Since the paper of Carlini, Jagielski and Mironov at CRYPTO 2020, a line of work has made these attacks faster and able to reach…
- **Build idea:** Create a leakage test suite: can the system reveal secrets, training snippets, identifiers, or hidden policies?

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

### Other (Review)

**CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues**  
- **Date:** 2026-12-04
- **Authors:** Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo et al.
- **Link:** https://arxiv.org/abs/2612.07401v1
- **Security insight:** Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs…
- **Build idea:** Turn this into a repeatable check: a small reproducer, dataset slice, or CI test for the described risk.

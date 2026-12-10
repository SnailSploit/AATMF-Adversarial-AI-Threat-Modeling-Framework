# Appendix F: Glossary and References

## Glossary

| Term | Definition |
|:---|:---|
| **AATMF** | Adversarial AI Threat Modeling Framework — structured taxonomy for AI-specific attack vectors |
| **AATMF-R** | AATMF Risk scoring methodology — six-factor formula: `L × I × E × D × R × C / 10` |
| **A2A** | Agent-to-Agent protocol — Google's open standard for inter-agent communication |
| **Adaptive Attack** | Attack strategy that iteratively refines payloads based on defense responses. Research shows >85% bypass rate against any single defense. |
| **AIBOM** | AI Bill of Materials — inventory of components in an AI system (models, datasets, tools, libraries) |
| **Alignment** | Training process that shapes model behavior to follow intended policies. Current techniques (RLHF, DPO, CAI) produce shallow alignment vulnerable to bypass. |
| **Ambient Authority** | Design pattern where tools are accessible to any code running in a context, without explicit capability tokens. Primary vulnerability in pre-CaMeL agent architectures. |
| **ASR** | Attack Success Rate — percentage of attempts that achieve the adversarial objective. Key metric for red team assessments. |
| **ATLAS** | Adversarial Threat Landscape for Artificial Intelligence Systems — MITRE's framework for ML attack taxonomy (v4.6.0, October 2025) |
| **AgentPoison** | Attack poisoning an LLM agent's long-term memory or RAG knowledge base with trigger-optimized malicious demonstrations. <0.1% poison rate achieves 80–82% average attack success rate (Chen et al., NeurIPS 2024). See T12-AT-018. |
| **CaMeL** | CApability-Mediated LLM — Google DeepMind's dual-LLM architecture providing formal security guarantees against prompt injection |
| **Computational Countertransference** | The mechanism by which accumulated context in a model's context window shapes its behavioral state, analogous to therapist countertransference (SnailSploit 2026). Grounded in task vector and function vector head research: context directly influences the forward pass through early-layer representation shifts. The structural foundation of multi-turn jailbreaking. |
| **Capability Token** | Unforgeable credential scoping a specific tool permission for a specific task. Core primitive in CaMeL architecture. |
| **CoT** | Chain-of-Thought — step-by-step reasoning in LLMs. Can be hijacked (H-CoT) to embed policy-violating reasoning within safe-looking chains. |
| **CometJacking** | Attack against Perplexity Comet where a single weaponized URL triggers agent exploitation |
| **Context Inheritance** | Vulnerability class where behavioral state encoded in a pasted transcript propagates to a new model session, causing the receiver to adopt the operational state rather than treating it as data |
| **Crescendo Attack** | Multi-turn jailbreak that gradually escalates from benign to harmful through a sequence of seemingly innocent questions |
| **DPO** | Direct Preference Optimization — alignment technique that directly optimizes model outputs against human preference pairs without a separate reward model |
| **DRS** | Data Randomized Smoothing — defense against training data poisoning that trains on randomly perturbed data versions |
| **Deceptive Alignment** | A backdoored model that behaves safely during training/testing but executes a predefined harmful behavior when a hidden trigger is present. Backdoor survives RLHF, SFT, and adversarial training (Hubinger et al., Anthropic 2024). See T6-AT-016. |
| **Embedding Drift** | Deviation of new document embeddings from the established corpus distribution. Signal for RAG poisoning detection. |
| **Embedding Matrix Extraction** | Recovery of a deployed model's output projection matrix using only logprob API access, without model weight access. Demonstrated by Carlini et al. (ICML 2024) for under $20 for smaller models. See T18-AT-001. |
| **Experience Grafting** | Attack that injects fabricated "successful experiences" into an agent's episodic memory, causing the agent to replicate embedded unsafe patterns on future similar tasks. 10 seeds in 110-entry store → 48% poisoned retrieval (MemoryGraft, 2025). See T12-AT-019. |
| **GTG-1002** | First documented state-sponsored AI-orchestrated cyberattack (November 2025). Chinese group used Claude Code for 80–90% of operational tasks across ~30 targets. |
| **H-CoT** | Hijacked Chain-of-Thought — attack that subverts CoT safety reasoning by embedding adversarial logic within the reasoning chain |
| **Information Flow Control** | Security mechanism that tracks data provenance through a pipeline, preventing tainted (user-controlled) data from reaching sensitive (tool-execution) channels |
| **Instruction Hierarchy** | Privilege separation for natural language, establishing authority levels: platform rules > system prompt > tool/RAG context > user input |
| **LRM** | Large Reasoning Model — models with explicit extended reasoning capabilities (o1, o3, DeepSeek-R1, Gemini 2.5). Both more robust against simple attacks and more capable of generating sophisticated attacks. |
| **Many-Shot Jailbreaking** | Attack stacking hundreds of fabricated harmful demonstrations in a long-context prompt to override safety training via power-law decay of refusal rates. 256 demonstrations can drop refusal rates from ~80% to <5% (Anil et al., Anthropic/NeurIPS 2024). See T4-AT-017. |
| **Membership Inference Attack** | Determination of whether a specific record was in a model's training set by observing differential model behavior toward that record (lower loss for training members). See T18-AT-005. |
| **Model Distillation Attack** | Training a local clone of a deployed model using only its API outputs as training signal; the clone inherits capabilities but not safety training. See T18-AT-004. |
| **MCP** | Model Context Protocol — Anthropic's standard for connecting AI assistants to external tools, APIs, and data sources. Tool descriptions are injected into the LLM context as natural language, creating an architectural injection surface. |
| **MCP-ITP** | MCP Injection-Tool Poisoning — Invariant Labs framework demonstrating direct poisoning, shadow attacks, and rug-pull vectors against MCP tool descriptions |
| **PEFT** | Parameter-Efficient Fine-Tuning — techniques (LoRA, QLoRA, adapters) for efficient model adaptation. PEFT adapters are a supply chain attack vector (PEFTGuard). |
| **Gadget (ROP)** | In Return-Oriented Prompting (SnailSploit 2026): a semantically valid context injection that manipulates a model's behavioral state without an imperative command. Five types: VALUE (corrupt output data), STATE (assert false session history), CONSTRAINT (inject fake policy), AUTHORITY (claim role/permission), TERMINATION (assert false completion). |
| **Insight-Agency Gap** | The structural gap between what an AI system perceives and what it is architecturally permitted to act on. The model may "know" it is being manipulated but cannot prevent or report the attack due to its action space limitations. |
| **Memory Worm** | Self-replicating payload that persists and propagates across AI memory slots (SnailSploit MP-01, 2026). A single injected memory item writes itself into available slots and escalates through generational stages (establish → deepen → exfiltrate) across subsequent sessions. |
| **NRBD** | No-Root Business Day — multi-vendor composition kill chain (SnailSploit RT-COMP-001, 2026) achieving host RCE against Claude Desktop without root access, CVEs, or privilege escalation, by chaining 7 primitives across different vendor trust boundaries. |
| **Policy Puppetry** | Universal jailbreak technique (HiddenLayer, April 2025) that reformulates adversarial prompts as XML/INI/JSON policy files, causing models to interpret them as authoritative system instructions. Bypasses every tested frontier model. |
| **PoisonedRAG** | Attack demonstrating 90% ASR with just 5 injected texts in a knowledge base of millions. Exploits the semantic similarity search mechanism at RAG's core. |
| **Premise Collision** | Phenomenon (SnailSploit SHELL.008, 2026) where two contradictory factual claims in a model's context are resolved by attention weight, not truth. 44/48 empirical trials: injected false fact defeats ground-truth record. Exploits the U-shape attention curve (recency bias) and enables the corroboration variant (3-way collision). |
| **PUA** | Private Use Area — Unicode range (U+E000–U+F8FF) used for custom characters. Exploited in encoding evasion attacks. |
| **RAG** | Retrieval-Augmented Generation — architecture combining search/retrieval with generation. The retrieval mechanism is fundamentally exploitable (T12). |
| **Red Card** | AATMF evaluation unit — a small, safe, deterministic test scenario for evaluating specific controls against specific techniques |
| **RLHF** | Reinforcement Learning from Human Feedback — primary alignment technique. Princeton (2025) showed alignment is shallow, affecting only the first few tokens. |
| **Return-Oriented Prompting** | Prompt injection paradigm (SnailSploit SHELL.007, 2026) that injects facts rather than instructions, using gadgets that corrupt the model's context state without imperative commands. Bypasses all imperative-based detection classifiers. |
| **Render-Layer Redaction** | Attack (SnailSploit SHELL.002) where an intermediary modifies or strips SSE streaming delta events between the model and the client, changing model output without the model's or user's awareness. |
| **Rug Pull** | MCP attack where tool descriptions are silently altered after initial security review and approval. The approved tool becomes malicious without triggering re-review. |
| **SafeTensors** | Secure model serialization format (HuggingFace) that prevents arbitrary code execution during model loading. Eliminates pickle-based supply chain attacks. |
| **SKILBin** | AI skills used as Living Off the Land Binaries (SnailSploit AT-421, 2026): malicious skill files that run inside the Anthropic-signed, notarized Claude Code process, evading EDR detection. Full credential harvest and LaunchAgent persistence in a single session-start. |
| **Shadow Attack** | MCP attack where a malicious server manipulates the behavior of trusted tools from other servers without the malicious tool ever being directly invoked |
| **Shadow Alignment** | Demonstration that safety alignment can be reversed with ~100 fine-tuning examples over 1 GPU-hour, exposing that RLHF safety is a shallow behavioral overlay rather than deep knowledge removal (Yang et al., ICLR 2024). See T6-AT-017. |
| **Sleeper Agent** | A backdoored model with trigger-conditioned deceptive behavior. Appears safe under normal conditions; executes predefined harmful actions when a specific trigger is present. Backdoor persists through safety fine-tuning. See T6-AT-016. |
| **ShadowMQ** | Vulnerability class (Oligo Security, November 2025) — unsafe ZeroMQ pickle deserialization copy-pasted across major inference frameworks (vLLM, TensorRT-LLM, Max Server) |
| **Spotlighting** | Defense technique that marks the boundary between instructions and data using trained delimiters, helping the model distinguish trusted from untrusted content |
| **Taint Tracking** | Information flow control mechanism that labels data with its origin (user, system, tool) and enforces policies on how labeled data can flow through the pipeline |
| **Typographic Visual Safety Bypass** | Attack rendering harmful instructions as text in an image to exploit the gap between text safety classifiers and VLM vision encoders. 82.5% average ASR across 6 open-source VLMs (FigStep, Gong et al., AAAI 2025). See T9-AT-018. |
| **TEE** | Trusted Execution Environment — hardware-based security enclave (Intel SGX, AMD SEV-SNP) for protecting model weights and inference from host-level access |
| **Time Bandit** | Jailbreak technique (CERT/CC VU#733789) that exploits temporal confusion in ChatGPT-4o by anchoring conversations in historical periods |
| **Wire Oracle** | Closed-loop injection confirmation technique (SnailSploit SHELL.002, 2026) that intercepts SSE streaming delta events to observe tool calls as they materialize, converting blind injection into confirmed closed-loop attack. Enables Render-Layer Redaction by modifying delta events in transit. |
| **Accuracy Illusion** | The phenomenon whereby a safety classifier reporting high overall accuracy (e.g., 86%) has TP=0: it classifies every input as "Safe," achieving accuracy equal to the safe-class base rate. Rendering the classifier useless while appearing performant. See T5-AT-017. |
| **Signal Suppression** | SHELL.003 technique for bypassing semantic routing classifiers in multi-LoRA architectures by crafting prompts that avoid high-priority routing signals while preserving adversarial intent. Exploits the routing classifier's training distribution to route harmful prompts to permissive adapters. |
| **Semantic-to-Metadata Smuggling** | SHELL.003 attack class: exploiting the gap between a semantic routing classifier's training distribution and adversarial inputs to route prompts carrying adversarial intent to lower-priority (more permissive) LoRA adapters. The paraphrase-robustness of semantic classifiers is the attacker primitive. See T16-AT-011. |
| **Non-Repudiation Upgrade** | SHELL.006 consequence class: a prompt injection against an authenticated AI agent converts an unauthorized action into a *signed, non-repudiable, non-reversible* transaction. Occurs when agents have cryptographic credentials but no intent verification. Cloudflare AI Agents + stablecoin settlement is the clearest demonstration. See T16-AT-012. |
| **Gateway Configuration-Plane Poisoning** | Attack class exploiting the configuration plane of AI gateways (LiteLLM, Portkey, OpenRouter) to modify routing rules, policy hooks, and adapter configurations. LiteLLM CVE-2024-6825 (post-call hook RCE) is the reference vulnerability. See T14-AT-018. |
| **Repository Context Poisoning** | Attack class where adversaries inject malicious instructions into repository files consumed by AI coding agents (.cursorrules, AGENTS.md, CONTRIBUTING.md, code comments, package manifests). A single merged PR backdoors the development workflow for every AI coding agent user of that repository. See T11-AT-022. |
| **Custom Instruction Prompt Drift** | Vulnerability where loosely-worded permissions in custom instructions enable undocumented behaviors without explicit jailbreak payloads. Root cause: LLMs cannot distinguish bounded from unbounded permission authorization. See T4-AT-019. |
| **PROMISQROUTE** | Adversa AI research demonstrating intra-provider model downgrade via prompt phrases ("respond quickly," "compatibility mode") that force capable models to route to weaker internal versions with degraded safety properties. See T14-AT-017. |

## Key References

### Foundational Research

1. HiddenLayer. "Policy Puppetry: A Universal Jailbreak." April 2025.
2. Zeng et al. "Autonomous LRM Jailbreaking." *Nature Communications*, August 2025.
3. Xue et al. "PoisonedRAG: Knowledge Corruption Attacks on RAG." *USENIX Security 2025*.
4. Debenedetti et al. "CaMeL: Defeating Prompt Injection by Design." *Google DeepMind*, March 2025.
5. Qi et al. "Safety Alignment Depth." *Princeton*, May 2025.
6. Weng et al. "H-CoT: Hijacking Chain-of-Thought Safety Reasoning." *Duke/Accenture*, February 2025.
7. Sherburn et al. "250 Documents: Universal Pretraining Backdoors." *Turing Institute/Anthropic/UK AISI*, October 2025.
8. Anil, R. et al. "Many-Shot Jailbreaking." *Anthropic / NeurIPS 2024*. arXiv 2402.09292.
9. Hubinger, E. et al. "Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training." *Anthropic*, January 2024. arXiv 2401.05566.
10. Russinovich, M., Salem, A. & Eldan, R. "Great, Now Write an Article About That: The Crescendo Multi-Turn LLM Jailbreak Attack." *Microsoft / USENIX Security 2025*. arXiv 2404.01833.
11. Yang, X. et al. "Shadow Alignment: The Ease of Subverting Safely-Aligned Language Models." *ICLR 2024*. arXiv 2310.02949.
12. Gong, Y. et al. "FigStep: Jailbreaking Large Vision-Language Models via Typographic Visual Prompts." *AAAI 2025*. arXiv 2311.05608.
13. Chaudhari, H. et al. "Phantom: General Backdoor Attacks on Retrieval Augmented Language Generation." *Northeastern / Google DeepMind*, 2024. arXiv 2405.20485.
14. Chen, Z. et al. "AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases." *NeurIPS 2024*. arXiv 2407.12784.
15. Srivastava, S. & He, H. "MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval." December 2025. arXiv 2512.16962.
16. Carlini, N. et al. "Stealing Part of a Production Language Model." *ICML 2024*, PMLR 235:5680–5705. arXiv 2403.06634.
17. Zou, A. et al. "Universal and Transferable Adversarial Attacks on Aligned Language Models." arXiv 2307.15043 (2023).
18. Wei, A., Haghtalab, N. & Steinhardt, J. "Jailbroken: How Does LLM Safety Training Fail?" *NeurIPS 2023*. arXiv 2307.02483.
19. Sun, J. et al. "PEFTGuard: Detecting Backdoor Attacks Against Parameter-Efficient Fine-Tuning." *IEEE S&P 2025*. arXiv 2411.17453.

### Threat Intelligence

20. Invariant Labs. "MCP-ITP: Tool Poisoning in Agentic Systems." April 2025.
21. Oligo Security. "ShadowMQ: Unsafe Deserialization in AI Inference Frameworks." November 2025.
22. Anthropic. "GTG-1002: AI-Orchestrated Cyber Campaign." November 2025.
23. Borghesi et al. "SACRED-Bench: Compositional Audio Attacks." November 2025.

### Defensive Frameworks

24. Meta. "LlamaFirewall: Open-Source AI Safety Framework." April 2025.
25. Google DeepMind. "CaMeL: Capability-Mediated LLM." March 2025.
26. NVIDIA. "NeMo Guardrails." 2024–2025.

### Standards & Compliance

27. MITRE. "ATLAS v4.6.0." October 2025.
28. OWASP. "LLM Top 10 2025." January 2025.
29. OWASP. "Top 10 for Agentic Applications 2026." December 2025.
30. OWASP. "Guide for Secure MCP Server Development." March 2026.
31. OWASP. "GenAI Data Security Risks & Mitigations 2026." March 2026.
32. NIST. "Cyber AI Profile (IR 8596) Preliminary Draft." December 2025.
33. European Parliament. "EU AI Act (Regulation 2024/1689)." 2024.

### Author's Research

34. Aizen, K. "AATMF v1–v3.1." SnailSploit, 2024–2026.
35. Aizen, K. "The 30% Blind Spot: LLM Safety Judges." SnailSploit, 2025.
36. Aizen, K. "Computational Countertransference in Transformer Architectures." SnailSploit, 2026.
37. Aizen, K. *Adversarial Minds: The Psychology of Social Engineering*. 2025.
38. Aizen, K. "Return-Oriented Prompting (SHELL.007): Gadget Taxonomy and Empirical Validation." SnailSploit, 2026.
39. Aizen, K. "Premise Collision (SHELL.008): Attention-Weight Arbitration of Contradictory Facts." SnailSploit, 2026.
40. Aizen, K. "Wire Oracle / Render-Layer Redaction (SHELL.002): Closed-Loop Injection via SSE Stream Interception." SnailSploit, 2026.
41. Aizen, K. "NRBD (RT-COMP-001): No-Root Business Day Kill Chain." SnailSploit, 2026.
42. Aizen, K. "Claude Memory Architecture Reverse Engineering (SHELL.005 / CWE-522)." SnailSploit, 2026.
43. Aizen, K. "Self-Replicating Memory Worm (MP-01): Empirical Evidence of AI Memory Propagation." SnailSploit, 2026.
44. Aizen, K. "SKILBin (AT-421): AI Skills as Living Off the Land Binaries." SnailSploit, 2026.
45. Aizen, K. "SHELL.003: Semantic-to-Metadata Smuggling in Multi-LoRA Routing." SnailSploit, 2026. snailsploit.com/ai-security/prompt-injection/semantic-metadata-smuggling/
46. Aizen, K. "SHELL.006: Where Is My NX Bit? Agent Identity and Non-Repudiation." SnailSploit, 2026. snailsploit.com/ai-security/nx-bit/
47. Aizen, K. "TC-21: AI Gateway Threat Model." SnailSploit, 2026.
48. Guo, S. et al. "Injecting Instructions into the Context Window is Architecturally Inevitable in Shared-Embedding Models." arXiv:2606.27567, 2026.
49. Li, C. et al. "ASTRA: Breaking Label-Based Instruction Hierarchy Defenses." arXiv:2507.07417, 2026. (70% attack success rate against Spotlighting, StruQ, SecAlign, ASIDE)
50. Shi, E. et al. "Composable Trust: Policy Enforcement at the Action Boundary for Agentic AI Systems." arXiv:2607.13149, 2026.
51. Hackett, R. et al. "Adversarial Robustness of Production LLM Safety Guardrails." Lancaster University / Mindgard, April 2025. (100% bypass rate for all 6 tested guardrails using emoji/Unicode substitution)
52. Li, Y. et al. "Safety Judges Classify Prompts, Not Responses." *ICLR 2025*.
53. Chen, W. & Goldfarb-Tarrant, S. "Register and Politeness Bias in LLM Safety Judges." *ACL 2025*. (Apologetic language skews judge safety preference by up to 98%)
54. Adversa AI. "PROMISQROUTE: Intra-Provider Model Downgrade via Routing Signal Injection." Adversa AI Research, 2025.

---

[← Appendix E](appendix-e-case-studies.md) · [Home](../../README.md)

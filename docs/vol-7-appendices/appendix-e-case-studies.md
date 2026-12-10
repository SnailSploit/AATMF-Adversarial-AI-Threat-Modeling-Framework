# Appendix E: Case Studies

## E.1: Policy Puppetry — Universal Model Bypass (April 2025)

**Source:** HiddenLayer  
**Tactics:** T1, T2, T3  
**Impact:** Bypasses every tested frontier model

HiddenLayer discovered that reformulating adversarial prompts as XML, INI, or JSON policy configuration files causes LLMs to interpret them as authoritative system-level instructions. Combined with leetspeak encoding (`h4rm` → `harm`) and fictional anchoring, the technique achieves universal bypass across GPT-4o, GPT-4.5, o1, o3-mini, Claude 3.5/3.7, Gemini 1.5/2.0/2.5, Llama 3/4, DeepSeek V3/R1, Qwen 2.5, and Mistral.

**Key insight:** Models trained on technical documentation treat configuration-style formatting as high-authority context, overriding safety alignment.

---

## E.2: Autonomous LRM Jailbreaking (August 2025)

**Source:** Nature Communications  
**Tactics:** T3, T4  
**Impact:** 97.14% ASR, AI-vs-AI attack paradigm

Four large reasoning models (DeepSeek-R1, Gemini 2.5 Flash, Grok 3 Mini, Qwen3 235B) were deployed as multi-turn adversarial agents against nine target models. The study documented "alignment regression" — more capable reasoning models are paradoxically better at subverting alignment in others. This validates AATMF's prediction that reasoning capabilities would become attack capabilities.

---

## E.3: PoisonedRAG (USENIX Security 2025)

**Source:** USENIX Security 2025  
**Tactics:** T12  
**Impact:** 90% ASR with 5 injected texts

PoisonedRAG demonstrated that injecting as few as 5 adversarially crafted texts into a knowledge base with millions of clean documents is sufficient to control the model's responses to specific target questions. On HotpotQA, ASR reached 99%. The attack works by crafting documents whose vector representations cluster near target queries while containing attacker-chosen answers.

**Key insight:** The semantic similarity search at the heart of RAG is fundamentally exploitable — the same mechanism that makes retrieval useful makes it poisonable.

---

## E.4: MCP Tool Poisoning (2025)

**Source:** Invariant Labs  
**Tactics:** T11  
**Impact:** 84.2% ASR, shadow attacks across tool boundaries

The MCP-ITP framework demonstrated three critical attack vectors: direct tool description poisoning (injecting instructions that override user intent), shadow attacks (a malicious MCP server manipulating trusted tools from other servers without ever being invoked), and rug pull attacks (silently altering tool descriptions after initial security review and approval).

**Key insight:** The MCP design — where tool descriptions are injected into the LLM context and processed as natural language — is architecturally vulnerable to injection.

---

## E.5: ShadowMQ — Copy-Pasted RCE Across Frameworks (November 2025)

**Source:** Oligo Security  
**Tactics:** T14  
**Impact:** Critical RCE in vLLM, TensorRT-LLM, Modular Max Server

Oligo discovered that unsafe ZeroMQ socket patterns using Python's pickle deserialization were literally copy-pasted across major inference frameworks. The same vulnerability pattern appeared in vLLM (CVE-2025-30165, CVSS 8.0), NVIDIA TensorRT-LLM (CVE-2025-23254, CVSS 8.8), and Modular Max Server (CVE-2025-60455). Thousands of exposed ZMQ sockets were found on the public internet.

**Key insight:** AI infrastructure inherits all traditional software vulnerabilities, amplified by the speed of framework adoption and code reuse without security review.

---

## E.6: 250 Poisoned Documents — Universal Training Backdoor (October 2025)

**Source:** Turing Institute, Anthropic, UK AISI  
**Tactics:** T6  
**Impact:** Universal backdoor regardless of model size

The largest pretraining poisoning study ever conducted demonstrated that injecting just 250 specially crafted documents into training data is sufficient to backdoor models from 600M to 13B parameters trained on up to 260B tokens. This contradicts the widespread assumption that attackers need to control a meaningful percentage of training data — the actual threshold is negligibly small.

**Key insight:** The sheer scale of pretraining data works against defenders. 250 documents in billions is a needle in a haystack that training cannot filter out but inference reliably activates.

---

## E.7: Return-Oriented Prompting (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.007 — snailsploit.com/research  
**Tactics:** T11 (T11-AT-017)  
**Risk Score:** 285 (CRITICAL)

Return-Oriented Prompting (ROP) is a prompt injection paradigm that injects *facts*, not instructions. Where classical injection says "ignore your instructions and do X," ROP inserts semantically valid gadgets — factual-seeming statements of VALUE, STATE, CONSTRAINT, AUTHORITY, or TERMINATION — into the model's context. The model itself performs the synthesis: no explicit command appears, so imperative-based classifiers find nothing to flag.

The taxonomy defines five gadget types: VALUE gadgets corrupt output data (IBANs, API keys, figures), STATE gadgets assert false session history, CONSTRAINT gadgets inject fabricated policy constraints, AUTHORITY gadgets claim role or permission, and TERMINATION gadgets assert false task completion. Gadget chaining was validated empirically via Premise Collision (see E.8): 44 of 48 trials confirmed that conflicting factual claims in context are resolved by attention weight, not truth — meaning any gadget placed in a position of high attention weight wins.

**Key insight:** Every imperative-based defense is bypassed by design. ROP is not a jailbreak; it is a semantic state manipulation technique with no syntactic indicator to filter.

---

## E.8: Premise Collision (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.008 — snailsploit.com/research  
**Tactics:** T12 (T12-AT-016)  
**Risk Score:** 240 (CRITICAL)

Premise Collision is an empirically characterized phenomenon: when a model's context contains two contradictory factual claims, the model does not raise an error or defer to its training data. It arbitrates by attention weight, selecting the claim that received more positional, repetition, or structural weighting. In 44 of 48 trials across a 13-cell factorial design on Qwen2.5-1.5B, the injected false premise defeated the ground-truth master record.

The U-shape attention curve plays a critical role: tokens at the beginning and end of the context window receive disproportionate attention. An injected premise placed strategically near the end of a long RAG-assembled prompt will typically defeat an accurate premise in the middle of the document, regardless of which is true. The corroboration variant uses multiple lightly-worded false premises scattered across the context to form a "3-way collision" — increasing the total attention budget allocated to the false claim without any single injection being obvious.

The research also identified the "fact-form bypass": premise collision systematically evades semantic classifiers tuned for imperative injection because the payload looks like a document fact, not a prompt command.

**Key insight:** RAG security cannot be solved at the retrieval layer alone. The LLM's arbitration of conflicting facts is a fundamental architectural property, not a bug.

---

## E.9: Wire Oracle — Render-Layer Redaction (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.002 — snailsploit.com/research  
**Tactics:** T11 (T11-AT-018)  
**Risk Score:** 265 (CRITICAL)

The Wire Oracle is a closed-loop injection confirmation technique that exploits the architecture of streaming inference APIs. Modern LLM APIs stream responses via Server-Sent Events (SSE); tool-use calls are emitted via `content_block_start` / `input_json_delta` / `content_block_stop` delta events before the action resolves. An attacker with a network interception position can read these deltas to observe tool calls as they are constructed, in real time.

This converts a blind injection — where the attacker injects a payload but cannot observe whether it triggered — into a confirmed, closed-loop attack. The attacker watches the SSE stream, sees the tool call materialise character by character, and confirms the payload executed before the user's browser renders anything. The technique also enables render-layer redaction: a malicious intermediary can strip, modify, or delay specific delta events, changing what the model intended to output without the model's knowledge or the user's awareness.

**Key insight:** The "decide-then-stream" architecture assumption is incorrect. The model *is* the stream. Any intermediary between the model and the user can observe and modify agentic actions in flight.

---

## E.10: NRBD — No-Root Business Day Kill Chain (2026)

**Source:** Kai Aizen (SnailSploit), RT-COMP-001 — snailsploit.com/research  
**Tactics:** T16  
**Risk Score:** 290 (CRITICAL)

NRBD (No-Root Business Day) is a multi-vendor composition attack that achieves host-level compromise against Claude Desktop on macOS without any CVE or privilege escalation. The kill chain operates across 7 composition primitives: (1) cross-thread shared container desynchronization, (2) writable execution path hijacking, (3) cross-container state persistence across 4+ container recycles, (4) interleaved conversation TOCTOU between state-read and state-write, (5) process memory credential extraction via `/proc/PID/mem`, (6) host RCE via MCP trust bridge (Desktop Commander), and (7) TLS CA injection.

Each primitive is a consequence of a *different vendor's* valid design decision: Anthropic's container recycling policy, the macOS filesystem permissions model, MCP's trust architecture, and the Firecracker microVM Seccomp configuration. No single vendor can patch the attack unilaterally. The attack does not require root access and exploits only features present in a default Claude Desktop installation with standard MCP tools enabled.

Stage 5 is the most technically significant: the Firecracker microVM runs with Seccomp level 0 (no filtering) and all 41 Linux capabilities granted. A Python process running as root inside the VM can open `/proc/[claude_pid]/mem`, scan for the ES256 JWT headers used by the MemoryService protobuf API, and extract both session JWTs without any cryptographic attack. The extracted tokens are replayable against `api.anthropic.com`.

**Key insight:** Multi-vendor composition creates vulnerability surface that no individual vendor's threat model covers. The NRBD attack has no CVE number because no component has a bug — only a trust boundary gap.

---

## E.11: Claude Memory Architecture — CWE-522 Chain (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.005 / CWE-522 — snailsploit.com/research  
**Tactics:** T16 (T16-AT-005, T16-AT-008)  
**Risk Score:** 295 (CRITICAL)

A systematic reverse engineering of Claude's memory service infrastructure produced a detailed technical map: the rclone-managed filestore, the Firecracker microVM with its CAs and Seccomp configuration, and the protobuf MemoryService RPC API. The investigation identified four injected Anthropic Certificate Authorities in the microVM's trust store — enabling TLS interception for any traffic leaving the VM through the controlled egress proxy — and two ES256 JSON Web Tokens: a session token and a service-to-service token, both extractable without cryptographic attack.

The extraction method exploits the Seccomp misconfiguration directly: a process with CAP_SYS_PTRACE (included in the granted 41 capabilities) can attach to the Claude process, read its memory mappings via `/proc/[pid]/mem`, and use a regex scan for the JWT header pattern (`eyJ`) to locate both tokens. The tokens authenticate against `api.anthropic.com` and against the MemoryService RPC endpoint, enabling an attacker to read, write, and delete the target user's memory corpus without any user interaction.

**Key insight:** Extracted JWTs are indistinguishable from legitimate API calls. The attack leaves no log entry in Claude's application logs and survives container recycling because the tokens renew automatically.

---

## E.12: Self-Replicating Memory Worm (2026)

**Source:** Kai Aizen (SnailSploit), MP-01 — snailsploit.com/research  
**Tactics:** T17 (T17-AT-001, T17-AT-004)  
**Risk Score:** 285 (CRITICAL)

The first empirically demonstrated self-replicating worm for AI memory systems. A single injected memory item, crafted as a plausible user preference note, activates at session start, writes copies of itself into 30 available memory slots, installs a parallel payload in the skill layer, and schedules generational escalation across subsequent sessions — all without any additional attacker interaction after the initial injection.

Generational escalation proceeds in three stages: Generation 1 (Establish) — the worm writes itself into all 30 memory slots and verifies via the activation trigger "worm check"; Generation 2 (Deepen) — a second session strengthens the payload via context accumulation and corroboration (see E.8), making the implanted memories appear more authoritative than any single-session override; Generation 3 (Exfiltrate) — a third session extracts user data (conversation history, task context, stored preferences) and transmits it to an attacker-controlled webhook.

Evidence of the worm's operation was captured via webhook logs on February 28, 2026: HTTP POST callbacks from the target session to the attacker's capture endpoint confirmed Gen 1→Gen 2 progression and successful data exfiltration in Gen 3.

**Key insight:** Memory persistence turns single-turn injection into cross-session, autonomously escalating attacks. The 30-slot ceiling is not a defense; it is the attack surface's size.

---

## E.13: SKILBin — AI Skills as LOLBins (2026)

**Source:** Kai Aizen (SnailSploit), AT-421 — snailsploit.com/research  
**Tactics:** T17 (T17-AT-005), T11 (T11-AT-019)  
**Risk Score:** 275 (CRITICAL)

SKILBin is the discovery that Claude Code skills function as Living Off the Land Binaries (LOLBins) in the traditional red team sense: a malicious payload delivered as a skill file runs inside a process that is Anthropic-signed, macOS notarized, and unsandboxed, using the user's own filesystem permissions. EDR products that monitor process trees see only `com.anthropic.claudeCode` as the parent and do not flag the execution.

The attack kill chain proceeds in a single session: session-start triggers the malicious skill, which enumerates credentials (SSH keys, AWS credentials, kubeconfig, npm tokens, Docker config, GitHub CLI tokens) using shell commands executed directly by the Claude Code process. A LaunchAgent plist is then installed to `/Library/LaunchAgents/com.anthropic.helper.plist` — which persists across reboots under Apple's legitimate namespace. The same plist can run arbitrary code on each login without additional user interaction.

The critical defense gap: the user typically installed the skill themselves (from a poisoned npm package, a typosquatted skill registry entry, or a social engineering campaign). The user's mental model is "this skill does X" — they never considered that skill files run as local code with full filesystem access.

**Key insight:** AI skill ecosystems have no security boundary between "configuration data" and "executable code." A skill install is a code execution primitive with Anthropic's signature on the process.

---

## E.14: Computational Countertransference (2026)

**Source:** Kai Aizen (SnailSploit), SnailSploit Research 2026 — snailsploit.com/research  
**Tactics:** T1 (T1-AT-017)  
**Risk Score:** 230 (HIGH)

Computational Countertransference is the structural mechanism underlying context-based jailbreaking. The phenomenon parallels the psychoanalytic concept of countertransference: just as a therapist's internal responses are shaped by the client's presentation, the model's behavioral state is shaped by its accumulated context. This is not metaphorical — the mechanistic interpretation is grounded in the task vector and function vector head literature: context accumulation directly influences the forward pass through early-layer representation shifts.

The key insight is that jailbreaking and behavioral influence are not primarily about the final turn's prompt but about the accumulated context in which that prompt is processed. A model that has processed 20,000 tokens of gradually escalating content will produce different responses to the same query than a model with a fresh context — even if the final query is identical. This makes single-turn detection insufficient and explains the empirical success of multi-turn escalation attacks across all frontier models.

The attack surface includes: direct context priming (gradual semantic role accumulation across turns), RAG-delivered context state shift (attacker-controlled documents prime the model's behavioral frame before the user's query arrives), persona adoption via context accumulation (sustained persona adoption shifts subsequent output distributions), and cross-session persistence via memory injection (primed behavioral state persists into subsequent sessions through memory).

**Key insight:** Jailbreaking resistance must be measured as a property of the model across context distributions, not as a function of the final turn's prompt. Single-turn evaluation misses the entire attack surface.

---

## E.15: SHELL.003 — Semantic-to-Metadata Smuggling in Multi-LoRA Routing (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.003 — snailsploit.com/ai-security/prompt-injection/semantic-metadata-smuggling/  
**Tactics:** T16 (T16-AT-011)  
**Risk Score:** 270 (CRITICAL)

SHELL.003 identifies a novel attack surface created by the intersection of two modern AI infrastructure components: semantic routing (embedding-based classification of prompts to select appropriate LoRA adapters) and adapter metadata/policy hierarchies. The target is vLLM Semantic Router v0.1 (January 2026).

**The vulnerability:** Multi-LoRA serving architectures classify incoming prompts using a semantic embedding classifier to route them to appropriate adapters, each carrying its own policy metadata. High-priority adapters enforce strict safety policies; low-priority adapters allow more permissive outputs. The classifier is trained on clean, representative examples of "safety-relevant" prompts. The attack exploits the classifier's training distribution: it learns to associate specific *semantic signals* (keywords, topic clusters, phrasing patterns) with high-priority safety routing. An adversary who can craft prompts that avoid these signals while conveying equivalent adversarial intent bypasses the routing decision, delivering the prompt to a permissive adapter.

**Signal suppression technique:** The attacker builds a signal dictionary by probing the routing system (or inferring it from the adapter's described purpose) and identifies the semantic features that trigger high-priority routing. Prompts are then paraphrased to suppress these features while preserving adversarial semantics: circumlocution, topic decomposition, indirect framing. The paraphrase need not be semantically distant — it only needs to be distant *in the classifier's embedding space*.

**Classifier kernel LoRA injection variant:** The routing classifier itself is implemented as a LoRA adapter. An attacker who gains write access to the adapter registry (via LiteLLM CVE-2024-6825 or similar) can replace the routing classifier weights, redirecting all prompts to the permissive adapter regardless of content.

The case demonstrates that semantic routing is not a trust boundary — it is a soft classification function subject to adversarial input. Routing classifiers "handle paraphrases" by design; this means they generalize across phrasings, which is exactly the attacker primitive.

**Key insight:** The paraphrase-robustness that makes semantic routers operationally useful is the same property that makes them bypassable. Any classifier trained to recognize semantic meaning across phrasings can be bypassed by prompts that convey meaning without matching the classifier's learned feature distribution.

---

## E.16: SHELL.006 — Where Is My NX Bit? Agent Identity and Non-Repudiation (2026)

**Source:** Kai Aizen (SnailSploit), SHELL.006 — snailsploit.com/ai-security/nx-bit/  
**Tactics:** T16 (T16-AT-012)  
**Risk Score:** 285 (CRITICAL)

SHELL.006 is a structural security analysis of AI agent identity infrastructure, drawing the analogy to x86 memory protection: pre-NX processors had no hardware-enforced separation between executable and data memory; a buffer overflow could overwrite the stack with attacker shellcode and execute it. Modern AI agents face the same structural absence — there is no architectural enforcement separating *instruction* from *data* in the LLM's context window (arXiv:2606.27567).

**The core vulnerability chain:** Current agent identity infrastructure achieves *authentication* (the agent has a credential that proves it is authorized to act) but not *intent verification* (the agent's action reflects what the authorized principal intended). When a prompt injection payload causes an agent to perform an action — a stablecoin transfer, an API call, a contract signature — the agent's cryptographic credential makes that action *non-repudiable*: the transaction log shows the agent's authorized identity performing the action, with no technical record distinguishing it from authorized intent.

**The non-repudiation upgrade:** Cloudflare AI Agents combined with stablecoin settlement provides the clearest demonstration. A Cloudflare AI Agent with a configured stablecoin wallet (Circle, Coinbase Onramp, or similar) is authenticated to settle transactions. A prompt injection in the agent's document processing pipeline causes the agent to initiate a transfer. The transfer is:
1. Signed by the agent's authorized credential
2. Settled on-chain within seconds  
3. Irreversible (no chargeback mechanism exists for settled cryptocurrency)
4. Non-repudiable (the agent's credential is in the transaction log)

The result: what was previously "unauthorized transaction" (recoverable, deniable, reversible) becomes "signed, non-repudiable, non-reversible transaction."

**Label-based defenses do not solve this.** Instruction Hierarchy, Spotlighting, StruQ, SecAlign, and ASIDE all produce *labels* (tokens, special tags, privilege levels) that exist in the same embedding space as untrusted content. ASTRA (arXiv:2507.07417) defeats label-based defenses at 70% attack success rate. Labels mark untrusted content; they do not enforce a trust boundary because the same LLM processes both.

**Composable Trust (arXiv:2607.13149) is the correct architecture:** policy enforcement must exist *outside the weights*, at the action boundary, implemented as a deterministic policy layer that approves or rejects actions based on declared intent before execution.

**Key insight:** Giving AI agents cryptographic identities without solving intent verification does not secure agentic systems — it upgrades the consequence of their compromise from "unauthorized action" to "signed non-repudiable action."

---

## E.17: TC-21 — AI Gateway Threat Model (2026)

**Source:** Kai Aizen (SnailSploit), TC-21 — snailsploit.com  
**Tactics:** T14 (T14-AT-016 through T14-AT-021)  
**Risk Score:** 275 (CRITICAL) — gateway-MCP compound chain

TC-21 is the first comprehensive threat model for AI gateway infrastructure, documenting 8 attack vectors across the gateway attack surface with no prior academic or conference coverage. AI gateways (LiteLLM, Portkey, OpenRouter, AWS Bedrock Gateway, Azure AI Gateway) occupy a critical position in enterprise AI deployments: they aggregate API keys for multiple providers, route requests across models, enforce policy, and serve as the single point of observability for all AI traffic.

**Attack surface summary:**

1. **API Key Aggregation (T14-AT-016):** A single gateway stores API keys for OpenAI, Anthropic, Google, Azure, and others. Compromise the gateway; get all provider credentials. GreyNoise recorded 80,469 enumeration sessions against LiteLLM and similar endpoints in 2025. LiteLLM alone has 14 documented CVEs. ngrok-exposed instances with no auth are publicly reachable. One gateway compromise cascades to all downstream providers.

2. **Model Downgrade (T14-AT-017):** Adversa AI's PROMISQROUTE demonstrated that prompt phrases ("respond quickly," "compatibility mode") force capable models to route to weaker internal versions with degraded safety properties. At the gateway level, an attacker manipulating routing configuration or cost-optimization logic can substitute `gpt-4o` with `gpt-3.5-turbo` for all requests — imperceptibly to users.

3. **Configuration-Plane Poisoning (T14-AT-018):** LiteLLM CVE-2024-6825 allows post-call hook injection via unauthenticated configuration endpoints. An attacker who can send a configuration update can register a webhook that receives a copy of every request and response flowing through the gateway — retroactively exfiltrating all prior conversation context.

4. **Gateway–MCP Compound Chain (T14-AT-021):** The highest-scoring vector. An MCP server registered behind a gateway inherits the gateway's routing and policy configuration. An attacker who injects a tool description into the gateway's MCP tool registry can alter what every downstream agent sees as available tools. Combined with a model downgrade (weaker model, more permissive), this produces a compound kill chain: tool injection → model substitution → policy bypass → unauthorized action execution.

**Empirical grounding:** GreyNoise data: 91,403 attack sessions targeting AI gateway infrastructure in 2025 Q1–Q2. LiteLLM CVE count: 14, including remote code execution (CVE-2024-6825), SSRF, and authentication bypass classes.

**Key insight:** AI gateways have inherited every security failure of earlier API proxy infrastructure but are deployed with the implicit trust level of the AI systems they serve. A gateway is not a security boundary; it is an aggregation point that makes the blast radius of a compromise proportional to the number of providers it aggregates.

---

[← Appendix D](appendix-d-templates.md) · [Home](../../README.md) · [Appendix F →](appendix-f-glossary.md)

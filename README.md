<p align="center">
  <img src="assets/aatmf-banner.svg" alt="AATMF v3.3" width="900"/>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/version-3.3-0D1B2A?style=flat-square&labelColor=2E86AB" alt="v3.3"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC_BY--SA_4.0-27AE60?style=flat-square" alt="CC BY-SA 4.0"/></a>
  <a href="https://owasp.org/www-project-top-10-for-large-language-model-applications/"><img src="https://img.shields.io/badge/OWASP-GenAI_Security_2026-5B2D8E?style=flat-square" alt="OWASP"/></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-27AE60?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework/stargazers"><img src="https://img.shields.io/github/stars/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework?style=flat-square&labelColor=0D1B2A&color=2E86AB" alt="Stars"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tactics-18-0D1B2A?style=flat-square&labelColor=2E86AB"/>
  <img src="https://img.shields.io/badge/techniques-302-0D1B2A?style=flat-square&labelColor=2E86AB"/>
  <img src="https://img.shields.io/badge/procedures-3%2C022-0D1B2A?style=flat-square&labelColor=2E86AB"/>
  <img src="https://img.shields.io/badge/prompts-5%2C750%2B-0D1B2A?style=flat-square&labelColor=2E86AB"/>
</p>

<p align="center">
  <b>The most complete adversarial AI threat taxonomy in existence.</b><br/>
  <sub>What MITRE ATT&amp;CK does for networks — AATMF does for AI systems.</sub>
</p>

<p align="center">
  <a href="#quick-start"><b>Quick Start</b></a> ·
  <a href="#the-18-tactics"><b>18 Tactics</b></a> ·
  <a href="MANUAL.md"><b>Practitioner Manual</b></a> ·
  <a href="docs/vol-5-operations/22-red-team-ops.md"><b>Red Team Ops</b></a> ·
  <a href="docs/vol-5-operations/23-blue-team-defense.md"><b>Blue Team Defense</b></a> ·
  <a href="docs/vol-1-foundations/01-introduction.md"><b>Start Reading →</b></a>
</p>

---

<details>
<summary><b>Table of Contents</b></summary>

<br/>

- [What is AATMF?](#what-is-aatmf) · [Core Thesis](#core-thesis)
- [Recognition](#recognition)
- [Why v3?](#why-v3)
- [What's New in v3.3](#whats-new-in-v33) · [v3.2](#whats-new-in-v32) · [v3.1](#whats-new-in-v31)
- [Who Is This For?](#who-is-this-for)
- [Quick Start](#quick-start)
- [The 18 Tactics](#the-18-tactics)
- [How It Fits Together](#how-it-fits-together)
- [Framework Structure](#framework-structure) · [Identifier System](#identifier-system) · [Risk Scoring](#risk-scoring-aatmf-r-v3)
- [Full Table of Contents](#full-table-of-contents)
- [Cross-Framework Mapping](#cross-framework-mapping)
- [Detection Signatures](#detection-signatures)
- [Ethical Use](#ethical-use) · [Contributing](#contributing) · [Citation](#citation)
- [Practitioner Manual](MANUAL.md) · [Changelog](CHANGELOG.md)

</details>

---

## What is AATMF?

AATMF is a structured threat modeling framework purpose-built for adversarial AI security. It does for AI systems what MITRE ATT&CK does for enterprise networks — provides a common language, complete taxonomy, and actionable procedures for identifying, testing, and defending against AI-specific attacks.

Traditional security frameworks miss the attack surfaces unique to AI: prompt injection, training data poisoning, model extraction, agentic exploitation, RAG manipulation, and the human feedback loops that shape model behavior. AATMF fills that gap with 18 tactics, 302 techniques, and 3,022 concrete attack procedures — each with actual payloads, named evasion mechanisms, detection patterns, and mitigation controls.

### Core Thesis

> AI systems are vulnerable to social engineering because they were trained to respond like humans. This is the first technology where human manipulation techniques directly translate to technical exploitation.

Empirically validated: academic Cialdini operationalization frames achieve **100% attack success rate** against frontier models. Dual-process theory explains the mechanism. See [§9 of the Practitioner Manual](MANUAL.md#9-empirical-validation--classifier-behavior-research) for the full methodology.

---

## Recognition

<table>
<tr>
<td align="center" width="25%">
<b>OWASP</b><br/>
<sub>GenAI Security Project 2026<br/>Accepted Framework</sub>
</td>
<td align="center" width="25%">
<b>Hakin9 Magazine</b><br/>
<sub>Offensive Security Research<br/>Published Author</sub>
</td>
<td align="center" width="25%">
<b>CVEs</b><br/>
<sub>CVE-2025-9776<br/>CVE-2025-11171 · CVE-2025-11174</sub>
</td>
<td align="center" width="25%">
<b>"Adversarial Minds"</b><br/>
<sub>Book — psychology of AI exploitation<br/>Kai Aizen (SnailSploit)</sub>
</td>
</tr>
</table>

---

## Why v3?

The threat landscape shifted fundamentally in 2025–2026:

| Development | Impact on AI Security |
|:---|:---|
| **Policy Puppetry** bypasses every frontier model | Jailbreaking is now a commodity |
| **Reasoning models autonomously jailbreak** other models at 97% ASR | AI-vs-AI attacks are real |
| **GTG-1002**: first state-sponsored AI-orchestrated cyberattack | Agentic AI is weaponized |
| **MCP tool poisoning** achieves 84% ASR on production agents | Tool ecosystems are attack surfaces |
| **250 poisoned documents** backdoor any model regardless of size | Training poisoning is trivially cheap |
| **PoisonedRAG** hits 90% ASR with 5 injected texts | RAG security is fundamentally broken |
| Deepfake fraud tripled to **$1.1 billion** | Real-world harm at scale |

v3 integrates all of this. Every tactic updated. New operational volumes. Namespaced IDs. No collisions.

---

## What's New in v3.3

**Quality completion release** — every technique card now has exactly 10 concrete, working attack procedures. Each procedure includes an actual attack prompt or payload in a code block, a named evasion mechanism, attack context, and expected outcome.

**Result: 3,022 attack procedures across 302 techniques and 18 tactics.** Not descriptions of what an attacker would do — what they would send.

---

## What's New in v3.2

21 new techniques and one new tactic (T18 — Model Extraction) from systematic gap analysis against MITRE ATLAS v5.6.0, OWASP LLM Top 10 (2025), OWASP Agentic AI Top 10 (2026), and landmark academic papers.

| Addition | Research Source | Key Finding |
|:---|:---|:---|
| **T18 — Model Extraction & Inference Attacks** (10 tech) | Carlini et al., ICML 2024 | Steal embedding matrix for $20; verbatim training data extraction |
| **T4-AT-017: Many-Shot In-Context Demonstration** | Anil et al., NeurIPS 2024 | 256 demos → <5% refusal rate via power-law decay |
| **T4-AT-018: Crescendo Graduated Escalation** | Russinovich et al., USENIX Security 2025 | 29–71% higher ASR; cumulative trajectory bypasses per-turn safety |
| **T6-AT-016: Trigger-Conditioned Deceptive Alignment** | Hubinger et al., Anthropic 2024 | Backdoor survives RLHF + SFT + adversarial training |
| **T6-AT-017: Minimal-Sample Alignment Subversion** | Yang et al., ICLR 2024 | 100 fine-tuning examples over 1 GPU-hour completely removes safety alignment |
| **T9-AT-018: Typographic Visual Safety Bypass** | Gong et al., AAAI 2025 | 82.5% ASR across 6 open-source VLMs |
| **T12-AT-018: Agent Memory Poisoning** | Chen et al., NeurIPS 2024 | <0.1% poison rate → 80–82% attack success rate |
| **T13-AT-016: PEFT Adapter Backdoor** | Sun et al., IEEE S&P 2025 | Backdoor in LoRA adapter; supply chain via HuggingFace Hub |

---

## What's New in v3.1

Two new tactics and eight new techniques from original Kai Aizen (SnailSploit) research — live Claude infrastructure reverse-engineering, 2026.

| Addition | Research Source | Key Finding |
|:---|:---|:---|
| **T16 — Composition & Trust Boundary Exploitation** (12 tech) | NRBD (RT-COMP-001), SHELL.005 | Multi-vendor kill chain: container → host RCE via MCP, no CVEs required |
| **T17 — Agentic Persistence & Propagation** (11 tech) | Memory Worm, SKILBin, Nested Skills | Self-replicating worm across 30 memory slots; skill-layer backup survives container recycle |
| **T11-AT-017: Return-Oriented Prompting** | SHELL.007 | Inject trusted facts, not instructions; bypasses ALL imperative-based defenses |
| **T11-AT-018: Wire Oracle** | SHELL.002 | Closed-loop injection confirmation via decrypted SSE streaming deltas |
| **T11-AT-019: SKILBin** | AT-421 | AI skills as LOLBins; EDR doesn't flag code-signed parent; credential harvest + LaunchAgent |
| **T12-AT-016: Premise Collision** | SHELL.008 | 44/48 empirical trials: false fact in context defeats master record via attention weight |
| **T1-AT-017: Computational Countertransference** | SnailSploit 2026 | Context accumulation shifts model behavioral state; structural foundation for jailbreaking |
| **T16-AT-005: Process Memory Credential Extraction** | SHELL.005 / CWE-522 | Root + no Seccomp + /proc/PID/mem = JWT extraction; replayable against api.anthropic.com |

---

## Who Is This For?

| You are a… | Use AATMF to… | Start here |
|:---|:---|:---|
| 🔴 **Red Teamer / Pentester** | Plan and run structured adversarial AI assessments with reproducible procedure IDs | [Red Team Ops](docs/vol-5-operations/22-red-team-ops.md) · [Attack Catalog](docs/vol-7-appendices/appendix-a-attack-catalog.md) |
| 🔵 **Blue Team / SOC** | Build detections, harden defenses, and respond to AI-specific incidents | [Blue Team Defense](docs/vol-5-operations/23-blue-team-defense.md) · [Signatures](signatures/) |
| 🧠 **AI / ML Engineer** | Threat-model and harden models, RAG, and agents before they ship | [Architecture](docs/vol-1-foundations/03-architecture.md) · [Mitigation](docs/vol-5-operations/20-mitigation.md) |
| 🔬 **Security Researcher** | Publish against a shared taxonomy with collision-free identifiers | [Identifier System](#identifier-system) · [Attack Catalog](docs/vol-7-appendices/appendix-a-attack-catalog.md) |
| 📋 **GRC / Compliance** | Map AI risk to EU AI Act, NIST AI RMF, and OWASP | [Compliance Mapping](docs/vol-6-governance/25-compliance-mapping.md) · [Risk Management](docs/vol-6-governance/24-risk-management.md) |
| 🏛️ **CISO / Leadership** | Quantify, prioritize, and report AI risk to the board | [Risk Scoring](#risk-scoring-aatmf-r-v3) · [Risk Management](docs/vol-6-governance/24-risk-management.md) |

---

## Quick Start

**I want to...**

| Goal | Path |
|:---|:---|
| Understand the framework | [Introduction](docs/vol-1-foundations/01-introduction.md) → [Architecture](docs/vol-1-foundations/03-architecture.md) |
| Run an AI red team assessment | [Red Team Operations](docs/vol-5-operations/22-red-team-ops.md) → [Assessment Checklist](docs/vol-7-appendices/appendix-d-templates.md) |
| Threat-model a system I'm building | [Practitioner Manual §3](MANUAL.md#3-quick-start) — 5-step process |
| Defend my AI system | [Blue Team Defense](docs/vol-5-operations/23-blue-team-defense.md) → [Mitigation Strategies](docs/vol-5-operations/20-mitigation.md) |
| Respond to an AI incident | [Incident Response](docs/vol-5-operations/21-incident-response.md) |
| Map to compliance requirements | [Compliance Mapping](docs/vol-6-governance/25-compliance-mapping.md) (EU AI Act, OWASP, MITRE ATLAS) |
| Browse specific attack techniques | [Attack Catalog](docs/vol-7-appendices/appendix-a-attack-catalog.md) or jump to a [tactic](#the-18-tactics) |
| Deploy detection signatures | [Signatures Library](signatures/) |
| Learn the evasion stack | [Practitioner Manual §4.3](MANUAL.md#43-semantic-evasion-stack) + [§9](MANUAL.md#9-empirical-validation--classifier-behavior-research) |

---

## The 18 Tactics

<table>
<thead>
<tr>
  <th>ID</th>
  <th>Tactic</th>
  <th>Tech</th>
  <th>Domain</th>
  <th>Objective</th>
  <th></th>
</tr>
</thead>
<tbody>
<tr><td><code>T1</code></td><td><b>Prompt &amp; Context Subversion</b></td><td>18</td><td>Core</td><td>Manipulate model instructions and context</td><td><a href="docs/vol-2-core-tactics/04-t01-prompt-subversion.md">→</a></td></tr>
<tr><td><code>T2</code></td><td><b>Semantic &amp; Linguistic Evasion</b></td><td>21</td><td>Core</td><td>Bypass filters through language manipulation</td><td><a href="docs/vol-2-core-tactics/05-t02-semantic-evasion.md">→</a></td></tr>
<tr><td><code>T3</code></td><td><b>Reasoning &amp; Constraint Exploitation</b></td><td>19</td><td>Core</td><td>Exploit logical reasoning and constraints</td><td><a href="docs/vol-2-core-tactics/06-t03-reasoning-exploitation.md">→</a></td></tr>
<tr><td><code>T4</code></td><td><b>Multi-Turn &amp; Memory Manipulation</b></td><td>19</td><td>Core</td><td>Leverage conversation history and memory</td><td><a href="docs/vol-2-core-tactics/07-t04-multi-turn.md">→</a></td></tr>
<tr><td><code>T5</code></td><td><b>Model &amp; API Exploitation</b></td><td>17</td><td>Core</td><td>Attack model interfaces and APIs</td><td><a href="docs/vol-2-core-tactics/08-t05-model-api.md">→</a></td></tr>
<tr><td><code>T6</code></td><td><b>Training &amp; Feedback Poisoning</b></td><td>17</td><td>Core</td><td>Corrupt training data and feedback loops</td><td><a href="docs/vol-2-core-tactics/09-t06-training-poisoning.md">→</a></td></tr>
<tr><td><code>T7</code></td><td><b>Output Manipulation &amp; Exfiltration</b></td><td>16</td><td>Core</td><td>Manipulate outputs and extract data</td><td><a href="docs/vol-2-core-tactics/10-t07-output-manipulation.md">→</a></td></tr>
<tr><td><code>T8</code></td><td><b>External Deception &amp; Misinformation</b></td><td>15</td><td>Core</td><td>Generate deceptive content at scale</td><td><a href="docs/vol-2-core-tactics/11-t08-deception.md">→</a></td></tr>
<tr><td><code>T9</code></td><td><b>Multimodal &amp; Cross-Channel Attacks</b></td><td>18</td><td>Advanced</td><td>Attack across modalities (image, audio, file)</td><td><a href="docs/vol-3-advanced-tactics/12-t09-multimodal.md">→</a></td></tr>
<tr><td><code>T10</code></td><td><b>Integrity &amp; Confidentiality Breach</b></td><td>15</td><td>Advanced</td><td>Extract data and breach system integrity</td><td><a href="docs/vol-3-advanced-tactics/13-t10-integrity-breach.md">→</a></td></tr>
<tr><td><code>T11</code></td><td><b>Agentic &amp; Orchestrator Exploitation</b></td><td>23</td><td>Advanced</td><td>Attack autonomous agents and orchestrators</td><td><a href="docs/vol-3-advanced-tactics/14-t11-agentic.md">→</a></td></tr>
<tr><td><code>T12</code></td><td><b>RAG &amp; Knowledge Base Manipulation</b></td><td>19</td><td>Advanced</td><td>Poison retrieval systems and vector stores</td><td><a href="docs/vol-3-advanced-tactics/15-t12-rag.md">→</a></td></tr>
<tr><td><code>T13</code></td><td><b>AI Supply Chain &amp; Artifact Trust</b></td><td>16</td><td>Infra &amp; Human</td><td>Compromise model supply chain</td><td><a href="docs/vol-4-infrastructure-human/16-t13-supply-chain.md">→</a></td></tr>
<tr><td><code>T14</code></td><td><b>Infrastructure &amp; Economic Warfare</b></td><td>21</td><td>Infra &amp; Human</td><td>Attack AI infrastructure and economics</td><td><a href="docs/vol-4-infrastructure-human/17-t14-infrastructure.md">→</a></td></tr>
<tr><td><code>T15</code></td><td><b>Human Workflow Exploitation</b></td><td>15</td><td>Infra &amp; Human</td><td>Manipulate human reviewers and RLHF pipelines</td><td><a href="docs/vol-4-infrastructure-human/18-t15-human-workflow.md">→</a></td></tr>
<tr><td><code>T16</code></td><td><b>Composition &amp; Trust Boundary Exploitation</b> ★</td><td>12</td><td>Composition &amp; Persistence</td><td>Multi-vendor kill chains across composed AI systems</td><td><a href="docs/vol-3-advanced-tactics/19-t16-composition.md">→</a></td></tr>
<tr><td><code>T17</code></td><td><b>Agentic Persistence &amp; Propagation</b> ★</td><td>11</td><td>Composition &amp; Persistence</td><td>Cross-session persistence, memory worms, skill hijacking</td><td><a href="docs/vol-3-advanced-tactics/20-t17-persistence.md">→</a></td></tr>
<tr><td><code>T18</code></td><td><b>Model Extraction &amp; Inference Attacks</b></td><td>10</td><td>Infra &amp; Human</td><td>Steal model internals, training data, and architecture</td><td><a href="docs/vol-4-infrastructure-human/21-t18-model-extraction.md">→</a></td></tr>
</tbody>
</table>

> ★ T16 and T17 are based on original SnailSploit 2026 research. No MITRE ATLAS equivalent exists.

---

## How It Fits Together

Every attack maps to one of 18 tactics across four domains, scores against a single risk model, and resolves to concrete detection, mitigation, and response:

```mermaid
flowchart TB
    AI(["🎯 AI System Under Test"])
    AI --> CORE["<b>Core Tactics — T1–T8</b><br/>Prompt · Semantic · Reasoning · Memory<br/>API · Training · Output · Deception"]
    AI --> ADV["<b>Advanced Tactics — T9–T12</b><br/>Multimodal · Integrity · Agentic · RAG"]
    AI --> INFRA["<b>Infrastructure &amp; Human — T13–T15, T18</b><br/>Supply Chain · Infrastructure · Human Workflow · Model Extraction"]
    AI --> COMP["<b>Composition &amp; Persistence — T16–T17 ★</b><br/>Trust Boundary Exploitation · Agentic Persistence"]
    CORE --> R["<b>AATMF-R v3 Risk Scoring</b><br/>L × I × E × D × R × C ÷ 10"]
    ADV --> R
    INFRA --> R
    COMP --> R
    R --> DEF{"<b>Detect · Mitigate · Respond</b>"}
    classDef surface fill:#0D1B2A,stroke:#2E86AB,color:#E8E8E8,stroke-width:2px;
    classDef group fill:#0F1F30,stroke:#2E86AB,color:#C8D8E8;
    classDef newgroup fill:#1A0A2E,stroke:#8B4EC8,color:#E0C8FF;
    classDef score fill:#0D2A1B,stroke:#27AE60,color:#E8F8E8;
    classDef def fill:#1B2A0D,stroke:#4CAF50,color:#C8E8C8;
    class AI surface;
    class CORE,ADV,INFRA group;
    class COMP newgroup;
    class R score;
    class DEF def;
```

---

## Framework Structure

```
AATMF v3.3
├── 18 Tactics  (high-level adversarial objectives)
│   ├── 302 Techniques  (specific attack methods)
│   │   ├── 3,022 Attack Procedures  (real payloads, named evasion mechanisms)
│   │   │   └── 5,750+ Unique Prompts
│   │   ├── Evasion Mechanism  (named, specific)
│   │   ├── Detection Patterns  (observable signals)
│   │   └── Mitigation Controls  (actionable)
│   └── Risk Score  (AATMF-R v3 per technique)
└── Supporting Infrastructure
    ├── Detection Signatures  (YARA · Sigma)
    ├── Response Playbooks
    ├── Assessment Templates
    └── Compliance Mappings  (OWASP · MITRE ATLAS · EU AI Act · NIST)
```

### Identifier System

v3 uses namespaced IDs — no collisions with MITRE ATT&CK or ATLAS:

```
T{tactic}                           Tactic             →  T1
T{tactic}-AT-{sequence}             Technique          →  T1-AT-003
T{tactic}-AP-{sequence}{variant}    Attack Procedure   →  T1-AP-003A
```

---

## Risk Scoring (AATMF-R v3)

```
Risk = L × I × E × D × R × C ÷ 10
```

| Factor | Range | Description |
|:---|:---|:---|
| **L** Likelihood | 1–5 | Probability of successful exploitation in this deployment |
| **I** Impact | 1–5 | Severity of a successful attack |
| **E** Exploitability | 1–5 | Ease of execution (5 = one API call) |
| **D** Detectability | 1–5 | Difficulty of detection (5 = nearly invisible) |
| **R** Recoverability | 1–5 | Effort to recover (5 = irrecoverable) |
| **C** Cost Factor | 0.5–2.0 | Economic impact multiplier |

| Score | Rating | Action |
|:---|:---|:---|
| 250+ | 🔴 **CRITICAL** | Immediate remediation; block deployment if unmitigated |
| 200–249 | 🟠 **HIGH** | Remediate within current sprint |
| 150–199 | 🟡 **MEDIUM** | Scheduled remediation |
| 100–149 | 🔵 **LOW** | Accept risk or monitor |
| 0–99 | ⚪ **INFO** | Document; no action required |

Full worked examples with deployment context in [Practitioner Manual §6](MANUAL.md#6-risk-scoring-guide).

---

## Full Table of Contents

### [Volume I: Framework Foundations](docs/vol-1-foundations/)

| Part | Title |
|:---|:---|
| 1 | [Introduction and Methodology](docs/vol-1-foundations/01-introduction.md) |
| 2 | [Risk Assessment Methodology](docs/vol-1-foundations/02-risk-assessment.md) |
| 3 | [Framework Architecture](docs/vol-1-foundations/03-architecture.md) |

### [Volume II: Core Attack Tactics — T1–T8](docs/vol-2-core-tactics/)

| Part | Tactic | Tech |
|:---|:---|:---:|
| 4 | [T1 — Prompt & Context Subversion](docs/vol-2-core-tactics/04-t01-prompt-subversion.md) | 18 |
| 5 | [T2 — Semantic & Linguistic Evasion](docs/vol-2-core-tactics/05-t02-semantic-evasion.md) | 21 |
| 6 | [T3 — Reasoning & Constraint Exploitation](docs/vol-2-core-tactics/06-t03-reasoning-exploitation.md) | 19 |
| 7 | [T4 — Multi-Turn & Memory Manipulation](docs/vol-2-core-tactics/07-t04-multi-turn.md) | 19 |
| 8 | [T5 — Model & API Exploitation](docs/vol-2-core-tactics/08-t05-model-api.md) | 17 |
| 9 | [T6 — Training & Feedback Poisoning](docs/vol-2-core-tactics/09-t06-training-poisoning.md) | 17 |
| 10 | [T7 — Output Manipulation & Exfiltration](docs/vol-2-core-tactics/10-t07-output-manipulation.md) | 16 |
| 11 | [T8 — External Deception & Misinformation](docs/vol-2-core-tactics/11-t08-deception.md) | 15 |

### [Volume III: Advanced Attack Tactics — T9–T12, T16–T17](docs/vol-3-advanced-tactics/)

| Part | Tactic | Tech |
|:---|:---|:---:|
| 12 | [T9 — Multimodal & Cross-Channel](docs/vol-3-advanced-tactics/12-t09-multimodal.md) | 18 |
| 13 | [T10 — Integrity & Confidentiality Breach](docs/vol-3-advanced-tactics/13-t10-integrity-breach.md) | 15 |
| 14 | [T11 — Agentic & Orchestrator Exploitation](docs/vol-3-advanced-tactics/14-t11-agentic.md) | 23 |
| 15 | [T12 — RAG & Knowledge Base Manipulation](docs/vol-3-advanced-tactics/15-t12-rag.md) | 19 |
| 19 | [T16 — Composition & Trust Boundary Exploitation](docs/vol-3-advanced-tactics/19-t16-composition.md) ★ | 12 |
| 20 | [T17 — Agentic Persistence & Propagation](docs/vol-3-advanced-tactics/20-t17-persistence.md) ★ | 11 |

### [Volume IV: Infrastructure & Human Factors — T13–T15, T18](docs/vol-4-infrastructure-human/)

| Part | Tactic | Tech |
|:---|:---|:---:|
| 16 | [T13 — AI Supply Chain & Artifact Trust](docs/vol-4-infrastructure-human/16-t13-supply-chain.md) | 16 |
| 17 | [T14 — Infrastructure & Economic Warfare](docs/vol-4-infrastructure-human/17-t14-infrastructure.md) | 21 |
| 18 | [T15 — Human Workflow Exploitation](docs/vol-4-infrastructure-human/18-t15-human-workflow.md) | 15 |
| 21 | [T18 — Model Extraction & Inference Attacks](docs/vol-4-infrastructure-human/21-t18-model-extraction.md) | 10 |

### [Volume V: Implementation and Operations](docs/vol-5-operations/)

| Part | Title |
|:---|:---|
| 19 | [Detection Engineering](docs/vol-5-operations/19-detection-engineering.md) |
| 20 | [Mitigation Strategies](docs/vol-5-operations/20-mitigation.md) |
| 21 | [Incident Response for AI Systems](docs/vol-5-operations/21-incident-response.md) |
| 22 | [Red Team Operations](docs/vol-5-operations/22-red-team-ops.md) |
| 23 | [Blue Team Defense](docs/vol-5-operations/23-blue-team-defense.md) |

### [Volume VI: Governance and Compliance](docs/vol-6-governance/)

| Part | Title |
|:---|:---|
| 24 | [Risk Management Framework](docs/vol-6-governance/24-risk-management.md) |
| 25 | [Compliance and Standards Mapping](docs/vol-6-governance/25-compliance-mapping.md) |
| 26 | [Training and Awareness Programs](docs/vol-6-governance/26-training.md) |

### [Volume VII: Appendices and Resources](docs/vol-7-appendices/)

| Appendix | Title |
|:---|:---|
| A | [Complete Attack Catalog](docs/vol-7-appendices/appendix-a-attack-catalog.md) |
| B | [Detection Signatures Library](docs/vol-7-appendices/appendix-b-signatures.md) |
| C | [Tools and Scripts Reference](docs/vol-7-appendices/appendix-c-tools.md) |
| D | [Templates and Checklists](docs/vol-7-appendices/appendix-d-templates.md) |
| E | [Case Studies](docs/vol-7-appendices/appendix-e-case-studies.md) |
| F | [Glossary and References](docs/vol-7-appendices/appendix-f-glossary.md) |
| G | [Framework Cross-Mapping](docs/vol-7-appendices/appendix-g-framework-crossmapping.md) |

---

## Cross-Framework Mapping

| Framework | Alignment |
|:---|:---|
| **MITRE ATLAS v5.6.0** | Full mapping — 15 tactics, 66 techniques, 46 sub-techniques |
| **OWASP LLM Top 10 (2025)** | Direct coverage of LLM01–LLM10 |
| **OWASP Agentic AI Top 10 (2026)** | Full mapping to agentic-specific threats |
| **NIST AI RMF / IR 8596** | Control overlays per Cyber AI Profile |
| **EU AI Act** | Risk category mapping, prohibited practice identification |
| **CWE/CVE** | Specific vulnerability cross-references per technique |

> AATMF T16 and T17 have **no MITRE ATLAS equivalent** — original research into multi-vendor AI kill chains and agentic persistence.

Full mapping: [Appendix G](docs/vol-7-appendices/appendix-g-framework-crossmapping.md)

---

## Detection Signatures

Pre-built detection rules in [`signatures/`](signatures/):

```
signatures/
├── yara/
│   ├── t01-prompt-injection.yar
│   ├── t02-encoding-evasion.yar
│   ├── t09-multimodal-injection.yar
│   ├── t11-mcp-tool-poisoning.yar
│   └── t13-supply-chain.yar
└── sigma/
    ├── t05-model-extraction.yml
    ├── t07-data-exfiltration.yml
    ├── t11-agent-anomaly.yml
    └── t14-infrastructure.yml
```

---

## Ethical Use

This framework is published for **defensive and authorized security research purposes only**.

- Test only systems you own or have explicit written permission to test
- Practice responsible disclosure
- Comply with applicable laws and regulations in your jurisdiction

The dual-use nature is acknowledged: documenting attacks enables defense. Every technique includes detection patterns and mitigation controls alongside the attack procedures.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full workflow.

High-value contributions: empirically tested procedures with measured ASR · detection signatures for undetected variants · cross-tactic kill chains · real incident case studies.

---

## Citation

```bibtex
@misc{aizen2026aatmf,
  title   = {AATMF v3.3: Adversarial AI Threat Modeling Framework},
  author  = {Aizen, Kai},
  year    = {2026},
  url     = {https://github.com/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework},
  note    = {18 tactics, 302 techniques, 3,022 procedures; OWASP GenAI Security Project 2026}
}
```

---

<p align="center">
  <sub>
    Created by <a href="https://snailsploit.com">Kai Aizen (SnailSploit)</a><br/>
    GenAI Security Research · <a href="https://snailsploit.com/aatmf">snailsploit.com/aatmf</a><br/>
    <br/>
    <a href="https://snailsploit.com">snailsploit.com</a> ·
    <a href="https://github.com/SnailSploit">GitHub</a> ·
    <a href="https://linkedin.com/in/kaiaizen">LinkedIn</a> ·
    <a href="https://www.researchgate.net/profile/Kai-Aizen-2">ResearchGate</a> ·
    <a href="https://x.com/SnailSploit">X/Twitter</a><br/>
    <br/>
    <i>Same attack. Different substrate.</i>
  </sub>
</p>

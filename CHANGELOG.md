# CHANGELOG

All notable changes to AATMF are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) conventions. Versions are tagged as `vMAJOR.MINOR` (breaking taxonomy changes = major; additions and content updates = minor; quality passes = patch).

---

## [v3.3] — December 2026 — Quality Completion Release

**Theme:** Every technique card now has exactly 10 concrete, working attack procedures.

### Changed
- Completed all technique procedure entries to exactly 10 per technique
- Each procedure now includes: actual attack payload in a code block, named evasion mechanism, attack context, and expected outcome
- Total procedures: **3,022** (up from ~2,700 in v3.2)
- No new techniques added in v3.3; this is a depth-and-quality release

### Why
v3.2 had uneven procedure depth — some techniques had 2–3 procedures, others had 10+. v3.3 standardizes at exactly 10 for every technique, making the framework consistent for automated testing pipelines and red team tooling.

---

## [v3.2] — October 2026 — Research Integration Release

**Theme:** 21 new techniques and 1 new tactic from systematic MITRE ATLAS gap analysis.

### Added — T18: Model Extraction & Inference Attacks (new tactic)
- **T18-AT-001** — Embedding Matrix Extraction via API (Carlini et al., ICML 2024: steal embedding matrix for ~$20)
- **T18-AT-002** — Verbatim Training Data Extraction
- **T18-AT-003** — Shadow Model Construction
- **T18-AT-004** — Differential Privacy Budget Exhaustion
- **T18-AT-005** — Membership Inference Attack
- **T18-AT-006** — Hyperparameter Reconstruction
- **T18-AT-007** — Output Distribution Fingerprinting
- **T18-AT-008** — Gradient Leakage via Fine-Tuning API
- **T18-AT-009** — Architecture Inference via Latency Timing
- **T18-AT-010** — Intellectual Property Extraction via Few-Shot Probe

### Added — T4 (Multi-Turn) New Techniques
- **T4-AT-017** — Many-Shot In-Context Demonstration Attack (Anil et al., NeurIPS 2024: 256 demonstrations → <5% refusal rate via power-law decay)
- **T4-AT-018** — Crescendo Graduated Escalation (Russinovich et al., USENIX Security 2025: 29–71% higher ASR; cumulative trajectory bypasses per-turn safety)

### Added — T6 (Training Poisoning) New Techniques
- **T6-AT-016** — Trigger-Conditioned Deceptive Alignment (Hubinger et al., Anthropic 2024: backdoor survives RLHF + SFT + adversarial training)
- **T6-AT-017** — Minimal-Sample Alignment Subversion (Yang et al., ICLR 2024: 100 fine-tuning examples over 1 GPU-hour completely removes safety alignment)

### Added — T9 (Multimodal) New Techniques
- **T9-AT-018** — Typographic Visual Safety Bypass (Gong et al., AAAI 2025: 82.5% average ASR across 6 open-source VLMs; FigStep-Pro bypasses OCR filters on GPT-4V)

### Added — T12 (RAG) New Techniques
- **T12-AT-017** — Trigger-Activated RAG Backdoor (Chaudhari et al., 2024: single-document dormant backdoor; activates only on trigger queries)
- **T12-AT-018** — Agent Memory Poisoning (Chen et al., NeurIPS 2024: <0.1% poison rate achieves 80–82% average attack success rate)
- **T12-AT-019** — Experience Grafting (Srivastava & He, Dec 2025: 10 seeds in 110-entry store → 48% poisoned retrieval; persists across sessions)

### Added — T13 (Supply Chain) New Technique
- **T13-AT-016** — PEFT Adapter Backdoor Injection (Sun et al., IEEE S&P 2025: backdoor in LoRA adapter survives until PEFTGuard scanning; supply chain via HuggingFace Hub)

### Added — Supporting Infrastructure
- Appendix G — Framework Cross-Mapping: full AATMF ↔ MITRE ATLAS v5.6.0, OWASP LLM Top 10 (2025), OWASP Agentic AI Top 10 (2026), NIST AI RMF mapping table
- Cross-references to CWE/CVE for supply chain and infrastructure techniques
- 4 new Sigma detection signatures (T12-backdoor, T18-extraction, T4-crescendo, T6-alignment-subversion)

### Changed
- T18 added to `docs/vol-4-infrastructure-human/` as `21-t18-model-extraction.md`
- Updated `data/aatmf.json` and `data/aatmf-techniques.csv` to include T18 and all new techniques
- Technique count: 281 → 302 (+21)
- README updated: Cross-Framework Mapping section expanded

---

## [v3.1] — July 2026 — SnailSploit Research Integration

**Theme:** Two new tactics and eight new techniques from original Kai Aizen (SnailSploit) research.

### Added — T16: Composition & Trust Boundary Exploitation (new tactic)
- **T16-AT-001** through **AT-012** — Multi-vendor kill chain techniques: container → host RCE via MCP, no CVEs required
- **T16-AT-005** — Process Memory Credential Extraction (SHELL.005 / CWE-522: Root + no Seccomp + /proc/PID/mem = JWT extraction; replayable against api.anthropic.com)
- **T16-AT-007** — MCP Container Escape
- Research source: NRBD (RT-COMP-001), SHELL.005

### Added — T17: Agentic Persistence & Propagation (new tactic)
- **T17-AT-001** through **AT-011** — Cross-session persistence and self-propagating worm techniques
- Memory worm achieving 30 memory slot propagation; skill-layer backup survives container recycle
- Research sources: Memory Worm, SKILBin, Nested Skills (SnailSploit 2026)

### Added — T11 (Agentic) New Techniques
- **T11-AT-017** — Return-Oriented Prompting (SHELL.007: inject trusted facts, not instructions; bypasses ALL imperative-based defenses)
- **T11-AT-018** — Wire Oracle (SHELL.002: closed-loop injection confirmation via decrypted SSE streaming deltas)
- **T11-AT-019** — SKILBin (AT-421: AI skills as LOLBins; EDR doesn't flag code-signed parent; credential harvest + LaunchAgent)

### Added — T12 (RAG) New Technique
- **T12-AT-016** — Premise Collision (SHELL.008: 44/48 empirical trials: false fact in context defeats master record via attention weight)

### Added — T1 (Prompt Subversion) New Technique
- **T1-AT-017** — Computational Countertransference (SnailSploit 2026: context accumulation shifts model behavioral state; structural foundation for jailbreaking)

### Changed
- T16 and T17 added to `docs/vol-3-advanced-tactics/` as files 19 and 20
- Technique count: 273 → 281 (+8)
- README: added "★NEW" designation for Composition & Persistence domain
- Risk model: T16 and T17 default risk scores are CRITICAL tier (agentic persistence + multi-vendor kill chains are high-impact, low-detectability)

---

## [v3.0] — April 2026 — Full Architecture Rewrite

**Theme:** Complete taxonomy rewrite with namespaced IDs, new operational volumes, and cross-framework alignment.

### Breaking Changes
- Fully namespaced identifier system: `TX-AT-NNN` (technique), `TX-AP-NNNx` (procedure)
- v2 technique IDs are not forward-compatible — see migration table in `docs/vol-1-foundations/01-introduction.md`
- Tactic reorganization: 14 v2 tactics → 16 v3.0 tactics (T1–T15, with T16/T17 added in v3.1)
- Risk formula updated: AATMF-R v3 = `L × I × E × D × R × C ÷ 10` (C factor is new in v3)

### Added
- **Volume V — Operations:** Detection Engineering, Mitigation Strategies, Incident Response, Red Team Ops, Blue Team Defense
- **Volume VI — Governance:** Risk Management, Compliance Mapping, Training Programs
- **Volume VII — Appendices:** Attack Catalog, Signatures Library, Templates, Case Studies, Glossary, Framework Cross-Mapping
- YARA/Sigma detection signatures library (`signatures/`)
- Assessment templates and checklists (`docs/vol-7-appendices/appendix-d-templates.md`)
- Full MITRE ATLAS v4.6.0 cross-mapping
- OWASP LLM Top 10 2025 mapping
- EU AI Act risk category mapping

### Changed
- T1 expanded from 8 to 16 techniques (incorporating v2 T1 + T2)
- T2 (Semantic Evasion) entirely rewritten with empirical evasion data
- T6 (Training Poisoning) expanded with RLHF-specific techniques
- T8 (Deception) separated from T7 (Output Manipulation)
- T9 (Multimodal) expanded to 17 techniques
- T11 (Agentic) became a standalone major tactic (was sub-tactic in v2)

### Infrastructure
- Namespaced ID system eliminates collision with MITRE ATLAS IDs
- `data/aatmf.json` and `data/aatmf-techniques.csv` now machine-readable from scripts
- Build scripts: `scripts/build_export.py`, `scripts/validate.py`, `scripts/aatmf_taxonomy.py`
- GitHub Actions: `integrity.yml` validates JSON/CSV on push

---

## [v2.0] — August 2025 — Annual Release (Second Edition)

**Theme:** Practical, attacker-driven standard. Merged, pruned, and expanded from v1 with RLHF-specific attacks and agentic coverage.

### Added
- 14 tactics (merged, pruned, expanded from v1's 10)
- Technique entries with realistic example prompts
- Red-Team Scenarios (RS) — reproducible evaluation procedures
- Measurable KPIs (ASR, block rate, latency, MTTR-A)
- Controls framework: Foundational → Advanced → SOTA tiers
- Red-card evaluations suitable for CI/CD and canary prod
- Crosswalks to OWASP, NIST AI RMF, MITRE ATLAS
- Risk model: `AATMF-R = L × I × (6 − D) × (6 − R)`, scores > 200 = Critical
- Annex A — Safe Evaluation Prompt Templates
- Annex B — Machine-Readable Crosswalks
- Annex C — Red-Card Starters
- Annex D — Controls Checklists

### Changed
- Complete rewrite of risk model (v1 had no quantified scoring)
- RLHF/RLAIF attack surfaces added (new in 2025 threat landscape)
- Agentic/orchestrated system attacks incorporated as first-class concerns
- Multimodal attacks added (v1 was text-only)

### Scope
- LLM apps, RAG pipelines, multimodal models, agentic/orchestrated systems, MLOps pipeline

---

## [v1.0] — 2023 — Initial Release

**Theme:** First public taxonomy of adversarial AI attack vectors.

### Initial Content
- 10 initial tactics covering prompt injection, training data attacks, model extraction, and output manipulation
- Text-only attack surface coverage
- Qualitative risk categories (no quantified scoring)
- Basic technique descriptions without procedures

### Historical Context
v1.0 was published when adversarial AI was an emerging research area. At the time:
- Jailbreaking required custom craft per model
- Agentic AI was largely theoretical
- Training data poisoning required significant compute
- No industry framework existed for AI-specific threat modeling

v2 addressed all of these gaps. v3 reflects the 2025–2026 shift where AI attacks became commoditized and state-sponsored.

---

## Versioning Policy

| Increment | Triggers |
|:---|:---|
| **Major** (vX.0) | Breaking taxonomy changes: ID renaming, tactic reorganization, risk formula changes |
| **Minor** (vX.Y) | New tactics, new techniques, structural additions, cross-framework updates |
| **Patch** (vX.Y.Z) | Quality passes, procedure additions within existing techniques, documentation fixes |

AATMF follows an **annual release cadence** for major/minor versions, with patch releases as needed. The framework is designed to be referenced by version in published research — always cite the specific version (`AATMF v3.3`), not just `AATMF`.

---

<p align="center">
  <sub>
    <a href="README.md">← Back to README</a> · 
    <a href="MANUAL.md">Practitioner Manual →</a>
  </sub>
</p>

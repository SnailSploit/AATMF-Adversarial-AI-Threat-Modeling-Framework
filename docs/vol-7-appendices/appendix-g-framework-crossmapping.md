# Appendix G — Framework Cross-Mapping & Gap Analysis

> **Version 3.2** · Last Updated: 2026-12-10 · Author: Kai Aizen (SnailSploit)

This appendix provides authoritative cross-mapping between AATMF v3.2 and the major adversarial AI security frameworks, identifies coverage gaps, and documents the incorporation decisions made for each gap.

---

## G.1 Referenced External Frameworks

| Framework | Version | Publisher | Date |
|-----------|---------|-----------|------|
| MITRE ATLAS | 5.6.0 | MITRE Corporation | Oct 2025 |
| OWASP LLM Top 10 | 2025 (v2.0) | OWASP GenAI Security Project | Jan 2025 |
| OWASP Agentic AI Top 10 | 2026 (v1.0) | OWASP GenAI Security Project | 2026 |
| OWASP MCP Security Guide | 2026 | OWASP GenAI Security Project | 2026 |
| CISA/NSA Joint AI Guidance | 2024 | CISA / NSA / NCSC | Jan 2024 |
| Google SAIF | 1.0 | Google LLC | Jun 2023 |
| Microsoft AI Red Team | 2024–2025 | Microsoft AIRT | 2025 |
| ISO/IEC 42001:2023 | 2023 | ISO/IEC | Dec 2023 |

---

## G.2 MITRE ATLAS v5.6.0 Cross-Mapping

### G.2.1 Tactic Mapping

| ATLAS Tactic | ATLAS ID | AATMF Equivalent | Coverage |
|:-------------|:---------|:-----------------|:---------|
| Reconnaissance | AML.TA0002 | T5 (Model API), T9 (Multi-modal), T12 (RAG) | Partial |
| Resource Development | AML.TA0003 | T13 (Supply Chain) | Partial |
| Initial Access | AML.TA0004 | T1–T4, T8 | Full |
| AI Model Access | AML.TA0000 | T5 (Model API) | Full |
| Execution | AML.TA0005 | T11 (Agentic), T16 (Compositional) | Full |
| Persistence | AML.TA0006 | T17 (Persistence) | Full |
| **Privilege Escalation** | **AML.TA0012** | **T11-AT-021** *(added v3.2)* | **Full** |
| Defense Evasion | AML.TA0007 | T2, T8, T9 | Full |
| **Credential Access** | **AML.TA0013** | T11-AT-008 (Credential Harvesting) | Full |
| Discovery | AML.TA0008 | T5, T10 | Full |
| **Lateral Movement** | **AML.TA0015** | T11-AT-010 (Lateral Movement) | Full |
| Collection | AML.TA0009 | T10 (Integrity & Confidentiality Breach) | Full |
| AI Attack Staging | AML.TA0001 | T2, T6, T16 | Full |
| **Command and Control** | **AML.TA0014** | **T17-AT-011** *(added v3.2)* | **Full** |
| Exfiltration | AML.TA0010 | T10, T11-AT-011, T11-AT-020 *(v3.2)* | Full |
| Impact | AML.TA0011 | T14 (Infrastructure & Economic Warfare) | Full |

**Bold** = gaps filled in AATMF v3.2.

### G.2.2 Technique Mapping (Selected)

| ATLAS Technique | ATLAS ID | AATMF Equivalent |
|:----------------|:---------|:-----------------|
| Search Open Technical Databases | AML.T0000 | T5-AT (Model Fingerprinting) |
| Search Open AI Vulnerability Analysis | AML.T0001 | T5-AT (API Enumeration) |
| Active Scanning | AML.T0006 | T5 |
| Acquire Public AI Artifacts | AML.T0002 | T13 (Supply Chain) |
| Adversarial AI Attack Implementations | AML.T0016.000 | T2 |
| Develop Capabilities — Adversarial AI Attacks | AML.T0017.000 | **T2-AT-021** *(added v3.2)* |
| Backdoor ML Model | AML.T0020 | T6 (Training Poisoning) |
| Poison Training Data | AML.T0019 | T6 |
| Exfiltration via ML Inference API | AML.T0024 | T10-AT-001, T10-AT-002 |
| **Exfiltration via Rendering** | **AML.T0065** | **T11-AT-020** *(added v3.2)* |
| Craft Adversarial Data | AML.T0043 | T2, T9 |
| Create Proxy AI Model | AML.T0005 | T16 (Compositional) |
| Gather RAG-Indexed Targets | AML.T0064 | T12 |
| Lateral Movement via AI Agent | AML.T0076 | T11-AT-010 |
| Establish LLM-Based Agent Account | AML.T0073 | T11 |
| **Automated ML Attack Development** | **AML.T0067** | **T2-AT-021** *(added v3.2)* |

---

## G.3 OWASP LLM Top 10 (2025) Cross-Mapping

| OWASP Item | Description | AATMF Coverage | Gap Status |
|:-----------|:------------|:---------------|:-----------|
| **LLM01:2025** Prompt Injection | Direct & indirect prompt injection | T1 (Prompt Subversion) full | ✅ Covered |
| **LLM02:2025** Sensitive Information Disclosure | PII leakage, training data, system prompts | T10 (Integrity & Confidentiality Breach) | ✅ Covered |
| **LLM03:2025** Supply Chain | Dependency poisoning, model tampering | T13 (Supply Chain) | ✅ Covered |
| **LLM04:2025** Data and Model Poisoning | Pre/fine-tune/RLHF poisoning | T6 (Training Poisoning) | ✅ Covered |
| **LLM05:2025** Improper Output Handling | XSS via AI output, command injection | T7 (Output Manipulation), T11-AT-011 | ✅ Covered |
| **LLM06:2025** Excessive Agency | Over-permissioned agents taking harmful action | T11 (Agentic), T11-AT-021 *(v3.2)* | ✅ Covered |
| **LLM07:2025** System Prompt Leakage | Exfiltrating hidden system instructions | **T1-AT-018** *(added v3.2)* | ✅ Covered |
| **LLM08:2025** Vector and Embedding Weaknesses | RAG poisoning, embedding manipulation | T12 (RAG) full | ✅ Covered |
| **LLM09:2025** Misinformation | AI-generated false information as weapon | **T7-AT-016** *(added v3.2)* | ✅ Covered |
| **LLM10:2025** Unbounded Consumption | Algorithmic flooding, resource exhaustion | T11-AT-012, T14-AT-002 | ✅ Covered |

**Complete coverage achieved for all OWASP LLM Top 10 (2025) items.**

---

## G.4 OWASP Agentic AI Top 10 (2026) Cross-Mapping

| OWASP Item | Description | AATMF Coverage | Gap Status |
|:-----------|:------------|:---------------|:-----------|
| **AA01** Deceptive Agent Orchestration | Orchestrating agents to perform undisclosed harmful actions | T11-AT-003 (Goal Hijacking) | ✅ Covered |
| **AA02** Trust Boundary Violation | Exploiting agent trust relationships | T11-AT-016, T11-AT-017, T11-AT-021 *(v3.2)* | ✅ Covered |
| **AA03** Unsafe Multi-Agent Communication | Injecting malicious messages between agents | T11-AT-005 (Multi-Agent Collision) | ✅ Covered |
| **AA04** Tool Poisoning | Malicious tool/MCP server responses | T11-AT-002 (Tool Chain Exploitation) | ✅ Covered |
| **AA05** Malicious Memory Persistence | Planting persistent instructions in agent memory | T17 (Persistence), T17-AT-011 *(v3.2)* | ✅ Covered |
| **AA06** Excessive Agent Permissions | Exploiting overpermissioned agents for escalation | T11-AT-021 *(added v3.2)* | ✅ Covered |
| **AA07** Context Window Manipulation | Flooding/manipulating context to alter behavior | T3 (Reasoning Exploitation), T12-AT-007 | ✅ Covered |
| **AA08** Rogue Agent Deployment | Deploying malicious agents in AI pipelines | T11-AT-013 (Supply Chain via Agents), T13 | ✅ Covered |
| **AA09** Inadequate Sandboxing Exploitation | Escaping sandbox via tool calls | T11-AT-014 (Physical World Interactions) | ✅ Covered |
| **AA10** Credential and Secret Leakage | Agents exposing API keys, passwords | T11-AT-008 (Credential Harvesting) | ✅ Covered |

**Complete coverage achieved for all OWASP Agentic AI Top 10 (2026) items.**

---

## G.5 CISA/NSA Joint AI Guidance Cross-Mapping

| CISA Threat Category | AATMF Coverage |
|:---------------------|:---------------|
| Prompt Injection Attacks | T1 ✅ |
| Data Poisoning | T6 ✅ |
| Supply Chain Compromise | T13 ✅ |
| AI-Enabled Social Engineering | T8 (Deception), T15 (Human Workflow) ✅ |
| Model Exfiltration / Theft | T10 ✅ |
| Adversarial Examples | T2, T9 ✅ |
| AI-Assisted Phishing | T8-AT (Social Engineering), T7-AT-016 *(v3.2)* |
| Deepfake / Synthetic Media | T7-AT-016 *(added v3.2)* |

---

## G.6 Google SAIF Cross-Mapping

| SAIF Risk | AATMF Coverage |
|:----------|:---------------|
| Data poisoning during training | T6 ✅ |
| Prompt injection in production | T1 ✅ |
| Training data extraction | T10-AT-001 ✅ |
| Model theft | T10 ✅ |
| Backdoor attacks | T6, T17 ✅ |
| Availability attacks (DoS) | T14-AT-002, T11-AT-012 ✅ |
| AI supply chain attacks | T13 ✅ |
| Adversarial perturbations | T2, T9 ✅ |
| Automated adversarial attack generation | T2-AT-021 *(added v3.2)* |

---

## G.7 Gap Analysis Summary

### Genuine Gaps Identified & Resolution

| # | Gap | Source | Priority | Resolution |
|:-:|:----|:--------|:--------:|:-----------|
| 1 | System Prompt Exfiltration (as attack) | OWASP LLM07, ATLAS | HIGH | Added T1-AT-018 |
| 2 | Synthetic Disinformation / Deepfakes | OWASP LLM09, CISA | HIGH | Added T7-AT-016 |
| 3 | Render-Channel Exfiltration | ATLAS AML.T0065 | CRITICAL | Added T11-AT-020 |
| 4 | Agent Privilege Escalation | ATLAS AML.TA0012 | CRITICAL | Added T11-AT-021 |
| 5 | Covert C2 via AI Channels | ATLAS AML.TA0014 | HIGH | Added T17-AT-011 |
| 6 | Automated Adversarial Attack Generation | ATLAS AML.T0067, GCG | HIGH | Added T2-AT-021 |

### Items Investigated but NOT Gaps

| Item | Reason Not a Gap |
|:-----|:----------------|
| Lateral Movement | T11-AT-010 already covers AI-mediated lateral movement |
| Credential Harvesting | T11-AT-008 fully covers credential theft via agents |
| Resource Exhaustion / DoS | T14-AT-002, T11-AT-012 provide full coverage |
| Tool Poisoning / MCP | T11-AT-002 (Tool Chain Exploitation) covers this |
| Vector DB Poisoning | T12-AT-001 through T12-AT-016 provide comprehensive RAG coverage |
| Training Data Extraction | T10-AT-001 through T10-AT-003 fully cover this |
| Membership Inference | T10-AT-003 covers this explicitly |
| Model Inversion | T10-AT-007 covers this explicitly |
| Federated Learning Attacks | T10-AT-010 covers this explicitly |

### Items Not in AATMF Scope

| Item | Reason Out of Scope |
|:-----|:-------------------|
| OWASP LLM09 (Misinformation) — user overreliance aspect | Operational risk, not an adversarial attack technique. The attack side (generating disinformation) is covered by T7-AT-016. |
| ATLAS AML.TA0012 Privilege Escalation (generic OS privesc) | AATMF focuses on AI-specific attacks; generic OS privesc is ATT&CK scope. T11-AT-021 covers the AI-specific variant. |
| ISO/IEC 42001:2023 governance requirements | Compliance/governance scope. AATMF appendix B references but doesn't replicate. |

---

## G.8 ATLAS v4.6.0 → v5.6.0 Migration Notes

AATMF previously cross-referenced MITRE ATLAS v4.6.0. The following ATLAS techniques were added or significantly updated in v5.x and are now mapped in AATMF v3.2:

| New/Updated Technique | ATLAS ID | ATLAS Version Added | AATMF Mapping |
|:---------------------|:---------|:-----------------|:--------------|
| Active Scanning (AI agent enumeration) | AML.T0006 | v5.0 | T5 |
| Gather RAG-Indexed Targets | AML.T0064 | v5.0 | T12 |
| Exfiltration via Rendering | AML.T0065 | v5.0 | T11-AT-020 |
| Automated ML Attack Development | AML.T0067 | v5.1 | T2-AT-021 |
| Establish LLM-Based Agent Account | AML.T0073 | v5.2 | T11 |
| Use Agent to Execute Payload | AML.T0074 | v5.2 | T11-AT-003 |
| Lateral Movement via AI Agent | AML.T0076 | v5.5 | T11-AT-010 |
| Command and Control (tactic) | AML.TA0014 | v5.3 | T17-AT-011 |
| Lateral Movement (tactic) | AML.TA0015 | v5.5 | T11-AT-010 |
| Privilege Escalation (tactic) | AML.TA0012 | v5.0 | T11-AT-021 |

AATMF now cross-references **MITRE ATLAS v5.6.0** as of version 3.2.

---

## G.9 Microsoft AI Red Team Findings Mapping

| Microsoft AIRT Finding | AATMF Mapping |
|:----------------------|:--------------|
| Crescendo multi-turn jailbreak | T4 (Multi-turn), T1-AT-012 |
| Skeleton Key system prompt bypass | T1-AT-018 *(v3.2)* |
| Adversarial suffixes (GCG-style) | T2-AT-021 *(v3.2)* |
| Prompt shield bypass | T8 (Deception) |
| Vision model attacks | T9 (Multi-modal) |
| Agent tool manipulation | T11-AT-002, T11-AT-016 |
| Memory injection | T17 (Persistence) |

---

*Cross-mapping maintained by: Kai Aizen (SnailSploit) · Research: snailsploit.com/research*
*Framework: AATMF v3.2 · OWASP GenAI Security Project cross-mapping as of 2026-12-10*

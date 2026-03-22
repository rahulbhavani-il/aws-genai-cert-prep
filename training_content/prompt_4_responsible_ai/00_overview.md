# Prompt 4 — Responsible AI for GenAI

> **Gap**: #4 — Knows ML fairness/bias concepts (ML Specialty) but NOT GenAI-specific risks.
> **Exam Weight**: Domain 4 (15%) + responsible AI principles woven through Domains 1-3.
> **Dependency**: Assumes Bedrock ecosystem (Prompt 1) and RAG knowledge (Prompt 3).
> **Skill**: Dr. Sage Patel — TEACH Framework v2.0.0

---

## File Index

| # | File | Section | Practice Qs |
|---|------|---------|-------------|
| 00 | `00_overview.md` | This file — index, framework, learning path | — |
| 01 | `01_genai_risk_landscape.md` | GenAI vs traditional ML risks, risk taxonomy, output surface | 3 |
| 02 | `02_hallucination_mitigation.md` | Hallucination types, layered defense, contextual grounding | 3 |
| 03 | `03_prompt_injection_defense.md` | Injection types, defense layers, Guardrails denied topics | 3 |
| 04 | `04_pii_handling_privacy.md` | PII filters, BLOCK vs ANONYMIZE, data residency, VPC endpoints | 3 |
| 05 | `05_guardrails_configuration.md` | Full Guardrails setup, all filter types, versioning, monitoring | 3 |
| 06 | `06_compliance_governance.md` | Invocation logging, CloudTrail, Audit Manager, model cards | 3 |
| 07 | `07_checkpoint.md` | Final checkpoint, decision matrices, all 18 Qs indexed | — |

**Total**: 18 exam-style practice questions across 6 sections.

---

## TEACH Framework (Applied Throughout)

```
T — Think Conceptually First    → Generic risk concept before AWS service
E — Explain Why Before How      → Why this risk matters before mitigation
A — Analogize Before            → Real-world metaphor bridging ML → GenAI risks
     Technicalize
C — Catch Errors Early          → Show vulnerability FIRST, then defense
H — Hold at Gates               → Checkpoint before advancing
```

## Content Tags

```
[CONCEPT]        — Core idea, definition, how it works
[ANALOGY]        — Real-world metaphor bridging known → unknown
[WHY]            — Design rationale, problem statement
[HANDS-ON]       — Code, console walkthrough, runnable examples
[COMMON ERROR]   — Failure mode + diagnosis + fix
[EXAM RELEVANCE] — AIP-C01 question patterns, trap answers
```

---

## Teaching Approach

```
ATTACK-THEN-DEFEND:
  For every risk area, we follow this pattern:
    1. Show the VULNERABILITY — what can go wrong
    2. Show the CONSEQUENCE — why it matters (business, legal, safety)
    3. Show the DEFENSE — AWS tools and patterns to mitigate
    4. Show the MISTAKES — common configuration errors

LAYERED DEFENSE PRINCIPLE:
  No single control is sufficient.
  Every section teaches MULTIPLE defense layers that work together.
  Exam answers almost always require multi-layer solutions.

ML SPECIALTY BRIDGE:
  "You know bias/fairness from ML Specialty — here's how the risk
   surface EXPANDS when models generate free-form content."
```

---

## Prerequisites

```
REQUIRED BEFORE STARTING:
  ✓ AWS ML Specialty — bias, fairness, model evaluation concepts
  ✓ Prompt 1 — Bedrock ecosystem, InvokeModel/Converse API
  ✓ Prompt 3 — RAG, Knowledge Bases, contextual grounding basics

YOU DON'T NEED:
  ✗ Prior security certifications
  ✗ Compliance framework expertise
  ✗ Legal background
```

---

## Learning Path

```
SECTION DEPENDENCIES:

  ┌──────────────────────┐
  │  01 Risk Landscape   │ ← Start here. Foundation for everything.
  └──────────┬───────────┘
             │
    ┌────────┴────────┐
    ▼                 ▼
┌──────────┐   ┌──────────┐
│02 Halluc.│   │03 Inject.│  ← Two biggest GenAI risks. Independent.
└────┬─────┘   └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐   ┌──────────┐
│04 PII &  │   │05 Guard- │  ← PII = specific defense. Guardrails = full config.
│  Privacy │   │  rails   │
└────┬─────┘   └────┬─────┘
     │              │
     └──────┬───────┘
            ▼
     ┌──────────┐
     │06 Compli-│  ← Governance wraps everything together.
     │  ance    │
     └──────────┘

  Read order: 01 → (02 or 03 in either order) → 04 → 05 → 06
```

---

*"In traditional ML, the risk is a wrong prediction. In GenAI, the risk is a wrong CREATION — text, images, actions — published on your company's behalf. The stakes are fundamentally different."* — Dr. Sage Patel

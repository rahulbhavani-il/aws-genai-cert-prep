# Prompt 5 — GenAI-Specific API Patterns

> **Gap**: #5 — Knows SageMaker endpoint invocation but NOT Bedrock API patterns.
> **Exam Weight**: Domains 1 and 2 — API patterns are the implementation backbone.
> **Dependency**: Assumes Bedrock ecosystem (Prompt 1) and agentic concepts (Prompt 2) completed.
> **Skill**: Dr. Sage Patel — TEACH Framework v2.0.0

---

## File Index

| # | File | Section | Practice Qs |
|---|------|---------|-------------|
| 00 | `00_overview.md` | This file — index, framework, learning path | — |
| 01 | `01_converse_api.md` | Converse API: the unified model interface | 3 |
| 02 | `02_conversestream.md` | ConverseStream: real-time streaming | 3 |
| 03 | `03_error_handling.md` | Error handling and resilience patterns | 3 |
| 04 | `04_model_cascading.md` | Model cascading, routing, and cost optimization | 3 |
| 05 | `05_inference_parameters.md` | Inference parameters deep dive | 3 |
| 06 | `06_production_patterns.md` | Production API patterns: batch, caching, context management | 3 |
| 07 | `07_checkpoint.md` | Final checkpoint, decision matrices, all 18 Qs indexed | — |

**Total**: 18 exam-style practice questions across 6 sections.

---

## TEACH Framework (Applied Throughout)

```
T — Think Conceptually First    → Generic API concept before Bedrock implementation
E — Explain Why Before How      → Why this API/pattern exists before code
A — Analogize Before            → Real-world metaphor bridging SageMaker → Bedrock
     Technicalize
C — Catch Errors Early          → Show wrong way first (InvokeModel), then right way (Converse)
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
CODE-FIRST, WRONG-WAY-THEN-RIGHT-WAY:
  For every API pattern, we follow this structure:
    1. Show the CONCEPT — what pattern solves what problem
    2. Show the WRONG WAY — InvokeModel complexity, missing error handling
    3. Show the RIGHT WAY — Converse simplicity, production-quality code
    4. Show the MISTAKES — common errors with HTTP codes and fixes

BRIDGE FROM SAGEMAKER:
  You know:  sagemaker-runtime → InvokeEndpoint → model-specific payload
  Now learn: bedrock-runtime → Converse → model-agnostic structured messages
```

---

## Prerequisites

```
REQUIRED BEFORE THIS PROMPT:
  ✓ Prompt 1 — Bedrock Ecosystem (model access, service architecture)
  ✓ Prompt 2 — Agentic AI Architectures (tool use, agents)

HELPFUL BUT NOT REQUIRED:
  ○ Prompt 3 — RAG Engineering (RetrieveAndGenerate patterns)
  ○ Prompt 4 — Responsible AI (Guardrails integration with APIs)
```

---

## Learning Path

```
  ┌──────────────────────┐
  │ 01 Converse API      │ ← Foundation: THE API you'll use for everything
  └──────────┬───────────┘
             │
  ┌──────────▼───────────┐
  │ 02 ConverseStream    │ ← Real-time: streaming for user-facing apps
  └──────────┬───────────┘
             │
  ┌──────────▼───────────┐
  │ 03 Error Handling    │ ← Resilience: what goes wrong and how to recover
  └──────────┬───────────┘
             │
     ┌───────┴──────────┐
     ▼                  ▼
  ┌──────────────┐  ┌──────────────────┐
  │ 04 Cascading │  │ 05 Inference     │ ← Optimization: cost,
  │ & Routing    │  │    Parameters    │   quality, creativity
  └──────┬───────┘  └────────┬─────────┘
         │                   │
         └─────────┬─────────┘
                   ▼
         ┌─────────────────┐
         │ 06 Production   │ ← Integration: batch, caching,
         │    Patterns     │   context mgmt, deployment
         └─────────────────┘

  Flow: Learn the API → Stream it → Handle failures →
        Optimize cost/quality → Ship to production
```

---

*"The Converse API is to Bedrock what kubectl is to Kubernetes — learn it once, use it everywhere. Every model, every modality, one interface."* — Dr. Sage Patel

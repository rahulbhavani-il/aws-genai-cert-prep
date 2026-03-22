# Amazon Bedrock Ecosystem — Complete Training Content

> **Gap**: #1 (Highest Priority) — Amazon Bedrock as unified GenAI platform
> **Learner**: AWS ML Specialty certified. Knows SageMaker, ML lifecycle, core AWS services.
> **Exam**: AIP-C01 — AWS Certified Generative AI Developer — Professional
> **Exam Weight**: Bedrock services appear across ALL 4 domains (~60-70% of questions)
> **Skill**: claude_skills_genai_teacher v2.0.0 — Dr. Sage Patel, TEACH framework
> **Sections**: 6 files covering the complete Bedrock ecosystem

---

## File Index

| File | Section | Key Topics |
|------|---------|------------|
| `01_platform_architecture.md` | Bedrock Platform Architecture | What Bedrock IS, model marketplace, pricing, cross-region inference |
| `02_bedrock_agents.md` | Bedrock Agents | ReAct loop, action groups, Lambda tools, session management, versioning |
| `03_knowledge_bases.md` | Bedrock Knowledge Bases | Data sources, chunking, embedding, vector stores, query pipeline |
| `04_guardrails.md` | Bedrock Guardrails | Content filters, denied topics, PII, contextual grounding |
| `05_prompt_management_flows.md` | Prompt Management & Prompt Flows | Prompt templates, versioning, DAG orchestration, flow nodes |
| `06_model_evaluation.md` | Model Evaluation | Automatic eval, human eval, LLM-as-judge, evaluation datasets |
| `07_checkpoint.md` | Final Checkpoint + Practice Questions | 18 exam-style questions, decision matrices, quick reference |

---

## TEACH Framework Applied Throughout

```
T — Think Conceptually First    → Every concept is taught generically FIRST, then AWS-specifically
E — Explain Why Before How      → Every design decision starts with WHY
A — Analogize Before Technicalize → Bridge from ML Specialty knowledge with concrete metaphors
C — Catch Errors Early          → Show what goes wrong FIRST, then the fix
H — Hold at Gates               → Checkpoints at end of each section
```

## Content Tags

```
[CONCEPT]        Core idea explanation
[ANALOGY]        Intuitive bridge from ML Specialty → Bedrock
[WHY]            Reasoning behind a design decision
[HANDS-ON]       Python/boto3 code, console walkthroughs
[COMMON ERROR]   Failure mode + symptoms + fix
[EXAM RELEVANCE] AIP-C01 question patterns and trap answers
```

## Prerequisites (from ML Specialty — assumed known)

```
✓ SageMaker (training, endpoints, inference)
✓ IAM policies and roles
✓ S3, Lambda, CloudWatch, VPC
✓ Python/boto3 fluency
✓ ML lifecycle (data → train → deploy → monitor)
✓ REST APIs, JSON
```

## Learning Path

```
01 Platform Architecture  ──▶  02 Agents  ──▶  03 Knowledge Bases
                                                      │
04 Guardrails  ◀────────────────────────────────────────┘
      │
      ▼
05 Prompt Management & Flows  ──▶  06 Model Evaluation  ──▶  07 Checkpoint
```

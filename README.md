# AWS Certified Generative AI Developer — Professional (AIP-C01) Exam Prep

Study materials for the **AWS Certified Generative AI Developer — Professional** exam, designed for learners coming from an **AWS ML Specialty** background.

---

## Learning Path

This repo follows a two-phase approach: **build foundational knowledge first**, then **study by exam domain**.

```
Phase 1: training_content/    ──►    Phase 2: study_content/
(Learn the concepts)                 (Map to exam domains)
```

---

## Phase 1 — Training Content (Start Here)

The `training_content/` folder covers the **top 5 knowledge gaps** between ML Specialty and GenAI Professional, taught using the TEACH framework (Think Conceptually → Explain Why → AWS-Specific → Code Examples → Hands-on Checkpoint).

Work through the prompts **in order** — each builds on the previous:

| # | Module | Key Topics | Practice Qs |
|---|--------|-----------|-------------|
| 1 | **Bedrock Ecosystem** | Platform architecture, Agents, Knowledge Bases, Guardrails, Prompt Management & Flows, Model Evaluation | 18 |
| 2 | **Agentic AI** | Agent fundamentals, Converse API tool use, Bedrock Agents, Strands SDK, multi-agent patterns, MCP | 18 |
| 3 | **RAG Engineering** | RAG foundations, chunking strategies, vector store selection, hybrid search & reranking, Bedrock Knowledge Bases, advanced RAG patterns | 18 |
| 4 | **Responsible AI** | GenAI risk landscape, hallucination mitigation, prompt injection defense, PII handling, Guardrails configuration, compliance & governance | 18 |
| 5 | **API Patterns** | Converse API, ConverseStream, error handling, model cascading, inference parameters, production patterns | 18 |

Each module contains 6 topic files (`01`–`06`) plus a checkpoint (`07`) with exam-style questions.

The gap analysis is documented in [training_content/ml_specialty_to_genai_pro_gap_analysis.md](training_content/ml_specialty_to_genai_pro_gap_analysis.md).

---

## Phase 2 — Study Content

Once training is complete, move to `study_content/` which organizes material by **exam domain** for targeted review and practice.

| File | Domain | Exam Weight |
|------|--------|-------------|
| `domain_1_fm_integration_data_compliance.md` | FM Integration, Data Management, and Compliance | 31% |
| `domain_2_implementation_integration.md` | Implementation and Integration | 26% |
| `domain_3_ai_safety_security_governance.md` | AI Safety, Security, and Governance | 20% |
| `domain_4_operational_efficiency_optimization.md` | Operational Efficiency and Optimization | 12% |
| `domain_5_testing_validation_troubleshooting.md` | Testing, Validation, and Troubleshooting | 11% |
| `cross_cutting_aws_services_reference.md` | Quick-reference for all 80+ in-scope AWS services | — |

---

## Prompts

The `prompts/` folder contains the prompt templates used to generate the training and study content:

- `training_content_prompts.md` — Prompts for the 5 training modules
- `study_content_prompts.md` — Prompts for the domain-based study guides
- `domain_implementation_prompts.md` — Prompts for domain implementation details

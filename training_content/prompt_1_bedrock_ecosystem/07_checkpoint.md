# Section 7 — Final Checkpoint & Quick Reference

> **Cumulative review of all 6 sections of the Amazon Bedrock Ecosystem.**
> Use this as a study reference and self-assessment.

---

## Bedrock Ecosystem — Complete Decision Matrix

```
"I NEED TO..."                                    │ USE THIS
══════════════════════════════════════════════════│══════════════════════════════
Access a foundation model without managing infra  │ Amazon Bedrock (Platform)
Train a custom model on proprietary data          │ Bedrock Custom Model (fine-tuning)
Deploy own model with full control                │ SageMaker (not Bedrock)
Make a single model inference call                │ Converse API (bedrock-runtime)
Stream model responses token by token             │ ConverseStream API
Run model calls on a large dataset offline        │ Batch Inference (CreateModelInvocationJob)
Use a model across multiple regions automatically │ Cross-Region Inference Profile
──────────────────────────────────────────────────│──────────────────────────────
Give an LLM access to tools and APIs              │ Bedrock Agents
Build a ReAct loop WITHOUT managed service        │ Converse API with toolUse
Need full custom agent framework with code        │ Strands Agents SDK
Complex multi-service orchestration (non-GenAI)   │ AWS Step Functions
──────────────────────────────────────────────────│──────────────────────────────
Answer questions from private documents           │ Knowledge Bases (RAG)
Default vector store for Knowledge Bases          │ OpenSearch Serverless
Already using Aurora, need vector search          │ Aurora pgvector
Need graph + vector                               │ Neptune Analytics
Default embedding model                           │ Amazon Titan Embed Text V2
Control RAG prompt yourself                       │ Retrieve API (chunks only)
Let Bedrock build RAG prompt for you              │ RetrieveAndGenerate API
Improve retrieval for exact terms + meaning       │ Hybrid search (semantic + keyword)
Filter results by document attributes             │ Metadata filtering + sidecar files
──────────────────────────────────────────────────│──────────────────────────────
Block harmful/toxic content                       │ Guardrails — Content Filters
Prevent discussion of specific topics             │ Guardrails — Denied Topics
Protect PII while allowing interaction            │ Guardrails — PII ANONYMIZE
Block PII entirely                                │ Guardrails — PII BLOCK
Prevent RAG hallucination at runtime              │ Guardrails — Contextual Grounding
Screen inputs BEFORE choosing a model             │ ApplyGuardrail API (standalone)
Block prompt injection attacks                    │ Guardrails — Prompt Attack (INPUT only)
──────────────────────────────────────────────────│──────────────────────────────
Version and manage prompt templates               │ Prompt Management
Test same prompt with different models            │ Prompt Variants
Chain GenAI operations visually (DAG)             │ Prompt Flows
Complex multi-service workflows                   │ Step Functions (not Prompt Flows)
──────────────────────────────────────────────────│──────────────────────────────
Evaluate summarization vs reference               │ Automatic Eval (ROUGE, BERTScore)
Compare two models for quality                    │ LLM-as-Judge (pairwise)
Evaluate subjective qualities (tone, empathy)     │ Human Evaluation
Check if RAG answers match source docs            │ LLM-as-Judge (faithfulness)
Monitor quality continuously in production        │ Automated metrics + periodic LLM-judge
```

---

## Four Boto3 Clients — Quick Reference

```
CLIENT                     │ IMPORT                             │ USE FOR
═══════════════════════════│════════════════════════════════════│═══════════════════
bedrock                    │ boto3.client("bedrock")            │ Management plane:
                           │                                    │ create guardrails,
                           │                                    │ evaluation jobs,
                           │                                    │ list models
───────────────────────────│────────────────────────────────────│───────────────────
bedrock-runtime            │ boto3.client("bedrock-runtime")    │ Data plane:
                           │                                    │ Converse, InvokeModel,
                           │                                    │ ApplyGuardrail
───────────────────────────│────────────────────────────────────│───────────────────
bedrock-agent              │ boto3.client("bedrock-agent")      │ Agent/KB management:
                           │                                    │ create agents, KBs,
                           │                                    │ prompts, flows
───────────────────────────│────────────────────────────────────│───────────────────
bedrock-agent-runtime      │ boto3.client("bedrock-agent-runtime") │ Agent/KB invocation:
                           │                                    │ invoke_agent,
                           │                                    │ retrieve,
                           │                                    │ retrieve_and_generate,
                           │                                    │ invoke_flow
```

---

## Chunking Strategy — Quick Reference

```
DOCUMENT TYPE              │ STRATEGY        │ WHY
═══════════════════════════│═════════════════│══════════════════════════
FAQs, short entries        │ No chunking     │ Already bite-sized
                           │ or Semantic     │
───────────────────────────│─────────────────│──────────────────────────
Long-form narratives       │ Semantic        │ Preserves meaning boundaries
(articles, reports)        │                 │
───────────────────────────│─────────────────│──────────────────────────
Structured documents       │ Hierarchical    │ Parent-child preserves
(manuals, legal, specs)    │                 │ section context
───────────────────────────│─────────────────│──────────────────────────
Homogeneous text           │ Fixed-size      │ Simple, predictable
(logs, transcripts)        │                 │
───────────────────────────│─────────────────│──────────────────────────
Mixed / unsure             │ Semantic        │ Safest default
```

---

## Guardrail Layers — Quick Reference

```
LAYER              │ WHAT IT DOES                    │ INPUT │ OUTPUT │ KEY DETAIL
═══════════════════│═════════════════════════════════│═══════│════════│════════════
Content Filters    │ Block toxic/harmful content      │  ✅   │   ✅   │ 6 categories
                   │                                 │       │        │ NONE→HIGH
───────────────────│─────────────────────────────────│───────│────────│────────────
Denied Topics      │ Block entire subject areas       │  ✅   │   ✅   │ NL definition
                   │                                 │       │        │ + examples
───────────────────│─────────────────────────────────│───────│────────│────────────
Word Filters       │ Block specific words/regex       │  ✅   │   ✅   │ Exact match
                   │                                 │       │        │ + profanity
───────────────────│─────────────────────────────────│───────│────────│────────────
PII Detection      │ Block or anonymize PII           │  ✅   │   ✅   │ BLOCK vs
                   │                                 │       │        │ ANONYMIZE
───────────────────│─────────────────────────────────│───────│────────│────────────
Contextual         │ Check grounding + relevance      │  ❌   │   ✅   │ Thresholds
Grounding          │                                 │       │        │ 0.0-1.0
───────────────────│─────────────────────────────────│───────│────────│────────────
Prompt Attack      │ Block jailbreak/injection        │  ✅   │   ❌   │ INPUT ONLY
```

---

## Evaluation Method — Quick Reference

```
METHOD               │ SPEED   │ COST    │ SCALE   │ BEST FOR
═════════════════════│═════════│═════════│═════════│═══════════════════════
Automatic Metrics    │ Fast    │ Low     │ High    │ ROUGE (summarization)
                     │ (min)   │         │         │ BERTScore (semantic)
                     │         │         │         │ Toxicity (safety)
─────────────────────│─────────│─────────│─────────│───────────────────────
LLM-as-Judge         │ Medium  │ Medium  │ High    │ Correctness, helpfulness
                     │ (hours) │         │         │ Faithfulness, pairwise
                     │         │         │         │ model comparison
─────────────────────│─────────│─────────│─────────│───────────────────────
Human Evaluation     │ Slow    │ High    │ Low     │ Tone, empathy, brand
                     │ (days)  │         │         │ voice, edge cases,
                     │         │         │         │ pre-launch validation
```

---

## All Practice Questions Index

```
Section 1 — Platform Architecture:
  Q1.1: Batch inference for regulatory filings (→ CreateModelInvocationJob)
  Q1.2: Cross-region inference for global deployment (→ Inference Profile)
  Q1.3: Bedrock vs SageMaker for a startup (→ Bedrock for managed FM access)

Section 2 — Bedrock Agents:
  Q2.1: Agent for multi-step customer order process (→ Bedrock Agents)
  Q2.2: Agent action group type for human-in-the-loop (→ Return of Control)
  Q2.3: Agent performance troubleshooting (→ Version/alias, not DRAFT)

Section 3 — Knowledge Bases:
  Q3.1: Chunking for legal documents (→ Hierarchical)
  Q3.2: Improve retrieval for exact terms (→ Hybrid search + metadata filtering)
  Q3.3: Stale KB data after S3 update (→ S3 event → Lambda → start_ingestion_job)

Section 4 — Guardrails:
  Q4.1: Financial chatbot compliance (→ Denied topics + PII + Prompt Attack)
  Q4.2: Prevent RAG hallucination (→ Contextual grounding check)
  Q4.3: Pre-screen inputs before model routing (→ ApplyGuardrail API)

Section 5 — Prompt Management & Flows:
  Q5.1: Decouple prompt management from code deploys (→ Prompt Management ARN)
  Q5.2: GenAI content pipeline with routing (→ Prompt Flows)
  Q5.3: Deploy prompt to production safely (→ Numbered version, not DRAFT)

Section 6 — Model Evaluation:
  Q6.1: Check RAG faithfulness (→ LLM-as-Judge with faithfulness)
  Q6.2: Compare 3 models across multiple dimensions (→ LLM-judge + human)
  Q6.3: Cost-effective production monitoring (→ Auto weekly + LLM-judge monthly)
```

---

## Self-Assessment Checklist

```
Rate yourself 1-5 on each. TARGET: All 4+ before moving to the next training module.

PLATFORM ARCHITECTURE:
  [ ] I can explain Bedrock vs SageMaker and when to use each          ___/5
  [ ] I know the 4 boto3 clients and which operations each handles     ___/5
  [ ] I understand on-demand vs provisioned vs batch pricing           ___/5
  [ ] I can explain cross-region inference profiles                    ___/5

AGENTS:
  [ ] I can describe what an agent IS and the ReAct pattern           ___/5
  [ ] I know 3 action group types (Lambda, OpenAPI, return-of-control) ___/5
  [ ] I understand agent versioning (draft → version → alias)         ___/5
  [ ] I can compare Bedrock Agents vs Converse API vs Step Functions   ___/5

KNOWLEDGE BASES:
  [ ] I can draw the 2-phase RAG pipeline (ingestion + query)         ___/5
  [ ] I can pick the right chunking strategy for a document type      ___/5
  [ ] I know default vector store (OpenSearch Serverless) and alts    ___/5
  [ ] I can explain hybrid search and metadata filtering              ___/5

GUARDRAILS:
  [ ] I can list all 6 protection layers                              ___/5
  [ ] I know PII BLOCK vs ANONYMIZE tradeoffs                        ___/5
  [ ] I can explain contextual grounding for RAG apps                 ___/5
  [ ] I know Prompt Attack filter is INPUT ONLY                       ___/5

PROMPT MANAGEMENT & FLOWS:
  [ ] I understand DRAFT vs numbered versions                         ___/5
  [ ] I can describe Prompt Flows node types                          ___/5
  [ ] I can differentiate Prompt Flows vs Step Functions               ___/5

MODEL EVALUATION:
  [ ] I know 3 evaluation methods and when to use each                ___/5
  [ ] I can match metrics to use cases (ROUGE → summarization, etc.)  ___/5
  [ ] I understand LLM-as-judge (single + pairwise modes)             ___/5
  [ ] I know the 4-phase evaluation pipeline                          ___/5

TOTAL: ___/105
```

---

## What's Next

```
After completing this module, proceed to:
  → Prompt 2: Responsible AI & Safety (Domain 2 coverage)
  → Prompt 3: GenAI Solution Architecture Patterns
  → Prompt 4: Optimization & Cost Management
  → Prompt 5: Security & Compliance for GenAI

These training modules are defined in:
  training_content_prompts.md (Prompts 2-5)
```

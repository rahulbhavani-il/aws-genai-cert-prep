# Prompt 3 — RAG Engineering

> **Gap**: #3 — Knows embeddings conceptually (ML Specialty) but has NOT built RAG systems.
> **Exam Weight**: RAG is the single most tested pattern — appears in every AIP-C01 domain.
> **Dependency**: Assumes embedding concepts known (ML Specialty) + Bedrock ecosystem (Prompt 1).
> **Skill**: Dr. Sage Patel — TEACH Framework v2.0.0

---

## File Index

| # | File | Section | Practice Qs |
|---|------|---------|-------------|
| 00 | `00_overview.md` | This file — index, framework, learning path | — |
| 01 | `01_rag_foundations.md` | RAG concept, open-book analogy, RAG vs fine-tuning, pipelines | 3 |
| 02 | `02_chunking_strategies.md` | Fixed-size, hierarchical, semantic, no-chunk, tradeoffs | 3 |
| 03 | `03_vector_store_selection.md` | AWS vector stores, index types (HNSW/IVF/flat), decision matrix | 3 |
| 04 | `04_hybrid_search_reranking.md` | Vector + BM25, score fusion, reranking, metadata filtering | 3 |
| 05 | `05_bedrock_knowledge_bases.md` | Full KB setup, data connectors, Retrieve vs RetrieveAndGenerate, boto3 | 3 |
| 06 | `06_advanced_rag_patterns.md` | Contextual retrieval, query decomposition, grounding, evaluation | 3 |
| 07 | `07_checkpoint.md` | Final checkpoint, decision matrices, all 18 Qs indexed | — |

**Total**: 18 exam-style practice questions across 6 sections.

---

## TEACH Framework (Applied Throughout)

```
T — Think Conceptually First    → Generic concept before AWS service
E — Explain Why Before How      → Rationale before implementation
A — Analogize Before              → Real-world metaphor bridging known → unknown
     Technicalize
C — Catch Errors Early          → Show failure modes, then fixes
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

## Prerequisites

```
REQUIRED (from Prompt 1 — Bedrock Ecosystem):
  ✓ Bedrock platform architecture (4 boto3 clients, model marketplace)
  ✓ Converse API basics (messages, system prompt, inferenceConfig)
  ✓ Knowledge Bases conceptual overview (will deep-dive here)
  ✓ Guardrails (content filters, PII, grounding — used in advanced RAG)

ASSUMED (from ML Specialty):
  ✓ Embeddings: text → dense vector in high-dimensional space
  ✓ Cosine similarity: measure distance between vectors
  ✓ Vector stores: databases optimized for similarity search
  ✓ Dimensionality: understand what 1024-dim vector means

NEW IN THIS MODULE:
  ✗ Building RAG pipelines end-to-end
  ✗ Chunking strategies and tradeoffs
  ✗ Hybrid search and reranking
  ✗ Bedrock Knowledge Base SDK (create → sync → query)
  ✗ Advanced RAG patterns (contextual retrieval, query decomposition)
  ✗ RAG evaluation metrics (faithfulness, relevance, recall)
```

---

## Learning Path

```
Section 1: RAG Foundations
  │  WHY does RAG exist? What problems does it solve?
  │  Open-book exam analogy. RAG vs fine-tuning decision tree.
  │  Ingestion pipeline + query pipeline architecture.
  │
  ▼
Section 2: Chunking Strategies
  │  Your chunks determine your retrieval quality.
  │  Fixed-size, hierarchical, semantic, no-chunking.
  │  Match strategy to document type.
  │
  ▼
Section 3: Vector Store Selection
  │  Where do your vectors live? How do you search them?
  │  AWS options: OpenSearch, Aurora, Pinecone, Redis, MongoDB, Neptune.
  │  Index types: HNSW, IVF, flat. Decision matrix.
  │
  ▼
Section 4: Hybrid Search & Reranking
  │  Semantic ALONE isn't enough. Keyword ALONE isn't enough.
  │  Combine both. Rerank for precision. Filter by metadata.
  │
  ▼
Section 5: Bedrock Knowledge Bases — Deep Dive
  │  Build the whole thing with boto3.
  │  Data sources, ingestion, Retrieve vs RetrieveAndGenerate.
  │  Production patterns + common errors.
  │
  ▼
Section 6: Advanced RAG Patterns
     When naive RAG fails. Contextual retrieval, query decomposition,
     multi-step RAG, contextual grounding, RAG + agents, evaluation.

  ▼
Final Checkpoint (07_checkpoint.md)
     Master decision matrix. Self-assessment. All 18 questions indexed.
```

---

## How Sections Build on Each Other

```
┌───────────────────────────────────────────────────────────────┐
│                    RAG ENGINEERING                             │
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │ 1. RAG   │  │ 2. Chunk │  │ 3. Vector│  │ 4. Hybrid│     │
│  │ Concept  │──▶│ Strategy │──▶│ Store    │──▶│ Search   │     │
│  │          │  │          │  │          │  │ +Rerank  │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
│       │                                         │             │
│       │              ┌──────────────┐           │             │
│       └─────────────▶│ 5. Bedrock   │◀──────────┘             │
│                      │ Knowledge    │                         │
│                      │ Bases        │                         │
│                      └──────┬───────┘                         │
│                             │                                 │
│                      ┌──────▼───────┐                         │
│                      │ 6. Advanced  │                         │
│                      │ RAG Patterns │                         │
│                      └──────────────┘                         │
└───────────────────────────────────────────────────────────────┘

Sections 1-4 provide the building blocks.
Section 5 shows how Bedrock assembles them into a managed service.
Section 6 shows what to do when the managed approach isn't enough.
```

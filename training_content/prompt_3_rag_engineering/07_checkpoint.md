# Section 7: RAG Engineering — Cumulative Checkpoint

> **Dr. Sage Patel**: *"You've built RAG from scratch — from understanding why it exists, through chunking and vector stores, to advanced patterns with evaluation metrics. This checkpoint consolidates everything. If you can confidently check every box below, you're ready for any RAG question on the AIP-C01 exam."*

---

## How to Use This Checkpoint

1. **Work through each section's checklist** — check only what you can explain without looking
2. **Use the master decision matrices** — these are the exam's core reasoning tools
3. **Review the practice question index** — revisit any questions you got wrong
4. **Take the self-assessment** — determine your readiness honestly

---

## Cumulative Knowledge Check

### Section 1: RAG Foundations

- [ ] Explain the three problems RAG solves (hallucination, knowledge cutoff, private data)
- [ ] Draw the two-pipeline RAG architecture (ingestion pipeline + query pipeline)
- [ ] Articulate when to use RAG vs fine-tuning vs prompt engineering
- [ ] Implement a minimal RAG pipeline in Python (embed → store → retrieve → generate)
- [ ] Explain what Bedrock Knowledge Bases automates vs what you control

### Section 2: Chunking Strategies

- [ ] Name all four Bedrock chunking strategies (fixed-size, hierarchical, semantic, no-chunking)
- [ ] Explain the chunk size tradeoff (too small = lost context, too large = noise + cost)
- [ ] Match document types to optimal chunking strategies
- [ ] Configure each chunking strategy in Bedrock KB using boto3
- [ ] Identify the sweet spot for chunk size (300-500 tokens for most use cases)

### Section 3: Vector Store Selection

- [ ] Compare all six Bedrock-supported vector stores and their primary use cases
- [ ] Explain three index types: Flat (exact), IVF (cluster-based), HNSW (graph-based)
- [ ] Select a vector store given requirements (latency, scale, existing infrastructure)
- [ ] Describe HNSW parameters (m, ef_construction, ef_search) and their tradeoffs
- [ ] Configure an OpenSearch Serverless vector index for Bedrock KB

### Section 4: Hybrid Search & Reranking

- [ ] Explain why semantic search alone fails (exact terms, codes, abbreviations)
- [ ] Describe hybrid search and how RRF score fusion works
- [ ] Explain the difference between bi-encoder (retrieval) and cross-encoder (reranking)
- [ ] Configure hybrid search with reranking in Bedrock KB boto3 calls
- [ ] Set up metadata filtering with sidecar `.metadata.json` files

### Section 5: Bedrock Knowledge Bases

- [ ] Draw the complete Bedrock KB architecture (S3 → chunking → embedding → vector store)
- [ ] Name all five data source connectors (S3, web crawler, Confluence, SharePoint, Salesforce)
- [ ] Compare `Retrieve` vs `RetrieveAndGenerate` API (when to use each)
- [ ] Build a complete KB with boto3 (create KB → create data source → sync → query)
- [ ] Implement conversational RAG with `sessionId` for multi-turn context

### Section 6: Advanced RAG Patterns

- [ ] Explain why naive RAG fails and identify the four failure modes
- [ ] Implement contextual retrieval (prepend document-level context to chunks)
- [ ] Implement query decomposition (break complex questions into sub-queries)
- [ ] Configure contextual grounding with Guardrails (faithfulness + relevance thresholds)
- [ ] Evaluate RAG quality using all four metrics (faithfulness, answer relevance, context relevance, context recall)
- [ ] Select the right advanced pattern for a given failure symptom

---

## Master Decision Matrices

### Matrix 1: RAG vs Alternatives

```
┌─────────────────────────────────┬──────────────────────────┐
│ SCENARIO                        │ SOLUTION                 │
├─────────────────────────────────┼──────────────────────────┤
│ Need current/private data       │ RAG                      │
│ Need consistent style/format    │ Fine-tuning              │
│ Few-shot examples sufficient    │ Prompt engineering       │
│ Need current data + new style   │ RAG + fine-tuning        │
│ Domain-specific terminology     │ Fine-tuning (or RAG)     │
│ Regulatory/compliance docs      │ RAG (with citations)     │
│ Real-time data (stock prices)   │ RAG with live connectors │
└─────────────────────────────────┴──────────────────────────┘
```

### Matrix 2: Chunking Strategy Selection

```
┌──────────────────────────────┬────────────────────┬───────────────────────┐
│ DOCUMENT TYPE                │ STRATEGY           │ WHY                   │
├──────────────────────────────┼────────────────────┼───────────────────────┤
│ Technical docs / manuals     │ Hierarchical       │ Section structure     │
│ Legal contracts              │ Semantic           │ Clause boundaries     │
│ FAQ / Q&A pairs              │ Semantic or Fixed   │ Natural boundaries    │
│ Code documentation           │ Hierarchical       │ Function/class scope  │
│ Chat transcripts             │ Fixed-size         │ No clear structure    │
│ Research papers              │ Hierarchical       │ Abstract/section flow │
│ Pre-processed structured data│ No-chunking        │ Already segmented     │
└──────────────────────────────┴────────────────────┴───────────────────────┘
```

### Matrix 3: Vector Store Selection

```
┌────────────────────────┬────────────────────────────────────────────────┐
│ REQUIREMENT            │ BEST VECTOR STORE                              │
├────────────────────────┼────────────────────────────────────────────────┤
│ Default / general      │ OpenSearch Serverless (Bedrock default)       │
│ Existing PostgreSQL    │ Aurora PostgreSQL pgvector                     │
│ Graph relationships    │ Neptune Analytics                              │
│ Sub-millisecond cache  │ MemoryDB for Redis                            │
│ Existing MongoDB       │ MongoDB Atlas                                  │
│ Multi-cloud / vendor   │ Pinecone                                       │
│ Hybrid search needed   │ OpenSearch Serverless                          │
│ Minimal ops overhead   │ OpenSearch Serverless (serverless)             │
└────────────────────────┴────────────────────────────────────────────────┘
```

### Matrix 4: Search Type Selection

```
┌──────────────────────────────────────┬────────────────────────────┐
│ SCENARIO                             │ SEARCH TYPE                │
├──────────────────────────────────────┼────────────────────────────┤
│ General Q&A, conceptual questions    │ Semantic                   │
│ Queries with codes, IDs, exact terms │ Hybrid (semantic + keyword)│
│ High-stakes / accuracy-critical      │ Hybrid + Reranking         │
│ Mixed technical + natural language   │ Hybrid                     │
│ Simple FAQ lookup                    │ Semantic                   │
│ Legal/compliance with exact clauses  │ Hybrid + Reranking         │
└──────────────────────────────────────┴────────────────────────────┘
```

### Matrix 5: Advanced RAG Pattern Selection

```
┌──────────────────────────────────────┬──────────────────────────────┐
│ SYMPTOM / FAILURE MODE               │ PATTERN TO APPLY             │
├──────────────────────────────────────┼──────────────────────────────┤
│ Chunks lack surrounding context      │ Contextual retrieval         │
│ Complex multi-part questions         │ Query decomposition          │
│ Answers need info from many sources  │ Multi-step RAG               │
│ Model invents facts not in context   │ Contextual grounding         │
│ Answers irrelevant to the question   │ Contextual grounding         │
│ Short queries return poor results    │ HyDE                         │
│ Need to verify + take action         │ RAG + Agents                 │
│ All retrieved chunks are low quality │ Better chunking + reranking  │
└──────────────────────────────────────┴──────────────────────────────┘
```

### Matrix 6: RAG Evaluation — Metric Diagnostics

```
┌──────────────────────────┬──────────────────────┬─────────────────────────────┐
│ METRIC                   │ LOW SCORE MEANS      │ FIX                         │
├──────────────────────────┼──────────────────────┼─────────────────────────────┤
│ Faithfulness             │ Model hallucinates   │ Contextual grounding        │
│ Answer Relevance         │ Answer off-topic     │ Better prompts / reranking  │
│ Context Relevance        │ Retrieved wrong docs │ Better chunking / hybrid    │
│ Context Recall           │ Missing key info     │ More chunks / decomposition │
└──────────────────────────┴──────────────────────┴─────────────────────────────┘
```

---

## Practice Question Index

| # | File | Section | Topic | Key Concept Tested |
|---|------|---------|-------|--------------------|
| 1 | 01_rag_foundations.md | RAG Foundations | RAG vs fine-tuning decision | When RAG is the right choice |
| 2 | 01_rag_foundations.md | RAG Foundations | RAG pipeline components | Architecture understanding |
| 3 | 01_rag_foundations.md | RAG Foundations | Bedrock KB automation | What KB manages vs what you control |
| 4 | 02_chunking_strategies.md | Chunking | Strategy selection | Matching doc type to strategy |
| 5 | 02_chunking_strategies.md | Chunking | Chunk size tradeoffs | Impact of too-small chunks |
| 6 | 02_chunking_strategies.md | Chunking | Hierarchical chunking | Parent-child retrieval benefit |
| 7 | 03_vector_store_selection.md | Vector Stores | Store selection | Choosing based on requirements |
| 8 | 03_vector_store_selection.md | Vector Stores | Index types | HNSW vs IVF vs Flat tradeoffs |
| 9 | 03_vector_store_selection.md | Vector Stores | Dimension mismatch | Embedding model ↔ index alignment |
| 10 | 04_hybrid_search_reranking.md | Hybrid Search | Search type selection | When hybrid beats semantic-only |
| 11 | 04_hybrid_search_reranking.md | Hybrid Search | Reranking | Cross-encoder purpose and placement |
| 12 | 04_hybrid_search_reranking.md | Hybrid Search | Metadata filtering | Filter configuration and use |
| 13 | 05_bedrock_knowledge_bases.md | Bedrock KB | API selection | Retrieve vs RetrieveAndGenerate |
| 14 | 05_bedrock_knowledge_bases.md | Bedrock KB | Data sync lifecycle | Ingestion and sync triggers |
| 15 | 05_bedrock_knowledge_bases.md | Bedrock KB | Conversational RAG | sessionId for multi-turn |
| 16 | 06_advanced_rag_patterns.md | Advanced RAG | Pattern selection | Matching failure to pattern |
| 17 | 06_advanced_rag_patterns.md | Advanced RAG | Contextual grounding | Guardrails for faithfulness |
| 18 | 06_advanced_rag_patterns.md | Advanced RAG | RAG evaluation metrics | Diagnosing quality issues |

---

## Self-Assessment Scoring

Count your checked boxes from the Cumulative Knowledge Check above:

| Checked | Level | Action |
|---------|-------|--------|
| 27-28 | **Exam Ready** | You've mastered RAG engineering. Move to Prompt 4. |
| 22-26 | **Almost There** | Review unchecked items. Re-read the specific sections. |
| 16-21 | **Building** | Focus on Sections 5-6 (Bedrock KB + Advanced). Re-do practice Qs. |
| < 16 | **Foundations** | Re-read Sections 1-3 first. Build up from fundamentals. |

---

## Key Exam Patterns — RAG Engineering Summary

[EXAM RELEVANCE]

### The Five Question Types You'll See

1. **"Which approach..."** → Use Matrix 1 (RAG vs alternatives)
2. **"Which chunking strategy..."** → Use Matrix 2 (document type → strategy)
3. **"Which vector store..."** → Use Matrix 3 (requirement → store)
4. **"How to improve..."** → Use Matrix 5 (symptom → advanced pattern)
5. **"How to evaluate..."** → Use Matrix 6 (metric → diagnostic)

### Top Trap Answers to Watch For

| Trap Answer | Why It's Wrong | Correct Answer |
|-------------|---------------|----------------|
| "Fine-tune for current data" | Fine-tuning doesn't add new knowledge | RAG for current/private data |
| "Increase chunk size to add context" | Larger chunks add noise and cost | Use hierarchical or contextual retrieval |
| "Use Flat index for production" | O(n) doesn't scale | HNSW for production workloads |
| "Semantic search for IDs/codes" | Semantic misses exact terms | Hybrid search for exact matches |
| "RetrieveAndGenerate for custom pipelines" | R&G is fully managed, less flexible | Retrieve API for custom orchestration |
| "Increase topK to fix hallucination" | More chunks ≠ more accurate | Contextual grounding with Guardrails |

---

## Architecture Reference — Complete RAG Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPLETE RAG ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INGESTION PIPELINE                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────────┐  │
│  │  Source   │──▶│ Chunking │──▶│Embedding │──▶│Vector Store│  │
│  │ (S3/Web/ │   │(Semantic/│   │(Titan V2/│   │(OpenSearch/ │  │
│  │Confluence)│   │Hierarchic│   │ Cohere)  │   │ Aurora/etc)│  │
│  └──────────┘   └──────────┘   └──────────┘   └────────────┘  │
│                                                                 │
│  QUERY PIPELINE                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────────┐  │
│  │  Query   │──▶│  Embed   │──▶│  Search  │──▶│  Rerank    │  │
│  │(possibly │   │  Query   │   │ (Hybrid) │   │(optional)  │  │
│  │decomposed)│   └──────────┘   └──────────┘   └─────┬──────┘  │
│  └──────────┘                                         │         │
│                                                       ▼         │
│  GENERATION                                    ┌────────────┐   │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐  │ Top-K      │   │
│  │ Response │◀──│Grounding │◀──│ Generate │◀──│ Chunks     │   │
│  │(verified)│   │Check     │   │(Claude/  │   │(filtered)  │   │
│  └──────────┘   │(Guardrail)│   │ Llama)   │   └────────────┘   │
│                 └──────────┘   └──────────┘                     │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  BEDROCK KB MANAGES: Chunking → Embedding → Storage → Search   │
│  YOU CONTROL: Source config, chunking strategy, model choice,   │
│               search type, guardrails, advanced patterns        │
└─────────────────────────────────────────────────────────────────┘
```

---

## What's Next

**Prompt 3: RAG Engineering is COMPLETE.**

All 18 practice questions across 6 sections are designed to reinforce the decision-making skills tested on the AIP-C01 exam. If your self-assessment score is 22+, proceed to:

> **Prompt 4: Responsible AI for Generative AI** — Guardrails, content filtering, bias detection, model evaluation, and governance frameworks for production GenAI systems.

---

*"RAG is the bridge between what a model knows and what your users need. You've now built that bridge from foundation to advanced patterns. Every exam question about retrieval, knowledge bases, or grounding traces back to these six sections."* — Dr. Sage Patel

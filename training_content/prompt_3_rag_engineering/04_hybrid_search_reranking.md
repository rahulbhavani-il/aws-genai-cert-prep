# Section 4 — Hybrid Search and Reranking

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know cosine similarity and TF-IDF/BM25 from traditional ML.
> Now learn why production RAG combines BOTH and adds a reranking layer.

---

## [WHY] Why Semantic Search Alone Isn't Enough

```
SEMANTIC SEARCH IS POWERFUL. BUT IT HAS BLIND SPOTS.

  EXAMPLE:
    User query: "What is the ARR for FY2024?"

    Semantic search:
      ✅ Finds docs about "annual recurring revenue" (understands meaning)
      ❌ Misses the exact string "FY2024" — retrieves FY2023 docs too
      → The meaning of "FY2024" and "FY2023" is almost identical in vector space

    Keyword search (BM25):
      ✅ Finds exact "FY2024" match — pinpoints the right fiscal year
      ❌ Misses docs that say "fiscal year 2024" or "last year's revenue"
      → Only matches literal text, not meaning

  NEITHER ALONE IS SUFFICIENT:
    Semantic: great at MEANING, bad at EXACT TERMS
    Keyword:  great at EXACT TERMS, bad at MEANING

  SOLUTION: COMBINE BOTH = HYBRID SEARCH
```

---

## [CONCEPT] Hybrid Search = Semantic + Keyword Combined

```
HYBRID SEARCH RUNS TWO SEARCHES IN PARALLEL AND MERGES RESULTS:

  ┌──────────────────────────────────────────────────────────────┐
  │                    USER QUERY                                 │
  │              "What is the ARR for FY2024?"                   │
  └────────────────────┬─────────────────────┬───────────────────┘
                       │                     │
              ┌────────▼────────┐   ┌────────▼────────┐
              │ SEMANTIC SEARCH │   │ KEYWORD SEARCH   │
              │ (Vector / kNN)  │   │ (BM25 / TF-IDF) │
              │                 │   │                   │
              │ Embed query →   │   │ Token match →     │
              │ Find similar    │   │ Find documents    │
              │ vectors         │   │ with exact terms  │
              └────────┬────────┘   └────────┬──────────┘
                       │                     │
                       │   ┌─────────────┐   │
                       └──▶│ SCORE FUSION │◀──┘
                           │  (Merge +    │
                           │   Rank)      │
                           └──────┬──────┘
                                  │
                           ┌──────▼──────┐
                           │  COMBINED   │
                           │  RESULTS    │
                           │  (Best of   │
                           │   both)     │
                           └─────────────┘

  THE MERGER finds documents that:
    ✅ Match the MEANING (semantic) AND/OR
    ✅ Match the EXACT TERMS (keyword)
    → Documents scoring high on BOTH get ranked highest
```

---

## [ANALOGY] The Research Librarian

```
YOUR ML SPECIALTY BRIDGE:
  In ML Specialty, you used TF-IDF for feature extraction and cosine
  similarity for nearest-neighbor search. Hybrid search combines both
  approaches in a single retrieval pipeline.

THE ANALOGY:
  Finding a book in a massive library:

  SEMANTIC SEARCH = Smart librarian who understands what you're looking for.
    "I need information about company revenue growth"
    → Brings books about financial performance, business metrics, profit reports
    But might also bring a book titled "FY2023 Revenue" when you wanted FY2024.

  KEYWORD SEARCH = Library catalog computer.
    Search: "FY2024 revenue"
    → Finds EXACT matches on "FY2024" AND "revenue"
    But misses books titled "Annual Financial Performance 2024"

  HYBRID = Smart librarian who ALSO checks the catalog.
    → Gets the meaning-matched books AND the exact-match books
    → Cross-references both lists to find the BEST matches
    → "This book is both about revenue growth AND mentions FY2024 specifically"
```

---

## [CONCEPT] Score Fusion — How to Merge Two Result Lists

```
TWO SEARCHES PRODUCE TWO RANKED LISTS. HOW DO YOU COMBINE THEM?

RECIPROCAL RANK FUSION (RRF):
  The standard approach. Uses rank position, not raw scores.

  FORMULA: RRF_score(doc) = Σ  1 / (k + rank_i)
           where k = constant (typically 60), rank_i = rank in each list

  EXAMPLE:
    Query: "FY2024 ARR"

    Semantic results:          Keyword results:
    Rank 1: Doc A (0.92)       Rank 1: Doc C (12.5)
    Rank 2: Doc B (0.88)       Rank 2: Doc A (10.2)
    Rank 3: Doc C (0.85)       Rank 3: Doc D (8.7)

    RRF scores (k=60):
    Doc A: 1/(60+1) + 1/(60+2) = 0.0164 + 0.0161 = 0.0325  ← HIGHEST
    Doc B: 1/(60+2) + 0        = 0.0161                      (not in keyword)
    Doc C: 1/(60+3) + 1/(60+1) = 0.0159 + 0.0164 = 0.0323
    Doc D: 0        + 1/(60+3) = 0.0159                      (not in semantic)

    FINAL RANKING: Doc A > Doc C > Doc B > Doc D
    → Doc A wins because it ranked well in BOTH searches.

  WHY RRF WORKS:
    - Uses RANK, not raw scores → scores from different systems are incomparable
    - Documents appearing in BOTH lists get boosted
    - Constant k prevents top-ranked documents from dominating

  [EXAM RELEVANCE]
    You don't need to calculate RRF scores.
    You DO need to know: RRF is the standard score fusion method for hybrid search.
```

---

## [CONCEPT] Reranking — The Second Pass

```
EVEN HYBRID SEARCH ISN'T PERFECT. RERANKING ADDS PRECISION.

THE PROBLEM:
  Vector search (step 1) is FAST but APPROXIMATE.
  It finds documents in the right neighborhood, not necessarily the best matches.

  Cosine similarity = "Are these vectors pointing in the same direction?"
  But similar direction ≠ actually relevant to the specific question.

THE SOLUTION: TWO-STAGE RETRIEVAL
  Stage 1 (Retrieval): Fast, approximate, cast wide net → top 20 results
  Stage 2 (Reranking): Slow, precise, evaluate each result deeply → top 5

  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │ Vector Search│    │   RERANKER   │    │  Final Top 5 │
  │ (fast, k=20) │───▶│  (precise,   │───▶│  (high       │
  │              │    │   score each │    │   quality)   │
  │ ~10ms        │    │   pair)      │    │              │
  └──────────────┘    │ ~100ms       │    └──────────────┘
                      └──────────────┘

ANALOGY: Job hiring
  Stage 1 (Resume screen): Quick pass, filter 1000 → 20 candidates. Fast but rough.
  Stage 2 (Interview): Careful evaluation, select best 5. Slow but precise.

HOW RERANKER WORKS:
  The reranker is a CROSS-ENCODER model.
  Unlike embeddings (which encode query and document SEPARATELY),
  the reranker sees BOTH query and document TOGETHER.

  Embedding approach:    query → [vec1]     doc → [vec2]     compare
  Reranker approach:     (query, doc) → relevance_score

  Seeing both together allows MUCH finer relevance judgment.

AVAILABLE RERANKERS ON BEDROCK:
  Cohere Rerank v3.5 — supported natively in Bedrock KB
  Amazon Rerank 1.0 — AWS first-party reranker
```

---

## [HANDS-ON] Configure Hybrid Search in Bedrock KB

```python
import boto3
import json

bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime", region_name="us-east-1"
)

kb_id = "YOUR_KB_ID"

# ── OPTION 1: Semantic Search Only (Default) ──────────────────────

semantic_config = {
    "vectorSearchConfiguration": {
        "numberOfResults": 5,
        "overrideSearchType": "SEMANTIC"  # Default — vector-only
    }
}

# ── OPTION 2: Hybrid Search ───────────────────────────────────────

hybrid_config = {
    "vectorSearchConfiguration": {
        "numberOfResults": 5,
        "overrideSearchType": "HYBRID"  # Semantic + keyword (BM25)
    }
}

# ── OPTION 3: Hybrid Search + Reranking ────────────────────────────

hybrid_rerank_config = {
    "vectorSearchConfiguration": {
        "numberOfResults": 20,  # Retrieve more, then rerank
        "overrideSearchType": "HYBRID",
        "rerankingConfiguration": {
            "type": "BEDROCK_RERANKING_MODEL",
            "bedrockRerankingModelConfiguration": {
                "modelConfiguration": {
                    "modelArn": (
                        "arn:aws:bedrock:us-east-1::foundation-model/"
                        "cohere.rerank-v3-5:0"
                    )
                },
                "numberOfRerankedResults": 5  # Return top 5 after reranking
            }
        }
    }
}

# ── Use with Retrieve API ──────────────────────────────────────────

response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_id,
    retrievalQuery={"text": "What is the ARR for FY2024?"},
    retrievalConfiguration=hybrid_rerank_config
)

for result in response["retrievalResults"]:
    print(f"Score: {result['score']:.3f}")
    print(f"Text:  {result['content']['text'][:200]}")
    print(f"Source: {result['location']['s3Location']['uri']}")
    print("---")

# ── Use with RetrieveAndGenerate API ───────────────────────────────

response = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is the ARR for FY2024?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514"
            ),
            "retrievalConfiguration": hybrid_rerank_config
        }
    }
)

print(response["output"]["text"])
# Citations included in response["citations"]
```

---

## [CONCEPT] Metadata Filtering — Scope Your Search

```
PROBLEM: 10,000 documents across 5 departments.
  User: "What's the engineering team's deployment process?"
  Without filtering: Searches ALL 10,000 documents.
  → Might retrieve HR docs about "deployment of new hires" (WRONG!)

WITH METADATA FILTERING:
  Each chunk has metadata: {department: "engineering", type: "process"}
  Filter: department = "engineering"
  → Searches ONLY engineering docs. Much more precise.

TWO FILTERING APPROACHES:

  PRE-FILTER (recommended):
    Filter first → then search within filtered subset
    ✅ Faster (smaller search space)
    ✅ Guaranteed: all results match filter
    ❌ Might miss relevant docs just outside filter

  POST-FILTER:
    Search first → then filter results
    ✅ Broader initial search
    ❌ Might return fewer than K results after filtering
    ❌ Slower (searches everything, then discards)

  Bedrock KB uses pre-filtering by default.
```

---

## [HANDS-ON] Metadata Filtering with Sidecar Files

```
STEP 1: In S3, place .metadata.json sidecar files alongside documents.

  s3://my-rag-bucket/documents/
    ├── engineering/
    │   ├── deploy-process.pdf
    │   └── deploy-process.pdf.metadata.json
    ├── hr/
    │   ├── vacation-policy.pdf
    │   └── vacation-policy.pdf.metadata.json
    └── finance/
        ├── q4-report.pdf
        └── q4-report.pdf.metadata.json
```

```json
// deploy-process.pdf.metadata.json
{
    "metadataAttributes": {
        "department": {
            "value": "engineering",
            "type": "STRING"
        },
        "year": {
            "value": 2024,
            "type": "NUMBER"
        },
        "confidential": {
            "value": false,
            "type": "BOOLEAN"
        },
        "doc_type": {
            "value": "process",
            "type": "STRING"
        }
    }
}
```

```python
# STEP 2: Query with metadata filters

response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_id,
    retrievalQuery={"text": "deployment process"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID",
            "filter": {
                "andAll": [
                    {
                        "equals": {
                            "key": "department",
                            "value": "engineering"
                        }
                    },
                    {
                        "greaterThan": {
                            "key": "year",
                            "value": 2023
                        }
                    }
                ]
            }
        }
    }
)

# AVAILABLE FILTER OPERATORS:
#   equals          — exact match (string, number, boolean)
#   notEquals       — exclude exact match
#   greaterThan     — numeric comparison
#   greaterThanOrEquals
#   lessThan
#   lessThanOrEquals
#   in              — match any in list
#   notIn           — exclude any in list
#   startsWith      — string prefix match
#   listContains    — list contains value
#
# COMBINATORS:
#   andAll   — all conditions must match
#   orAll    — any condition can match
```

---

## [COMMON ERROR] Hybrid Search and Reranking Mistakes

```
ERROR 1: USING SEMANTIC-ONLY SEARCH FOR EXACT TERM QUERIES
  Symptom: "Find invoice INV-2024-3847" returns wrong invoices.
  Cause:   Semantic search sees "invoice" and "2024" as meaning, not exact ID.
  Fix:     Enable HYBRID search — keyword component matches exact "INV-2024-3847".

ERROR 2: RERANKING WITH TOO FEW INITIAL RESULTS
  Symptom: Reranking doesn't improve quality.
  Cause:   Retrieving 5 results and reranking to 5 (no winnowing).
  Fix:     Retrieve 20-50 initially, rerank down to 5.
           The value of reranking is the WINNOWING: broad retrieve → precise select.

ERROR 3: METADATA FILTER TOO RESTRICTIVE
  Symptom: Query returns 0 or very few results.
  Cause:   Too many AND conditions, or wrong metadata values.
  Fix:     Check metadata values match exactly (case-sensitive for strings).
           Use orAll for broader filters. Test filters with a known document.

ERROR 4: NOT SYNCING METADATA AFTER UPDATE
  Symptom: Filter on new metadata attribute returns nothing.
  Cause:   Metadata sidecar file added/updated but KB not re-synced.
  Fix:     Run StartIngestionJob after ANY change to documents or metadata.
```

---

## [EXAM RELEVANCE] AIP-C01 Hybrid Search Patterns

```
PATTERN 1: "Improve retrieval quality for RAG application"
  → Hybrid search + reranking (the standard quality improvement stack)

PATTERN 2: "Users search for specific product codes, Order IDs, acronyms"
  → Hybrid search (keyword component catches exact terms)

PATTERN 3: "Need to scope search results by user role/department"
  → Metadata filtering (pre-filter with department/role attributes)

PATTERN 4: "Retrieved docs seem relevant but answers are still wrong"
  → Add reranking (retrieval finds neighborhood, reranker finds precise matches)

PATTERN 5: "Want attribute-based access control on RAG results"
  → Metadata filtering with user attributes as filter keys

TRAP ANSWERS:
  ✗ "Use a larger embedding model"
    → Doesn't help with exact-term matching. Hybrid search does.
  ✗ "Increase the number of results to 50"
    → More results without reranking = more noise. Add reranking instead.
  ✗ "Create separate knowledge bases per department"
    → Use metadata filtering, not infrastructure duplication.
```

---

## Practice Questions

### Question 1

```
A company's RAG application answers questions about product catalogs.
Users often search by exact product SKU (e.g., "SKU-7829-BLK") but
the semantic search returns products with similar descriptions instead
of the exact SKU match. What should the developer do?

A. Create a separate keyword-only search for SKU queries
B. Change the search type from SEMANTIC to HYBRID in the knowledge base
   retrieval configuration
C. Increase the embedding model dimensions for better precision
D. Add the SKU to each chunk's metadata and use exact-match filtering

ANSWER: B

EXPLANATION:
  B is correct: HYBRID search combines semantic + keyword (BM25) search.
    The keyword component will match "SKU-7829-BLK" exactly, while the
    semantic component still handles natural language queries.
    Configuration: overrideSearchType = "HYBRID"
    This is a one-line configuration change that solves the problem.

  A is wrong: Creating a separate search system is over-engineering.
    Hybrid search handles both query types in a single system.

  C is wrong: Higher embedding dimensions improve semantic precision,
    but don't help with exact string matching. "SKU-7829-BLK" won't
    magically become distinguishable from "SKU-7830-BLK" via embeddings.

  D is wrong: Metadata filtering works ONLY if you know the SKU in advance
    and pass it as a filter. Users are typing the SKU as a natural query,
    not selecting it from a dropdown. You need keyword SEARCH, not filtering.
```

### Question 2

```
A developer has enabled hybrid search for a Bedrock Knowledge Base.
The retrieval returns 10 results, but the most relevant document is
often ranked 6th or 7th. What should the developer do to improve
the ranking quality?

A. Increase the number of retrieved results from 10 to 50
B. Add a reranking step using a Bedrock reranking model and configure
   the retrieval to get 20+ results before reranking to the top 5
C. Switch from hybrid search back to semantic-only search
D. Reduce the chunk size to create more focused chunks

ANSWER: B

EXPLANATION:
  B is correct: This is a classic reranking use case:
    1. Cast a wider net: retrieve 20+ results (not just 10)
    2. Rerank them with a cross-encoder model (Cohere Rerank v3.5)
    3. Return the top 5 after reranking
    The reranker evaluates (query, document) pairs together, producing
    more accurate relevance scores than vector similarity alone.

  A is wrong: Simply increasing results without reranking just gives
    you more noise. The relevant doc might move from 6th to 12th
    position in a larger, unranked list.

  C is wrong: Going backwards to semantic-only removes the keyword
    matching benefits — it doesn't fix the ranking problem.

  D is wrong: Smaller chunks might help in some cases, but the symptoms
    describe a RANKING problem (right docs found, wrong order), not a
    CHUNKING problem (wrong docs found entirely).
```

### Question 3

```
A healthcare company uses Bedrock Knowledge Bases with documents from
multiple departments. They need to ensure that when a user from the
radiology department queries the system, they only see radiology-related
documents. How should this be implemented?

A. Create separate knowledge bases for each department
B. Use metadata filtering with department attributes, passing the user's
   department as a filter parameter at query time
C. Fine-tune the embedding model to separate department-specific semantics
D. Use different embedding models for each department

ANSWER: B

EXPLANATION:
  B is correct: Metadata filtering is the standard approach:
    1. Each document has metadata: {"department": "radiology"}
    2. At query time, pass filter: {"equals": {"key": "department", "value": "radiology"}}
    3. Vector search only considers radiology documents
    This is simple, efficient, and scales to any number of departments.

  A is wrong: Separate KBs per department = infrastructure duplication,
    higher cost, and operational overhead. Metadata filtering achieves
    the same result in a single KB.

  C is wrong: Fine-tuning an embedding model doesn't filter results.
    Both "radiology report" and "oncology report" would still live in
    the same vector space, just with slightly different embeddings.

  D is wrong: Different embedding models per department would require
    separate vector stores (can't compare vectors from different models).
    This is far more complex than metadata filtering.
```

---

## Section 4 Checkpoint

```
BEFORE MOVING TO SECTION 5, VERIFY:
  □ Can explain why hybrid search beats semantic-only or keyword-only
  □ Understands score fusion (RRF) at a conceptual level
  □ Knows how reranking (cross-encoder) differs from embedding similarity
  □ Can configure hybrid search + reranking in Bedrock KB (boto3)
  □ Can set up metadata sidecar files in S3 and apply filters
  □ Knows filter operators (equals, greaterThan, andAll, orAll, etc.)
  □ Can diagnose: "exact term search fails" → switch to HYBRID
```

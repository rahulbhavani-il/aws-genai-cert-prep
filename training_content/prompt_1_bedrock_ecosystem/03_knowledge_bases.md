# Section 3 — Bedrock Knowledge Bases

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know embeddings and vector math.
> Now learn the PIPELINE that turns documents into retrievable knowledge.

---

## [WHY] Why Knowledge Bases Exist

```
THE PROBLEM:
  Foundation models have a KNOWLEDGE CUTOFF. They know nothing after their training date.
  Foundation models have NO ACCESS to your private data (internal docs, databases, policies).
  Foundation models HALLUCINATE when they don't know the answer.

THREE GAPS THAT KNOWLEDGE BASES FILL:

  GAP 1: STALE KNOWLEDGE
    "What did our CEO announce yesterday?"
    → Model has no idea. Training data is months/years old.
    → KB: Index the announcement. Model retrieves and answers accurately.

  GAP 2: PRIVATE DATA
    "What's our PTO policy for senior engineers?"
    → Model was trained on public internet, not your HR docs.
    → KB: Index HR documents. Model retrieves the actual policy.

  GAP 3: HALLUCINATION
    "How many support tickets did we close last month?"
    → Model invents a number confidently.
    → KB: Retrieve actual metrics. Model answers from data, not imagination.

KNOWLEDGE BASES = The bridge between static model knowledge and your dynamic enterprise data.
```

---

## [ANALOGY] The Open-Book Exam

```
YOUR ML SPECIALTY BRIDGE:
  You know how SageMaker Ground Truth creates labeled datasets for training.
  That's TEACHING the model (changes the weights). Expensive. Slow. Periodic.

  Knowledge Bases are REFERENCE MATERIAL at inference time.
  No model retraining. Just better context for each question.

THE ANALOGY:
  WITHOUT KB (Closed-book exam):
    Student (LLM) relies only on what they memorized (training data).
    Sometimes wrong, sometimes confident but fabricated, always dated.

  WITH KB (Open-book exam):
    Student gets to look up answers in textbooks (your documents).
    Reads the relevant pages, then answers based on what they read.
    Answers are grounded in sources. Can cite where they found it.

  KEY INSIGHT: A Knowledge Base doesn't make the LLM smarter.
  It gives the LLM the right reference material at the right time.
```

---

## [CONCEPT] The RAG Pipeline — Two Phases

```
PHASE 1: INGESTION (Offline — run once, then on schedule)
═══════════════════════════════════════════════════════════
  Your Documents → Parse → Chunk → Embed → Store in Vector DB

  ┌────────────┐   ┌──────────┐   ┌──────────────┐   ┌──────────────┐
  │   S3 Docs  │──▶│ Chunking │──▶│ Titan Embed  │──▶│  OpenSearch  │
  │ (PDF, DOCX,│   │ (split   │   │ V2 (1024-dim │   │  Serverless  │
  │  HTML, TXT,│   │  into    │   │  float array │   │  (vector     │
  │  CSV, MD)  │   │  pieces) │   │  per chunk)  │   │   index)     │
  └────────────┘   └──────────┘   └──────────────┘   └──────────────┘

PHASE 2: QUERY (Online — every user request)
═══════════════════════════════════════════════
  User Query → Embed → Search Vector DB → Retrieve Top K → Augment Prompt → Generate

  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │ "What's   │──▶│ Embed    │──▶│ Vector   │──▶│ Top 5    │──▶│ Claude   │
  │  our PTO  │   │ Query    │   │ Search   │   │ Chunks   │   │ answers  │
  │  policy?" │   │ (same    │   │ (cosine  │   │ (most    │   │ from the │
  └──────────┘   │  model)  │   │  sim.)   │   │  relevant│   │ chunks   │
                  └──────────┘   └──────────┘   └──────────┘   └──────────┘
```

---

## [CONCEPT] Data Source Connectors

```
Bedrock Knowledge Bases can ingest from MULTIPLE source types:

SOURCE              │ USE CASE                        │ NOTES
════════════════════│═════════════════════════════════│══════════════════════
Amazon S3           │ Primary. PDFs, docs, HTML, CSV  │ Most common. Default.
                    │ Markdown, text, Excel files      │ Supports .metadata.json
────────────────────│─────────────────────────────────│──────────────────────
Web Crawler         │ Index web pages automatically    │ Specify seed URLs,
                    │                                    │ depth, filters
────────────────────│─────────────────────────────────│──────────────────────
Confluence          │ Index wiki/knowledge base pages  │ Enterprise docs
────────────────────│─────────────────────────────────│──────────────────────
SharePoint          │ Index SharePoint documents       │ Microsoft integration
────────────────────│─────────────────────────────────│──────────────────────
Salesforce          │ Index CRM knowledge articles     │ Customer-facing KB
────────────────────│─────────────────────────────────│──────────────────────
Custom (Lambda)     │ Transform any data source        │ Lambda preprocessor

SUPPORTED FILE TYPES (S3):
  PDF, DOCX, HTML, TXT, CSV, MD, XLS/XLSX
  Images: NOT supported for text extraction (use Textract first)
  Maximum file size: 50 MB per file
```

---

## [CONCEPT] Chunking Strategies — The Most Critical Design Decision

```
[WHY] WHY CHUNKING MATTERS:
  Documents are too large to embed as one unit.
  Embedding models have token limits (typically 512-8192 tokens).
  Retrieval precision depends on chunk granularity.
  WRONG chunk size → BAD retrieval → BAD answers.

STRATEGY 1: FIXED-SIZE CHUNKING
  Split every N tokens with M token overlap.
  Default: 300 tokens, 20% overlap (60 tokens).

  ┌─────────────────────────────────────────────┐
  │ Document: 1200 tokens                        │
  │                                              │
  │ Chunk 1: tokens 1-300                        │
  │ Chunk 2: tokens 241-540  (60 token overlap)  │
  │ Chunk 3: tokens 481-780                      │
  │ Chunk 4: tokens 721-1020                     │
  │ Chunk 5: tokens 961-1200                     │
  └─────────────────────────────────────────────┘

  PROS: Simple. Predictable. Fast.
  CONS: Splits mid-sentence/mid-concept. No semantic awareness.
  BEST FOR: Homogeneous documents (logs, transcripts, uniform text).

STRATEGY 2: SEMANTIC CHUNKING
  Split at natural boundaries (sentences, paragraphs, topic changes).
  Uses a breakpoint detection model to find meaning transitions.

  PROS: Preserves context. Better retrieval quality.
  CONS: Variable chunk sizes. Slightly slower ingestion.
  BEST FOR: Narrative documents (reports, articles, policies).

  Bedrock config:
    maxTokens: 500 (max size per chunk)
    bufferSize: 0 (sentences to include before/after)
    breakpointPercentileThreshold: 95 (higher = fewer, larger chunks)

STRATEGY 3: HIERARCHICAL CHUNKING
  Parent chunks (large context) contain child chunks (precise matches).
  Query matches child → retrieves parent for broader context.

  ┌──────────────────────────────────────┐
  │ Parent Chunk: "Section 3 - Benefits" │
  │  ┌───────────────────────────────┐   │
  │  │ Child: "PTO policy is 15 days"│   │
  │  └───────────────────────────────┘   │
  │  ┌───────────────────────────────┐   │
  │  │ Child: "Health plan options"  │   │
  │  └───────────────────────────────┘   │
  └──────────────────────────────────────┘

  PROS: Best of both worlds — precise matching + broad context.
  CONS: More storage. More complex indexing.
  BEST FOR: Structured documents (manuals, legal docs, FAQs).

STRATEGY 4: NO CHUNKING
  Embed the entire document as one chunk.
  ONLY works for very small documents (< 512 tokens).
  BEST FOR: Short FAQs, metadata records, product descriptions.

DECISION TREE:
  FAQ/short entries     → No chunking or semantic
  Long reports/articles → Semantic chunking
  Structured manuals    → Hierarchical chunking
  Logs/transcripts      → Fixed-size chunking
  Mixed document types  → Semantic (safest default)
```

---

## [CONCEPT] Embedding Model Selection

```
EMBEDDING MODEL = Converts text into a vector (array of floats).
  These vectors capture MEANING. Similar meanings → nearby vectors.

AVAILABLE EMBEDDING MODELS ON BEDROCK:

MODEL                           │ DIMENSIONS │ MAX TOKENS │ BEST FOR
════════════════════════════════│════════════│════════════│═══════════════
Amazon Titan Embed Text V2      │ 256/512/   │ 8192       │ Default choice.
                                │ 1024       │            │ Configurable dims.
────────────────────────────────│────────────│────────────│───────────────
Cohere Embed English V3         │ 1024       │ 512        │ English-focused.
────────────────────────────────│────────────│────────────│───────────────
Cohere Embed Multilingual V3    │ 1024       │ 512        │ Multilingual.

DIMENSION TRADEOFFS:
  256 dimensions:  Smaller, faster, less precise. Good for simple lookups.
  512 dimensions:  Balanced. Good for most use cases.
  1024 dimensions: Largest, slowest, most precise. Best retrieval quality.

[EXAM RELEVANCE] Titan Embed Text V2 = DEFAULT answer for embedding model on Bedrock.
  Unless the question specifically mentions multilingual → Cohere Embed Multilingual.
```

---

## [CONCEPT] Vector Store Options

```
WHERE YOUR EMBEDDINGS LIVE:

VECTOR STORE              │ TYPE          │ BEST FOR                    │ NOTES
══════════════════════════│═══════════════│═════════════════════════════│═══════════════
OpenSearch Serverless      │ Managed       │ DEFAULT for Bedrock KB.     │ Auto-scales.
                          │               │ Full-text + vector search.  │ Hybrid search.
──────────────────────────│───────────────│─────────────────────────────│───────────────
Aurora PostgreSQL          │ Managed (RDS) │ Already using Aurora.       │ pgvector ext.
(pgvector)                │               │ SQL alongside vectors.      │ Familiar SQL.
──────────────────────────│───────────────│─────────────────────────────│───────────────
Pinecone                  │ Third-party   │ High performance.           │ Managed SaaS.
                          │               │ Large-scale vector search.  │
──────────────────────────│───────────────│─────────────────────────────│───────────────
Redis Enterprise Cloud    │ Third-party   │ Ultra-low latency.          │ In-memory.
                          │               │ Caching + vectors.          │
──────────────────────────│───────────────│─────────────────────────────│───────────────
MongoDB Atlas             │ Third-party   │ Document store + vectors.   │ Existing Mongo
                          │               │ JSON-native queries.        │ users.
──────────────────────────│───────────────│─────────────────────────────│───────────────
Neptune Analytics         │ Managed       │ Graph + vector.             │ Relationship-
                          │               │ Relationship-heavy data.    │ heavy queries.

"QUICK CREATE" OPTION:
  When creating a KB in console, choose "Quick create" for auto-provisioned
  OpenSearch Serverless collection. Zero configuration.

[EXAM RELEVANCE] Default answer for vector store = OpenSearch Serverless.
  Unless question mentions: existing Aurora → pgvector, existing MongoDB → Atlas,
  graph relationships → Neptune Analytics, ultra-low latency → Redis.
```

---

## [HANDS-ON] Create Knowledge Base via SDK

```python
import boto3

bedrock_agent = boto3.client("bedrock-agent", region_name="us-east-1")

# Step 1: Create the knowledge base
kb_response = bedrock_agent.create_knowledge_base(
    name="company-docs-kb",
    description="Company documentation for customer support RAG",
    roleArn="arn:aws:iam::123456789012:role/BedrockKBRole",
    knowledgeBaseConfiguration={
        "type": "VECTOR",
        "vectorKnowledgeBaseConfiguration": {
            "embeddingModelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "amazon.titan-embed-text-v2:0"
            ),
            "embeddingModelConfiguration": {
                "bedrockEmbeddingModelConfiguration": {
                    "dimensions": 1024  # Match your vector store index config
                }
            }
        }
    },
    storageConfiguration={
        "type": "OPENSEARCH_SERVERLESS",
        "opensearchServerlessConfiguration": {
            "collectionArn": "arn:aws:aoss:us-east-1:123456789012:collection/abc",
            "vectorIndexName": "bedrock-kb-index",
            "fieldMapping": {
                "vectorField": "embedding",
                "textField": "text",
                "metadataField": "metadata"
            }
        }
    }
)
kb_id = kb_response["knowledgeBase"]["knowledgeBaseId"]
print(f"Knowledge Base created: {kb_id}")
```

```python
# Step 2: Add S3 data source with semantic chunking
ds_response = bedrock_agent.create_data_source(
    knowledgeBaseId=kb_id,
    name="s3-company-docs",
    dataSourceConfiguration={
        "type": "S3",
        "s3Configuration": {
            "bucketArn": "arn:aws:s3:::my-company-docs",
            "inclusionPrefixes": ["policies/", "product-docs/"]
        }
    },
    vectorIngestionConfiguration={
        "chunkingConfiguration": {
            "chunkingStrategy": "SEMANTIC",
            "semanticChunkingConfiguration": {
                "maxTokens": 500,
                "bufferSize": 0,
                "breakpointPercentileThreshold": 95
            }
        }
    }
)
ds_id = ds_response["dataSource"]["dataSourceId"]
print(f"Data source created: {ds_id}")
```

```python
# Step 3: Start ingestion (sync documents)
ingestion = bedrock_agent.start_ingestion_job(
    knowledgeBaseId=kb_id,
    dataSourceId=ds_id
)
job_id = ingestion["ingestionJob"]["ingestionJobId"]
print(f"Ingestion started: {job_id}")

# Step 4: Check ingestion status
import time
while True:
    status = bedrock_agent.get_ingestion_job(
        knowledgeBaseId=kb_id,
        dataSourceId=ds_id,
        ingestionJobId=job_id
    )
    state = status["ingestionJob"]["status"]
    print(f"Status: {state}")
    if state in ("COMPLETE", "FAILED"):
        break
    time.sleep(10)

# Check statistics
stats = status["ingestionJob"]["statistics"]
print(f"Documents scanned:  {stats['numberOfDocumentsScanned']}")
print(f"Documents ingested: {stats['numberOfDocumentsIndexed']}")
print(f"Documents failed:   {stats['numberOfDocumentsFailed']}")
```

---

## [HANDS-ON] Query — Two APIs

```
TWO WAYS TO QUERY A KNOWLEDGE BASE:

API 1: Retrieve (chunks only — YOU control generation)
  Returns: raw chunks with scores and metadata.
  You build the prompt yourself. Maximum control.

API 2: RetrieveAndGenerate (full RAG in one call)
  Returns: generated answer + citations.
  Bedrock handles prompt augmentation. Minimum effort.
```

```python
bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime", region_name="us-east-1"
)

# --- API 1: Retrieve (chunks only) ---
retrieve_response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_id,
    retrievalQuery={"text": "What is our PTO policy?"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID"  # SEMANTIC (default) or HYBRID
        }
    }
)

for result in retrieve_response["retrievalResults"]:
    print(f"Score:  {result['score']:.3f}")
    print(f"Text:   {result['content']['text'][:200]}...")
    print(f"Source: {result['location']['s3Location']['uri']}")
    print("---")

# Build your own prompt with retrieved chunks
chunks = [r["content"]["text"] for r in retrieve_response["retrievalResults"]]
context = "\n\n---\n\n".join(chunks)

custom_prompt = f"""Answer based ONLY on the provided context.
If the answer is not in the context, say "I don't have that information."

<context>
{context}
</context>

Question: What is our PTO policy for new hires?"""
```

```python
# --- API 2: RetrieveAndGenerate (full RAG in one call) ---
rag_response = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is our PTO policy for new hires?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514-v1:0"
            ),
            "retrievalConfiguration": {
                "vectorSearchConfiguration": {
                    "numberOfResults": 5
                }
            }
        }
    }
)

# Generated answer
print(rag_response["output"]["text"])

# Citations — which source documents were used
for citation in rag_response.get("citations", []):
    for ref in citation.get("retrievedReferences", []):
        print(f"  Source: {ref['location']['s3Location']['uri']}")
```

---

## [CONCEPT] Hybrid Search and Metadata Filtering

```
SEARCH TYPE: SEMANTIC vs KEYWORD vs HYBRID

  SEMANTIC SEARCH:
    Embed the query → find vectors with highest cosine similarity.
    Great for: natural language questions, conceptual matching.
    Misses: exact terms, acronyms, product codes.

  KEYWORD SEARCH (BM25):
    Traditional text matching (term frequency, inverse document frequency).
    Great for: exact matches, specific terms, codes, IDs.
    Misses: synonyms, paraphrasing, conceptual matches.

  HYBRID SEARCH:
    Combines BOTH. Semantic similarity + keyword relevance.
    Scoring: Reciprocal Rank Fusion (RRF) merges ranked lists.
    Best of both worlds. RECOMMENDED for production.

EXAMPLE:
  Query: "What is the ARR for FY2024?"

  Semantic only: Finds "annual recurring revenue" docs
    but may miss the exact "FY2024" reference.

  Keyword only: Finds "FY2024" exactly
    but misses docs that say "fiscal year 2024" or "last year's revenue."

  Hybrid: Finds documents about revenue that ALSO mention 2024. Best results.

METADATA FILTERING:
  Pre-filter results by document metadata BEFORE vector search.
  Reduces search space → more relevant results.

  Example: 10,000 docs across 5 departments.
    Query: "deployment process"
    Filter: department = "engineering"
    → Searches only engineering docs. Won't return HR's "deployment of new hires."
```

```python
# Metadata filtering in Retrieve call
response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_id,
    retrievalQuery={"text": "deployment process"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID",
            "filter": {
                "andAll": [
                    {"equals": {"key": "department", "value": "engineering"}},
                    {"greaterThan": {"key": "year", "value": 2023}}
                ]
            }
        }
    }
)
```

```
METADATA SIDECAR FILES:
  Place a .metadata.json file alongside each document in S3:

  s3://my-bucket/docs/
    ├── deploy-process.pdf
    ├── deploy-process.pdf.metadata.json    ← sidecar
    ├── vacation-policy.pdf
    └── vacation-policy.pdf.metadata.json   ← sidecar

  deploy-process.pdf.metadata.json:
  {
    "metadataAttributes": {
      "department": {"value": "engineering", "type": "STRING"},
      "year":       {"value": 2024,          "type": "NUMBER"},
      "public":     {"value": true,          "type": "BOOLEAN"}
    }
  }
```

---

## [COMMON ERROR] Knowledge Base Troubleshooting

```
ERROR 1: Poor Retrieval Quality (Wrong Chunks Returned)
  Symptom: KB returns irrelevant chunks. Model gives wrong answers.
  Root Causes:
    - Chunk size too large → chunks contain multiple topics, poor precision
    - Chunk size too small → chunks lose context, answers incomplete
    - Wrong chunking strategy for document type
    - Semantic vs hybrid search mismatch
  Fix:
    - Match chunking to content: FAQ → semantic, manuals → hierarchical
    - Test with different chunk sizes (300-500 tokens is usually optimal)
    - Enable hybrid search for production
    - Add metadata filtering to narrow search scope

ERROR 2: Ingestion Fails or Documents Missing
  Symptom: Ingestion job completes but document count is lower than expected.
  Root Causes:
    - Unsupported file format (images without text extraction, audio files)
    - File exceeds 50 MB limit
    - S3 bucket policy blocks Bedrock role access
    - Embedding model dimension mismatch with vector store index
  Fix:
    - Check ingestion statistics: numberOfDocumentsFailed
    - Verify IAM role has s3:GetObject on the bucket
    - Ensure document formats are supported
    - Match embedding dimensions to vector store index configuration

ERROR 3: Stale Results After Document Update
  Symptom: KB returns outdated information after updating documents in S3.
  Root Cause: Ingestion isn't automatic. S3 changes require a new sync.
  Fix:
    - Start a new ingestion job after updating S3 documents
    - Automate: S3 event → Lambda → start_ingestion_job
    - Consider scheduled syncs (EventBridge → Lambda → sync)

ERROR 4: Embedding Dimension Mismatch
  Symptom: Ingestion fails with "dimension mismatch" error.
  Root Cause: Embedding model configured for 1024 dims but vector store index
              created with 512 dims (or vice versa).
  Fix: Ensure embedding model dimensions match the vector store index configuration.
       Both must use the same dimension count.
```

---

## Decision Matrix — Vector Store Selection

```
SCENARIO                             │ RECOMMENDED STORE        │ WHY
═════════════════════════════════════│══════════════════════════│══════════════════
Default / new project                │ OpenSearch Serverless    │ Auto-scales, hybrid
                                     │                          │ search, fully managed
─────────────────────────────────────│──────────────────────────│──────────────────
Already using Aurora PostgreSQL      │ Aurora pgvector          │ Same DB, add vector
                                     │                          │ column alongside SQL
─────────────────────────────────────│──────────────────────────│──────────────────
Need ultra-low latency (<10ms)       │ Redis Enterprise Cloud   │ In-memory, sub-ms
─────────────────────────────────────│──────────────────────────│──────────────────
Massive scale (100M+ vectors)        │ Pinecone                 │ Purpose-built vector
                                     │                          │ DB, horizontal scale
─────────────────────────────────────│──────────────────────────│──────────────────
Relationship-heavy data (graphs)     │ Neptune Analytics        │ Graph + vector
─────────────────────────────────────│──────────────────────────│──────────────────
Existing MongoDB deployment          │ MongoDB Atlas            │ Native vector search
```

---

## [EXAM RELEVANCE] How Knowledge Bases Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "Company needs to answer questions from internal documents..."
     → Bedrock Knowledge Base with S3 data source

  2. "Improve retrieval quality for a KB..."
     → Hybrid search + reranking + better chunking strategy

  3. "Documents updated but KB returns stale answers..."
     → Start new ingestion job (sync). Automate with S3 events.

  4. "Company uses Aurora PostgreSQL and wants to add RAG..."
     → Aurora pgvector as vector store (leverage existing infrastructure)

  5. "Need full control over the RAG prompt..."
     → Use Retrieve API (not RetrieveAndGenerate). Build prompt yourself.

  6. "FAQ-style documents with short entries..."
     → Semantic chunking or no chunking (entries are small)

TRAP ANSWERS:
  - "Fine-tune the model" when RAG suffices → RAG is cheaper, faster, fresher
  - "Use InvokeModel with context" when Bedrock KB exists → KB is managed/simpler
  - "Retrain embeddings" for stale data → just re-sync, don't retrain
  - "OpenSearch Service" vs "OpenSearch Serverless" → Serverless for Bedrock KB
```

---

## Practice Questions — Knowledge Bases

### Question 3.1

```
A legal firm has 50,000 legal documents in PDF format. Each document is 20-50 pages.
They need to build a Q&A system that retrieves relevant contract clauses.
Documents contain structured sections (headers, sub-sections, clauses).

Which chunking strategy should they use?

A) Fixed-size chunking with 1000 tokens and 10% overlap
B) Semantic chunking with maxTokens=500
C) Hierarchical chunking with parent and child chunks
D) No chunking — embed each document as a single unit

ANSWER: C

EXPLANATION:
  C is correct: Legal documents have clear structural hierarchy (sections, subsections,
  clauses). Hierarchical chunking preserves this structure — child chunks match specific
  clauses while parent chunks provide section context. This gives precise retrieval
  WITH surrounding context.

  A is wrong: Fixed-size 1000-token chunks will split mid-clause and mid-section.
  Legal precision requires respecting document structure.

  B is plausible but suboptimal: Semantic chunking works for narrative text but
  doesn't explicitly capture the parent-child hierarchy of legal documents.

  D is wrong: 20-50 page documents far exceed embedding model limits. And embedding
  entire documents destroys retrieval precision.
```

### Question 3.2

```
A company deployed a Bedrock Knowledge Base. Users report that when they ask
"What is the ARR for Q3-2025?", the system returns general revenue documents
rather than the specific Q3-2025 report.

What should they do to improve retrieval quality? (Select TWO)

A) Switch from semantic search to hybrid search
B) Increase the embedding model dimensions
C) Add metadata filtering for quarter and year
D) Retrain the embedding model on financial data
E) Reduce the number of documents in the knowledge base

ANSWER: A, C

EXPLANATION:
  A is correct: Hybrid search combines semantic matching (revenue = annual recurring
  revenue) with keyword matching (exact string "Q3-2025"). This captures BOTH
  meaning and specificity.

  C is correct: Metadata filtering narrows the search to documents tagged with
  quarter="Q3" and year=2025, eliminating irrelevant revenue reports from other periods.

  B is wrong: Increasing dimensions from 512 to 1024 improves general quality marginally.
  The issue is specificity (matching exact time period), not embedding quality.

  D is wrong: You can't retrain Bedrock's managed embedding models.
  And retraining wouldn't fix the specificity issue.

  E is wrong: Reducing documents loses knowledge. The fix is better search, not less data.
```

### Question 3.3

```
A tech company updates their product documentation daily in S3. They have a
Bedrock Knowledge Base that answers customer questions. Customers complain that
the KB returns outdated product information.

What is the MOST operationally efficient fix?

A) Create a new Knowledge Base each day with updated documents
B) Set up an S3 event notification to trigger a Lambda that starts an ingestion job
C) Use provisioned throughput for the Knowledge Base
D) Switch to RetrieveAndGenerate API instead of Retrieve API

ANSWER: B

EXPLANATION:
  B is correct: S3 PutObject event → EventBridge/Lambda → start_ingestion_job.
  Automated. Real-time sync when documents change. Zero manual effort.

  A is wrong: Creating a new KB daily is operationally wasteful. You'd need to
  re-embed all documents, update all application references, and delete old KBs.

  C is wrong: Provisioned throughput affects query performance, not data freshness.
  Stale data is an ingestion problem, not a throughput problem.

  D is wrong: RetrieveAndGenerate vs Retrieve affects how the answer is generated,
  not the freshness of the indexed data.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain WHY Knowledge Bases exist (3 gaps: stale, private, hallucination)
  □ Use the "open-book exam" analogy
  □ Draw the two-phase RAG pipeline (ingestion + query)
  □ List 6 data source types (S3, web, Confluence, SharePoint, Salesforce, custom)
  □ Choose the right chunking strategy for a document type
  □ Select an embedding model (Titan Embed V2 = default)
  □ Select a vector store based on requirements (OpenSearch Serverless = default)
  □ Create a Knowledge Base via SDK (create KB → add data source → sync)
  □ Use both Retrieve and RetrieveAndGenerate APIs
  □ Explain hybrid search and metadata filtering
  □ Diagnose the top 4 KB errors (quality, ingestion, stale, dimension mismatch)
```

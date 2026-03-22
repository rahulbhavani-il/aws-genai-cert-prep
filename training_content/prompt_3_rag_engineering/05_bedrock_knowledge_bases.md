# Section 5 — Bedrock Knowledge Bases — Deep Dive

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker pipelines (data → train → deploy).
> Now see the RAG equivalent: data source → chunk → embed → store → query.

---

## [WHY] Why Bedrock Knowledge Bases

```
IN SECTIONS 1-4, YOU LEARNED THE RAG BUILDING BLOCKS:
  - RAG architecture (ingestion + query pipelines)
  - Chunking strategies (fixed, semantic, hierarchical)
  - Vector stores (OpenSearch, Aurora, Pinecone, etc.)
  - Hybrid search + reranking

BUILDING ALL OF THIS YOURSELF:
  → Write chunking code
  → Call embedding API for each chunk
  → Manage vector store infrastructure
  → Build retrieval logic
  → Handle metadata, citations, sync
  → Monitor and debug the pipeline

BEDROCK KNOWLEDGE BASES DOES ALL OF THIS:
  → You configure WHAT you want (data source, chunking strategy, model)
  → It handles HOW (orchestration, infrastructure, scaling)
  → Fully managed RAG-as-a-service

WHAT YOU STILL CONTROL:
  • Data source selection (S3, web crawler, Confluence, SharePoint, Salesforce)
  • Chunking strategy and parameters
  • Embedding model
  • Vector store (auto-create or bring your own)
  • Search configuration (semantic/hybrid, reranking, metadata filters)
  • Generation model
```

---

## [CONCEPT] Complete Knowledge Base Architecture

```
END-TO-END FLOW:

  ┌─────────────────────────────────────────────────────────────────┐
  │                    BEDROCK KNOWLEDGE BASE                       │
  │                                                                 │
  │  DATA SOURCES          INGESTION              STORAGE           │
  │  ┌──────────┐    ┌──────────────────┐    ┌──────────────┐      │
  │  │ S3       │    │ 1. Parse docs    │    │ OpenSearch   │      │
  │  │ Web      │───▶│ 2. Chunk         │───▶│ Serverless   │      │
  │  │ Conflu.  │    │ 3. Embed         │    │ (or other    │      │
  │  │ SharePt. │    │ 4. Add metadata  │    │  vector      │      │
  │  │ Salesf.  │    │ 5. Index         │    │  store)      │      │
  │  └──────────┘    └──────────────────┘    └──────┬───────┘      │
  │                                                  │              │
  │  QUERY                                           │              │
  │  ┌──────────┐    ┌──────────────────┐           │              │
  │  │ User     │    │ Retrieve API     │───────────┘              │
  │  │ Query    │───▶│ or               │                          │
  │  │          │    │ RetrieveAnd-     │───▶ [LLM] → Response    │
  │  └──────────┘    │ Generate API     │     with citations       │
  │                  └──────────────────┘                          │
  └─────────────────────────────────────────────────────────────────┘
```

---

## [CONCEPT] Data Source Connectors

```
BEDROCK KB SUPPORTS MULTIPLE DATA SOURCES:

  CONNECTOR          │ SOURCE              │ KEY DETAILS
  ═══════════════════│═════════════════════│══════════════════════════════
  S3                 │ Files in S3 bucket  │ Primary connector. Supports:
                     │                     │ PDF, DOCX, TXT, HTML, CSV,
                     │                     │ MD, XLS. Auto-parse.
  ───────────────────│─────────────────────│──────────────────────────────
  Web Crawler        │ Web pages           │ Specify seed URLs + depth.
                     │                     │ Crawls and indexes pages.
                     │                     │ Respects robots.txt.
  ───────────────────│─────────────────────│──────────────────────────────
  Confluence         │ Atlassian spaces    │ OAuth2 authentication.
                     │                     │ Indexes pages + attachments.
  ───────────────────│─────────────────────│──────────────────────────────
  SharePoint         │ Microsoft sites     │ Azure AD authentication.
                     │                     │ Indexes documents + pages.
  ───────────────────│─────────────────────│──────────────────────────────
  Salesforce         │ Salesforce objects  │ Connected app authentication.
                     │                     │ Knowledge articles, cases.
  ───────────────────│─────────────────────│──────────────────────────────

  [EXAM RELEVANCE]
    "Data stored in S3" → S3 connector (most common scenario)
    "Internal wiki/documentation platform" → Confluence connector
    "Company intranet pages" → Web crawler or SharePoint connector
    "Customer support knowledge base" → Salesforce connector
```

---

## [CONCEPT] Retrieve API vs RetrieveAndGenerate API

```
TWO WAYS TO QUERY A KNOWLEDGE BASE:

══════════════════════════════════════════════════════════════════
API: Retrieve
══════════════════════════════════════════════════════════════════
  WHAT IT DOES: Returns ONLY the relevant chunks. No LLM generation.

  User Query → [Search Vector Store] → Chunks + Scores + Metadata

  USE WHEN:
    - You want FULL CONTROL over the generation step
    - You have your own prompt template
    - You need to process chunks before sending to LLM
    - You're building a custom RAG pipeline

  CLIENT: bedrock-agent-runtime (bedrock_agent_runtime.retrieve)


══════════════════════════════════════════════════════════════════
API: RetrieveAndGenerate
══════════════════════════════════════════════════════════════════
  WHAT IT DOES: End-to-end RAG in one call. Retrieves, builds prompt, generates.

  User Query → [Search] → [Build Prompt] → [LLM] → Answer + Citations

  USE WHEN:
    - You want the simplest possible RAG implementation
    - Default RAG behavior is sufficient
    - You want citations automatically extracted
    - Quick prototyping or MVP

  CLIENT: bedrock-agent-runtime (bedrock_agent_runtime.retrieve_and_generate)


══════════════════════════════════════════════════════════════════
COMPARISON:
══════════════════════════════════════════════════════════════════

  FEATURE                 │ Retrieve           │ RetrieveAndGenerate
  ════════════════════════│════════════════════│═══════════════════════
  Returns chunks          │ ✅ Yes              │ ✅ Yes (in citations)
  Returns LLM answer      │ ❌ No               │ ✅ Yes
  Custom prompt control   │ ✅ Full control     │ ❌ Managed by Bedrock
  Citations               │ ❌ Manual           │ ✅ Automatic
  Session/conversation    │ ❌ No               │ ✅ Yes (sessionId)
  Complexity              │ More code           │ Minimal code
  Flexibility             │ Maximum             │ Limited
  ────────────────────────│────────────────────│───────────────────────

  [EXAM RELEVANCE]
    "Simplest RAG implementation" → RetrieveAndGenerate
    "Custom prompt / post-processing" → Retrieve (then build your own prompt)
    "Need conversation history in RAG" → RetrieveAndGenerate with sessionId
```

---

## [HANDS-ON] Full boto3 Walkthrough — Create → Sync → Query

```python
import boto3
import json
import time

bedrock_agent = boto3.client("bedrock-agent", region_name="us-east-1")
bedrock_agent_runtime = boto3.client("bedrock-agent-runtime", region_name="us-east-1")

# ══════════════════════════════════════════════════════════════════
# STEP 1: Create the Knowledge Base
# ══════════════════════════════════════════════════════════════════

kb_response = bedrock_agent.create_knowledge_base(
    name="company-docs-kb",
    description="Company internal documentation knowledge base",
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
                    "dimensions": 1024  # Titan V2: 256, 512, or 1024
                }
            }
        }
    },
    storageConfiguration={
        "type": "OPENSEARCH_SERVERLESS",
        "opensearchServerlessConfiguration": {
            "collectionArn": "arn:aws:aoss:us-east-1:123456789012:collection/my-collection",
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


# ══════════════════════════════════════════════════════════════════
# STEP 2: Add a Data Source (S3)
# ══════════════════════════════════════════════════════════════════

ds_response = bedrock_agent.create_data_source(
    knowledgeBaseId=kb_id,
    name="company-docs-s3",
    description="Company documents stored in S3",
    dataSourceConfiguration={
        "type": "S3",
        "s3Configuration": {
            "bucketArn": "arn:aws:s3:::my-company-docs-bucket",
            "inclusionPrefixes": ["documents/"]  # Only index this prefix
        }
    },
    vectorIngestionConfiguration={
        "chunkingConfiguration": {
            "chunkingStrategy": "SEMANTIC",
            "semanticChunkingConfiguration": {
                "maxTokens": 300,
                "bufferSize": 0,
                "breakpointPercentileThreshold": 95
            }
        }
    }
)

ds_id = ds_response["dataSource"]["dataSourceId"]
print(f"Data Source created: {ds_id}")


# ══════════════════════════════════════════════════════════════════
# STEP 3: Start Ingestion (Sync Data)
# ══════════════════════════════════════════════════════════════════

ingestion_response = bedrock_agent.start_ingestion_job(
    knowledgeBaseId=kb_id,
    dataSourceId=ds_id
)

job_id = ingestion_response["ingestionJob"]["ingestionJobId"]
print(f"Ingestion job started: {job_id}")

# Poll for completion
while True:
    job = bedrock_agent.get_ingestion_job(
        knowledgeBaseId=kb_id,
        dataSourceId=ds_id,
        ingestionJobId=job_id
    )
    status = job["ingestionJob"]["status"]
    print(f"Status: {status}")
    if status in ("COMPLETE", "FAILED"):
        break
    time.sleep(10)

# Check ingestion statistics
stats = job["ingestionJob"]["statistics"]
print(f"Documents scanned:  {stats['numberOfDocumentsScanned']}")
print(f"Documents indexed:  {stats['numberOfNewDocumentsIndexed']}")
print(f"Documents modified: {stats['numberOfModifiedDocumentsIndexed']}")
print(f"Documents failed:   {stats['numberOfDocumentsFailed']}")


# ══════════════════════════════════════════════════════════════════
# STEP 4a: Query with Retrieve (Chunks Only)
# ══════════════════════════════════════════════════════════════════

retrieve_response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId=kb_id,
    retrievalQuery={"text": "What is our vacation policy?"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID"
        }
    }
)

print("\n=== Retrieved Chunks ===")
for result in retrieve_response["retrievalResults"]:
    print(f"Score: {result['score']:.3f}")
    print(f"Text:  {result['content']['text'][:200]}")
    print(f"Source: {result['location']['s3Location']['uri']}")
    print("---")


# ══════════════════════════════════════════════════════════════════
# STEP 4b: Query with RetrieveAndGenerate (Full RAG)
# ══════════════════════════════════════════════════════════════════

rag_response = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is our vacation policy for new employees?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514"
            ),
            "retrievalConfiguration": {
                "vectorSearchConfiguration": {
                    "numberOfResults": 5,
                    "overrideSearchType": "HYBRID"
                }
            }
        }
    }
)

# The generated answer
print(f"\nAnswer: {rag_response['output']['text']}")

# Citations — which chunks were used
for citation in rag_response["citations"]:
    for ref in citation["retrievedReferences"]:
        print(f"  Source: {ref['location']['s3Location']['uri']}")
        print(f"  Chunk:  {ref['content']['text'][:100]}...")
        print()
```

---

## [HANDS-ON] Conversational RAG with Session Management

```python
# RetrieveAndGenerate supports multi-turn conversations via sessionId

session_id = None  # None for first turn

# Turn 1
response_1 = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is our vacation policy?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514"
            ),
        }
    }
)

# Capture session ID from first response
session_id = response_1["sessionId"]
print(f"Turn 1: {response_1['output']['text']}")

# Turn 2 — follow-up question (uses conversation context)
response_2 = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "Does that change after 3 years?"},  # "that" = vacation policy
    sessionId=session_id,  # ← Passes conversation history
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514"
            ),
        }
    }
)

print(f"Turn 2: {response_2['output']['text']}")
# Model understands "that" refers to vacation policy from Turn 1
```

---

## [CONCEPT] Ingestion Job Lifecycle

```
DATA SOURCE SYNC LIFECYCLE:

  ┌──────────┐    ┌───────────┐    ┌───────────┐    ┌──────────┐
  │  CREATE   │    │   START   │    │  MONITOR  │    │ COMPLETE │
  │  Data     │───▶│ Ingestion │───▶│  Status   │───▶│ (or      │
  │  Source   │    │  Job      │    │  Polling  │    │  FAILED) │
  └──────────┘    └───────────┘    └───────────┘    └──────────┘

  WHAT HAPPENS DURING INGESTION:
    1. Scan data source for new/modified/deleted documents
    2. Parse documents (extract text from PDF, DOCX, HTML, etc.)
    3. Apply chunking strategy (fixed, semantic, hierarchical)
    4. Generate embeddings for each chunk
    5. Store vectors + metadata in vector store
    6. Update index

  SYNC MODES:
    • New documents: added to index
    • Modified documents: re-chunked, re-embedded, updated in index
    • Deleted documents: removed from index

  WHEN TO RE-SYNC:
    → After uploading new documents to S3
    → After modifying existing documents
    → After updating metadata sidecar files
    → On a schedule (EventBridge rule → Lambda → StartIngestionJob)

  [EXAM RELEVANCE]
    "Documents updated in S3 but RAG returns old information"
    → StartIngestionJob not triggered. Must re-sync after changes.
```

---

## [COMMON ERROR] Knowledge Base Common Mistakes

```
ERROR 1: SYNC NOT TRIGGERED AFTER S3 UPDATE
  Symptom: Uploaded new documents to S3, but KB still returns old answers.
  Cause:   StartIngestionJob was not called after upload.
  Fix:     Trigger ingestion after EVERY data update:
    bedrock_agent.start_ingestion_job(
        knowledgeBaseId=kb_id,
        dataSourceId=ds_id
    )
  Automation: S3 event → Lambda → StartIngestionJob

ERROR 2: EMBEDDING MODEL DIMENSION ≠ VECTOR INDEX DIMENSION
  Symptom: Ingestion job fails with dimension mismatch error.
  Cause:   Embedding model outputs 1024-dim but index configured for 768-dim.
  Fix:     Match EXACTLY:
    - Titan Embed V2 → dimensions: 1024 (or 512/256)
    - Vector index → dimension: 1024 (same value)
  CHECK: embeddingModelConfiguration.dimensions == index mapping dimension

ERROR 3: IAM ROLE MISSING PERMISSIONS
  Symptom: Knowledge base creation or ingestion fails with AccessDenied.
  Cause:   KB role needs permissions to:
    - Read from S3 (s3:GetObject, s3:ListBucket)
    - Call Bedrock embedding model (bedrock:InvokeModel)
    - Write to OpenSearch Serverless (aoss:*)
  Fix:     Attach policies for all three: S3 read, Bedrock invoke, OpenSearch write.

ERROR 4: WRONG INCLUSION PREFIX
  Symptom: Some documents indexed, others missing.
  Cause:   inclusionPrefixes in S3 config doesn't match actual S3 path.
  Fix:     Verify S3 paths match exactly:
    S3 structure:  s3://bucket/documents/hr/policy.pdf
    Config prefix: "documents/"  ← matches
    Wrong prefix:  "docs/"       ← won't match

ERROR 5: QUERYING BEFORE INGESTION COMPLETES
  Symptom: Query returns 0 results or incomplete results.
  Cause:   Ingestion job still running.
  Fix:     Poll job status until COMPLETE before querying.
```

---

## [EXAM RELEVANCE] AIP-C01 Knowledge Base Patterns

```
PATTERN 1: "Simplest way to build RAG on AWS"
  → Amazon Bedrock Knowledge Bases (fully managed)

PATTERN 2: "Need to automatically sync when S3 objects change"
  → S3 event notification → Lambda → StartIngestionJob

PATTERN 3: "Want RAG with conversation history"
  → RetrieveAndGenerate with sessionId

PATTERN 4: "Need custom prompt template for RAG"
  → Retrieve API (get chunks) → build your own prompt → InvokeModel

PATTERN 5: "Multiple data sources (S3 + Confluence + web pages)"
  → Single KB with multiple data source connectors

PATTERN 6: "Data source in Confluence/SharePoint"
  → Bedrock KB data source connector (NOT custom ETL)

TRAP ANSWERS:
  ✗ "Build a custom Lambda pipeline for document processing"
    → Use Bedrock KB unless requirements explicitly need custom parsing.
  ✗ "Use SageMaker to build the RAG pipeline"
    → Bedrock KB is simpler and purpose-built for RAG.
  ✗ "Store documents in DynamoDB for RAG"
    → DynamoDB is NOT a vector store. S3 is the data source.
```

---

## Practice Questions

### Question 1

```
A company uploads new product manuals to S3 every week. Their Bedrock
Knowledge Base-powered chatbot should always have the latest information.
Users report that recently uploaded manuals are not reflected in chatbot
answers. What is the MOST likely cause and fix?

A. The embedding model needs to be retrained on new documents
B. The ingestion job was not triggered after the S3 upload — configure
   an S3 event notification to trigger a Lambda that calls StartIngestionJob
C. The vector store ran out of capacity and rejected new embeddings
D. The knowledge base needs to be recreated with the new documents

ANSWER: B

EXPLANATION:
  B is correct: Bedrock KB does NOT automatically detect S3 changes.
    You must explicitly trigger StartIngestionJob after uploading new docs.
    The automation pattern is:
      S3 PutObject event → EventBridge/S3 notification → Lambda → StartIngestionJob
    This ensures the KB syncs whenever new documents arrive.

  A is wrong: Embedding models are NOT retrained for new documents.
    The model (e.g., Titan Embed V2) converts text to vectors — it doesn't
    need retraining. Ingestion re-applies the model to new documents.

  C is wrong: OpenSearch Serverless auto-scales. Capacity issues are rare
    and would show explicit errors, not silently stale answers.

  D is wrong: KB does NOT need to be recreated. Just trigger a new
    ingestion job. The job scans for new/modified/deleted documents.
```

### Question 2

```
A developer needs to build a RAG chatbot where each response includes
links to the source documents used to generate the answer. They want
minimal code. Which approach should they use?

A. Use Retrieve API and manually extract source locations from chunk metadata
B. Use RetrieveAndGenerate API — it automatically includes citations
   with source document references in the response
C. Use InvokeModel API with a custom prompt that asks the model to cite sources
D. Build a custom pipeline with Lambda that tracks which chunks were used

ANSWER: B

EXPLANATION:
  B is correct: RetrieveAndGenerate automatically includes citations:
    response["citations"] contains:
      - retrievedReferences: the chunks used to generate the answer
      - Each reference includes: content.text and location.s3Location.uri
    This is the simplest path — one API call gets answer + citations.

  A is wrong: Retrieve API returns chunks but doesn't generate answers.
    You'd need to also call InvokeModel and manually build citations.
    Works, but more code than RetrieveAndGenerate.

  C is wrong: InvokeModel doesn't have access to the knowledge base.
    The model would be guessing at source locations, not providing real ones.

  D is wrong: This is reinventing what RetrieveAndGenerate already provides.
    Unnecessary complexity.
```

### Question 3

```
A company stores internal documentation in Confluence and product specs
in S3. They want a single RAG chatbot that can answer questions from
both sources. What is the MOST appropriate architecture?

A. Create two separate knowledge bases and build a routing layer to
   direct queries to the appropriate KB
B. Export Confluence content to S3 and create one knowledge base with
   the S3 data source
C. Create one knowledge base with two data sources — an S3 connector
   and a Confluence connector
D. Use Amazon Kendra instead of Bedrock Knowledge Bases for multi-source search

ANSWER: C

EXPLANATION:
  C is correct: A single Bedrock KB supports multiple data source connectors.
    Add both S3 and Confluence connectors to the same KB.
    Ingestion processes both sources into the same vector store.
    Queries search across all content seamlessly.
    Use metadata filtering if you need to scope results to one source.

  A is wrong: Two separate KBs add unnecessary complexity. You'd need
    a routing layer to decide which KB to query, and cross-source queries
    would need to merge results from both KBs.

  B is wrong: Exporting Confluence to S3 creates a manual ETL pipeline
    that needs ongoing maintenance. The Confluence connector handles
    this natively, staying in sync with Confluence updates.

  D is wrong: Kendra is a search service, not a RAG service. While it
    does multi-source search well, the question asks for a RAG chatbot.
    Bedrock KB with multiple connectors is the integrated RAG solution.
```

---

## Section 5 Checkpoint

```
BEFORE MOVING TO SECTION 6, VERIFY:
  □ Can draw the full KB architecture (data source → chunk → embed → store → query)
  □ Can list 5 data source connectors (S3, web crawler, Confluence, SharePoint, Salesforce)
  □ Understands Retrieve vs RetrieveAndGenerate (when to use each)
  □ Can write the full boto3 flow: create KB → create data source → start ingestion → query
  □ Knows the ingestion lifecycle and when re-sync is needed
  □ Can configure conversational RAG with sessionId
  □ Can diagnose: stale results → sync not triggered, dimension mismatch → config error
```

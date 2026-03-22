# Section 3 — Vector Store Selection and Configuration

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know what vector stores are conceptually.
> Now learn which AWS vector store to choose and how to configure index types.

---

## [WHY] Why Vector Store Selection Matters

```
YOU'VE EMBEDDED YOUR CHUNKS. NOW WHERE DO THEY LIVE?

  A vector store is a specialized database optimized for similarity search.
  Regular databases: "Find records WHERE name = 'John'"    (exact match)
  Vector stores:     "Find the 5 vectors CLOSEST to this one" (similarity)

WHY NOT JUST USE A REGULAR DATABASE?
  Similarity search on raw vectors is O(n) — check every vector.
  With 10 million chunks:
    Regular scan: compare all 10M vectors × 1024 dimensions = SLOW
    Vector index (HNSW): ~O(log n) lookups = FAST

  Vector stores build INDEXES that make similarity search practical at scale.

THE CHOICE MATTERS BECAUSE:
  Different stores have different strengths:
    - Speed (latency per query)
    - Scale (millions vs billions of vectors)
    - Features (hybrid search, filtering, managed/serverless)
    - Integration (how well it works with Bedrock KB)
    - Cost model (per-request, per-hour, serverless)

  WRONG CHOICE = performance problems, unnecessary cost, or missing features.
```

---

## [CONCEPT] AWS Vector Store Options — Decision Matrix

```
VECTOR STORE              │ TYPE         │ BEST FOR                          │ BEDROCK KB
══════════════════════════│══════════════│═══════════════════════════════════│══════════
Amazon OpenSearch         │ AWS Managed  │ Default for Bedrock KB.           │ ✅ Default
  Serverless              │ Serverless   │ Scalable, hybrid search,          │ Auto-
                          │              │ no infrastructure management.     │ create
──────────────────────────│──────────────│───────────────────────────────────│──────────
Amazon Aurora             │ AWS Managed  │ Already using RDS/Aurora.         │ ✅ Supported
  PostgreSQL (pgvector)   │ Database     │ SQL queries alongside vectors.    │ Bring your
                          │              │ Transactional consistency.        │ own
──────────────────────────│──────────────│───────────────────────────────────│──────────
Amazon Neptune            │ AWS Managed  │ Graph + vector for relationship-  │ ✅ Supported
  Analytics               │ Graph DB     │ heavy data (org charts, knowledge │
                          │              │ graphs, social networks).         │
──────────────────────────│──────────────│───────────────────────────────────│──────────
Amazon MemoryDB           │ AWS Managed  │ Ultra-low latency (microseconds). │ ✅ Supported
  for Redis               │ In-Memory    │ Caching layer + vector search.    │
                          │              │ Real-time applications.           │
──────────────────────────│──────────────│───────────────────────────────────│──────────
Pinecone                  │ Third-Party  │ Vector-native, fully managed.     │ ✅ Supported
                          │ Managed      │ High performance, simple API.     │ Bring your
                          │              │ Teams wanting dedicated vector DB.│ own
──────────────────────────│──────────────│───────────────────────────────────│──────────
MongoDB Atlas             │ Third-Party  │ Existing MongoDB users.           │ ✅ Supported
                          │ Managed      │ Document store + vector search.   │ Bring your
                          │              │ Flexible schema.                  │ own
──────────────────────────│──────────────│───────────────────────────────────│──────────

KEY INSIGHT FOR THE EXAM:
  "Which vector store with Bedrock Knowledge Bases?"
    → Default answer: Amazon OpenSearch Serverless
    → Unless the question specifically mentions existing infrastructure
      (e.g., "they already use Aurora" → Aurora pgvector)
```

---

## [ANALOGY] Choosing a Vector Store

```
YOUR ML SPECIALTY BRIDGE:
  In ML Specialty, you learned about feature stores (SageMaker Feature Store).
  Vector stores are analogous — specialized storage for a specific data type.
  Feature Store: stores feature vectors for ML training/inference.
  Vector Store: stores embedding vectors for similarity search.

THE ANALOGY:
  Choosing a vector store is like choosing a physical library for your books:

  OpenSearch Serverless  = Public library (general purpose, well-equipped, default choice)
  Aurora pgvector        = Office bookshelf (you already work there, convenient for SQL users)
  Neptune Analytics      = Library with cross-references (relationships between books matter)
  MemoryDB Redis         = Desk drawer (fastest access, limited capacity, for hot data)
  Pinecone               = Specialty bookstore (purpose-built for one thing, does it well)
  MongoDB Atlas           = Filing cabinet (flexible organization, good for mixed data)

  The "BEST" library depends on:
    → What books you have (document types)
    → How many visitors (query volume)
    → What services you need (hybrid search? graph traversal?)
    → What building you're already in (existing infrastructure)
```

---

## [CONCEPT] Index Types — HNSW, IVF, Flat

```
HOW DOES A VECTOR STORE FIND THE CLOSEST VECTORS?
  Three main indexing strategies, each with different tradeoffs.

══════════════════════════════════════════════════════════════════
INDEX TYPE: FLAT (Brute Force)
══════════════════════════════════════════════════════════════════

  HOW: Compare query vector against EVERY vector in the store.

  Query → [compare] → v1, v2, v3, v4, ... v1000000
                       ↓
           Return top K by similarity

  ✅ 100% accurate (exact nearest neighbors)
  ❌ O(n) per query — SLOW at scale
  Best for: < 10,000 vectors, or when accuracy is critical and latency doesn't matter


══════════════════════════════════════════════════════════════════
INDEX TYPE: IVF (Inverted File Index)
══════════════════════════════════════════════════════════════════

  HOW: Cluster vectors into groups. Only search the nearest clusters.

  ┌──────────────────────────────────────────────┐
  │  Cluster A        Cluster B        Cluster C │
  │  ┌──────────┐    ┌──────────┐    ┌──────────┐│
  │  │ v1, v3,  │    │ v2, v7,  │    │ v5, v6,  ││
  │  │ v8, v12  │    │ v9, v11  │    │ v10, v4  ││
  │  └──────────┘    └──────────┘    └──────────┘│
  └──────────────────────────────────────────────┘

  Query → "Closest to Cluster B" → Search only v2, v7, v9, v11

  ✅ Much faster than flat (only search relevant clusters)
  ✅ Memory efficient (store centroids + assignments)
  ❌ Approximate — may miss vectors in neighboring clusters
  ❌ Requires training step (build clusters)
  Best for: 100K-10M vectors, batch workloads


══════════════════════════════════════════════════════════════════
INDEX TYPE: HNSW (Hierarchical Navigable Small World)
══════════════════════════════════════════════════════════════════

  HOW: Build a multi-layer graph. Navigate from coarse to fine.

  Layer 3 (coarse):  A ←──→ B ←──→ C         (few nodes, long-range links)
                     │              │
  Layer 2:           A ← D → B ← E → C       (more nodes, medium links)
                     │   │   │   │   │
  Layer 1 (fine):    A D F G B H E I C J      (all nodes, short-range links)

  Query → Start at top layer → Navigate down → Find nearest at bottom

  ✅ Fast queries (O(log n) complexity)
  ✅ High recall (95-99% accuracy)
  ✅ No training step needed
  ❌ Higher memory usage (stores graph edges)
  ❌ Slower index build time
  Best for: Production workloads, low-latency requirements


COMPARISON TABLE:

  INDEX TYPE │ SPEED    │ ACCURACY │ MEMORY   │ BUILD TIME │ BEST SCALE
  ═══════════│══════════│══════════│══════════│════════════│═══════════
  Flat       │ Slowest  │ 100%     │ Low      │ None       │ < 10K
  IVF        │ Medium   │ 90-95%   │ Low-Med  │ Medium     │ 100K-10M
  HNSW       │ Fastest  │ 95-99%   │ Highest  │ Slow       │ 10K-100M+
  ───────────│──────────│──────────│──────────│────────────│───────────

  [EXAM RELEVANCE]
    "Best index type for production RAG" → HNSW (fast + accurate)
    "Most accurate search" → Flat (exact, but slow)
    OpenSearch Serverless uses HNSW by default (via FAISS or nmslib engine)
```

---

## [HANDS-ON] OpenSearch Serverless — Vector Index Setup

```python
from opensearchpy import OpenSearch, RequestsHttpConnection
from requests_aws4auth import AWS4Auth
import boto3
import json

# ── Authentication ──────────────────────────────────────────────────
session = boto3.Session()
credentials = session.get_credentials()
region = "us-east-1"

awsauth = AWS4Auth(
    credentials.access_key,
    credentials.secret_key,
    region,
    "aoss",  # aoss = Amazon OpenSearch Serverless
    session_token=credentials.token
)

# ── Connect to OpenSearch Serverless ────────────────────────────────
client = OpenSearch(
    hosts=[{"host": "your-collection.us-east-1.aoss.amazonaws.com", "port": 443}],
    http_auth=awsauth,
    use_ssl=True,
    verify_certs=True,
    connection_class=RequestsHttpConnection,
)

# ── Create Vector Index ─────────────────────────────────────────────
index_body = {
    "settings": {
        "index": {
            "knn": True,            # Enable k-NN search
            "knn.algo_param.ef_search": 512  # HNSW search parameter
        }
    },
    "mappings": {
        "properties": {
            "embedding": {
                "type": "knn_vector",
                "dimension": 1024,       # Must match embedding model
                "method": {
                    "engine": "faiss",    # FAISS or nmslib
                    "name": "hnsw",       # HNSW index type
                    "space_type": "cosinesimil",  # cosine similarity
                    "parameters": {
                        "m": 16,          # Max connections per node
                        "ef_construction": 512  # Build-time accuracy
                    }
                }
            },
            "content": {"type": "text"},          # Original chunk text
            "metadata": {
                "properties": {
                    "source": {"type": "keyword"},      # Source file
                    "department": {"type": "keyword"},   # For filtering
                    "date": {"type": "date"}             # Document date
                }
            }
        }
    }
}

client.indices.create(index="rag-index", body=index_body)


# ── Index a Document ────────────────────────────────────────────────

bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")


def get_embedding(text: str) -> list[float]:
    response = bedrock_runtime.invoke_model(
        modelId="amazon.titan-embed-text-v2:0",
        body=json.dumps({"inputText": text, "dimensions": 1024, "normalize": True})
    )
    return json.loads(response["body"].read())["embedding"]


doc = {
    "content": "Our vacation policy grants 15 days PTO for new hires.",
    "embedding": get_embedding("Our vacation policy grants 15 days PTO for new hires."),
    "metadata": {
        "source": "s3://docs/hr/vacation-policy.pdf",
        "department": "hr",
        "date": "2024-01-15"
    }
}

client.index(index="rag-index", body=doc)


# ── Search by Meaning ───────────────────────────────────────────────

query_vector = get_embedding("How much time off do new employees get?")

search_body = {
    "size": 5,
    "query": {
        "knn": {
            "embedding": {
                "vector": query_vector,
                "k": 5
            }
        }
    }
}

results = client.search(index="rag-index", body=search_body)

for hit in results["hits"]["hits"]:
    print(f"Score: {hit['_score']:.3f}")
    print(f"Content: {hit['_source']['content']}")
    print(f"Source: {hit['_source']['metadata']['source']}")
    print("---")
```

---

## [CONCEPT] HNSW Parameters — What They Mean

```
TWO KEY PARAMETERS YOU'LL SEE ON THE EXAM:

  m (max connections per node):
    Higher m → more edges → better recall BUT more memory
    Default: 16. Range: 4-64.
    Think of it as: "How many neighbors does each point link to?"

  ef_construction (build-time beam width):
    Higher ef → better index quality BUT slower build
    Default: 512. Range: 100-1000.
    Think of it as: "How carefully do we build the graph?"

  ef_search (query-time beam width):
    Higher ef → better recall per query BUT slower search
    Default: 512. Range: 100-1000.
    Think of it as: "How carefully do we search the graph?"

  RULE OF THUMB:
    ef_search ≥ k (number of results you want)
    ef_construction ≥ ef_search (build more carefully than you search)

  TRADEOFF:
    ┌─────────────────────────────────────────────┐
    │  LOWER m, ef  →  Faster, less memory, lower │
    │                   recall (miss some results) │
    │                                              │
    │  HIGHER m, ef →  Slower, more memory, higher │
    │                   recall (find more results) │
    └─────────────────────────────────────────────┘

  [EXAM RELEVANCE]
    You DON'T need to memorize specific values.
    You DO need to understand the tradeoff: accuracy vs performance.
    "Improve search accuracy" → increase ef_search
    "Reduce search latency" → decrease ef_search or use fewer dimensions
```

---

## [CONCEPT] Scaling Patterns

```
AS YOUR VECTOR COUNT GROWS, HOW DO YOU SCALE?

  PATTERN 1: SERVERLESS AUTO-SCALING (OpenSearch Serverless)
    → Automatically scales compute based on query load
    → No sharding configuration needed
    → Pay for what you use
    → Best for: variable workloads, getting started

  PATTERN 2: SHARDING (OpenSearch Managed)
    → Split index across multiple nodes
    → Each shard holds a subset of vectors
    → Queries run in parallel across shards
    → Best for: predictable, high-volume workloads

  PATTERN 3: REPLICAS
    → Duplicate shards for read throughput
    → More replicas = more concurrent queries
    → Best for: read-heavy workloads (RAG is read-heavy!)

  PATTERN 4: DIMENSION REDUCTION
    → Use lower embedding dimensions (512 instead of 1024)
    → Each vector uses less memory → more vectors fit
    → Titan Embed V2 supports 256, 512, 1024
    → Tradeoff: lower dimensions = slightly lower accuracy

  SCALING MATRIX:

  BOTTLENECK          │ SOLUTION
  ════════════════════│══════════════════════════════════
  Query latency       │ ↑ replicas, HNSW ef_search tuning
  Storage capacity    │ ↑ shards, ↓ dimensions
  Ingestion speed     │ ↑ shards, batch indexing
  Cost                │ Serverless auto-scaling, ↓ dimensions
  ────────────────────│──────────────────────────────────
```

---

## [COMMON ERROR] Vector Store Mistakes

```
ERROR 1: CHOOSING VECTOR STORE BEFORE UNDERSTANDING QUERY PATTERNS
  Symptom: Vector store doesn't support required features.
    Example: Chose Aurora pgvector, then need hybrid search → pgvector
    doesn't support native hybrid search like OpenSearch does.
  Fix: Map requirements FIRST:
    - Need hybrid search? → OpenSearch
    - Need graph relationships? → Neptune
    - Need ultra-low latency? → MemoryDB
    - Need SQL alongside vectors? → Aurora pgvector
    - Already on MongoDB? → MongoDB Atlas

ERROR 2: DIMENSION MISMATCH BETWEEN EMBEDDING MODEL AND INDEX
  Symptom: Ingestion fails or returns garbage results.
    Embedding model: Titan V2 → 1024 dimensions
    Index config:    dimension: 768
    → Ingestion fails (vector size doesn't match index schema)
  Fix: ALWAYS verify:
    embedding model output dimensions == vector index dimension config
    Titan Embed V2: 256, 512, or 1024 (configurable)
    Cohere Embed V3: 1024

ERROR 3: WRONG SIMILARITY METRIC
  Symptom: Results ranked poorly despite correct embeddings.
    Using Euclidean distance (l2) when embeddings are normalized.
    → For normalized vectors, cosine and dot product give same ranking.
    → But l2 gives different ranking.
  Fix: Use cosine similarity (cosinesimil) as default for Bedrock embeddings.
    Titan Embed V2 outputs normalized vectors → cosine is natural fit.
```

---

## [EXAM RELEVANCE] AIP-C01 Vector Store Patterns

```
PATTERN 1: "Default vector store for Bedrock KB"
  → Amazon OpenSearch Serverless (auto-created if you don't specify)

PATTERN 2: "Company already uses Aurora PostgreSQL for their application"
  → Aurora pgvector (leverage existing infrastructure)

PATTERN 3: "Need sub-millisecond vector search latency"
  → Amazon MemoryDB for Redis (in-memory)

PATTERN 4: "Need to find related entities AND similar documents"
  → Neptune Analytics (graph + vector)

PATTERN 5: "Want a fully managed, vector-native database"
  → Pinecone (third-party, but supported by Bedrock KB)

PATTERN 6: "Improve vector search accuracy"
  → Increase HNSW ef_search parameter OR use flat index (exact)

TRAP ANSWERS:
  ✗ "Use Amazon DynamoDB for vector storage"
    → DynamoDB is NOT a vector store. No similarity search support.
  ✗ "Use Amazon RDS MySQL with vectors"
    → Only Aurora PostgreSQL (pgvector) supports vector search on RDS.
  ✗ "Use Amazon S3 as the vector store"
    → S3 stores documents (data source), NOT vectors.
```

---

## Practice Questions

### Question 1

```
A startup is building a RAG application using Amazon Bedrock Knowledge
Bases. They have 50,000 documents and expect moderate query traffic.
They have no existing database infrastructure. Which vector store
should they choose?

A. Amazon Aurora PostgreSQL with pgvector extension
B. Amazon OpenSearch Serverless
C. Amazon MemoryDB for Redis
D. Self-managed Elasticsearch on EC2

ANSWER: B

EXPLANATION:
  B is correct: OpenSearch Serverless is the default choice because:
    - No existing infrastructure → no reason to deviate from default
    - Serverless → no infrastructure management (startup has limited ops)
    - Auto-scales with query traffic → handles moderate/growing load
    - Native integration with Bedrock KB (auto-create option)
    - Supports hybrid search (semantic + keyword) out of the box

  A is wrong: Aurora pgvector makes sense when you ALREADY use Aurora.
    No existing infrastructure means no reason for SQL-based approach.

  C is wrong: MemoryDB is for ultra-low latency use cases. Moderate
    traffic doesn't justify the cost of in-memory storage.

  D is wrong: Self-managed on EC2 violates the "managed/serverless
    preferred" principle. Unnecessary operational burden for a startup.
```

### Question 2

```
A company has 100 million product embeddings (1024 dimensions each) in
their vector store. Search queries take 500ms, but the requirement is
under 100ms. The search accuracy is acceptable. What should they do?

A. Switch from HNSW to flat index for faster exact search
B. Reduce embedding dimensions from 1024 to 512 and increase HNSW replicas
C. Switch from HNSW to IVF index type
D. Move all embeddings to Amazon MemoryDB for Redis

ANSWER: B

EXPLANATION:
  B is correct: Two complementary optimizations:
    1. Reduce dimensions 1024→512: Each comparison is 2× faster,
       vectors use 2× less memory (more fit in cache)
    2. Increase replicas: Distribute query load across more nodes
    Together, these reduce latency significantly while maintaining acceptable accuracy.

  A is wrong: Flat index is BRUTE FORCE — it's the SLOWEST option at scale.
    100M vectors × flat scan = much worse than 500ms.

  C is wrong: IVF is generally slower than HNSW for online queries.
    IVF is better for batch processing.

  D is wrong: 100M × 1024-dim vectors = ~400GB of vector data.
    In-memory (Redis) would be extremely expensive. Also migrating
    100M vectors is a massive operation that doesn't solve the
    fundamental latency issue.
```

### Question 3

```
A healthcare company uses Amazon Bedrock Knowledge Bases to query
patient-related documents. They need to ensure that queries from the
cardiology department only return cardiology-related documents, and
queries from oncology only return oncology-related documents. How
should they configure this?

A. Create separate vector stores for each department
B. Use metadata filtering with department attributes on each chunk
C. Create separate embedding models for each department
D. Use different chunking strategies for each department

ANSWER: B

EXPLANATION:
  B is correct: Metadata filtering is the standard approach for scoped search:
    - Each chunk gets metadata: {"department": "cardiology"}
    - Query includes filter: {"equals": {"key": "department", "value": "cardiology"}}
    - Vector search only considers chunks matching the filter
    This provides access control without infrastructure duplication.

  A is wrong: Separate vector stores = infrastructure duplication, higher cost,
    operational complexity. Metadata filtering achieves the same result with one store.

  C is wrong: Separate embedding models provide no security benefit and don't
    filter results. The embedding model converts text to vectors — it doesn't
    know about departments.

  D is wrong: Chunking strategies affect how documents are split, not which
    results are returned. Different chunking per department doesn't enforce
    access control.
```

---

## Section 3 Checkpoint

```
BEFORE MOVING TO SECTION 4, VERIFY:
  □ Can list 6 AWS-compatible vector stores and their best-fit scenarios
  □ Knows OpenSearch Serverless = default for Bedrock KB
  □ Can explain 3 index types (flat, IVF, HNSW) and their tradeoffs
  □ Understands HNSW parameters (m, ef_construction, ef_search)
  □ Can create a vector index in OpenSearch with correct dimension/engine config
  □ Knows scaling patterns (serverless, sharding, replicas, dimension reduction)
  □ Can diagnose dimension mismatch errors
```

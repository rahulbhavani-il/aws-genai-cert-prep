# Section 1 — RAG Foundations

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know embeddings, cosine similarity, and vector stores.
> Now learn the SYSTEM that uses them: Retrieval-Augmented Generation.

---

## [WHY] Why RAG Exists

```
THE THREE PROBLEMS WITH PLAIN LLMs:

  1. HALLUCINATION ON UNKNOWN TOPICS
     "What is our company's vacation policy?"
     → LLM: "Typically companies offer 2-3 weeks..."  ← MADE UP. Not YOUR company.

  2. KNOWLEDGE CUTOFF
     "What happened in the AWS re:Invent 2024 keynote?"
     → LLM: "I don't have information after my training date."

  3. NO ACCESS TO PRIVATE DATA
     "Summarize last quarter's revenue from our internal reports."
     → LLM: "I don't have access to your internal systems."

ALL THREE PROBLEMS HAVE THE SAME ROOT CAUSE:
  The model only knows what was in its training data.
  Your documents, your databases, your latest updates — INVISIBLE to it.

THE SOLUTION:
  Don't ask the model to REMEMBER your data.
  RETRIEVE it and GIVE it to the model at query time.
  This is RAG: Retrieval-Augmented Generation.
```

---

## [CONCEPT] What RAG IS

```
RAG = RETRIEVAL-AUGMENTED GENERATION

  Step 1: RETRIEVE  — Find relevant documents/chunks from your data store
  Step 2: AUGMENT   — Inject those chunks into the prompt as context
  Step 3: GENERATE  — LLM generates answer grounded in the retrieved context

THE CRITICAL INSIGHT:
  RAG doesn't change the model. It changes the INPUT to the model.
  Instead of:  "Answer this question" (naked prompt)
  You send:    "Given this context: [retrieved docs], answer this question"

  The model's answer is now GROUNDED in your actual data.
```

---

## [ANALOGY] The Open-Book Exam

```
YOUR ML SPECIALTY BRIDGE:
  In ML Specialty, you learned about inference — send input, get prediction.
  RAG modifies WHAT you send as input.

THE ANALOGY:
  PLAIN LLM = Closed-book exam.
    The student (model) can only use what's in their memory (training data).
    If they didn't study a topic? They guess. Confidently wrong = hallucination.

  RAG = Open-book exam.
    The student gets to look things up in their reference materials.
    "I'm not sure about Q3 revenue, let me check..." → flips to the right page.
    → Answer is grounded in actual source material.

  KEY PROPERTIES (same as open-book exam):
    - QUALITY OF REFERENCE MATERIAL MATTERS
      → Bad chunking = bad reference pages = bad answers
    - FINDING THE RIGHT PAGE MATTERS
      → Poor retrieval = model reads irrelevant context = bad answers
    - THE STUDENT STILL NEEDS TO BE SMART
      → Model quality still matters for synthesis and reasoning

  WHAT THIS MEANS FOR THE EXAM:
    When a question says "enterprise needs accurate answers from internal documents"
    → RAG is almost always the answer.
```

---

## [WHY] RAG vs Fine-Tuning — When to Use Each

```
CRITICAL DECISION FRAMEWORK:

  "Should I fine-tune the model or use RAG?"

  ANALOGY:
    Fine-tuning = Teaching a student a new SKILL (writing style, reasoning pattern)
    RAG         = Giving a student a TEXTBOOK (reference material to look up)

  DECISION TREE:

              ┌─────────────────────────────────────┐
              │ What does the model need?            │
              └────────────────┬────────────────────┘
                               │
              ┌────────────────┼──────────────────────┐
              ▼                ▼                       ▼
        KNOWLEDGE         BEHAVIOR/STYLE          BOTH
        "Know our data"   "Write like our brand"  "Know + Style"
              │                │                       │
              ▼                ▼                       ▼
           ┌─────┐        ┌──────────┐          ┌──────────────┐
           │ RAG │        │Fine-Tune │          │RAG + Fine-   │
           │     │        │          │          │Tune combined │
           └─────┘        └──────────┘          └──────────────┘

  DETAILED COMPARISON:

  DIMENSION          │ RAG                       │ FINE-TUNING
  ═══════════════════│═══════════════════════════│═══════════════════════
  Purpose            │ Add external knowledge    │ Change model behavior
  Data freshness     │ Real-time (re-sync)       │ Stale (must retrain)
  Setup effort       │ Medium (KB + vector store)│ High (data prep + training)
  Cost model         │ Per-query (retrieval +    │ Upfront (training) +
                     │ generation)               │ per-query (inference)
  Cites sources      │ ✅ Yes (chunk + location)  │ ❌ No (baked into weights)
  Data volume        │ Unlimited (vector store)  │ Limited (training set)
  Hallucination      │ Lower (grounded in docs)  │ Can increase if overfit
  Latency            │ +retrieval step (~200ms)  │ Same as base model
  ───────────────────│───────────────────────────│───────────────────────

  [EXAM RELEVANCE]
    "Up-to-date information"        → RAG (fine-tuning is stale)
    "Cite sources / attribution"    → RAG (fine-tuning can't cite)
    "Company writing style"         → Fine-tuning
    "Reduce hallucination on facts" → RAG
    "Domain-specific jargon"        → Fine-tuning OR RAG (depends on context)
```

---

## [CONCEPT] RAG Architecture — Two Pipelines

```
RAG HAS TWO DISTINCT PIPELINES:
  1. INGESTION PIPELINE (offline, runs periodically)
  2. QUERY PIPELINE (online, runs per user request)

══════════════════════════════════════════════════════════════
PIPELINE 1: INGESTION (Prepare Your Data)
══════════════════════════════════════════════════════════════

  ┌──────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │  Data    │    │   Chunking   │    │  Embedding   │    │ Vector Store │
  │  Source  │───▶│   Strategy   │───▶│   Model      │───▶│  (Index)     │
  │          │    │              │    │              │    │              │
  │ S3, Web, │    │ Split docs   │    │ Each chunk   │    │ Store        │
  │ Conflu-  │    │ into right-  │    │ → 1024-dim   │    │ vectors +    │
  │ ence,    │    │ sized chunks │    │ vector       │    │ metadata     │
  │ Share-   │    │ + metadata   │    │              │    │ for search   │
  │ Point    │    │              │    │              │    │              │
  └──────────┘    └──────────────┘    └──────────────┘    └──────────────┘

  KEY DECISIONS IN INGESTION:
    • Which data sources to include
    • How to chunk (fixed-size, semantic, hierarchical)
    • Which embedding model (Titan Embed V2, Cohere Embed V3)
    • Which vector store (OpenSearch, Aurora pgvector, etc.)
    • What metadata to attach to each chunk

══════════════════════════════════════════════════════════════
PIPELINE 2: QUERY (Answer User Questions)
══════════════════════════════════════════════════════════════

  ┌──────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │  User    │    │  Embed Query │    │ Vector Search│    │  Generate    │
  │  Query   │───▶│  (SAME model │───▶│  (Find top K │───▶│  Response    │
  │          │    │   as ingest) │    │   similar    │    │  (LLM +      │
  │ "What is │    │              │    │   chunks)    │    │   context)   │
  │  our     │    │ "What is..." │    │              │    │              │
  │  policy?"│    │  → [0.23,    │    │ Score: 0.92  │    │ "Based on   │
  │          │    │     -0.15,   │    │ Score: 0.87  │    │  the policy  │
  │          │    │     ...]     │    │ Score: 0.84  │    │  document..."│
  └──────────┘    └──────────────┘    └──────────────┘    └──────────────┘

  CRITICAL RULE: Query embedding model = Ingestion embedding model.
    If you embed documents with Titan V2 (1024-dim) and query with
    Cohere Embed V3 (1024-dim), the vectors are in DIFFERENT SPACES.
    Same dimension ≠ same meaning. Results will be garbage.

THE FULL RAG PROMPT (what the LLM actually sees):

  ┌─────────────────────────────────────────────────────────┐
  │  SYSTEM: You are a helpful assistant. Answer based       │
  │  ONLY on the provided context. If the answer is not     │
  │  in the context, say "I don't have that information."   │
  │                                                         │
  │  CONTEXT:                                               │
  │  [Chunk 1: "Our vacation policy grants 15 days PTO..."] │
  │  [Chunk 2: "After 3 years, employees receive 20..."]    │
  │  [Chunk 3: "PTO requests must be submitted 2 weeks..."] │
  │                                                         │
  │  USER: What is our vacation policy for new employees?    │
  └─────────────────────────────────────────────────────────┘
```

---

## [HANDS-ON] RAG — The Simplest Possible Implementation

```python
import boto3
import json

# Initialize clients
bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")


def get_embedding(text: str) -> list[float]:
    """Convert text to a 1024-dimensional vector using Titan Embed V2."""
    response = bedrock_runtime.invoke_model(
        modelId="amazon.titan-embed-text-v2:0",
        body=json.dumps({
            "inputText": text,
            "dimensions": 1024,
            "normalize": True
        })
    )
    return json.loads(response["body"].read())["embedding"]


def cosine_similarity(a: list[float], b: list[float]) -> float:
    """Calculate cosine similarity between two vectors."""
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = sum(x * x for x in a) ** 0.5
    norm_b = sum(x * x for x in b) ** 0.5
    return dot / (norm_a * norm_b)


# ── INGESTION PIPELINE (simplified: in-memory) ──────────────────────

documents = [
    "Our vacation policy grants 15 days PTO for new hires.",
    "After 3 years of service, employees receive 20 days PTO.",
    "PTO requests must be submitted at least 2 weeks in advance.",
    "The engineering team uses a 2-week sprint cycle.",
    "All code changes require peer review before merging.",
]

# Embed all documents (in production, these go into a vector store)
doc_embeddings = [(doc, get_embedding(doc)) for doc in documents]


# ── QUERY PIPELINE ──────────────────────────────────────────────────

def retrieve(query: str, top_k: int = 3) -> list[str]:
    """Retrieve the top_k most similar documents to the query."""
    query_embedding = get_embedding(query)
    scored = [
        (doc, cosine_similarity(query_embedding, emb))
        for doc, emb in doc_embeddings
    ]
    scored.sort(key=lambda x: x[1], reverse=True)
    return [doc for doc, score in scored[:top_k]]


def generate_with_context(query: str, context_chunks: list[str]) -> str:
    """Generate a response using retrieved context."""
    context = "\n".join(f"- {chunk}" for chunk in context_chunks)

    response = bedrock_runtime.converse(
        modelId="anthropic.claude-sonnet-4-20250514",
        messages=[{
            "role": "user",
            "content": [{"text": f"""Based ONLY on the following context, answer the question.
If the answer is not in the context, say "I don't have that information."

Context:
{context}

Question: {query}"""}]
        }],
        inferenceConfig={"maxTokens": 512, "temperature": 0}
    )
    return response["output"]["message"]["content"][0]["text"]


# ── FULL RAG FLOW ───────────────────────────────────────────────────

query = "What is the vacation policy for new employees?"
chunks = retrieve(query, top_k=3)
answer = generate_with_context(query, chunks)

print(f"Query: {query}")
print(f"Retrieved chunks: {chunks}")
print(f"Answer: {answer}")

# Output:
# Retrieved chunks:
#   ['Our vacation policy grants 15 days PTO for new hires.',
#    'After 3 years of service, employees receive 20 days PTO.',
#    'PTO requests must be submitted at least 2 weeks in advance.']
# Answer: Based on the policy documents, new employees receive 15 days
#   of PTO. After 3 years this increases to 20 days. PTO requests must
#   be submitted at least 2 weeks in advance.
```

---

## [CONCEPT] What Bedrock Knowledge Bases Do For You

```
THE ABOVE CODE IS MANUAL RAG. Bedrock Knowledge Bases AUTOMATE it:

  MANUAL (you build)              BEDROCK KB (managed)
  ════════════════════            ════════════════════════
  Chunk documents yourself  →     Chunking strategy config
  Call embedding API        →     Auto-embed on sync
  Push to vector store      →     Auto-store in OpenSearch
  Write search query        →     Retrieve API
  Build RAG prompt          →     RetrieveAndGenerate API
  Handle citations          →     Citations in response
  Sync on update            →     StartIngestionJob

  WHAT YOU STILL CONTROL:
    • Which data sources to connect
    • Chunking strategy (fixed, semantic, hierarchical, none)
    • Embedding model selection
    • Vector store selection (or auto-create OpenSearch)
    • Number of results, search type (semantic/hybrid)
    • Metadata filters for scoped search
    • Foundation model for generation

  [EXAM RELEVANCE]
    "Simplest way to build RAG on AWS" → Bedrock Knowledge Bases
    "Managed RAG solution" → Bedrock Knowledge Bases
    When question says "existing OpenSearch cluster" → still Bedrock KB (bring-your-own store)
```

---

## [COMMON ERROR] RAG Failure Modes

```
ERROR 1: MISMATCHED EMBEDDING MODELS
  Symptom: Retrieval returns irrelevant results despite good data.
  Cause:   Used Titan V2 for ingestion, Cohere for queries (or vice versa).
  Fix:     ALWAYS use the same model for ingestion AND query.
  Why:     Different models map text to different vector spaces.
           "vacation policy" → [0.23, -0.15, ...] in Titan
           "vacation policy" → [0.78, 0.32, ...]  in Cohere
           These vectors are NOT comparable.

ERROR 2: NO RAG GROUNDING INSTRUCTION
  Symptom: Model ignores retrieved context, answers from training data.
  Cause:   Prompt doesn't tell the model to use ONLY the context.
  Fix:     Add explicit grounding instruction:
           "Answer based ONLY on the provided context."
           "If the answer is not in the context, say so."
  Why:     Without this, the model treats context as optional.

ERROR 3: TOO FEW OR TOO MANY RETRIEVED CHUNKS
  Symptom: Answer misses key info (too few) or gets confused (too many).
  Cause:   topK set wrong for the question type.
  Fix:     Start with 3-5 chunks.
           Factual lookups → 1-3 chunks.
           Synthesis questions → 5-10 chunks.
  Why:     Too few = missing information.
           Too many = irrelevant chunks dilute the signal.
```

---

## [EXAM RELEVANCE] AIP-C01 RAG Foundation Patterns

```
PATTERN 1: "Needs up-to-date information from internal documents"
  → RAG (NOT fine-tuning — fine-tuning can't update easily)

PATTERN 2: "Reduce hallucination on company-specific topics"
  → RAG + grounding instruction + cite sources

PATTERN 3: "Model should respond in company brand voice"
  → Fine-tuning (NOT RAG — RAG adds knowledge, not style)

PATTERN 4: "Need both company knowledge AND brand voice"
  → RAG + fine-tuning combined (or RAG + detailed system prompt)

PATTERN 5: "Small amount of context, already available"
  → In-context learning (just put it in prompt — no RAG needed)

TRAP ANSWERS TO WATCH FOR:
  ✗ "Fine-tune the model with company documents"
    → Wrong when question asks for "up-to-date" or "cite sources"
  ✗ "Increase context window size"
    → Doesn't help if data doesn't fit or changes frequently
  ✗ "Use continued pre-training"
    → Much more expensive and slower than RAG for knowledge injection
```

---

## Decision Matrix — RAG vs Alternatives

```
NEED                              │ APPROACH           │ WHY
══════════════════════════════════│════════════════════│══════════════════════
< 1 page of context              │ In-context (prompt)│ Simplest, no infra
Current/changing data, 1-10K docs│ RAG                │ Fresh, cites sources
Current data, 10K+ docs          │ RAG + metadata     │ Filter for relevance
Change model writing style       │ Fine-tuning        │ Behavior, not knowledge
Domain language understanding    │ Continued pre-train│ Deep domain fluency
Knowledge + style combined       │ RAG + fine-tuning  │ Best of both
──────────────────────────────────│────────────────────│──────────────────────
```

---

## Practice Questions

### Question 1

```
A company wants to build a customer support chatbot that answers questions
about their product documentation. The documentation is updated weekly
with new features and bug fixes. Which approach should they use?

A. Fine-tune a foundation model on the product documentation
B. Use RAG with Amazon Bedrock Knowledge Bases connected to an S3 bucket
C. Use continued pre-training with the product documentation
D. Increase the model's context window to include all documentation

ANSWER: B

EXPLANATION:
  B is correct: RAG with Bedrock Knowledge Bases is the right approach because:
    - Documentation changes weekly → RAG syncs on schedule, fine-tuning requires retraining
    - Product docs = factual knowledge → RAG excels at knowledge injection
    - Can cite specific docs in the response (attribution)
    - Bedrock KB handles: chunking, embedding, storage, retrieval, generation

  A is wrong: Fine-tuning changes model BEHAVIOR, not knowledge. It's expensive
    to retrain weekly, and the model can't cite specific docs.

  C is wrong: Continued pre-training is even more expensive than fine-tuning.
    Overkill for a documentation chatbot.

  D is wrong: Even if the context window were large enough, stuffing ALL docs
    into every prompt is wasteful (cost per token) and retrieval beats
    brute-force context (model gets confused with too much irrelevant text).
```

### Question 2

```
A developer is building a RAG application. The retrieval step returns
relevant documents, but the model's responses sometimes include information
that is NOT in the retrieved documents. What is the MOST effective fix?

A. Increase the number of retrieved chunks from 3 to 20
B. Switch to a more expensive foundation model
C. Add a system prompt instruction to answer ONLY from provided context
   and implement contextual grounding checks with Guardrails
D. Fine-tune the model to only answer from context

ANSWER: C

EXPLANATION:
  C is correct: This is a GROUNDING problem — the model is using training data
    alongside context. The layered fix is:
    1. Explicit system prompt: "Answer ONLY from the provided context"
    2. Guardrails contextual grounding: score faithfulness to source material
    Together, these prevent the model from going beyond the retrieved context.

  A is wrong: More chunks means MORE irrelevant context, making the problem worse.
    The issue isn't missing information — it's the model adding unsourced info.

  B is wrong: A more expensive model doesn't solve grounding. The model might
    actually be MORE creative (worse for grounding without proper instructions).

  D is wrong: Fine-tuning CAN help but is disproportionate effort for a problem
    that's solved with prompt engineering + guardrails. Also, fine-tuned models
    can still ignore context without grounding instructions.
```

### Question 3

```
An ML engineer needs to choose between RAG and fine-tuning. The use case
requires the LLM to: (1) use a specific medical terminology writing style,
AND (2) reference the latest clinical trial results stored in a database.
What is the recommended approach?

A. RAG alone — connect the clinical trial database as a knowledge base
B. Fine-tuning alone — train the model on medical writing examples and trial data
C. Fine-tuning for medical writing style + RAG for clinical trial data retrieval
D. Continued pre-training on all medical literature

ANSWER: C

EXPLANATION:
  C is correct: This is a TWO-PART requirement:
    1. "Medical terminology writing style" → BEHAVIOR change → fine-tuning
    2. "Latest clinical trial results" → KNOWLEDGE that changes → RAG
    Neither alone satisfies both requirements.

  A is wrong: RAG adds knowledge but doesn't change writing style. The model
    would retrieve correct data but not present it in proper medical style.

  B is wrong: Fine-tuning alone can't keep up with "latest" trial results.
    Fine-tuned knowledge is frozen at training time.

  D is wrong: Continued pre-training teaches domain language but doesn't
    provide latest trial results (same staleness problem as fine-tuning)
    and is extremely expensive.
```

---

## Section 1 Checkpoint

```
BEFORE MOVING TO SECTION 2, VERIFY:
  □ Can explain 3 problems RAG solves (hallucination, cutoff, private data)
  □ Can use the "open-book exam" analogy naturally
  □ Can draw the two-phase RAG pipeline (ingestion + query)
  □ Knows when to use RAG vs fine-tuning vs in-context (decision tree)
  □ Can explain why embedding models must match between ingestion and query
  □ Understands what Bedrock KB automates vs what you still control
```

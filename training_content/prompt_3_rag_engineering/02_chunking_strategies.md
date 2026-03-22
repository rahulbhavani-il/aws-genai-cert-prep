# Section 2 — Chunking Strategies

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know embeddings represent meaning in vector space.
> Now learn how document PREPARATION determines whether retrieval succeeds or fails.

---

## [WHY] Why Chunking Matters

```
THE FUNDAMENTAL PROBLEM:

  Documents can be very long: 100+ pages, thousands of paragraphs.
  Embedding an ENTIRE document into one vector?

  → Everything gets averaged out into one "meaning."
  → Specific details become invisible to search.

  ANALOGY: Describing a whole textbook with one GPS coordinate.
    "This book covers: love, war, economics, cooking, space travel..."
    → If you search for "recipes," this vague coordinate won't match.

  SOLUTION: CHUNK the document into smaller pieces.
    Each chunk gets its OWN embedding → its OWN GPS coordinate.
    Search finds the SPECIFIC chunk that answers the question.

  THEREFORE:
    YOUR CHUNKS DETERMINE YOUR RETRIEVAL QUALITY.
    Bad chunks → bad retrieval → bad RAG answers.
    Good chunks → good retrieval → good RAG answers.

  The model is only as good as the context it receives.
  The context is only as good as the chunks that were retrieved.
  The chunks are only as good as the chunking strategy you chose.
```

---

## [CONCEPT] Chunking Strategies — Overview

```
STRATEGY           │ HOW IT WORKS                      │ BEST FOR
═══════════════════│═══════════════════════════════════│══════════════════════
Fixed-Size         │ Split every N tokens/chars        │ Simple baseline,
                   │ with overlap                      │ predictable sizes
───────────────────│───────────────────────────────────│──────────────────────
Hierarchical       │ Parent chunks + child chunks      │ Long documents,
                   │ (retrieve child, include parent)  │ need broad + precise
───────────────────│───────────────────────────────────│──────────────────────
Semantic           │ Split where meaning changes       │ Mixed-topic docs,
                   │ (sentence similarity boundaries)  │ highest quality
───────────────────│───────────────────────────────────│──────────────────────
No Chunking        │ Embed entire document as-is       │ Small docs, FAQs,
                   │                                   │ structured records
───────────────────│───────────────────────────────────│──────────────────────
```

---

## [CONCEPT] Fixed-Size Chunking

```
HOW IT WORKS:
  Split document into chunks of fixed token/character count.
  Add OVERLAP between chunks so concepts at boundaries aren't lost.

  Document: [========================================]
  Chunk 1:  [=========]
  Chunk 2:       [=========]     ← overlap region
  Chunk 3:            [=========]
  Chunk 4:                 [=========]

  PARAMETERS:
    chunk_size:  Number of tokens/characters per chunk (e.g., 300 tokens)
    overlap:     Number of tokens shared between adjacent chunks (e.g., 60 tokens)

  RECOMMENDED DEFAULTS (Bedrock KB):
    chunk_size = 300 tokens (~1200 characters)
    overlap    = 20% of chunk_size (~60 tokens)

WHY OVERLAP?
  Without overlap, a concept at the boundary SPLITS:
    Chunk 1: "...The service uses AES-256 encryption to protect"
    Chunk 2: "data in transit and at rest. All keys are managed..."
    → Searching "encryption policy" might miss this if split mid-sentence.

  With overlap:
    Chunk 1: "...AES-256 encryption to protect data in transit and at rest."
    Chunk 2: "...to protect data in transit and at rest. All keys are managed..."
    → Both chunks contain the complete concept.

TRADEOFFS:
  ✅ Simple, predictable, fast
  ✅ Good baseline that works for most document types
  ❌ Unaware of document structure (may split mid-paragraph or mid-concept)
  ❌ All chunks same size regardless of content density
```

### [HANDS-ON] Fixed-Size Chunking Implementation

```python
def chunk_fixed_size(
    text: str,
    chunk_size: int = 1000,
    overlap: int = 200
) -> list[str]:
    """Split text into overlapping fixed-size chunks."""
    chunks = []
    start = 0
    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap  # Step back by overlap amount
    return chunks


# Example usage
document = open("company_policy.txt").read()  # Long document
chunks = chunk_fixed_size(document, chunk_size=1000, overlap=200)

print(f"Document: {len(document)} chars → {len(chunks)} chunks")
# Document: 15000 chars → 19 chunks (with 200-char overlap)
```

---

## [CONCEPT] Hierarchical Chunking

```
HOW IT WORKS:
  Create TWO levels of chunks: parent (broad context) + child (specific detail).

  ┌─────────────────────────────────────────────────────────────┐
  │  PARENT CHUNK (large — e.g., full section)                  │
  │  "Chapter 3: Employee Benefits — Vacation, Health, 401k..." │
  │                                                             │
  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
  │  │ CHILD CHUNK  │  │ CHILD CHUNK  │  │ CHILD CHUNK  │      │
  │  │ "Vacation:   │  │ "Health:     │  │ "401k: The   │      │
  │  │ 15 days PTO  │  │ PPO and HMO  │  │ company      │      │
  │  │ for new..."  │  │ options..."  │  │ matches..."  │      │
  │  └──────────────┘  └──────────────┘  └──────────────┘      │
  └─────────────────────────────────────────────────────────────┘

  RETRIEVAL STRATEGY:
    Step 1: Search matches CHILD chunk ("15 days PTO for new...")
    Step 2: Return PARENT chunk to the LLM (broader context)

  WHY THIS WORKS:
    → Child precision: specific match on "vacation policy"
    → Parent context: LLM sees the whole Benefits section, not just the PTO line
    → Solves the "chunk lost context" problem

BEDROCK KB HIERARCHICAL CHUNKING CONFIG:
  Two-tier: parent (max 1500 tokens) + child (max 300 tokens)
  Overlap: configured separately for parent and child layers

TRADEOFFS:
  ✅ Best of both worlds: precise matching + broad context
  ✅ Handles long documents with complex structure well
  ❌ More complex to configure
  ❌ Parent chunks use more tokens in the generation prompt
  ❌ Requires documents with clear structural hierarchy
```

---

## [CONCEPT] Semantic Chunking

```
HOW IT WORKS:
  Split where MEANING changes, not at fixed intervals.

  PROCESS:
    1. Split document into sentences
    2. Embed each sentence
    3. Compare consecutive sentence embeddings
    4. Where similarity DROPS sharply → that's a chunk boundary

  VISUAL:
    Sentence:   S1  S2  S3  S4  S5  S6  S7  S8  S9
    Similarity: ── 0.92 0.88 0.91 │0.34│ 0.87 0.90 │0.29│ 0.85
                                   ↑                   ↑
                              CHUNK BREAK          CHUNK BREAK
                          (topic changed!)     (topic changed!)

    Result:
      Chunk 1: [S1, S2, S3, S4]  ← Same topic
      Chunk 2: [S5, S6, S7]      ← Different topic
      Chunk 3: [S8, S9]          ← Another topic

  WHY THIS WORKS:
    → Chunks contain COHERENT thoughts (not split mid-concept)
    → Each chunk's embedding accurately represents ONE topic
    → Retrieval is more precise because chunks are topically focused

BEDROCK KB SEMANTIC CHUNKING:
  Available as a built-in strategy.
  Uses the embedding model to detect topic boundaries.
  Configuration:
    - max_tokens: maximum tokens per chunk
    - buffer_size: number of surrounding sentences to consider
    - breakpoint_percentile_threshold: how sharp the similarity drop must be

TRADEOFFS:
  ✅ Highest quality chunks (topic-coherent)
  ✅ No arbitrary splits mid-concept
  ✅ Variable chunk sizes match content density
  ❌ Slower ingestion (requires embedding every sentence during chunking)
  ❌ More expensive (extra embedding calls during ingestion)
  ❌ Chunk sizes are unpredictable
```

---

## [CONCEPT] No Chunking

```
WHEN TO USE:
  When documents are ALREADY the right size — chunking would destroy them.

  EXAMPLES:
    - FAQ items (question + answer = already a chunk)
    - Structured records (each JSON object = one entry)
    - Short emails or messages
    - Database rows exported as text

  BEDROCK KB: Select "No chunking" → each file = one chunk.

TRADEOFFS:
  ✅ Preserves original document structure perfectly
  ✅ No risk of splitting related content
  ❌ Only works for small, self-contained documents
  ❌ Large files = one huge vector = imprecise search
```

---

## [CONCEPT] Chunk Size Tradeoffs

```
THE FUNDAMENTAL TENSION:

  SMALLER CHUNKS (100-200 tokens)
    ✅ More precise retrieval (each chunk = narrow topic)
    ✅ Fewer irrelevant tokens in context
    ❌ Lose surrounding context
    ❌ More chunks to store and search
    ❌ "It increased 50%" — 50% of WHAT?

  LARGER CHUNKS (500-1000 tokens)
    ✅ More context preserved
    ✅ Chunks are more self-contained
    ❌ Less precise retrieval (chunk covers multiple topics)
    ❌ More irrelevant tokens in context

  SWEET SPOT:
    ┌──────────────────────────────────────────────────┐
    │  300-500 tokens with 10-20% overlap              │
    │  = Good balance of precision and context          │
    │  = Bedrock KB default is 300 tokens, 20% overlap │
    └──────────────────────────────────────────────────┘

  ADJUST BASED ON:
    Document type        │ Recommendation
    ═════════════════════│═════════════════════════
    FAQs, short entries  │ No chunking (already small)
    Technical manuals    │ 300-500 tokens, semantic
    Legal contracts      │ Hierarchical (clause + section)
    Log files            │ Fixed 200-300 tokens
    Research papers      │ Semantic (topic-aware)
    Mixed document types │ Semantic (adapts to content)
```

---

## [CONCEPT] Matching Strategy to Document Type

```
DOCUMENT TYPE          │ STRATEGY         │ WHY
═══════════════════════│══════════════════│═════════════════════════════════
FAQ / Q&A pairs        │ No chunking OR   │ Each Q&A is self-contained.
                       │ Semantic          │ Splitting breaks the answer.
───────────────────────│──────────────────│─────────────────────────────────
Legal contracts        │ Hierarchical     │ Need clause-level precision BUT
                       │                  │ section-level context for meaning.
───────────────────────│──────────────────│─────────────────────────────────
Technical manuals      │ Semantic         │ Topics vary in length. Semantic
                       │                  │ boundaries match section breaks.
───────────────────────│──────────────────│─────────────────────────────────
Log files / CSV        │ Fixed-size       │ Uniform structure. No natural
                       │                  │ topic boundaries to detect.
───────────────────────│──────────────────│─────────────────────────────────
Research papers        │ Semantic         │ Abstract, methods, results have
                       │                  │ different densities. Semantic adapts.
───────────────────────│──────────────────│─────────────────────────────────
Chat transcripts       │ Fixed-size       │ Conversation flows continuously.
                       │ (with overlap)   │ Overlap preserves turn context.
───────────────────────│──────────────────│─────────────────────────────────
Mixed / unknown        │ Semantic         │ Most adaptive. Handles varying
                       │                  │ content types within one corpus.
───────────────────────│──────────────────│─────────────────────────────────

[EXAM RELEVANCE]
  When a question describes the document type, use this matrix.
  Default safe answer: Semantic chunking (works well for most types).
  "Fixed-size" is correct when documents are uniform/structured.
  "Hierarchical" is correct when question mentions "context" + "precision."
```

---

## [HANDS-ON] Bedrock KB Chunking Configuration

```python
import boto3

bedrock_agent = boto3.client("bedrock-agent", region_name="us-east-1")

# ── OPTION 1: Fixed-Size Chunking ──────────────────────────────────

fixed_size_config = {
    "chunkingConfiguration": {
        "chunkingStrategy": "FIXED_SIZE",
        "fixedSizeChunkingConfiguration": {
            "maxTokens": 300,       # tokens per chunk
            "overlapPercentage": 20  # 20% overlap between chunks
        }
    }
}

# ── OPTION 2: Semantic Chunking ────────────────────────────────────

semantic_config = {
    "chunkingConfiguration": {
        "chunkingStrategy": "SEMANTIC",
        "semanticChunkingConfiguration": {
            "maxTokens": 300,
            "bufferSize": 0,             # sentences before/after to consider
            "breakpointPercentileThreshold": 95  # similarity drop threshold
        }
    }
}

# ── OPTION 3: Hierarchical Chunking ───────────────────────────────

hierarchical_config = {
    "chunkingConfiguration": {
        "chunkingStrategy": "HIERARCHICAL",
        "hierarchicalChunkingConfiguration": {
            "levelConfigurations": [
                {"maxTokens": 1500},  # Parent chunk: broad context
                {"maxTokens": 300}    # Child chunk: precise match
            ],
            "overlapTokens": 60  # Overlap between child chunks
        }
    }
}

# ── OPTION 4: No Chunking ─────────────────────────────────────────

no_chunking_config = {
    "chunkingConfiguration": {
        "chunkingStrategy": "NONE"  # Each file = one chunk
    }
}

# ── Apply to Data Source ───────────────────────────────────────────
# Used when creating a data source for a Knowledge Base:

response = bedrock_agent.create_data_source(
    knowledgeBaseId="KB_ID_HERE",
    name="company-docs",
    dataSourceConfiguration={
        "type": "S3",
        "s3Configuration": {
            "bucketArn": "arn:aws:s3:::my-rag-documents"
        }
    },
    vectorIngestionConfiguration=semantic_config  # ← chunking goes here
)
```

---

## [COMMON ERROR] Chunking Pitfalls

```
PITFALL 1: CHUNKS TOO SMALL (< 100 tokens)
  Symptom: Retrieved chunks are too vague to be useful.
    Chunk retrieved: "It increased 50% year-over-year."
    → 50% of WHAT? Which year? Which business unit?
  Fix: Increase chunk size to 300-500 tokens.
  Rule: Each chunk should be self-contained enough to understand.

PITFALL 2: CHUNKS TOO LARGE (> 1000 tokens)
  Symptom: Retrieval seems OK but answers are vague or miss details.
    Chunk retrieved: 2-page section about "all employee benefits"
    → Model picks up on vacation policy BUT also gets distracted
      by health insurance, 401k, gym membership details in same chunk.
  Fix: Reduce chunk size to 300-500 tokens.
  Rule: Each chunk should cover ONE topic, not multiple.

PITFALL 3: NO OVERLAP — CONCEPTS SPLIT AT BOUNDARIES
  Symptom: Searching for a concept fails even though it's in the document.
    Chunk 1: "...The service uses AES-256 encryption to protect"
    Chunk 2: "data in transit and at rest. All keys are managed..."
    → "encryption policy" matches neither chunk strongly.
  Fix: Add 10-20% overlap between chunks.

PITFALL 4: ONE-SIZE-FITS-ALL STRATEGY
  Symptom: Great results for some document types, terrible for others.
    Using fixed-size chunking on a FAQ document:
    → Splits Q&A pairs across chunks. Answers lose their questions.
  Fix: Match chunking strategy to document type (see matrix above).
  Best: If you have mixed types, use semantic chunking as default.

PITFALL 5: NO METADATA PRESERVED
  Symptom: Chunk says "Revenue: $5M" but you don't know which department.
  Cause: Chunk was stripped of its source context (file, section, date).
  Fix: Attach metadata to each chunk (source file, section, date, department).
  Bedrock KB: Use .metadata.json sidecar files in S3.
```

---

## [EXAM RELEVANCE] AIP-C01 Chunking Patterns

```
PATTERN 1: "Documents have varying structure and topics"
  → Semantic chunking (adapts to content boundaries)

PATTERN 2: "Legal documents need clause-level precision with section context"
  → Hierarchical chunking (child = clause, parent = section)

PATTERN 3: "FAQ documents — retrieval returns partial answers"
  → No chunking (each FAQ = self-contained) or semantic chunking

PATTERN 4: "Improve retrieval quality for RAG application"
  → Check chunking strategy FIRST (most common root cause of poor RAG)

PATTERN 5: "Structured data / uniform log files"
  → Fixed-size chunking (uniform structure → fixed splits work fine)

TRAP ANSWERS:
  ✗ "Increase embedding model dimensions"
    → Wrong. Chunking quality > embedding dimensions.
  ✗ "Use a larger foundation model for generation"
    → Wrong if the problem is retrieval (chunking), not generation.
  ✗ "Reduce chunk overlap to save storage"
    → Overlap is cheap. Losing context at boundaries is expensive.
```

---

## Practice Questions

### Question 1

```
A company uses Amazon Bedrock Knowledge Bases for a RAG application.
Users report that answers about specific contract clauses are often
incomplete — they get the clause text but miss important definitions
from earlier in the contract. What chunking strategy should they use?

A. Fixed-size chunking with 500-token chunks and no overlap
B. Semantic chunking with a high breakpoint threshold
C. Hierarchical chunking with parent chunks covering full sections
   and child chunks at clause level
D. No chunking — embed each contract as a single document

ANSWER: C

EXPLANATION:
  C is correct: Hierarchical chunking solves exactly this problem:
    - Child chunks match on specific clauses (precision)
    - Parent chunks include the surrounding section (definitions, context)
    - The LLM sees both the matching clause AND its surrounding context

  A is wrong: Fixed-size with no overlap will split mid-clause and
    provide NO surrounding context from other parts of the section.

  B is wrong: Semantic chunking creates topically coherent chunks, but
    doesn't provide parent context. The clause chunk still won't include
    definitions from elsewhere in the section.

  D is wrong: A full contract as one chunk = one vector that averages
    ALL content. Searching for a specific clause matches weakly against
    the entire document vector.
```

### Question 2

```
A developer is configuring chunking for a knowledge base that contains
a mix of FAQ documents (50-200 words each), technical manuals (10-50 pages),
and CSV data exports. Different chunking strategies are needed for
different document types. What is the BEST approach?

A. Use fixed-size chunking with 300 tokens — it works for all types
B. Create separate knowledge bases, each with the optimal chunking strategy
   for its document type
C. Use semantic chunking for everything — it automatically adapts
D. Use no chunking for all documents and increase the number of results

ANSWER: B

EXPLANATION:
  B is correct: Different document types require different strategies:
    - FAQs → No chunking (already small, self-contained)
    - Technical manuals → Semantic chunking (varying topics)
    - CSV exports → Fixed-size (uniform structure)
    Creating separate KBs lets you optimize each independently.
    You can query multiple KBs and merge results.

  A is wrong: Fixed-size breaks FAQ Q&A pairs and ignores the semantic
    boundaries in technical manuals.

  C is wrong: Semantic chunking works poorly on CSVs (no natural topic
    boundaries) and is unnecessary overhead for small FAQs.

  D is wrong: No chunking on 50-page manuals = huge vectors that lose
    all specificity. More results won't fix imprecise vectors.
```

### Question 3

```
A RAG application retrieves chunks that contain the right keywords
but miss the conceptual meaning of the query. For example, searching
"employee onboarding process" returns chunks about "employee data entry
process" and "onboarding new servers" instead of the actual onboarding
guide. What is the MOST likely root cause?

A. The embedding model dimensions are too low
B. The chunking strategy is splitting semantic concepts across chunks
C. The vector store does not support semantic search
D. The retrieval is using keyword-only search instead of semantic search

ANSWER: D

EXPLANATION:
  D is correct: The symptoms describe keyword matching, not semantic matching:
    - "employee data entry process" matches on "employee" + "process"
    - "onboarding new servers" matches on "onboarding"
    These are keyword matches, not meaning matches. Semantic search would
    understand that "employee onboarding process" means workplace induction,
    not server deployment or data entry.

  A is wrong: Low dimensions reduce precision slightly but don't cause
    keyword-style matching behavior.

  B is wrong: If chunks were split badly, you'd get partial matches on
    the RIGHT content, not matches on the WRONG content entirely.

  C is wrong: If the vector store is being used with embeddings, it IS
    doing semantic search. The issue is the search type configuration, not
    the store capability.
```

---

## Section 2 Checkpoint

```
BEFORE MOVING TO SECTION 3, VERIFY:
  □ Can explain why chunking quality determines RAG quality
  □ Can describe 4 strategies: fixed-size, hierarchical, semantic, no-chunking
  □ Knows the sweet spot (300-500 tokens, 10-20% overlap)
  □ Can match chunking strategy to document type using the matrix
  □ Can configure all 4 strategies in Bedrock KB (boto3)
  □ Knows 5 common chunking pitfalls and their fixes
```

# Section 6 — Advanced RAG Patterns

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know model evaluation (precision, recall, F1).
> Now learn RAG-specific evaluation metrics and advanced retrieval patterns.

---

## [WHY] Why Advanced RAG Exists

```
NAIVE RAG (what we built in Sections 1-5):
  Query → Embed → Search → Top K chunks → LLM → Answer

THIS WORKS FOR SIMPLE QUESTIONS. IT FAILS ON:

  1. COMPLEX QUESTIONS
     "Compare our 2023 and 2024 revenue and explain the growth factors"
     → Single retrieval finds 2024 OR 2023, rarely BOTH

  2. AMBIGUOUS QUERIES
     "Tell me about the policy"
     → Which policy? HR? Security? Deployment?
     → Retrieves random policies, answers incoherently

  3. MULTI-HOP REASONING
     "Which team lead manages the engineer who wrote the auth module?"
     → Requires: find auth module → find its engineer → find their team lead
     → Single retrieval can't chain these lookups

  4. CONTEXT-POOR CHUNKS
     "Revenue increased 15% year-over-year."
     → 15% of WHAT? Which year? Which business unit?
     → Chunk lost its document context during chunking

  ADVANCED RAG = patterns that solve these edge cases.
  Not a replacement for naive RAG — LAYERS on top of it.
```

---

## [CONCEPT] Contextual Retrieval

```
THE PROBLEM:
  When chunks are separated from their parent document, they lose context.

  Original document: "Q3 2024 Financial Report — North America Commercial"
  Chunk after splitting: "Revenue increased 15% year-over-year."

  → 15% of what? Which region? Which quarter?
  → The embedding of this chunk captures "revenue increase" but NOT the
     specific context (Q3, 2024, North America, Commercial).

THE SOLUTION — CONTEXTUAL RETRIEVAL:
  Before embedding, prepend document-level context to each chunk.

  BEFORE:
    Chunk: "Revenue increased 15% year-over-year."

  AFTER (with context):
    Chunk: "From the Q3 2024 Financial Report, North America Commercial
            segment: Revenue increased 15% year-over-year."

  → The embedding NOW captures BOTH the content AND its context.
  → Retrieval is far more precise.

HOW TO GENERATE THE CONTEXT PREFIX:
  Use an LLM to analyze each chunk in the context of its source document.

  Prompt:
    "You are given a document and a chunk extracted from it.
     Write a 1-2 sentence context that would help someone understand
     where this chunk comes from and what it's about.
     Only include factual context, no interpretation."

  Document: [full document or section title + surrounding text]
  Chunk: [the chunk being processed]

  → Output: "This chunk is from the Q3 2024 Financial Report,
             specifically the North America Commercial revenue section."
```

### [HANDS-ON] Contextual Retrieval Implementation

```python
import boto3
import json

bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")


def generate_chunk_context(document_title: str, chunk_text: str) -> str:
    """Use an LLM to generate context for a chunk."""
    response = bedrock_runtime.converse(
        modelId="anthropic.claude-sonnet-4-20250514",
        messages=[{
            "role": "user",
            "content": [{"text": f"""You are given a document title and a chunk from that document.
Write a concise 1-2 sentence context prefix that identifies where this 
chunk comes from (document, section, topic). Only state facts, no interpretation.

Document title: {document_title}
Chunk: {chunk_text}

Context prefix:"""}]
        }],
        inferenceConfig={"maxTokens": 100, "temperature": 0}
    )
    return response["output"]["message"]["content"][0]["text"]


def add_context_to_chunks(
    document_title: str,
    chunks: list[str]
) -> list[str]:
    """Prepend contextual prefix to each chunk before embedding."""
    contextualized = []
    for chunk in chunks:
        context = generate_chunk_context(document_title, chunk)
        contextualized.append(f"{context}\n\n{chunk}")
    return contextualized


# Example usage
doc_title = "Q3 2024 Financial Report — North America"
chunks = [
    "Revenue increased 15% year-over-year.",
    "Operating margins expanded to 23.4%, up from 21.1%.",
    "Customer acquisition costs decreased by $12 per customer.",
]

contextualized_chunks = add_context_to_chunks(doc_title, chunks)
# Each chunk now has a context prefix:
# "From the Q3 2024 Financial Report covering North America operations.
#  Revenue increased 15% year-over-year."

# Now embed these contextualized chunks → store in vector store
# Retrieval will be much more precise because embeddings encode context
```

---

## [CONCEPT] Query Decomposition

```
THE PROBLEM:
  Complex questions require information from MULTIPLE parts of your data.

  "Compare our Q3 and Q4 2024 revenue and identify the top growth driver."

  Single retrieval: finds EITHER Q3 or Q4 docs, not both.
  → Incomplete context → incomplete or wrong answer.

THE SOLUTION — QUERY DECOMPOSITION:
  Break the complex question into simpler sub-queries.
  Retrieve for EACH sub-query separately.
  Combine all retrieved chunks.
  Generate from the combined context.

  ┌───────────────────────────────────────────────────┐
  │ Original: "Compare Q3 and Q4 2024 revenue and     │
  │           identify top growth driver"              │
  └───────────────────────┬───────────────────────────┘
                          │
           ┌──────────────┼──────────────┐
           ▼              ▼              ▼
    ┌────────────┐ ┌────────────┐ ┌──────────────┐
    │ Sub-query 1│ │ Sub-query 2│ │ Sub-query 3  │
    │ "Q3 2024   │ │ "Q4 2024   │ │ "2024 growth │
    │  revenue"  │ │  revenue"  │ │  drivers"    │
    └─────┬──────┘ └─────┬──────┘ └──────┬───────┘
          │              │               │
          ▼              ▼               ▼
    [Retrieve 5]   [Retrieve 5]    [Retrieve 5]
          │              │               │
          └──────────────┼───────────────┘
                         │
                  ┌──────▼──────┐
                  │ Merge all   │
                  │ chunks      │
                  │ (deduplicate)│
                  └──────┬──────┘
                         ▼
                  ┌──────────────┐
                  │ Generate     │
                  │ answer from  │
                  │ all context  │
                  └──────────────┘
```

### [HANDS-ON] Query Decomposition Implementation

```python
def decompose_query(complex_query: str) -> list[str]:
    """Break a complex query into simpler sub-queries using an LLM."""
    response = bedrock_runtime.converse(
        modelId="anthropic.claude-sonnet-4-20250514",
        messages=[{
            "role": "user",
            "content": [{"text": f"""Break the following complex question into 2-4 simpler
sub-questions that each target a specific piece of information.
Return ONLY the sub-questions, one per line, no numbering.

Complex question: {complex_query}

Sub-questions:"""}]
        }],
        inferenceConfig={"maxTokens": 200, "temperature": 0}
    )
    sub_queries = response["output"]["message"]["content"][0]["text"].strip().split("\n")
    return [q.strip() for q in sub_queries if q.strip()]


def multi_query_retrieve(
    sub_queries: list[str],
    kb_id: str,
    results_per_query: int = 5
) -> list[dict]:
    """Retrieve from KB for each sub-query and merge results."""
    all_chunks = {}  # Use dict to deduplicate by content

    for query in sub_queries:
        response = bedrock_agent_runtime.retrieve(
            knowledgeBaseId=kb_id,
            retrievalQuery={"text": query},
            retrievalConfiguration={
                "vectorSearchConfiguration": {
                    "numberOfResults": results_per_query,
                    "overrideSearchType": "HYBRID"
                }
            }
        )
        for result in response["retrievalResults"]:
            text = result["content"]["text"]
            if text not in all_chunks:  # Deduplicate
                all_chunks[text] = result

    return list(all_chunks.values())


# Full pipeline
complex_question = (
    "Compare our Q3 and Q4 2024 revenue and identify the top growth driver."
)

sub_queries = decompose_query(complex_question)
# ["What was the Q3 2024 revenue?",
#  "What was the Q4 2024 revenue?",
#  "What were the main growth drivers in 2024?"]

all_chunks = multi_query_retrieve(sub_queries, kb_id="YOUR_KB_ID")
# Now generate answer using ALL retrieved chunks as context
```

---

## [CONCEPT] Multi-Step RAG (Iterative Retrieval)

```
THE PROBLEM:
  Some questions require CHAINING retrievals — the answer to one
  retrieval informs the NEXT retrieval.

  "Which team lead manages the engineer who wrote the auth module?"

  Step 1: Retrieve → "Auth module was written by Sarah Chen"
  Step 2: Retrieve → "Sarah Chen is on the Platform team"
  Step 3: Retrieve → "Platform team lead is Alex Kumar"
  Answer: "Alex Kumar"

  NO SINGLE RETRIEVAL CAN ANSWER THIS.

MULTI-STEP RAG PATTERN:

  ┌──────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐
  │ Question │───▶│ Retrieve (1) │───▶│ Retrieve (2) │───▶│ Generate │
  │          │    │ "auth module │    │ "Sarah Chen  │    │ combined │
  │          │    │  author?"    │    │  team lead?" │    │ answer   │
  └──────────┘    └──────────────┘    └──────────────┘    └──────────┘
                   → Sarah Chen        → Alex Kumar

  The LLM DECIDES what to retrieve next based on intermediate results.
  This is where RAG meets AGENTS — the agent's reasoning loop drives
  multi-step retrieval.

  [EXAM RELEVANCE]
    "Complex query requiring multiple lookups" → Multi-step RAG
    "Agent with knowledge base" → Agent decides when/what to retrieve
    This connects to Prompt 2 (Agentic AI) — agents use RAG as a tool.
```

---

## [CONCEPT] Contextual Grounding with Guardrails

```
THE PROBLEM:
  Even with good retrieval, the LLM might:
    - Add information NOT in the retrieved context (hallucination)
    - Ignore the retrieved context and use training data
    - Synthesize an answer that misrepresents the sources

CONTEXTUAL GROUNDING = automated check that the LLM's response
  is FAITHFUL to the provided context and RELEVANT to the query.

TWO SCORES:

  FAITHFULNESS (0.0 - 1.0):
    "Is every claim in the response supported by the retrieved context?"
    High faithfulness = response only contains info from the sources.
    Low faithfulness = response adds unsourced claims.

  RELEVANCE (0.0 - 1.0):
    "Does the response actually answer the user's question?"
    High relevance = response addresses the query directly.
    Low relevance = response is about the sources but doesn't answer the question.

IMPLEMENTATION IN BEDROCK GUARDRAILS:

  ┌──────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐
  │ RAG      │    │ LLM          │    │ GUARDRAILS   │    │ User     │
  │ Context  │───▶│ Generates    │───▶│ Checks:      │───▶│ Sees     │
  │ + Query  │    │ Response     │    │ Faithfulness  │    │ Verified │
  │          │    │              │    │ Relevance     │    │ Response │
  └──────────┘    └──────────────┘    └──────────────┘    └──────────┘
                                       ↓ If below threshold:
                                       BLOCK response, return fallback.
```

### [HANDS-ON] Contextual Grounding Configuration

```python
import boto3

bedrock = boto3.client("bedrock", region_name="us-east-1")

# Create guardrail with contextual grounding
guardrail_response = bedrock.create_guardrail(
    name="rag-grounding-guardrail",
    description="Ensures RAG responses are grounded in retrieved context",
    contextualGroundingPolicyConfig={
        "filtersConfig": [
            {
                "type": "GROUNDING",
                "threshold": 0.7  # Minimum faithfulness score (0.0-1.0)
            },
            {
                "type": "RELEVANCE",
                "threshold": 0.7  # Minimum relevance score (0.0-1.0)
            }
        ]
    },
    blockedInputMessaging="I cannot process this request.",
    blockedOutputsMessaging=(
        "I cannot provide a verified answer based on the available information. "
        "Please rephrase or ask about a topic covered in our documentation."
    )
)

guardrail_id = guardrail_response["guardrailId"]
guardrail_version = guardrail_response["version"]

# Apply to RetrieveAndGenerate
response = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is our vacation policy?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": kb_id,
            "modelArn": (
                "arn:aws:bedrock:us-east-1::foundation-model/"
                "anthropic.claude-sonnet-4-20250514"
            ),
            "generationConfiguration": {
                "guardrailConfiguration": {
                    "guardrailId": guardrail_id,
                    "guardrailVersion": guardrail_version
                }
            }
        }
    }
)

# If faithfulness < 0.7 or relevance < 0.7:
#   Response is BLOCKED — user sees the fallback message
# If both scores ≥ 0.7:
#   Response passes — user sees the generated answer
```

---

## [CONCEPT] RAG + Agents — When to Combine

```
WHEN RAG ALONE ISN'T ENOUGH:

  RAG = Passive retrieval. User asks, system retrieves, model answers.
  Agent + RAG = Active retrieval. Agent DECIDES when, what, and from where.

  SCENARIO                          │ RAG ALONE │ AGENT + RAG
  ══════════════════════════════════│═══════════│═══════════════
  Simple Q&A from documents        │ ✅ Yes     │ Overkill
  Multi-step research              │ ❌ No      │ ✅ Agent chains
  Multiple knowledge bases         │ ❌ Manual  │ ✅ Agent routes
  Decision: retrieve OR calculate  │ ❌ No      │ ✅ Agent decides
  Need external APIs + documents   │ ❌ No      │ ✅ Agent has both

  HOW IT WORKS:
    Agent has a Knowledge Base as one of its TOOLS.
    Agent DECIDES to use KB retrieval when the question needs document context.
    Agent can also use other tools (APIs, calculators, databases).

  BEDROCK AGENTS + KNOWLEDGE BASES:
    When creating a Bedrock Agent, you can attach one or more Knowledge Bases.
    The agent automatically uses the KB when it determines retrieval is needed.

  [EXAM RELEVANCE]
    "Multi-hop question across documents" → Agent with KB
    "Need to check documents AND call an API" → Agent with KB + action groups
    "Simple document Q&A" → RAG alone (Retrieve/RetrieveAndGenerate)
```

---

## [CONCEPT] Hypothetical Document Embedding (HyDE)

```
THE PROBLEM:
  User queries are SHORT and VAGUE.
  Documents are DETAILED and SPECIFIC.

  Query: "vacation policy" (2 words)
  Document: 500-word detailed policy → rich, detailed embedding

  The SHORT query embedding and the DETAILED document embedding
  live in different parts of vector space — the query is too vague
  to match the specificity of real documents.

THE SOLUTION — HyDE:
  Step 1: Ask the LLM to GENERATE a hypothetical answer to the query.
    "Our company offers 15 days PTO for new hires, increasing to 20 days
     after 3 years. Employees must submit requests 2 weeks in advance..."

  Step 2: Embed this hypothetical answer (now it's detailed like real docs).

  Step 3: Search with this richer embedding.

  WHY IT WORKS:
    → The hypothetical answer has the SAME detail level as real documents
    → Its embedding lands in the same region of vector space as real docs
    → Better retrieval because query embedding is now "document-like"

  TRADEOFFS:
    ✅ Better retrieval for short/vague queries
    ❌ Extra LLM call per query (latency + cost)
    ❌ Hypothetical answer might be wrong (but that's OK — we only use
       its embedding for search, not its content for the answer)
```

---

## [CONCEPT] RAG Evaluation Metrics

```
HOW DO YOU MEASURE WHETHER YOUR RAG SYSTEM IS WORKING?

  Four key metrics, organized by what they evaluate:

  ┌────────────────────────────────────────────────────────────┐
  │                  RAG EVALUATION                            │
  │                                                            │
  │  RETRIEVAL QUALITY          GENERATION QUALITY             │
  │  ┌──────────────────┐      ┌──────────────────┐           │
  │  │ Context Relevance│      │ Faithfulness     │           │
  │  │ "Did we retrieve │      │ "Is the answer   │           │
  │  │  the RIGHT docs?"│      │  supported by    │           │
  │  │                  │      │  the retrieved   │           │
  │  │                  │      │  context?"       │           │
  │  └──────────────────┘      └──────────────────┘           │
  │  ┌──────────────────┐      ┌──────────────────┐           │
  │  │ Context Recall   │      │ Answer Relevance │           │
  │  │ "Did we retrieve │      │ "Does the answer │           │
  │  │  ALL the needed  │      │  address the     │           │
  │  │  information?"   │      │  actual question?"│           │
  │  └──────────────────┘      └──────────────────┘           │
  └────────────────────────────────────────────────────────────┘

METRIC DEFINITIONS:

  FAITHFULNESS (Generation):
    = Claims in answer supported by context / Total claims in answer
    High: "Revenue was $5M (per the Q3 report)" ← grounded in context
    Low:  "Revenue was $5M and profits were $2M" ← $2M not in context

  ANSWER RELEVANCE (Generation):
    = Does the response answer the question that was asked?
    High: Q: "vacation policy?" A: "15 days PTO for new hires..."
    Low:  Q: "vacation policy?" A: "Our benefits include health insurance..."

  CONTEXT RELEVANCE (Retrieval):
    = Retrieved chunks related to query / Total retrieved chunks
    High: All 5 chunks about vacation policy
    Low:  3 about vacation, 1 about health insurance, 1 about gym membership

  CONTEXT RECALL (Retrieval):
    = Required information found in retrieved chunks / Total required info
    High: All aspects of the answer were found in chunks
    Low:  Chunks had PTO days but missing the enrollment deadline


WHAT TO FIX WHEN METRICS ARE LOW:

  LOW FAITHFULNESS:
    → Add contextual grounding (Guardrails)
    → Strengthen system prompt: "Answer ONLY from context"
    → Reduce temperature for factual tasks

  LOW ANSWER RELEVANCE:
    → Improve prompt engineering (clearer instructions)
    → Check if model understands the query (try rephrasing)

  LOW CONTEXT RELEVANCE:
    → Improve chunking strategy (too much noise per chunk)
    → Add metadata filtering to scope results
    → Enable hybrid search + reranking

  LOW CONTEXT RECALL:
    → Increase numberOfResults (retrieve more chunks)
    → Improve chunking strategy (chunks too large → details hidden)
    → Add query decomposition for complex questions

  [EXAM RELEVANCE]
    "RAG gives wrong answers" → check faithfulness (grounding problem)
    "RAG gives incomplete answers" → check context recall (retrieval problem)
    "RAG answers are off-topic" → check answer relevance (generation problem)
    "RAG retrieves irrelevant docs" → check context relevance (retrieval problem)
```

---

## [COMMON ERROR] Advanced RAG Pitfalls

```
ERROR 1: OVER-ENGINEERING FOR SIMPLE QUERIES
  Symptom: Adding query decomposition, HyDE, and multi-step RAG everywhere.
  Cause:   Applying advanced patterns to problems that naive RAG already solves.
  Fix:     Start with naive RAG (Retrieve/RetrieveAndGenerate).
           Add advanced patterns ONLY when you measure a quality gap.
  Rule:    Simple queries don't need complex pipelines.

ERROR 2: CONTEXTUAL GROUNDING THRESHOLDS TOO HIGH
  Symptom: Guardrails blocks legitimate answers.
  Cause:   Faithfulness threshold at 0.95 → even well-grounded answers
           with minor paraphrasing get flagged.
  Fix:     Start with 0.7 threshold. Tune based on domain.
           High-stakes (medical, legal) → 0.8-0.9.
           General Q&A → 0.5-0.7.

ERROR 3: QUERY DECOMPOSITION PRODUCES TOO MANY SUB-QUERIES
  Symptom: Retrieval returns too many chunks, context overwhelms the LLM.
  Cause:   Decomposition creates 5+ sub-queries from a moderately complex question.
  Fix:     Limit to 2-4 sub-queries. Deduplicate retrieved chunks.
           Rerank the merged results to keep only the top K.

ERROR 4: NOT EVALUATING RAG QUALITY SYSTEMATICALLY
  Symptom: "Users say it's bad" but you can't diagnose WHY.
  Cause:   No evaluation metrics tracked.
  Fix:     Implement the 4-metric framework (faithfulness, answer relevance,
           context relevance, context recall). Measure before and after changes.
```

---

## [EXAM RELEVANCE] AIP-C01 Advanced RAG Patterns

```
PATTERN 1: "Improve RAG accuracy for complex questions"
  → Query decomposition + hybrid search + reranking

PATTERN 2: "RAG hallucinating — adding unsourced claims"
  → Contextual grounding with Guardrails (faithfulness check)

PATTERN 3: "Chunks lose context when retrieved"
  → Contextual retrieval (prepend document-level context to chunks)

PATTERN 4: "Need to chain multiple lookups across documents"
  → Multi-step RAG (or Agent with Knowledge Base)

PATTERN 5: "How to measure RAG quality"
  → Four metrics: faithfulness, answer relevance, context relevance, context recall

PATTERN 6: "Short user queries produce poor retrieval"
  → HyDE (generate hypothetical answer, embed it, search with richer embedding)

TRAP ANSWERS:
  ✗ "Fine-tune the foundation model to improve RAG"
    → Fine-tuning changes behavior, not retrieval quality.
  ✗ "Increase vector store capacity"
    → More storage doesn't improve retrieval precision.
  ✗ "Use a larger context window"
    → Context window size doesn't fix poor retrieval or hallucination.
```

---

## Decision Matrix — Advanced RAG Pattern Selection

```
SYMPTOM                                   │ PATTERN              │ WHY
══════════════════════════════════════════│══════════════════════│════════════
Complex question, incomplete answer       │ Query Decomposition  │ Multiple sub-queries
Chunks lack document context              │ Contextual Retrieval │ Preserve source info
Answer adds unsourced claims              │ Contextual Grounding │ Faithfulness check
Multi-hop reasoning needed                │ Multi-Step RAG       │ Chain lookups
Short queries, poor retrieval             │ HyDE                 │ Richer query embedding
Right docs found, wrong ranking           │ Reranking            │ Cross-encoder precision
Exact terms missed by semantic            │ Hybrid Search        │ Keyword + semantic
Simple question, good results             │ Naive RAG            │ Don't over-engineer
──────────────────────────────────────────│──────────────────────│────────────
```

---

## Practice Questions

### Question 1

```
A financial services company uses Bedrock Knowledge Bases for RAG.
Analysts report that when they ask "Compare Q1 and Q2 earnings,"
the response only covers Q2, missing Q1 data entirely. The Q1 data
IS in the knowledge base. What is the MOST effective solution?

A. Increase the number of retrieved results from 5 to 25
B. Implement query decomposition to split the comparison into separate
   sub-queries for Q1 and Q2, then merge the retrieved results
C. Switch from semantic to hybrid search
D. Use a larger embedding model with more dimensions

ANSWER: B

EXPLANATION:
  B is correct: The single query "Compare Q1 and Q2 earnings" gets embedded
    as one vector that may be more similar to Q2 docs than Q1 docs.
    Query decomposition splits this into:
      - "Q1 earnings report"
      - "Q2 earnings report"
      - "Earnings comparison factors"
    Each sub-query retrieves its own set of chunks. Merged together, the LLM
    has BOTH Q1 and Q2 data to generate a complete comparison.

  A is wrong: More results doesn't guarantee Q1 docs appear. The ranking
    might consistently favor Q2 docs, so increasing results just adds noise.

  C is wrong: Hybrid search helps with exact term matching, but doesn't
    solve the fundamental problem of one query not matching both quarters.

  D is wrong: More embedding dimensions improve precision marginally but
    don't fix the single-query-covers-two-topics problem.
```

### Question 2

```
A legal firm uses RAG for contract analysis. Lawyers report that the
system sometimes adds legal interpretations NOT found in the actual
contract text. The retrieved chunks are correct, but the generated
answer includes unsourced claims. What should the developer implement?

A. Reduce the LLM temperature to 0
B. Enable contextual grounding in Bedrock Guardrails with a faithfulness
   threshold and a fallback message for ungrounded responses
C. Increase the number of retrieved chunks to provide more context
D. Switch to a different foundation model

ANSWER: B

EXPLANATION:
  B is correct: This is a FAITHFULNESS problem — the LLM is adding claims
    not supported by the retrieved context. Contextual grounding:
    1. Scores each response for faithfulness (is every claim in the context?)
    2. If faithfulness < threshold, BLOCKS the response and shows a fallback
    3. For legal documents, use a HIGH threshold (0.8-0.9)
    This is the systematic, automated solution.

  A is wrong: Reducing temperature helps but doesn't guarantee faithfulness.
    Temperature 0 still allows the model to add unsourced interpretations —
    it just does so deterministically.

  C is wrong: More chunks means MORE context, but the model might still
    go beyond it. The problem is the model's behavior, not missing context.

  D is wrong: Model switching doesn't solve grounding. Any LLM can hallucinate
    without proper grounding controls.
```

### Question 3

```
A company wants to evaluate and improve their RAG system. Users report
two types of issues: (1) the system sometimes retrieves irrelevant
documents, and (2) when the right documents are retrieved, the answers
are sometimes incomplete. Which combination of metrics should they track?

A. Model perplexity and inference latency
B. Context relevance (for retrieval quality) and context recall
   (for completeness of retrieved information)
C. Token count and embedding dimensions
D. Number of retrieved chunks and average chunk size

ANSWER: B

EXPLANATION:
  B is correct: The two reported issues map directly to two RAG metrics:
    1. "Retrieves irrelevant documents" → CONTEXT RELEVANCE
       Measures: what fraction of retrieved chunks are actually relevant?
       Fix: improve chunking, add metadata filtering, enable reranking.
    2. "Answers are sometimes incomplete" → CONTEXT RECALL
       Measures: is all the needed information present in retrieved chunks?
       Fix: retrieve more chunks, improve chunking to not split key info.

  A is wrong: Perplexity measures language model quality, not RAG quality.
    Inference latency is a performance metric, not a quality metric.

  C is wrong: Token count and dimensions are configuration parameters,
    not quality metrics. They don't measure retrieval or generation quality.

  D is wrong: Number of chunks and chunk size are configuration choices.
    More chunks doesn't mean better retrieval. Need to measure RELEVANCE
    of what's retrieved, not just the quantity.
```

---

## Section 6 Checkpoint

```
BEFORE MOVING TO FINAL CHECKPOINT, VERIFY:
  □ Can explain why naive RAG fails on complex/multi-hop questions
  □ Understands contextual retrieval (prepend context before embedding)
  □ Can implement query decomposition (break complex → sub-queries → merge)
  □ Knows when to use multi-step RAG vs single-pass RAG
  □ Can configure contextual grounding in Guardrails (faithfulness + relevance)
  □ Knows 4 RAG evaluation metrics and what each measures
  □ Can match symptoms to advanced RAG patterns (decision matrix)
  □ Understands HyDE concept and tradeoffs
```

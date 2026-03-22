# Domain 4: Operational Efficiency and Optimization

**AIP-C01 Study Guide — Dr. Priya Ramanathan**

> **Domain Weight**: 12% (~8 of 65 scored questions)
> **Tasks**: 4.1–4.3 | **Skills**: 16+
> **Target Audience**: Professional-level (2+ years AWS, 1+ year GenAI hands-on)

---

## SECTION 1: DOMAIN OVERVIEW
*Lines: ~70 | Priority: Read first*

### Domain Scope

Domain 4 covers 12% of the AIP-C01 exam — roughly 8 of the 65 scored questions. This is the **most scenario-based domain** on the exam. Expect questions like "Company spending $15,000/month on Bedrock, how to reduce costs" or "RAG application P99 latency exceeds SLA, what to optimize first." Every question requires you to evaluate trade-offs between cost, performance, and quality.

**Critical insight**: While Domain 4 is only 12%, its concepts appear across every other domain. Cost optimization shows up in model selection (D1), deployment architecture (D2), and governance (D3). Performance monitoring appears in troubleshooting (D5). Mastering this domain gives you cross-cutting leverage.

### Task Dependency Map

```
DOMAIN 4 TASK DEPENDENCY MAP
===============================

Task 4.1: Cost Optimization & Resource Efficiency ◄── HIGHEST YIELD
  ├── Cost optimization hierarchy (6 levels)
  ├── Model selection economics (multi-model routing)
  ├── Token optimization (compression, pruning, caching)
  ├── Pricing models (on-demand, provisioned, batch)
  └── Cost governance (Budgets, Cost Explorer, tags)
       │
       v
Task 4.2: Application Performance Optimization ◄── HIGH YIELD
  ├── Latency optimization (streaming, parallel, caching)
  ├── Retrieval tuning (HNSW, hybrid search, re-ranking)
  ├── Throughput management (auto-scaling, queuing)
  ├── Inference parameters (temp, topP, topK, maxTokens)
  └── Resource allocation (GPU vs Inferentia, capacity)
       │
       v
Task 4.3: Monitoring Systems for GenAI ◄── CRITICAL
  ├── Observability architecture (CloudWatch, X-Ray, CloudTrail)
  ├── Key metrics (operational, quality, cost)
  ├── Model invocation logging (opt-in)
  ├── Agent traces and distributed tracing
  └── Troubleshooting integration (links to D5)
```

### Cross-Domain Links

| Domain 4 Topic | Also Tested In | Context |
|----------------|---------------|---------|
| Model selection cost | D1 (FM selection) | Right model for price/quality |
| Provisioned throughput | D2 (deployment) | Capacity planning for production |
| CloudWatch monitoring | D3 (governance logging) | Compliance monitoring |
| Cost governance | D3 (governance) | Budget controls and allocation |
| X-Ray tracing | D5 (troubleshooting) | Root cause analysis |
| Performance metrics | D5 (validation) | SLA monitoring and alerting |

**[EXAM TIP]** Domain 4 questions almost always present a scenario with a specific problem (high cost, high latency, capacity issues) and ask you to choose the MOST effective or FIRST action. Prioritization is key — the exam tests whether you know what to optimize first.

---

## SECTION 2: COST OPTIMIZATION AND RESOURCE EFFICIENCY (Task 4.1)
*Lines: ~350 | Priority: HIGHEST — most testable topic in Domain 4*

### Cost Optimization Hierarchy

This is the single most important framework for Domain 4. The levels are ordered by impact — always start at Level 1 and work down:

```
COST OPTIMIZATION HIERARCHY (Most Impact → Least)
====================================================

Level 1: RIGHT-SIZE MODEL SELECTION         ← 40-70% savings
  └── Use cheapest model that meets quality bar

Level 2: TOKEN OPTIMIZATION                 ← 20-40% savings
  └── Reduce input/output tokens per request

Level 3: INTELLIGENT CACHING                ← 30-60% savings (on cache hits)
  └── Avoid redundant inference calls entirely

Level 4: PROVISIONED THROUGHPUT             ← 10-30% savings
  └── Commit for predictable workloads

Level 5: BATCH INFERENCE                    ← up to 50% savings
  └── Process offline workloads asynchronously

Level 6: MONITORING & GOVERNANCE            ← Prevents waste
  └── Budgets, alerts, tag-based allocation
```

**[EXAM TIP]** The exam frequently asks "what is the MOST cost-effective first step?" The answer is almost always model selection (Level 1) — switch to a smaller model first before anything else.

### Level 1: Right-Size Model Selection (Multi-Model Routing)

The highest-impact cost optimization is using the cheapest model that meets your quality requirements. Multi-model routing (model cascading) can reduce costs by 40-70%.

```
MODEL CASCADING PATTERN
=========================

                  ┌─────────────┐
  User Request ──►│  CLASSIFIER  │ (Haiku — $0.00025/1K input)
                  │  (or rules)  │
                  └──────┬───────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
         ┌────────┐ ┌────────┐ ┌────────┐
         │ Tier 1 │ │ Tier 2 │ │ Tier 3 │
         │ Haiku  │ │ Sonnet │ │ Opus   │
         │  60%   │ │  30%   │ │  10%   │
         └────────┘ └────────┘ └────────┘
           $0.25     $3.00      $15.00
          per 1M    per 1M     per 1M
         input tk   input tk   input tk

  Result: 60-80% of requests handled by cheapest tier
  Typical savings: 40-70% vs routing everything to Sonnet
```

#### Cost Math: 1 Million Requests/Day Scenario

```
SCENARIO: 1M requests/day, avg 500 input + 200 output tokens each

Option A: ALL requests to Claude 3.5 Sonnet
  Input:  1M × 500 tokens = 500M tokens × $0.003/1K = $1,500/day
  Output: 1M × 200 tokens = 200M tokens × $0.015/1K = $3,000/day
  TOTAL: $4,500/day = $135,000/month

Option B: Model Cascading (60/30/10 split)
  Tier 1 (Haiku, 600K requests):
    Input:  600K × 500 × $0.00025/1K = $75/day
    Output: 600K × 200 × $0.00125/1K = $150/day
  Tier 2 (Sonnet, 300K requests):
    Input:  300K × 500 × $0.003/1K = $450/day
    Output: 300K × 200 × $0.015/1K = $900/day
  Tier 3 (Opus, 100K requests):
    Input:  100K × 500 × $0.015/1K = $750/day
    Output: 100K × 200 × $0.075/1K = $1,500/day
  TOTAL: $3,825/day = $114,750/month

  SAVINGS: $20,250/month (15%)
  + Classifier cost: ~$30/day (Haiku classifying all 1M requests)

  With HIGHER Haiku routing (80/15/5):
  TOTAL: ~$2,100/day = $63,000/month → 53% savings
```

**[PRODUCTION INSIGHT]** In my enterprise deployments, most organizations start by routing everything to a single model, then realize 60-80% of their queries are simple enough for Haiku. A confidence-based routing approach (if classifier confidence > 0.9, use Haiku; 0.7-0.9, use Sonnet; < 0.7, use Opus) typically yields the best cost/quality balance. One client reduced their monthly Bedrock bill from $180K to $72K by implementing this pattern via Step Functions.

### Level 2: Token Optimization

After model selection, reducing token count per request is the next highest-impact optimization.

```
TOKEN OPTIMIZATION TECHNIQUES
================================

1. PROMPT COMPRESSION
   - Remove verbose instructions, use concise system prompts
   - Replace few-shot examples with clear instructions
   - Typical savings: 30-50% of input tokens

2. CONTEXT PRUNING (for RAG)
   - Retrieve fewer chunks (top-3 instead of top-10)
   - Use metadata filters to reduce search space BEFORE retrieval
   - Summarize long documents before injection
   - Typical savings: 40-60% of context tokens

3. maxTokens RIGHT-SIZING
   - Set maxTokens to actual need (not default max)
   - Classification: maxTokens=10
   - Summary: maxTokens=500
   - Generation: maxTokens based on expected output
   - Typical savings: prevents runaway output costs

4. CONVERSATION MANAGEMENT
   - Sliding window: keep only last N turns
   - Summarize older conversation history
   - Reset context when topic changes
   - Typical savings: 50-80% on multi-turn conversations
```

**[TRAP]** Setting `maxTokens` too low truncates output, degrading quality. Setting it too high wastes money on padding. The exam tests whether you know to RIGHT-SIZE it, not minimize it.

#### Token Math: Understanding the Numbers

```
TOKEN MATH ESSENTIALS
======================

Rule of thumb: 1 token ≈ 4 characters ≈ 0.75 words (English)
  - "Hello world" = 2 tokens
  - A 1,000 word document ≈ 1,333 tokens
  - A typical RAG prompt (system + context + query) ≈ 2,000-5,000 tokens

COST CALCULATION FORMULA:
  Cost = (input_tokens × input_price/1K) + (output_tokens × output_price/1K)

KEY INSIGHT: Output tokens are 3-5x more expensive than input tokens.
  → Optimizing OUTPUT length has higher cost impact per token.
```

### Level 3: Intelligent Caching

Caching avoids redundant inference calls entirely — the cheapest inference call is the one you never make.

```
CACHING STRATEGIES
====================

1. EXACT MATCH CACHE (DynamoDB/ElastiCache)
   - Hash the prompt → check cache → return if hit
   - Best for: FAQ-style applications, repeated queries
   - Hit rate: 10-30% typical

2. SEMANTIC CACHE (Vector similarity)
   - Embed the prompt → find similar cached responses
   - Best for: Customer support, similar-but-not-identical queries
   - Hit rate: 20-50% typical

3. EDGE CACHE (CloudFront)
   - Cache deterministic API Gateway responses at edge
   - Best for: Static/template-based responses
   - Hit rate: varies widely by use case

4. BEDROCK PROMPT CACHING ← NEW AND EXAM-RELEVANT
   - Cache the system prompt + few-shot prefix computation
   - Subsequent requests only process the new user message
   - Up to 85% faster time-to-first-token
   - Reduced input token cost for cached prefix
   - Best for: system prompts > 1,000 tokens, high request volume
   - API: Set cachePoint markers in system/message content blocks
```

**[EXAM TIP]** Bedrock Prompt Caching is a newer feature. If the exam describes "application with a long system prompt serving many users," prompt caching is the answer. It reduces BOTH cost AND latency — a win-win that the exam loves to test.

### Level 4: Provisioned Throughput

```
PROVISIONED THROUGHPUT
========================

WHAT: Reserved model capacity (model units) for consistent performance.

WHEN TO USE:
  ✓ Production workloads with predictable traffic patterns
  ✓ Need guaranteed throughput (no throttling)
  ✓ Need consistent latency (no cold starts)
  ✓ Custom fine-tuned models in production

COMMITMENT OPTIONS:
  - No commitment: Higher price, full flexibility
  - 1-month commitment: ~20% savings
  - 6-month commitment: ~30% savings

SIZING:
  Model Unit = fixed throughput capacity
  Size based on: expected peak requests/minute, avg tokens/request

WHEN NOT TO USE:
  ✗ Variable/unpredictable traffic
  ✗ Development/testing environments
  ✗ Low-volume applications (< threshold for break-even)
```

**[EXAM TIP]** Provisioned Throughput is the answer when you see "consistent latency," "guaranteed throughput," "predictable production demand," or "no throttling." It is NOT the answer for variable workloads or dev environments.

### Level 5: Batch Inference

```
BATCH INFERENCE
=================

WHAT: Process large datasets asynchronously, up to 50% cost savings.

WORKFLOW:
  1. Prepare input: JSONL file in S3
  2. Submit batch job: CreateModelInvocationJob API
  3. Bedrock processes asynchronously
  4. Results written to S3 output location

BEST FOR:
  ✓ Processing 1,000+ documents overnight
  ✓ Bulk classification, summarization, extraction
  ✓ Data enrichment pipelines
  ✓ Cost-sensitive offline workloads

NOT FOR:
  ✗ Real-time user-facing applications
  ✗ Interactive conversations
  ✗ Low-latency requirements
```

**[EXAM TIP]** Batch inference is the answer for "process 10,000 documents," "overnight processing," "cost-effective bulk inference," or "non-real-time." If the scenario mentions real-time users, batch is wrong.

### Level 6: Monitoring and Cost Governance

```
COST GOVERNANCE TOOLS
=======================

AWS Budgets:
  - Set monthly/daily cost thresholds
  - Alert via SNS when threshold approached/exceeded
  - Can trigger automated actions (e.g., Lambda to reduce capacity)

AWS Cost Explorer:
  - Visualize spending trends
  - Forecast future costs
  - Filter by service, region, tag

Cost Anomaly Detection:
  - ML-powered anomaly detection on spending patterns
  - Alert on unexpected cost spikes
  - "Why did my GenAI costs double this week?"

Tag-Based Allocation:
  - Tag Bedrock resources by team/project/environment
  - Cost allocation reports by tag
  - Chargeback to business units

CloudWatch Metrics:
  - InputTokenCount, OutputTokenCount per model
  - Custom metric: cost per request
  - Alarm: daily cost > budget threshold
```

### Three Realistic Pricing Scenarios

#### Scenario 1: Prototype / Development
```
SCENARIO: Small team testing RAG chatbot

Monthly Profile:
  - 50 requests/day × 30 days = 1,500 requests/month
  - Avg: 2,000 input tokens + 500 output tokens per request
  - Model: Claude 3.5 Sonnet

Cost Calculation:
  Input:  1,500 × 2,000 = 3M tokens × $0.003/1K = $9.00
  Output: 1,500 × 500 = 750K tokens × $0.015/1K = $11.25
  Knowledge Base: OpenSearch Serverless = ~$700/month (2 OCUs minimum)
  S3 storage: negligible

  TOTAL: ~$720/month (dominated by OpenSearch, not Bedrock!)

Optimization: For prototypes, use OpenSearch Serverless with
auto-scaling or consider Pinecone Serverless to avoid OCU minimums.
```

**[TRAP]** Students often focus only on model inference cost. In RAG architectures, the vector database cost (OpenSearch Serverless minimum 2 OCUs = ~$700/month) often EXCEEDS the inference cost for low-volume applications. The exam tests this awareness.

#### Scenario 2: Production RAG Application
```
SCENARIO: Customer-facing RAG chatbot, medium traffic

Monthly Profile:
  - 10,000 requests/day × 30 days = 300,000 requests/month
  - Avg: 3,000 input tokens (system + context + query) + 800 output tokens
  - Model: Claude 3.5 Sonnet (primary), Haiku (simple queries)

Cost Calculation (without optimization):
  All Sonnet:
    Input:  300K × 3,000 = 900M tokens × $0.003/1K = $2,700
    Output: 300K × 800 = 240M tokens × $0.015/1K = $3,600
    Subtotal: $6,300/month

Cost Calculation (with model cascading 70/30):
  Haiku (210K requests):
    Input:  210K × 3,000 × $0.00025/1K = $157.50
    Output: 210K × 800 × $0.00125/1K = $210.00
  Sonnet (90K requests):
    Input:  90K × 3,000 × $0.003/1K = $810.00
    Output: 90K × 800 × $0.015/1K = $1,080.00
    Subtotal: $2,257.50/month

  Add: OpenSearch Serverless: ~$1,400/month (4 OCUs)
  Add: Lambda, API GW, CloudFront: ~$200/month

  TOTAL (unoptimized): ~$7,900/month
  TOTAL (optimized): ~$3,857/month → 51% savings
```

#### Scenario 3: Enterprise Multi-Team Platform
```
SCENARIO: Shared GenAI platform, multiple teams, high volume

Monthly Profile:
  - 100,000 requests/day × 30 days = 3M requests/month
  - Mixed workloads: chatbot, summarization, classification, extraction
  - Multiple models, provisioned throughput for production

Cost Structure:
  Inference (model cascading 65/25/10):
    Haiku (1.95M requests): ~$3,900/month
    Sonnet (750K requests): ~$15,750/month
    Opus (300K requests): ~$33,750/month
  Provisioned Throughput (Sonnet): ~$8,000/month (1-month commitment)
  Knowledge Bases (2 × OpenSearch): ~$5,600/month
  Infrastructure: ~$2,000/month

  TOTAL: ~$69,000/month

  Governance Requirements:
    - Tag-based cost allocation by team
    - Per-team budget alerts via AWS Budgets
    - Cost Anomaly Detection enabled
    - Monthly cost review dashboard (Cost Explorer)
    - Chargeback model to business units
```

**[PRODUCTION INSIGHT]** At enterprise scale, the governance layer (Level 6) becomes critical. Without tag-based allocation and per-team budgets, costs spiral because no team feels accountable. I've seen organizations reduce GenAI spend by 30% just by implementing chargeback — teams suddenly care about optimization when it hits their budget.

### Practice Questions — Section 2: Cost Optimization

**Q1.** A company runs a customer support chatbot using Claude 3.5 Sonnet for all queries. Monthly costs are $45,000. Analysis shows 65% of queries are simple FAQ lookups. What is the MOST impactful first step to reduce costs?

A) Enable Bedrock prompt caching
B) Implement batch inference for off-peak queries
C) Purchase provisioned throughput with a 6-month commitment
D) Implement multi-model routing to direct simple queries to Claude 3 Haiku

**Answer: D**
Multi-model routing (model cascading) is Level 1 — the highest-impact cost optimization. Routing 65% of queries to Haiku at ~1/12th the cost of Sonnet could save approximately 50-60% on inference costs. Prompt caching (A) helps but only reduces the cached prefix cost, not the per-query model cost. Batch inference (B) doesn't apply to real-time chatbots. Provisioned throughput (C) reduces per-unit cost but doesn't address the fundamental issue of using an expensive model for simple queries.

---

**Q2.** A RAG application processes 500 requests/day using Claude 3.5 Sonnet with an average context of 8,000 tokens per request. The team notices that the OpenSearch Serverless vector store costs $700/month while Bedrock inference costs only $200/month. What should the team investigate FIRST?

A) Switch to a cheaper model like Titan Text Lite
B) Evaluate whether the OpenSearch Serverless OCU configuration can be reduced
C) Move to batch inference to reduce costs
D) Implement provisioned throughput for Bedrock

**Answer: B**
For low-volume RAG applications, the vector database cost (OpenSearch Serverless minimum 2 OCUs = ~$700/month) often dominates over inference costs. The team should first evaluate whether they can optimize the OpenSearch configuration or consider alternatives better suited for low-volume use. Switching models (A) saves only on the smaller cost component. Batch inference (C) doesn't work for real-time RAG queries. Provisioned throughput (D) adds cost, not reduces it, at this volume.

---

**Q3.** A development team is building a document summarization pipeline that processes 50,000 documents per week. The documents arrive in daily batches. Latency is not a concern — results are needed by the next morning. Which approach MINIMIZES cost?

A) Use Bedrock on-demand inference with Claude 3.5 Sonnet
B) Use Bedrock batch inference with Claude 3 Haiku
C) Deploy a SageMaker real-time endpoint with provisioned throughput
D) Use Bedrock on-demand inference with Claude 3 Haiku and parallel Lambda

**Answer: B**
Batch inference offers up to 50% savings over on-demand pricing, and since latency is not a concern (results needed by next morning), it's ideal. Using Haiku (the cheapest capable model) further optimizes cost. Option A uses the most expensive model with on-demand pricing. Option C adds infrastructure management overhead with no cost benefit. Option D is reasonable but on-demand is more expensive than batch for this use case.

---

**Q4.** An organization uses Bedrock across 5 teams with no cost tracking in place. Monthly GenAI costs have grown from $10,000 to $50,000 in three months with no clear accountability. What governance approach should be implemented?

A) Set a single AWS Budget alarm for the total monthly spend
B) Implement tag-based cost allocation with per-team budgets and Cost Anomaly Detection
C) Purchase provisioned throughput to cap spending
D) Restrict all teams to using only Claude 3 Haiku

**Answer: B**
The problem is lack of visibility and accountability, not the model or pricing method. Tag-based allocation assigns costs to teams, per-team budgets create accountability, and Cost Anomaly Detection catches unexpected spikes. A single alarm (A) tells you the total is high but not who/why. Provisioned throughput (C) doesn't cap total spend — teams can still make unlimited on-demand calls. Restricting to Haiku (D) may degrade quality and doesn't address governance.

---

## SECTION 3: APPLICATION PERFORMANCE OPTIMIZATION (Task 4.2)
*Lines: ~300 | Priority: HIGH — performance scenario questions are common*

### Latency Optimization

Latency is the most common performance concern in GenAI applications. The optimization hierarchy:

```
LATENCY OPTIMIZATION HIERARCHY
=================================

1. MODEL SELECTION (biggest impact)
   - Haiku: ~200ms TTFT, ~500ms total for short responses
   - Sonnet: ~500ms TTFT, ~2s total
   - Opus: ~1s TTFT, ~5s total
   → Use smallest model that meets quality requirements

2. STREAMING (perceived latency)
   - ConverseStream API: tokens arrive incrementally
   - User sees first token in ~200-500ms vs waiting 2-5s
   - ALWAYS use for user-facing applications
   - Does NOT reduce total generation time, reduces TTFT

3. PROMPT CACHING (processing latency)
   - Up to 85% faster time-to-first-token
   - Caches system prompt computation
   - Best when system prompt > 1,000 tokens
   - Set cachePoint markers in API call

4. PARALLEL REQUESTS (throughput + fan-out)
   - Break complex queries into independent sub-queries
   - Invoke Bedrock in parallel (asyncio / Lambda concurrency)
   - Merge results
   - Example: "Summarize 5 documents" → 5 parallel calls → merge

5. PRE-COMPUTATION
   - Pre-generate common responses
   - Pre-compute embeddings for static content
   - Pre-warm caches during low-traffic periods

6. EDGE CACHING
   - CloudFront for cacheable API responses
   - Reduces round-trip latency for repeated queries
```

**[EXAM TIP]** "Reduce latency for user-facing chatbot" → Streaming + prompt caching + model downtier. "Reduce total processing time for batch" → Parallel requests + batch inference. The exam distinguishes between PERCEIVED latency (streaming) and ACTUAL latency (model selection, caching).

### Latency Benchmarking: P50 / P90 / P99

```
LATENCY PERCENTILES
=====================

P50 (median): 50% of requests complete within this time
  → Represents "typical" user experience

P90: 90% of requests complete within this time
  → Important for SLA targets

P99: 99% of requests complete within this time
  → Captures worst-case tail latency
  → Most critical for production SLAs

EXAMPLE GENAI APPLICATION:
  P50: 800ms   ← Most users see this
  P90: 2.1s    ← Occasional slower requests
  P99: 8.5s    ← Rare but impacts 1% of users

WHY THIS MATTERS:
  - SLAs should be set at P90 or P99, NOT P50
  - High P99 often indicates: cold starts, throttling,
    retries, or complex queries hitting expensive models
  - CloudWatch provides percentile statistics natively

ALARMS:
  ✓ Alarm on P99 > threshold (e.g., 10s)
  ✓ Alarm on P90 > SLA target
  ✗ Do NOT alarm only on average — masks tail latency
```

**[TRAP]** The exam may describe an application where "average latency is 500ms" but users complain about slowness. The answer involves looking at P99 latency — the average hides tail latency problems. Always monitor percentiles, not averages.

### Streaming API Implementation

```python
import boto3

bedrock = boto3.client("bedrock-runtime")

# Streaming reduces perceived latency — user sees tokens immediately
response = bedrock.converse_stream(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[{"role": "user", "content": [{"text": "Explain quantum computing"}]}],
    inferenceConfig={"maxTokens": 500, "temperature": 0.3}
)

# Process tokens as they arrive
for event in response["stream"]:
    if "contentBlockDelta" in event:
        print(event["contentBlockDelta"]["delta"]["text"], end="", flush=True)
    if "metadata" in event:
        usage = event["metadata"]["usage"]
        print(f"\nTokens: {usage['inputTokens']} in, {usage['outputTokens']} out")
```

**[EXAM TIP]** `ConverseStream` is the Bedrock API for streaming. The exam may ask which API "reduces time-to-first-token" or "improves perceived user experience" — streaming is the answer.

### Retrieval Performance Tuning

For RAG applications, retrieval quality directly impacts both performance and output quality:

```
RETRIEVAL OPTIMIZATION
========================

HNSW INDEX PARAMETERS (OpenSearch):
  ┌──────────────────┬──────────────────────────────────────────┐
  │ Parameter        │ Effect                                    │
  ├──────────────────┼──────────────────────────────────────────┤
  │ ef_search        │ Higher = more accurate, slower            │
  │ (default: 512)   │ Controls search-time exploration depth    │
  ├──────────────────┼──────────────────────────────────────────┤
  │ m                │ Higher = more connections per node        │
  │ (default: 16)    │ More memory, better recall at higher cost │
  ├──────────────────┼──────────────────────────────────────────┤
  │ ef_construction  │ Higher = better graph quality at build    │
  │ (default: 512)   │ One-time cost at indexing time            │
  └──────────────────┴──────────────────────────────────────────┘

HYBRID SEARCH: Vector + Keyword
  - Vector: Handles semantic similarity ("car" matches "vehicle")
  - Keyword: Handles proper nouns, product codes, exact terms
  - Combine with weighted scoring for best recall

RE-RANKING: Improve precision after initial retrieval
  - Retrieve top-K candidates (e.g., K=20) via vector search
  - Re-rank with cross-encoder model (Bedrock re-ranker or Cohere Rerank)
  - Return top-N most relevant (e.g., N=5)
  - Improves precision WITHOUT changing initial recall

METADATA FILTERS: Pre-filter BEFORE vector search
  - Reduces search space dramatically
  - Examples: filter by department, date range, document type
  - Applied BEFORE vector similarity computation
  → Faster AND more relevant results
```

**[PRODUCTION INSIGHT]** The biggest retrieval performance wins come from metadata filters and re-ranking, not HNSW tuning. In production, I always implement metadata filters first (often a 5x speedup on large corpora), then add re-ranking for precision. HNSW parameter tuning is a last-resort optimization for marginal gains.

### Throughput Management

```
THROUGHPUT OPTIMIZATION
=========================

1. REQUEST BATCHING
   - Group multiple requests into batch calls
   - SageMaker supports batch transform
   - Bedrock batch inference for offline processing

2. QUEUE-BASED ARCHITECTURE
   ┌────────┐    ┌─────────┐    ┌────────┐    ┌─────────┐
   │ Client ├───►│   SQS   ├───►│ Lambda ├───►│ Bedrock │
   └────────┘    │ (buffer)│    │(worker)│    └─────────┘
                 └─────────┘    └────────┘
   - SQS absorbs traffic spikes
   - Lambda concurrency controls Bedrock call rate
   - Dead letter queue for failed requests
   - Prevents ThrottlingException

3. AUTO-SCALING (SageMaker Endpoints)
   - Target tracking: scale on InvocationsPerInstance
   - Step scaling: add capacity in steps at thresholds
   - Scheduled scaling: pre-scale for known traffic patterns
   - Custom metric scaling: scale on queue depth or latency

4. PROVISIONED CONCURRENCY (Lambda)
   - Pre-warm Lambda functions for GenAI workloads
   - Eliminates cold start latency (Lambda init + model loading)
   - Use for latency-sensitive paths
```

### Inference Parameters: Impact and Tuning

| Parameter | Range | Effect on Output | Performance Impact | Cost Impact |
|-----------|-------|-------------------|-------------------|-------------|
| `temperature` | 0.0-1.0 | 0=deterministic, 1=creative | Minimal | Minimal |
| `topP` | 0.0-1.0 | Nucleus sampling threshold | Minimal | Minimal |
| `topK` | 1-500 | Limits token choices | Slight speedup at low K | Minimal |
| `maxTokens` | 1-max | Maximum output length | Lower = faster completion | **Direct cost impact** |
| `stopSequences` | strings | Early termination triggers | Can significantly reduce time | **Reduces output cost** |

**[TRAP]** `temperature` and `topP` BOTH control randomness. Changing both simultaneously produces unpredictable results. Best practice: adjust ONE, leave the other at default. The exam tests this distinction.

```
INFERENCE PARAMETER BEST PRACTICES
=====================================

FACTUAL / EXTRACTION TASKS:
  temperature=0, topP=default, maxTokens=<right-sized>
  → Deterministic, reproducible output

CREATIVE / BRAINSTORMING:
  temperature=0.7-1.0, topP=default, maxTokens=generous
  → Varied, creative output

CLASSIFICATION:
  temperature=0, maxTokens=10, stopSequences=["\n"]
  → Fast, cheap, deterministic

A/B TESTING FRAMEWORK:
  1. Define quality metric (human eval, automated)
  2. Test parameter A vs parameter B on same dataset
  3. Measure: quality score, latency, cost
  4. Choose configuration with best quality/cost trade-off
```

### Resource Allocation: GPU vs Inferentia

```
COMPUTE DECISION MATRIX (SageMaker Deployment)
=================================================

┌──────────────────┬───────────────────┬───────────────────┐
│                  │ GPU (P4d/P5)      │ Inferentia (Inf2) │
├──────────────────┼───────────────────┼───────────────────┤
│ Best for         │ Training + Infer  │ Inference only    │
│ Cost             │ Higher            │ Up to 40% less    │
│ Framework        │ All (PyTorch,     │ AWS Neuron SDK    │
│                  │ TensorFlow, etc.) │ (compile required)│
│ Model support    │ All models        │ Optimized models  │
│ Flexibility      │ Maximum           │ Limited           │
│ Use when         │ Custom training,  │ High-volume       │
│                  │ complex models    │ inference at scale │
└──────────────────┴───────────────────┴───────────────────┘
```

**[EXAM TIP]** Inferentia = INFERENCE optimization. Trainium = TRAINING optimization. The exam loves this distinction. If the question says "reduce inference cost for a deployed model," Inferentia (Inf2 instances) is the answer. If it says "reduce training cost," Trainium (Trn1 instances) is the answer.

### Practice Questions — Section 3: Performance Optimization

**Q5.** A RAG chatbot has P50 latency of 1.2 seconds and P99 latency of 12 seconds. Users are complaining about occasional very slow responses. The SLA requires 95% of requests under 3 seconds. What should the team investigate FIRST?

A) Switch to a smaller model to reduce average latency
B) Enable streaming to reduce perceived latency
C) Use X-Ray tracing to identify what causes P99 tail latency
D) Increase OpenSearch Serverless OCUs for faster retrieval

**Answer: C**
The P50 (1.2s) is fine but P99 (12s) indicates a tail latency problem — something is causing occasional very slow responses. Before optimizing blindly, you need to identify the bottleneck. X-Ray distributed tracing will show whether the latency spike is in retrieval, inference, or elsewhere. Switching models (A) reduces average latency but may not fix the tail. Streaming (B) improves perceived latency but doesn't address the root cause. Increasing OCUs (D) assumes the bottleneck is retrieval without evidence.

---

**Q6.** A team deploys a high-volume classification service on SageMaker. The workload is inference-only with predictable traffic of 50,000 requests/hour. They want to minimize cost while maintaining low latency. Which compute option should they choose?

A) P4d instances with GPU auto-scaling
B) Inf2 instances with AWS Neuron SDK
C) Bedrock on-demand with Claude 3 Haiku
D) Lambda with provisioned concurrency

**Answer: B**
For high-volume, inference-only workloads with predictable traffic, Inf2 (Inferentia) instances offer up to 40% cost savings compared to GPUs. The workload is inference-only (not training), the traffic is predictable (not variable), and it's high-volume (justifying dedicated infrastructure). GPUs (A) are more expensive for inference-only. Bedrock (C) works but at this volume, self-managed inference is likely cheaper. Lambda (D) has cold start issues and 15-minute timeout limits that may not suit model inference.

---

**Q7.** A document processing application sends 5 long documents to an LLM for summarization in each request. Average processing time is 30 seconds. How should the team optimize for lower total processing time?

A) Enable streaming to see results faster
B) Switch to a faster model with lower latency
C) Break into 5 parallel Bedrock calls (one per document) and merge results
D) Use batch inference to process all documents at once

**Answer: C**
The parallel fan-out pattern breaks the 5 documents into independent calls processed simultaneously, reducing total time from ~30s to ~6s (the time of one document). Streaming (A) reduces perceived latency but not total processing time. A faster model (B) may reduce per-document time but not as much as parallelization. Batch inference (D) is asynchronous and adds latency — it's for cost optimization, not latency reduction.

---

## SECTION 4: MONITORING SYSTEMS FOR GENAI (Task 4.3)
*Lines: ~300 | Priority: CRITICAL — monitoring is tested across domains*

### GenAI Observability Architecture

```
GENAI OBSERVABILITY ARCHITECTURE
===================================

                    ┌───────────────────────────────────┐
                    │        MONITORING LAYER            │
                    │                                    │
   ┌────────────┐   │  ┌──────────────┐ ┌────────────┐  │
   │ CloudTrail │◄──│──│   WHO made   │ │  WHAT was   │──│──► Model Invocation
   │            │   │  │  the call?   │ │  generated? │  │    Logging
   └────────────┘   │  └──────────────┘ └────────────┘  │
                    │                                    │
   ┌────────────┐   │  ┌──────────────┐ ┌────────────┐  │
   │ CloudWatch │◄──│──│  HOW MUCH /  │ │ WHERE is   │──│──► AWS X-Ray
   │  Metrics   │   │  │  HOW FAST?   │ │ bottleneck?│  │
   └────────────┘   │  └──────────────┘ └────────────┘  │
                    │                                    │
                    │  ┌──────────────────────────────┐  │
                    │  │    Custom Quality Metrics     │  │
                    │  │  (relevance, satisfaction,    │  │
                    │  │   guardrail rate, grounding)  │  │
                    │  └──────────────────────────────┘  │
                    └───────────────────────────────────┘
```

### The Four Monitoring Tools — Key Distinctions

This is one of the most tested distinctions in the exam:

| Tool | Question Answered | Data Captured | Enabled By |
|------|-------------------|---------------|------------|
| **CloudTrail** | **WHO** made the call? | API caller identity, IAM role, IP, timestamp, API name | Always on (management events) |
| **Model Invocation Logging** | **WHAT** content was sent/received? | Full prompt text, full response text, token counts, model ID | **OPT-IN** (must enable explicitly) |
| **CloudWatch Metrics** | **HOW MUCH / HOW FAST**? | Latency, token counts, error rates, throttling, invocation counts | Automatic for Bedrock |
| **AWS X-Ray** | **WHERE** is the bottleneck? | End-to-end trace across services, subsegment latencies | Instrumentation required |

**[EXAM TIP]** This four-tool distinction is heavily tested. Memorize: CloudTrail=WHO, Invocation Logging=WHAT, CloudWatch=HOW MUCH/FAST, X-Ray=WHERE. If the exam asks "audit who accessed the model," it's CloudTrail. "See the actual prompt and response," it's Model Invocation Logging. "Latency P99 trending," it's CloudWatch. "Debug slow RAG pipeline," it's X-Ray.

### Model Invocation Logging — Deep Dive

Model invocation logging is **opt-in** — your most important exam fact for this section.

```python
import boto3

bedrock = boto3.client("bedrock")

# Enable model invocation logging (must have permissions)
response = bedrock.put_model_invocation_logging_configuration(
    loggingConfig={
        "cloudWatchConfig": {
            "logGroupName": "/aws/bedrock/model-invocations",
            "roleArn": "arn:aws:iam::123456789012:role/BedrockLoggingRole",
            "largeDataDeliveryS3Config": {
                "bucketName": "my-bedrock-logs",
                "keyPrefix": "invocation-logs/"
            }
        },
        "s3Config": {
            "bucketName": "my-bedrock-logs",
            "keyPrefix": "full-logs/"
        },
        "textDataDeliveryEnabled": True,
        "imageDataDeliveryEnabled": True,
        "embeddingDataDeliveryEnabled": True
    }
)
```

```
MODEL INVOCATION LOGGING — WHAT GETS LOGGED
=============================================

CloudWatch Logs (structured, searchable):
  - Timestamp
  - Model ID
  - Input/output token counts
  - Request ID
  - Latency
  - Status code

S3 (full content, for large payloads):
  - Complete input prompt text
  - Complete output response text
  - Image inputs/outputs (if enabled)
  - Embedding vectors (if enabled)

IMPORTANT EXAM FACTS:
  ✓ Opt-in: must be explicitly enabled
  ✓ Requires IAM role with permissions to write to CW Logs and S3
  ✓ Can enable separately: text, image, embedding
  ✓ Large payloads automatically go to S3
  ✓ Does NOT log by default — many students assume it does
```

**[TRAP]** Model invocation logging is OFF by default. If the exam asks "how to see the actual prompts sent to Bedrock," the answer is to ENABLE model invocation logging first. CloudTrail logs API calls but NOT the prompt/response content.

### Key Metrics by Category

```
OPERATIONAL METRICS (CloudWatch — automatic)
=============================================
  InvocationLatency:     P50, P90, P99 (milliseconds)
  InvocationCount:       Total requests per period
  InputTokenCount:       Tokens consumed (input)
  OutputTokenCount:      Tokens generated (output)
  ThrottlingCount:       Requests throttled (429 errors)
  InvocationClientErrors: 4xx errors (bad request)
  InvocationServerErrors: 5xx errors (service issues)

QUALITY METRICS (Custom — push via PutMetricData)
==================================================
  GuardrailInterventionRate:  % blocked by guardrails
  RAGRelevanceScore:          Retrieval quality metric
  GroundingScore:             Response grounded in context
  UserSatisfactionScore:      Thumbs up/down, CSAT
  HallucinationRate:          % responses flagged as hallucinated

COST METRICS (Custom + Cost Explorer)
======================================
  CostPerRequest:        (input_tokens × rate + output_tokens × rate)
  DailyCost:             Aggregated daily spend
  CostByModel:           Cost breakdown per model ID
  CostByTeam:            Tag-based allocation
```

### Alarm Configuration

```
RECOMMENDED CLOUDWATCH ALARMS
================================

LATENCY:
  Alarm: InvocationLatency P99 > 10 seconds
  Action: SNS notification → ops team
  Purpose: Catch tail latency degradation

ERROR RATE:
  Alarm: InvocationServerErrors / InvocationCount > 5%
  Action: SNS → ops team + auto-scale if applicable
  Purpose: Detect service degradation

THROTTLING:
  Alarm: ThrottlingCount > 0 for 5 consecutive minutes
  Action: SNS → investigate capacity
  Purpose: Early warning of capacity limits
  Follow-up: Request limit increase or provisioned throughput

COST:
  Alarm: Estimated daily cost > budget threshold
  Action: SNS → finance team + optional Lambda to reduce capacity
  Purpose: Prevent cost overruns

GUARDRAIL RATE:
  Alarm: GuardrailInterventionRate > 10%
  Action: SNS → safety team
  Purpose: Detect adversarial usage or prompt injection attempts

QUALITY:
  Alarm: RAGRelevanceScore rolling average < 0.7
  Action: SNS → ML team
  Purpose: Detect retrieval quality degradation
```

### AWS X-Ray for GenAI

```
X-RAY FOR GENAI TRACING
==========================

TRACE PATH (typical RAG application):
  Client → API Gateway → Lambda → Bedrock Knowledge Base
                                       │
                           ┌───────────┼───────────┐
                           ▼           ▼           ▼
                     OpenSearch    Bedrock FM    Guardrails
                     (retrieval)  (generation)  (safety)
                     [200ms]      [1500ms]      [50ms]

WHAT TO ANNOTATE:
  - Model ID used at each stage
  - Token counts (input/output)
  - Cache hits (prompt caching, response cache)
  - Retrieval latency vs generation latency
  - Guardrail processing time
  - Total end-to-end latency

SERVICE MAP: Visual representation of all service dependencies
  → Instantly identify which service has highest latency
  → Color-coded: green (healthy), yellow (degraded), red (error)
```

**[EXAM TIP]** X-Ray is the answer for: "debug slow GenAI requests," "find bottleneck in RAG pipeline," "understand end-to-end latency breakdown." It provides a SERVICE MAP showing exactly where time is spent. If the exam shows a distributed GenAI architecture with latency issues, X-Ray traces are the diagnostic tool.

### Bedrock Agent Traces

```
AGENT TRACE MONITORING
========================

Bedrock Agents provide built-in trace capability via enableTrace:

response = bedrock_agent_runtime.invoke_agent(
    agentId="AGENT123",
    agentAliasId="ALIAS456",
    sessionId="session-789",
    inputText="What are our Q3 sales figures?",
    enableTrace=True  # ← Enables detailed trace output
)

TRACE SHOWS:
  1. Pre-processing: Input parsing, intent detection
  2. Orchestration: LLM reasoning, tool selection
  3. Action Group invocation: API call details, parameters
  4. Knowledge Base query: Retrieval results, relevance scores
  5. Post-processing: Response formatting, guardrail checks
  6. Final response generation

USE FOR:
  - Debug why agent chose wrong tool
  - Identify slow action group calls
  - Verify knowledge base retrieval quality
  - Monitor multi-step reasoning chains
```

### CloudWatch Logs Insights for GenAI

```
USEFUL LOGS INSIGHTS QUERIES
===============================

# Find slowest requests in last hour
fields @timestamp, modelId, latency
| filter latency > 5000
| sort latency desc
| limit 20

# Token usage by model
fields modelId, inputTokenCount, outputTokenCount
| stats sum(inputTokenCount) as totalInput,
        sum(outputTokenCount) as totalOutput,
        count() as requestCount
  by modelId

# Error rate by model
fields modelId, statusCode
| stats count() as total,
        sum(statusCode >= 400) as errors
  by modelId
| display modelId, errors/total * 100 as errorRate

# Guardrail intervention analysis
fields @timestamp, guardrailAction, guardrailId
| filter guardrailAction = "BLOCKED"
| stats count() by guardrailId
| sort count desc
```

### Model Monitoring for Custom Models (SageMaker)

```
SAGEMAKER MODEL MONITOR
==========================

PURPOSE: Detect when deployed models degrade over time.

MONITORING TYPES:
  1. Data Quality: Input distribution drift
     → "Are inputs changing from what the model was trained on?"

  2. Model Quality: Accuracy/performance drift
     → "Is the model getting less accurate over time?"

  3. Bias Drift: Fairness metrics changing
     → "Is the model becoming more biased?"

  4. Feature Attribution Drift: Explanation changes
     → "Are feature importances shifting?"

SCHEDULE: Hourly, daily, or custom

WHEN DRIFT DETECTED:
  1. Alert via SNS/CloudWatch
  2. Investigate root cause (data changes? world changes?)
  3. Retrain/fine-tune if needed
  4. A/B test new model vs current
  5. Gradual rollout via production variants
```

**[EXAM TIP]** SageMaker Model Monitor detects DRIFT — changes in model behavior over time. This is different from one-time evaluation (which tests quality at a point in time). If the exam says "model accuracy declining over weeks," Model Monitor is the answer.

### Practice Questions — Section 4: Monitoring Systems

**Q8.** A compliance team needs to audit the exact prompts and responses sent through Bedrock to ensure no sensitive data is being processed. Which service provides this capability?

A) AWS CloudTrail
B) Amazon CloudWatch Metrics
C) Bedrock Model Invocation Logging
D) AWS X-Ray

**Answer: C**
Model Invocation Logging captures the FULL prompt text and response text — exactly what the compliance team needs. CloudTrail (A) logs WHO made the API call (identity, timestamp, API name) but NOT the content. CloudWatch Metrics (B) provides quantitative data (latency, token counts) but not content. X-Ray (D) traces request flow across services but doesn't capture prompt/response text.

---

**Q9.** A production RAG application experiences intermittent latency spikes. The team needs to identify whether the bottleneck is in the OpenSearch retrieval step or the Bedrock inference step. Which tool should they use?

A) CloudWatch Metrics dashboard
B) AWS X-Ray distributed tracing
C) Model Invocation Logging
D) CloudTrail event history

**Answer: B**
X-Ray distributed tracing provides end-to-end visibility across services with subsegment-level latency breakdown. It will show exactly how much time is spent in OpenSearch vs Bedrock vs Lambda vs other services. CloudWatch (A) shows aggregate latency but can't distinguish between service components. Model Invocation Logging (C) logs content, not latency breakdown. CloudTrail (D) tracks API calls for security audit, not performance.

---

**Q10.** A team notices that their custom fine-tuned model on SageMaker is producing lower-quality outputs after 3 months in production. Input data patterns appear to have shifted. What should they implement?

A) CloudWatch alarms on error rate
B) SageMaker Model Monitor with data quality and model quality monitoring
C) More frequent model invocation logging
D) X-Ray tracing to find performance bottleneck

**Answer: B**
This is a classic model drift scenario — input data patterns have shifted (data drift) causing lower quality (model quality drift). SageMaker Model Monitor detects both data quality drift and model quality drift, alerting the team so they can investigate and retrain. CloudWatch alarms (A) catch errors but not quality degradation. Invocation logging (C) captures content but doesn't detect drift patterns. X-Ray (D) identifies latency bottlenecks, not quality issues.

---

**Q11.** A multi-team organization wants to track GenAI costs per department and receive alerts when any team exceeds their monthly budget. Which combination of services achieves this?

A) CloudTrail + CloudWatch Alarms
B) Cost Explorer + AWS Budgets with tag-based filtering
C) Model Invocation Logging + S3 analytics
D) X-Ray + CloudWatch Metrics

**Answer: B**
Tag-based cost allocation through Cost Explorer provides per-team cost visibility, and AWS Budgets creates per-team budget thresholds with SNS alerts when budgets are approached or exceeded. CloudTrail (A) tracks API calls, not costs. Invocation Logging (C) captures content, not cost data. X-Ray (D) traces performance, not costs.

---

## SECTION 5: DOMAIN 4 COMPREHENSIVE REVIEW
*Lines: ~250 | Priority: Review before exam*

### Top 8 Exam Traps

| # | Trap | Correct Understanding |
|---|------|-----------------------|
| 1 | "Average latency is fine" | Average hides P99 tail latency — always check percentiles |
| 2 | "Provisioned throughput saves money" | Only if traffic is predictable and volume justifies commitment |
| 3 | "Use the best model for quality" | Use the CHEAPEST model that meets quality bar — then add tiers |
| 4 | "Batch inference for everything" | Only for OFFLINE, non-real-time workloads |
| 5 | "Model invocation logging is on" | It's OFF by default — must explicitly enable |
| 6 | "CloudTrail shows the prompt" | CloudTrail shows WHO called; Invocation Logging shows WHAT |
| 7 | "Change temp AND topP together" | Change ONE at a time — simultaneous changes are unpredictable |
| 8 | "Inferentia for training" | Inferentia = inference; Trainium = training |

### Cost Optimization Decision Flowchart

```
COST TOO HIGH — WHAT TO DO FIRST?
====================================

  "GenAI costs are too high"
         │
         ▼
  ┌─────────────────────────┐
  │ Are you using the right │──── NO ──► Implement model cascading
  │ model for each task?    │           (Level 1: 40-70% savings)
  └──────────┬──────────────┘
             │ YES
             ▼
  ┌─────────────────────────┐
  │ Are tokens optimized?   │──── NO ──► Compress prompts, prune context,
  │ (prompt length, output) │           right-size maxTokens (Level 2)
  └──────────┬──────────────┘
             │ YES
             ▼
  ┌─────────────────────────┐
  │ Are repeated queries    │──── YES ─► Implement caching (semantic,
  │ hitting the model?      │           exact, prompt caching) (Level 3)
  └──────────┬──────────────┘
             │ NO
             ▼
  ┌─────────────────────────┐
  │ Predictable, high-      │──── YES ─► Provisioned throughput with
  │ volume production?      │           1-month or 6-month commitment (L4)
  └──────────┬──────────────┘
             │ NO
             ▼
  ┌─────────────────────────┐
  │ Large offline/batch     │──── YES ─► Batch inference, up to 50%
  │ processing workloads?   │           savings (Level 5)
  └──────────┬──────────────┘
             │ NO
             ▼
  ┌─────────────────────────┐
  │ Implement monitoring    │
  │ and governance (Level 6)│
  │ Tags, Budgets, alerts   │
  └─────────────────────────┘
```

### Monitoring Tool Selection Guide

```
WHICH MONITORING TOOL DO I NEED?
==================================

"Who called the model?"
  └──► CloudTrail (identity, IP, timestamp, API name)

"What was in the prompt/response?"
  └──► Model Invocation Logging (opt-in, CW Logs + S3)

"How fast / how many / how much?"
  └──► CloudWatch Metrics (automatic: latency, tokens, errors)

"Where is the bottleneck?"
  └──► X-Ray (distributed tracing, service map)

"Why is quality degrading over time?"
  └──► SageMaker Model Monitor (drift detection)

"How much does each team spend?"
  └──► Cost Explorer + tag-based allocation

"Alert when budget exceeded?"
  └──► AWS Budgets + SNS

"Why did the agent pick the wrong tool?"
  └──► Bedrock Agent Traces (enableTrace=True)

"What queries are being blocked?"
  └──► CloudWatch Logs Insights (filter guardrailAction)
```

### Performance Optimization Checklist

```
PERFORMANCE OPTIMIZATION CHECKLIST
====================================

LATENCY:
  □ Using streaming (ConverseStream) for all user-facing responses?
  □ Prompt caching enabled for system prompts > 1,000 tokens?
  □ Using smallest model that meets quality requirements?
  □ Parallel requests for independent sub-tasks?
  □ Monitoring P99 latency (not just average)?

RETRIEVAL (RAG):
  □ Metadata filters applied BEFORE vector search?
  □ Re-ranking enabled for precision improvement?
  □ Hybrid search (vector + keyword) for proper nouns?
  □ Chunk size optimized for your use case?
  □ HNSW parameters tuned (ef_search, m)?

THROUGHPUT:
  □ SQS queue buffering traffic spikes?
  □ Auto-scaling configured with appropriate metrics?
  □ Provisioned throughput for predictable workloads?
  □ Lambda concurrency limits preventing throttling?
  □ Circuit breaker pattern for graceful degradation?

INFERENCE:
  □ maxTokens right-sized (not default max)?
  □ stopSequences set to prevent unnecessary generation?
  □ temperature and topP — only ONE adjusted from default?
  □ A/B testing framework for parameter optimization?
```

### Rapid-Fire Exam Questions

**Q12.** A company wants to reduce Bedrock inference costs by 50% for their chatbot. The chatbot uses Claude 3.5 Sonnet for all requests. What is the FIRST optimization to consider?

A) Enable batch inference
B) Implement model cascading with Haiku for simple queries
C) Purchase 6-month provisioned throughput
D) Enable prompt caching

**Answer: B** — Model cascading is Level 1 (highest impact). Route simple queries to Haiku at ~1/12th the cost. Batch (A) doesn't work for real-time chatbots. Provisioned throughput (C) saves 10-30%, not 50%. Prompt caching (D) reduces prefix costs but not the per-query model cost differential.

---

**Q13.** Which Bedrock API reduces time-to-first-token for user-facing applications?

A) `InvokeModel`
B) `Converse`
C) `ConverseStream`
D) `CreateModelInvocationJob`

**Answer: C** — `ConverseStream` returns tokens incrementally as they're generated, reducing perceived latency. `InvokeModel` (A) and `Converse` (B) wait for complete response. `CreateModelInvocationJob` (D) is for batch inference.

---

**Q14.** An application's P99 latency is 15 seconds but P50 is 800ms. What does this indicate?

A) The model is too slow for production use
B) A small percentage of requests experience extreme latency (tail latency problem)
C) The average user experience is poor
D) The application needs a faster model for all requests

**Answer: B** — Large gap between P50 and P99 indicates a tail latency problem — most requests are fast but ~1% are extremely slow. This could be caused by cold starts, throttling/retries, complex queries hitting expensive models, or infrastructure issues. The P50 shows most users have an acceptable experience, so a blanket model change (D) is not warranted.

---

**Q15.** A security team asks: "Which users accessed Bedrock models last week?" Which tool provides this information?

A) Model Invocation Logging
B) CloudWatch Metrics
C) AWS CloudTrail
D) AWS X-Ray

**Answer: C** — CloudTrail answers WHO: user identity, IAM role, IP address, timestamp, API name. Model Invocation Logging (A) shows WHAT content was sent. CloudWatch (B) shows aggregate metrics. X-Ray (D) shows request tracing across services.

---

**Q16.** A data processing pipeline needs to summarize 100,000 documents weekly. Results are consumed by a dashboard updated Monday morning. What is the most cost-effective approach?

A) Real-time Bedrock inference with Claude 3.5 Sonnet and Lambda
B) SageMaker real-time endpoint with auto-scaling
C) Bedrock batch inference with Claude 3 Haiku
D) Bedrock on-demand with Claude 3 Haiku and SQS queue

**Answer: C** — Batch inference offers up to 50% cost savings over on-demand, and Haiku is the cheapest capable model. Since results are needed by Monday (not real-time), batch is ideal. Real-time options (A, B, D) are more expensive for offline workloads.

---

**Q17.** A fine-tuned SageMaker model's accuracy has dropped from 92% to 78% over 4 months. The team suspects input data patterns have changed. Which AWS service should they configure?

A) CloudWatch Alarms on InvocationLatency
B) SageMaker Model Monitor (data quality + model quality monitoring)
C) AWS X-Ray tracing
D) Bedrock Guardrails with contextual grounding

**Answer: B** — SageMaker Model Monitor detects data drift (input pattern changes) and model quality drift (accuracy degradation over time). It can alert the team and trigger retraining workflows. CloudWatch (A) monitors latency, not quality. X-Ray (C) traces request flow. Guardrails (D) filter content but don't detect model degradation.

---

## EXAM DAY QUICK REFERENCE — DOMAIN 4

### Cost Optimization: Remember the Hierarchy
1. Model selection (BIGGEST impact) → 2. Token optimization → 3. Caching → 4. Provisioned → 5. Batch → 6. Governance

### Performance: Remember the Distinctions
- Streaming = perceived latency (TTFT), NOT total time
- P99 > P50 gap = tail latency problem
- Inferentia = inference; Trainium = training
- temperature OR topP — never both

### Monitoring: Remember WHO / WHAT / HOW / WHERE
- CloudTrail = WHO called
- Invocation Logging = WHAT content (OPT-IN!)
- CloudWatch = HOW MUCH / HOW FAST
- X-Ray = WHERE bottleneck

---

*Study guide generated by Dr. Priya Ramanathan*
*Domain 4: Operational Efficiency and Optimization — 12% of AIP-C01*
*Lines: ~1,300 | Practice Questions: 17 (4 + 3 + 4 + 6 rapid-fire)*
*Skills referenced: 08_MLOPS_AND_DEPLOYMENT, 02_BEDROCK_AND_MODELS, 07_SECURITY_AND_GOVERNANCE*

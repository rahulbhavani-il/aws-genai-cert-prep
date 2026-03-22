# Section 4 — Model Cascading and Routing

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker multi-model endpoints for cost optimization.
> Now learn how to route GenAI requests to different models based on complexity, cost, and capability.

---

## [WHY] Why Every Request Doesn't Need the Best Model

```
THE COST REALITY:

  Model                        Cost per 1M input tokens (approx.)
  ───────────────────────────  ─────────────────────────────────
  Claude 3 Opus                $15.00
  Claude 3.5 Sonnet            $3.00
  Claude 3 Haiku               $0.25
  Amazon Titan Text Express    $0.20
  Amazon Titan Text Lite       $0.15

  PRICE RATIO: Opus costs 100x more than Titan Text Lite.

  BUT NOT EVERY REQUEST NEEDS OPUS:
    "What are your business hours?"     → Haiku is fine ($0.25)
    "Summarize this 2-page document"    → Sonnet is fine ($3.00)
    "Analyze this 100-page legal brief" → May need Opus ($15.00)

  IF YOU USE OPUS FOR EVERYTHING:
    10,000 requests/day × $15/1M tokens × ~500 tokens avg
    = ~$75/day → ~$2,250/month

  IF YOU ROUTE INTELLIGENTLY:
    8,000 simple requests × Haiku  → ~$1/day
    1,500 medium requests × Sonnet → ~$2.25/day
    500 complex requests × Opus    → ~$3.75/day
    = ~$7/day → ~$210/month

  SAVINGS: ~90% cost reduction with intelligent routing.
```

---

## [CONCEPT] Model Cascading Patterns

```
PATTERN 1: COST-OPTIMIZED CASCADE
  Try the cheapest model first. Escalate if quality is insufficient.

  ┌────────────┐  quality    ┌────────────┐  quality    ┌────────────┐
  │ Haiku      │──check───▶│ Sonnet     │──check───▶│ Opus       │
  │ ($0.25/1M) │  fail      │ ($3.00/1M) │  fail      │ ($15/1M)   │
  └─────┬──────┘            └─────┬──────┘            └─────┬──────┘
        │ pass                    │ pass                    │ pass
        ▼                        ▼                        ▼
    Send response            Send response            Send response

  Pros: Lowest average cost
  Cons: Higher latency for complex requests (multiple model calls)
  Use when: Cost is primary concern, latency tolerance exists

PATTERN 2: COMPLEXITY-BASED ROUTING
  Classify request complexity FIRST, then route to appropriate model.

  ┌──────────┐
  │ Request  │
  └────┬─────┘
       │
  ┌────▼──────────┐
  │  Classifier   │ (rules, small model, or keyword-based)
  └────┬──────────┘
       │
       ├── simple ──────▶ Haiku      (FAQ, greetings, simple lookups)
       ├── medium ──────▶ Sonnet     (summaries, analysis, code)
       └── complex ─────▶ Opus       (legal, multi-step reasoning)

  Pros: Single model call (low latency), cost-optimized
  Cons: Classifier must be accurate (bad routing = bad quality)
  Use when: You can reliably classify request complexity

PATTERN 3: CAPABILITY-BASED ROUTING
  Route based on WHAT the request needs, not how hard it is.

  ┌──────────┐
  │ Request  │
  └────┬─────┘
       │
       ├── needs vision ─────▶ Claude 3 (multimodal)
       ├── needs long context ▶ Claude 3 (200K tokens)
       ├── needs embedding ──▶ Titan Embedding
       ├── needs image gen ──▶ Stable Diffusion / Titan Image
       └── text only ────────▶ Cheapest text model

  Pros: Right tool for the job
  Cons: Requires understanding each model's capabilities
  Use when: Application handles multiple content types

PATTERN 4: INTELLIGENT PROMPT ROUTING (BEDROCK)
  Amazon Bedrock's built-in routing feature.
  Automatically selects the optimal model based on the request.

  You define: a set of models (model pool)
  Bedrock decides: which model handles each request
  
  You don't write the classifier — Bedrock does it for you.

  [EXAM RELEVANCE]
  "Automatically optimize cost across models" → Intelligent prompt routing
  "Manually route based on business rules" → Custom classifier + routing
```

---

## [ANALOGY] Model Cascading as a Triage System

```
HOSPITAL TRIAGE:
  Patient arrives → Triage nurse assesses severity
    Minor (sprained ankle)  → Nurse practitioner (fast, cheap)
    Moderate (broken arm)   → General doctor
    Severe (heart attack)   → Specialist surgeon

  You DON'T send every patient to the surgeon.
  That would be slow (surgeon is busy) and expensive.

MODEL CASCADING:
  Request arrives → Classifier assesses complexity
    Simple (FAQ)          → Haiku (fast, cheap)
    Medium (analysis)     → Sonnet (balanced)
    Complex (reasoning)   → Opus (powerful, expensive)

  You DON'T send every request to Opus.
  That would be slow (more tokens to process) and expensive (100x cost).

  THE SAME PRINCIPLE: Route to the MINIMUM capability needed.
```

---

## [HANDS-ON] Complexity-Based Router

```python
"""
MODEL ROUTING — COMPLEXITY-BASED
Route requests to appropriate models based on classification.
"""
import boto3
import re

bedrock_runtime = boto3.client('bedrock-runtime')

# ── Model tiers ──
MODELS = {
    'simple': 'anthropic.claude-3-haiku-20240307-v1:0',
    'medium': 'anthropic.claude-3-sonnet-20240229-v1:0',
    'complex': 'anthropic.claude-3-5-sonnet-20241022-v2:0',
}

# ── Simple rule-based classifier ──
COMPLEX_INDICATORS = [
    'analyze', 'compare and contrast', 'evaluate', 'synthesize',
    'multi-step', 'legal', 'regulatory', 'comprehensive review'
]

SIMPLE_INDICATORS = [
    'what is', 'define', 'list', 'when was', 'how many',
    'yes or no', 'true or false', 'hello', 'thank you'
]

def classify_complexity(user_message):
    """Classify request complexity based on content."""
    msg_lower = user_message.lower()
    
    # Check for complex indicators
    for indicator in COMPLEX_INDICATORS:
        if indicator in msg_lower:
            return 'complex'
    
    # Check for simple indicators
    for indicator in SIMPLE_INDICATORS:
        if indicator in msg_lower:
            return 'simple'
    
    # Check message length as a proxy
    word_count = len(user_message.split())
    if word_count < 15:
        return 'simple'
    elif word_count < 50:
        return 'medium'
    else:
        return 'complex'


def route_and_invoke(user_message, system=None):
    """Classify, route, and invoke the appropriate model."""
    complexity = classify_complexity(user_message)
    model_id = MODELS[complexity]
    
    kwargs = {
        'modelId': model_id,
        'messages': [{'role': 'user', 'content': [{'text': user_message}]}],
        'inferenceConfig': {'maxTokens': 1024, 'temperature': 0.5}
    }
    if system:
        kwargs['system'] = [{'text': system}]
    
    response = bedrock_runtime.converse(**kwargs)
    
    return {
        'text': response['output']['message']['content'][0]['text'],
        'model_used': model_id,
        'complexity': complexity,
        'tokens': response['usage']
    }


# ── Examples ──
# Simple → routes to Haiku
result = route_and_invoke("What is Amazon S3?")
print(f"[{result['complexity']}] {result['model_used']}")

# Complex → routes to Claude 3.5 Sonnet
result = route_and_invoke(
    "Analyze the security implications of using VPC endpoints "
    "vs public endpoints for Bedrock, comparing cost, latency, "
    "and compliance requirements across multiple AWS accounts."
)
print(f"[{result['complexity']}] {result['model_used']}")
```

---

## [HANDS-ON] Cost-Optimized Cascade

```python
"""
MODEL CASCADING — COST-OPTIMIZED
Try cheap model first, escalate if quality is insufficient.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')

CASCADE_CHAIN = [
    {
        'model_id': 'anthropic.claude-3-haiku-20240307-v1:0',
        'tier': 'fast',
        'max_tokens': 512,
    },
    {
        'model_id': 'anthropic.claude-3-sonnet-20240229-v1:0',
        'tier': 'balanced',
        'max_tokens': 1024,
    },
    {
        'model_id': 'anthropic.claude-3-5-sonnet-20241022-v2:0',
        'tier': 'powerful',
        'max_tokens': 2048,
    },
]


def quality_check(response_text, user_message):
    """
    Simple quality check. In production, this could use:
    - Another model to evaluate quality
    - Heuristic rules (response length, keyword presence)
    - Contextual grounding check via Guardrails
    """
    # Basic checks
    if len(response_text.strip()) < 20:
        return False  # Too short — probably not useful
    
    if "I don't know" in response_text or "I'm not sure" in response_text:
        return False  # Model uncertain — try a more capable one
    
    if response_text.count('.') < 2 and len(user_message) > 50:
        return False  # Short answer to a complex question
    
    return True


def cascade_invoke(user_message, system=None):
    """Try models from cheapest to most capable."""
    for tier_config in CASCADE_CHAIN:
        kwargs = {
            'modelId': tier_config['model_id'],
            'messages': [{'role': 'user', 'content': [{'text': user_message}]}],
            'inferenceConfig': {
                'maxTokens': tier_config['max_tokens'],
                'temperature': 0.5
            }
        }
        if system:
            kwargs['system'] = [{'text': system}]
        
        response = bedrock_runtime.converse(**kwargs)
        response_text = response['output']['message']['content'][0]['text']
        
        if quality_check(response_text, user_message):
            return {
                'text': response_text,
                'model_used': tier_config['model_id'],
                'tier': tier_config['tier'],
                'tokens': response['usage'],
                'cascade_depth': CASCADE_CHAIN.index(tier_config) + 1
            }
    
    # If all fail quality check, return last (most capable) response
    return {
        'text': response_text,
        'model_used': CASCADE_CHAIN[-1]['model_id'],
        'tier': 'powerful (fallthrough)',
        'tokens': response['usage'],
        'cascade_depth': len(CASCADE_CHAIN)
    }
```

---

## [CONCEPT] Cross-Region Inference

```
WHAT: Route Bedrock requests across multiple AWS regions automatically.

WHY: 
  - Increases effective throughput (combines quotas from multiple regions)
  - Provides availability if one region has issues
  - No code changes — handled by Bedrock inference profiles

HOW IT WORKS:
  You create or use an inference profile that maps to multiple regions.
  Bedrock automatically routes to the best available region.

  ┌──────────┐    inference    ┌───────────────────┐
  │ Your App │───profile ID──▶│ Bedrock Routing   │
  └──────────┘                │                   │
                              │  ├── us-east-1 ✓  │
                              │  ├── us-west-2 ✓  │
                              │  └── eu-west-1 ✓  │
                              └───────────────────┘

  USAGE — Same Converse API, different model ID:
    # Instead of a specific model:
    modelId='anthropic.claude-3-sonnet-20240229-v1:0'
    
    # Use a cross-region inference profile:
    modelId='us.anthropic.claude-3-sonnet-20240229-v1:0'
    #        ^^ prefix indicates cross-region profile

  DATA RESIDENCY NOTE:
    Data may be processed in any of the profile's regions.
    Verify compliance requirements before enabling cross-region.

  [EXAM RELEVANCE]
  "Increase throughput without provisioning" → Cross-region inference
  "Handle regional outages" → Cross-region inference profiles
  "Guaranteed capacity in one region" → Provisioned throughput (not cross-region)
```

---

## [CONCEPT] Prompt Caching

```
WHAT: Cache repeated prompt prefixes to reduce cost and latency.

WHY:
  Many applications send the SAME system prompt and context with
  every request. Without caching, you pay full price every time.

  Example — Customer support bot:
    System prompt (2,000 tokens) + FAQ context (5,000 tokens)
    = 7,000 tokens of IDENTICAL content sent with EVERY request
    
    1,000 requests/day × 7,000 tokens = 7M wasted tokens/day

HOW PROMPT CACHING WORKS:
  1. First request: Full processing + cached (higher cost)
  2. Subsequent requests with same prefix: Cache hit (reduced cost)
  3. Cache has TTL — expires after inactivity

  ┌───────────────────────────────────────┐
  │        REQUEST STRUCTURE              │
  ├───────────────────────────────────────┤
  │ System prompt     ┐                   │
  │ (2,000 tokens)    │ CACHED PREFIX     │
  │                   │ (pay once, reuse) │
  │ Context/docs      │                   │
  │ (5,000 tokens)    ┘                   │
  ├───────────────────────────────────────┤
  │ User message       ← UNIQUE PER REQ  │
  │ (100 tokens)       (always processed) │
  └───────────────────────────────────────┘

  COST SAVINGS:
    Cache write: ~25% more than standard price (one-time)
    Cache read:  ~90% less than standard price (every subsequent)
    Break-even:  ~2-3 requests with same prefix

  IMPLEMENTATION (Anthropic models on Bedrock):
    Use additionalModelRequestFields with cache_control markers
    in the system prompt or conversation prefix.

  [EXAM RELEVANCE]
  "Reduce cost for repeated system prompts" → Prompt caching
  "Reduce latency for long context" → Prompt caching
  NOT: "Cache model responses" — that's application-level caching
```

---

## [COMMON ERROR] Three Cascading/Routing Mistakes

```
MISTAKE 1: ROUTING ALL REQUESTS TO THE MOST CAPABLE MODEL
  Wrong: "We use Claude 3 Opus for everything to ensure quality."
  Problem: 80%+ of requests are simple and don't need Opus.
           You're paying 100x more than necessary for those.
  Fix: Implement complexity-based routing or intelligent prompt routing.
       Route simple requests to Haiku, complex to Sonnet/Opus.

MISTAKE 2: CASCADE WITHOUT QUALITY CHECK
  Wrong: Trying cheap model first, always accepting its response.
  Problem: That's just "always use the cheap model" — no cascading.
           Quality suffers on complex requests.
  Fix: Implement a quality check between cascade tiers.
       Check response length, confidence indicators, or use 
       contextual grounding to verify answer quality.

MISTAKE 3: CROSS-REGION WITHOUT DATA RESIDENCY CHECK
  Wrong: Enabling cross-region inference for a regulated application.
  Problem: Data may be processed in regions that violate compliance.
           e.g., EU data processed in us-east-1 violates GDPR.
  Fix: Check which regions the inference profile routes to.
       Verify all regions meet your data residency requirements.
       If restricted, use single-region with provisioned throughput.
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Cascading

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Optimize GenAI costs while maintaining quality"
  → Model cascading: route by complexity, use cheapest capable model

  Pattern 2: "Automatically select the best model for each request"
  → Bedrock intelligent prompt routing

  Pattern 3: "Increase throughput during peak traffic"
  → Cross-region inference (distributes load)
  → Provisioned throughput (guaranteed capacity)

  Pattern 4: "Reduce cost of repeated long system prompts"
  → Prompt caching

  Pattern 5: "Handle 1000 requests/sec with predictable latency"
  → Provisioned throughput (not cross-region or cascading)

TRAP ANSWERS:
  ✗ "Use the most powerful model for reliability" — cost is a factor
  ✗ "Cross-region for guaranteed latency" — it's for throughput/availability
  ✗ "Prompt caching for unique requests" — only helps with repeated prefixes
  ✗ "Cascading reduces latency" — cascading can INCREASE latency (multiple calls)

DECISION SHORTCUT:
  "Reduce cost, maintain quality" → Model cascading / routing
  "Automate model selection" → Intelligent prompt routing
  "Increase throughput" → Cross-region inference
  "Guaranteed capacity" → Provisioned throughput
  "Reduce cost, repeated context" → Prompt caching
```

---

## Section 4 Checkpoint

Before continuing to Section 5, confirm you can:

- [ ] Explain the cost difference between model tiers (up to 100x)
- [ ] Describe 3 cascading patterns (cost-optimized, complexity-based, capability-based)
- [ ] Implement a complexity-based router with model selection
- [ ] Use cross-region inference profiles for throughput and availability
- [ ] Explain prompt caching mechanics and break-even point
- [ ] Choose between cascading, cross-region, and provisioned throughput

---

## Practice Questions

### Question 1

```
A company processes 50,000 customer support requests daily through 
Bedrock. Analysis shows 70% are simple FAQ-type questions, 25% 
require moderate analysis, and 5% need complex reasoning.

Which approach BEST optimizes cost while maintaining quality?

A. Use Claude 3 Opus for all requests to ensure best quality
B. Route requests by complexity: Haiku for simple, Sonnet for 
   moderate, Opus for complex
C. Use only Claude 3 Haiku for all requests to minimize cost
D. Batch all requests and process overnight with batch inference

ANSWER: B

EXPLANATION:
  B is correct: Complexity-based routing sends each request to the 
  MINIMUM capable model. 70% of requests use the cheapest model 
  (Haiku), 25% use mid-tier (Sonnet), and only 5% use the expensive 
  model (Opus). This reduces costs by ~80-90% compared to using 
  Opus everywhere while maintaining quality where it matters.

  A is wrong: Using Opus for everything costs ~100x more for the
  70% of simple requests that Haiku handles perfectly.
  C is wrong: Haiku alone can't handle complex reasoning tasks —
  quality suffers on the 30% of non-simple requests.
  D is wrong: Customer support is real-time — overnight batch 
  processing doesn't meet the use case requirements.
```

### Question 2

```
An application sends a 5,000-token system prompt and 3,000-token 
knowledge base context with every request. The user message averages 
100 tokens. The team wants to reduce per-request costs.

Which feature is MOST effective?

A. Model cascading to use cheaper models
B. Prompt caching for the repeated prefix
C. Cross-region inference for better throughput
D. Reducing the maxTokens output parameter

ANSWER: B

EXPLANATION:
  B is correct: The system prompt (5,000 tokens) and KB context 
  (3,000 tokens) are identical across requests — 8,000 tokens 
  of repeated content. Prompt caching charges full price on the 
  first request but ~90% less for cached tokens on subsequent 
  requests. For 8,000 repeated tokens per request, the savings 
  are substantial.

  A is wrong: Model cascading reduces cost by using cheaper models,
  but you still pay for the same 8,000 repeated tokens per request.
  C is wrong: Cross-region inference increases throughput, not 
  cost per request.
  D is wrong: maxTokens limits OUTPUT length. The cost issue here 
  is repeated INPUT tokens, not output length.
```

### Question 3

```
A global application experiences occasional throttling in us-east-1 
during peak European business hours. The team needs to maintain 
availability without committing to guaranteed capacity.

Which solution addresses this with MINIMAL cost commitment?

A. Provisioned throughput in us-east-1
B. Cross-region inference profile including us-east-1 and eu-west-1
C. Deploy a separate application stack in eu-west-1
D. Implement client-side rate limiting

ANSWER: B

EXPLANATION:
  B is correct: A cross-region inference profile distributes 
  requests across multiple regions, increasing effective throughput 
  without provisioned capacity. Requests that would be throttled 
  in us-east-1 are automatically routed to eu-west-1. No 
  upfront commitment — you pay on-demand rates in each region.

  A is wrong: Provisioned throughput provides guaranteed capacity 
  but requires upfront commitment (the question says "minimal cost 
  commitment").
  C is wrong: Deploying a separate stack adds operational complexity
  and requires application-level routing logic.
  D is wrong: Client-side rate limiting prevents throttling by 
  SLOWING DOWN requests — users still experience delays.
```

---

*"The best model for a request isn't always the most powerful one. It's the CHEAPEST one that produces an acceptable answer. Model cascading is the auto-scaling of intelligence — use more when you need it, less when you don't."* — Dr. Sage Patel

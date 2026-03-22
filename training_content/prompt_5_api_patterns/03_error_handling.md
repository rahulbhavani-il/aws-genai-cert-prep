# Section 3 — Error Handling and Resilience

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker endpoint errors (ModelError, ValidationError).
> Now learn Bedrock-specific failure modes and production-grade retry patterns.

---

## [WHY] Why GenAI Error Handling Is Different

```
WHAT YOU KNOW FROM SAGEMAKER:
  SageMaker endpoint errors are relatively simple:
    - ModelError: model inference failed
    - ValidationError: bad input format
    - ThrottlingException: too many requests
  
  The model either works or it doesn't. Outputs are deterministic.

WHAT CHANGES WITH GENAI:
  1. MORE FAILURE MODES — Context window limits, model warming,
     content safety blocks, guardrail interventions
  2. NON-DETERMINISTIC — Same input can succeed or fail depending
     on model state, load, and generated content
  3. COST PER TOKEN — Retrying wastes money (you pay for input tokens
     even on failed generations)
  4. SAFETY BLOCKS — "Success" can mean the model refused to answer
     (not an error, but not useful)
  
  RESULT: You need smarter error handling that distinguishes:
    - Transient errors: Retry with backoff (throttling, timeout)
    - Permanent errors: Don't retry (validation, access denied)
    - Partial success: Handle gracefully (guardrail block, truncation)
```

---

## [CONCEPT] Bedrock Error Taxonomy

```
┌─────────────────────────────────┬──────────┬───────────────────────┐
│ ERROR                           │ HTTP     │ RETRY?                │
├─────────────────────────────────┼──────────┼───────────────────────┤
│ ThrottlingException             │ 429      │ YES — backoff + jitter│
│ ServiceQuotaExceededException   │ 402      │ YES — longer backoff  │
│ ModelTimeoutException           │ 408      │ YES — with backoff    │
│ ModelNotReadyException          │ 503      │ YES — model warming   │
│ InternalServerException         │ 500      │ YES — transient       │
│ ServiceUnavailableException     │ 503      │ YES — transient       │
├─────────────────────────────────┼──────────┼───────────────────────┤
│ ValidationException             │ 400      │ NO — fix the input    │
│ AccessDeniedException           │ 403      │ NO — fix IAM/model    │
│ ResourceNotFoundException       │ 404      │ NO — fix model ID     │
│ ModelStreamErrorException       │ varies   │ YES — retry full req  │
│ ModelErrorException             │ 424      │ MAYBE — depends on    │
│                                 │          │ model-specific cause  │
└─────────────────────────────────┴──────────┴───────────────────────┘

CRITICAL DISTINCTION:
  TRANSIENT (retry):
    ThrottlingException — you're sending too fast, slow down
    ModelTimeoutException — model took too long, try again
    ModelNotReadyException — provisioned model still warming up
    500/503 — AWS internal issue, usually brief

  PERMANENT (don't retry):
    ValidationException — your input is wrong (bad format, too long)
    AccessDeniedException — wrong IAM permissions or model not enabled
    ResourceNotFoundException — model ID doesn't exist

  THE EXPENSIVE MISTAKE: Retrying ValidationException.
  You pay for input token processing even when the response fails.
  Retrying a bad request wastes money on the same broken input.
```

---

## [ANALOGY] Error Handling as a Phone Call

```
TRANSIENT ERRORS (retry):
  ThrottlingException = "All lines are busy. Please try again later."
  → Wait a bit, then call back. The line will free up.

  ModelTimeoutException = "The call dropped due to poor signal."
  → Try calling again. Connection may be better this time.

  ModelNotReadyException = "The office is opening. Please hold."
  → Wait for the model to warm up. It's coming online.

PERMANENT ERRORS (don't retry):
  ValidationException = "You dialed a wrong number format."
  → Calling the same wrong number won't help. Fix the number.

  AccessDeniedException = "You're not authorized to make this call."
  → Calling again won't grant you permission. Fix your credentials.

  ResourceNotFoundException = "This number doesn't exist."
  → The model ID is wrong. No amount of retrying helps.

THE RULE: If the error is about YOUR REQUEST, don't retry.
          If the error is about THE SERVICE, retry with backoff.
```

---

## [HANDS-ON] Production Error Handler

```python
"""
BEDROCK ERROR HANDLING — PRODUCTION IMPLEMENTATION
Smart retry logic that distinguishes transient from permanent errors.
"""
import boto3
import time
import random
import logging
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)

# ── Error classification ──
RETRYABLE_ERRORS = {
    'ThrottlingException',
    'ServiceQuotaExceededException',
    'ModelTimeoutException',
    'ModelNotReadyException',
    'InternalServerException',
    'ServiceUnavailableException',
    'ModelStreamErrorException',
}

NON_RETRYABLE_ERRORS = {
    'ValidationException',
    'AccessDeniedException',
    'ResourceNotFoundException',
}


def invoke_with_retry(client, model_id, messages, 
                      system=None, inference_config=None,
                      max_retries=3, base_delay=1.0):
    """
    Invoke Converse API with exponential backoff + jitter.
    Only retries transient errors. Fails fast on permanent errors.
    """
    inference_config = inference_config or {
        'maxTokens': 1024,
        'temperature': 0.5
    }
    
    last_exception = None
    
    for attempt in range(max_retries + 1):
        try:
            kwargs = {
                'modelId': model_id,
                'messages': messages,
                'inferenceConfig': inference_config
            }
            if system:
                kwargs['system'] = [{'text': system}]
            
            response = client.converse(**kwargs)
            
            # Check for non-error but problematic responses
            stop_reason = response.get('stopReason')
            if stop_reason == 'guardrail_intervened':
                logger.warning("Guardrail blocked response")
                # Don't retry — guardrail will block again
                return response
            
            if stop_reason == 'max_tokens':
                logger.info("Response truncated at max_tokens")
                # Return as-is — caller decides if continuation needed
            
            return response
            
        except ClientError as e:
            error_code = e.response['Error']['Code']
            error_message = e.response['Error']['Message']
            last_exception = e
            
            # ── Permanent error: fail immediately ──
            if error_code in NON_RETRYABLE_ERRORS:
                logger.error(
                    f"Non-retryable error: {error_code} — {error_message}"
                )
                raise  # Don't retry
            
            # ── Transient error: retry with backoff ──
            if error_code in RETRYABLE_ERRORS:
                if attempt < max_retries:
                    # Exponential backoff with full jitter
                    delay = base_delay * (2 ** attempt)
                    jitter = random.uniform(0, delay)
                    wait_time = jitter
                    
                    logger.warning(
                        f"Retryable error: {error_code} "
                        f"(attempt {attempt + 1}/{max_retries + 1}). "
                        f"Waiting {wait_time:.1f}s"
                    )
                    time.sleep(wait_time)
                    continue
                else:
                    logger.error(
                        f"Max retries exceeded for {error_code}"
                    )
                    raise
            
            # ── Unknown error: log and raise ──
            logger.error(f"Unknown error: {error_code} — {error_message}")
            raise
    
    raise last_exception


# ── Usage ──
bedrock_runtime = boto3.client('bedrock-runtime')

try:
    response = invoke_with_retry(
        client=bedrock_runtime,
        model_id='anthropic.claude-3-sonnet-20240229-v1:0',
        messages=[{
            'role': 'user',
            'content': [{'text': 'What is Amazon Bedrock?'}]
        }],
        system='You are a concise AWS expert.',
        max_retries=3,
        base_delay=1.0
    )
    print(response['output']['message']['content'][0]['text'])

except ClientError as e:
    error_code = e.response['Error']['Code']
    if error_code == 'ValidationException':
        print(f"Invalid request: {e.response['Error']['Message']}")
    elif error_code == 'AccessDeniedException':
        print("Check IAM permissions and model access.")
    else:
        print(f"Failed after retries: {error_code}")
```

---

## [CONCEPT] Exponential Backoff with Jitter

```
WHY JITTER MATTERS:

  Without jitter (all clients retry at same intervals):
  
    Time 0:  100 requests → throttled
    Time 1s: 100 retries  → throttled again (thundering herd)
    Time 2s: 100 retries  → throttled again
    Time 4s: 100 retries  → throttled again

  With full jitter (each client waits a random amount):
  
    Time 0:    100 requests → throttled
    Time 0.3s: 15 retries  → some succeed
    Time 0.8s: 20 retries  → most succeed
    Time 1.5s: 25 retries  → all succeed
    Time 3.2s: remaining succeed

  FORMULA:
    delay = random(0, base_delay * 2^attempt)

    Attempt 0: random(0, 1s)  → wait 0-1s
    Attempt 1: random(0, 2s)  → wait 0-2s
    Attempt 2: random(0, 4s)  → wait 0-4s
    Attempt 3: random(0, 8s)  → wait 0-8s

  [EXAM RELEVANCE]
  "Handle ThrottlingException" → exponential backoff WITH jitter
  NOT just: "exponential backoff" (missing jitter = thundering herd)
  NOT: "increase rate limit" (that's a service quota request)
```

---

## [CONCEPT] Circuit Breaker Pattern

```
WHAT: A pattern that stops calling a failing service to prevent
      cascade failures and wasted costs.

WHY: If Bedrock is having an outage, retrying hundreds of requests:
     - Wastes money (you're still charged for attempts)
     - Delays fallback (user waits through retries before getting error)
     - Makes the outage worse (more load on struggling service)

HOW IT WORKS:

  ┌────────┐  success  ┌────────┐  failure count    ┌────────┐
  │ CLOSED │──────────▶│ CLOSED │──exceeds threshold─▶│ OPEN   │
  │(normal)│          │(normal)│                    │(reject)│
  └────────┘          └────────┘                    └───┬────┘
                                                        │
                                    timer expires       │
                                                        ▼
                                                   ┌──────────┐
                                              ┌────│HALF-OPEN │
                                              │    │(test one)│
                                              │    └──────────┘
                                   success    │         │ failure
                                              ▼         ▼
                                         ┌────────┐ ┌────────┐
                                         │ CLOSED │ │ OPEN   │
                                         └────────┘ └────────┘

  STATES:
    CLOSED:    Normal operation. Track failure count.
    OPEN:      All requests immediately rejected. Wait for timeout.
    HALF-OPEN: Allow ONE test request. Success → CLOSED. Fail → OPEN.

  IN PRACTICE FOR BEDROCK:
    - Threshold: 5 consecutive failures in 60 seconds
    - Open duration: 30 seconds
    - Half-open: try one request
    - While OPEN: use fallback (different model, cached response, error message)
```

```python
"""
SIMPLE CIRCUIT BREAKER FOR BEDROCK
"""
import time

class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=30):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failure_count = 0
        self.last_failure_time = 0
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def can_execute(self):
        if self.state == 'CLOSED':
            return True
        elif self.state == 'OPEN':
            # Check if recovery timeout has passed
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = 'HALF_OPEN'
                return True  # Allow one test request
            return False
        elif self.state == 'HALF_OPEN':
            return True  # Already in test mode
        return False
    
    def record_success(self):
        self.failure_count = 0
        self.state = 'CLOSED'
    
    def record_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = 'OPEN'
        if self.state == 'HALF_OPEN':
            self.state = 'OPEN'  # Test failed, go back to OPEN


# ── Usage with Bedrock ──
circuit = CircuitBreaker(failure_threshold=5, recovery_timeout=30)

def safe_invoke(client, model_id, messages):
    if not circuit.can_execute():
        # Circuit is OPEN — use fallback
        return {"fallback": True, "message": "Service temporarily unavailable"}
    
    try:
        response = invoke_with_retry(client, model_id, messages, max_retries=2)
        circuit.record_success()
        return response
    except Exception:
        circuit.record_failure()
        raise
```

---

## [CONCEPT] Fallback with Model Cascading on Error

```
WHAT: If primary model fails, automatically fall back to alternative.

WHY: Production systems need availability. One model's outage 
     shouldn't take down your application.

PATTERN:
  1. Try primary model (e.g., Claude 3 Sonnet)
  2. If transient error → retry with backoff
  3. If retries exhausted OR circuit open → try fallback model
  4. If fallback fails → return error to user

  ┌──────────────┐  fail  ┌──────────────┐  fail  ┌──────────┐
  │ Claude Sonnet │──────▶│ Claude Haiku  │──────▶│ Error    │
  │ (primary)     │       │ (fallback)    │       │ Response │
  └──────────────┘       └──────────────┘       └──────────┘
         │ success              │ success
         ▼                      ▼
    Normal response        Degraded response
    (high quality)         (faster, cheaper, possibly lower quality)
```

```python
"""
MODEL FALLBACK CHAIN
Try models in order until one succeeds.
"""
from botocore.exceptions import ClientError

MODEL_CHAIN = [
    'anthropic.claude-3-sonnet-20240229-v1:0',   # Primary
    'anthropic.claude-3-haiku-20240307-v1:0',     # Fast fallback
    'amazon.titan-text-express-v1',                # Last resort
]

def invoke_with_fallback(client, messages, system=None):
    """Try each model in the chain until one succeeds."""
    last_error = None
    
    for model_id in MODEL_CHAIN:
        try:
            response = invoke_with_retry(
                client=client,
                model_id=model_id,
                messages=messages,
                system=system,
                max_retries=2  # Fewer retries per model to fail fast
            )
            if model_id != MODEL_CHAIN[0]:
                logger.info(f"Fell back to {model_id}")
            return response
            
        except ClientError as e:
            error_code = e.response['Error']['Code']
            # Don't try fallbacks for permanent errors
            if error_code in NON_RETRYABLE_ERRORS:
                raise
            last_error = e
            logger.warning(f"{model_id} failed: {error_code}. Trying next.")
            continue
    
    raise last_error  # All models failed
```

---

## [COMMON ERROR] Three Error Handling Mistakes

```
MISTAKE 1: RETRYING ValidationException
  Wrong: Treating all errors the same → retry everything.
  Symptom: Application retries 3 times on bad input, paying for 
           input tokens each time, before finally failing.
  Fix: Classify errors. ValidationException means your input is 
       wrong. No amount of retrying will fix it. Fail immediately 
       and return a useful error message.

  COST IMPACT:
    Bad request with 5000 input tokens, 3 retries:
    = 4 × 5000 tokens charged = 20,000 input tokens wasted

MISTAKE 2: BACKOFF WITHOUT JITTER
  Wrong: time.sleep(2 ** attempt) — same delay for all clients.
  Symptom: Thundering herd — all clients retry at the same moment,
           causing another round of throttling.
  Fix: Add random jitter: time.sleep(random.uniform(0, 2 ** attempt))
       This spreads retries over time, reducing burst load.

MISTAKE 3: NO FALLBACK STRATEGY
  Wrong: Application returns 500 error when primary model is throttled.
  Symptom: User sees "Service unavailable" during peak traffic.
  Fix: Implement model cascading — fall back to a smaller/cheaper model.
       A degraded response is better than no response.
       
  ACCEPTABLE DEGRADATION:
    Primary (Sonnet) unavailable → Fallback (Haiku):
      - Slightly lower quality → user gets an answer
    vs.
    Primary (Sonnet) unavailable → No fallback:
      - User gets an error → loses trust in the application
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Error Handling

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Application receives ThrottlingException frequently"
  → Implement exponential backoff WITH jitter
  → Request service quota increase if consistently hitting limits
  → Consider provisioned throughput for guaranteed capacity

  Pattern 2: "How to handle model timeout?"
  → Retry with backoff. ModelTimeoutException is transient.
  → Consider reducing maxTokens or prompt length

  Pattern 3: "Application should maintain availability during model outages"
  → Model fallback chain (primary → secondary → tertiary)
  → Circuit breaker pattern to detect outages quickly

  Pattern 4: "Distinguish between client errors and service errors"
  → 4xx = client error (your fault, don't retry)
  → 5xx = service error (transient, retry with backoff)
  → Exception: 429 (throttling) is 4xx but IS retryable

  Pattern 5: "Reduce cost of failed requests"
  → Don't retry non-retryable errors
  → Validate input before calling the API
  → Use circuit breaker to stop hammering failing services

TRAP ANSWERS:
  ✗ "Always retry 3 times for all errors" — wastes money on permanent errors
  ✗ "Exponential backoff without jitter" — causes thundering herd
  ✗ "Increase timeout to avoid ModelTimeoutException" — timeout is server-side
  ✗ "AccessDeniedException → retry later" — NO, fix IAM permissions

DECISION SHORTCUT:
  "ThrottlingException" → Backoff + jitter + (maybe) quota increase
  "ValidationException" → Fix input, don't retry
  "Model unavailable" → Fallback model + circuit breaker
  "Persistent failures" → Circuit breaker pattern
  "Cost optimization for errors" → Don't retry permanent errors
```

---

## Bedrock Rate Limits Reference

```
RATE LIMITS (vary by model and account):

  ON-DEMAND:
    Requests per minute (RPM): Model-specific (e.g., 50-1000 RPM)
    Tokens per minute (TPM): Model-specific (e.g., 100K-1M TPM)
    
    These are ACCOUNT-LEVEL limits, shared across all applications
    using the same AWS account and model.

  PROVISIONED THROUGHPUT:
    Guaranteed model units (no throttling within allocation)
    Higher cost but predictable performance
    
    Use when: Consistent high volume, latency-sensitive workloads

  CROSS-REGION INFERENCE:
    Route requests to models in multiple regions
    Increases effective throughput without provisioning
    Automatic failover if one region is overloaded

  [EXAM RELEVANCE]
  "Guaranteed capacity" → Provisioned throughput
  "Increase throughput without provisioning" → Cross-region inference
  "Hit rate limits occasionally" → Backoff + jitter (cheapest fix)
  "Consistently hitting rate limits" → Quota increase or provisioned
```

---

## Section 3 Checkpoint

Before continuing to Section 4, confirm you can:

- [ ] Classify Bedrock errors as transient (retry) or permanent (don't retry)
- [ ] Implement exponential backoff WITH jitter for ThrottlingException
- [ ] Explain why retrying ValidationException wastes money
- [ ] Design a circuit breaker for Bedrock API calls
- [ ] Implement a model fallback chain for high availability
- [ ] Choose between on-demand, provisioned throughput, and cross-region inference

---

## Practice Questions

### Question 1

```
An application using Bedrock's Converse API frequently receives 
ThrottlingException (429) during peak hours. The team implements 
retry logic with a fixed 2-second delay between retries.

What improvement would MOST reduce throttling impact?

A. Increase the retry delay to 10 seconds
B. Add exponential backoff with random jitter
C. Switch to InvokeModel instead of Converse
D. Disable retries and return errors to users

ANSWER: B

EXPLANATION:
  B is correct: Exponential backoff increases the delay between 
  retries (1s, 2s, 4s, 8s...), and jitter adds randomness so 
  that multiple clients don't retry at the exact same time. This 
  prevents the "thundering herd" problem where all retries hit 
  the service simultaneously, causing more throttling.

  A is wrong: A fixed delay (even longer) still causes all clients
  to retry at the same intervals → thundering herd persists.
  C is wrong: InvokeModel and Converse share the same rate limits.
  Switching APIs doesn't change throttling behavior.
  D is wrong: Returning errors degrades user experience. Retries
  with proper backoff handle transient throttling gracefully.
```

### Question 2

```
A developer's Bedrock application retries all errors 3 times with 
backoff. They notice high costs even when their main feature is 
broken due to incorrect model IDs.

Which error should they STOP retrying to reduce wasted costs?

A. ThrottlingException
B. ModelTimeoutException
C. ResourceNotFoundException
D. InternalServerException

ANSWER: C

EXPLANATION:
  C is correct: ResourceNotFoundException (404) means the model ID 
  doesn't exist. This is a PERMANENT error — retrying it will 
  never succeed because the model ID is wrong. Each retry wastes 
  API call overhead. The fix is to correct the model ID in the 
  application configuration.

  A is wrong: ThrottlingException IS retryable — the request is 
  valid, the service is just temporarily overloaded.
  B is wrong: ModelTimeoutException IS retryable — the model may
  succeed on the next attempt.
  D is wrong: InternalServerException IS retryable — it's a 
  transient AWS service issue.
```

### Question 3

```
A production GenAI application needs to maintain 99.9% availability. 
The primary model (Claude 3 Sonnet) occasionally experiences brief 
outages lasting 1-2 minutes.

Which architecture pattern provides the BEST availability?

A. Retry with exponential backoff up to 2 minutes
B. Provisioned throughput for the primary model
C. Circuit breaker with automatic fallback to a secondary model
D. Increase the request timeout to 120 seconds

ANSWER: C

EXPLANATION:
  C is correct: A circuit breaker detects when the primary model is 
  failing and immediately routes requests to a secondary model 
  (e.g., Claude 3 Haiku). Users get responses (possibly lower 
  quality) instead of errors. When the primary recovers, the 
  circuit breaker automatically switches back.

  A is wrong: Retrying for 2 minutes means users wait 2 minutes 
  with no response — terrible experience even if it eventually works.
  B is wrong: Provisioned throughput guarantees capacity but doesn't 
  protect against model outages (the model itself is unavailable).
  D is wrong: Increasing timeout doesn't help if the model is 
  completely unavailable. Users just wait longer before failing.
```

---

*"The cheapest bug to fix is the one you don't retry. Classify your errors: if it's your fault (validation), fix it. If it's a transient issue (throttling), wait and try again. If it's persistent (outage), switch to a fallback."* — Dr. Sage Patel

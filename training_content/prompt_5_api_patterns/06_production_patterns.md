# Section 6 — Production API Patterns

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker batch transform and endpoint auto-scaling.
> Now learn Bedrock production patterns: context management, batch inference, caching, and deployment.

---

## [WHY] Why Production Patterns Matter

```
GOING FROM PROTOTYPE TO PRODUCTION:

  Prototype:
    - One user, one conversation
    - Unlimited tokens, no cost concern
    - No error handling, no logging
    - "It works on my machine"

  Production:
    - 10,000 concurrent users
    - Context windows filling up
    - $50K/month token budget
    - 99.9% availability required
    - Full audit trail needed

  THE GAP:
    The Converse API call is the same. But everything AROUND it changes.
    This section covers the patterns that make GenAI work at scale.
```

---

## [CONCEPT] Context Window Management

```
THE PROBLEM:
  Models have a FIXED context window (input + output combined).
  
  Claude 3 Sonnet: 200,000 tokens
  Claude 3 Haiku:  200,000 tokens
  Amazon Titan:    8,000 - 32,000 tokens (varies)
  Llama models:    8,000 - 128,000 tokens (varies)

  A multi-turn conversation GROWS with every turn:
    Turn 1: system(500) + user(100) + assistant(300) = 900 tokens
    Turn 2: all above + user(150) + assistant(400)   = 1,450 tokens
    Turn 5: ...                                       = 4,500 tokens
    Turn 20: ...                                      = 18,000+ tokens
    Turn 100: ...                                     = EXCEEDS WINDOW

  When you exceed the context window:
    → ValidationException: "Input too long for model"
    → Conversation breaks. User loses context.

  YOU MUST MANAGE THIS. The model won't do it for you.

STRATEGIES:

  1. SLIDING WINDOW
     Keep only the last N messages. Drop oldest first.

     Before: [msg1, msg2, msg3, msg4, msg5, msg6, msg7, msg8]
     After:  [system, msg5, msg6, msg7, msg8]  (window = 4 recent)

     Pros: Simple, preserves recent context
     Cons: Loses early conversation context

  2. SUMMARIZATION
     When approaching the limit, summarize old messages into one.

     Before: [msg1, msg2, msg3, msg4, msg5, msg6]
     After:  [summary_of_1_through_4, msg5, msg6]

     Pros: Preserves key points from entire conversation
     Cons: Requires an extra model call to summarize

  3. TOKEN BUDGETING
     Allocate tokens across components:

     ┌──────────────────────────────────────┐
     │ 200,000 token context window          │
     ├──────────────────────────────────────┤
     │ System prompt:        2,000 tokens   │
     │ RAG context:         10,000 tokens   │
     │ Conversation history: 40,000 tokens  │
     │ Reserved for output:   4,000 tokens  │
     │ Buffer:                4,000 tokens  │
     │                                      │
     │ Available remaining: 140,000 tokens  │
     └──────────────────────────────────────┘

     Pros: Predictable, prevents overflow
     Cons: Requires careful token counting
```

---

## [HANDS-ON] Context Window Manager

```python
"""
CONTEXT WINDOW MANAGEMENT
Maintain conversation history within model limits.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')

class ConversationManager:
    def __init__(self, model_id, max_history_tokens=40000,
                 max_output_tokens=2048):
        self.model_id = model_id
        self.max_history_tokens = max_history_tokens
        self.max_output_tokens = max_output_tokens
        self.messages = []
        self.system_prompt = None
    
    def set_system(self, system_text):
        self.system_prompt = system_text
    
    def _estimate_tokens(self, text):
        """Rough token estimate: ~4 characters per token for English."""
        return len(text) // 4
    
    def _total_history_tokens(self):
        total = 0
        for msg in self.messages:
            for content in msg['content']:
                if 'text' in content:
                    total += self._estimate_tokens(content['text'])
        return total
    
    def _trim_history(self):
        """Remove oldest message pairs until within budget."""
        while (self._total_history_tokens() > self.max_history_tokens 
               and len(self.messages) > 2):
            # Remove oldest user-assistant pair
            self.messages.pop(0)  # user message
            if self.messages and self.messages[0]['role'] == 'assistant':
                self.messages.pop(0)  # assistant response
    
    def chat(self, user_message):
        """Send a message, manage history, return response."""
        # Add user message
        self.messages.append({
            'role': 'user',
            'content': [{'text': user_message}]
        })
        
        # Trim if needed
        self._trim_history()
        
        # Build request
        kwargs = {
            'modelId': self.model_id,
            'messages': self.messages,
            'inferenceConfig': {
                'maxTokens': self.max_output_tokens,
                'temperature': 0.5
            }
        }
        if self.system_prompt:
            kwargs['system'] = [{'text': self.system_prompt}]
        
        # Call API
        response = bedrock_runtime.converse(**kwargs)
        assistant_msg = response['output']['message']
        
        # Add assistant response to history
        self.messages.append(assistant_msg)
        
        return assistant_msg['content'][0]['text']


# ── Usage ──
conv = ConversationManager(
    model_id='anthropic.claude-3-sonnet-20240229-v1:0',
    max_history_tokens=40000
)
conv.set_system("You are a helpful AWS expert.")

# Conversation continues for many turns without exceeding context
for i in range(100):
    response = conv.chat(f"Question #{i}: Tell me about AWS service {i}")
    # Old messages automatically trimmed when budget exceeded
```

---

## [CONCEPT] Batch Inference

```
WHAT: Process large volumes of requests offline, asynchronously.
API:  CreateModelInvocationJob

WHEN TO USE:
  - NOT real-time: processing can wait hours
  - HIGH volume: thousands or millions of requests
  - COST SENSITIVE: batch pricing may be lower

HOW IT WORKS:
  1. Prepare input file (JSONL format) in S3
  2. Call CreateModelInvocationJob
  3. Bedrock processes all requests
  4. Results written to output S3 location
  5. Poll job status or use CloudWatch Events

  ┌────────┐  upload  ┌──────┐  create job  ┌─────────┐
  │ JSONL  │────────▶│  S3  │─────────────▶│ Bedrock │
  │ input  │         │      │              │ Batch   │
  └────────┘         └──────┘              └────┬────┘
                                                │ async
                                                ▼
                     ┌──────┐  results     ┌─────────┐
                     │  S3  │◀────────────│ Bedrock │
                     │      │             │ Batch   │
                     └──────┘             └─────────┘

INPUT FORMAT (JSONL — one request per line):
  {"recordId":"1","modelInput":{"messages":[{"role":"user","content":[{"text":"Summarize: ..."}]}],"inferenceConfig":{"maxTokens":500}}}
  {"recordId":"2","modelInput":{"messages":[{"role":"user","content":[{"text":"Summarize: ..."}]}],"inferenceConfig":{"maxTokens":500}}}

USE CASES:
  - Batch summarization of documents
  - Bulk classification or labeling
  - Data enrichment pipelines
  - Content moderation backlog
  - Evaluation/testing across many prompts

  [EXAM RELEVANCE]
  "High volume, non-real-time" → Batch inference (CreateModelInvocationJob)
  "Real-time responses" → Converse or ConverseStream (NOT batch)
  "Process 1 million documents" → Batch inference
```

---

## [HANDS-ON] Batch Inference Setup

```python
"""
BATCH INFERENCE — CreateModelInvocationJob
Process many requests asynchronously via S3.
"""
import boto3
import json

bedrock = boto3.client('bedrock')
s3 = boto3.client('s3')

BUCKET = 'my-batch-inference-bucket'

# ── Step 1: Prepare input file ──
requests = [
    {"recordId": "doc-001", "modelInput": {
        "messages": [{"role": "user", "content": [{"text": "Summarize: AWS Lambda is a serverless compute service..."}]}],
        "inferenceConfig": {"maxTokens": 200, "temperature": 0.2}
    }},
    {"recordId": "doc-002", "modelInput": {
        "messages": [{"role": "user", "content": [{"text": "Summarize: Amazon S3 is an object storage service..."}]}],
        "inferenceConfig": {"maxTokens": 200, "temperature": 0.2}
    }},
    # ... thousands more
]

# Write JSONL to S3
jsonl_content = '\n'.join(json.dumps(r) for r in requests)
s3.put_object(
    Bucket=BUCKET,
    Key='batch-input/summarization-job.jsonl',
    Body=jsonl_content.encode()
)

# ── Step 2: Create batch job ──
response = bedrock.create_model_invocation_job(
    jobName='summarization-batch-001',
    modelId='anthropic.claude-3-haiku-20240307-v1:0',
    roleArn='arn:aws:iam::123456789012:role/BedrockBatchRole',
    inputDataConfig={
        's3InputDataConfig': {
            's3Uri': f's3://{BUCKET}/batch-input/summarization-job.jsonl'
        }
    },
    outputDataConfig={
        's3OutputDataConfig': {
            's3Uri': f's3://{BUCKET}/batch-output/'
        }
    }
)

job_arn = response['jobArn']
print(f"Batch job created: {job_arn}")

# ── Step 3: Monitor job status ──
import time

while True:
    status = bedrock.get_model_invocation_job(jobIdentifier=job_arn)
    job_status = status['status']
    print(f"Status: {job_status}")
    
    if job_status in ('Completed', 'Failed', 'Stopped'):
        break
    time.sleep(30)

if job_status == 'Completed':
    print(f"Results at: s3://{BUCKET}/batch-output/")
    # Download and process results from S3
```

---

## [CONCEPT] API Gateway + Lambda Deployment

```
EXPOSING BEDROCK VIA API GATEWAY:

  WHY: Bedrock APIs require AWS credentials. End users (browsers, 
  mobile apps) shouldn't have AWS credentials. Use API Gateway + 
  Lambda as a secure proxy.

  ARCHITECTURE:

    ┌────────┐   HTTPS   ┌──────────┐  invoke  ┌────────┐  Converse  ┌─────────┐
    │ Client │──────────▶│  API     │────────▶│ Lambda │──────────▶│ Bedrock │
    │(browser│           │ Gateway  │         │        │           │         │
    │ mobile)│◀──────────│          │◀────────│        │◀──────────│         │
    └────────┘  response └──────────┘ return  └────────┘  response └─────────┘

  BENEFITS:
    - Authentication: API keys, Cognito, IAM auth at Gateway level
    - Rate limiting: Throttle per client at Gateway
    - Caching: Cache identical requests at Gateway
    - Monitoring: CloudWatch metrics per API endpoint
    - Cost control: Usage plans and quotas per API key

  LAMBDA CONSIDERATIONS:
    - Memory: Allocate enough for model response processing
    - Timeout: Set 30s+ (model responses can be slow)
    - Concurrency: Lambda concurrency = max parallel Bedrock calls
    - Streaming: Use Lambda function URLs or API Gateway v2 for streaming

  [EXAM RELEVANCE]
  "Expose GenAI to mobile app securely" → API Gateway + Lambda + Bedrock
  "Rate limit GenAI usage per customer" → API Gateway usage plans
  "Serverless GenAI API" → API Gateway + Lambda + Bedrock
```

---

## [CONCEPT] Cost Tracking and Optimization

```
COST TRACKING FOR BEDROCK:

  1. MODEL INVOCATION LOGGING
     Captures token counts per request → aggregate for cost analysis.
     
     Per request: input_tokens, output_tokens, model_id
     Aggregate: total cost = Σ(tokens × price_per_token_for_model)

  2. CLOUDWATCH METRICS
     AWS/Bedrock namespace:
       - Invocations: total API calls
       - InvocationLatency: response time
       - InputTokenCount: tokens sent
       - OutputTokenCount: tokens generated
     
     Filter by model, region, or custom dimensions.

  3. COST ALLOCATION TAGS
     Tag Bedrock resources (custom models, provisioned throughput).
     Use AWS Cost Explorer to analyze spend by tag.
     
     NOTE: On-demand model invocations appear under Bedrock service
     in Cost Explorer, but can't be tagged per-application.
     Use invocation logging to break down costs by application.

  4. AWS BUDGETS
     Set budget alerts for Bedrock spend.
     Get notified when approaching monthly budget.

COST OPTIMIZATION STRATEGIES:
  ┌────────────────────────────────┬───────────────────────────────┐
  │ STRATEGY                      │ SAVINGS                        │
  ├────────────────────────────────┼───────────────────────────────┤
  │ Model cascading (right-size)  │ 50-90% (use cheaper models)   │
  │ Prompt caching                │ Up to 90% on cached tokens     │
  │ Shorter prompts               │ Linear (fewer input tokens)    │
  │ Lower maxTokens               │ Pay only for generated tokens  │
  │ Batch inference               │ Lower per-token rate           │
  │ Context window management     │ Avoid paying for stale context │
  └────────────────────────────────┴───────────────────────────────┘

  [EXAM RELEVANCE]
  "Track GenAI costs per application" → Invocation logging + analysis
  "Reduce GenAI spend" → Model cascading + prompt caching + right-sizing
  "Budget alerts for AI" → AWS Budgets on Bedrock service
```

---

## [HANDS-ON] Production API Wrapper

```python
"""
PRODUCTION-READY BEDROCK API WRAPPER
Combines: retry, streaming, error handling, logging, context management.
"""
import boto3
import json
import time
import random
import logging
from botocore.config import Config
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)

class BedrockClient:
    """Production wrapper for Bedrock Converse API."""
    
    RETRYABLE = {
        'ThrottlingException', 'ModelTimeoutException',
        'ModelNotReadyException', 'InternalServerException',
        'ServiceUnavailableException'
    }
    
    def __init__(self, model_id, region='us-east-1',
                 max_retries=3, timeout=120):
        config = Config(
            read_timeout=timeout,
            connect_timeout=10,
            retries={'max_attempts': 0}  # We handle retries ourselves
        )
        self.client = boto3.client(
            'bedrock-runtime', region_name=region, config=config
        )
        self.model_id = model_id
        self.max_retries = max_retries
    
    def converse(self, messages, system=None, inference_config=None,
                 tools=None, guardrail=None):
        """Synchronous Converse with retry logic."""
        inference_config = inference_config or {
            'maxTokens': 1024, 'temperature': 0.5
        }
        
        kwargs = {
            'modelId': self.model_id,
            'messages': messages,
            'inferenceConfig': inference_config
        }
        if system:
            kwargs['system'] = [{'text': system}]
        if tools:
            kwargs['toolConfig'] = {'tools': tools}
        if guardrail:
            kwargs['guardrailConfig'] = guardrail
        
        return self._invoke_with_retry(
            lambda: self.client.converse(**kwargs)
        )
    
    def converse_stream(self, messages, system=None,
                        inference_config=None, tools=None):
        """Streaming Converse — returns event iterator."""
        inference_config = inference_config or {
            'maxTokens': 1024, 'temperature': 0.5
        }
        
        kwargs = {
            'modelId': self.model_id,
            'messages': messages,
            'inferenceConfig': inference_config
        }
        if system:
            kwargs['system'] = [{'text': system}]
        if tools:
            kwargs['toolConfig'] = {'tools': tools}
        
        response = self._invoke_with_retry(
            lambda: self.client.converse_stream(**kwargs)
        )
        return response['stream']
    
    def _invoke_with_retry(self, fn):
        """Execute function with exponential backoff + jitter."""
        for attempt in range(self.max_retries + 1):
            try:
                return fn()
            except ClientError as e:
                code = e.response['Error']['Code']
                
                if code not in self.RETRYABLE:
                    logger.error(f"Non-retryable: {code}")
                    raise
                
                if attempt == self.max_retries:
                    logger.error(f"Max retries for {code}")
                    raise
                
                delay = random.uniform(0, min(30, 2 ** attempt))
                logger.warning(
                    f"{code}: retry {attempt+1}/{self.max_retries} "
                    f"in {delay:.1f}s"
                )
                time.sleep(delay)
        raise RuntimeError("Retry loop exited unexpectedly")


# ── Usage ──
client = BedrockClient(
    model_id='anthropic.claude-3-sonnet-20240229-v1:0',
    max_retries=3
)

# Simple call
response = client.converse(
    messages=[{'role': 'user', 'content': [{'text': 'Hello!'}]}],
    system='You are a helpful assistant.'
)

# Streaming call
for event in client.converse_stream(
    messages=[{'role': 'user', 'content': [{'text': 'Tell me about S3.'}]}]
):
    if 'contentBlockDelta' in event:
        delta = event['contentBlockDelta']['delta']
        if 'text' in delta:
            print(delta['text'], end='', flush=True)
```

---

## [COMMON ERROR] Three Production Mistakes

```
MISTAKE 1: NO CONTEXT WINDOW MANAGEMENT
  Wrong: Appending every message forever without trimming.
  Problem: After 50-100 turns, you exceed the context window.
           ValidationException crashes the conversation.
           User loses all context.
  Fix: Implement sliding window or summarization.
       Budget tokens: reserve for system prompt, RAG context,
       history, and output. Trim when approaching limit.

MISTAKE 2: SYNCHRONOUS EVERYTHING AT SCALE
  Wrong: Every request blocks on a Converse call (5-30 seconds).
         With 100 concurrent users, you need 100 threads blocked.
  Problem: High memory usage, poor throughput, Lambda timeouts.
  Fix: 
    - Use async patterns (asyncio + aiohttp) for concurrent calls
    - Use ConverseStream for real-time UX
    - Use batch inference for non-real-time processing
    - Use Lambda concurrency for serverless scaling

MISTAKE 3: NO COST MONITORING
  Wrong: "We'll check costs at the end of the month."
  Problem: A bug or abuse pattern sends 10x normal traffic.
           By month-end, you've spent $50K instead of $5K.
  Fix:
    - AWS Budgets: alert at 50%, 80%, 100% of monthly budget
    - CloudWatch alarms: alert on sudden spike in invocations
    - Model invocation logging: analyze per-application token usage
    - API Gateway throttling: rate limit per customer/API key
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Production

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Conversation loses context after many turns"
  → Context window management (sliding window or summarization)

  Pattern 2: "Process 500,000 documents for classification"
  → Batch inference (CreateModelInvocationJob)

  Pattern 3: "Expose GenAI API to mobile users securely"
  → API Gateway + Lambda + Bedrock

  Pattern 4: "Track and control GenAI costs"
  → Invocation logging + AWS Budgets + CloudWatch metrics

  Pattern 5: "Real-time chat with streaming"
  → ConverseStream + SSE/WebSocket to client

  Pattern 6: "Reduce latency for repeated context"
  → Prompt caching (cache system prompt prefix)

TRAP ANSWERS:
  ✗ "Model remembers previous conversations" — stateless API
  ✗ "Batch inference for real-time chat" — batch is async/offline
  ✗ "Direct Bedrock API from browser" — exposes AWS credentials
  ✗ "Lambda with 3-second timeout for GenAI" — need 30s+ for model calls

DECISION SHORTCUT:
  "Real-time, interactive" → Converse or ConverseStream
  "Bulk, offline, batch" → CreateModelInvocationJob
  "Secure API exposure" → API Gateway + Lambda
  "Context overflow" → Sliding window or summarization
  "Cost reduction" → Cascading + caching + right-sizing
  "Cost monitoring" → Invocation logging + Budgets
```

---

## Section 6 Checkpoint

Before continuing to Section 7, confirm you can:

- [ ] Implement context window management (sliding window, summarization, budgeting)
- [ ] Set up batch inference with CreateModelInvocationJob (S3 input/output)
- [ ] Design API Gateway + Lambda architecture for secure GenAI exposure
- [ ] Track costs with invocation logging, CloudWatch metrics, and AWS Budgets
- [ ] Build a production API wrapper with retry, streaming, and error handling
- [ ] Choose between real-time (Converse/Stream) and batch (invocation job) patterns

---

## Practice Questions

### Question 1

```
A customer support application has conversations that sometimes 
last 200+ turns. After approximately 150 turns, the application 
crashes with "ValidationException: Input exceeds maximum allowed 
size."

What is the BEST solution?

A. Switch to a model with a larger context window
B. Implement a sliding window that keeps only the most recent 50 
   message pairs and a summary of older messages
C. Increase the maxTokens parameter
D. Split long conversations into multiple separate sessions

ANSWER: B

EXPLANATION:
  B is correct: A sliding window preserves recent context (last 50 
  turns) while summarizing older context into a compact form. This 
  keeps total token count within the context window while 
  maintaining conversational coherence. The summary ensures key 
  earlier context isn't completely lost.

  A is wrong: Even the largest context windows have limits. 200+ 
  turns will eventually exceed any window. The real fix is managing 
  the history.
  C is wrong: maxTokens controls OUTPUT length, not INPUT capacity.
  D is wrong: Splitting into separate sessions loses ALL conversation
  context — poor user experience for an ongoing support case.
```

### Question 2

```
A data science team needs to classify 2 million customer reviews 
into sentiment categories (positive, negative, neutral). The 
results are needed within 24 hours, not in real-time.

Which approach is MOST cost-effective?

A. ConverseStream for each review with concurrent Lambda functions
B. CreateModelInvocationJob with batch inference
C. Deploy a SageMaker endpoint for batch transform
D. Send all reviews simultaneously through API Gateway

ANSWER: B

EXPLANATION:
  B is correct: CreateModelInvocationJob (batch inference) is 
  designed for high-volume, non-real-time processing. You prepare 
  a JSONL file with all 2M reviews, submit the job, and Bedrock 
  processes them asynchronously. Batch pricing may be lower, and 
  this avoids managing concurrency, rate limits, or retry logic 
  for 2M individual API calls.

  A is wrong: ConverseStream is for real-time UX (streaming 
  responses to users). Using it for 2M batch requests is 
  operationally complex and more expensive.
  C is wrong: The question specifies Bedrock models. SageMaker 
  batch transform is for SageMaker-hosted models.
  D is wrong: 2M simultaneous requests would hit API Gateway 
  throttling limits and Bedrock rate limits immediately.
```

### Question 3

```
A startup exposes their GenAI chatbot to users via a mobile app. 
They notice that AWS credentials are embedded in the mobile app 
binary, and users are directly calling Bedrock APIs.

What is the MOST secure remediation?

A. Rotate the AWS credentials weekly
B. Use API Gateway with Cognito authentication as a proxy to 
   Bedrock via Lambda
C. Encrypt the AWS credentials in the mobile app
D. Use temporary STS credentials in the mobile app

ANSWER: B

EXPLANATION:
  B is correct: API Gateway + Lambda serves as a backend proxy.
  Mobile users authenticate via Cognito (user pools), then call 
  API Gateway which invokes Lambda. Lambda uses its execution 
  role (never exposed to clients) to call Bedrock. AWS credentials 
  NEVER appear in the mobile app.

  A is wrong: Rotating credentials doesn't fix the fundamental 
  problem — they're still embedded in the app binary.
  C is wrong: Encrypted credentials in a mobile app can still be
  extracted by reverse-engineering. The credentials shouldn't be 
  in the app at all.
  D is wrong: While STS provides temporary credentials, distributing
  any credentials to client apps is less secure than routing through
  a backend. Also, managing STS in mobile apps is complex.
```

---

*"A prototype is one Converse call. A production system is that call wrapped in retry logic, context management, cost tracking, rate limiting, and monitoring. The 10% that's the model is easy. The 90% around it is engineering."* — Dr. Sage Patel

# Section 2 — ConverseStream: Real-Time Streaming

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker's `InvokeEndpointWithResponseStream`.
> Now learn Bedrock's ConverseStream for token-by-token delivery with structured events.

---

## [WHY] Why Streaming Matters

```
THE PROBLEM WITH SYNCHRONOUS RESPONSES:

  User sends prompt → waits 10-30 seconds → gets full response

  ┌──────────┐                              ┌──────────────────┐
  │   User   │──── prompt ─────────────────▶│ Model generates  │
  │ (waiting)│                              │  1,000 tokens    │
  │          │◀── full response (10-30s) ───│  (~15 seconds)   │
  └──────────┘                              └──────────────────┘

  User experience: "Is it broken? Did it hang? Should I refresh?"

THE SOLUTION — STREAMING:

  User sends prompt → sees tokens appearing within 1 second

  ┌──────────┐                              ┌──────────────────┐
  │   User   │──── prompt ─────────────────▶│ Model generates  │
  │ (reading)│◀── token1 (~0.5s)  ─────────│  token by token  │
  │          │◀── token2 (~0.6s)  ─────────│                  │
  │          │◀── token3 (~0.7s)  ─────────│                  │
  │          │◀── ...                       │                  │
  │          │◀── tokenN (done)   ─────────│                  │
  └──────────┘                              └──────────────────┘

  METRICS THAT CHANGE:
    Time to first byte (TTFB):  10-30s → <1s
    Perceived latency:          "Slow" → "Responsive"
    Total completion time:       Same (model generates at same speed)

  STREAMING DOESN'T MAKE THE MODEL FASTER.
  It makes the USER EXPERIENCE faster by showing progress.

  [EXAM RELEVANCE]
  "Reduce time to first token" → ConverseStream
  "Improve real-time user experience" → ConverseStream
  "Make model generate faster" → NOT streaming (that's provisioned throughput)
```

---

## [ANALOGY] Streaming as a Water Tap

```
NON-STREAMING (Converse):
  Like filling a bucket, then pouring it all at once.
  You wait for the bucket to fill. Then you get everything.

STREAMING (ConverseStream):
  Like a water tap directly into your glass.
  Water starts flowing immediately. You drink while it fills.

  Same amount of water (tokens). Different delivery method.
  Total time is comparable. Waiting time is dramatically different.

SAGEMAKER BRIDGE:
  SageMaker: InvokeEndpointWithResponseStream → custom event parsing
  Bedrock:   ConverseStream → STRUCTURED event types with metadata
  
  The key upgrade: Bedrock streaming has TYPED EVENTS, not raw bytes.
  You know exactly what each chunk means.
```

---

## [CONCEPT] ConverseStream Event Types

```
EVENT STREAM ANATOMY:

  When you call ConverseStream, you receive an ordered sequence of events:

  1. messageStart      → New message begins
  2. contentBlockStart → New content block begins (text, toolUse)
  3. contentBlockDelta → Chunk of content (the actual tokens)
  4. contentBlockStop  → Content block ends
  5. messageStop       → Message complete (includes stopReason)
  6. metadata          → Usage metrics (tokens, latency)

EVENT SEQUENCE — TEXT RESPONSE:

  ┌─ messageStart ─────────────────────┐
  │  role: "assistant"                 │
  ├─ contentBlockStart ────────────────┤
  │  contentBlockIndex: 0, type: text  │
  ├─ contentBlockDelta ────────────────┤
  │  delta: "Amazon"                   │
  ├─ contentBlockDelta ────────────────┤
  │  delta: " Bedrock"                 │
  ├─ contentBlockDelta ────────────────┤
  │  delta: " is a"                    │
  ├─ contentBlockDelta ────────────────┤
  │  delta: " fully managed"           │
  ├─ contentBlockDelta ────────────────┤
  │  delta: " service..."             │
  ├─ contentBlockStop ─────────────────┤
  │  contentBlockIndex: 0              │
  ├─ messageStop ──────────────────────┤
  │  stopReason: "end_turn"            │
  ├─ metadata ─────────────────────────┤
  │  usage: {inputTokens: 50,          │
  │          outputTokens: 120}        │
  └────────────────────────────────────┘

EVENT SEQUENCE — TOOL USE:

  ┌─ messageStart ─────────────────────┐
  │  role: "assistant"                 │
  ├─ contentBlockStart (text) ─────────┤  ← "I'll look that up"
  ├─ contentBlockDelta (text deltas)───┤
  ├─ contentBlockStop ─────────────────┤
  ├─ contentBlockStart (toolUse) ──────┤  ← Tool use block begins
  │  toolUseId, name: "get_weather"    │
  ├─ contentBlockDelta (input deltas)──┤  ← Tool input JSON streamed
  ├─ contentBlockStop ─────────────────┤
  ├─ messageStop ──────────────────────┤
  │  stopReason: "tool_use"            │
  └────────────────────────────────────┘

  KEY INSIGHT: Tool use input JSON is ALSO streamed as deltas.
  You must accumulate the full JSON before parsing it.
```

---

## [HANDS-ON] Basic ConverseStream Implementation

```python
"""
CONVERSESTREAM — BASIC STREAMING
Token-by-token response delivery.
"""
import boto3
import sys

bedrock_runtime = boto3.client('bedrock-runtime')

# ── Streaming call ──
response = bedrock_runtime.converse_stream(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {
            'role': 'user',
            'content': [{'text': 'Explain Amazon Bedrock in detail.'}]
        }
    ],
    inferenceConfig={
        'maxTokens': 1024,
        'temperature': 0.5
    }
)

# ── Process the event stream ──
full_response = ""

for event in response['stream']:
    
    if 'contentBlockDelta' in event:
        delta = event['contentBlockDelta']['delta']
        if 'text' in delta:
            text_chunk = delta['text']
            full_response += text_chunk
            # Print token-by-token (real-time effect)
            print(text_chunk, end='', flush=True)
    
    elif 'messageStop' in event:
        stop_reason = event['messageStop']['stopReason']
        print(f"\n\n[Stop reason: {stop_reason}]")
    
    elif 'metadata' in event:
        usage = event['metadata']['usage']
        print(f"[Input: {usage['inputTokens']} tokens, "
              f"Output: {usage['outputTokens']} tokens]")

# full_response now contains the complete text
```

---

## [HANDS-ON] Production Streaming with All Event Types

```python
"""
CONVERSESTREAM — PRODUCTION IMPLEMENTATION
Handle ALL event types including tool use.
"""
import boto3
import json
import sys

bedrock_runtime = boto3.client('bedrock-runtime')

def stream_converse(model_id, messages, system=None, tools=None,
                    inference_config=None):
    """
    Production streaming implementation.
    Returns: (full_text, tool_uses, usage_metrics, stop_reason)
    """
    kwargs = {
        'modelId': model_id,
        'messages': messages,
        'inferenceConfig': inference_config or {
            'maxTokens': 2048,
            'temperature': 0.5
        }
    }
    if system:
        kwargs['system'] = [{'text': system}]
    if tools:
        kwargs['toolConfig'] = {'tools': tools}
    
    response = bedrock_runtime.converse_stream(**kwargs)
    
    # ── State tracking ──
    full_text = ""
    tool_uses = []
    current_tool_input = ""
    current_tool_name = ""
    current_tool_id = ""
    current_block_type = None
    stop_reason = None
    usage = {}
    
    # ── Process event stream ──
    for event in response['stream']:
        
        # ── Message starts ──
        if 'messageStart' in event:
            # role is always "assistant" for model responses
            pass
        
        # ── Content block starts ──
        elif 'contentBlockStart' in event:
            start = event['contentBlockStart']['start']
            if 'toolUse' in start:
                current_block_type = 'toolUse'
                current_tool_name = start['toolUse']['name']
                current_tool_id = start['toolUse']['toolUseId']
                current_tool_input = ""
            else:
                current_block_type = 'text'
        
        # ── Content deltas (the actual content) ──
        elif 'contentBlockDelta' in event:
            delta = event['contentBlockDelta']['delta']
            
            if 'text' in delta:
                text_chunk = delta['text']
                full_text += text_chunk
                # Stream to user in real-time
                print(text_chunk, end='', flush=True)
            
            elif 'toolUse' in delta:
                # Tool input JSON arrives in chunks
                current_tool_input += delta['toolUse']['input']
        
        # ── Content block ends ──
        elif 'contentBlockStop' in event:
            if current_block_type == 'toolUse' and current_tool_input:
                tool_uses.append({
                    'toolUseId': current_tool_id,
                    'name': current_tool_name,
                    'input': json.loads(current_tool_input)
                })
            current_block_type = None
        
        # ── Message ends ──
        elif 'messageStop' in event:
            stop_reason = event['messageStop']['stopReason']
        
        # ── Metadata (usage, metrics) ──
        elif 'metadata' in event:
            usage = event['metadata'].get('usage', {})
    
    if full_text:
        print()  # Newline after streaming
    
    return full_text, tool_uses, usage, stop_reason


# ── Usage example ──
text, tools, usage, reason = stream_converse(
    model_id='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[{
        'role': 'user',
        'content': [{'text': 'What is Amazon Bedrock?'}]
    }],
    system='You are a concise AWS expert.'
)

print(f"\nStop reason: {reason}")
print(f"Tokens: {usage.get('inputTokens', 0)} in / "
      f"{usage.get('outputTokens', 0)} out")
```

---

## [CONCEPT] Client-Side Streaming Patterns

```
HOW TO DELIVER STREAMING TO END USERS:

  Your backend receives ConverseStream events.
  How do you forward them to a browser or mobile client?

  PATTERN 1: SERVER-SENT EVENTS (SSE)
    Client opens HTTP connection with Accept: text/event-stream
    Server pushes events as they arrive from ConverseStream
    
    Pros: Simple, HTTP-based, auto-reconnect built into browsers
    Cons: Unidirectional (server → client only)
    Use when: Web chatbots, simple streaming UIs

  PATTERN 2: WEBSOCKETS
    Client opens persistent bidirectional connection
    Server pushes stream events; client can send new messages
    
    Pros: Bidirectional, low latency, real-time
    Cons: More complex, connection management needed
    Use when: Interactive applications, real-time collaboration

  PATTERN 3: API GATEWAY + LAMBDA (WITH RESPONSE STREAMING)
    Lambda function invokes ConverseStream
    Lambda response streaming forwards chunks through API Gateway
    
    Pros: Serverless, managed, scales automatically
    Cons: Lambda streaming requires function URL or API Gateway v2
    Use when: Serverless architectures

  ARCHITECTURE:

    ┌────────┐   SSE/WS   ┌──────────┐  ConverseStream  ┌─────────┐
    │Browser │◀───────────▶│ Backend  │◀─────────────────▶│ Bedrock │
    │        │             │(FastAPI/ │                   │         │
    │        │             │ Lambda)  │                   │         │
    └────────┘             └──────────┘                   └─────────┘

  [EXAM RELEVANCE]
  "Real-time streaming to browser" → SSE or WebSockets
  "Serverless streaming" → Lambda with response streaming + API Gateway
  NOT: "Store full response then send" — that defeats streaming purpose
```

---

## [HANDS-ON] Streaming with Tool Use

```python
"""
CONVERSESTREAM — TOOL USE FLOW
Handle streaming when the model wants to call tools.
"""
import boto3
import json

bedrock_runtime = boto3.client('bedrock-runtime')
MODEL_ID = 'anthropic.claude-3-sonnet-20240229-v1:0'

# Reuse stream_converse from production implementation above

tools = [
    {
        'toolSpec': {
            'name': 'get_weather',
            'description': 'Get current weather for a city.',
            'inputSchema': {
                'json': {
                    'type': 'object',
                    'properties': {
                        'city': {'type': 'string', 'description': 'City name'}
                    },
                    'required': ['city']
                }
            }
        }
    }
]

# ── First streaming call ──
text, tool_uses, usage, reason = stream_converse(
    model_id=MODEL_ID,
    messages=[{
        'role': 'user',
        'content': [{'text': "What's the weather in Seattle?"}]
    }],
    tools=tools
)

if reason == 'tool_use':
    print(f"Tool requested: {tool_uses[0]['name']}({tool_uses[0]['input']})")
    
    # Execute tool
    weather_result = {'temp': 55, 'condition': 'Rainy', 'unit': 'F'}
    
    # Build continuation messages
    # Must include assistant's tool request as a message
    assistant_content = []
    if text:
        assistant_content.append({'text': text})
    for tu in tool_uses:
        assistant_content.append({
            'toolUse': {
                'toolUseId': tu['toolUseId'],
                'name': tu['name'],
                'input': tu['input']
            }
        })
    
    messages = [
        {'role': 'user', 'content': [{'text': "What's the weather in Seattle?"}]},
        {'role': 'assistant', 'content': assistant_content},
        {'role': 'user', 'content': [{
            'toolResult': {
                'toolUseId': tool_uses[0]['toolUseId'],
                'content': [{'json': weather_result}]
            }
        }]}
    ]
    
    # ── Second streaming call with tool result ──
    final_text, _, _, _ = stream_converse(
        model_id=MODEL_ID,
        messages=messages,
        tools=tools
    )
    # Streams: "The weather in Seattle is 55°F and rainy."
```

---

## [COMMON ERROR] Three Streaming Mistakes

```
MISTAKE 1: NOT HANDLING ALL EVENT TYPES
  Wrong: Only processing contentBlockDelta, ignoring others.
  Problem: 
    - Miss tool use blocks → tool calling breaks silently
    - Miss messageStop → don't know if response was truncated
    - Miss metadata → can't track token usage or costs
  Fix: Handle ALL 6 event types. At minimum:
    contentBlockDelta (content), messageStop (stop reason),
    metadata (usage), contentBlockStart (detect tool use).

MISTAKE 2: PARSING TOOL INPUT BEFORE BLOCK ENDS
  Wrong: Calling json.loads() on tool input delta as it arrives.
  Problem: Tool input JSON is streamed in CHUNKS:
    delta 1: '{"city"'
    delta 2: ': "Sea'
    delta 3: 'ttle"}'
    Each chunk is NOT valid JSON.
  Fix: Accumulate all deltas for a tool use block.
       Parse JSON ONLY after contentBlockStop event.

MISTAKE 3: BLOCKING ON STREAM WITHOUT TIMEOUT
  Wrong: Iterating the event stream without timeout handling.
  Problem: If the model stalls or network drops, your code hangs forever.
  Fix: Implement timeout handling:
    - Set socket timeout on boto3 client
    - Use asyncio.wait_for() with timeout in async patterns
    - Monitor for stalled streams (no events for N seconds)

  boto3 timeout config:
    from botocore.config import Config
    config = Config(
        read_timeout=120,       # Max seconds between events
        connect_timeout=10,     # Connection establishment timeout
        retries={'max_attempts': 3}
    )
    client = boto3.client('bedrock-runtime', config=config)
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Streaming

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Improve user experience for a chatbot with long responses"
  → ConverseStream (reduce time to first token)

  Pattern 2: "Reduce perceived latency without changing model"
  → ConverseStream (same total time, but user sees progress)

  Pattern 3: "Implement real-time streaming to a web browser"
  → ConverseStream + SSE or WebSocket to client

  Pattern 4: "Application fails when model uses tools during streaming"
  → Not handling toolUse content blocks in the event stream

  Pattern 5: "Make the model generate tokens faster"
  → NOT ConverseStream. That's provisioned throughput.
    Streaming delivers tokens AS they're generated.
    It doesn't speed up generation.

TRAP ANSWERS:
  ✗ "ConverseStream reduces total response time" — WRONG. Same time.
    It reduces TIME TO FIRST TOKEN, not total generation time.
  ✗ "Use InvokeModelWithResponseStream for the standardized interface" 
    — WRONG. That's the InvokeModel streaming variant (model-specific).
    ConverseStream is the Converse API streaming variant (standardized).
  ✗ "Streaming not supported with tool use" — WRONG. Tool use events 
    are included in the stream.

DECISION SHORTCUT:
  "Time to first token" → ConverseStream
  "Total generation speed" → Provisioned throughput
  "Real-time UX" → ConverseStream
  "Batch processing" → NOT streaming (use batch inference)
```

---

## Section 2 Checkpoint

Before continuing to Section 3, confirm you can:

- [ ] Explain why streaming improves UX (time to first token, not total speed)
- [ ] List all 6 ConverseStream event types in order
- [ ] Implement basic streaming with text delta extraction
- [ ] Handle tool use in streaming (accumulate JSON, parse after block ends)
- [ ] Choose a client delivery pattern (SSE, WebSocket, Lambda streaming)
- [ ] Distinguish ConverseStream from provisioned throughput for performance

---

## Practice Questions

### Question 1

```
A company's chatbot takes 15 seconds to display a response. Users 
complain about the delay. The development team wants users to start 
seeing the response within 1 second while keeping the same model.

Which change achieves this?

A. Switch to a smaller, faster model
B. Use ConverseStream instead of Converse
C. Enable provisioned throughput for the model
D. Increase the maxTokens parameter

ANSWER: B

EXPLANATION:
  B is correct: ConverseStream delivers tokens as they're generated.
  The first token appears within ~0.5-1 second, so users start 
  reading immediately. The total response time is still ~15 seconds,
  but perceived latency drops dramatically because users see progress.

  A is wrong: The question says "keeping the same model." Also, 
  a smaller model changes quality, not just speed.
  C is wrong: Provisioned throughput increases tokens-per-second 
  (total speed) but doesn't change the delivery pattern. Without
  streaming, users still wait for the full response.
  D is wrong: Increasing maxTokens allows LONGER responses, which
  would make the wait time WORSE, not better.
```

### Question 2

```
A developer implements ConverseStream with tool use. The application 
works for text-only responses but crashes when the model requests a 
tool. The error is: "json.decoder.JSONDecodeError: Expecting value."

What is the most likely cause?

A. The tool definition schema is incorrect
B. The developer is parsing tool input JSON from individual deltas 
   instead of accumulating the full input first
C. The model does not support tool use with streaming
D. The toolConfig is missing from the ConverseStream call

ANSWER: B

EXPLANATION:
  B is correct: In ConverseStream, tool input JSON is delivered in 
  chunks across multiple contentBlockDelta events. Each chunk is 
  NOT valid JSON (e.g., '{"city"', ': "Sea', 'ttle"}'). Calling 
  json.loads() on a partial chunk causes JSONDecodeError. The fix 
  is to accumulate all deltas for the tool use block and parse ONLY 
  after the contentBlockStop event.

  A is wrong: An incorrect schema would cause a ValidationException
  at the API level, not a JSON decode error in the application.
  C is wrong: ConverseStream supports tool use — tool events are
  part of the stream protocol.
  D is wrong: If toolConfig were missing, the model wouldn't 
  attempt tool use at all.
```

### Question 3

```
A solutions architect needs to build a serverless GenAI streaming 
application. Users interact via a web browser and should see 
responses appearing in real-time.

Which architecture achieves this?

A. API Gateway REST API → Lambda → Converse → Full response → Client
B. API Gateway → Lambda with response streaming → ConverseStream → 
   SSE to browser
C. CloudFront → S3 static site → Direct Bedrock API call from browser
D. AppSync subscription → Lambda → Converse → Push via GraphQL

ANSWER: B

EXPLANATION:
  B is correct: Lambda with response streaming can forward 
  ConverseStream events to the client via API Gateway. The browser 
  receives server-sent events (SSE) as tokens are generated, 
  giving real-time streaming in a fully serverless architecture.

  A is wrong: This is synchronous — Lambda waits for the full 
  response from Converse (not ConverseStream) before returning.
  Users wait for the complete response.
  C is wrong: Direct Bedrock API calls from a browser expose 
  AWS credentials. Bedrock should be called from backend only.
  D is wrong: AppSync with subscriptions could work but is 
  over-engineered for streaming text. It also uses Converse 
  (not streaming), then pushes the full result.
```

---

*"Streaming is the difference between a loading spinner and a conversation. Same model, same output, same cost — but the user feels like they're talking to someone, not waiting for a fax machine."* — Dr. Sage Patel

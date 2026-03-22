# Section 1 — Converse API: The Unified Interface

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know `sagemaker-runtime:InvokeEndpoint` with model-specific payloads.
> Now learn the ONE API that talks to ALL Bedrock models with a single format.

---

## [WHY] Why Converse Exists

```
THE PROBLEM WITH InvokeModel:

  Every model provider has a DIFFERENT request/response format:

  Anthropic Claude:
    {"anthropic_version": "bedrock-2023-05-31",
     "messages": [{"role": "user", "content": "Hello"}],
     "max_tokens": 1024}

  Amazon Titan:
    {"inputText": "Hello",
     "textGenerationConfig": {"maxTokenCount": 1024, "temperature": 0.7}}

  Meta Llama:
    {"prompt": "Hello", "max_gen_len": 1024, "temperature": 0.7}

  Cohere Command:
    {"message": "Hello", "max_tokens": 1024, "temperature": 0.7}

  RESULT: Model-specific code everywhere.
    - Switch models? → Rewrite your integration.
    - Support multiple models? → Maintain N code paths.
    - Test a new model? → Learn its API format first.

THE SOLUTION — CONVERSE API:
  ONE request format → works with EVERY model on Bedrock.
  Change the model ID parameter → same code, different model.
  
  This is exactly what happened when SQL standardized database access.
  Before SQL: every database had its own query language.
  After SQL: one language, every database.

  [EXAM RELEVANCE]
  Converse API = DEFAULT answer for any "invoke a model" question.
  InvokeModel = ONLY when you need model-specific features 
  (e.g., Anthropic's extended thinking, specific provider features).
```

---

## [CONCEPT] Converse API Structure

```
REQUEST ANATOMY:

  bedrock_runtime.converse(
      modelId       = "anthropic.claude-3-sonnet-20240229-v1:0",
      messages       = [...],        # Conversation history
      system         = [...],        # System prompt(s)
      inferenceConfig = {...},       # Temperature, maxTokens, etc.
      toolConfig     = {...},        # Tool definitions (optional)
      guardrailConfig = {...},       # Guardrail settings (optional)
      additionalModelRequestFields = {...}  # Model-specific extras
  )

MESSAGE STRUCTURE:

  messages = [
      {
          "role": "user",           # "user" or "assistant"
          "content": [
              {"text": "What's in this image?"},
              {"image": {
                  "format": "jpeg",
                  "source": {"bytes": b"..."}  # or S3 location
              }},
              {"document": {
                  "format": "pdf",
                  "name": "report",
                  "source": {"bytes": b"..."}
              }}
          ]
      }
  ]

  KEY INSIGHT: Content is a LIST of content blocks.
  A single message can contain text + images + documents.
  This is how multimodal works — mixed content in one message.

SYSTEM PROMPT:

  system = [
      {"text": "You are a helpful financial advisor."},
      {"guardContent": {             # Reference content for grounding
          "text": {"text": "Company policy document..."}
      }}
  ]

INFERENCE CONFIG:

  inferenceConfig = {
      "maxTokens": 1024,       # Maximum output tokens
      "temperature": 0.7,      # Randomness (0-1)
      "topP": 0.9,             # Nucleus sampling threshold
      "stopSequences": ["END"] # Custom stop triggers
  }
```

---

## [ANALOGY] InvokeModel vs Converse

```
SAGEMAKER ANALOGY (what you already know):
  SageMaker InvokeEndpoint = you handle serialization per model
  SageMaker Pipelines = standardized orchestration across steps

  SAME CONCEPT:
  Bedrock InvokeModel = you handle payload format per model provider
  Bedrock Converse    = standardized interface across ALL models

REAL-WORLD ANALOGY:
  InvokeModel = speaking each model's native language
    You to Claude:  "Parlez-vous français?" (Anthropic JSON format)
    You to Titan:   "Sprechen Sie Deutsch?" (Amazon JSON format)
    You to Llama:   "¿Habla español?" (Meta JSON format)

  Converse = universal translator
    You to ANY model: "Do you understand me?" (one format)
    Converse translates to each model's native format automatically.

  TRADEOFF:
  InvokeModel: Full control, model-specific features
  Converse:    Simplicity, portability, standardization

  WHEN TO USE InvokeModel:
  - Model-specific features not in Converse (rare)
  - Legacy code that already uses model-specific payloads
  - Provider-specific parameters not exposed in Converse
```

---

## [HANDS-ON] Basic Converse Call — Text

```python
"""
CONVERSE API — TEXT CONVERSATION
The simplest possible Bedrock model interaction.
"""
import boto3
import json

bedrock_runtime = boto3.client('bedrock-runtime')

# ── Simple text conversation ──
response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {
            'role': 'user',
            'content': [
                {'text': 'Explain what Amazon Bedrock is in 2 sentences.'}
            ]
        }
    ],
    inferenceConfig={
        'maxTokens': 256,
        'temperature': 0.3  # Low temperature for factual response
    }
)

# ── Extract the response ──
output_message = response['output']['message']
response_text = output_message['content'][0]['text']
print(f"Model: {response_text}")

# ── Check usage metrics ──
usage = response['usage']
print(f"Input tokens:  {usage['inputTokens']}")
print(f"Output tokens: {usage['outputTokens']}")
print(f"Stop reason:   {response['stopReason']}")
# stopReason values: "end_turn", "max_tokens", "stop_sequence",
#                    "tool_use", "guardrail_intervened"
```

---

## [HANDS-ON] Multi-turn Conversation

```python
"""
CONVERSE API — MULTI-TURN CONVERSATION
Maintain conversation history across multiple turns.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')
MODEL_ID = 'anthropic.claude-3-sonnet-20240229-v1:0'

# ── Conversation state: list of messages ──
conversation_history = []

def chat(user_message, system_prompt=None):
    """Send a message and get a response, maintaining history."""
    
    # Add user message to history
    conversation_history.append({
        'role': 'user',
        'content': [{'text': user_message}]
    })
    
    # Build request
    kwargs = {
        'modelId': MODEL_ID,
        'messages': conversation_history,
        'inferenceConfig': {
            'maxTokens': 1024,
            'temperature': 0.5
        }
    }
    
    if system_prompt:
        kwargs['system'] = [{'text': system_prompt}]
    
    # Call Converse
    response = bedrock_runtime.converse(**kwargs)
    
    # Extract assistant message
    assistant_message = response['output']['message']
    
    # Add assistant response to history (CRITICAL for multi-turn)
    conversation_history.append(assistant_message)
    
    return assistant_message['content'][0]['text']


# ── Multi-turn example ──
system = "You are an AWS solutions architect. Be concise."

print(chat("What is Amazon Bedrock?", system_prompt=system))
# Model remembers context from here on:
print(chat("What models does it support?"))
# Model knows "it" = Bedrock from conversation history
print(chat("Which one is best for code generation?"))

# ── View conversation history ──
for msg in conversation_history:
    role = msg['role']
    text = msg['content'][0]['text'][:80]
    print(f"  [{role}] {text}...")
```

```
KEY INSIGHT — WHY HISTORY MATTERS:

  Bedrock APIs are STATELESS. The model has no memory between calls.
  
  Turn 1: You send [msg1]                → Model sees [msg1]
  Turn 2: You send [msg1, msg2]          → Model sees [msg1, msg2]
  Turn 3: You send [msg1, msg2, msg3]    → Model sees full conversation
  
  If you send ONLY [msg3], the model has NO context from previous turns.
  
  YOUR RESPONSIBILITY:
    - Maintain the message list
    - Include ALL prior messages in each request
    - Manage context window limits (see Section 6)
```

---

## [HANDS-ON] Multimodal — Image + Text

```python
"""
CONVERSE API — MULTIMODAL (IMAGE + TEXT)
Send images alongside text in a single message.
"""
import boto3
import base64

bedrock_runtime = boto3.client('bedrock-runtime')

# ── Load image ──
with open('architecture_diagram.png', 'rb') as f:
    image_bytes = f.read()

# ── Multimodal Converse call ──
response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {
            'role': 'user',
            'content': [
                {'text': 'Describe this AWS architecture diagram. '
                         'Identify any security concerns.'},
                {
                    'image': {
                        'format': 'png',
                        'source': {'bytes': image_bytes}
                    }
                }
            ]
        }
    ],
    inferenceConfig={
        'maxTokens': 2048,
        'temperature': 0.3
    }
)

print(response['output']['message']['content'][0]['text'])
```

```
SUPPORTED IMAGE FORMATS: png, jpeg, gif, webp
SUPPORTED DOCUMENT FORMATS: pdf, csv, doc, docx, xls, xlsx,
                            html, txt, md

DOCUMENT EXAMPLE:
  content = [
      {'text': 'Summarize this quarterly report.'},
      {
          'document': {
              'format': 'pdf',
              'name': 'q3-report',   # Display name (required)
              'source': {'bytes': pdf_bytes}
          }
      }
  ]

[COMMON ERROR]
  Sending images to a text-only model.
  Not all models support multimodal. Check model capabilities.
  Claude 3 Sonnet/Haiku/Opus: ✓ images + documents
  Amazon Titan Text: ✗ text only
  → ValidationException if model doesn't support content type
```

---

## [HANDS-ON] Tool Use with Converse

```python
"""
CONVERSE API — TOOL USE (FUNCTION CALLING)
Let the model invoke tools/functions during conversation.
"""
import boto3
import json

bedrock_runtime = boto3.client('bedrock-runtime')
MODEL_ID = 'anthropic.claude-3-sonnet-20240229-v1:0'

# ── Define available tools ──
tool_config = {
    'tools': [
        {
            'toolSpec': {
                'name': 'get_stock_price',
                'description': 'Get the current stock price for a ticker symbol.',
                'inputSchema': {
                    'json': {
                        'type': 'object',
                        'properties': {
                            'ticker': {
                                'type': 'string',
                                'description': 'Stock ticker symbol (e.g., AMZN)'
                            }
                        },
                        'required': ['ticker']
                    }
                }
            }
        }
    ]
}

# ── Step 1: Send user message with tools available ──
response = bedrock_runtime.converse(
    modelId=MODEL_ID,
    messages=[
        {
            'role': 'user',
            'content': [{'text': "What's the current price of Amazon stock?"}]
        }
    ],
    toolConfig=tool_config,
    inferenceConfig={'maxTokens': 1024}
)

# ── Step 2: Check if model wants to use a tool ──
stop_reason = response['stopReason']
assistant_message = response['output']['message']

if stop_reason == 'tool_use':
    # Extract tool use request from response
    tool_use_block = next(
        block for block in assistant_message['content']
        if 'toolUse' in block
    )
    
    tool_name = tool_use_block['toolUse']['name']
    tool_input = tool_use_block['toolUse']['input']
    tool_use_id = tool_use_block['toolUse']['toolUseId']
    
    print(f"Model wants to call: {tool_name}({tool_input})")
    
    # ── Step 3: Execute the tool (YOUR code) ──
    # This is where you call your actual function
    tool_result = {'price': 186.52, 'currency': 'USD'}
    
    # ── Step 4: Send tool result back to model ──
    messages = [
        # Original user message
        {'role': 'user', 'content': [{'text': "What's the current price of Amazon stock?"}]},
        # Model's tool use request (MUST include)
        assistant_message,
        # Tool result
        {
            'role': 'user',
            'content': [
                {
                    'toolResult': {
                        'toolUseId': tool_use_id,
                        'content': [
                            {'json': tool_result}
                        ]
                    }
                }
            ]
        }
    ]
    
    # ── Step 5: Get final response incorporating tool result ──
    final_response = bedrock_runtime.converse(
        modelId=MODEL_ID,
        messages=messages,
        toolConfig=tool_config,
        inferenceConfig={'maxTokens': 1024}
    )
    
    print(final_response['output']['message']['content'][0]['text'])
    # "The current price of Amazon (AMZN) stock is $186.52 USD."
```

```
TOOL USE FLOW DIAGRAM:

  ┌──────┐    ┌─────────┐    ┌──────────┐
  │ User │───▶│ Converse │───▶│ Model    │
  │      │    │ API      │    │ (Claude) │
  └──────┘    └─────────┘    └────┬─────┘
                                  │
                    stopReason = "tool_use"
                                  │
                                  ▼
                    ┌──────────────────────┐
                    │ toolUse: {           │
                    │   name: "get_stock", │
                    │   input: {ticker:    │
                    │     "AMZN"}          │
                    │ }                    │
                    └──────────┬───────────┘
                               │
                    YOUR CODE EXECUTES TOOL
                               │
                               ▼
                    ┌──────────────────────┐
                    │ toolResult: {        │
                    │   price: 186.52,     │
                    │   currency: "USD"    │
                    │ }                    │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │ Converse (again)     │
                    │ with full history +  │
                    │ tool result          │
                    └──────────┬───────────┘
                               │
                    stopReason = "end_turn"
                               │
                               ▼
                    "Amazon stock is $186.52 USD"

  [EXAM RELEVANCE]
  Tool use always requires AT LEAST 2 Converse calls:
    1. First call → model requests tool use
    2. Second call → model generates final response with tool result
  The model NEVER calls the tool itself. YOUR code executes it.
```

---

## [CONCEPT] Converse vs InvokeModel Decision

```
┌──────────────────────┬──────────────────┬──────────────────────┐
│ FEATURE              │ Converse API     │ InvokeModel          │
├──────────────────────┼──────────────────┼──────────────────────┤
│ Request format       │ Standardized     │ Model-specific       │
│ Multi-turn support   │ Built-in         │ Manual               │
│ Tool use             │ Built-in         │ Model-specific       │
│ Multimodal           │ Built-in         │ Model-specific       │
│ System prompt        │ Dedicated field  │ Embedded in payload  │
│ Guardrails           │ guardrailConfig  │ Not integrated       │
│ Usage metrics        │ Standardized     │ Model-specific       │
│ Streaming variant    │ ConverseStream   │ InvokeModelWithResp. │
│ Model-specific       │ additional       │ Full control         │
│ features             │ ModelReqFields   │                      │
├──────────────────────┼──────────────────┼──────────────────────┤
│ USE WHEN             │ DEFAULT CHOICE   │ Need model-specific  │
│                      │ (almost always)  │ features ONLY        │
└──────────────────────┴──────────────────┴──────────────────────┘

DECISION RULE:
  Start with Converse. Switch to InvokeModel ONLY if Converse
  can't do what you need. In practice, this is rare.

  [EXAM RELEVANCE]
  "Which API should an application use to invoke models?"
  → Converse (unless the question specifically mentions a 
    model-provider feature not in Converse)
  
  TRAP: "InvokeModel for model-agnostic code" — WRONG.
  InvokeModel is model-SPECIFIC. Converse is model-AGNOSTIC.
```

---

## [COMMON ERROR] Three Converse API Mistakes

```
MISTAKE 1: USING InvokeModel FOR NEW APPLICATIONS
  Wrong: Building a new app with InvokeModel and model-specific payloads.
  Problem: Locks you into one model provider. Switching models = rewrite.
  Fix: Use Converse API. Change only the modelId to switch models.
  
  Exception: InvokeModel is needed for Stable Diffusion image generation,
  embedding models, or provider-specific features like extended thinking.

MISTAKE 2: FORGETTING TO INCLUDE FULL HISTORY IN MULTI-TURN
  Wrong: Sending only the latest user message in turn 3.
  Problem: Model has no context — treats each message as first interaction.
  Fix: Always send the COMPLETE message list:
       [user_msg1, assistant_msg1, user_msg2, assistant_msg2, user_msg3]
  
  The model DOES NOT remember previous calls. Every call is stateless.

MISTAKE 3: IGNORING stopReason
  Wrong: Always extracting text from content[0] without checking stopReason.
  Problem: If stopReason = "tool_use", content contains tool requests, not text.
           If stopReason = "max_tokens", response was truncated.
           If stopReason = "guardrail_intervened", guardrail blocked the response.
  Fix: ALWAYS check stopReason before processing the response.

  stopReason values:
    "end_turn"              → Normal completion, extract text
    "max_tokens"            → Response truncated, may need continuation
    "stop_sequence"         → Hit a stop sequence you defined
    "tool_use"              → Model wants to call a tool (handle tool flow)
    "guardrail_intervened"  → Guardrail blocked (check trace)
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Converse API

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Which API to invoke Bedrock models?"
  → Converse API (default), InvokeModel only for model-specific features

  Pattern 2: "How to build a model-agnostic application?"
  → Converse API (swap modelId, same code)

  Pattern 3: "How to send images to Claude on Bedrock?"
  → Converse API with image content block

  Pattern 4: "How to implement function calling / tool use?"
  → Converse API with toolConfig, handle stopReason="tool_use"

  Pattern 5: "Application shows first message correctly but loses 
              context in later messages"
  → Not sending full conversation history (messages list)

TRAP ANSWERS:
  ✗ "InvokeModel for portability" — InvokeModel is model-SPECIFIC
  ✗ "Converse doesn't support multimodal" — it does (images + documents)
  ✗ "Tool use requires Bedrock Agents" — Converse toolConfig works standalone
  ✗ "Model remembers previous calls" — stateless, send full history
```

---

## Section 1 Checkpoint

Before continuing to Section 2, confirm you can:

- [ ] Explain why Converse exists (model-agnostic standardization)
- [ ] Write a basic Converse call for text, multimodal, and tool use
- [ ] Maintain multi-turn conversation history correctly
- [ ] Choose between Converse and InvokeModel for a given scenario
- [ ] Check stopReason and handle all possible values
- [ ] Describe the tool use flow (2+ Converse calls, YOUR code executes the tool)

---

## Practice Questions

### Question 1

```
A team is building a chatbot that currently uses Claude on Bedrock.  
They want to easily test other models (Llama, Titan) without  
changing their application code.

Which API approach enables this?

A. InvokeModel with model-specific payload adapters
B. Converse API with only the modelId parameter changed
C. SageMaker InvokeEndpoint with multi-model endpoint
D. InvokeModelWithResponseStream for all models

ANSWER: B

EXPLANATION:
  B is correct: The Converse API uses a standardized request/response
  format across ALL Bedrock models. To switch from Claude to Llama
  to Titan, you change ONLY the modelId parameter. The rest of the
  code — messages, inferenceConfig, tool definitions — remains 
  identical.

  A is wrong: InvokeModel requires model-specific payloads.
  Building adapters works but defeats the purpose — Converse 
  already does this.
  C is wrong: SageMaker InvokeEndpoint is for SageMaker endpoints,
  not Bedrock models.
  D is wrong: InvokeModelWithResponseStream is InvokeModel's 
  streaming variant — still model-specific payloads.
```

### Question 2

```
A developer implements a multi-turn chatbot using Converse API. 
Users report that the assistant "forgets" context after the first 
response. The developer sends only the latest user message in each 
API call.

What is the root cause?

A. The model's context window is too small
B. The temperature parameter is too high
C. The full conversation history is not included in each request
D. The system prompt is missing the conversation memory instruction

ANSWER: C

EXPLANATION:
  C is correct: Bedrock APIs are STATELESS. The model has no memory
  between API calls. Every Converse call must include the FULL 
  conversation history — all prior user and assistant messages —
  for the model to have context. Sending only the latest message
  means the model treats every turn as a new conversation.

  A is wrong: Context window size affects how much history fits,
  but the symptom described is sending NO history, not exceeding
  the window.
  B is wrong: Temperature affects randomness, not context memory.
  D is wrong: System prompts can't create memory across API calls.
  The API itself is stateless.
```

### Question 3

```
An application uses Converse API with toolConfig to let the model 
look up order status. The developer extracts text from 
content[0]['text'] in every response, but the application crashes 
intermittently.

What is the likely cause?

A. The toolConfig is malformed
B. The developer is not checking stopReason before extracting text
C. The model doesn't support tool use
D. The inferenceConfig maxTokens is too low

ANSWER: B

EXPLANATION:
  B is correct: When the model decides to use a tool, stopReason 
  is "tool_use" and the content blocks contain toolUse objects —
  NOT text. Blindly accessing content[0]['text'] will fail with
  a KeyError when the model returns a tool use request. The 
  developer must check stopReason first:
    - "end_turn" → extract text
    - "tool_use" → handle tool flow
    - "guardrail_intervened" → handle block

  A is wrong: A malformed toolConfig would cause a ValidationException
  on every call, not intermittent crashes.
  C is wrong: Claude 3 models support tool use via Converse.
  D is wrong: Low maxTokens causes truncation (stopReason="max_tokens"),
  not crashes.
```

---

*"InvokeModel is like hand-crafting HTTP requests for each REST API. Converse is like using an SDK that handles the protocol for you. Both work — but one lets you ship faster and switch models without rewriting."* — Dr. Sage Patel

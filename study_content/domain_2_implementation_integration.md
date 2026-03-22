# Domain 2: Implementation and Integration

**AIP-C01 Study Guide — Dr. Priya Ramanathan**

> **Domain Weight**: 26% (~17 of 65 scored questions)
> **Tasks**: 2.1–2.5 | **Skills**: 25+
> **Target Audience**: Professional-level (2+ years AWS, 1+ year GenAI hands-on)

---

## SECTION 1: DOMAIN OVERVIEW
*Lines: ~80 | Priority: Read first*

### Domain Scope

Domain 2 is the **second largest domain** on the AIP-C01 exam at 26%, covering roughly 17 of 65 scored questions. This domain tests your ability to build, deploy, and integrate generative AI applications — from agentic architectures to production API patterns.

### Task Dependency Map

```
DOMAIN 2 TASK DEPENDENCY MAP
==============================

Task 2.1: Agentic AI & Tool Integrations ◄── HIGHEST YIELD
  ├── Bedrock Agents (architecture, action groups, sessions)
  ├── Strands Agents SDK / AWS Agent Squad
  ├── Model Context Protocol (MCP)
  ├── Step Functions for orchestration
  └── Tool use via Converse API
       │
       ├──────────────────────────────┐
       v                              v
Task 2.2: Model Deployment         Task 2.4: FM API Integrations ◄── HIGH YIELD
  ├── Bedrock vs SageMaker deploy     ├── Converse API (sync/stream)
  ├── Model cascading                  ├── Async patterns (SQS→Lambda)
  ├── Instance types (inf2, trn1)      ├── Error handling / resilience
  └── A/B + blue/green                 └── Intelligent routing
       │                              │
       v                              v
Task 2.3: Enterprise Integration   Task 2.5: App Integration & Dev Tools
  ├── Auth (Cognito, IAM)             ├── API Gateway config
  ├── CI/CD for GenAI                  ├── Q Developer / Q Business
  └── Cross-environment patterns       └── Troubleshooting (X-Ray, CW)
```

### Study Priority Ranking

| Priority | Task | Topic | Est. Questions | Reason |
|----------|------|-------|----------------|--------|
| 1 | 2.1 | Agentic AI & Tool Integrations | ~5 | Highest yield — agents, MCP, multi-agent are hot topics |
| 2 | 2.4 | FM API Integrations | ~4 | Converse API, streaming, error handling tested frequently |
| 3 | 2.2 | Model Deployment | ~3 | Cascading, instance selection, endpoint types |
| 4 | 2.5 | App Integration & Dev Tools | ~3 | API Gateway, Q Developer, troubleshooting |
| 5 | 2.3 | Enterprise Integration | ~2 | CI/CD, auth, cross-environment |

---

## SECTION 2: AGENTIC AI SOLUTIONS AND TOOL INTEGRATIONS (Task 2.1)
*Lines: ~350 | Skills: 05, 10*

### Bedrock Agents Architecture

```
BEDROCK AGENT COMPONENTS
==========================

┌────────────────────────────────────────────────┐
│              BEDROCK AGENT                       │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ FOUNDATION   │  │ INSTRUCTIONS             │ │
│  │ MODEL        │  │ (System prompt defining   │ │
│  │ (Claude,     │  │  agent's role, behavior,  │ │
│  │  Llama, etc) │  │  constraints)             │ │
│  └──────────────┘  └──────────────────────────┘ │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ ACTION       │  │ KNOWLEDGE BASES          │ │
│  │ GROUPS       │  │ (RAG for domain           │ │
│  │ (APIs via    │  │  knowledge)               │ │
│  │  Lambda)     │  │                           │ │
│  └──────────────┘  └──────────────────────────┘ │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │ GUARDRAILS (Optional safety layer)        │   │
│  └──────────────────────────────────────────┘   │
└────────────────────────────────────────────────┘

HOW IT WORKS:
  1. User sends request
  2. FM understands intent, plans steps
  3. Agent calls action groups (Lambda) and/or knowledge bases
  4. FM synthesizes results into response
  5. Guardrails filter input/output (if configured)
```

### Agent Creation and Invocation

```python
import boto3

bedrock_agent_runtime = boto3.client("bedrock-agent-runtime")

# Invoke Agent with session for conversation continuity
response = bedrock_agent_runtime.invoke_agent(
    agentId="AGENT_ID",
    agentAliasId="ALIAS_ID",
    sessionId="unique-session-id",   # Maintains conversation state
    inputText="What's the status of order ORD-12345?",
    enableTrace=True                 # Shows agent reasoning steps
)

# Process streaming response
for event in response["completion"]:
    if "chunk" in event:
        text = event["chunk"]["bytes"].decode("utf-8")
        print(text, end="")
    if "trace" in event:
        # Reasoning trace shows agent's thought process
        trace = event["trace"]["trace"]
        if "orchestrationTrace" in trace:
            print(f"\nAgent reasoning: {trace['orchestrationTrace']}")
```

**[EXAM TIP]** `enableTrace=True` exposes the agent's reasoning steps — essential for debugging. The exam tests whether you know how to inspect agent decision-making.

### Action Groups: OpenAPI Schema vs Function Schema

```python
# OPTION 1: Function Schema (SIMPLER — preferred for exam)
action_group_config = {
    "actionGroupName": "OrderManagement",
    "description": "Manages customer orders",
    "actionGroupExecutor": {
        "lambda_": "arn:aws:lambda:us-east-1:123456789012:function:order-handler"
    },
    "functionSchema": {
        "functions": [
            {
                "name": "getOrderStatus",
                "description": "Get the current status of a customer order",
                "parameters": {
                    "orderId": {
                        "description": "The unique order identifier",
                        "type": "string",
                        "required": True
                    }
                }
            }
        ]
    }
}

# OPTION 2: OpenAPI Schema (More formal, full API contract)
action_group_config = {
    "actionGroupName": "OrderManagement",
    "apiSchema": {
        "s3": {
            "s3BucketName": "my-schemas",
            "s3ObjectKey": "order-api-schema.json"   # Full OpenAPI spec
        }
    }
}
```

| Approach | Complexity | When to Use | Exam Hint |
|---|---|---|---|
| **Function Schema** | Simpler | Quick setup, straightforward tools | "Simplest approach" |
| **OpenAPI Schema** | More formal | Existing API contract, complex APIs | "Formal API definition" |

**[EXAM TIP]** If the exam asks which action group definition is **simpler**, the answer is **function schema**. OpenAPI is more formal and used when you already have an API specification.

### Lambda Handler for Action Groups

```python
def lambda_handler(event, context):
    """Lambda handler for Bedrock Agent action group."""
    action_group = event.get("actionGroup", "")
    function = event.get("function", "")
    parameters = event.get("parameters", [])

    # Extract parameters into dict
    params = {p["name"]: p["value"] for p in parameters}

    if function == "getOrderStatus":
        order_id = params.get("orderId")
        status = get_order_from_db(order_id)
        response_body = {"TEXT": {"body": f"Order {order_id} status: {status}"}}

    elif function == "cancelOrder":
        order_id = params.get("orderId")
        reason = params.get("reason", "Customer request")
        cancel_order_in_db(order_id, reason)
        response_body = {"TEXT": {"body": f"Order {order_id} cancelled."}}

    return {
        "messageVersion": "1.0",
        "response": {
            "actionGroup": action_group,
            "function": function,
            "functionResponse": {"responseBody": response_body}
        }
    }
```

### Strands Agents SDK

```
STRANDS AGENTS SDK
===================
Open-source Python SDK from AWS for building AI agents.
Model-agnostic: works with Bedrock, SageMaker, or any LLM provider.
Agent = model + tools + prompt.
Built-in tool library: file read/write, shell, HTTP, RAG retrieval.
```

```python
from strands import Agent
from strands.models.bedrock import BedrockModel
from strands.tools import tool

@tool
def get_order_status(order_id: str) -> str:
    """Look up order status from database."""
    return db.query(order_id)

agent = Agent(
    model=BedrockModel(model_id="anthropic.claude-3-5-sonnet-20241022-v2:0"),
    tools=[get_order_status]
)
response = agent("What is the status of order ORD-12345?")
```

**[EXAM TIP]** Strands = **open-source, code-first** agent framework from AWS. Bedrock Agents = **fully managed**. If the question says "open-source" or "maximum flexibility in agent logic" → Strands.

### AWS Agent Squad

```
AWS AGENT SQUAD (formerly Multi-Agent Orchestrator)
=====================================================

              ┌──────────────────┐
User Request → │ Supervisor Agent │ ← Routes based on intent
              └──┬────┬────┬────┘
                 │    │    │
           ┌─────┘    │    └─────┐
           v          v          v
      ┌─────────┐ ┌─────────┐ ┌──────────┐
      │ Agent A │ │ Agent B │ │ Agent C  │
      │ (Orders)│ │(Support)│ │(Analytics)│
      └─────────┘ └─────────┘ └──────────┘

- Orchestration layer for multiple specialized agents
- Supports both Bedrock Agents and Strands Agents as sub-agents
- Built-in context sharing and memory management
```

**[EXAM TIP]** "Multiple teams maintaining their own agent" or "route to specialist" → **AWS Agent Squad**.

### Model Context Protocol (MCP)

```
MODEL CONTEXT PROTOCOL (MCP)
==============================

Open standard for connecting agents to external tools/data.

Architecture:
  Agent (MCP Client) ←→ MCP Server (Tool Provider)

KEY CONCEPTS:
  MCP Server  → Exposes tools, resources, prompts
  MCP Client  → Agent runtime that discovers and invokes tools
  Transport   → stdio (local) or SSE/HTTP (remote)
  Discovery   → Client queries server for available tools at runtime

HOSTING ON AWS:
  Stateless MCP Server → Lambda (request/response)
  Stateful MCP Server  → ECS/Fargate (persistent connections)
```

| Exam Scenario | Answer |
|---|---|
| "Standardized tool integration" | MCP |
| "Interoperable agent tools" | MCP |
| "Switch agent frameworks without rewriting tools" | MCP |
| "Agent discovers tools dynamically" | MCP |

**[EXAM TIP]** MCP is a **NEW topic** on the exam. Know that it's an open standard for tool access, supports both Bedrock Agents and Strands, and enables tool portability across agent frameworks.

### Bedrock Inline Agents

```
BEDROCK INLINE AGENTS
======================
Define agent configuration at RUNTIME (per-request).
No pre-created agent resource needed.
Specify model, instructions, tools, KBs, guardrails
directly in the InvokeInlineAgent API call.
```

| Inline Agents | Standard Agents |
|---|---|
| Config varies per request | Stable config across requests |
| No pre-provisioning | Pre-created and versioned |
| Rapid prototyping | Production with aliases |
| Per-user customization | Shared configuration |

**[EXAM TIP]** "Different instructions per user" or "dynamic agent config at runtime" → **Inline Agents**.

### Multi-Agent Patterns

```
MULTI-AGENT PATTERNS
=====================

1. SUPERVISOR PATTERN
   ┌─────────────────┐
   │ Supervisor Agent │  ← Routes tasks by intent
   └────┬───┬───┬────┘
        │   │   │
   ┌────┘   │   └────┐
   v        v        v
 Agent A  Agent B  Agent C
 (Orders) (Support) (Analytics)

2. SEQUENTIAL PIPELINE
   Agent A ──→ Agent B ──→ Agent C ──→ Final Output
   (Extract)   (Analyze)   (Summarize)

3. PARALLEL FANOUT
        ┌──→ Agent A ──┐
   Input├──→ Agent B ──├──→ Merge ──→ Output
        └──→ Agent C ──┘
```

**[PRODUCTION INSIGHT]** Multi-agent architectures look elegant in demos but add significant complexity. Start with a single agent with multiple action groups. Only split into multi-agent when you have clearly separate domains with different knowledge bases and the single agent's instructions exceed the context window.

### Step Functions for GenAI Orchestration

```
STEP FUNCTIONS vs BEDROCK AGENTS
==================================

┌────────────────────┬──────────────────────┐
│   Bedrock Agents   │   Step Functions     │
├────────────────────┼──────────────────────┤
│ AI decides next    │ Predefined workflow  │
│ Dynamic, adaptive  │ Static, predictable  │
│ Model decides retry│ Built-in retry/catch │
│ Reasoning traces   │ Visual workflow, CW  │
│ Open-ended tasks   │ Deterministic pipes  │
└────────────────────┴──────────────────────┘
```

```json
// Step Functions + Bedrock — Document Processing Pipeline
{
  "StartAt": "ExtractText",
  "States": {
    "ExtractText": {
      "Type": "Task",
      "Resource": "arn:aws:states:::textract:analyzeDocument",
      "Next": "ClassifyDocument"
    },
    "ClassifyDocument": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Parameters": {
        "ModelId": "anthropic.claude-3-5-sonnet-20241022-v2:0",
        "Body": { "messages": [{"role": "user", "content.$": "States.Format('Classify: {}', $.text)"}] }
      },
      "Next": "RouteByType"
    },
    "RouteByType": {
      "Type": "Choice",
      "Choices": [
        {"Variable": "$.classification", "StringEquals": "invoice", "Next": "ProcessInvoice"},
        {"Variable": "$.classification", "StringEquals": "contract", "Next": "ProcessContract"}
      ],
      "Default": "ProcessGeneral"
    }
  }
}
```

**[EXAM TIP]** Step Functions + Bedrock = answer for **"deterministic pipeline," "document processing workflow,"** or **"auditability requirements."** Bedrock Agents = answer for **"open-ended," "conversational," "autonomous."**

### Tool Use via Converse API

```python
# Tool use WITHOUT a full Bedrock Agent — via Converse API
tool_config = {
    "tools": [{
        "toolSpec": {
            "name": "get_weather",
            "description": "Get current weather for a location",
            "inputSchema": {
                "json": {
                    "type": "object",
                    "properties": {
                        "location": {"type": "string", "description": "City name"}
                    },
                    "required": ["location"]
                }
            }
        }
    }]
}

response = bedrock.converse(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[{"role": "user", "content": [{"text": "What's the weather in Seattle?"}]}],
    toolConfig=tool_config
)

# Check if model wants to use a tool
if response["stopReason"] == "tool_use":
    tool_use_block = response["output"]["message"]["content"][0]
    tool_name = tool_use_block["toolUse"]["name"]
    tool_input = tool_use_block["toolUse"]["input"]
    # Execute tool, then send result back in a multi-turn loop
```

**Converse API Tool Use vs Bedrock Agents:**

| Converse API Tool Use | Bedrock Agents |
|---|---|
| You manage the multi-turn loop | Agent manages autonomously |
| Single tool call per turn | Multi-step, multi-tool chains |
| Simpler integrations | Complex autonomous tasks |
| More control over execution | Less control, more automation |

### Return of Control

```
RETURN OF CONTROL
==================

Agent pauses execution and returns the planned action to YOUR code
instead of executing it directly.

USE CASES:
  - Human approval for high-risk ops (refunds > $500)
  - Execute action in your own environment
  - Audit trail before action execution

PATTERNS:
  Human-in-the-loop:  Agent → Return → Human approves → Continue
  Human-on-the-loop:  Agent executes → Human monitors → Intervene if needed
```

**[EXAM TIP]** Return of Control = **human-in-the-loop** for high-risk actions. The exam tests this distinction vs human-on-the-loop (monitoring only).

### Practice Questions — Task 2.1

**Q1.** A company is building a customer service chatbot that needs to look up order status, create support tickets, and process refunds. Refunds over $500 require manager approval. Which architecture should they use?

A) Bedrock Agent with action groups for all operations and Return of Control for refunds over $500
B) Step Functions workflow with manual approval step for all operations
C) Lambda function with if/else routing and SNS for manager notification
D) Bedrock Prompt Flows with condition nodes for routing

**Answer: A.** Bedrock Agents provide autonomous multi-step reasoning for conversational support tasks. Action groups handle the API integrations (order lookup, ticket creation, refund processing). Return of Control pauses the agent for refunds > $500, allowing the application to route to a manager for approval before continuing. Step Functions (B) is too rigid for conversational tasks. Lambda routing (C) isn't conversational. Prompt Flows (D) can't handle complex tool integrations.

---

**Q2.** A company wants to build an AI agent using an open-source framework that gives them maximum flexibility in orchestration logic, while still using Bedrock models for inference. Which should they use?

A) Amazon Bedrock Agents
B) Strands Agents SDK with BedrockModel
C) AWS Agent Squad
D) Amazon Bedrock Inline Agents

**Answer: B.** Strands Agents SDK is an open-source, code-first agent framework from AWS that provides maximum flexibility. It's model-agnostic and works with Bedrock via the BedrockModel class. Bedrock Agents (A) is fully managed with less customization. Agent Squad (C) is for orchestrating multiple agents, not building a single flexible agent. Inline Agents (D) are still Bedrock-managed, just configured at runtime.

---

**Q3.** An enterprise wants their AI agents to access tools from multiple providers using a standardized protocol, so they can switch agent frameworks without rewriting tool integrations. Which approach should they use?

A) OpenAPI schemas for all tool definitions
B) Bedrock Agent function schemas
C) Model Context Protocol (MCP) servers for each tool
D) Lambda functions with a custom tool registry

**Answer: C.** MCP (Model Context Protocol) is an open standard that provides standardized tool integration. MCP servers expose tools via a standard protocol that any MCP client (Bedrock Agents, Strands, etc.) can discover and invoke. This enables tool portability across agent frameworks. OpenAPI (A) and function schemas (B) are Bedrock-specific. Custom Lambda (D) lacks standardization.

---

**Q4.** A financial services company needs to process loan applications through a series of steps: extract data from documents, verify against regulations, calculate risk scores, and generate approval letters. The workflow must be deterministic, auditable, and handle failures with retries. Which approach is best?

A) Bedrock Agent with action groups for each step
B) AWS Step Functions orchestrating Textract, Bedrock, and Lambda steps
C) Bedrock Prompt Flows with sequential nodes
D) Strands Agents SDK with custom orchestration

**Answer: B.** This is a deterministic pipeline requiring auditability and error handling — exactly what Step Functions excels at. Step Functions provides built-in retry/catch logic, visual workflow monitoring, and CloudWatch integration. Bedrock Agents (A) are too non-deterministic for this. Prompt Flows (C) lack the retry/error handling capabilities. Strands (D) would require implementing all the orchestration logic manually.

---

**Q5.** A company has three teams, each maintaining their own AI agent (orders, support, billing). They need a supervisor layer that routes customer requests to the right specialist agent. Which approach should they use?

A) A single Bedrock Agent with three action groups
B) AWS Agent Squad with a supervisor routing to three specialist agents
C) Step Functions with a Choice state routing to three Lambda functions
D) Bedrock Prompt Flows with condition nodes

**Answer: B.** AWS Agent Squad (formerly Multi-Agent Orchestrator) is specifically designed for the supervisor pattern — routing requests to specialized sub-agents based on intent. It supports both Bedrock Agents and Strands Agents as sub-agents, with built-in context sharing. A single agent with three action groups (A) doesn't provide team-level separation. Step Functions (C) is too rigid. Prompt Flows (D) is for prompt chaining, not multi-agent orchestration.

---

## SECTION 3: MODEL DEPLOYMENT STRATEGIES (Task 2.2)
*Lines: ~200 | Skills: 08, 02*

### Deployment Decision Matrix

| Pattern | Service | Latency | Cost Model | Best For |
|---|---|---|---|---|
| **Serverless on-demand** | Bedrock | Variable | Per token | Dev/test, variable traffic |
| **Provisioned Throughput** | Bedrock | Consistent | Reserved capacity | Production, predictable traffic |
| **Batch Inference** | Bedrock | High (async) | 50% savings | Offline bulk processing |
| **Real-Time Endpoint** | SageMaker | Low | Per instance-hour | Custom models, sub-second latency |
| **Serverless Endpoint** | SageMaker | Cold starts | Per invocation | Infrequent traffic, cost-aware |
| **Async Endpoint** | SageMaker | High (queue) | Per instance-hour | Long inference (>60s) |
| **Batch Transform** | SageMaker | High (batch) | Per instance-hour | Massive dataset processing |

### LLM Deployment Instance Selection

| Instance | Silicon | Optimized For | Exam Hint |
|---|---|---|---|
| **ml.g5.xlarge** | NVIDIA A10G GPU | General inference | "GPU inference" |
| **ml.p4d.24xlarge** | NVIDIA A100 GPU | Large model training | "Large-scale GPU training" |
| **ml.inf2.xlarge** | AWS Inferentia2 | Cost-optimized inference | "Reduce inference costs" |
| **ml.trn1.32xlarge** | AWS Trainium | Cost-optimized training | "Reduce training costs" |

**[EXAM TIP]** **Trainium = TRAINING. Inferentia = INFERENCE.** This is one of the most commonly tested distinctions. Also: Inferentia requires compilation with the **Neuron SDK** before deployment.

### Model Cascading

```
MODEL CASCADING PATTERN
=========================

User Request
    │
    v
Tier 1: Small model (Haiku) ── fast, cheap
    ├── Confidence ≥ threshold → Return response
    └── Confidence < threshold
            │
            v
        Tier 2: Medium model (Sonnet) ── balanced
            ├── Confidence ≥ threshold → Return response
            └── Confidence < threshold
                    │
                    v
                Tier 3: Large model (Opus) ── highest quality
                    └── Return response (always accept)

IMPLEMENTATION:
  - Step Functions: Route based on confidence score
  - Lambda: Custom routing logic with fallback chain
  - Confidence: Model self-rates (0–1) in structured output

BENEFIT: 60-80% of requests handled by cheapest model
```

**[EXAM TIP]** "Cost-effective model selection" or "routine queries handled cheaply, complex queries handled by larger model" → **Model cascading** via Step Functions or Lambda routing.

### A/B Testing with SageMaker Production Variants

```
A/B TESTING
=============

SageMaker Endpoint:
  ├── Variant A: Current model (90% traffic)
  └── Variant B: New model (10% traffic)

Compare: Latency, accuracy, user satisfaction
Gradually shift traffic if B outperforms A.

DEPLOYMENT STRATEGIES:
  Blue/Green: Instant switch with instant rollback
  Canary: Small % → monitor → gradual increase
  Rolling: Update instances one at a time
```

### Enterprise GenAI Platform Architecture

```
ENTERPRISE GENAI PLATFORM
===========================

┌─────────────────────────────────────────────┐
│              API LAYER                        │
│  CloudFront → API Gateway → WAF → Cognito    │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────v────────────────────────┐
│           APPLICATION LAYER                   │
│  Request Router → Prompt Manager → Response   │
│  (Lambda)         (Lambda)      Post-Proc     │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────v────────────────────────┐
│              AI LAYER                         │
│  Bedrock Models │ Knowledge Bases │ Guardrails│
│  Bedrock Agents │ Model Eval                  │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────v────────────────────────┐
│             DATA LAYER                        │
│  S3 (docs) │ OpenSearch (vectors) │ DynamoDB  │
└─────────────────────────────────────────────┘

PRODUCTION CHECKLIST:
  ✓ API Gateway with throttling
  ✓ Lambda timeout ≥ 30s (Bedrock can be slow)
  ✓ WAF rules for abuse prevention
  ✓ Cognito or custom auth
  ✓ CloudWatch alarms on latency/errors
  ✓ Model invocation logging enabled
  ✓ Guardrails configured
  ✓ VPC endpoints if compliance requires
```

**[PRODUCTION INSIGHT]** The key architectural insight is separating the Prompt Manager — it stores versioned prompt templates in DynamoDB/S3, enabling A/B testing and rapid iteration without code deployments. One client reduced their mean time to improve prompts from 2 days (code deploy) to 5 minutes (template update).

### Practice Questions — Task 2.2

**Q1.** A company runs a Bedrock-powered application with predictable daily traffic of 100,000 requests. They're experiencing variable latency during peak hours. How should they optimize?

A) Switch to SageMaker real-time endpoints for more control
B) Purchase Bedrock Provisioned Throughput with a 1-month commitment
C) Enable response streaming to reduce perceived latency
D) Implement batch inference to process requests during off-peak hours

**Answer: B.** Provisioned Throughput reserves dedicated model capacity, guaranteeing consistent latency for predictable workloads. SageMaker (A) adds unnecessary operational overhead. Streaming (C) improves perceived latency but doesn't fix throughput variability. Batch (D) is for offline processing, not real-time.

---

**Q2.** An enterprise wants to reduce inference costs by 50% for a workload where 70% of queries are simple classification tasks and 30% require complex reasoning. Which approach is most effective?

A) Switch all traffic to a cheaper model
B) Implement model cascading: route simple queries to Haiku, complex queries to Sonnet
C) Use batch inference for all queries
D) Purchase Provisioned Throughput at a 6-month commitment for volume discount

**Answer: B.** Model cascading routes each request to the most cost-effective model for its complexity. With 70% of queries handled by the cheaper Haiku model and only 30% by Sonnet, costs drop dramatically. Switching all to cheap (A) sacrifices quality. Batch (C) isn't real-time. Provisioned (D) reduces per-unit cost but doesn't address the model selection optimization.

---

**Q3.** A team needs to deploy a custom open-source LLM (Llama 3.1 70B) on AWS with cost-optimized inference. This model is supported by the Neuron SDK. Which instance type should they use?

A) ml.p4d.24xlarge (NVIDIA A100 GPU)
B) ml.g5.xlarge (NVIDIA A10G GPU)
C) ml.inf2.48xlarge (AWS Inferentia2)
D) ml.trn1.32xlarge (AWS Trainium)

**Answer: C.** AWS Inferentia2 (inf2) instances are purpose-built for cost-optimized ML inference, offering up to 40% cost savings over GPU. Since the model is supported by the Neuron SDK, it can be compiled for Inferentia. P4d (A) is for training. G5 (B) works but costs more. Trainium (D) is for training, not inference.

---

**Q4.** A company wants to deploy a new version of their fine-tuned model alongside the current version, routing 10% of traffic to the new model to compare performance before full rollout. Which approach should they use?

A) Blue/green deployment with instant cutover
B) SageMaker endpoint with production variants (90/10 traffic split)
C) Two separate Bedrock custom models with API Gateway routing
D) A/B testing using CloudFront with two origin groups

**Answer: B.** SageMaker production variants natively support traffic splitting between model versions on the same endpoint. This provides a clean A/B testing setup with built-in metrics per variant. Blue/green (A) is all-or-nothing. Separate Bedrock models (C) are harder to manage for traffic splitting. CloudFront (D) isn't the right layer for model A/B testing.

---

## SECTION 4: ENTERPRISE INTEGRATION ARCHITECTURES (Task 2.3)
*Lines: ~200 | Skills: 08, 07*

### Connectivity Patterns

| Pattern | Services | Best For |
|---|---|---|
| **API-based (sync)** | API Gateway → Lambda → Bedrock | Real-time user-facing apps |
| **Event-driven (async)** | EventBridge → Lambda → Bedrock → DynamoDB | Document processing triggers |
| **Queue-decoupled** | SQS → Lambda → Bedrock | Rate limiting, backpressure |
| **Data sync** | AppFlow / DataSync → S3 → KB sync | Keeping knowledge bases current |

### Authentication and Authorization

```
AUTH PATTERNS FOR GENAI
========================

Amazon Cognito:
  - User pool for authentication (sign-up/sign-in)
  - Identity pool for AWS credential federation
  - Best for: user-facing GenAI applications

IAM Identity Center:
  - SSO for enterprise users
  - Best for: internal tools, admin access

IAM Policies for Bedrock:
  - Foundation model ARN: arn:aws:bedrock:REGION::foundation-model/MODEL_ID
    (NOTE: No account ID for foundation models — they're AWS-managed)
  - Custom model ARN: arn:aws:bedrock:REGION:ACCOUNT:custom-model/MODEL_NAME
  - Actions: bedrock:InvokeModel, bedrock:InvokeAgent, etc.
```

**[TRAP]** Foundation model ARNs do **not** contain an account ID (double colon `::` before `foundation-model`). Custom model ARNs **do** include your account ID. The exam may test this distinction in IAM policy questions.

### Cross-Environment Patterns

| Scenario | Solution |
|---|---|
| On-premises needs GenAI access | API Gateway → VPN/Direct Connect → Bedrock |
| Edge inference | Wavelength Zone + SageMaker endpoint |
| Multi-region resilience | Cross-Region Inference profiles |
| Data replication for KB | S3 Cross-Region Replication + KB sync |
| EU data residency | Application inference profiles limited to EU regions |

### CI/CD for GenAI Applications

```
GENAI CI/CD PIPELINE
=====================

SOURCE (CodeCommit/GitHub)
    │
    v
BUILD (CodeBuild)
    ├── Lint prompt templates
    ├── Run unit tests (mocked model calls)
    ├── Validate guardrail configs
    └── Package Lambda functions
    │
    v
TEST (Staging)
    ├── Integration tests with Bedrock
    ├── RAG quality tests (relevance, grounding)
    ├── Guardrail effectiveness tests
    ├── Latency/performance benchmarks
    └── Cost estimation per request
    │
    v
APPROVE (Manual or Automated Gate)
    ├── Quality metrics pass threshold?
    ├── Cost within budget?
    └── Security scan clean?
    │
    v
DEPLOY (CodeDeploy/CDK)
    ├── Update Lambda functions
    ├── Update guardrail versions
    ├── Update knowledge base (sync)
    └── Update agent configurations
    │
    v
MONITOR (CloudWatch)
    ├── Latency, error rate, token usage
    ├── Guardrail intervention rate
    └── Cost per request trending
```

### GenAI Gateway Pattern

```
GENAI GATEWAY (Enterprise Pattern)
=====================================

Purpose: Centralized layer for all FM consumption across the enterprise.

Teams → GenAI Gateway → Bedrock / SageMaker
            │
            ├── Auth & rate limiting (per team/project)
            ├── Token usage tracking & cost allocation
            ├── Prompt template management
            ├── Guardrails enforcement (company-wide)
            ├── Audit logging (all requests)
            └── Model routing (cost/quality tiers)

Implementation:
  API Gateway + Lambda + DynamoDB (usage tracking)
  or
  API Gateway + Lambda + CloudWatch (metrics)
```

**[EXAM TIP]** "Centralized control over FM access across the enterprise" → GenAI Gateway pattern with API Gateway, usage tracking, and shared Guardrails.

### Practice Questions — Task 2.3

**Q1.** A company has two environments: their on-premises data center and AWS. They need their on-premises application to call Bedrock models securely without traversing the public internet. Which architecture is correct?

A) Direct Connect with a VPC endpoint for Bedrock
B) VPN connection to a public Bedrock endpoint
C) Deploy the model on SageMaker in the VPC with Direct Connect
D) Use AWS Outposts with Bedrock installed locally

**Answer: A.** AWS Direct Connect provides a private connection from on-premises to AWS. Combined with a VPC endpoint for Bedrock, all traffic stays off the public internet. VPN to a public endpoint (B) still hits the public endpoint. SageMaker (C) adds unnecessary overhead. Bedrock is not available on Outposts (D).

---

**Q2.** An enterprise wants to track GenAI usage and costs across 15 different teams, enforce company-wide content safety policies, and rate-limit each team's access to foundation models. Which pattern should they implement?

A) Give each team their own AWS account with separate Bedrock access
B) A centralized GenAI Gateway with API Gateway, usage tracking, shared Guardrails, and per-team rate limits
C) Use AWS Organizations SCPs to restrict Bedrock access
D) Deploy SageMaker endpoints per team with separate billing

**Answer: B.** The GenAI Gateway pattern centralizes FM access through API Gateway with per-team API keys, usage tracking in DynamoDB, shared Guardrails for content safety, and configurable rate limits. Separate accounts (A) prevents centralized governance. SCPs (C) control access but don't track usage or enforce content safety. SageMaker per team (D) is excessive overhead.

---

**Q3.** A developer is writing an IAM policy to allow a Lambda function to invoke the Claude 3.5 Sonnet foundation model on Bedrock. Which ARN format is correct?

A) `arn:aws:bedrock:us-east-1:123456789012:foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0`
B) `arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0`
C) `arn:aws:bedrock:us-east-1:123456789012:model/anthropic.claude-3-5-sonnet-20241022-v2:0`
D) `arn:aws:sagemaker:us-east-1:123456789012:endpoint/claude-sonnet`

**Answer: B.** Foundation model ARNs in Bedrock use a double colon (`::`) without an account ID because foundation models are AWS-managed resources, not customer-specific. Option A incorrectly includes an account ID. Option C uses the wrong resource type. Option D references SageMaker, not Bedrock.

---

## SECTION 5: FM API INTEGRATIONS (Task 2.4)
*Lines: ~250 | Skill: 02*

### Synchronous: Converse API

```python
import boto3

bedrock = boto3.client("bedrock-runtime")

# Recommended unified API for all models
response = bedrock.converse(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[
        {"role": "user", "content": [{"text": "Summarize this document."}]}
    ],
    inferenceConfig={"maxTokens": 1024, "temperature": 0.3},
    system=[{"text": "You are a helpful document analyst."}]
)

print(response["output"]["message"]["content"][0]["text"])
print(f"Input: {response['usage']['inputTokens']} tokens")
print(f"Output: {response['usage']['outputTokens']} tokens")
```

### Asynchronous Pattern

```
ASYNC GENAI PATTERN
=====================

SQS Queue → Lambda (poll) → Bedrock → DynamoDB (store result)
                                ↓
                         SNS (notify completion)

USE WHEN:
  - Long-running inference (>30s)
  - Need to decouple producer from consumer
  - Rate limiting / backpressure required
  - Batch-like processing of individual requests
```

### Streaming: ConverseStream

```python
# Streaming for real-time user experience
response = bedrock.converse_stream(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[{"role": "user", "content": [{"text": "Explain RAG."}]}],
    inferenceConfig={"maxTokens": 1024}
)

for event in response["stream"]:
    if "contentBlockDelta" in event:
        print(event["contentBlockDelta"]["delta"]["text"], end="")
```

### Streaming Delivery Options

| Method | Service | Best For |
|---|---|---|
| **WebSocket API** | API Gateway WebSocket | Two-way real-time (chat) |
| **Server-Sent Events (SSE)** | API Gateway REST + streaming | One-way streaming to client |
| **Lambda Response Streaming** | Lambda function URL with streaming | Direct streaming without API Gateway |
| **CloudFront + streaming** | CloudFront → streaming origin | Global edge-cached streaming |

### Error Handling and Resilience

```
BEDROCK ERROR HANDLING
========================

EXCEPTION                 │ CAUSE                  │ ACTION
──────────────────────────┼────────────────────────┼──────────────────────
ValidationException       │ Bad request format     │ Fix request, don't retry
ThrottlingException       │ Rate limit exceeded    │ Exponential backoff + retry
ModelTimeoutException     │ Model took too long    │ Retry with smaller input
AccessDeniedException     │ IAM permissions        │ Fix IAM policy
ModelNotReadyException    │ Model not yet active   │ Wait and retry
ServiceQuotaExceeded      │ Account quota hit      │ Request quota increase
```

```python
# SDK Exponential Backoff (built-in with boto3)
from botocore.config import Config

config = Config(
    retries={
        "max_attempts": 5,
        "mode": "adaptive"  # Adapts to throttling signals
    }
)
bedrock = boto3.client("bedrock-runtime", config=config)
```

**[EXAM TIP]** `ThrottlingException` → exponential backoff with retry. `ValidationException` → fix request, don't retry. `AccessDeniedException` → fix IAM. The exam tests whether you know which errors are retryable vs not.

### Fallback Chain Pattern

```
FALLBACK CHAIN
================

Request → Primary Model (Claude Sonnet)
            ├── Success → Return
            └── ThrottlingException
                    │
                    v
               Backup Model (Claude Haiku)
                    ├── Success → Return (reduced quality)
                    └── ThrottlingException
                            │
                            v
                       Cached Response (DynamoDB)
                            └── Return (stale but available)
```

### Intelligent Routing

| Strategy | Implementation | Use Case |
|---|---|---|
| **Static routing** | AWS AppConfig | A/B testing by config flag |
| **Dynamic routing** | Step Functions Choice | Route by request attributes |
| **Cost-quality routing** | Lambda classifier → route | Classify complexity → pick model |
| **Content-based** | API Gateway + request mapping | Route by content type |

### X-Ray Tracing for GenAI

```
X-RAY FOR GENAI
=================

Trace path:
  API Gateway → Lambda → Bedrock → Knowledge Base → Response

Annotate: Model ID, token counts, cache hits,
          retrieval latency vs generation latency

USE: "Debug slow GenAI requests" → X-Ray service map
     "Find bottleneck in RAG pipeline" → X-Ray subsegments
```

### Practice Questions — Task 2.4

**Q1.** A chat application using Bedrock experiences intermittent `ThrottlingException` errors during peak hours. The development team wants to handle this gracefully. What is the recommended approach?

A) Catch the exception and return an error message to the user immediately
B) Configure boto3 with adaptive retry mode and implement a fallback to a secondary model
C) Switch to Provisioned Throughput to eliminate throttling entirely
D) Increase the Lambda concurrency limit to process more requests

**Answer: B.** Adaptive retry mode in boto3 automatically implements exponential backoff for throttling errors. Combined with a fallback to a secondary model (e.g., Haiku when Sonnet is throttled), this provides a resilient architecture. Returning errors (A) is poor UX. Provisioned Throughput (C) eliminates throttling but may not be cost-effective for peak-only issues. Lambda concurrency (D) doesn't address Bedrock-side throttling.

---

**Q2.** A real-time customer-facing chatbot needs to display responses token-by-token as they are generated, with a globally distributed user base. Which API and delivery pattern should they use?

A) Converse API with polling from the client every 100ms
B) ConverseStream API with WebSocket API Gateway for bidirectional communication
C) InvokeModel API with Lambda response streaming to S3, client polls S3
D) Batch inference with SNS notification when complete

**Answer: B.** ConverseStream provides server-side streaming of tokens. WebSocket API Gateway enables bidirectional real-time communication, perfect for chat. Polling (A) wastes resources and adds latency. Lambda to S3 (C) is overcomplicated. Batch (D) is for offline processing.

---

**Q3.** A developer is debugging a RAG application where responses are slow. They need to identify whether the bottleneck is in document retrieval or answer generation. Which AWS service should they use?

A) CloudWatch Logs Insights to query log data
B) AWS X-Ray with subsegments for each pipeline stage
C) Amazon CloudWatch Metrics for Bedrock latency
D) AWS CloudTrail for API call analysis

**Answer: B.** AWS X-Ray provides distributed tracing with subsegments that break down latency for each stage of the pipeline (retrieval vs generation vs post-processing). CloudWatch Logs (A) and Metrics (C) provide overall latency but not the per-stage breakdown. CloudTrail (D) logs API calls for audit, not performance analysis.

---

**Q4.** An application needs to process user requests to Bedrock asynchronously because some responses take over 60 seconds. The system must notify the user when the response is ready. Which pattern should they use?

A) Increase the API Gateway timeout to 120 seconds
B) Use SQS to queue requests, Lambda to invoke Bedrock, store results in DynamoDB, and notify via SNS
C) Use Bedrock batch inference and poll for results
D) Set up a Step Functions Express Workflow that waits for the Bedrock response

**Answer: B.** The SQS → Lambda → Bedrock → DynamoDB → SNS pattern decouples the request from the response, handles long processing times, and notifies the user on completion. API Gateway (A) has a 29-second hard limit for REST APIs. Batch inference (C) is for bulk processing, not individual requests. Express Workflows (D) have a 5-minute timeout limit but don't handle user notification elegantly.

---

## SECTION 6: APPLICATION INTEGRATION PATTERNS AND DEVELOPMENT TOOLS (Task 2.5)
*Lines: ~200 | Skills: 05, 08*

### API Gateway Configuration for GenAI

```
API GATEWAY FOR BEDROCK
========================

KEY CONSIDERATIONS:
  - Timeout: API Gateway REST default is 29s (hard limit)
    → For longer Bedrock calls: use WebSocket API or async pattern
  - WAF: Attach for rate limiting, IP filtering, bot protection
  - Throttling: Configure per-stage/per-method limits
  - Caching: Enable for deterministic responses (save Bedrock costs)

STREAMING:
  - REST API: Does NOT support streaming responses natively
  - WebSocket API: Supports bidirectional streaming
  - HTTP API: Supports Lambda response streaming
```

**[TRAP]** API Gateway REST API has a **29-second hard timeout**. Bedrock calls (especially with agents or large contexts) can exceed this. The exam tests whether you know to use WebSocket API, HTTP API with streaming, or an async pattern for long-running requests.

### AWS Developer Tools for GenAI

| Tool | Purpose | Exam Hint |
|---|---|---|
| **Amazon Q Developer** | IDE coding assistant (completion, generation, security scan) | "AI coding assistant" |
| **Amazon Q Developer Customization** | Train Q on internal code repos | "Organization-specific code suggestions" |
| **Amazon Q Business** | Enterprise knowledge Q&A (connects to data sources) | "Enterprise search over internal docs" |
| **Bedrock Data Automation** | Automated document processing with GenAI | "Automate document extraction" |
| **Amazon Bedrock Studio** | Visual playground for building GenAI apps | "No-code GenAI prototyping" |

**[EXAM TIP]** Amazon Q Developer = coding assistance. Amazon Q Business = enterprise knowledge search. These are distinct products — the exam tests whether you can distinguish them.

### Document Processing Pipeline

```
DOCUMENT PROCESSING (Production Pattern)
==========================================

S3 (upload) → EventBridge (trigger) → Step Functions:
    │
    ├── Textract (OCR + table extraction)
    ├── Bedrock/Haiku (classify document type)
    ├── Bedrock/Sonnet (extract structured data)
    ├── Bedrock/Haiku (validate extracted data)
    ├── Guardrails (PII check, mask SSN/credit card)
    └── Store: DynamoDB (structured) + S3 (processed) + OpenSearch (search)

SECURITY:
  - VPC endpoints for all services
  - KMS CMK encryption
  - IAM least privilege per Step Functions step
  - CloudTrail logging
```

### Bedrock Prompt Flows for No-Code Workflows

```
PROMPT FLOWS
==============

Visual workflow builder for chaining prompts, models, tools.

Nodes: Input, Output, Prompt, Condition, Lambda,
       Knowledge Base, Agent, Iterator, Collector, S3

Example:
  Input → Prompt(Classify) → Condition
                                ├── "support" → KB → Prompt(Answer) → Output
                                └── "billing" → Lambda → Prompt(Respond) → Output
```

### Troubleshooting GenAI Applications

| Problem | Tool | Approach |
|---|---|---|
| Slow responses | **X-Ray** | Service map → identify bottleneck stage |
| High error rate | **CloudWatch Logs Insights** | Query for error patterns |
| Unexpected model output | **Model Invocation Logging** | Enable, inspect input/output logs |
| Agent not calling tools | **enableTrace=True** | Inspect agent reasoning trace |
| Guardrail blocking too much | **CloudWatch Metrics** | Monitor guardrail intervention rate |
| Cost overruns | **CloudWatch + Billing** | Track token consumption per request |

```
CLOUDWATCH LOGS INSIGHTS FOR GENAI
=====================================

# Find slow Bedrock calls
fields @timestamp, @duration, modelId
| filter @duration > 10000
| sort @duration desc
| limit 20

# Track token usage
fields @timestamp, inputTokenCount, outputTokenCount
| stats sum(inputTokenCount) as totalInput,
        sum(outputTokenCount) as totalOutput
  by bin(1h)
```

**[EXAM TIP]** "Debug slow requests" → X-Ray. "Analyze log patterns" → CloudWatch Logs Insights. "Monitor operational metrics" → CloudWatch Metrics + Alarms. "Audit API calls" → CloudTrail.

### Practice Questions — Task 2.5

**Q1.** A company's GenAI chatbot using API Gateway REST API and Lambda intermittently times out on complex queries that take 35 seconds to process. What should they do?

A) Increase the API Gateway timeout to 60 seconds
B) Switch to WebSocket API Gateway for streaming responses
C) Increase the Lambda timeout to 60 seconds
D) Use Provisioned Throughput to reduce Bedrock latency

**Answer: B.** API Gateway REST API has a hard 29-second timeout that cannot be increased — this is the root cause. WebSocket API supports long-lived connections and streaming, handling responses that take longer than 29 seconds. Increasing API Gateway timeout (A) is impossible beyond 29s for REST. Lambda timeout (C) helps Lambda but not the API Gateway limit. Provisioned Throughput (D) may help but doesn't guarantee sub-29s responses.

---

**Q2.** An enterprise wants to provide AI-powered coding assistance to 5,000 developers that includes code completion, generation, and security scanning, using their internal frameworks and coding standards. Which AWS service should they use?

A) Amazon Bedrock with Claude for code generation
B) Amazon Q Developer with customization connected to internal code repositories
C) Amazon SageMaker with a fine-tuned code generation model
D) Amazon CodeWhisperer (standalone)

**Answer: B.** Amazon Q Developer is purpose-built for IDE-based coding assistance. Customization connects it to internal code repositories so it learns organization-specific patterns, frameworks, and standards. Bedrock (A) requires building the entire IDE integration. SageMaker (C) requires ML engineering for a coding model. CodeWhisperer (D) has been renamed/integrated into Q Developer.

---

**Q3.** A development team needs to monitor their GenAI application's quality metrics including guardrail intervention rate, RAG retrieval relevance, and cost per request. Which combination of services provides this visibility?

A) CloudWatch Metrics + Model Invocation Logging + Custom CloudWatch metrics via PutMetricData
B) AWS X-Ray traces only
C) CloudTrail logs with Athena queries
D) SageMaker Model Monitor

**Answer: A.** CloudWatch Metrics captures operational data (latency, errors, token usage). Model Invocation Logging captures input/output for quality analysis. Custom metrics via PutMetricData allow publishing RAG relevance scores, guardrail rates, and cost-per-request as CloudWatch metrics with alarms. X-Ray (B) is for tracing, not quality metrics. CloudTrail (C) is for audit. Model Monitor (D) is for SageMaker-hosted models only.

---

## SECTION 7: DOMAIN 2 COMPREHENSIVE REVIEW
*Lines: ~200*

### Top 12 Exam Traps — Domain 2

| # | Trap | Correct Answer |
|---|---|---|
| 1 | Choosing Bedrock Agents for deterministic pipelines | Step Functions for deterministic; Agents for open-ended |
| 2 | Using OpenAPI schema when function schema suffices | Function schema = simpler; OpenAPI = formal API contract |
| 3 | Building custom agents when Bedrock Agents works | Bedrock Agents = managed; Strands = custom/open-source |
| 4 | Ignoring the 29-second API Gateway REST timeout | Use WebSocket API or async pattern for long Bedrock calls |
| 5 | Confusing Trainium (training) with Inferentia (inference) | trn1 = training, inf2 = inference |
| 6 | Using same model for all tasks in a pipeline | Model cascading: cheap model for simple, expensive for complex |
| 7 | Retrying ValidationException | Only retry ThrottlingException and ModelTimeoutException |
| 8 | Confusing Q Developer (code) with Q Business (enterprise search) | Q Developer = IDE tool; Q Business = enterprise knowledge |
| 9 | Using agents for single tool calls | Converse API tool use for simple; Agents for multi-step |
| 10 | Missing account ID in foundation model ARNs | Foundation models use `::` (no account ID); custom models do |
| 11 | Building supervisor routing from scratch | AWS Agent Squad = multi-agent orchestration layer |
| 12 | Ignoring MCP for standardized tools | MCP = open standard for tool portability across frameworks |

### Agentic AI Decision Framework

```
CHOOSING THE RIGHT AGENT APPROACH
===================================

Need managed, serverless agent?
  → Amazon Bedrock Agents

Need open-source, code-first agent?
  → Strands Agents SDK

Need multi-agent orchestration?
  → AWS Agent Squad (supervisor pattern)

Need dynamic agent config per request?
  → Bedrock Inline Agents

Need standardized tool access across frameworks?
  → Model Context Protocol (MCP)

Need deterministic workflow + AI steps?
  → Step Functions + Bedrock

Need simple tool calling (not multi-step)?
  → Converse API with toolConfig

Need no-code prompt chaining?
  → Bedrock Prompt Flows
```

### Deployment Pattern Selection

```
DEPLOYMENT DECISION TREE
===========================

Using Bedrock Foundation Models?
  ├── Variable traffic → On-Demand (serverless)
  ├── Predictable traffic → Provisioned Throughput
  └── Bulk offline → Batch Inference (50% savings)

Using Custom/Open-Source Models?
  ├── Low latency, high traffic → SageMaker Real-Time Endpoint
  ├── Variable traffic, cost-aware → SageMaker Serverless Endpoint
  ├── Long inference (>60s) → SageMaker Async Endpoint
  └── Massive batch → SageMaker Batch Transform

Optimizing Inference Cost?
  ├── Supported by Neuron SDK → Inferentia2 (inf2)
  └── Not supported → GPU (g5, p4d)

Optimizing Training Cost?
  ├── Supported by Neuron SDK → Trainium (trn1)
  └── Not supported → GPU (p4d, p5)
```

### API Pattern Selection Guide

```
SYNC vs ASYNC vs STREAMING
=============================

Real-time chat UI?
  → ConverseStream + WebSocket API

Simple query-response?
  → Converse API + API Gateway REST (if <29s)

Long-running inference?
  → SQS → Lambda → Bedrock → DynamoDB → SNS

Bulk offline processing?
  → Bedrock Batch Inference

Global user base + real-time?
  → CloudFront + WebSocket API + ConverseStream

Resilient under throttling?
  → Adaptive retry + fallback model chain
```

### 8 Rapid-Fire Exam Questions

**R1.** What is the simpler way to define Bedrock Agent action groups — OpenAPI schema or function schema?
**→ Function Schema**

**R2.** Bedrock Agents are for ___ tasks; Step Functions are for ___ workflows.
**→ Open-ended autonomous; deterministic auditable**

**R3.** Which agent feature pauses execution and returns the planned action to your code?
**→ Return of Control**

**R4.** API Gateway REST API has a hard timeout of how many seconds?
**→ 29 seconds**

**R5.** "Standardized, interoperable tool access for AI agents" — what protocol?
**→ Model Context Protocol (MCP)**

**R6.** Which AWS service is purpose-built for AI coding assistance in the IDE?
**→ Amazon Q Developer**

**R7.** `ThrottlingException` should be handled with what strategy?
**→ Exponential backoff with retry (adaptive retry mode)**

**R8.** Which AWS service provides distributed tracing to debug slow GenAI requests?
**→ AWS X-Ray**

---

*Study guide generated for AIP-C01 Domain 2 — 26% of exam weight*
*Total practice questions: 27 (5 + 4 + 3 + 4 + 3 + 8 rapid-fire)*
*Skills referenced: 05_AGENTS_AND_ORCHESTRATION, 08_MLOPS_AND_DEPLOYMENT, 02_BEDROCK_AND_MODELS, 10_REAL_WORLD_PROJECTS*

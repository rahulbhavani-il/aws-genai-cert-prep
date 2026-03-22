# Section 2 — Bedrock Agents

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker Pipelines orchestrate ML steps.
> Agents orchestrate LLM reasoning steps — but the LLM DECIDES the steps dynamically.

---

## [CONCEPT] What an AI Agent IS

```
AN AGENT = LLM + TOOLS + REASONING LOOP

The LLM alone can only generate text.
An agent can THINK about what to do, USE tools to take action,
OBSERVE results, and DECIDE what to do next.

COMPONENTS:
  ┌─────────────────────────────────────────────────┐
  │                    AGENT                         │
  │                                                  │
  │  ┌───────────┐   ┌────────────┐   ┌──────────┐ │
  │  │   Brain    │   │   Tools    │   │  Memory  │ │
  │  │  (FM/LLM) │   │ (Actions)  │   │ (State)  │ │
  │  └─────┬─────┘   └─────┬──────┘   └────┬─────┘ │
  │        │               │               │        │
  │        └───────────────┼───────────────┘        │
  │                        │                         │
  │               REASONING LOOP                     │
  │           (Think → Act → Observe)                │
  └─────────────────────────────────────────────────┘
```

---

## [WHY] Why Agents Exist

```
THE LIMITATION OF PLAIN LLMs:
  "What's the status of order #12345?" → "I don't have access to your system."
  "Book a meeting for tomorrow at 3pm" → "I can't take actions."
  "What's our revenue this quarter?"   → Model invents a number (hallucination).

THE PROBLEM: LLMs are TEXT-IN, TEXT-OUT machines.
  They can't access databases, call APIs, execute code, or take real-world actions.

THE SOLUTION: Give the LLM TOOLS and let it DECIDE when to use them.
  "What's the status of order #12345?"
  → Agent THINKS: "I need to look up this order. I'll use the order_lookup tool."
  → Agent ACTS: order_lookup(order_id="12345")
  → Agent OBSERVES: {"status": "shipped", "tracking": "1Z999AA1"}
  → Agent RESPONDS: "Order #12345 has shipped. Tracking: 1Z999AA1"
```

---

## [ANALOGY] The Office Worker

```
YOUR ML SPECIALTY BRIDGE:
  SageMaker Pipeline = A FACTORY assembly line.
    Fixed steps. Deterministic. A runs, then B, then C. Always the same.

  Bedrock Agent = An OFFICE WORKER at a desk with tools.
    Worker reads a request, decides which tool to use (phone, computer, database),
    takes action, reads the result, decides if more action is needed. Dynamic.

PLAIN LLM = Office worker who can only TALK but never touch a computer or phone.
  Asked for a stock price: "I think it's around $150?" (guessing = hallucination)

AGENT = Office worker with a computer, phone, and database access.
  Asked for a stock price: Opens financial terminal → reads actual price → "$182.52"

The LLM is the BRAIN. Tools are the HANDS.
Brain decides what to do. Hands execute. Brain reads result. Repeat.
```

---

## [CONCEPT] The ReAct Pattern — Think → Act → Observe → Repeat

```
ReAct = REASONING + ACTING (interleaved)

EXAMPLE TRACE:

  USER: "What's the weather in Seattle and should I bring an umbrella?"

  ITERATION 1:
    THINK:   "I need to check Seattle weather. I'll use the weather tool."
    ACT:     get_weather(city="Seattle")
    OBSERVE: {"temp": 55, "condition": "rain", "precipitation_pct": 80}

  ITERATION 2:
    THINK:   "It's 55°F with 80% chance of rain. I have enough info to answer."
    ACT:     [No tool needed — respond to user]
    RESPOND: "Seattle is 55°F with rain (80% chance). Definitely bring an umbrella!"

THE MODEL DECIDES AT EACH STEP:
  - Which tool to call (or none)
  - What arguments to pass
  - Whether it has enough info to answer
  - When to stop the loop

THIS IS FUNDAMENTALLY DIFFERENT FROM SAGEMAKER PIPELINES:
  Pipeline: Steps are defined at design time. Always the same sequence.
  Agent:    Steps are decided at RUNTIME by the LLM. Different every time.
```

---

## [CONCEPT] Bedrock Agents — The Managed Service

```
TWO WAYS TO BUILD AGENTS ON AWS:

1. DIY AGENT (Converse API + your code):
   YOU write: Tool definitions, agent loop, error handling, session management
   YOU manage: State, retries, context window, prompt engineering
   Control: Maximum
   Effort: High

2. BEDROCK AGENTS (Managed service):
   YOU provide: Instructions + Lambda functions (or API schemas)
   BEDROCK handles: Agent loop, prompt engineering, session state, tracing
   Control: Medium
   Effort: Low

  ┌──────────────────────────────────────────────────────────┐
  │                   BEDROCK AGENT                          │
  │                                                          │
  │  User → [Orchestration] → [FM decides action]           │
  │          → [Call Lambda/API] → [Read result]             │
  │          → [Decide: need more info?] → [Loop or respond] │
  │                                                          │
  │  Built-in: Session management, tracing, guardrails       │
  └──────────────────────────────────────────────────────────┘
```

---

## [CONCEPT] Agent Components

```
A BEDROCK AGENT HAS 5 COMPONENTS:

1. FOUNDATION MODEL
   The "brain" — Claude, Nova, Llama, etc.
   The model that does the reasoning and decides which tools to use.

2. INSTRUCTIONS (System Prompt)
   Tell the agent who it is and how to behave.
   "You are a customer support agent for AcmeCorp. Always check the order
   database before answering order-related questions."

3. ACTION GROUPS (Tools)
   Define what the agent CAN DO. Each action group contains:
   - Actions (tools): get_order_status, process_return, etc.
   - Implementation: Lambda function OR OpenAPI schema OR return-of-control
   - Input schema: What parameters each tool expects

4. KNOWLEDGE BASES (Optional)
   Attach Bedrock Knowledge Bases for RAG.
   Agent decides when to search the KB for information.

5. GUARDRAILS (Optional)
   Attach Bedrock Guardrails for content safety.
   Filters inputs AND outputs of agent conversations.
```

---

## [HANDS-ON] Create Agent via Console

```
CONSOLE WALKTHROUGH:
  1. Amazon Bedrock → Agents → Create Agent
  2. Agent name: "customer-support-agent"
  3. Foundation model: Claude Sonnet 4
  4. Instructions:
     "You are a customer support agent for AcmeCorp. Help users with orders,
      returns, and product questions. Always check the order database before
      answering order-related questions. Be concise and professional."
  5. Add Action Group:
     - Name: "order-management"
     - Type: Lambda function
     - Lambda ARN: arn:aws:lambda:us-east-1:123456789012:function:order-lookup
     - Define actions:
       * get_order_status: input={order_id: string}
       * process_return: input={order_id: string, reason: string}
  6. (Optional) Attach a Knowledge Base for product documentation
  7. (Optional) Attach Guardrails
  8. Click Create → Prepare Agent → Test in console
```

---

## [HANDS-ON] Action Group Lambda Handler

```python
import json

def lambda_handler(event, context):
    """Handle Bedrock Agent action group invocations.

    The agent calls this Lambda when it decides to use a tool.
    The event contains which action to perform and the parameters.
    """
    action_group = event.get("actionGroup")
    api_path = event.get("apiPath")
    parameters = event.get("parameters", [])

    # Extract parameters into a dict
    params = {p["name"]: p["value"] for p in parameters}

    if api_path == "/get_order_status":
        order_id = params["order_id"]
        # In production: query DynamoDB or your order system
        result = {
            "order_id": order_id,
            "status": "shipped",
            "tracking": "1Z999AA10123456784",
            "estimated_delivery": "2026-03-22"
        }

    elif api_path == "/process_return":
        order_id = params["order_id"]
        reason = params["reason"]
        # In production: create return in your system
        result = {
            "return_id": "RET-12345",
            "order_id": order_id,
            "status": "approved",
            "refund_amount": "$49.99"
        }

    else:
        result = {"error": f"Unknown action: {api_path}"}

    # Required response format for Bedrock Agents
    return {
        "messageVersion": "1.0",
        "response": {
            "actionGroup": action_group,
            "apiPath": api_path,
            "httpMethod": "GET",
            "httpStatusCode": 200,
            "responseBody": {
                "application/json": {
                    "body": json.dumps(result)
                }
            }
        }
    }
```

---

## [HANDS-ON] Invoke Agent via SDK

```python
import boto3

bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime", region_name="us-east-1"
)

def invoke_agent(agent_id: str, agent_alias_id: str,
                 session_id: str, query: str) -> str:
    """Invoke a Bedrock Agent and return the response."""
    response = bedrock_agent_runtime.invoke_agent(
        agentId=agent_id,
        agentAliasId=agent_alias_id,  # "TSTALIASID" for test alias
        sessionId=session_id,
        inputText=query
    )

    # Response is streamed — collect all chunks
    result = ""
    for event in response["completion"]:
        if "chunk" in event:
            result += event["chunk"]["bytes"].decode("utf-8")

    return result

# Example usage
answer = invoke_agent(
    agent_id="ABCDEFGHIJ",
    agent_alias_id="TSTALIASID",
    session_id="user-session-001",
    query="What's the status of order #12345?"
)
print(answer)
# Agent internally: calls get_order_status → reads result → generates answer
# Output: "Order #12345 has been shipped. Tracking number: 1Z999AA10123456784.
#          Estimated delivery: March 22, 2026."
```

---

## [CONCEPT] Action Group Types

```
THREE TYPES OF ACTION GROUP IMPLEMENTATION:

TYPE 1: LAMBDA FUNCTION (Most common)
  Agent → Bedrock invokes your Lambda → Lambda returns result → Agent continues
  Use when: You have business logic to execute (database queries, API calls)
  Setup: Write Lambda, define tool schema, connect to agent

TYPE 2: OPENAPI SCHEMA
  Agent → Bedrock calls an external API directly using an OpenAPI spec
  Use when: You have an existing REST API
  Setup: Provide OpenAPI schema (JSON/YAML) + API endpoint

TYPE 3: RETURN OF CONTROL
  Agent → Bedrock returns control to YOUR application → You execute → Send result back
  Use when: Actions need human approval or client-side execution
  Setup: Define schema, handle return event in your application code

  RETURN OF CONTROL FLOW:
    User: "Transfer $50,000 to account XYZ"
    Agent: Decides to call transfer_funds tool
    → INSTEAD of calling Lambda, returns control to your app
    → Your app: "Agent wants to transfer $50K. Approve? [Yes/No]"
    → User approves → Your app sends result back to agent
    → Agent continues with confirmation

  CRITICAL FOR: Financial transactions, account deletions, external system changes.
  Any action with consequences that require human judgment.
```

---

## [CONCEPT] Session Management and Memory

```
BEDROCK AGENTS MAINTAIN SESSION STATE:

SESSION ID:
  Every conversation has a sessionId.
  Same sessionId = agent remembers previous turns.
  New sessionId = fresh conversation.

SESSION ATTRIBUTES:
  Key-value pairs persisted across turns within a session.
  Set by YOUR application (not the model).
  Use for: user preferences, account info, context flags.

  EXAMPLE:
    session_attributes = {"customer_tier": "premium", "language": "en"}

PROMPT SESSION ATTRIBUTES:
  Same as session attributes, but injected into the agent's prompt.
  The agent can READ these but not SET them.
  Use for: dynamic context that the agent should consider.

  EXAMPLE:
    prompt_session_attributes = {"current_date": "2026-03-19", "region": "us-east-1"}

SESSION TIMEOUT:
  Sessions expire after idle timeout (configurable, default 30 min - 1 hr).
  After timeout, session state is cleared.
```

---

## [CONCEPT] Agent Versioning and Aliases

```
AGENT LIFECYCLE:

  DRAFT                     VERSION                    ALIAS
  ──────                    ───────                    ─────
  Editable working copy     Immutable snapshot         Named pointer to a version
  For development/testing   Frozen configuration       For deployment
  One per agent             Many per agent             Many per agent

  FLOW:
    1. Edit agent (DRAFT) → test → satisfied
    2. Create VERSION (snapshot of current draft)
    3. Create ALIAS pointing to that version (e.g., "prod", "staging")
    4. Applications call the ALIAS (not the version directly)
    5. To update: create new version, update alias to point to it

  BENEFIT:
    Instant rollback: point alias back to previous version.
    A/B testing: create two aliases pointing to different versions.
    Blue/green: "prod" alias → v5, create "staging" alias → v6, swap when ready.

  PREPARE AGENT:
    After any change (instructions, action groups, KB), you must "prepare" the agent.
    This compiles the orchestration prompt. Forgot to prepare = changes don't take effect.
```

---

## [COMMON ERROR] Agent Troubleshooting

```
ERROR 1: Agent Returns Generic Response (Doesn't Use Tools)
  Symptom: Agent gives a vague text answer instead of calling the action group.
  Root Causes:
    - Tool descriptions are too vague → model doesn't know when to use them
    - Agent instructions don't mention the tools
    - Lambda permissions missing → agent can't invoke the function
  Fix:
    - Write specific tool descriptions: "Use this to look up order status by order ID.
      Call this when the user asks about their order, delivery, or tracking."
    - Add to instructions: "Always check the order database before answering order questions."
    - Verify Lambda resource policy allows bedrock.amazonaws.com to invoke it

ERROR 2: Agent Loops Indefinitely
  Symptom: Agent keeps calling tools in a loop, never produces a final answer.
  Root Causes:
    - Tool returns ambiguous results → agent thinks it needs more info
    - Poor tool descriptions → agent calls wrong tool, gets irrelevant results, retries
    - No stopping condition in instructions
  Fix:
    - Return clear, structured results from Lambda
    - Add to instructions: "If you can't find the answer in 3 tool calls,
      tell the user you don't have enough information."
    - Set maxIterations in agent configuration

ERROR 3: Agent Can't Access Knowledge Base
  Symptom: Agent doesn't retrieve information from attached KB.
  Root Causes:
    - KB not synced → no documents indexed
    - Instructions don't mention when to search KB
    - IAM role missing KB permissions
  Fix:
    - Sync the KB data source after adding documents
    - Add: "Search the knowledge base for product information and policies."
    - Verify agent's IAM role has bedrock:Retrieve permissions
```

---

## Decision Matrix — Agent Implementation Approaches

```
APPROACH               │ MANAGED │ CONTROL │ EFFORT │ BEST FOR
═══════════════════════│═════════│═════════│════════│═══════════════════════
Converse API           │ No      │ Maximum │ High   │ Custom agent loops,
tool_use (DIY)         │         │         │        │ specific orchestration
───────────────────────│─────────│─────────│────────│───────────────────────
Bedrock Agents         │ Yes     │ Medium  │ Low    │ Production multi-step
(managed)              │         │         │        │ tasks, enterprise
───────────────────────│─────────│─────────│────────│───────────────────────
Strands SDK            │ No      │ High    │ Medium │ Rapid prototyping,
(open-source)          │         │         │        │ multi-provider, local dev
───────────────────────│─────────│─────────│────────│───────────────────────
Step Functions +       │ Partial │ High    │ Medium │ Fixed workflows with
Bedrock                │         │         │        │ some LLM steps

EXAM SHORTCUT:
  "Fully managed agent" → Bedrock Agents
  "Custom agent loop with maximum control" → Converse API tool_use
  "Open-source, model-agnostic agent" → Strands SDK
  "Fixed multi-step workflow with LLM calls" → Step Functions + Bedrock
```

---

## [EXAM RELEVANCE] How Agents Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "A company needs a chatbot that can look up orders and process returns..."
     → Bedrock Agent with action groups (Lambda-backed)

  2. "An agent needs human approval before executing financial transactions..."
     → Return of control

  3. "A developer wants to build a quick prototype agent locally..."
     → Strands SDK (or Converse API tool_use for pure AWS)

  4. "The agent keeps giving generic answers despite having tools configured..."
     → Improve tool descriptions, add instructions mentioning tools

  5. "A company has a fixed 5-step document processing workflow..."
     → Step Functions (not agents — workflow is deterministic)

TRAP ANSWERS:
  - "Use Step Functions" when the workflow is DYNAMIC (needs reasoning) → Agent
  - "Use Converse API" when question says "minimal code" or "managed" → Bedrock Agent
  - "Use SageMaker" for agent tasks → SageMaker doesn't have agents
  - "Use Lambda" without mentioning agent → Lambda alone isn't an agent
```

---

## Practice Questions — Bedrock Agents

### Question 2.1

```
A financial services company is building an AI assistant that can look up account
balances, transfer funds, and answer questions about financial products. Fund
transfers MUST require human approval before execution.

Which configuration best meets these requirements?

A) Bedrock Agent with all action groups using Lambda functions
B) Bedrock Agent with Lambda for lookups and return-of-control for transfers
C) Step Functions workflow with Bedrock model invocations at each step
D) Converse API with tool use and a custom agent loop

ANSWER: B

EXPLANATION:
  B is correct: Return-of-control pauses the agent before executing the transfer,
  gives control back to the application, which can present an approval UI.
  Lambda handles automated lookups (no approval needed).

  A is wrong: Lambda functions for transfers would execute automatically without
  human approval, violating the requirement.

  C is wrong: Step Functions are for deterministic workflows. The assistant needs
  dynamic reasoning (understanding user intent, choosing which tool to use).

  D is wrong: While technically possible, Converse API tool_use requires building
  the entire agent loop, session management, and approval flow from scratch.
  Bedrock Agents provides this managed.
```

### Question 2.2

```
A developer has configured a Bedrock Agent with three action groups but the agent
consistently returns generic text responses without using any tools. The Lambda
functions are tested and work correctly when invoked directly.

What is the MOST LIKELY cause?

A) The agent's IAM role doesn't have permission to invoke Lambda
B) The tool descriptions are too vague for the model to determine when to use them
C) The agent needs provisioned throughput for tool use to work
D) The agent version hasn't been prepared after adding the action groups

ANSWER: B

EXPLANATION:
  B is correct: If tool descriptions are vague (e.g., "get data"), the model can't
  determine when to use them. Tool descriptions must be specific: "Use this to
  look up order status when the user asks about their order."

  A is plausible but less likely: This would cause an error, not a generic response.
  The agent would fail when trying to invoke Lambda, not silently skip it.

  C is wrong: Tool use doesn't require provisioned throughput.

  D is also plausible: Unprepared agents may not reflect new action groups. But
  "MOST LIKELY" is B because vague descriptions are the most common cause of
  agents not using tools. Both B and D should be checked in practice.
```

### Question 2.3

```
A company has a Bedrock Agent in production (version 3, alias "prod"). They want
to test a new version with updated instructions without affecting production traffic.

What is the recommended approach?

A) Edit the agent draft, prepare it, and test — draft changes don't affect production
B) Create a new agent for testing, and migrate when ready
C) Update the "prod" alias to point to a new version, then roll back if needed
D) Use A/B testing in API Gateway to split traffic between versions

ANSWER: A

EXPLANATION:
  A is correct: The draft is independent of published versions. Editing and preparing
  the draft does NOT affect any alias. Test against the draft (using TSTALIASID),
  then create version 4 and update the "prod" alias when satisfied.

  B is wrong: Creating a separate agent is unnecessary overhead. The version/alias
  system is designed for this exact workflow.

  C is wrong: Updating "prod" directly to an untested version risks production.
  Test first, then update.

  D is wrong: While possible, this adds unnecessary complexity. The built-in
  alias system handles deployment lifecycle natively.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain what an agent IS (LLM + tools + reasoning loop)
  □ Describe the ReAct loop (Think → Act → Observe → Repeat)
  □ Use the "office worker" analogy to explain agents
  □ List the 5 components of a Bedrock Agent
  □ Create a Bedrock Agent with action groups (console + Lambda handler code)
  □ Invoke a Bedrock Agent via SDK (invoke_agent with streaming response)
  □ Distinguish 3 action group types (Lambda, OpenAPI, return-of-control)
  □ Explain session management (sessionId, session attributes, prompt session attributes)
  □ Describe the version/alias lifecycle (draft → version → alias)
  □ Diagnose the top 3 agent errors (generic response, infinite loop, KB access)
  □ Choose between Bedrock Agents, Converse API, Strands SDK, and Step Functions
```

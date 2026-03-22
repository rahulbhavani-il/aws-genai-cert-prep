# Section 3 — Amazon Bedrock Agents

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know managed SageMaker endpoints abstract
> away infrastructure. Bedrock Agents does the same for agent orchestration —
> it manages the ReAct loop, session state, and tool routing so you don't.

---

## [WHY] Why Bedrock Agents (Managed vs DIY)

```
IN SECTION 2, you built a tool use loop manually:
  - YOUR code ran the while loop
  - YOUR code checked stop_reason
  - YOUR code executed tools and returned results
  - YOUR code managed conversation history (messages list)

THIS WORKS. But in production, you also need:
  - Session management across multiple API calls
  - Versioning and aliases for safe deployments
  - Integration with Knowledge Bases for RAG
  - Guardrails enforcement
  - Logging and monitoring (CloudWatch, CloudTrail)
  - Action routing to Lambda functions based on OpenAPI schemas
  - Prompt engineering for the orchestration strategy

BEDROCK AGENTS handles ALL of this as a managed service.

MANAGED vs DIY COMPARISON:
  ┌──────────────────────┬────────────────────┬──────────────────────┐
  │ Feature              │ DIY (Converse API) │ Bedrock Agents       │
  ├──────────────────────┼────────────────────┼──────────────────────┤
  │ ReAct loop           │ You build it       │ Managed              │
  │ Tool execution       │ Your code          │ Lambda functions     │
  │ Session management   │ You manage history │ Built-in (sessionId) │
  │ Knowledge Bases      │ Manual integration │ Native integration   │
  │ Guardrails           │ Manual enforcement │ Native integration   │
  │ Versioning           │ Not built-in       │ Draft/Version/Alias  │
  │ Monitoring           │ Custom logging     │ CloudWatch/CloudTrail│
  │ Prompt management    │ In your code       │ Agent instructions   │
  │ Flexibility          │ Full control       │ Constrained to agent │
  │ Cold start latency   │ None               │ Possible (~1-3 sec)  │
  └──────────────────────┴────────────────────┴──────────────────────┘

WHEN TO USE BEDROCK AGENTS:
  ✓ Production workloads needing session management
  ✓ Teams wanting managed orchestration (don't build the loop)
  ✓ Apps needing Knowledge Base + tools together
  ✓ When guardrails must be enforced (not just suggested)

WHEN TO USE DIY (Converse API):
  ✓ Prototyping and experimentation
  ✓ Need full control over the orchestration logic
  ✓ Custom routing not supported by Bedrock Agents
  ✓ Latency-sensitive apps where cold start matters
```

---

## [CONCEPT] Bedrock Agent Architecture

```
BEDROCK AGENT COMPONENTS:

  ┌─────────────────────────────────────────────────────────────┐
  │                    BEDROCK AGENT                             │
  │                                                             │
  │  ┌────────────────┐     ┌──────────────────────┐           │
  │  │  Foundation     │     │   Agent Instructions  │           │
  │  │  Model          │     │   (system prompt)     │           │
  │  │  (Claude, etc.) │     │   "You are a customer │           │
  │  │                 │     │    service agent..."  │           │
  │  └────────────────┘     └──────────────────────┘           │
  │                                                             │
  │  ┌────────────────────────────────────────────────┐        │
  │  │          ACTION GROUPS                          │        │
  │  │                                                 │        │
  │  │  ┌──────────────┐  ┌──────────────┐            │        │
  │  │  │ Order Mgmt   │  │ Returns      │            │        │
  │  │  │ (Lambda)     │  │ (Lambda)     │            │        │
  │  │  │              │  │              │            │        │
  │  │  │ get_order()  │  │ start_return │            │        │
  │  │  │ list_orders()│  │ check_status │            │        │
  │  │  └──────────────┘  └──────────────┘            │        │
  │  │                                                 │        │
  │  │  ┌──────────────────┐                          │        │
  │  │  │ Return of Control│                          │        │
  │  │  │ (no Lambda)      │                          │        │
  │  │  │ Agent returns to │                          │        │
  │  │  │ YOUR app to      │                          │        │
  │  │  │ execute action   │                          │        │
  │  │  └──────────────────┘                          │        │
  │  └────────────────────────────────────────────────┘        │
  │                                                             │
  │  ┌──────────────┐     ┌──────────────────────┐            │
  │  │ Knowledge     │     │   Guardrails          │            │
  │  │ Bases         │     │   (content safety)    │            │
  │  │ (RAG)         │     │                       │            │
  │  └──────────────┘     └──────────────────────┘            │
  └─────────────────────────────────────────────────────────────┘

KEY COMPONENTS:
  1. Foundation Model: The LLM powering the agent (you choose which)
  2. Agent Instructions: System prompt defining personality, rules, scope
  3. Action Groups: Tools the agent can use (backed by Lambda or return-of-control)
  4. Knowledge Bases: Document retrieval (RAG) integrated directly
  5. Guardrails: Content safety enforced at the platform level
```

---

## [ANALOGY] The Managed Office vs Freelancing

```
YOUR ML SPECIALTY BRIDGE:
  SageMaker Endpoint = managed inference (you deploy model, AWS manages infra)
  Bedrock Agent = managed orchestration (you define agent, AWS manages the loop)

THE ANALOGY:
  DIY CONVERSE API AGENT = Freelance consultant
    - You rent your own office, buy your own desk, phone, filing cabinet
    - You answer the phone, decide who to call, take notes yourself
    - Full control, but you manage EVERYTHING

  BEDROCK AGENT = Employee at a managed office
    - Company provides the desk (Foundation Model)
    - Job description on the wall (Agent Instructions)
    - Speed dial buttons (Action Groups — pre-configured tools)
    - Company library (Knowledge Bases)
    - HR policies posted (Guardrails)
    - IT handles the phones and computers (AWS manages the loop)
    
    You define WHAT the employee does. AWS manages HOW the office runs.

WHEN THE EXAM ASKS "managed" → think Bedrock Agents.
WHEN THE EXAM ASKS "custom orchestration" → think Converse API loop.
```

---

## [HANDS-ON] Action Groups — Lambda-Backed

```
ACTION GROUPS ARE HOW AGENTS USE TOOLS

Three types of action groups:
  1. Lambda function — Agent invokes Lambda; Lambda executes the action
  2. OpenAPI schema — Agent calls API endpoints defined in OpenAPI spec
  3. Return of control — Agent returns to YOUR app to execute the action

LAMBDA-BACKED ACTION GROUP (most common on the exam):
```

```python
# Lambda handler for a Bedrock Agent action group
# This Lambda is invoked when the agent decides to use one of your tools.
#
# The event contains:
#   - actionGroup: which action group was invoked
#   - function: which function within the group
#   - parameters: the input parameters

import json


def lambda_handler(event, context):
    """Handle Bedrock Agent action group invocations."""

    action_group = event.get("actionGroup", "")
    function_name = event.get("function", "")
    parameters = event.get("parameters", [])

    # Extract parameters into a dict for easier access
    params = {}
    for param in parameters:
        params[param["name"]] = param["value"]

    # Route to the correct function
    if function_name == "get_order_status":
        order_id = params.get("order_id", "")
        result = get_order_status(order_id)

    elif function_name == "initiate_return":
        order_id = params.get("order_id", "")
        reason = params.get("reason", "")
        result = initiate_return(order_id, reason)

    else:
        result = {"error": f"Unknown function: {function_name}"}

    # CRITICAL: Response format must follow this structure
    response = {
        "messageVersion": "1.0",
        "response": {
            "actionGroup": action_group,
            "function": function_name,
            "functionResponse": {
                "responseBody": {
                    "TEXT": {
                        "body": json.dumps(result)
                    }
                }
            }
        }
    }

    return response


def get_order_status(order_id):
    """Look up order status (would query DynamoDB in production)."""
    return {
        "order_id": order_id,
        "status": "shipped",
        "tracking": "1Z999AA10123456784",
        "estimated_delivery": "2025-06-15"
    }


def initiate_return(order_id, reason):
    """Start a return process (would call returns API in production)."""
    return {
        "order_id": order_id,
        "return_id": "RET-98765",
        "status": "initiated",
        "label_url": "https://returns.example.com/label/RET-98765"
    }
```

```
CRITICAL DETAIL FOR EXAM:
  The Lambda response MUST follow the exact format with:
    - messageVersion: "1.0"
    - response.actionGroup: matching the action group name
    - response.function: matching the function name
    - functionResponse.responseBody.TEXT.body: the result as a string

  Wrong format → agent gets no result → user gets vague error.
```

---

## [CONCEPT] Return of Control — Agent Hands Back to Your App

```
RETURN OF CONTROL (RoC):
  Instead of Lambda executing the action, the AGENT PAUSES and
  returns control to YOUR application with the action details.
  Your app executes the action and sends the result back.

  ┌──────────────────────────────────────────────────────────┐
  │ LAMBDA-BACKED FLOW:                                      │
  │   User → Agent → Lambda → (executes) → Agent → User     │
  │                                                          │
  │ RETURN-OF-CONTROL FLOW:                                  │
  │   User → Agent → YOUR APP → (executes) → Agent → User   │
  │                  ▲                                       │
  │                  └─ Agent pauses here. Your app takes    │
  │                     over, does the work, then resumes.   │
  └──────────────────────────────────────────────────────────┘

WHEN TO USE RETURN OF CONTROL:
  ✓ Actions that need HUMAN APPROVAL before execution
    (e.g., "charge credit card", "delete account", "send email")
  ✓ Actions that need to run in YOUR environment (not Lambda)
    (e.g., on-premises system, VPN-protected API)
  ✓ Actions involving sensitive data that shouldn't go through Lambda
  ✓ Client-side operations (e.g., open a browser, show a dialog)

EXAM PATTERN:
  "The application must get human approval before processing a refund.
   Which action group type?" → RETURN OF CONTROL.
  The agent pauses, your app shows the refund to a human, human approves,
  your app sends the result back to the agent.
```

---

## [HANDS-ON] Invoking a Bedrock Agent — Python/boto3

```python
import boto3
import uuid

bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime",
    region_name="us-east-1"
)

# Invoke an agent
response = bedrock_agent_runtime.invoke_agent(
    agentId="AGENT123ABC",
    agentAliasId="TSTALIASID",     # Use alias, not draft, in production
    sessionId=str(uuid.uuid4()),    # Unique session for conversation state
    inputText="What's the status of order ORD-12345?"
)

# Process the streaming response
for event in response["completion"]:
    if "chunk" in event:
        chunk = event["chunk"]
        text = chunk["bytes"].decode("utf-8")
        print(text, end="")

# Multi-turn: reuse the SAME sessionId for follow-up
response2 = bedrock_agent_runtime.invoke_agent(
    agentId="AGENT123ABC",
    agentAliasId="TSTALIASID",
    sessionId=session_id,  # SAME session ID
    inputText="Can you initiate a return for that order?"
)
```

```
KEY CONCEPTS:
  - agentId: identifies the agent
  - agentAliasId: identifies which VERSION of the agent to invoke
  - sessionId: maintains conversation state across turns
    (the agent remembers previous messages within a session)
  - Response is STREAMING (event-based), not a single JSON blob
  - Use the runtime client (bedrock-agent-runtime), not bedrock-runtime
```

---

## [CONCEPT] Session Management

```
SESSIONS IN BEDROCK AGENTS:

  sessionId: Groups multiple invoke_agent calls into a CONVERSATION.
    - Same sessionId → agent remembers previous turns
    - New sessionId → fresh conversation with no history

  Session Attributes: Key-value pairs persisted across turns.
    Use for user-specific context that persists within one session.

    response = bedrock_agent_runtime.invoke_agent(
        agentId="AGENT123ABC",
        agentAliasId="TSTALIASID",
        sessionId=session_id,
        inputText="Check my orders",
        sessionState={
            "sessionAttributes": {
                "customerId": "CUST-456",
                "membershipTier": "Gold"
            }
        }
    )

  Prompt Session Attributes: Key-value pairs available in the
    agent's prompt template (but not persisted).
    Use for turn-specific context like current page or location.

SESSION LIFECYCLE:
  ┌─────────────────────────────────────────────────┐
  │ Session Created (first invoke with sessionId)    │
  │ ↓                                               │
  │ Turn 1: "What's my order status?"               │
  │ ↓                                               │
  │ Turn 2: "Start a return for it" (remembers      │
  │          "it" = the order from turn 1)           │
  │ ↓                                               │
  │ Turn 3: "Send me the return label by email"     │
  │ ↓                                               │
  │ Session expires (idle timeout, default 1 hour)  │
  │ or EndSession action                            │
  └─────────────────────────────────────────────────┘

EXAM TIP:
  "How does the agent maintain context across turns?"
  → sessionId. Same ID = same conversation.
  "How to pass user-specific data without including in every message?"
  → Session attributes.
```

---

## [CONCEPT] Agent Versioning and Aliases

```
VERSIONING WORKFLOW:

  ┌──────────────────────────────────────────────────────────┐
  │                                                          │
  │  DRAFT ──────► VERSION 1 ──────► ALIAS: "production"    │
  │   │                    │                                  │
  │   │ (editable)         │ (immutable snapshot)            │
  │   │                    │                                  │
  │   ├──────► VERSION 2 ──┤         ALIAS: "staging"        │
  │   │                    │         points to → VERSION 2   │
  │   │                    │                                  │
  │   └──────► VERSION 3   │         ALIAS: "production"     │
  │                        │         re-pointed → VERSION 3  │
  │                        │                                  │
  └──────────────────────────────────────────────────────────┘

KEY CONCEPTS:
  DRAFT:
    - The working copy. Edits go here.
    - Can be tested in the console ("Test" button).
    - NEVER invoke the draft in production (TSTALIASID is for testing only).

  VERSION:
    - Immutable snapshot of the agent at a point in time.
    - Created from the draft when you're happy with it.
    - Includes: model, instructions, action groups, KB associations.
    - Cannot be modified after creation.

  ALIAS:
    - A named pointer to a specific version.
    - Like a DNS CNAME for your agent.
    - Your application uses the ALIAS ID, not the version number.
    - To deploy a new version: re-point the alias. No code changes needed.

DEPLOYMENT PATTERN:
  1. Edit draft → test in console
  2. Create Version 3 from draft
  3. Point "staging" alias to Version 3
  4. Test in staging
  5. Point "production" alias to Version 3
  6. If issues → re-point "production" back to Version 2 (instant rollback)

EXAM TIP:
  "How to deploy agent updates without downtime?"
  → Create new version, re-point alias.
  "How to roll back a bad agent deployment?"
  → Re-point alias to previous version.
```

---

## [COMMON ERROR] Bedrock Agent Mistakes

```
ERROR 1: Using Draft Alias (TSTALIASID) in Production
  Symptom: Production app breaks when you edit the agent in the console.
  Root Cause: TSTALIASID always points to the draft. Draft changes take
              effect immediately, potentially breaking production.
  Fix: Create a version and alias. Use the alias ID in production code.
       Draft + TSTALIASID = development/testing only.

ERROR 2: Not Preparing the Agent After Changes
  Symptom: Changes to instructions or action groups don't take effect.
  Root Cause: After editing agent configuration, you must PREPARE the agent
              (console: "Prepare" button; API: prepareAgent). This compiles
              the agent's orchestration logic.
  Fix: Always prepare after edits, then create a new version for deployment.

ERROR 3: Lambda Response Format Wrong
  Symptom: Agent says "I wasn't able to get the information" even though
           Lambda runs successfully (no errors in CloudWatch).
  Root Cause: Lambda returns data but not in the required format
              (messageVersion + response + functionResponse structure).
  Fix: Use the exact response format shown in the Lambda example above.

ERROR 4: Too Many Action Groups / Functions
  Symptom: Agent picks wrong tools or gets confused between similar actions.
  Root Cause: Too many tools (>10-15) with overlapping descriptions.
  Fix: Group related functions into fewer action groups.
       Write clear, distinct descriptions for each function.
       Consider if some functions can be consolidated.
```

---

## Decision Matrix — Bedrock Agent Features

```
FEATURE                    │ PURPOSE                    │ WHEN TO USE
═══════════════════════════│════════════════════════════│═══════════════════
Agent Instructions         │ Define agent behavior      │ Always (required)
Action Group (Lambda)      │ Execute server-side actions│ API calls, DB ops
Action Group (OpenAPI)     │ Call REST APIs directly    │ External API access
Return of Control          │ Human-in-loop / client ops │ Approvals, UI ops
Knowledge Base             │ RAG from documents         │ Q&A from docs
Guardrails                 │ Content safety             │ Customer-facing apps
Session Attributes         │ Persist user context       │ User ID, tier, prefs
Versioning + Aliases       │ Safe deployments           │ Production workloads
───────────────────────────│────────────────────────────│───────────────────
```

---

## [EXAM RELEVANCE] How Bedrock Agents Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "Company needs managed agent with multiple backend integrations..."
     → Bedrock Agent with action groups (one per backend).

  2. "Agent must get human approval before executing a financial transaction..."
     → Return of control action group.

  3. "How to deploy agent changes safely in production?"
     → Create new version, point alias to it. Roll back by re-pointing alias.

  4. "Agent needs to answer from company documents AND take actions..."
     → Agent with Knowledge Base (RAG) + Action Groups (tools).

TRAP ANSWERS:
  - "Use inline Lambda" when the question asks about return of control
    → RoC is for human approval / client-side execution. Lambda runs automatically.
  - "Edit the draft and test in production" → NEVER use draft in production.
  - "Create a new agent for each version" → Use versioning, not new agents.
  - "Store conversation history in DynamoDB yourself" → Agents manage sessions
    via sessionId automatically.
```

---

## Practice Questions — Bedrock Agents

### Question 3.1

```
A financial services company builds a Bedrock Agent for their customer
portal. The agent can:
- Look up account balances (read-only)
- Transfer funds between accounts (requires approval)

How should the action groups be configured?

A) Two Lambda-backed action groups: one for balance lookups, one for transfers
B) One Lambda-backed action group for balance lookups; one return-of-control
   action group for transfers
C) One Lambda-backed action group with both functions; use IAM to restrict transfers
D) One return-of-control action group for both functions

ANSWER: B

EXPLANATION:
  B is correct: Different functions need different execution models:
  - Balance lookup: read-only, no risk → Lambda executes immediately
  - Fund transfer: destructive action → return-of-control so the
    application can present the transfer details to the user for approval
    before executing

  A is wrong: Lambda-backed transfers execute AUTOMATICALLY without
  human approval. For financial transactions, this is unacceptable.

  C is wrong: IAM restricts WHO can call the Lambda, not whether the
  ACTION gets human approval. The agent itself has permission to invoke
  the Lambda — IAM doesn't enforce human-in-the-loop.

  D is wrong: Return-of-control for balance lookups adds unnecessary
  latency and complexity. Read-only operations don't need approval.
```

### Question 3.2

```
A team has a Bedrock Agent in production serving customers. They need to
update the agent's instructions to handle a new product line. How should
they deploy this change with MINIMAL risk?

A) Edit the draft, prepare, and test via TSTALIASID in the production environment
B) Edit the draft, prepare, create a new version, test with a staging alias,
   then re-point the production alias to the new version
C) Create a new agent with updated instructions and switch the application
   to use the new agent ID
D) Edit the production version directly and re-prepare

ANSWER: B

EXPLANATION:
  B is correct: This is the safe deployment pattern:
  1. Edit draft → 2. Prepare → 3. Create Version N
  4. Point "staging" alias to Version N → 5. Test
  6. Point "production" alias to Version N → Live
  7. If issues → re-point "production" to Version N-1 (instant rollback)

  A is wrong: TSTALIASID is for development testing, not production validation.
  It points to the draft, which can change at any time.

  C is wrong: Creating a new agent requires updating the application code
  with a new agentId. Versioning + aliases avoid code changes entirely.

  D is wrong: Production versions are IMMUTABLE. They cannot be edited
  after creation. You create a new version from the updated draft.
```

### Question 3.3

```
A Bedrock Agent has a Lambda-backed action group. When users ask about
order status, the agent responds "I wasn't able to retrieve that information"
even though CloudWatch shows the Lambda executes successfully with correct data.

What is the MOST likely cause?

A) The agent's instructions don't mention the order status capability
B) The Lambda function's response format doesn't match the required structure
C) The Lambda needs a resource-based policy to allow Bedrock Agent invocation
D) The Knowledge Base is returning conflicting information

ANSWER: B

EXPLANATION:
  B is correct: The Lambda runs successfully (CloudWatch confirms) and
  returns correct data, but the AGENT can't read it. This happens when
  the response format doesn't match the required structure:
    - Must include messageVersion: "1.0"
    - Must include response.actionGroup, response.function
    - Must include functionResponse.responseBody.TEXT.body
  If any of these are missing or wrong, the agent discards the result.

  A is wrong: If instructions didn't mention order status, the agent
  wouldn't TRY to call the action group. Since the Lambda IS being
  invoked (CloudWatch shows execution), the agent IS routing correctly.

  C is wrong: If the Lambda lacked permissions, it wouldn't execute at all.
  CloudWatch shows successful execution, so permissions are fine.

  D is wrong: Knowledge Base returning conflicting information wouldn't
  cause "unable to retrieve" — it would cause incorrect answers.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Compare managed (Bedrock Agents) vs DIY (Converse API) approaches
  □ List the 5 components of a Bedrock Agent (model, instructions,
    action groups, KBs, guardrails)
  □ Explain Lambda-backed action groups with the correct response format
  □ Explain return of control and when to use it (human approval, client-side)
  □ Invoke an agent with boto3 (agentId, agentAliasId, sessionId)
  □ Use session management (sessionId for continuity, session attributes)
  □ Describe the versioning workflow (draft → version → alias)
  □ Deploy and roll back safely using aliases
```

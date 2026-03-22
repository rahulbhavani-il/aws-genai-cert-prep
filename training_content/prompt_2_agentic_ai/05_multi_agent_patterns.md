# Section 5 — Multi-Agent Patterns

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know ensemble methods (Random Forest,
> XGBoost) where multiple models combine for better results. Multi-agent
> systems are the generative AI equivalent — multiple specialized agents
> collaborate on complex tasks.

---

## [WHY] Why Multi-Agent Systems

```
SINGLE AGENT LIMITATIONS:

  A single agent with many tools gets WORSE as you add more:
  - 5 tools:  Model picks the right tool most of the time
  - 15 tools: Model sometimes picks wrong tools. Descriptions overlap.
  - 30 tools: Model frequently confused. Slow (reads all descriptions).
  - 50+ tools: Basically unusable. Too many options, too much context.

  A single agent also struggles with:
  - Tasks requiring DIFFERENT expertise (coding + design + testing)
  - Tasks needing DIFFERENT models (cheap model for routing, expensive for analysis)
  - Tasks where SUB-TASKS can run in parallel

THE SOLUTION: MULTI-AGENT SYSTEMS
  Instead of ONE agent with 50 tools, use:
  - A SUPERVISOR agent that understands the task and routes to specialists
  - SPECIALIST agents with focused toolsets and expertise
  - Each specialist has 3-5 tools (manageable and accurate)

PRINCIPLE: Divide and conquer. Same as microservices vs monolith.
```

---

## [ANALOGY] The Department of Specialists

```
YOUR ML SPECIALTY BRIDGE:
  In SageMaker Pipelines, you chain multiple steps:
  preprocessing → training → evaluation → deployment.
  Each step is specialized. The pipeline orchestrates them.

  Multi-agent = same pattern, but agents REASON about what to do next.

THE ANALOGY:
  SINGLE AGENT = One person trying to run an entire company.
    They're the receptionist, accountant, engineer, marketer, and
    customer support. Good at some things, mediocre at everything.

  MULTI-AGENT = A company with DEPARTMENTS:
    CEO (Supervisor)
    ├── Engineering Team → writes and reviews code
    ├── Research Team   → gathers information, analyzes data
    ├── Writing Team    → creates reports, documentation
    └── QA Team         → tests and validates results

    The CEO doesn't write code. They delegate to the right department.
    Each department has their own specialized tools.
    The CEO synthesizes the results.

ON THE EXAM: When a task needs MULTIPLE DISTINCT SKILL SETS →
  multi-agent. When one agent with a few focused tools suffices → single agent.
```

---

## [CONCEPT] The Four Multi-Agent Patterns

```
PATTERN 1: SUPERVISOR (Hub-and-Spoke)
  ┌───────────────────────────────────────────────────┐
  │                                                   │
  │           ┌──────────────┐                        │
  │           │  SUPERVISOR  │                        │
  │           │  (router)    │                        │
  │           └──────┬───────┘                        │
  │           ┌──────┼───────┐                        │
  │           │      │       │                        │
  │     ┌─────▼┐  ┌──▼───┐ ┌▼──────┐                │
  │     │Agent │  │Agent │ │Agent  │                 │
  │     │  A   │  │  B   │ │  C    │                 │
  │     │(code)│  │(data)│ │(write)│                 │
  │     └──────┘  └──────┘ └───────┘                │
  │                                                   │
  └───────────────────────────────────────────────────┘

  HOW IT WORKS:
    1. User sends request to Supervisor
    2. Supervisor analyzes intent → routes to the right specialist
    3. Specialist does the work → returns result to Supervisor
    4. Supervisor may route to another specialist or respond to user

  BEST FOR:
    - Customer service (billing agent, tech support agent, returns agent)
    - Tasks where only ONE specialist is needed per request
    - When routing logic is clear (intent classification)

  IMPLEMENTATION: The "tools" of the supervisor ARE the specialist agents.


PATTERN 2: SEQUENTIAL (Pipeline)
  ┌───────────────────────────────────────────────────┐
  │                                                   │
  │  User → Agent A → Agent B → Agent C → Response   │
  │         (research)  (analyze)  (write)            │
  │                                                   │
  │  Each agent's output is the next agent's input.   │
  │                                                   │
  └───────────────────────────────────────────────────┘

  HOW IT WORKS:
    1. Agent A completes its task, produces output
    2. Output passed as input to Agent B
    3. Agent B completes, passes to Agent C
    4. Final agent produces the response

  BEST FOR:
    - Report generation (research → analyze → write → review)
    - Code workflows (generate → test → optimize → document)
    - Any task with clear, ordered stages

  IMPLEMENTATION: Chain agents where output of one feeds into next.


PATTERN 3: PARALLEL (Fan-out / Fan-in)
  ┌───────────────────────────────────────────────────┐
  │                                                   │
  │              ┌──────────┐                         │
  │         ┌───►│ Agent A  │───┐                     │
  │         │    │ (market) │   │                     │
  │         │    └──────────┘   │                     │
  │  ┌──────┴──┐                ▼  ┌──────────┐      │
  │  │Splitter │             ┌──────┤ Merger   │      │
  │  └──────┬──┘             │     │ (combine) │      │
  │         │    ┌──────────┐│     └──────────┘      │
  │         └───►│ Agent B  │┘                        │
  │              │ (finance)│                          │
  │              └──────────┘                         │
  │                                                   │
  └───────────────────────────────────────────────────┘

  HOW IT WORKS:
    1. Task is split into independent sub-tasks
    2. Multiple agents work SIMULTANEOUSLY on their sub-tasks
    3. Results are merged/synthesized into a final response

  BEST FOR:
    - Research tasks (search multiple sources concurrently)
    - Analysis tasks (analyze different aspects in parallel)
    - Time-sensitive tasks (parallelism reduces total time)

  IMPLEMENTATION: Launch agents concurrently, await all results, merge.


PATTERN 4: DEBATE (Adversarial)
  ┌───────────────────────────────────────────────────┐
  │                                                   │
  │  ┌──────────┐         ┌──────────┐               │
  │  │ Agent A  │◄───────►│ Agent B  │               │
  │  │(advocate)│  debate  │(critic)  │               │
  │  └──────────┘         └──────────┘               │
  │         │                    │                    │
  │         └────────┬───────────┘                    │
  │                  ▼                                │
  │           ┌──────────┐                            │
  │           │  JUDGE   │                            │
  │           │ (decides)│                            │
  │           └──────────┘                            │
  │                                                   │
  └───────────────────────────────────────────────────┘

  HOW IT WORKS:
    1. Agent A proposes a solution
    2. Agent B critiques the solution, proposes improvements
    3. They go back and forth for N rounds
    4. Judge agent reviews the debate, selects the best answer

  BEST FOR:
    - Code review (generator + reviewer)
    - Decision-making (pro vs con analysis)
    - Quality improvement (draft + editor)
    - Reducing hallucination (claim + fact-checker)

  IMPLEMENTATION: Loop between agents, then final judge synthesizes.
```

---

## [HANDS-ON] Supervisor Pattern — Python Implementation

```python
from strands import Agent, tool
from strands.models.bedrock import BedrockModel
import json


# --- Specialist agents (each has focused tools) ---

@tool
def check_order_status(order_id: str) -> str:
    """Check the status of a customer order.
    
    Args:
        order_id: The order ID to look up.
    
    Returns:
        Order status, tracking number, and estimated delivery.
    """
    return json.dumps({
        "order_id": order_id,
        "status": "shipped",
        "tracking": "1Z999AA10123456784",
        "eta": "2025-06-15"
    })


@tool
def process_return(order_id: str, reason: str) -> str:
    """Initiate a product return.
    
    Args:
        order_id: The order ID to return.
        reason: The reason for the return.
    
    Returns:
        Return confirmation with return label URL.
    """
    return json.dumps({
        "return_id": "RET-001",
        "status": "initiated",
        "label_url": "https://returns.example.com/label/RET-001"
    })


@tool
def check_account_balance(customer_id: str) -> str:
    """Check a customer's account balance and payment history.
    
    Args:
        customer_id: The customer ID.
    
    Returns:
        Account balance, credit, and last payment date.
    """
    return json.dumps({
        "customer_id": customer_id,
        "balance": 150.00,
        "credit": 25.00,
        "last_payment": "2025-05-20"
    })


# Create specialist agents
model = BedrockModel(model_id="us.anthropic.claude-sonnet-4-20250514")

order_agent = Agent(
    model=model,
    tools=[check_order_status, process_return],
    system_prompt="You are an order management specialist. Help with order lookups and returns."
)

billing_agent = Agent(
    model=model,
    tools=[check_account_balance],
    system_prompt="You are a billing specialist. Help with account balance and payment inquiries."
)


# --- Supervisor agent (routes to specialists) ---

@tool
def route_to_order_agent(query: str) -> str:
    """Route order-related queries (status, tracking, returns) to the order specialist.
    
    Args:
        query: The customer's question about their order.
    
    Returns:
        The order specialist's response.
    """
    response = order_agent(query)
    return str(response)


@tool
def route_to_billing_agent(query: str) -> str:
    """Route billing queries (balance, payments, credits) to the billing specialist.
    
    Args:
        query: The customer's question about billing.
    
    Returns:
        The billing specialist's response.
    """
    response = billing_agent(query)
    return str(response)


supervisor = Agent(
    model=model,
    tools=[route_to_order_agent, route_to_billing_agent],
    system_prompt=(
        "You are a customer service supervisor. Analyze the customer's "
        "request and route to the appropriate specialist:\n"
        "- Order questions (status, tracking, returns) → order agent\n"
        "- Billing questions (balance, payments) → billing agent\n"
        "Synthesize the specialist's response into a helpful answer."
    )
)


# --- Run ---
response = supervisor("What's the status of my order ORD-12345?")
print(response)

# Trace:
#   Supervisor THINKS: "This is an order status question"
#   Supervisor ACTS: route_to_order_agent("What's the status of order ORD-12345?")
#     → Order Agent THINKS: "Need to check order status"
#     → Order Agent ACTS: check_order_status("ORD-12345")
#     → Order Agent RESPONDS with status details
#   Supervisor RESPONDS to user with formatted answer
```

---

## [CONCEPT] Amazon Bedrock Multi-Agent Collaboration

```
AWS MANAGED MULTI-AGENT:
  Bedrock provides a managed multi-agent collaboration feature.

  SUPERVISOR MODE:
    ┌─────────────────────────────────────────────────────────┐
    │                                                         │
    │  ┌──────────────────────────────┐                       │
    │  │   SUPERVISOR AGENT           │                       │
    │  │   (Bedrock Agent, routing)   │                       │
    │  └──────────┬───────────────────┘                       │
    │             │                                           │
    │       ┌─────┴──────┬───────────┐                       │
    │       │            │           │                        │
    │  ┌────▼────┐ ┌─────▼───┐ ┌────▼────┐                  │
    │  │Sub-Agent│ │Sub-Agent│ │Sub-Agent│                   │
    │  │(orders) │ │(billing)│ │(support)│                   │
    │  └─────────┘ └─────────┘ └─────────┘                  │
    │                                                         │
    │  Each sub-agent is a full Bedrock Agent with its       │
    │  own action groups, KBs, and guardrails.               │
    │                                                         │
    └─────────────────────────────────────────────────────────┘

  SUPERVISOR-WITH-ROUTING MODE:
    - Supervisor classifies the intent FIRST
    - Routes to the right sub-agent based on classification
    - Faster because it avoids testing each sub-agent sequentially

  KEY FEATURES:
    - Sub-agents are regular Bedrock Agents (existing agents can be reused)
    - Supervisor handles routing and result synthesis
    - Each sub-agent has its own session, action groups, and guardrails
    - Built-in tracing shows which sub-agent was invoked and why
```

---

## [COMMON ERROR] Multi-Agent Anti-Patterns

```
ERROR 1: Over-Engineering with Multi-Agent
  Symptom: Built supervisor + 3 specialist agents for a task that only
           needs one agent with 4 tools.
  Root Cause: Multi-agent for the sake of multi-agent. Adding architectural
              complexity (routing, agent coordination, latency) when one
              agent could handle the task fine.
  Fix: Start with a SINGLE agent. Only go multi-agent when:
    - Single agent has >15 tools and accuracy degrades
    - Task requires genuinely different expertise areas
    - Sub-tasks can benefit from parallelism

ERROR 2: Vague Supervisor Instructions
  Symptom: Supervisor routes to wrong specialist or always routes to
           the same one.
  Root Cause: Supervisor's system prompt doesn't clearly define routing
              criteria. "Route to the right agent" is too vague.
  Fix: Write explicit routing rules:
    "Route to order_agent when: order status, tracking, shipment, return
     Route to billing_agent when: balance, payment, invoice, credit
     Route to support_agent when: technical issue, bug report, feature request"

ERROR 3: No Fallback for Unrouted Requests
  Symptom: User asks something no specialist handles. Supervisor hallucinates.
  Root Cause: No catch-all route for requests outside specialist scope.
  Fix: Add a fallback: "If the request doesn't match any specialist,
       respond directly with 'I can help with orders, billing, and
       technical support. Could you rephrase your question?'"
```

---

## Decision Matrix — Multi-Agent Pattern Selection

```
PATTERN       │ USE WHEN                           │ EXAMPLE
══════════════│════════════════════════════════════│═══════════════════════
Supervisor    │ Different request types need       │ Customer service:
              │ different specialists.             │ orders/billing/support
              │ Only ONE specialist per request.   │
──────────────│────────────────────────────────────│───────────────────────
Sequential    │ Task has clear, ordered stages.    │ Report: research →
              │ Each stage must complete before    │ analyze → write →
              │ the next can begin.                │ review
──────────────│────────────────────────────────────│───────────────────────
Parallel      │ Task has independent sub-tasks.    │ Compare 3 products:
              │ Sub-tasks don't depend on each     │ Agent A → Product 1
              │ other. Speed matters.              │ Agent B → Product 2
              │                                    │ Agent C → Product 3
──────────────│────────────────────────────────────│───────────────────────
Debate        │ Need high-quality output.          │ Code: generate →
              │ Verification/critique improves     │ review → revise →
              │ results. Reduce hallucination.     │ accept
──────────────│────────────────────────────────────│───────────────────────
Single Agent  │ Task needs <10 tools and one       │ Weather lookup,
              │ area of expertise. Don't over-     │ order status, FAQ
              │ engineer.                          │
```

---

## [EXAM RELEVANCE] How Multi-Agent Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "Application needs different specialists for different request types..."
     → Supervisor pattern / Bedrock Multi-Agent Collaboration

  2. "Task has multiple independent research sub-tasks..."
     → Parallel pattern

  3. "Pipeline: research → analyze → write → review..."
     → Sequential pattern

  4. "Need to improve output quality with review/critique cycles..."
     → Debate pattern

  5. "Single agent with 5 tools handling one domain..."
     → Don't use multi-agent. Single agent is fine.

TRAP ANSWERS:
  - "Use multi-agent" for a task one agent handles fine
    → Multi-agent adds latency, cost, and complexity. Only when needed.
  - "Supervisor agent needs all tools from all specialists"
    → NO. Supervisor has routing tools (call specialist agents).
    Specialists have the domain tools. This is the whole point.
  - "Parallel agents share state automatically"
    → They don't. Each agent runs independently. You must merge results.
```

---

## Practice Questions — Multi-Agent Patterns

### Question 5.1

```
A consulting firm wants to automate report generation. The process:
1. Research agent gathers market data from multiple sources
2. Analysis agent processes the data and identifies trends
3. Writing agent creates the formatted report
4. Review agent checks for accuracy and suggests improvements

Each step REQUIRES the output from the previous step.

Which multi-agent pattern is MOST appropriate?

A) Supervisor pattern — supervisor routes each step to a specialist
B) Sequential pattern — chain agents where each output feeds the next
C) Parallel pattern — run all four agents simultaneously
D) Debate pattern — agents argue about the best report

ANSWER: B

EXPLANATION:
  B is correct: This is a textbook sequential pipeline. Each step
  depends on the previous step's output:
  Research (data) → Analysis (trends) → Writing (report) → Review (final)
  Strong ordering dependency. Sequential is the exact fit.

  A is wrong: Supervisor pattern routes to ONE specialist per request.
  Here, ALL four agents must work IN ORDER on the same task.

  C is wrong: Parallel requires INDEPENDENT sub-tasks. These steps are
  DEPENDENT — analysis can't start until research is done.

  D is wrong: Debate involves back-and-forth critique between agents.
  This is a pipeline, not an argument.
```

### Question 5.2

```
A company's customer service system handles three types of requests:
- Order inquiries (status, tracking, delivery)
- Technical support (troubleshooting, bug reports)
- Billing questions (invoices, payments, refunds)

Each type requires access to different backend systems and databases.
Request volume is high, and most requests fall clearly into one category.

Which architecture MINIMIZES latency while correctly routing requests?

A) Single agent with all tools for orders, support, and billing
B) Supervisor agent with routing to three specialist sub-agents
C) Three separate agents exposed as different endpoints
D) Sequential pipeline: classify → route → specialist → respond

ANSWER: B

EXPLANATION:
  B is correct: Supervisor pattern with routing is ideal:
  - Supervisor classifies intent (fast, one LLM call)
  - Routes to the right specialist (focused tools, fewer errors)
  - Specialist handles the request with its specific toolset
  Bedrock Multi-Agent Collaboration in supervisor-with-routing mode
  is designed for exactly this pattern.

  A is wrong: Single agent with ALL tools for three domains means 15+
  tools. Tool confusion increases, accuracy drops. The question says
  request volume is high — wrong tool calls at scale waste resources.

  C is wrong: Three separate endpoints requires the APPLICATION to do
  the routing. The supervisor agent handles routing with AI understanding
  of intent, which is more accurate than keyword-based application routing.

  D is wrong: Sequential pipeline (classify → route → specialist → respond)
  is essentially what the supervisor does, but with extra overhead of
  separate classify and route stages. Supervisor combines these.
```

### Question 5.3

```
A research team wants an AI system that produces high-quality analysis
reports. They've found that a single agent sometimes includes incorrect
statistics or unsupported claims. They want to REDUCE errors in the output.

Which multi-agent pattern BEST addresses this quality concern?

A) Supervisor pattern — route analysis to a specialist
B) Sequential pattern — research → analyze → write
C) Parallel pattern — multiple agents analyze independently, merge
D) Debate pattern — generator agent produces report, critic agent reviews,
   iterate until quality threshold met

ANSWER: D

EXPLANATION:
  D is correct: Debate/adversarial pattern directly targets output quality:
  - Generator produces the analysis
  - Critic reviews for errors, unsupported claims, incorrect statistics
  - Generator revises based on critique
  - Iterate until quality threshold met
  This is analogous to peer review in academia — critique improves quality.

  A is wrong: Supervisor pattern routes to specialists but doesn't add
  a quality improvement loop. A specialist can still make errors.

  B is wrong: Sequential pipeline produces a single output without
  review. No critique or revision step.

  C is wrong: Parallel agents doing the SAME analysis independently
  could help (consensus), but debate with explicit critique is more
  targeted at finding and fixing specific errors.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain WHY multi-agent systems exist (single agent limitations)
  □ Describe 4 patterns: supervisor, sequential, parallel, debate
  □ Choose the right pattern for a given scenario
  □ Implement a supervisor pattern with Strands SDK
  □ Describe Bedrock Multi-Agent Collaboration
  □ Avoid multi-agent anti-patterns (over-engineering, vague routing)
  □ Explain when NOT to use multi-agent (single agent with <10 tools)
```

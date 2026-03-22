# Section 4 — Strands Agents SDK

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You wrote SageMaker inference scripts with
> model_fn() and predict_fn(). Strands gives you similar "just write Python"
> simplicity — define an Agent class, decorate functions as tools, and run.

---

## [WHY] Why Strands SDK

```
YOU NOW KNOW TWO APPROACHES:
  1. Converse API + manual loop (Section 2): Full control, you build everything
  2. Bedrock Agents managed service (Section 3): AWS manages everything

WHAT'S MISSING?
  A middle ground:
  - More structure than raw Converse API (don't build the loop yourself)
  - More flexibility than Bedrock Agents (run anywhere, not just AWS managed)
  - Open-source (no vendor lock-in)
  - Pythonic developer experience (decorators, not AWS console clicks)
  - Works with Bedrock models but also other providers

STRANDS AGENTS SDK (aws-strands-agents):
  An open-source Python SDK from AWS for building agents.

  POSITIONING:
  ┌─────────────────────────────────────────────────────────┐
  │                                                         │
  │  Raw Converse API    Strands SDK       Bedrock Agents   │
  │  ──────────────      ──────────        ──────────────   │
  │  Most flexible       Sweet spot        Most managed     │
  │  Most code           Less code         Least code       │
  │  No framework        Open-source       AWS service      │
  │  Build everything    Framework gives   AWS gives you    │
  │  yourself            you the loop      the loop + infra │
  │                                                         │
  │  ◄─── More control          More managed ───►           │
  │                                                         │
  └─────────────────────────────────────────────────────────┘
```

---

## [CONCEPT] Strands SDK Core Components

```
THREE BUILDING BLOCKS:

  1. AGENT CLASS:    The orchestrator. Manages the ReAct loop.
  2. @tool DECORATOR: Turns any Python function into an agent tool.
  3. MODEL PROVIDER:  Which LLM to use (Bedrock, etc.).

  ┌─────────────────────────────────────────────────────────┐
  │                  STRANDS AGENT                           │
  │                                                         │
  │  Agent(                                                 │
  │    model = BedrockModel("us.anthropic.claude-sonnet-4-20250514"),  │
  │    tools = [get_weather, lookup_order],                 │
  │    system_prompt = "You are a helpful assistant..."     │
  │  )                                                      │
  │                                                         │
  │  The Agent class handles:                               │
  │    ✓ The ReAct loop (think → act → observe → repeat)   │
  │    ✓ Tool calling and result handling                   │
  │    ✓ Conversation history management                    │
  │    ✓ Streaming responses                                │
  │    ✓ Error handling and retries                         │
  │                                                         │
  └─────────────────────────────────────────────────────────┘

YOU WRITE:
  - Tool functions (decorated with @tool)
  - System prompt
  - Model choice

STRANDS HANDLES:
  - The loop
  - Tool routing
  - Message formatting
  - stop_reason checking
  - toolUseId matching
```

---

## [ANALOGY] The Python Decorator Analogy

```
YOUR ML SPECIALTY BRIDGE:
  In SageMaker, you write model_fn(), input_fn(), predict_fn(), output_fn().
  SageMaker's serving container knows to call these functions in order.
  You write the logic; the framework handles the orchestration.

  Strands is the SAME pattern for agents:
  You write tool functions. Strands handles calling them in the right order.

THE ANALOGY:
  Think of @tool like Flask's @app.route():

  FLASK (web framework):
    @app.route("/weather")
    def get_weather():
        return {"temp": 55}
    # Flask handles HTTP routing. You write the logic.

  STRANDS (agent framework):
    @tool
    def get_weather(city: str) -> str:
        return json.dumps({"temp": 55})
    # Strands handles tool routing. You write the logic.

  In both cases, the DECORATOR registers your function with the
  framework. The framework decides WHEN to call it.
  With Flask: when an HTTP request matches the route.
  With Strands: when the LLM decides to use that tool.
```

---

## [HANDS-ON] Building an Agent with Strands

```python
# pip install strands-agents strands-agents-bedrock

from strands import Agent, tool
from strands.models.bedrock import BedrockModel
import json


# --- Define tools with @tool decorator ---
@tool
def get_weather(city: str) -> str:
    """Get current weather for a city.
    
    Args:
        city: The city name to get weather for.
    
    Returns:
        JSON string with temperature, conditions, and precipitation chance.
    """
    # In production, call a real weather API
    weather_data = {
        "city": city,
        "temperature": 55,
        "condition": "rain",
        "precipitation_chance": 80
    }
    return json.dumps(weather_data)


@tool
def lookup_order(order_id: str) -> str:
    """Look up an order by its ID.
    
    Args:
        order_id: The order identifier (e.g., ORD-12345).
    
    Returns:
        JSON string with order status, items, and delivery estimate.
    """
    # In production, query your order database
    order_data = {
        "order_id": order_id,
        "status": "shipped",
        "tracking": "1Z999AA10123456784",
        "estimated_delivery": "2025-06-15"
    }
    return json.dumps(order_data)


# --- Create the agent ---
model = BedrockModel(
    model_id="us.anthropic.claude-sonnet-4-20250514",
    region_name="us-east-1"
)

agent = Agent(
    model=model,
    tools=[get_weather, lookup_order],
    system_prompt=(
        "You are a helpful customer service assistant. "
        "Use tools to look up real-time information. "
        "Always verify order IDs before providing status."
    )
)

# --- Run the agent ---
response = agent("What's the weather in Seattle?")
print(response)
# Agent automatically:
# 1. Sends message to model
# 2. Model requests get_weather tool
# 3. Strands executes get_weather("Seattle")
# 4. Sends result back to model
# 5. Model produces final response
# Output: "Seattle is currently 55°F with rain and 80% precipitation chance."

# Multi-turn conversation (agent maintains history)
response2 = agent("Now check order ORD-12345")
print(response2)
# Agent remembers the conversation context
```

```
KEY OBSERVATIONS:
  - @tool turns get_weather into a tool the agent can use
  - Docstring becomes the tool description (model reads this!)
  - Type hints become the input schema (city: str → {"type": "string"})
  - Agent() handles the entire ReAct loop
  - agent("message") runs the full loop and returns the final response
  - No manual stop_reason checking, no toolUseId matching, no while loop
```

---

## [HANDS-ON] Custom Tools — More Complex Example

```python
from strands import Agent, tool
from strands.models.bedrock import BedrockModel
import json


@tool
def lookup_customer(customer_id: str) -> str:
    """Look up customer details by ID.
    
    Args:
        customer_id: The customer identifier.
    
    Returns:
        Customer name, email, membership tier, and account status.
    """
    # Would query customer database in production
    return json.dumps({
        "customer_id": customer_id,
        "name": "Alice Johnson",
        "email": "alice@example.com",
        "tier": "Gold",
        "account_status": "active"
    })


@tool
def calculate_discount(
    base_price: float,
    tier: str,
    is_promotion: bool
) -> str:
    """Calculate the discount for a customer based on their tier.
    
    Args:
        base_price: The original price of the item.
        tier: Customer membership tier (Bronze, Silver, Gold, Platinum).
        is_promotion: Whether a promotional discount is active.
    
    Returns:
        Final price and discount percentage applied.
    """
    tier_discounts = {
        "Bronze": 0.05,
        "Silver": 0.10,
        "Gold": 0.15,
        "Platinum": 0.20
    }
    discount = tier_discounts.get(tier, 0)
    if is_promotion:
        discount += 0.05  # Extra 5% during promotions

    final_price = base_price * (1 - discount)
    return json.dumps({
        "base_price": base_price,
        "discount_percent": discount * 100,
        "final_price": round(final_price, 2)
    })


# Agent with multiple tools
model = BedrockModel(model_id="us.anthropic.claude-sonnet-4-20250514")

agent = Agent(
    model=model,
    tools=[lookup_customer, calculate_discount],
    system_prompt=(
        "You are a pricing assistant. When asked about prices, "
        "first look up the customer to determine their tier, "
        "then calculate the discount based on tier and current promotions."
    )
)

# Multi-step reasoning: agent will call lookup_customer THEN calculate_discount
response = agent(
    "What price would customer CUST-456 pay for a $200 item? "
    "There's a summer promotion active."
)
print(response)

# Agent trace:
#   Think: "I need to look up the customer's tier first"
#   Act: lookup_customer(customer_id="CUST-456")
#   Observe: {"tier": "Gold", ...}
#   Think: "Customer is Gold tier, with promotion. Calculate discount."
#   Act: calculate_discount(base_price=200, tier="Gold", is_promotion=True)
#   Observe: {"discount_percent": 20, "final_price": 160.00}
#   Respond: "Customer CUST-456 (Gold tier) would pay $160.00 for the $200 item.
#            That's a 20% discount (15% Gold + 5% summer promotion)."
```

---

## [CONCEPT] Strands vs Bedrock Agents — Decision Framework

```
CHOOSE STRANDS SDK WHEN:
  ✓ You want open-source / avoid vendor lock-in
  ✓ You need to run locally for development/testing
  ✓ You want Pythonic developer experience (@tool decorators)
  ✓ You want to customize the agent loop behavior
  ✓ You want to use non-Bedrock models (extensible model providers)
  ✓ Rapid prototyping — get an agent running in <20 lines of code
  ✓ You need agents embedded in existing Python applications

CHOOSE BEDROCK AGENTS WHEN:
  ✓ You need managed infrastructure (no servers to run)
  ✓ You need built-in session management across API calls
  ✓ You need versioning and aliases for production deployment
  ✓ You need native Knowledge Base integration
  ✓ You need Guardrails enforcement
  ✓ You need CloudWatch/CloudTrail monitoring and logging
  ✓ You want to build agents in the AWS Console (no code)
  ✓ Team prefers OpenAPI specs over Python code for tool definitions

DECISION MATRIX:
  ┌────────────────────────┬──────────────┬───────────────────┐
  │ Factor                 │ Strands SDK  │ Bedrock Agents    │
  ├────────────────────────┼──────────────┼───────────────────┤
  │ Tool definition        │ @tool + code │ Lambda/OpenAPI/RoC│
  │ Orchestration          │ SDK (local)  │ AWS managed       │
  │ Session management     │ In-memory    │ AWS managed       │
  │ Deployment             │ Your infra   │ AWS managed       │
  │ Model providers        │ Multiple     │ Bedrock only      │
  │ Knowledge Bases        │ Manual       │ Native            │
  │ Guardrails             │ Manual       │ Native            │
  │ Versioning             │ Git/custom   │ Built-in          │
  │ Local development      │ Easy         │ Requires AWS      │
  │ Learning curve         │ Low (Python) │ Medium (AWS)      │
  │ Production readiness   │ You manage   │ AWS manages       │
  └────────────────────────┴──────────────┴───────────────────┘

EXAM PATTERN:
  "Open-source SDK for building agents on AWS" → Strands Agents SDK
  "Managed agent service with built-in versioning" → Bedrock Agents
  "Developer wants to build agent quickly with Python decorators" → Strands
  "Production agent needing session management and guardrails" → Bedrock Agents
```

---

## [COMMON ERROR] Strands SDK Mistakes

```
ERROR 1: Missing or Vague Docstrings on @tool Functions
  Symptom: Model doesn't call the right tool or ignores tools entirely.
  Root Cause: @tool uses the docstring as the tool description sent to
              the model. No docstring = no description = model can't
              decide when to use the tool.
  Fix: Write clear, detailed docstrings. Include WHAT the tool does,
       WHEN to use it, and WHAT it returns.

ERROR 2: Wrong Return Type from @tool
  Symptom: TypeError or model receives garbled tool output.
  Root Cause: Tool functions should return strings.
  Fix: Return json.dumps(result) for structured data, or plain strings.
       Don't return dicts, lists, or other Python objects directly.

ERROR 3: Confusing Strands with Bedrock Agents on the Exam
  Symptom: Picking "Strands" when the question asks about managed services
           with versioning, or picking "Bedrock Agents" when the question
           asks about open-source Python frameworks.
  Fix: Remember the key differentiators:
    - Strands = open-source, Python SDK, @tool decorator, local execution
    - Bedrock Agents = managed service, Lambda/OpenAPI, versioning, aliases
```

---

## [EXAM RELEVANCE] How Strands SDK Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "Developer wants to build an agent using an open-source Python SDK..."
     → Strands Agents SDK

  2. "Which approach lets a developer define tools using Python decorators?"
     → Strands SDK with @tool decorator

  3. "Team needs to choose between open-source agent framework and managed..."
     → Strands for flexibility/open-source, Bedrock Agents for managed

TRAP ANSWERS:
  - "Strands SDK provides built-in session management across API calls"
    → That's Bedrock Agents. Strands manages sessions in-memory.
  - "Strands SDK includes native Guardrails integration"
    → That's Bedrock Agents. You'd add guardrails manually with Strands.
  - "Bedrock Agents supports @tool decorators"
    → That's Strands. Bedrock Agents uses Lambda/OpenAPI.

NOTE: Strands Agents SDK is relatively new. Exam questions may focus on
the high-level differentiation (open-source vs managed) rather than deep
SDK API details. Know WHEN to choose it, not every API method.
```

---

## Practice Questions — Strands Agents SDK

### Question 4.1

```
A startup is building an AI-powered customer support agent. They want to:
- Iterate quickly during development
- Run agents locally for testing
- Use Python decorators to define tools
- Eventually deploy to production on AWS

Which approach is MOST appropriate for their development phase?

A) Bedrock Agents with Lambda-backed action groups
B) Strands Agents SDK with BedrockModel
C) Raw Converse API with a custom agent loop
D) Amazon Lex with Lambda fulfillment

ANSWER: B

EXPLANATION:
  B is correct: Strands SDK matches every requirement:
  - Quick iteration: Agent in <20 lines of Python
  - Local testing: Runs on developer's machine
  - Python decorators: @tool for tool definitions
  - AWS deployment: Uses BedrockModel for Bedrock FM access

  A is wrong: Bedrock Agents requires AWS Console or API setup for
  every change. Lambda-backed action groups need deployment. Not ideal
  for rapid iteration during development.

  C is wrong: Raw Converse API works but requires building the entire
  agent loop, tool routing, and history management from scratch. More
  code, slower iteration than using a framework.

  D is wrong: Amazon Lex is a conversational AI service for chatbots,
  not a general-purpose agent framework. It's designed for slot-filling
  dialogs, not multi-step reasoning with arbitrary tools.
```

### Question 4.2

```
A developer has this Strands agent code, but the model never uses the
calculate tool:

  @tool
  def calculate(expression):
      return str(eval(expression))

  agent = Agent(model=model, tools=[calculate])
  agent("What is 15% of 200?")

What is the MOST likely cause?

A) The model can't do math and needs a more capable model
B) The tool function lacks a docstring describing when to use it
C) The @tool decorator doesn't support math operations
D) The agent needs system_prompt to enable tool use

ANSWER: B

EXPLANATION:
  B is correct: The @tool decorator uses the function's docstring as the
  tool description sent to the model. Without a docstring, the model
  receives no description and doesn't know when to use the tool.
  Fix: Add a docstring like "Calculate a mathematical expression. Use
  when the user asks for math calculations."

  A is wrong: Claude can do basic math. But the issue isn't capability —
  the model doesn't even know the tool exists (no description).

  C is wrong: @tool supports any Python function. Math operations work fine.

  D is wrong: system_prompt is optional. The model automatically considers
  tools when they're provided with good descriptions.
```

### Question 4.3

```
A company is choosing between Strands Agents SDK and Amazon Bedrock Agents
for their production customer service application. The application needs:
- Session management across multiple user interactions
- Content safety guardrails
- Version-controlled deployments with rollback capability
- CloudWatch monitoring

Which approach should they choose?

A) Strands Agents SDK — it provides all these features as an open-source SDK
B) Amazon Bedrock Agents — it provides all these as managed service features
C) Strands Agents SDK for the agent logic, Bedrock Agents for deployment
D) Either approach — both provide identical production features

ANSWER: B

EXPLANATION:
  B is correct: Every listed requirement is a managed feature of Bedrock Agents:
  - Session management: Built-in via sessionId
  - Guardrails: Native integration
  - Version-controlled deployments: Draft → Version → Alias workflow
  - CloudWatch monitoring: Built-in integration

  A is wrong: Strands SDK does NOT provide managed session persistence,
  built-in guardrails, or native CloudWatch integration. You'd have to
  build all of these yourself.

  C is wrong: You don't "deploy Strands on Bedrock Agents." They're
  separate approaches. You choose one or the other.

  D is wrong: They differ significantly. Bedrock Agents provides managed
  production features. Strands is a development framework — production
  infra is your responsibility.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain what Strands Agents SDK is (open-source Python agent framework)
  □ Create an agent with Agent(), @tool, and BedrockModel
  □ Write tool functions with proper docstrings and type hints
  □ Explain how @tool converts docstrings → tool descriptions
  □ Build a multi-tool agent that reasons across tools
  □ Choose between Strands SDK and Bedrock Agents for a given scenario
  □ Identify 3 common Strands mistakes (no docstring, wrong return type,
    confusing with Bedrock Agents)
```

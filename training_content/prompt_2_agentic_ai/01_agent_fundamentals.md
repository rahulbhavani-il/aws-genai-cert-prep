# Section 1 — Agent Fundamentals

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know ML inference pipelines (input → model → output).
> Now learn what happens when the model gets to DECIDE what to do next and TAKE ACTIONS.

---

## [WHY] Why Agents Exist

```
THE LIMITATION OF PLAIN LLMs:

  A plain LLM is a TEXT PROCESSOR. Text in, text out. That's ALL it can do.

  "What's the weather in Seattle?"    → "I don't have real-time data."
  "Book me a flight to London"        → "I can't take actions."
  "Query our customer database"       → "I can't access external systems."
  "What's AAPL stock price right now?" → "I'd guess around $180?" (HALLUCINATION)

  THREE FUNDAMENTAL LIMITATIONS:
    1. NO LIVE DATA:    Models have a training cutoff. Static knowledge only.
    2. NO ACTIONS:      Models generate text. They can't execute code, call APIs, or modify state.
    3. NO MEMORY:       Each API call is stateless. No persistent context across calls.

THE SOLUTION:
  Give the LLM ACCESS TO TOOLS and let it DECIDE when to use them.
  This transforms a text processor into an AGENT that can:
    - Look up live data (APIs, databases, search)
    - Take actions (send emails, create tickets, process orders)
    - Reason through multi-step problems (break down, execute, synthesize)
```

---

## [CONCEPT] What an Agent IS

```
AGENT = LLM + TOOLS + REASONING LOOP + MEMORY

  ┌─────────────────────────────────────────────────────────┐
  │                      AI AGENT                            │
  │                                                         │
  │  ┌──────────┐   ┌──────────┐   ┌──────────────────┐    │
  │  │   LLM    │   │  TOOLS   │   │   REASONING      │    │
  │  │  (brain) │   │  (hands) │   │   LOOP           │    │
  │  │          │   │          │   │   (coordination)  │    │
  │  │ Decides  │   │ Execute  │   │   Think → Act     │    │
  │  │ WHAT to  │   │ actions  │   │   → Observe       │    │
  │  │ do next  │   │ in the   │   │   → Repeat        │    │
  │  │          │   │ world    │   │                    │    │
  │  └──────────┘   └──────────┘   └──────────────────┘    │
  │                                                         │
  │  + MEMORY (conversation history, session state)         │
  └─────────────────────────────────────────────────────────┘

KEY INSIGHT: The LLM doesn't "run" the tools itself.
  It outputs STRUCTURED INSTRUCTIONS ("call weather_tool with city=Seattle").
  Your APPLICATION executes the tool and feeds the result back.
  The LLM reads the result and decides what to do next.
```

---

## [ANALOGY] The Intern with a Phone Book

```
YOUR ML SPECIALTY BRIDGE:
  In SageMaker, you build INFERENCE PIPELINES: input → preprocessing →
  model → postprocessing → output. Fixed steps. Predetermined flow.

  An AGENT is different: the MODEL decides the flow at runtime.

THE ANALOGY:
  PLAIN LLM = A brilliant person locked in a room with no phone, no computer.
    Ask them anything, they answer from memory.
    "What's the stock price?" → They guess. Maybe right, maybe wrong.
    "Send an email to John" → They can write the text, but can't send it.

  AGENT = That same person, now given a desk with:
    - A phone (API calls)
    - A computer (code execution)
    - A filing cabinet (knowledge base)
    - A calculator (computation)
    - A notepad (memory)

  They CHOOSE which tool to use based on the question:
    "What's the stock price?" → Picks up phone, calls broker, reports REAL price.
    "Send an email to John" → Writes email, uses computer to send it.
    "Calculate our Q4 revenue" → Opens filing cabinet, pulls numbers, uses calculator.

  THE BRAIN (LLM) IS THE SAME. The TOOLS make the difference.
```

---

## [CONCEPT] The ReAct Pattern — Think → Act → Observe → Repeat

```
ReAct = Reasoning + Acting (the foundational agent pattern)

The model ALTERNATES between:
  1. THINK (Reason):  Analyze the situation. Plan the next step.
  2. ACT:             Choose and call a tool with specific inputs.
  3. OBSERVE:         Read the tool's output/result.
  4. REPEAT:          Based on the observation, think again. More tools? Or answer?

EXAMPLE TRACE:

  USER: "What's the weather in Seattle and should I bring an umbrella?"

  ┌─────────────────────────────────────────────────────────┐
  │ ITERATION 1                                              │
  │                                                         │
  │ THINK: "I need the current weather in Seattle.          │
  │         I'll use the weather tool."                     │
  │                                                         │
  │ ACT:   get_weather(city="Seattle")                      │
  │                                                         │
  │ OBSERVE: {"temp": 55, "condition": "rain",              │
  │           "precipitation_chance": 80}                    │
  └─────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────┐
  │ ITERATION 2                                              │
  │                                                         │
  │ THINK: "I have the weather data. 80% chance of rain.   │
  │         I can now answer the umbrella question.         │
  │         No more tools needed."                          │
  │                                                         │
  │ RESPOND: "Seattle is 55°F with rain (80% chance).      │
  │           Definitely bring an umbrella!"                │
  └─────────────────────────────────────────────────────────┘

MULTI-TOOL EXAMPLE:

  USER: "Compare our last two quarterly revenues"

  THINK → ACT: get_revenue(quarter="Q3-2025")
  OBSERVE: {"revenue": 4200000}

  THINK → ACT: get_revenue(quarter="Q2-2025")
  OBSERVE: {"revenue": 3800000}

  THINK → ACT: calculate(expression="(4200000-3800000)/3800000*100")
  OBSERVE: {"result": 10.53}

  RESPOND: "Q3-2025 revenue was $4.2M, up 10.5% from Q2's $3.8M."

KEY PROPERTIES:
  - The model DECIDES which tools to call and in what order.
  - The model DECIDES when it has enough information to answer.
  - The model can call ZERO tools (if it can answer from knowledge).
  - The model can call MULTIPLE tools in one iteration (parallel tool use).
  - The flow is DYNAMIC — different questions produce different tool call patterns.
```

---

## [CONCEPT] Agent vs Chatbot vs RAG — The Capability Spectrum

```
CAPABILITY SPECTRUM (from simplest to most capable):

LEVEL 0: PLAIN LLM CALL
  Input → Model → Output
  No tools, no retrieval, no loop.
  Example: "Translate this to French"
  Converse API with messages only.

LEVEL 1: RAG (RETRIEVAL-AUGMENTED GENERATION)
  Input → Retrieve chunks → Augment prompt → Model → Output
  Retrieval tool, but the pipeline is FIXED (always retrieve → generate).
  Example: "What is our PTO policy?" (answers from KB)
  Bedrock Knowledge Base or manual RAG pipeline.

LEVEL 2: CHATBOT WITH TOOLS
  Input → Model decides to use 0-N tools → Model → Output
  Model can use tools, but typically ONE turn (no loop).
  Example: "What's the weather?" → calls weather tool → responds.
  Converse API with toolConfig.

LEVEL 3: SINGLE AGENT
  Input → [ReAct loop: think → act → observe → repeat] → Output
  Multi-step reasoning. Dynamic tool selection. Iterative problem solving.
  Example: "Debug why our API is slow" → checks logs → checks metrics →
           queries DB → identifies issue → suggests fix.
  Bedrock Agents or Converse API with agent loop code.

LEVEL 4: MULTI-AGENT SYSTEM
  Input → Supervisor agent → delegates to specialist agents → synthesize → Output
  Multiple agents with different tools/expertise coordinating on complex tasks.
  Example: "Write a market analysis" → Research Agent + Data Agent +
           Analysis Agent + Writing Agent.
  Multi-Agent Collaboration or orchestrated Bedrock Agents.

DECISION FRAMEWORK:
  "Can the model answer from its training data alone?"
    YES → Level 0 (plain LLM)
  "Does it need to look up specific documents?"
    YES → Level 1 (RAG)
  "Does it need to call one external tool?"
    YES → Level 2 (chatbot with tools)
  "Does it need multi-step reasoning with multiple tools?"
    YES → Level 3 (single agent)
  "Does it need multiple different expertise areas?"
    YES → Level 4 (multi-agent)
```

---

## [COMMON ERROR] Agent Anti-Patterns

```
ERROR 1: Treating an Agent as a Chatbot (No Tool Definitions)
  Symptom: User asks "check my order status" → model says "I can't access
           your order system" instead of calling the order lookup tool.
  Root Cause: No tools defined. Model has no way to take actions.
  Fix: Define tools with clear descriptions. Model can only use tools you provide.

ERROR 2: Using an Agent When RAG Suffices
  Symptom: Built a full agent with ReAct loop for a simple Q&A system.
           Latency is 5-10 seconds per response. Users complain about speed.
  Root Cause: Over-engineering. The task only needs document retrieval.
  Fix: Use Level 1 (RAG/Knowledge Base). Faster, simpler, cheaper.
       Reference the capability spectrum — match the level to the task.

ERROR 3: Agent Without Safety Controls
  Symptom: Agent has tools that can send emails, delete records, charge cards.
           A prompt injection causes the agent to take destructive actions.
  Root Cause: No guardrails, no confirmation, no least-privilege tool access.
  Fix:
    - Apply Guardrails for content safety.
    - Use return-of-control for destructive actions (human approval).
    - Give agents ONLY the tools they need (least privilege).
    - Log all tool invocations for audit.
```

---

## Decision Matrix — When to Use What

```
SCENARIO                                 │ LEVEL       │ IMPLEMENTATION
═════════════════════════════════════════│═════════════│═══════════════════════
Translate text, summarize, classify      │ 0: Plain LLM│ Converse API
Answer questions from docs               │ 1: RAG      │ Bedrock Knowledge Base
Single tool call (weather, lookup)       │ 2: Chatbot  │ Converse + toolConfig
Multi-step task with reasoning           │ 3: Agent    │ Bedrock Agents / Strands
Complex task, multiple specialties       │ 4: Multi    │ Multi-Agent Collaboration
─────────────────────────────────────────│─────────────│───────────────────────
"How much does X cost?"                  │ 0 or 1      │ Depends if data is in KB
"Process this return for order #123"     │ 3: Agent    │ Needs lookup + action
"Analyze our competitor landscape"       │ 4: Multi    │ Research + data + writing
"Classify these 10,000 tickets"          │ 0: Plain    │ Batch inference
```

---

## [EXAM RELEVANCE] How Agent Fundamentals Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "Application needs to autonomously complete multi-step tasks..."
     → Agent (Level 3 or 4). Look for: "autonomous", "multi-step", "reasoning".

  2. "Company needs to answer questions from internal documents..."
     → RAG / Knowledge Base (Level 1). Not an agent.

  3. "System must call external APIs based on user requests..."
     → Tool use (Level 2 or 3). If multi-step → agent; if single-step → chatbot.

  4. "Choose the MOST cost-effective approach for simple classification..."
     → Plain LLM (Level 0). Don't over-engineer.

TRAP ANSWERS:
  - "Use an agent" for a simple Q&A task → RAG is cheaper and faster.
  - "Use RAG" for an action-taking task → RAG only retrieves. Agents take actions.
  - "Build a custom agent loop" when Bedrock Agents handles the use case
    → Managed service is the preferred answer unless the question specifies custom.
  - "Use multi-agent" for a task one agent with good tools can handle
    → Multi-agent adds complexity. Only use when truly needed.
```

---

## Practice Questions — Agent Fundamentals

### Question 1.1

```
A retail company wants to build a system where customers can:
- Check order status
- Initiate returns
- Get product recommendations based on purchase history

Each action requires accessing different backend systems (order DB, returns API,
recommendation engine). The system should handle multi-step conversations,
deciding which backend to call based on the conversation.

What is the MOST appropriate architecture?

A) Bedrock Knowledge Base with all product and order data indexed
B) Bedrock Agent with action groups for each backend system
C) Converse API with a single tool for database queries
D) Step Functions workflow with fixed routing rules

ANSWER: B

EXPLANATION:
  B is correct: This is a Level 3 agent task. The system needs to:
  - Decide WHICH backend to call based on user intent (reasoning)
  - Execute actions across multiple systems (tools)
  - Handle multi-step conversations (agent loop)
  Bedrock Agent with 3 action groups (order, returns, recommendations)
  handles all of this with managed orchestration.

  A is wrong: Knowledge Base only RETRIEVES documents. It can't check order
  status (live DB query), initiate returns (action), or call a recommendation
  engine (API). KB is for Q&A from stored documents.

  C is wrong: A single tool can't handle three different backend systems. And
  Converse API without an agent loop requires you to build the orchestration
  yourself — Bedrock Agents handles this automatically.

  D is wrong: Step Functions uses FIXED routing rules. Customer conversations
  are dynamic — the system needs to understand intent and adapt. Rigid routing
  can't handle "check my order and then start a return for it."
```

### Question 1.2

```
A data science team built an AI agent for internal use. The agent has tools to:
- Query their data warehouse
- Execute Python code for analysis
- Create visualizations

Users report that the agent sometimes takes 30+ seconds to respond for simple
questions like "What is the average order value?" The team suspects the agent
is over-processing.

What should they investigate FIRST?

A) Switch to a more powerful model (Opus instead of Sonnet)
B) Check if the agent is calling unnecessary tools for simple questions
C) Increase the model's max_tokens parameter
D) Add more tools to give the agent more options

ANSWER: B

EXPLANATION:
  B is correct: For simple aggregation questions, the agent may be:
  - Running unnecessary Python code when a direct SQL query suffices
  - Creating visualizations for every response even when not needed
  - Looping through multiple tools when one tool call answers the question
  The fix: Check agent traces/logs to see which tools are called per request.
  Tune tool descriptions so the model knows when a simple query is enough.

  A is wrong: A more powerful model doesn't make the agent FASTER. It might
  actually be SLOWER (larger models have higher latency). The problem is
  unnecessary tool calls, not model capability.

  C is wrong: max_tokens controls output LENGTH, not processing time.
  The latency comes from multiple tool call round-trips, not response size.

  D is wrong: More tools = more confusion. The agent already has too many
  options and is calling tools it doesn't need. Adding more makes it worse.
```

### Question 1.3

```
An insurance company needs a system that:
- Answers policyholder questions about their coverage
- Can access real-time claim status from their claims database
- Must NEVER provide medical advice or coverage recommendations

Which combination of Bedrock services addresses ALL three requirements?

A) Knowledge Base for coverage docs + Converse API for claim lookup
B) Agent with KB for coverage + action group for claims + Guardrails for blocked topics
C) Knowledge Base for all data + Guardrails for blocked topics
D) Agent with action groups for everything + system prompt saying "no medical advice"

ANSWER: B

EXPLANATION:
  B is correct: Three requirements → three services:
  1. Coverage Q&A → Knowledge Base (documents indexed, RAG retrieval)
  2. Real-time claim status → Agent action group (live DB query via Lambda)
  3. Never provide medical advice → Guardrails denied topic (enforced, not suggested)
  Agent orchestrates when to use KB vs action group. Guardrails enforce safety.

  A is wrong: Converse API for claim lookup requires custom code to build the
  agent loop. Bedrock Agent handles this automatically. Also, no safety mechanism
  to block medical advice.

  C is wrong: Knowledge Base can't do real-time claim lookups. KBs are for
  indexed documents, not live database queries. You need an action group.

  D is wrong: System prompt "no medical advice" is NOT enforced — the model can
  be prompted to ignore it. Guardrails denied topics use an independent classifier
  that can't be bypassed by prompt manipulation.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Define what an agent IS (LLM + tools + reasoning loop + memory)
  □ Explain WHY agents exist (3 limitations of plain LLMs)
  □ Use the "intern with phone book" analogy
  □ Describe the ReAct pattern (Think → Act → Observe → Repeat)
  □ Trace through a multi-tool agent execution
  □ Place a task on the capability spectrum (Level 0-4)
  □ Choose the right level for a given scenario
  □ Identify 3 agent anti-patterns (no tools, over-engineering, no safety)
```

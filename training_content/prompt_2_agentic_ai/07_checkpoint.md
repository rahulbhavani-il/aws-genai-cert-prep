# Final Checkpoint — Agentic AI Architectures

> **Prompt 2 Complete**: All 6 sections covered.
> Use this checkpoint to verify mastery before moving to Prompt 3.

---

## Cumulative Knowledge Check

```
SECTION 1 — Agent Fundamentals:
  □ Define: agent = LLM + tools + reasoning loop + memory
  □ Explain 3 LLM limitations agents solve (no live data, no actions, no memory)
  □ Use the "intern with phone book" analogy
  □ Trace through a ReAct loop (Think → Act → Observe → Repeat)
  □ Place tasks on capability spectrum (Level 0-4)
  □ Name 3 anti-patterns (no tools, over-engineering, no safety)

SECTION 2 — Converse API Tool Use:
  □ Explain the 4-part flow (define → request → execute → result)
  □ Write a tool definition (name, description, inputSchema)
  □ Build a complete agent loop (while + stop_reason + toolUse/toolResult)
  □ Use toolChoice (auto / any / tool)
  □ Handle parallel tool use (multiple toolUse blocks, matching toolUseIds)
  □ Handle tool errors (return error as toolResult, max_iterations guard)

SECTION 3 — Amazon Bedrock Agents:
  □ Compare managed (Bedrock Agents) vs DIY (Converse API)
  □ List 5 agent components (model, instructions, action groups, KBs, guardrails)
  □ Write a Lambda handler with correct response format
  □ Explain return of control (human approval, client-side actions)
  □ Use session management (sessionId, session attributes)
  □ Deploy with versioning (draft → version → alias → rollback)

SECTION 4 — Strands Agents SDK:
  □ Position Strands between Converse API (DIY) and Bedrock Agents (managed)
  □ Build an agent: Agent(model, tools, system_prompt)
  □ Define tools with @tool decorator and proper docstrings
  □ Explain how docstrings become tool descriptions
  □ Choose between Strands and Bedrock Agents for a scenario

SECTION 5 — Multi-Agent Patterns:
  □ Explain why multi-agent (single agent limitations, >15 tools)
  □ Describe 4 patterns: supervisor, sequential, parallel, debate
  □ Match pattern to scenario (route → supervisor, pipeline → sequential, etc.)
  □ Implement supervisor with Strands (agents as tools of supervisor)
  □ Know when NOT to use multi-agent (single agent with <10 tools is fine)

SECTION 6 — Model Context Protocol (MCP):
  □ Explain the M×N problem and MCP's solution
  □ Use USB-C analogy
  □ Define: host, client, server, tools, resources, prompts
  □ Compare STDIO (local) vs HTTP/SSE (remote) transport
  □ Choose MCP vs direct tools for a scenario
  □ MCP is a PROTOCOL, not an agent framework; open standard, not AWS-only
```

---

## Master Decision Matrix — Agentic AI

```
SCENARIO                                    │ SOLUTION
════════════════════════════════════════════│═══════════════════════════
Simple Q&A from documents                   │ RAG / Knowledge Base (NOT agent)
Single tool call (weather, lookup)          │ Converse API + toolConfig
Multi-step reasoning, custom orchestration  │ Converse API agent loop (DIY)
Multi-step, open-source, rapid prototyping  │ Strands Agents SDK
Multi-step, production, managed infra       │ Amazon Bedrock Agents
Human approval before action                │ Bedrock Agents: return of control
Multiple specialties, route by intent       │ Multi-Agent: supervisor pattern
Ordered stages (research→analyze→write)     │ Multi-Agent: sequential pattern
Independent sub-tasks, speed matters        │ Multi-Agent: parallel pattern
Improve output quality via critique         │ Multi-Agent: debate pattern
Shared tools across multiple agents         │ MCP servers
────────────────────────────────────────────│───────────────────────────

IMPLEMENTATION SPECTRUM:

  DIY ◄──────────────────────────────────► Managed
  
  Converse API    Strands SDK    Bedrock Agents
  (full control)  (sweet spot)   (managed service)
  Build the loop  Framework loop AWS loop + infra
  Your infra      Your infra     AWS infra

TOOL INTEGRATION SPECTRUM:

  Tight coupling ◄───────────────────────► Loose coupling

  @tool / toolConfig    Action Groups     MCP Servers
  (in your code)        (Lambda/OpenAPI)  (any agent)
  One agent only        One agent only    Shared across agents
```

---

## Exam Readiness — Key Differentiators to Memorize

```
1. "Agent" vs "RAG" vs "Chatbot":
   - RAG: retrieves documents, fixed pipeline, no actions
   - Chatbot with tools: LLM + tools, single turn, no loop
   - Agent: LLM + tools + ReAct loop, multi-step reasoning

2. stop_reason values:
   - "end_turn": model is done, text response ready
   - "tool_use": model wants a tool called
   - "max_tokens": output truncated

3. toolChoice options:
   - auto: model decides (default for agents)
   - any: must use at least one tool
   - tool: must use specific named tool

4. Bedrock Agent action group types:
   - Lambda: server-side execution, automatic
   - OpenAPI: REST API endpoints
   - Return of control: human approval, client-side execution

5. Bedrock Agent versioning:
   - Draft: editable working copy (NEVER use in production)
   - Version: immutable snapshot
   - Alias: named pointer to a version (deploy/rollback)

6. Strands vs Bedrock Agents:
   - Strands: open-source, @tool decorator, local, Python-first
   - Bedrock Agents: managed, Lambda/OpenAPI, versioning, guardrails

7. Multi-agent patterns:
   - Supervisor: route by intent → specialist
   - Sequential: pipeline (A → B → C)
   - Parallel: fan-out → fan-in
   - Debate: generate → critique → revise

8. MCP:
   - Protocol, NOT framework
   - Solves M×N problem (standardized tool integration)
   - Open standard (not AWS-only)
   - STDIO (local) vs HTTP/SSE (remote)
   - Host > Client > Server architecture
```

---

## Practice Question Index

```
Section 1 — Agent Fundamentals (3 questions):
  Q1.1: Retail multi-backend agent → Bedrock Agent with action groups
  Q1.2: Agent slow for simple queries → check unnecessary tool calls
  Q1.3: Insurance: Q&A + claims + safety → Agent + KB + Guardrails

Section 2 — Converse API Tool Use (3 questions):
  Q2.1: Model never calls tools → toolConfig missing
  Q2.2: Parallel results mixed up → toolUseId swapped
  Q2.3: Always look up customer first → toolChoice: tool (specific)

Section 3 — Bedrock Agents (3 questions):
  Q3.1: Balance (read) + transfer (approval) → Lambda + return of control
  Q3.2: Safe production deployment → version + staging alias + re-point
  Q3.3: Lambda succeeds but agent fails → wrong response format

Section 4 — Strands SDK (3 questions):
  Q4.1: Quick dev iteration, local, decorators → Strands SDK
  Q4.2: Model ignores tool → missing docstring on @tool function
  Q4.3: Production needs (sessions, guardrails, versioning) → Bedrock Agents

Section 5 — Multi-Agent Patterns (3 questions):
  Q5.1: Research → analyze → write → review → Sequential pattern
  Q5.2: Three request types, different backends → Supervisor pattern
  Q5.3: Reduce analysis errors → Debate pattern

Section 6 — Model Context Protocol (3 questions):
  Q6.1: 5 teams × 3 tools = 15 → with MCP = 8
  Q6.2: Local file access, same machine → STDIO transport
  Q6.3: What is MCP? → Communication protocol for tool standardization

TOTAL: 18 practice questions across 6 sections.
```

---

## Self-Assessment Scoring

```
For each section checkpoint item, score yourself:
  ✓ = Can explain confidently without notes
  ~ = Partially understand, need review
  ✗ = Don't understand, need to re-read section

SCORING:
  All ✓:     Ready for Prompt 3 (RAG & Knowledge Bases)
  Mostly ✓:  Quick review of ~ items, then proceed
  Any ✗:     Re-read that section before continuing

PRIORITY REVIEW (most exam-relevant topics):
  1. Capability spectrum (Level 0-4) — appears in many questions
  2. Converse API tool use loop — foundational for all agent work
  3. Bedrock Agent features (action groups, versioning, sessions)
  4. Strands vs Bedrock Agents decision framework
  5. Multi-agent pattern selection (supervisor vs sequential vs parallel)
  6. MCP as a protocol (not framework, not AWS-only)
```

---

## What's Next

```
PROMPT 2 COMPLETE: Agentic AI Architectures ✓

You now understand:
  - What agents are and why they exist
  - How to build agents (DIY, Strands, Bedrock Agents)
  - How agents use tools (Converse API, action groups, MCP)
  - Multi-agent collaboration patterns
  
NEXT: Prompt 3 — RAG & Knowledge Base Architecture
  Covers: chunking strategies, embedding models, vector stores,
  retrieval optimization, Knowledge Base configuration, hybrid search.
  
PREREQUISITE CHECK:
  Before Prompt 3, confirm you can answer:
  - "How does RAG differ from an agent?" (Level 1 vs Level 3)
  - "When does a Knowledge Base need an agent?" (when actions are needed)
  - "What's the tool use flow?" (define → request → execute → result)
  These concepts carry forward into RAG architecture.
```

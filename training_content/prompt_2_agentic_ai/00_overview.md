# Prompt 2 — Agentic AI Architectures

> **Gap**: #2 — No exposure to AI agents, tool use, multi-agent systems, or agent frameworks.
> **Exam Weight**: Agentic AI appears in Domains 1, 2, and 3 of AIP-C01.
> **Dependency**: Assumes Bedrock ecosystem knowledge (Prompt 1 completed).
> **Skill**: Dr. Sage Patel — TEACH Framework v2.0.0

---

## File Index

| # | File | Section | Practice Qs |
|---|------|---------|-------------|
| 00 | `00_overview.md` | This file — index, framework, learning path | — |
| 01 | `01_agent_fundamentals.md` | Agent concept, ReAct pattern, capability spectrum | 3 |
| 02 | `02_converse_api_tool_use.md` | Tool definitions, tool use flow, toolChoice, complete loops | 3 |
| 03 | `03_bedrock_agents.md` | Managed agents, action groups, sessions, versioning | 3 |
| 04 | `04_strands_sdk.md` | Open-source SDK, @tool decorator, Strands vs Bedrock Agents | 3 |
| 05 | `05_multi_agent_patterns.md` | Supervisor, sequential, parallel, debate, Agent Squad | 3 |
| 06 | `06_mcp.md` | Model Context Protocol, architecture, MCP vs direct tools | 3 |
| 07 | `07_checkpoint.md` | Final checkpoint, decision matrices, all 18 Qs indexed | — |

**Total**: 18 exam-style practice questions across 6 sections.

---

## TEACH Framework (Applied Throughout)

```
T — Think Conceptually First    → Generic concept before AWS service
E — Explain Why Before How      → Rationale before implementation
A — Analogize Before              → Real-world metaphor before technical detail
     Technicalize
C — Catch Errors Early          → Show failure modes, then fixes
H — Hold at Gates               → Checkpoint before advancing
```

## Content Tags

```
[CONCEPT]        — Core idea, definition, how it works
[ANALOGY]        — Real-world metaphor bridging known → unknown
[WHY]            — Design rationale, problem statement
[HANDS-ON]       — Code, console walkthrough, runnable examples
[COMMON ERROR]   — Failure mode + diagnosis + fix
[EXAM RELEVANCE] — AIP-C01 question patterns, trap answers
```

---

## Prerequisites

```
REQUIRED (from Prompt 1 — Bedrock Ecosystem):
  ✓ Bedrock platform architecture (4 boto3 clients, model marketplace)
  ✓ Converse API basics (messages, system prompt, inferenceConfig)
  ✓ Knowledge Bases (RAG pipeline, Retrieve/RetrieveAndGenerate)
  ✓ Guardrails (content filters, PII, grounding)

ASSUMED (from ML Specialty):
  ✓ Python/boto3
  ✓ IAM, REST APIs, JSON
  ✓ ML pipeline concepts (training, inference, deployment)
```

---

## Learning Path

```
01_AGENT_FUNDAMENTALS
  "What IS an agent and WHY do agents exist?"
  │
  ▼
02_CONVERSE_API_TOOL_USE
  "How to give a model tools via the Converse API"
  │
  ▼
03_BEDROCK_AGENTS
  "Managed agent service — no loop code needed"
  │
  ▼
04_STRANDS_SDK
  "Open-source alternative — full code control"
  │
  ▼
05_MULTI_AGENT_PATTERNS
  "When one agent isn't enough"
  │
  ▼
06_MODEL_CONTEXT_PROTOCOL
  "Standardized tool connectivity (USB for AI)"
  │
  ▼
07_CHECKPOINT
  "Verify: can you design agent architectures for the exam?"
```

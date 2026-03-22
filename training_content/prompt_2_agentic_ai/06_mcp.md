# Section 6 — Model Context Protocol (MCP)

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know how SageMaker uses containers with
> standardized interfaces (model_fn, predict_fn) so any model works with any
> hosting setup. MCP is the same idea for agent tools — a standard protocol
> so any tool works with any agent.

---

## [WHY] Why MCP Exists — The M×N Problem

```
WITHOUT MCP (THE PROBLEM):

  Every agent framework has its OWN way to define tools.
  Every tool provider has to build integrations for EACH framework.

  Agents:        Bedrock Agents, Strands, LangChain, CrewAI, AutoGen...
  Tool sources:  GitHub, Slack, Jira, databases, APIs, file systems...

  Each combination needs a CUSTOM integration:

  ┌────────────┐     ┌────────────┐
  │ Bedrock    │─────│ GitHub     │  Custom integration #1
  │ Agents     │─────│ Slack      │  Custom integration #2
  │            │─────│ Jira       │  Custom integration #3
  └────────────┘     └────────────┘

  ┌────────────┐     ┌────────────┐
  │ Strands    │─────│ GitHub     │  Custom integration #4
  │            │─────│ Slack      │  Custom integration #5
  │            │─────│ Jira       │  Custom integration #6
  └────────────┘     └────────────┘

  M agents × N tool sources = M×N custom integrations.
  5 agent frameworks × 10 tool sources = 50 integrations!

WITH MCP (THE SOLUTION):

  ONE standard protocol. Build once, use everywhere.

  ┌────────────┐          ┌────────────┐
  │ Bedrock    │──┐       │ GitHub     │──┐
  │ Agents     │  │  MCP  │ MCP Server │  │
  └────────────┘  │  ───  └────────────┘  │
                  ├──►  ◄──┤               │
  ┌────────────┐  │       ┌────────────┐  │
  │ Strands    │──┘       │ Slack      │──┘
  │            │          │ MCP Server │
  └────────────┘          └────────────┘

  M agents + N MCP servers = M + N integrations.
  5 agent frameworks + 10 MCP servers = 15 integrations!

  THE SAVING: 50 → 15. And it scales better:
  50 frameworks × 100 tools = 5,000 vs 150.
```

---

## [ANALOGY] The USB-C Analogy

```
BEFORE USB-C (before MCP):
  Every device had its OWN charger:
  - Apple: Lightning cable
  - Samsung: Micro-USB
  - Laptop: Barrel connector
  - Camera: Mini-USB
  
  10 devices × 10 cable types = 100 cables in your drawer.
  New device? Need another specific cable.

AFTER USB-C (after MCP):
  ONE standard port and cable.
  - Phone: USB-C
  - Laptop: USB-C
  - Tablet: USB-C
  - Monitor: USB-C

  10 devices × 1 cable type = 10 cables. Any cable works with any device.

MCP IS USB-C FOR AI TOOLS:
  - MCP Client (agent) = device wanting to charge (use tools)
  - MCP Server (tool provider) = charger providing power (tools)
  - MCP Protocol = USB-C standard (how they communicate)
  
  Build an MCP server for GitHub ONCE → every MCP-compatible agent can use it.
  Build an MCP client for your agent ONCE → it can use every MCP server.
```

---

## [CONCEPT] MCP Architecture

```
MCP COMPONENTS:

  ┌───────────────────────────────────────────────────────────┐
  │                     MCP HOST                               │
  │                     (your application)                     │
  │                                                           │
  │  ┌─────────────────┐    ┌─────────────────┐              │
  │  │   MCP CLIENT 1  │    │   MCP CLIENT 2  │              │
  │  │                 │    │                 │              │
  │  │ Connected to    │    │ Connected to    │              │
  │  │ GitHub Server   │    │ Database Server │              │
  │  └────────┬────────┘    └────────┬────────┘              │
  │           │                      │                        │
  └───────────┼──────────────────────┼────────────────────────┘
              │ JSON-RPC             │ JSON-RPC
              │                      │
  ┌───────────▼────────┐  ┌─────────▼──────────┐
  │  MCP SERVER:       │  │  MCP SERVER:        │
  │  GitHub            │  │  Database           │
  │                    │  │                     │
  │  TOOLS:            │  │  TOOLS:             │
  │  - create_issue    │  │  - run_query        │
  │  - list_repos      │  │  - list_tables      │
  │  - search_code     │  │  - describe_schema  │
  │                    │  │                     │
  │  RESOURCES:        │  │  RESOURCES:         │
  │  - repo contents   │  │  - table schemas    │
  │  - issue details   │  │  - query results    │
  │                    │  │                     │
  └────────────────────┘  └─────────────────────┘


MCP TERMINOLOGY:

  HOST:
    Your application that embeds the LLM and MCP clients.
    Example: a chatbot app, an IDE plugin, an agent runtime.

  CLIENT:
    Maintains a 1:1 connection with an MCP server.
    One client per server. Multiple clients in one host.

  SERVER:
    Exposes capabilities (tools, resources, prompts) via MCP protocol.
    Examples: GitHub MCP server, Slack MCP server, database MCP server.

  THREE CAPABILITY TYPES exposed by servers:

    TOOLS:
      Functions the agent can CALL (like action groups).
      "create_issue", "send_message", "run_query"
      Agent decides when to call them.

    RESOURCES:
      Data the agent can READ (like Knowledge Base documents).
      "file contents", "database schemas", "API documentation"
      Read-only context for the agent.

    PROMPTS:
      Pre-built prompt templates the server provides.
      "summarize_issue", "generate_sql"
      Reusable prompt patterns.
```

---

## [CONCEPT] MCP Transport — How Client and Server Communicate

```
TWO TRANSPORT MODES:

  1. STDIO (Local):
     Client spawns server as a child process.
     Communication via stdin/stdout.
     Server runs on the SAME machine as the client.

     ┌─────────┐  stdin/stdout  ┌─────────┐
     │ Client  │ ◄────────────► │ Server  │
     │         │                │ (local) │
     └─────────┘                └─────────┘

     USE WHEN: Server runs locally (IDE plugins, local tools).
     EXAMPLE: File system MCP server reading local files.

  2. HTTP with SSE (Remote / Streamable HTTP):
     Client connects to server over HTTP.
     Server can push updates via Server-Sent Events (SSE).
     Server can run ANYWHERE (cloud, another machine).

     ┌─────────┐     HTTP/SSE     ┌─────────┐
     │ Client  │ ◄──────────────► │ Server  │
     │         │    (network)     │ (remote)│
     └─────────┘                  └─────────┘

     USE WHEN: Server runs remotely (cloud APIs, shared services).
     EXAMPLE: GitHub MCP server running as a cloud service.

  PROTOCOL: JSON-RPC 2.0 over both transports.
    Every message is a JSON-RPC request or response.
    Standardized format regardless of transport.
```

---

## [HANDS-ON] MCP Server Example (Conceptual)

```python
# CONCEPTUAL: What an MCP server looks like
# (using the MCP Python SDK pattern)
#
# An MCP server exposes tools that any MCP client can discover and use.

from mcp.server import Server

app = Server("weather-server")


@app.tool()
async def get_weather(city: str) -> str:
    """Get current weather for a city.
    
    Args:
        city: City name to get weather for.
    
    Returns:
        Current weather conditions as JSON string.
    """
    # In production, call a real weather API
    return json.dumps({
        "city": city,
        "temp": 55,
        "condition": "rain"
    })


@app.tool()
async def get_forecast(city: str, days: int = 5) -> str:
    """Get weather forecast for a city.
    
    Args:
        city: City name to get forecast for.
        days: Number of days to forecast (default 5).
    
    Returns:
        Forecast data as JSON string.
    """
    return json.dumps({
        "city": city,
        "forecast": [{"day": i, "temp": 55 + i} for i in range(days)]
    })


# Server starts and listens for MCP client connections.
# Any MCP-compatible agent can discover and use get_weather + get_forecast.
```

```
KEY INSIGHT:
  Notice how similar @app.tool() is to Strands' @tool decorator?
  That's intentional. MCP servers are just tool providers with a
  STANDARD PROTOCOL. The agent doesn't need to know how the server
  is implemented — it just calls tools via MCP.

  Strands @tool = tool built INTO your agent
  MCP @app.tool() = tool exposed as a SERVICE for any agent
```

---

## [CONCEPT] MCP vs Direct Tool Use — When to Use What

```
DIRECT TOOL USE (Sections 2-4):
  Tools defined INSIDE your agent (code, Lambda, or @tool decorator).
  Tightly coupled to your agent implementation.

  ┌─────────────────┐
  │  Agent           │
  │  ├── tool_1()   │  Tools are PART OF the agent
  │  ├── tool_2()   │
  │  └── tool_3()   │
  └─────────────────┘

MCP TOOL USE:
  Tools defined OUTSIDE your agent, exposed via MCP servers.
  Loosely coupled. Agent discovers tools at runtime.

  ┌──────────┐     ┌─────────────┐
  │  Agent   │────►│ MCP Server  │  Tools are SEPARATE from agent
  │          │     │ ├── tool_1  │
  └──────────┘     │ ├── tool_2  │
                   └─────────────┘

DECISION FRAMEWORK:
  ┌─────────────────────────┬─────────────┬──────────────────┐
  │ Factor                  │ Direct Tools│ MCP Tools        │
  ├─────────────────────────┼─────────────┼──────────────────┤
  │ Tool reuse across agents│ No          │ Yes (any agent)  │
  │ Tool provider ecosystem │ Build all   │ Community servers │
  │ Runtime discovery       │ No          │ Yes              │
  │ Protocol overhead       │ None        │ JSON-RPC         │
  │ Setup complexity        │ Lower       │ Higher           │
  │ Latency                 │ Lower       │ Slightly higher  │
  │ Tool management         │ Per agent   │ Centralized      │
  │ Best for                │ Agent-      │ Shared tool      │
  │                         │ specific    │ infrastructure   │
  └─────────────────────────┴─────────────┴──────────────────┘

USE DIRECT TOOLS WHEN:
  ✓ Tools are specific to this one agent
  ✓ You need lowest possible latency
  ✓ Simple setup, few tools

USE MCP TOOLS WHEN:
  ✓ Multiple agents need the same tools (GitHub, Slack, DB)
  ✓ You want to use community MCP servers (don't reinvent)
  ✓ Tools are managed by a different team (separation of concerns)
  ✓ You need runtime tool discovery (agent finds tools dynamically)
```

---

## [COMMON ERROR] MCP Mistakes

```
ERROR 1: Confusing MCP with Bedrock Agents Action Groups
  Symptom: Student picks "MCP" when question describes Lambda-backed
           action groups, or vice versa.
  Fix: MCP is a PROTOCOL for tool interoperability (USB-C analogy).
       Action groups are Bedrock Agents' way of defining tools (Lambda/OpenAPI/RoC).
       They can work TOGETHER: a Bedrock Agent can use MCP servers via integration.

ERROR 2: Thinking MCP Replaces Agent Frameworks
  Symptom: Student thinks MCP IS an agent framework.
  Fix: MCP is a COMMUNICATION PROTOCOL, not an agent.
       You still need an agent framework (Bedrock Agents, Strands, etc.)
       to do the reasoning. MCP just provides a standard way for agents
       to communicate with tool providers.

ERROR 3: Using MCP for Single-Agent, Single-Tool Setups
  Symptom: Student adds MCP infrastructure for one agent using one
           custom tool. Massive over-engineering.
  Fix: MCP provides value when you have MULTIPLE agents or SHARED tools.
       For a single agent with custom tools, use direct tool definitions
       (Converse API toolConfig or @tool decorator).
```

---

## Decision Matrix — MCP vs Other Approaches

```
SCENARIO                                 │ APPROACH
═════════════════════════════════════════│══════════════════════════
One agent, custom tools, simple setup    │ Direct tools (@tool or 
                                         │ toolConfig)
─────────────────────────────────────────│──────────────────────────
One agent, production on AWS             │ Bedrock Agent + action 
                                         │ groups (Lambda/OpenAPI)
─────────────────────────────────────────│──────────────────────────
Multiple agents sharing GitHub/Slack/DB  │ MCP servers for shared 
tools                                    │ tools + framework-specific
                                         │ for custom tools
─────────────────────────────────────────│──────────────────────────
Agent needs to discover tools at runtime │ MCP (server advertises 
                                         │ available tools)
─────────────────────────────────────────│──────────────────────────
Community ecosystem tools (100+ servers) │ MCP (reuse existing 
                                         │ servers)
─────────────────────────────────────────│──────────────────────────
IDE plugin needing local file access     │ MCP (stdio transport, 
                                         │ local server)
```

---

## [EXAM RELEVANCE] How MCP Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "Company wants a standard protocol for tool integration across
     multiple AI agent frameworks..."
     → Model Context Protocol (MCP)

  2. "What problem does MCP solve?"
     → The M×N integration problem. Standardizes tool-agent communication.

  3. "Multiple teams building different agents need access to the same
     tools (GitHub, database, CRM)..."
     → MCP servers for shared tools. Each team's agent uses MCP client.

  4. "How does MCP differ from Bedrock Agent action groups?"
     → MCP = open protocol for tool interoperability across frameworks.
       Action groups = Bedrock-specific tool mechanism (Lambda/OpenAPI/RoC).

TRAP ANSWERS:
  - "MCP is an agent orchestration framework"
    → WRONG. MCP is a communication PROTOCOL, not an agent framework.
  - "MCP replaces Bedrock Agents"
    → WRONG. MCP works WITH agent frameworks, not instead of them.
  - "MCP requires cloud deployment"
    → WRONG. MCP supports local (stdio) and remote (HTTP/SSE) transport.
  - "MCP is AWS-proprietary"
    → WRONG. MCP is an open standard (created by Anthropic, adopted broadly).
```

---

## Practice Questions — Model Context Protocol

### Question 6.1

```
A large enterprise has 5 different teams building AI agents for different
departments. Each team uses a different agent framework. All teams need
access to the company's GitHub repositories, Jira board, and Slack workspace.

Without a standardized approach, how many custom integrations are needed?
With MCP, how many?

A) Without: 15 integrations, With MCP: 8 integrations
B) Without: 15 integrations, With MCP: 5 integrations
C) Without: 8 integrations, With MCP: 3 integrations
D) Without: 5 integrations, With MCP: 5 integrations

ANSWER: A

EXPLANATION:
  A is correct:
  Without MCP: 5 teams × 3 tool sources = 15 custom integrations.
  Each team builds its own GitHub, Jira, and Slack integration.

  With MCP: 3 MCP servers (GitHub, Jira, Slack) + 5 MCP clients
  (one per team's agent) = 8 components. Each MCP server is built
  ONCE and shared by all 5 teams.

  B is wrong: 5 would mean only the MCP clients, ignoring the servers.
  C is wrong: 8 without MCP would mean some sharing already exists.
  D is wrong: Without MCP, each team builds their own (5×3 = 15).
```

### Question 6.2

```
A developer is building an AI assistant that runs as a desktop application.
The assistant needs to read and write files on the user's LOCAL machine.
The tool server must run on the SAME machine as the assistant.

Which MCP transport should they use?

A) HTTP with SSE — standard for all MCP connections
B) STDIO — server runs as child process, communicates via stdin/stdout
C) WebSocket — bidirectional communication for local processes
D) gRPC — high-performance protocol for local inter-process communication

ANSWER: B

EXPLANATION:
  B is correct: STDIO transport is designed for LOCAL MCP servers.
  The client spawns the server as a child process on the same machine.
  Communication happens via stdin/stdout — no network involved. Perfect
  for file system access on the local machine.

  A is wrong: HTTP with SSE is for REMOTE servers. Using HTTP for a
  local-only tool server adds unnecessary network overhead.

  C is wrong: MCP doesn't define a WebSocket transport. The two
  official transports are STDIO (local) and HTTP/SSE (remote).

  D is wrong: MCP doesn't use gRPC. The protocol is JSON-RPC 2.0
  over STDIO or HTTP/SSE.
```

### Question 6.3

```
A solutions architect is explaining MCP to their team. Which statement
CORRECTLY describes MCP's role in an AI agent system?

A) MCP is an agent framework that replaces Bedrock Agents and Strands SDK
B) MCP is a communication protocol that standardizes how agents discover
   and use tools from external providers
C) MCP is an AWS-proprietary service for managing tool configurations
   in Bedrock Agents
D) MCP is a model fine-tuning protocol that improves tool use accuracy

ANSWER: B

EXPLANATION:
  B is correct: MCP (Model Context Protocol) is a communication PROTOCOL
  that standardizes the interface between agent frameworks (clients) and
  tool providers (servers). It solves the M×N integration problem by
  providing a universal standard — like USB-C for AI tools.

  A is wrong: MCP is NOT an agent framework. It's a protocol. You still
  need an agent framework (Bedrock Agents, Strands, etc.) for reasoning.
  MCP handles tool communication, not orchestration.

  C is wrong: MCP is NOT AWS-proprietary. It's an open standard created
  by Anthropic, adopted by many companies and frameworks.

  D is wrong: MCP has nothing to do with model fine-tuning. It's about
  tool integration, not model training.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain the M×N problem MCP solves
  □ Use the USB-C analogy to describe MCP
  □ Define: host, client, server, tools, resources, prompts
  □ Compare STDIO (local) vs HTTP/SSE (remote) transport
  □ Explain when to use MCP vs direct tool definitions
  □ Distinguish MCP from agent frameworks (MCP = protocol, not agent)
  □ Identify MCP as an open standard (not AWS-proprietary)
  □ Calculate integration savings (M×N → M+N)
```

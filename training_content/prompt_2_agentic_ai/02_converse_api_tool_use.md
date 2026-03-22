# Section 2 — Converse API Tool Use

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know how to call SageMaker endpoints with
> InvokeEndpoint(). Now learn how the Converse API's tool use mechanism lets
> the MODEL request actions — and YOUR code executes them.

---

## [WHY] Why Tool Use Through Converse API

```
THE PROBLEM:
  You built an LLM app with the Converse API (Prompt 1, Section 1).
  Now you want the model to DO things — check weather, query databases,
  process orders. How?

OPTION A: Prompt Hacking (DON'T DO THIS)
  "When the user asks about weather, output JSON like: {tool: 'weather', city: '...'}"
  Then you parse the model's text output looking for JSON.
  Problem: Fragile. Model might not output valid JSON. No standardized schema.
           Model doesn't know it succeeded/failed. No multi-step loops.

OPTION B: Converse API Tool Use (THE RIGHT WAY)
  Define tools with schemas. The API has BUILT-IN tool use support.
  The model outputs STRUCTURED tool requests (not prose).
  You execute them, return results, and the model continues.

  This is the foundation of ALL agent architectures on Bedrock:
  - Bedrock Agents use this under the hood
  - Strands SDK uses this under the hood
  - Your custom agent loops use this directly
```

---

## [CONCEPT] How Tool Use Works — The Four-Part Flow

```
THE TOOL USE CONVERSATION FLOW:

  Step 1: YOU define tools (name + description + input schema)
  Step 2: USER sends a message
  Step 3: MODEL either:
          (a) Responds with text (no tool needed), OR
          (b) Responds with a toolUse block (requests a tool call)
  Step 4: If toolUse → YOUR CODE executes the tool → sends toolResult back
  Step 5: MODEL reads the result → either responds or requests another tool
  Repeat until the model produces a final text response.

  ┌──────────────────────────────────────────────────────────┐
  │                   TOOL USE FLOW                          │
  │                                                          │
  │  Your App                  Bedrock Converse API          │
  │  ────────                  ──────────────────            │
  │                                                          │
  │  1. Define tools ────────► toolConfig                    │
  │  2. Send user msg ───────► messages                      │
  │                                                          │
  │                    ◄─────── stop_reason: "tool_use"      │
  │                              content: [{toolUse: {       │
  │                                toolUseId: "abc123",      │
  │                                name: "get_weather",      │
  │                                input: {city: "Seattle"}  │
  │                              }}]                         │
  │                                                          │
  │  3. Execute tool                                         │
  │     (YOUR code calls                                     │
  │      the weather API)                                    │
  │                                                          │
  │  4. Send toolResult ────► role: "user"                   │
  │                            content: [{toolResult: {      │
  │                              toolUseId: "abc123",        │
  │                              content: [{text: "55°F,     │
  │                                rain, 80% precip"}]       │
  │                            }}]                           │
  │                                                          │
  │                    ◄─────── stop_reason: "end_turn"      │
  │                              content: [{text:            │
  │                                "Seattle is 55°F with     │
  │                                 rain..."}]               │
  │                                                          │
  └──────────────────────────────────────────────────────────┘

CRITICAL UNDERSTANDING:
  - The MODEL doesn't execute tools. It REQUESTS tool execution.
  - YOUR APP is the tool executor. You decide what "get_weather" actually does.
  - stop_reason tells you what happened:
      "end_turn"  → model is done, has a text response
      "tool_use"  → model wants you to run a tool
      "max_tokens"→ output was truncated (increase max_tokens)
```

---

## [ANALOGY] The Restaurant Order Analogy

```
YOUR ML SPECIALTY BRIDGE:
  In SageMaker, you send data to an endpoint and get a prediction back.
  ONE call, ONE response. The endpoint doesn't ask for more data.

  Tool use is DIFFERENT: the model can say "I need something from you
  before I can answer." It's a CONVERSATION, not a single call.

THE ANALOGY:
  Think of the model as a CHEF in a restaurant.

  PLAIN LLM (no tools):
    You walk in and ask "Make me a great dinner."
    Chef answers: "I'd recommend a nice pasta with..." (just DESCRIBES food)
    You leave hungry. The chef can TALK about food but not COOK it.

  LLM WITH TOOLS:
    You walk in and ask "Make me a great dinner."
    Chef says: "I need to check what's in the kitchen." (tool_use: check_inventory)
    Waiter (your code) goes to kitchen, comes back: "We have salmon, pasta, herbs"
    Chef says: "I'll make herb-crusted salmon. Fire up oven to 400°F." (tool_use: set_oven)
    Waiter sets oven: "Oven is at 400°F"
    Chef says: "Here's your herb-crusted salmon with a lemon butter sauce!"
    (end_turn with final text response)

  KEY MAPPINGS:
    Chef           = LLM (decides what to cook, gives instructions)
    Kitchen tools  = Your tool definitions (oven, inventory, etc.)
    Waiter         = Your application code (executes tool calls)
    Menu           = toolConfig (what tools are available)
    Order ticket   = toolUse block (structured request)
    "Ready, table 5" = end_turn (final response)
```

---

## [HANDS-ON] Tool Definition Schema

```python
# TOOL DEFINITION: How you tell the model what tools are available
#
# Each tool needs:
#   - name:        Identifier for the tool (model uses this to request it)
#   - description: What the tool does (model reads this to decide WHEN to use it)
#   - inputSchema: JSON Schema defining the tool's parameters

tool_config = {
    "tools": [
        {
            "toolSpec": {
                "name": "get_weather",
                "description": (
                    "Get current weather conditions for a city. "
                    "Returns temperature in Fahrenheit, conditions, "
                    "and precipitation chance. Use this when the user "
                    "asks about weather, temperature, or whether to "
                    "bring rain gear."
                ),
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "city": {
                                "type": "string",
                                "description": "City name, e.g. 'Seattle' or 'New York'"
                            },
                            "units": {
                                "type": "string",
                                "enum": ["fahrenheit", "celsius"],
                                "description": "Temperature units (default: fahrenheit)"
                            }
                        },
                        "required": ["city"]
                    }
                }
            }
        },
        {
            "toolSpec": {
                "name": "lookup_order",
                "description": (
                    "Look up an order by order ID. Returns order status, "
                    "items, shipping info, and estimated delivery date. "
                    "Use this when the user asks about an order, shipment, "
                    "or delivery status."
                ),
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "order_id": {
                                "type": "string",
                                "description": "The order ID, e.g. 'ORD-12345'"
                            }
                        },
                        "required": ["order_id"]
                    }
                }
            }
        }
    ]
}
```

```
[COMMON ERROR] VAGUE TOOL DESCRIPTIONS CAUSE WRONG TOOL SELECTION

  BAD:  "description": "Gets weather"
  GOOD: "description": "Get current weather conditions for a city. Returns
         temperature, conditions, and precipitation. Use when the user
         asks about weather, temperature, or rain."

  WHY: The model reads descriptions to decide WHICH tool to use.
  Vague descriptions → model picks wrong tool or doesn't use tools at all.
  Think of descriptions as INSTRUCTIONS TO THE MODEL about when/why to use each tool.
```

---

## [HANDS-ON] Complete Tool Use Loop — Python/boto3

```python
import boto3
import json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

# --- Tool definitions ---
tool_config = {
    "tools": [
        {
            "toolSpec": {
                "name": "get_weather",
                "description": (
                    "Get current weather for a city. Returns temperature, "
                    "conditions, and precipitation chance."
                ),
                "inputSchema": {
                    "json": {
                        "type": "object",
                        "properties": {
                            "city": {
                                "type": "string",
                                "description": "City name"
                            }
                        },
                        "required": ["city"]
                    }
                }
            }
        }
    ]
}


# --- Tool execution (YOUR code — you implement these) ---
def execute_tool(tool_name, tool_input):
    """Execute a tool and return the result as a string."""
    if tool_name == "get_weather":
        # In production, this would call a real weather API
        city = tool_input["city"]
        return json.dumps({
            "city": city,
            "temperature": 55,
            "condition": "rain",
            "precipitation_chance": 80
        })
    else:
        return json.dumps({"error": f"Unknown tool: {tool_name}"})


# --- Agent loop ---
def run_agent(user_message, model_id="us.anthropic.claude-sonnet-4-20250514"):
    """Run a complete agent loop with tool use."""

    messages = [{"role": "user", "content": [{"text": user_message}]}]

    system = [{"text": "You are a helpful assistant. Use tools when needed."}]

    # Loop until the model produces a final response
    while True:
        response = bedrock.converse(
            modelId=model_id,
            messages=messages,
            system=system,
            toolConfig=tool_config,
            inferenceConfig={"maxTokens": 1024}
        )

        stop_reason = response["stopReason"]
        assistant_message = response["output"]["message"]

        # Add assistant's response to conversation history
        messages.append(assistant_message)

        if stop_reason == "end_turn":
            # Model is done — extract and return the text response
            final_text = ""
            for block in assistant_message["content"]:
                if "text" in block:
                    final_text += block["text"]
            return final_text

        elif stop_reason == "tool_use":
            # Model wants to use a tool — process ALL tool requests
            tool_results = []

            for block in assistant_message["content"]:
                if "toolUse" in block:
                    tool_use = block["toolUse"]
                    tool_name = tool_use["name"]
                    tool_input = tool_use["input"]
                    tool_use_id = tool_use["toolUseId"]

                    print(f"  Tool call: {tool_name}({json.dumps(tool_input)})")

                    # Execute the tool
                    result = execute_tool(tool_name, tool_input)

                    tool_results.append({
                        "toolResult": {
                            "toolUseId": tool_use_id,
                            "content": [{"text": result}]
                        }
                    })

            # Send tool results back to the model
            messages.append({"role": "user", "content": tool_results})

        else:
            # Unexpected stop reason (e.g., max_tokens)
            return f"Unexpected stop reason: {stop_reason}"


# --- Run it ---
answer = run_agent("What's the weather like in Seattle?")
print(f"\nFinal answer: {answer}")

# Expected output:
#   Tool call: get_weather({"city": "Seattle"})
#   Final answer: Seattle is currently 55°F with rain and an 80% chance
#   of precipitation. You might want to bring an umbrella!
```

---

## [CONCEPT] The toolChoice Parameter — Controlling Tool Selection

```
toolChoice controls HOW the model selects tools:

  ┌─────────────┬───────────────────────────────────────────────────────┐
  │ toolChoice   │ Behavior                                             │
  ├─────────────┼───────────────────────────────────────────────────────┤
  │ {"auto": {}} │ Model DECIDES whether to use a tool or respond       │
  │              │ directly. DEFAULT behavior. Best for agent loops.    │
  ├─────────────┼───────────────────────────────────────────────────────┤
  │ {"any": {}}  │ Model MUST use at least one tool.                    │
  │              │ Won't respond with text only.                        │
  │              │ Use when you KNOW a tool is needed.                  │
  ├─────────────┼───────────────────────────────────────────────────────┤
  │ {"tool":     │ Model MUST use this SPECIFIC tool.                   │
  │  {"name":    │ Won't use any other tool.                            │
  │   "get_      │ Use when you want to force a specific action.        │
  │   weather"}} │                                                      │
  ├─────────────┼───────────────────────────────────────────────────────┤
  │ (omitted)    │ Same as "auto" — model decides freely.              │
  └─────────────┴───────────────────────────────────────────────────────┘

USAGE IN CODE:
  # Force the model to use a tool (any available tool)
  response = bedrock.converse(
      modelId=model_id,
      messages=messages,
      toolConfig={
          "tools": [...],
          "toolChoice": {"any": {}}
      }
  )

  # Force a specific tool
  response = bedrock.converse(
      modelId=model_id,
      messages=messages,
      toolConfig={
          "tools": [...],
          "toolChoice": {"tool": {"name": "get_weather"}}
      }
  )

EXAM TIP:
  "auto" is correct for MOST agent scenarios.
  "any" is useful when the first turn MUST call a tool (e.g., always look up
  user profile before responding).
  "tool" is useful for structured extraction (force model to fill a schema).
```

---

## [CONCEPT] Parallel Tool Use — Multiple Tools in One Turn

```
The model can request MULTIPLE tools in a SINGLE response.

EXAMPLE:
  User: "Compare weather in Seattle and Miami"

  Model response (stop_reason: "tool_use"):
    content: [
      {toolUse: {toolUseId: "aaa", name: "get_weather", input: {city: "Seattle"}}},
      {toolUse: {toolUseId: "bbb", name: "get_weather", input: {city: "Miami"}}}
    ]

  YOUR CODE must return results for BOTH:
    content: [
      {toolResult: {toolUseId: "aaa", content: [{text: "55°F, rain"}]}},
      {toolResult: {toolUseId: "bbb", content: [{text: "85°F, sunny"}]}}
    ]

WHY THIS MATTERS:
  - Parallel tool calls are FASTER (one round trip instead of two)
  - The model decides when calls are independent and can be parallelized
  - Your code in the agent loop already handles this — it processes ALL
    toolUse blocks in the assistant's response

CRITICAL: Every toolResult must include the matching toolUseId.
  The toolUseId links a result to its request. Without it, the model
  can't match results to the tools it called.
```

---

## [COMMON ERROR] Tool Use Mistakes

```
ERROR 1: Forgetting to Return toolResult
  Symptom: API error — "tool_use block must be followed by tool result"
  Code:
    # WRONG — sent tool_use response but didn't send toolResult
    messages.append(assistant_message)  # has toolUse blocks
    response = bedrock.converse(messages=messages)  # ERROR!

    # RIGHT — must add toolResult message before next converse call
    messages.append(assistant_message)
    messages.append({"role": "user", "content": tool_results})  # toolResults!
    response = bedrock.converse(messages=messages)

ERROR 2: Mismatching toolUseId
  Symptom: Model gets confused, gives wrong answer
  Code:
    # WRONG — hardcoded ID
    tool_results.append({
        "toolResult": {
            "toolUseId": "some-id",  # Must match the ACTUAL toolUseId!
            "content": [{"text": result}]
        }
    })

    # RIGHT — use the ID from the tool request
    tool_results.append({
        "toolResult": {
            "toolUseId": tool_use["toolUseId"],  # From the model's request
            "content": [{"text": result}]
        }
    })

ERROR 3: Not Handling Tool Errors Gracefully
  Symptom: Agent crashes when a tool fails; no response to user
  Code:
    # WRONG — crash on tool failure
    result = requests.get(weather_api_url).json()  # What if API is down?

    # RIGHT — return error as toolResult so the model can adapt
    try:
        result = requests.get(weather_api_url).json()
        result_text = json.dumps(result)
    except Exception as e:
        result_text = json.dumps({"error": str(e)})

    # Model receives the error and can say "Sorry, weather service
    # is unavailable" instead of your app crashing

ERROR 4: Infinite Loop — Agent Never Stops
  Symptom: Agent keeps calling tools forever, never produces final answer
  Fix: Add a max_iterations guard to your agent loop:

    MAX_ITERATIONS = 10
    iteration = 0

    while iteration < MAX_ITERATIONS:
        iteration += 1
        response = bedrock.converse(...)
        if stop_reason == "end_turn":
            break

    if iteration >= MAX_ITERATIONS:
        return "I wasn't able to complete this task in a reasonable time."
```

---

## Decision Matrix — Converse API Tool Use Patterns

```
PATTERN                      │ toolChoice   │ USE WHEN
═════════════════════════════│══════════════│══════════════════════════════
Open-ended assistant         │ auto (default)│ Model decides if tools needed
First-turn data lookup       │ any          │ Always need tool on first call
Forced schema extraction     │ tool: {name} │ Want structured output via tool
No tools for this turn       │ (omit tools) │ Explicitly want text-only reply
─────────────────────────────│──────────────│──────────────────────────────
Single tool, single turn     │ auto         │ Simple lookups (weather, status)
Multi-tool, single turn      │ auto         │ Model can parallelize (compare)
Multi-tool, multi-turn loop  │ auto         │ Complex reasoning (full agent)
```

---

## [EXAM RELEVANCE] How Tool Use Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "Application uses Converse API with tools but model never calls them..."
     → Check tool descriptions (vague?), toolChoice (set to auto?),
       and that toolConfig is included in the API call.

  2. "Which stop_reason indicates the model wants to call a tool?"
     → "tool_use". Not "end_turn" (that's done), not "stop_sequence".

  3. "How does the application provide tool results back to the model?"
     → As a user message with toolResult content blocks matching the toolUseId.

  4. "Agent enters infinite loop calling tools repeatedly..."
     → Add max_iterations guard. Check tool descriptions for clarity.
       Vague descriptions cause models to retry tools hoping for better results.

TRAP ANSWERS:
  - "The model executes the tool directly" → WRONG. The model REQUESTS
    tool execution. Your application runs the tool.
  - "Tool results are sent as a system message" → WRONG. Tool results are
    sent as a USER message (role: "user") with toolResult blocks.
  - "Use InvokeModel for tool use" → WRONG for most cases. Converse API
    is the standardized approach for tool use. InvokeModel requires
    model-specific formatting.
```

---

## Practice Questions — Converse API Tool Use

### Question 2.1

```
A developer has the following agent loop code, but the model never calls
any tools. The model always responds with text only. What is the MOST
likely cause?

  response = bedrock.converse(
      modelId="us.anthropic.claude-sonnet-4-20250514",
      messages=messages,
      inferenceConfig={"maxTokens": 1024}
  )

A) The model doesn't support tool use
B) The toolConfig parameter is missing from the converse() call
C) The maxTokens is too low for tool use responses
D) The system prompt needs to explicitly enable tool use

ANSWER: B

EXPLANATION:
  B is correct: The converse() call is missing the toolConfig parameter.
  Without toolConfig, the model has no tools available and can only respond
  with text. The fix: add toolConfig={"tools": [...]} to the call.

  A is wrong: Claude Sonnet supports tool use through the Converse API.

  C is wrong: 1024 tokens is sufficient for tool use responses. toolUse
  blocks are compact (name + input JSON), typically under 100 tokens.

  D is wrong: You don't need to enable tool use in the system prompt. The
  model automatically considers using tools when toolConfig is provided.
  System prompts can give guidance on WHEN to use tools, but aren't required.
```

### Question 2.2

```
An agent calls two tools in parallel: get_weather (toolUseId: "aaa") and
get_traffic (toolUseId: "bbb"). The developer sends back:

  {"role": "user", "content": [
    {"toolResult": {"toolUseId": "aaa", "content": [{"text": "55°F rain"}]}},
    {"toolResult": {"toolUseId": "bbb", "content": [{"text": "Heavy traffic""}]}}
  ]}

The model gives a confused response, mixing up weather and traffic data.
What is the MOST likely cause?

A) Both tool results should be in separate messages
B) The toolUseIds are swapped — weather result has traffic ID and vice versa
C) Parallel tool results aren't supported; tools must be called sequentially
D) The content should use JSON format instead of plain text

ANSWER: B

EXPLANATION:
  B is correct: If the IDs are swapped, the model sees weather data under
  the traffic tool and vice versa. The toolUseId is how the model matches
  results to requests. Mix them up → model gets confused.

  A is wrong: Multiple toolResult blocks in one message is the CORRECT way
  to return parallel results. They go in a single user message.

  C is wrong: Parallel tool use is fully supported. The model can request
  and receive multiple tool results in one turn.

  D is wrong: Plain text is valid for toolResult content. JSON is common
  but not required. The model can parse both.
```

### Question 2.3

```
A company wants their customer service agent to ALWAYS look up the
customer's account before responding to any message. Which toolChoice
configuration achieves this?

A) {"auto": {}}
B) {"any": {}}
C) {"tool": {"name": "lookup_customer"}}
D) Do not set toolChoice; the model will automatically look up accounts

ANSWER: C

EXPLANATION:
  C is correct: toolChoice {"tool": {"name": "lookup_customer"}} forces the
  model to call the lookup_customer tool specifically. This guarantees the
  customer account is looked up on every first message.

  B is partially correct: {"any": {}} forces the model to use A tool, but
  doesn't guarantee it will be lookup_customer. If there are multiple tools,
  the model might call a different one.

  A is wrong: "auto" lets the model DECIDE. It might skip the lookup if the
  message seems like it doesn't need account data ("What are your hours?").

  D is wrong: Without toolChoice, defaults to "auto" — no guarantee.

  NOTE: After the first turn (lookup), switch back to "auto" for subsequent
  turns so the model can freely choose tools for the rest of the conversation.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain the 4-part tool use flow (define → request → execute → result)
  □ Write a complete tool definition with name, description, and inputSchema
  □ Build a complete agent loop with tool execution
  □ Explain what stop_reason values mean ("end_turn" vs "tool_use")
  □ Use toolChoice to control tool selection (auto/any/tool)
  □ Handle parallel tool use (multiple toolUse blocks, matching IDs)
  □ Handle tool errors gracefully (return error as toolResult)
  □ Prevent infinite loops with max_iterations
```

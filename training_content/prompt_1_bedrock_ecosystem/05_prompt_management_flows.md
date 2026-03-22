# Section 5 — Prompt Management and Prompt Flows

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know ML pipeline orchestration (Step Functions, SageMaker Pipelines).
> Now learn how Bedrock manages PROMPTS as versioned artifacts and FLOWS as visual DAGs.

---

## [WHY] Why Prompt Management Exists

```
THE PROBLEM:
  In production GenAI applications, prompts are CRITICAL assets.
  They're as important as model weights in traditional ML.

  WITHOUT PROMPT MANAGEMENT:
    - Prompts hardcoded in application code
    - No version history (can't rollback a bad prompt)
    - No testing across models (prompt works for Claude but fails for Titan)
    - No separation of concerns (developers AND prompt engineers edit same code)
    - No A/B testing (can't compare prompt V1 vs V2 performance)

  WITH PROMPT MANAGEMENT:
    - Prompts stored as FIRST-CLASS RESOURCES in Bedrock
    - Full version control (draft → version 1 → version 2 → ...)
    - Test same prompt against multiple models in the console
    - Prompt engineers work independently from application developers
    - Application references a prompt ARN — swap prompts without code changes

THE ANALOGY:
  WITHOUT: Recipes scribbled on sticky notes, stuck to the fridge.
  WITH:    Recipes in a cookbook, each numbered, each tested, easy to find.
```

---

## [CONCEPT] Prompt Management — Core Mechanics

```
WHAT IS A PROMPT IN BEDROCK:
  A prompt is a SAVED TEMPLATE with:
    - A name and description
    - One or more VARIANTS (different model/parameter/template combinations)
    - Variables ({{placeholders}} for dynamic values at runtime)
    - A default model and inference parameters (temperature, topP, maxTokens)
    - Version history (DRAFT + numbered versions)

PROMPT STRUCTURE:
  ┌─────────────────────────────────────────────────────────┐
  │ Prompt: "customer-support-response"                      │
  │                                                         │
  │ Variant 1 (Claude):                                     │
  │   Model: anthropic.claude-sonnet-4-20250514-v1:0                    │
  │   Template: "You are a helpful support agent.           │
  │              Customer issue: {{issue_description}}       │
  │              Product: {{product_name}}                   │
  │              Generate a professional response."          │
  │   Temperature: 0.3                                       │
  │   MaxTokens: 500                                         │
  │                                                         │
  │ Variant 2 (Titan):                                      │
  │   Model: amazon.titan-text-premier-v1:0                 │
  │   Template: "Task: Write a customer support reply.      │
  │              Issue: {{issue_description}}                │
  │              Product: {{product_name}}"                  │
  │   Temperature: 0.2                                       │
  │   MaxTokens: 500                                         │
  │                                                         │
  │ Variables: issue_description, product_name               │
  │ Version: DRAFT → 1 → 2 → ...                           │
  └─────────────────────────────────────────────────────────┘

VERSION LIFECYCLE:
  DRAFT → (edit, test, iterate) → "Create Version" → Version 1 (immutable)
  DRAFT → (more edits) → "Create Version" → Version 2 (immutable)

  DRAFT = mutable. Edit freely. NOT for production.
  Numbered versions = IMMUTABLE snapshots. Safe for production.

VARIABLES:
  Use {{variable_name}} syntax in templates.
  At runtime, pass values to replace each variable.
  Example: {{customer_name}} → "Jane Smith"
```

---

## [HANDS-ON] Create and Use Prompts via SDK

```python
import boto3

bedrock_agent = boto3.client("bedrock-agent", region_name="us-east-1")

# Step 1: Create a prompt with a variant
prompt_response = bedrock_agent.create_prompt(
    name="customer-support-response",
    description="Generate professional support responses",
    defaultVariant="claude-variant",
    variants=[
        {
            "name": "claude-variant",
            "modelId": "anthropic.claude-sonnet-4-20250514-v1:0",
            "templateType": "TEXT",
            "templateConfiguration": {
                "text": {
                    "text": (
                        "You are a professional customer support agent for "
                        "{{company_name}}.\n\n"
                        "Customer Issue: {{issue_description}}\n"
                        "Product: {{product_name}}\n"
                        "Sentiment: {{customer_sentiment}}\n\n"
                        "Generate a helpful, empathetic response that addresses "
                        "the issue directly. Keep it under 200 words."
                    ),
                    "inputVariables": [
                        {"name": "company_name"},
                        {"name": "issue_description"},
                        {"name": "product_name"},
                        {"name": "customer_sentiment"}
                    ]
                }
            },
            "inferenceConfiguration": {
                "text": {
                    "temperature": 0.3,
                    "topP": 0.9,
                    "maxTokens": 500
                }
            }
        }
    ]
)
prompt_id = prompt_response["id"]
print(f"Prompt created: {prompt_id}")
```

```python
# Step 2: Create an immutable version for production
version_response = bedrock_agent.create_prompt_version(
    promptIdentifier=prompt_id,
    description="Production v1 — tested and approved"
)
version_number = version_response["version"]  # "1"
print(f"Version created: {version_number}")

# Step 3: Use the prompt at runtime
bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime", region_name="us-east-1"
)

# Invoke the prompt with variable values
invoke_response = bedrock_agent_runtime.invoke_flow(
    # Note: For standalone prompt invocation, use the Converse API
    # with the prompt ARN, or use Prompt Flows (covered next).
    # Direct SDK prompt invocation typically goes through flows.
)
```

```python
# Alternative: Use prompt in Converse API
bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")

# Get the prompt template and fill variables in your application
prompt_detail = bedrock_agent.get_prompt(
    promptIdentifier=prompt_id,
    promptVersion="1"
)

template = prompt_detail["variants"][0]["templateConfiguration"]["text"]["text"]

# Fill variables
filled_prompt = template.replace(
    "{{company_name}}", "Acme Corp"
).replace(
    "{{issue_description}}", "Order #12345 not delivered after 10 days"
).replace(
    "{{product_name}}", "Widget Pro"
).replace(
    "{{customer_sentiment}}", "frustrated"
)

# Send to model via Converse
response = bedrock_runtime.converse(
    modelId="anthropic.claude-sonnet-4-20250514-v1:0",
    messages=[{
        "role": "user",
        "content": [{"text": filled_prompt}]
    }]
)
print(response["output"]["message"]["content"][0]["text"])
```

---

## [WHY] Why Prompt Flows Exist

```
THE PROBLEM:
  Real GenAI applications aren't single model calls.
  They're MULTI-STEP PIPELINES:

    1. Parse user input → 2. Classify intent → 3. Retrieve context →
    4. Generate response → 5. Check guardrails → 6. Format output

  WITHOUT PROMPT FLOWS:
    You build this orchestration in code (Lambda, Step Functions, etc.).
    Every change requires code deployment. Hard to visualize. Hard to debug.

  WITH PROMPT FLOWS:
    Build the pipeline VISUALLY as a directed acyclic graph (DAG).
    Each node is a step. Edges define data flow. No code for orchestration.
    Test the entire flow in the Bedrock console.

THE ANALOGY:
  SageMaker Pipelines for ML = Prompt Flows for GenAI

  Both are DAGs. Both version. Both execute multi-step workflows.
  SageMaker Pipelines: train → evaluate → register → deploy (model lifecycle)
  Prompt Flows: parse → classify → retrieve → generate → filter (inference pipeline)
```

---

## [CONCEPT] Prompt Flows Architecture

```
WHAT IS A PROMPT FLOW:
  A visual, no-code/low-code DAG that chains together GenAI operations.
  Each node performs one step. Edges pass data between nodes.

FLOW NODE TYPES:
  ┌──────────────┐
  │   INPUT       │ Entry point. Defines the flow's input schema.
  │               │ Receives the initial user request.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   PROMPT      │ Invokes a SAVED PROMPT (from Prompt Management).
  │               │ Maps input variables → prompt template → model call.
  │               │ The most common node type.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   CONDITION   │ IF-THEN branching based on a condition.
  │               │ Routes flow to different paths (A/B, intent routing).
  │               │ Example: if sentiment == "angry" → escalation path
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │ KNOWLEDGE BASE│ Queries a Bedrock Knowledge Base.
  │               │ Returns retrieved chunks or generated answer.
  │               │ Integrates RAG directly into the flow.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │    AGENT      │ Invokes a Bedrock Agent.
  │               │ Agent handles tool use, multi-step reasoning.
  │               │ Returns agent's final response.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   LAMBDA      │ Runs custom code (AWS Lambda function).
  │               │ For data transformation, API calls, business logic.
  │               │ Escape hatch for anything nodes can't do natively.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   S3 STORAGE  │ Read from or write to S3.
  │               │ Load documents, save intermediate results.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   LEX         │ Invoke an Amazon Lex bot.
  │               │ Use existing conversational AI bots in the flow.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │  ITERATOR     │ Loop over a list. Processes each item independently.
  │               │ Example: Summarize each chapter of a book.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │  COLLECTOR    │ Gathers results from an iterator into a single output.
  │               │ Always paired with an Iterator node.
  └───────┬──────┘
          │
  ┌───────▼──────┐
  │   OUTPUT      │ Exit point. Defines the flow's output schema.
  │               │ Returns the final result to the caller.
  └──────────────┘
```

---

## [HANDS-ON] Example Flow — Intent-Based Routing

```
SCENARIO: Customer support flow that classifies intent, then routes to
          either a KB lookup or a human escalation path.

FLOW DIAGRAM:
  ┌───────┐   ┌───────────┐   ┌───────────┐
  │ INPUT │──▶│  PROMPT    │──▶│ CONDITION │─┬─▶ intent="question"
  │       │   │ (classify  │   │ (check    │ │   ┌──────────┐   ┌────────┐
  │       │   │  intent)   │   │  intent)  │ ├──▶│   KB     │──▶│ OUTPUT │
  └───────┘   └───────────┘   └───────────┘ │   │ (lookup)  │   │(answer)│
                                             │   └──────────┘   └────────┘
                                             │
                                             └──▶ intent="complaint"
                                                  ┌──────────┐   ┌────────┐
                                                  │  LAMBDA  │──▶│ OUTPUT │
                                                  │(escalate)│   │(ticket)│
                                                  └──────────┘   └────────┘
```

```python
import boto3

bedrock_agent = boto3.client("bedrock-agent", region_name="us-east-1")

# Create the flow
flow_response = bedrock_agent.create_flow(
    name="customer-support-flow",
    description="Intent-based routing for customer support",
    executionRoleArn="arn:aws:iam::123456789012:role/BedrockFlowRole",
    definition={
        "nodes": [
            {
                "name": "Input",
                "type": "Input",
                "configuration": {
                    "input": {}
                },
                "outputs": [
                    {
                        "name": "document",
                        "type": "String"
                    }
                ]
            },
            {
                "name": "ClassifyIntent",
                "type": "Prompt",
                "configuration": {
                    "prompt": {
                        "sourceConfiguration": {
                            "resource": {
                                "promptArn": (
                                    "arn:aws:bedrock:us-east-1:123456789012:"
                                    "prompt/INTENT_CLASSIFIER_PROMPT_ID:1"
                                )
                            }
                        }
                    }
                },
                "inputs": [
                    {
                        "name": "user_message",
                        "type": "String",
                        "expression": "$.data"
                    }
                ],
                "outputs": [
                    {
                        "name": "modelCompletion",
                        "type": "String"
                    }
                ]
            },
            {
                "name": "RouteByIntent",
                "type": "Condition",
                "configuration": {
                    "condition": {
                        "conditions": [
                            {
                                "name": "is_question",
                                "expression": (
                                    "$.data == 'question'"
                                )
                            },
                            {
                                "name": "is_complaint",
                                "expression": (
                                    "$.data == 'complaint'"
                                )
                            }
                        ]
                    }
                },
                "inputs": [
                    {
                        "name": "intent",
                        "type": "String",
                        "expression": "$.data"
                    }
                ]
            },
            {
                "name": "KBLookup",
                "type": "KnowledgeBase",
                "configuration": {
                    "knowledgeBase": {
                        "knowledgeBaseId": "KB_ID_HERE",
                        "modelId": "anthropic.claude-sonnet-4-20250514-v1:0"
                    }
                },
                "inputs": [
                    {
                        "name": "retrievalQuery",
                        "type": "String",
                        "expression": "$.data"
                    }
                ],
                "outputs": [
                    {
                        "name": "outputText",
                        "type": "String"
                    }
                ]
            },
            {
                "name": "Output",
                "type": "Output",
                "configuration": {
                    "output": {}
                },
                "inputs": [
                    {
                        "name": "document",
                        "type": "String",
                        "expression": "$.data"
                    }
                ]
            }
        ],
        "connections": [
            {
                "name": "input-to-classify",
                "source": "Input",
                "target": "ClassifyIntent",
                "type": "Data",
                "configuration": {
                    "data": {
                        "sourceOutput": "document",
                        "targetInput": "user_message"
                    }
                }
            },
            {
                "name": "classify-to-route",
                "source": "ClassifyIntent",
                "target": "RouteByIntent",
                "type": "Data",
                "configuration": {
                    "data": {
                        "sourceOutput": "modelCompletion",
                        "targetInput": "intent"
                    }
                }
            },
            {
                "name": "route-to-kb",
                "source": "RouteByIntent",
                "target": "KBLookup",
                "type": "Conditional",
                "configuration": {
                    "conditional": {
                        "condition": "is_question"
                    }
                }
            },
            {
                "name": "kb-to-output",
                "source": "KBLookup",
                "target": "Output",
                "type": "Data",
                "configuration": {
                    "data": {
                        "sourceOutput": "outputText",
                        "targetInput": "document"
                    }
                }
            }
        ]
    }
)
flow_id = flow_response["id"]
print(f"Flow created: {flow_id}")
```

```python
# Prepare and invoke the flow
prepare_response = bedrock_agent.prepare_flow(flowIdentifier=flow_id)

# Create an alias (required for invocation)
alias_response = bedrock_agent.create_flow_alias(
    flowIdentifier=flow_id,
    name="production",
    routingConfiguration=[{
        "flowVersion": "1"  # After prepare creates a version
    }]
)
alias_id = alias_response["id"]

# Invoke the flow
bedrock_agent_runtime = boto3.client(
    "bedrock-agent-runtime", region_name="us-east-1"
)

invoke_response = bedrock_agent_runtime.invoke_flow(
    flowIdentifier=flow_id,
    flowAliasIdentifier=alias_id,
    inputs=[{
        "content": {"document": "Why is my order delayed?"},
        "nodeName": "Input",
        "nodeOutputName": "document"
    }]
)

# Process streaming response
for event in invoke_response["responseStream"]:
    if "flowOutputEvent" in event:
        print(event["flowOutputEvent"]["content"]["document"])
```

---

## [CONCEPT] Prompt Flows vs Step Functions vs Lambda

```
DECISION MATRIX:

CRITERIA                    │ PROMPT FLOWS        │ STEP FUNCTIONS       │ LAMBDA CHAINS
════════════════════════════│═════════════════════│══════════════════════│═══════════════
Primary purpose             │ GenAI orchestration │ General workflows    │ Custom logic
Visual builder              │ ✅ Bedrock console  │ ✅ Workflow Studio   │ ❌
Built-in GenAI nodes        │ ✅ Prompt, KB, Agent│ ❌ (via Lambda)      │ ❌
Condition/branching         │ ✅ Condition node   │ ✅ Choice state      │ Manual code
Iteration/looping           │ ✅ Iterator node    │ ✅ Map state         │ Manual code
Custom code                 │ ✅ Lambda node      │ ✅ Lambda/ECS       │ ✅ Native
Non-AWS integrations        │ ❌ (via Lambda)     │ ✅ 200+ services    │ ✅
Versioning                  │ ✅ Flow versions    │ ✅ Version/alias    │ ✅ Versions
Complexity ceiling          │ Medium              │ High                 │ High
Best for                    │ GenAI pipelines     │ Complex workflows    │ Simple chains

WHEN TO USE WHICH:
  "Chain 3 prompts with a KB lookup"          → Prompt Flows
  "Orchestrate GenAI + DynamoDB + SQS + SNS"  → Step Functions
  "Single model call with pre/post processing" → Lambda
  "Multi-agent system with complex routing"    → Step Functions (or Agents)
  "Visual prompt pipeline for non-developers"  → Prompt Flows
```

---

## [COMMON ERROR] Prompt Management & Flows Troubleshooting

```
ERROR 1: Prompt Variable Not Replaced at Runtime
  Symptom: Response contains literal "{{customer_name}}" instead of actual value.
  Root Cause: Variable name in template doesn't match the key passed at runtime.
  Fix: Verify exact variable names in template match the input variable definitions.
       Variable names are CASE-SENSITIVE.

ERROR 2: Flow Invocation Returns Empty Response
  Symptom: invoke_flow succeeds but responseStream has no flowOutputEvent.
  Root Causes:
    - Flow not prepared (must call prepare_flow before invoking).
    - Alias points to wrong version.
    - Output node not connected to any source node.
  Fix:
    - Always prepare_flow after changes.
    - Verify alias routing configuration points to correct version.
    - Check that ALL paths in the flow reach the Output node.

ERROR 3: Prompt Version Mismatch
  Symptom: Application uses old prompt text after updating in console.
  Root Cause: Application references version "1" but edits went to DRAFT.
              Numbered versions are IMMUTABLE. Edits only change DRAFT.
  Fix: Create a new version after editing. Update application to reference new version.
```

---

## [EXAM RELEVANCE] How Prompt Management & Flows Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "Team needs to manage prompt versions across environments..."
     → Bedrock Prompt Management. DRAFT for dev, numbered versions for prod.

  2. "Non-technical prompt engineers need to modify prompts..."
     → Prompt Management separates prompt authoring from application code.
     → Change prompt in console, app references prompt ARN. No code deploy.

  3. "Need to chain multiple model calls with conditional logic..."
     → Prompt Flows (DAG-based orchestration in Bedrock).

  4. "Should we use Prompt Flows or Step Functions?"
     → Prompt Flows for GenAI-native pipelines (prompts, KBs, agents).
     → Step Functions for complex multi-service orchestration.

  5. "Compare same prompt across different models..."
     → Prompt variants. Multiple variants in one prompt, each with a different model.

TRAP ANSWERS:
  - "Store prompts in DynamoDB" → Bedrock Prompt Management is purpose-built.
  - "Use environment variables for prompt templates" → No versioning, no testing.
  - "Build custom orchestration in Lambda" → Prompt Flows handles this visually.
  - "Prompt Flows can replace Step Functions entirely" → Prompt Flows is GenAI-scoped.
    Step Functions is broader (200+ service integrations).
```

---

## Practice Questions — Prompt Management & Flows

### Question 5.1

```
A company has a team of prompt engineers who frequently iterate on prompt
templates. Currently, prompt changes require a developer to update code and
redeploy the application. This slows the iteration cycle.

What is the BEST solution to decouple prompt management from application deployment?

A) Store prompts in an S3 bucket and read them at runtime
B) Use Bedrock Prompt Management with prompt ARNs in the application code
C) Store prompts in AWS Systems Manager Parameter Store
D) Use environment variables with the prompt template text

ANSWER: B

EXPLANATION:
  B is correct: Bedrock Prompt Management stores prompts as first-class resources.
  Application references the prompt ARN + version. Prompt engineers edit prompts
  in the Bedrock console. When ready, they publish a new version. Application can
  be updated to reference the new version with a config change (not a code deploy).

  A is plausible but suboptimal: S3 can store prompts, but you lose version
  management, variant testing, built-in console editing, and model inference
  parameter bundling. It's a DIY solution when a managed one exists.

  C is wrong: Parameter Store can version strings but has no GenAI-specific
  features (no variant testing, no model selection, no inference params).

  D is wrong: Environment variables require redeployment to change. This is
  exactly the problem stated in the question.
```

### Question 5.2

```
A media company needs to build a content pipeline that:
1. Classifies incoming articles by topic
2. For sports articles: summarize with a specific tone
3. For news articles: extract key facts into bullet points
4. Save the processed output to S3

All steps use foundation models. Which AWS service is MOST appropriate?

A) AWS Step Functions with Lambda functions for each model call
B) Amazon Bedrock Prompt Flows
C) Amazon SageMaker Pipelines
D) AWS Glue workflow with Python shell jobs

ANSWER: B

EXPLANATION:
  B is correct: This is a GenAI-native pipeline. All steps involve model calls
  (classify, summarize, extract). Prompt Flows provides:
  - Input node → Prompt node (classify) → Condition node (topic routing) →
    Prompt node (summarize OR extract) → S3 node (save) → Output node
  - Visual builder. No orchestration code needed.
  - All nodes are GenAI-native. No Lambda wrappers required for model calls.

  A is wrong: Step Functions works but adds unnecessary complexity. Each model
  call needs a Lambda wrapper. No visual GenAI-specific builder. More operational
  overhead for a pipeline that's entirely GenAI operations.

  C is wrong: SageMaker Pipelines is for ML model TRAINING pipelines
  (data processing, training, evaluation, registration). Not for inference orchestration.

  D is wrong: Glue is for ETL/data processing. Not designed for GenAI orchestration.
```

### Question 5.3

```
A developer creates a prompt in Bedrock Prompt Management with two variants:
- "claude-variant" using Claude with temperature 0.3
- "titan-variant" using Titan with temperature 0.2

They test both variants in the console and decide the Claude variant performs
better. How should they deploy this prompt to production?

A) Set the claude-variant as default and deploy DRAFT to production
B) Create a numbered version, then reference the prompt ARN with version
   number in the application
C) Export the prompt to a JSON file and load it in the application
D) Copy the prompt text and hardcode it in the Lambda function

ANSWER: B

EXPLANATION:
  B is correct: Production deployments should ALWAYS use numbered (immutable)
  versions. Create a version → reference the prompt ARN with the version number
  in your application. This ensures the production prompt never changes
  unexpectedly. If you need to update, create a new version and update the
  reference.

  A is wrong: DRAFT is mutable. Anyone can edit it at any time. Using DRAFT
  in production means your production prompt could change without notice. This
  is the #1 prompt management mistake.

  C is wrong: Exporting to JSON loses the managed versioning, console testing,
  and ARN-based referencing that Prompt Management provides.

  D is wrong: This is exactly the anti-pattern the question describes — hardcoding
  prompts couples prompt changes to code deployments.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain WHY Prompt Management exists (prompts are first-class assets)
  □ Create a prompt with variables and variants
  □ Differentiate DRAFT (mutable) from numbered versions (immutable)
  □ Use prompt variants to test same template across different models
  □ Explain WHY Prompt Flows exist (visual GenAI pipeline orchestration)
  □ List 10 flow node types (Input, Prompt, Condition, KB, Agent, Lambda,
    S3, Lex, Iterator, Collector, Output)
  □ Build a flow with conditional routing
  □ Differentiate Prompt Flows vs Step Functions vs Lambda
  □ Invoke a flow via SDK (prepare → create alias → invoke_flow)
  □ Avoid the "DRAFT in production" antipattern
```

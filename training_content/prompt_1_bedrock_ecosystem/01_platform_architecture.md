# Section 1 — Bedrock Platform Architecture

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know SageMaker. Now learn why Bedrock exists alongside it.

---

## [CONCEPT] What Amazon Bedrock IS

```
CORE IDEA: Bedrock is a SERVERLESS service for accessing foundation models via API.

You do NOT:
  - Train models
  - Manage infrastructure
  - Provision GPUs
  - Handle model weights

You DO:
  - Call an API with a prompt
  - Get a response
  - Pay per token

Bedrock = Managed access to THIRD-PARTY and FIRST-PARTY foundation models
          through a UNIFIED API, with built-in safety, privacy, and orchestration.
```

---

## [WHY] Why Bedrock Exists Alongside SageMaker

```
THE PROBLEM BEDROCK SOLVES:
  Before Bedrock, using an FM on AWS meant:
    1. Download model weights (50-400 GB)
    2. Provision SageMaker endpoint (choose instance, configure autoscaling)
    3. Write model-specific inference code
    4. Manage infrastructure (patching, scaling, availability)
    5. Handle model updates yourself

  This is OVERKILL for most GenAI applications.
  Most developers want to CALL a model, not HOST a model.

BEDROCK'S VALUE PROPOSITION:
  ┌──────────────────────────────────────────────────────────┐
  │  Traditional ML (SageMaker)  │  GenAI Apps (Bedrock)     │
  │  ─────────────────────────── │ ─────────────────────────  │
  │  You own the model           │  Model is a service        │
  │  You manage infrastructure   │  Serverless, zero infra    │
  │  You handle scaling          │  Auto-scales               │
  │  One model per endpoint      │  20+ models via one API    │
  │  Full control                │  Managed convenience       │
  │  Custom training required    │  Pre-trained, ready to use │
  └──────────────────────────────────────────────────────────┘

WHEN SAGEMAKER STILL WINS:
  - Custom model training from scratch
  - Models not available on Bedrock (specialized architectures)
  - Need GPU-level control (custom CUDA kernels)
  - On-premises deployment (SageMaker Edge)
  - Full MLOps pipeline with Model Registry
```

---

## [ANALOGY] Bedrock as FM App Store vs SageMaker as ML Workshop

```
SAGEMAKER = A fully-equipped ML WORKSHOP.
  You bring raw materials (data), build from scratch (train models),
  have every tool available (GPUs, notebooks, pipelines),
  and maintain everything yourself (infrastructure, scaling, updates).
  Maximum control. Maximum responsibility.

BEDROCK = An APP STORE for foundation models.
  Browse available models. Pick one. Call it via API.
  The store handles hosting, scaling, updates, security.
  You build YOUR application on top. You never touch the model internals.

YOUR ML SPECIALTY BRIDGE:
  SageMaker endpoint = You deploy the model, you manage the endpoint.
  Bedrock API call = AWS manages everything, you just send requests.

  SageMaker is to EC2 as Bedrock is to Lambda.
  (Full control vs serverless convenience)
```

---

## [CONCEPT] Model Marketplace — Available Foundation Models

```
BEDROCK MODEL FAMILIES (as of 2026):

PROVIDER      │ MODELS                         │ STRENGTHS
══════════════│════════════════════════════════│══════════════════════════════
Anthropic     │ Claude Opus 4, Sonnet 4,       │ Best reasoning, coding, analysis
              │ Haiku 3.5                      │ Safety-focused, long context
──────────────│────────────────────────────────│──────────────────────────────
Amazon        │ Nova Micro, Lite, Pro, Premier │ Cost-effective, multimodal (Lite/Pro)
              │ Titan Text, Titan Embed        │ First-party, fully integrated
──────────────│────────────────────────────────│──────────────────────────────
Meta          │ Llama 3, Llama 3.1, Llama 3.2 │ Open weights, customizable
──────────────│────────────────────────────────│──────────────────────────────
Mistral AI    │ Mistral Large, Small, 8x7B    │ Efficient, multilingual
──────────────│────────────────────────────────│──────────────────────────────
Cohere        │ Command R/R+, Embed, Rerank   │ Enterprise RAG, embeddings
──────────────│────────────────────────────────│──────────────────────────────
Stability AI  │ Stable Diffusion XL, SD3      │ Image generation
──────────────│────────────────────────────────│──────────────────────────────
AI21 Labs     │ Jamba 1.5 Large/Mini          │ Long context, enterprise
──────────────│────────────────────────────────│──────────────────────────────

KEY INSIGHT: Bedrock provides access to RIVAL companies' models on ONE platform.
  → You can switch from Claude to Llama by changing ONE string (modelId).
  → No vendor lock-in at the model level.
```

---

## [HANDS-ON] Enable Model Access

```
BEFORE ANY API CALL WORKS, you must enable models:

CONSOLE:
  1. Amazon Bedrock → Model access → Manage model access
  2. Check the models you need (some are instant, some require approval)
  3. Wait for "Access granted" status
  4. Note: Some models require acceptance of an EULA (end-user license agreement)

CLI:
  Not available via CLI — model access enablement is console-only.
  This is intentional: it's a one-time governance decision, not an automation target.
```

```python
import boto3

# List available foundation models
bedrock = boto3.client("bedrock", region_name="us-east-1")

response = bedrock.list_foundation_models()
for model in response["modelSummaries"]:
    print(f"{model['modelId']:50s} | {model['providerName']:15s} | "
          f"Input: {model.get('inputModalities', [])} | "
          f"Output: {model.get('outputModalities', [])}")
```

```
[COMMON ERROR] AccessDeniedException on first API call.
  Symptom: "You don't have access to the model with the specified model ID."
  Root cause: Model access not enabled in console.
  Fix: Bedrock console → Model access → Enable the model.
  This is the #1 beginner mistake. Always enable model access first.

[COMMON ERROR] ResourceNotFoundException for model ID.
  Symptom: "Could not resolve the foundation model"
  Root cause: Model not available in the selected region.
  Fix: Check model availability per region. us-east-1 has the widest selection.
```

---

## [CONCEPT] Pricing Models — Three Tiers

```
TIER 1: ON-DEMAND (Default)
═══════════════════════════
  Pay per token. No commitment. No provisioning.
  Price = (input_tokens × input_price) + (output_tokens × output_price)

  MODEL                   │ INPUT (per 1M tokens) │ OUTPUT (per 1M tokens)
  ════════════════════════│═══════════════════════│════════════════════════
  Claude Haiku 3.5        │ $0.80                 │ $4.00
  Nova Micro              │ $0.035                │ $0.14
  Nova Lite               │ $0.06                 │ $0.24
  Nova Pro                │ $0.80                 │ $3.20
  Claude Sonnet 4         │ $3.00                 │ $15.00
  Claude Opus 4           │ $15.00                │ $75.00

  BEST FOR: Variable traffic, experimentation, low-to-medium volume.

TIER 2: PROVISIONED THROUGHPUT
══════════════════════════════
  Reserve dedicated model capacity. Pay by the hour, not per token.
  Guaranteed throughput (model units). No throttling.

  COMMITMENT: 1-month or 6-month terms.
  PRICING: Varies by model. Significant discount at volume.

  BEST FOR: High-volume production workloads with predictable traffic.
  WHEN: You're consistently spending $X,000+/month on on-demand.

TIER 3: BATCH INFERENCE
═══════════════════════
  Submit a batch of prompts. Get results later (not real-time).
  Up to 50% cheaper than on-demand.

  API: CreateModelInvocationJob
  Input: JSONL file in S3 (one request per line)
  Output: JSONL file in S3 (one response per line)

  BEST FOR: Non-real-time processing. Document summarization, report generation,
            data extraction at scale.
```

```
[EXAM RELEVANCE] Pricing tier decision tree:
  "Minimize cost for non-real-time processing" → Batch inference
  "Predictable high volume, guaranteed throughput" → Provisioned throughput
  "Variable traffic, getting started" → On-demand
  "Reduce cost with caching" → Prompt caching (90% cheaper for cached portion)
```

---

## [HANDS-ON] Batch Inference

```python
import boto3
import json

bedrock = boto3.client("bedrock", region_name="us-east-1")

# Step 1: Prepare JSONL input file in S3
# Each line is a complete invocation request:
# {"recordId": "1", "modelInput": {"messages": [...], "inferenceConfig": {...}}}

# Step 2: Create batch inference job
response = bedrock.create_model_invocation_job(
    jobName="weekly-summary-batch",
    modelId="anthropic.claude-sonnet-4-20250514-v1:0",
    roleArn="arn:aws:iam::123456789012:role/BedrockBatchRole",
    inputDataConfig={
        "s3InputDataConfig": {
            "s3Uri": "s3://my-bucket/batch-input/requests.jsonl",
            "s3InputFormat": "JSONL"
        }
    },
    outputDataConfig={
        "s3OutputDataConfig": {
            "s3Uri": "s3://my-bucket/batch-output/"
        }
    }
)

job_arn = response["jobArn"]
print(f"Batch job created: {job_arn}")

# Step 3: Check job status
status = bedrock.get_model_invocation_job(jobIdentifier=job_arn)
print(f"Status: {status['status']}")
# Statuses: Submitted → InProgress → Completed / Failed / Stopped
```

---

## [CONCEPT] Cross-Region Inference

```
PROBLEM: Your primary region (us-east-1) is throttled or unavailable.
  All your traffic goes to one region → single point of failure.

CROSS-REGION INFERENCE:
  Bedrock can automatically route requests to other regions.
  You call us-east-1, but Bedrock may serve from us-west-2 transparently.

HOW TO ENABLE:
  Use an "inference profile" instead of a direct model ID.
  Inference profiles define which regions can serve requests.

  SYSTEM-DEFINED PROFILES:
    us.anthropic.claude-sonnet-4-20250514-v1:0     → Routes across US regions
    eu.anthropic.claude-sonnet-4-20250514-v1:0     → Routes across EU regions

  APPLICATION-DEFINED PROFILES:
    You create custom profiles specifying exact regions.

BENEFITS:
  - Higher throughput (aggregate quota across regions)
  - Better availability (failover if one region is down)
  - Data residency compliance (EU profile stays in EU)

CONSTRAINTS:
  - Data may cross region boundaries (except within region-locked profiles)
  - Slightly higher latency for cross-region routing
  - Not all models support cross-region inference
```

```python
# Using cross-region inference — just change the modelId
bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")

response = bedrock_runtime.converse(
    # System-defined inference profile for US regions
    modelId="us.anthropic.claude-sonnet-4-20250514-v1:0",
    messages=[
        {"role": "user", "content": [{"text": "Explain cross-region inference"}]}
    ]
)
```

---

## [CONCEPT] The Two Bedrock Clients

```
CRITICAL DISTINCTION — two separate boto3 clients for Bedrock:

CLIENT 1: bedrock (Control Plane)
  boto3.client("bedrock")
  Purpose: MANAGE resources (create guardrails, list models, start batch jobs)
  Actions: create_guardrail, list_foundation_models, create_model_invocation_job
  Analogy: The AWS Console — administrative operations.

CLIENT 2: bedrock-runtime (Data Plane)
  boto3.client("bedrock-runtime")
  Purpose: INVOKE models (send prompts, get responses)
  Actions: converse, converse_stream, invoke_model, apply_guardrail
  Analogy: The API endpoint — runtime operations.

CLIENT 3: bedrock-agent (Agent Control Plane)
  boto3.client("bedrock-agent")
  Purpose: MANAGE agents and knowledge bases
  Actions: create_agent, create_knowledge_base, create_data_source

CLIENT 4: bedrock-agent-runtime (Agent Data Plane)
  boto3.client("bedrock-agent-runtime")
  Purpose: INVOKE agents and query knowledge bases
  Actions: invoke_agent, retrieve, retrieve_and_generate

MEMORY AID:
  No "runtime" suffix = management/creation (control plane)
  "runtime" suffix    = invocation/execution (data plane)
```

```
[COMMON ERROR] Using wrong client for the operation.
  Symptom: AttributeError — client has no method 'converse'
  Root cause: Used boto3.client("bedrock") instead of boto3.client("bedrock-runtime")
  Fix: converse/invoke_model → bedrock-runtime
       create_guardrail/list_models → bedrock
       create_agent/create_knowledge_base → bedrock-agent
       invoke_agent/retrieve → bedrock-agent-runtime
```

---

## Decision Matrix — Bedrock vs SageMaker

```
SCENARIO                              │ BEDROCK              │ SAGEMAKER
══════════════════════════════════════│══════════════════════│════════════════════
Call a pre-trained FM via API          │ ✅ Default choice     │ ❌ Overkill
Fine-tune an FM with your data         │ ✅ Bedrock fine-tune  │ ✅ More options
Train a model from scratch             │ ❌ Not supported      │ ✅ Only option
Use Claude, Llama, or Mistral          │ ✅ One API call       │ ⚠️ Deploy yourself
Need serverless (no infra)             │ ✅ Built-in           │ ⚠️ Serverless endpoints
Custom ML model (XGBoost, PyTorch)     │ ❌ FMs only           │ ✅ Any model
Import custom model weights            │ ✅ Custom Model Import│ ✅ BYO container
Production MLOps pipeline              │ ⚠️ Limited            │ ✅ Full MLOps
RAG with managed knowledge base        │ ✅ Bedrock KB         │ ❌ Build yourself
Agents with tool use                   │ ✅ Bedrock Agents     │ ❌ Build yourself
Content safety guardrails              │ ✅ Bedrock Guardrails │ ❌ Build yourself
On-premises/edge deployment            │ ❌ Cloud only         │ ✅ Edge Manager

EXAM SHORTCUT:
  "Simplest", "serverless", "fully managed" → Bedrock
  "Full control", "custom training", "MLOps" → SageMaker
  "Both FM access AND custom training" → Both (Bedrock for inference, SageMaker for training)
```

---

## [EXAM RELEVANCE] How Platform Architecture Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "A company wants to use Claude for a chatbot with MINIMAL operational overhead..."
     → Bedrock (serverless, no infrastructure)

  2. "An engineering team needs to process 100,000 documents overnight..."
     → Batch inference (CreateModelInvocationJob)

  3. "A company wants guaranteed throughput for a customer-facing chatbot..."
     → Provisioned throughput

  4. "Traffic is variable and unpredictable..."
     → On-demand pricing

  5. "A company needs to keep all data within the EU..."
     → Cross-region inference with EU inference profile

TRAP ANSWERS:
  - "Deploy on SageMaker endpoint" when Bedrock can do it → Bedrock is simpler
  - "Use InvokeModel API" when Converse API works → Converse is preferred
  - "Use on-demand" for predictable high volume → Provisioned is cheaper
  - "Single region" when high availability is needed → Cross-region inference
```

---

## Practice Questions — Platform Architecture

### Question 1.1

```
A company is building a customer support chatbot that needs to use Claude Sonnet 4
for answering questions. The application will have variable traffic with peak hours
in the morning and low traffic at night. They want to minimize operational complexity.

Which approach should they use?

A) Deploy Claude on a SageMaker real-time endpoint with auto-scaling
B) Use Amazon Bedrock with on-demand pricing and the Converse API
C) Use Amazon Bedrock with provisioned throughput
D) Use Amazon Bedrock batch inference to pre-generate responses

ANSWER: B

EXPLANATION:
  B is correct: On-demand + Converse API = serverless, auto-scales, pay-per-token,
  zero infrastructure. Perfect for variable traffic.

  A is wrong: SageMaker adds operational complexity (endpoint management, auto-scaling
  configuration). The question says "minimize operational complexity."

  C is wrong: Provisioned throughput requires commitment and is cost-effective only
  for high, predictable workloads. Variable traffic = on-demand.

  D is wrong: Batch inference is non-real-time. A chatbot requires real-time responses.
```

### Question 1.2

```
A data analytics company processes 500,000 financial documents weekly to extract key
metrics. The extraction doesn't need to be real-time — results are compiled into a
Monday morning report. They want to minimize cost.

Which approach should they use?

A) Amazon Bedrock with on-demand pricing, processing documents in a Lambda function
B) Amazon Bedrock batch inference with JSONL input files in S3
C) Amazon SageMaker batch transform job
D) Amazon Bedrock with provisioned throughput

ANSWER: B

EXPLANATION:
  B is correct: Batch inference = non-real-time, up to 50% cheaper than on-demand,
  processes JSONL from S3, perfect for weekly bulk processing.

  A is wrong: On-demand is more expensive than batch for this volume. Also,
  Lambda's 15-minute timeout may be insufficient for 500K documents.

  C is wrong: SageMaker batch transform requires you to deploy and manage a model.
  Bedrock batch inference is fully managed.

  D is wrong: Provisioned throughput is hourly billing — you'd pay for idle time
  between weekly runs. Batch inference only charges for processing.
```

### Question 1.3

```
A media company is deploying a GenAI chatbot for their European customers. EU data
protection regulations require that all data processing stays within EU boundaries.
They want to use Claude Sonnet 4.

Which configuration ensures compliance?

A) Deploy a SageMaker endpoint in eu-west-1 with a Claude model
B) Use Amazon Bedrock in us-east-1 with a VPC endpoint
C) Use Amazon Bedrock with an EU cross-region inference profile
D) Use Amazon Bedrock in eu-west-1 with on-demand pricing

ANSWER: C

EXPLANATION:
  C is correct: EU cross-region inference profile (eu.anthropic.claude-sonnet-4-20250514-v1:0)
  routes requests ONLY to EU regions, ensuring data residency compliance while
  providing high availability across EU regions.

  A is wrong: Claude is not self-deployed on SageMaker — it's only available via
  Bedrock API (or Anthropic's own API). This option isn't technically feasible.

  B is wrong: VPC endpoint controls network path, NOT data residency. Data still
  processes in us-east-1, which violates EU data requirements.

  D is wrong: Using Bedrock in eu-west-1 works for data residency but doesn't
  provide cross-region high availability. If eu-west-1 has an issue, the service
  is unavailable. The EU inference profile provides failover across EU regions.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain what Bedrock IS (serverless FM access) and what it is NOT (training platform)
  □ Articulate WHY Bedrock exists alongside SageMaker (convenience vs control)
  □ Use the "app store vs workshop" analogy
  □ Name the major model families available on Bedrock
  □ Choose the right pricing tier (on-demand / provisioned / batch)
  □ Explain cross-region inference and when to use EU/US profiles
  □ Distinguish the four boto3 Bedrock clients (bedrock, bedrock-runtime,
    bedrock-agent, bedrock-agent-runtime)
  □ Apply the Bedrock vs SageMaker decision matrix in exam scenarios
```

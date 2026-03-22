# Domain 1: Foundation Model Integration, Data Management, and Compliance

**AIP-C01 Study Guide — Dr. Priya Ramanathan**

> **Domain Weight**: 31% (~20 of 65 scored questions)
> **Tasks**: 1.1–1.6 | **Skills**: 25+
> **Target Audience**: Professional-level (2+ years AWS, 1+ year GenAI hands-on)

---

## SECTION 1: DOMAIN OVERVIEW
*Lines: ~100 | Priority: Read first*

### Domain Scope

Domain 1 is the **largest single domain** on the AIP-C01 exam. At 31%, it accounts for roughly 20 of the 65 scored questions. This domain tests your ability to design, build, and operate generative AI solutions using AWS services — from selecting the right foundation model to building production-grade RAG pipelines.

### Task-to-Skill Dependency Map

```
DOMAIN 1 TASK DEPENDENCY MAP
==============================

Task 1.1: Architectural Design
  ├── Bedrock vs SageMaker selection
  ├── Reference architecture patterns
  └── POC methodology
       │
       v
Task 1.2: FM Selection & Configuration ◄──── CENTRAL HUB
  ├── Model ecosystem knowledge
  ├── Converse API / inference parameters
  ├── Customization spectrum (fine-tuning → prompt engineering)
  └── Pricing models
       │
       ├──────────────────┐
       v                  v
Task 1.3: Data Pipelines  Task 1.6: Prompt Engineering
  ├── Glue Data Quality     ├── Techniques (zero/few-shot, CoT)
  ├── Textract/Comprehend    ├── Prompt Management & Flows
  └── Input formatting       └── Context management
       │
       v
Task 1.4: Vector Stores
  ├── OpenSearch Serverless / Aurora pgvector
  ├── Metadata filtering (access control)
  └── Embedding dimensions
       │
       v
Task 1.5: Retrieval Mechanisms
  ├── Chunking strategies
  ├── Hybrid search (semantic + keyword)
  └── RetrieveAndGenerate API
```

### Study Priority Ranking

| Priority | Task | Topic | Weight Estimate | Reason |
|----------|------|-------|-----------------|--------|
| 1 | 1.2 | FM Selection & Configuration | ~5 questions | Foundational knowledge for every other task |
| 2 | 1.5 | Retrieval Mechanisms | ~4 questions | RAG is heavily tested |
| 3 | 1.4 | Vector Stores | ~3 questions | Tightly coupled with retrieval |
| 4 | 1.1 | Architectural Design | ~3 questions | Service selection scenarios |
| 5 | 1.6 | Prompt Engineering | ~3 questions | Technique selection + governance |
| 6 | 1.3 | Data Pipelines | ~2 questions | Preprocessing and validation |

### Prerequisite Checklist

- [ ] Understand core ML concepts (supervised, unsupervised, reinforcement learning)
- [ ] Comfortable with Python and boto3 SDK
- [ ] Familiar with AWS networking (VPC, endpoints), IAM, S3, Lambda
- [ ] Conceptual understanding of transformers, embeddings, and tokenization
- [ ] Basic knowledge of REST APIs and JSON

---

## SECTION 2: ARCHITECTURAL DESIGN FOR GENAI (Task 1.1)
*Lines: ~200 | Skills: 02, 10*

### Bedrock vs SageMaker vs Custom Decision Framework

```
PLATFORM SELECTION DECISION TREE
==================================

Need GenAI capabilities?
  │
  ├── Want serverless, minimal ops? ──────────► Amazon Bedrock
  │     - Managed API access to FMs
  │     - Pay-per-token pricing
  │     - Built-in KB, Agents, Guardrails
  │     - Limited model customization control
  │
  ├── Need full model control? ───────────────► Amazon SageMaker
  │     - Host any model (open-source or custom)
  │     - Full control over training and inference
  │     - Custom containers, instance types
  │     - You manage infrastructure
  │
  └── Need a purpose-built coding assistant? ──► Amazon Q Developer
        - IDE integration
        - Code completion, generation, security scan
        - Customization with internal code repos
```

| Criterion | Bedrock | SageMaker | Custom (EC2/ECS) |
|---|---|---|---|
| **Ops overhead** | Minimal (serverless) | Medium (managed instances) | High (DIY) |
| **Model access** | Curated marketplace | 400+ via JumpStart + any custom | Anything |
| **Fine-tuning** | Limited (supported models only) | Full control (any method) | Full control |
| **Scaling** | Automatic | Manual/auto-scaling policies | Manual |
| **Cost model** | Pay-per-token or provisioned | Pay-per-instance-hour | Pay-per-instance-hour |
| **Best for** | Most GenAI apps | ML teams needing control | Extreme customization |

**[EXAM TIP]** "Simplest approach," "least operational overhead," "fastest time to market" → **Bedrock**. "Full control over training," "custom inference logic," "host open-source models" → **SageMaker**. The exam almost always prefers the managed service.

### Reference Architecture Patterns

#### Pattern 1: Simple Q&A Application
```
USER → API Gateway → Lambda → Bedrock Runtime → Response
         │                        │
         └── CloudWatch ◄─────────┘
              (Logging)
```

#### Pattern 2: RAG Application
```
USER → API Gateway → Lambda → Bedrock Knowledge Base
                                    │
                              ┌─────┴─────┐
                              │            │
                    OpenSearch Serverless   S3
                    (Vector Store)         (Source Documents)
                              │
                    Bedrock Runtime (Generate answer with context)
                              │
                         Response with Citations
```

#### Pattern 3: Conversational Agent
```
USER → API Gateway → Lambda → Bedrock Agent
                                   │
                        ┌──────────┼──────────┐
                        │          │          │
                  Knowledge    Action      Return of
                  Base         Groups      Control
                  (RAG)     (Lambda fns)  (Human review)
```

#### Pattern 4: Multi-Model Pipeline (Cost-Optimized)
```
Input → Bedrock (Classify)  → Bedrock (Generate)    → Bedrock (Summarize) → Output
        (Haiku — fast/cheap)  (Sonnet — high quality)  (Haiku — fast/cheap)
```

**[PRODUCTION INSIGHT]** Multi-model pipelines saved one of my enterprise clients 60% on inference costs. Use a smaller, cheaper model for classification and routing tasks, and reserve expensive models for tasks that genuinely need them.

### Well-Architected GenAI Lens Pillars

| Pillar | GenAI Considerations |
|---|---|
| **Operational Excellence** | Prompt versioning, model evaluation pipelines, A/B testing |
| **Security** | VPC endpoints for Bedrock, KMS encryption, no data leaking to training |
| **Reliability** | Circuit breaker patterns, cross-region inference, graceful degradation |
| **Performance** | Provisioned throughput, caching, model selection by latency |
| **Cost Optimization** | Multi-model routing, batch inference, right-size provisioned throughput |
| **Sustainability** | Efficient models (smaller when possible), batch processing off-peak |

### POC Methodology

```
POC → PRODUCTION PIPELINE
===========================

Step 1: PLAYGROUND (Hours)
  - Test prompts in Bedrock console
  - Compare models side-by-side
  - Establish baseline quality

Step 2: PROTOTYPE (Days)
  - Build Lambda + Bedrock integration
  - Implement basic RAG if needed
  - Collect quality metrics

Step 3: LOAD TEST (Days)
  - Simulate production traffic patterns
  - Measure latency (P50, P95, P99)
  - Identify throttling thresholds

Step 4: COST ESTIMATE (Hours)
  - Token consumption analysis
  - On-demand vs provisioned throughput comparison
  - Project monthly cost at expected scale

Step 5: GO/NO-GO DECISION
  - Quality meets acceptance criteria?
  - Latency within SLA?
  - Cost within budget?
  - Security review passed?
```

**[EXAM TIP]** POC questions test whether you understand the progression from experimentation to production. The exam expects you to recommend starting simple (Bedrock playground) and scaling up — not jumping directly to SageMaker training jobs.

### Practice Questions — Task 1.1

**Q1.** A company wants to build a customer-facing chatbot that answers questions from their product documentation. They want the simplest approach with the lowest operational overhead. Which architecture should they use?

A) Deploy an open-source LLM on SageMaker with a custom inference endpoint
B) Use Amazon Bedrock Knowledge Base with OpenSearch Serverless as the vector store
C) Build a custom RAG solution using EC2, Elasticsearch, and a fine-tuned model
D) Use Amazon Comprehend for question answering with custom classifiers

**Answer: B.** Bedrock Knowledge Base provides a fully managed RAG solution. It handles document ingestion, chunking, embedding, vector storage (via OpenSearch Serverless), and retrieval — all serverless with minimal operational overhead. Option A requires managing SageMaker instances. Option C requires managing all infrastructure. Option D is not a generative AI solution.

---

**Q2.** A startup is prototyping a GenAI feature and wants to test different foundation models quickly. They have no ML engineering team. What should they use first?

A) SageMaker JumpStart to deploy and compare models
B) The Amazon Bedrock console playground to compare model outputs
C) AWS Trainium instances with custom training scripts
D) Amazon Q Developer for code generation

**Answer: B.** The Bedrock console playground allows non-ML engineers to test prompts against multiple foundation models with zero infrastructure setup. SageMaker JumpStart (A) requires more ML knowledge. Trainium (C) is for training, not prototyping. Amazon Q (D) is for code assistance, not general GenAI prototyping.

---

**Q3.** An enterprise needs to ensure their GenAI application continues operating during regional service disruptions. Which approach provides the most resilient architecture?

A) Deploy the model on SageMaker in multiple regions with Route 53 failover
B) Use Bedrock cross-region inference profiles with circuit breaker patterns via Step Functions
C) Cache all possible responses in ElastiCache to serve when Bedrock is unavailable
D) Use a third-party model API as a backup to Bedrock

**Answer: B.** Cross-region inference profiles allow Bedrock to route requests to healthy regions automatically. Combined with Step Functions circuit breaker patterns (retry/catch logic with fallback states), this provides AWS-native resilience. Option A works but has much higher operational overhead. Options C and D are incomplete solutions.

---

**Q4.** A company is building a GenAI pipeline that classifies incoming support tickets, generates a response, and then summarizes the interaction for records. Which architecture pattern optimizes cost?

A) Use Claude 3.5 Sonnet for all three steps
B) Use a multi-model pipeline: Haiku for classification, Sonnet for response generation, Haiku for summarization
C) Fine-tune a single model to handle all three tasks
D) Use SageMaker to host a single model that handles all tasks

**Answer: B.** Multi-model pipelines route each task to the most cost-effective model. Classification and summarization are simpler tasks suited for a smaller, cheaper model (Haiku), while response generation benefits from a higher-quality model (Sonnet). This can reduce costs by 60% compared to using the expensive model for everything.

---

## SECTION 3: SELECTING AND CONFIGURING FOUNDATION MODELS (Task 1.2)
*Lines: ~350 | Skills: 02, 04*

### Bedrock Model Ecosystem

| Provider | Model Family | Type | Context Window | Fine-Tune | Best For |
|---|---|---|---|---|---|
| **Anthropic** | Claude 3.5 Sonnet | Text + Vision | 200K | No | Highest quality reasoning, analysis |
| **Anthropic** | Claude 3 Haiku | Text + Vision | 200K | No | Fast, cost-effective tasks |
| **Meta** | Llama 3.1 (8B/70B/405B) | Text | 128K | Yes (SageMaker) | Open-source, customizable |
| **Amazon** | Titan Text Express/Lite | Text | 8K | Yes | General purpose, AWS-native |
| **Amazon** | Titan Embeddings V2 | Embeddings | 8192 tokens | No | Vector search (default for KB) |
| **Amazon** | Titan Image Generator | Image | N/A | Yes | Image generation with watermark |
| **Amazon** | Titan Multimodal Embeddings | Embed (text+image) | 128 + image | No | Cross-modal search |
| **Cohere** | Command R/R+ | Text | 128K | Yes | RAG-optimized generation |
| **Cohere** | Embed (English/Multilingual) | Embeddings | 512 tokens | No | Multilingual embeddings |
| **AI21 Labs** | Jamba-Instruct | Text | 256K | No | Long-context workloads |
| **Stability AI** | Stable Diffusion XL | Image | N/A | Yes | Image generation |
| **Mistral** | Mistral Large/Small | Text | 32K | No | European compliance, efficiency |

### Architecture Types

| Architecture | Models | Best For | Exam Examples |
|---|---|---|---|
| **Encoder-only** | BERT, RoBERTa | Classification, NER, embeddings | "Classify sentiment" → encoder-only |
| **Decoder-only** | GPT, Claude, Llama, Titan Text | Text generation, chat, reasoning | "Generate a response" → decoder-only |
| **Encoder-decoder** | T5, BART | Translation, summarization with input | "Translate document" → encoder-decoder |

**[EXAM TIP]** Most Bedrock models are **decoder-only** (text generation). The exam tests whether you know that embedding models use encoder architectures and generation models use decoder architectures.

### Model Selection Decision Tree

```
MODEL SELECTION DECISION TREE
================================

What's your primary use case?
  │
  ├── Text Generation / Chat / Reasoning
  │     ├── Need highest quality? ──────► Claude 3.5 Sonnet
  │     ├── Need speed + low cost? ─────► Claude 3 Haiku
  │     ├── Need open-source? ──────────► Llama 3.1
  │     ├── Need RAG-optimized? ────────► Cohere Command R+
  │     ├── Need AWS-native? ───────────► Amazon Titan Text
  │     └── Need EU data residency? ────► Mistral Large
  │
  ├── Embeddings (Vector Search)
  │     ├── English text? ──────────────► Titan Embeddings V2 (default)
  │     ├── Multilingual? ─────────────► Cohere Embed Multilingual
  │     └── Text + Images? ────────────► Titan Multimodal Embeddings
  │
  ├── Image Generation
  │     ├── Need AI watermarking? ──────► Titan Image Generator
  │     └── Need photorealistic? ───────► Stable Diffusion XL
  │
  └── Code Assistance
        └── ─────────────────────────────► Amazon Q Developer
```

### Converse API — The Unified Interface

The Converse API is the **recommended** way to interact with Bedrock models. It provides a unified interface across all supported models.

```python
import boto3

bedrock = boto3.client("bedrock-runtime")

# Converse API — works with ANY supported model
response = bedrock.converse(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[
        {
            "role": "user",
            "content": [{"text": "Explain the differences between RAG and fine-tuning."}]
        }
    ],
    inferenceConfig={
        "maxTokens": 1024,
        "temperature": 0.3,
        "topP": 0.9
    },
    system=[{"text": "You are a helpful AWS solutions architect."}]
)

print(response["output"]["message"]["content"][0]["text"])
print(f"Input tokens: {response['usage']['inputTokens']}")
print(f"Output tokens: {response['usage']['outputTokens']}")
```

**Converse vs InvokeModel:**

| Feature | Converse API | InvokeModel API |
|---|---|---|
| **Interface** | Unified across models | Model-specific JSON body |
| **Multimodal** | Native support | Manual base64 encoding |
| **Streaming** | `ConverseStream` | `InvokeModelWithResponseStream` |
| **Recommended** | **Yes** (use this) | Legacy/advanced cases only |
| **Tool use** | Native tool definition | Manual implementation |

**[EXAM TIP]** When the exam asks about calling a Bedrock model, the answer is almost always the **Converse API** unless the question specifically mentions a model-specific feature. Converse = unified, portable, recommended.

### Cross-Region Inference

```
CROSS-REGION INFERENCE
========================

System-defined profiles:
  - AWS manages routing automatically
  - Transparent failover for availability

Application inference profiles:
  - You choose specific regions for routing
  - Control data residency (e.g., EU-only)
  - Specify allowed regions for compliance
```

| Scenario | Solution |
|---|---|
| Model not in your region | Cross-Region Inference profile |
| Regional outage resilience | Inference profile with multi-region |
| Data must stay in EU | Application inference profile (EU regions only) |
| Capacity issues | System-defined profile for auto-failover |

**[EXAM TIP]** Cross-Region Inference is the **managed** answer for model availability issues. Do NOT suggest deploying on SageMaker in another region if Bedrock inference profiles can solve it.

### Graceful Degradation and Circuit Breaker

```
GRACEFUL DEGRADATION HIERARCHY
================================

Level 1: Switch to backup model via inference profile
Level 2: Fall back to smaller model (Haiku instead of Sonnet)
Level 3: Return cached or pre-computed answers
Level 4: Static "service limited" response + queue for async
```

**Circuit Breaker Implementation:**
- **Step Functions** (AWS-native): retry/catch with `maxAttempts`, `backoffRate`, fallback state
- Triggers: `ThrottlingException` rate > threshold, `ModelTimeoutException` count > N
- **[EXAM TIP]** "Ensure continuous operation during disruptions" → Circuit breaker + Cross-Region Inference profiles.

### Customization Spectrum

```
CUSTOMIZATION DECISION HIERARCHY
===================================
(Ordered from simplest/cheapest to most complex/expensive)

1. PROMPT ENGINEERING  ← START HERE ALWAYS
   Cost: $ | No model changes | Minutes to iterate
   When: First approach for ANY GenAI task

2. RAG (Retrieval-Augmented Generation)
   Cost: $ | Retrieval + inference costs
   When: Need current/proprietary knowledge, reduce hallucinations

3. PEFT / LoRA / QLoRA
   Cost: $$ | Update small parameter subset
   When: Limited data/compute, need task adaptation
   AWS: SageMaker JumpStart (LoRA), Bedrock (some models)

4. FINE-TUNING
   Cost: $$$ | Update all or many parameters
   When: Need deep behavior change (tone, format, domain)
   AWS: Bedrock (CreateModelCustomizationJob), SageMaker

5. CONTINUED PRE-TRAINING
   Cost: $$$$ | Extend model knowledge base
   When: Deep domain adaptation (medical, legal, financial)
   AWS: Bedrock (selected models), SageMaker

6. PRE-TRAINING FROM SCRATCH
   Cost: $$$$$ | Train entire model
   When: Almost never — requires massive data and compute
   AWS: SageMaker HyperPod + Trainium
```

**[EXAM TIP]** The exam LOVES asking "which approach should you use?" The hierarchy is: **Prompt Engineering → RAG → Fine-tuning → Continued pre-training**. ALWAYS pick the simplest/cheapest approach that meets requirements.

**[TRAP]** "The model doesn't know about our internal products" → RAG (not fine-tuning). "The model's tone doesn't match our brand" → Fine-tuning (not RAG). Knowledge vs behavior — know the difference.

### Bedrock Fine-Tuning

```python
bedrock = boto3.client("bedrock")

response = bedrock.create_model_customization_job(
    jobName="my-fine-tune-job",
    customModelName="my-custom-model",
    roleArn="arn:aws:iam::ACCOUNT:role/BedrockFineTuneRole",
    baseModelIdentifier="amazon.titan-text-express-v1",
    trainingDataConfig={
        "s3Uri": "s3://my-bucket/training/data.jsonl"
    },
    outputDataConfig={
        "s3Uri": "s3://my-bucket/output/"
    },
    hyperParameters={
        "epochCount": "3",
        "batchSize": "8",
        "learningRate": "0.00001"
    }
)
```

| Hyperparameter | Description | Typical Range |
|---|---|---|
| epochCount | Training passes over data | 1–10 |
| batchSize | Examples per gradient update | 1–64 |
| learningRate | Step size for weight updates | 1e-6 to 1e-4 |
| warmupSteps | Gradual learning rate increase | 0–100 |

**[EXAM TIP]** Your custom model data **NEVER leaves your account** and is **NEVER used to train other models**. This is a critical security/privacy point the exam tests.

### LoRA and QLoRA

```
LoRA (Low-Rank Adaptation)
===========================
- Freeze original model weights (W)
- Add small trainable matrices (A × B) alongside W
- A: d × r,  B: r × d  where r << d (rank is small)
- Only train A and B — fraction of total parameters
- Multiple LoRA adapters can share one base model

QLoRA = Quantized base (4-bit) + LoRA adapters (16-bit)
- Base model compressed to 4-bit (75% memory reduction)
- Fine-tune 65B models on a single GPU
- Minimal quality loss vs full fine-tuning
```

**[EXAM TIP]** LoRA/QLoRA is the answer for "limited compute budget," "fine-tune efficiently," or "deploy multiple task-specific models from one base."

### Inference Parameters

| Parameter | Range | Effect | Guidance |
|---|---|---|---|
| **temperature** | 0.0–1.0 | Controls randomness | 0 = deterministic (factual). 0.7–1.0 = creative |
| **topP** | 0.0–1.0 | Nucleus sampling threshold | 0.9 default. Lower = more focused |
| **topK** | 1–500 | Limits to top K tokens | Model-specific defaults |
| **maxTokens** | 1–max | Maximum output length | Set to control cost and response length |
| **stopSequences** | strings | Stop generation triggers | Use for structured output parsing |

**[TRAP]** Temperature and topP **both** control randomness. Adjusting both simultaneously has unpredictable effects. Best practice: adjust one, leave the other at default.

### Pricing Models

| Model | Mechanism | Best For | Exam Trigger Phrase |
|---|---|---|---|
| **On-Demand** | Pay per input/output token | Variable workloads, dev/test | "Unpredictable traffic" |
| **Provisioned Throughput** | Reserved model units (1-mo or 6-mo) | Production with predictable traffic | "Consistent latency," "guaranteed throughput" |
| **Batch Inference** | Async bulk processing (up to 50% savings) | Offline processing at scale | "Process 10,000 documents," "overnight" |

**[EXAM TIP]** Output tokens cost 3–5× more than input tokens. This is why concise prompts and controlling `maxTokens` matters for cost.

### SageMaker Training Options

| Service | Use Case | Exam Trigger |
|---|---|---|
| **SageMaker JumpStart** | One-click deploy/fine-tune of 400+ models | "Pre-built models," "quick deployment" |
| **SageMaker HyperPod** | Distributed training clusters at scale | "Train from scratch," "large-scale training" |
| **Trainium (trn1)** | Cost-optimized training (50% savings vs GPU) | "Reduce training costs" |
| **Inferentia (inf2)** | Cost-optimized inference | "Reduce inference costs" |

**[EXAM TIP]** **Trainium = TRAINING. Inferentia = INFERENCE.** The exam tests this distinction. Don't mix them up.

### Model Evaluation

| Method | Tool | When to Use |
|---|---|---|
| **Automatic metrics** | Bedrock Model Evaluation | ROUGE, BLEU, BERTScore, toxicity |
| **Human evaluation** | Bedrock Model Evaluation | Subjective quality, preference ranking |
| **A/B testing** | SageMaker Production Variants | Compare models in production traffic |

**[EXAM TIP]** Bedrock Model Evaluation supports both automatic AND human evaluation workflows. It's the AWS-native answer for "how to compare foundation models."

### Practice Questions — Task 1.2

**Q1.** A company needs to integrate a foundation model for their customer service chatbot. The model must support tool use (calling external APIs), handle conversation history, and work with multiple model providers without code changes. Which API should they use?

A) InvokeModel with provider-specific JSON payloads
B) The Converse API with tool definitions
C) Amazon Bedrock Agents with action groups
D) SageMaker real-time inference endpoints

**Answer: B.** The Converse API provides a unified interface across all Bedrock models with native support for tool use, conversation history, and streaming. Switching model providers requires only changing the `modelId` parameter. While Bedrock Agents (C) also support tool use, the question specifically asks about an API that works with multiple providers without code changes, pointing to Converse.

---

**Q2.** A financial services company wants to adapt a foundation model to understand their proprietary financial terminology and produce reports in their specific corporate format. Their training dataset has only 500 labeled examples. Which customization approach is most appropriate?

A) Continued pre-training with unlabeled financial documents
B) Full fine-tuning using SageMaker with their 500 examples
C) LoRA fine-tuning through SageMaker JumpStart
D) Prompt engineering with few-shot examples

**Answer: C.** With only 500 labeled examples and a need for both domain terminology and format adaptation, LoRA fine-tuning is the best fit. It's efficient with limited data and compute. Full fine-tuning (B) with 500 examples risks overfitting. Continued pre-training (A) works with unlabeled data for terminology but doesn't address format. Prompt engineering (D) may not achieve the deep format consistency needed.

---

**Q3.** An application needs to generate deterministic, reproducible outputs for a compliance audit trail. Which inference parameter configuration should be used?

A) temperature=0.7, topP=0.9
B) temperature=0, topK=1
C) temperature=1.0, topP=1.0
D) temperature=0.5, topK=250

**Answer: B.** Temperature=0 with topK=1 produces the most deterministic output possible — always selecting the highest-probability token. This is essential for compliance scenarios where reproducibility is required. Higher temperature (A, C, D) introduces randomness.

---

**Q4.** A media company has a production GenAI application with predictable daily traffic of 50,000 requests. They need consistent sub-second latency. How should they optimize their Bedrock usage?

A) Use on-demand pricing and scale with Lambda concurrency
B) Purchase Provisioned Throughput with a 1-month commitment
C) Use batch inference to process requests in bulk
D) Deploy the model on SageMaker with auto-scaling

**Answer: B.** Provisioned Throughput reserves dedicated model capacity, guaranteeing consistent latency for predictable workloads. On-demand (A) can have variable latency under load. Batch inference (C) is for offline processing, not real-time. SageMaker (D) adds unnecessary operational overhead when Bedrock can meet the requirements.

---

**Q5.** A company is building a multilingual customer support system that needs to create vector embeddings for documents in 15 languages. Which embedding model should they use on Bedrock?

A) Amazon Titan Embeddings V2
B) Amazon Titan Multimodal Embeddings
C) Cohere Embed Multilingual
D) Cohere Embed English

**Answer: C.** Cohere Embed Multilingual supports 100+ languages, making it the right choice for a multilingual use case. Titan Embeddings V2 (A) is general-purpose but optimized for English. Titan Multimodal (B) is for text + image search. Cohere English (D) only supports English.

---

## SECTION 4: DATA VALIDATION AND PROCESSING PIPELINES (Task 1.3)
*Lines: ~150 | Skill: 01*

### Data Validation Services

| Service | Purpose | Use When |
|---|---|---|
| **AWS Glue Data Quality** | Automated rule-based data quality checks | Validating training data at scale |
| **SageMaker Data Wrangler** | Visual data prep and transformation | Interactive data exploration and cleaning |
| **Lambda (custom)** | Custom validation logic | Format checks, token-limit filtering |
| **CloudWatch** | Data quality metrics and alerting | Monitoring pipeline health |

### Glue Data Quality Rules

```
GLUE DATA QUALITY
===================

Define rules: completeness, uniqueness, format, range, custom expressions
Run as Glue ETL job step or standalone evaluation
Outputs quality score and rule pass/fail per record

EXAMPLE RULES:
  Completeness("prompt") >= 0.99        → 99% of rows have prompt field
  ColumnLength("prompt") > 10           → Prompts are meaningful length
  CustomSql("SELECT COUNT(*) FROM primary
             WHERE token_count > 8192") = 0  → No oversized inputs
```

**[EXAM TIP]** "Automated data quality rules at scale" → AWS Glue Data Quality. Know that it integrates directly into Glue ETL pipelines.

### Multimodal Data Processing Pipeline

```
MULTIMODAL PIPELINE
=====================

Documents (S3) ─→ Textract (extract text)    ─→ Comprehend (entities, language)
Audio (S3)     ─→ Transcribe (speech-to-text)  ├→ Validation (Lambda)
Images (S3)    ─→ Rekognition (labels)         ├→ Format (JSONL/JSON)
                                                └→ FM Inference (Bedrock)
```

**[EXAM TIP]** ALWAYS use purpose-built AI services (Textract, Comprehend, Transcribe) **BEFORE** sending data to foundation models. This is a repeated exam pattern:
- **PDF/images** → Textract first, then Bedrock
- **Audio** → Transcribe first, then Bedrock
- **Entity extraction** → Comprehend first (or alongside)
- **Content moderation** → Rekognition first, not Bedrock

### Training Data Format Requirements

```
TRAINING DATA VALIDATION CHECKLIST
=====================================

Format:   JSONL — one JSON object per line
          {"prompt": "...", "completion": "..."}

Validate:
  ✓ Encoding: UTF-8
  ✓ Field presence: all required fields exist
  ✓ Token count: each example within model limits
  ✓ No PII: run Comprehend PII detection
  ✓ No duplicates: deduplicate before training
  ✓ Balanced classes: check label distribution
```

### Input Formatting for Genai

**Converse API (Recommended):**
```python
messages = [
    {"role": "user", "content": [{"text": "Summarize this document."}]}
]
# Unified JSON structure — same across all models
```

**InvokeModel (Legacy — model-specific):**
```python
# Each model has a different body format
# Claude: {"anthropic_version": "...", "messages": [...]}
# Titan:  {"inputText": "...", "textGenerationConfig": {...}}
# Llama:  {"prompt": "...", "temperature": ...}
```

**[TRAP]** The exam may present InvokeModel with the wrong JSON body format for a given model. Remember: Converse API avoids this problem entirely with its unified interface.

### Practice Questions — Task 1.3

**Q1.** A company needs to process thousands of scanned contract PDFs to extract key terms and feed them into a foundation model for analysis. Which pipeline is most appropriate?

A) Upload PDFs directly to Bedrock for analysis using Claude's vision capabilities
B) Use Amazon Textract to extract text, Amazon Comprehend for entity extraction, then send structured data to Bedrock
C) Use AWS Glue to parse PDF files and send raw text to Bedrock
D) Use Amazon Rekognition to read text from scanned documents

**Answer: B.** The recommended pattern is to use purpose-built AI services first: Textract for text extraction from documents, Comprehend for entity recognition, and then Bedrock for analysis of the structured, enriched data. While Claude has vision capabilities (A), processing thousands of documents this way would be costly and less structured. Glue (C) cannot parse PDFs natively. Rekognition (D) is for image analysis, not document text extraction.

---

**Q2.** A data engineering team is preparing a training dataset for fine-tuning a Bedrock model. They need to ensure data quality at scale with automated rules that check for completeness, proper formatting, and token length limits. Which service should they use?

A) Amazon SageMaker Data Wrangler
B) AWS Glue Data Quality
C) Amazon Comprehend custom classification
D) AWS Lambda with custom validation scripts

**Answer: B.** AWS Glue Data Quality provides automated rule-based data quality checks that can enforce completeness, format, and custom SQL conditions (like token length) at scale within Glue ETL pipelines. Data Wrangler (A) is for interactive exploration, not automated pipeline checks. Comprehend (C) is for NLP tasks. Lambda (D) works but requires custom engineering that Glue Data Quality provides out-of-box.

---

**Q3.** An application receives audio customer calls that need to be analyzed by a foundation model to extract action items. What is the correct processing order?

A) Send audio directly to Bedrock with a multimodal model
B) Use Amazon Transcribe to convert audio to text, then send text to Bedrock
C) Use Amazon Polly to process the audio, then send to Bedrock
D) Store audio in S3 and configure a Bedrock Knowledge Base to index audio files

**Answer: B.** Audio must first be converted to text using Amazon Transcribe (purpose-built service for speech-to-text), then the text transcript is sent to Bedrock for analysis. Bedrock (A) does not accept raw audio input. Polly (C) converts text to speech (the opposite direction). Knowledge Bases (D) do not natively index audio files.

---

## SECTION 5: VECTOR STORE SOLUTIONS (Task 1.4)
*Lines: ~200 | Skill: 03*

### Vector Database Comparison

| Vector Store | Type | Algorithm | Bedrock KB Integration | Best For |
|---|---|---|---|---|
| **OpenSearch Serverless** | Managed | HNSW, FAISS | **Default** (native) | Most Bedrock KB deployments |
| **Aurora PostgreSQL (pgvector)** | Managed | IVFFlat, HNSW | Supported | Already running Aurora |
| **Pinecone** | SaaS | Proprietary | Supported | Fully managed, no-ops |
| **Redis Enterprise** | Managed | HNSW | Supported | Low-latency, real-time |
| **MongoDB Atlas** | SaaS | Proprietary | Supported | Document-centric workloads |

**[EXAM TIP]** OpenSearch Serverless with `VECTORSEARCH` collection type is the **default and recommended** vector store for Bedrock Knowledge Bases. Unless there's a specific reason to use something else, choose OpenSearch Serverless.

### HNSW vs IVFFlat

| Algorithm | Accuracy | Speed | Memory | Build Time | Best For |
|---|---|---|---|---|---|
| **HNSW** | Higher | Faster queries | More memory | Slower build | Production (recommended) |
| **IVFFlat** | Lower | Slower queries | Less memory | Faster build | Cost-constrained, prototype |

### Embedding Models and Dimension Trade-offs

| Model | Dimensions | Max Input | Best For |
|---|---|---|---|
| **Titan Embeddings V2** | 256 / 512 / 1024 | 8192 tokens | General purpose (**default for KB**) |
| **Titan Multimodal Embeddings** | 256 / 384 / 1024 | 128 tokens + image | Text + image search |
| **Cohere Embed English** | 1024 | 512 tokens | English text |
| **Cohere Embed Multilingual** | 1024 | 512 tokens | 100+ languages |

```
DIMENSION SELECTION GUIDE
===========================

Higher dimensions (1024):
  + More precise similarity matching
  + Better for large, diverse datasets
  - More storage cost, slower search

Lower dimensions (256):
  + Faster search, lower storage cost
  - Less precise for subtle differences
  + Good for smaller datasets

Rule: Cost/performance concern → lower dimensions
      Accuracy/quality concern → higher dimensions
```

### Metadata Filtering for Access Control

```python
# Metadata filtering — document-level access control in RAG
response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId="KB_ID",
    retrievalQuery={"text": "What is the SLA for enterprise tier?"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "filter": {
                "andAll": [
                    {"equals": {"key": "department", "value": "legal"}},
                    {"equals": {"key": "doc_type", "value": "contract"}}
                ]
            }
        }
    }
)
```

**[EXAM TIP]** Metadata filtering is how you implement **access control** in RAG. "Ensure users only see documents they have access to" → metadata filtering on knowledge base queries combined with user permissions.

### Data Source Connectors

```
BEDROCK KB DATA SOURCES
========================

Native:
  - Amazon S3 (most common)
  - Web Crawler (crawl websites)
  - Confluence
  - SharePoint
  - Salesforce

Custom:
  - Lambda-based custom connector
  - Any source via S3 intermediate staging
```

### Data Maintenance

| Strategy | Description | When to Use |
|---|---|---|
| **Incremental sync** | Only process new/changed documents | Frequently updated sources |
| **Full sync** | Reprocess all documents | Schema changes, re-chunking |
| **Scheduled refresh** | Automated sync on a schedule | Regular update cadence |
| **Delete handling** | Remove vectors when source docs deleted | Document lifecycle management |

### Practice Questions — Task 1.4

**Q1.** A company is building a RAG application using Amazon Bedrock Knowledge Bases. They have no existing vector database and want the simplest setup. Which vector store should they choose?

A) Amazon Aurora PostgreSQL with pgvector extension
B) Pinecone managed service
C) Amazon OpenSearch Serverless with VECTORSEARCH collection type
D) Self-managed Elasticsearch on EC2

**Answer: C.** OpenSearch Serverless is the default and natively integrated vector store for Bedrock Knowledge Bases. It's fully managed, auto-scaling, and requires no existing infrastructure. Aurora pgvector (A) is better when you already have Aurora. Pinecone (B) works but adds a third-party dependency. Self-managed ES (D) is the highest overhead option.

---

**Q2.** A healthcare company's RAG system must ensure that doctors only see patient records from their own department. How should they implement document-level access control?

A) Create separate knowledge bases per department
B) Use metadata filtering with department tags on knowledge base queries
C) Encrypt documents with department-specific KMS keys
D) Use IAM policies to restrict Bedrock API access per department

**Answer: B.** Metadata filtering allows you to tag documents with department metadata and filter at query time based on the requesting user's department. This provides document-level access control within a single knowledge base. Separate KBs (A) doesn't scale. KMS encryption (C) controls storage access, not retrieval filtering. IAM (D) controls API access, not document-level filtering.

---

**Q3.** A company is choosing embedding dimensions for their Bedrock Knowledge Base. They have a large, diverse document corpus and accuracy is their top priority, not cost. Which configuration should they use?

A) Titan Embeddings V2 with 256 dimensions
B) Titan Embeddings V2 with 1024 dimensions
C) Cohere Embed English with 1024 dimensions
D) Titan Multimodal Embeddings with 256 dimensions

**Answer: B.** For maximum accuracy with a large, diverse corpus, higher dimensions (1024) provide more precise similarity matching. Titan Embeddings V2 is the default and recommended for Bedrock KB. Lower dimensions (A, D) sacrifice precision. Cohere English (C) has a 512-token input limit vs Titan V2's 8192-token limit, making it less suitable for diverse documents.

---

**Q4.** An e-commerce company needs to update their RAG knowledge base daily as product information changes, but a full re-index takes 4 hours. How should they handle updates?

A) Run a full sync every night during off-peak hours
B) Use incremental sync to only process new and changed documents
C) Delete the knowledge base and recreate it daily
D) Use a Lambda function to manually update individual vectors

**Answer: B.** Incremental sync processes only new and changed documents, making daily updates efficient. Full sync (A) works but wastes resources re-processing unchanged documents. Deleting and recreating (C) causes downtime. Manual vector updates (D) bypasses the managed pipeline and is error-prone.

---

## SECTION 6: RETRIEVAL MECHANISMS FOR FM AUGMENTATION (Task 1.5)
*Lines: ~250 | Skill: 03*

### Chunking Strategies

| Strategy | Chunk Size | Best For | Overlap |
|---|---|---|---|
| **Fixed-size** | 300-500 tokens | Uniform documents (articles, reports) | 10-20% |
| **Semantic** | Variable | Mixed-format documents | Auto (by meaning) |
| **Hierarchical** | Parent: 1500 / Child: 300 | Long documents needing both precision and context | 60 tokens |
| **None** | Full document | Short documents (< 500 tokens) | N/A |

### Document-Type to Chunking Map

| Document Type | Recommended Strategy | Chunk Size | Overlap |
|---|---|---|---|
| FAQs | Fixed, 200–300 tokens | Small | 10% |
| Technical docs | Hierarchical | Parent 1500 / Child 300 | 60 tokens |
| Legal contracts | Semantic | Variable | Auto |
| Knowledge articles | Fixed, 500-800 tokens | Medium | 15-20% |
| Code documentation | Semantic | Variable | N/A |

**[EXAM TIP]** Hierarchical chunking is the **newest and most effective** strategy on Bedrock. If the exam presents a scenario with long documents where you need both precision AND context, hierarchical is the answer.

**[TRAP]** Too-small chunks lose context. Too-large chunks dilute relevance. The exam tests this trade-off. **300–500 tokens** is the sweet spot for most use cases.

**[PRODUCTION INSIGHT]** In my RAG deployments at Fortune 100 companies, the #1 issue is always chunking. I've seen teams spend weeks tuning models when the real problem was 2000-token chunks with no overlap. Start with hierarchical chunking, 300-token child chunks, 1500-token parent chunks, and 60-token overlap. Then optimize from there.

### Search Architectures

```
RETRIEVAL METHODS
==================

1. SEMANTIC SEARCH (Vector Similarity)
   Query → Embed → Cosine/Dot Product similarity
   Best for: Natural language questions

2. KEYWORD SEARCH (BM25/TF-IDF)
   Query → Exact/fuzzy term matching
   Best for: Specific terms, product codes, names

3. HYBRID SEARCH (Semantic + Keyword)  ← RECOMMENDED FOR PRODUCTION
   Combines both with weighted scoring
   AWS: OpenSearch Serverless supports this natively

4. RERANKING
   Initial retrieval → Reranker model → Reordered results
   Improves precision of top results
   AWS: Bedrock KB supports reranking models
```

**[EXAM TIP]** Hybrid search is the **recommended** approach for production RAG. If the exam mentions "proper nouns," "product codes," or "exact matches failing with vector search," the answer is **hybrid search**.

### RetrieveAndGenerate API

```python
bedrock_agent_runtime = boto3.client("bedrock-agent-runtime")

response = bedrock_agent_runtime.retrieve_and_generate(
    input={"text": "What is our refund policy?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": "KB_ID",
            "modelArn": "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0",
            "retrievalConfiguration": {
                "vectorSearchConfiguration": {
                    "numberOfResults": 5,
                    "overrideSearchType": "HYBRID"
                }
            },
            "generationConfiguration": {
                "inferenceConfig": {
                    "textInferenceConfig": {
                        "maxTokens": 1024,
                        "temperature": 0.0
                    }
                }
            }
        }
    }
)

# Response includes source citations
print(response["output"]["text"])
for citation in response["citations"]:
    for ref in citation["retrievedReferences"]:
        print(f"Source: {ref['location']['s3Location']['uri']}")
```

### Retrieve vs RetrieveAndGenerate

| API | Returns | Use When |
|---|---|---|
| **RetrieveAndGenerate** | Generated answer + citations | End-to-end RAG (most common) |
| **Retrieve** | Raw chunks only (no generation) | Custom generation logic, debugging |

### RAG Optimization — Common Failures and Fixes

```
PROBLEM → SOLUTION MAP
========================

"Irrelevant results retrieved"
  → Improve chunking (try hierarchical)
  → Add metadata filtering
  → Implement hybrid search

"Answer not grounded in sources"
  → Lower temperature (0.0–0.2)
  → Add grounding instructions in system prompt
  → Enable Bedrock Guardrails contextual grounding check

"Missing information from long documents"
  → Increase chunk overlap
  → Use hierarchical chunking (parent/child)
  → Implement multi-query retrieval

"Hallucinating despite correct docs"
  → Instruct: "Only answer from provided context"
  → Use contextual grounding in Guardrails
  → Temperature = 0
  → Add "If you don't know, say so"

"Slow retrieval"
  → Optimize vector index (HNSW vs IVFFlat)
  → Reduce embedding dimensions
  → Cache frequent queries
  → OpenSearch Serverless auto-scaling
```

**[EXAM TIP]** "Reduce hallucinations in RAG" → **Contextual grounding check in Bedrock Guardrails** is THE answer. Combined with temperature=0 and explicit grounding instructions.

### Practice Questions — Task 1.5

**Q1.** A company's RAG application retrieves relevant documents but the generated answers sometimes include information not found in the retrieved context. What is the most effective way to reduce these hallucinations?

A) Increase the number of retrieved documents from 5 to 20
B) Switch from semantic search to keyword search
C) Enable contextual grounding checks in Amazon Bedrock Guardrails and set temperature to 0
D) Fine-tune the model on the company's documents

**Answer: C.** Contextual grounding in Bedrock Guardrails checks whether the model's response is supported by the retrieved context, filtering out unsupported claims. Combined with temperature=0 for deterministic output, this directly addresses hallucination. More documents (A) can actually dilute relevance. Keyword search (B) doesn't address generation quality. Fine-tuning (D) addresses knowledge, not grounding behavior.

---

**Q2.** A legal firm's RAG system needs to retrieve information from 500-page contracts. Lawyers complain that relevant clauses are being missed because the chunks are too small, but when chunks are made larger, search precision drops. What chunking strategy should they use?

A) Fixed-size chunking with 2000-token chunks
B) Hierarchical chunking with 1500-token parent chunks and 300-token child chunks
C) No chunking — index entire documents
D) Semantic chunking with 100-token minimum

**Answer: B.** Hierarchical chunking solves the precision-vs-context trade-off. Child chunks (300 tokens) provide precise matching, while parent chunks (1500 tokens) provide surrounding context when a child chunk matches. Large fixed chunks (A) dilute search precision. No chunking (C) makes vector search ineffective on 500-page documents. 100-token semantic chunks (D) would lose too much context.

---

**Q3.** A product catalog search returns poor results when customers search for specific part numbers like "WDG-4521-A" using the RAG system's semantic search. How should this be fixed?

A) Fine-tune the embedding model on part numbers
B) Switch to hybrid search (semantic + keyword)
C) Increase the number of retrieved results to 50
D) Use a larger embedding model with more dimensions

**Answer: B.** Part numbers are exact strings that semantic search (vector similarity) handles poorly because they have no inherent semantic meaning. Hybrid search combines semantic search with keyword matching (BM25), allowing exact string matches for part numbers while maintaining semantic capabilities for natural language queries.

---

**Q4.** A company is building a RAG system and needs to choose an embedding model for their Bedrock Knowledge Base. Their documents are primarily English technical documentation averaging 2000 tokens each. Which model and configuration is most appropriate?

A) Cohere Embed Multilingual with 1024 dimensions
B) Titan Embeddings V2 with 1024 dimensions
C) Titan Multimodal Embeddings with 384 dimensions
D) Cohere Embed English with 1024 dimensions

**Answer: B.** Titan Embeddings V2 is the default and recommended embedding model for Bedrock Knowledge Bases. With 1024 dimensions it provides high accuracy, and its 8192-token input limit handles 2000-token documents without truncation. Cohere Multilingual (A) is unnecessary for English-only content. Titan Multimodal (C) is for text+image and has only a 128-token text limit. Cohere English (D) has a 512-token limit which would truncate the 2000-token documents.

---

**Q5.** A customer service RAG application needs to handle queries like "What is the return policy for electronics purchased in the last 30 days?" where the answer spans multiple sections of a policy document. What retrieval approach should be used?

A) Single-query semantic search with top-3 results
B) Multi-query retrieval with hierarchical chunking and metadata filtering
C) Keyword search for "return policy" and "electronics"
D) Increase chunk size to include entire policy documents

**Answer: B.** This query requires information from multiple document sections (return policy + electronics + time limit). Multi-query retrieval breaks the complex query into sub-queries. Hierarchical chunking provides both precise matching (child chunks) and context (parent chunks). Metadata filtering can narrow to "electronics" category documents. Single-query (A) may miss cross-section information. Keyword search (C) is too literal. Full documents (D) dilute relevance.

---

## SECTION 7: PROMPT ENGINEERING STRATEGIES AND GOVERNANCE (Task 1.6)
*Lines: ~200 | Skills: 01, 02*

### Prompt Engineering Techniques

| Technique | Description | When to Use | Exam Priority |
|---|---|---|---|
| **Zero-shot** | Task instruction only, no examples | Simple, well-defined tasks | HIGH |
| **Few-shot** | 2–5 input-output examples in prompt | Format matching, classification | HIGH |
| **Chain-of-Thought (CoT)** | "Think step by step" | Reasoning, math, logic | HIGH |
| **ReAct** | Reason + Act in loops | Agent tasks, tool use | MEDIUM |
| **Tree-of-Thought** | Explore multiple reasoning paths | Complex problem solving | LOW |
| **Self-Consistency** | Multiple samples, majority vote | High-stakes decisions | LOW |

### Effective Prompt Structure

```
PROMPT ANATOMY
================

1. SYSTEM PROMPT — Role, constraints, output format
2. CONTEXT     — Relevant background information
3. TASK        — Clear, specific instruction
4. EXAMPLES    — Input-output pairs (few-shot)
5. OUTPUT FORMAT — Exact structure expected

ANTI-PATTERNS (EXAM TRAPS):
  ✗ Vague instructions ("make it better")
  ✗ No output format specification
  ✗ Conflicting instructions
  ✗ No input validation (prompt injection risk)
```

**[EXAM TIP]** Prompt engineering is **ALWAYS** the first approach to try before fine-tuning or other customization. The exam tests this priority repeatedly.

### Bedrock Prompt Management

```
BEDROCK PROMPT MANAGEMENT
===========================

Centralized service for creating, versioning, and managing prompt templates.

Features:
  - Version control: immutable versions of each template
  - Variables: {{variable}} placeholders filled at runtime
  - Testing: compare prompt variants against models
  - Governance: CloudTrail audit trail of all changes
  - Deployment: reference specific versions from app code
```

```python
bedrock_agent = boto3.client("bedrock-agent")

response = bedrock_agent.create_prompt(
    name="customer-support-v1",
    defaultVariant={...},
    variants=[{
        "name": "default",
        "modelId": "anthropic.claude-3-5-sonnet-20241022-v2:0",
        "templateType": "TEXT",
        "templateConfiguration": {
            "text": {
                "text": "You are a support agent for {{company}}. Help with: {{query}}",
                "inputVariables": [
                    {"name": "company"},
                    {"name": "query"}
                ]
            }
        },
        "inferenceConfiguration": {
            "text": {"temperature": 0.3, "maxTokens": 512}
        }
    }]
)
```

**[EXAM TIP]** "Version-controlled prompts," "prompt governance," or "manage prompts across environments" → **Bedrock Prompt Management**.

### Bedrock Prompt Flows

```
PROMPT FLOWS
==============

Visual workflow builder for chaining prompts, models, and tools.

Available Nodes:
  Input, Output, Prompt, Condition, Lambda,
  Knowledge Base, Agent, Iterator, Collector, S3 Retrieval

Example Flow:
  Input → Prompt(Classify) → Condition
                                ├── "support" → KB(Retrieve) → Prompt(Answer) → Output
                                └── "billing" → Lambda(Lookup) → Prompt(Respond) → Output
```

### Prompt Flows vs Step Functions vs Bedrock Agents

| Prompt Flows | Step Functions | Bedrock Agents |
|---|---|---|
| Visual prompt chaining | Complex orchestration + retries | Autonomous multi-step |
| Prompt-centric workflows | Non-AI + AI steps | Open-ended tasks |
| No infrastructure | State machine infrastructure | Managed agent runtime |

**[EXAM TIP]** "Visual prompt orchestration" or "chain prompts without code" → **Prompt Flows**. "Deterministic multi-step with retries" → **Step Functions**. "Autonomous agent decisions" → **Bedrock Agents**.

### Context Management for Conversations

```
CONVERSATION CONTEXT STRATEGIES
=================================

1. FULL HISTORY
   Store all messages, send all to model
   Problem: Token limit exceeded on long conversations

2. SLIDING WINDOW
   Keep last N messages only
   Trade-off: Loses early context

3. SUMMARIZATION
   Periodically summarize history, replace old messages
   Best for: Long-running conversations
   Implementation: Lambda + DynamoDB + summarization model

4. INTENT RECOGNITION
   Use Comprehend to classify intent, load relevant context
   Best for: Multi-topic conversations
```

### Prompt QA and Testing

```
PROMPT QA PIPELINE
====================

1. GOLDEN DATASET
   Curated set of inputs with expected outputs
   Version-controlled alongside prompt versions

2. REGRESSION TESTING
   Run golden dataset against new prompt versions
   Automated comparison (ROUGE, exact match, semantic similarity)

3. A/B TESTING
   Route % of traffic to new prompt variant
   Measure quality metrics (accuracy, relevance, user satisfaction)

4. FEEDBACK LOOPS
   Capture user corrections / thumbs up-down
   Feed back into golden dataset and prompt iteration
```

### Practice Questions — Task 1.6

**Q1.** A company wants to manage prompt templates across development, staging, and production environments with version control and an audit trail. Which service should they use?

A) Store prompts in an S3 bucket with versioning enabled
B) Use Amazon Bedrock Prompt Management with versioned prompt templates
C) Store prompts in AWS Systems Manager Parameter Store
D) Use AWS CodeCommit to version control prompt files

**Answer: B.** Bedrock Prompt Management is purpose-built for managing prompt templates with version control. It provides immutable versions, variable substitution, testing capabilities, and CloudTrail integration for audit trails. S3 versioning (A) and CodeCommit (D) provide version control but no prompt-specific features like testing or variable substitution. Parameter Store (C) is for configuration data, not prompt management.

---

**Q2.** A company needs to build a workflow where incoming customer messages are first classified by category, then routed to different processing paths — support questions go to a knowledge base, billing questions trigger a Lambda function. Which service should they use?

A) AWS Step Functions with Bedrock integration
B) Amazon Bedrock Prompt Flows
C) Amazon Bedrock Agents with action groups
D) Amazon EventBridge with Lambda targets

**Answer: B.** Bedrock Prompt Flows provides a visual workflow builder with Condition nodes for branching, Knowledge Base nodes for RAG, and Lambda nodes for custom processing — exactly matching this use case. Step Functions (A) works but is more complex and not prompt-centric. Bedrock Agents (C) are for autonomous decision-making, not deterministic routing. EventBridge (D) is for event-driven architectures, not prompt chaining.

---

**Q3.** A developer needs a foundation model to solve a multi-step math word problem accurately. Which prompt engineering technique should they use?

A) Zero-shot prompting with a direct question
B) Few-shot prompting with 5 examples of math problems
C) Chain-of-Thought prompting with "Think step by step"
D) Self-consistency with temperature=1.0

**Answer: C.** Chain-of-Thought (CoT) prompting instructs the model to break down its reasoning into explicit steps, which dramatically improves accuracy on math and logic problems. Zero-shot (A) gives no reasoning guidance. Few-shot (B) helps with format but doesn't enforce step-by-step reasoning. Self-consistency (D) could help but is overkill and expensive for a single problem.

---

**Q4.** A company's GenAI application needs to maintain conversation context across sessions that last hours. The conversation history frequently exceeds the model's context window. What is the best approach?

A) Increase the model's context window by switching to a larger model
B) Use a summarization strategy: periodically summarize history and store summaries in DynamoDB
C) Truncate the conversation to the last 5 messages
D) Store the full conversation in S3 and pass the S3 URI to the model

**Answer: B.** Summarization is the best approach for long-running conversations that exceed context limits. By periodically summarizing earlier conversation history and storing summaries in DynamoDB, you preserve important context while staying within token limits. Switching models (A) just delays the problem. Truncation (C) loses early context. Models cannot read S3 URIs directly (D).

---

## SECTION 8: DOMAIN 1 COMPREHENSIVE REVIEW
*Lines: ~250*

### Top 15 Exam Traps — Domain 1

| # | Trap | Correct Answer |
|---|---|---|
| 1 | Jumping to fine-tuning when the problem is knowledge access | Use RAG for knowledge, fine-tuning for behavior |
| 2 | Using InvokeModel when Converse API works | Converse API is always preferred unless model-specific needs |
| 3 | Deploying on SageMaker when Bedrock handles it | Choose Bedrock for "simplest" / "least overhead" |
| 4 | Choosing full fine-tuning with limited data | Use LoRA/QLoRA for limited data/compute |
| 5 | Setting both temperature AND topP to extreme values | Adjust one, leave the other at default |
| 6 | Using large chunks (2000+ tokens) for RAG | 300–500 tokens is the sweet spot; use hierarchical for long docs |
| 7 | Relying only on semantic search for product codes | Hybrid search for exact strings / proper nouns |
| 8 | Sending PDFs directly to Bedrock | Textract first, then Bedrock |
| 9 | Choosing Inferentia for training workloads | Trainium = training, Inferentia = inference |
| 10 | Creating separate KBs for access control | Use metadata filtering within a single KB |
| 11 | Using SageMaker in another region for availability | Use Bedrock cross-region inference profiles |
| 12 | Assuming custom model data trains other models | Custom model data NEVER leaves your account |
| 13 | Ignoring Guardrails contextual grounding for RAG | Contextual grounding = THE answer for RAG hallucination |
| 14 | Using Step Functions for simple prompt chaining | Prompt Flows for prompt-centric workflows |
| 15 | Skipping purpose-built AI services | Always Textract/Comprehend/Transcribe BEFORE Bedrock |

### Service Selection Cheat Sheet

| Scenario | Service |
|---|---|
| Build a chatbot quickly with minimal ops | Bedrock (Converse API) |
| RAG with managed pipeline | Bedrock Knowledge Bases |
| Autonomous multi-step agent | Bedrock Agents |
| Version-controlled prompts | Bedrock Prompt Management |
| Visual prompt workflow | Bedrock Prompt Flows |
| Content safety and grounding | Bedrock Guardrails |
| Compare foundation models | Bedrock Model Evaluation |
| Host open-source models | SageMaker JumpStart |
| Fine-tune with full control | SageMaker Training |
| Large-scale model training | SageMaker HyperPod + Trainium |
| Cost-optimized inference | SageMaker + Inferentia |
| Extract text from documents | Amazon Textract |
| Entity/language detection | Amazon Comprehend |
| Speech to text | Amazon Transcribe |
| Image content moderation | Amazon Rekognition |
| Data quality at scale | AWS Glue Data Quality |
| Consistent production latency | Bedrock Provisioned Throughput |
| Bulk offline processing | Bedrock Batch Inference |
| Regional resilience | Bedrock Cross-Region Inference |
| Coding assistance | Amazon Q Developer |

### Quick-Reference Decision Trees

#### Model Selection
```
What do you need?
  ├── Text generation ──► Highest quality? → Claude 3.5 Sonnet
  │                       Fast + cheap?   → Claude 3 Haiku
  │                       Open-source?    → Llama 3.1
  │                       RAG-optimized?  → Cohere Command R+
  ├── Embeddings ────────► English?        → Titan Embeddings V2
  │                       Multilingual?   → Cohere Embed Multilingual
  │                       Text + images?  → Titan Multimodal Embeddings
  ├── Images ────────────► AWS-native?     → Titan Image Generator
  │                       Photorealistic? → Stable Diffusion XL
  └── Code ──────────────► → Amazon Q Developer
```

#### Customization Approach
```
What's the problem?
  ├── Model doesn't know my data ──────────► RAG
  ├── Model's format/tone is wrong ────────► Fine-tuning (LoRA if limited data)
  ├── Model lacks domain vocabulary ───────► Continued pre-training
  ├── Model needs to use my APIs ──────────► Bedrock Agents + Action Groups
  └── Haven't tried optimizing prompts yet ► Prompt engineering (DO THIS FIRST)
```

#### Chunking Strategy
```
What are your documents?
  ├── Short (<500 tokens) ─────────────────► No chunking
  ├── Uniform length (articles, reports) ──► Fixed-size (300-500 tokens)
  ├── Mixed format ────────────────────────► Semantic chunking
  └── Long docs needing precision + context ► Hierarchical (parent 1500 / child 300)
```

#### Search Type
```
What are users searching for?
  ├── Natural language questions ──────────► Semantic search
  ├── Specific codes, names, IDs ──────────► Keyword search (BM25)
  ├── Mix of both (production) ────────────► Hybrid search (RECOMMENDED)
  └── Need top results to be highly precise ► Add reranking
```

### 10 Rapid-Fire Exam Questions

**R1.** Which API provides a unified interface to all Bedrock models?
**→ Converse API**

**R2.** What is the default vector store for Bedrock Knowledge Bases?
**→ OpenSearch Serverless (VECTORSEARCH collection)**

**R3.** Temperature=0 produces what kind of output?
**→ Deterministic (most probable tokens selected)**

**R4.** Trainium is for ___, Inferentia is for ___.
**→ Training, Inference**

**R5.** "Reduce hallucinations in RAG" — what Bedrock feature?
**→ Guardrails contextual grounding check**

**R6.** JSONL format is required for what Bedrock operation?
**→ Fine-tuning training data**

**R7.** "Process 50,000 documents overnight at lowest cost" — which pricing model?
**→ Batch Inference (up to 50% savings)**

**R8.** What should you always try before fine-tuning?
**→ Prompt engineering, then RAG**

**R9.** "Users can't find product codes with vector search" — what search type?
**→ Hybrid search (semantic + keyword)**

**R10.** Where should you extract text from PDFs before sending to Bedrock?
**→ Amazon Textract**

---

*Study guide generated for AIP-C01 Domain 1 — 31% of exam weight*
*Total practice questions: 35 (4 + 5 + 3 + 4 + 5 + 4 + 10 rapid-fire)*
*Skills referenced: 01_AWS_GENAI_FOUNDATIONS, 02_BEDROCK_AND_MODELS, 03_RAG_AND_KNOWLEDGE_BASES, 04_FINE_TUNING_AND_TRAINING, 10_REAL_WORLD_PROJECTS*

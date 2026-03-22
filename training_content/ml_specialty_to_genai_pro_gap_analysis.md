# AWS ML Specialty → GenAI Professional Developer: What You Need to Master

**From**: AWS Certified Machine Learning — Specialty (MLS-C01)
**To**: AWS Certified Generative AI Developer — Professional (AIP-C01)
**Exam**: 75 questions (65 scored + 10 unscored) | 90 minutes | Pass: 750/1000

---

## TL;DR — Your Biggest Gaps

As an ML Specialty holder, you already know SageMaker, ML lifecycle, and core AWS data/compute services. The GenAI Professional exam is a **fundamentally different beast** — it's about building applications WITH foundation models, not training models FROM scratch.

**Your top 5 knowledge gaps (highest to lowest):**
1. **Amazon Bedrock ecosystem** — the entire platform (Agents, Knowledge Bases, Guardrails, Prompt Management, Prompt Flows, Model Evaluation)
2. **Agentic AI architectures** — Bedrock Agents, Strands SDK, Agent Squad, MCP, multi-agent patterns
3. **RAG engineering** — chunking strategies, vector stores, hybrid search, retrieval APIs, contextual grounding
4. **Responsible AI for GenAI** — Guardrails configuration, prompt injection defense, hallucination mitigation, PII handling
5. **GenAI-specific API patterns** — Converse API, ConverseStream, error handling, model cascading, streaming delivery

---

## Exam Domain Breakdown

| Domain | Weight | Questions | Your ML Specialty Overlap |
|---|---|---|---|
| **D1**: FM Integration, Data, Compliance | 31% | ~20 | ★★☆☆☆ Partial — model concepts transfer, everything else is new |
| **D2**: Implementation & Integration | 26% | ~17 | ★★☆☆☆ Partial — SageMaker endpoints transfer, Bedrock/agents all new |
| **D3**: Safety, Security, Governance | 20% | ~13 | ★★★☆☆ Moderate — IAM/VPC/encryption transfer, Guardrails all new |
| **D4**: Operational Efficiency | 12% | ~8 | ★★★☆☆ Moderate — monitoring/cost concepts transfer, GenAI specifics new |
| **D5**: Testing & Troubleshooting | 11% | ~7 | ★★☆☆☆ Low — GenAI eval is fundamentally different from traditional ML eval |

---

## SECTION 1: WHAT YOU ALREADY KNOW (Leverage This)

These ML Specialty topics transfer directly and give you an advantage:

### SageMaker Foundations
- Endpoint types (real-time, serverless, async, batch transform) — **still tested**
- Instance type families (ml.g5, ml.p4d) — **still tested**, plus new Inferentia2 and Trainium
- Model Registry, A/B testing with production variants — **still tested**
- SageMaker Pipelines for ML workflows — **still tested but less emphasis**

### Data Engineering & AWS Services
- S3, DynamoDB, Glue, Athena, Kinesis — **still tested** as supporting infrastructure
- IAM policies, VPC, KMS encryption — **still tested**, now applied to Bedrock
- CloudWatch, CloudTrail, X-Ray — **still tested**, with GenAI-specific metrics
- CI/CD (CodePipeline, CodeBuild, CodeDeploy) — **still tested** for GenAI pipelines

### ML Fundamentals
- Training vs inference concepts — **transfers**, but emphasis shifts to inference
- Bias detection (SageMaker Clarify) — **still tested**
- Model Monitor — **still tested** but less prominent
- Hyperparameter concepts — **transfers** as "inference parameters" (temperature, topP, etc.)

### What's De-emphasized vs ML Specialty
- Feature engineering (minimal on GenAI exam)
- Algorithm selection (XGBoost, Linear Learner, etc.) — **not tested**
- Custom training jobs (SageMaker Training) — **barely tested**
- Data labeling with Ground Truth — **minimal**
- Deep Learning AMIs, Spot instances for training — **not tested**

---

## SECTION 2: WHAT'S COMPLETELY NEW (Master These)

### 2.1 Amazon Bedrock Platform (CRITICAL — tested across ALL domains)

You need deep knowledge of _every_ Bedrock capability:

```
AMAZON BEDROCK ECOSYSTEM
==========================

┌─────────────────────────────────────────────────────────┐
│                    AMAZON BEDROCK                         │
│                                                           │
│  MODELS                        APPLICATIONS               │
│  ├── Foundation Models          ├── Bedrock Agents         │
│  │   (Claude, Llama, Titan,     │   (autonomous, multi-step)│
│  │    Mistral, Cohere, etc.)    ├── Knowledge Bases (RAG)  │
│  ├── Custom Models              ├── Prompt Flows           │
│  │   (Fine-tuned, continued     │   (no-code chaining)     │
│  │    pre-training)             ├── Prompt Management      │
│  └── Cross-Region Inference     │   (versioning, templates) │
│      (inference profiles)       └── Model Evaluation       │
│                                     (auto + human)         │
│  SAFETY                        APIs                       │
│  ├── Guardrails                 ├── Converse API (unified) │
│  │   (content filters, PII,     ├── ConverseStream         │
│  │    denied topics, grounding)  ├── InvokeModel (legacy)   │
│  └── Model Invocation Logging    └── InvokeAgent            │
│                                                           │
│  NEW (2024-2025)                                          │
│  ├── Bedrock Data Automation                               │
│  ├── Bedrock Inline Agents                                 │
│  └── AgentCore                                             │
└─────────────────────────────────────────────────────────┘
```

**Key things to master:**
- **Converse API** — The unified API for all models. Know the code pattern, `inferenceConfig`, `system` messages, `toolConfig`. This replaced model-specific `InvokeModel` calls.
- **ConverseStream** — Streaming variant. Know when and why (real-time UX, time-to-first-token).
- **Cross-Region Inference** — Via inference profiles. Know it exists for resilience.
- **Pricing models** — On-demand (per token), Provisioned Throughput (reserved capacity), Batch (50% savings, async).
- **Model access** — Must explicitly enable models in Bedrock console before use.

### 2.2 Foundation Model Landscape

The ML Specialty doesn't test this. You need to know the Bedrock model ecosystem:

| Provider | Key Models | Exam Signal |
|---|---|---|
| **Anthropic** | Claude 3.5 Sonnet, Claude 3 Haiku/Sonnet/Opus | "Highest quality" or "best reasoning" |
| **Meta** | Llama 3.1 (8B/70B/405B) | "Open source" or "self-host" |
| **Amazon** | Titan Text, Titan Embeddings, Titan Image | "AWS-native" or "watermarking" |
| **Cohere** | Command R/R+, Embed | "RAG-optimized" or "multilingual" |
| **Mistral** | Mistral Large, Mixtral | "Efficient" or "European provider" |
| **Stability AI** | Stable Diffusion | "Image generation" (non-Titan) |

**Architecture types to know:**
- **Decoder-only** (GPT, Claude, Llama) — text generation, most common on exam
- **Encoder-only** (BERT) — classification, NER
- **Encoder-decoder** (T5, BART) — translation, summarization

**[EXAM TIP]** "Simplest" / "least operational overhead" → always Bedrock (serverless). "Full control" / "custom training pipeline" → SageMaker.

### 2.3 RAG & Knowledge Bases (MAJOR NEW TOPIC)

This is a huge portion of the exam that didn't exist on ML Specialty:

```
RAG PIPELINE (End-to-End)
===========================

DATA INGESTION:
  Data Sources (S3, Web, Confluence, SharePoint, Salesforce)
       │
       v
  Chunking Strategy
  ├── Fixed size (simple, configurable overlap)
  ├── Semantic (meaning-based boundaries)
  ├── Hierarchical (parent-child chunks)
  └── None (whole documents)
       │
       v
  Embedding Model
  ├── Titan Embeddings V2 (256/512/1024 dims)
  ├── Cohere Embed (1024 dims, multilingual)
  └── Custom (SageMaker-hosted)
       │
       v
  Vector Store
  ├── OpenSearch Serverless (recommended, HNSW)
  ├── Aurora PostgreSQL pgvector
  ├── Pinecone / Redis / MongoDB
  └── Neptune (graph + vector)

RETRIEVAL:
  User Query → Embed → Vector Search → Rerank → Context
  
  Search Types:
  ├── Semantic (vector similarity — default)
  ├── Keyword (BM25 / lexical — proper nouns, codes)
  ├── Hybrid (semantic + keyword — RECOMMENDED)
  └── + Reranking (after retrieval, before generation)

GENERATION:
  Context + Query → FM → Response
  ├── RetrieveAndGenerate API (one call, simple)
  └── Retrieve API (get chunks, build your own prompt)
```

**Critical exam knowledge:**
- **Chunking strategy by document type**: structured docs → fixed; narrative → semantic; long technical → hierarchical
- **Hybrid search** = answer when question mentions "proper nouns," "product codes," or "mixed query types"
- **Metadata filtering** = how you implement document-level access control in RAG (user can only retrieve their own docs)
- **Contextual grounding check** (Guardrails) = THE answer for "reduce hallucinations in RAG responses"
- **Incremental sync** vs **full sync** for keeping KB current

### 2.4 Agentic AI (ENTIRELY NEW — HIGH EXAM WEIGHT)

This didn't exist when ML Specialty was created. Expect ~5 questions:

```
AGENTIC AI LANDSCAPE ON AWS
==============================

MANAGED (AWS-hosted):
  ├── Bedrock Agents        → Fully managed, autonomous, multi-step
  ├── Bedrock Inline Agents → Per-request config, no pre-provisioned resource
  └── Bedrock Prompt Flows  → No-code prompt chaining (simpler than agents)

OPEN SOURCE (self-managed):
  ├── Strands Agents SDK    → Code-first, @tool decorator, model-agnostic
  └── AWS Agent Squad       → Multi-agent orchestration (supervisor routing)

ORCHESTRATION:
  ├── Step Functions + Bedrock → Deterministic workflows with AI steps
  └── Tool Use (Converse API)  → Simple single-tool calling without full agent

INTEROPERABILITY:
  └── Model Context Protocol (MCP) → Open standard for tool access
```

**Decision framework the exam tests:**

| Scenario | Answer |
|---|---|
| "Autonomous, conversational, multi-step" | Bedrock Agents |
| "Deterministic, auditable workflow" | Step Functions |
| "Open-source, maximum flexibility" | Strands Agents SDK |
| "Multiple specialist agents, supervisor routing" | AWS Agent Squad |
| "Dynamic per-request agent config" | Bedrock Inline Agents |
| "Standardized tool interop across frameworks" | MCP |
| "Simple tool call, not multi-step" | Converse API tool use |
| "No-code prompt chaining" | Bedrock Prompt Flows |

**Key concepts:**
- **Action Groups** = how agents call external tools (via Lambda). Function schema = simpler. OpenAPI schema = formal.
- **Return of Control** = agent pauses, returns planned action to your code for human approval (human-in-the-loop).
- **enableTrace=True** = debug agent reasoning steps.
- **MCP** = Model Context Protocol. Open standard. Stateless → Lambda. Stateful → ECS/Fargate.

### 2.5 Guardrails (ENTIRELY NEW)

```
BEDROCK GUARDRAILS PIPELINE
==============================

User Input
    │
    v
┌─────────────────────────────┐
│ INPUT EVALUATION             │
│ ├── Content filters (6 cats) │  ← hate, insults, sexual, violence,
│ ├── Denied topics            │    misconduct, prompt attack
│ ├── Word filters             │
│ ├── PII detection (BLOCK/MASK)│
│ └── Prompt attack detection  │  ← Jailbreak / prompt injection
└─────────────────────────────┘
    │ (if passes)
    v
┌─────────────────────────────┐
│ FOUNDATION MODEL             │
└─────────────────────────────┘
    │
    v
┌─────────────────────────────┐
│ OUTPUT EVALUATION            │
│ ├── Content filters          │
│ ├── Denied topics            │
│ ├── Word filters             │
│ ├── PII detection            │
│ └── Contextual grounding     │  ← Grounding + relevance thresholds
│     (hallucination check)    │    THE answer for "reduce hallucinations"
└─────────────────────────────┘
    │
    v
Safe Response
```

**Critical exam distinctions:**
- **PII BLOCK** = reject the request entirely. **PII MASK** = replace PII with placeholders, still process.
- **Contextual grounding** = checks if response is grounded in provided context (RAG). Separate grounding and relevance thresholds.
- **PROMPT_ATTACK** filter = detects jailbreak and prompt injection attempts.
- Guardrails are **model-agnostic** — work with any Bedrock model.
- Input and output filters are configured **independently**.

### 2.6 Prompt Engineering & Management (PARTIALLY NEW)

You know basic prompt concepts. What's new:

| Concept | What's New for GenAI Exam |
|---|---|
| **Technique spectrum** | Zero-shot, few-shot, Chain-of-Thought (CoT), ReAct, Tree-of-Thought, self-consistency |
| **Bedrock Prompt Management** | Versioned templates with variables, approval workflows, CloudTrail tracking |
| **Bedrock Prompt Flows** | Visual workflow builder — chain prompts, conditions, Lambda, KBs, agents |
| **Inference parameters** | temperature (creativity), topP (nucleus sampling), topK, maxTokens, stopSequences |
| **Context management** | DynamoDB for conversation history, summarization, sliding window |

**[EXAM TIP]** Temperature=0 → deterministic output. "Prompt engineering ALWAYS first" before fine-tuning.

### 2.7 Model Customization Spectrum (PARTIALLY NEW)

ML Specialty covers training. GenAI adds a spectrum:

```
CUSTOMIZATION APPROACHES (least → most effort)
=================================================

Prompt Engineering → RAG → Fine-Tuning → Continued Pre-Training → Train from Scratch
     │                │        │                │                      │
  Minutes/free   Hours/$     Days/$$        Weeks/$$$           Months/$$$$
     │                │        │                │                      │
  No data needed  Your docs  Labeled pairs  Domain corpus       Massive dataset

DECISION TREE:
  Need domain knowledge? → RAG (access external data at inference)
  Need behavior/style change? → Fine-tuning (labeled input/output pairs)
  Need domain vocabulary? → Continued pre-training (unlabeled domain text)
  Need task format? → Prompt engineering (few-shot examples)
```

**Fine-tuning specifics:**
- **PEFT/LoRA** = parameter-efficient fine-tuning, trains adapter weights only (cheaper, faster)
- **QLoRA** = quantized LoRA (even more efficient)
- Data format: JSONL with `{"prompt": "...", "completion": "..."}` pairs
- Custom model data **never leaves your account**
- **Trainium** (trn1) = training. **Inferentia** (inf2) = inference. (High-frequency exam trap)

### 2.8 GenAI Evaluation (NEW PARADIGM)

This is fundamentally different from ML Specialty evaluation:

```
TRADITIONAL ML (what you know)     GENAI (what's new)
==============================     =====================
Accuracy, Precision, Recall        Relevance, Groundedness
F1 Score, AUC-ROC                  Factual accuracy, Coherence
Confusion matrix                   Helpfulness, Harmlessness
Deterministic test set             Probabilistic, subjective
Label-based ground truth           Rubric-based evaluation
                                   LLM-as-a-Judge pattern
```

**New evaluation tools/concepts:**
- **Bedrock Model Evaluation** — Automatic mode (built-in metrics, side-by-side model comparison) + Human mode (managed reviewers, rating scales)
- **LLM-as-a-Judge** — Use one LLM to evaluate another's output against a rubric. Scales better than human eval. Watch for biases: self-preference, order bias, verbosity bias.
- **RAG evaluation** — Retrieval metrics (recall@k, precision@k, MRR, NDCG) + generation metrics (grounding, citation accuracy). RAGAS framework.
- **Agent evaluation** — Task completion rate, tool selection accuracy, step efficiency.
- **Golden datasets** — Curated test sets for regression testing across prompt/model changes.

### 2.9 New AWS Services Not on ML Specialty

| Service | What It Does | Exam Signal |
|---|---|---|
| **Amazon Q Developer** | AI coding assistant in IDE (completion, generation, security scanning) | "Code assistance" or "developer productivity" |
| **Amazon Q Business** | Enterprise knowledge Q&A over internal docs | "Enterprise search" or "internal knowledge base" |
| **Bedrock Data Automation** | Automated document processing with GenAI | "Automate document extraction" |
| **Bedrock AgentCore** | Infrastructure for running agents at scale | Agent hosting and management |
| **Amazon Bedrock Studio** | Visual playground for building GenAI apps | "No-code GenAI prototyping" |

---

## SECTION 3: TOPICS WITH SHIFTED EMPHASIS

These topics exist in ML Specialty but are tested differently on GenAI:

### 3.1 Deployment (From Training-Centric to Inference-Centric)

**ML Specialty focus**: Training pipelines, hyperparameter tuning, training instance selection.
**GenAI focus**: Inference patterns, model cascading, streaming, API integration.

| ML Specialty Tested | GenAI Professional Tests Instead |
|---|---|
| SageMaker Training Jobs | Bedrock on-demand / Provisioned Throughput |
| Spot Instances for training | Model cascading (cheap model → expensive model) |
| Hyperparameter tuning | Inference parameters (temperature, topP) |
| Training data splitting | Chunking strategies for RAG |
| Endpoint auto-scaling | API Gateway + Lambda + Bedrock architecture |

### 3.2 Security (Same Principles, New Application)

**What transfers directly**: IAM, VPC, KMS, CloudTrail, encryption at rest/in transit.

**What's new:**
- **Bedrock-specific IAM** — Foundation model ARNs use `::` (no account ID). Custom model ARNs include account ID. This is an exam trap.
- **VPC Endpoints for Bedrock** — "Data must not traverse public internet" → VPC PrivateLink.
- **Model Invocation Logging** — Opt-in. Logs input/output content to CloudWatch + S3. Different from CloudTrail (which logs API calls, not content).
- **Guardrails** — Content safety layer that didn't exist in ML Specialty world.

**[EXAM TIP]** CloudTrail = **WHO** called **WHAT API**. Model Invocation Logging = **WHAT content** was sent/received. CloudWatch = **HOW MUCH/FAST**. X-Ray = **WHERE is the bottleneck**.

### 3.3 Monitoring (From Model Metrics to Application Metrics)

**ML Specialty**: Model accuracy, data drift, bias drift, retraining triggers.
**GenAI Professional**: Application-level observability.

| Metric Category | What to Monitor | Tool |
|---|---|---|
| **Operational** | Latency (P50/P90/P99), error rate, token usage, throttling | CloudWatch Metrics |
| **Quality** | Guardrail intervention rate, RAG relevance, user feedback, grounding | Custom CloudWatch Metrics |
| **Cost** | Per-request cost, daily spend, by model/team | CloudWatch + Cost Explorer |
| **Security** | Prompt attack attempts, PII detections, access patterns | CloudWatch + CloudTrail |

### 3.4 Cost Optimization (New Levers)

**What's new:**
1. **Token-level optimization** — Input/output tokens × price per 1K. Prompt compression, maxTokens right-sizing.
2. **Model cascading** — Route 60-80% of requests to cheapest model, escalate only complex ones. Massive savings.
3. **Prompt caching** — Bedrock prompt caching with `cachePoint` markers. 85% faster time-to-first-token. Reduces cost for repeated system prompts.
4. **Batch inference** — 50% savings for offline processing.
5. **Provisioned Throughput** — Reserved capacity for predictable workloads.

### 3.5 API Patterns (Entirely New Emphasis)

The GenAI exam heavily tests API architecture patterns:

| Pattern | When | Implementation |
|---|---|---|
| **Sync (Converse)** | Simple query-response, <29s | API Gateway REST → Lambda → Bedrock |
| **Streaming (ConverseStream)** | Real-time chat UI | WebSocket API Gateway → Lambda → Bedrock |
| **Async (queue-based)** | Long inference, backpressure | SQS → Lambda → Bedrock → DynamoDB → SNS |
| **Batch** | Offline bulk processing | S3 JSONL → Bedrock Batch → S3 results |

**Critical traps:**
- API Gateway REST has a **29-second hard timeout** — can't be increased. Use WebSocket API for long calls.
- `ThrottlingException` → **retry with exponential backoff**. `ValidationException` → **fix request, don't retry**.
- Adaptive retry mode in boto3: `Config(retries={"max_attempts": 5, "mode": "adaptive"})`.

---

## SECTION 4: STUDY PRIORITY MATRIX

Based on domain weights and your existing knowledge, here's your optimized study order:

```
PRIORITY MATRIX (Time Investment Recommendation)
===================================================

PRIORITY 1 — INVEST HEAVILY (zero ML Specialty overlap)
  □ Amazon Bedrock full ecosystem (Converse API, agents, KBs, guardrails)
  □ RAG engineering (chunking, embeddings, vector stores, hybrid search)
  □ Agentic AI (Bedrock Agents, Strands, Agent Squad, MCP)
  □ Guardrails (all 6 filter types, PII, contextual grounding)

PRIORITY 2 — MODERATE STUDY (partial overlap, new context)
  □ Prompt engineering techniques (CoT, ReAct, few-shot patterns)
  □ Bedrock Prompt Management & Prompt Flows
  □ GenAI evaluation (LLM-as-Judge, Bedrock Model Eval, RAG eval)
  □ Model customization spectrum (RAG vs fine-tuning vs continued pre-training)
  □ Streaming & async API patterns
  □ Model cascading and cost optimization

PRIORITY 3 — LIGHT REVIEW (strong ML Specialty overlap)
  □ SageMaker endpoints (refresh: serverless, async endpoints)
  □ IAM/VPC/KMS applied to Bedrock (new ARN formats, VPC endpoints)
  □ CloudWatch/X-Ray/CloudTrail for GenAI (new metrics, same tools)
  □ SageMaker Clarify (same, less emphasis)
  □ Instance types (add: inf2 = inference, trn1 = training)

PRIORITY 4 — SKIM ONLY (transfers well from ML Specialty)
  □ S3, DynamoDB, Glue fundamentals
  □ CI/CD pipeline concepts
  □ Basic ML concepts (bias, drift, A/B testing)
  □ Encryption at rest / in transit
```

---

## SECTION 5: TOP 30 EXAM TRAPS (Know These Cold)

| # | Trap | Correct Answer |
|---|---|---|
| 1 | Choosing SageMaker when Bedrock suffices | "Least overhead" / "simplest" → always Bedrock |
| 2 | Using InvokeModel instead of Converse API | Converse API = unified, model-agnostic (preferred) |
| 3 | Fine-tuning when RAG is the answer | Need knowledge access → RAG. Need behavior change → fine-tune |
| 4 | Confusing Trainium with Inferentia | trn1 = TRAINING. inf2 = INFERENCE |
| 5 | Not knowing foundation model ARN format | `::` (no account ID) for foundation models |
| 6 | Using CloudTrail for content logging | CloudTrail = API calls. Model Invocation Logging = content |
| 7 | Ignoring 29-second API Gateway REST limit | Use WebSocket API or async pattern for long Bedrock calls |
| 8 | Retrying ValidationException | Only retry ThrottlingException / ModelTimeoutException |
| 9 | Choosing Bedrock Agents for deterministic pipelines | Step Functions for deterministic; Agents for open-ended |
| 10 | Confusing Q Developer with Q Business | Q Developer = code in IDE. Q Business = enterprise search |
| 11 | Using Textract after Bedrock for OCR | Always purpose-built AI (Textract) BEFORE foundation model |
| 12 | PII BLOCK when MASK is needed | BLOCK = reject. MASK = redact and process |
| 13 | Missing contextual grounding for RAG hallucinations | Contextual grounding check = THE answer for RAG hallucinations |
| 14 | Building custom routing instead of using model cascading | Model cascading (Haiku→Sonnet→Opus) for cost-effective routing |
| 15 | Using OpenAPI schema when function schema is simpler | Function schema = simpler for action groups |
| 16 | Choosing single model for all task complexities | Model cascading: 60-80% handled by cheapest tier |
| 17 | Not knowing Titan Image Generator watermarking | Only Bedrock model with built-in invisible watermarking |
| 18 | Confusing Bedrock Agents with Prompt Flows | Agents = autonomous multi-step. Prompt Flows = no-code chaining |
| 19 | Not using hybrid search for proper nouns/codes | Semantic search misses exact matches. Hybrid = semantic + keyword |
| 20 | Treating GenAI evaluation like traditional ML | GenAI uses relevance, grounding, LLM-as-Judge; not accuracy/F1 |
| 21 | Missing MCP for tool standardization | MCP = open standard for tool portability across agent frameworks |
| 22 | Applying temperature AND topP simultaneously | Unpredictable results — change one at a time |
| 23 | Not knowing Return of Control | Agent pauses for human approval (human-in-the-loop) |
| 24 | Metadata filtering for access control in RAG | Metadata on documents = row-level security for RAG |
| 25 | Strands vs Bedrock Agents confusion | Strands = open-source, code-first. Bedrock Agents = fully managed |
| 26 | Missing enableTrace for agent debugging | enableTrace=True shows agent reasoning steps |
| 27 | Provisioned Throughput for variable traffic | On-demand for variable. Provisioned for predictable |
| 28 | Lambda hosting for stateful MCP servers | Stateless MCP → Lambda. Stateful MCP → ECS/Fargate |
| 29 | Overlooking prompt caching | Bedrock prompt caching with cachePoint → 85% faster TTFT |
| 30 | Not knowing Bedrock Inline Agents | Per-request agent config without pre-provisioned resource |

---

## SECTION 6: SERVICE-TO-SCENARIO QUICK REFERENCE

These are the 40 most common exam question patterns:

| Exam Scenario | Correct Service/Approach |
|---|---|
| "FM via API, no infrastructure" | Amazon Bedrock |
| "Full model control, custom training" | SageMaker |
| "Enterprise search over internal docs" | Q Business / Kendra |
| "Content safety for GenAI" | Bedrock Guardrails |
| "Reduce hallucinations in RAG" | Contextual grounding check (Guardrails) |
| "Autonomous conversational agent" | Bedrock Agents |
| "Deterministic document pipeline" | Step Functions + Bedrock |
| "Open-source agent framework" | Strands Agents SDK |
| "Multi-agent specialist routing" | AWS Agent Squad |
| "Tool standardization across agents" | MCP |
| "Private network to Bedrock" | VPC Endpoints (PrivateLink) |
| "Audit API calls" | CloudTrail |
| "Log input/output content" | Model Invocation Logging |
| "Debug slow GenAI requests" | X-Ray |
| "Process PDFs, extract tables" | Textract (BEFORE Bedrock) |
| "Entity extraction from text" | Comprehend (BEFORE Bedrock) |
| "Real-time chat streaming" | ConverseStream + WebSocket API |
| "Offline bulk processing" | Bedrock Batch Inference |
| "Consistent latency, predictable traffic" | Provisioned Throughput |
| "Reduce inference costs" | Inferentia2 (inf2) instances |
| "Reduce training costs" | Trainium (trn1) instances |
| "Cost-effective model selection" | Model cascading |
| "Compare two models side-by-side" | Bedrock Model Evaluation |
| "Evaluate at scale without humans" | LLM-as-a-Judge |
| "AI coding assistant" | Amazon Q Developer |
| "Organization-specific code suggestions" | Q Developer Customization |
| "No-code prompt chaining" | Bedrock Prompt Flows |
| "Versioned prompt templates" | Bedrock Prompt Management |
| "Access control per user in RAG" | Metadata filtering |
| "Proper nouns not found in search" | Hybrid search (semantic + keyword) |
| "Long documents, technical" | Hierarchical chunking |
| "Detect bias in training data" | SageMaker Clarify |
| "Identify AI-generated images" | Titan Image Generator watermarking |
| "Human approval for high-risk action" | Return of Control |
| "Dynamic agent config per request" | Bedrock Inline Agents |
| "Data must stay in EU" | Application inference profiles (region-limited) |
| "Track GenAI costs by team" | Tags + Cost Explorer + Cost Allocation |
| "Centralized FM access for enterprise" | GenAI Gateway pattern |
| "Long inference over 60 seconds" | SageMaker Async Endpoint or SQS→Lambda→Bedrock |
| "Embed documents for vector search" | Titan Embeddings V2 / Cohere Embed |

---

## SECTION 7: RECOMMENDED STUDY PLAN

### Week 1–2: Bedrock Core (Priority 1)
- [ ] Bedrock console: enable models, test in playground
- [ ] Code: Converse API, ConverseStream, inference parameters
- [ ] Build a Knowledge Base: S3 data source → chunking → vector store → query
- [ ] Test: RetrieveAndGenerate vs Retrieve API
- [ ] Configure Guardrails: content filters, PII, denied topics, grounding

### Week 3: Agents & Orchestration (Priority 1)
- [ ] Build a Bedrock Agent with action groups (function schema)
- [ ] Test Return of Control
- [ ] Explore Strands SDK: build a simple agent with @tool
- [ ] Step Functions + Bedrock: build a document pipeline
- [ ] Read about MCP, Agent Squad (conceptual)

### Week 4: Advanced Patterns (Priority 2)
- [ ] Prompt engineering: CoT, few-shot, ReAct patterns
- [ ] Bedrock Prompt Management: create versioned templates
- [ ] Prompt Flows: build a simple chain
- [ ] Model Evaluation: run automatic evaluation
- [ ] Study model cascading, streaming patterns, error handling

### Week 5: Security & Governance (Priority 2-3)
- [ ] Bedrock IAM policies (foundation vs custom model ARNs)
- [ ] VPC endpoints for Bedrock
- [ ] Model Invocation Logging setup
- [ ] Review Responsible AI: 6 pillars, Clarify, bias metrics
- [ ] Compliance frameworks (SOC, HIPAA, GDPR)

### Week 6: Review & Practice
- [ ] Full practice exam (timed, 75 questions in 90 minutes)
- [ ] Review the 30 traps table above
- [ ] Review the service-to-scenario reference
- [ ] Focus on weakest areas from practice exam
- [ ] Re-read key code patterns (Converse API, agent invocation, guardrails)

---

## SECTION 8: KEY CODE PATTERNS TO MEMORIZE

### Pattern 1: Converse API (you'll see this in almost every coding question)
```python
response = bedrock.converse(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[{"role": "user", "content": [{"text": "Your prompt"}]}],
    inferenceConfig={"maxTokens": 1024, "temperature": 0.3},
    system=[{"text": "System instructions"}]
)
result = response["output"]["message"]["content"][0]["text"]
```

### Pattern 2: Invoke Agent
```python
response = bedrock_agent_runtime.invoke_agent(
    agentId="AGENT_ID", agentAliasId="ALIAS_ID",
    sessionId="unique-session-id",
    inputText="User question",
    enableTrace=True  # Debug reasoning
)
```

### Pattern 3: Guardrails with Converse
```python
response = bedrock.converse(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[...],
    guardrailConfig={"guardrailIdentifier": "abc123", "guardrailVersion": "1"}
)
```

### Pattern 4: Streaming
```python
response = bedrock.converse_stream(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[{"role": "user", "content": [{"text": "Explain RAG"}]}]
)
for event in response["stream"]:
    if "contentBlockDelta" in event:
        print(event["contentBlockDelta"]["delta"]["text"], end="")
```

### Pattern 5: Adaptive Retry
```python
from botocore.config import Config
config = Config(retries={"max_attempts": 5, "mode": "adaptive"})
bedrock = boto3.client("bedrock-runtime", config=config)
```

---

*Generated for AWS ML Specialty holders transitioning to AWS GenAI Professional Developer (AIP-C01)*
*Covers all 5 domains, 20 tasks, 80+ services*
*Focus: Delta between ML Specialty and GenAI Professional knowledge requirements*

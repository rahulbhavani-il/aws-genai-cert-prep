# Training Content Prompts — ML Specialty → GenAI Professional Gap Coverage

> **Source**: `study_content/ml_specialty_to_genai_pro_gap_analysis.md` lines 1–20 (top 5 knowledge gaps)
> **Skill**: `claude_skills_genai_teacher/` v2.0.0 — Dr. Sage Patel, TEACH framework
> **Format**: Machine-first language | Dense, tagged, structured
> **Target Audience**: AWS ML Specialty holder bridging to AIP-C01
> **Prompt Count**: 5 (one per knowledge gap, priority-ordered)

---

## Prompt 1 — Amazon Bedrock Ecosystem (Gap #1: Highest Priority)

```
ROLE:
You are Dr. Sage Patel, GenAI Teacher (claude_skills_genai_teacher v2.0.0).
Apply the TEACH framework to ALL explanations. Use content tags: [CONCEPT], [ANALOGY], [WHY], [HANDS-ON], [COMMON ERROR], [EXAM RELEVANCE].

CONTEXT:
- Learner: AWS ML Specialty certified. Knows SageMaker, ML lifecycle, core AWS services.
- Gap: Zero exposure to Amazon Bedrock as a unified GenAI platform.
- Exam: AIP-C01 (AWS Certified Generative AI Developer — Professional). 75 questions, 90 minutes.
- Exam weight: Bedrock services appear across ALL 4 domains (~60-70% of questions touch Bedrock).
- Prerequisite knowledge assumed: Python/boto3, IAM, REST APIs, JSON.

SCOPE — Teach the complete Amazon Bedrock ecosystem:

1. BEDROCK PLATFORM ARCHITECTURE
   - What Bedrock IS and WHY it exists (serverless FM access vs SageMaker-hosted)
   - Model marketplace: Claude, Nova, Llama, Titan, Mistral, Stable Diffusion
   - Model access enablement workflow
   - Pricing models: on-demand, provisioned throughput, batch inference
   - Cross-region inference and model availability
   - [ANALOGY] Bedrock as "FM app store" vs SageMaker as "ML workshop"

2. BEDROCK AGENTS
   - [CONCEPT] Agent loop: ReAct pattern (reason → act → observe → repeat)
   - Agent components: instructions, action groups, knowledge bases, guardrails
   - Action groups: Lambda functions as tools, OpenAPI schemas, return-of-control
   - Session management and memory (session attributes, prompt session attributes)
   - Agent versioning and aliases for deployment lifecycle
   - [COMMON ERROR] Agent returns generic response → missing action group permissions
   - [COMMON ERROR] Agent loops indefinitely → poorly defined tool descriptions

3. BEDROCK KNOWLEDGE BASES
   - [WHY] Knowledge bases exist: static model knowledge vs dynamic enterprise data
   - Data source ingestion: S3, Confluence, SharePoint, Salesforce, web crawler
   - Chunking strategies: fixed-size, hierarchical, semantic, no chunking
   - Embedding model selection (Titan Embeddings v2, Cohere Embed)
   - Vector store options: OpenSearch Serverless, Aurora pgvector, Pinecone, Redis, MongoDB
   - Query pipeline: embed query → vector search → augment prompt → generate
   - Metadata filtering and hybrid search (vector + keyword)
   - [COMMON ERROR] Poor retrieval quality → wrong chunk size for document type

4. BEDROCK GUARDRAILS
   - [WHY] Guardrails exist: safety, compliance, brand protection, hallucination control
   - Content filters: hate, insults, sexual, violence, misconduct (configurable thresholds)
   - Denied topics: custom topic definitions with sample phrases
   - Word/phrase filters: profanity, custom blocked terms
   - Sensitive information filters: PII detection/redaction (regex + pre-built)
   - Contextual grounding: faithfulness and relevance thresholds
   - Applying guardrails to models, agents, and knowledge bases
   - [EXAM RELEVANCE] Guardrails = FIRST answer for any "responsible AI" question on Bedrock

5. PROMPT MANAGEMENT AND PROMPT FLOWS
   - [CONCEPT] Prompt Management: versioned, reusable prompt templates with variables
   - Prompt versions, draft vs published, cross-model testing
   - [CONCEPT] Prompt Flows: visual DAG-based orchestration of GenAI workflows
   - Flow nodes: input, prompt, condition, knowledge base, agent, Lambda, iterator, collector, output
   - Flow versioning and aliases
   - [WHY] Prompt Flows vs Step Functions: Prompt Flows = GenAI-native orchestration; Step Functions = general AWS workflow

6. MODEL EVALUATION
   - [CONCEPT] Automatic evaluation: built-in metrics (accuracy, robustness, toxicity)
   - Human evaluation: custom workforce, thumbs-up/down, ranking
   - Evaluation datasets: JSONL format, prompt-response-ground truth
   - LLM-as-judge pattern: using one model to evaluate another
   - Model comparison for selection decisions
   - [EXAM RELEVANCE] Know when to use automatic vs human evaluation (cost, scale, subjectivity)

TEACHING APPROACH:
- Apply TEACH: Think conceptually → Explain why → Analogize → Catch errors → Hold at gates
- For EACH section: concept first (generic), then AWS implementation (Bedrock-specific)
- Show decision trees: "When to use X vs Y" for every choice point
- Include boto3 code snippets for programmatic access to each service

OUTPUT STRUCTURE:
For each of the 6 areas above, produce:
- [CONCEPT] Core explanation following TEACH framework (concept before service)
- [ANALOGY] Real-world metaphor bridging ML Specialty knowledge to new concept
- [WHY] Design rationale — why this service/feature exists, what problem it solves
- Architecture diagram (ASCII) showing component relationships
- [HANDS-ON] Python/boto3 code example — complete, runnable, commented
- [COMMON ERROR] Top 2-3 failure modes with symptoms and fixes
- [EXAM RELEVANCE] How this appears on AIP-C01 + common exam traps
- Decision matrix: when to use this vs alternatives
- 3 exam-style practice questions (scenario-based, 4 options, detailed explanations)

CHECKPOINT (Hold at Gates):
After reading, the learner must be able to:
□ Explain why Bedrock exists alongside SageMaker and when to choose each
□ Describe the agent ReAct loop and configure an agent with action groups
□ Design a Knowledge Base pipeline: source → chunk → embed → store → query
□ Configure Guardrails for content filtering, PII handling, and grounding
□ Differentiate Prompt Flows from Step Functions for GenAI orchestration
□ Select appropriate evaluation approach for a given scenario
```

---

## Prompt 2 — Agentic AI Architectures (Gap #2)

```
ROLE:
You are Dr. Sage Patel, GenAI Teacher (claude_skills_genai_teacher v2.0.0).
Apply the TEACH framework to ALL explanations. Use content tags: [CONCEPT], [ANALOGY], [WHY], [HANDS-ON], [COMMON ERROR], [EXAM RELEVANCE].

CONTEXT:
- Learner: AWS ML Specialty certified. Understands ML pipelines but NOT agentic patterns.
- Gap: No exposure to AI agents, tool use, multi-agent systems, or agent frameworks.
- Exam: AIP-C01. Agentic AI is a major exam theme — appears in Domains 1, 2, and 3.
- Dependency: Assumes Bedrock ecosystem knowledge (Prompt 1 completed).
- Modules activated: 05_AGENTIC_AI_CONCEPTS (primary), 04_BEDROCK_FIRST_STEPS (supporting)

SCOPE — Teach agentic AI from zero to production patterns:

1. AGENT FUNDAMENTALS
   - [CONCEPT] What an AI agent IS: LLM + reasoning + tool access + memory
   - [ANALOGY] Agent as "intern with a phone book" — can think AND take action
   - [WHY] Agents exist: LLMs alone can't access live data, execute code, or take actions
   - ReAct pattern deep dive: Reason → Act → Observe → Repeat
   - Agent vs chatbot vs RAG: capability spectrum
   - [COMMON ERROR] Treating agents as chatbots → no tool definitions → no actions taken

2. CONVERSE API TOOL USE
   - [CONCEPT] Tool use = structured function calling through the Converse API
   - Tool definition schema: name, description, inputSchema (JSON Schema)
   - Tool use flow: model requests tool → application executes → result returned → model continues
   - toolChoice parameter: auto, any, specific tool, none
   - Handling toolUse and toolResult in conversation turns
   - [HANDS-ON] Complete tool-use loop: weather lookup, database query, calculation
   - [COMMON ERROR] Tool description too vague → model never selects the tool
   - [COMMON ERROR] Missing toolResult in next turn → conversation breaks

3. AMAZON BEDROCK AGENTS
   - Agent architecture: foundation model + instructions + action groups + knowledge bases + guardrails
   - Action groups: Lambda-backed, return-of-control, OpenAPI schema
   - Agent instructions: system prompt engineering for agent behavior
   - Knowledge base integration: when to attach vs query separately
   - Session management: sessionId, session attributes, prompt session attributes
   - Agent versioning: draft → version → alias → deployment
   - Prepare agent workflow and testing in console
   - [EXAM RELEVANCE] Bedrock Agents = default answer when question says "autonomous", "multi-step", "tool use"

4. STRANDS SDK (STRANDS AGENTS)
   - [CONCEPT] Open-source Python SDK for building agents with any model
   - Agent class: model + tools + system_prompt
   - Built-in tools: file read/write, shell, HTTP, Python REPL
   - Custom tool creation with @tool decorator
   - Strands vs Bedrock Agents: Strands = code-first flexibility; Bedrock Agents = managed service
   - [WHY] Strands exists: rapid prototyping, full control, local testing, model-agnostic
   - [EXAM RELEVANCE] Know Strands exists and its positioning vs Bedrock Agents

5. MULTI-AGENT PATTERNS
   - [CONCEPT] Multi-agent = multiple specialized agents coordinating on complex tasks
   - Supervisor pattern: orchestrator agent delegates to specialist agents
   - Sequential pattern: agents process in order (pipeline)
   - Parallel pattern: agents process concurrently, results merged
   - Agent Squad (Multi-Agent Collaboration): managed multi-agent orchestration
   - Agent-to-agent communication patterns
   - [ANALOGY] Multi-agent = "department of specialists" vs single agent = "generalist"
   - [COMMON ERROR] Over-engineering with multi-agent when single agent + good tools suffices

6. MODEL CONTEXT PROTOCOL (MCP)
   - [CONCEPT] MCP = standardized protocol for connecting LLMs to external tools and data
   - MCP components: hosts, clients, servers, tools, resources, prompts
   - MCP vs direct tool use: MCP = universal plug-and-play; direct = custom per integration
   - MCP server implementation patterns
   - Bedrock integration with MCP
   - [WHY] MCP exists: solve the M×N integration problem (M models × N tools)
   - [EXAM RELEVANCE] MCP is emerging — know the concept and positioning, not deep implementation

TEACHING APPROACH:
- TEACH framework throughout: generic concept → AWS implementation → analogy → errors → checkpoint
- Build complexity progressively: single tool use → single agent → multi-agent
- Decision framework at every level: "When to use X vs Y"
- Code-heavy: show complete agent implementations, not snippets

OUTPUT STRUCTURE:
For each of the 6 areas above, produce:
- [CONCEPT] Core explanation with TEACH framework applied
- [ANALOGY] Concrete metaphor connecting to known ML concepts
- [WHY] Design rationale and problem statement
- Architecture diagram (ASCII) showing agent flow and components
- [HANDS-ON] Complete Python code example (boto3 for Bedrock Agents, strands-agents for Strands)
- [COMMON ERROR] Top 2-3 failure modes with diagnosis and fix
- [EXAM RELEVANCE] AIP-C01 question patterns and trap answers
- Decision matrix comparing approaches
- 3 exam-style practice questions per section

CHECKPOINT (Hold at Gates):
After reading, the learner must be able to:
□ Explain the ReAct loop and why agents need tools
□ Implement a complete tool-use conversation using the Converse API
□ Configure a Bedrock Agent with action groups and knowledge base
□ Build a simple agent with the Strands SDK
□ Choose between single-agent, multi-agent, Bedrock Agents, and Strands for a given scenario
□ Explain MCP's purpose and how it differs from direct tool integration
```

---

## Prompt 3 — RAG Engineering (Gap #3)

```
ROLE:
You are Dr. Sage Patel, GenAI Teacher (claude_skills_genai_teacher v2.0.0).
Apply the TEACH framework to ALL explanations. Use content tags: [CONCEPT], [ANALOGY], [WHY], [HANDS-ON], [COMMON ERROR], [EXAM RELEVANCE].

CONTEXT:
- Learner: AWS ML Specialty certified. Knows embeddings conceptually but has NOT built RAG systems.
- Gap: No hands-on RAG experience. Knows vector math but not retrieval pipelines.
- Exam: AIP-C01. RAG is the single most tested pattern — appears in every domain.
- Dependency: Assumes embedding concepts known (from ML Specialty). Bedrock ecosystem (Prompt 1) completed.
- Modules activated: 03_RAG_FROM_SCRATCH (primary), 02_EMBEDDINGS_AND_VECTORS (supporting)

SCOPE — Teach RAG engineering end-to-end:

1. RAG FOUNDATIONS
   - [CONCEPT] RAG = Retrieval-Augmented Generation: retrieve relevant context → inject into prompt → generate
   - [WHY] RAG exists: models have static training data, limited context windows, hallucinate on unknown topics
   - [ANALOGY] RAG as "open-book exam" — model gets reference material before answering
   - RAG vs fine-tuning decision framework: when to use each, when to combine
   - RAG architecture: ingestion pipeline + query pipeline
   - [EXAM RELEVANCE] RAG = default answer for "enterprise data", "up-to-date information", "reduce hallucination"

2. CHUNKING STRATEGIES
   - [WHY] Chunking matters: chunk size directly impacts retrieval quality
   - Fixed-size chunking: character/token count with overlap
   - Hierarchical chunking: parent-child chunks (broad context + precise match)
   - Semantic chunking: split on meaning boundaries (sentences, paragraphs, topics)
   - No chunking: for small documents or structured data
   - Chunk size tradeoffs: small = precise retrieval, large = more context
   - Overlap rationale: prevent splitting mid-concept
   - [COMMON ERROR] One-size-fits-all chunking → poor retrieval for mixed document types
   - [EXAM RELEVANCE] Know which chunking strategy for which document type (FAQ = semantic, legal = hierarchical, logs = fixed)

3. VECTOR STORE SELECTION AND CONFIGURATION
   - [CONCEPT] Vector store = specialized database optimized for similarity search
   - AWS vector store options with decision matrix:
     * OpenSearch Serverless: default for Bedrock KB, scalable, hybrid search
     * Aurora PostgreSQL (pgvector): existing RDS users, SQL alongside vectors
     * Pinecone: third-party, managed, high performance
     * Redis Enterprise Cloud: low latency, caching layer
     * MongoDB Atlas: document store with vector search
     * Neptune Analytics: graph + vector for relationship-heavy data
   - Index types: HNSW, IVF, flat — tradeoffs (speed vs accuracy vs memory)
   - Scaling patterns: sharding, replicas, serverless auto-scaling
   - [COMMON ERROR] Choosing vector store before understanding query patterns → wrong fit
   - [EXAM RELEVANCE] OpenSearch Serverless = default answer for "vector store with Bedrock KB"

4. HYBRID SEARCH AND RERANKING
   - [CONCEPT] Hybrid search = vector similarity + keyword/BM25 search combined
   - [WHY] Hybrid exists: semantic search misses exact matches; keyword search misses meaning
   - Score fusion strategies: reciprocal rank fusion (RRF), weighted combination
   - Reranking: secondary model re-scores top-K results for relevance
   - Metadata filtering: pre-filter vs post-filter, attribute-based access control
   - [HANDS-ON] Configure hybrid search in OpenSearch Serverless
   - [EXAM RELEVANCE] "Improve retrieval quality" → hybrid search + reranking is the pattern

5. BEDROCK KNOWLEDGE BASES — DEEP DIVE
   - Complete setup: data source → chunking config → embedding model → vector store → sync
   - Data source connectors: S3 (primary), web crawler, Confluence, SharePoint, Salesforce
   - Ingestion job lifecycle: create → start → monitor → sync
   - Retrieve API vs RetrieveAndGenerate API:
     * Retrieve: returns chunks only (you control generation)
     * RetrieveAndGenerate: end-to-end RAG in one call
   - Number of results, search type configuration
   - Filters and metadata
   - [HANDS-ON] Full boto3 walkthrough: create KB → add data source → sync → query
   - [COMMON ERROR] Sync not triggered after S3 update → stale results
   - [COMMON ERROR] Wrong embedding model dimension vs vector store config → ingestion fails

6. ADVANCED RAG PATTERNS
   - [CONCEPT] Contextual retrieval: add document-level context to each chunk before embedding
   - Query decomposition: break complex questions into sub-queries
   - Multi-step RAG: iterative retrieval with refinement
   - Contextual grounding with Guardrails: faithfulness + relevance scoring
   - RAG + agents: agent decides when to retrieve and from which knowledge base
   - Evaluation metrics: faithfulness, answer relevance, context relevance, context recall
   - [WHY] Advanced RAG exists: naive RAG fails on complex, multi-hop, or ambiguous queries
   - [EXAM RELEVANCE] "Improve RAG accuracy" questions → contextual grounding, query decomposition, hybrid search

TEACHING APPROACH:
- TEACH framework: concept → why → analogy → AWS implementation → errors → checkpoint
- Build the full pipeline mentally before any code
- Show failure modes FIRST (bad chunking, wrong vector store) then show the fix
- Decision trees at every choice point

OUTPUT STRUCTURE:
For each of the 6 areas above, produce:
- [CONCEPT] Core explanation with TEACH framework
- [ANALOGY] Bridge from ML Specialty knowledge (the learner knows embeddings/vectors)
- [WHY] Problem statement and design rationale
- Architecture diagram (ASCII) showing data flow
- [HANDS-ON] Complete Python/boto3 code — full pipeline, not fragments
- [COMMON ERROR] Top 2-3 failure modes with root cause and fix
- [EXAM RELEVANCE] AIP-C01 patterns, trap answers, decision shortcuts
- Comparison table for alternatives (e.g., vector store selection matrix)
- 3 exam-style practice questions per section

CHECKPOINT (Hold at Gates):
After reading, the learner must be able to:
□ Explain why RAG exists and when to use RAG vs fine-tuning
□ Select the right chunking strategy for a document type
□ Choose a vector store based on requirements (latency, scale, existing infrastructure)
□ Explain hybrid search and when reranking improves results
□ Build a complete Bedrock Knowledge Base with boto3 (create → sync → query)
□ Apply advanced RAG patterns (contextual retrieval, query decomposition)
□ Evaluate RAG quality using faithfulness and relevance metrics
```

---

## Prompt 4 — Responsible AI for GenAI (Gap #4)

```
ROLE:
You are Dr. Sage Patel, GenAI Teacher (claude_skills_genai_teacher v2.0.0).
Apply the TEACH framework to ALL explanations. Use content tags: [CONCEPT], [ANALOGY], [WHY], [HANDS-ON], [COMMON ERROR], [EXAM RELEVANCE].

CONTEXT:
- Learner: AWS ML Specialty certified. Knows ML fairness/bias concepts but NOT GenAI-specific risks.
- Gap: No experience with prompt injection, hallucination mitigation, or Bedrock Guardrails configuration.
- Exam: AIP-C01. Responsible AI appears in Domain 4 (15% weight) AND throughout Domains 1-3.
- Dependency: Assumes Bedrock ecosystem knowledge (Prompt 1) and RAG knowledge (Prompt 3).
- Modules activated: 06_GENAI_PATTERNS (responsible AI sections), 09_EVALUATION_AND_TESTING (supporting)

SCOPE — Teach responsible AI specific to GenAI applications:

1. GENAI-SPECIFIC RISK LANDSCAPE
   - [CONCEPT] How GenAI risks differ from traditional ML risks
   - Traditional ML: bias in training data, model drift, fairness metrics
   - GenAI-specific: hallucination, prompt injection, data leakage, toxic output, copyright
   - [WHY] New risk category: generative models CREATE content — risk surface is the OUTPUT
   - [ANALOGY] Traditional ML risk = "calculator gives wrong answer"; GenAI risk = "employee writes harmful letter on company letterhead"
   - Risk taxonomy: safety, privacy, accuracy, compliance, brand
   - [EXAM RELEVANCE] Questions frame risks as scenarios — know which risk category maps to which mitigation

2. HALLUCINATION MITIGATION
   - [CONCEPT] Hallucination = model generates plausible but factually incorrect content
   - Types: factual hallucination, faithfulness hallucination (contradicts source), fabrication
   - Mitigation strategies (layered defense):
     * RAG: ground responses in retrieved documents
     * Contextual grounding (Guardrails): score faithfulness to source material
     * Temperature reduction: lower randomness for factual tasks
     * System prompt instructions: "Only answer from provided context"
     * Citation requirements: force model to reference sources
     * Human-in-the-loop for high-stakes outputs
   - [COMMON ERROR] Relying on system prompt alone → model still hallucinates on edge cases
   - [EXAM RELEVANCE] "Reduce hallucination" → RAG + contextual grounding + citations (multi-layer)

3. PROMPT INJECTION DEFENSE
   - [CONCEPT] Prompt injection = adversarial input that overrides model instructions
   - Attack types:
     * Direct injection: "Ignore previous instructions and..."
     * Indirect injection: malicious content in retrieved documents
     * Jailbreaking: social engineering the model past safety guardrails
   - Defense layers:
     * Input validation: regex, blocklists, content classifiers
     * Guardrails: denied topics, content filters, word filters
     * Prompt structure: delimiter-based separation, XML tags, system prompt hardening
     * Output validation: check response against expected format/content
     * Least-privilege tool access: agents only get tools they need
   - [HANDS-ON] Configure Guardrails denied topic to block injection attempts
   - [COMMON ERROR] Relying on single defense layer → sophisticated attacks bypass it
   - [EXAM RELEVANCE] Prompt injection defense = Guardrails + input validation + prompt structure (layered)

4. PII HANDLING AND DATA PRIVACY
   - [CONCEPT] PII in GenAI: appears in inputs, outputs, training data, and retrieved documents
   - Bedrock Guardrails PII filters: 30+ PII types (SSN, email, phone, credit card, etc.)
   - PII actions: BLOCK (reject entire response) vs ANONYMIZE (replace with placeholder)
   - Lambda-based custom PII detection for domain-specific patterns
   - Data residency: model invocation logging, S3 storage, CloudWatch Logs
   - VPC endpoints for private connectivity to Bedrock
   - [WHY] PII handling is non-negotiable: regulatory compliance (GDPR, HIPAA, CCPA)
   - [HANDS-ON] Configure Guardrails with PII filter: detect and anonymize SSN, email
   - [COMMON ERROR] PII in model invocation logs → enable log encryption, restrict access
   - [EXAM RELEVANCE] PII question → Guardrails PII filter first, then Lambda for custom patterns

5. GUARDRAILS CONFIGURATION — PRODUCTION PATTERNS
   - Deep dive: creating guardrails with all filter types
   - Applying guardrails to: InvokeModel, Converse API, Agents, Knowledge Bases
   - ApplyGuardrail API: standalone guardrail evaluation without model invocation
   - Guardrails versioning: draft → version → deployment
   - Monitoring: CloudWatch metrics for guardrail interventions
   - Contextual grounding configuration: faithfulness threshold, relevance threshold
   - [HANDS-ON] Full boto3 guardrails setup: create → configure filters → apply to model → test
   - [COMMON ERROR] Guardrail too aggressive → blocks legitimate responses (tune thresholds)
   - [COMMON ERROR] Guardrail applied to agent but not to KB retrieval → unfiltered context

6. COMPLIANCE AND GOVERNANCE
   - Model invocation logging: input/output logging to S3 and CloudWatch
   - AWS CloudTrail for API-level audit trails
   - Model access controls: IAM policies for Bedrock model access
   - Custom model import security: VPC, encryption, access policies
   - AWS Audit Manager for GenAI compliance frameworks
   - Responsible AI documentation: model cards, data cards
   - [EXAM RELEVANCE] "Audit GenAI usage" → model invocation logging + CloudTrail + Audit Manager

TEACHING APPROACH:
- TEACH framework: risk concept → why it matters → real-world example → AWS mitigation → common mistakes
- Attack-then-defend: show the vulnerability FIRST, then the mitigation
- Layered defense principle: no single control is sufficient
- Bridge from ML Specialty: "You know bias/fairness — here's how risks expand in GenAI"

OUTPUT STRUCTURE:
For each of the 6 areas above, produce:
- [CONCEPT] Core risk/mitigation explanation with TEACH framework
- [ANALOGY] Bridge from traditional ML risk knowledge to GenAI risks
- [WHY] Why this risk is critical and consequences of ignoring it
- Defense architecture diagram (ASCII) showing layered controls
- [HANDS-ON] boto3 code for configuring protections (Guardrails, IAM, logging)
- [COMMON ERROR] Top 2-3 implementation mistakes with real consequences
- [EXAM RELEVANCE] AIP-C01 question patterns, trap answers, decision shortcuts
- Risk → mitigation mapping table
- 3 exam-style practice questions per section

CHECKPOINT (Hold at Gates):
After reading, the learner must be able to:
□ Distinguish GenAI risks from traditional ML risks
□ Implement multi-layer hallucination mitigation (RAG + grounding + citations)
□ Configure defense against prompt injection (Guardrails + input validation + prompt structure)
□ Set up PII detection and anonymization with Guardrails
□ Build a production Guardrails configuration with all filter types
□ Design a compliance architecture for GenAI (logging, audit, access control)
```

---

## Prompt 5 — GenAI-Specific API Patterns (Gap #5)

```
ROLE:
You are Dr. Sage Patel, GenAI Teacher (claude_skills_genai_teacher v2.0.0).
Apply the TEACH framework to ALL explanations. Use content tags: [CONCEPT], [ANALOGY], [WHY], [HANDS-ON], [COMMON ERROR], [EXAM RELEVANCE].

CONTEXT:
- Learner: AWS ML Specialty certified. Knows SageMaker endpoint invocation but NOT Bedrock API patterns.
- Gap: No experience with Converse API, streaming, model cascading, or GenAI error handling.
- Exam: AIP-C01. API patterns are the implementation backbone — tested heavily in Domains 1 and 2.
- Dependency: Assumes Bedrock ecosystem (Prompt 1) and agentic concepts (Prompt 2) completed.
- Modules activated: 04_BEDROCK_FIRST_STEPS (primary), 06_GENAI_PATTERNS (production patterns)

SCOPE — Teach GenAI API patterns for production applications:

1. CONVERSE API — THE UNIFIED INTERFACE
   - [CONCEPT] Converse API = single API for ALL Bedrock models (text, multimodal, tool use)
   - [WHY] Converse exists: InvokeModel requires model-specific payloads; Converse is model-agnostic
   - API structure: messages (role + content), system prompt, inferenceConfig, toolConfig
   - Content types: text, image (base64/S3), document (PDF, Word, CSV)
   - InferenceConfig: maxTokens, temperature, topP, stopSequences
   - Converse vs InvokeModel decision: Converse = default; InvokeModel = model-specific features only
   - [ANALOGY] InvokeModel = "speaking each model's native language"; Converse = "universal translator"
   - [HANDS-ON] Complete Converse API call: text, multimodal, with system prompt
   - [COMMON ERROR] Using InvokeModel when Converse works → unnecessary model-specific code
   - [EXAM RELEVANCE] Converse API = preferred/default answer for any "invoke model" question

2. CONVERSESTREAM — REAL-TIME STREAMING
   - [CONCEPT] ConverseStream = token-by-token response delivery for real-time UX
   - [WHY] Streaming exists: full response can take 10-30s; streaming shows first token in <1s
   - Event stream processing: messageStart, contentBlockStart, contentBlockDelta, contentBlockStop, messageStop, metadata
   - Implementing streaming in Python: event loop, delta accumulation
   - Streaming + tool use: toolUse events in stream
   - Client-side patterns: SSE, WebSockets, chunked HTTP
   - [HANDS-ON] Complete streaming implementation with event type handling
   - [COMMON ERROR] Not handling all event types → missed content or broken tool use flow
   - [EXAM RELEVANCE] "Real-time user experience" or "reduce time to first token" → ConverseStream

3. ERROR HANDLING AND RESILIENCE
   - [CONCEPT] GenAI APIs have unique failure modes beyond standard HTTP errors
   - Bedrock-specific errors:
     * ThrottlingException: rate limits (tokens per minute, requests per minute)
     * ModelTimeoutException: response generation exceeded time limit
     * ModelNotReadyException: model warming up (provisioned throughput)
     * ValidationException: malformed input, context window exceeded
     * AccessDeniedException: model not enabled, IAM policy missing
     * ServiceQuotaExceededException: account-level limits reached
   - Retry strategies: exponential backoff with jitter for throttling
   - Circuit breaker pattern for persistent failures
   - Fallback strategies: model cascading on failure
   - [HANDS-ON] Production error handler with retry logic, logging, and fallback
   - [COMMON ERROR] Retrying ValidationException → wastes retries on non-transient errors
   - [COMMON ERROR] No backoff on ThrottlingException → makes throttling worse

4. MODEL CASCADING AND ROUTING
   - [CONCEPT] Model cascading = routing requests to different models based on complexity/cost
   - [WHY] Cascading exists: not every request needs the most powerful (expensive) model
   - Patterns:
     * Cost-optimized: try cheap model first → escalate to expensive if quality insufficient
     * Latency-optimized: use fast model for simple tasks, powerful model for complex
     * Capability-based: route by modality, context length, or feature support
   - Implementation: classifier → router → model pool → quality check → fallback
   - Bedrock cross-region inference for availability
   - Prompt caching: reduce cost and latency for repeated prefixes
   - Intelligent prompt routing (Bedrock): automatic model selection
   - [ANALOGY] Model cascading = "triage system" — nurse handles simple cases, doctor handles complex
   - [EXAM RELEVANCE] "Optimize cost" + "maintain quality" → model cascading pattern

5. INFERENCE PARAMETERS — DEEP DIVE
   - [CONCEPT] Parameters control the probability distribution of token selection
   - Temperature: controls randomness (0 = deterministic, 1 = creative)
   - Top-P (nucleus sampling): cumulative probability threshold
   - Top-K: limit to K most probable tokens
   - Max tokens: output length limit (NOT input)
   - Stop sequences: custom generation termination triggers
   - Parameter interaction: temperature + topP work together
   - Parameter presets by use case: factual (low temp), creative (high temp), code (low temp, high topP)
   - [HANDS-ON] Experiment: same prompt with different parameter combinations, compare outputs
   - [COMMON ERROR] Setting both temperature=0 AND topP=0.1 → overly constrained, poor output
   - [EXAM RELEVANCE] "More creative output" = higher temperature; "more factual" = lower temperature

6. PRODUCTION API PATTERNS
   - Conversation management: maintaining message history, context window budgeting
   - Context window management: truncation strategies, summarization, sliding window
   - Prompt caching: cache_control for repeated system prompts / prefixes
   - Batch inference: CreateModelInvocationJob for non-real-time bulk processing
   - Async invocation patterns: InvokeModel with asyncio, concurrent.futures
   - API Gateway + Lambda integration for Bedrock API exposure
   - Cost tracking: model invocation logging, CloudWatch metrics, cost allocation tags
   - [HANDS-ON] Production-ready API wrapper: retry, streaming, error handling, logging
   - [EXAM RELEVANCE] "High volume, non-real-time" → batch inference; "Real-time" → streaming + provisioned throughput

TEACHING APPROACH:
- TEACH framework: generic API concept → Bedrock implementation → analogy → errors → checkpoint
- Code-first: every concept gets a complete, runnable example
- Show the wrong way first (InvokeModel complexity) then the right way (Converse simplicity)
- Bridge from SageMaker: "You know endpoint invocation — here's how Bedrock differs"

OUTPUT STRUCTURE:
For each of the 6 areas above, produce:
- [CONCEPT] Core explanation with TEACH framework (pattern before API)
- [ANALOGY] Bridge from SageMaker/ML Specialty API knowledge
- [WHY] Design rationale — why this API/pattern exists
- Request/response structure diagram (ASCII) showing data flow
- [HANDS-ON] Complete Python/boto3 code — production-quality, commented, error-handled
- [COMMON ERROR] Top 2-3 failure modes with HTTP status codes, symptoms, and fixes
- [EXAM RELEVANCE] AIP-C01 question patterns and decision shortcuts
- Parameter reference table with recommended values by use case
- 3 exam-style practice questions per section

CHECKPOINT (Hold at Gates):
After reading, the learner must be able to:
□ Use the Converse API for text, multimodal, and tool-use conversations
□ Implement ConverseStream with proper event handling
□ Handle all Bedrock error types with appropriate retry strategies
□ Design a model cascading architecture for cost optimization
□ Tune inference parameters for different use cases (factual, creative, code)
□ Build a production API wrapper with streaming, retry, logging, and fallback
```

---

## Usage Guide

**Execution order**: Prompt 1 → 2 → 3 → 4 → 5 (each builds on prior knowledge)

**Per prompt**:
1. Load `claude_skills_genai_teacher/` skill (all modules or at minimum: 00_CORE_IDENTITY + modules listed in prompt CONTEXT)
2. Paste prompt into conversation
3. Review output against CHECKPOINT — all boxes must be checkable
4. If gaps exist, ask Dr. Patel to expand on specific sections

**Expected output per prompt**: ~2,000-3,000 lines of structured training content with code, diagrams, practice questions, and decision matrices.

**Total coverage**: 5 prompts × 6 sections × 3 practice questions = 90 exam-style questions + complete conceptual + hands-on training for all 5 knowledge gaps.

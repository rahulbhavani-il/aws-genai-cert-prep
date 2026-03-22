# AWS Certified Generative AI Developer - Professional (AIP-C01) Study Content Prompts

> **Purpose**: Machine-optimized prompts for Claude Opus to generate detailed study content
> **Exam**: AIP-C01 | 75 questions (65 scored + 10 unscored) | 90 minutes | Pass: 750/1000
> **Domain Weights**: D1=31%, D2=26%, D3=20%, D4=12%, D5=11%

---

## How to Use These Prompts

Copy each prompt into a fresh Claude Opus conversation. Each prompt is self-contained with:
- Exact scope boundaries from the official exam guide
- Required AWS services and concepts to cover
- Output structure specification
- Exam weight context for depth calibration

---

## DOMAIN 1: Foundation Model Integration, Data Management, and Compliance (31%)

### Prompt 1.1 — Analyzing Requirements and Designing GenAI Solutions

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Analyze requirements and design GenAI solutions"
- Target audience: Developers with 2+ years AWS experience and 1+ year GenAI hands-on experience

SCOPE — Cover ALL of the following skills with production-grade depth:

1. ARCHITECTURAL DESIGN FOR GENAI
   - Creating comprehensive architectural designs that align with business needs and technical constraints
   - Selecting appropriate foundation models, integration patterns, and deployment strategies
   - Decision frameworks: when to use Amazon Bedrock vs SageMaker AI vs custom solutions
   - Reference architectures: simple Q&A, RAG applications, conversational agents, multi-model pipelines

2. PROOF-OF-CONCEPT VALIDATION
   - Developing technical proof-of-concept implementations to validate feasibility
   - Performance characteristic testing and business value assessment before full-scale deployment
   - Using Amazon Bedrock playground and APIs for rapid prototyping
   - Metrics to evaluate: latency, token consumption, output quality, cost per request

3. STANDARDIZED TECHNICAL COMPONENTS
   - Creating standardized components for consistent implementation across deployments
   - AWS Well-Architected Framework application to GenAI workloads
   - AWS Well-Architected Tool Generative AI Lens — key pillars and review process
   - Reusable patterns: prompt templates, guardrail configurations, knowledge base setups

OUTPUT STRUCTURE:
For each skill area, provide:
- Core concepts with technical depth (what, why, how)
- AWS service mappings (which service solves which problem)
- Architecture diagrams in ASCII format
- Python/boto3 code examples where applicable
- Common exam scenario patterns and how to answer them
- Anti-patterns and traps (what NOT to choose on the exam)
- 3 exam-style practice questions with detailed answer explanations

EXAM STRATEGY NOTES TO INCLUDE:
- AWS-native solutions are preferred over third-party
- Managed/serverless preferred over self-hosted when requirements allow
- Simplest solution that meets requirements is usually correct
- Well-Architected Framework is the standard for architectural decisions
```

### Prompt 1.2 — Selecting and Configuring Foundation Models

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Select and configure FMs"
- This is one of the highest-tested areas — model selection appears in nearly every domain

SCOPE — Cover ALL of the following skills with production-grade depth:

1. MODEL ASSESSMENT AND SELECTION
   - Assessing and choosing FMs for optimal alignment with business use cases
   - Performance benchmarks, capability analysis, limitation evaluation
   - Model comparison framework: Claude (Anthropic), Llama (Meta), Titan (Amazon), Cohere, Mistral, AI21, Stability AI
   - Selection criteria: quality, latency, cost, context window, multimodal support, fine-tuning support
   - Encoder-only vs decoder-only vs encoder-decoder architectures and when each applies

2. DYNAMIC MODEL SELECTION ARCHITECTURE
   - Flexible architecture patterns enabling dynamic model selection and provider switching WITHOUT code modifications
   - Using AWS Lambda for model routing logic
   - Amazon API Gateway for request/response transformation
   - AWS AppConfig for dynamic configuration management
   - Model abstraction layers and the Amazon Bedrock Converse API as a unified interface

3. RESILIENT AI SYSTEMS
   - Designing resilient AI systems for continuous operation during service disruptions
   - AWS Step Functions circuit breaker patterns for GenAI
   - Amazon Bedrock Cross-Region Inference for models with limited regional availability
   - Cross-Region model deployment strategies
   - Graceful degradation strategies (fallback models, cached responses, reduced functionality)

4. FM CUSTOMIZATION LIFECYCLE MANAGEMENT
   - Model customization deployment and lifecycle management
   - Amazon SageMaker AI for deploying domain-specific fine-tuned models
   - Parameter-efficient adaptation techniques: LoRA, QLoRA, adapters
   - SageMaker Model Registry for versioning and deploying customized models
   - Automated deployment pipelines for model updates
   - Rollback strategies for failed deployments
   - Lifecycle management: retiring and replacing models

OUTPUT STRUCTURE:
For each skill area, provide:
- Deep technical explanation with AWS service specifics
- Decision trees and comparison tables
- Architecture diagrams (ASCII)
- Code examples (Python/boto3) for key operations
- Inference parameter tuning: temperature, topP, topK, maxTokens, stopSequences
- Pricing model comparison: on-demand vs provisioned throughput vs batch inference
- 4 exam-style practice questions with detailed answer explanations

KEY EXAM TRAPS TO HIGHLIGHT:
- Bedrock = simplest/serverless; SageMaker = full control/custom
- Converse API = unified interface (preferred); InvokeModel = model-specific
- Provisioned Throughput = predictable high volume; On-Demand = variable/low volume
- Batch Inference = non-real-time bulk processing (up to 50% savings)
- Trainium = training; Inferentia = inference (names contain the hint)
```

### Prompt 1.3 — Data Validation and Processing Pipelines for FM Consumption

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Implement data validation and processing pipelines for FM consumption"
- Focus: Data quality, multimodal processing, input formatting, and data enhancement

SCOPE — Cover ALL of the following skills with production-grade depth:

1. DATA VALIDATION WORKFLOWS
   - Creating comprehensive data validation workflows ensuring data meets quality standards for FM consumption
   - AWS Glue Data Quality for automated data quality rules and monitoring
   - SageMaker Data Wrangler for data preparation and transformation
   - Custom Lambda functions for validation logic
   - Amazon CloudWatch metrics for data quality monitoring
   - Validation criteria: completeness, consistency, format compliance, encoding, token limits

2. MULTIMODAL DATA PROCESSING
   - Creating data processing workflows for complex data types: text, image, audio, tabular
   - Amazon Bedrock multimodal models for processing mixed content
   - SageMaker Processing for batch data transformation
   - AWS Transcribe for audio-to-text conversion
   - Advanced multimodal pipeline architectures combining multiple data types
   - Handling PDFs, Word docs, HTML, CSV with Amazon Textract integration

3. INPUT DATA FORMATTING
   - Formatting input data for FM inference according to model-specific requirements
   - JSON formatting for Amazon Bedrock API requests (Converse API vs InvokeModel formats)
   - Structured data preparation for SageMaker AI endpoints
   - Conversation formatting for dialog-based applications (message history, system prompts)
   - JSONL format for training/fine-tuning data

4. INPUT DATA QUALITY ENHANCEMENT
   - Enhancing input data quality to improve FM response quality and consistency
   - Using Amazon Bedrock to reformat and normalize text
   - Amazon Comprehend for entity extraction and language detection
   - Lambda functions for data normalization, deduplication, and enrichment
   - Pre-processing pipelines: cleaning, tokenization estimation, context window management

OUTPUT STRUCTURE:
For each skill area, provide:
- Technical deep dive with pipeline architecture
- AWS service integration patterns (ASCII diagrams)
- Code examples for each processing step (Python/boto3)
- Data format examples (JSON, JSONL) with annotations
- Error handling patterns for data quality issues
- 3 exam-style practice questions with detailed answer explanations

IMPORTANT EXAM PATTERNS:
- Use purpose-built AI services (Textract, Comprehend, Transcribe) BEFORE sending to FMs
- Data validation happens BEFORE FM consumption, not after
- Glue Data Quality for automated rules; Lambda for custom validation
- Always consider token limits when preparing input data
```

### Prompt 1.4 — Designing and Implementing Vector Store Solutions

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Design and implement vector store solutions"
- Vector stores are foundational to RAG — one of the most heavily tested patterns

SCOPE — Cover ALL of the following skills with production-grade depth:

1. ADVANCED VECTOR DATABASE ARCHITECTURES
   - Creating vector database architectures for FM augmentation enabling efficient semantic retrieval
   - Amazon Bedrock Knowledge Bases for hierarchical organization
   - Amazon OpenSearch Service with Neural plugin for Bedrock integration and topic-based segmentation
   - Amazon RDS (Aurora PostgreSQL with pgvector) with S3 document repositories
   - Amazon DynamoDB with vector databases for metadata and embeddings
   - Comparison table: OpenSearch Serverless vs Aurora pgvector vs Pinecone vs Redis Enterprise vs MongoDB Atlas
   - HNSW vs IVFFlat indexing algorithms — trade-offs and when to use each

2. METADATA FRAMEWORKS
   - Developing comprehensive metadata frameworks for search precision and context awareness
   - S3 object metadata for document timestamps
   - Custom attributes for authorship information
   - Tagging systems for domain classification
   - Metadata filtering in Bedrock Knowledge Bases for access control
   - Metadata schema design best practices

3. HIGH-PERFORMANCE VECTOR ARCHITECTURES AT SCALE
   - Implementing high-performance vector database architectures for semantic search at scale
   - OpenSearch sharding strategies for vector indices
   - Multi-index approaches for specialized domains
   - Hierarchical indexing techniques
   - Embedding dimension selection trade-offs (256 vs 512 vs 1024)
   - Performance tuning: approximate vs exact nearest neighbor search

4. INTEGRATION COMPONENTS
   - Using AWS services to create integration components connecting vector stores with external resources
   - Document management systems, knowledge bases, internal wikis integration
   - Bedrock Knowledge Base data source connectors: S3, Web Crawlers, Confluence, SharePoint, Salesforce
   - Custom data source integration via Lambda

5. DATA MAINTENANCE SYSTEMS
   - Designing data maintenance systems ensuring vector stores contain current and accurate information
   - Incremental update mechanisms for vector stores
   - Real-time change detection systems (EventBridge, S3 event notifications)
   - Automated synchronization workflows
   - Scheduled refresh pipelines (Bedrock KB sync jobs)
   - Handling document deletions and updates in vector indices

OUTPUT STRUCTURE:
For each skill area, provide:
- Architecture deep dive with component relationships
- AWS service configuration details
- Code examples for vector store setup and querying (Python/boto3)
- Performance benchmarking guidance
- Cost analysis considerations
- 4 exam-style practice questions with detailed answer explanations

KEY EXAM DECISION POINTS:
- OpenSearch Serverless = default for Bedrock KB (VECTORSEARCH collection type)
- Aurora pgvector = when you already have Aurora or need relational + vector
- Metadata filtering = how you implement document-level access control in RAG
- Higher dimensions = better quality, more cost; Lower dimensions = faster, cheaper
```

### Prompt 1.5 — Designing Retrieval Mechanisms for FM Augmentation

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Design retrieval mechanisms for FM augmentation"
- RAG is the #1 most-tested GenAI pattern on professional-level AWS exams

SCOPE — Cover ALL of the following skills with production-grade depth:

1. DOCUMENT SEGMENTATION (CHUNKING)
   - Developing effective document segmentation approaches for optimal retrieval
   - Amazon Bedrock chunking capabilities: fixed-size, semantic, hierarchical, no chunking
   - Lambda functions for custom fixed-size chunking implementation
   - Custom processing for hierarchical chunking based on content structure
   - Chunk size optimization: the 300-500 token sweet spot, overlap percentages
   - Document type to chunking strategy mapping (FAQs, manuals, legal docs, code)

2. EMBEDDING SOLUTIONS
   - Selecting and configuring optimal embedding solutions for semantic search
   - Amazon Titan Embeddings V2: dimensionality options (256/512/1024), domain fit
   - Evaluating performance characteristics of Amazon Bedrock embedding models
   - Titan Multimodal Embeddings for text+image search
   - Cohere Embed for multilingual requirements
   - Lambda functions for batch embedding generation
   - Embedding model selection decision framework

3. VECTOR SEARCH DEPLOYMENT
   - Deploying and configuring vector search solutions for semantic search
   - OpenSearch Service with vector search capabilities (HNSW, FAISS)
   - Amazon Aurora with pgvector extension
   - Amazon Bedrock Knowledge Bases with managed vector store functionality
   - Index configuration, similarity metrics (cosine, dot product, L2)

4. ADVANCED SEARCH ARCHITECTURES
   - Creating advanced search architectures for improved relevance and accuracy
   - OpenSearch for semantic search
   - Hybrid search combining keywords and vectors (BM25 + vector similarity)
   - Amazon Bedrock reranker models for result reordering
   - Weighted scoring strategies for hybrid results

5. SOPHISTICATED QUERY HANDLING
   - Developing query handling systems for improved retrieval effectiveness
   - Amazon Bedrock for query expansion (reformulating queries for better retrieval)
   - Lambda functions for query decomposition (breaking complex queries into sub-queries)
   - Step Functions for query transformation pipelines
   - Multi-query retrieval patterns

6. CONSISTENT ACCESS MECHANISMS
   - Creating consistent access mechanisms for seamless FM integration
   - Function calling interfaces for vector search
   - Model Context Protocol (MCP) clients for vector queries
   - Standardized API patterns for retrieval augmentation
   - RetrieveAndGenerate vs Retrieve-only API patterns in Bedrock KB

OUTPUT STRUCTURE:
For each skill area, provide:
- Complete RAG pipeline architecture (ingest → retrieve → augment → generate → cite)
- Detailed configuration examples with code (Python/boto3)
- Performance optimization techniques
- Failure modes and solutions (irrelevant results, missing info, hallucination despite correct docs)
- 5 exam-style practice questions with detailed answer explanations

CRITICAL EXAM PATTERNS:
- Hierarchical chunking is newest and most effective for long documents
- Hybrid search = recommended for production RAG (semantic + keyword)
- Temperature 0.0-0.2 for factual RAG responses
- RAG = knowledge access; Fine-tuning = behavior change
- "Proper nouns failing" or "product codes missed" → hybrid search or keyword search
- "Reduce hallucinations with source data" → RAG, not fine-tuning
```

### Prompt 1.6 — Prompt Engineering Strategies and Governance

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Foundation Model Integration, Data Management, and Compliance" (31% of exam)
- Task: "Implement prompt engineering strategies and governance for FM interactions"
- Prompt engineering is the first-line approach for ALL GenAI tasks — always try before fine-tuning

SCOPE — Cover ALL of the following skills with production-grade depth:

1. MODEL INSTRUCTION FRAMEWORKS
   - Creating effective model instruction frameworks to control FM behavior and outputs
   - Amazon Bedrock Prompt Management for enforcing role definitions
   - Amazon Bedrock Guardrails for enforcing responsible AI guidelines
   - Template configurations for formatting responses
   - System prompt design patterns: role, constraints, output format, examples

2. INTERACTIVE AI SYSTEMS WITH CONTEXT
   - Building interactive AI systems maintaining context and improving user interactions
   - Step Functions for clarification workflows (multi-turn disambiguation)
   - Amazon Comprehend for intent recognition in user inputs
   - DynamoDB for conversation history storage and retrieval
   - Context window management: summarization, sliding window, selective history

3. PROMPT MANAGEMENT AND GOVERNANCE
   - Implementing comprehensive prompt management and governance systems
   - Amazon Bedrock Prompt Management: parameterized templates, approval workflows
   - Amazon S3 for template repositories with versioning
   - AWS CloudTrail for tracking prompt template usage
   - Amazon CloudWatch Logs for logging prompt access and performance
   - Prompt versioning, A/B testing, and rollback strategies

4. QUALITY ASSURANCE FOR PROMPTS
   - Developing quality assurance systems for prompt effectiveness and reliability
   - Lambda functions for verifying expected output format and content
   - Step Functions for testing edge cases systematically
   - CloudWatch for prompt regression testing (detecting degradation over time)
   - Golden dataset evaluation: comparing prompt outputs against known-good responses

5. ADVANCED PROMPTING TECHNIQUES
   - Enhancing FM performance through iterative prompt refinement
   - Structured input components and output format specifications
   - Chain-of-thought instruction patterns (step-by-step reasoning)
   - Few-shot learning with example selection strategies
   - Feedback loops for continuous prompt improvement
   - Zero-shot vs few-shot vs chain-of-thought vs ReAct — decision framework

6. COMPLEX PROMPT SYSTEMS
   - Designing complex prompt systems for sophisticated tasks
   - Amazon Bedrock Prompt Flows for sequential prompt chains
   - Conditional branching based on model responses
   - Reusable prompt components (composable prompt architecture)
   - Integrated pre-processing and post-processing steps
   - Prompt chaining patterns: classify → route → generate → validate

OUTPUT STRUCTURE:
For each skill area, provide:
- Detailed technique explanation with examples
- AWS service configuration and integration code (Python/boto3)
- Prompt template examples (system prompt, user prompt, few-shot examples)
- Governance workflow diagrams (ASCII)
- 4 exam-style practice questions with detailed answer explanations

EXAM STRATEGY:
- Prompt engineering is ALWAYS the first approach before fine-tuning or continued pre-training
- Amazon Bedrock Prompt Management = AWS-native answer for prompt governance
- Bedrock Prompt Flows = no-code/low-code prompt chaining
- Temperature=0 for deterministic/factual; Temperature=0.7-1.0 for creative
- Avoid: vague instructions, no output format, conflicting instructions, prompt injection vulnerability
```

---

## DOMAIN 2: Implementation and Integration (26%)

### Prompt 2.1 — Agentic AI Solutions and Tool Integrations

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Implementation and Integration" (26% of exam)
- Task: "Implement agentic AI solutions and tool integrations"
- Agentic AI is a rapidly growing exam topic covering autonomous systems, multi-agent, and MCP

SCOPE — Cover ALL of the following skills with production-grade depth:

1. INTELLIGENT AUTONOMOUS SYSTEMS
   - Developing intelligent autonomous systems with memory and state management
   - Strands Agents and AWS Agent Squad for multi-agent systems
   - Model Context Protocol (MCP) for agent-tool interactions
   - Amazon Bedrock Agents: foundation model, instructions, action groups, knowledge bases, guardrails
   - Agent session management and conversation continuity
   - Memory patterns: short-term (session), long-term (DynamoDB), episodic

2. STRUCTURED REASONING SYSTEMS
   - Creating advanced problem-solving systems for complex problem decomposition
   - Step Functions implementing ReAct patterns (Reason + Act loops)
   - Chain-of-thought reasoning approaches in agent instructions
   - Task decomposition and planning strategies
   - Reasoning traces for debugging agent behavior

3. SAFEGUARDED AI WORKFLOWS
   - Developing safeguarded AI workflows for controlled FM behavior
   - Step Functions for stopping conditions and workflow limits
   - Lambda functions for timeout mechanisms
   - IAM policies for enforcing resource boundaries
   - Circuit breakers to mitigate cascading failures
   - Return of Control for human-in-the-loop approval

4. MODEL COORDINATION SYSTEMS
   - Creating sophisticated model coordination for multi-model performance
   - Specialized FMs for complex tasks (router model + specialist models)
   - Custom aggregation logic for model ensembles
   - Model selection frameworks (cost-quality routing)
   - Supervisor agent pattern, sequential pipeline, parallel fanout

5. HUMAN-AI COLLABORATION
   - Developing collaborative AI systems with human expertise
   - Step Functions for review and approval processes
   - API Gateway for feedback collection mechanisms
   - Human augmentation patterns: human-in-the-loop, human-on-the-loop
   - Amazon Connect integration for agent-to-human handoff

6. TOOL INTEGRATIONS
   - Implementing intelligent tool integrations extending FM capabilities
   - Strands API for custom behaviors
   - Standardized function definitions (OpenAPI schema vs Function schema)
   - Lambda functions for error handling and parameter validation
   - Converse API tool use / function calling patterns
   - Tool result processing and multi-turn tool interactions

7. MCP (MODEL CONTEXT PROTOCOL) SERVERS
   - Developing model extension frameworks enhancing FM capabilities
   - Lambda functions for stateless MCP servers (lightweight tool access)
   - Amazon ECS for MCP servers providing complex tools
   - MCP client libraries for consistent access patterns
   - MCP server design patterns and deployment on AWS

OUTPUT STRUCTURE:
For each skill area, provide:
- Architecture deep dive with component diagrams (ASCII)
- Complete code examples: agent creation, action group Lambda, tool use via Converse API
- Multi-agent architecture patterns with trade-offs
- MCP implementation examples
- 5 exam-style practice questions with detailed answer explanations

KEY EXAM DISTINCTIONS:
- Bedrock Agents = open-ended, conversational, autonomous decisions
- Step Functions = deterministic pipelines, auditable, predictable
- Return of Control = human approval for high-risk actions
- Function schema = simpler than OpenAPI schema (exam answer for "simplest")
- MCP = standardized protocol for tool access (new exam topic)
- Strands Agents / AWS Agent Squad = AWS-native multi-agent framework
```

### Prompt 2.2 — Model Deployment Strategies

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Implementation and Integration" (26% of exam)
- Task: "Implement model deployment strategies"
- Covers deployment patterns from serverless Bedrock to self-hosted SageMaker endpoints

SCOPE — Cover ALL of the following skills with production-grade depth:

1. FM DEPLOYMENT BASED ON APPLICATION NEEDS
   - Deploying FMs based on specific application needs and performance requirements
   - Lambda functions for on-demand Bedrock invocation (serverless pattern)
   - Amazon Bedrock provisioned throughput configurations (guaranteed capacity)
   - SageMaker AI endpoints for hybrid solutions (real-time, serverless, async)
   - Decision matrix: latency requirements × traffic volume × cost constraints

2. LLM-SPECIFIC DEPLOYMENT CHALLENGES
   - Addressing unique challenges of LLMs vs traditional ML deployments
   - Container-based deployment patterns optimized for:
     - Memory requirements (LLMs need significant RAM/VRAM)
     - GPU utilization (efficient batching, concurrent requests)
     - Token processing capacity (input/output token throughput)
   - Specialized model loading strategies (model sharding, quantization for deployment)
   - SageMaker hosting with ml.g5, ml.p4d, ml.inf2 instance selection
   - AWS Inferentia (inf2) for cost-optimized inference vs GPU instances

3. OPTIMIZED DEPLOYMENT APPROACHES
   - Developing optimized FM deployment for balancing performance and resources
   - Selecting appropriate models (right-sizing: don't use Opus when Haiku suffices)
   - Using smaller pre-trained models for specific tasks (classification, routing)
   - API-based model cascading for routine queries (cheap model first, escalate if needed)
   - Multi-model endpoints on SageMaker
   - A/B testing with SageMaker production variants
   - Canary and blue/green deployment patterns

OUTPUT STRUCTURE:
For each skill area, provide:
- Deployment architecture patterns (ASCII diagrams)
- Configuration examples (Python/boto3, CloudFormation/CDK snippets)
- Instance type selection guide for GenAI workloads
- Cost comparison analysis across deployment options
- Performance benchmarking approach
- 4 exam-style practice questions with detailed answer explanations

EXAM PATTERNS:
- Bedrock = serverless, no infra management, simplest path
- SageMaker Real-Time = always-on, low latency, auto-scaling
- SageMaker Serverless = scale-to-zero, cost-effective for infrequent
- SageMaker Async = long-running inference >60s, queue-based
- Batch Transform = massive offline processing
- Inferentia = inference cost optimization; Trainium = training cost optimization
```

### Prompt 2.3 — Enterprise Integration Architectures

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Implementation and Integration" (26% of exam)
- Task: "Design and implement enterprise integration architectures"
- Focus: Connecting GenAI to existing enterprise systems securely and at scale

SCOPE — Cover ALL of the following skills with production-grade depth:

1. ENTERPRISE CONNECTIVITY
   - Creating enterprise connectivity solutions incorporating FM capabilities into existing environments
   - API-based integrations with legacy systems
   - Event-driven architectures for loose coupling (EventBridge, SNS, SQS)
   - Data synchronization patterns between enterprise systems and GenAI

2. APPLICATION ENHANCEMENT WITH GENAI
   - Developing integrated AI capabilities enhancing existing applications
   - API Gateway for microservice integrations with GenAI backends
   - Lambda functions for webhook handlers bridging GenAI and business systems
   - Amazon EventBridge for event-driven GenAI integrations
   - Patterns: enrichment, classification, summarization as microservices

3. SECURE ACCESS FRAMEWORKS
   - Creating secure access frameworks with appropriate security controls
   - Identity federation between FM services and enterprise systems
   - Role-based access control (RBAC) for model and data access
   - Least privilege API access to FMs
   - Amazon Cognito for user authentication, IAM Identity Center for SSO

4. CROSS-ENVIRONMENT AI SOLUTIONS
   - Developing cross-environment solutions ensuring data compliance across jurisdictions
   - AWS Outposts for on-premises data integration with cloud GenAI
   - AWS Wavelength for edge deployments
   - Secure routing between cloud and on-premises resources
   - Data residency requirements and cross-region considerations

5. CI/CD AND GENAI GATEWAY ARCHITECTURES
   - Implementing CI/CD pipelines and GenAI gateway architectures for enterprise consumption
   - AWS CodePipeline and CodeBuild for continuous deployment of GenAI components
   - Automated testing frameworks with security scans and rollback support
   - Centralized abstraction layers (GenAI gateway/proxy pattern)
   - Observability and control mechanisms for enterprise GenAI consumption

OUTPUT STRUCTURE:
For each skill area, provide:
- Enterprise architecture patterns (ASCII diagrams)
- Integration code examples
- Security configuration (IAM policies, Cognito setup)
- CI/CD pipeline definitions
- 3 exam-style practice questions with detailed answer explanations
```

### Prompt 2.4 — FM API Integrations

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Implementation and Integration" (26% of exam)
- Task: "Implement FM API integrations"
- Covers synchronous, asynchronous, streaming, and routing patterns for FM APIs

SCOPE — Cover ALL of the following skills with production-grade depth:

1. FLEXIBLE MODEL INTERACTION SYSTEMS
   - Amazon Bedrock APIs for synchronous requests from various compute environments (Lambda, EC2, ECS, EKS)
   - Language-specific AWS SDKs (Python boto3, JavaScript, Java) for Bedrock
   - Amazon SQS for asynchronous processing patterns
   - API Gateway for custom API clients with request validation
   - Converse API (unified) vs InvokeModel (model-specific) — when to use each

2. REAL-TIME AI INTERACTION SYSTEMS
   - Amazon Bedrock streaming APIs (ConverseStream, InvokeModelWithResponseStream)
   - WebSockets for real-time text generation in web applications
   - Server-sent events (SSE) for streaming responses
   - API Gateway for chunked transfer encoding
   - Handling streaming in Lambda (response streaming)

3. RESILIENT FM SYSTEMS
   - AWS SDK exponential backoff for throttling (built-in retry with jitter)
   - API Gateway for rate limiting and throttling
   - Fallback mechanisms for graceful degradation (secondary model, cached response, error message)
   - AWS X-Ray for observability across service boundaries in GenAI pipelines
   - Error handling: ValidationException, ThrottlingException, ModelTimeoutException

4. INTELLIGENT MODEL ROUTING
   - Application code for static routing configurations
   - Step Functions for dynamic content-based routing to specialized FMs
   - Intelligent model routing based on metrics (cost, quality, latency)
   - API Gateway with request transformations for routing logic
   - Pattern: Haiku for simple/classification, Sonnet for complex/generation

OUTPUT STRUCTURE:
For each skill area, provide:
- Complete API integration code (Python/boto3) for all patterns
- Streaming implementation examples
- Error handling and retry strategy code
- Routing architecture diagrams (ASCII)
- 4 exam-style practice questions with detailed answer explanations
```

### Prompt 2.5 — Application Integration Patterns and Development Tools

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Implementation and Integration" (26% of exam)
- Task: "Implement application integration patterns and development tools"
- Covers API interfaces, UI development, business system enhancement, and developer tools

SCOPE — Cover ALL of the following skills with production-grade depth:

1. FM API INTERFACES FOR GENAI WORKLOADS
   - API Gateway configuration for streaming responses, token limit management, retry strategies
   - Handling model timeouts (Lambda timeout vs Bedrock response time)
   - Rate limiting and usage plans for GenAI APIs
   - Request/response transformation for different client needs

2. ACCESSIBLE AI INTERFACES
   - AWS Amplify for declarative UI components for GenAI apps
   - OpenAPI specifications for API-first development approaches
   - Amazon Bedrock Prompt Flows for no-code workflow builders
   - Building chat interfaces, document processing UIs, content generation tools

3. BUSINESS SYSTEM ENHANCEMENTS
   - Lambda functions for CRM enhancements with GenAI
   - Step Functions for document processing systems
   - Amazon Q Business data sources for internal knowledge tools
   - Amazon Bedrock Data Automation for automated data processing workflows

4. DEVELOPER PRODUCTIVITY
   - Amazon Q Developer for code generation, refactoring, and suggestions
   - AI-assisted API development, component testing, performance optimization
   - Amazon Q Developer customization with internal code repositories
   - Security scanning of AI-generated code

5. ADVANCED GENAI APPLICATIONS
   - Strands Agents and AWS Agent Squad for AWS-native orchestration
   - Step Functions for agent design pattern orchestration
   - Amazon Bedrock for prompt chaining patterns
   - Complex multi-step application architectures

6. TROUBLESHOOTING FM APPLICATIONS
   - CloudWatch Logs Insights for analyzing prompts and responses
   - X-Ray for tracing FM API calls across distributed systems
   - Amazon Q Developer for GenAI-specific error pattern recognition
   - Common failure patterns and resolution strategies

OUTPUT STRUCTURE:
For each skill area, provide:
- Integration architecture patterns
- Code examples and configuration
- UI/UX patterns for GenAI applications
- 3 exam-style practice questions with detailed answer explanations
```

---

## DOMAIN 3: AI Safety, Security, and Governance (20%)

### Prompt 3.1 — Input and Output Safety Controls

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "AI Safety, Security, and Governance" (20% of exam)
- Task: "Implement input and output safety controls"
- Guardrails and content safety are critical exam topics — appear across multiple domains

SCOPE — Cover ALL of the following skills with production-grade depth:

1. INPUT SAFETY SYSTEMS
   - Amazon Bedrock Guardrails for content filtering on user inputs
   - Content filter categories: Hate, Insults, Sexual, Violence, Misconduct, Prompt Attack
   - Configurable strength levels: NONE, LOW, MEDIUM, HIGH
   - Step Functions and Lambda for custom moderation workflows
   - Real-time validation mechanisms before model invocation

2. OUTPUT SAFETY FRAMEWORKS
   - Amazon Bedrock Guardrails for response filtering
   - Specialized FM evaluations for content moderation and toxicity detection
   - Text-to-SQL transformations for ensuring deterministic results
   - Denied topics configuration: financial advice, competitor info, legal opinions
   - Word filters: managed profanity list + custom blocked terms

3. HALLUCINATION REDUCTION
   - Amazon Bedrock Knowledge Bases for grounding responses and fact-checking
   - Confidence scoring and semantic similarity search for verification
   - JSON Schema for enforcing structured outputs
   - Contextual grounding check in Guardrails (grounding + relevance thresholds)
   - Hallucination mitigation hierarchy: RAG → Guardrails grounding → low temperature → explicit instructions

4. DEFENSE-IN-DEPTH SAFETY
   - Amazon Comprehend for pre-processing filters (PII detection, sentiment, language)
   - Amazon Bedrock for model-based guardrails (content + topic + PII + grounding)
   - Lambda functions for post-processing validation
   - API Gateway for API response filtering
   - Layered safety: input filter → guardrail → model → guardrail → post-processing → response

5. ADVANCED THREAT DETECTION
   - Prompt injection and jailbreak detection mechanisms
   - Input sanitization and content filters
   - Safety classifiers for adversarial input detection
   - Automated adversarial testing workflows
   - Red-teaming strategies for GenAI applications

OUTPUT STRUCTURE:
For each skill area, provide:
- Complete Guardrails configuration code (Python/boto3)
- Defense-in-depth architecture diagram (ASCII)
- PII handling: MASK vs BLOCK decision framework
- Threat model for GenAI applications
- 5 exam-style practice questions with detailed answer explanations

KEY EXAM PATTERNS:
- Guardrails = model-agnostic, works across ALL Bedrock models
- Guardrails apply to BOTH input AND output independently
- PII MASK = process request with placeholders; PII BLOCK = reject entirely
- Contextual grounding = THE answer for "reduce hallucinations in RAG"
- Prompt Attack filter = defense against prompt injection
```

### Prompt 3.2 — Data Security and Privacy Controls

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "AI Safety, Security, and Governance" (20% of exam)
- Task: "Implement data security and privacy controls"
- Security and privacy are tested heavily — memorize Bedrock's data privacy guarantees

SCOPE — Cover ALL of the following skills with production-grade depth:

1. PROTECTED AI ENVIRONMENTS
   - VPC endpoints (PrivateLink) for network isolation of Bedrock traffic
   - IAM policies for enforcing secure data access patterns (least privilege)
   - AWS Lake Formation for granular data access control
   - CloudWatch for monitoring data access patterns
   - VPC endpoint types needed: bedrock, bedrock-runtime, bedrock-agent, bedrock-agent-runtime
   - Security groups and endpoint policies for fine-grained access

2. PRIVACY-PRESERVING SYSTEMS
   - Amazon Comprehend for PII detection in text
   - Amazon Macie for PII detection in S3 data
   - Amazon Bedrock native data privacy features (data isolation, no training on customer data)
   - Amazon Bedrock Guardrails for output filtering
   - Amazon S3 Lifecycle configurations for data retention policies
   - Data encryption: at rest (KMS CMK vs AWS-managed) and in transit (TLS 1.2+)

3. PRIVACY-FOCUSED AI SYSTEMS
   - Data masking techniques for sensitive information
   - Amazon Comprehend PII detection for pre-processing
   - Anonymization strategies (pseudonymization, generalization, suppression)
   - Amazon Bedrock Guardrails PII detection and handling
   - Balancing privacy protection with FM utility and effectiveness

OUTPUT STRUCTURE:
For each skill area, provide:
- Security architecture diagrams (ASCII)
- IAM policy examples (JSON) for each access pattern
- VPC endpoint configuration
- Encryption configuration code
- Bedrock data privacy guarantees (5 critical facts)
- 4 exam-style practice questions with detailed answer explanations

CRITICAL EXAM FACTS (MEMORIZE):
1. Customer data is NEVER used to train base foundation models
2. Data stays in the AWS region you choose
3. Custom model data is encrypted and isolated to your account
4. Model invocation logging is opt-in (not enabled by default)
5. All API calls use TLS 1.2+ encryption in transit
```

### Prompt 3.3 — AI Governance and Compliance Mechanisms

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "AI Safety, Security, and Governance" (20% of exam)
- Task: "Implement AI governance and compliance mechanisms"
- Covers regulatory compliance, data lineage, organizational governance, and continuous monitoring

SCOPE — Cover ALL of the following skills with production-grade depth:

1. COMPLIANCE FRAMEWORKS
   - SageMaker AI for programmatic model cards (documenting model purpose, limitations, performance)
   - AWS Glue for automatic data lineage tracking
   - Metadata tagging for systematic data source attribution
   - CloudWatch Logs for comprehensive decision logs
   - Compliance standards: SOC 1/2/3, ISO 27001/27017/27018, PCI DSS, HIPAA (BAA required), GDPR, FedRAMP

2. DATA SOURCE TRACKING
   - AWS Glue Data Catalog for registering data sources
   - Metadata tagging for source attribution in FM-generated content
   - CloudTrail for audit logging of all API calls
   - Citation and provenance tracking in RAG responses

3. ORGANIZATIONAL GOVERNANCE
   - Comprehensive frameworks aligning with organizational policies
   - Regulatory requirements mapping to AWS controls
   - Responsible AI principles implementation
   - Multi-account governance patterns (central AI account + application accounts)
   - AWS Organizations, SCPs for GenAI resource controls

4. CONTINUOUS MONITORING AND ADVANCED GOVERNANCE
   - Automated detection for misuse, drift, and policy violations
   - Bias drift monitoring over time
   - Automated alerting and remediation workflows
   - Token-level redaction in logs
   - Response logging with AI output policy filters
   - SageMaker Model Monitor for drift detection

OUTPUT STRUCTURE:
For each skill area, provide:
- Governance framework architecture
- Configuration and code examples
- Compliance checklist per standard (HIPAA, SOC2, GDPR)
- Model card template and creation code
- 3 exam-style practice questions with detailed answer explanations
```

### Prompt 3.4 — Responsible AI Principles

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "AI Safety, Security, and Governance" (20% of exam)
- Task: "Implement responsible AI principles"
- Covers transparency, fairness, and policy compliance for FM implementations

SCOPE — Cover ALL of the following skills with production-grade depth:

1. TRANSPARENT AI SYSTEMS
   - Reasoning displays for user-facing explanations
   - CloudWatch for confidence metrics and uncertainty quantification
   - Evidence presentation for source attribution (RAG citations)
   - Amazon Bedrock agent tracing for reasoning traces (enableTrace=True)
   - AI Service Cards: transparency documentation published by AWS for AI services

2. FAIRNESS EVALUATIONS
   - Pre-defined fairness metrics in CloudWatch
   - Amazon Bedrock Prompt Management and Prompt Flows for systematic A/B testing
   - Amazon Bedrock with LLM-as-a-judge solutions for automated model evaluations
   - SageMaker Clarify for bias detection:
     - Pre-training metrics: Class Imbalance, Difference in Proportions, KL Divergence
     - Post-training metrics: Disparate Impact, Accuracy Difference, Treatment Equality
   - AWS Responsible AI pillars: Fairness, Explainability, Privacy & Security, Robustness, Governance, Transparency

3. POLICY-COMPLIANT AI SYSTEMS
   - Amazon Bedrock Guardrails configured based on policy requirements
   - Model cards documenting FM limitations, intended use, performance across demographics
   - Lambda functions for automated compliance checks
   - Titan Image Generator watermarking for identifying AI-generated content
   - Disclosure practices for AI-generated content

OUTPUT STRUCTURE:
For each skill area, provide:
- Responsible AI framework mapping to AWS services
- Implementation code examples
- Evaluation workflow diagrams
- Watermarking implementation details
- 3 exam-style practice questions with detailed answer explanations

KEY EXAM MAPPINGS:
- Bias detection → SageMaker Clarify
- Content safety → Bedrock Guardrails
- Transparency → AI Service Cards, Model Cards, Reasoning Traces
- Hallucination → RAG + Guardrails contextual grounding
- AI-generated content identification → Titan Image Generator watermarking
- Explainability → SageMaker Clarify feature attribution
```

---

## DOMAIN 4: Operational Efficiency and Optimization (12%)

### Prompt 4.1 — Cost Optimization and Resource Efficiency

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Operational Efficiency and Optimization for GenAI Applications" (12% of exam)
- Task: "Implement cost optimization and resource efficiency strategies"
- Cost is a primary concern for GenAI at scale — expect scenario-based questions

SCOPE — Cover ALL of the following skills with production-grade depth:

1. TOKEN EFFICIENCY SYSTEMS
   - Token estimation and tracking methods
   - Context window optimization (fitting more relevant content in fewer tokens)
   - Response size controls (maxTokens parameter tuning)
   - Prompt compression techniques (removing redundancy, shortening instructions)
   - Context pruning (selecting only relevant conversation history)
   - Response limiting strategies

2. COST-EFFECTIVE MODEL SELECTION
   - Cost-capability tradeoff evaluation frameworks
   - Tiered FM usage based on query complexity (Haiku for simple → Sonnet for complex)
   - Inference cost balancing against response quality
   - Price-to-performance ratio measurement
   - Efficient inference patterns (avoid unnecessary model calls)

3. HIGH-PERFORMANCE FM SYSTEMS
   - Batching strategies for throughput optimization
   - Capacity planning for GenAI workloads
   - Utilization monitoring (CloudWatch metrics)
   - Auto-scaling configurations for variable GenAI traffic
   - Provisioned throughput optimization (when to commit, sizing)

4. INTELLIGENT CACHING SYSTEMS
   - Semantic caching (similar queries returning cached responses)
   - Result fingerprinting for exact match caching
   - Edge caching with CloudFront for GenAI responses
   - Deterministic request hashing for cache keys
   - Prompt caching (Amazon Bedrock prompt caching feature)
   - ElastiCache and DynamoDB for response caching

OUTPUT STRUCTURE:
For each skill area, provide:
- Cost calculation examples with real pricing
- Architecture patterns for cost optimization
- Caching implementation code
- Cost monitoring setup (CloudWatch, Budgets, Cost Explorer)
- 4 exam-style practice questions with detailed answer explanations

COST OPTIMIZATION HIERARCHY:
1. Right-size model selection (biggest impact)
2. Optimize token usage (prompt + response)
3. Implement caching (avoid redundant calls)
4. Use Provisioned Throughput for predictable high volume
5. Use Batch Inference for non-real-time workloads
6. Monitor and set budgets/alarms
```

### Prompt 4.2 — Application Performance Optimization

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Operational Efficiency and Optimization for GenAI Applications" (12% of exam)
- Task: "Optimize application performance"
- Covers latency, retrieval performance, throughput, inference parameters, and resource allocation

SCOPE — Cover ALL of the following skills with production-grade depth:

1. LATENCY-COST TRADEOFFS
   - Pre-computation for predictable queries
   - Latency-optimized Amazon Bedrock models for time-sensitive applications
   - Parallel requests for complex workflows (fan-out/fan-in)
   - Response streaming for perceived performance improvement
   - Performance benchmarking methodology

2. RETRIEVAL PERFORMANCE
   - Index optimization for vector databases (HNSW parameters, sharding)
   - Query preprocessing for better retrieval (expansion, reformulation)
   - Hybrid search implementation with custom scoring weights
   - Embedding dimension reduction for faster search

3. FM THROUGHPUT OPTIMIZATION
   - Token processing optimization (batching input, managing output length)
   - Batch inference strategies for bulk workloads
   - Concurrent model invocation management (throttling, queuing)
   - SageMaker endpoint auto-scaling for variable load

4. FM PARAMETER TUNING
   - Model-specific parameter configurations for optimal results
   - A/B testing frameworks to evaluate improvements
   - Temperature, top-k, top-p selection based on use case requirements
   - Stop sequences for controlling output length and format

5. RESOURCE ALLOCATION FOR FM WORKLOADS
   - Capacity planning for token processing requirements
   - Utilization monitoring for prompt and completion patterns
   - Auto-scaling configurations optimized for GenAI traffic patterns
   - Instance type selection: GPU vs Inferentia for different workloads

6. FM SYSTEM PERFORMANCE
   - API call profiling for prompt-completion patterns
   - Vector database query optimization for retrieval augmentation
   - Latency reduction techniques specific to LLM inference
   - Efficient service communication patterns (async, streaming, batching)

OUTPUT STRUCTURE:
For each skill area, provide:
- Performance optimization techniques with measurable impact
- Configuration examples and benchmarking code
- Monitoring dashboard setup (CloudWatch)
- 3 exam-style practice questions with detailed answer explanations
```

### Prompt 4.3 — Monitoring Systems for GenAI Applications

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Operational Efficiency and Optimization for GenAI Applications" (12% of exam)
- Task: "Implement monitoring systems for GenAI applications"
- Comprehensive observability is critical — covers operational, quality, business, and tool metrics

SCOPE — Cover ALL of the following skills with production-grade depth:

1. HOLISTIC OBSERVABILITY SYSTEMS
   - Operational metrics (invocation count, latency P50/P90/P99, error rate, throttling)
   - Performance tracing (X-Ray for distributed GenAI pipeline tracing)
   - FM interaction tracing (Amazon Bedrock agent traces, reasoning paths)
   - Business impact metrics with custom CloudWatch dashboards
   - End-to-end observability from user request to model response

2. COMPREHENSIVE GENAI MONITORING
   - CloudWatch for tracking: token usage, prompt effectiveness, hallucination rates, response quality
   - Anomaly detection for token burst patterns and response drift
   - Amazon Bedrock Model Invocation Logs for detailed request/response analysis
   - Performance benchmarks and regression detection
   - Cost anomaly detection (AWS Cost Anomaly Detection)
   - CloudWatch alarms: latency P99 > threshold, error rate > 5%, guardrail block rate spikes

3. INTEGRATED OBSERVABILITY WITH ACTIONABLE INSIGHTS
   - Operational metric dashboards
   - Business impact visualizations
   - Compliance monitoring dashboards
   - Forensic traceability and audit logging
   - User interaction tracking and model behavior pattern tracking

4. TOOL PERFORMANCE FRAMEWORKS
   - Call pattern tracking for agent tool usage
   - Performance metric collection for tool invocations
   - Tool calling observability and multi-agent coordination tracking
   - Usage baselines for anomaly detection in tool usage patterns

5. VECTOR STORE OPERATIONAL MANAGEMENT
   - Performance monitoring for vector databases (query latency, throughput)
   - Automated index optimization routines
   - Data quality validation processes for vector stores
   - Storage capacity monitoring and alerting

6. FM-SPECIFIC TROUBLESHOOTING FRAMEWORKS
   - Golden datasets for hallucination detection
   - Output diffing techniques for response consistency analysis
   - Reasoning path tracing for identifying logical errors
   - Specialized observability pipelines for GenAI failure modes

OUTPUT STRUCTURE:
For each skill area, provide:
- Monitoring architecture diagram (ASCII)
- CloudWatch configuration (metrics, alarms, dashboards)
- Log analysis queries (CloudWatch Logs Insights)
- X-Ray tracing setup for GenAI pipelines
- 4 exam-style practice questions with detailed answer explanations

KEY EXAM DISTINCTIONS:
- CloudTrail = WHO did WHAT (API audit)
- Model Invocation Logging = WHAT was sent/received (content audit)
- CloudWatch Metrics = HOW MUCH and HOW FAST (operational monitoring)
- X-Ray = WHERE is the bottleneck (distributed tracing)
```

---

## DOMAIN 5: Testing, Validation, and Troubleshooting (11%)

### Prompt 5.1 — Evaluation Systems for GenAI

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Testing, Validation, and Troubleshooting" (11% of exam)
- Task: "Implement evaluation systems for GenAI"
- Evaluation is fundamentally different for GenAI vs traditional ML — the exam tests this distinction

SCOPE — Cover ALL of the following skills with production-grade depth:

1. COMPREHENSIVE FM OUTPUT ASSESSMENT
   - Evaluation beyond traditional ML approaches
   - Metrics: relevance, factual accuracy, consistency, fluency
   - ROUGE (summarization), BLEU (translation), BERTScore (semantic similarity), Perplexity
   - Human evaluation: thumbs up/down, Likert scales, comparative ranking
   - Automated evaluation with rubrics

2. SYSTEMATIC MODEL EVALUATION
   - Amazon Bedrock Model Evaluations (automatic + human evaluation)
   - A/B testing and canary testing of FMs
   - Multi-model evaluation and comparison
   - Cost-performance analysis: token efficiency, latency-to-quality ratios, business outcomes
   - Establishing baselines before customization

3. USER-CENTERED EVALUATION
   - Feedback interfaces for collecting user ratings
   - Rating systems for model outputs
   - Annotation workflows for assessing response quality
   - Feedback loop integration into prompt improvement cycles

4. QUALITY ASSURANCE PROCESSES
   - Continuous evaluation workflows (automated regression testing)
   - Regression testing for model outputs (detecting quality degradation)
   - Automated quality gates for deployments
   - Golden dataset management and versioning

5. MULTI-PERSPECTIVE ASSESSMENT
   - RAG evaluation (retrieval relevance, answer grounding, citation accuracy)
   - LLM-as-a-Judge techniques (using one FM to evaluate another)
   - Human feedback collection interfaces
   - Combining automated + human evaluation for comprehensive coverage

6. RETRIEVAL QUALITY TESTING
   - Relevance scoring for retrieved chunks
   - Context matching verification (does retrieved context answer the query?)
   - Retrieval latency measurements
   - Recall and precision for retrieval systems

7. AGENT PERFORMANCE FRAMEWORKS
   - Task completion rate measurements
   - Tool usage effectiveness evaluations
   - Amazon Bedrock Agent evaluations
   - Reasoning quality assessment in multi-step workflows

8. REPORTING AND DEPLOYMENT VALIDATION
   - Visualization tools and automated reporting for stakeholders
   - Model comparison visualizations
   - Synthetic user workflows for deployment validation
   - AI-specific output validation: hallucination rates, semantic drift
   - Automated quality checks for response consistency during updates

OUTPUT STRUCTURE:
For each skill area, provide:
- Evaluation framework with metric definitions
- Implementation code (Python/boto3 for Bedrock Model Evaluation)
- Evaluation pipeline architecture
- Sample evaluation datasets and rubrics
- 5 exam-style practice questions with detailed answer explanations

KEY EXAM PATTERNS:
- Bedrock Model Evaluation = AWS-native answer for "compare foundation models"
- LLM-as-a-Judge = scalable automated evaluation technique
- Always establish a baseline with prompt engineering BEFORE fine-tuning
- Human evaluation = gold standard but expensive; automate where possible
- Regression testing = catch quality degradation when prompts/models change
```

### Prompt 5.2 — Troubleshooting GenAI Applications

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- Exam domain: "Testing, Validation, and Troubleshooting" (11% of exam)
- Task: "Troubleshoot GenAI applications"
- Covers content handling issues, API integration problems, prompt engineering debugging, retrieval system fixes, and prompt maintenance

SCOPE — Cover ALL of the following skills with production-grade depth:

1. CONTENT HANDLING ISSUES
   - Context window overflow diagnostics (input too long for model's context)
   - Dynamic chunking strategies for oversized inputs
   - Prompt design optimization for token efficiency
   - Truncation-related error analysis and resolution
   - Strategies: summarization, sliding window, prioritized content selection

2. FM INTEGRATION ISSUES
   - Error logging and analysis for Bedrock API calls
   - Request validation (malformed JSON, missing required fields, invalid model IDs)
   - Response analysis (unexpected format, empty responses, timeout)
   - Common API errors: ValidationException, ThrottlingException, ModelTimeoutException
   - CloudWatch Logs + X-Ray for distributed debugging

3. PROMPT ENGINEERING PROBLEMS
   - Prompt testing frameworks for systematic evaluation
   - Version comparison (A/B testing prompt variations)
   - Systematic refinement workflow: identify issue → hypothesize → test → measure → iterate
   - Common prompt failures: ambiguity, conflicting instructions, missing context, format drift
   - Using Bedrock playground for rapid prompt debugging

4. RETRIEVAL SYSTEM ISSUES
   - Model response relevance analysis (are retrieved chunks actually relevant?)
   - Embedding quality diagnostics (is the embedding model appropriate for the domain?)
   - Drift monitoring for vector stores (data staleness, distribution shift)
   - Vectorization issue resolution (encoding errors, dimension mismatches)
   - Chunking and preprocessing remediation (chunk size tuning, overlap adjustment)
   - Vector search performance optimization (index tuning, approximate search parameters)

5. PROMPT MAINTENANCE ISSUES
   - Template testing and CloudWatch Logs for diagnosing prompt confusion
   - X-Ray for prompt observability pipelines
   - Schema validation for detecting format inconsistencies
   - Systematic prompt refinement workflows
   - Version control and rollback for prompt templates

OUTPUT STRUCTURE:
For each skill area, provide:
- Problem → Diagnosis → Solution flowcharts
- Debugging code examples and log analysis queries
- Common error messages and their resolutions
- Troubleshooting decision trees
- 4 exam-style practice questions with detailed answer explanations

TROUBLESHOOTING HIERARCHY:
1. Check CloudWatch metrics/logs first (is the service healthy?)
2. Validate input format and token limits
3. Enable X-Ray tracing for distributed issues
4. Enable Bedrock agent traces for agent debugging
5. Test prompts in isolation (Bedrock playground)
6. Check vector store health (index status, data freshness)
7. Review Guardrails intervention logs
```

---

## CROSS-CUTTING: In-Scope AWS Services Quick Reference

### Prompt — AWS Services Comprehensive Reference

```
ROLE: You are creating professional-level AWS certification study content for the AWS Certified Generative AI Developer - Professional (AIP-C01) exam.

CONTEXT:
- This is a cross-cutting reference covering ALL in-scope AWS services for the exam
- Purpose: Quick-reference study guide mapping services to GenAI use cases

TASK: Create a comprehensive reference guide covering every in-scope AWS service for the AIP-C01 exam. For each service, provide:

SERVICES TO COVER (organized by category):

MACHINE LEARNING:
Amazon Bedrock, Amazon Bedrock AgentCore, Amazon Bedrock Knowledge Bases, Amazon Bedrock Prompt Management, Amazon Bedrock Prompt Flows, Amazon Augmented AI (A2I), Amazon Comprehend, Amazon Kendra, Amazon Lex, Amazon Q Business, Amazon Q Business Apps, Amazon Q Developer, Amazon Rekognition, Amazon SageMaker AI, Amazon SageMaker Clarify, Amazon SageMaker Data Wrangler, Amazon SageMaker Ground Truth, Amazon SageMaker JumpStart, Amazon SageMaker Model Monitor, Amazon SageMaker Model Registry, Amazon SageMaker Neo, Amazon SageMaker Processing, Amazon SageMaker Unified Studio, Amazon Textract, Amazon Titan, Amazon Transcribe

ANALYTICS: Amazon Athena, Amazon EMR, AWS Glue, Amazon Kinesis, Amazon OpenSearch Service, Amazon QuickSight, Amazon MSK

APPLICATION INTEGRATION: Amazon AppFlow, AWS AppConfig, Amazon EventBridge, Amazon SNS, Amazon SQS, AWS Step Functions

COMPUTE: AWS App Runner, Amazon EC2, AWS Lambda, AWS Lambda@Edge, AWS Outposts, AWS Wavelength

CONTAINERS: Amazon ECR, Amazon ECS, Amazon EKS, AWS Fargate

DATABASE: Amazon Aurora, Amazon DocumentDB, Amazon DynamoDB, DynamoDB Streams, Amazon ElastiCache, Amazon Neptune, Amazon RDS

DEVELOPER TOOLS: AWS Amplify, AWS CDK, AWS CLI, AWS CloudFormation, AWS CodeArtifact, AWS CodeBuild, AWS CodeDeploy, AWS CodePipeline, AWS Tools and SDKs, AWS X-Ray

MANAGEMENT: AWS Auto Scaling, AWS Chatbot, AWS CloudTrail, Amazon CloudWatch, CloudWatch Logs, CloudWatch Synthetics, AWS Cost Anomaly Detection, AWS Cost Explorer, Amazon Managed Grafana, AWS Service Catalog, AWS Systems Manager, AWS Well-Architected Tool

NETWORKING: Amazon API Gateway, AWS AppSync, Amazon CloudFront, ELB, AWS Global Accelerator, AWS PrivateLink, Amazon Route 53, Amazon VPC

SECURITY: Amazon Cognito, AWS Encryption SDK, IAM, IAM Access Analyzer, IAM Identity Center, AWS KMS, Amazon Macie, AWS Secrets Manager, AWS WAF

STORAGE: Amazon EBS, Amazon EFS, Amazon S3, S3 Intelligent-Tiering, S3 Lifecycle policies, S3 Cross-Region Replication

MIGRATION: AWS DataSync, AWS Transfer Family
CUSTOMER ENGAGEMENT: Amazon Connect

FOR EACH SERVICE, PROVIDE:
1. One-line description of what it does
2. Primary GenAI use case (how it relates to GenAI applications)
3. When the exam would test this service (scenario pattern)
4. Key features to know for the exam
5. Common exam trap or misconception

FORMAT: Use tables grouped by category for quick scanning during study review.
```

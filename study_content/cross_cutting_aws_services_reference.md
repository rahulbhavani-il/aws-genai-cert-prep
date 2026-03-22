# Cross-Cutting: In-Scope AWS Services Complete Reference

**AIP-C01 Study Guide — Dr. Priya Ramanathan**

> **Purpose**: Quick-reference guide covering ALL 80+ in-scope AWS services
> **Use**: Final exam review — scan tables, memorize scenario mappings
> **Target Audience**: Professional-level (2+ years AWS, 1+ year GenAI hands-on)

---

## MACHINE LEARNING (Primary)

These are the **core services** tested on the AIP-C01. Know every one.

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon Bedrock** | Access FMs via API, serverless GenAI | "Simplest way to use FMs," "no infrastructure" | Converse API, Guardrails, Knowledge Bases, Agents, fine-tuning, prompt caching | Not for custom model training from scratch — that's SageMaker |
| **Bedrock AgentCore** | Managed infrastructure for AI agents | "Deploy agents at scale," "agent hosting" | Agent runtime, tool management, session management, multi-agent | Newer service — distinct from Bedrock Agents (agent logic vs infrastructure) |
| **Bedrock Knowledge Bases** | RAG — ground FM responses in your data | "Answer questions from company docs," "reduce hallucination" | S3 data sources, chunking strategies, OpenSearch/Aurora vector stores, hybrid search, re-ranking | Must configure data source sync — not automatic after initial setup |
| **Bedrock Prompt Management** | Version control for prompts | "Manage prompt changes," "rollback prompt" | Prompt templates, versioning, playground testing, cross-environment | Not the same as Prompt Flows — Management is versioning, Flows is orchestration |
| **Bedrock Prompt Flows** | No-code/low-code GenAI workflows | "Visual workflow," "chain prompts without code" | Visual builder, node-based, conditional logic, iterators | Not for complex deterministic pipelines — use Step Functions instead |
| **Amazon A2I** | Human review of ML predictions | "Human in the loop," "review low-confidence predictions" | Custom/built-in task types, private/public workforce, review workflows | For ML predictions review, not direct GenAI output review — use Bedrock Model Eval (human mode) for that |
| **Amazon Comprehend** | NLP: sentiment, entities, PII, language | "Detect PII in text," "sentiment analysis" | Pre-trained NLP, custom entity recognition, PII detection/redaction | Purpose-built NLP — don't use Bedrock for simple NLP tasks that Comprehend handles |
| **Amazon Kendra** | Intelligent enterprise search | "Enterprise search," "find documents" | ML-powered ranking, connectors (SharePoint, Confluence, S3), access control | Being superseded by Q Business for GenAI search — Kendra is search-only, no generation |
| **Amazon Lex** | Conversational chatbots (intent-based) | "Build chatbot with defined intents," "IVR" | Intent recognition, slot filling, multi-turn, Lambda fulfillment | Intent-based (traditional) — for open-ended GenAI chat, use Bedrock Agents instead |
| **Amazon Q Business** | GenAI assistant for enterprise data | "AI assistant over company knowledge," "enterprise Q&A" | 40+ data source connectors, access control (ACL), plugins, guardrails | Replaces Kendra for GenAI use cases — includes both search AND generation |
| **Amazon Q Business Apps** | No-code GenAI apps from Q Business | "Non-technical users build AI apps" | Visual builder, pre-built templates, enterprise data integration | New service — extends Q Business to app creation without coding |
| **Amazon Q Developer** | AI coding assistant | "Code generation," "code security scanning," "modernize code" | Code completion, security scanning, code transformation, CLI integration | For developers (IDE), not for end-user applications — different from Q Business |
| **Amazon Rekognition** | Image/video analysis | "Detect objects in images," "content moderation for images" | Object detection, face analysis, text in images, content moderation, custom labels | Image/video AI only — for text content moderation, use Bedrock Guardrails |
| **Amazon SageMaker AI** | Full ML lifecycle: train, tune, deploy | "Custom model training," "full control," "specific hardware" | Notebooks, training jobs, endpoints, pipelines, model registry, experiments | More complex than Bedrock — only use when Bedrock doesn't meet requirements |
| **SageMaker Clarify** | Bias detection and model explainability | "Detect bias in training data," "explain model predictions" | Pre-training bias metrics, post-training bias metrics, SHAP values, feature importance | Detects bias but doesn't automatically FIX it — you must adjust data/model |
| **SageMaker Data Wrangler** | Data preparation and feature engineering | "Prepare training data," "visual data transformation" | 300+ built-in transforms, visual UI, export to pipeline, data quality insights | For ML data prep — for GenAI, Bedrock Knowledge Bases handle document processing |
| **SageMaker Ground Truth** | Data labeling | "Label training data," "create labeled dataset" | Human labeling workflows, automatic labeling, custom templates | For supervised ML training data — fine-tuning GenAI uses JSONL, not GT labels |
| **SageMaker JumpStart** | Pre-built ML models and solutions | "Deploy open-source model on SageMaker," "quick-start ML" | 350+ models (Llama, Falcon, etc.), one-click deploy, fine-tuning | For SageMaker deployment — if the model is on Bedrock, use Bedrock instead |
| **SageMaker Model Monitor** | Detect model drift in production | "Model accuracy declining over time," "data distribution changed" | Data quality, model quality, bias drift, feature attribution drift | Monitors deployed models — doesn't evaluate at a point in time (use Bedrock Model Eval) |
| **SageMaker Model Registry** | Model versioning and approval | "Model version control," "approval workflow for deployment" | Model versions, approval status, CI/CD integration, lineage tracking | For SageMaker models — Bedrock custom models have their own versioning |
| **SageMaker Neo** | Optimize models for edge/hardware | "Deploy model to edge device," "optimize inference" | Model compilation, hardware optimization, edge deployment | Rarely tested on AIP-C01 — know it exists for edge scenarios |
| **SageMaker Processing** | Run data processing jobs | "Large-scale data processing for ML" | Managed compute for processing, supports scikit-learn, Spark | Processing infrastructure — for GenAI data prep, usually Glue or Knowledge Base sync |
| **SageMaker Unified Studio** | Unified ML/analytics workspace | "Single environment for data and ML" | Combines SageMaker, EMR, Athena, Glue in one UI, collaborative | New service — consolidates the data/ML workspace experience |
| **Amazon Textract** | Extract text, tables, forms from documents | "Process PDFs," "extract tables from scanned docs" | OCR, table extraction, form extraction, expense processing (AnalyzeExpense) | Use Textract BEFORE Bedrock — extract text first, then send to FM for understanding |
| **Amazon Titan** | AWS-native foundation models | "AWS-native model," "embeddings," "image generation with watermark" | Titan Text, Titan Embeddings V2, Titan Image Generator, built-in watermarking | Titan Image Generator has INVISIBLE watermarking for detecting AI-generated images |
| **Amazon Transcribe** | Speech to text | "Transcribe audio," "real-time transcription," "call center" | Real-time streaming, batch, custom vocabulary, speaker diarization, PII redaction | Speech-to-text only — for text-to-speech, use Amazon Polly |

---

## ANALYTICS

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon Athena** | Query data in S3 with SQL | "Query training data in S3," "analyze logs" | Serverless SQL, Iceberg tables, federated queries | For querying flat files — not a database; no index, scans data |
| **Amazon EMR** | Big data processing (Spark, Hadoop) | "Process large-scale training data," "distributed processing" | Managed Spark/Hadoop clusters, ML with SparkML | For huge datasets — overkill for most GenAI use cases |
| **AWS Glue** | ETL and data catalog | "Prepare data for ML," "data pipeline," "data quality" | ETL jobs, Data Catalog, crawlers, Glue Data Quality, schema detection | Glue Data Quality validates data BEFORE it reaches the model — key for data pipelines |
| **Amazon Kinesis** | Real-time data streaming | "Process streaming data," "real-time ingestion" | Data Streams, Firehose (delivery), Analytics (SQL on streams) | Real-time ingestion — for batch, use S3 + Glue instead |
| **Amazon OpenSearch Service** | Vector search and analytics | "Vector store for RAG," "hybrid search" | OpenSearch Serverless, k-NN vector engine, hybrid search, HNSW | Serverless has 2 OCU minimum (~$700/month) — expensive for low-volume RAG |
| **Amazon QuickSight** | Business intelligence dashboards | "Visualize ML metrics," "GenAI insights dashboard" | Q (NL querying), ML-powered insights, embedded analytics | For visualization — doesn't do ML itself, displays results |
| **Amazon MSK** | Managed Kafka streaming | "Kafka-based event pipeline for ML" | Managed Apache Kafka, serverless option, Connect | Less common on exam than Kinesis — know it exists as Kafka alternative |

---

## APPLICATION INTEGRATION

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon AppFlow** | SaaS data integration | "Pull data from Salesforce/Slack for training" | 50+ SaaS connectors, scheduled/event-driven, data transformation | For SaaS → AWS data flow, not for API orchestration |
| **AWS AppConfig** | Feature flags and configuration | "Gradual rollout of new prompt," "feature toggle for GenAI" | Gradual deployment, rollback, validation hooks | For configuration, not prompt storage — use Bedrock Prompt Management for prompts |
| **Amazon EventBridge** | Event-driven architecture | "Trigger action when document uploaded," "event routing" | Event bus, rules, targets, schema registry, scheduler | Event routing — triggers workflows, doesn't process data itself |
| **Amazon SNS** | Publish/subscribe notifications | "Alert on model errors," "notify team on budget exceeded" | Topics, subscriptions (email, SMS, Lambda, SQS), message filtering | Push notifications — for queuing, use SQS instead |
| **Amazon SQS** | Message queuing | "Buffer GenAI requests," "decouple pipeline stages" | Standard/FIFO queues, dead letter queues, visibility timeout | Queue for decoupling — SQS + Lambda pattern buffers traffic spikes to Bedrock |
| **AWS Step Functions** | Workflow orchestration | "Deterministic document pipeline," "multi-step GenAI workflow" | Visual workflow, error handling, parallel execution, retry/catch, Bedrock integration | For DETERMINISTIC pipelines — for open-ended reasoning, use Bedrock Agents |

---

## COMPUTE

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **AWS App Runner** | Simple container deployment | "Deploy ML API with minimal config" | Fully managed containers, auto-scaling, load balancing | Simpler than ECS/EKS — for simple web APIs, not complex ML workloads |
| **Amazon EC2** | Custom compute for ML | "GPU instances for training," "Inferentia/Trainium" | P4d/P5 (GPU), Inf2 (Inferentia), Trn1 (Trainium), Spot Instances | Inf2 = inference (up to 40% cheaper). Trn1 = training. Don't confuse them |
| **AWS Lambda** | Serverless compute for GenAI | "Invoke Bedrock from serverless function," "event-driven" | 15-min timeout, 10GB memory, layers, provisioned concurrency | 15-minute timeout may not suit long inference calls — increase timeout for Bedrock calls |
| **Lambda@Edge** | Edge compute for CDN | "Process requests at edge," "personalize at CDN level" | Runs at CloudFront edge locations, request/response transforms | For lightweight transformations — don't run inference at edge |
| **AWS Outposts** | On-premises AWS compute | "Run ML on-premises for data sovereignty" | AWS infrastructure on-premises, local processing | For strict data residency — Bedrock + VPC endpoints is usually sufficient |
| **AWS Wavelength** | Ultra-low latency at mobile edge | "ML inference at 5G edge" | Compute at telecom provider edge, sub-10ms latency | Very niche — rarely tested on AIP-C01 |

---

## CONTAINERS

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon ECR** | Container image registry | "Store ML model container images" | Private registries, image scanning, lifecycle policies | Storage only — ECR stores images, ECS/EKS runs them |
| **Amazon ECS** | Container orchestration (AWS-native) | "Deploy model serving containers" | Task definitions, services, AWS-managed orchestration | Simpler than EKS — use for AWS-native container workloads |
| **Amazon EKS** | Kubernetes for ML | "Kubernetes cluster for ML inference," "multi-model serving" | Managed Kubernetes, GPU support, Karpenter autoscaling | Complex but flexible — use when team already has Kubernetes expertise |
| **AWS Fargate** | Serverless containers | "Serverless container for model inference" | No instance management, per-second billing, ECS/EKS compatible | Fargate = serverless compute FOR ECS/EKS — not a separate orchestrator |

---

## DATABASE

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon Aurora** | Relational DB + vector store | "PostgreSQL vector store for RAG," "pgvector" | Aurora PostgreSQL with pgvector extension, Serverless v2, high availability | Supports vector search via pgvector — alternative to OpenSearch for RAG |
| **Amazon DocumentDB** | Document database (MongoDB) | "Store conversation history," "document metadata" | MongoDB-compatible, JSON documents, change streams | For semi-structured data — not a vector store |
| **Amazon DynamoDB** | NoSQL key-value | "Cache GenAI responses," "session state," "metadata" | Single-digit ms latency, auto-scaling, TTL, Streams | For exact-match lookups — not for vector similarity search |
| **DynamoDB Streams** | Change data capture | "Trigger action when data changes," "real-time sync" | Ordered stream of item changes, Lambda integration | For event-driven patterns — changes in DynamoDB trigger downstream processing |
| **Amazon ElastiCache** | In-memory caching | "Cache frequent GenAI responses," "semantic cache" | Redis/Memcached, sub-ms latency, vector search (Redis) | Redis supports vector similarity search — can serve as a fast semantic cache |
| **Amazon Neptune** | Graph database | "Knowledge graph for RAG," "relationship queries" | Property graph + RDF, graph analytics, ML integration | For knowledge graphs — complements vector search with relationship data |
| **Amazon RDS** | Managed relational database | "Store application data," "metadata management" | Multi-AZ, read replicas, automated backups | General-purpose SQL — use Aurora for vector search capability |

---

## DEVELOPER TOOLS

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **AWS Amplify** | Full-stack web/mobile apps | "Build GenAI web app front-end" | Hosting, auth, API, storage, CI/CD for front-end | Front-end framework — backend GenAI logic is in Lambda/Bedrock |
| **AWS CDK** | Infrastructure as code (imperative) | "Define GenAI infrastructure in TypeScript/Python" | Multi-language, constructs, L1/L2/L3 abstractions | Imperative IaC — generates CloudFormation under the hood |
| **AWS CLI** | Command-line interface | "Invoke Bedrock from terminal," "automate with scripts" | All AWS services, scripting, automation | For operations/scripting — not for production application code |
| **AWS CloudFormation** | Infrastructure as code (declarative) | "Deploy GenAI stack consistently," "template-based" | Templates (JSON/YAML), stacks, drift detection, rollback | Declarative IaC — for Bedrock resources, model access, Knowledge Base setup |
| **AWS CodeArtifact** | Package management | "Store ML dependencies," "private PyPI" | Managed artifact repository, npm/PyPI/Maven | For managing dependencies — not directly GenAI-related |
| **AWS CodeBuild** | Build and test | "Build ML container," "run evaluation tests" | Managed build, Docker support, custom build specs | Build step in CI/CD — can run FMEval or golden dataset tests |
| **AWS CodeDeploy** | Deployment automation | "Blue/green deployment for GenAI API" | Blue/green, rolling, canary deployments | Deployment strategy — canary for GenAI with quality monitoring |
| **AWS CodePipeline** | CI/CD pipeline | "Automated GenAI deployment pipeline" | Source → Build → Test → Deploy stages, approval gates | End-to-end CI/CD — integrates quality gates for GenAI |
| **AWS SDKs** | Programmatic API access | "Call Bedrock from application code" | Python (boto3), JavaScript, Java, .NET, Go, etc. | boto3 is the Python SDK — most exam code examples use it |
| **AWS X-Ray** | Distributed tracing | "Debug slow GenAI requests," "find bottleneck in RAG" | Service map, traces, subsegments, annotations | WHERE is the bottleneck — shows latency breakdown across services |

---

## MANAGEMENT AND GOVERNANCE

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **AWS Auto Scaling** | Automatic capacity adjustment | "Scale SageMaker endpoints on demand" | Target tracking, step scaling, scheduled scaling | For SageMaker endpoints and EC2 — Bedrock scales automatically (serverless) |
| **AWS Chatbot** | ChatOps integration | "Send GenAI alerts to Slack/Teams" | Slack/Teams integration, CloudWatch/SNS notifications | For notifications — not a GenAI chatbot (confusing name!) |
| **AWS CloudTrail** | API audit logging | "Who accessed Bedrock models?" "Audit API calls" | All API calls logged, management + data events, Lake integration | Logs WHO called WHAT API — does NOT log prompt/response content |
| **Amazon CloudWatch** | Monitoring and metrics | "Monitor latency," "alert on errors," "cost tracking" | Metrics, alarms, dashboards, custom metrics, Logs Insights | HOW MUCH / HOW FAST — automatic Bedrock metrics (latency, tokens, errors) |
| **CloudWatch Logs** | Log management | "Store model invocation logs," "query log patterns" | Log groups, retention, Logs Insights queries, export to S3 | Destination for model invocation logging (when enabled) |
| **CloudWatch Synthetics** | Canary testing | "Test GenAI API availability proactively" | Synthetic canaries, scheduled health checks, screenshots | Tests availability and basic functionality — not model quality |
| **Cost Anomaly Detection** | Unusual spend detection | "Alert on unexpected GenAI cost spike" | ML-powered anomaly detection, root cause analysis | Detects anomalies — doesn't prevent them (use Budgets for alerts/actions) |
| **AWS Cost Explorer** | Cost analysis and forecasting | "Analyze GenAI spending trends," "forecast costs" | Visualize spend, filter by service/tag, forecast, rightsizing | Analyze and forecast — for budget ALERTS, use AWS Budgets |
| **Amazon Managed Grafana** | Advanced observability dashboards | "Custom GenAI monitoring dashboard" | Managed Grafana, multiple data sources, alerting | For complex dashboards — CloudWatch dashboards sufficient for most cases |
| **AWS Service Catalog** | Approved resource provisioning | "Provide approved GenAI templates to teams" | Product portfolios, constraints, launch templates | Governs what teams can deploy — pre-approved GenAI architectures |
| **AWS Systems Manager** | Operations management | "Manage parameters," "patch instances," "run commands" | Parameter Store (secrets/config), Session Manager, Run Command | Parameter Store for storing API keys, model IDs, configuration |
| **AWS Well-Architected Tool** | Architecture review | "Review GenAI architecture against best practices" | Pillars: security, reliability, performance, cost, operational, sustainability | Framework for review — ML Lens adds AI/ML-specific guidance |

---

## NETWORKING AND CONTENT DELIVERY

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon API Gateway** | API management for GenAI | "Expose GenAI as REST API," "rate limiting," "auth" | REST/HTTP/WebSocket APIs, throttling, caching, API keys, stages | Front door for GenAI APIs — handles auth, throttling, caching at API level |
| **AWS AppSync** | Managed GraphQL | "GraphQL API for GenAI app" | Real-time subscriptions, offline support, multiple data sources | For GraphQL needs — API Gateway more common for GenAI REST APIs |
| **Amazon CloudFront** | CDN and edge caching | "Cache deterministic GenAI responses at edge" | Edge locations, caching, WAF integration, custom origins | Can cache API Gateway responses — useful for FAQ-style GenAI apps |
| **Elastic Load Balancing** | Load distribution | "Distribute traffic to SageMaker endpoints" | ALB (HTTP), NLB (TCP), Target groups, health checks | For SageMaker endpoints or self-hosted models — Bedrock handles this internally |
| **AWS Global Accelerator** | Global traffic routing | "Low-latency global GenAI access" | Anycast IPs, health-based routing, global performance | For multi-region deployments — less common on AIP-C01 |
| **AWS PrivateLink** | Private network connectivity | "Private access to Bedrock," "no internet traffic" | VPC endpoints, interface endpoints, private DNS | KEY: VPC endpoint for Bedrock = traffic stays on AWS network, never touches internet |
| **Amazon Route 53** | DNS and routing | "Route GenAI traffic globally," "failover" | DNS, health checks, failover routing, latency-based routing | For DNS routing — weighted routing enables A/B testing at DNS level |
| **Amazon VPC** | Network isolation | "Isolate GenAI workloads," "security boundary" | Subnets, security groups, NACLs, flow logs | Foundation for network security — all GenAI resources should be in VPCs |

---

## SECURITY, IDENTITY, AND COMPLIANCE

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon Cognito** | User authentication for GenAI apps | "User login for chatbot," "token-based auth" | User pools, identity pools, OAuth/OIDC, MFA | For user-facing auth — API Gateway + Cognito is common GenAI auth pattern |
| **AWS Encryption SDK** | Client-side encryption | "Encrypt data before sending to ML" | Envelope encryption, multiple key providers | For client-side — usually KMS server-side encryption is sufficient |
| **AWS IAM** | Access control | "Least privilege for Bedrock," "service roles" | Policies, roles, users, groups, condition keys | Most tested security service — know Bedrock IAM ARN formats (:: for FMs) |
| **IAM Access Analyzer** | Permission analysis | "Find overly permissive GenAI policies" | Unused access, external access, policy validation | Finds problems — doesn't fix them automatically |
| **IAM Identity Center** | Centralized SSO | "Single sign-on for GenAI platform" | SSO, multi-account, permission sets, SAML/SCIM | For enterprise SSO — integrates with Q Business for identity-aware access |
| **AWS KMS** | Key management | "Encrypt model data," "CMK for Bedrock" | AWS-managed keys, customer-managed keys (CMK), key policies, rotation | CMK gives YOU control (audit, rotate, disable). AWS-managed = AWS controls lifecycle |
| **Amazon Macie** | Sensitive data discovery | "Find PII in S3 training data," "data classification" | ML-powered PII detection, S3 scanning, automated discovery | Scans S3 data — for real-time PII in GenAI responses, use Bedrock Guardrails |
| **AWS Secrets Manager** | Secret management | "Store API keys for GenAI," "rotate credentials" | Automatic rotation, cross-account, RDS integration | For secrets (API keys, DB creds) — use Parameter Store for non-secret config |
| **AWS WAF** | Web application firewall | "Protect GenAI API from attacks," "rate limiting" | Rules, rate-based rules, managed rule groups, bot control | Protects API Gateway — blocks malicious requests BEFORE they reach GenAI |

---

## STORAGE

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon EBS** | Block storage | "SageMaker instance storage" | Persistent block storage, snapshots, encryption | Attached to EC2/SageMaker — not for shared data or documents |
| **Amazon EFS** | Shared file storage | "Shared model artifacts across instances" | NFS, auto-scaling, multi-AZ, Lambda mount | Shared persistent storage — use for large model files accessed by multiple instances |
| **Amazon S3** | Object storage (primary) | "Store training data," "documents for RAG," "model artifacts" | Versioning, lifecycle, encryption, event notifications, access points | THE primary storage for GenAI — training data, documents, models, logs, evaluation data |
| **S3 Intelligent-Tiering** | Automatic storage optimization | "Optimize storage cost for GenAI datasets" | Automatic tier transitions, no retrieval fees | For datasets with unknown access patterns — saves cost automatically |
| **S3 Lifecycle** | Storage lifecycle management | "Archive old training data," "delete expired logs" | Transition rules, expiration rules, versioning integration | Moves data between tiers — Glacier for archive, delete for cleanup |
| **S3 Cross-Region Replication** | Multi-region data copies | "Replicate training data to another region" | Automatic replication, disaster recovery, compliance | For DR and compliance — not for cross-region inference (use inference profiles) |

---

## MIGRATION AND TRANSFER

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **AWS DataSync** | Data transfer across storage | "Move on-premises data to S3 for training" | Automated transfer, scheduling, filtering, encryption | For bulk data movement — not for real-time streaming |
| **AWS Transfer Family** | Managed file transfer | "SFTP/FTPS endpoint for data ingestion" | SFTP, FTPS, FTP protocols, S3/EFS backends | For legacy file transfer protocols — most GenAI pipelines use direct S3 |

---

## CUSTOMER ENGAGEMENT

| Service | GenAI Use Case | Exam Scenario Pattern | Key Features | Trap/Misconception |
|---------|---------------|----------------------|--------------|-------------------|
| **Amazon Connect** | Contact center with AI | "AI-powered call center," "intelligent routing" | Lex integration, Contact Lens (analytics), real-time transcription | Full contact center platform — Lex for chatbot, Transcribe for voice, Bedrock for GenAI |

---

## SERVICE SELECTION CHEAT SHEET

**30 Common Exam Scenarios → Correct Service**

| # | Exam Scenario | Correct Service | Why |
|---|--------------|----------------|-----|
| 1 | "FM via API, no infrastructure" | **Amazon Bedrock** | Serverless, fully managed FM access |
| 2 | "Train custom model from scratch" | **Amazon SageMaker** | Full ML training pipeline and hardware control |
| 3 | "Enterprise search over internal documents" | **Amazon Q Business** | GenAI assistant with 40+ data connectors and ACLs |
| 4 | "Detect bias in training data" | **SageMaker Clarify** | Pre-training and post-training bias metrics |
| 5 | "Content safety for GenAI outputs" | **Bedrock Guardrails** | Content filters, denied topics, PII, grounding checks |
| 6 | "Private network access to Bedrock" | **VPC Endpoints (PrivateLink)** | Traffic stays on AWS network, never touches internet |
| 7 | "Audit all API calls to Bedrock" | **AWS CloudTrail** | WHO called WHAT API, WHEN (identity + timestamp) |
| 8 | "Process PDFs and extract tables" | **Amazon Textract** | OCR, table extraction, form extraction — purpose-built |
| 9 | "Real-time speech transcription" | **Amazon Transcribe** | Streaming and batch speech-to-text |
| 10 | "Code generation and security scanning" | **Amazon Q Developer** | AI coding assistant with security scanning |
| 11 | "No-code GenAI workflows" | **Bedrock Prompt Flows** | Visual workflow builder, no code required |
| 12 | "Multi-agent orchestration" | **Bedrock AgentCore / Strands Agents** | Agent runtime, multi-agent coordination |
| 13 | "Model versioning and deployment pipeline" | **SageMaker Model Registry** | Version control, approval workflow, lineage |
| 14 | "Deterministic document processing pipeline" | **AWS Step Functions** | Guaranteed execution order, error handling, auditable |
| 15 | "Identify AI-generated images" | **Titan Image Generator** | Invisible watermarking for AI-generated image detection |
| 16 | "Reduce hallucination in GenAI" | **Bedrock Knowledge Bases + Guardrails** | RAG grounds in facts; contextual grounding filters |
| 17 | "Compare two foundation models" | **Bedrock Model Evaluation** | Automatic + human evaluation, side-by-side comparison |
| 18 | "Monitor model accuracy declining over time" | **SageMaker Model Monitor** | Data quality, model quality, bias, and feature drift |
| 19 | "See the actual prompts and responses sent to Bedrock" | **Model Invocation Logging** | Opt-in logging of full prompt/response content |
| 20 | "Debug slow GenAI application" | **AWS X-Ray** | Distributed tracing, service map, latency breakdown |
| 21 | "Process 100K documents overnight" | **Bedrock Batch Inference** | Up to 50% savings, S3 JSONL input, async processing |
| 22 | "PII detection and redaction in text" | **Amazon Comprehend / Bedrock Guardrails** | Comprehend for batch NLP; Guardrails for real-time GenAI |
| 23 | "Encrypt Bedrock data with my own key" | **AWS KMS (CMK)** | Customer-managed keys for encryption at rest |
| 24 | "Alert when GenAI costs spike unexpectedly" | **Cost Anomaly Detection + Budgets** | ML anomaly detection + budget alerts with SNS |
| 25 | "Sentiment analysis on customer reviews" | **Amazon Comprehend** | Purpose-built NLP — don't use Bedrock for simple NLP |
| 26 | "Vector store for RAG application" | **OpenSearch Serverless / Aurora pgvector** | OpenSearch for scale; Aurora pgvector for existing PostgreSQL |
| 27 | "Consistent latency, guaranteed throughput" | **Bedrock Provisioned Throughput** | Reserved capacity, no throttling |
| 28 | "Buffer GenAI requests during traffic spikes" | **Amazon SQS + Lambda** | SQS absorbs spikes, Lambda processes with concurrency control |
| 29 | "Evaluate model in CI/CD pipeline" | **FMEval library** | Open-source, programmatic, CI/CD integration |
| 30 | "User authentication for GenAI chatbot" | **Amazon Cognito + API Gateway** | User pools for auth, API Gateway for token validation |

---

## NEW SERVICES TO WATCH (AIP-C01 vs AIF-C01)

The AIP-C01 (Professional) exam includes several services NOT on the AIF-C01 (Foundational). Know these differentiators:

| Service | What's New | Why It Matters for AIP-C01 |
|---------|-----------|---------------------------|
| **Bedrock AgentCore** | Managed agent infrastructure and runtime | Separates agent LOGIC (Bedrock Agents) from agent HOSTING (AgentCore). Know the distinction |
| **Bedrock Prompt Flows** | Visual, no-code GenAI workflow builder | Competes with Step Functions for orchestration — Prompt Flows for AI-native, Step Functions for deterministic |
| **Bedrock Data Automation** | Automated data extraction and transformation | Purpose-built data processing for GenAI pipelines — automates document understanding |
| **Strands Agents / Agent Squad** | Open-source multi-agent framework | AWS's response to multi-agent patterns. Agent Squad coordinates multiple specialized agents |
| **Model Context Protocol (MCP)** | Standardized tool/context integration | Open protocol for connecting LLMs to external tools and data sources. Expect questions on interoperability |
| **Amazon Q Business Apps** | No-code GenAI app builder for non-developers | Extends Q Business to business users who can create AI apps without coding |
| **SageMaker Unified Studio** | Consolidated data + ML workspace | Merges SageMaker, Glue, Athena, EMR into one collaborative environment |

### Key Distinction: AIF-C01 vs AIP-C01 Service Scope

```
AIF-C01 (Foundational):
  Focus: Bedrock basics, core services, concepts
  Depth: "What does this service do?"

AIP-C01 (Professional):
  Focus: All AIF-C01 + advanced services, architecture patterns, trade-offs
  Depth: "When do I use this vs that?" "How do I architect this?"
  Added: AgentCore, Prompt Flows, Data Automation, Strands,
         MCP, Q Business Apps, Unified Studio, Model Registry,
         Model Monitor, Clarify, Ground Truth, Processing
```

---

## EXAM DAY QUICK REFERENCE

### Most Tested Services (by frequency)
1. **Amazon Bedrock** — every domain
2. **SageMaker** (vs Bedrock decision) — D1, D2
3. **Bedrock Knowledge Bases** — D1, D2, D5
4. **Bedrock Guardrails** — D1, D3
5. **CloudWatch / X-Ray / CloudTrail** — D4, D5
6. **IAM / KMS / VPC** — D3
7. **S3** — everywhere (storage backbone)
8. **Step Functions** — D2 (orchestration)
9. **SageMaker Clarify** — D3 (bias)
10. **Lambda** — D2 (compute glue)

### "Use This, Not That" Quick Decisions

| If You Need... | Use This | NOT That |
|----------------|---------|---------|
| Simplest FM access | Bedrock | SageMaker |
| Custom model training | SageMaker | Bedrock fine-tuning (limited) |
| Enterprise search + GenAI | Q Business | Kendra (search only) |
| Open-ended AI tasks | Bedrock Agents | Step Functions |
| Deterministic pipelines | Step Functions | Bedrock Agents |
| Image/video analysis | Rekognition | Bedrock (text-focused) |
| Simple NLP (sentiment, PII) | Comprehend | Bedrock (overkill) |
| Prompt version control | Bedrock Prompt Management | Git (no managed integration) |
| Model drift detection | SageMaker Model Monitor | CloudWatch (operational only) |
| Visual GenAI workflows | Prompt Flows | Step Functions (code/JSON) |

---

*Reference guide generated by Dr. Priya Ramanathan*
*Cross-Cutting: In-Scope AWS Services Complete Reference — AIP-C01*
*Services covered: 80+ | Scenario mappings: 30 | New services: 7*
*Skills referenced: All (00–12)*

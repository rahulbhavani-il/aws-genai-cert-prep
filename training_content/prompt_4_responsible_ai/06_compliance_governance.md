# Section 6 — Compliance and Governance

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know model monitoring and experiment tracking.
> Now learn how to build AUDITABLE, COMPLIANT GenAI systems.

---

## [WHY] Why GenAI Governance Requires New Tools

```
YOUR ML SPECIALTY KNOWLEDGE:
  Traditional ML governance tools you know:
    - SageMaker Experiments: track training runs
    - SageMaker Model Monitor: detect drift
    - SageMaker Model Registry: version and approve models
    - CloudWatch: operational metrics

WHAT CHANGES WITH GENAI:
  You don't train the foundation model. You INVOKE it.
  There are no training runs to track, no model weights to version.
  
  NEW GOVERNANCE QUESTIONS:
    1. What inputs did users send to the model? (audit)
    2. What outputs did the model generate? (compliance)
    3. Who accessed which models? (access control)
    4. Did the model generate harmful/non-compliant content? (safety)
    5. Can we prove to regulators how the AI was used? (evidence)

  THE ANSWER: A NEW GOVERNANCE STACK
    ├── Model invocation logging (input/output capture)
    ├── CloudTrail (API-level audit trail)
    ├── IAM (access control)
    ├── AWS Audit Manager (compliance frameworks)
    └── Model cards / data cards (documentation)
```

---

## [CONCEPT] Model Invocation Logging

```
WHAT IT IS:
  Captures the FULL content of every Bedrock model interaction:
    - Complete user input (prompt, messages, system prompt)
    - Complete model output (response, tool use, citations)
    - Metadata (model ID, region, latency, token count)

WHERE LOGS GO:
  Two destinations (one or both):
    1. Amazon S3 bucket (your account, your KMS key)
    2. Amazon CloudWatch Logs (your log group)

WHAT IT CAPTURES:

  ┌──────────────────────────────────────────────────────┐
  │          MODEL INVOCATION LOG ENTRY                  │
  ├──────────────────────────────────────────────────────┤
  │ Timestamp:   2025-01-15T10:30:00Z                    │
  │ Model ID:    anthropic.claude-3-sonnet-20240229-v1:0 │
  │ Operation:   Converse                                │
  │ Region:      us-east-1                               │
  │                                                      │
  │ Input:                                               │
  │   System:    "You are a helpful assistant..."        │
  │   Messages:  [{"role":"user","content":"What is..."}]│
  │                                                      │
  │ Output:                                              │
  │   Response:  "Based on the documentation..."         │
  │   Stop:      end_turn                                │
  │                                                      │
  │ Metrics:                                             │
  │   Input tokens:  150                                 │
  │   Output tokens: 230                                 │
  │   Latency:       1.2s                                │
  └──────────────────────────────────────────────────────┘

[WHY] THIS MATTERS:
  - Compliance: Prove to auditors exactly what the AI said
  - Debugging: Reproduce issues from full input/output
  - Cost tracking: Token usage by model, user, application
  - Quality monitoring: Analyze response quality over time
  - Incident response: If something goes wrong, you have the evidence

[EXAM RELEVANCE]
  "Audit all GenAI interactions" → Model invocation logging
  "Track costs per application" → Invocation logs + cost allocation tags
  "Investigate an incident" → S3 invocation logs (full input/output)
```

---

## [HANDS-ON] Configuring Model Invocation Logging

```python
"""
MODEL INVOCATION LOGGING SETUP
Captures full input/output for all Bedrock model calls.
"""
import boto3
import json

bedrock = boto3.client('bedrock')

# ── Enable model invocation logging ──
response = bedrock.put_model_invocation_logging_configuration(
    loggingConfig={
        # S3 destination — full logs
        's3Config': {
            'bucketName': 'my-bedrock-invocation-logs',
            'keyPrefix': 'bedrock-logs/',
        },
        
        # CloudWatch destination — for real-time monitoring
        'cloudWatchConfig': {
            'logGroupName': '/bedrock/model-invocations',
            'roleArn': 'arn:aws:iam::123456789012:role/BedrockLoggingRole',
            'largeDataDeliveryS3Config': {
                'bucketName': 'my-bedrock-invocation-logs',
                'keyPrefix': 'large-payloads/'    # Payloads > 100KB
            }
        },
        
        # What to log
        'textDataDeliveryEnabled': True,      # Text inputs/outputs
        'imageDataDeliveryEnabled': True,     # Image inputs/outputs
        'embeddingDataDeliveryEnabled': True   # Embedding requests
    }
)

print("Model invocation logging configured")


# ── Verify configuration ──
config = bedrock.get_model_invocation_logging_configuration()
print(json.dumps(config['loggingConfig'], indent=2))
```

```
REQUIRED IAM PERMISSIONS FOR LOGGING:

  The logging role needs:
  {
    "Effect": "Allow",
    "Action": [
      "s3:PutObject",
      "s3:GetBucketLocation"
    ],
    "Resource": [
      "arn:aws:s3:::my-bedrock-invocation-logs",
      "arn:aws:s3:::my-bedrock-invocation-logs/*"
    ]
  }

  Plus CloudWatch Logs permissions:
  {
    "Effect": "Allow",
    "Action": [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ],
    "Resource": "arn:aws:logs:*:*:log-group:/bedrock/*"
  }

S3 BUCKET SECURITY:
  - Enable SSE-KMS encryption (customer-managed key)
  - Enable S3 Object Lock for compliance (WORM)
  - Restrict bucket IAM policy to logging role + auditors only
  - Enable S3 access logging on the log bucket itself
  
  [COMMON ERROR]
  Storing invocation logs in an unencrypted S3 bucket.
  Logs contain FULL user inputs — potentially PII, confidential data.
  ALWAYS encrypt with KMS and restrict access.
```

---

## [CONCEPT] CloudTrail for API Audit

```
CLOUDTRAIL vs MODEL INVOCATION LOGGING:

  ┌──────────────────────────┬──────────────────────────────────┐
  │ CloudTrail               │ Model Invocation Logging          │
  ├──────────────────────────┼──────────────────────────────────┤
  │ API-level events         │ Content-level capture             │
  │ WHO called WHAT API      │ WHAT was sent and returned        │
  │ Metadata only            │ Full input/output                 │
  │ Always on (management)   │ Opt-in                            │
  │ "InvokeModel was called" │ "User said X, model said Y"       │
  │ Lightweight              │ Large volume (full payloads)      │
  │ All AWS services         │ Bedrock only                      │
  └──────────────────────────┴──────────────────────────────────┘

THEY'RE COMPLEMENTARY, NOT EITHER/OR:

  CloudTrail answers:
    - Who invoked the model? (IAM identity)
    - When? (timestamp)
    - From where? (source IP, user agent)
    - Which model? (resource ARN)
    - Was it authorized? (access denied events)

  Model Invocation Logging answers:
    - What did the user ask?
    - What did the model respond?
    - How many tokens were used?
    - Was the response appropriate?

  TOGETHER they provide complete audit:
    CloudTrail: "User X called InvokeModel at 10:30 AM from IP Y"
    Invocation Log: "Input: 'summarize Q3 revenue', Output: 'Revenue was $3.1M...'"

  [EXAM RELEVANCE]
  "API usage audit" → CloudTrail
  "Content audit (what was said)" → Model invocation logging
  "Complete audit trail" → BOTH CloudTrail + invocation logging
```

---

## [CONCEPT] IAM for Bedrock Access Control

```
BEDROCK IAM POLICY PATTERNS:

  1. MODEL ACCESS — Who can invoke which models?

  {
    "Effect": "Allow",
    "Action": [
      "bedrock:InvokeModel",
      "bedrock:InvokeModelWithResponseStream"
    ],
    "Resource": [
      "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-sonnet*"
    ]
  }

  NOTE: Model access also requires enabling the model in the Bedrock
  console. IAM allows the API call, but the model must be enabled first.

  2. GUARDRAILS — Who can create/modify guardrails?

  {
    "Effect": "Allow",
    "Action": [
      "bedrock:CreateGuardrail",
      "bedrock:UpdateGuardrail",
      "bedrock:CreateGuardrailVersion"
    ],
    "Resource": "*"
  }

  SEPARATION OF DUTIES:
    Developers: Can invoke models (InvokeModel, Converse)
    Security team: Can create/update guardrails
    Data team: Can manage knowledge bases
    Auditors: Can read invocation logs (S3 + CloudWatch)

  3. KNOWLEDGE BASE ACCESS

  {
    "Effect": "Allow",
    "Action": [
      "bedrock:Retrieve",
      "bedrock:RetrieveAndGenerate"
    ],
    "Resource": [
      "arn:aws:bedrock:us-east-1:123456789012:knowledge-base/KB_ID"
    ]
  }

  [EXAM RELEVANCE]
  "Restrict which models a team can use" → IAM policy on model ARN
  "Separate development and security responsibilities" → IAM roles per function
  "Prevent unauthorized model access" → IAM + model access enablement
```

---

## [CONCEPT] AWS Audit Manager for GenAI

```
WHAT AUDIT MANAGER DOES:
  Automates evidence collection for compliance frameworks.
  Maps AWS service usage to regulatory requirements.

GENAI-RELEVANT FRAMEWORKS:
  - NIST AI RMF (Risk Management Framework)
  - ISO/IEC 42001 (AI Management System Standard)
  - AWS Generative AI Best Practices Framework
  - Custom frameworks for industry-specific regulations

HOW IT WORKS WITH BEDROCK:

  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │  Bedrock     │    │  Audit       │    │  Compliance  │
  │  Usage       │───▶│  Manager     │───▶│  Report      │
  │  Evidence    │    │  Assessment  │    │  (automated) │
  └──────────────┘    └──────────────┘    └──────────────┘

  Evidence sources:
    - CloudTrail logs (who used what)
    - Guardrails configuration (safety controls in place)
    - IAM policies (access restrictions)
    - S3 invocation logs (content audit)
    - CloudWatch metrics (operational data)

AUDIT MANAGER DOESN'T REPLACE:
  - Model invocation logging (you still need to enable it)
  - Guardrails (Audit Manager observes, doesn't enforce)
  - IAM policies (Audit Manager verifies, doesn't create)

  It AGGREGATES and REPORTS on your existing controls.

  [EXAM RELEVANCE]
  "Automate compliance reporting for GenAI" → AWS Audit Manager
  "Prove to regulators that AI is governed" → Audit Manager assessment
  NOT: "Enforce safety controls" (that's Guardrails)
```

---

## [CONCEPT] Model Cards and Documentation

```
RESPONSIBLE AI DOCUMENTATION:

  MODEL CARDS (for custom/fine-tuned models):
    Standardized document describing:
    - Model purpose and intended use
    - Training data description
    - Performance metrics and limitations
    - Ethical considerations and known biases
    - Intended deployment context

  DATA CARDS (for datasets):
    - Data sources and collection methods
    - Data demographics and representation
    - Known biases and limitations
    - PII and sensitivity considerations

  FOR FOUNDATION MODELS (AWS-provided):
    AWS provides model cards for Bedrock models.
    Your responsibility: document HOW you use the model.
    - System prompt purpose
    - Guardrails configuration rationale
    - Use case boundaries
    - Testing and evaluation results

  WHEN YOU FINE-TUNE OR IMPORT:
    You ARE responsible for model card creation.
    Document training data, evaluation metrics, and limitations.

  [EXAM RELEVANCE]
  "Document AI model decisions and limitations" → Model cards
  "Track dataset provenance and bias" → Data cards
  These are DOCUMENTATION tools, not enforcement tools.
```

---

## [HANDS-ON] Complete Governance Architecture

```python
"""
PRODUCTION GOVERNANCE ARCHITECTURE
Everything needed for a compliant Bedrock deployment.
"""
import boto3

# ── 1. Enable Model Invocation Logging ──
bedrock = boto3.client('bedrock')

bedrock.put_model_invocation_logging_configuration(
    loggingConfig={
        's3Config': {
            'bucketName': 'company-bedrock-audit-logs',
            'keyPrefix': 'invocation-logs/',
        },
        'cloudWatchConfig': {
            'logGroupName': '/bedrock/company-app/invocations',
            'roleArn': 'arn:aws:iam::123456789012:role/BedrockLoggingRole',
            'largeDataDeliveryS3Config': {
                'bucketName': 'company-bedrock-audit-logs',
                'keyPrefix': 'large-payloads/'
            }
        },
        'textDataDeliveryEnabled': True,
        'imageDataDeliveryEnabled': True,
        'embeddingDataDeliveryEnabled': True
    }
)


# ── 2. Verify CloudTrail is enabled ──
cloudtrail = boto3.client('cloudtrail')
trails = cloudtrail.describe_trails()
# CloudTrail should be ON for management events (default)
# Enable data events for Bedrock if needed for granular tracking


# ── 3. CloudWatch Alarms for Guardrail monitoring ──
cloudwatch = boto3.client('cloudwatch')

# Alert when guardrail blocks exceed threshold (possible attack)
cloudwatch.put_metric_alarm(
    AlarmName='bedrock-guardrail-high-intervention-rate',
    MetricName='InvocationsIntervened',
    Namespace='AWS/Bedrock/Guardrails',
    Statistic='Sum',
    Period=300,                    # 5 minutes
    EvaluationPeriods=1,
    Threshold=50,                  # 50 blocks in 5 minutes
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=[
        'arn:aws:sns:us-east-1:123456789012:security-alerts'
    ],
    Dimensions=[
        {
            'Name': 'GuardrailId',
            'Value': 'abc123xyz'
        }
    ]
)

# Alert when invocation error rate is high
cloudwatch.put_metric_alarm(
    AlarmName='bedrock-invocation-errors',
    MetricName='InvocationErrors',
    Namespace='AWS/Bedrock',
    Statistic='Sum',
    Period=300,
    EvaluationPeriods=1,
    Threshold=10,
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=[
        'arn:aws:sns:us-east-1:123456789012:ops-alerts'
    ]
)

print("Governance architecture configured:")
print("  ✓ Model invocation logging → S3 + CloudWatch")
print("  ✓ CloudTrail → API audit trail")
print("  ✓ CloudWatch alarms → Guardrail + error monitoring")
```

```
COMPLETE GOVERNANCE ARCHITECTURE DIAGRAM:

  ┌──────────────────────────────────────────────────────────┐
  │              GENAI GOVERNANCE STACK                       │
  ├──────────────────────────────────────────────────────────┤
  │                                                          │
  │  PREVENT                                                 │
  │  ├── Guardrails (content, PII, topics, grounding)       │
  │  ├── IAM policies (who can invoke what)                 │
  │  └── VPC endpoints (private connectivity)               │
  │                                                          │
  │  DETECT                                                  │
  │  ├── CloudWatch metrics (guardrail interventions)       │
  │  ├── CloudWatch alarms (threshold-based alerts)         │
  │  └── Guardrail traces (detailed intervention data)      │
  │                                                          │
  │  RECORD                                                  │
  │  ├── Model invocation logs (full I/O → S3)             │
  │  ├── CloudTrail (API audit → who/when/where)           │
  │  └── CloudWatch Logs (operational logs)                 │
  │                                                          │
  │  REPORT                                                  │
  │  ├── AWS Audit Manager (compliance assessment)          │
  │  ├── Model cards (model documentation)                  │
  │  └── Custom dashboards (CloudWatch Insights)            │
  │                                                          │
  └──────────────────────────────────────────────────────────┘
```

---

## [COMMON ERROR] Three Governance Mistakes

```
MISTAKE 1: INVOCATION LOGS WITHOUT ENCRYPTION
  Wrong: "We enabled invocation logging. Compliance requirement met."
  Problem: Logs contain full user prompts and model responses.
           If bucket is unencrypted with broad access, PII and 
           confidential data is exposed.
  Fix: 
    - S3 bucket: SSE-KMS with customer-managed key
    - CloudWatch Logs: encrypted log group
    - IAM: restrict access to security/audit team only
    - Consider S3 Object Lock for WORM compliance

MISTAKE 2: CLOUDTRAIL ONLY (NO INVOCATION LOGGING)
  Wrong: "CloudTrail tracks all API calls, so we have an audit trail."
  Problem: CloudTrail shows WHO called InvokeModel and WHEN.
           It does NOT capture WHAT was asked or answered.
           An auditor can see "100 InvokeModel calls" but not
           whether any response contained harmful content.
  Fix: Enable model invocation logging in ADDITION to CloudTrail.
       CloudTrail = metadata audit. Invocation logs = content audit.

MISTAKE 3: NO MONITORING ON GUARDRAILS
  Wrong: "We configured Guardrails. They'll block bad content."
  Problem: Without monitoring, you don't know:
           - If guardrails are too aggressive (blocking legitimate requests)
           - If there's an attack pattern (sudden spike in blocks)
           - If guardrails are working at all (zero blocks = possibly broken)
  Fix: CloudWatch alarms on:
       - InvocationsIntervened > threshold (possible attack)
       - InvocationsIntervened = 0 for 24 hours (verify working)
       - InvocationsIntervened / Invocations > 50% (too strict)
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Compliance

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "How to audit all GenAI interactions?"
  → Model invocation logging (S3 + CloudWatch) + CloudTrail

  Pattern 2: "How to restrict model access by team?"
  → IAM policies scoped to specific model ARNs

  Pattern 3: "How to automate compliance reporting?"
  → AWS Audit Manager with GenAI framework

  Pattern 4: "How to detect when guardrails are failing?"
  → CloudWatch metrics + alarms on guardrail intervention rates

  Pattern 5: "How to track costs per GenAI application?"
  → Model invocation logging + cost allocation tags

TRAP ANSWERS:
  ✗ "CloudTrail alone provides full audit" — only metadata, not content
  ✗ "SageMaker Model Monitor for GenAI monitoring" — wrong service
  ✗ "Audit Manager enforces safety controls" — it REPORTS, not enforces
  ✗ "Model cards prevent harmful output" — documentation, not enforcement

DECISION SHORTCUT:
  "Who used the AI?" → CloudTrail
  "What did the AI say?" → Model invocation logging
  "Is the AI compliant?" → Audit Manager
  "Is the AI safe?" → Guardrails + monitoring
  "What are the AI's limitations?" → Model cards
```

---

## Section 6 Checkpoint

Before continuing to Section 7, confirm you can:

- [ ] Configure model invocation logging to S3 and CloudWatch
- [ ] Explain the difference between CloudTrail and invocation logging
- [ ] Create IAM policies for Bedrock model access and separation of duties
- [ ] Describe AWS Audit Manager's role in GenAI compliance
- [ ] Set up CloudWatch alarms to monitor guardrail effectiveness
- [ ] Explain model cards and data cards for responsible AI documentation
- [ ] Design a complete governance architecture (prevent → detect → record → report)

---

## Practice Questions

### Question 1

```
A compliance officer asks: "Can we see exactly what our AI told a 
customer 3 months ago?" The team has CloudTrail enabled but cannot 
find the model's response content.

What is MISSING from their audit architecture?

A. CloudTrail data events for Bedrock
B. Model invocation logging with S3 destination
C. AWS Audit Manager assessment
D. CloudWatch Container Insights

ANSWER: B

EXPLANATION:
  B is correct: CloudTrail captures API metadata (who called what, 
  when) but NOT the content of model inputs/outputs. Model 
  invocation logging captures the FULL prompt and response and 
  stores them in S3 (with, optionally, CloudWatch). For "what did 
  the AI say?" you need invocation logging.

  A is wrong: CloudTrail data events would show more API detail, 
  but still not the full model response content.
  C is wrong: Audit Manager aggregates evidence and generates 
  reports but doesn't capture model content.
  D is wrong: Container Insights is for ECS/EKS monitoring, 
  not Bedrock.
```

### Question 2

```
A company needs to ensure that: (1) only the ML team can invoke 
Claude models, (2) only the security team can modify Guardrails, 
and (3) auditors can view invocation logs but not invoke models.

Which AWS service enforces these requirements?

A. Bedrock Guardrails with denied topics
B. IAM policies with role-based access control
C. AWS Audit Manager with custom frameworks
D. Amazon Macie for data classification

ANSWER: B

EXPLANATION:
  B is correct: IAM policies enforce separation of duties:
    - ML team role: bedrock:InvokeModel on Claude model ARNs
    - Security role: bedrock:CreateGuardrail, bedrock:UpdateGuardrail
    - Auditor role: s3:GetObject on log bucket, logs:GetLogEvents
  Each role gets ONLY the permissions needed for their function.

  A is wrong: Guardrails filter content, not user access.
  C is wrong: Audit Manager reports on compliance, not access control.
  D is wrong: Macie discovers sensitive data in S3, not Bedrock access.
```

### Question 3

```
An organization runs a regulated GenAI application and needs to 
provide evidence to auditors that: (1) safety controls exist, 
(2) all interactions are logged, and (3) the application meets 
industry GenAI governance standards.

Which combination of services produces this evidence?

A. GuardDuty + Inspector + SecurityHub
B. Guardrails configuration + model invocation logging + AWS 
   Audit Manager with GenAI framework
C. SageMaker Model Monitor + SageMaker Clarify + CloudWatch
D. AWS Config + Systems Manager + Trusted Advisor

ANSWER: B

EXPLANATION:
  B is correct: Guardrails configuration proves safety controls 
  exist (requirement 1). Model invocation logging proves all 
  interactions are captured (requirement 2). Audit Manager with 
  a GenAI framework maps existing controls to governance standards 
  and generates compliance reports (requirement 3).

  A is wrong: GuardDuty, Inspector, and SecurityHub are 
  infrastructure security tools, not GenAI governance.
  C is wrong: SageMaker services are for traditional ML monitoring, 
  not Bedrock/GenAI compliance.
  D is wrong: Config and Systems Manager track infrastructure 
  configuration, not GenAI-specific governance.
```

---

*"Governance isn't the opposite of innovation — it's what makes innovation sustainable. A GenAI application without audit trails, access controls, and compliance reporting isn't production-ready. It's a liability."* — Dr. Sage Patel

# Section 4 — PII Handling and Data Privacy

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know data privacy in training pipelines.
> Now learn how PII flows through GenAI I/O and how to intercept it.

---

## [WHY] Why PII in GenAI Is Different

```
YOUR ML SPECIALTY KNOWLEDGE:
  In traditional ML, PII risk is in TRAINING DATA.
  - Was the model trained on personal data? (GDPR, CCPA)
  - Is the training dataset properly anonymized?
  - Are model predictions revealing about individuals?

WHAT CHANGES WITH GENAI:
  PII risk is EVERYWHERE — inputs, outputs, context, and logs.

  FOUR PII EXPOSURE SURFACES:

    1. USER INPUT
       "My SSN is 123-45-6789. Can you help file my tax return?"
       → PII enters the system via user messages.

    2. MODEL OUTPUT
       "Based on the records, John Smith (SSN: 123-45-6789) owes..."
       → Model echoes or extracts PII from context into responses.

    3. RETRIEVED DOCUMENTS (RAG)
       Knowledge base contains HR records, medical files, financial docs.
       → Retrieved chunks may contain PII that gets injected into prompts.

    4. LOGS AND STORAGE
       Model invocation logs capture full input/output.
       → CloudWatch Logs, S3 log buckets contain PII if not encrypted/masked.

  THE RISK CHAIN:
    User sends PII → model processes it → output includes PII →
    logs capture PII → PII is now in 4 places instead of 1.

  [EXAM RELEVANCE]
  When asked about PII in GenAI, think about ALL FOUR surfaces.
  The answer often addresses input filtering + output filtering + log encryption.
```

---

## [CONCEPT] Bedrock Guardrails PII Filters

```
WHAT GUARDRAILS PII FILTERS DO:
  Automatically detect 30+ PII types in model inputs AND outputs.
  Two actions per PII type: BLOCK or ANONYMIZE.

SUPPORTED PII TYPES (exam-relevant subset):

  ┌─────────────────────────┬──────────────────────────────────┐
  │ PII TYPE                │ EXAMPLES                         │
  ├─────────────────────────┼──────────────────────────────────┤
  │ US_SOCIAL_SECURITY_NUMBER│ 123-45-6789                     │
  │ EMAIL                   │ user@example.com                 │
  │ PHONE                   │ (555) 123-4567                   │
  │ CREDIT_DEBIT_CARD_NUMBER│ 4111-1111-1111-1111             │
  │ NAME                    │ John Smith                       │
  │ ADDRESS                 │ 123 Main St, Seattle, WA         │
  │ AGE                     │ 35 years old                     │
  │ DRIVER_ID               │ DL# S123-456-78-901             │
  │ PASSPORT_NUMBER         │ Passport: AB1234567              │
  │ IP_ADDRESS              │ 192.168.1.100                    │
  │ AWS_ACCESS_KEY          │ AKIAI...                         │
  │ AWS_SECRET_KEY          │ wJalr...                         │
  │ USERNAME                │ jsmith_42                        │
  │ PASSWORD                │ P@ssw0rd123                      │
  │ DATE_TIME               │ Born on 03/15/1990              │
  │ URL                     │ https://internal.company.com     │
  └─────────────────────────┴──────────────────────────────────┘

TWO ACTIONS:

  BLOCK:
    Rejects the ENTIRE input or output.
    Use when: PII should NEVER appear (e.g., SSN in a public chatbot).
    Result: User sees the blocked message. Request fails.

  ANONYMIZE:
    Replaces PII with a placeholder.
    "My SSN is 123-45-6789" → "My SSN is {US_SOCIAL_SECURITY_NUMBER}"
    Use when: Message should still be processed, but PII removed.
    Result: Model processes the anonymized version. Response is PII-free.

  EXAM DISTINCTION:
    "Prevent PII from being processed" → BLOCK
    "Process request but remove PII" → ANONYMIZE
    Most exam scenarios want ANONYMIZE for usability + privacy.
```

---

## [ANALOGY] The Mail Room

```
THE ANALOGY:
  PII FILTERS = A MAIL ROOM THAT SCREENS ALL INCOMING AND OUTGOING LETTERS

  INCOMING (input):
    Every letter (user message) goes through the mail room first.
    The mail room checks: does this contain personal information?
    
    BLOCK mode = "Return to sender. We can't accept this."
    ANONYMIZE mode = "Redact the SSN with a marker, then deliver."

  OUTGOING (output):
    Every outgoing letter (model response) also goes through the mail room.
    The mail room checks: did the AI accidentally include PII?
    
    BLOCK mode = "Don't send this letter. Replace with an apology."
    ANONYMIZE mode = "Redact the PII, then send the rest."

  THE MAIL ROOM NEVER MISSES A LETTER:
    Every single input and output passes through.
    Unlike a system prompt that ASKS the model nicely,
    the mail room ENFORCES the policy at the platform level.

  WHAT THE MAIL ROOM CAN'T DO:
    Process the letter's content differently.
    The mail room doesn't understand context — it detects patterns.
    For domain-specific PII (employee IDs, account numbers),
    you need a CUSTOM detector (Lambda function).
```

---

## [HANDS-ON] Configuring PII Filters in Guardrails

```python
"""
PII FILTER CONFIGURATION
Detect and handle PII in both inputs and outputs.
"""
import boto3
import json

bedrock = boto3.client('bedrock')

# ── Create guardrail with PII filters ──
response = bedrock.create_guardrail(
    name='pii-protection',
    description='PII detection and anonymization for customer-facing app',
    
    # Sensitive information policy (PII filters)
    sensitiveInformationPolicyConfig={
        'piiEntitiesConfig': [
            # BLOCK these — should never appear in this application
            {
                'type': 'US_SOCIAL_SECURITY_NUMBER',
                'action': 'BLOCK'
            },
            {
                'type': 'CREDIT_DEBIT_CARD_NUMBER',
                'action': 'BLOCK'
            },
            {
                'type': 'AWS_ACCESS_KEY',
                'action': 'BLOCK'
            },
            {
                'type': 'AWS_SECRET_KEY',
                'action': 'BLOCK'
            },
            
            # ANONYMIZE these — process but mask the PII
            {
                'type': 'EMAIL',
                'action': 'ANONYMIZE'       # user@example.com → {EMAIL}
            },
            {
                'type': 'PHONE',
                'action': 'ANONYMIZE'
            },
            {
                'type': 'NAME',
                'action': 'ANONYMIZE'
            },
            {
                'type': 'ADDRESS',
                'action': 'ANONYMIZE'
            }
        ],
        
        # Regex-based custom PII detection
        'regexesConfig': [
            {
                'name': 'EmployeeId',
                'description': 'Custom employee ID format: EMP-XXXXXX',
                'pattern': r'EMP-\d{6}',
                'action': 'ANONYMIZE'
            },
            {
                'name': 'InternalAccountNumber',
                'description': 'Internal account format: ACCT-XXXX-XXXX',
                'pattern': r'ACCT-\d{4}-\d{4}',
                'action': 'ANONYMIZE'
            }
        ]
    },
    
    blockedInputMessaging='Your message contains sensitive information that '
                         'cannot be processed. Please remove personal data.',
    blockedOutputsMessaging='The response was blocked because it contained '
                           'sensitive information.'
)

guardrail_id = response['guardrailId']


# ── Create version for production ──
version_response = bedrock.create_guardrail_version(
    guardrailIdentifier=guardrail_id,
    description='v1 - PII protection'
)
guardrail_version = version_response['version']


# ── Test with Converse API ──
bedrock_runtime = boto3.client('bedrock-runtime')

response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {
            'role': 'user',
            'content': [{
                'text': 'My name is John Smith and my email is john@example.com. '
                        'Can you help me track order #12345?'
            }]
        }
    ],
    system=[{'text': 'You are a helpful order tracking assistant.'}],
    guardrailConfig={
        'guardrailIdentifier': guardrail_id,
        'guardrailVersion': guardrail_version,
        'trace': 'enabled'
    }
)

# With ANONYMIZE action, the model receives:
# "My name is {NAME} and my email is {EMAIL}. Can you help me track order #12345?"
# The model processes the request without seeing actual PII.

print(response['output']['message']['content'][0]['text'])

# Check trace for PII detection details
if 'trace' in response:
    trace = response['trace']
    print(f"\nGuardrail trace: {json.dumps(trace, indent=2)}")
```

```
HOW ANONYMIZATION FLOWS:

  USER SENDS:    "My name is John Smith, email john@example.com"
       │
       ▼
  INPUT FILTER:  Detects NAME and EMAIL
       │
       ▼
  MODEL SEES:    "My name is {NAME}, email {EMAIL}"
       │
       ▼
  MODEL RESPONDS: "Hello {NAME}, I've sent a confirmation to {EMAIL}"
       │
       ▼
  OUTPUT FILTER: Ensures no PII leaked in output
       │
       ▼
  USER SEES:     "Hello {NAME}, I've sent a confirmation to {EMAIL}"

  NOTE: Once anonymized, the original PII is NOT recoverable
  from the model's perspective. The model literally never sees it.
```

---

## [CONCEPT] Custom PII Detection with Lambda

```
WHEN GUARDRAILS BUILT-IN DETECTION ISN'T ENOUGH:
  Guardrails detects 30+ standard PII types.
  But YOUR organization may have domain-specific sensitive data:
    - Custom employee ID formats
    - Internal project codes
    - Proprietary account numbers
    - Medical record numbers (MRN)
    - Case file references

TWO OPTIONS FOR CUSTOM PATTERNS:

  OPTION 1: REGEX IN GUARDRAILS (shown above)
    Use regexesConfig in sensitiveInformationPolicyConfig.
    Good for: simple patterns with predictable format.
    Limitation: regex only — no NLU or context-aware detection.

  OPTION 2: LAMBDA FUNCTION (preprocessing layer)
    Run a Lambda before sending to Bedrock.
    Good for: complex patterns, context-aware detection, 
              custom anonymization logic.

LAMBDA-BASED PII DETECTION ARCHITECTURE:

  ┌──────────┐   ┌──────────────┐   ┌──────────┐   ┌──────────┐
  │  User    │──▶│  Lambda      │──▶│ Bedrock  │──▶│  Lambda  │──▶ User
  │  Input   │   │ Pre-Process  │   │  Model   │   │ Post-Proc│
  └──────────┘   │ - Custom PII │   └──────────┘   │ - Verify │
                 │ - Domain IDs │                   │ - Re-mask│
                 │ - Anonymize  │                   └──────────┘
                 └──────────────┘

  [EXAM RELEVANCE]
  "Standard PII types" → Guardrails PII filters
  "Custom/domain-specific PII patterns" → Guardrails regex OR Lambda pre-processing
  "Complex PII logic with context" → Lambda function
```

---

## [CONCEPT] Data Residency and Privacy Architecture

```
WHERE DATA FLOWS IN A BEDROCK APPLICATION:

  ┌─────────────────────────────────────────────────────────┐
  │                 DATA RESIDENCY MAP                       │
  ├─────────────────────────────────────────────────────────┤
  │                                                         │
  │  USER INPUT                                             │
  │  └─▶ API Gateway / Application Layer                    │
  │       └─▶ Bedrock API (regional endpoint)               │
  │            └─▶ Model processes input (NOT stored by AWS)│
  │                 └─▶ Response returned to application    │
  │                                                         │
  │  WHAT AWS STORES (if logging enabled):                  │
  │  ├─ Model invocation logs → S3 bucket (your account)   │
  │  ├─ Model invocation logs → CloudWatch Logs (your acct) │
  │  └─ CloudTrail events → API call metadata              │
  │                                                         │
  │  WHAT AWS DOES NOT DO:                                  │
  │  ├─ Does NOT use your inputs to train models            │
  │  ├─ Does NOT store prompt/completion outside your acct  │
  │  └─ Does NOT share data between customers               │
  │                                                         │
  └─────────────────────────────────────────────────────────┘

CRITICAL PRIVACY CONTROLS:

  1. VPC ENDPOINTS (PrivateLink)
     Traffic between your VPC and Bedrock stays on AWS backbone.
     Never traverses the public internet.
     Required for: regulated industries (HIPAA, financial, gov).

  2. ENCRYPTION
     In-transit: TLS 1.2+ (automatic)
     At-rest: S3 logs encrypted with KMS key (your key, your control)
     Model invocation logging: optional, encrypted if enabled

  3. MODEL INVOCATION LOGGING
     Opt-in feature. When enabled:
       - Full input/output captured
       - Stored in YOUR S3 bucket and/or CloudWatch Logs
       - You control retention, access, encryption
     When disabled:
       - No input/output is stored anywhere by AWS
       - Only CloudTrail captures API metadata (not content)

  [EXAM RELEVANCE]
  "Ensure data doesn't leave the VPC" → VPC endpoints (PrivateLink)
  "Encrypt all GenAI logs" → KMS encryption on S3 + CloudWatch
  "AWS doesn't use customer data" → True; Bedrock doesn't train on your data
```

---

## [HANDS-ON] VPC Endpoint for Private Bedrock Access

```python
"""
VPC ENDPOINT SETUP
Ensures Bedrock API traffic stays on AWS network, never touches public internet.
"""
import boto3

ec2 = boto3.client('ec2')

# ── Create VPC endpoint for Bedrock Runtime ──
response = ec2.create_vpc_endpoint(
    VpcId='vpc-0123456789abcdef0',
    ServiceName='com.amazonaws.us-east-1.bedrock-runtime',   # Runtime API
    VpcEndpointType='Interface',          # PrivateLink
    SubnetIds=[
        'subnet-0123456789abcdef0',       # Private subnet AZ1
        'subnet-0fedcba9876543210'        # Private subnet AZ2
    ],
    SecurityGroupIds=[
        'sg-0123456789abcdef0'            # Allow HTTPS (443) from app layer
    ],
    PrivateDnsEnabled=True                # Access bedrock-runtime.us-east-1.amazonaws.com
                                          # via private IP instead of public
)

endpoint_id = response['VpcEndpoint']['VpcEndpointId']
print(f"Created VPC endpoint: {endpoint_id}")

# ── Also create endpoint for Bedrock management API ──
mgmt_response = ec2.create_vpc_endpoint(
    VpcId='vpc-0123456789abcdef0',
    ServiceName='com.amazonaws.us-east-1.bedrock',           # Management API
    VpcEndpointType='Interface',
    SubnetIds=[
        'subnet-0123456789abcdef0',
        'subnet-0fedcba9876543210'
    ],
    SecurityGroupIds=[
        'sg-0123456789abcdef0'
    ],
    PrivateDnsEnabled=True
)
```

```
TWO BEDROCK ENDPOINTS:
  com.amazonaws.{region}.bedrock-runtime  → InvokeModel, Converse
  com.amazonaws.{region}.bedrock          → CreateGuardrail, model management

  For full private access, create BOTH endpoints.

  SECURITY GROUP:
    Inbound: HTTPS (443) from application security group
    Outbound: As needed

  [COMMON ERROR]
  Creating only the runtime endpoint but calling management APIs.
  Management calls (create guardrail, list models) go through the 
  public endpoint unless you ALSO create the bedrock management VPC endpoint.
```

---

## [COMMON ERROR] Three PII Handling Mistakes

```
MISTAKE 1: PII IN MODEL INVOCATION LOGS
  Wrong: "We enabled invocation logging for audit purposes."
  Problem: Logs now contain full user inputs (with PII) and 
           full model outputs (possibly with PII).
           If logs are not encrypted/access-controlled, PII is exposed.
  Fix: Encrypt log S3 bucket with KMS. Restrict IAM access.
       Consider Guardrails PII ANONYMIZE so logs contain 
       anonymized versions of PII.

MISTAKE 2: BLOCKING ALL PII INSTEAD OF ANONYMIZING
  Wrong: Set all PII types to BLOCK action.
  Problem: Users can't interact naturally.
           "My name is John" triggers a block → terrible UX.
  Fix: BLOCK only for high-risk PII (SSN, credit card, credentials).
       ANONYMIZE for conversational PII (name, email, phone).
       Each PII type should have a thoughtful action assignment.

MISTAKE 3: PII ONLY FILTERED ON OUTPUT (NOT INPUT)
  Wrong: "We filter PII from responses but not from user messages."
  Problem: User's PII is sent to the model (even if not echoed back).
           It's in the model's context window during processing.
           If invocation logging is on, it's now in your logs.
  Fix: Apply PII filters to BOTH input and output.
       Input anonymization ensures the model NEVER sees the raw PII.
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for PII

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "How to prevent PII from appearing in model responses?"
  → Guardrails PII filters with ANONYMIZE action

  Pattern 2: "How to detect custom/domain-specific sensitive data?"
  → Guardrails regex patterns OR Lambda pre-processing

  Pattern 3: "How to ensure Bedrock traffic doesn't traverse public internet?"
  → VPC endpoints (PrivateLink) for bedrock and bedrock-runtime

  Pattern 4: "How to meet HIPAA/GDPR requirements for GenAI?"
  → VPC endpoints + PII filters + encrypted logging + access controls

  Pattern 5: "Does AWS use customer data to train Bedrock models?"
  → No. AWS does not use customer inputs/outputs for model training.

TRAP ANSWERS:
  ✗ "Use a system prompt to say 'never output PII'" — not enforceable
  ✗ "Fine-tune the model to not generate PII" — wrong approach
  ✗ "Disable model invocation logging to prevent PII storage" — 
     losing audit capability is worse; encrypt and control access instead
  ✗ "Use S3 server-side encryption" alone — encrypts at rest but 
     doesn't prevent PII from being generated in the first place

DECISION SHORTCUT:
  "PII in responses" → Guardrails PII filters (ANONYMIZE or BLOCK)
  "Custom PII patterns" → Guardrails regex + Lambda
  "Private connectivity" → VPC endpoints
  "Audit with PII protection" → Encrypted logging + IAM access control
```

---

## Section 4 Checkpoint

Before continuing to Section 5, confirm you can:

- [ ] Identify the four PII exposure surfaces (input, output, retrieved docs, logs)
- [ ] Configure Guardrails PII filters with BLOCK and ANONYMIZE actions
- [ ] Explain when to use BLOCK vs ANONYMIZE for different PII types
- [ ] Add custom PII detection with regex patterns in Guardrails
- [ ] Describe the data residency architecture (where data flows, what AWS stores)
- [ ] Set up VPC endpoints for private Bedrock access
- [ ] Explain AWS's data usage policy (no training on customer data)

---

## Practice Questions

### Question 1

```
A company's GenAI chatbot handles customer service inquiries. Users 
frequently share their email addresses and phone numbers. The company 
wants the chatbot to process these messages normally but ensure PII 
doesn't appear in the model's context or response.

Which Guardrails configuration is MOST appropriate?

A. Set EMAIL and PHONE to BLOCK action
B. Set EMAIL and PHONE to ANONYMIZE action
C. Add a system prompt saying "never include email or phone in responses"
D. Disable model invocation logging

ANSWER: B

EXPLANATION:
  B is correct: ANONYMIZE replaces PII with placeholders like {EMAIL} 
  and {PHONE} before the model processes the input. The model can 
  still handle the request (e.g., "I've updated {EMAIL}") without 
  ever seeing the actual PII. This preserves usability while 
  protecting privacy.

  A is wrong: BLOCK rejects the entire message. Users saying "my 
  email is..." would get blocked — terrible user experience for 
  routine customer service.
  C is wrong: System prompts are not enforceable — the model might 
  still echo PII.
  D is wrong: Disabling logging prevents audit capability. The 
  correct approach is to anonymize PII before it reaches the model.
```

### Question 2

```
A healthcare company uses Bedrock with a Knowledge Base containing 
patient records. They need to ensure that: (1) patient data never 
leaves their VPC, and (2) any PII in retrieved documents is masked 
before reaching the model.

Which combination of controls addresses BOTH requirements?

A. S3 encryption + Guardrails content filters
B. VPC endpoints for Bedrock + Guardrails PII filters with ANONYMIZE
C. AWS WAF + SageMaker Model Monitor
D. CloudTrail logging + IAM policies

ANSWER: B

EXPLANATION:
  B is correct: VPC endpoints ensure all Bedrock traffic stays on 
  the AWS private network (requirement 1). Guardrails PII filters 
  with ANONYMIZE action detect and mask PII in both retrieved 
  documents and model inputs/outputs (requirement 2).

  A is wrong: S3 encryption protects data at rest, not in transit 
  to Bedrock. Content filters detect toxicity, not PII.
  C is wrong: AWS WAF protects web applications from HTTP attacks. 
  SageMaker Model Monitor is for traditional ML drift detection.
  D is wrong: CloudTrail and IAM are essential but don't address 
  private networking or PII masking.
```

### Question 3

```
A company wants to detect both standard PII (SSN, email) AND their 
custom employee ID format (EMP-XXXXXX) in Bedrock application 
inputs and outputs. What is the BEST approach?

A. Use Guardrails PII filters for standard types and add a regex 
   pattern in the sensitive information policy for the custom format
B. Build a Lambda function that handles ALL PII detection
C. Use SageMaker Clarify for PII detection
D. Add all PII patterns as word filters in Guardrails

ANSWER: A

EXPLANATION:
  A is correct: Guardrails PII filters handle 30+ standard types 
  natively (SSN, email, etc.). The regexesConfig within the 
  sensitive information policy supports custom patterns like 
  'EMP-\d{6}'. Both standard and custom detection work together 
  in a single guardrail.

  B is wrong: Building custom Lambda for ALL PII detection 
  duplicates what Guardrails already provides for standard types. 
  Lambda is appropriate for complex, context-aware custom detection 
  but overkill when regex works.
  C is wrong: SageMaker Clarify detects bias, not PII.
  D is wrong: Word filters match exact strings, not patterns. 
  They can't match "EMP-" followed by any 6 digits.
```

---

*"PII in GenAI isn't a checkbox — it's a pipeline problem. PII enters from users, hides in documents, echoes in responses, and persists in logs. You need filters at every transition point, not just at the front door."* — Dr. Sage Patel

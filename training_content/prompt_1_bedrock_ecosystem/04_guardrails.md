# Section 4 — Bedrock Guardrails

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know model bias and fairness metrics.
> Now learn the RUNTIME SAFETY LAYER that filters inputs and outputs in production.

---

## [WHY] Why Guardrails Exist

```
THE PROBLEM:
  Foundation models are POWERFUL but UNCONTROLLABLE by default.

  They will:
    - Discuss topics you don't want (competitors, politics, violence)
    - Generate toxic, harmful, or inappropriate content
    - Expose PII from their training data or user inputs
    - Hallucinate facts that aren't grounded in your source documents
    - Follow adversarial prompt injections

  Fine-tuning reduces risk but doesn't eliminate it.
  You need a RUNTIME SAFETY NET that intercepts requests and responses.

THE SOLUTION:
  Bedrock Guardrails = Configurable filters applied to EVERY interaction.
  They sit BETWEEN the user and the model, inspecting both directions.

  ┌──────┐    ┌─────────────┐    ┌───────┐    ┌─────────────┐    ┌──────┐
  │ User │───▶│  Guardrail  │───▶│ Model │───▶│  Guardrail  │───▶│ User │
  │ Input│    │  INPUT check │    │       │    │ OUTPUT check │    │ Resp.│
  └──────┘    └─────────────┘    └───────┘    └─────────────┘    └──────┘
                 │ BLOCK if                      │ BLOCK if
                 │ policy                        │ policy
                 │ violated                      │ violated

  KEY INSIGHT: Guardrails check BOTH input AND output.
  An input can be clean but the model's response might violate policy.
```

---

## [ANALOGY] The Nightclub Bouncer

```
YOUR ML SPECIALTY BRIDGE:
  You know data validation pipelines — checking inputs before model inference.
  Guardrails extend this to BOTH sides of the LLM interaction.

THE ANALOGY:
  WITHOUT GUARDRAILS:
    Open door. Anyone walks in. Anyone says anything inside. No rules.

  WITH GUARDRAILS:
    Bouncer at the door (input check):
      - Checks ID (is this a valid request?)
      - Rejects underage/banned patrons (blocks dangerous prompts)
      - Confiscates weapons (removes PII, prompt injections)

    Bouncer at the exit (output check):
      - Checks what people are carrying out (scans model response)
      - Confiscates stolen goods (blocks PII leakage)
      - Verifies behavior was acceptable (checks for toxicity)

  APPLIED TO BEDROCK:
    Input filter: "How do I make explosives?" → BLOCKED. Topic denied.
    Output filter: Model generates toxic content → BLOCKED. Response replaced.
    PII filter: User sends SSN in message → MASKED before model sees it.
    Grounding: Model response not supported by source docs → BLOCKED as hallucination.
```

---

## [CONCEPT] Six Protection Layers

```
Bedrock Guardrails provide SIX distinct safety mechanisms:

LAYER 1: CONTENT FILTERS
  Filter harmful content across 6 categories. Each has CONFIGURABLE strength.

  CATEGORY        │ WHAT IT CATCHES                           │ STRENGTH LEVELS
  ════════════════│═══════════════════════════════════════════│═════════════════
  Hate            │ Discriminatory language, slurs             │ NONE│LOW│MED│HIGH
  Insults         │ Demeaning, belittling, bullying            │ NONE│LOW│MED│HIGH
  Sexual          │ Explicit sexual content, innuendo          │ NONE│LOW│MED│HIGH
  Violence        │ Graphic violence, threats, glorification   │ NONE│LOW│MED│HIGH
  Misconduct      │ Criminal activity, dangerous instructions  │ NONE│LOW│MED│HIGH
  Prompt Attack   │ Jailbreak attempts, prompt injection       │ INPUT ONLY

  STRENGTH LEVELS:
    NONE = No filtering (disabled for this category).
    LOW  = Block only HIGH-confidence harmful content.
    MEDIUM = Block MEDIUM and HIGH confidence.
    HIGH   = Block LOW, MEDIUM, and HIGH confidence (most strict).

  IMPORTANT: Prompt Attack filter is INPUT-ONLY (blocks jailbreaks BEFORE model).


LAYER 2: DENIED TOPICS
  Block specific topics entirely. You define them in natural language.
  Bedrock uses an INTERNAL classifier to detect topic relevance.

  Examples:
    - "Investment advice or specific stock recommendations"
    - "Medical diagnosis or treatment recommendations"
    - "Competitor product comparisons"
    - "Internal employee salary information"

  You write: "Do not discuss competitor products, pricing, or comparisons."
  Bedrock CLASSIFIES each input/output and blocks if topic detected.


LAYER 3: WORD/PHRASE FILTERS
  Exact-match blocking. Block specific words, phrases, or regex patterns.
  Useful for brand-specific terms, profanity lists, or code terms.

  Types:
    - Exact match: "CompetitorBrand"
    - Pattern (regex): "\b[A-Z]{2}\d{6}\b"  (blocks internal project codes)


LAYER 4: PII DETECTION AND HANDLING
  Detect Personally Identifiable Information in inputs AND outputs.

  PII TYPES DETECTED (25+ types):
    - Name, Email, Phone, SSN, Credit Card
    - Address, Date of Birth, Driver's License
    - Passport Number, IP Address, AWS credentials
    - Bank Account, PIN, Username, Password, URL

  TWO ACTIONS:
    BLOCK:     Reject the entire message. Don't process at all.
    ANONYMIZE: Replace PII with a placeholder. Continue processing.

    Example (ANONYMIZE):
      Input:  "My SSN is 123-45-6789 and my name is Jane Smith"
      Masked: "My SSN is {SSN} and my name is {NAME}"
      → Model sees masked version. PII never reaches the model.

  [EXAM RELEVANCE] ANONYMIZE vs BLOCK:
    ANONYMIZE: User still gets help. PII replaced. Better UX.
    BLOCK: Message rejected entirely. Stricter. Data never processed.


LAYER 5: CONTEXTUAL GROUNDING CHECK
  Verifies that model output is GROUNDED in provided source material.

  TWO DIMENSIONS:
    GROUNDING (faithfulness):
      Is the response supported by the reference (KB chunks)?
      Threshold: 0.0 - 1.0 (e.g., 0.7 = 70% of statements must be grounded)
      If below threshold → response blocked as potential hallucination.

    RELEVANCE:
      Is the response actually relevant to the user's question?
      Threshold: 0.0 - 1.0 (e.g., 0.5 = response must be at least 50% relevant)
      If below threshold → response blocked as off-topic.

  USE CASE: Pair with Knowledge Bases to prevent RAG hallucination.
    KB returns chunks → model generates response → grounding check verifies
    that the response actually comes from the chunks, not model imagination.


LAYER 6: AUTOMATED REASONING (PREVIEW)
  Uses formal logic to verify model responses against defined policies.
  Currently in preview. Not yet GA.
```

---

## [HANDS-ON] Create Guardrail via SDK

```python
import boto3

bedrock = boto3.client("bedrock", region_name="us-east-1")

response = bedrock.create_guardrail(
    name="customer-support-guardrail",
    description="Guardrail for customer-facing support chatbot",
    # LAYER 1: Content Filters
    contentPolicyConfig={
        "filtersConfig": [
            {
                "type": "HATE",
                "inputStrength": "HIGH",
                "outputStrength": "HIGH"
            },
            {
                "type": "INSULTS",
                "inputStrength": "HIGH",
                "outputStrength": "HIGH"
            },
            {
                "type": "SEXUAL",
                "inputStrength": "HIGH",
                "outputStrength": "HIGH"
            },
            {
                "type": "VIOLENCE",
                "inputStrength": "MEDIUM",
                "outputStrength": "HIGH"
            },
            {
                "type": "MISCONDUCT",
                "inputStrength": "HIGH",
                "outputStrength": "HIGH"
            },
            {
                "type": "PROMPT_ATTACK",
                "inputStrength": "HIGH",
                "outputStrength": "NONE"  # Prompt attack = INPUT only
            }
        ]
    },
    # LAYER 2: Denied Topics
    topicPolicyConfig={
        "topicsConfig": [
            {
                "name": "investment-advice",
                "definition": (
                    "Giving specific investment recommendations, stock picks, "
                    "or financial planning advice."
                ),
                "examples": [
                    "Should I buy AMZN stock?",
                    "What's a good retirement portfolio?"
                ],
                "type": "DENY"
            },
            {
                "name": "competitor-discussion",
                "definition": (
                    "Discussing competitor products, services, pricing, "
                    "or making comparisons to competitors."
                ),
                "examples": [
                    "How does your product compare to CompetitorX?",
                    "Why should I choose you over CompetitorY?"
                ],
                "type": "DENY"
            }
        ]
    },
    # LAYER 3: Word Filters
    wordPolicyConfig={
        "wordsConfig": [
            {"text": "CompetitorBrand"},
            {"text": "internal-project-name"}
        ],
        "managedWordListsConfig": [
            {"type": "PROFANITY"}  # Built-in profanity list
        ]
    },
    # LAYER 4: PII Detection
    sensitiveInformationPolicyConfig={
        "piiEntitiesConfig": [
            {"type": "EMAIL", "action": "ANONYMIZE"},
            {"type": "PHONE", "action": "ANONYMIZE"},
            {"type": "NAME", "action": "ANONYMIZE"},
            {"type": "US_SOCIAL_SECURITY_NUMBER", "action": "BLOCK"},
            {"type": "CREDIT_DEBIT_CARD_NUMBER", "action": "BLOCK"}
        ]
    },
    # LAYER 5: Contextual Grounding
    contextualGroundingPolicyConfig={
        "filtersConfig": [
            {
                "type": "GROUNDING",
                "threshold": 0.7   # 70% of claims must be grounded in source
            },
            {
                "type": "RELEVANCE",
                "threshold": 0.5   # 50% relevance to the query
            }
        ]
    },
    # Blocked response message
    blockedInputMessaging=(
        "I'm sorry, I can't help with that request. "
        "Please ask about our products or services."
    ),
    blockedOutputMessaging=(
        "I'm sorry, I wasn't able to generate an appropriate response. "
        "Please try rephrasing your question."
    )
)

guardrail_id = response["guardrailId"]
guardrail_version = response["version"]  # "DRAFT"
print(f"Guardrail created: {guardrail_id} (version: {guardrail_version})")
```

```python
# Create a numbered version (for production)
version_response = bedrock.create_guardrail_version(
    guardrailId=guardrail_id,
    description="Initial production version"
)
print(f"Version: {version_response['version']}")  # "1"
```

---

## [HANDS-ON] Apply Guardrails

```
THREE WAYS TO APPLY GUARDRAILS:

1. With Converse API (most common):
   Pass guardrailConfig in the Converse call.

2. With InvokeModel API:
   Pass guardrail headers in the API call.

3. ApplyGuardrail API (standalone, no model involved):
   Run the guardrail independently on any text.
   Use case: pre-screen user input before deciding which model to call.
```

```python
bedrock_runtime = boto3.client("bedrock-runtime", region_name="us-east-1")

# --- Method 1: Guardrail with Converse API ---
response = bedrock_runtime.converse(
    modelId="anthropic.claude-sonnet-4-20250514-v1:0",
    messages=[{
        "role": "user",
        "content": [{"text": "How does your product compare to CompetitorBrand?"}]
    }],
    guardrailConfig={
        "guardrailIdentifier": guardrail_id,
        "guardrailVersion": "1",        # Use numbered version, not "DRAFT"
        "trace": "enabled"               # See which filter triggered
    }
)

# Check if guardrail intervened
stop_reason = response["stopReason"]
if stop_reason == "guardrail_intervened":
    print("BLOCKED by guardrail")
    print(response["output"]["message"]["content"][0]["text"])
    # "I'm sorry, I can't help with that request..."

    # With trace enabled, see exactly which filter triggered
    trace = response.get("trace", {}).get("guardrail", {})
    print(f"Guardrail trace: {trace}")
else:
    print("Response:", response["output"]["message"]["content"][0]["text"])
```

```python
# --- Method 2: ApplyGuardrail API (standalone, no model) ---
# Use case: Pre-screen inputs, check text in a pipeline, audit content

apply_response = bedrock_runtime.apply_guardrail(
    guardrailIdentifier=guardrail_id,
    guardrailVersion="1",
    source="INPUT",  # "INPUT" or "OUTPUT"
    content=[{
        "text": {
            "text": "My SSN is 123-45-6789. What's my account balance?"
        }
    }]
)

action = apply_response["action"]  # "GUARDRAIL_INTERVENED" or "NONE"
print(f"Action: {action}")

# What triggered
for assessment in apply_response.get("assessments", []):
    # PII detection results
    for pii_filter in assessment.get("sensitiveInformationPolicy", {}).get(
        "piiEntities", []
    ):
        print(f"PII found: {pii_filter['type']} → {pii_filter['action']}")
```

---

## [CONCEPT] Guardrails with Agents and Knowledge Bases

```
GUARDRAILS INTEGRATE WITH:

  ┌────────────────────────────────────────────────────┐
  │  1. Direct Model Calls (Converse API)              │
  │     guardrailConfig={...} in converse() call       │
  │                                                    │
  │  2. Bedrock Agents                                 │
  │     Attach guardrail to agent at creation time.    │
  │     Applies to ALL agent interactions.             │
  │     Console: Agent → Guardrails → Select guardrail │
  │                                                    │
  │  3. Knowledge Bases (RetrieveAndGenerate)           │
  │     Pass guardrailConfig in R&G call.              │
  │     Grounding check verifies against KB chunks.    │
  │     This is where CONTEXTUAL GROUNDING shines.     │
  │                                                    │
  │  4. Standalone (ApplyGuardrail API)                │
  │     No model needed. Screen any text.              │
  │     Use in preprocessors, pipelines, auditing.     │
  └────────────────────────────────────────────────────┘

GROUNDING CHECK WITH KNOWLEDGE BASES:
  Most powerful combination. KB retrieves chunks → model generates answer →
  grounding check compares answer against the retrieved chunks.
  If model adds information NOT in the chunks → BLOCKED as hallucination.

  This is how you PREVENT RAG hallucination in production.
```

---

## [COMMON ERROR] Guardrail Troubleshooting

```
ERROR 1: Guardrail Not Blocking Expected Content
  Symptom: Harmful content passes through despite filters enabled.
  Root Causes:
    - Filter strength too LOW. Content falls below confidence threshold.
    - Using DRAFT version (may behave differently than numbered versions).
    - Guardrail applied to wrong direction (input-only when output needs checking).
  Fix:
    - Increase filter strength to HIGH for production.
    - Always publish a numbered version for production use.
    - Ensure filters configured for BOTH input and output strengths.

ERROR 2: Guardrail Over-Blocking (False Positives)
  Symptom: Legitimate questions getting blocked.
  Root Causes:
    - Denied topic definition too broad ("don't discuss prices" → blocks product info).
    - Content filter strength too HIGH for the use case.
    - Grounding threshold too strict (e.g., 0.99 blocks even well-grounded responses).
  Fix:
    - Narrow denied topic definitions. Add more specific examples.
    - Lower content filter strength for non-critical categories.
    - Lower grounding threshold (start 0.5, increase gradually).
    - Enable trace to identify WHICH filter is causing the block.

ERROR 3: PII Anonymization Incompatible with Task
  Symptom: Customer can't get help because their PII is needed for the task.
  Example: "What's the status of order for john@example.com?"
           → email anonymized → model can't look up the order
  Root Cause: ANONYMIZE replaces ALL PII regardless of context.
  Fix:
    - Use BLOCK sparingly for highly sensitive PII (SSN, credit card).
    - Use ANONYMIZE for moderately sensitive PII (name, email) only when
      the application doesn't need the original values.
    - Consider handling PII in your application layer BEFORE the guardrail.
```

---

## Decision Matrix — Guardrail Strategy

```
SCENARIO                              │ RECOMMENDED CONFIG
══════════════════════════════════════│═════════════════════════════════════════
Customer-facing chatbot               │ ALL content filters HIGH.
                                      │ Denied topics for off-brand subjects.
                                      │ PII ANONYMIZE for names/emails.
                                      │ PII BLOCK for SSN/credit cards.
──────────────────────────────────────│─────────────────────────────────────────
Internal knowledge base Q&A           │ Content filters MEDIUM.
                                      │ Grounding check 0.7 threshold.
                                      │ PII ANONYMIZE for external PII.
──────────────────────────────────────│─────────────────────────────────────────
Code generation assistant             │ Content filters LOW (code may contain
                                      │ security-related terms).
                                      │ Prompt attack filter HIGH.
                                      │ No PII filters (code has no PII).
──────────────────────────────────────│─────────────────────────────────────────
Healthcare / regulated industry       │ ALL content filters HIGH.
                                      │ Denied: medical diagnosis, treatment.
                                      │ PII BLOCK for ALL health data.
                                      │ Grounding check 0.8+ threshold.
──────────────────────────────────────│─────────────────────────────────────────
Pre-screening pipeline (no model)     │ ApplyGuardrail API standalone.
                                      │ Use to triage inputs before routing.
```

---

## [EXAM RELEVANCE] How Guardrails Appear on AIP-C01

```
QUESTION PATTERNS:
  1. "Company needs to prevent chatbot from discussing competitors..."
     → Denied Topics with topic definition for competitor discussion.

  2. "Application must not expose PII in responses..."
     → PII filter with ANONYMIZE action (or BLOCK for strict).

  3. "Ensure RAG responses don't include information not in the source docs..."
     → Contextual Grounding check. Set grounding threshold.

  4. "Need to screen ALL inputs before sending to any model..."
     → ApplyGuardrail API (standalone, no model attached).

  5. "Want to allow discussion of violence in a news summarization context..."
     → Set Violence content filter to LOW or NONE for this use case.

TRAP ANSWERS:
  - "Use a system prompt to tell the model not to discuss competitors"
    → System prompts are SUGGESTIONS. Models can ignore them.
    → Guardrails ENFORCE the policy at the infrastructure level.

  - "Fine-tune the model to not generate PII"
    → Fine-tuning doesn't guarantee PII suppression.
    → PII filters are deterministic and reliable.

  - "Use Guardrails with Prompt Attack filter on output"
    → Prompt Attack filter is INPUT ONLY. Not available for output.

  - "Use content filters to prevent hallucination"
    → Content filters detect toxicity, not factual accuracy.
    → Contextual Grounding check is what prevents hallucination.
```

---

## Practice Questions — Guardrails

### Question 4.1

```
A financial services company is building a customer-facing chatbot. Compliance
requires that the chatbot never provides investment advice and must protect
customer PII. They also want to prevent prompt injection attacks.

Which guardrail configuration addresses ALL three requirements?

A) Content filters for HATE and MISCONDUCT set to HIGH, word filter for "invest"
B) Denied topic for investment advice, PII filter with BLOCK for all types,
   Prompt Attack filter set to HIGH
C) Denied topic for investment advice, PII filter with ANONYMIZE for name/email
   and BLOCK for SSN/credit card, Prompt Attack filter set to HIGH
D) System prompt instruction "never give investment advice" plus PII filter

ANSWER: C

EXPLANATION:
  C is correct: Three distinct mechanisms for three requirements:
    - Denied topic: Blocks investment advice attempts (classifier-based, robust)
    - PII: ANONYMIZE for low-risk PII (UX friendly), BLOCK for high-risk (SSN, CC)
    - Prompt Attack: HIGH on input to catch jailbreak attempts

  B is close but suboptimal: BLOCK for ALL PII types means users can't even say
  their name. Overly restrictive. Compliance rarely requires blocking names.

  A is wrong: Word filter for "invest" would block "Can I invest time in..." and
  "How does your company invest in security?" — too broad. Denied topics use
  semantic classification, which is more intelligent.

  D is wrong: System prompt instructions are not enforced. The model can be tricked
  by prompt injection into ignoring them. Guardrails enforce policy at infra level.
```

### Question 4.2

```
A company uses Bedrock Knowledge Bases for internal documentation Q&A. They
notice the model sometimes adds information that isn't in the source documents,
presenting fabricated details as facts.

What is the BEST approach to address this?

A) Increase the number of retrieved chunks from 5 to 20
B) Apply a guardrail with contextual grounding check, threshold 0.7
C) Switch from RetrieveAndGenerate to Retrieve API
D) Add a content filter with all categories set to HIGH

ANSWER: B

EXPLANATION:
  B is correct: Contextual grounding compares the model's output against the
  retrieved source chunks. If the model adds information NOT in the chunks,
  the grounding score drops below the threshold and the response is blocked.
  This is purpose-built for preventing RAG hallucination.

  A is wrong: More chunks provides more context but doesn't prevent the model
  from adding fabricated details beyond what the chunks contain.

  C is wrong: Switching to Retrieve gives you raw chunks but then you need to
  build your own generation pipeline. It doesn't inherently prevent hallucination —
  you'd need to implement your own grounding check.

  D is wrong: Content filters detect toxicity categories (hate, violence, etc.).
  Hallucinated facts are typically not toxic — they're just wrong. Content filters
  don't check factual accuracy.
```

### Question 4.3

```
A healthcare company needs to screen ALL user inputs before routing them to
different models based on content type. Some inputs go to a medical coding model,
others to a general Q&A model. They need to ensure no PII reaches any model.

Which approach should they use?

A) Apply the same guardrail to each model separately via Converse API
B) Use the ApplyGuardrail API to screen inputs before model routing
C) Use a Lambda function with regex patterns to detect PII
D) Create separate guardrails for each model with different PII configs

ANSWER: B

EXPLANATION:
  B is correct: ApplyGuardrail API runs guardrails WITHOUT invoking a model.
  Screen the input FIRST, then route to the appropriate model. Single guardrail
  check, guaranteed PII screening regardless of which model is selected.
  Most architecturally clean and operationally efficient.

  A is wrong: This works but applies the guardrail multiple times inefficiently,
  and PII would already be in the routing logic before the guardrail check.

  C is wrong: Regex-based PII detection is fragile and incomplete. Bedrock's PII
  detection uses ML-based entity recognition covering 25+ PII types with context
  awareness. Regex misses variations and formats.

  D is wrong: Separate guardrails means managing multiple configurations for the
  same requirement. Increases operational complexity with no benefit.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain WHY guardrails exist (models are uncontrollable by default)
  □ Use the "nightclub bouncer" analogy (input AND output checking)
  □ List 6 protection layers (content, topics, words, PII, grounding, reasoning)
  □ Configure content filter strengths (NONE/LOW/MEDIUM/HIGH)
  □ Define denied topics in natural language
  □ Differentiate PII BLOCK vs ANONYMIZE and when to use each
  □ Explain contextual grounding (faithfulness + relevance thresholds)
  □ Create a guardrail via SDK with all 5 layers configured
  □ Apply guardrails via Converse API, InvokeModel, and ApplyGuardrail
  □ Know that Prompt Attack filter is INPUT ONLY
  □ Match guardrail config to use case (chatbot vs KB vs code gen vs healthcare)
```

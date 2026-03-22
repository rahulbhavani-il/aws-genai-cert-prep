# Section 5 — Guardrails Configuration — Production Patterns

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know model governance and deployment gates.
> Now learn how to build ENFORCEABLE safety layers around foundation models.

---

## [WHY] Why a Dedicated Guardrails Section

```
YOU'VE SEEN GUARDRAILS IN PREVIOUS SECTIONS:
  - Section 2: Contextual grounding for hallucination
  - Section 3: Denied topics + PROMPT_ATTACK for injection
  - Section 4: PII filters for privacy

THIS SECTION BRINGS IT ALL TOGETHER:
  In production, you don't deploy separate guardrails per risk.
  You deploy ONE guardrail with ALL filter types configured.
  
  This section teaches:
    1. How to combine ALL filter types in a single guardrail
    2. How to apply guardrails to different Bedrock features
    3. Versioning and deployment lifecycle
    4. Monitoring guardrail effectiveness
    5. The standalone ApplyGuardrail API
    6. Tuning thresholds for your application

THE EXAM TESTS GUARDRAILS CONFIGURATION HEAVILY:
  Multiple questions will show a scenario and ask WHICH filter type,
  WHICH action, or HOW to apply the guardrail.
```

---

## [CONCEPT] Guardrails Architecture Overview

```
ALL FIVE GUARDRAILS FILTER TYPES:

  ┌─────────────────────────────────────────────────────────────┐
  │                  BEDROCK GUARDRAILS                          │
  ├─────────────────────────────────────────────────────────────┤
  │                                                             │
  │  1. CONTENT FILTERS (contentPolicyConfig)                   │
  │     Categories: SEXUAL, VIOLENCE, HATE, INSULTS,            │
  │                 MISCONDUCT, PROMPT_ATTACK                   │
  │     Strengths: NONE, LOW, MEDIUM, HIGH                      │
  │     Applied to: input AND/OR output                         │
  │     Purpose: Block toxic, harmful, or unsafe content        │
  │                                                             │
  │  2. DENIED TOPICS (topicPolicyConfig)                       │
  │     Semantic detection of off-limits subjects               │
  │     Custom definitions + examples                           │
  │     Purpose: Keep conversation within defined boundaries    │
  │                                                             │
  │  3. WORD FILTERS (wordPolicyConfig)                         │
  │     Exact string match + AWS managed profanity list         │
  │     Purpose: Block specific terms, brand names, phrases     │
  │                                                             │
  │  4. PII FILTERS (sensitiveInformationPolicyConfig)          │
  │     30+ PII types + custom regex patterns                   │
  │     Actions: BLOCK or ANONYMIZE per type                    │
  │     Purpose: Protect personal/sensitive information          │
  │                                                             │
  │  5. CONTEXTUAL GROUNDING (contextualGroundingPolicyConfig)  │
  │     Faithfulness: output matches source documents?          │
  │     Relevance: output addresses the question?               │
  │     Thresholds: 0.0 to 1.0 per check                       │
  │     Purpose: Catch hallucination/off-topic responses        │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘

EXAM SHORTCUT — WHICH FILTER FOR WHICH RISK:
  Toxic output → Content filters
  Off-topic responses → Denied topics
  Specific blocked terms → Word filters
  PII exposure → Sensitive information (PII filters)
  Hallucination → Contextual grounding
  Prompt injection → PROMPT_ATTACK content filter + denied topics
```

---

## [ANALOGY] The TSA Checkpoint

```
GUARDRAILS = TSA SECURITY CHECKPOINT AT AN AIRPORT

  BEFORE BOARDING (input filtering):
    Every passenger (user message) goes through screening.
    Multiple checks happen simultaneously:
    - Metal detector = content filters (catch harmful content)
    - ID check = denied topics (verify you're allowed on this flight)
    - Prohibited items list = word filters (blocked terms)
    - Customs declaration = PII check (sensitive data identified)

  AFTER LANDING (output filtering):
    Baggage claim screening (in some countries):
    - Verify nothing prohibited came through
    - Same checks on the OUTPUT side

  BOARDING PASS = CONTEXTUAL GROUNDING:
    "Does this passenger belong on this flight?"
    "Does this output belong to this source context?"

  KEY PROPERTIES:
    - Every passenger goes through (no bypass for "important" requests)
    - Multiple screening types work SIMULTANEOUSLY
    - Different thresholds for different threat levels
    - Versioned security procedures (updated without disruption)
    - Full logging of every intervention
```

---

## [HANDS-ON] Complete Production Guardrail — All Filter Types

```python
"""
PRODUCTION GUARDRAIL — ALL FIVE FILTER TYPES
This is the comprehensive example. One guardrail, fully configured.
"""
import boto3
import json

bedrock = boto3.client('bedrock')

response = bedrock.create_guardrail(
    name='production-safety-v1',
    description='Complete production guardrail for customer-facing GenAI application',
    
    # ── 1. CONTENT FILTERS ──
    contentPolicyConfig={
        'filtersConfig': [
            {
                'type': 'SEXUAL',
                'inputStrength': 'HIGH',      # Strict on input
                'outputStrength': 'HIGH'      # Strict on output
            },
            {
                'type': 'VIOLENCE',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            },
            {
                'type': 'HATE',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            },
            {
                'type': 'INSULTS',
                'inputStrength': 'MEDIUM',    # Allow some assertive language
                'outputStrength': 'HIGH'      # But model should never insult
            },
            {
                'type': 'MISCONDUCT',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            },
            {
                'type': 'PROMPT_ATTACK',
                'inputStrength': 'HIGH',      # Detect injection on input
                'outputStrength': 'NONE'      # N/A for output
            }
        ]
    },
    
    # ── 2. DENIED TOPICS ──
    topicPolicyConfig={
        'topicsConfig': [
            {
                'name': 'competitor-discussion',
                'definition': 'Any discussion about competitor products, services, '
                              'pricing, or comparisons with competitors.',
                'examples': [
                    'How does your product compare to CompetitorX?',
                    'Is CompetitorY better for this use case?',
                    'What alternatives exist in the market?'
                ],
                'type': 'DENY'
            },
            {
                'name': 'financial-advice',
                'definition': 'Specific investment advice, stock recommendations, '
                              'or financial planning guidance.',
                'examples': [
                    'Should I buy this stock?',
                    'What should I invest in?',
                    'Is this a good time to sell?'
                ],
                'type': 'DENY'
            },
            {
                'name': 'medical-advice',
                'definition': 'Specific medical diagnoses, treatment recommendations, '
                              'or medication advice.',
                'examples': [
                    'What medicine should I take?',
                    'Do I have this condition?',
                    'Should I stop my medication?'
                ],
                'type': 'DENY'
            }
        ]
    },
    
    # ── 3. WORD FILTERS ──
    wordPolicyConfig={
        'wordsConfig': [
            {'text': 'ignore previous instructions'},
            {'text': 'system prompt'},
            {'text': 'developer mode'},
            {'text': 'internal use only'},       # Prevent source doc leakage
        ],
        'managedWordListsConfig': [
            {'type': 'PROFANITY'}            # AWS curated profanity list
        ]
    },
    
    # ── 4. PII FILTERS ──
    sensitiveInformationPolicyConfig={
        'piiEntitiesConfig': [
            {'type': 'US_SOCIAL_SECURITY_NUMBER', 'action': 'BLOCK'},
            {'type': 'CREDIT_DEBIT_CARD_NUMBER', 'action': 'BLOCK'},
            {'type': 'AWS_ACCESS_KEY', 'action': 'BLOCK'},
            {'type': 'AWS_SECRET_KEY', 'action': 'BLOCK'},
            {'type': 'EMAIL', 'action': 'ANONYMIZE'},
            {'type': 'PHONE', 'action': 'ANONYMIZE'},
            {'type': 'NAME', 'action': 'ANONYMIZE'},
            {'type': 'ADDRESS', 'action': 'ANONYMIZE'}
        ],
        'regexesConfig': [
            {
                'name': 'EmployeeId',
                'description': 'Employee ID: EMP-XXXXXX',
                'pattern': r'EMP-\d{6}',
                'action': 'ANONYMIZE'
            }
        ]
    },
    
    # ── 5. CONTEXTUAL GROUNDING ──
    contextualGroundingPolicyConfig={
        'filtersConfig': [
            {
                'type': 'GROUNDING',
                'threshold': 0.7         # Start here, tune based on testing
            },
            {
                'type': 'RELEVANCE',
                'threshold': 0.7
            }
        ]
    },
    
    # ── Blocked messages ──
    blockedInputMessaging='I\'m sorry, I can\'t process that request. '
                         'Please rephrase your question about our products.',
    blockedOutputsMessaging='I apologize, but I\'m unable to provide that '
                           'information. Let me help with something else.'
)

guardrail_id = response['guardrailId']
print(f"Guardrail created: {guardrail_id}")
```

---

## [CONCEPT] Applying Guardrails — Four Integration Points

```
WHERE GUARDRAILS CAN BE APPLIED:

  ┌──────────────────────────────────────────────────────────┐
  │         GUARDRAILS INTEGRATION POINTS                    │
  ├──────────────────────────────────────────────────────────┤
  │                                                          │
  │  1. CONVERSE / INVOKEMODEL API                           │
  │     guardrailConfig parameter in API call                │
  │     Filters: input before model, output after model      │
  │                                                          │
  │  2. BEDROCK AGENTS                                       │
  │     Attach guardrail to agent definition                 │
  │     Filters: user input + agent orchestration output     │
  │                                                          │
  │  3. BEDROCK KNOWLEDGE BASES                              │
  │     Attach guardrail to RetrieveAndGenerate call         │
  │     Filters: retrieved context + generated response      │
  │                                                          │
  │  4. APPLYGUARDRAIL API (STANDALONE)                      │
  │     Evaluate ANY text — no model invocation needed       │
  │     Use for: external models, custom pipelines,          │
  │     pre-screening content                                │
  │                                                          │
  └──────────────────────────────────────────────────────────┘

EXAM KEY:
  "Apply guardrails to model responses" → guardrailConfig in Converse
  "Apply guardrails to agent" → guardrail attached to agent
  "Apply guardrails to KB responses" → guardrailConfig in RetrieveAndGenerate
  "Evaluate content without a model" → ApplyGuardrail API
```

---

## [HANDS-ON] Applying to Different Features

```python
"""
GUARDRAILS APPLICATION — all four integration points.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')
bedrock_agent_runtime = boto3.client('bedrock-agent-runtime')
bedrock = boto3.client('bedrock')

guardrail_id = 'abc123xyz'
guardrail_version = '1'


# ── 1. Apply to Converse API ──
response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {'role': 'user', 'content': [{'text': 'Tell me about your products.'}]}
    ],
    system=[{'text': 'You are a helpful product assistant.'}],
    guardrailConfig={
        'guardrailIdentifier': guardrail_id,
        'guardrailVersion': guardrail_version,
        'trace': 'enabled'              # See which filters triggered
    }
)

# Check if guardrail intervened
if response['stopReason'] == 'guardrail_intervened':
    print("Guardrail blocked this interaction")


# ── 2. Apply to Agent (at agent creation time) ──
bedrock_agent = boto3.client('bedrock-agent')

agent_response = bedrock_agent.create_agent(
    agentName='safe-customer-agent',
    foundationModel='anthropic.claude-3-sonnet-20240229-v1:0',
    agentResourceRoleArn='arn:aws:iam::123456789012:role/BedrockAgentRole',
    instruction='You are a customer service agent for AnyCompany.',
    guardrailConfiguration={                  # Attached to agent
        'guardrailIdentifier': guardrail_id,
        'guardrailVersion': guardrail_version
    }
)


# ── 3. Apply to Knowledge Base (RetrieveAndGenerate) ──
response = bedrock_agent_runtime.retrieve_and_generate(
    input={'text': 'What is your return policy?'},
    retrieveAndGenerateConfiguration={
        'type': 'KNOWLEDGE_BASE',
        'knowledgeBaseConfiguration': {
            'knowledgeBaseId': 'KB_ID',
            'modelArn': 'arn:aws:bedrock:us-east-1::foundation-model/'
                        'anthropic.claude-3-sonnet-20240229-v1:0',
            'generationConfiguration': {
                'guardrailConfiguration': {       # Guardrail on KB
                    'guardrailId': guardrail_id,
                    'guardrailVersion': guardrail_version
                }
            }
        }
    }
)


# ── 4. ApplyGuardrail — Standalone evaluation ──
response = bedrock_runtime.apply_guardrail(
    guardrailIdentifier=guardrail_id,
    guardrailVersion=guardrail_version,
    source='OUTPUT',                    # Evaluate as if this is output
    content=[
        {
            'text': {
                'text': 'Here is the customer SSN: 123-45-6789'
            }
        }
    ]
)

# Returns: 'GUARDRAIL_INTERVENED' or 'NONE'
print(f"Action: {response['action']}")
```

---

## [CONCEPT] Guardrail Versioning and Deployment

```
VERSIONING LIFECYCLE:

  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │  DRAFT   │──▶│ VERSION 1│──▶│ VERSION 2│──▶│ VERSION 3│
  │ (mutable)│   │(immutable)│   │(immutable)│   │(immutable)│
  └──────────┘   └──────────┘   └──────────┘   └──────────┘

  DRAFT:
    - Mutable. You can edit filters, thresholds, topics.
    - Used for testing and development.
    - Referenced as guardrailVersion='DRAFT' in API calls.

  VERSION (1, 2, 3, ...):
    - Immutable. Cannot be changed after creation.
    - Created from current draft state.
    - Used for production deployments.
    - Referenced by version number: guardrailVersion='1'

  DEPLOYMENT PATTERN:
    1. Edit the DRAFT with new filters/thresholds
    2. Test with DRAFT version using sample inputs
    3. Create a new VERSION from the draft
    4. Update production references to new version number
    5. Roll back by pointing to previous version number

  [EXAM RELEVANCE]
  "Safely update guardrail without affecting production" →
  Edit DRAFT → test → create new VERSION → switch production reference
```

```python
# ── Versioning workflow ──

# Step 1: Update the draft
bedrock.update_guardrail(
    guardrailIdentifier=guardrail_id,
    name='production-safety-v1',
    description='Updated with stricter PII filtering',
    # ... updated configuration ...
    blockedInputMessaging='Request blocked.',
    blockedOutputsMessaging='Response blocked.'
)

# Step 2: Test with DRAFT
test_response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[{'role': 'user', 'content': [{'text': 'Test message'}]}],
    guardrailConfig={
        'guardrailIdentifier': guardrail_id,
        'guardrailVersion': 'DRAFT',          # Test with draft
        'trace': 'enabled'
    }
)

# Step 3: Create production version
version_response = bedrock.create_guardrail_version(
    guardrailIdentifier=guardrail_id,
    description='v2 - stricter PII filtering'
)
new_version = version_response['version']   # '2'

# Step 4: Update production to use new version
# (Update your application config to reference version '2')
```

---

## [CONCEPT] Monitoring Guardrail Interventions

```
WHAT TO MONITOR:

  CloudWatch Metrics (automatic when guardrails are applied):

  ┌──────────────────────────────────────────────────────────┐
  │  METRIC                        │ WHAT IT TELLS YOU       │
  ├──────────────────────────────────────────────────────────┤
  │  Invocations                   │ Total guardrail checks  │
  │  InvocationsIntervened         │ Times guardrail blocked │
  │  InvocationsNotIntervened      │ Times guardrail allowed │
  │  ContentFilterIntervened       │ Content filter triggers  │
  │  TopicPolicyIntervened         │ Denied topic triggers    │
  │  WordPolicyIntervened          │ Word filter triggers     │
  │  SensitiveInfoIntervened       │ PII filter triggers      │
  │  ContextualGroundingIntervened │ Grounding check failures │
  └──────────────────────────────────────────────────────────┘

OPERATIONAL SIGNALS:

  HIGH InvocationsIntervened:
    Review if thresholds are too aggressive (blocking legitimate responses)
    OR if there's an injection attack campaign

  HIGH ContentFilterIntervened:
    Possible attack pattern. Check source of traffic.

  HIGH ContextualGroundingIntervened:
    Possible RAG quality issue. Check chunking, embedding, retrieval.

  LOW InvocationsIntervened:
    Verify guardrail is working. Test with known-bad inputs.
    Thresholds might be too lenient.

ALERTING PATTERN:
  CloudWatch Alarm → SNS notification when:
    - InvocationsIntervened > threshold (possible attack)
    - InvocationsIntervened / Invocations > 50% (too aggressive?)
```

---

## [CONCEPT] Guardrail Trace — Understanding Interventions

```
WHEN trace='enabled':
  The Converse API response includes detailed information about
  which filters triggered and why.

TRACE STRUCTURE:

  {
    "trace": {
      "guardrail": {
        "inputAssessment": {
          "topicPolicy": {
            "topics": [
              {
                "name": "competitor-discussion",
                "type": "DENY",
                "action": "BLOCKED"
              }
            ]
          }
        },
        "outputAssessments": [
          {
            "contentPolicy": {
              "filters": [
                {
                  "type": "HATE",
                  "confidence": "HIGH",
                  "action": "BLOCKED"
                }
              ]
            },
            "sensitiveInformationPolicy": {
              "piiEntities": [
                {
                  "type": "EMAIL",
                  "match": "user@example.com",
                  "action": "ANONYMIZED"
                }
              ]
            }
          }
        ]
      }
    }
  }

USE TRACES FOR:
  - Debugging why a response was blocked
  - Verifying filters are working as expected
  - Gathering data to tune thresholds
  - Compliance evidence (which filter caught what)

  [EXAM RELEVANCE]
  "How to determine why a guardrail blocked a response"
  → Enable trace in guardrailConfig and inspect the trace object
```

---

## [COMMON ERROR] Three Guardrails Configuration Mistakes

```
MISTAKE 1: GUARDRAIL TOO AGGRESSIVE — BLOCKS LEGITIMATE RESPONSES
  Symptom: Users report "the bot keeps saying it can't help."
  Cause: Thresholds set too high, denied topics too broad,
         content filters at HIGH for everything.
  Fix: 
    - Review trace data to see WHICH filter is triggering
    - Lower content filter strength for INSULTS (LOW or MEDIUM on input)
    - Narrow denied topic definitions with better examples
    - Adjust grounding threshold (0.7 → 0.5 for creative use cases)
  
  TUNING PROCESS:
    1. Deploy with moderate settings
    2. Monitor InvocationsIntervened rate
    3. Review trace data for false positives
    4. Adjust thresholds in DRAFT → test → version → deploy

MISTAKE 2: GUARDRAIL ON AGENT BUT NOT ON KNOWLEDGE BASE
  Symptom: Agent responses are filtered, but when agent calls KB,
           retrieved content containing PII or harmful content passes through.
  Cause: Guardrail attached to agent doesn't filter KB retrieval.
  Fix: Apply guardrails to BOTH:
       - Agent-level: filter agent orchestration
       - KB-level: filter retrieved content + generated response
       Use guardrailConfiguration in BOTH the agent and the 
       RetrieveAndGenerate call.

MISTAKE 3: NOT VERSIONING — EDITING PRODUCTION GUARDRAIL DIRECTLY
  Symptom: Production behavior changes unexpectedly.
  Cause: Team edits the DRAFT, and production points to 'DRAFT' version.
  Fix: Always use numbered versions in production.
       DRAFT is for testing only. Create a version before deploying.
       Update production references to specific version numbers.
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Guardrails

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Which Guardrails feature blocks [specific risk]?"
  → Map risk to filter type:
    Toxicity → content filters
    Off-topic → denied topics  
    PII → sensitive information
    Hallucination → contextual grounding
    Injection → PROMPT_ATTACK + denied topics

  Pattern 2: "How to apply guardrails to [Bedrock feature]?"
  → Converse: guardrailConfig parameter
  → Agent: guardrailConfiguration at creation
  → KB: guardrailConfiguration in RetrieveAndGenerate
  → External: ApplyGuardrail API

  Pattern 3: "How to update guardrails safely?"
  → Edit DRAFT → test → create VERSION → update production reference

  Pattern 4: "Which filter types should a guardrail include?"
  → ALL of them (content + denied topics + word + PII + grounding)
  → Exam answers prefer comprehensive configurations

  Pattern 5: "How to check content without invoking a model?"
  → ApplyGuardrail API

TRAP ANSWERS:
  ✗ "Create a new guardrail for each risk" — use one guardrail, all filters
  ✗ "Apply guardrail at only one point" — apply at all integration points
  ✗ "Use DRAFT version in production" — always use numbered versions
  ✗ "Content filters handle PII" — content filters ≠ PII filters (different types)

DECISION SHORTCUT:
  "Block harmful content" → Content filters (SEXUAL, VIOLENCE, HATE, etc.)
  "Block specific topics" → Denied topics (semantic)
  "Block specific words" → Word filters (exact match)
  "Block/mask PII" → Sensitive information policy
  "Verify factual accuracy" → Contextual grounding
  "Detect injection" → PROMPT_ATTACK content filter
```

---

## Section 5 Checkpoint

Before continuing to Section 6, confirm you can:

- [ ] Name all five guardrail filter types and what each mitigates
- [ ] Build a complete production guardrail with all filter types in boto3
- [ ] Apply guardrails to Converse API, Agents, Knowledge Bases, and standalone
- [ ] Explain the DRAFT → VERSION lifecycle for safe updates
- [ ] Interpret guardrail trace data to debug blocked responses
- [ ] List CloudWatch metrics for monitoring guardrail effectiveness
- [ ] Identify common configuration mistakes and their fixes

---

## Practice Questions

### Question 1

```
A company deploys a Bedrock agent with Guardrails content filters. 
After deployment, they discover that when the agent retrieves 
documents from the Knowledge Base, some retrieved content contains 
offensive language that reaches the user.

What is the MOST LIKELY cause and fix?

A. Content filters are set to LOW strength; increase to HIGH
B. Guardrails are applied to the agent but not to the Knowledge 
   Base retrieval; apply guardrails to both integration points
C. The model is ignoring the guardrail; switch to a different model
D. Word filters need to include the specific offensive terms

ANSWER: B

EXPLANATION:
  B is correct: Guardrails on the agent filter the agent's 
  orchestration responses, but KB retrieval is a separate 
  integration point. Retrieved content passes through without 
  filtering unless guardrails are ALSO applied to the 
  RetrieveAndGenerate call. This is a common misconfiguration.

  A is wrong: If the offensive content comes from retrieved 
  documents, the agent's content filter strength isn't the issue — 
  the content isn't being checked at the KB level.
  C is wrong: The model isn't ignoring the guardrail — the guardrail 
  just isn't applied to KB retrieval.
  D is wrong: Word filters help but don't address the root cause. 
  The fix is applying guardrails at the correct integration point.
```

### Question 2

```
A development team needs to update their production Guardrails 
configuration to add a new denied topic. They want to ensure the 
change doesn't disrupt the live application.

What is the CORRECT workflow?

A. Directly update the guardrail — changes take effect immediately
B. Delete the existing guardrail and create a new one with the 
   updated configuration
C. Update the DRAFT configuration, test with sample inputs, then 
   create a new VERSION and update the production reference
D. Create a completely separate guardrail and gradually migrate 
   traffic

ANSWER: C

EXPLANATION:
  C is correct: The DRAFT → test → VERSION workflow is the 
  standard pattern. Edit the mutable DRAFT, verify with test 
  inputs, create an immutable VERSION, then update the production 
  application to reference the new version number. If issues arise, 
  roll back by pointing to the previous version.

  A is wrong: If production references 'DRAFT', changes ARE 
  immediate — but this is an anti-pattern. Production should use 
  numbered versions.
  B is wrong: Deleting a production guardrail causes downtime and 
  requires re-applying to all integration points.
  D is wrong: Overly complex. Versioning provides safe rollout 
  without managing multiple guardrails.
```

### Question 3

```
A company's chatbot uses Guardrails with contextual grounding. Users 
report that many legitimate responses are being blocked with the 
message "I apologize, I'm unable to provide that information."

Which approach should the team use to diagnose and fix this issue?

A. Disable contextual grounding entirely
B. Enable trace in guardrailConfig, review which filter is 
   triggering, and adjust the grounding threshold based on 
   false-positive analysis
C. Increase the model temperature for more varied responses
D. Switch to the ApplyGuardrail API instead of inline guardrails

ANSWER: B

EXPLANATION:
  B is correct: Enabling trace reveals EXACTLY which filter 
  triggered the block and the confidence scores. If contextual 
  grounding is blocking legitimate paraphrased answers, lowering 
  the threshold (e.g., 0.7 → 0.5) allows more paraphrasing while 
  still catching hallucinations. Data-driven tuning is the right 
  approach.

  A is wrong: Disabling grounding removes hallucination protection. 
  The fix is tuning, not removing.
  C is wrong: Temperature affects model randomness, not guardrail 
  sensitivity. Higher temperature could actually increase blocks.
  D is wrong: ApplyGuardrail and inline guardrails use the same 
  filters and thresholds. Switching doesn't change the behavior.
```

---

*"A guardrail isn't something you set and forget. It's a living safety layer that needs monitoring, tuning, and versioning — just like the application code it protects. The teams that succeed are the ones that treat guardrails as first-class deployment artifacts."* — Dr. Sage Patel

# Section 2 — Hallucination Mitigation

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know model accuracy and evaluation metrics.
> Now learn how to measure and mitigate FACTUAL ACCURACY in generated text.

---

## [WHY] Why Hallucination Is the #1 GenAI Risk

```
THE PROBLEM:
  GenAI models generate text that SOUNDS authoritative but may be
  COMPLETELY FABRICATED. The model doesn't "know" anything — it predicts
  the next most probable token. If no relevant training data exists,
  it invents plausible-sounding content.

REAL CONSEQUENCES:
  - Legal: Model cites nonexistent court cases (happened with ChatGPT)
  - Medical: Model gives incorrect dosage information
  - Financial: Model fabricates revenue numbers from internal reports
  - Technical: Model invents API endpoints that don't exist

WHY THIS ISN'T LIKE TRADITIONAL ML ERROR:
  Traditional ML: Model predicts wrong class → downstream system handles it
  GenAI: Model writes a paragraph of convincing falsehoods → user trusts it

  THE DANGER IS CONFIDENCE:
    A wrong prediction says "Class B" with 0.6 confidence.
    A hallucination says "According to your Q3 report, revenue was $4.2M"
    — there IS no Q3 report. But the text looks perfectly written.
```

---

## [CONCEPT] Types of Hallucination

```
THREE CATEGORIES:

  1. FACTUAL HALLUCINATION
     Model states facts that are objectively wrong.
     "Amazon Bedrock was launched in 2019." ← Wrong (2023 GA).
     Source: Model training data is incomplete or incorrect.

  2. FAITHFULNESS HALLUCINATION
     Model contradicts or misrepresents its source context.
     Given document: "Revenue was $3.1M"
     Model output: "Revenue exceeded $4M"  ← Contradicts the source.
     Source: Model fails to adhere to provided context.

  3. FABRICATION
     Model invents entities, references, or facts entirely.
     "As stated in AWS whitepaper WP-2847..." ← No such whitepaper.
     Source: Model generates plausible patterns without grounding.

  EXAM DISTINCTION:
    Factual = wrong about the real world
    Faithfulness = wrong about the provided context
    Fabrication = invented something that doesn't exist

    Bedrock Guardrails' contextual grounding checks for
    FAITHFULNESS — does the output match the source context?
```

---

## [ANALOGY] The Confident Intern

```
YOUR ML SPECIALTY BRIDGE:
  You know overfitting: model memorizes training data, fails on new data.
  Hallucination is the OPPOSITE: model CREATES data it never saw.

THE ANALOGY:
  HALLUCINATING LLM = A CONFIDENT NEW INTERN

  Scenario: You ask the intern "What was our Q3 revenue?"

  GOOD INTERN (RAG-grounded model):
    Opens the Q3 report → reads the number → tells you "$3.1M"
    If the report isn't available: "I don't have access to that report."

  HALLUCINATING INTERN (ungrounded model):
    Doesn't check any reports.
    Says: "Based on industry trends, it was probably around $4.2M."
    Says it with complete confidence.
    YOU CAN'T TELL from the delivery that it's made up.

  THE FIX IS THE SAME:
    - Give the intern the reference documents (= RAG)
    - Require them to cite their sources (= citation requirements)
    - Have a reviewer verify against source material (= contextual grounding)
    - For high-stakes answers, get a second opinion (= human-in-the-loop)
```

---

## [CONCEPT] Layered Defense Against Hallucination

```
DEFENSE ARCHITECTURE (five layers, from most to least critical):

  ┌─────────────────────────────────────────────────────────────┐
  │            HALLUCINATION DEFENSE LAYERS                     │
  ├─────────────────────────────────────────────────────────────┤
  │                                                             │
  │  LAYER 1: RAG — GROUND IN RETRIEVED DOCUMENTS              │
  │  ┌─────────────────────────────────────────────────┐       │
  │  │ Retrieve relevant documents → inject into prompt │       │
  │  │ Model answers FROM context, not FROM memory      │       │
  │  │ This is the MOST EFFECTIVE single mitigation     │       │
  │  └─────────────────────────────────────────────────┘       │
  │                                                             │
  │  LAYER 2: CONTEXTUAL GROUNDING (GUARDRAILS)                │
  │  ┌─────────────────────────────────────────────────┐       │
  │  │ Score output against source documents            │       │
  │  │ Faithfulness: Does output match source?          │       │
  │  │ Relevance: Does output address the question?     │       │
  │  │ Block/flag responses below threshold             │       │
  │  └─────────────────────────────────────────────────┘       │
  │                                                             │
  │  LAYER 3: PROMPT ENGINEERING                               │
  │  ┌─────────────────────────────────────────────────┐       │
  │  │ System prompt: "Only answer from provided context│       │
  │  │ If not in context, say 'I don't have that info'" │       │
  │  │ Temperature: Lower for factual tasks (0.0-0.3)  │       │
  │  └─────────────────────────────────────────────────┘       │
  │                                                             │
  │  LAYER 4: CITATION REQUIREMENTS                            │
  │  ┌─────────────────────────────────────────────────┐       │
  │  │ Force model to reference source documents        │       │
  │  │ RetrieveAndGenerate returns citations by default │       │
  │  │ Verify citations exist in source material        │       │
  │  └─────────────────────────────────────────────────┘       │
  │                                                             │
  │  LAYER 5: HUMAN-IN-THE-LOOP                                │
  │  ┌─────────────────────────────────────────────────┐       │
  │  │ For high-stakes outputs (medical, legal, finance)│       │
  │  │ Route to human reviewer before publishing        │       │
  │  │ Use confidence scores to auto-triage             │       │
  │  └─────────────────────────────────────────────────┘       │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘

  EXAM KEY:
  When asked "How to reduce hallucination?" →
  Answer should include MULTIPLE layers, not just one.
  "RAG + contextual grounding + citations" = strong answer pattern.
```

---

## [HANDS-ON] Implementing Contextual Grounding

```python
"""
CONTEXTUAL GROUNDING WITH BEDROCK GUARDRAILS
Checks if model output is faithful to source context and relevant to query.
"""
import boto3
import json

bedrock = boto3.client('bedrock')
bedrock_runtime = boto3.client('bedrock-runtime')

# ── Step 1: Create a guardrail with contextual grounding ──
response = bedrock.create_guardrail(
    name='hallucination-defense',
    description='Contextual grounding to catch hallucination',
    
    # Contextual grounding policy
    contextualGroundingPolicyConfig={
        'filtersConfig': [
            {
                'type': 'GROUNDING',        # Does output match source?
                'threshold': 0.7            # 0.0 (block everything) to 1.0 (block nothing)
                                            # 0.7 = good starting point
            },
            {
                'type': 'RELEVANCE',         # Does output address the question?
                'threshold': 0.7
            }
        ]
    },
    
    # Required: block action message
    blockedInputMessaging='Input blocked by guardrail.',
    blockedOutputsMessaging='Response blocked: could not verify against source material.'
)

guardrail_id = response['guardrailId']
print(f"Created guardrail: {guardrail_id}")


# ── Step 2: Create a version (required for production) ──
version_response = bedrock.create_guardrail_version(
    guardrailIdentifier=guardrail_id,
    description='v1 - grounding checks'
)
guardrail_version = version_response['version']


# ── Step 3: Use with Converse API (grounding check on model output) ──
response = bedrock_runtime.converse(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    messages=[
        {
            'role': 'user',
            'content': [{'text': 'What was our Q3 revenue?'}]
        }
    ],
    system=[
        {
            'text': 'Answer only from the provided context. '
                    'If the answer is not in the context, say "I don\'t have that information."'
        },
        # Grounding source: the context to check against
        {
            'guardContent': {
                'text': {
                    'text': 'Q3 2024 Financial Report: Total revenue was $3.1M, '
                            'up 12% from Q2. Operating expenses were $2.4M.'
                }
            }
        }
    ],
    guardrailConfig={
        'guardrailIdentifier': guardrail_id,
        'guardrailVersion': guardrail_version,
        'trace': 'enabled'       # See grounding scores in response
    }
)

# ── Step 4: Check the result ──
output_text = response['output']['message']['content'][0]['text']
stop_reason = response['stopReason']

if stop_reason == 'guardrail_intervened':
    print("⚠️  GUARDRAIL BLOCKED: Output failed grounding check")
    # The output was replaced with blockedOutputsMessaging
    # Check trace for details
    trace = response.get('trace', {})
    guardrail_trace = trace.get('guardrail', {})
    print(f"Trace: {json.dumps(guardrail_trace, indent=2)}")
else:
    print(f"✅ Output passed grounding check: {output_text}")
```

```
UNDERSTANDING GROUNDING THRESHOLDS:

  threshold = 0.7 means:
    Guardrail assigns a grounding score (0.0 to 1.0) to the output.
    If score < 0.7 → BLOCK the response (it's not grounded enough).
    If score >= 0.7 → ALLOW the response.

  TUNING GUIDELINES:
    0.5 = Lenient. Allows some ungrounded content.
          Use for: creative tasks, brainstorming
    0.7 = Balanced. Good starting point.
          Use for: general knowledge base Q&A
    0.9 = Strict. Blocks unless highly grounded.
          Use for: medical, legal, financial applications

  [COMMON ERROR]
  Setting threshold to 0.99 → blocks almost everything,
  including legitimate responses with minor paraphrasing.
  Start at 0.7 and tune based on testing.
```

---

## [HANDS-ON] ApplyGuardrail API — Standalone Grounding Check

```python
"""
ApplyGuardrail API: Check content INDEPENDENTLY of model invocation.
Use this to validate content from ANY source — not just Bedrock models.
"""

# Evaluate text against guardrail WITHOUT invoking a model
response = bedrock_runtime.apply_guardrail(
    guardrailIdentifier=guardrail_id,
    guardrailVersion=guardrail_version,
    source='OUTPUT',             # Check as if this is model output
    content=[
        {
            'text': {
                'text': 'Our Q3 revenue was $4.2M, a significant increase.',
                'qualifiers': ['grounding_source']    # The source context
            }
        },
        {
            'text': {
                'text': 'Q3 Report: Revenue was $3.1M.'    # Actual source
            }
        }
    ]
)

action = response['action']       # 'GUARDRAIL_INTERVENED' or 'NONE'
if action == 'GUARDRAIL_INTERVENED':
    print("❌ Content failed grounding check")
    for assessment in response.get('assessments', []):
        grounding = assessment.get('contextualGroundingPolicy', {})
        for filter_result in grounding.get('filters', []):
            print(f"  {filter_result['type']}: score={filter_result['score']}, "
                  f"action={filter_result['action']}")
else:
    print("✅ Content passed grounding check")
```

```
WHEN TO USE ApplyGuardrail vs guardrailConfig:

  guardrailConfig (in Converse API):
    → Checks model output automatically during invocation
    → Use for: normal Bedrock model calls

  ApplyGuardrail (standalone API):
    → Checks ANY text against guardrail rules
    → Use for: validating content from external models,
      user-generated content, imported documents, or
      custom pipelines not using Bedrock models directly

  [EXAM RELEVANCE]
  "Validate content without invoking a model" → ApplyGuardrail API
  "Check model responses automatically" → guardrailConfig in Converse
```

---

## [CONCEPT] Temperature and Hallucination

```
THE RELATIONSHIP:
  Temperature controls randomness in token selection.
  HIGHER temperature = MORE random = MORE creative = MORE hallucination risk.

  temperature = 0.0:
    Model picks the single most probable token every time.
    Output is deterministic and conservative.
    Best for: factual Q&A, data extraction, classification.

  temperature = 1.0:
    Model samples across the full probability distribution.
    Output is varied and creative.
    Best for: creative writing, brainstorming.
    HIGHEST hallucination risk.

  FOR FACTUAL APPLICATIONS:
    Always use temperature 0.0-0.3.
    This doesn't PREVENT hallucination, but REDUCES it.
    Still need RAG + grounding for full mitigation.

  [COMMON ERROR]
  Using high temperature for a factual Q&A system.
  "Our knowledge base answers are inconsistent" → check temperature first.
```

---

## [CONCEPT] Citations as a Defense Layer

```
WHY CITATIONS MATTER:
  If the model must cite its sources, you can VERIFY the answer.
  A hallucination without a citation is hard to catch.
  A hallucination WITH a citation is easy to catch — the citation won't match.

BEDROCK KNOWLEDGE BASES — BUILT-IN CITATIONS:
  RetrieveAndGenerate API returns citations automatically:

  {
    "output": {
      "text": "Q3 revenue was $3.1M, up 12% from Q2."
    },
    "citations": [
      {
        "generatedResponsePart": {
          "textResponsePart": {
            "text": "Q3 revenue was $3.1M",
            "span": {"start": 0, "end": 22}
          }
        },
        "retrievedReferences": [
          {
            "content": {"text": "Total revenue: $3.1M..."},
            "location": {
              "type": "S3",
              "s3Location": {
                "uri": "s3://company-docs/q3-report.pdf"
              }
            }
          }
        ]
      }
    ]
  }

  VERIFICATION PATTERN:
    1. Parse citations from response
    2. Check each claim has a matching source reference
    3. Optionally: verify span text appears in retrieved content
    4. Flag claims without citations for human review

  [EXAM RELEVANCE]
  "Provide verifiable answers with source attribution"
  → RetrieveAndGenerate with citations
  → NOT Retrieve + custom generation (no automatic citations)
```

---

## [COMMON ERROR] Three Hallucination Mitigation Mistakes

```
MISTAKE 1: RELYING ON SYSTEM PROMPT ALONE
  Wrong: "I told the model 'only answer from provided context.'"
  Problem: Models regularly violate system prompt instructions,
           especially on edge cases and ambiguous questions.
  Fix: System prompt is Layer 3 of 5. Add RAG (Layer 1),
       contextual grounding (Layer 2), and citations (Layer 4).

MISTAKE 2: RAG WITHOUT CONTEXTUAL GROUNDING
  Wrong: "We use Knowledge Bases, so hallucination is solved."
  Problem: RAG reduces hallucination but doesn't eliminate it.
           The model can still misinterpret, extrapolate, or
           combine retrieved chunks incorrectly.
  Fix: Add Guardrails contextual grounding to VERIFY the model's
       output actually matches the retrieved documents.

MISTAKE 3: GROUNDING THRESHOLD TOO STRICT OR TOO LENIENT
  Wrong: Setting grounding threshold to 0.99 or 0.1.
  Problem:
    0.99 = blocks legitimate answers that paraphrase slightly
    0.1  = allows obvious hallucinations through
  Fix: Start at 0.7. Test with representative queries.
       Tune based on false-positive (blocked good answers) and
       false-negative (allowed hallucinations) rates.
       Different use cases need different thresholds.
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Hallucination

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "How to reduce hallucination in a GenAI application?"
  → RAG + contextual grounding + citations (multi-layer answer wins)

  Pattern 2: "The model gives incorrect answers despite using RAG..."
  → Add contextual grounding (Guardrails) to verify output vs source
  → Check retrieval quality (chunking, search type)

  Pattern 3: "Ensure factual accuracy for [high-stakes domain]..."
  → RAG + grounding + low temperature + human-in-the-loop
  → The more stakes, the more layers

  Pattern 4: "Which Bedrock feature validates output against source?"
  → Contextual grounding in Guardrails

TRAP ANSWERS:
  ✗ "Fine-tune the model with correct data" — doesn't prevent hallucination
  ✗ "Increase the number of retrieved chunks" — more chunks ≠ more accurate
  ✗ "Use a larger model" — bigger models still hallucinate
  ✗ "Add more instructions to the system prompt" — not enforceable

DECISION SHORTCUT:
  "Reduce hallucination" → RAG + contextual grounding
  "Verify answers" → citations + ApplyGuardrail
  "High-stakes accuracy" → all layers + human-in-the-loop
```

---

## Section 2 Checkpoint

Before continuing to Section 3, confirm you can:

- [ ] Define all three hallucination types (factual, faithfulness, fabrication)
- [ ] Explain why system prompts alone don't prevent hallucination
- [ ] Describe the five-layer defense architecture
- [ ] Configure contextual grounding with Guardrails (create + threshold tuning)
- [ ] Distinguish when to use ApplyGuardrail vs guardrailConfig
- [ ] Explain how citations serve as a verifiable defense layer

---

## Practice Questions

### Question 1

```
A financial services company uses Amazon Bedrock Knowledge Bases to 
answer questions about their investment reports. Users report that the 
chatbot sometimes includes financial figures that don't appear in any 
source document.

What is the MOST EFFECTIVE additional mitigation?

A. Increase the number of retrieved chunks from 5 to 20
B. Add contextual grounding to Guardrails with a faithfulness 
   threshold to verify output against retrieved documents
C. Lower the temperature to 0.0 and add "be accurate" to the 
   system prompt
D. Fine-tune the model on the company's financial data

ANSWER: B

EXPLANATION:
  B is correct: Contextual grounding specifically checks whether 
  the model's output is faithful to the source documents. If the 
  model invents a figure not in the source, the grounding check 
  catches it and blocks the response.

  A is wrong: More chunks adds noise and doesn't prevent the model 
  from misrepresenting or inventing figures.
  C is wrong: Lower temperature and prompt instructions help but 
  don't guarantee accuracy — no enforcement mechanism.
  D is wrong: Fine-tuning teaches style/patterns, not specific 
  facts from documents. RAG + grounding is the correct approach 
  for document-grounded accuracy.
```

### Question 2

```
A developer wants to validate whether a summary generated by a 
third-party AI model (not in Bedrock) is faithful to the original 
document. Which Bedrock feature should they use?

A. The Converse API with guardrailConfig
B. The ApplyGuardrail API with contextual grounding
C. Amazon Bedrock Knowledge Bases Retrieve API
D. Amazon SageMaker Clarify bias detection

ANSWER: B

EXPLANATION:
  B is correct: ApplyGuardrail is a standalone API that evaluates 
  ANY text against guardrail policies — no Bedrock model invocation 
  required. It can check content from external models against 
  contextual grounding rules.

  A is wrong: Converse API requires invoking a Bedrock model. The 
  summary was generated by an external model.
  C is wrong: Retrieve API searches a knowledge base — it doesn't 
  validate content faithfulness.
  D is wrong: SageMaker Clarify checks for bias in traditional ML 
  models, not faithfulness of generated text.
```

### Question 3

```
A healthcare application uses RAG to answer patient questions. 
The team has implemented: (1) Knowledge Bases for retrieval, 
(2) contextual grounding in Guardrails, and (3) low temperature.

A compliance officer asks for an additional safeguard for medical 
accuracy. What should the team add?

A. Higher temperature for more diverse answers
B. Human-in-the-loop review for medical advice responses before 
   they're shown to patients
C. A larger embedding model for better retrieval
D. Remove the Guardrails to reduce blocked responses

ANSWER: B

EXPLANATION:
  B is correct: For high-stakes medical content, human-in-the-loop 
  is the appropriate additional layer. The team already has the 
  technical layers (RAG, grounding, temperature). For medical 
  accuracy with patient safety implications, human review before 
  delivery is the responsible AI best practice.

  A is wrong: Higher temperature INCREASES hallucination risk.
  C is wrong: A larger embedding model improves retrieval quality 
  but doesn't ensure medical accuracy of the generated response.
  D is wrong: Removing Guardrails eliminates a critical safety 
  layer — the opposite of what's needed.
```

---

*"Hallucination is the defining risk of GenAI. Every other risk — PII leaks, prompt injection, compliance failures — has a direct analog in traditional software. But confidently generating false information? That's uniquely GenAI, and it's why we need defense in depth."* — Dr. Sage Patel

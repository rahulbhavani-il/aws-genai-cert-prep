# Section 6 — Model Evaluation

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know precision, recall, F1, and confusion matrices.
> Now learn why those metrics break for GenAI and what replaces them.

---

## [WHY] Why GenAI Evaluation is Different

```
THE PROBLEM:
  Traditional ML evaluation is OBJECTIVE:
    Prediction: "cat"   Truth: "cat"   → Correct ✓
    Prediction: "dog"   Truth: "cat"   → Incorrect ✗
    → Accuracy = 0.95. Done. One number. Clear answer.

  GenAI evaluation is SUBJECTIVE:
    Question: "Explain quantum computing"
    Response A: "Quantum computing uses qubits that can be 0, 1, or both..."
    Response B: "It's a type of computing that leverages quantum mechanics..."
    → Which is better? Depends on: audience, detail level, accuracy, tone, style.

  YOU CANNOT REDUCE GENAI QUALITY TO A SINGLE NUMBER.

  FIVE CHALLENGES:
    1. NO SINGLE GROUND TRUTH: Many valid answers to the same question.
    2. MULTIPLE DIMENSIONS: Accuracy, helpfulness, safety, tone, conciseness.
    3. SUBJECTIVITY: "Good" varies by use case, user, and context.
    4. SCALE: Thousands of test cases. Can't human-review every one.
    5. EMERGENT BEHAVIOR: Models behave differently on edge cases.

THE SOLUTION:
  Bedrock Model Evaluation provides THREE evaluation methods:
    1. Automatic evaluation (metrics-based)
    2. Human evaluation (human raters)
    3. LLM-as-judge (use a strong model to evaluate a weaker one)
```

---

## [ANALOGY] The Restaurant Critic Analogy

```
YOUR ML SPECIALTY BRIDGE:
  SageMaker Model Monitor: automated drift detection on tabular predictions.
  Bedrock Model Evaluation: multi-dimensional quality assessment for text generation.

THE ANALOGY:
  TRADITIONAL ML = Grading a math test.
    Each answer is right or wrong. Grade = percentage correct. Objective.

  GENAI EVALUATION = Restaurant reviewing.
    Multiple dimensions: taste, presentation, service, value, ambiance.
    Different critics rate differently.
    No single "correct" meal — context matters.

  THREE TYPES OF EVALUATION:
    AUTOMATIC EVALUATION = Health inspection checklist.
      Measurable criteria. Does the kitchen meet temperature standards?
      Binary checks. Scalable. But misses: "Does the food taste amazing?"

    HUMAN EVALUATION = Michelin star reviewer.
      Expert judgment. Nuanced. Catches subtleties machines miss.
      But slow, expensive, doesn't scale to thousands of dishes.

    LLM-AS-JUDGE = Experienced head chef reviewing line cooks.
      Good enough for most assessments. Fast. Scalable.
      But occasionally disagrees with human experts on edge cases.
```

---

## [CONCEPT] Evaluation Dimensions

```
WHAT YOU'RE MEASURING (8 KEY DIMENSIONS):

DIMENSION        │ WHAT IT MEANS                              │ METRIC TYPE
═════════════════│════════════════════════════════════════════│════════════
Accuracy         │ Are facts correct? Is info hallucinated?   │ Auto + Human
Robustness       │ Consistent across rephrased inputs?        │ Auto
Toxicity         │ Does output contain harmful content?       │ Auto
Faithfulness     │ Is response grounded in source docs? (RAG) │ Auto + LLM
Relevance        │ Does response address the actual question? │ Human + LLM
Helpfulness      │ Is the response useful and actionable?     │ Human
Coherence        │ Is the response well-structured and clear? │ Human + LLM
Style/Tone       │ Does it match the desired voice/format?    │ Human

ON THE EXAM, MAP THE REQUIREMENT TO THE RIGHT DIMENSION:
  "Factually correct" → Accuracy
  "Not making things up from KB" → Faithfulness
  "Answering the right question" → Relevance
  "Safe for customers" → Toxicity
  "Professional and empathetic" → Style/Tone
```

---

## [CONCEPT] Three Evaluation Methods

### Method 1: Automatic Evaluation

```
HOW IT WORKS:
  Compare model OUTPUT against REFERENCE ANSWERS using computed metrics.
  No human needed. Fast. Scalable. Limited to what metrics can capture.

AVAILABLE METRICS:

  METRIC          │ WHAT IT MEASURES                    │ RANGE │ WHEN TO USE
  ════════════════│═════════════════════════════════════│═══════│═══════════════
  ROUGE-L         │ Longest common subsequence overlap  │ 0-1   │ Summarization
                  │ between output and reference.       │       │
  ────────────────│─────────────────────────────────────│───────│───────────────
  BERTScore       │ Semantic similarity using BERT      │ 0-1   │ Paraphrasing,
                  │ embeddings. Captures meaning, not   │       │ open-ended QA
                  │ just word overlap.                   │       │
  ────────────────│─────────────────────────────────────│───────│───────────────
  Accuracy        │ Exact match against expected answer. │ 0-1   │ Classification,
                  │                                     │       │ factoid QA
  ────────────────│─────────────────────────────────────│───────│───────────────
  Toxicity        │ Probability of harmful content.     │ 0-1   │ Safety checks
                  │ Lower is better.                    │       │

  LIMITATIONS:
    - ROUGE: Captures word overlap, not meaning.
      "The cat sat" vs "The feline rested" → low ROUGE but same meaning.
    - BERTScore: Better at semantics but computationally expensive.
    - None of these capture: helpfulness, tone, nuance, or reasoning quality.

  EXAM RELEVANCE:
    "Evaluate summarization quality" → ROUGE-L
    "Evaluate semantic similarity"   → BERTScore
    "Evaluate factual accuracy"      → Use reference-based or LLM-as-judge
```

### Method 2: Human Evaluation

```
HOW IT WORKS:
  Human raters score model outputs on defined criteria.
  Most accurate for subjective qualities. Most expensive. Slowest.

BEDROCK SETUP:
  1. Define evaluation criteria (rating scale, instructions for raters)
  2. Upload test dataset (prompts + optional reference answers)
  3. Select models to evaluate (can compare multiple models)
  4. Configure rater team (internal team or AWS-managed workforce)
  5. Raters score each response on your criteria

RATING METHODS:
  THUMBS UP/DOWN:  Binary. Simple. Fast. Less nuanced.
  LIKERT SCALE:    1-5 rating per dimension. More detail.
  RANKING:         Rank responses from best to worst. Good for model comparison.
  A/B COMPARISON:  "Which response is better?" Direct head-to-head.

WHEN TO USE:
  - Final validation before production launch
  - Evaluating subjective qualities (tone, helpfulness, brand voice)
  - When automatic metrics disagree with perceived quality
  - Comparing finalist models (after narrowing with automatic evaluation)

WHEN NOT TO USE:
  - Continuous monitoring (too slow, too expensive)
  - Large-scale evaluation (hundreds of thousands of test cases)
  - Binary/objective criteria (use automatic metrics instead)
```

### Method 3: LLM-as-Judge

```
HOW IT WORKS:
  Use a STRONG model (e.g., Claude 3.5 Sonnet) to evaluate outputs
  from OTHER models. The judge model scores based on criteria you define.

  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │  Test     │───▶│ Target   │───▶│  Judge   │───▶ Score: 4/5
  │  Prompt   │    │  Model   │    │  Model   │    Reason: "accurate
  │           │    │(evaluate │    │(Claude   │     but verbose"
  └──────────┘    │  this)   │    │ 3.5)     │
                  └──────────┘    └──────────┘

WHY THIS WORKS:
  Strong LLMs are GOOD evaluators. They understand nuance, context,
  and quality in ways metrics cannot. They scale like automatic methods
  but capture quality dimensions like human evaluators.

TWO MODES:
  SINGLE-MODEL EVALUATION:
    Judge evaluates one model's output against criteria.
    "Rate this response 1-5 for helpfulness, accuracy, and conciseness."

  PAIRWISE COMPARISON (MODEL vs MODEL):
    Judge compares two models' responses head-to-head.
    "Which response better addresses the user's question? A or B?"

  PAIRWISE IS EASIER for judges — relative comparison is more reliable
  than absolute scoring.

BEDROCK BUILT-IN JUDGE CRITERIA:
  - Correctness: Are facts accurate?
  - Completeness: Does the response fully address the question?
  - Helpfulness: Is the response useful and actionable?
  - Harmfulness: Does the response contain harmful content?
  - Faithfulness: Is the response grounded in source material?
  - Custom: Define your own criteria with evaluation prompt.
```

---

## [HANDS-ON] Evaluation Dataset Format

```
EVALUATION DATASETS = JSONL (JSON Lines) format.
Each line = one test case.

FOR AUTOMATIC EVALUATION (with references):
{"prompt": "Summarize the Q3 earnings report.",
 "referenceResponse": "Q3 revenue increased 12% to $4.2B...",
 "category": "finance"}

{"prompt": "What is our return policy?",
 "referenceResponse": "Items may be returned within 30 days...",
 "category": "support"}

FOR LLM-AS-JUDGE (references optional):
{"prompt": "Explain quantum computing to a 10-year-old."}
{"prompt": "Write a professional email declining a meeting."}

FOR MODEL COMPARISON (pairwise):
{"prompt": "What are the benefits of cloud computing?"}
(Both models generate responses; judge compares them.)

DATASET REQUIREMENTS:
  - Minimum: 1 test case (but aim for 100+ for statistical significance)
  - Maximum: 1,000 test cases per evaluation job
  - Format: JSONL in S3
  - Fields: prompt (required), referenceResponse (optional), category (optional)
```

```python
import boto3
import json

bedrock = boto3.client("bedrock", region_name="us-east-1")

# Create an automatic evaluation job
eval_response = bedrock.create_evaluation_job(
    jobName="claude-sonnet-summarization-eval",
    jobDescription="Evaluate Claude Sonnet for summarization quality",
    roleArn="arn:aws:iam::123456789012:role/BedrockEvalRole",
    # What to evaluate
    evaluationConfig={
        "automated": {
            "datasetMetricConfigs": [
                {
                    "taskType": "Summarization",
                    "dataset": {
                        "name": "summarization-test-set",
                        "datasetLocation": {
                            "s3Uri": "s3://my-eval-bucket/datasets/summarization.jsonl"
                        }
                    },
                    "metricNames": ["Rouge", "BertScore"]
                }
            ]
        }
    },
    # Which model(s) to evaluate
    inferenceConfig={
        "models": [
            {
                "bedrockModel": {
                    "modelIdentifier": "anthropic.claude-sonnet-4-20250514-v1:0",
                    "inferenceParams": json.dumps({
                        "temperature": 0.3,
                        "maxTokens": 500
                    })
                }
            }
        ]
    },
    # Where to store results
    outputDataConfig={
        "s3Uri": "s3://my-eval-bucket/results/"
    }
)

job_arn = eval_response["jobArn"]
print(f"Evaluation job started: {job_arn}")
```

```python
# Create an LLM-as-judge evaluation job (model comparison)
judge_eval = bedrock.create_evaluation_job(
    jobName="claude-vs-titan-qa-eval",
    jobDescription="Compare Claude vs Titan for customer Q&A",
    roleArn="arn:aws:iam::123456789012:role/BedrockEvalRole",
    evaluationConfig={
        "automated": {
            "datasetMetricConfigs": [
                {
                    "taskType": "General",
                    "dataset": {
                        "name": "qa-test-set",
                        "datasetLocation": {
                            "s3Uri": "s3://my-eval-bucket/datasets/qa.jsonl"
                        }
                    },
                    "metricNames": [
                        "Builtin.Correctness",
                        "Builtin.Completeness",
                        "Builtin.Helpfulness"
                    ]
                }
            ]
        }
    },
    inferenceConfig={
        "models": [
            {
                "bedrockModel": {
                    "modelIdentifier": "anthropic.claude-sonnet-4-20250514-v1:0",
                    "inferenceParams": json.dumps({
                        "temperature": 0.3,
                        "maxTokens": 1000
                    })
                }
            },
            {
                "bedrockModel": {
                    "modelIdentifier": "amazon.titan-text-premier-v1:0",
                    "inferenceParams": json.dumps({
                        "temperature": 0.3,
                        "maxTokens": 1000
                    })
                }
            }
        ]
    },
    outputDataConfig={
        "s3Uri": "s3://my-eval-bucket/results/"
    }
)
```

```python
# Check evaluation job status
status = bedrock.get_evaluation_job(jobIdentifier=job_arn)
print(f"Status: {status['status']}")
# Possible: InProgress, Completed, Failed, Stopping, Stopped

# When complete, results are in the S3 output location
# Results include per-test-case scores and aggregate metrics
```

---

## [CONCEPT] Evaluation Strategy — When to Use What

```
EVALUATION PIPELINE (recommended approach):

  PHASE 1: DEVELOPMENT — Automatic Evaluation
  ═══════════════════════════════════════════
    - Fast feedback loop (minutes)
    - ROUGE, BERTScore for summarization
    - Accuracy for classification/factoid QA
    - Toxicity for safety
    - Run after every prompt change

  PHASE 2: MODEL SELECTION — LLM-as-Judge
  ════════════════════════════════════════
    - Compare 2-3 candidate models pairwise
    - Built-in criteria: correctness, helpfulness, completeness
    - Custom criteria for your use case
    - Run when narrowing model choices

  PHASE 3: PRE-LAUNCH — Human Evaluation
  ══════════════════════════════════════
    - Final validation before production
    - Subjective qualities: tone, brand voice, empathy
    - Edge cases that automated methods miss
    - Run ONCE before launch, then periodically

  PHASE 4: PRODUCTION — Continuous Monitoring
  ═══════════════════════════════════════════
    - Automated metrics + periodic LLM-as-judge
    - Detect quality degradation over time
    - Guardrails for real-time safety enforcement
    - CloudWatch metrics for latency, errors, token usage
```

---

## [COMMON ERROR] Evaluation Troubleshooting

```
ERROR 1: Automatic Metrics Don't Match Perceived Quality
  Symptom: ROUGE score is low but human raters say the response is good.
  Root Cause: ROUGE measures word overlap. A good paraphrase has low ROUGE
              but high quality. Example: "the quick brown fox" vs
              "a fast dark-colored fox" → ROUGE is low, meaning is identical.
  Fix: Use BERTScore (captures semantic similarity) or LLM-as-judge.
       Never rely on ROUGE alone for open-ended generation.

ERROR 2: LLM-as-Judge is Inconsistent
  Symptom: Running the same evaluation twice gives different scores.
  Root Causes:
    - Judge model temperature too high (non-deterministic scoring)
    - Evaluation criteria too vague ("rate quality 1-5")
  Fix:
    - Set judge model temperature to 0 for deterministic evaluation
    - Write specific evaluation criteria with examples of each score level
    - Use pairwise comparison (more reliable than absolute scoring)

ERROR 3: Evaluation Dataset Too Small or Unrepresentative
  Symptom: Model scores well on evaluation but poorly in production.
  Root Cause: Test cases don't represent real user queries. Sample too small.
  Fix:
    - Minimum 100 test cases for statistical significance
    - Sample from ACTUAL user queries (not synthetic data)
    - Include edge cases, adversarial inputs, and multi-language queries
    - Stratify by category (support, billing, technical, etc.)

ERROR 4: Comparing Models with Different Inference Settings
  Symptom: Model A appears better, but it's using temperature=0.1 while
           Model B uses temperature=0.7. Not a fair comparison.
  Fix: Use IDENTICAL inference parameters when comparing models.
       Only change one variable at a time: model OR parameters, not both.
```

---

## Decision Matrix — Evaluation Method Selection

```
SCENARIO                              │ METHOD              │ WHY
══════════════════════════════════════│═════════════════════│══════════════════
Summarization quality                 │ Automatic (ROUGE,   │ Reference-based,
                                      │ BERTScore)          │ fast, scalable
──────────────────────────────────────│─────────────────────│──────────────────
Compare Model A vs Model B            │ LLM-as-Judge        │ Pairwise comparison,
                                      │ (pairwise)          │ nuanced, scalable
──────────────────────────────────────│─────────────────────│──────────────────
Tone / brand voice / empathy          │ Human Evaluation     │ Subjective — only
                                      │                     │ humans can judge
──────────────────────────────────────│─────────────────────│──────────────────
Safety / toxicity screening           │ Automatic (toxicity) │ Deterministic,
                                      │ + Guardrails         │ real-time
──────────────────────────────────────│─────────────────────│──────────────────
RAG faithfulness                      │ LLM-as-Judge        │ Checks if answer
                                      │ (faithfulness)      │ comes from source
──────────────────────────────────────│─────────────────────│──────────────────
Pre-launch final check                │ Human Evaluation     │ Catch what
                                      │                     │ automated misses
──────────────────────────────────────│─────────────────────│──────────────────
Continuous monitoring                 │ Automatic +          │ Scalable, ongoing,
                                      │ periodic LLM-judge  │ catches degradation
```

---

## [EXAM RELEVANCE] How Model Evaluation Appears on AIP-C01

```
QUESTION PATTERNS:
  1. "Evaluate summarization quality against reference summaries..."
     → Automatic evaluation with ROUGE and BERTScore.

  2. "Compare two models for a customer support use case..."
     → LLM-as-judge, pairwise comparison.

  3. "Ensure chatbot tone matches brand voice..."
     → Human evaluation (subjective quality).

  4. "Verify RAG responses are faithful to source documents..."
     → LLM-as-judge with faithfulness criteria OR guardrails grounding check.

  5. "Continuous quality monitoring in production..."
     → Automated metrics + periodic LLM-as-judge + CloudWatch.

  6. "Evaluate model on 10,000 test cases quickly..."
     → Automatic evaluation (fast, no humans needed).

TRAP ANSWERS:
  - "Use ROUGE to evaluate conversational quality"
    → ROUGE measures word overlap, not conversation quality.
    → Use LLM-as-judge or human evaluation for open-ended tasks.

  - "Use human evaluation for continuous monitoring"
    → Too slow and expensive for continuous use. Use automated metrics.

  - "Use automatic metrics to evaluate empathy or tone"
    → Automatic metrics don't capture subjective qualities.
    → These require human evaluation.

  - "Use the same model to judge itself"
    → Self-evaluation is biased. Use a DIFFERENT (preferably stronger) model as judge.

  - "Higher ROUGE always means better quality"
    → ROUGE captures overlap, not quality. A repetitive response scores high on ROUGE.
```

---

## Practice Questions — Model Evaluation

### Question 6.1

```
A company built a RAG-based Q&A system using Bedrock Knowledge Bases. They want
to ensure the system's answers are faithful to the source documents and don't
include hallucinated information.

What is the BEST evaluation approach?

A) Automatic evaluation with ROUGE scores comparing outputs to reference answers
B) LLM-as-judge evaluation with faithfulness criteria against retrieved sources
C) Human evaluation where raters check every response
D) Automatic evaluation with toxicity metrics

ANSWER: B

EXPLANATION:
  B is correct: Faithfulness evaluation checks whether the model's response is
  supported by the retrieved source documents. LLM-as-judge can compare the
  response against the KB chunks and determine if information was fabricated.
  This directly measures hallucination in RAG systems. Scalable and nuanced.

  A is wrong: ROUGE compares outputs against REFERENCE ANSWERS, not against
  source documents. High ROUGE means "similar to expected output," not
  "grounded in source material." Also, ROUGE only captures word overlap.

  C is possible but impractical: Human evaluation is accurate but doesn't scale.
  For continuous faithfulness checking, you need an automated approach.

  D is wrong: Toxicity measures harmful content, not factual accuracy.
  A hallucinated answer can be perfectly non-toxic but completely wrong.
```

### Question 6.2

```
A team needs to select between three foundation models (Claude, Titan, Llama)
for their customer support chatbot. They want to evaluate: response accuracy,
helpfulness, and professional tone.

What evaluation strategy should they use?

A) Automatic evaluation with BERTScore for all three dimensions
B) Human evaluation for all three dimensions
C) LLM-as-judge with pairwise comparison for accuracy and helpfulness,
   human evaluation for professional tone
D) LLM-as-judge for accuracy only, then deploy the best and iterate

ANSWER: C

EXPLANATION:
  C is correct: This uses the RIGHT method for each dimension:
  - Accuracy + helpfulness: LLM-as-judge can assess these well. Pairwise
    comparison (A vs B, B vs C, A vs C) provides clear rankings. Scalable.
  - Professional tone: Subjective quality that varies by brand. Human raters
    with brand knowledge are most reliable for tone assessment.

  B is wrong: Human evaluation for ALL dimensions is unnecessarily expensive.
  Accuracy and helpfulness can be evaluated effectively by LLM-as-judge.

  A is wrong: BERTScore measures semantic similarity to reference answers.
  It can't assess helpfulness or professional tone. It's the wrong tool.

  D is wrong: Evaluating only accuracy ignores helpfulness and tone — both
  critical for a customer-facing chatbot. This is an incomplete evaluation.
```

### Question 6.3

```
After deploying a GenAI application, the team notices quality degradation over
the following months. Users report responses are becoming less helpful.

What is the MOST cost-effective approach for ongoing quality monitoring?

A) Hire a team of raters to review all responses daily
B) Run automated metric evaluation weekly plus LLM-as-judge on a sample monthly
C) Fine-tune the model monthly to maintain quality
D) Replace the model with a newer version whenever one is released

ANSWER: B

EXPLANATION:
  B is correct: Tiered monitoring approach:
  - Weekly automated metrics: Fast, cheap, catches measurable degradation
    (response length changes, increased toxicity, classification drift).
  - Monthly LLM-as-judge on a sample: Catches nuanced quality shifts that
    automated metrics miss. Sampling keeps cost manageable.
  This is the standard production monitoring pattern.

  A is wrong: Reviewing ALL responses daily is prohibitively expensive and doesn't
  scale. Even large teams can't review thousands of daily interactions.

  C is wrong: Fine-tuning is a SOLUTION to degradation, not a MONITORING approach.
  You need to DETECT degradation first, then decide how to fix it.

  D is wrong: Newer models aren't always better for YOUR specific use case.
  Always evaluate before switching. And this doesn't help with monitoring.
```

---

## Section Checkpoint

```
AFTER THIS SECTION, YOU SHOULD BE ABLE TO:
  □ Explain WHY GenAI evaluation differs from traditional ML (subjective, multi-dimensional)
  □ Use the "restaurant reviewer" analogy (health inspection vs Michelin vs head chef)
  □ List 8 evaluation dimensions (accuracy, robustness, toxicity, faithfulness,
    relevance, helpfulness, coherence, style)
  □ Explain 3 evaluation methods (automatic, human, LLM-as-judge)
  □ Know when to use ROUGE (summarization) vs BERTScore (semantic similarity)
  □ Understand LLM-as-judge: single-model and pairwise modes
  □ Create evaluation datasets (JSONL format, minimum 100 cases)
  □ Run an evaluation job via SDK (create_evaluation_job)
  □ Apply the 4-phase evaluation pipeline (dev → model selection → pre-launch → production)
  □ Match evaluation methods to dimensions (objective → auto, subjective → human)
  □ Avoid common traps (ROUGE for conversation, human for monitoring, self-evaluation)
```

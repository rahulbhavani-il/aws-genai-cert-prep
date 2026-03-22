# Section 5 — Inference Parameters Deep Dive

> **TEACH**: Concept → Why → Analogy → Hands-On → Errors → Exam Relevance
> **Bridge from ML Specialty**: You know hyperparameters for training (learning rate, batch size).
> Now learn inference parameters that control HOW the model generates each token.

---

## [WHY] Why Inference Parameters Matter

```
THE CORE IDEA:
  When a model generates the next token, it doesn't just pick ONE word.
  It computes a PROBABILITY DISTRIBUTION over ALL possible next tokens.

  Example: "The capital of France is ___"
    "Paris"    → 92% probability
    "a"        → 2%
    "the"      → 1.5%
    "Lyon"     → 0.8%
    ...thousands more with tiny probabilities

  INFERENCE PARAMETERS control HOW the model selects from this distribution.
  
  Same prompt + different parameters = DIFFERENT outputs.

  LOW temperature:  Almost always picks "Paris" (highest probability)
  HIGH temperature: Sometimes picks "Lyon" or "a beautiful city" (creative)

  THIS IS THE FUNDAMENTAL GENAI CONCEPT:
    You're not changing WHAT the model knows.
    You're changing HOW it chooses from what it knows.

  [EXAM RELEVANCE]
  Understanding parameters is essential. The exam tests whether you
  can match USE CASES to PARAMETER SETTINGS.
```

---

## [CONCEPT] Temperature

```
WHAT: Controls the randomness of token selection.
RANGE: 0.0 to 1.0 (some models support up to 2.0)

HOW IT WORKS:
  Temperature RESHAPES the probability distribution:

  Temperature = 0 (deterministic):
    ┌────────────────────────────────────────┐
    │ Paris ████████████████████████████ 99%  │
    │ Lyon  ▏ <1%                            │
    │ city  ▏ <1%                            │
    │ ...   ▏ <1%                            │
    └────────────────────────────────────────┘
    Always picks the highest-probability token.
    Same input → same output every time.

  Temperature = 0.5 (balanced):
    ┌────────────────────────────────────────┐
    │ Paris ██████████████████████ 80%       │
    │ Lyon  ████ 8%                          │
    │ city  ███ 5%                           │
    │ ...   ██ remaining                     │
    └────────────────────────────────────────┘
    Usually picks high-probability tokens.
    Occasional variation adds natural-sounding diversity.

  Temperature = 1.0 (creative):
    ┌────────────────────────────────────────┐
    │ Paris ██████████████ 55%               │
    │ Lyon  █████ 12%                        │
    │ city  ████ 10%                         │
    │ the   ███ 8%                           │
    │ ...   █████ remaining                  │
    └────────────────────────────────────────┘
    More willing to pick less-likely tokens.
    Produces diverse, creative, sometimes surprising output.

  TECHNICALLY: Temperature divides the logits (raw scores) before softmax.
    Higher temperature → flatter distribution → more randomness.
    Lower temperature → sharper distribution → more deterministic.
```

---

## [CONCEPT] Top-P (Nucleus Sampling)

```
WHAT: Limits token selection to the SMALLEST set of tokens whose
      cumulative probability exceeds P.

RANGE: 0.0 to 1.0

HOW IT WORKS:
  Step 1: Sort tokens by probability (highest first)
  Step 2: Accumulate probabilities until sum reaches P
  Step 3: Only consider tokens within that cumulative threshold

  Top-P = 0.9 example:
    Token      Prob    Cumulative    Included?
    ─────      ────    ──────────    ─────────
    Paris      55%     55%           ✓
    Lyon       12%     67%           ✓
    city       10%     77%           ✓
    the         8%     85%           ✓
    a           5%     90%           ✓  ← cumulative hits 0.9
    beautiful   3%     93%           ✗  ← excluded
    french      2%     95%           ✗
    ...

  Only the TOP tokens that sum to 90% probability are considered.
  The remaining 10% (low-probability, potentially nonsensical tokens)
  are excluded.

  Top-P = 1.0: Consider ALL tokens (no filtering)
  Top-P = 0.5: Only consider tokens in top 50% cumulative probability
  Top-P = 0.1: Very restrictive — only the most likely tokens

TEMPERATURE vs TOP-P:
  Temperature: RESHAPES the entire distribution (more/less peaked)
  Top-P:       CUTS OFF the tail (removes unlikely tokens)

  They work TOGETHER:
    temperature + topP both affect the final token selection.
    Temperature adjusts the shape, topP sets the boundary.
```

---

## [CONCEPT] Top-K

```
WHAT: Limits selection to the K most probable tokens.
RANGE: 1 to vocabulary size (typically 1-500)

HOW IT WORKS:
  Step 1: Sort tokens by probability
  Step 2: Keep only the top K tokens
  Step 3: Sample from these K tokens (using temperature)

  Top-K = 3:
    Only consider: Paris, Lyon, city
    Everything else: excluded (no matter how reasonable)

  Top-K = 50:
    Consider the top 50 most probable tokens
    Exclude the thousands of unlikely tokens

TOP-K vs TOP-P:
  Top-K: Fixed number of candidates (always K tokens)
  Top-P: Variable number based on probability (could be 3 or 300)
  
  Top-P is generally PREFERRED because it adapts:
    - When model is confident: few tokens above threshold (focused)
    - When model is uncertain: many tokens above threshold (diverse)
  
  Top-K is FIXED regardless of confidence.

NOTE: Not all Bedrock models expose Top-K in the Converse API.
      Top-K may require InvokeModel with model-specific parameters.
      The exam focuses more on temperature and Top-P.
```

---

## [CONCEPT] Other Parameters

```
MAX TOKENS:
  Maximum OUTPUT length (not input).
  Does NOT affect input processing — just limits response length.
  
  If model hits maxTokens:
    stopReason = "max_tokens"  (response was truncated)
  
  COMMON CONFUSION:
    maxTokens = 100 does NOT mean "use only 100 tokens total."
    It means "stop generating after 100 OUTPUT tokens."
    Input tokens are always processed fully.

STOP SEQUENCES:
  Custom strings that terminate generation.
  When the model generates a stop sequence, it stops immediately.
  
  Use cases:
    stopSequences: ["END", "###", "\n\nHuman:"]
  
  Useful for:
    - Structured output (stop at delimiter)
    - Preventing runaway generation
    - Multi-turn conversation markers

PARAMETER SUMMARY TABLE:

  ┌───────────────┬───────────┬─────────────────────────────────┐
  │ Parameter     │ Range     │ What It Does                     │
  ├───────────────┼───────────┼─────────────────────────────────┤
  │ temperature   │ 0.0 - 1.0 │ Controls randomness              │
  │               │           │ Low = deterministic               │
  │               │           │ High = creative                   │
  ├───────────────┼───────────┼─────────────────────────────────┤
  │ topP          │ 0.0 - 1.0 │ Cumulative probability cutoff    │
  │               │           │ Low = fewer token choices         │
  │               │           │ High = more token choices         │
  ├───────────────┼───────────┼─────────────────────────────────┤
  │ topK          │ 1 - N     │ Fixed number of token candidates │
  │               │           │ (model-specific, not in Converse)│
  ├───────────────┼───────────┼─────────────────────────────────┤
  │ maxTokens     │ 1 - max   │ Maximum OUTPUT length            │
  │               │           │ Does NOT limit input              │
  ├───────────────┼───────────┼─────────────────────────────────┤
  │ stopSequences │ strings   │ Custom generation terminators    │
  │               │           │ Model stops when it generates one│
  └───────────────┴───────────┴─────────────────────────────────┘
```

---

## [ANALOGY] Parameters as a Radio Dial

```
TEMPERATURE = VOLUME KNOB ON CREATIVITY:
  Turn it down (0.0): Quiet, predictable, same song every time
  Turn it up (1.0):   Loud, varied, jazz improvisation

TOP-P = GENRE FILTER:
  Set to 0.1: Only play #1 hits (very narrow selection)
  Set to 0.9: Play anything in the top charts (broad selection)
  Set to 1.0: Play literally anything (no filter)

MAX TOKENS = SONG LENGTH LIMIT:
  Set to 100: Maximum 100-token response (short answer)
  Set to 4096: Allow full-length responses

STOP SEQUENCES = "NEXT TRACK" BUTTON:
  When a specific pattern appears, stop immediately.
```

---

## [HANDS-ON] Parameter Presets by Use Case

```python
"""
INFERENCE PARAMETERS — USE CASE PRESETS
Different tasks need different parameter settings.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')
MODEL_ID = 'anthropic.claude-3-sonnet-20240229-v1:0'

# ── Parameter presets ──
PRESETS = {
    'factual': {
        # For: Q&A, data extraction, classification, summarization
        # Goal: Accurate, consistent, reproducible
        'maxTokens': 1024,
        'temperature': 0.0,    # Deterministic
        'topP': 1.0,           # Let temperature control behavior
    },
    'balanced': {
        # For: General conversation, customer support, explanations
        # Goal: Natural-sounding but mostly accurate
        'maxTokens': 1024,
        'temperature': 0.3,    # Slight variation
        'topP': 0.9,           # Exclude very unlikely tokens
    },
    'creative': {
        # For: Story writing, brainstorming, marketing copy
        # Goal: Diverse, interesting, unexpected outputs
        'maxTokens': 2048,
        'temperature': 0.8,    # High variation
        'topP': 0.95,          # Broad token pool
    },
    'code': {
        # For: Code generation, SQL queries, structured output
        # Goal: Syntactically correct, follows patterns
        'maxTokens': 2048,
        'temperature': 0.1,    # Very low — code must be correct
        'topP': 0.95,          # Allow some flexibility for style
    },
    'classification': {
        # For: Sentiment analysis, labeling, yes/no, categories
        # Goal: Consistent, reproducible labels
        'maxTokens': 50,       # Labels are short
        'temperature': 0.0,    # Always pick the most likely label
        'topP': 1.0,
    },
}


def invoke_with_preset(prompt, preset_name, system=None):
    """Invoke a model with a named parameter preset."""
    preset = PRESETS[preset_name]
    
    kwargs = {
        'modelId': MODEL_ID,
        'messages': [{'role': 'user', 'content': [{'text': prompt}]}],
        'inferenceConfig': preset
    }
    if system:
        kwargs['system'] = [{'text': system}]
    
    response = bedrock_runtime.converse(**kwargs)
    return response['output']['message']['content'][0]['text']


# ── Examples ──
# Factual: Same answer every time
print(invoke_with_preset(
    "What is the capital of France?",
    'factual'
))

# Creative: Different answer each time
print(invoke_with_preset(
    "Write a tagline for a cloud computing company.",
    'creative'
))

# Code: Syntactically correct output
print(invoke_with_preset(
    "Write a Python function to reverse a string.",
    'code'
))

# Classification: Consistent labels
print(invoke_with_preset(
    "Classify the sentiment: 'This product is fantastic!' → ",
    'classification'
))
```

---

## [HANDS-ON] Parameter Comparison Experiment

```python
"""
PARAMETER EXPERIMENT
Same prompt, different settings — see the effect.
"""
import boto3

bedrock_runtime = boto3.client('bedrock-runtime')
MODEL_ID = 'anthropic.claude-3-sonnet-20240229-v1:0'

prompt = "Suggest a name for a new AI-powered writing assistant."

configs = [
    {'label': 'temp=0.0', 'temperature': 0.0, 'topP': 1.0},
    {'label': 'temp=0.3', 'temperature': 0.3, 'topP': 0.9},
    {'label': 'temp=0.7', 'temperature': 0.7, 'topP': 0.95},
    {'label': 'temp=1.0', 'temperature': 1.0, 'topP': 0.95},
]

for config in configs:
    responses = []
    for _ in range(3):  # Run 3 times each to see variation
        response = bedrock_runtime.converse(
            modelId=MODEL_ID,
            messages=[{'role': 'user', 'content': [{'text': prompt}]}],
            inferenceConfig={
                'maxTokens': 50,
                'temperature': config['temperature'],
                'topP': config['topP']
            }
        )
        text = response['output']['message']['content'][0]['text']
        responses.append(text[:60])
    
    print(f"\n{config['label']}:")
    for r in responses:
        print(f"  → {r}")

# EXPECTED RESULT:
#   temp=0.0: Same answer 3 times (deterministic)
#   temp=0.3: Similar answers with minor variation
#   temp=0.7: Different answers each time, all reasonable
#   temp=1.0: Very different answers, some unexpected/creative
```

---

## [CONCEPT] Parameter Interaction and Pitfalls

```
TEMPERATURE + TOP-P INTERACTION:

  SCENARIO 1: temperature=0, topP=0.1
    Temperature=0 already makes it deterministic.
    topP=0.1 further restricts but has no practical effect.
    Result: Same as temperature=0 alone.

  SCENARIO 2: temperature=1.0, topP=0.1
    Temperature=1.0 flattens distribution (more random).
    topP=0.1 cuts off most tokens (very restrictive).
    Result: CONFLICTING signals. Model has high randomness 
    but very few choices. Unpredictable behavior.

  SCENARIO 3: temperature=0.3, topP=0.9
    Temperature=0.3 makes distribution slightly peaked.
    topP=0.9 removes the long tail of unlikely tokens.
    Result: BALANCED. Natural variation with safety net.

  BEST PRACTICE:
    Adjust ONE primary parameter and leave the other at default.
    
    If tuning temperature: set topP = 1.0 (neutral)
    If tuning topP:        set temperature = 1.0 (neutral)
    
    For most use cases: adjust temperature, leave topP at 0.9.

PARAMETER PRESETS CHEAT SHEET:

  ┌─────────────────┬────────┬──────┬──────────────────────────┐
  │ USE CASE        │ temp   │ topP │ WHY                       │
  ├─────────────────┼────────┼──────┼──────────────────────────┤
  │ Factual Q&A     │ 0.0    │ 1.0  │ Same answer every time    │
  │ Summarization   │ 0.2    │ 0.9  │ Accurate, slight variety  │
  │ Customer support│ 0.3    │ 0.9  │ Natural but reliable      │
  │ Code generation │ 0.1    │ 0.95 │ Correct syntax, some style│
  │ Creative writing│ 0.8    │ 0.95 │ Diverse, interesting      │
  │ Brainstorming   │ 0.9    │ 0.95 │ Maximum variety           │
  │ Classification  │ 0.0    │ 1.0  │ Consistent labels         │
  └─────────────────┴────────┴──────┴──────────────────────────┘
```

---

## [COMMON ERROR] Three Parameter Mistakes

```
MISTAKE 1: HIGH TEMPERATURE FOR FACTUAL TASKS
  Wrong: temperature=0.8 for a medical Q&A system.
  Problem: High temperature introduces randomness. The model may 
           generate plausible-sounding but WRONG facts. For factual
           tasks, you want the highest-probability (most likely correct)
           token every time.
  Fix: temperature=0 (or very low) for any task where accuracy matters.

MISTAKE 2: CONFUSING maxTokens WITH INPUT LIMIT
  Wrong: "I set maxTokens=500 but my 1000-token input was rejected."
  Problem: maxTokens controls OUTPUT length only. If the input exceeds
           the model's CONTEXT WINDOW, you get a ValidationException.
           maxTokens doesn't limit or affect input processing.
  Fix: Monitor INPUT token count separately.
       Use model's context window limit for input constraints.
       maxTokens is OUTPUT ONLY.

MISTAKE 3: OVER-CONSTRAINING WITH BOTH TEMPERATURE AND TOP-P
  Wrong: temperature=0.0 AND topP=0.1
  Problem: Both are set to be maximally restrictive. This is redundant
           (temperature=0 is already deterministic) and in some models
           can cause unexpected behavior or errors.
  Fix: Adjust ONE parameter at a time. 
       For deterministic: temperature=0, topP=1.0
       For creative: temperature=0.8, topP=0.95
       Don't double-constrain.
```

---

## [EXAM RELEVANCE] AIP-C01 Patterns for Parameters

```
QUESTION PATTERNS YOU'LL SEE:

  Pattern 1: "Application needs more creative/diverse output"
  → Increase temperature (toward 1.0)

  Pattern 2: "Application needs consistent, factual responses"
  → Decrease temperature (toward 0.0)

  Pattern 3: "Model generates correct content but stops too early"
  → Increase maxTokens (output was truncated)

  Pattern 4: "Reduce randomness while keeping some natural variation"
  → Lower topP (e.g., 0.7) with moderate temperature (0.3-0.5)

  Pattern 5: "Model sometimes generates nonsensical tokens"
  → Lower topP to exclude the long tail of unlikely tokens

TRAP ANSWERS:
  ✗ "Lower temperature to shorten responses" 
    — temperature controls randomness, not length. Use maxTokens.
  ✗ "maxTokens limits input length"
    — maxTokens limits OUTPUT only. Context window limits input.
  ✗ "Higher temperature improves accuracy"
    — OPPOSITE. Higher temperature increases randomness, reducing accuracy.
  ✗ "topP=0 gives best results"
    — topP=0 means consider NO tokens. That breaks generation.

EXAM SHORTCUT:
  "Creative" → high temperature
  "Factual" → low temperature  
  "Longer output" → higher maxTokens
  "Consistent labels" → temperature = 0
  "Natural conversation" → temperature 0.3-0.5, topP 0.9
```

---

## Section 5 Checkpoint

Before continuing to Section 6, confirm you can:

- [ ] Explain how temperature reshapes the probability distribution
- [ ] Explain the difference between Top-P and Top-K
- [ ] Choose parameter presets for: factual, creative, code, classification
- [ ] Explain why maxTokens is OUTPUT only (not input)
- [ ] Avoid over-constraining with both low temperature AND low topP
- [ ] Match exam scenarios to correct parameter adjustments

---

## Practice Questions

### Question 1

```
A legal document review application uses Bedrock to extract key 
clauses from contracts. Users report that the extracted clauses 
sometimes contain paraphrased content instead of exact text.

Which parameter change would MOST improve extraction accuracy?

A. Increase maxTokens to allow longer extractions
B. Set temperature to 0.0 for deterministic output
C. Increase topP to 1.0 for broader token selection
D. Add stop sequences to control output format

ANSWER: B

EXPLANATION:
  B is correct: Temperature=0.0 makes the model always select the 
  highest-probability token. For extraction tasks, you want the 
  model to reproduce exact text, not paraphrase creatively. The 
  "paraphrased content" is caused by randomness (temperature > 0) 
  introducing variation in word choice.

  A is wrong: maxTokens affects response length, not accuracy.
  Longer responses won't make extractions more accurate.
  C is wrong: topP=1.0 is already the default in many setups. 
  Broadening the token pool doesn't improve extraction accuracy
  — it makes it WORSE by considering more alternatives.
  D is wrong: Stop sequences control WHEN generation ends, not 
  the accuracy of the generated content.
```

### Question 2

```
A marketing team uses Bedrock to generate social media posts. They 
complain that every generated post sounds the same despite asking 
for "creative and diverse content."

The current settings are: temperature=0.1, topP=0.5, maxTokens=280.

Which change would MOST increase output diversity?

A. Increase maxTokens to 1000
B. Increase temperature to 0.8 and topP to 0.95
C. Decrease temperature to 0.0
D. Add more stop sequences

ANSWER: B

EXPLANATION:
  B is correct: The current settings are very restrictive —
  temperature=0.1 (almost deterministic) and topP=0.5 (only 
  considering tokens in the top 50% probability). Increasing 
  temperature to 0.8 adds significant randomness, and topP=0.95 
  allows a broader range of tokens to be selected. Together, 
  these produce diverse, creative output.

  A is wrong: maxTokens controls length, not diversity.
  Longer posts aren't necessarily more diverse.
  C is wrong: Decreasing temperature makes output MORE 
  deterministic — the opposite of what's needed.
  D is wrong: Stop sequences control termination, not diversity.
```

### Question 3

```
A developer sets maxTokens=200 for a summarization task. The model 
processes a 5,000-token document and generates a summary, but the 
summary ends abruptly mid-sentence with stopReason="max_tokens".

What should the developer do?

A. Reduce the input document length to 200 tokens
B. Increase maxTokens to allow a longer summary output
C. Increase temperature to generate more content
D. Switch to a model with a larger context window

ANSWER: B

EXPLANATION:
  B is correct: maxTokens=200 limits the OUTPUT to 200 tokens.
  The summary was truncated because it exceeded this limit. 
  Increasing maxTokens allows the model to generate a complete 
  summary. The input (5,000 tokens) is processed fully regardless 
  of maxTokens — maxTokens is OUTPUT ONLY.

  A is wrong: Reducing the input doesn't fix the output truncation.
  The model needs more OUTPUT tokens, not fewer input tokens.
  maxTokens does not limit input.
  C is wrong: Temperature affects randomness, not response length.
  Higher temperature won't produce a longer summary.
  D is wrong: A 5,000-token document fits well within any modern 
  model's context window. The issue is OUTPUT limit, not INPUT 
  capacity.
```

---

*"Temperature is the creativity dial. Turn it down for facts, turn it up for art. But remember — it doesn't make the model smarter or dumber. It changes whether it picks the safe answer or the interesting one."* — Dr. Sage Patel

# Section 7 — Checkpoint: Responsible AI for GenAI

> **Cumulative Assessment** — Validate mastery across ALL 6 sections before proceeding.
> This checkpoint consolidates knowledge from the entire Responsible AI module.

---

## Module Summary

```
PROMPT 4: RESPONSIBLE AI FOR GENAI
  Total Sections: 6 content sections + overview + checkpoint
  Total Practice Questions: 18 (3 per section)
  Teaching Approach: Attack-then-defend, layered defense
  Core Principle: No single control is sufficient

                            FILES COMPLETED
  ┌──────────────────────────────────────────────────────┐
  │ 00 Overview              — Framework & learning path │
  │ 01 GenAI Risk Landscape  — WHY risks differ (3 Qs)  │
  │ 02 Hallucination Mitig.  — Types & defense (3 Qs)   │
  │ 03 Prompt Injection Def. — Attacks & layers (3 Qs)  │
  │ 04 PII Handling          — Privacy & filters (3 Qs) │
  │ 05 Guardrails Config     — Production setup (3 Qs)  │
  │ 06 Compliance Governance — Audit & logging (3 Qs)   │
  │ 07 Checkpoint            — ← YOU ARE HERE           │
  └──────────────────────────────────────────────────────┘
```

---

## Cumulative Knowledge Checklist

Check EVERY box before moving to Prompt 5. If you cannot confidently check a box, revisit the corresponding section.

### Section 1 — GenAI Risk Landscape
- [ ] Explain WHY GenAI risks differ from traditional ML (output is content, not scores)
- [ ] Name the 5 risk categories (safety, privacy, accuracy, compliance, brand)
- [ ] Describe the defense-in-depth architecture (5 layers)
- [ ] Map specific risks to specific AWS tools (risk → mitigation table)

### Section 2 — Hallucination Mitigation
- [ ] Distinguish 3 hallucination types (factual, faithfulness, fabrication)
- [ ] Configure contextual grounding in Guardrails (GROUNDING + RELEVANCE thresholds)
- [ ] Implement the 5-layer hallucination defense (RAG → grounding → prompts → citations → human)
- [ ] Use the ApplyGuardrail standalone API for grounding checks
- [ ] Tune grounding thresholds for different use cases (0.5 lenient / 0.7 balanced / 0.9 strict)

### Section 3 — Prompt Injection Defense
- [ ] Identify 3 injection types (direct, indirect, jailbreaking)
- [ ] Implement input/output separation with XML tags in system prompts
- [ ] Configure denied topics + content filters (including PROMPT_ATTACK) in Guardrails
- [ ] Design least-privilege agent action groups (narrow OpenAPI schemas)
- [ ] Defend against indirect injection via retrieved documents

### Section 4 — PII Handling and Privacy
- [ ] List the 4 PII exposure surfaces (input, output, retrieved docs, logs)
- [ ] Configure BLOCK vs ANONYMIZE for different PII types
- [ ] Create custom PII patterns with regex in Guardrails
- [ ] Set up VPC endpoints for private Bedrock connectivity
- [ ] Explain what AWS stores vs doesn't store (no training on customer data)

### Section 5 — Guardrails Configuration
- [ ] Name all 5 Guardrails filter types (content, denied topics, word, PII, contextual grounding)
- [ ] Build a production guardrail with ALL filter types in a single API call
- [ ] Integrate guardrails with all 4 integration points (Converse, Agents, KB, ApplyGuardrail)
- [ ] Implement guardrail versioning (DRAFT → VERSION lifecycle)
- [ ] Monitor guardrails with CloudWatch metrics and interpret traces

### Section 6 — Compliance and Governance
- [ ] Configure model invocation logging to S3 and CloudWatch
- [ ] Distinguish CloudTrail (metadata audit) from invocation logging (content audit)
- [ ] Design IAM policies for separation of duties (developers, security, auditors)
- [ ] Describe AWS Audit Manager's role in GenAI compliance (reports, not enforces)
- [ ] Explain model cards and data cards for responsible AI documentation

---

## Master Decision Matrix: Risk → AWS Tool

```
┌─────────────────────────────┬──────────────────────────────────┐
│ RISK                        │ PRIMARY AWS TOOL                  │
├─────────────────────────────┼──────────────────────────────────┤
│ Hallucination               │ Guardrails contextual grounding  │
│ Prompt injection            │ Guardrails denied topics +       │
│                             │   content filters (PROMPT_ATTACK)│
│ PII exposure (input)        │ Guardrails PII filter (input)    │
│ PII exposure (output)       │ Guardrails PII filter (output)   │
│ PII in logs                 │ Model invocation logging + KMS   │
│ Harmful content             │ Guardrails content filters       │
│ Off-topic responses         │ Guardrails denied topics         │
│ Profanity                   │ Guardrails word filters          │
│ Unauthorized model access   │ IAM policies                     │
│ Unaudited AI usage          │ CloudTrail + invocation logging  │
│ Regulatory non-compliance   │ AWS Audit Manager                │
│ Network exposure            │ VPC endpoints (PrivateLink)      │
│ Overprivileged agents       │ Least-privilege action groups    │
│ Training data exposure      │ AWS doesn't train on your data   │
│ Model documentation gaps    │ Model cards / data cards         │
└─────────────────────────────┴──────────────────────────────────┘
```

---

## Master Decision Matrix: Filter Type → Risk Mapping

```
┌───────────────────────┬──────────────────────────────────────────┐
│ GUARDRAIL FILTER TYPE │ WHAT IT PROTECTS AGAINST                  │
├───────────────────────┼──────────────────────────────────────────┤
│ Content filters       │ SEXUAL, VIOLENCE, HATE, INSULTS,         │
│                       │ MISCONDUCT, PROMPT_ATTACK                │
│ Denied topics         │ Off-topic conversations, system prompt   │
│                       │ extraction, competitor discussion         │
│ Word filters          │ Specific terms, profanity, competitor    │
│                       │ names, internal jargon leaks             │
│ PII filters           │ SSN, credit cards, emails, phone,        │
│                       │ addresses, names, AWS keys, custom regex │
│ Contextual grounding  │ Hallucination (factual, faithfulness),   │
│                       │ irrelevant responses                     │
└───────────────────────┴──────────────────────────────────────────┘
```

---

## Master Decision Matrix: Integration Point Selection

```
WHEN TO USE EACH GUARDRAIL INTEGRATION POINT:

  Converse API (guardrailConfig):
    USE WHEN: Direct model conversations, chatbots
    PATTERN: Your app → Converse → Model (guardrail applied)

  Agent (guardrailConfiguration):
    USE WHEN: Autonomous agents with tools
    PATTERN: Agent → Guardrail → Model + Guardrail → Tools

  Knowledge Base (guardrailConfiguration):
    USE WHEN: RAG with Bedrock KB
    PATTERN: Query → Retrieve → Guardrail on retrieved + generated

  ApplyGuardrail (standalone):
    USE WHEN: 
      - Non-Bedrock models (SageMaker, self-hosted)
      - Pre/post-processing outside Converse flow
      - Batch evaluation of existing content
    PATTERN: Your app → ApplyGuardrail → Your model
```

---

## Master Decision Matrix: Governance Stack

```
┌──────────────────┬───────────────────┬─────────────────────────┐
│ QUESTION         │ SERVICE           │ WHAT IT TELLS YOU        │
├──────────────────┼───────────────────┼─────────────────────────┤
│ Who used the AI? │ CloudTrail        │ IAM identity, timestamp, │
│                  │                   │ source IP, model ARN     │
├──────────────────┼───────────────────┼─────────────────────────┤
│ What did the AI  │ Model invocation  │ Full input prompt, full  │
│ say?             │ logging (S3)      │ model response, tokens   │
├──────────────────┼───────────────────┼─────────────────────────┤
│ Is the AI safe?  │ Guardrails +      │ Intervention rate,       │
│                  │ CloudWatch        │ attack patterns, traces  │
├──────────────────┼───────────────────┼─────────────────────────┤
│ Is the AI        │ Audit Manager     │ Compliance assessment,   │
│ compliant?       │                   │ evidence collection      │
├──────────────────┼───────────────────┼─────────────────────────┤
│ What are the     │ Model cards /     │ Intended use, known      │
│ AI's limits?     │ data cards        │ biases, limitations      │
└──────────────────┴───────────────────┴─────────────────────────┘
```

---

## Practice Question Index

```
ALL 18 PRACTICE QUESTIONS BY SECTION:

┌────┬──────────────┬─────────────────────────────────────────────┐
│ #  │ FILE         │ TOPIC                                        │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 1  │ 01 Risks     │ Layered defense for data poisoning risk      │
│ 2  │ 01 Risks     │ Content filter vs model monitor for output   │
│ 3  │ 01 Risks     │ New risk from "user prompt → AI response"    │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 4  │ 02 Halluc.   │ Citation + source attribution config         │
│ 5  │ 02 Halluc.   │ Contextual grounding check type              │
│ 6  │ 02 Halluc.   │ Hallucination despite knowledge base         │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 7  │ 03 Injection │ XML tag separation + system prompt defense   │
│ 8  │ 03 Injection │ Indirect injection via retrieved documents   │
│ 9  │ 03 Injection │ Agent security: least-privilege actions      │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 10 │ 04 PII       │ ANONYMIZE vs BLOCK for customer emails       │
│ 11 │ 04 PII       │ Custom PII detection (employee IDs)          │
│ 12 │ 04 PII       │ Network isolation for Bedrock (VPC endpoint) │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 13 │ 05 Guards    │ Production guardrail: all 5 filter types     │
│ 14 │ 05 Guards    │ Integration: non-Bedrock model + guardrails  │
│ 15 │ 05 Guards    │ Guardrail versioning: DRAFT vs VERSION       │
├────┼──────────────┼─────────────────────────────────────────────┤
│ 16 │ 06 Comply    │ Missing content audit (CloudTrail only)      │
│ 17 │ 06 Comply    │ Separation of duties via IAM                 │
│ 18 │ 06 Comply    │ Complete compliance evidence stack            │
└────┴──────────────┴─────────────────────────────────────────────┘
```

---

## Self-Assessment Scoring

```
RATE YOUR CONFIDENCE (1-5) FOR EACH AREA:

  ___ GenAI risk identification (vs traditional ML)
  ___ Hallucination types and mitigation layers
  ___ Prompt injection attack types and defenses
  ___ PII detection, anonymization, and privacy controls
  ___ Guardrails configuration (all 5 filter types)
  ___ Guardrails integration (4 integration points)
  ___ Compliance architecture (logging, audit, IAM)

INTERPRETATION:
  All 5s:     Ready for Prompt 5
  Any 4:      Review that section's practice questions
  Any 3:      Re-read the section with focus on HANDS-ON code
  Any 1-2:    Re-study the section completely

MINIMUM PASSING: All areas at 4+ before proceeding
```

---

## Key Takeaways — Responsible AI Module

```
THE 5 THINGS YOU MUST REMEMBER FOR THE EXAM:

1. LAYERED DEFENSE — No single control protects against all risks.
   Every risk needs multiple mitigation layers.

2. GUARDRAILS = PRIMARY SAFETY TOOL — 5 filter types, 4 integration 
   points. For any "how to prevent harmful output" question, 
   Guardrails is the first answer.

3. CONTEXTUAL GROUNDING = ANTI-HALLUCINATION — Not just filtering. 
   It verifies model output is GROUNDED in source documents and 
   RELEVANT to the query. Needs reference content.

4. CLOUDTRAIL ≠ INVOCATION LOGGING — CloudTrail = who/when/where 
   (metadata). Invocation logging = what was said (content). 
   Complete audit needs BOTH.

5. AUDIT MANAGER REPORTS, NOT ENFORCES — It aggregates evidence 
   from other services. It doesn't replace Guardrails, IAM, or 
   invocation logging.
```

---

## What's Next

```
COMPLETED SO FAR:
  ✓ Prompt 1: Bedrock Ecosystem (foundation)
  ✓ Prompt 2: Agentic AI Architectures (agents + tools)
  ✓ Prompt 3: RAG Engineering (retrieval + generation)
  ✓ Prompt 4: Responsible AI (safety + compliance) ← COMPLETE

NEXT:
  → Prompt 5: GenAI-Specific API Patterns
    Focus: API integration patterns, streaming, cost optimization,
    operational patterns specific to the AIP-C01 exam
```

---

*"Responsible AI isn't a feature you bolt on at the end. It's an architecture decision you make at the start. Every production GenAI system needs prevention (Guardrails), detection (monitoring), recording (logging), and reporting (Audit Manager). Miss any layer and you're exposed."* — Dr. Sage Patel

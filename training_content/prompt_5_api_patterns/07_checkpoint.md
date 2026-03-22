# Section 7 — Checkpoint & Consolidation

> **Prompt 5 Complete: GenAI-Specific API Patterns**
> You have finished all 6 content sections. This checkpoint consolidates
> everything into decision matrices, checklists, and a master question index.

---

## Cumulative Knowledge Checklist

After completing all 6 sections, confirm you can do each of these WITHOUT referring back:

### Section 1: Converse API
- [ ] Explain WHY Converse API exists (unified interface across all models)
- [ ] Build a multi-turn conversation with proper message history management
- [ ] Implement tool use with the 5-step flow (define → call → check → execute → return)
- [ ] Handle multimodal inputs (image + text, document + text)
- [ ] Know all 5 stopReason values and when each occurs

### Section 2: ConverseStream
- [ ] Explain the difference between TTFB and total generation time
- [ ] Name all 6 event types in the correct order
- [ ] Implement a production streaming handler for text and tool use
- [ ] Choose between SSE, WebSocket, and Lambda streaming for client delivery
- [ ] Handle streaming tool use (accumulate JSON deltas before parsing)

### Section 3: Error Handling
- [ ] Classify errors as retryable vs non-retryable without looking at a table
- [ ] Implement exponential backoff with jitter (know the formula)
- [ ] Build a circuit breaker with CLOSED/OPEN/HALF_OPEN states
- [ ] Design a model fallback chain (e.g., Sonnet → Haiku → Titan)
- [ ] Check stopReason for guardrail_intervened and max_tokens

### Section 4: Model Cascading
- [ ] Describe all 4 routing patterns (cost cascade, complexity, capability, intelligent)
- [ ] Implement a complexity-based router with classification heuristics
- [ ] Explain cross-region inference profiles and the `us.` prefix convention
- [ ] Calculate when prompt caching breaks even (~2-3 requests)
- [ ] Know that Bedrock intelligent prompt routing selects models automatically

### Section 5: Inference Parameters
- [ ] Explain temperature, topP, topK, maxTokens, and stopSequences
- [ ] Recall parameter presets for factual, creative, code, and classification
- [ ] Know that maxTokens controls OUTPUT only (not input)
- [ ] Explain why adjusting temperature AND topP together is risky
- [ ] Map use cases to parameter settings without a cheat sheet

### Section 6: Production Patterns
- [ ] Implement context window management (sliding window + summarization)
- [ ] Set up batch inference with CreateModelInvocationJob (S3 input → S3 output)
- [ ] Design an API Gateway + Lambda + Bedrock architecture
- [ ] Track costs via invocation logging, CloudWatch metrics, and AWS Budgets
- [ ] Build a production API wrapper with retry, streaming, and error handling

---

## Master Decision Matrices

### Which API to Use

```
┌─────────────────────────────────┬────────────────────────────────────┐
│ SITUATION                       │ USE THIS                           │
├─────────────────────────────────┼────────────────────────────────────┤
│ Any new application             │ Converse API (always default)      │
│ Real-time chat UI               │ ConverseStream                     │
│ Tool use / function calling     │ Converse (with toolConfig)         │
│ Multi-modal (image + text)      │ Converse (content blocks)          │
│ Bulk offline processing         │ CreateModelInvocationJob (batch)   │
│ Legacy app with InvokeModel     │ Keep InvokeModel (if it works)     │
│ Expose to end users (no creds) │ API Gateway + Lambda + Converse    │
└─────────────────────────────────┴────────────────────────────────────┘
```

### Streaming vs Synchronous

```
┌─────────────────────────────────┬────────────────────────────────────┐
│ SITUATION                       │ CHOICE                             │
├─────────────────────────────────┼────────────────────────────────────┤
│ User watching the screen        │ ConverseStream (low TTFB)          │
│ Backend processing (no UI)      │ Converse (simpler code)            │
│ Tool use conversations          │ Converse (Stream adds complexity)  │
│ Batch/offline workloads         │ CreateModelInvocationJob           │
│ Long responses (>1000 tokens)   │ ConverseStream                     │
│ Quick classification (<50 tok)  │ Converse (streaming overhead > gain)│
└─────────────────────────────────┴────────────────────────────────────┘
```

### Error Handling Decision

```
┌─────────────────────────────────┬────────────────────────────────────┐
│ ERROR / SITUATION               │ ACTION                             │
├─────────────────────────────────┼────────────────────────────────────┤
│ ThrottlingException (429)       │ Retry with backoff + jitter        │
│ ModelTimeoutException (408)     │ Retry with backoff + jitter        │
│ InternalServerException (500)   │ Retry with backoff + jitter        │
│ ValidationException (400)       │ DO NOT retry. Fix input.           │
│ AccessDeniedException (403)     │ DO NOT retry. Fix permissions.     │
│ Persistent throttling           │ Cascade to another model           │
│ All models failing              │ Circuit breaker → graceful degrade │
│ stopReason: guardrail_intervened│ Don't retry. Content was blocked.  │
│ stopReason: max_tokens          │ Increase maxTokens or truncate.    │
└─────────────────────────────────┴────────────────────────────────────┘
```

### Model Selection & Routing

```
┌─────────────────────────────────┬────────────────────────────────────┐
│ REQUEST TYPE                    │ ROUTE TO                           │
├─────────────────────────────────┼────────────────────────────────────┤
│ Simple FAQ / classification     │ Haiku or Titan Lite (cheapest)     │
│ Standard chat / summarization   │ Sonnet (balanced)                  │
│ Complex reasoning / analysis    │ Opus or Claude 3.5 Sonnet (best)  │
│ Image understanding             │ Claude models (vision capable)     │
│ Code generation                 │ Claude 3.5 Sonnet                  │
│ Unknown complexity              │ Intelligent prompt routing         │
│ Repeated system prompt          │ Any model + prompt caching         │
│ Multi-region availability       │ Cross-region inference profile     │
└─────────────────────────────────┴────────────────────────────────────┘
```

### Inference Parameters Quick Reference

```
┌─────────────────────────────────┬──────────┬───────┬──────────┐
│ USE CASE                        │ TEMP     │ TOP_P │ MAX_TOK  │
├─────────────────────────────────┼──────────┼───────┼──────────┤
│ Factual Q&A                     │ 0.0      │ 1.0   │ 500      │
│ Document summarization          │ 0.2      │ 0.9   │ 1000     │
│ General chat                    │ 0.3-0.5  │ 0.9   │ 1024     │
│ Creative writing                │ 0.8-1.0  │ 0.95  │ 2048+    │
│ Code generation                 │ 0.1      │ 0.95  │ 2048     │
│ Classification/labeling         │ 0.0      │ 1.0   │ 50       │
│ Brainstorming                   │ 0.9      │ 0.95  │ 2048     │
└─────────────────────────────────┴──────────┴───────┴──────────┘
```

### Production Pattern Selection

```
┌─────────────────────────────────┬────────────────────────────────────┐
│ REQUIREMENT                     │ PATTERN                            │
├─────────────────────────────────┼────────────────────────────────────┤
│ Long conversations (100+ turns) │ Context window mgmt (sliding win)  │
│ 1M+ documents to process        │ Batch inference (invocation job)   │
│ Mobile/web users need API       │ API Gateway + Lambda + Bedrock     │
│ Track costs per application     │ Invocation logging + CloudWatch    │
│ Budget control                  │ AWS Budgets + Gateway throttling   │
│ Repeated system prompts         │ Prompt caching (cache_control)     │
│ Global availability             │ Cross-region inference profiles    │
│ Consistent low latency          │ Provisioned throughput             │
└─────────────────────────────────┴────────────────────────────────────┘
```

---

## Practice Question Index

All 18 practice questions across Prompt 5:

```
┌─────┬────────────────────────────┬─────────────────────────┬──────────┐
│  #  │ FILE                       │ TOPIC                   │ ANSWER   │
├─────┼────────────────────────────┼─────────────────────────┼──────────┤
│  1  │ 01_converse_api.md         │ Converse vs InvokeModel │    B     │
│  2  │ 01_converse_api.md         │ Tool use flow           │    C     │
│  3  │ 01_converse_api.md         │ Multi-turn history      │    B     │
│  4  │ 02_conversestream.md       │ Stream event types      │    B     │
│  5  │ 02_conversestream.md       │ Streaming tool JSON     │    C     │
│  6  │ 02_conversestream.md       │ Stream vs sync choice   │    A     │
│  7  │ 03_error_handling.md       │ Retry classification    │    B     │
│  8  │ 03_error_handling.md       │ Backoff with jitter     │    D     │
│  9  │ 03_error_handling.md       │ Guardrail stopReason    │    C     │
│ 10  │ 04_model_cascading.md      │ Cost-optimized routing  │    C     │
│ 11  │ 04_model_cascading.md      │ Cross-region inference  │    B     │
│ 12  │ 04_model_cascading.md      │ Prompt caching          │    C     │
│ 13  │ 05_inference_parameters.md │ Temperature for factual │    A     │
│ 14  │ 05_inference_parameters.md │ maxTokens misconception │    C     │
│ 15  │ 05_inference_parameters.md │ Parameter interaction   │    B     │
│ 16  │ 06_production_patterns.md  │ Context window overflow │    B     │
│ 17  │ 06_production_patterns.md  │ Batch inference         │    B     │
│ 18  │ 06_production_patterns.md  │ Secure API exposure     │    B     │
└─────┴────────────────────────────┴─────────────────────────┴──────────┘
```

---

## Self-Assessment Scoring

```
Count how many checklist items you can answer confidently (no peeking):

  30/30 — EXAM READY for API Patterns. Move on.
  24-29 — Strong. Review the 1-2 sections where you missed items.
  18-23 — Moderate. Re-read the sections with gaps. Focus on code.
  <18   — Re-study. Start from Section 1 and work through hands-on.
```

---

## All 5 Prompts Complete — Training System Summary

```
CONGRATULATIONS: You have completed all 5 training content modules.

  ┌──────┬───────────────────────────┬───────┬────────────┐
  │ PROM │ TOPIC                     │ FILES │ QUESTIONS  │
  ├──────┼───────────────────────────┼───────┼────────────┤
  │  1   │ Bedrock Ecosystem         │   8   │    18      │
  │  2   │ Agentic AI Architectures  │   8   │    18      │
  │  3   │ RAG Engineering           │   8   │    18      │
  │  4   │ Responsible AI            │   8   │    18      │
  │  5   │ API Patterns              │   8   │    18      │
  ├──────┼───────────────────────────┼───────┼────────────┤
  │ TOTAL│                           │  40   │    90      │
  └──────┴───────────────────────────┴───────┴────────────┘

  Training content: 40 files
  Practice questions: 90 exam-style questions
  Skill modules used: 13 (v2.0.0)
  Framework: TEACH (Think → Explain → Analogize → Catch → Hold)

  NEXT STEPS:
    1. Review all 5 checkpoint files (07_checkpoint.md in each prompt folder)
    2. Take all 90 practice questions as timed practice (90 seconds each)
    3. Focus extra study on questions you got wrong
    4. Cross-reference with AWS exam guide for any remaining gaps
    5. Take the AIP-C01 exam with confidence
```

---

*"Knowledge is not about memorizing every API parameter. It's about building mental models so strong that you can derive the answer from first principles. If you understand WHY the Converse API exists, you'll never confuse it with InvokeModel on exam day."* — Dr. Sage Patel

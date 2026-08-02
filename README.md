## Production Claude SaaS: Patterns from Shipping ScripturePath.ai

A writeup of the architecture patterns I use for Claude-powered SaaS products where output reliability is not optional.

Reference product: [ScripturePath.ai](https://scripturepath.ai) — live Claude-powered scripture study generator. Shipped end-to-end (Vercel + Supabase + Next.js + Claude API + Resend).

This repo contains **no client code**. It is a pattern reference for the recurring failure modes I've seen in Claude SaaS builds and how I engineer around them.

---

### The core problem

Most Claude products look fine in a demo and break in production. The break usually isn't the model — it's the surrounding system:

- No verification step between model output and user delivery
- Prompt-injectable guardrails ("ignore previous instructions...")
- Single-shot generations for content that needs multi-step reasoning
- No confidence scoring, so bad output ships silently
- Hallucinated sources that look real

The patterns below are what I use to keep production Claude products honest.

---

### Pattern 1: Multi-phase pipeline with per-section validation

Single-call generation is where most Claude SaaS breaks. Any output over ~500 tokens needs to be broken into phases with a validation step between each.

```
[User input]
    ↓
[Phase 1: Structure/outline generation]
    ↓
[Validator: schema check, sanity check, forbidden-content check]
    ↓ (pass)                                  ↓ (fail)
[Phase 2: Section-by-section fill]      [Retry with error context or flag for review]
    ↓
[Per-section validation loop]
    ↓
[Phase 3: Final assembly + guardrail sweep]
    ↓
[Delivery]
```

Each phase gets its own prompt, its own model temperature, and its own validator. Failures at any phase either retry with error context or get flagged for human review before delivery.

**Why it works:** small failures caught early cost pennies. Silent failures caught by users cost trust.

---

### Pattern 2: Verified-source retrieval (not model-generated facts)

For any factual content that MUST be accurate (scripture text, legal clauses, financial figures, medical protocols), never let the model generate the source content. Always retrieve verbatim from a verified source.

```
[User asks for study on Romans 8]
    ↓
[Retrieve KJV Romans 8 from verified text database]  ← model NEVER writes this
    ↓
[Pass verified text into prompt as reference block]
    ↓
[Model generates COMMENTARY only, with the verified text pinned]
    ↓
[Validator: check that quotes in output actually match the retrieved text]
```

The model's job is interpretation. The source is authoritative and comes from outside the model.

---

### Pattern 3: Non-overridable guardrails

Prompt-based guardrails ("You are a helpful assistant. Do not do X.") are trivially bypassed. Real guardrails live outside the prompt:

- **Input filtering:** reject or sanitize user input BEFORE it reaches the model. If user input contains injection-like patterns ("ignore previous instructions," system-role redefinitions, base64-encoded jailbreak payloads), it never gets embedded in the prompt raw.
- **Output filtering:** scan model output for forbidden content, PII leakage, or off-topic drift AFTER generation. Block before delivery.
- **Structural constraints:** use structured output (JSON schema, function calls) so the model can't produce free-form content that goes to the user unfiltered.
- **Separate system context:** never mix untrusted user text and trusted system instructions in the same prompt slot. Use role separation properly.

The guardrail lives in your code, not in a paragraph you asked the model to obey.

---

### Pattern 4: Per-section confidence gates

For long-form generation, don't ship any section that scores below a confidence threshold. Confidence can be:

- Self-reported by the model (score 1-10 as part of structured output)
- Derived from validator agreement (multiple validators independently check the same output)
- Derived from consistency with earlier sections
- Derived from retrieved-source overlap (does the output actually cite the retrieved content?)

Sections below threshold get regenerated with error context, or flagged for human review. Nothing marginal ships silently.

---

### Pattern 5: Human-in-the-loop review as a first-class step

For any Claude product where a wrong answer damages user trust more than a slow answer does (legal, medical, financial, doctrinal, high-value operational), build the human review step INTO the pipeline, not as an afterthought.

- Every generation has a `status` field: `pending_review`, `approved`, `rejected`
- Reviewer UI is a proper part of the product, not a Slack workflow
- Users see review status transparently
- Rejected content gets logged for prompt/pipeline improvement

Skipping this step to "move faster" is where most Claude SaaS products lose their most valuable users first.

---

### Stack this all runs on (reference implementation)

- **Frontend:** Next.js 15+ (App Router), React 19, TypeScript, Tailwind v4
- **Auth + DB:** Supabase (Postgres with RLS, Edge Functions for the pipeline orchestration)
- **LLM:** Anthropic Claude API (Opus for reasoning, Sonnet for high-volume section fills)
- **Email:** Resend (transactional email for review notifications)
- **Hosting:** Vercel (frontend + API routes), Supabase (backend)

---

### About this writeup

I'm Hassan Nawaz, a senior AI-native full-stack engineer. I shipped ScripturePath.ai as a live Claude-powered SaaS in 2026 and use these patterns across other client builds under NDA.

Contact: [stellaflo.com](https://stellaflo.com) · [linkedin.com/in/ehassannawaz](https://www.linkedin.com/in/ehassannawaz)

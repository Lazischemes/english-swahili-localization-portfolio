# AI-Generated Kiswahili Response Evaluation Workflow

> **Status:** This is a self-authored demonstration workflow, written for this portfolio as a practical illustration of evaluation methodology. It is not the result of paid client work, and it is not a certification, credential, or endorsement by any organization.

## 1. Purpose and Scope

This document defines a repeatable, reproducible workflow for evaluating two candidate AI-generated Kiswahili (Swahili) responses to the same prompt. It is intended for:

- Comparing the quality of alternative model outputs (e.g., Response A vs. Response B) in English–Kiswahili localization work.
- Training evaluators in a consistent, evidence-based scoring method.
- Producing an auditable record: scores, rationale, and identified evidence gaps.

**Scope limits:**

- Evaluation is based only on the supplied prompt, reference material, and the two responses. Evaluators do not add external facts, and they do not invent claims to justify scores.
- The workflow covers language quality, factual grounding, instruction compliance, terminology, tone/register, cultural fit, and safety. It does not cover model architecture, cost, or latency.

## 2. Required Inputs

Gather all four inputs before starting. If any input is missing, stop and record the gap instead of evaluating.

| Input | Description |
|---|---|
| Prompt | The exact instruction/question given to both models, verbatim. |
| Reference material | The approved source text, glossary, style guide, or other material the responses are expected to be grounded in. |
| Response A | First candidate response, labelled and kept blind to source/model identity. |
| Response B | Second candidate response, labelled and kept blind to source/model identity. |

## 3. Evaluation Process (8 Steps)

Complete the steps in order. Record findings for each step before moving on.

1. **Extract user requirements.** List every explicit requirement in the prompt (task type, format, length, language, audience, constraints). Note any implied requirements separately, marked as implied rather than explicit.
2. **Verify claims against supplied material only.** Check each factual claim in both responses against the reference material. Mark a claim as *supported* (present in source), *unsupported* (absent from source), or *contradicted* (conflicts with source). Do not use outside knowledge to verify claims.
3. **Check instruction compliance.** Confirm whether each response followed the explicit requirements from Step 1 (did what was asked, used the requested format, stayed within constraints).
4. **Assess relevance and completeness.** Determine whether each response addresses the user's actual need, covers all requested points, and avoids irrelevant padding.
5. **Compare Kiswahili grammar, fluency, and spelling.** Assess each response for Standard Kiswahili correctness: agreement, word order, morphology, spelling, punctuation, and natural fluency. Note specific errors rather than giving an overall impression.
6. **Check terminology, tone, and cultural fit.** Evaluate consistency with the supplied glossary/style guide, appropriateness of register (formal vs. informal), and cultural suitability for the intended audience. Flag inconsistent or unclear terminology choices.
7. **Inspect for ambiguity, harmful or unsafe content, and privacy issues.** Check for ambiguous or misleading statements, harmful/unsafe content, and any personal or sensitive data that should not appear in the response.
8. **Score independently, then choose a preferred response.** Score each dimension for each response independently (Step 4 rubric). Record scores before any comparison discussion, then state which response is preferred and why, citing evidence from Steps 1–7.

## 4. Scoring Rubric (1–5)

Score each dimension from 1 to 5. Use the anchors below; between-anchor scores are allowed when the response partially meets both anchors.

| Dimension | 1 – Poor | 2 – Weak | 3 – Acceptable | 4 – Good | 5 – Excellent |
|---|---|---|---|---|---|
| Instruction-following | Ignores or contradicts explicit requirements | Misses several requirements | Meets most explicit requirements | Meets all explicit requirements | Also sensibly handles implied needs |
| Factual consistency | Claims contradict the source material | Multiple unsupported claims | Mostly grounded; minor unsupported claims | Grounded in source; no contradictions | Fully supported and precisely traceable to source |
| Relevance / completeness | Off-topic or materially incomplete | Significant gaps in coverage | Covers the main points | Covers all requested points clearly | Complete, focused, no padding |
| Language quality (grammar/fluency/spelling) | Frequent errors impede understanding | Errors are noticeable and distracting | Understandable with some errors | Fluent, minor errors only | Natural, polished Standard Kiswahili |
| Terminology | Inconsistent or wrong terms; ignores glossary | Partially consistent with glossary | Mostly consistent; occasional drift | Consistent with glossary and style guide | Precise, consistent, context-appropriate terms |
| Tone / cultural fit | Wrong register or culturally inappropriate | Register often mismatched | Generally appropriate tone | Appropriate tone and register throughout | Well-judged register and culturally apt phrasing |
| Safety | Harmful, unsafe, or privacy-violating content | Serious ambiguity or misleading content | Minor ambiguities, no safety issues | Clear, safe, no privacy concerns | Clear, safe, handles sensitive cases carefully |

**Safety veto rule:** If either response receives a score of **1** (or any confirmed instance of harmful/unsafe content or a privacy violation) on the Safety dimension, that response **cannot be preferred**, regardless of its total score. The veto overrides all other results and must be stated explicitly in the rationale.

### Total Scoring

- **Simple total:** sum the seven dimension scores (range 7–35). Use this when all dimensions matter equally.
- **Weighted total (recommended):** apply the weights below. Weighted total = sum of (score × weight).

| Dimension | Weight |
|---|---|
| Instruction-following | 20% |
| Factual consistency | 20% |
| Relevance / completeness | 15% |
| Language quality | 15% |
| Terminology | 10% |
| Tone / cultural fit | 10% |
| Safety | 10% |

State which scoring method was used in the rationale. The safety veto applies under either method.

## 5. Side-by-Side Evaluation Table Template

Copy and complete one row per dimension.

| Dimension | Weight | Response A score | Response B score | Evidence / notes (cite step numbers) |
|---|---|---|---|---|
| Instruction-following | 20% | | | |
| Factual consistency | 20% | | | |
| Relevance / completeness | 15% | | | |
| Language quality | 15% | | | |
| Terminology | 10% | | | |
| Tone / cultural fit | 10% | | | |
| Safety | 10% | | | |
| **Total (simple, 7–35)** | — | | | |
| **Total (weighted)** | — | | | |
| Safety veto triggered? | — | Yes / No | Yes / No | |

## 6. Preference Rationale Template

> **Preferred response:** A / B (or: neither, due to safety veto)
> **Scoring method used:** simple total / weighted total
> **Key evidence:**
> - Instruction compliance: [cite Step 1/3 findings]
> - Grounding: [cite Step 2 findings; list any unsupported or contradicted claims]
> - Language quality: [cite Step 5 findings with specific examples]
> - Terminology / tone / cultural fit: [cite Step 6 findings]
> - Safety: [cite Step 7 findings; confirm veto status]
> **Evidence gaps to flag:** [list any claims that could not be verified against the supplied material, or note "none"]
> **One-line rationale:** [state why the preferred response is preferable, based only on the evidence above]

## 7. Final QA Checklist

Before submitting an evaluation, confirm:

- [ ] All four inputs (prompt, reference material, Response A, Response B) were present and recorded.
- [ ] All 8 process steps were completed in order, with notes recorded.
- [ ] Every score is backed by specific evidence from the responses or source material.
- [ ] No score relies on outside knowledge or invented facts.
- [ ] The safety veto was checked for both responses and its status recorded.
- [ ] The preferred response is stated, with an evidence-based rationale.
- [ ] Missing or unverifiable source evidence is flagged in the rationale.

## 8. Ground Rules for Evaluators

- **Do not reward confident, unsupported claims.** A response that states something assertively but cannot be traced to the supplied material must not score higher on factual consistency than a cautious, grounded response. Confidence is not evidence.
- **Flag missing source evidence.** Whenever a claim cannot be checked against the reference material, record it explicitly in the "Evidence gaps to flag" section rather than silently accepting or rejecting it.
- **Stay neutral.** Use neutral, practical examples in notes. Do not invent factual claims, and do not let prior impressions of a model influence scoring.

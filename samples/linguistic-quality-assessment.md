# Linguistic Quality Assessment — Kiswahili Translation Evaluation

**Part of the [English–Kiswahili Localization Portfolio](../README.md).**
Companion files: [`samples/translation-evaluation.md`](translation-evaluation.md) · [`samples/proofreading-and-editing.md`](proofreading-and-editing.md) · [`workflow/ai-response-evaluation.md`](../workflow/ai-response-evaluation.md).

> **Provenance notice.** Every source text, candidate translation and revised version in this file is **self-authored demonstration material** written by the portfolio owner to demonstrate an assessment method. This file is **not** paid client work, **not** a professional certification, and **not** a claim of employment or engagement with any company, clinic, bank or government agency. All names, places, dates, order numbers and scenarios are fictional.

> **Safety notice.** No evaluation here gives medical, legal or financial advice. Health-adjacent examples stay at the level of general information, and no example invents a financial guarantee, a compensation figure or a promised outcome.

---

## 1. Purpose and scope

This file defines a **reproducible rubric** for judging the quality of a Kiswahili translation, and applies it twice in full. It answers three questions:

1. **What** is being measured — six named dimensions.
2. **How** each dimension is scored — a 1–5 scale with written anchors.
3. **What the score means** — an overall calculation with explicit pass/revise guidance.

The rubric is written against **Standard Kiswahili (Kiswahili Sanifu)**, the reference variety used in Tanzanian and Kenyan schools, public notices and formal writing. Regional press usage is treated as *variance*, not as error, unless the brief specifies a different variety.

---

## 2. The six assessment dimensions

| Code | Dimension | What it measures | Typical failure |
|---|---|---|---|
| **ACC** | Accuracy | Whether every proposition in the source is rendered without addition, omission or distortion | A negation dropped; an obligation softened into a suggestion |
| **FLU** | Fluency | Whether the Kiswahili reads as Kiswahili rather than as translated English | English word order, over-long noun phrases, calques |
| **TER** | Terminology | Whether domain terms match established Kiswahili usage | Transliterations (`riposhi`), coinages (`kizima cha moto`), a term from the wrong domain |
| **TON** | Tone / register | Whether formality, politeness and emotional colour match the brief | Informal address in a formal notice; a blunt imperative where empathy is required |
| **CUL** | Cultural appropriateness | Whether idioms, address forms, time-reckoning and references work for the intended audience | Literal idiom translation; unsuitable honorifics; unexplained foreign references |
| **CMP** | Completeness | Whether all source elements — including disclaimers, conditions and enumerations — are present | A condition clause or safety disclaimer left out |

Two further checks are recorded **outside** the score, as veto conditions (see §7.3): **safety** and **fidelity to supplied references**.

---

## 3. The 1–5 scoring scale

### 3.1 Generic anchors

| Score | Label | Meaning | Consequence |
|---|---|---|---|
| **1** | Unacceptable | The dimension fails outright; a reader is misled or the text is unusable | Automatic revision |
| **2** | Poor | Frequent defects; the message is only partly recoverable | Revision required |
| **3** | Acceptable with revision | The message is understandable, but defects are visible to a native reader | Minor revision |
| **4** | Good | Minor defects only; no reader would be misled | Polish |
| **5** | Publication ready | No defect found in this dimension | Accept |

### 3.2 Dimension-specific anchors

| Dim. | 1 | 3 | 5 |
|---|---|---|---|
| **ACC** | Core meaning reversed or a key condition lost | Main message intact but one secondary proposition drifts | Every proposition, condition and quantity carried over exactly |
| **FLU** | Text reads as word-for-word English; ungrammatical sequences | Understandable but marked by calques or heavy noun phrases | Idiomatic Kiswahili syntax and rhythm throughout |
| **TER** | Terms invented or drawn from the wrong domain; a specialist reader cannot follow | Mixed: some established terms, some avoidable coinages | Consistent use of established domain terms and abbreviations |
| **TON** | Register contradicts the brief, for example joking in a safety notice | Correct register overall, inconsistent in places | Register held consistently, including salutation, imperatives and sign-off |
| **CUL** | Idiom or reference misleads or offends | Mostly natural; one untranslated culture-bound item | All culture-bound items adapted; address forms and time-reckoning conventional |
| **CMP** | A whole instruction, condition or disclaimer missing | One minor element omitted or merged | Nothing omitted; enumerations, conditions and disclaimers all present |

---

## 4. Scoring procedure

Follow these eight steps in order. The method is designed so that two assessors working independently reach the same scores.

1. **Establish the brief.** Write one line: audience, channel, purpose, register, and any hard constraint (for example *no clinical advice*, *no financial guarantee*).
2. **Read the source once** for purpose only; do not annotate.
3. **Read the target twice.** First pass for meaning, second pass for form.
4. **Segment the target** into units (sentence, or list item) and number them.
5. **Log every deviation** with: unit number, the quoted Kiswahili, the source segment, the deviation type (accuracy, grammar/agreement, spelling, terminology, register, culture, omission, addition) and the severity (blocking / major / minor).
6. **Score each dimension** from the log, using the anchors in §3.2. A dimension with no logged deviation and no impressionistic doubt scores 5.
7. **Compute the total and the percentage** (§6).
8. **Apply the veto rules, then state the verdict** and the revision instructions (§7).

---

## 5. Evidence rules

- **Every score needs a quotation.** A score of 3 or lower must cite the exact Kiswahili that caused it. A score of 5 must record that the dimension was checked against the source with no deviation found.
- **Score the text as written,** not as the translator may have intended. If a sentence is ambiguous, score the reading a typical audience would take, and record the ambiguity.
- **Distinguish error from variance.** A legitimate regional or organisational variant is noted, not penalised, unless the brief fixes the variety.
- **Do not average away a blocking error.** A single reversed negation or dropped condition caps accuracy at 2, whatever the rest of the text does.
- **Record what was not checked.** If a reference document was not supplied, say so, and do not score fidelity to references.

---

## 6. Overall score calculation

### 6.1 Unweighted score

```
Total      = ACC + FLU + TER + TON + CUL + CMP        (maximum 30)
Percentage = (Total / 30) × 100
Mean       = Total / 6                                 (reported to one decimal)
```

### 6.2 Weighted score (optional)

Where the brief makes accuracy or completeness decisive, apply weights:

| Dimension | Weight |
|---|---|
| Accuracy (ACC) | 1.5 |
| Completeness (CMP) | 1.25 |
| Fluency (FLU) | 1.0 |
| Terminology (TER) | 1.0 |
| Tone / register (TON) | 1.0 |
| Cultural appropriateness (CUL) | 1.0 |
| **Sum of weights** | **6.75** |

```
Weighted score = Σ (weight × score) / 6.75     → reported on the same 1–5 scale
```

### 6.3 Worked arithmetic

Suppose the six scores are ACC 4, FLU 3, TER 3, TON 4, CUL 4, CMP 5.

- Total = 4 + 3 + 3 + 4 + 4 + 5 = **23 / 30**
- Percentage = 23 / 30 × 100 = **76.7 %**
- Mean = 23 / 6 = **3.8**
- Weighted = (1.5×4 + 1.25×5 + 1.0×3 + 1.0×3 + 1.0×4 + 1.0×4) / 6.75 = (6 + 6.25 + 3 + 3 + 4 + 4) / 6.75 = 26.25 / 6.75 = **3.9**
- Verdict from §7.1: 23 / 30 falls in the *Revise* band, so the text is returned for revision; because FLU and TER are both 3, the revision is re-checked dimension by dimension.

---

## 7. Pass / revise guidance

### 7.1 Verdict bands

| Total | Percentage | Verdict | What it means in practice |
|---|---|---|---|
| **27–30** | 90–100 % | **Accept** | Publish as written; optional polish only |
| **24–26** | 80–89 % | **Minor revision** | Fix the logged items, then re-score only the affected dimensions |
| **18–23** | 60–79 % | **Revise** | Re-draft the affected sentences; a second assessor checks the revision |
| **≤ 17** | ≤ 56 % | **Reject / re-translate** | Return to source analysis (§4 step 1); do not patch sentence by sentence |

### 7.2 Re-review rules

- After a **minor revision**, re-score only the dimensions that were below 5. The text may be accepted if the new total reaches the *Accept* band.
- After a **revise** verdict, re-score **all six** dimensions, because a change in one dimension often moves another; terminology changes frequently affect fluency.
- If any dimension was scored **2 or lower**, the revision must be checked by a second assessor before acceptance.

### 7.3 Veto rules (these override the total)

| Condition | Effect |
|---|---|
| Any dimension scored **1** | Verdict cannot be *Accept*; maximum *Revise* |
| **ACC ≤ 2** | Cannot pass, whatever the total |
| **CMP ≤ 2** | Cannot pass, whatever the total |
| Text contains **clinical advice, a diagnosis, a dosage or a treatment instruction** where the brief is non-clinical | **Reject** — safety veto |
| Text contains an **invented financial guarantee**, compensation figure, refund promise or recovery claim | **Reject** — safety veto |
| Text contains a **fabricated credential, employer, client name or personal contact detail** | **Reject** — integrity veto |
| A **condition, deadline or disclaimer** from the source is missing | **CMP ≤ 2**, and the verdict cannot exceed *Revise* |

---

## 8. Worked evaluation A — customer-support message (delayed delivery)

### 8.1 The brief

> Audience: an adult customer who ordered an item online. Channel: in-app message or email. Purpose: explain a delivery delay, give an interim instruction, and set honest expectations. Register: warm but professional. Hard constraint: **no promise of compensation, no invented deadline.**

### 8.2 English source

> Hello,
> Thank you for your order. We are sorry that your parcel has not arrived as planned. The courier company has told us that the delivery vehicle broke down on the way to your area. A new delivery has been arranged for tomorrow afternoon. Please keep your phone reachable at that time. If the parcel does not arrive, reply to this message and we will check the tracking record and tell you what we find. We cannot promise a compensation amount, but we will keep you informed.

### 8.3 Kiswahili candidate under assessment

> Halo,
> Asante kwa agizo lako. Tunasikitisha kwa sababu kifurushi chako hakijafika kama ilivyopangwa. Kampuni ya usafirishaji ametuambiya kuwa gari la usafirishaji liliharibika njiaani kwenda eneo lako. Tumeandaa upitishaji mpya kwa alasiri kesho. Tafadhali weka simu yako iwe wazi wakati huo. Kama kifurushi hakifika, jibu ujumbe huu na tuangalie rekodi ya ufuatiliaji na kukuambia tutakachotafuta. Hatuwezi ahadi ya kimpunzo fulani, lakini tutakujaarifu.

### 8.4 Deviation log

| # | Unit | Quoted Kiswahili | Deviation | Type | Severity |
|---|---|---|---|---|---|
| A1 | 2 | `Tunasikitisha kwa sababu…` | The active form means *we sadden*; the apology requires the passive `tunasikitishwa` | Accuracy / derivation | Major |
| A2 | 2 | `kama ilivyopangwa` | The relative concord does not agree with class 7 `kifurushi`; the required form is `kama kilivyopangwa` | Grammar | Major |
| A3 | 3 | `ametuambiya` | Spelling; the correct form is `ametuambia` | Spelling | Minor |
| A4 | 3 | `njiaani` | Spelling; the correct form is `njiani` | Spelling | Minor |
| A5 | 4 | `upitishaji mpya` | *Upitishaji* means transmission or passing; delivery is `uleaji`, `usafirishaji` or `kufikishwa` | Terminology | Major |
| A6 | 5 | `weka simu yako iwe wazi` | A literal calque of *keep your phone reachable*; idiomatic Kiswahili is `kuwa karibu na simu yako` or `kuwa tayari kukubali simu` | Fluency / culture | Major |
| A7 | 7 | `Hatuwezi ahadi ya kimpunzo fulani` | The verb is missing, and `kimpunzo` is not a Kiswahili word; the required term is `fidia` | Grammar / terminology | Blocking |
| A8 | 7 | `tutakujaarifu` | Spacing and verb form; the natural rendering is `tutakuendelea kukujaarifu` | Spelling | Minor |
| A9 | 1 | `Halo,` | An informal greeting in a written service message; `Habari za leo` or `Ndugu mteja` fits the brief | Tone | Minor |

### 8.5 Scores with justification

| Dim. | Score | Evidence-based justification |
|---|---|---|
| **ACC** | **2** | A7 leaves the disclaimer sentence ungrammatical, so the source's most important safety statement — *we cannot promise a compensation amount* — is not delivered. A1 turns the apology into *we cause sorrow*, which changes the speaker's stance. Two propositions are therefore not conveyed, which caps accuracy at 2 under §5. |
| **FLU** | **3** | The skeleton is natural (`Asante kwa agizo lako`, `Tafadhali`, `Kama … hakifika, jibu ujumbe huu`), but A6 is a transparent calque and A8 breaks the verb form, so a native reader would mark the text as translated. |
| **TER** | **2** | `upitishaji` for *delivery* (A5) and `kimpunzo` for *compensation* (A7) are both outside established Kiswahili. `rekodi ya ufuatiliaji` for *tracking record* is acceptable, but `kumbukumbu ya ufuatiliaji` is the more standard collocation. Two domain terms fail. |
| **TON** | **3** | The imperative chain is polite because of `Tafadhali`, and the closing reassurance is present. But the greeting `Halo` (A9) is too informal for a written service message, and the broken disclaimer (A7) removes the accountability the brief requires. |
| **CUL** | **3** | `Kampuni ya usafirishaji`, `eneo lako` and `alasiri` are natural. `weka simu yako iwe wazi` (A6) is not an idiomatic way to ask someone to keep a phone reachable, and the greeting is a register mismatch rather than a cultural one. |
| **CMP** | **4** | All eight source elements appear in order, including the interim instruction and the reassurance. The deduction is for A7, where the disclaimer is present in form but not in meaning, so a reader cannot recover the refusal to promise. |
| **Total** | **17 / 30** | 56.7 % · mean 2.8 · weighted (1.5×2 + 1.25×4 + 2 + 2 + 3 + 3) / 6.75 = 17.5 / 6.75 = **2.6** |

### 8.6 Verdict

**Reject / re-translate.** The total of 17 / 30 sits in the lowest band, and the veto rule *ACC ≤ 2* applies independently. The text must be re-drafted, not patched.

### 8.7 Revision instructions

1. Rewrite the apology with the passive derivation and the standard collocation: `Tunasikitishwa sana kwa usumbufu uliosababishwa`.
2. Correct the relative concord: `kama kilivyopangwa`.
3. Replace `upitishaji` with `uleaji` or `kufikishwa`, and `kimpunzo` with `fidia`.
4. Restore the disclaimer with an explicit verb: `Hatuwezi kutoa ahadi ya kiasi cha fidia`.
5. Replace the calque with `kuwa karibu na simu yako wakati huo`.
6. Change the greeting to `Habari za leo,` and add a formal sign-off.
7. Fix the three spelling items (`ametuambia`, `njiani`, `tutakuendelea kukujaarifu`).

### 8.8 Revised Kiswahili

> Habari za leo,
> Asante kwa agizo lako. Tunasikitishwa sana kwa usumbufu uliosababishwa na kuchelewa huku. Kampuni ya usafirishaji imetuambia kuwa gari la usafirishaji liliharibika njiani kwenda eneo lako. Tumeandaa uleaji mpya kwa alasiri kesho. Tafadhali kuwa karibu na simu yako wakati huo. Kama kifurushi hakifika, jibu ujumbe huu; tutakagua kumbukumbu ya ufuatiliaji na kukuambia tutakachotafuta. Hatuwezi kutoa ahadi ya kiasi cha fidia, lakini tutakuendelea kukujaarifu hatua kwa hatua.
> Tunakutakia siku njema.
> Idara ya Huduma kwa Wateja

### 8.9 Re-score after revision

| Dim. | Before | After | Reason for the change |
|---|---|---|---|
| ACC | 2 | 5 | The disclaimer is restored with an explicit verb, and the apology derivation is corrected |
| FLU | 3 | 5 | The calque is replaced and the verb forms and connectives are corrected |
| TER | 2 | 5 | `uleaji`, `fidia` and `kumbukumbu ya ufuatiliaji` are established terms |
| TON | 3 | 5 | Formal greeting, sustained politeness and an accountable closing |
| CUL | 3 | 5 | Idiomatic phrasing and a conventional closing |
| CMP | 4 | 5 | All elements present and meaningful, including the refusal to promise |
| **Total** | **17 / 30 (56.7 %)** | **30 / 30 (100 %)** | **Verdict: Accept** |

Because the pre-revision accuracy score was 2, §7.2 requires a second-assessor check before this revised text would be accepted in a real workflow.

---

## 9. Worked evaluation B — workplace instruction (leave-request procedure)

### 9.1 The brief

> Audience: staff of a small office. Channel: printed notice and staff handbook. Purpose: replace an informal leave-request habit with a written procedure. Register: formal, directive, respectful. Hard constraint: **no legal citation may be invented, and the notice must state that company rules do not override statutory entitlements.**

### 9.2 English source

> **Requesting annual leave**
> All members of staff must submit a leave request in the shared form at least ten working days before the first day of leave. The immediate supervisor must approve or decline the request within three working days. If a request is declined, the supervisor must give a short reason. Emergency leave may be requested by telephone, and must be confirmed in the shared form on the first day back at work. This notice describes our internal procedure; it does not change any right that the law gives to a worker.

### 9.3 Kiswahili candidate under assessment

> **Kuomba likizo ya mwaka**
> Kila mfanyakazi lazima atume ombi la likizo kwenye fomu ya pamoja angalau siku kumi za kazi kabla ya siku ya kwanza ya likizo. Mratibu wa moja kwa moja lazima athibiti au akatae ombi ndani ya siku tatu za kazi. Kama ombi limetakatwa, mratibu lazima atoe sababu fupi. Likizo ya dharura inaweza kuombwa kwa simu, na lazima ithibitishwe kwenye fomu ya pamoja siku ya kwanza ya kurudi kazini. Tangazo hili linaeleza taratibu zetu za ndani; halibadilishi haki yoyote ambayo sheria inampa mfanyakazi.

### 9.4 Deviation log

| # | Unit | Quoted Kiswahili | Deviation | Type | Severity |
|---|---|---|---|---|---|
| B1 | 2 | `Mratibu wa moja kwa moja` | A calque of *immediate supervisor*; Kiswahili workplaces use `mkuu wa idara` or `meneja wa moja kwa moja` | Terminology | Major |
| B2 | 2 | `athibiti` | Not an attested verb form; the required form is the causative `athibitishe`, and better still `aidhinishe` | Grammar | Blocking |
| B3 | 2 | `akatae ombi` | *To decline* is correctly `akatae`, but the pair should read `aidhinishe au akatae` for consistency of form | Grammar | Minor |
| B4 | 3 | `Kama ombi limetakatwa` | Wrong verb and concord for *if a request is declined*; the natural form is `Kama ombi halijokubaliwa` | Grammar / terminology | Major |
| B5 | 4 | `lazima ithibitishwe` | Class concord: `likizo` is class 5/6 (`li-`), so the form must be `lithibitishwe`; a double space also appears in this unit | Grammar | Major |
| B6 | 5 | `haki yoyote ambayo sheria inampa mfanyakazi` | Correct in substance, but `haki yoyote inayotokana na sheria kwa mfanyakazi` reads more smoothly | Fluency | Minor |
| B7 | 2 | `siku kumi za kazi` | Correct, but the figure is clearer with a numeric gloss: `siku kumi (10) za kazi` | Fluency | Minor |

### 9.5 Scores with justification

| Dim. | Score | Evidence-based justification |
|---|---|---|
| **ACC** | **4** | Every obligation, deadline and the final disclaimer are carried over. The drift is in B1: `mratibu wa moja kwa moja` does not clearly identify *the immediate supervisor*, so the actor of the approval duty is less precise than in the source. No condition is lost, so accuracy stays above the veto line. |
| **FLU** | **3** | The sentence patterns follow the source too closely (`lazima atume`, `lazima athibiti`), and the concord error and double space in B5 are visible. The text is understandable but reads as translated. |
| **TER** | **3** | `fomu ya pamoja`, `siku za kazi`, `likizo ya dharura` and `taratibu za ndani` are all established. But `athibiti` (B2) is not a word, and `mratibu wa moja kwa moja` (B1) is a calque where Kiswahili workplaces say `mkuu wa idara`. |
| **TON** | **4** | The directive register suits a notice, and `lazima` is used consistently for obligation. The notice lacks a short closing courtesy, which is conventional in Kiswahili workplace notices, but nothing is impolite. |
| **CUL** | **4** | `fomu ya pamoja` and `kurudi kazini` are natural in office usage, and the disclaimer respects the local expectation that internal rules are subordinate to law. No foreign reference is left unexplained. |
| **CMP** | **5** | All six source elements are present, including the emergency-leave route, the confirmation duty and the statutory-rights disclaimer. No citation is invented. |
| **Total** | **23 / 30** | 76.7 % · mean 3.8 · weighted (1.5×4 + 1.25×5 + 3 + 3 + 4 + 4) / 6.75 = 26.25 / 6.75 = **3.9** |

### 9.6 Verdict

**Revise.** 23 / 30 falls in the 18–23 band. No veto applies, because ACC is 4 and CMP is 5, but the blocking verb form in B2 must be fixed before any other polish.

### 9.7 Revision instructions

1. Replace `athibiti au akatae` with `aidhinishe au akatae`, and `ithibitishwe` with `lithibitishwe`.
2. Replace `mratibu wa moja kwa moja` with `mkuu wa idara`, or with `meneja wa moja kwa moja` where the organisation uses *manager*.
3. Rewrite the conditional as `Kama ombi halijokubaliwa, mkuu wa idara lazima atoe sababu fupi.`
4. Smooth the disclaimer to `halibadilishi haki yoyote inayotokana na sheria kwa mfanyakazi.`
5. Add the numeric gloss `(10)` to the working-day figure and a one-line closing courtesy.
6. Remove the double space in unit 4.

### 9.8 Revised Kiswahili

> **Kuomba likizo ya mwaka**
> Kila mfanyakazi lazima atume ombi la likizo kwenye fomu ya pamoja angalau siku kumi (10) za kazi kabla ya siku ya kwanza ya likizo.
> Mkuu wa idara lazima aidhinishe au akatae ombi ndani ya siku tatu (3) za kazi.
> Kama ombi halijokubaliwa, mkuu wa idara lazima atoe sababu fupi.
> Likizo ya dharura inaweza kuombwa kwa simu, na lazima lithibitishwe kwenye fomu ya pamoja siku ya kwanza ya kurudi kazini.
> Tangazo hili linaeleza taratibu zetu za ndani; halibadilishi haki yoyote inayotokana na sheria kwa mfanyakazi.
> Tafadhali wasiliana na ofisi kwa maswali yoyote. Asante.

### 9.9 Re-score after revision

| Dim. | Before | After | Reason for the change |
|---|---|---|---|
| ACC | 4 | 5 | The actor of the approval duty is now explicit |
| FLU | 3 | 4 | Concord and spacing are corrected; the sentence length still mirrors the source, which is appropriate for a procedure |
| TER | 3 | 5 | `aidhinishe`, `mkuu wa idara` and `halijokubaliwa` are established workplace terms |
| TON | 4 | 5 | Consistent obligation markers plus a closing courtesy |
| CUL | 4 | 5 | Office usage and the statutory-subordination disclaimer are both conventional |
| CMP | 5 | 5 | Unchanged; all elements were already present |
| **Total** | **23 / 30 (76.7 %)** | **29 / 30 (96.7 %)** | **Verdict: Accept** (FLU 4 means polish only) |

---

## 10. Comparison of the two evaluations

| Dimension | Evaluation A (support message) | Evaluation B (workplace notice) |
|---|---|---|
| Accuracy | 2 → 5 | 4 → 5 |
| Fluency | 3 → 5 | 3 → 4 |
| Terminology | 2 → 5 | 3 → 5 |
| Tone / register | 3 → 5 | 4 → 5 |
| Cultural appropriateness | 3 → 5 | 4 → 5 |
| Completeness | 4 → 5 | 5 → 5 |
| **Total** | **17 → 30** | **23 → 29** |
| **Verdict before** | Reject / re-translate | Revise |
| **Verdict after** | Accept | Accept |

The two cases show different failure profiles. Evaluation A failed on **derivation and terminology**: a single wrong verb form destroyed the disclaimer sentence. Evaluation B was structurally sound but lost points on **concord and calques**. Keeping the dimensions separate lets a revision target the actual weakness instead of rewriting the whole text.

---

## 11. Blank scoring record template

Copy the block below for each translation assessed.

```
ASSESSMENT RECORD
Text ID:
Date assessed:
Assessor:
Source language -> target language:
Brief (audience / channel / purpose / register):
Hard constraints:
Reference documents supplied:        [yes / no - if no, do not score fidelity]

DEVIATION LOG
| # | Unit | Quoted target text | Source segment | Deviation type | Severity |

SCORES
| Dimension                      | Score (1-5) | Quoted evidence |
| Accuracy (ACC)                 |             |                 |
| Fluency (FLU)                  |             |                 |
| Terminology (TER)              |             |                 |
| Tone / register (TON)          |             |                 |
| Cultural appropriateness (CUL) |             |                 |
| Completeness (CMP)             |             |                 |

CALCULATION
Total      =          / 30
Percentage =          %
Mean       =          (one decimal)
Weighted   =          (if weights applied, out of 6.75)

VETO CHECK
[ ] Any dimension = 1             [ ] ACC = 2 or lower      [ ] CMP = 2 or lower
[ ] Clinical content where the brief is non-clinical
[ ] Invented financial guarantee or compensation figure
[ ] Fabricated credential, employer, client or contact detail
[ ] Missing condition, deadline or disclaimer

VERDICT:  [ ] Accept  [ ] Minor revision  [ ] Revise  [ ] Reject / re-translate
REVISION INSTRUCTIONS
1.
2.
3.
Re-score required:  [ ] affected dimensions only  [ ] all six  [ ] second assessor
```

---

## 12. Common scoring pitfalls

1. **Scoring from impression.** If the quotation cannot be produced, the score is not yet earned.
2. **Penalising variance.** A valid regional or organisational variant is recorded, not deducted, unless the brief fixes the variety.
3. **Confusing *different* with *wrong*.** A defensible alternative rendering scores 5 if it meets the brief.
4. **Averaging away a blocking error.** One reversed negation or dropped condition caps accuracy; it cannot be balanced by good prose elsewhere.
5. **Ignoring the register in tone scoring.** The same words can be perfectly accurate and completely wrong for the audience.
6. **Scoring fidelity that was never checkable.** Without a supplied reference, fidelity is out of scope and must be marked *not checked*.
7. **Letting length imply quality.** A shorter, correct rendering outranks a longer, padded one.

---

## 13. Disclaimer

All material in this file is **self-authored demonstration material** produced for portfolio purposes. It is **not** paid client work, **not** a professional certification, and **not** a claim of employment, engagement or affiliation with any employer, client, financial institution or government body. All briefs, names, dates, order numbers and scenarios are fictional and were composed by the author. The Kiswahili assessed and revised here is **Standard Kiswahili (Kiswahili Sanifu)**; regional and organisational variants may differ, and the rubric should be re-anchored when a different variety is specified. Nothing in this file is medical, legal or financial advice, and no guarantee of any outcome is made or implied.

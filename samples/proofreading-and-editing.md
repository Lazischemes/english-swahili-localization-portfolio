# Proofreading and Editing — Kiswahili Before-and-After Examples

**Part of the [English–Kiswahili Localization Portfolio](../README.md).**
Companion files: [`samples/translation-evaluation.md`](translation-evaluation.md) · [`samples/linguistic-quality-assessment.md`](linguistic-quality-assessment.md) · [`workflow/ai-response-evaluation.md`](../workflow/ai-response-evaluation.md).

> **Provenance notice.** Every "before" and "after" sentence in this file is **self-authored demonstration material**, written by the portfolio owner to demonstrate proofreading and editing technique. This file is **not** paid client work, **not** a professional certification, and **not** a claim of employment or engagement with any organisation. All sentences, names, dates and scenarios are fictional. No personal contact details, employer names or client names appear anywhere in this file.

> **Scope notice.** The "before" sentences are deliberately flawed practice text. They are not quotations from any published Kiswahili writer, and no real person or organisation is identified or criticised by them. The reference variety is **Standard Kiswahili (Kiswahili Sanifu)**.

---

## How to read these examples

Each example follows the same structure:

| Part | Contents |
|---|---|
| **Category** | The primary defect being corrected |
| **Before** | The flawed sentence, exactly as it would arrive from a draft |
| **After** | The corrected sentence |
| **What changed** | A list of the specific edits made |
| **Why (in English)** | The grammatical or stylistic reason, explained in English |

Five examples are given. Three correct grammar and agreement errors, one corrects unnatural phrasing, and one corrects punctuation and clarity together.

---

## Example 1 — Grammar: duplicated object marking

| | |
|---|---|
| **Category** | Grammar — object concord used together with the full object noun |
| **Before** | `Tunazitambua makala hizi kwa kusoma kwa makini.` |
| **After** | `Tunatambua makala hizi kwa kusoma kwa makini.` |

### What changed

- The object concord `zi-` was removed from the verb `tunazitambua`.
- No other word was changed.

### Why (in English)

Kiswahili verbs carry an **object concord** that refers back to the object. When the object is stated as a full noun phrase in the same clause, the concord and the noun both point at the same thing, which double-marks the object. The rule is simple: **either the concord or the noun, not both.**

- Concord only: `Tunazitambua.` — *We are recognising them.*
- Noun only: `Tunatambua makala hizi.` — *We are recognising these articles.* (correct here)
- Both: `Tunazitambua makala hizi.` — incorrect duplication.

English cannot show this pattern, because English marks the object with word order and pronouns rather than with a verb prefix. Translators therefore add the concord out of habit, and it survives into the draft.

---

## Example 2 — Agreement: subject prefix on a class-1 noun

| | |
|---|---|
| **Category** | Agreement — noun-class subject prefix |
| **Before** | `Mwalimu walisema kuwa mtihani utahamishwa.` |
| **After** | `Mwalimu alisema kuwa mtihani utahamishwa.` |

### What changed

- `walisema` was changed to `alisema`.
- The rest of the sentence, including the subordinate clause `kuwa mtihani utahamishwa`, is unchanged.

### Why (in English)

`Mwalimu` (*teacher*) belongs to **noun class 1** (`m-/mw-`, the human singular class). Its past-tense subject prefix is `a-`, giving `alisema` — *the teacher said*.

`walisema` carries the **class 2** plural prefix `wa-`, which is used with `walimu` (*teachers*). Writing `mwalimu walisema` mixes a singular subject with a plural verb.

The same check applies to adjectives, demonstratives and possessives, because every one of them copies the class prefix of its noun:

- `Mwalimu mzuri alisoma.` — *The good teacher read.* (adjective `mzuri` and verb `alisoma` both carry class-1 prefixes)
- `Mwalimu huyu amefika.` — *This teacher has arrived.* (demonstrative `huyu` and verb `amefika` are class 1)
- `Walimu wema wamefika.` — *These good teachers have arrived.* (plural, class 2)

Because Kiswahili agreement is carried by prefixes rather than by word endings, the error is easy to miss on the page. It is therefore one of the most common defects in draft translation.

---

## Example 3 — Agreement: `kila` requires the singular

| | |
|---|---|
| **Category** | Agreement — determiner, noun and verb in a `kila` construction |
| **Before** | `Kila walimu wanatakiwa kuwasilisha ripoti mwishoni mwa wiki.` |
| **After** | `Kila mwalimu anatakiwa kuwasilisha ripoti mwishoni mwa wiki.` |

### What changed

- `Kila walimu` was changed to `Kila mwalimu`.
- `wanatakiwa` was changed to `anatakiwa`, so the verb agrees with the singular noun.
- The remainder of the sentence is unchanged.

### Why (in English)

`Kila` (*every, each*) is a **singular determiner**. It is always followed by a singular noun, and the verb that follows must agree with that singular noun:

- Correct: `kila mwalimu anatakiwa` — *every teacher is required*
- Correct: `kila siku inayofaa` — *on every suitable day*
- Incorrect: `kila walimu wanatakiwa` — singular determiner with a plural noun and verb

The plural idea is not lost: Kiswahili expresses it with `wote` or `kila moja` instead.

- `Walimu wote wanatakiwa kuwasilisha ripoti.` — *All teachers are required to submit a report.*
- `Kila mmoja anatakiwa kuwasilisha ripoti yake.` — *Each person is required to submit his or her report.*

Choosing between these depends on whether the source text emphasises the group or the individual, so the edit is a meaning decision as much as a grammar one.

---

## Example 4 — Natural phrasing: replacing a calque

| | |
|---|---|
| **Category** | Natural phrasing — idiomatic collocation instead of a literal borrowing |
| **Before** | `Kwa sasa, tunafanya kazi juu ya suluhisho la tatizo hili.` |
| **After** | `Kwa sasa, tunatafuta suluhisho la tatizo hili.` |

### What changed

- `tunafanya kazi juu ya` was replaced by `tunatafuta`.
- The object `suluhisho la tatizo hili` is kept unchanged.

### Why (in English)

`kufanya kazi juu ya` is a word-for-word rendering of the English *to work on*. Kiswahili does not use that collocation, and a Kiswahili reader hears it as translated text immediately.

The natural option depends on what is actually being done:

| English idea | Natural Kiswahili |
|---|---|
| to work on / seek a solution | `kutafuta suluhisho` |
| to handle a matter | `kushughulikia suala` |
| to consider an idea | `kufikiria juu ya wazo` |
| to follow up on a case | `fuatilia jambo` |
| to prepare a document | `kuandaa nyaraka` |

Two further points apply here:

1. `juu ya` after a verb of thinking is acceptable (`kufikiria juu ya`), but after `kufanya kazi` it is not.
2. `Kwa sasa` (*for now, at the moment*) is correct and idiomatic; a heavier calque such as `kwa muda huu` would add length without adding meaning.

The edit therefore removes three words and keeps the meaning, which is the usual direction of a good Kiswahili edit: **shorter, not longer.**

---

## Example 5 — Punctuation and clarity

| | |
|---|---|
| **Category** | Punctuation and clarity — date format, commas, and splitting an overloaded sentence |
| **Before** | `Tafadhali wasiliana nasi ifikapo tarehe 15/03/2026 saa 3.30 mchana kupitia barua pepe au simu na tuakuelekezewe hatua inayofuata.` |
| **After** | `Tafadhali wasiliana nasi ifikapo tarehe 15 Machi 2026, saa 3:30 mchana, kupitia barua pepe au nambari rasmi ya ofisi. Tutakuielekeza hatua inayofuata baada ya kupokea ujumbe wako.` |

### What changed

- `15/03/2026` was written out as `15 Machi 2026`.
- Commas were added around the time phrase.
- The time was written `3:30` rather than `3.30`.
- `simu` was made specific: `nambari rasmi ya ofisi`.
- The final clause `na tuakuelekezewe hatua inayofuata` was turned into a separate sentence with an explicit subject and time reference.

### Why (in English)

**Dates.** A numeric date such as `15/03/2026` is ambiguous, because `15/03` can be read day-first or month-first depending on the reader's convention. Formal Kiswahili writing removes the ambiguity by spelling out the month: `15 Machi 2026`. The month names are *Januari, Februari, Machi, Aprili, Mei, Juni, Julai, Agosti, Septemba, Oktoba, Novemba, Desemba*.

**Time.** Kiswahili follows the same convention as English for the colon in clock time, so `3:30` is preferred to `3.30`, which can be misread as a decimal point or as a full stop ending the sentence. Where an audience may be unfamiliar with the numeric clock, the corresponding Kiswahili-clock form can be added in brackets; the convention should be fixed once in a style guide and then applied consistently throughout a document.

**Commas.** The time phrase is a parenthetical detail inside the sentence, so it is set off by commas on both sides. Without them, `ifikapo tarehe 15 Machi 2026 saa 3:30 mchana` runs the date and the time into one long unbroken string.

**Sentence splitting.** The original sentence carried three separate jobs: a request, a channel, and a promise about what happens next. Kiswahili, like English, reads more clearly when each job gets its own sentence. The new sentence also names *when* the next step will come (`baada ya kupokea ujumbe wako`), which the original left implicit.

**Channel specificity.** `simu` on its own could mean any telephone. `nambari rasmi ya ofisi` tells the reader which number to use, and avoids inventing a personal or private contact detail.

---

## Summary of the five edits

| # | Category | Defect | Correction |
|---|---|---|---|
| 1 | Grammar | Object concord duplicated with a stated object | Drop the concord when the noun is present |
| 2 | Agreement | Class-2 plural prefix on a class-1 singular noun | Use the `a-` prefix: `alisema` |
| 3 | Agreement | `kila` followed by a plural noun and verb | `kila` + singular noun + singular verb |
| 4 | Natural phrasing | Calque of *to work on* | Idiomatic collocation: `kutafuta suluhisho` |
| 5 | Punctuation and clarity | Ambiguous numeric date, missing commas, overloaded sentence | Spell out the month, add commas, split the sentence |

---

## Proofreading checklist

Use this list in order on any Kiswahili text before it is published.

### 1. Agreement sweep
- [ ] Does every verb prefix agree with the **noun class** of its subject?
- [ ] Does every adjective, demonstrative and possessive agree with its noun?
- [ ] After `kila`, `kila moja` and `wote`, is the number correct?
- [ ] In relative clauses, is the subject of the relative verb identified before the prefix is chosen?

### 2. Grammar sweep
- [ ] Is any object marked twice, by both a concord and a full noun?
- [ ] Are the correct derivations used (causative `-ish-`, passive `-w-`, reciprocal `-an-`, stative `-ik-`)?
- [ ] Is the conjunctive `-i` ending used where the verb is followed by further words?
- [ ] Are tense and aspect markers consistent across a sentence (`-me-`, `-na-`, `-li-`, `-ta-`)?

### 3. Lexis and phrasing sweep
- [ ] Is any phrase a literal borrowing from English rather than an established Kiswahili collocation?
- [ ] Are avoidable coinages and transliterations replaced with standard terms?
- [ ] Can the sentence be shortened without losing meaning?

### 4. Punctuation sweep
- [ ] Are dates written unambiguously, with the month spelled out?
- [ ] Are clock times written with a colon?
- [ ] Are parenthetical phrases set off by commas on both sides?
- [ ] Is any sentence carrying more than one job split into two?

### 5. Register and safety sweep
- [ ] Do the salutation, the imperatives and the sign-off match the intended register?
- [ ] Does the text avoid clinical advice where the brief is non-clinical?
- [ ] Does the text avoid inventing financial guarantees, figures or deadlines?
- [ ] Does the text contain no personal contact details and no fabricated credentials or client claims?

---

## Disclaimer

All material in this file is **self-authored demonstration material** produced for portfolio purposes. It is **not** paid client work, **not** a professional certification, and **not** a claim of employment, engagement or affiliation with any employer, client or institution. Every sentence, name, date and scenario is fictional and was composed by the author; the "before" sentences are practice text written for this file, not quotations from any published writer. The Kiswahili used is **Standard Kiswahili (Kiswahili Sanifu)**, and regional, organisational or press varieties may prefer different forms. Nothing in this file constitutes medical, legal or financial advice.

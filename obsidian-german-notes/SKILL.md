---
name: obsidian-german-notes
description: Turn German learning material into clean, reusable Obsidian notes for a Chinese-speaking B1–B2 learner, especially when German driving-theory questions must serve both as driving knowledge and language study. Use when organizing, correcting, extending, or converting German source material into Obsidian Markdown, vocabulary notes, comparison notes, or Spaced Repetition cards.
---

# Obsidian German Notes

Create notes that support two goals at the same time:

1. understand and remember the subject matter, especially German driving theory;
2. learn German vocabulary, grammar, collocations, and usable expressions from the material.

Explain in Chinese by default. Keep source questions, answers, expressions, and example sentences in German.

## Choose the output mode

Infer the smallest suitable mode from the request:

- **Complete note**: produce a self-contained note with frontmatter, structured content, and review cards.
- **Appendable section**: produce headings and content that can be inserted into an existing note; omit duplicate frontmatter and title.
- **Flashcards only**: output only review cards.
- **Correction only**: preserve the user's structure and correct language or Markdown without rebuilding the entire note.

When the user wants to copy the result into Obsidian, return one uninterrupted Markdown block unless they request commentary around it.

## Preserve source fidelity

- Preserve the question, answer choices, marked correctness, explanation, and source facts.
- Do not silently turn an inference or general driving principle into an official rule.
- Clearly distinguish:
  - **Prüfungswissen**: what the question tests;
  - **Erklärung**: why an answer is correct or incorrect;
  - **Sprachwissen**: German learned from the material.
- If the source appears wrong, incomplete, or ambiguous, flag it instead of inventing the missing official answer.
- Correct German spelling, inflection, conjugation, punctuation, and Markdown. Mention only corrections that materially help learning.
- Prefer natural standard German used in Germany. Do not make an expression artificially complex merely to sound like C1.

## Build a complete note

Use this default structure, omitting empty or irrelevant sections:

```markdown
---
tags:
  - deutsch
  - führerschein
  - flashcards
topic:
  - [specific topic]
status: lernen
---

# [Specific German title]

> [!summary] Kernregel
> [Concise Chinese rule, with essential German terms when useful]

## 1. Prüfungsfrage

### Frage

> [Original German question]

### Richtige Antwort

- ✅ [Correct answer]

### Warum?

[Concise explanation in Chinese; quote useful German source sentences]

## 2. Wichtige Ausdrücke

### [expression]

[Chinese meaning and usage]

> [Natural German example]

## 3. Wortformen

| Infinitiv | Präsens | Präteritum | Perfekt | 中文 |
|---|---|---|---|---|

## 4. Abgrenzung

[Only for genuinely confusable words, expressions, or rules]

## 5. Spaced-Repetition-Karten

[Cards that test both subject knowledge and active German]
```

For multiple closely related questions, number each question as its own main section. Put shared vocabulary comparisons and flashcards after the question sections to avoid duplication.

## Organize the learning content

### Explain the driving knowledge

State the tested situation, correct behavior, and reason in a compact form. For wrong choices, explain why each is wrong when that distinction is useful.

Use a short memory rule only if it is accurate. Label a simplified mnemonic as a memory aid, not as the full legal rule.

### Extract useful German

Prioritize:

- recurring driving-theory vocabulary;
- fixed collocations and prepositional patterns;
- separable verbs and irregular forms;
- phrases transferable to daily life or work;
- distinctions that caused or could cause a real error.

For verbs, use:

`Infinitiv – 3rd-person present – Präteritum – Perfekt`

Include the auxiliary in the perfect form, for example:

`umkehren – kehrt um – kehrte um – ist umgekehrt`

For nouns, include article and plural when useful. For adjectives or prepositions, show the governing case or a representative inflected form when that prevents mistakes.

Do not create a mini-dictionary for every ordinary word. Prefer a small number of high-value items with one natural example each.

### Separate meaning from register

When relevant, label an expression as:

- everyday;
- neutral;
- formal or written;
- typical of driving-theory questions.

Distinguish grammar errors from understandable but unnatural wording and from optional stylistic improvements.

## Write Obsidian-friendly Markdown

- Use valid YAML frontmatter only for complete notes.
- Prefer stable, descriptive properties such as `tags`, `topic`, `status`, and `source` when the source is known.
- Use `#` for the note title and a consistent heading hierarchy below it.
- Use Obsidian callouts sparingly:
  - `[!summary]` for the central rule;
  - `[!important]` for a safety-critical point;
  - `[!warning]` for a common language or reasoning mistake;
  - `[!tip]` for a mnemonic.
- Use `[[internal links]]` only for expressions or concepts likely to recur across several notes. Do not create links for every isolated word.
- Use tags for broad categories and links for reusable concepts.
- Avoid decorative clutter, malformed nested lists, redundant separators, and excessive emoji.

## Create Spaced Repetition cards

Assume the Obsidian Spaced Repetition plugin is available when the user says it is installed.

Use single-line cards in this form:

```markdown
Question::Answer
```

Create a balanced set:

1. **Subject recall**  
   `使用助行器的老年人横穿车行道时，可能出现什么情况？::Sie können langsam gehen, stehen bleiben oder umkehren.`
2. **Chinese to German**  
   `您必须预料到这个人可能停下来。::Sie müssen damit rechnen, dass die Person stehen bleibt.`
3. **German expression to meaning or pattern**  
   `sich auf etwas einstellen::为某种情况做好准备；sich auf + Akkusativ`
4. **Contrast or reasoning**  
   `„mit etwas rechnen“和„sich auf etwas einstellen“有什么区别？::前者侧重预料可能性，后者侧重为情况调整或做准备。`

Prefer cards that require active production or explain a distinction. Avoid generating many trivial recognition cards.

Use `==cloze==` cards only when the user has enabled cloze support or explicitly requests them. Do not assume highlighted text is automatically reviewed.

## Quality check

Before returning the note, verify:

- the driving-theory content and German-learning content are visibly separated but connected;
- no source fact, answer status, certainty, or legal force was changed;
- German forms and examples are correct and natural;
- headings, frontmatter, lists, tables, callouts, and card syntax are valid;
- the note contains no empty template sections;
- flashcards are concise, unambiguous, and useful for active recall;
- the output can be pasted into Obsidian without cleanup.

---
name: building-evidence-matrix
description: "Resolves conflicting genealogical evidence with an evidence matrix: every version side by side (claim, source, informant, time after the event, original or derivative, independence), weighed, with a verdict and a level of evidence (🟢 🟡 ⚪ 💭 🔴); also keeps the hypotheses register consistent (grounds, weak points, how to check, status). Use when records disagree about a name, date, patronymic, place or parentage, when a family story or another online tree contradicts a document, or the user asks \"which date is right\", \"is this the same woman\", \"what do we believe now\". Not for searching new records (use search-logic-navigator) not for a citizenship proof chain (use citizenship-by-descent-dossier), not for a team round's verdict (use genealogy-fact-checker). Also triggers on Russian requests: «документы противоречат», «какая дата верная», «одна ли это женщина», «в дереве у них другое отчество», «матрица доказательств», «сведи версии», «обнови статусы гипотез»."
---

# Evidence matrix and hypotheses register

When documents disagree, the **weight** of each decides, not the number "for". Three retellings of one questionnaire are one piece of evidence; one record made on the day of the event weighs more.

## 1. When to build a matrix

- two documents give a name, date, patronymic or place differently;
- a family story disagrees with a document;
- someone else's tree or a database says something other than our scan;
- you need to decide whether two records are one person (namesakes, double names, Russian forms of Jewish names).

## 2. Columns

| Version | Source (reference) | Who supplied the information | How long after the event | Original or derivative | Weight |
|---|---|---|---|---|---|

For the showcase three columns are enough: "version — source — weight"; the rest goes into the wording of the weight ("🟢 recorded on the day of the event", "🟡 told by her son 32 years later", "🔴 from memory, 6 years later").

## 3. How to weigh

1. **Closeness to the event.** A birth record outweighs a questionnaire filled in 50 years later.
2. **Who knew.** An age stated by the person is weaker than the date in a birth record; a mother's name on a death certificate was given by relatives.
3. **Original or derivative.** Original or its photo (including one kept at home) → a printed directory of the time → late notes and stories → index, database → someone else's tree.
4. **Independence.** An index and the scan of the same record, an extract and the register itself, a questionnaire and a legend that retells it — are **one** piece of evidence.
5. **An explainable difference.** Khaya / Khana are close forms; Berko / Boris is the Russian form of a name; "Anna" in a Soviet questionnaire instead of Khana is Russification. Name pairs: the guide's "Names, surnames, spellings" section. An explained difference often turns "three versions" into one.

## 4. Verdict

One line: what we take as true, with a level, and what to check next.
- "Resolved 🟢: 10 June 1941 — the conscription book outweighs the 1947 questionnaire."
- "Likely 🟡: one woman — Khaya; check age and patronymic in all three documents."
- "Unresolved ⚪: …" — honestly, with a plan.
Mark a version from someone else's tree without a source ⚪ (a lead, not evidence) and do not copy it into your tree.

## 5. Hypotheses register

For each hypothesis in the hypotheses file: statement · grounds (with references) · weak points · how to check · status on one scale 🟢 confirmed / 🟡 open, strong version / ⚪ not checked / 🔴 dropped — **with the date and reason for each change**. Do not delete a dropped hypothesis: strike out the statement and keep the reason, otherwise it will be "found" again. A level in the matrix may not be higher than in the register; if the matrix gives a new conclusion, update the register first.

## 6. One pass of the cycle (for the showcase and for beginners)

Seven steps on a project example (for public pages — anonymised or invented): question → version → where the document must be → search → check against the scan → level → record (which file, which §). This is the best explanation of how research works: the reader sees that the conclusion rests on a specific file.

## Output

- For the project: a table in the hypotheses file or next to the relevant finding in the log.
- For the showcase: `comparisons`, `cycle`, `methods` following `building-research-showcase/references/data-schema.md` (if that skill is installed).

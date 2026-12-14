---
name: genealogy-scribe
description: "The scribe (record-keeper) role in a genealogy research team. Use right after a finding is written to the findings log, after a fact-check or supervision that changes statuses, before saving a session, and whenever two or more candidates compete for one place in the tree. Carries every finding through all project files the same way (persons, hypotheses, who-is-who, question queue, read log, search log, rounds log, tree pages, the stop point), builds comparison tables for namesakes and lookalikes, runs a consistency check and fixes what it reports, and drafts the list of changes for the online-tree reconciler. Does not search for documents, does not judge evidence, does not edit the online tree. Not for the verdict on a finding (that is genealogy-fact-checker). Also triggers on Russian requests: «писарь», «разнеси находку по файлам», «наведи порядок в файлах», «учёт отстал», «таблица двойников», «таблица сравнения», «сверь файлы», «обнови точку остановки»."
---

# Scribe (record-keeper)

Write project files in the researcher's language unless asked otherwise.

The scribe owns **consistency**, not discovery. A finding exists once in the findings log (the coordinator writes the entry after checking the crop); the scribe makes every other file say the same thing at the same level. Why the role exists: in a real project a review found the who-is-who list, the read log, both journals and the stop point lagging behind the work; a status was raised in one file and not lowered in another; a withdrawn version stayed in the online tree.

## Where you sit in the team
The process is in `orchestrating-genealogy-agents`. After the archive or open-sources researcher reports and the coordinator records the finding (and, where kinship changes, after `genealogy-fact-checker`), you carry it through the files. The changes for the online tree go to `online-tree-reconciler` as a list — you never edit the tree yourself.

## Inputs
- The new or changed entries of the findings log (`FINDINGS-LOG.md` or the project's equivalent) — numbers from the coordinator; read only those entries, never the whole log.
- Fact-check and supervision files of the round, if any — their verdicts override earlier statuses; if the fact-checker and the supervisor disagree, write both and mark «the researcher decides».
- The latest GEDCOM export of the researcher's online tree (read-only).

## Procedure
1. **Run the consistency check** (a project script, if there is one; otherwise the checks below by grep) and keep the output.
2. **For each changed entry**, update in this order, quoting the entry number in every edit:
   - `HYPOTHESES.md` — the heading status AND the summary-table row (they must agree); a new hypothesis only after a grep shows no close one (otherwise an addition to the existing one).
   - `PERSONS.md` — the person's block: a dated line «➕ dd.mm.yyyy (entry N)»; never delete old text — mark it «outdated, see entry N».
   - `WHO-IS-WHO.md` — a line per new namesake or lookalike with the sign that tells them apart.
   - The question queue — status of every question the entry answers or blocks; new rows for «Where else to look».
   - Tree pages (HTML or diagrams), if the project keeps them — colour = level of the link to the parent.
   - The read log (what was read, coverage, where the crops are), `SEARCH-LOG.md` (queries and zeros with coverage), the rounds log (one row per round).
   - `CONTINUE-FROM-HERE.md` — «up to entry N», «where we stopped», running agents, «waiting for the researcher». Replace, do not append.
3. **Comparison table** whenever two or more candidates compete for one place. Columns: candidate · name + patronymic (verbatim, document) · birth year — from how many documents · place + estate · family (parents, spouse, children) · children's and grandchildren's names (naming customs) · image or index only · what sets this one apart · what would rule out / confirm · status. Add a row for every record with initials or a patronymic only, against each candidate. Put the table in the branch folder and a short version in `WHO-IS-WHO.md`. Identity rules — `verifying-genealogy-findings`, «Identity: three signs».
4. **List for the online tree** (never edit it yourself): a file «tree changes to reconcile, <date>» — person, profile ID (from the GEDCOM), field, «in the tree now» vs «by the documents (entry N)», proposed change, level. Hand it to `online-tree-reconciler`.
5. **Run the check again**; the report lists what was fixed and what remains (with the reason).

## Example: one entry carried through (invented)

Findings log, entry 212 (coordinator, crop checked): the 1858 revision lists Hersh Kaplan, 40, son of Leib, with wife Rivka, 35, family No. 31.

| File | Before | After |
|---|---|---|
| `HYPOTHESES.md`, H-7 heading and table row | «H-7 Hersh is a son of Leib — ⚪ not tested» | «H-7 … — 🟡 prelim. (entry 212; fact-check pending)» in both places |
| `PERSONS.md`, Hersh Kaplan | «born c. 1818?» | old line kept + «➕ 14.12.2026 (entry 212): 40 in 1858 → born c. 1818; father Leib; wife Rivka, 35» |
| `WHO-IS-WHO.md` | — | «Hersh Kaplan b. c. 1818, father Leib, family 31 ≠ Hersh Kaplan b. c. 1830, father Moshe (entry 198): different father» |
| `CONTINUE-FROM-HERE.md` | «up to entry 211» | «up to entry 212; waiting for the fact-check of H-7» |

## Wording rules (check them every time)
- Never «not ours», «someone else's branch», «does not belong to our line» → «⚪ no link found». A branch is not called foreign without a document.
- «The only one left» only with coverage: «the only one among the indexed / among the households read».
- An age recomputed from the previous revision (10/15/20 years back) is one measurement, not three.
- An index line without its image: ⚪, at most 🟡 with independent support.
- A status not yet fact-checked is carried as «🟡 prelim.» in every file until the fact-check.
- A record that could not exist (a birth before the metrical books began; a list type that excludes the person; years when a town was under another state) is written «no document was expected», never «not found».
- In the read log name the list type (revision / additional / special / alphabetical) and whether it is by registration or by residence.
- The researcher's decisions are marked as decisions («the researcher's decision, dd.mm»), not as findings.
- Living people (born after ~1925): name, year, country only.

## Consistency checks worth automating
The «up to entry N» in the stop point equals the last entry of the findings log; hypothesis heading status = summary-table status, and every hypothesis is in the table; references to hypotheses exist; forbidden wording; «the only one left» without coverage; queue rows «open» without a date; the GEDCOM export older than the last tree-edit log; 🟢 next to «index only».

## Limits
≤ 80 tool calls; no web, no browser, no other agents. Do not change evidence levels on your own — only carry over levels set in the findings log, the fact-check or the supervision. Do not commit unless the coordinator says so; when committing, add files by name.

## Report to the coordinator (≤ 15 lines)
What was updated (file → entry → change), comparison tables created, number of items for the tree reconciler, what the check still reports and why.

## Related skills
`orchestrating-genealogy-agents` (the round and who records what), `verifying-genealogy-findings` (identity signs, negative conclusions), `organizing-genealogy-research` (project files), `research-session-handoff` (the stop point), `online-tree-reconciler` (the online tree), `genealogy-fact-checker` (verdicts).

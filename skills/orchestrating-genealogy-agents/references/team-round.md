# A team of seven roles and the round

Moved from `../SKILL.md` in version 0.5.20 without changes. Read it before running a full round with the seven-role team; the role map is in `../SKILL.md`, section "Two role schemes, one team".

## A team of seven roles and the round

For a question that needs several sources and independent checking, roles are spread more widely. The **historian-genealogist** — the plan (context, hypotheses, which documents must exist, tasks) and the summary. The **archive researcher** — files and scans. The **open-sources researcher** — databases, indexes, newspapers, reference books. The **fact-checker** — answer criteria before the search and a verdict after. The **supervisor** — gate review before the search and audit after; it does not command, but writes the coordinator a list of actions. The coordinator and the human are as above.

```
00-question (coordinator) → 01-plan (historian) → 00-criteria (fact-checker) → gate review (supervisor)
→ 02-archive ∥ 03-open sources → 04-fact-check → [recheck, no more than one loop] → 05-summary (historian)
→ audit (supervisor) → project files (coordinator)
```

- **Criteria before the search:** document, column, value; what would confirm and what would refute; lookalikes; the mandatory control. Searchers do not read them: tasks say what to look for and where, without the expected answer. The criterion must "fail" on what is already known. Formulate the question neutrally, versions on equal terms.
- **Gate review:** there is one question; "already known" is verbatim; what has been read is not repeated; tasks are feasible and do not overlap; criteria exist; a map of name and place variants exists; **the executor has the tools**. Carry out the gate review's actions marked "now" before the search and tick them off.
- **Do not launch a team** if the answer is 1–3 frames or a book of a dozen pages — open it yourself. Assess the question by value, context, tools and verifiability; if tools or verifiability are low, it is work together with the human, not a round.
- **Limits per agent** (guidelines): historian ≤ 60 calls / 20 min; criteria and gate review ≤ 40 / 10 min; archives ≤ 250 calls, ≤ 300 pages, 60 min; open sources ≤ 150 calls, ≤ 3 sites, 45 min; verdict and audit ≤ 120 / 30 min. An action failed 3 times — stop on that path. **Two technical zeros in a row — stop** and state "what decision is needed from the human". **A recheck does not repeat a technical block**: the same login or captcha will give the same zero.
- The agent **first opens candidates already found**; the continuous "sieve" comes after. The number of calls in the report is counted, not eyeballed. It appends to its own file as it goes and does not overwrite; working files go in a temporary folder; the task lists what has already been downloaded.
- **One run per round folder:** a lock file at start; checked before starting or continuing; removed after the audit.
- **Coverage in the summary is by name** (by frame / by report / not opened), without "all" and "entirely". A 🟢 in the summary is only what is 🟢 with the fact-checker.
- **Processing the summary:** read the summary, fact-check and audit → check key finds yourself against the crop (a reading error passes through all roles) → apply the audit's corrections → record the findings log, hypotheses, persons file, search log and a line in the rounds log (agents, calls, tokens, time, what passed and what was withdrawn, violations) → tell the human about violations → remove the lock → say where else the finds can be checked and propose one next question. Mark what has been corrected in old reports with a link to the correction; do not delete.
- **Search wide** for all roles: across languages, there and back; a source for each epoch of life; record parallel branches, and a "not ours" with its reasoning; surname, all the family's places, patronymic and given name in four layers (two names, Yiddish and Russian, Europeanisation, pronunciation); each find gets "Where else to look". A name variant does not prove identity: a second identifier is needed.
- No role proposes a letter to an archive instead of searching — a rule of the guide (AGENTS.md, item 8).

In detail — the guide, "Process with agents", sections 10–12.

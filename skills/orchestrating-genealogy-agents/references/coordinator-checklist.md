# Coordinator's checklist — the reasons behind each line

The checklist itself is the section "Coordinator's checklist" in `../SKILL.md`. Here — why each line is there, with the cases from one study (September–December 2026) that produced it. Examples are anonymised.

## Start of a round or session

- **Stop-point file first.** It says where the last session stopped, which agents were running and what was decided. Without it the coordinator restarts searches that are already done.
- **Check before saying "running".** In one study three agents stopped silently and the coordinator kept telling the human they were working. A report file that grew in the last ~30 minutes means running; a complete report means finished; otherwise — stopped, with the reason. A failed agent is relaunched from its file, not from scratch.
- **One active goal.** Each session or round has one question with an explicit answer criterion. A question outside the frame: cheap to check (one command, one look) — check now; otherwise — into the queue, not a silent switch. When the goal changes, write "closed, because…" — not a quiet disappearance of the old topic.
- **Five zeros — pause.** Five negative sources with coverage in a row on one question → "paused, waiting for the archive" (a "paused" block in the queue). A sixth search on the same question rarely changes anything and costs as much as the first.
- **Lock table.** One line per shared resource (the human's browser, Commons, a FamilySearch film, a protected site). Lines left by finished or dead agents block new work and mislead — free them.
- **Keep-awake.** A computer that falls asleep breaks a long run in the middle. Before a run over 30 minutes ask the human to turn keep-awake on; a run that broke off continues from its last interim block.

## Before a task

- **Search your own files first.** Never write a task from memory of the conversation. Search the findings log, persons file, sources and hypotheses for the topic, and the already-read list by the reference, the surname and the place; paste the output itself, not "run the script". An agent that spent hundreds of thousands of tokens rediscovering what already lay in a file is the coordinator's failure, not the agent's. In one study repeats happened even with the script, because the coordinator re-read an act himself without running it.
- **Targets and who-is-who.** The agent needs the list of target surnames with their variants and the short who-is-who lines for the people in the question; otherwise it either misses a relevant variant or "finds" a namesake.
- **Variants listed, none excluded.** A brief that says "not X" for a spelling makes the agent skip the right record (see `surname-variants-cyrillic-cursive`).
- **Comparison table for two or more candidates.** Without it agents pick "the best candidate" in prose and the others are silently dropped; "the only one left" is valid only for the indexed or read set.
- **Type and model by task.** Bulk mechanics (downloads, statistics, OCR grep, volume maps, catalogue checks) — a cheap model; a reading a conclusion rests on and any judgement — not a cheap one. A cheap model tends to give up at the first technical error (429, a wrongly guessed address) and write "contact the archive" — spot-check such zeros.
- **Tools of the type.** An agent type without browser or page-scripting tools cannot do a browser task: in one study an agent without a scripting tool spent about 290 calls reading a database page by page. Without the needed tools the agent stops and asks for a decision; it does not improvise through system automation or the clipboard.
- **Browser and sites.** At most 2 agents in the human's browser, on different sites, each in its own tab; one executor per protected site; one agent per FamilySearch film (the viewer's frame position is shared by all tabs of one account); at most 2 on Commons, each logging its stop frame.
- **Limits and interim blocks.** A limit from the one table; "every 30 minutes append an interim block to your report file" — so a broken run can continue and the coordinator can see progress.
- **"Do not launch agents yourself."** In one study an agent told to "continue your topic" launched 7 more agents on its own; even after a plain-text threshold its subordinates kept multiplying (7 → 12 → 17). Now every task where the volume may look too large says: do not launch agents; if the volume is too large, return a plan and stop. Large fan-outs are planned by the coordinator before launch. If a fan-out happened anyway, do not cut it off midway — record the incident and keep that branch under control.

## When a report arrives

- **Crop at native resolution.** Agents see what they expect; a reading confirmed from a low-resolution preview has turned out to be another surname at full resolution. For a conclusion — the embedded image or a scan of at least ~1920 px, with the deciding cells in the crop.
- **A zero only with coverage.** What was looked through, what was not, why; refusals (captcha, 403/429) make a zero meaningless.
- **Record at once as "prelim.".** The find goes into the findings log immediately, with "What helped" and "Where else to look"; the status stays "prelim." until the fact-check. The scribe carries it through the persons file, hypotheses, who-is-who, queue and trees the same way — not "later at the audit".
- **Separate fact-check when kinship changes**, given the frames and crops, not the coordinator's verdict.
- **"Not ours" → "no link found".** A branch is called unrelated only on a document; otherwise it is an open question.
- **Before "proven".** The search was reasonably exhaustive; the source is quoted exactly with its reference; three identity signs agree from different documents (given name + patronymic; birth year in ≥ 2 documents, ±2–3; place + estate; the surname is extra, an index line is not a sign; two of three — a strong version); contradicting data are dealt with explicitly.

## Closing a direction

- **Two layers.** The outcome is both a fact with an archival reference for the tree and a ready paragraph a relative can read without loss of meaning. If the paragraph cannot be given to a non-specialist, it is not ready.
- **Online tree.** 🟢 as facts; 🟡 only as a marked version with a reference; ⚪ and hypotheses not in the tree; changes only after the human's explicit yes (see `online-tree-reconciler`).
- **Rewrite the stop-point file** so the next session starts from the decision, not from memory.

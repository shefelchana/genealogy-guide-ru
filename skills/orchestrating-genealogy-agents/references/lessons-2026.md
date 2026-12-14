# Lessons from practice (2026)

Moved from `../SKILL.md` in version 0.5.20 without changes. Dated lessons from one study; the general rules they produced are already in `../SKILL.md` and its checklist.

## Lessons of 25.11–05.12.2026
- **One browser agent at a time** in the researcher's browser: parallel agents reset each other's tab group. Run in parallel only agents without a browser (scans, files, open APIs).
- **Sites whose terms forbid bots:** no agent queries them. The coordinator builds a page of ready search links; the researcher opens them by hand; the coordinator reads only the tabs the researcher opened.
- **Stalled-questions review.** Give the question queue two columns: «Блокер проверен (дата)» ["blocker checked (date)"] and «Последний § досье» ["last dossier entry"]. Every week or two re-check every technical blocker (login, block, not digitised, site down): questions often stay open months after the blocker is gone, or were already answered elsewhere in the dossier.
- **Save order after each finding:** dossier → stop-point file → index → assistant memory → commit by file name. **Never `git add -A` / `git add .`** in a research folder where raw DNA files or match exports may lie; put raw genotype files in `.gitignore` from the start.

## Lessons of 05.12–06.12.2026
- **"What helped" for every finding.** Each finding gets a line naming the concrete step that produced it: which index, which cross-reference, full-resolution scan instead of a viewer screenshot, reading the act instead of the index row, a fuzzy OCR mask, a site filter by year and publication. For a refuted finding — what exposed the error ("the act gives another surname", "the same letter by the same hand on the spread looks different"). These lines accumulate into a reusable list of techniques that work on this material.
- **Keep the fact-check independent.** The coordinator once confirmed a surname reading from a low-resolution crop; the separate fact-checker, given the crops but not the coordinator's conclusion, did not reproduce it, and at full resolution the surname was a different one. Give the fact-checker frames and crops, never your verdict; when it does not reproduce a reading, lower the status until full resolution settles it.
- **An AI-generated index row is a lead (📇), not a fact.** Do not build kinship on it before the act itself is read (see `searching-archival-name`).
- **Re-read the "What helped" list before writing a brief** and copy the techniques that worked into the task template.

## Lessons of 08.12.2026
- **Status scale by identity signs:** 🟢 — three signs from different documents (given name + patronymic; birth year in ≥ 2 documents, ±2–3; place + estate; the surname is extra, an index line is not a sign); 🟡 — two of three, or one document; ⚪ — index only or hypothesis; 🔴 — withdrawn. Without a fact-check a new status carries «prelim.».

- **Two more roles: the scribe and the online-tree reconciler.** The coordinator writes the finding into the findings log at once, after checking the crop; the scribe (`genealogy-scribe`) carries it the same way through every other project file and builds comparison tables for lookalikes; the reconciler (`online-tree-reconciler`) compares the online tree (e.g. MyHeritage) with the documents and changes it only after the human's explicit yes.

- **Two or more candidates for one place** → a comparison table (columns in `verifying-genealogy-findings`), attached to the task in full; the agent fills it in instead of picking «the best».

- **At most 2 agents in the human's browser**, on different sites, each in its own tab; no more than 3 narrow agents in parallel overall.

- **Sleep (08.12.2026):** before a run longer than 30 minutes ask the human to turn on keep-awake (or use the desktop app's keep-awake request tool, if offered); no `caffeinate` without their yes. A run that broke off continues from the last interim block, not from zero.

- **Stop rule (06.12.2026):** five negative sources with coverage in a row on one question → status «⏸ waiting for the archive» (a «paused» block in the queue); do not propose it again until a new source appears.

- **One limits table** for all roles (roles only refer to it): light-mode task ≤ 80 calls / 60 min; continuous archive reading ≤ 250 / 60 min per visit; databases ≤ 150 / 45 min; plan ≤ 40; criteria ≤ 20; admission ≤ 15; verdict, audit or overview ≤ 120 / 30 min; scribe ≤ 80.

- **Give the agent type the tools the task needs** (browser, page scripting for tile downloads and full exports): without a scripting tool one agent spent ~290 calls reading a database page by page.

## Lessons of 12–13.12.2026
- **Tab hygiene for browser agents.** Each agent opens a new tab and navigates only with that tab's id. A `navigate` without a tab id can load into the researcher's anchor or status tab and wipe it.
- **Questions to relatives before findings** (see `verifying-genealogy-findings`): a letter that carries both gives no independent confirmation.

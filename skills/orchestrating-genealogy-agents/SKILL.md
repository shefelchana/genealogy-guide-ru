---
name: orchestrating-genealogy-agents
description: "Coordinates several AI agents in a family-history search: assigns roles (coordinator, reader, mechanic, web researcher) and maps them to the seven-role team, runs one iteration at a time, splits work by site (one site, one executor), writes a verifiable brief from a template, accepts results only after checking each find against the scan, control record, coverage log and site error codes, and handles failures (captcha, 403/429, silent agents); a four-point coordinator's checklist. Use whenever work is delegated to agents, e.g. \"run the agents\", \"the agent returned a report\", \"check what the agent brought\". Not for solo searching or project files (use organizing-genealogy-research), not for choosing the next route (use search-logic-navigator), not for logging running agents at session end or checking them after a break (use research-session-handoff). Also triggers on Russian requests: «запусти агентов», «распараллель чтение», «поставь задачу агенту», «агент вернул отчёт», «проверь, что принёс агент»."
---

# Working with several AI agents in a genealogy search

The main principle: **judgement belongs to the coordinator and the human; volume belongs to the agents.** An agent can quickly leaf through hundreds of frames, but it tends to see what it is looking for, and it does not know what has already been found. So the coordinator (you, the main session) prepares the task, checks every find yourself, and records the outcome. The agent reads and reports.

## Roles

| Role | What it does | What it does not do |
|---|---|---|
| **Human** — owner of the research | sets the goal; decides on kinship and on the tree; solves captchas; logs in to accounts; pays; sends letters | does not reread hundreds of pages by hand |
| **Coordinator** — the main session | holds the overall picture and the project files; formulates the question; sets tasks; **checks finds against the scan personally**; records the outcome; reports to the human | does not read whole volumes, but delegates them |
| **Reader agent** — mid-tier model | reads one volume, film or file; keeps a coverage log; sends quotations and crops | draws no conclusions about kinship; does not launch other agents |
| **Mechanic agent** — cheap model | downloads files; builds a volume map; counts pages; searches recognised text | does not read handwriting; does not judge content |
| **Web researcher agent** | searches the internet for guides, databases, reference books; compiles a report with links | does not edit project files other than its own report |

**Terms.** In all skills of this set "the researcher" means the human who owns the project. Agent roles always carry a qualifier: "archive researcher", "open-sources researcher", "web researcher agent".

## Two role schemes, one team

Light mode (the table above) is the default: one narrow task, the coordinator checks the crop. A round uses the seven-role team. They are the same jobs at two sizes; this table says who covers what.

| Job | Light mode | Seven-role team (round) | Skill for the team role |
|---|---|---|---|
| Decides on kinship and the tree; logins, captchas, payments, letters | human (the researcher) | human (the researcher) | — |
| Question, tasks, acceptance, findings log | coordinator | coordinator | this skill |
| Plan: context, hypotheses, which documents must exist; summary | coordinator | historian-genealogist | `genealogist-historian` |
| Reading files and scans | reader agent (+ mechanic for downloads and volume maps) | archive researcher (may hand mechanic tasks to a cheap agent) | `archive-researcher` |
| Databases, indexes, newspapers, reference books | web researcher agent | open-sources researcher | `open-sources-researcher` |
| Checking a find against the crop; verdict | coordinator checks the crop personally | fact-checker (criteria before, verdict after) | `genealogy-fact-checker` |
| Watching the process | coordinator's checklist (below) | supervisor (gate review and audit) | `genealogy-supervisor` |
| Carrying a finding through all project files | coordinator | scribe | `genealogy-scribe` |
| Online tree matches the documents | the human edits the tree | tree reconciler (list first, edits only after the human's yes) | `online-tree-reconciler` |

If a team skill is not installed, its job falls back to the light-mode column.

## The cycle of one iteration

Do the steps in order. Skipping any step costs more later than the step itself.

1. **Question.** One question, with an answer criterion and a time limit. For example: "find, in the birth register of town N for 1868, the children of father X; the answer is the entry number and a quotation; limit — two passes".
2. **What is already known.** Find everything in the project files by surname, place and given name (`grep` through the findings log, persons file, hypotheses, source register, search log). Without this the agent rediscovers what is already found and wastes hundreds of thousands of tokens.
3. **Source.** Where the answer can be: place → archive or database → volume, film, frames.
4. **Index.** Is there an index or full-text search? Do the cheap check first, continuous reading afterwards.
5. **Task.** From the template in `assets/task-template.md`.
6. **Reading.** The agent reads, updates its log after each batch, and sends finds.
7. **Verification.** The coordinator opens every frame personally (see "Accepting the result").
8. **Recording.** Immediately: findings log, persons file, hypothesis status, a line in the search log.
9. **Decision.** For the human: confirmed, weakened or withdrawn, and what next.

## How to divide the work

- **One agent — one source**: a volume, a film, or a newspaper for one year. Agents cannot cope with broad tasks such as "go through 8 libraries". Give one or two sources and require a log entry after each.
- **One site — one executor at a time.** Sites protect themselves against frequent requests. Three agents on one site will all get a captcha within half an hour, and work stops for everyone.
- **Sites without a CAPTCHA can be parallelised in moderation.** On Wikimedia Commons no more than **two agents at once** (more brings 429 on the image host), and each writes in its log the frame where it stopped, so a relaunch continues instead of starting over. archive.org and local PDFs — freely. A large volume may be split by frames between 2–3 agents only if the files are already downloaded or the sources are on different sites.
- **FamilySearch: the viewer needs the person's login** — a sign-in page means "a human is needed", not a zero. **One agent per file (film, DGS).** The viewer's frame position is shared by all tabs of one account: a second agent on the same film moves the first one's frame, and the first reads the wrong page.
- **Split a volume by its map, not by its caption.** A file captioned as one list may be a compilation (several places, supplementary lists, attachments). Build the map by section headings first (`reading-archive-scans`, "Volume map"), then give each agent a frame range "per the map".
- **Cheap checks first, continuous reading after.** An index or full-text search sometimes answers in a minute a question that reading would spend an hour on.
- **Divide long work into parts of 15–45 minutes.** A short result is easy to verify and continue; "everything overnight" is not.
- **Plan parallelism yourself before launch.** Do not count on the agent asking permission along the way.

## The task for the agent

**Decision first, tasks after.** Begin your answer to the human with one line: what you are launching now, what you are postponing (and why — captcha, login, a human is needed), and what you need from them. If data is missing for a control record or a film number, ask briefly before writing tasks with gaps.

**Your own tree first.** Before a task "find the parents of X", read the researcher's own online tree (MyHeritage, Geni, FamilySearch, Ancestry) for all relatives of X and put an extract into the task: names, dates, places, marked "entered from family accounts". Otherwise agents spend days on what is already written down, and a database candidate is never tested against the family patronymic (`verifying-genealogy-findings`, "Your own tree, the patronymic, printed text").

Take the template `assets/task-template.md` and fill in every section. If a section is skipped, the report usually cannot be verified. Mandatory lines:

- **Already known** — verbatim, with archival references, and a list of **ruled-out lookalikes** (namesakes already excluded). Attach the project's namesakes table (`WHO-IS-WHO.md`; in a Russian-language project `КТО-ЕСТЬ-КТО.md`), if there is one. Do not hand over large logs whole — only excerpts relevant to the question.
- **Control record** — a record that certainly exists in this source. The agent finds it first. If it is not found, or read differently, then the reading is broken, not "the person is absent".
- **"Write only what you see"**; for each hit, the frame, entry number, verbatim quotation and crop; mark anything uncertain with "(?)".
- **Coverage log** after each batch: "frame → entries No. …". Without it "not found" means nothing, and interrupted work cannot be continued.
- **Pace** as a number, for example "no more than one frame per 10 seconds, a break every 30 frames". Example figures (October 2026): on FamilySearch a captcha appeared after roughly 45–150 opened frames (most often around 130 in 40 minutes; earlier as time goes on).
- **On a captcha or block — stop, click nothing, report.**
- **First line of the report: `NEW PERSONS: N`**, zero written as a word. What is not asked for does not grow. When search tasks keep returning addresses but no new people, assign a volume to read through ("write out everyone"), not another question.
- **"Do not launch other agents. If the volume is too large, return a plan and stop."** Without this line an agent may launch a dozen helpers on its own and multiply costs.
- **Its own folder and its own browser tab** for each agent.

## A fleet of parallel agents

When several background agents run at once, read `references/parallel-agents.md` first. The short version: one pass through a source for all target surnames (`TARGETS.md`), a journal of what was read (`READ-LOG.md`), resource locks (`BUSY.md`), an interim report every 30 minutes into the report file, check that agents are alive before saying they run, keep crops of the decisive lines, never exclude a spelling in a task, and give the agent a whole volume when search tasks stop bringing new people.

## Choosing the agent and the model

| Task | Who | Model tier |
|---|---|---|
| Download pages, volume map, search of recognised text, check a reference code in an inventory | mechanic | cheap (e.g. Haiku) |
| Read and transcribe one scan or one volume | reader | mid-tier (e.g. Sonnet) |
| Reconcile contradictions, decide on identity, merge reports, write the summary | coordinator | strong, the model of the main session |

Do not give the mechanic a judgement task, and do not give a strong model a download. A cheap model often gives up at the first error (429, wrong address) and writes "contact the archive" instead of finding a workaround. Spot-check its quick negative result that took few actions.

## Accepting the result

Go through all items before writing "found" or "not found".

1. **Open every find yourself** at the frame indicated and compare the quotation letter by letter. Agents see what they expect. Sometimes the word «…скій мещ.» (…sky meshch., i.e. "…sky townsman") means a townsman of a shtetl, not a surname. Sometimes the wanted surname is "read" inside another word. Sometimes there is a reference to an "already deciphered entry" that does not exist.
2. **Control record**: did the agent find it, and read it correctly.
3. **Coverage**: what was read, what was skipped, where there are duplicate shots and gaps in numbering.
4. **A zero during site refusals is not a zero.** Ask or check the log: were there captchas, 403/429 responses, dropped connections. A mass pass in which all responses were access errors will return "0 finds", and that means nothing.
5. **Do not take footnotes on trust.** If the agent refers to a document, find that document.
6. **Record immediately**: the find (archival reference, address, quotation, confidence, "verified against the scan: yes") in the findings log and persons file; the hypothesis status; a line in the search log, including an empty result with its coverage.
7. **Report to the human briefly**: what was confirmed, what was not, what awaits their decision.

**Mass transcription (hundreds of entries) is accepted on the model of the mandatenamechanges.org project** (19,043 name changes in the "Palestine Gazette", recognised by Gemini; author Philip Trauring, per a write-up [unverified]): recognition → automatic checks (specific to each source and set in advance; for us, for example, the name is in the name dictionary, the age is within plausible limits, the number of entries on a page adds up) → only **entries that passed the checks go into the table, each with a link to the exact scan page**; the rest are handled by hand or marked "unverified". The classification rule (for example, "Hebraised or not") is transparent, written in words, and checked against the earlier result. Into the tree goes only an entry with a link to the frame.

A detailed table of failures and what to do about them is in `references/failures.md`. Read it when an agent is silent, returned a strange zero, got a captcha, or when costs rose unexpectedly.

## Changing a skill or a brief

- Test every version on **one fixed set of real cases**: typical, hard (namesakes, poor scans, spellings) and **must-refuse** (login, captcha, payment, forbidden scripting, living people). Do not adjust the reference to the model.
- **Critical errors block the version**: invented reference, "not found" without coverage log, a variant ruled out by spelling alone, bypassing a login or captcha, a relative's or living person's name in public text.
- Check in a **separate session** from the one that wrote the change; use a second model for disputed finds.
- Keep a **pilot journal** (agent report + researcher's verdict) and refine from it. One task — one skill: remove the old copy when the new one is installed.

## What only the human does

Captchas, logging in to accounts and passwords, payment, sending letters and messages, decisions on kinship, and edits to a publicly visible tree. An agent that meets such a step stops and informs the coordinator. The coordinator tells the human exactly what to do and where: which tab, which site. Do not paste passwords, cookies or keys into tasks or files.

## Safety of the human's computer

The full rules with the case behind them are in `references/safety.md`; put them into every task. The core: **no suitable tools — stop** and write "a human decision is needed"; no system scripts that control other applications, no system screenshots, no clipboard, no browser profile or cookies, no other people's tabs; an agent with a browser works only in its own new tab and stops at a captcha or re-login; a task that breaks a site's terms stops with a verbatim quote of the terms; no personal data of the human in network requests, and an honest tool User-Agent. When accepting a report, check "did not bypass" and "did not touch" against the actual tool calls.

## Coordinator's checklist

A short list to run through at four moments; the reasons and real cases behind each line are in `references/coordinator-checklist.md`.

**Start of a round or session.** Read the stop-point file first; check the agent list and report files before saying "running". One active goal — a question with an answer criterion; the rest goes to the question queue. Five negative sources with coverage in a row on one question → "paused, waiting for the archive". Free lines of the lock table held by finished or dead agents. A run over 30 minutes → ask for keep-awake.

**Before a task.** Search your own files for the topic and the already-read list; paste the result verbatim with "already done in §§ …: do not repeat". Attach the target surnames and the who-is-who lines; a control record; spelling variants listed, none excluded. Two or more candidates for one place → the comparison table. Agent type and model by task; the type has the tools the task needs. At most 2 agents in the human's browser, one per site, one per FamilySearch film; mark the lock table. A limit from the one table; an interim block every 30 minutes; the line "do not launch agents yourself — if the volume is too large, return a plan and stop".

**When a report arrives.** Open the crop of every find at native resolution. A zero only with a coverage log; a quick zero from a cheap model, or one ending in "contact the archive" — spot-check. The find goes into the findings log at once as "prelim.", with "What helped" and "Where else to look"; the scribe carries it through the other files; a change of kinship or identity → a separate fact-check. "Not ours" → "no link found". Before "proven" — three identity signs. Free the agent's line in the lock table.

**Closing a direction.** A record "closed, because…"; two layers — the fact with the archival reference and a ready paragraph for relatives; the online tree gets 🟢 as facts, 🟡 only as a marked version, and changes only after the human's yes; rewrite the stop-point file.

## A team of seven roles and the round

For a question that needs several sources and independent checking, run a round with the seven-role team (map of roles in "Two role schemes, one team" above). The pipeline:

```
00-question (coordinator) → 01-plan (historian) → 00-criteria (fact-checker) → gate review (supervisor)
→ 02-archive ∥ 03-open sources → 04-fact-check → [recheck, no more than one loop] → 05-summary (historian)
→ audit (supervisor) → project files (coordinator)
```

Do not launch a team if the answer is 1–3 frames or a book of a dozen pages — open it yourself. Criteria before the search, gate review, limits per agent, one run per round folder, coverage by name and processing the summary: `references/team-round.md`.

## Costs

- Limit parallelism by sites, not by desire: three agents on three different sources is good, three on one is bad.
- Give mechanics to the cheap model, reading to the mid-tier, keep judgement for yourself.
- Put a time limit on each line of work and a stop condition written in advance.
- If an agent has nevertheless multiplied without asking, do not cut the work off midway: the loss from cutting off is often greater. Record the case, fix the task template, and keep that branch under control.

See also the skills: `organizing-genealogy-research` (course of work when there are no agents), `verifying-genealogy-findings` (when a find is proven), `research-session-handoff` (how to save the agents' state between sessions), `search-logic-navigator` (what to do at a fork).

## Lessons from practice

Dated lessons (25.11–13.12.2026: browser agents, sites that forbid bots, already-read lists, comparison tables, tabs of agents and more) are in `references/lessons-2026.md`. Read them when a rule in this skill seems strange: the case behind it is there.


# Skills for Claude: what exists and how to install

What this section covers: which ready-made skills are in this guide, when each one triggers, and how to install them in Claude Code or in the Claude app.

> **All skills are written in English** (each description also lists Russian trigger phrases). Claude reads the skills regardless of your language and answers in the language you write in (English, for example). The installation instructions below are the same for everyone. The skill names and the links in the tables are the same as in the Russian guide; the descriptions in the tables are translated for you.

A **skill** is a folder with an instruction file `SKILL.md` (and sometimes reference files, templates, scripts). Claude loads a skill by itself when a task fits its description: you write "read this scan of a metrical book", and the scan-reading skill is brought in, with all its techniques and traps. The skills repeat the method of this guide in a form convenient for AI.

---

## 1. Which skills exist — by route step

**Starting and organising the work**

| Skill | When it triggers |
|---|---|
| [`genealogy-intake`](../../../skills/genealogy-intake/SKILL.md) | the first conversation, no project files yet: "I want to find my ancestors", what is known, the goal, files, the first question and a plan |
| [`organizing-genealogy-research`](../../../skills/organizing-genealogy-research/SKILL.md) | the course of work in a project where files already exist: one question, a search of your own files, recording finds, "proved?", closing a direction |
| [`search-logic-navigator`](../../../skills/search-logic-navigator/SKILL.md) | forks in the search: "not found", many namesakes, the index disagrees with the scan, a dead end |
| [`orchestrating-genealogy-agents`](../../../skills/orchestrating-genealogy-agents/SKILL.md) | the work is handed to agents: a task from the template, pace and CAPTCHAs, accepting and checking reports; a team of five roles and the round; the safety of the person's computer |
| [`research-session-handoff`](../../../skills/research-session-handoff/SKILL.md) | end of a session, context compaction, resuming after a break: "save everything", "continue from where we stopped", the "Continue from here" file |

**Place and source**

| Skill | When it triggers |
|---|---|
| [`identifying-places`](../../../skills/identifying-places/SKILL.md) | find a shtetl or village, its uezd and guberniya for the year needed, changes of borders and names |
| [`tracing-family-moves-and-registration`](../../../skills/tracing-family-moves-and-registration/SKILL.md) | when and why a family moved: registration ≠ residence, duma passports, transfer files, two date windows from the documents |
| [`ukrainian-archives-on-commons`](../../../skills/ukrainian-archives-on-commons/SKILL.md) | files of Ukrainian archives on Wikimedia Commons and inventories on Wikisource (Вікіджерела) |
| [`requesting-records-from-ukrainian-archives`](../../../skills/requesting-records-from-ukrainian-archives/SKILL.md) | a request to a Ukrainian archive after the online checks: exact references, "no search needed", the price list, paying from abroad, a template and a case-list table |
| [`soviet-era-records`](../../../skills/soviet-era-records/SKILL.md) | war, evacuation, the siege, repression, Soviet ZAGS |
| [`researching-holocaust-fates-ukraine`](../../../skills/researching-holocaust-fates-ukraine/SKILL.md) | family fates in occupied Ukraine 1941–1944: Yad Vashem (the page and its submitter), Yahad map, ChGK acts, post-war lists, yizkor books, landsmanshaft monuments, evacuation |
| [`tracing-emigrants-to-origin`](../../../skills/tracing-emigrants-to-origin/SKILL.md) | from US and European documents to the shtetl |
| [`searching-pogrom-records`](../../../skills/searching-pogrom-records/SKILL.md) | pogroms of 1918–1922 (from the end of 1917): victim databases, aid recipients, orphans, refugees |
| [`researching-jewish-cemeteries`](../../../skills/researching-jewish-cemeteries/SKILL.md) | where someone is buried, burial databases, reading a gravestone, converting a Jewish date |

**Index and database search**

| Skill | When it triggers |
|---|---|
| [`using-community-surname-indexes`](../../../skills/using-community-surname-indexes/SKILL.md) | a surname index first (the Jewish Roots forum, JewishGen, JGFF), then page-turning; a register of unread sections |
| [`searching-jewishgen`](../../../skills/searching-jewishgen/SKILL.md) | JewishGen databases: search, row limit, reading fields, going to the scan |
| [`searching-familysearch-films`](../../../skills/searching-familysearch-films/SKILL.md) | FamilySearch films: catalogue → film → frame, boundaries of books, pace and CAPTCHAs |
| [`searching-yandex-archives`](../../../skills/searching-yandex-archives/SKILL.md) | Yandex "Archive Search" (Поиск по архивам): operators, spellings, how to read a result |
| [`searching-archival-name`](../../../skills/searching-archival-name/SKILL.md) | archival.name: inventories, the 1897 census (including natives of a town living elsewhere), 1926 family cards, pogrom relief; manual search only under the site terms; coverage first, quotas (about 9 searches a day without sign-in), the asterisk, `w=` in the 1897 census, census roles, the false zero of a 429 answer |
| [`searching-nli-jewish-press`](../../../skills/searching-nli-jewish-press/SKILL.md) | Jewish newspapers in the National Library of Israel |

**Scan and reading**

| Skill | When it triggers |
|---|---|
| [`reading-archive-scans`](../../../skills/reading-archive-scans/SKILL.md) | read digitised files, assess scan quality, enhance faded ink, map a volume |
| [`tracing-revision-records`](../../../skills/tracing-revision-records/SKILL.md) | go back in time through the revision lists of 1795–1858 |
| [`reading-galician-jewish-records`](../../../skills/reading-galician-jewish-records/SKILL.md) | Galician Jewish records 1784–1939: children under the mother's surname ("unehelich"), a father named "by the mother's statement", the post-1877 column with the mother's parents, where the books are (AGAD, Gesher Galicia, FamilySearch) |
| [`bessarabian-jewish-records`](../../../skills/bessarabian-jewish-records/SKILL.md) | Bessarabia under three regimes (Russia; the south under Moldavia/Romania 1856–1878; Romania 1918–1940): the National Archive of Moldova, Romanian archives, FamilySearch, Bessarabia SIG databases; list types and the «former number»; registration ≠ residence, late marriage records, lookalike women of one name |
| [`surname-variants-cyrillic-cursive`](../../../skills/surname-variants-cyrillic-cursive/SKILL.md) | how else a surname could have been written: ф/р/т in cursive, о/а and е/и vowels, an inserted т, endings, doubled letters, Hebrew; the rule "never exclude by spelling" (⚪ [variant?]), same-hand comparison, the `variants.py` script with regexes |
| [`reading-hebrew-yiddish-sources`](../../../skills/reading-hebrew-yiddish-sources/SKILL.md) | gravestones, the Hebrew part of metrical records, signatures, Yiddish newspapers |
| [`dating-old-photos`](../../../skills/dating-old-photos/SKILL.md) | date an old photograph by its mount, clothing, studio |
| [`interpreting-jewish-family-photos`](../../../skills/interpreting-jewish-family-photos/SKILL.md) | what a Jewish family photograph says about the way of life and the occasion |

**Checking and result**

| Skill | When it triggers |
|---|---|
| [`verifying-genealogy-findings`](../../../skills/verifying-genealogy-findings/SKILL.md) | check a find, understand whether "not found" means anything, try spellings, full-text search |
| [`reconstructing-family-clusters`](../../../skills/reconstructing-family-clusters/SKILL.md) | you found a father and children — assemble a package of documents on the family and sort out namesakes |
| [`dna-matches-endogamy`](../../../skills/dna-matches-endogamy/SKILL.md) | analysing DNA matches under endogamy |
| [`dna-matches-across-platforms`](../../../skills/dna-matches-across-platforms/SKILL.md) | matches on several sites when the origin is mixed |
| [`choosing-dna-test-by-country-and-goal`](../../../skills/choosing-dna-test-by-country-and-goal/SKILL.md) | which DNA test to buy by country and goal |
| [`dna-raw-data-backup-and-transfer`](../../../skills/dna-raw-data-backup-and-transfer/SKILL.md) | raw DNA files: keep and transfer |
| [`y-and-mtdna-lineage-testing`](../../../skills/y-and-mtdna-lineage-testing/SKILL.md) | Y-DNA and mtDNA: the direct lines |
| [`citizenship-by-descent-dossier`](../../../skills/citizenship-by-descent-dossier/SKILL.md) | assemble a chain of documents for citizenship by descent |
| [`writing-family-history`](../../../skills/writing-family-history/SKILL.md) | turn finds into a readable text for relatives |
| [`building-research-showcase`](../../../skills/building-research-showcase/SKILL.md) | one interactive page from the project data: catalogues, tree, map, DNA, comparisons |
| [`building-research-catalogs`](../../../skills/building-research-catalogs/SKILL.md) | source and people catalogues, a person profile, a document library |
| [`building-evidence-matrix`](../../../skills/building-evidence-matrix/SKILL.md) | documents disagree: a matrix of versions and a verdict with a level |
| [`rendering-family-tree`](../../../skills/rendering-family-tree/SKILL.md) | pedigree chart, line ladder, places for the map |
| [`checking-dna-against-tree`](../../../skills/checking-dna-against-tree/SKILL.md) | ethnicity estimate against the tree, checking an origin legend |

The full list with descriptions is in [skills/README.md](../../../skills/README.md) (the list is in Russian; the skills themselves are in English).

Besides skills, the [agents/](../../agents/archive-mechanic.md) folder holds two helper agents for Claude Code: `archive-mechanic` (mass mechanical work with scans) and `archive-transcriber` (careful reading of one document).

## 2. How to install

**Claude Code — as a plugin (skills and agents at once).** In Claude Code type:
```
/plugin marketplace add shefelchana/genealogy-guide-ru
/plugin install genealogy-guide-ru@genealogy-guide-ru
```

The second command opens the plugin's card in the `/plugin` menu, where you confirm the installation. Plugin updates do not arrive by themselves: turn on auto-update in `/plugin` → Marketplaces or update with the command `/plugin marketplace update genealogy-guide-ru` (code.claude.com/docs, "Host and maintain a marketplace").

**Claude Code — manually.** Copy the folders from `skills/` into `~/.claude/skills/`, and the files from `agents/` into `~/.claude/agents/`.

**Claude.ai and the Claude app.** On paid plans (Pro, Max, Team, Enterprise) the plugin can be added there too: the menu Customize → Plugins → Add → Add marketplace, then the repository address `shefelchana/genealogy-guide-ru`. A single skill can also be uploaded without the plugin: zip the whole skill folder (a ZIP with a folder containing `SKILL.md` inside) and add it in Customize → Skills; skills need code execution to be enabled (support.claude.com, the articles "Use plugins in Claude" and "Use skills in Claude"). Scripts from the `scripts/` folders may not run in the web version (for example, without network access) [unverified].

**Other assistants (Gemini, ChatGPT and others).** Skills are ordinary text files. You can attach the `SKILL.md` of the skill you need to the conversation, or give a link to it, and ask the assistant to work by that instruction.

## 3. Limitations

- Skills do not pass CAPTCHAs and do not log in to accounts — a human does that.
- Skills do not suggest a letter to an archive instead of searching: online routes first. A letter is addressed to a specific archive and quotes the exact archival reference; the decision and the sending are the human's; AI will help to compose the text if you ask ([Requests and letters](../2-reference/20-requests-letters.md)).
- Sites change: the techniques were checked in September–October 2026.

---

**See also:** [AI tools](05-ai-tools.md) · [Working with agents](03-working-with-agents.md) · [Instructions for an AI agent](../../AGENTS.md)

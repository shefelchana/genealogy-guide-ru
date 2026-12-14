---
name: verifying-genealogy-findings
description: >-
  Establishes whether a genealogical finding actually holds — ranks sources by evidential weight, states the four conditions a negative conclusion must meet, searches surnames across period spellings and alphabets, queries free full-text corpora, keeps a register of family legends broken into separate claims, sorts namesakes into a table before linking generations, asks who the informant was, and briefs a research agent so its report is verifiable rather than merely plausible. Use when the user asks "is this finding reliable?", "can I trust this record or family tree?", "does 'not found' mean anything?", "how do I search a surname spelled many ways?", or when confirming or rejecting a family-history claim, or coordinating agents on archival research. Not for the formal verdict inside a team round (use genealogy-fact-checker). Also triggers on Russian requests: «проверь находку», «доказано или нет», «что значит „не найдено“», «тёзки», «один и тот же человек?».
---

# Standard of proof in genealogy

## The script

**`scripts/fulltext.py`** — full-text search on `genealogyindexer.org` (2.24 million pages of directories, address calendars, memorial books, name lists of First World War casualties; no login). Run it, do not read it.
```bash
python3 scripts/fulltext.py Фейгель --scope podolia
python3 scripts/fulltext.py Розенберг --scope any --match ocr --collection military
```
Regions: `podolia kiev volhynia ukraine galicia russia empire any`. Modes: `regular`, `dm` (Daitch-Mokotoff), `ocr`.
The query string goes to the site as is, so the site's own syntax works (per the site's manual): `'"surname name"~4'` — both words within four words of each other in any order; `'surname {1890-1917}'` — year filter; `{d82,y17}` — collection codes; `*` — only in `regular` mode. The site keeps growing: repeat a negative search after new additions. (Search in Cyrillic: Russian directories are recognized in Cyrillic, so the Russian spelling is what is searched.)

## Hierarchy of sources

Primary document (scan of an archival file, or an original of the time held by relatives, including a photo of it) → printed directory of the period → later family notes and oral account → pointer, index, database → someone else's tree.
**An archive and a document are always above an entry in a tree and above family memory.** Someone else's tree is not a source but someone else's hypothesis.
⚠️ The hierarchy ranks carriers, but what decides is the specific document and the specific field. An original held by relatives (ZAGS certificate — Soviet civil registry —, passport, certificate) is not lower than a scan and is higher than a directory. Fields within a document are not equal: an age stated by the person himself is weaker than a date from a metrical record, though both stand in a primary document.
⚠️ **Encyclopedias, Wikipedia and published biographies rank below a metrical record and a census**, especially in the "place of birth" field: they often give the place of registration (*pripiska*) as the place of birth, and understate the number of children (the authors did not know of infants who died). An entry in a pre-revolutionary dictionary may have been paid for by the subject himself. Nadya Lipes, who compared such biographies with metrical records and censuses, considers errors in places of birth very common — this is a practitioner's opinion, not a statistic.
⚠️ **An AI chat's answer without a reference to a specific record is not a source**, even if it sounds like "recorded in the documents". First find the record, then believe it.
⚠️ **An index line without its image** (someone else's census table, a transcription) is ⚪ alone and **at most 🟡** with independent support; write "image not found". Accepting it as a working version is the researcher's decision, recorded with a date.

## Age arithmetic

Ages in documents shifted not only at random — there were reasons, and they can be tested by calculation.
· **Conscription.** Under the 1874 statute, those who had turned 20 by 1 January of the draft year were called to the lottery; not all served by lot, and the term of active service was 6 years (later shortened). If it is known that a man married after service, the marriage is not earlier than about age 26 — this tests the birth year when there are no metrical records for the year you need. Sons were both aged and made younger because of the draft.
· **Marriage.** A bride younger than the permitted age was not married, so her age was **inflated**.
· **NKVD questionnaires and other Soviet questionnaires:** the ages of children given by relatives are sometimes wrong.
· **Census against legend.** A family date "eldest son born 1895" is refuted by the 1897 census, in which the mother is 18 and unmarried. Check the legend against the parents' ages in the nearest census.

## Namesakes and the informant

· **Namesake table before linking generations.** Before deciding that a record of "Yankel son of Hersh" in 1850 and one in 1875 are the same man, write out **everyone** with that name in that place and those years (revision, census, tax lists), each with his own timeline. Resolve gaps and overlaps first, then link generations. If something "does not look right" (a father younger than his son, a marriage far from home), it most likely is wrong. Source: S. Skilton, RootsTech 2025, "Same Name, Different Person: Effective Record Sorting".
· **Who gave the information?** Even on a genuine scan the facts may be second-hand: on a death certificate the age and parents come from a relative, in a metrical death record from whoever reported the death. The informant is rarely named but can be inferred from the law and practice of the period. Ask for each key field: "who most likely supplied this, and could they know it?" A death age given by a grandchild weighs less than a birth record. Source: A. Childs, RootsTech 2025, "Extracting Evidence: Strategies for Analyzing Genealogical Sources".

## Negative conclusion

⚠️ **An index is not proof.** A verified case: a person is on the list at frame 502 and is absent from the alphabetical index of his own section. By JRI-Poland's experience, the annual indexes to metrical records are correct about 90% of the time: some records did not make it into them, some surnames were misread. Two more checked cases (a JewishGen revision-list index, November 2026): an index row gave one surname where the image reads a different one, and a "second copy" of a revision listed in the index turned out to be the same file with the same lost pages. Open the image for every key row; how to get from a JewishGen row to the film frame — `searching-jewishgen`.

**"Not found" has force only if four things are stated:**
1. the source and its exact limits — the file, the pages, what exactly was viewed;
2. the list of spellings searched;
3. the search mode — exact, phonetic, page by page;
4. whether the index or the file itself was viewed.

An empty result is a full result if the coverage is named: it saves the next attempt weeks. But "searched and did not find" is a report on work done, not evidence: it proves only absence inside a document where the record was bound to be.

⚠️ A negative result is often **meaningful** if you understand how the source is built. Example: a surname is not in the list of rural settlers — because the family was urban and could not have got there. That is not a gap but a confirmation.

Three more checks before saying "there is no book" or "there is no record":
· **A shtetl's books are sometimes bound into the books of neighbours.** JRI-Poland found the "missing" metrical records of Gowarczów inside the books of Ostrołęka (article by S. Diamond, Avotaynu, 2018) [from the search results], and the 1885 births of Nowy Targ inside the books of Krościenko [not verified]. Before writing "there are no metrical records of shtetl X for years Y", look through the books of neighbouring rabbinates and of the district town.
· **A database that keeps growing answers only for the date of the search.** The JewishGen Ukraine Research Division posts new records every month, and Genealogy Indexer adds collections. Record a negative result from such a database with the date (month) of the search and repeat it after uploads for the place you need.
· **The 1897 census survives by name almost nowhere**: the local copies were supposed to be destroyed, and only isolated uezds (districts) survived; for Bessarabia there are no name sheets in the National Archives of Moldova (paper by A. Chastina, IAJGS 2012). Absence from the 1897 census means almost nothing.

### Zeros built into the record system (08.12.2026)
- **"No document was expected" is a status, not a gap.** Jewish metrical books were mandated in 1835 and in practice began in the early 1840s (earliest surviving Bessarabian rabbinic books: 1842–43). For a person born earlier, no birth entry is expected — look in revisions, later acts that state an age, and (1848–1881) a rabbi's certificate of the time of birth issued on the word of three respected community members.
- **Certificates of non-registration existed.** A rabbi could certify that a birth "is not entered in the metrical books" — a missing entry was common, not suspicious.
- **Name the list type before "not in the revision":** revision / additional / alphabetical / special (e.g. men-only lists made for the draft) / common; some lists are men only or heads of households only.
- **A zero counts only for the community of registration (приписка).** A revision lists people where they are registered; a draft list of the 1870s lists men living in a town but registered elsewhere. Write which of the two was searched.
- **Three searches, not one:** phonetic (Beider–Morse: fewer false hits, may miss; Daitch–Mokotoff: broader), fuzzy string comparison, and given-name synonyms (sacred name ↔ vernacular, see `surname-variants-cyrillic-cursive` § 9). The coverage line names which of the three were run.
- **"Left" (выбыл) ≠ died:** it covers death, flight, change of estate, baptism, recruitment or cantonist service. Before 1859 communities handed over the unmarried, unskilled, poor and minors first — a boy who vanishes from a revision is a recruitment lead.
- **Legend "the surname was changed to escape the army":** test it against the law (1827–1892: a 300-rouble fine on the family, a reward for capture; from 1886 no transfer between draft districts). A renamed man did not become invisible; look for a boy of the same age entered in a neighbouring household of the same revision.

## Spellings of surnames

Spelling work has its own skill: **`surname-variants-cyrillic-cursive`** (variant map, misreadings in cursive, same-hand comparison, `scripts/variants.py`). The rules that matter for proof: **never rule out a form by spelling alone** (mark it ⚪ [variant?] and decide by father, place, age or household); search without the first letter in pre-revolutionary OCR; run through the vowel of the root; search in every language of the place; Beider-Morse for original European spellings, Daitch-Mokotoff for anglicized ones. When a namesake may be a relative (toponymic and occupational surnames, a unique scribe's error as evidence of common origin, the home of a surname from the earliest revisions, shtetl over surname in DNA trees): the full text is in the reference file below.

**`references/spellings-and-namesakes.md`** — Spellings of surnames.

## How to brief an agent

**Before the brief: search your own files.** Before calling a file "unread" or a finding "new", search the project **by the archival reference and separately by year, title and document type**. A checked case: a file read a month earlier was planned again, because its folder was named by year and title and a search by the reference found nothing; the agent repeated the work and reached the same conclusion. The same check applies before writing a find into the dossier: it may already be there under another name.

The report must be **verifiable, not plausible**:

1. **"Write only what you see."** Do not fill in, **do not carry names from the task itself into the report** if the agent did not see them. This is the main cause of invented finds: the agent reproduces what is expected.
2. **For every hit, an address and a quotation:** file, page, household number, exactly how the name is written, all ages and notes verbatim.
3. **Mark an uncertain reading "uncertain"** and explain what is in the way.
4. **A log of pages viewed** with ranges of numbers.
5. **Declare an honest "not found" a normal result** and explicitly forbid inventing.
6. **List lookalikes already checked, with the reason** each was set aside (other father, place, age, household) — never set a form aside in the brief by spelling alone; unchecked forms go in as ⚪ [variant?].
7. **Separate the files**: each agent gets its own subdirectory. Otherwise they overwrite each other's scripts in the middle of the work.
8. **Ask the agent to correct the brief.** A description of how the file is built, given in the brief, may be wrong; an agent who checked this and reported saves the work. A verified case: the brief claimed "odd pages are the male sex", but each page turned out to be a whole spread, and viewing "every other page" would have lost half the households.

⚠️ **Check not only the result but the source.** There was a case where an agent cited an "already deciphered record" that did not exist — and the content turned out to be correct. The footnote was invented, the fact genuine. Mark such places "unverified" rather than deleting them, and re-check against the original.

## Identity: three signs; a comparison table for lookalikes (06–08.12.2026)
- **Three identity signs, from different documents:** (1) given name + patronymic; (2) birth year agreeing in at least two documents (±2–3 years); (3) place + estate (community of registration and social estate). The surname is extra; an index line is not a sign. All three → 🟢 is possible; two of three → at most 🟡; index only → ⚪ (at most 🟡 with independent support).
- An age recomputed from the previous revision (the "per the last revision" column, 10/15/20 years back) is one measurement, not two or three.
- **Two or more candidates for one place → a comparison table, not "the best candidate" in prose.** Columns: candidate · name + patronymic (verbatim, document) · birth year — from how many documents · place + estate · family (parents, spouse, children) · children's and grandchildren's names (naming customs) · image or index only · what sets this one apart · what would rule out / confirm · status. Every record with initials or a patronymic only gets its own row against each candidate.
- **"The only one left"** is written only with coverage: "the only one among the indexed / among the households read".
- Briefing an agent on such a question: attach the whole table and the ruled-out lookalikes, and ask for the table filled in — not for "the best candidate".

## More checks, sources and lessons (in references)

Open the file when the situation matches the heading. Headings, so you know what is where:

**`references/more-checks-and-lessons.md`** — Your own tree, the patronymic, printed text; Military databases: three false zeros; Family legends: a register and breaking them into parts; Checking a surname reading against the Morse–Beider index; Resources; Lessons of 25.11–05.12.2026; Lessons of 08.12.2026; Lessons of 12–13.12.2026.


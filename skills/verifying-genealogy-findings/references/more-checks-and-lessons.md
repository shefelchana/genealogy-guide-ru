# More checks, sources and dated lessons

Moved from `../SKILL.md` in version 0.5.20 without changes.

## Your own tree, the patronymic, printed text

- **Read the researcher's own online tree first.** Before a search for someone's parents, read the researcher's tree (MyHeritage, Geni, FamilySearch, Ancestry) for that person, parents, grandparents and siblings. Entries made from family accounts are "according to …", not documents, but they are the starting point and the test for candidates. In one project several days went into choosing a database candidate for a grandfather's father while the researcher's own tree already held both parents with dates, the father's father and two siblings.
- **The patronymic tests a candidate.** The grandfather's given name fixes the father's patronymic; the mother's father's name fixes hers. A candidate with another patronymic drops to ⚪ even when name, village and generation match. A patronymic "inferred" from a group of namesakes in the village gives way to one from the family.
- **OCR of printed books is checked against the page image.** Digits (3/8, 1/7) and numbers written as words are misread, and websites retell the misreadings. Test with the source's own arithmetic (parts must add up to the stated total) and take figures for a text or table only from the page image. Mark unchecked figures "[check]".

## Military databases: three false zeros

- **A scripted query whose surname filter was not applied** returns a general page that reads as "zero". Run a control surname known to be in the database by the same route, and compare the result counts with and without the filter.
- **OBD Memorial sometimes returns an empty page shell** — header and menu, but neither a list nor "nothing found". That is "the instrument did not answer": repeat after a pause.
- **A clerk's typo can be the person**: a different vowel in the surname, with the right given name, patronymic, year and place of birth. Run every variant (`surname-variants-cyrillic-cursive`) and identify by name, patronymic, year and place of birth, not by the surname.

## Resources

Wikimedia Commons (whole archival files of DAKhmO — State Archive of Khmelnytskyi Oblast —, DAKO — State Archive of Kyiv Oblast —, DAViO — State Archive of Vinnytsia Oblast), the list of digitized holdings on `uk.wikisource.org` in the `Архів:` namespace (structure `Архів:<ARCHIVE>/<fond>/<inventory>`, can be pulled via `?action=raw`), archive.org, NEB (National Electronic Library, Russia), Vivaldi of the Russian National Library, HathiTrust, JewishGen, Gesher Galicia, JRI-Poland, Yad Vashem.
⚠️ Archive sites are sometimes available only over **http** (for example `rgada.info`) — if https is silent, try http.
⚠️ **A zero from full-text search proves nothing**: verified — a known line in an address calendar is not indexed by genealogyindexer, and the filters by guberniya are stuffed with Soviet telephone directories.

## Family legends: a register and breaking them into parts
- Keep a legends file: one line per claim, a status (🟢 document · 🟡 partly · ⚪ unchecked · 🔴 refuted · ❓ contradiction) and what it was checked against. A new legend starts at ⚪.
- Break a legend into parts: "born in village N, came from the Germans, her mother was a healer" is three claims with different statuses.
- In older Russian usage *nemtsy* ("Germans") meant foreigners in general; test that reading too (local non-Slavic groups, people from the Baltic provinces).
- Information from other people's trees, service hints and DNA percentages are hypotheses; into the tree only after a document.

## 🔑 Checking a surname reading against the Morse–Beider index

`https://stevemorse.org/phonetics/beider.php` — the official index to Alexander Beider's dictionaries, five books: **djsre** (Russian Empire, 2008) · **djsg** (Galicia, 2004) · **djskp** (Kingdom of Poland, 1996) · **djsp** (Prague) · **dgjs** (German, Menk 2005).

✅ Look **only at the "BMPM exact" column** — these are the headwords of the dictionary. "approx" and "Daitch-Mokotoff soundex" are noise.
⚠️ The index gives **the existence of an entry, but not its text**: no etymology and no list of uezds.

**How to apply it to a disputed reading:**
· the surname **is in** the index → the reading is plausible;
· the surname **is absent from all five books** → ⚪ **suspect the reading**: re-read the scan at higher resolution; absence from the dictionaries alone does not exclude a form (rare and clerk-distorted surnames exist);
· then run **closely spelled variants** through the index and return to the reader a list of those that really exist — let him check on the scan.
Verified: «Штейнтманъ» and «Кравнецъ» [Steintman, Kravnets] gave zero matches and turned out to be misreadings; «Фейгель», «Гроссъ» [Feigel, Gross] and a third control surname were found at once.

⚠️ **Neighbouring surnames in one shtetl prove nothing.** «Фейгманъ» [Feigman] next to «Фейгелемъ» [Feigel] is not a variant of one surname but **a separate surname formed differently**, with its own headword in the dictionary. Check by the index, not by resemblance to the eye.
⭐ For exact etymology tied to uezds — the topic `forum.j-roots.info/viewtopic.php?t=92`, where **Beider answers personally** (a user account is needed).

## Lessons of 25.11–05.12.2026
- **False friends are not surname hits.** In German or Polish sources a surname-like word can be a measure or a trade (e.g. a grain measure: "10 Malter"); in 18th-century Polish court records a word that later became a surname often appears as a Jewish given name. Count a hit only where the word stands in the name position and works as a surname; otherwise ⚪ "word / given name, not surname".
- **Age plausibility of a candidate parent.** Compute the candidate's age at the child's birth from every dated source and record the range. A candidate who would be ~16 is weakened (⚪/🟡 with a note), not excluded; exclude only on the impossible or on several independent sources that agree. A marriage-index entry dated after the child's birth cannot be the parents' first marriage without an explanation (second marriage, late civil registration, index error) — record which explanation was checked.
- **Two partial records + one coincidence ≠ identity.** A namesake with the same given name and patronymic in city A (1912–1916) and a person in city B (1926–1931), linked by one address detail: 🟡 "probably the same", with the list of what would prove it (age or birth year in both, occupation, relatives, a document naming both places). Do not merge tree branches until then.
- **A zero is valid only for the jurisdiction of registration.** Before ~1850 a Jewish family could be registered in another kahal; a full negative pass for the place of residence says nothing about registration elsewhere. Look for transfer records between kahals first.

## Lessons of 08.12.2026
- **Proof model for a reconstructed line:** all available sources used, a plausible sequence, nothing contradicting. A rare set of given names repeating over generations is a hint (at most 🟡), not one of the three identity signs; DNA supports a document chain, it does not replace it.
- **A deserted husband could have a second family elsewhere** (agunah notices say so outright). The same name and patronymic in two towns may be two men or one man with two households — never merge without a third sign.
- **Tombstone symbols are an independent lineage marker:** hands of a kohen, a Levite's jug. They can separate namesakes, but count as a supporting sign, not as one of the three.

## Lessons of 12–13.12.2026
- **Naming after the deceased is not a circular argument.** Do not infer "ancestor X died before year Y" from a grandchild's name and then count the same case as proof that the custom held. Onomastics gives 💭 hypotheses only: it may not move a person's death date or change their status. Only cases where the death is documented count as checks of the custom.
- **GEDCOM date qualifiers are not dates.** `AFT 1889`, `BEF 1900`, `ABT 1850` mean after, before, about. A script that read `AFT 1889` as "died 1889" produced false conclusions; parse the qualifier, and treat AFT/BEF as open bounds.
- **Questions before findings.** If a relative gets your questions and the found document in one letter, their "yes, that's her" is not independent confirmation — the level stays 🟡. Send the questions first, show the finding after the answer.
- **Two index hits are not one family.** Two index entries with the same surname and a rare given name proved to be different families once the acts were read (different parents). Always read the act behind an index number.

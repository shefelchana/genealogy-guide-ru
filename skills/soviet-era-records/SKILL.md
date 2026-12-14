---
name: soviet-era-records
description: >-
  Finds a person in Soviet-era sources 1918–1991: WWII soldiers and the missing (Pamyat Naroda, OBD Memorial, Podvig Naroda, Doroga Pamyati), evacuees 1941–1942 (Yad Vashem evacuation cards, the Tashkent cards, Leningrad evacuation), siege of Leningrad victims (Blockade Book of Memory, Returned Names), the repressed (Open List, Immortal Barracks, books of memory, SBU/KGB archives), Holocaust victims in occupied Soviet territory, and 1920s–1940s ZAGS registers. Use whenever a 20th-century relative died in the war, went missing, was a POW, was repressed, shot or dekulakised, died in the siege or was evacuated. For Jews under occupation in Ukraine — shootings, Pages of Testimony, ChGK acts, yizkor books — use researching-holocaust-fates-ukraine. Also triggers on Russian requests: «погиб на войне», «пропал без вести», «был в плену», «был репрессирован», «раскулачен», «умер в блокаду», «ОБД», «эвакокарточка», «Открытый список».
---

# Soviet-era sources: war, evacuation, siege, repressions, Holocaust, ZAGS

## When to use

The person lived in the USSR between 1918 and 1991, and the question concerns the war, evacuation, the siege, an arrest, death under occupation, or a Soviet record of birth, marriage or death. Pre-revolutionary metrical books and revision lists are in the skills `tracing-revision-records` and `reading-archive-scans`; Soviet ZAGS (civil registry office) books of Ukraine on Wikimedia Commons are in the skill `ukrainian-archives-on-commons`.

A reference of databases by country and region is `references/by-region.md`. Read it as soon as you know where the person lived, served or died: there are few all-Union databases and dozens of regional ones.

## Step 0. Assemble an identifying set before the first query

Soviet databases almost never search "by meaning". A search is either exact or by the start of a word, and scribes distorted everything. A person is identified not by surname but by a combination of features. So first write down:

- all known forms of the **surname** (including the maiden name), the **given name** (home, synagogue, passport) and the **patronymic** (see the section "Changes of names" below);
- the **year of birth** — you will search in a ±2-year window, as ages in wartime documents "float";
- the **place of birth** down to the district or village — this is the main filter in all military databases;
- the last known place of residence, place of conscription, place of arrest;
- the names of closest relatives: in hospital registers, loss reports and evacuation cards they stand alongside.

Without a place of birth or a year of birth, a common surname gives hundreds of namesakes and you cannot choose "the one". If this data is missing, find it first (family documents, ZAGS, census) and only then go to the databases.

## Step 1. Choose the source by the question

| Question | Start with | Then |
|---|---|---|
| Fought, died, went missing | OBD Memorial (no captcha) | Pamyat Naroda (loss reports, hospital registers, the 1985 card file), regional books of memory |
| Awards, combat path | Pamyat Naroda / Podvig Naroda | Doroga Pamyati (photos), Immortal Regiment |
| Was a German prisoner of war, deported to labour | Pamyat Naroda (prisoner documents), the prisoner-of-war database in Dresden | Arolsen Archives, regional databases of prisoners, filtration files (FamilySearch, DAKO — State Archive of Kyiv Oblast) |
| Evacuated 1941–1942 | Yad Vashem (evacuation lists), JewishGen Tashkent database | regional databases of evacuees, registers of oblast archives |
| Died in the siege of Leningrad | "Blockade. Book of Memory" (all volumes), the consolidated memorial book of the siege | evacuation from Leningrad, OBD for military personnel |
| Arrested, shot, exiled | Open List ("Otkrytyi spisok") | "Immortal Barrack", regional books of memory, archives of the SBU / HDA UINP (Ukraine) |
| Killed under occupation, in a ghetto | Yad Vashem (Pages of Testimony) | USHMM, ChGK acts (name lists 1944–1945), "Book of Sorrow", local martyrologies, the Babi Yar database |
| Birth, marriage, death in the 1920s–1940s | ZAGS books (Ukraine — Commons) | household books (*pokhozyaistvennye knigi*), evacuation cards as a substitute for a lost metrical record |

Before the first query in a region, open `references/by-region.md`: it notes which databases are unavailable from abroad, which have closed and which need a human.

## Step 2. How to search in any database

1. **Write in Cyrillic.** Soviet documents are recognized and indexed in Russian; transliteration yields less and worse. Latin letters are needed only for Yad Vashem, USHMM, Arolsen, JewishGen — and there try both alphabets.
2. **Each spelling is a separate query** if the database searches exactly (OBD, Pamyat Naroda without grouping). Compile the list of variants in advance: doubled and single consonants (Рабинович/Раббинович), е/э/и, soft sign at the end, -ман/-манн, masculine and feminine forms, devoicing (Гольдберг/Гольдберк), transposed letters.
3. **Where the database searches by the start of a word, enter the beginning of the surname**: this catches distortions in the tail (martyrology.org.ua, Open List through prefix search).
4. **Search by place without a surname** when the database allows. Pamyat Naroda with a filter by place of birth and the Open List by place of birth give all natives of a village at once — this also finds surnames distorted beyond recognition, and the circle of relatives.
5. **Year ±2, patronymic in several forms.** If the patronymic filter narrows the results to zero, remove it and look with your eyes.
6. **Cross-check in at least two databases.** What is not in Pamyat Naroda may be in OBD, and vice versa; a siege record may be in another volume under a distorted surname. For the Holocaust the holdings of Yad Vashem, Arolsen, USHMM and the Holocaust collections of Ancestry do not coincide — go through all of them.
   ⚠️ **Printed books of memory reprint the distortions** of the primary records (example: "Book of Memory of Jewish Soldiers"). "No such surname" in a book is a reason to look in the primary OBD record, not a conclusion.
7. **Check that the filter worked.** Some forms silently drop a field (USHMM without the correct field name, the free JewishGen form). Control: a query with a record known to exist.
   ⚠️ Two more false zeros (November 2026): a **scripted** query whose surname parameter never reached the search returns a general page that reads as "zero" — compare result counts with and without the filter; and **OBD Memorial sometimes returns an empty page shell** (header and menu, no list, no "nothing found") — that is "the instrument did not answer", repeat after a pause. A clerk's typo (another vowel) can be the person: keep such a hit as a candidate and check it by name, patronymic, year and place of birth.

## Step 3. Features of the main databases

Each main database has its own traps; read its paragraph in `references/databases.md` before the first query there. The ones that cost most: OBD Memorial searches the surname **exactly** (enter each spelling) and mixes document types — read the type before writing "killed"; Pamyat Naroda needs a human to pass the security check; evacuation cards (Yad Vashem) must be read in full, not only name and year; Open List has no full-text search, only by the start of the title; for the Holocaust, the submitter's name and address on a Page of Testimony is the most valuable field; with no page, go to ChGK acts by place; ZAGS books of the 1920s–1940s are read page by page by place and year. Fees and site rules there are dated: treat them as "as of the date shown, verify".

**`references/databases.md`** — Step 3. Features of the main databases.

## Names, pace and lessons (in references)

Open the file when the situation matches the heading:

**`references/names-pace-lessons.md`** — Changes of names and patronymics in the Soviet period; Lessons of 05.12–06.12.2026; Pace, access and limits.

## Repressions: how to read what was found
- Mass arrests of 1937–1938 went in "operations" under NKVD orders: No. 00447 of 30.07.1937 (the "kulak" one), No. 00485 of 11.08.1937 (the "Polish" one) and others. The operation suggests which body decided the case (a *troika*, a "dvoika") and where to look for the protocol.
- A sentence of "10 years without the right of correspondence" often meant execution. In death certificates issued to relatives in the 1950s the date and cause of death are often **false** — check against the databases of the shot and against the file.
- This is context for the search, not a conclusion about a specific person: assert a fate only from a document.
- In an investigation file look at the **enclosures**: the passport and personal letters confiscated at the arrest are sometimes the only surviving documents of the person and give addresses and relatives.

## What counts as a find

A find = **address** (database, record number or link to the card, archival reference of the document: fond–inventory–file–folio) + **verbatim quotation** of the fields + **check against the scan** if a scan is available. An index card without a scan is a hint, not proof: the "year of birth" field in it was typed from a document where the age was stated by a neighbour in a train.

Record a negative result like this: "Not found in OBD under spellings A, B, C (exact search), in Pamyat Naroda by place of birth X without surname, year ±2; date." Without the list of spellings and sources "did not find" means nothing (see `verifying-genealogy-findings`).

## If nothing was found

1. Check all spellings and the search by place without a surname.
2. Check neighbouring databases of the same type and regional books of memory (`references/by-region.md`).
3. Check the surroundings: neighbours at the same address, fellow servicemen, travelling companions in the train.
4. Check whether the person changed name or patronymic, and run the search again with the Soviet form.
5. Record which source is **unavailable** (closed, geo-blocked, not digitized) — that is not the same as "the person is not there".

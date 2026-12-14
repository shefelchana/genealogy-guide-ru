---
name: researching-jewish-cemeteries
description: "Uses Jewish cemeteries as a genealogical source: finds whether a cemetery exists and survives (JewishGen Cemetery Project, ESJF, Lo Tishkach), searches burial databases (JOWBR, Mitzvat Emet, Toldot, Israeli hevra kadisha, BillionGraves, Find a Grave, landsmanshaft plots), reads the standard matzevah formulas and symbols (פ״נ, בן/בת, ת.נ.צ.ב.ה., gematria years, Kohen hands, Levite pitcher), Soviet-era stones, pinkasim and destroyed cemeteries, and states a not-found result honestly. Use when the user mentions a grave, matzevah or Jewish cemetery, asks \"where is my great-grandfather buried\", wants a burial sweep over the whole tree, \"what do the hands on the stone mean\", \"find a Jewish grave\", or sends a photo of a stone. Not for a full translation of a long Hebrew or Yiddish text or name mapping across records (use reading-hebrew-yiddish-sources). Also triggers on Russian requests: «мацева», «еврейское кладбище», «где похоронен прадед», «что значат руки на камне», «Мицват Эмет»."
---

# Jewish cemeteries as a source

## Principle

A matzevah (*matseva*, gravestone) often gives what the vital records do not: **the father's name** (בן/בת, "son/daughter of"), the exact date of death in the Jewish calendar, Kohen or Levite descent, sometimes a town and a surname. The father's name moves a line up one generation. But the cemetery databases cover only part of the graves, and many cemeteries are destroyed. So "not found in the database" is not a conclusion.

Related skills: `reading-hebrew-yiddish-sources` (names and handwriting), `searching-jewishgen` (JOWBR and the JewishGen login), `tracing-emigrants-to-origin` (USA), `verifying-genealogy-findings` (negative conclusions).

## Two modes: one person or the whole tree

Besides the targeted question ("where is great-grandfather buried"), offer a **sweep: the same burial question for every person in the tree in one run**. It yields what targeted searches do not: **death dates** (the scarcest field of the 20th century; a burial index always has one), **patronymics** (Soviet cemetery lists give them to everybody; the best separator of namesakes) and **family groupings** (an enclosure shows whom the family counted as its own). A reader's sweep of 202 people in one day gave 14 burial places, 7 missing death dates, 1 date corrected by eleven years, and one enclosure joining six people of two surnames never linked by documents [reader's experience, December 2026].

How to set the task:
- The unit of work is **one field across all people**, not a person or a document.
- **Split by corpus, not by surname** (big-city cemeteries · abroad · war graves · provincial lists): each corpus has its own tools.
- First list whom **not** to search: the living and those whose status is unknown.
- Look people up in the project's own files by **given name and patronymic**, not surname (maiden names create duplicate cards).
- "Together" means an enclosure, a plot or the next line of the cemetery book, **not the same cemetery** (Step 6).

Details, examples and the reader's numbers: `references/burial-sweep-lessons.md`.

## Step 1. Establish where the person could have been buried

The place of death, not of birth. For each place check:
1. **Is there a Jewish cemetery there?** The JewishGen Cemetery Discovery Project (formerly the IAJGS project): country → locality.
2. **Does it survive?** ESJF surveys (Ukraine, Moldova, Poland, Lithuania, Hungary and others; Belarus is not on the list) give a status of "demolished and built over" / "demolished, not built over" / "fenced", **the dates of the oldest and newest stone**, and GPS. If the oldest stone is from 1885 and the person died in 1850, their stone is most likely not there.
3. If the cemetery was demolished, were there **relocations**? (For example, part of the graves of the destroyed Lukyanivka Jewish cemetery in Kyiv were moved to Berkovtsy.)

Resources, addresses and tips: `references/cemetery-databases.md`.

If a direct search by name fails [reader's experience, December 2026]:
- **Search for the well-known relative, not the ancestor.** Necropolis enthusiasts label an enclosure by its famous member (artist, decorated officer, scholar, repressed person with a published case); his page lists everyone in it. Works in large cities, not in a shtetl.
- **Treat a description of the place in a memoir or letter as filters.** "Crosses, fences, a mausoleum" around the grave rules out Jewish cemeteries, columbaria and cemeteries without a mausoleum. Copy features from family prose, not only place names.

## Step 2. Search the databases for the burial

Order by region:
- **Ukraine, Belarus, Russia, Moldova, Kazakhstan, Uzbekistan**: Mitzvat Emet (photos of stones), Toldot (surname substring), JOWBR.
- **Moscow**: the hevra kadisha register (Vostryakovo, Malakhovka, Saltykovka cemeteries), Toldot. **Petersburg**: the database of the Preobrazhenskoe Jewish Cemetery.
- **Poland**: the Foundation for Documentation of Jewish Cemeteries database (Warsaw-Okopowa and others), JOWBR.
- **Israel**: search each local hevra kadisha separately (Tel Aviv, Jerusalem, Haifa, Rehovot...) plus BillionGraves / MyHeritage (according to a MyHeritage announcement, almost all Israeli cemeteries had been photographed by March 2019; later burials may be missing). Search **in Hebrew**.
- **USA**: Find a Grave, BillionGraves, JOWBR, the JGSNY database of landsmanshaft society plots (workflow in Step 6).

Search every spelling of the surname and given name, including Soviet forms (Khaim → Yefim) and Hebrew ones. Mitzvat Emet: type the beginning of the surname → **choose the suggestion** → «Поиск» ("Search", the button label on the site). After about 5 searches in a row the form silently stops submitting. Do not work around it; try again later, one search per visit. A human handles CAPTCHAs, logins and registration.

- **Before a name search, ask what alphabet this collection uses.** On large aggregators the uploader of each collection sets the script: a Find a Grave cemetery in a Russian town gave zero to Cyrillic and 18 records in Latin letters. Open the cemetery list with no parameters first. Other route traps: [False zero](../../guide/1-поиск-с-ии/09-ложный-ноль.md), sections 56–62; `references/burial-sweep-lessons.md`.
- **The page title can name what the card body keeps for subscribers** (pomnim.online: `<title>` and `<meta name="description">` named region, town and cemetery). Take only the narrow fields; the country there was wrong [reader's experience, December 2026].

## Step 3. Second channel: the burial place is a field in documents

Do not assume the answer lies only at the cemetery. For the Soviet period and for people who were killed it is often the **only** channel. Ask: **which institution had to record where the body went?**
- the civil death record (ZAGS) has a "place of burial" field (`soviet-era-records`);
- reports of irrecoverable losses of the Red Army: "where buried", tied to a map;
- obituaries and funeral notices name the cemetery and the hour;
- the application for burial at the cemetery office names the **applicant**, a relative, and the degree of kinship;
- death acts in evacuation; **questionnaires of pogrom victims** (for example DAKO fund R-3050, the Kyiv district commission of the Jewish relief committee for pogrom victims, 1919–1924) have a "where buried" field for people who never had a stone [reader's experience, December 2026].

Burial books and lists:
- **Burial-society pinkasim** (*pinkas*, record book of the hevra kadisha): only a handful survive; the known ones are held at YIVO and the National Library of Israel. Search the catalogues by shtetl name.
- **Cemetery registers** of the Soviet period are held by the cemetery administration or the city funeral service; the record of death is in the ZAGS (Soviet civil registry office) (`soviet-era-records`).
- A destroyed cemetery: look for lists made before the demolition (local historians, ESJF, JOWBR), photographs in memorial books and photographs of funerals in family albums (`interpreting-jewish-family-photos`). An example of a published register: the Chisinau cemetery has 18,751 records and 14,150 photographs in JOWBR, taken from a 2004 register book (Bessarabia SIG project) [from search results].
- **A pedigree "from a great rabbi"** (*yichus*) is tested against the stones: the fathers' names on the gravestones and the chronology of the generations must agree with the family story. See `reading-hebrew-yiddish-sources`, the section on rabbinic families.

## Step 4. Read the matzevah

A detailed table of formulas, abbreviations, epithets and symbols is in `references/reading-matzevot.md`. Reading order:
1. At the top **פ״נ** ("here lies buried") or **פ״ט** ("here lies hidden").
2. Epithets and title: **ר׳** is "reb", a polite form of address, **not** a rabbi; **מו״ה** "our teacher, Mr." signals learning; **הבתולה** is an unmarried girl; **האשה החשובה** "the esteemed woman" is a married woman; **הילד/הילדה** is a child.
3. The name, then **בן / בת** + the father's name (often **ב״ר**, "son of reb ..."); **הכהן / הלוי** means Kohen or Levite.
4. Surname and town: not always present.
5. Date: day, month and year in letters (gematria), often with **לפ״ק** ("by the small count", without the thousands).
6. At the end **ת.נ.צ.ב.ה.** ("may his soul be bound up in the bond of life").

**Symbols**: hands in the blessing gesture mean a Kohen; a pitcher means a Levite; candlesticks mean a woman; books mean a scholar; a broken tree or candle means an early death; animals often **encode the name**: deer is Tsvi/Hirsch/Naftali, lion is Aryeh/Leib/Yehuda, bear is Dov/Ber, bird is Tsipora/Faige.

**Soviet-era monuments** (1920s-1980s): Russian text with full name and dates, an enamel photo, sometimes one line in Hebrew with the Jewish name and the father's name. Compare the Russian patronymic with the Hebrew father's name: "Borisovich" and "בן דוב בער" (son of Dov Ber) are the same man. Sometimes the name in the documents and the name on the stone **do not reconcile**, neither through Russification nor through a double name: then record both forms side by side and do not force one to fit the other.

**Example.** פ״נ / הבחור / משה / בן ר׳ יעקב הכהן ז״ל / נפ׳ ט״ו אדר ב׳ תרע״ג [Here lies buried the unmarried young man Moshe, son of reb Yaakov the Kohen, of blessed memory; died 15 Adar II 5673.] The father had died by this time; the date is 15 Adar II 5673. Conclusions: he never married; the father died before March 1913; the family are Kohanim (the hands on the stone should confirm it); the next documents are the death record and the death record of the father.

**What the stone is worth** [reader's experience, December 2026]:
- It can be **more accurate than an official form**: the children who set it knew the birth father, while a US Social Security application named the stepfather.
- **Kohen status can exclude** a group of namesakes whose men are shown as non-Kohanim, if your line is proven Kohen. It is how the family counted itself, strong but not absolute; one Soviet stone without הכהן proves nothing.
- **Ask whose descendant the stone belongs to** before carrying a trait onto your line: it reaches your ancestor only as far as that branch is proven.

## Step 5. Convert the date

Year in letters + 5000 (if the thousands are omitted) − 3760 = Gregorian year; for the months Tishrei, Cheshvan, Kislev and part of Tevet the result is **one year less** (+1239 instead of +1240 to the abbreviated year). Example: 12 Kislev תרס״ה → 20 November 1904; 12 Nisan of the same year → 17 April 1905. In a leap year check **Adar I or Adar II**: 7 Adar תרע״ג is 14 February or 16 March 1913. Use the Hebcal converter (`references/reading-matzevot.md`). To compare with Russian documents, convert to the Julian calendar: −12 days in the 19th century, −13 from 1 March 1900 until the switch to the new style in February 1918. The same calculation is done by Steve Morse's tombstone converter (stevemorse.org/jcal/tombstone.html).

## Step 6. Neighbours and plots

- Neighbouring graves are often relatives: spouses side by side, children near their parents, family enclosures. Photograph and read the **neighbouring** stones too.
- **An enclosure is evidence of kinship; the same town cemetery is not**: in a town with one Jewish cemetery every family of a surname lies there. Count joint burial only with a plot or enclosure number [reader's experience, December 2026].
- **From a shtetl to the whole plot** (tested November 2026):
  1. In the JGSNY Burial Society database (jgsny.org → Searchable Databases → Burial Society), search the "Town" field by the **modern Latin-script name** of the place (Kamyanets Podilskyy, Berdychiv). Old spellings and name beginnings gave zero where the modern name found the society. Control query: a large town that is certainly there.
  2. The database gives the society, the cemetery and the plot (gate, block, section). It holds no names of the buried.
  3. On the cemetery's own website search by **society name** (for example the "Society" field of the Montefiore Cemetery search). The result is the **whole plot**: read it through and save it; relatives you did not know of turn up there.
  4. **Spelling trap.** Societies used Yiddish town names, and one spelling may work where a close one gives nothing: for one shtetl the societies were filed only under one Yiddish spelling (of the type "Bershader" for Bershad), while a close spelling and the transliteration of the Russian name found nothing. Search the society field by a short stem and try every vowel.
  5. **Similar-name trap.** A society whose name resembles your shtetl may belong to another town with a similar name, often in Galicia (a society named after a Galician town can look like a Podolian shtetl with a similar name). Check country and district in the database, not the name alone.
  6. A zero is also a result: small places and places from which few people went to New York may be missing.
- In Israel and in Soviet cemeteries the plots were allocated by year of burial: the plot number narrows down the year.

## Step 7. Photographs at the site

The person themselves or a volunteer can photograph the stone. Arranging it, asking and paying is done **only by the person**: you do not write or send requests. Advise how to shoot: the whole stone and the inscription close up, in raking side light, both sides, the neighbouring stones, a wide shot with a landmark, GPS. Do not clean the stone with chemicals or outline the letters with chalk.

## Step 8. What counts as a find and how to write "not found"

- **A find**: a photo of the stone (or a database record with a link), a verbatim transcription, a translation, the date in both calendars, and a match of **at least two** features with a known person (name + father's name, name + date, name + place).
- **Not found**: list the databases, the spellings, the cemeteries and their status (survives / demolished / coverage of the database). Formula: "Not found in databases X, Y under spellings A, B; the cemetery is partly destroyed; no conclusion about the place of burial is drawn."
- **A bulk-uploaded list is a derived index**: consecutive record numbers + alphabetical order + no photos, all three together. Its dates are not document-level; look for the original list, which has the plot number ([False zero](../../guide/1-поиск-с-ии/09-ложный-ноль.md), section 59).
- **"No index exists for this territory"** is a separate status that closes the direction, but only with a denominator built from control queries. Then the route moves to people who may remember the funeral; only the researcher contacts them [reader's experience, December 2026].

## Answer format

1. Where the person could have been buried and what is known about the cemeteries (state of preservation, years of the stones).
2. Where you searched and what you found, with links and markers.
3. Reading of the stone: transcription, translation, date → Gregorian, symbols and what they mean.
4. New information (father's name, Kohen/Levite, town) and the next document that will check it.
5. Offer to fill in `assets/gravestone-record.md` for each stone.
6. For a whole-tree sweep: a table person → burial place → source → new fields (death date, patronymic, plot), plus the list of people not searched and why.

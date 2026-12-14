# Burial sweep over the whole tree: lessons and traps

From the fourth contribution of a reader of the guide (December 2026, CC BY 4.0). Marked [reader's experience]: the reader ran these queries live on 14 December 2026 on their own project; the compiler did not repeat them. Sites change: check before relying on a number.

## 1. Why sweep the whole tree

The targeted mode asks one question about one person. The sweep asks **one question about everyone**: "where is this person buried?". The reader ran it over 202 tree cards in one day:

| Result | Count |
|---|---|
| burial places found | 14 |
| death dates that were missing | 7 |
| death dates corrected | 1 (by eleven years; the stone also gave her a birth year for the first time) |
| patronymics where documents had none | several |
| an enclosure joining people never linked by documents | 1 (three stones, six people, two surnames: parents, children, a son-in-law) |

Why it pays:
- **Death dates** are the scarcest value for the 20th century (civil records closed for 75 years, household books not everywhere, the family remembers "the late sixties"). A burial index exists to hold them.
- **Patronymics**: a Soviet-era cemetery list gave a full patronymic to each of 18 namesakes in one cemetery, while evacuation and address lists cut them short ("Solom.") or omit them. The patronymic separates namesakes, so the sweep is worth running even for people whose death date is known.
- **Enclosures**: nobody puts an outsider into a family enclosure. It shows at once whom the family counted as its own.
- **The structure of the sources shows itself.** One question asked of 200 people reveals which corpora exist, which do not, and where their borders are. A targeted search only says "found" or "not found".

None of the 14 places came from trying surname spellings. They came from a well-known relative (section 3), a sentence in a memoir (section 3) and a change of alphabet in the query (section 4).

## 2. How to set the task

- **Unit of work: one field run across all people.** It generalises beyond cemeteries: occupation, address, "who reported the death".
- **Split by corpus, not by surname.** The reader used four streams: big-city cemeteries · abroad (USA, South Africa, Israel) · war graves · provincial lists. Knowledge does not transfer between streams; splitting by surname would give four reports on the same databases.
- **List whom not to search first**: the living and those whose status is unknown (18 of 202 in the reader's tree).
- **Search your own files by given name and patronymic, not surname.** While running 200 names through the project's files, the reader nearly created a second card for a woman filed under her maiden name (taken long ago from her son's US application).
- **"Together" is an enclosure, a plot, the next line of the cemetery book. "In the same cemetery" is not together.** On the same day the reader found six people of the surname in a town cemetery with 2,329 burials, where the project already knew of five separate groups of namesakes. They all had to lie there: it is the town's only Jewish cemetery. Joint burial becomes an argument only with the plot number; if the index has none, the conclusion waits.

## 3. Two ways to find a grave that a name search misses

**The well-known relative.** Necropolis enthusiasts and local historians photograph a whole enclosure and label it by whoever is famous in it. The search by the great-grandmother's name gave zero; the search by her grandson, who has a bibliography, led to the plot page listing all six. Before trying more spellings, ask: is there anyone in the family whom outsiders write about (artist, decorated officer, scholar, sportsman, repressed person with a published case, subject of a newspaper piece)? Search for him and take the ancestor from the same page. Works where a necropolis community exists (large cities), not for a shtetl.

**The description of the place as filters.** A family memoir said only that at the funeral there were "crosses and fences, a mausoleum" around; the cemetery was not named because the author wrote for people who knew. In the city in question that excludes all Jewish cemeteries (no crosses), columbaria and new fields (no fences) and cemeteries without a mausoleum. A handful of addresses remained, and the first was right. The project had treated the sentence as colour for six weeks while searching databases. From memoirs, letters and oral accounts copy not only place names but **features**: what was visible around, monuments, fences, distance from the gate, how long and by what they travelled, what was in bloom. Each feature removes candidates.

## 4. Burial sites: route traps

Full versions in Russian: guide section [False zero](../../../guide/1-поиск-с-ии/09-ложный-ноль.md), sections 56–62.

- **Script is a property of the collection, not the site.** On Find a Grave a cemetery in a Russian town answered "No matches found" to a Cyrillic surname four times; the same surname in Latin transliteration gave 18 records. Moscow cemeteries on the same site answered Cyrillic. Check first: open the cemetery's memorial search with no parameters (`/cemetery/<id>/memorial-search`); it shows the total and the first names.
- **Control each query route separately, even within one site.** For a cemetery of 2,329 burials, a common Russian surname as control gave "No matches found" in the search inside the cemetery and in the global search with `cemeteryId=`, but worked in the global search by surname and in the unfiltered list. Zeros from the two broken routes looked exactly like real zeros.
- **A hand-built place ID does not fail, it moves you to another continent.** On Find a Grave the text `location=` is decorative; the numeric `locationId` decides. An ID composed by analogy with neighbouring ones returned "0 matching locations found for Brazil × Rio Grande do Sul × …". Take IDs only by clicking the site's suggestion.
- **Zero instead of a large number.** One necropolis site returned 0 for a very common surname across a whole city and 113 for the same surname plus given name in one cemetery: it suppresses too-broad results. On such sites the "common surname" control gives the opposite sign; use a mid-frequency query with the same number of filled fields as the real one.
- **A required empty parameter.** One burial site answered "nothing found" to everything unless the address contained an empty `&search=`; with it, a common surname gave 388 burials. If a site finds nothing even for a common name, build the query through the site's form and compare the address with yours.
- **Zeros you make yourself.** A parser checked for a block by `startsWith('ЗАХОРОНЕНИЕ')`, while the markup said «Захоронение» and CSS made it upper case: six runs of zeros. A loop over seven names failed to build a file path and printed seven tidy zeros. Print in every check loop a sign that the source was opened at all (file length, line count, HTTP code), and check the HTTP code separately from parsing: a 502 without the result block was once read as "0 results".

## 5. Page metadata

pomnim.online shows "place of burial: Russia · open full data" in the card body (subscribers only), while the page `<title>` and `<meta name="description">` named the region, town and cemetery to everyone. Nothing is bypassed: it is what the site serves to search engines. The country in that text was wrong (another country for a city in Russia); region, town and cemetery matched an independent index. Take only the narrow fields.

## 6. The matzevah

- **The stone corrected an official form.** In a US Social Security application the family gave the stepfather as the father. The Hebrew line on the stone ("X son of Y") gave the birth father: the children who set it knew who was who.
- **Kohen status as a test for exclusion.** It passes only from father to son. If your line is proven Kohen, a group of namesakes whose men are shown as non-Kohanim is not yours, however many names coincide. For the reader it was the first feature in the whole project that works for exclusion; surname, patronymic and shtetl only add up.
- **The trap: whose descendant?** The reader read a Kohen stone and headed a section "the family are Kohanim". Hours later, checking against the tree: the deceased was the son of the patriarch's second wife, linked to the direct line only by a hypothesis. The stone proves the Kohen status of that woman's husband; it reaches your ancestor only if they are the same man, which was the open question. A trait follows the branch it came by, as deep as that branch is proven. And Kohen status on a stone is set by the children: how the family counted itself.

## 7. Derived index: bulk-uploaded lists

Six records looked like six graves. Their numbers ran consecutively (…010, …011 … …027), strictly alphabetical; the cards had 0 photos, no plot, years only, an empty "source" field; the whole cemetery had 0 % photos and 0 % coordinates and was created the same day as the records. This is a transcription of someone's list, uploaded at once: a derived index without a source.
1. Dates from it are not document-level. The reader used a lower level, except where name + patronymic + birth year was unique.
2. A transcription means an original exists, with what the index lacks: **plot number**, exact dates, sometimes the applicant. The next step is to look for the list (cemetery office, community, local-history publication), not for more records on the site.
Any one of the three signs means nothing; all three together mean a bulk upload.

## 8. "No index exists" and its denominator

A status beyond "found / not found / could not check": **no index in which the record could be exists**. It closes the direction instead of making you come back, but it needs a denominator. The reader's case for one region:

| Check | Result |
|---|---|
| the town on Find a Grave | one cemetery, two graves; control: a large city cemetery, 414,198 |
| two neighbouring towns | no cemeteries |
| the region in a burial database | no corpus at all; control: two people whose burial in the town is documented elsewhere are absent |
| public municipal register of burials | does not exist |

Three rows of four are controls, not searches. Then the bet moves from the stone to living people who may remember the funeral; only the researcher contacts them.

## 9. Small free tip

Find a Grave photo addresses: replace `&size=photos250` with `&size=photos2000` for the full-size image, where the vowel points become readable.

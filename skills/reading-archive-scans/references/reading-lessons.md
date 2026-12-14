# Reading lessons: handwriting, structure of files, negative conclusions

Moved from `../SKILL.md` in version 0.5.20 without changes. How to read, where to look inside a file, and when a zero means something.

## ⚠️ Determine the viewing step on the spot — by family numbers

The spread trap springs again and again, and each time in a new way. The only defence:
✅ Open **four pages in a row** and write out the family numbers on each. If the series runs 9–11, 12–15, 16–19, 22 — **page = spread**, and viewing "every other page" loses half, "every fourth page" loses three quarters.
A real case: a volume was read at every fourth page, coverage came out at **25%**, and the negative conclusion "the surname is not there" had no basis whatsoever.

## 🔑 Check a disputed letter against known letters of the same pen

Do not stare at the disputed sign by itself. Find, on **neighbouring lines of the same hand**, words with a letter known for certain, cut them out together with the disputed spot **in one column at one scale** and compare the shape.
A working example: "Ли[д/б]еръ" (Li-d/b-er) was resolved by comparison with "А**б**рамко" (Abramko) and "Мен**д**ель" (Mendel) on neighbouring lines — in that hand the "б" makes a tall loop up and to the left with no descender, while the "д" goes in a loop **below the line**. The answer: **Либеръ** (Liber).

## 🔑 A name outside the onomasticon = a misreading, not a rare name

Jewish given names of the Russian Empire are **a closed list of a few hundred**. If the name read is found in no onomasticon (Beider, the JewishGen Given Names DB), that is a **signal of a reading error**, not a find.
This is how these were caught: "Лидеръ" (Lider) → **Либеръ** (Liber) · "Маiорновъ" (Maiornov) → **Маiорковъ** (Maiorkov) (from **Меиръ**, Meir).
✅ Run every unfamiliar name through a name dictionary **before** putting it in the result.

## 🔑 Reading handwriting with AI — in two passes

AI models read the printed part of a form well, but handwritten names and places with errors (a JewishGen mailing-list case is described of "Ломжа" [Lomzha] instead of "Ловича" [Lowicz] [unverified]; in Louis Kessler's 2024 test all three models misread the father's name).
1. **First pass — without the expected names.** Give the model the type of document, the year and the place, but not the surnames and names you are looking for: otherwise it will "see" them. Supply a **fragment in high resolution** (the column you need), not the whole frame reduced. Ask it to keep the original spelling and to write "(?)" or "illegible" for what cannot be read.
2. **Second pass — comparison with hypotheses**: compare the reading with your own versions and resolve the discrepancies by the letters of the same pen (section above).
An AI reading is a hint; only what has been checked by eye against the scan goes into the result.
Before reading it is useful to see what the surname you seek looks like in cursive: Steve Morse's "printed ↔ handwritten Cyrillic" tool (stevemorse.org/russian/cyrprintcurs.html).

## 🔑 Before looking for "where he came from" — read the table header

In a block of "arrivals" there may be no origin column at all. This is checked in a minute: read the **column headings** verbatim.
A real case: in the census of 1811 there are exactly three columns ("по послѣдней ревизiи состояли" [stood per the last revision] · "изъ того числа выбыли" [of these, left] · "нынѣ налицо съ причисленными и вновь рожденными" [now present, with those added and newly born]), and the origin is recorded for nobody.
⚠️ A vertical inscription across empty columns is usually **a stroke cancelling the unused columns**, not text about a person. Signs: one per page, not per family; too short for a formula with a place name; **identical on different sheets**.

## ⚠️ Captions on Commons can be false — read the cover BEFORE working

Verified on one batch three times running: a fond code that is not in the archive's finding aids; a file number missing from the digitisation; and a **substitution of contents** — the file is captioned "family list by districts of the guberniya", and inside is an ordinary list of Christians of a single town.
✅ **Before investing in a file: open the cover and one frame from the middle.** Five minutes against hours of work on the wrong document.
✅ Check not only the title but the **age column** — it names the year of the previous revision and at once shows which year the file belongs to.

## 🔑 The register of submitted returns — an index to what is lost

If the returns (*skazki*) of a community are neither in the digitisation nor in the inventory, look for the **summary registers of the revision commission**: "Вѣдомость … поданнымъ въ Коммиссiю Сказкамъ по N Ревизiи" [Register of the returns submitted to the Commission for the Nth Revision]. They give the **number of the source file, the name of the community and the number of souls** — that is, they prove that the return existed, and give its reference code.
With such a register a request to the archive becomes targeted instead of thematic.

## Printed editions in library readers (no OCR)

An old edition is often digitised only by a library, with no recognised text and no PDF. It can still be read — the readers serve pages as pictures at predictable addresses.

**Recipe (verified on GPIB `elib.shpl.ru`):**
1. Open the HTML of the book page and pull out **all** the preview paths (`/system/pages/NNN/NNN/NN/images/...`). **Page identifiers run consecutively** — from them build a full list, even if the reader loads them in by script.
2. Find the maximum zoom: `…/pages/<id>/zooms/<N>`, N from 0 to 8. The eighth is usually ~2000×3200 — more than enough for nineteenth-century printed text.
3. Check whether there is a text layer: `…/pages/<id>/read`. The answer `{"text":null}` means there is no OCR, read by eye.
4. **Derive the formula `scan = constant + page number`** from two or three known pages and check it on a fourth. After that any page is obtained by direct calculation, with no trial and error.
⚠️ In a multi-volume work **each issue has its own constant** — covers and unnumbered sheets shift the count.

**Navigating an alphabetical index — by binary search, not in sequence.**
Take 5 pages at wide intervals, cut from each the **top strip with the first lines**, join them into one contact sheet and read it as one picture. Two or three such probes lead to the right letter. This is an order of magnitude cheaper than leafing through.

## Files below the readability threshold: catch the form covers, do not read in sequence

There are files with **0.04–0.11 MB/page at 1024 px**, and no wider preview exists. A continuous viewing is pointless: 2,000 pages cannot be read, and the line you need is one per household.

**Technique (verified on the 1897 census, DAKO fond 384 inventory 4):**
1. Find out whether the file has a **printed form with fixed layout**. In the census sheets a PDF page is a spread, and **the right half-sheet is always the form's cover** with the single line you need, "Name, patronymic and surname of the head of the household".
2. Catch the cover **by a printed element, not by text**: coat of arms, frame, large typeface. Count the share of dark pixels in a fixed box (for this form — `x 0.66–0.80 / y 0.04–0.14`). Control: headings 0.172–0.220, non-headings 0.092–0.120 — a clean separation.
3. ⚠️ **Take the threshold from the median of the specific file**: exposure differs between files, and the absolute value does not carry over.
4. From each cover found cut out **one line**, put them 25 to a contact sheet and read as one picture.
➜ 2,021 pages are viewed in **nine images** instead of hundreds.
(DAKO = State Archive of Kyiv Oblast.)

## ⚠️ Distinguish "it is not in the source" from "there is no source"

The certifying inscription of a file says **how many sheets are bound in it**. If a register lists sheets Nos. 1–36 and the file has "підшито 2 аркуші" [2 sheets bound], then **the sheets themselves are missing**, and the negative result concerns the **availability of the source**, not its content.
📌 Word it like this: "the household was not found because the city counting district is not digitised", and **not** "there is no such household in the shtetl". This is the same error as taking someone else's itemisation for an inventory.

## Lessons of 05.12–06.12.2026
- **A screenshot of a viewer is not a reading.** Viewers serve a reduced image: ~15 px per letter, where «н» and «з» with a descending loop look alike. A surname read on a screenshot as «…нбергъ» proved at full resolution to be «…збаркъ» — a different family. For a disputed letter get full resolution (~40–45 px per letter; FamilySearch DeepZoom top-level tiles — `searching-familysearch-films`) and compare it with the same letter written by the same hand on the same spread, in words whose reading is certain. Save both crops side by side.
- **Revision volumes: coverage by closing totals.** Each skazka ends with a total of souls; the number of entries read must match it. Faded sheets are logged as "not read", not "no".

## Lessons of 08.12.2026
- **Native resolution for a conclusion:** a reading a conclusion rests on comes from the embedded PDF JPEG or a scan ≥ 1920 px; the crop includes the deciding cells (the row with its column heads, not just the name). A 🟡 set from a reduced preview goes on a list for re-reading at full resolution.

- **Commons previews:** 1280, 1920 and 3840 px all answer (checked 08.12.2026); other widths may give HTTP 400. A reading a conclusion rests on — ≥ 1920 px or the embedded JPEG; the evidential crop — 3840 px or the embedded JPEG.

## Lessons of 12–13.12.2026
- **Index number → act → binary search on frames.** With an act number from an index, open a frame in the middle, read the printed act number, halve the interval; 3–5 frames usually reach the act. Always read the act: two index "hits" (same surname, rare given name) proved to be different families by the parents' names.
- **Map the volume with control frames before reading.** Look at roughly every 20th frame first and write down which years and forms are really there: a file catalogued as "restored records 1899–1921" was in fact copies of the current 1921 register.

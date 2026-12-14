---
name: reading-archive-scans
description: "Reads digitised archival files — revision lists, censuses, metrical books, family lists — from Wikimedia Commons or a downloaded PDF: extracts the original embedded image instead of a re-compressed preview, judges scan quality before work starts, enhances faded handwriting, detects out-of-focus pages, and maps a volume that has no index. Use when reading scanned historical documents, Ukrainian or Russian archive PDFs (DAKhmO, DAKO, DAViO, TsDIAK), old handwriting, or when a scan seems unreadable, a name \"is not found\", or you need to know which page holds which family. Not for finding which Commons file holds a reference (use ukrainian-archives-on-commons) or chaining generations across revisions (use tracing-revision-records). Also triggers on Russian requests: «прочитай скан», «карта тома», «посемейные списки», «ревизские сказки», «ДАХмО», «ДАКО», «ДАВіО», «ЦДІАК»."
---

# Reading archive scans

## Scripts

**`scripts/pagetool.py`** — pulls out pages without re-encoding. Run it, do not read it.
```bash
python3 scripts/pagetool.py info  FILE.pdf                  # pages, sizes, MB per page
python3 scripts/pagetool.py sharp FILE.pdf 55,57,59         # defective shots
python3 scripts/pagetool.py sheet FILE.pdf 241,243,245 s.jpg --crop 0.04 0.40 0.10 0.99 --w 1840
python3 scripts/pagetool.py page  FILE.pdf 128 p.jpg --rot 270
```
**`scripts/mapvolume.py`** — finds title pages in a file with no table of contents.
```bash
python3 scripts/mapvolume.py FILE.pdf --mode both
```
⚠️ Both need `pypdf`, `Pillow`, `numpy`.

("FILE.pdf" is the archival file (*delo*) as a PDF.)

## Order of work

```
- [ ] 1. Download the whole file (not a preview)
- [ ] 2. info — judge whether it is readable at all
- [ ] 3. mapvolume — build the volume map
- [ ] 4. Determine the spread parity ON THE SPOT
- [ ] 5. sheet of the names column, keep a log of numbers
```

### 1. Download it whole

Wikimedia previews are over-compressed and on faded ink they destroy exactly what you need to read; a request for an arbitrary thumbnail width gets HTTP 400 from the server.

```bash
curl -s -A "GenealogyGuideTool/1.0 (personal family research)" -X POST "https://commons.wikimedia.org/w/api.php" \
  --data-urlencode "action=query" --data-urlencode "format=json" \
  --data-urlencode "prop=imageinfo" --data-urlencode "iiprop=url|size" \
  --data-urlencode "titles=File:<exact name>.pdf"
```
POST only: GET runs into rate limits. **The directory prefix in the URL (`a/ab`, `6/68`) is different for every file** — take it from the response; a guessed one gives 404. Find the exact name with the same `api.php`: `list=search` with `srnamespace=6`.

The register of digitised holdings of Ukrainian archives is on `uk.wikisource.org`, in the **`Архів:`** ("Archive:") namespace, with the structure `Архів:<ARCHIVE>/<fond>/<inventory>`. It can be exported via `?action=raw` and grepped.

### 2. Judge the quality in advance

`info` divides the file size by the number of pages:

| MB/page | Resolution | Conclusion |
|---|---|---|
| 2.5–3 | 4000×3000 | handwriting is easy |
| 0.9–1.6 | ~2000×1600 | readable, cropping helps |
| 0.25–0.5 | 690×920 … 840×1120 | only by cropping columns |

⚠️ For files in the bottom row, previews of 1920 and 3840 px are **upscaled**: that is the ceiling of the file, not a viewing setting.

### 3. Volume map

Printed title pages are much blacker than handwritten ones — `--mode printed` catches them by the share of ink and the number of long ruled lines. **If the titles in the file are handwritten, the printed criterion does not work**: `--mode written` picks up a concentration of ink in the top third with an empty bottom.

⭐ **First check whether there is a running header** with the name of the place on every spread: many revision lists have one, and then the map is built by sampling every 20th–40th page along the top strip, with no statistics at all.

🔴 **The file caption, and even the heading of the first list, describe only the beginning of the volume.** A volume captioned as the revision list of one district town turned out to be a compilation: the lists of several shtetls of the district one after another, then late supplementary lists (omitted persons, new arrivals) and papers attached to the file. Build the map **by headings** before any split: one row per section — place, date of the list, first and last frame; supplementary lists and attachments as separate rows. Split agents' ranges by the map and brief them "frames 214–388: list of shtetl N dated … (per the map)", never "the list of shtetl N". Record a zero against a section of the map, not against the file caption.

**Finding the Jewish block in an unindexed revision book:** open the estates in turn (merchants, meshchane, artisans, Jews, farmers, honorary citizens); Jewish households run as one continuous block, recognisable by given names (Pyotr, Pavel, Ivan — not Jewish; Yakov, Abrum, Menakhem, Itsko — likely Jewish). The section ends with an attestation signed by the rabbi or the elders — use it to mark the block's end. Supplements to an earlier revision may be bound into the same book: map them as separate rows. Bessarabian revision pages may hold 100+ entries — budget crops accordingly.

### 4. The spread trap — the main cause of false "not found"

It comes in two forms, and **you must check on the spot by opening two neighbouring pages**:
* **PDF page = one sheet**: the columns are split between sheets, names appear on every second page. The parity **gets shifted** wherever an extra sheet is bound in — three times in one file, nineteen in another. Determine it afresh after every title; the control is the archival foliation in the corner.
* **PDF page = a whole spread**: the male side on the left, the female side on the right, household numbers run consecutively across all pages. Here viewing "every other page" loses exactly half of the households.

### 5. Reading a small scan

**Do not output the whole page** — cut out a strip with the columns you need and stretch it: the letters get three to four times more pixels. No more than 3–4 pages per sheet.

`sharp` objectively separates "I read it badly" from a defective shot: if the variance of the Laplacian is three times lower than the median, the shot is out of focus and cannot be rescued. This turns "could not read" into a precise request for a re-shoot.

## Proof of completeness

**Continuity of household numbering.** Keep a log "page NNN: Nos. X–Y" and check the joins.
⚠️ Read numbering with care: for some scribes a leading "5" is indistinguishable from "3", "2" from "4"; three-digit numbers at the spine are distorted by the curvature ("290" reads as "190"). Compare with neighbouring pages — the series must be monotonic. If the numbering is disputed, completeness rests on **page-by-page coverage**.

## ⚠️ If a scan is damaged or empty — look for ANOTHER copy, do not give up

This is a mandatory step, not an optional one. A document that is missing in one copy is often intact in another.

**Revision lists (*revizskie skazki*) were written in several copies**, and they lie in different fonds:
· the copy of the **treasury chamber** (*kazennaya palata*) — usually this is the digitised fond;
· the copy of the **city duma, town hall (*ratusha*) or volost board** — its own fond in the same archive;
· the copy of the **district treasury**;
· summaries and extracts in the files of the **revision commission**.
The same goes for metrical books: the parish copy and the consistory copy are two different books about the same people.

**The same file is sometimes shot twice** — by the archive and by the Mormons (FamilySearch microfilm). A spoiled frame in one shoot may be intact in the other. A sign of a film shoot is perforation along the edge of the frame.

**Order of action in case of a defect:**
```
- [ ] 1. Name the defect exactly: which sheets, what kind (break in numbering, protective sheet, out of focus)
- [ ] 2. Check the fond's inventory: is there a duplicate of the same year and district
- [ ] 3. Check other holding fonds (duma, town hall, treasury, commission)
- [ ] 4. Check whether there is a second shoot of the same file
- [ ] 5. Check adjacent sources in which the same family must surface:
       recruit lists, family lists, metrical books, kahal tax registers
- [ ] 6. Only after that — record the exact reference as \"not digitised\"; whether to write to the archive is the researcher's decision
```
A targeted request ("двори 193–292 відсутні, розрив між стор. 450 і 454" [households 193–292 are missing, gap between pp. 450 and 454]) is cheaper and faster than a thematic one ("find the Feigel family").

## ⚠️ The inventory must be a paper one. Electronic itemisations are not good for negative conclusions

The itemisations in the `Архів:` namespace on uk.wikisource are **a sample, not an inventory**. Verified: `Архів:ДАХмО/226/79` itemises **308 files out of 9,288** and moreover gets the titles wrong. Three false conclusions in a row were born from it.

✅ **On Commons there is a continuous series of genuine archival inventories** — typewritten, complete:
`ДАХмО фонд N опис N.pdf` — **964 files** · `ДАВіО фонд N опис N.pdf` — 211.
(DAKhmO = State Archive of Khmelnytskyi Oblast; DAViO = State Archive of Vinnytsia Oblast; "фонд" = fond, "опис" = inventory.)
To get the list: POST to `commons.wikimedia.org/w/api.php`, `list=allimages&aiprefix=ДАХмО фонд 227 опис`.

**Reading recipe (not obvious).** An inventory file may weigh 275 MB; when upload.wikimedia.org answers **HTTP 429** for the whole endpoint, it cannot be downloaded whole at that moment (otherwise see "Large files … with range requests" below). Page by page it can be read freely:
```
https://thumb.wikimedia.org/wikipedia/commons/thumb/<pr/prefix>/<NAME>/pageN-3840px-<NAME>.jpg
```
· widths 1280, 1920 and 3840 answer (checked 08.12.2026), other values may give HTTP 400; for a reading a conclusion rests on — 1920 or 3840;
· from the URL that api.php returns, **cut off the tail `?utm_source=…`** — with it the server answers with an error.
· **⚠️ Do not trust the width the API reports.** On 21 November 2026 api.php (`iiurlwidth=1920`) answered `thumbwidth: 1920`, while the `thumburl` itself pointed to `pageN-500px-…`: agents read 500-px pages and could report a false zero. → **Put the width into the path yourself** (`/pageN-1920px-<NAME>.jpg`, or 1280 / 3840 — use a width the server actually serves; 2000 gave an error page), drop `?utm…`, and **after downloading check the real width of the JPEG** (and its size: a 3 KB "page" is an error page). A page narrower than requested is not "no entry" — download it again at the right width.
· **A 429 on `upload.` may not apply to `thumb.`**: the limit is on the host, not on the volume, so range requests to `upload.` get the same 429; try the same `/thumb/` path on `thumb.wikimedia.org` before writing "unavailable".

## Lessons and pitfalls (in references)

The order of work above is enough to start. When something goes wrong, or before a negative conclusion, open the matching file; every lesson there came from a real file read in 2026. Headings, so you know what is where:

**`references/technical-pitfalls.md`** — Film or copy stand — determined by frame width; Low sharpness ≠ defective shot. Confirm by eye; In `pagetool.py` the crop is applied AFTER rotation; How to find title pages: measure INK, not file weight; A page may be NOT a JPEG but a raw raster under FlateDecode; Frame orientation varies WITHIN one series — and frame 1 is no guide; In bilingual metrical books the parity of the Russian frames is its own in EACH book; Large files from upload.wikimedia.org can be downloaded whole with range requests; The enhancement coefficient depends on the scan's resolution; What cannot be read from a reduced preview; When a site does not deliver: tell a bot wall from a geoblock.

**`references/reading-lessons.md`** — Determine the viewing step on the spot — by family numbers; Check a disputed letter against known letters of the same pen; A name outside the onomasticon = a misreading, not a rare name; Reading handwriting with AI — in two passes; Before looking for "where he came from" — read the table header; Captions on Commons can be false — read the cover BEFORE working; The register of submitted returns — an index to what is lost; Printed editions in library readers (no OCR); Files below the readability threshold: catch the form covers, do not read in sequence; Distinguish "it is not in the source" from "there is no source"; Lessons of 05.12–06.12.2026; Lessons of 08.12.2026; Lessons of 12–13.12.2026.


# Technical pitfalls of scans and PDFs

Moved from `../SKILL.md` in version 0.5.20 without changes. Image formats, orientation, sharpness, downloads and enhancement.

## 🔑 Film or copy stand — determined by frame width

Before looking for a "second shoot" or a security negative, determine the method of shooting:
· **film** — the frame width at a given height is **constant**;
· **copy stand** — the width jumps (example: 1485 / 1950 / 911 px at a height of 2000). No negative exists, so there is no point looking for the security fond.
⚠️ "Perforation" along the edge of a frame may be an **artefact of contrast stretching** on a uniform background. Check the edge profile numerically for periodicity, not by eye on the processed picture.

## ⚠️ Low sharpness ≠ defective shot. Confirm by eye

On a **blank sheet** the variance of the Laplacian is just as low as on one shot out of focus: there is nothing sharp to be had. This was learned expensively — two of three "defective" sheets turned out to be blank pages, and they went into the re-shoot request for nothing.
✅ `sharp` only **selects candidates**. Open and look at every candidate: is there any text on it at all, and if there is, is it blurred or bleached out by overexposure (the latter also cannot be rescued by enhancement; the data is not in the file).

## ⚠️ In `pagetool.py` the crop is applied AFTER rotation

When working with `--rot`, the `--crop` coordinates are given **in the coordinate system of the already rotated image**, not the original. Recalculate in advance, or the wrong area is cut out.

## 🔑 How to find title pages: measure INK, not file weight

The weight of a compressed frame is **no good** — it reflects the texture of the paper, not the amount of ink (verified: the "light" frames merged into one lump instead of pointing to the titles).

✅ **A working method, entirely local:**
1. decode the JPEG in **`draft` mode (1/8 resolution)** — fast;
2. take the paper level as the **80th percentile** of the frame's brightness;
3. count the **share of pixels darker than it** — this is the share of ink.

A title gives a share noticeably **below** the median for the file. Real numbers on a file of 2,862 frames: median **0.3156**, threshold **0.2253**, below the threshold 229 frames in 140 groups, **scattered throughout the file** — that is, the criterion really does point to the structure. The run took **~6 minutes, no network needed**.

⚠️ And do not judge the language of the file from a sample: in one and the same file **the tables may be in Hebrew while the titles, extracts and certifying inscriptions are in Russian**. It is the certifications that name the community, district, kind of records and year.

## ⚠️ A page may be NOT a JPEG but a raw raster under FlateDecode

`pagetool.py` fails with "cannot identify image file" when a page is stored not as `/DCTDecode` (JPEG) but as a **raw raster under `/FlateDecode`** (ICCBased, 1600×1200, is encountered). PIL does not recognise such a stream.

✅ **Workaround:** decompress with zlib, determine the number of components as `len(raw) // (width*height)`, and assemble with `Image.frombytes`:
```python
raw = zlib.decompress(stream_bytes)
comp = len(raw) // (w*h)                      # 1 = L, 3 = RGB
img = Image.frombytes("L" if comp==1 else "RGB", (w,h), raw)
```
Take the width and height from `/Width` and `/Height` of the image object.
⚠️ Such frames often lie **on their side** — check and apply `--rot 270`.

## ⚠️ Frame orientation varies WITHIN one series — and frame 1 is no guide

Within the same series of books the orientation changes from file to file: portrait 1500×2000 (no rotation needed), landscape 1600×1200 and landscape 4000×3000 (`--rot 270` needed).
⚠️ **The cover is often portrait even in a landscape book** — you cannot judge by frame 1.
✅ **Look at `/Width` and `/Height` of FRAME 2.** Wider than tall → `--rot 270`, otherwise no rotation. Check **each file separately**.

## ⚠️ In bilingual metrical books the parity of the Russian frames is its own in EACH book

In one series: in two files the Russian entries are on **even** frames, in three others on **odd** ones. A rule derived from one file **does not work** on the next.
✅ Determine afresh **in each file**, by opening two or three frames in a row.

✅ **Use the two dates as a reading check.** Each bilingual entry carries a Jewish date and a Julian one; convert one into the other — a mismatch means a misread digit or a misread line, not a calendar quirk. Alphabetical books (where they survive — in Bessarabia only for the two largest towns) are an entry point, not the record: find the entry there, then read the full act. Read the margins too: a note on a later baptism or legitimation opens a separate branch.

## 🔑 Large files from upload.wikimedia.org can be downloaded whole with range requests

A file of 774 MB can be taken **whole** (HTTP 206, range requests) — page-by-page previews are not needed, and you get the **native resolution**.
If previews are nevertheless needed: `page<N>-1280px-<NAME>.jpg`; use standard widths only — 1280, 1920 or 3840; a non-standard width gives HTTP 400. When `upload.` answers 429 to everything, range requests are refused too: take the pages from `thumb.wikimedia.org`, with the width written into the path and checked after download (see the inventory recipe above).

## ⚠️ The enhancement coefficient depends on the scan's resolution

`DEFAULT_K = 1.6` is calculated for ~2000 px in width. On large scans (**6883×5539**) even `k = 1.4` gives "embossing" — a false relief instead of a stroke. For such frames use **k = 0.8–1.0**.
✅ Rule: the more pixels per letter, the **less** enhancement is needed.

## ⚠️ When a site does not deliver: tell a bot wall from a geoblock

- **Bot wall** (Imperva/Incapsula, Cloudflare): curl gets 403 with `_Incapsula_Resource` or a challenge page. Do not try to get past it with scripts or a faked User-Agent: record the response and give the person the link — they open it in their own browser if the site lets them.
- **Geoblock by IP**: the browser sees the same as curl — "Access denied", an error code and its own IP in the text. A browser **will not help**, nor will the user's Chrome: it has the same address.
- Verified: `szukajwarchiwach.gov.pl` (the catalogue of Polish archives) blocks whole countries by IP — Imperva "Error 16". `cdiak.archives.gov.ua` answers Akamai 403 to scripts; the archive's own catalogue portal `archium.cdiak.archives.gov.ua` is a separate, open site.
📌 Before asking the user to "open it on your side", work out which case this is. Asking a person to repeat what will certainly not work wastes their time.

## ⚠️ What cannot be read from a reduced preview

Ages and personal names can be made out on a preview ~1280 px wide, **place names cannot**. A real case (names changed): a town «…овъ» and a village «…овка» of the same stem were indistinguishable on the preview, and yet they lie in **different districts** — and a conclusion was almost built on that, that the file was captioned wrongly.

**Rule: any place name that is going into a report or conclusion must be reread at maximum resolution.** Age and name — a preview will do; a place name — never.

---
name: citizenship-by-descent-dossier
description: "Builds the genealogical dossier for citizenship by descent: picks the anchor ancestor and the programme that fits him (Germany § 15 StAG and Art. 116 GG, Austria § 58c, Poland confirmation of citizenship, Israel Law of Return, Romania Art. 11 of Law 21/1991, Lithuania, Latvia, Czechia, Hungary, Slovakia), lays out an unbroken document chain generation by generation, reconciles spellings of one person across Russian, Yiddish, Soviet and Latin-script records, and says where to order certificates and apostilles in Ukraine, Moldova, Russia and Belarus. Flags closed programmes (Spain 12/2015, Portugal Sephardic route since 19.05.2026). Use when the user says \"I want German/Polish/Romanian/Israeli/Austrian citizenship\", \"which documents do I need for my great-grandfather\", \"prove my origin\", \"apostille for an archival certificate\". Not legal advice. Also triggers on Russian requests: «гражданство по предку», «справка о тождестве»."
---

# Dossier for citizenship by descent

**Currency of the programme facts:** the table in `references/programs.md` was checked against official pages on 07.10.2026 (skill reviewed 14.12.2026). Programmes open, close and change deadlines: before naming a programme or a deadline, tell the user this date and ask them to check the official page; record the date of that check in the dossier.

> **Not legal advice.** This skill assembles *genealogical* evidence. Programme rules change, and the decision is made by the authority on the specific case. Before filing, the user checks the conditions on the official page of the authority or consulate, and for disputed links, with a lawyer. Say this briefly at the start of every answer about a programme.

## Why this order

Every programme checks one thing: **an unbroken chain of documents from the applicant to an ancestor with the required status**. At every link the same person must be recognizable by name, date and place of birth, and every change of name must be confirmed by a document. Ordering certificates, apostilles and translations costs money and months, so first check cheaply — whether the ancestor qualifies and whether the programme is open — and only then order documents.

## Step 1. The anchor ancestor and the programme

Ask (or find in the user's files): which ancestor, where he lived, in which years, what citizenship or status he could have had, when and why he left or lost it. From the answer pick the programme from the table in `references/programs.md` and check the **key date**:

| Ancestor… | See programme | Key check |
|---|---|---|
| lived in Germany before 30.01.1933 (even without German citizenship) and was persecuted | Germany, § 15 StAG; Art. 116 para. 2 GG if he had citizenship | proof of residence before 1933 (Meldekarten, address books) |
| lived in Austria, left because of persecution before 15.05.1955 | Austria, § 58c StbG | main residence in Austria; citizenship of Austria, a successor state, or stateless |
| lived in interwar Poland | Poland, confirmation of citizenship | whether citizenship was lost (law of 1920, Art. 11; law of 1938) **before the birth** of the next link |
| a Jew (or a child, grandchild of one) | Israel, Law of Return | the ancestor's Jewishness in documents (the "nationality" column) |
| lived in Bessarabia, Northern Bukovina or the Hertsa region in 1918–1940 | Romania, Art. 11 of Law 21/1991 | was a Romanian citizen; descendants up to the 3rd degree; language B1 |
| was a citizen of Lithuania before 15.06.1940 / Latvia on 17.06.1940 | Lithuania, Latvia | had not died or lost citizenship before that date |
| lived in Subcarpathian Rus, Transcarpathia | Czechia § 31, Hungary, Slovakia | citizenship of Czechoslovakia or Hungary in the relevant years |

**Closed to new applications** — do not waste the user's time on them: Spain, law 12/2015 (deadline expired 01.10.2019) and law 20/2022 (applications accepted until 22.10.2025); Portugal, the Sephardic regime (abolished by Lei Orgânica 1/2026, new rules from 19.05.2026). If the user asks specifically about them, explain that the route is closed and suggest checking other lines.

**Trap:** an ancestor who left the Russian Empire before 1918–1920 usually **was not** a citizen of Poland, Lithuania or Latvia, which arose later. Check the dates before building the chain.

**Check which state held the place on the ancestor's key dates.** Take his place (with county, not only the town name) and three dates — birth, the programme's key date, departure or naturalisation abroad. In `references/territory-timeline.md` find which state held the place on each date; in `references/citizenship-changes.md` check **by which rule** he became a citizen (domicile, registration, Heimatrecht, option) and whether he **lost** it before the next link was born (naturalisation, marriage for women, deprivation). If he never held the citizenship but the family belonged to the nation, look at the descent routes in `references/ethnic-programs.md`.

## Step 2. The chain by generations

Fill in the template `assets/chain-table.md`: one row for each link from the applicant up to the anchor ancestor. For each link you need:

1. **birth** (who the parents are — this connects to the previous link);
2. the parents' **marriage** — especially on the maternal line, where the surname changes;
3. **every change of name or surname**, divorce, adoption;
4. for the anchor ancestor, in addition, a **document on status**: passport, Heimatschein, military booklet, 1935 census (Latvia), Meldebestätigung, an entry of religion or nationality.

Why so strict: a document on the ancestor's status does not prove kinship, and a metrical record does not prove status. Both types are needed. The Hungarian information note states plainly: the records of one great-grandfather are not enough, all the intermediate links are needed.

For every cell state: whether the document is in hand, in what form (original, repeat certificate, archival certificate, only an entry in a database), where the record is kept and what its archival reference is. An empty cell is an item of the plan, not a reason to skip the link.

## Step 3. Reconciling spellings

One person looks different in documents of different eras: «Мовша» [Movsha] in the metrical record, «Михаил» [Mikhail] in the Soviet passport, "Moshe" in the Israeli translation, "Mojżesz" in the Polish. The authority is not obliged to guess that this is one person.

1. Compile a **correspondence sheet** for each person in the chain: all forms of the name, patronymic and surname, with the document where each occurs. Use the pairs from `references/name-identity.md`.
2. Note a **second point** of coincidence: year and place of birth, names of parents, spouse, address. A match of the name alone is not enough.
3. Close every discrepancy with a document:
   - a marriage record or a record of a change of name (Soviet notices of a change of surname under the 1924 decree were printed in local newspapers);
   - an archival certificate in which the archive itself states both forms;
   - correction of the civil record in ZAGS/DRATS (the civil registry office);
   - a court establishment of the fact of kinship or of the ownership of a document — a last resort, for a lawyer to decide.
4. Take the **transliteration** of the applicant's name from his foreign passport and keep it the same in all translations. For ancestors ask the translator to give the original Cyrillic next to the Latin — so that the examiner can see the correspondence himself.
5. ⚠️ In the Soviet period children's patronymics were changed even if the father did not change his name: the father is "Berko", the daughter is «Борисовна» [Borisovna]. This is not a break in the chain, but it must be explained by a certificate.

## Step 4. What to order and where

Order: **first find the record online** (metrical book, database, inventory) and learn the exact archival reference, **then** have the user order a certificate or repeat certificate with this reference. A certificate "by reference" is issued faster and less often comes back with the answer "no information".

Authorities accept only official documents: repeat certificates of ZAGS/DRATS, archival certificates and extracts with a seal. Printouts from JewishGen, Geni, MyHeritage and family trees are **only a guide for searching**, they do not go into the package.

Where to order and who affixes the apostille, by country — `references/ordering-and-apostille.md`. The main rules:
- **the apostille is affixed by the country that issued the document**, and only on documents of its own bodies;
- **translation comes after the apostille**, by a sworn translator of the country of filing (Germany recognizes only a sworn translation);
- if the record was not found, order a "certificate of absence of a record": the authority sees that a search was done.

Filling in forms, ordering on portals (Diia, Gosuslugi, servicii.gov.md), payment, letters to archives and consulates — **are done by the person**. You prepare the list, the text and the archival references; you do not log into accounts, pass captchas or make payments.

## Step 5. Checking the package before filing

Go through the list of typical errors:
- [ ] no link is missing (most often — the parents' marriage on the maternal line);
- [ ] each different spelling is closed by a document on identity or change of name;
- [ ] certificates with a seal, without corrections;
- [ ] the apostille was affixed in the country of issue, the translation was made after it and by a recognized translator;
- [ ] the certificate of no criminal record is not older than the programme's limit (Austria — 8 months, Israel — 6);
- [ ] the programme is open on the date of filing (checked on the official page, the date of checking recorded);
- [ ] the law on loss of citizenship for the ancestor was taken into account (Poland 1920 and 1938, Lithuania before 1940, Romania — the decree of 1938);
- [ ] for each link the state that held the place on the birth date is known, and on the maternal line — the woman's citizenship at the child's birth (it usually followed the husband's);
- [ ] no link rests only on a MyHeritage tree or someone else's database;
- [ ] the user knows whether his current citizenship allows dual citizenship (Austria warns about Ukraine; Latvia allows dual citizenship only with a list of countries).

## How to answer

1. One line: "not legal advice, check on the authority's site" (in the user's language).
2. The suitable programmes and **why** (date, ancestor's status) — and which drop out.
3. The chain table from `assets/chain-table.md`, filled in with what is known, with empty cells as the plan.
4. The name-correspondence sheet for disputed links.
5. What to find online before ordering and what to order, where, who affixes the apostille.
6. Open questions for a lawyer or consulate.

Present every programme rule with the date of checking from `references/programs.md`. If the reference has a note "not verified against the page", say so — do not pass it off as an established fact. Do not invent deadlines, fees or document lists that are not in the reference: say that they need to be clarified on the official page. Answer in the user's language.

## References

| File | Use it for |
|---|---|
| `references/programs.md` | today's programmes: who qualifies, documents, status |
| `references/territory-timeline.md` | region → state by exact dates (Bessarabia north/south, Bukovina, Hertsa, Galicia, Volhynia, Podolia, Chełm, Subcarpathia, Vilnius, Memel, Baltics, Poznań/Silesia/Danzig, western Belarus); where records of each period lie |
| `references/citizenship-changes.md` | automatic citizenship and option (Versailles, Saint-Germain/Trianon, Riga, Romania 1924), Soviet citizenship 1939–1941, loss and deprivation, wife following husband, emigration before the state existed |
| `references/ethnic-programs.md` | citizenship-based vs descent/ethnicity routes: Spätaussiedler, § 15 StAG, Art. 116(2) GG, Hungary, Karta Polaka, Lithuania, Latvia, Israel |
| `references/name-identity.md` | one person under different names |
| `references/ordering-and-apostille.md` | where to order certificates, who affixes the apostille |

Every rule in the references carries its source and the date of checking; items marked ⚠️ come from secondary sources — say so to the user.

## Related skills

`verifying-genealogy-findings` — check that a found record really concerns the right person; `reading-archive-scans` — read a metrical record; `tracing-emigrants-to-origin` — if the chain runs through emigrants to the USA or Europe.

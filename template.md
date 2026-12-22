# Verified Clinical Infographic: Reusable Process Template (book-page edition)

A repeatable method for turning a paper, trial report or teaching deck into a fixed-size book
page (SVG -> vector PDF + 300 dpi PNG) whose numbers are sourced and whose labels are honest.

**Dated note, 2026-12-22 (version 3, Dr Ehab's full card spec):** the design section now follows
the book-page style in card-style.md (version 3): page 124.0 x 330.6 mm (351.5 x 937.1 pt), one
column, body 11.0 pt minimum, panel headings 14.5 pt bold, titles 22 pt bold at ~2x leading,
SVG per page converted to vector PDF, PNG preview at 300 dpi (1465 x 3905 px), "Page N of M" in
every footer. The 1440 px mobile book (version 2 and its rev 3 pass) and the old 1080 x 1350
sheet are retired. The source rules and the verification gate below are unchanged. First cards
rebuilt this way: oncology-cards/2026-12-21-tls-risk-stratification-rasburicase-mobile/ and
vte-cards/2026-12-20-vte-prophylaxis-ambulatory-khorana-mobile/.

---

## 1. Intake

Collect before any design work:

- The source: PDF, DOI, image of an existing sheet, or a deck. Get the file path.
- The audience: clinician, student or patient. This decides density and whether to keep trial names.
- The job: summary of one paper, comparison of two strategies, teaching overview of a modality.
- The style the person already likes, if a previous sheet exists. Match it rather than inventing a
  new look. Current style: oncology-cards/card-style.md (version 3, book page).

Output of this step: one sentence stating what the card must let the reader conclude, and one
sentence stating what it must NOT claim.

---

## 2. Source verification: before drawing anything

1. Resolve the citation itself. Authors, journal, year, volume, issue, article number, DOI, PMID.
   Confirm the paper exists and that the author list matches. A fabricated or scrambled citation is
   the most common failure in machine-produced graphics.
2. Get the full text, not the abstract, whenever it is open access. If only the abstract is
   reachable, write down exactly which fields are unverifiable and plan to disclose that on the
   card and in the caption.
3. Extract every quantitative claim into a table with the page, table or figure number it came from:

   | Claim as you plan to print it | Value | CI or range | Population or arm | Where it appears in the source |
   |---|---|---|---|---|

4. Capture the source's own wording for: the intervention arm, the control arm, the primary
   endpoint, and the conclusion sentence. Do not paraphrase these into something stronger.
5. Capture the caveats: exclusion criteria of the analysis, type of data (trial-level vs
   patient-level), heterogeneity, publication bias, subgroup caveats, conflicts of interest.
6. Keep the guideline's recommendation grade or certainty wording exactly (1B, 2C, strong,
   conditional) wherever the card prints the recommendation.

Never carry a number forward from an earlier draft, a summary or memory. Re-read it from the source.

---

## 3. Content architecture (book page)

A structure that works for one card, top to bottom:

1. Kicker: brand, specialty and topic.
2. Title: the clinical question or decision, two lines at 22 pt bold with ~2x leading.
3. Deck: the source, population and evidence grade or design.
4. Optional stat band: the one number that decides the card, in its own band above the panels,
   with the claim and its grade (55 pt hero number, or 30 pt for a normal stat), never beside text.
5. Two to four numbered panels, each one idea: heading (14.5 pt bold) with its number, bold
   lead-in items, source line at the foot (10.5 pt). Put the deciding facts here and cut the rest.
6. "What this does not prove" / caveats and the source's strength of language, in the panels or
   in the footer note. Do not let the bottom line upgrade "may be considered".
7. Footer: full citation, DOI and PMID, the AI-generated / not-medical-advice disclaimer, date
   verified, and "Page N of M".

A card carries one argument. If the content needs more than four panels to stay accurate, cut
rows that do not decide the choice, or split the topic into two cards on two days. If it runs
past one page, let it flow and print "Page N of M" continuously; never shrink the type.

---

## 4. Design system (book page)

Fixed tokens so every card in the series looks like a set. Full specification: card-style.md.

Page and margins
- Page 124.0 x 330.6 mm portrait = 351.5 x 937.1 pt; every page identical size
- Margins 8 mm left/right (22.68 pt; 108 mm column; 98 mm usable inside a panel), 8 mm top and
  bottom breathing room plus the footer band
- Background white `#FFFFFF`

Panels and surfaces
- Panels `#F4F6F8` (or white), fill only — edge open, no hairline border, no shadow, no gradient
- Footer rule 0.8 pt `#D5DAE0` across the text column
- Clear gap between stacked panels: 9 pt

Type (Liberation Sans Regular + Bold, two weights, no italics)
- Kicker 11 pt bold uppercase, accent, tracked +0.9 pt
- Page title 22 pt bold (range 20-24), `#0D2B45`, leading 44 pt (~2x)
- Deck 11.5 pt, `#1A1A1A`, line-height 1.45
- Stat number 30 pt bold (hero 55 pt), accent; unit 15 pt bold; claim 11.5 pt `#0D2B45`
- Panel heading 14.5 pt bold `#0D2B45` with its number 11.5 pt bold accent
- Body 11.0 pt minimum (never under 10 pt anything readable), line-height 1.45, `#1A1A1A`, bold lead-ins
- Source credits / panel source lines 10.5 pt, `#5A6470`, line-height 1.30
- Footer citation and disclaimer 10.5 pt `#5A6470`; "Page N of M" 10.0 pt `#5A6470`
- Live rendered type only (real font files, drawn by the script); never text baked into a
  generated image

Colour
- Body `#1A1A1A`; headings `#0D2B45`; source credits `#5A6470`; panel `#F4F6F8`; rule `#D5DAE0`
- One accent per specialty, 4.5:1 or better: oncology red `#B5121B` (VTE burgundy `#7F1D2D`)
- Hard contrast floor 4.5:1 between every text colour and the fill behind it; the build script
  asserts the pairs and refuses below 4.5

Layout
- Single column, no side-by-side boxes; big stat block in its own band above the caption/body
- Flow content runs downward with arrows (↓) between steps
- Tables maximum two columns; anything wider becomes labelled rows
- Intervals written as text: "RR 0.51 (0.34-0.67)"
- Footer on every page: "Page N of M" continuous; single card is "Page 1 of 1" plus the
  citation/disclaimer above the rule on the final page
- One image per queue entry; for a multi-page card the posting image is the stacked `card-all.png`

Drawings and files
- SVG generated per page (shapes, rules, text; no raster images), converted to vector PDF with
  cairosvg (WeasyPrint on the same SVG when cairosvg is absent); fonts embedded, text extractable
- `card.svg` (single page) or `card-p1.svg`, `card-p2.svg`, ...; `card.pdf`; 300 dpi PNG preview
  `card.png` (page 1, 1465 x 3905 px), `card-p2.png`..., `card-all.png` when multi-page

---

## 5. Build

- Generate with a script you keep: `build.py` + `cardkit.py` in the card folder (SVG generated
  by the script, converted to PDF, rasterised with pypdfium2 at 300 dpi). Every later revision
  is a rerun, not a redraw.
- One function per panel type so a section can be reordered or dropped without touching the rest.
- Write the citation and the disclaimer as constants at the top of the script so they cannot
  drift between panels. The disclaimer states the card is AI-generated and not medical advice.
- Check the PDF is one page per intended page, every page 351.5 x 937.1 pt, with fonts embedded
  and text extractable; check the PNG is 1465 x 3905 px per page and lossless.
- Render, then look at the result at full width and at phone size: check clipped descenders,
  overflowing panels, orphaned headings, wrapped source lines, the footer citation complete, the
  page number right, and the contrast check passing.

---

## 6. Verification pass (do this before delivering, always)

Run each printed claim back against the source table from step 2:

- [ ] Every hazard ratio, odds ratio, percentage, dose, patient count and CI matches the source
      digit for digit
- [ ] Every confidence interval is the one printed in the source, not recomputed
- [ ] The comparator in each row is what the trial actually used (placebo, observation,
      chemotherapy, standard of care)
- [ ] Arm labels match the source's terminology (for example neoadjuvant vs perioperative vs
      adjuvant; do not shorten perioperative to "before surgery" if treatment continued afterwards)
- [ ] "n trials" is not silently per-arm when the source counts across arms
- [ ] Significance wording matches: a CI crossing 1.0 is never described as a benefit
- [ ] Recommendation grade and strength wording match the source (1B, 2C, "consider", "may")
- [ ] Subgroups that go the other way are shown, not omitted
- [ ] The conclusion uses the source's own strength of language, not a stronger one
- [ ] Caveats present in the source (exclusions, trial-level data, heterogeneity, publication bias)
      appear somewhere on the card or in the footer note
- [ ] Citation verified, with the date verified stated
- [ ] Disclaimer printed (AI-generated, not medical advice); no patient identifiers, no
      institution-internal data, no watermarks
- [ ] Render checked at phone size: no clipping, footer complete, body at least 11.0 pt, source
      lines 10.5 pt, footer 10.5/10.0 pt, title 20-24 pt, contrast check passed, every page
      351.5 x 937.1 pt, "Page N of M" correct, SVG/PDF vector with text extractable

Failure modes this checklist exists to catch, from real revisions:

- Numbers all correct, but a row's control arm mislabelled
- An intervention described more simply than the trial design allows
- A bottom line that upgrades "may be considered" into "should be used"
- A trial count attributed to one arm when it spans the whole analysis
- A subgroup that contradicted the headline quietly dropped
- Caveats that existed in the paper and vanished from the graphic

---

## 7. Delivery

- Send the PNG with a short message that leads with the headline finding, then the correction list
  if this was an audit, then the caveats. For a multi-page card send the stacked `card-all.png`
  or the pages in order.
- State plainly what was verified and what could not be.
- Keep the file path stable across revisions so the person's existing copy is replaced rather than
  multiplied.
- Offer exactly one next step (split it, rebuild a panel, audit another sheet). Do not pile on
  options.

---

## 8. Reusable job specification

Fill this in and hand it to whoever or whatever builds the card:

SOURCE: path or DOI, full text available: yes or abstract only
JOB: one sentence, what the reader must be able to conclude
MUST NOT CLAIM: one sentence
AUDIENCE: clinician or student or patient
STRUCTURE: kicker, title, deck, optional stat band, 2-4 numbered panels, footer
STYLE: the token block in section 4, page 124.0 x 330.6 mm (351.5 x 937.1 pt), SVG -> PDF, 300 dpi PNG
VERIFICATION: every number traced to a page or table of the source; audit list returned with the file
DELIVERABLE: PNG path, PDF path, audit list of any corrected labels, stated limits

---

## 9. Caption and standard links footer

Append this footer line verbatim as the last line of every card and video caption, after a blank
line. Copy it character for character; do not reword or drop the link.

```
All links: https://oncodocacademy.github.io/
```

Every caption ends with this links footer; keep the whole caption within the platform limit — if it
exceeds 1024 characters, shorten the prose, never drop the footer. The footer is 44 characters (46
with the blank line before it), so the takeaways, source and questions must fit in about 978
characters. The links page at https://oncodocacademy.github.io/ lists all nine channels.
Telegram's photo and video caption limit is 1024 characters; the
repository validator refuses any queue entry over 1024, so an over-long caption blocks the post.

---

Educational summary template. The card it produces is not a clinical protocol and replaces neither
the source paper nor local guidance.

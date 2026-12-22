# Verified Clinical Infographic: Reusable Process Template (single-page edition)

A repeatable method for turning a paper, trial report or teaching deck into a fixed-size single
page (SVG -> vector PDF + 300 dpi PNG) whose numbers are sourced and whose labels are honest.

**Dated note, 2026-12-22 (version 4, single page 1440 x 2560):** Dr Ehab asked for shorter,
wider cards. The design section now follows card-style.md (version 4): page 121.9 x 216.7 mm
(345.6 x 614.4 pt) = 1440 x 2560 px at 300 dpi, **one page per card**, one column, body 11.0 pt
minimum, panel headings 14.5 pt bold, titles 22 pt bold at ~2x leading, one SVG converted to a
vector PDF, PNG at exactly 1440 x 2560 px, "Page 1 of 1" in the footer. Content that overflows
is trimmed (rows first, never the type); it never flows to a second page. The tall book page
(version 3, 124.0 x 330.6 mm), the 1440 px mobile book (version 2) and the old 1080 x 1350 sheet
are retired. The source rules and the verification gate below are unchanged. First cards rebuilt
this way: oncology-cards/2026-12-21-tls-risk-stratification-rasburicase-mobile/ and
vte-cards/2026-12-20-vte-prophylaxis-ambulatory-khorana-mobile/.

---

## 1. Intake

Collect before any design work:

- The source: PDF, DOI, image of an existing sheet, or a deck. Get the file path.
- The audience: clinician, student or patient. This decides density and whether to keep trial names.
- The job: summary of one paper, comparison of two strategies, teaching overview of a modality.
- The style the person already likes, if a previous sheet exists. Match it rather than inventing a
  new look. Current style: oncology-cards/card-style.md (version 4, single page 1440 x 2560).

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

## 3. Content architecture (single page)

A structure that works for one card, top to bottom:

1. Kicker: brand, specialty and topic.
2. Title: the clinical question or decision, two lines at 22 pt bold with ~2x leading.
3. Deck: the source, population and evidence grade or design (optional; drop it first when the
   page is tight).
4. Optional stat band: the one number that decides the card, in its own band above the panel,
   with the claim and its grade (55 pt hero number, or 30 pt for a normal stat), never beside text.
5. One numbered panel (a second only if both fit): heading (14.5 pt bold) with its number, bold
   lead-in items, source line at the foot (10.5 pt). Put the deciding facts here and cut the rest.
6. "What this does not prove" / caveats and the source's strength of language, in the panel or
   in the footer note. Do not let the bottom line upgrade "may be considered".
7. Footer: full citation, DOI and PMID, the AI-generated / not-medical-advice disclaimer, date
   verified, and "Page 1 of 1".

A card carries one argument. It must fit the one page: when it overflows, trim rows that do not
change the decision, shorten the wording while keeping the grade and the source's own strength,
and shorten the footer caveats. If the claim cannot fit without losing its strength, split the
topic into two cards on two days. Never shrink the type below 11.0 pt body.

---

## 4. Design system (single page 1440 x 2560)

Fixed tokens so every card in the series looks like a set. Full specification: card-style.md.

Page and margins
- Page 121.9 x 216.7 mm portrait = 345.6 x 614.4 pt = 1440 x 2560 px at 300 dpi; one page per card
- Margins 8 mm left/right (22.68 pt; 105.9 mm column; 95.9 mm usable inside a panel), 8 mm top and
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
- Body 11.0 pt minimum (never under 11.0 pt), line-height 1.45, `#1A1A1A`, bold lead-ins
- Source credits / panel source lines 10.5 pt, `#5A6470`, line-height 1.30
- Footer citation and disclaimer 10.5 pt `#5A6470`; "Page 1 of 1" 10.0 pt `#5A6470`
- Live rendered type only (real font files, drawn by the script); never text baked into a
  generated image

Colour
- Body `#1A1A1A`; headings `#0D2B45`; source credits `#5A6470`; panel `#F4F6F8`; rule `#D5DAE0`
- One accent per specialty, 4.5:1 or better: oncology red `#B5121B` (VTE burgundy `#7F1D2D`)
- Hard contrast floor 4.5:1 between every text colour and the fill behind it; the build script
  asserts the pairs and refuses below 4.5

Layout
- Single column, no side-by-side boxes; big stat block in its own band above the panel
- Flow content runs downward with arrows (↓) between steps
- Tables maximum two columns; anything wider becomes labelled rows
- Intervals written as text: "RR 0.51 (0.34-0.67)"
- Footer on the one page: "Page 1 of 1" plus the citation/disclaimer above the rule
- One image per queue entry: `card.png`; there is no second page and no `card-all.png`
- Content that overflows the page stops the build; trim rows, never shrink the type (floor:
  body 11.0 pt, source 10.5 pt, footer 10.5 / 10.0 pt)

Drawings and files
- SVG generated once per card (shapes, rules, text; no raster images), converted to vector PDF with
  cairosvg (WeasyPrint on the same SVG when cairosvg is absent); fonts embedded, text extractable
- `card.svg`; `card.pdf` (345.6 x 614.4 pt, 1 page); 300 dpi PNG preview `card.png` exactly
  1440 x 2560 px

---

## 5. Build

- Generate with a script you keep: `build.py` + `cardkit.py` in the card folder (SVG generated
  by the script, converted to PDF, rasterised with pypdfium2 at 300 dpi). Every later revision
  is a rerun, not a redraw.
- One function per panel type so a section can be reordered or dropped without touching the rest.
- Write the citation and the disclaimer as constants at the top of the script so they cannot
  drift between panels. The disclaimer states the card is AI-generated and not medical advice.
- Check the PDF is exactly one page, 345.6 x 614.4 pt, with fonts embedded and text extractable;
  check the PNG is exactly 1440 x 2560 px and lossless.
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
      lines 10.5 pt, footer 10.5/10.0 pt, title 20-24 pt, contrast check passed, one page
      345.6 x 614.4 pt, PNG 1440 x 2560 px, "Page 1 of 1" correct, SVG/PDF vector with text
      extractable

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
  if this was an audit, then the caveats. There is one PNG per card.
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
STRUCTURE: kicker, title, optional deck, optional stat band, one numbered panel (a second only if both fit), footer
STYLE: the token block in section 4, page 121.9 x 216.7 mm (345.6 x 614.4 pt), one page, SVG -> PDF, 300 dpi PNG 1440 x 2560 px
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

# Verified Clinical Infographic: Reusable Process Template (mobile-book edition)

A repeatable method for turning a paper, trial report or teaching deck into a single tall PNG card
whose numbers are sourced and whose labels are honest.

**Dated note, 2026-12-21 (rev 2 later same day):** the design section now follows the mobile-book
style in card-style.md (version 2): 1440 px wide at about 9:19.5, white ground, red kicker, bold
black title, numbered light-grey panels with bold lead-ins and a source line each, 36 px body type,
and a 38 px citation and disclaimer. The old 1080 x 1350 dense sheet, forest plots and two-column
boxes are retired. The source rules and the verification gate below are unchanged. First card built
this way:
oncology-cards/2026-12-21-tls-risk-stratification-rasburicase-mobile/.

**Dated note, 2026-12-22 (rev 3, legibility pass):** Dr Ehab said the card lettering looked hazy
("Hazy writings not comfortable to eyes."). Body text is now near-black `#111111` at weight 500,
line-height 1.45-1.5, letter-spacing normal; title and panel headings `#000000`; source lines
`#374151`; panels `#F5F5F7`, no shadow or gradient; PNG rendered sharp at 1440 px with no resampling
or JPEG step. Full tokens in card-style.md. First card built this way:
oncology-cards/2026-12-22-cdi-fidaxomicin-vancomycin-haematology/.

---

## 1. Intake

Collect before any design work:

- The source: PDF, DOI, image of an existing sheet, or a deck. Get the file path.
- The audience: clinician, student or patient. This decides density and whether to keep trial names.
- The job: summary of one paper, comparison of two strategies, teaching overview of a modality.
- The style the person already likes, if a previous sheet exists. Match it rather than inventing a
  new look. Current style: oncology-cards/card-style.md (mobile book).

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

## 3. Content architecture (mobile-book)

A structure that works for one phone card, top to bottom:

1. Kicker: brand, specialty and topic.
2. Title: the clinical question or decision in two bold lines.
3. Deck: the source, population and evidence grade or design.
4. Optional number panel: the one number that decides the card, in pale pink, with the claim and
   its grade beside it.
5. Two to four numbered panels, each one idea: bold lead-in word or phrase, two to four short
   items, source line at the foot. Put the deciding facts here and cut the rest.
6. "What this does not prove" / caveats and the source's strength of language, in the panels or
   in the footer note. Do not let the bottom line upgrade "may be considered".
7. Footer: full citation, DOI and PMID, disclaimer, date verified.

A card carries one argument. If the content needs more than four panels to stay accurate, the card
is too big: cut rows that do not decide the choice, or split the topic into two cards on two days.

---

## 4. Design system (mobile book)

Fixed tokens so every card in the series looks like a set. Full specification:
card-style.md.

Ground and surfaces
- Background: white `#FFFFFF`
- Panels: `#F5F5F7`, 30 px radius, no border, no shadow, no gradient
- Highlight panel: pale pink `#FBECEB`
- Footer rule: 2 px `#D9DCE1`

Type
- Sans-serif throughout (Noto Sans first for the 500 weight, then Nimbus Sans or a Helvetica/Arial
  metric-compatible face); never a condensed or light face
- Kicker 30-33 px bold uppercase, red `#B3261E`, letter-spaced
- Title 77-83 px bold, `#000000`, line-height 1.05-1.08, letter-spacing normal, two lines
- Deck 36 px, `#111111`, line-height 1.45
- Panel heading: red number 41 px + bold title 47 px, `#000000`, letter-spacing normal
- Body 36 px, weight 500, line-height 1.45-1.5, letter-spacing normal, `#111111`, bold lead-ins
- Panel source line 31 px, `#374151`
- Big number 140-150 px bold red with a 51 px unit
- Footer citation and disclaimer 38 px (never below 38 px), line-height 1.45
- Live rendered type only (real font files, drawn by the script). Never text baked into a generated
  image: spelling and numerals must be exact.

Accents
- Red `#B3261E`, dark red `#7A1D17`, pink `#FBECEB`
- Navy `#10294A` and terracotta `#A85C3F` only as small accents if needed; never a fill or a
  second ground

Layout
- Canvas 1440 px wide, height free (about 9:19.5; 3080-3120 px tall before rev 3, now typically
  3400-3800 px with the rev 3 line-height, one phone screen is not a hard limit);
  margins 77 px sides, 64 top, 56 bottom
- One column. No tables wider than three columns, no forest plots, no whisker charts, no
  side-by-side boxes
- Intervals written as text: "RR 0.51 (0.34-0.67)"
- Readable on a phone without pinch-zoom: if body text needs zooming, the type is too small
- One image per queue entry; the GitHub queue takes one image_url, so do not plan a multi-image post

---

## 5. Build

- Generate with a script (HTML + render-pdf + pypdfium2, or Pillow or equivalent, drawn shapes and
  live type). Keep the script: every later revision is a rerun, not a redraw.
- One function per panel type so a section can be reordered or dropped without touching the rest.
- With a white ground, the "last non-white pixel" scan stops at the last ink, so add the bottom
  padding back before setting the final page height; check the PDF is one page.
- Write the citation and the disclaimer as constants at the top of the script so they cannot drift
  between panels.
- Export the PNG sharp: render the vector PDF directly at 1440 px wide (no downscale or resize), save
  lossless PNG, never recompress via JPEG.
- Render, then look at the result at full width: check for clipped descenders, overflowing panels,
  orphaned headings, wrapped source lines, and that the footer text is complete (not cut by the
  page end).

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
- [ ] Disclaimer printed; no patient identifiers, no institution-internal data, no watermarks
- [ ] Render checked at phone size: no clipping, footer complete, body at least 36 px and citation
      and disclaimer at least 38 px at 1440 wide, one page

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
  if this was an audit, then the caveats.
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
STRUCTURE: kicker, title, deck, optional number panel, 2-4 numbered panels, footer
STYLE: the token block in section 4, 1440 px wide portrait, white ground, live type
VERIFICATION: every number traced to a page or table of the source; audit list returned with the file
DELIVERABLE: PNG path, audit list of any corrected labels, stated limits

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

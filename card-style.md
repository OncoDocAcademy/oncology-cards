# Oncology card: the mobile-book style (version 2)

**Dated note, 2026-12-21 (rev 2 later same day):** canvas widened from 1080 to 1440 px at a 9:19.5
ratio after Dr Ehab asked to increase the width and remove the black side bars on a phone; type and
padding scaled to match. Version 2 replaces the 1080 x 1350 dense sheet and its forest-plot rules.
Dr Ehab said the cards are not readable on a phone and sent the "One Disease a Day" cardiology
book (inbox/2026-12-21/OneDiseaseADay-01-cardiology-2.pdf, pages 3-6) as the target look. The old
style and the 2026-12-16 reference card stay in the archive; cards already posted are not rebuilt
unless asked. First card in this style: oncology-cards/2026-12-21-tls-risk-stratification-rasburicase-mobile/.

**Dated note, 2026-12-22 (rev 3, legibility pass):** Dr Ehab said the first card's lettering looked
hazy ("Hazy writings not comfortable to eyes."). Changes, applied to both card pipelines: body text
near-black `#111111` (was grey `#3D4550`), title and panel headings `#000000`, source lines darker
`#374151` (was `#5C6572`), panel ground `#F5F5F7` with no gradient and no shadow, body weight 500
(Noto Sans Medium; Nimbus Sans ships only regular and bold, so weight 500 needs Noto Sans first in the
font stack), line-height 1.45-1.5 for body text, normal letter-spacing (no negative tracking), no
condensed or light faces, and PNG export rendered sharp at 1440 px with no resampling or JPEG step.
Kicker red `#B3261E` unchanged. First card built this way: oncology-cards/2026-12-22-cdi-fidaxomicin-vancomycin-haematology/.

The reference is the mobile book: white page, small red uppercase kicker, large bold black sans-serif
title, very light neutral (`#F5F5F7`) rounded panels with a red section number and a bold black heading, bold
lead-in words inside the body, a small dark-grey (`#374151`) source line at the foot of each panel, and a thin footer rule
with the full citation. Read the book pages before drawing, and put the finished render beside them.

## Page

- Portrait, 1440 px wide, sized to a phone screen: width/height about 9:19.5 (a 1440-wide card landed
  at 3080-3120 px tall before rev 3; with the rev 3 body line-height 1.45-1.5 a full card lands taller,
  about 3400-3800 px — height stays free, one column, and cut rows only if it drifts far past that).
  One tall image, white ground, filling the phone width with no side bars when the phone fits it. One
  image per queue entry: the GitHub queue takes a single image_url, so do not plan a multi-image post.
- White ground `#FFFFFF`. Margins: 77 px left and right, 64 px top, 56 px bottom. Nothing inside the
  margins except the footer rule that spans the text column.
- Readable on a phone without zooming. Body text 36 px at 1440 wide (never below 36 px), weight 500,
  line-height 1.45-1.5, letter-spacing normal; the citation and disclaimer 38 px; panel source lines
  31 px `#374151`. If the content does not fit the 9:19.5 canvas, cut to the deciding claims, do not
  shrink the type, and never switch to a condensed or light face.
- Sharp PNG export: render the vector page directly at 1440 px wide (device scale 1, no downscale or
  resize after render), save lossless PNG, never recompress via JPEG.

## Top to bottom

1. **Kicker**: red `#B3261E`, bold, uppercase, letter-spaced, 30-33 px. Brand, specialty and topic
   in one line where possible: "ONCODOC ACADEMY · HAEMATOLOGY · TLS".
2. **Title**: bold black (`#000000`) sans-serif, 77-83 px, line-height 1.05-1.08, letter-spacing
   normal, two lines, the clinical question or decision ("Tumour lysis syndrome / allopurinol or
   rasburicase?"). Black, not serif, not a coloured second line.
3. **Deck**: 36 px `#111111`, one or two lines: guideline or trial, population, and evidence grade
   or design ("BSH updated guideline 2025 · adults and children · GRADE 1B-2C").
4. **Optional number panel**: pale pink `#FBECEB`, 30 px radius, one large red number (140-150 px)
   with a short unit beside it, a bold dark-red line carrying the claim with its recommendation
   grade or interval, and a grey source line. Use it only when one number decides the card.
5. **Numbered panels**: 2 to 4 `#F5F5F7` panels, 30 px radius, 30-38 px inner padding,
   24-28 px apart. Each panel:
   - heading row: red number (41 px bold) + bold black `#000000` heading (47 px), letter-spacing
     normal, one line if possible;
   - body: 36 px, weight 500, line-height 1.45-1.5, letter-spacing normal, ink `#111111`. Open each
     item with a bold lead-in word or
     phrase ("High risk:", "Low:", "Children:"), then the fact in plain sentences. Two to four items
     per panel, about 40-70 words in all;
   - source line: 31 px `#374151`, at the bottom of the panel, naming the guideline table or
     recommendation number ("BSH 2025 · Table 2", "BSH 2025 · Recommendations 1B-2C").
6. **Footer**: thin rule `#D9DCE1` (2 px) across the text column, then a red uppercase "SOURCE"
   label (28 px, letter-spaced), the full citation at 38 px with DOI and PMID, and the disclaimer and
   caveats at 38 px, ending with the date verified.

## Content rules for a phone

- One clinical choice per card. Put the deciding facts in the panels and leave out the rows that
  only fill a table.
- No tables wider than three columns, no forest plots, no whisker charts, no side-by-side boxes or
  two-column layouts. An interval is written as text: "RR 0.51 (0.34-0.67)". If a comparison truly
  needs a plot, make a separate teaching page, not this card.
- Keep the source's own strength of language and its grade codes (1B, 2C); "consider" stays
  "consider", "may be sufficient" stays "may be sufficient".
- Numbers keep their units, denominators and time points. A CI that crosses 1.0 is never called a
  benefit.
- Subgroups that behave differently (children, high vs intermediate risk) get their own bold
  lead-in, not a footnote.
- Every panel carries its own source line; the footer carries the full citation.

## Type and colour

- Sans-serif throughout (Noto Sans first for the 500 body weight, then Nimbus Sans or a Helvetica/Arial
  metric-compatible face available to the renderer). Never a condensed or light face. Live type only,
  never text baked into a generated image.
- Ink/body `#111111`; headings and title `#000000`; source/muted `#374151`; red `#B3261E`; dark red
  `#7A1D17`; pink `#FBECEB`; panel `#F5F5F7`; rule `#D9DCE1`. Navy `#10294A` and terracotta `#A85C3F` may be used only as
  small accents if a card needs them; they never replace the white ground or the red kicker.
- No shadows, no gradients, no full-colour backgrounds, no decorative icons.
- Body weight 500 (not 400); line-height 1.45-1.5 on body, deck, hero line and footer note;
  letter-spacing normal on body and headings (only the uppercase kicker is tracked).

## What stays true on every card

Every number on the card is in the source text, read that run and logged in the claims table; arm
and group labels use the source's terminology; the two sides of a guideline (what it recommends and
what the evidence does not prove) are both present; the citation is complete enough for a colleague
to open the paper (authors, title, journal, year, volume, pages, DOI, PMID); the disclaimer is
printed; the date verified is printed; no patient identifiers. The verification gate in
template.md is unchanged and still runs before delivery.

## Caption and standard links footer

Append this footer line verbatim as the last line of every card and video caption, after a blank
line. Copy it character for character; do not reword or drop the link.

```
All links: https://oncodocacademy.github.io/
```

Every caption ends with this links footer; keep the whole caption within the platform limit — if it
exceeds 1024 characters, shorten the prose, never drop the footer. The footer is 44 characters (46
with the blank line before it), so the rest of the caption has about 978 characters. The links page
at https://oncodocacademy.github.io/ lists all nine channels.

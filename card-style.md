# Oncology card: the book-page style (version 3, 22 Dec 2026)

**Dated note, 2026-12-22 (version 3, Dr Ehab's full card spec, 09:46):** The card is now a
fixed book page, not a tall phone sheet: 124.0 x 330.6 mm portrait (351.5 x 937.1 pt), one
column, SVG per page converted to a vector PDF with embedded fonts and extractable text, and
a 300 dpi PNG preview. This supersedes the 1440 px mobile book (version 2, 21 Dec) and its
rev 3 legibility pass (22 Dec 00:12). The old 1080 x 1350 sheet and the 1440 px phone card
are archived; cards already posted are not rebuilt unless asked. First cards rebuilt in this
style: oncology-cards/2026-12-21-tls-risk-stratification-rasburicase-mobile/ and
vte-cards/2026-12-20-vte-prophylaxis-ambulatory-khorana-mobile/.

The look is still the "One Disease a Day" mobile book (the PDF Dr Ehab sent 21 Dec, saved at
inbox/2026-12-21/OneDiseaseADay-01-cardiology-2.pdf, pages 3-6): white page, small accent
uppercase kicker, large bold navy title with airy two-line leading, a big headline number in
its own band, stacked light panels with a numbered heading, bold lead-in words and a source
line, and a footer with the citation and disclaimer. Read the book pages before drawing, and
put the finished render beside them.

## Page

- **Width 124.0 mm, height 330.6 mm portrait = 351.5 x 937.1 pt.** Every page identical size.
  At 300 dpi that is 1465 x 3905 px (124.0 mm x 300 / 25.4 = 1464.6 px; note that the 1646 px
  figure in the 22 Dec note is 139.4 mm at 300 dpi and does not fit a 124.0 mm page — the page
  size in mm/pt is the master, the PNG follows it).
- **Margins:** 8 mm left and right (22.68 pt), giving a 108 mm text column (306.1 pt). Text
  inside a panel has 98 mm usable (277.8 pt): 5 mm (14.17 pt) panel padding each side. Top and
  bottom breathing room 8 mm (22.68 pt), plus a footer band on every page.
- **Background:** `#FFFFFF`. Nothing inside the margins except the footer rule across the
  text column.
- **One image per queue entry.** `posts.json` takes a single `image_url`; a card that fits one
  page is one PNG. A card that runs past one page uses "Page N of M" (see Footer) and its
  posting image is the stacked `card-all.png` (or the pages are not split across posts).

## Type

Two weights only — Liberation Sans Regular and Bold; no italics, no condensed or light faces.

| Element | Size | Weight | Colour | Leading |
|---|---|---|---|---|
| Kicker (uppercase, tracked +0.9 pt) | 11.0 pt | Bold | accent | 1.3 |
| Page title | 22 pt (range 20-24) | Bold | `#0D2B45` | 2.0x (44 pt) |
| Deck | 11.5 pt | Regular | `#1A1A1A` | 1.45 |
| Headline stat number | 30 pt (range 27-33); hero up to 55 pt | Bold | accent | 1.02 |
| Stat unit | 15 pt (hero) / 11 pt | Bold | accent | same baseline |
| Stat claim line | 11.5 pt | Regular | `#0D2B45` | 1.45 |
| Panel heading | 14.5 pt | Bold | `#0D2B45` | 1.32 |
| Panel number | 11.5 pt | Bold | accent | with heading |
| Body | 11.0 pt minimum (never under 10 pt for anything readable) | Regular | `#1A1A1A` | 1.45 |
| Bold lead-in inside body | 11.0 pt | Bold | `#1A1A1A` | 1.45 |
| Source credits / panel source line | 10.5 pt | Regular | `#5A6470` | 1.30 |
| Footer citation and disclaimer | 10.5 pt | Regular | `#5A6470` | 1.30 |
| Footer page number ("Page N of M") | 10.0 pt | Regular | `#5A6470` | 1.30 |

- Line spacing 1.45 everywhere in running text; title leading ~2x (44 pt on 22 pt).
- Live type only, real font files, never text baked into a generated image.
- Font stack: `'Liberation Sans', 'Nimbus Sans', 'Noto Sans', sans-serif`. Where Liberation
  Sans is not installed, fontconfig resolves the first name to a metrically compatible face
  (this environment, 22 Dec 2026: Nimbus Sans, Regular + Bold only); the same SVG uses
  Liberation Sans on a host that has it.

## Colour

- Body `#1A1A1A` near-black; headings and title `#0D2B45` deep navy; source credits and
  footnotes `#5A6470` grey.
- Panels: white or `#F4F6F8`; the panel edge is **open** (fill only) — never a hairline border,
  never a shadow or gradient.
- One accent per specialty, dark enough for 4.5:1. Oncology/haematology accent: clinical red
  `#B5121B` (VTE cards keep burgundy `#7F1D2D`; the RCM page uses a navy accent).
- **Hard contrast floor 4.5:1** between every text colour and the fill behind it. Measured for
  oncology: body 17.4 on white / 16.1 on panel; headings 14.5 / 13.4; source 6.0 / 5.6;
  accent 6.9 / 6.3. The build script checks the pairs and refuses to render below 4.5.

## Structure

- Single column, no side-by-side boxes. Panels stack with a clear gap (9 pt).
- **Big stat block in its own band above the caption/body**, never beside or behind text.
  Use it only when one number decides the card; number 55 pt for the one hero stat, 30 pt for
  a normal stat.
- **Multi-line titles with ~2x line-height leading** (2 lines at 22 pt = 88 pt).
- **Flow content runs downward with arrows**: any sequence (pathway, stepwise decision) is laid
  vertically with a small downward accent arrow between steps. Never left-to-right.
- **Tables: maximum two columns**; anything wider is rewritten as labelled rows. Intervals are
  written as text ("RR 0.51 (0.34-0.67)").
- Top to bottom: kicker, title, deck, optional stat band, 2-4 numbered panels (heading row,
  items with bold lead-ins, source line), footer.
- **Footer on every page** with "Page N of M" continuous (single card: "Page 1 of 1" plus the
  citation/disclaimer). The citation and disclaimer sit above the footer rule on the final
  page; every earlier page carries the rule and its page number.
- Every panel carries its own source line; the footer carries the full citation.

## Drawings and output files

- Drawings are generated **SVG**: shapes, rules and text only, no downloaded raster images.
- **SVG per page** (`card.svg` for a single page, `card-p1.svg`, `card-p2.svg`, ... when the
  content flows to more than one page) converted to a **vector PDF** — `cairosvg` where it is
  installed, WeasyPrint on the same SVG where it is not. Fonts embedded, text extractable.
- **One PDF per card/series** (`card.pdf`), every page 351.5 x 937.1 pt.
- **PNG preview for the posting pipeline**: 300 dpi, 1465 x 3905 px per page (`card.png` is
  page 1; `card-p2.png`... later pages; `card-all.png` stacks the pages into one image).
  Rendered straight from the vector PDF, lossless PNG, no resampling or JPEG step.
- Build with a script you keep: `build.py` + `cardkit.py` in the card folder, one function per
  panel type, citation and disclaimer as constants at the top.

## Content rules for a page

- One clinical choice per card. Put the deciding facts in the panels and leave out rows that
  only fill a table.
- Keep the source's own strength of language and its grade codes (1B, 2C); "consider" stays
  "consider", "may be sufficient" stays "may be sufficient".
- Numbers keep their units, denominators and time points. A CI that crosses 1.0 is never called
  a benefit.
- Subgroups that behave differently (children, high vs intermediate risk) get their own bold
  lead-in, not a footnote.
- Sources: NCCN, ESMO, ASCO, ASH, ASTRO, ESTRO, IDSA or a landmark trial, opened that run;
  every number digit for digit. Never a claim the source does not carry.
- If the content needs more than one page, let it flow and print "Page N of M" — or cut rows
  that do not decide the choice. Never shrink body text below 11.0 pt or the footer below
  10.5/10.0 pt.

## What stays true on every card

Every number on the card is in the source text, read that run and logged in the claims table;
arm and group labels use the source's terminology; the two sides of a guideline (what it
recommends and what the evidence does not prove) are both present; the citation is complete
enough for a colleague to open the paper (authors, title, journal, year, volume, pages, DOI,
PMID); the disclaimer is printed and states that the card is **AI-generated, not medical
advice**; the date verified is printed; no patient identifiers. The verification gate in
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

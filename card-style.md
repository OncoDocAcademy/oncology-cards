# OncoDocAcademy card style

Version 1, added 2026-12-18 to unblock Muse cards. The previously referenced
`reference/2026-12-16-card-style.jpg` was not present in this repository or in
the other OncoDocAcademy repository checked that day, so this file defines the
house look going forward until the owner replaces it with the original style
guide. See `reference/README.md`.

## Canvas

- 1080 x 1350 px PNG (4:5), sRGB.
- Safe margin: 72 px on the left and right, 64 px at the top, 56 px at the
  bottom. No text or essential graphic inside the safe margin.
- Background: warm off-white `#FAF7F2`.
- Ink: near-black navy `#14213D`.
- Primary accent: teal `#0E7C7B`.
- Secondary accent: amber `#E9A23B`, used sparingly for one highlight or rule.
- Muted text: `#5A6577`.
- Panel fill: white `#FFFFFF` with a 2 px `#E3DED4` border and 28 px radius.

## Typography

- Sans-serif throughout (Noto Sans, DejaVu Sans, or a metric-compatible
  equivalent available to the renderer).
- Eyebrow / kicker: 30-34 px, bold, letter-spaced, uppercase, teal.
- Title: 64-76 px, bold, line height 1.08, at most three lines. State the
  clinical question or the single main finding; do not use a vague headline.
- Body: 38-44 px, regular, line height 1.25. Minimum rendered size 32 px.
- Numbers that carry the result: 54-72 px bold, in ink or teal, with the unit
  and comparator immediately beside them.
- Source footer: 28-32 px muted text, at most two lines.

## Layout, top to bottom

1. Eyebrow: `ONCODOC ACADEMY` plus the topic area, for example
   `ONCODOC ACADEMY - BREAST CANCER`.
2. Title: one clear clinical question or finding.
3. One short context line: population, setting, or study design, labelled
   honestly (for example abstract-only, non-clinical study, or expert
   consensus where that is what the source is).
4. Two to four takeaway panels or rows. Each takeaway is one claim. Put the
   effect size, interval, and comparator together; never show a percentage
   without its denominator or time point when the source gives one.
5. A bottom takeaway strip in teal with white text: what this means in
   practice, at the authors' own strength of language.
6. Source footer: authors, journal, year, and DOI and/or PMID in full.

## Content rules

- Every number, claim, and interval comes from the source opened for that
  card, digit for digit. Do not round a result into a stronger claim.
- Label abstract-only, non-clinical-study, and expert-consensus items as what
  they are, on the card and in the caption.
- No patient data, ever. No stock imagery of identifiable patients.
- Diagrams must be original and must not imply a mechanism or magnitude the
  source does not support. Prefer simple bars, timelines, and icons over
  decorative imagery.
- Colour is never the only encoding: pair it with a label, shape, or position.
- Check contrast at phone size, held in one hand, before committing.

## Queue entry

Append to `posts.json` only, never edit or reorder an existing entry:

```json
{
  "id": "YYYY-MM-DD-topic-slug",
  "caption": "Takeaways, full source with DOI/PMID, no hashtags.",
  "image": "cards/YYYY-MM-DD-topic-slug.png",
  "posted": false,
  "source": "muse"
}
```

`image` (a PNG committed in this repository) is supported by
`.github/scripts/post_next.py` and by `validate_queues.py`. A Google Drive
direct-download `image_url` may be used instead when the PNG cannot be
committed to the repository; use exactly one of `image` and `image_url`.
Caption maximum 1024 characters. Any DOI or PMID in the caption must resolve,
because the posting worker verifies references before posting.

# Notes: abel-facsimile

Entry *Fac-similé d'une lettre d'Abel*, printed page 391, PDF 403 (one page). The previous entry
(fredholm-1903) ends on PDF 402 with "C. Q. F. D.", so the page belongs entirely to this entry.
There is no next entry.

## What was done

- Pass 1: read the OCR (`./scan pagetext 402 403`) and the page image; manifest in `manifest.md`.
  The OCR wrongly labels the text "set sideways on the page". It is ordinary upright text.
- Pass 2: transcribed the heading and four paragraphs of prose from the OCR, checked word
  by word against three 300-dpi zooms (`zoom/p1.png`, `p2.png`, `p3.png`) and the page
  image. Corrected OCR errors include "iei" for "ici", "Nofes" for "Notes", "URELLE" for
  "CRELLE", "Aner"/"Amez" for "ABEL", "Maxzoxr" for "MANZONI", "Syzow" for "SYLOW",
  "HoLuB0E" for "HOLMBOE", "$ 1" for "§ 1", and "t. 4"/"t. 1" read with old-style numerals.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Contents of the page

- Title; no byline (unsigned editorial note, `job.yml` lists no authors; a comment says so).
- 4 paragraphs, 0 displays, 0 footnotes, 0 numbered items, 0 figures. The page ends with a short
  ornamental rule, which is not transcribed.

## Not settled / for the reviewer

- **The facsimile plate is missing from the scan** (PDF 404-406 are blank leaves; see the survey's
  `scan_problems`). Nothing could be cropped. A comment at the end of the appendix marks the place.
  If a scan of the plate turns up, it should be added as a figure there.

## What looks wrong in the original

Nothing. Everything that looked wrong was an OCR error, corrected from the image.

## Judgments to check

- PDF 403: memoir titles printed in italic (*Notes sur quelques formules elliptiques*,
  *Recherches sur les fonctions elliptiques*, *Théorèmes sur les fonctions elliptiques*, and the
  short form *Notes*) are `<articletitle>`, since they are titles of journal memoirs. PreTeXt sets
  articletitle in quotation marks, not italic. If the reviewers prefer to keep italic, `<pubtitle>` would do that.
- PDF 403: page ranges printed with a long dash ("85—93", "299—308", "466—477") are `<ndash/>`
  (the standard sign for a range).
- PDF 403: small-capital names are in ordinary case. `<sc>` is not allowed inside `<p>` in this
  PreTeXt schema (validation refused it), so the survey's other option was used.
- PDF 403: "au tome 26 de ce journal" refers to Acta mathematica vol. 26, which is outside this
  book. It is kept as text with an `XREF` comment saying so.
- PDF 403: "mémoire: Notes" is printed with no visible space before the colon, and none was added.
- Straight apostrophes are used throughout, matching the title in the placeholder and the survey.

## Renumbered divisions

None.

## Conventions to add

- Small-capital proper names (ABEL, CRELLE, ...) are written in ordinary case, because `<sc>` is not
  valid inside `<p>` in the PreTeXt schema used here.
- Page ranges printed with a long dash are set with `<ndash/>`.
- Titles of memoirs (journal articles) cited in prose are `<articletitle>`; titles of books and
  journals are `<pubtitle>`.

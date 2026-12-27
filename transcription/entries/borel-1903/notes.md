# Notes: borel-1903

Émile Borel, « Sur les périodes des intégrales abéliennes et sur un nouveau problème très
général », printed pp. 313–316, PDF 325–328. The whole entry is transcribed, from its heading
to « Paris, janvier 1902. » The next entry (Bendixson) begins on PDF 329.

## What was done

- Pass 1: read the four pages and the OCR text; wrote `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms at 300 dpi. Mathematics
  and every doubtful mark read at 600 to 1200 dpi. Six numbered articles 1.–6. are untitled
  `section`s (`borel-1903-art-1` … `-art-6`), each with an `Original` comment. There are
  page comments for pp. 313–316.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- Displays: PDF 326 has 3 in the text (elliptic integral, (1), A = …) and 1 in footnote 1.
  PDF 327 has 3 ((2), (3), |…| ≧ ψ(N)). The file has 6 `md` and the footnote formula (see below).
- Numbered equations: (1), (2), (3), `number="yes"`, ids `borel-1903-eq-1..3`.
- Footnotes: 4 (PDF 325: 1; PDF 326: 2; PDF 328: 1).
- No figures, tables, theorem-like blocks or bibliography.

## Not settled / for the reviewer

- **PDF 326, footnote 1, π = 2∫ dx/√(1−x²):** even at 1200 dpi, nothing is printed below the
  integral sign. The upper limit 1 is printed, and the second integral of the same line has
  its lower limit 1 clearly. I supplied 0, which the mathematics forces, and kept an
  `UNREADABLE` comment. It may be a printer's omission rather than wear. A reviewer should
  decide whether to keep the 0.
- **PDF 326, footnote 1, 1 = ∫₁^e dx/x:** the upper limit is a worn fragment. I supplied e
  (the footnote defines e) and left a comment.
- **PDF 326, footnote 1:** the original sets this formula as a display, but PreTeXt allows no
  `md` inside `fn` (validation refused it). It is an inline `<m>\displaystyle …</m>`, with a
  comment. This breaks the "display is md" rule only because the schema forces it.

## Faint or worn marks (kept at their sensible reading, with comments)

- PDF 326, line 1: the comma in « eux aussi, connus » is faint and set low. Kept.
- PDF 326: in « ω₁, ω₂, …, ω_q, il y » the subscript of the last ω is worn to one stroke. Read q.
- PDF 326: the elliptic integral's sign has dots at both ends. These are the ball terminals
  of the old integral glyph, not limits (the same dots show on the footnote integrals, beside
  their real limits). Written as `\int` without limits.
- PDF 328: a stray speck before « de cette équation » is not transcribed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 327: « les nombres ω₁, ω₂, …; ω_q » has a semicolon after the dots, in the italic statement.
- PDF 327: « il n'y a doute que si l'on trouve » has no « de ».
- PDF 328: « au cas on l'on adjoint » has « on » for « où ».
- PDF 327: the italic « reconnaitre » has no circumflex. The roman « reconnaître » three
  lines above has one. Kept both as printed.

## Judgments

- Glyphs: φ is the curly one (`\varphi`), and ψ is the stemmed one (`\psi`), following the
  conventions (PDF 327). The relation in the last display of no 4 has two bars under it
  (1200 dpi), so it is `\geqq`. The relation in (2) is a plain `<`.
- Italic passages (PDF 327, 328) are `<em>`, with the mathematics inside them. The reference
  « (1) » inside the italic statement on PDF 327 is an `xref`.
- Small capitals (Painlevé, Jordan) are set in ordinary case. *Leçons de Stockholm*,
  *Cours d'Analyse* and *Comptes rendus* are `<pubtitle>`, though the last two are printed
  in roman.
- Spellings of the time are kept: « c'est à dire », « au dessus », « peut être »,
  « en lui même », « Emile » (no accent in the byline).
- « 2^me édition » (PDF 326, footnote 2) is written `<m>2^{\text{me}}</m>`, as Painlevé
  writes `(n + 1)^{\text{e}}`.
- The closing « Paris, janvier 1902. » is a plain paragraph at the end of article 6.

## Renumbered divisions

None. The articles 1–6 are untitled sections, and their numbers match the printed ones.

## Conventions to add

- A formula printed as a display inside a footnote is written as an inline
  `<m>\displaystyle …</m>` with a comment, because `fn` holds no `md`.
- Ordinals printed with superscript letters in the prose (« 2^me ») are written
  `<m>2^{\text{me}}</m>`.
- The old integral sign has ball terminals that look like dot limits at both ends. They are
  not limits.
- ≧ (two bars) is `\geqq` (this follows what Painlevé's entry already does).

# Notes: kapteyn-1903

W. Kapteyn, *Sur l'intégration des différentielles binômes*, printed pages 329-338, PDF 341-350
(page 338, PDF 350, is blank).

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`. The OCR's
  reading of PDF 343, 345, 346 and 348 is partly scrambled (flagged "set sideways"), so the prose
  of those pages was read from the page images and zooms.
- Pass 2: `source/entries/kapteyn-1903.ptx`. The opening paragraph is an `introduction`; articles
  1-4 are `section`s with empty titles (`kapteyn-1903-art-1` … `-art-4`), as in other entries of this
  book. All mathematics was read from zooms (300-1100 dpi).
- Equations: (1)-(11) `number="yes"` (the article's run); (3'), (I), (II) hand-tagged with
  `\tag{3'}`, `\tag{I}`, `\tag{II}`. References to them are `xref`s.
- Displays per page counted against the file: 341: 3, 342: 6, 343: 5, 344: 7, 345: 7, 346: 4,
  347: 8, 348: 6, 349: 2. They agree.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added; no figures.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 342, display after "se réduira à": the numerator of the first sum is printed with the shape of
  italic *a* (*a_i*), the same glyph as in its denominator, where α_i is expected (α_1, …, α_l
  are printed clearly in the line above). Kept as `a_i`. **Reviewer: please check** (PDF 342,
  about 400,650 px); the print is faint.
- PDF 342: the second line of the product display has no *B* before Π (`= \prod_{1}^{i=l} …`).
- PDF 344: `\lg(\beta + \gamma x + \ldots + \gamma x^n)`: γx^n for λx^n.
- PDF 344, last display: the factor (β + γx + … + λx^n) has no exponent (A_1 − p − 1 = 0 was just
  set, so the factor would be expected to disappear).
- PDF 345, (I); PDF 346, (8): the term (1 + m)/(x − a) has the glyph of italic *a*, while the line
  below prints (x − α) with a clearly different α. Kept `a`.
- PDF 346, (9): the left member (x − a)^m has italic *a* (in (II) it is (x − α)^m). Kept `a`.
- PDF 346, (10): (x − a)^{1+m} with italic *a*. Kept `a`.
- PDF 345: "A_{n+2} − 1 = .. = A_{l−1} = 0": the last member has l−1 as its subscript.
- PDF 347, (11): γx^n for λx^n inside the first parenthesis.
- PDF 347, art. 3, case 1°, second line: denominator m + 1 + (x − 1)n (x, not r).
- PDF 349, third equation of the system: (x/2 − 2), where the pattern has r/2.
- Prose, kept as printed: "eliminons" (PDF 342, no accent), "Evidemment" (PDF 341), "poles"
  (PDF 344, without circumflex; "pôle(s)" elsewhere), "différentions" (PDF 342), "Norwégien" (PDF 341).

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 342, (3'): fraction bars invisible and the equals sign shows one bar; read
  1/f(x) = (1/q) d/dx lg[f(x)^q F(x)].
- PDF 342, product display: lower limit shows only "1", exponent of (x − a_i) faint; read α_i.
- PDF 342, sum display: the subscript of the last denominator does not show; read a_i.
- PDF 345, "A_{n+1} ? 1 ? m.": the signs are nearly gone. A short high bar (taken for the upper
  bar of =) shows between 1 and m; read A_{n+1} − 1 = m. The other reading, A_{n+1} = 1 + m, is the
  same mathematics (cf. (1 + m) in (I) and (8)), so the meaning does not depend on it.
- PDF 345, last display: the subscript of the last A is a single low mark; read A_i (as in the same
  polynomial on PDF 346). It might be a comma with the subscript lost.
- PDF 348, 3°: the denominator of p = −(2k + 1)/2 is broken (top of a 2 only); read 2. The range
  (k_1 = 1, 2, .., 2k) is worn but legible.

## Judgments for a reviewer

- δ in "γ + 2δx + … + nλx^{n−1}" (PDF 344-346): the glyph has the curled top the conventions
  describe for δ/∂; it is δ by context (the derivative of β + γx + δx² + … + λx^n). Written `\delta`.
  The conventions ask that each occurrence be flagged: PDF 344 (three displays), 345 ((I), (II)),
  346 ((8), (9)).
- α vs *a*: settled by shape against the line "B, a_1, …, a_l … α_1, …, α_l" on PDF 342, where both
  are printed side by side. The cases where the shape gave *a* against expectation are listed above.
- The two-dot ellipsis ".." of the original is written `\ldots`; the dotted rows of the linear
  systems are `\cdots…`.
- The dot after (1 + p) in the last display of PDF 344 is set on the baseline; written `\cdot`.
- The centred dots between fractions in art. 3 (PDF 347) are written `\cdot`, one each, as printed.
- The labels "(r = 0, 1, 2, ..)" etc. at the right of conditions are kept inside the display after
  `\qquad`.
- The not-equal sign (= crossed by a vertical stroke, PDF 345) is written `\neq` (scans.md).
- "2<sup>e</sup> série" (PDF 349) is written "2e série" (no superscript in PreTeXt text).
- The items 1°-4° of art. 2 and the cases 1°, 2°, 3° are kept as paragraphs beginning
  `1<degree/>`, as printed, not as a list.
- The continuation lines of multi-line displays are aligned only roughly (`\qquad`); the large
  brackets that span lines are `\biggl[` … `\biggr]`.
- The closing reference to the author's memoir (Comptes Rendus, Amsterdam, 2e série, t. 17, p. 92)
  is outside the book: `pubtitle` plus an XREF comment.

## Renumbered divisions

None. (Articles 1-4 are sections numbered 1-4.)

## Conventions to add

- Two-dot ellipsis ".." in formulas → `\ldots`.
- The old not-equal sign → `\neq` (already in scans.md).

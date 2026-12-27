# Notes: weber-1903

Heinrich Weber, *Über Abel's Summation endlicher Differenzenreihen*, pp. 225–233 (PDF 237–245);
p. 234 (PDF 246) is blank. Written in `source/entries/weber-1903.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms (the OCR of these pages is poor:
  small capitals and italics are mangled throughout); all mathematics read from zooms at 300 dpi,
  and at 600 dpi wherever the print is faint. The print on PDF 238–242 is very pale in places, and
  several displays survive only in fragments (see below).
- Pass 3: `./scan validate`: clean; every reference has its target.
- Displays per page, file against scan: 237: 1, 238: 2, 239: 4, 240: 7, 241: 2, 242: 5, 243: 6,
  244: 7, 245: 5 (the S_m(0) = 0 line and (15) are one display of two lines, as set).
- No macros added. No figures. No footnotes.

## Structure

- Opening paragraph (before "I.") → `introduction`.
- Sections I, II, III → `section` with empty `title` (as `baker-1903` does), ids
  `weber-1903-part-1/2/3`.
- The italic statement of the problem on PDF 237 (no heading) → `problem` with its text in `em`
  (as painleve-1903 does), containing display (1).
- The closing "Strassburg, Weihnachten 1901." is a plain final paragraph.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | 1 | weber-1903-part-1 |
| II. | 2 | weber-1903-part-2 |
| III. | 3 | weber-1903-part-3 |

No text in the article (or, as far as I know, the book) refers to them.

## Equation numbering

(1)–(18), `number="yes"`. On PDF 239 the label **(4) is printed twice**: once for
f(x) = ∫_{−i∞}^{+i∞} … (`weber-1903-eq-4`, numbered 4), and again for the braced pair
f(x), f(x+1) after the substitution (`weber-1903-eq-4-pair`, hand-tagged `\tag{4}`), so the run
continues with (5) as printed. The text's "aus (4)" on PDF 240 is linked to the pair, since (5) is
the sum of its two lines. (14) is two lines with its label on the first; (15) is the second line of
a two-line display.

## Unreadable or faint, supplied (each with an `UNREADABLE` comment)

- PDF 238, (3): the equals sign and the exponent of e (only "2" shows). Supplied 2πi(x − z), as in
  (4) on PDF 239 and in the decomposition on PDF 241; it also gives the residue φ(x) the text states.
- PDF 239, second substitution "x − z = it": barely visible; read so, as the second line of the
  pair requires.
- PDF 239, first line of the (4) pair: almost entirely gone. Supplied
  f(x) = i ∫_{−∞}^{+∞} e^{−πt} φ(x + it) dt / (e^{−πt} − e^{πt}), from the substitution, from the
  second line, and from (5). The fragments that remain agree.
- PDF 240, φ(x) = e^{…}: only the denominator n of the exponent shows; supplied −πix²/n from the
  following display.
- PDF 241, (8): the left side is almost gone; supplied as the left side of (7).
- PDF 241, the inline Gauss sum: only "2hπi" over "n" and e show; the sign of summation and s² are
  supplied (the text names s as the variable that runs through a complete system of residues).
  **Reviewer: check this inline formula especially**, since a reconstruction is less certain here than
  in the displays.
- PDF 242, first display: the limits of the third integral (c, +i∞) are supplied; the lower limit
  does not show at all.
- PDF 244, (15): the exponent of (−1) shows only "m" and "1"; supplied (m − 1)/2, which (14) gives
  at x = 0.
- Faint integral limits, read without doubt from the context and left with a plain comment:
  lower limit −∞ in (6), the display after it, the integral = (1+i)/√2 (PDF 240); upper limit ∞ in
  (9) third integral, (11), (12), the sin vt integral (PDF 242–243), (14) and the first f(x) display
  (PDF 244–245).

## Looks wrong in the original (kept as printed)

- PDF 241: in the decomposition of (3), the third integrand is printed φ(x)dz, not φ(z)dz
  (confirmed at 600 dpi; the same integral on PDF 242 has φ(z)dz).
- PDF 245: the second line of the first f(x) display begins "i Σ …" with no sign before it
  (blank at 600 dpi); a + is expected from (11).
- PDF 243: no full stop after "durchläuft" before "Wenn man also noch" (checked at 400 dpi; it may
  be worn away).
- Sums on PDF 244 (14, second line) and PDF 245 (first f(x) display) have n printed above Σ, as if
  an upper limit; kept as `\sum^{n}`.
- Spellings and grammar as printed: "weisst" (PDF 237), "im Falle eines ungerades m" (PDF 244),
  "ein additive Constante" (PDF 245), "Bd" without full stop (PDF 237, 241) but "Bd." (PDF 245).

## Faint marks read at their sensible reading (no question for a person)

- PDF 244: "für m = 4": the equals sign shows only one bar (worn); read =.
- PDF 244: "für x = 1." is faint; read so.

## Judgments for the reviewer

- PDF 243: the letter in φ(x) = e^{vx}, e^{nv}, e^v is read **v** (not r), matching "sin vt" and
  "1/(2v)" on the same lines, where the v is clear. The superscripts themselves are too small to
  tell r from v.
- PDF 237: Abel's title *L'intégrale finie Σⁿφ(x) exprimée par une intégrale définie simple* is an
  `articletitle` (a memoir inside his works), with the formula as `m` inside it; "N°" as
  `N<degree/>`, as bendixson-1903 does.
- "(m + 1)^{ten} Grades" (PDF 244): the superscript "ten" is set in math, `(m + 1)^{\text{ten}}`,
  since PreTeXt has no superscript in text.
- Π(n) is Gauss's factorial notation, `\Pi`; the capital printed like "I'" in log Γ(x) is Γ.
- The braced pair (4) is set as `\left|\begin{aligned}…\end{aligned}\right.` in one `mrow`, to keep
  the rule at its left and the single label.
- References to other works (Abel's Werke, Dirichlet's Werke, Dirichlet–Dedekind, Crelle's
  Journal 105 and 115) are outside this book, marked with XREF comments.

## Conventions to add

- A label printed twice for different displays in one article: the first keeps `number="yes"`, the
  repeat is hand-tagged with the same label, and each reference goes to the display it means.
- An ordinal superscript in text ("(m + 1)^{ten}"): set in math with `^{\text{…}}`.

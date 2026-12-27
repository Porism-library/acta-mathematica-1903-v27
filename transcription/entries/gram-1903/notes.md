# Notes: gram-1903

J.-P. Gram, « Note sur les zéros de la fonction ζ(s) de Riemann », printed pages 289–304,
PDF 301–316. File: `source/entries/gram-1903.ptx`.

## What was done

- Pass 1: read every page image with its OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images and zooms;
  every display read from 300–1200 dpi zooms (`zoom/`). Names printed in small capitals
  (Abel, Bernoulli, Riemann, Hermite, Euler, Maclaurin, Nielsen, Mangoldt) are in ordinary
  case. The article starts at its heading on PDF 301 and ends on PDF 316 with « … de α₁₅. »;
  no place or date is printed. Lindelöf's article starts on PDF 317.
- Pass 3: `./scan validate` is clean, and every reference has its target. Display count per
  page checked against the scan (manifest § 3). No HTML or PDF build (left to the worker).
- No macros added to `main.ptx`. No figures. `shorttitle` added (Unicode ζ), because the
  title holds `<m>`, as validation asked.

## Structure

- No divisions: the chapter is paragraphs only. A short centred rule on PDF 304 separates
  Gram's introduction for the Abel volume (PDF 301–304) from the memoir that follows. It is
  marked with a comment only.
- Equations: (I), (I'), (II) (introduction) are hand-tagged `\tag{I}`, `\tag{I'}`,
  `\tag{II}`; (1)–(14) are the article's own run, in order, with `number="yes"`. References
  to (I), (II) are `xref text="custom"`; references to (2), (7), (11) are plain `xref`s.
- The italic statement after « le théorème suivant » (PDF 315) is a `theorem` with no title.
  PreTeXt adds a heading and a number that the page does not print.
- The three small tables of numbers (α₁–α₁₀ PDF 309, φ(t) PDF 313, γ₁–γ₄ PDF 314) and the
  series for log ξ(t) (PDF 305) are aligned `md` displays. The series is printed staggered so
  that decimal groups of the same place stand one under another. That alignment is lost: the
  lines are aligned at their left.

## Worn signs supplied (these change the mathematics: reviewer please check)

The hairlines on these pages are often worn away: fraction bars, minus signs, equals signs.
- **PDF 307, formula (2), first line**: the exponent of the second n shows 1 over 2, with no
  fraction bar and no minus sign visible. **Supplied −½** (n^{−½}): the 1/2 and (1+2ti)/4n in
  the bracket come from n^{−s} with s = ½ + ti, and the first n^{−½} in the same line prints
  its minus. If the reviewer reads the page differently, the exponent is +½.
- **PDF 316**: in Σ₁ⁿ n^{−½} cos(t log n), the exponent again shows 1 over 2 with no bar and
  no minus. **Supplied −½**, as above.
- **PDF 306, formula (1), second line**: no sign is visible before s(s+1)(s+2)/(1·2·3·4) B₃
  n^{−s−3}. Its fraction bar is also gone. **Supplied −** (the series alternates).
- **PDF 305, second line of the series**: the group after 231' is very faint. It shows 0, an
  old-style 4 with its descender, then two round glyphs. **Read 0499.** On PDF 308 and 309
  the descenders of old-style 9s and the ascender of 6 wear away in the same way, and the
  known sum Σα⁻² begins 0.0231 0499 3115 4189 7078 89…, which agrees with every other group
  on the line. On the page alone the reading is 0400 or 0499.
- **PDF 308, k₁ and k₂**: the equals signs and fraction bars are invisible. 0.2?4 and 1??
  show only bowls. Read 0.264 and 199 (33/125 = 0.264; 199/786 = 0.253).
- **PDF 309, α₃, α₉, α₁₀**: faint. Read 25.010856, 48.005150, 49.773832 (equals signs
  supplied).
- **PDF 311, last line**: a faint mark below the right end of the bracket after « Lim » may
  be a subscript (perhaps ω = ∞). It is not transcribed and is marked `UNREADABLE`.

## Worn marks kept at their sensible reading (noted, no question)

- PDF 301 (I), 302, 303, 306, 309: faint upper limits of integrals and sums are read as ∞.
  On PDF 303 the upper limit of ∫ x^{−s} dx is worn into a shape like an italic x; read ∞,
  since the sum runs from x = n to x = ∞.
- PDF 302, ∫₀¹ (…) x^{s−1} d?: the differential is worn. At 1200 dpi its strokes cross with
  no closed bowl: dx, not dα.
- PDF 310, the functional equation and (4): parentheses of ζ(1−s) and the denominator ζ(s)
  are faint.
- PDF 311, ½ log(cos/cos) = i(arctg e^{−πt} − π/4): the exponent of e is faint; read −πt as
  in (6).
- PDF 312: « d'ordres inférieures à 1/t »: denominator t worn; read as on PDF 313.
- PDF 314, γ table: the third ditto mark is worn to two dots; read ».
- Stray specks not transcribed: after the first Γ formula (PDF 303), « pouvant. être »
  (PDF 304), « peu·incertain » (PDF 309), dots in the φ table (PDF 313).

## Looks wrong in the original (kept as printed)

- PDF 302, (I'): the differential is **dt** while the variable is x (zoomed at 1200 dpi).
- PDF 302, Hermite's formula: « … (lx)² + …) dx » after a first dx in the numerator. The
  coefficient is s²/2.
- PDF 303, (II): ∫ φ(x) with no dx.
- PDF 307, (2): (n + 2nti)/T where n^{−s}·n/(1−s) would give (n + 2nti)/(2T). Kept.
- PDF 312, summation formula: « − ½(f(ω) − f(0)) » (the sign as printed).
- PDF 312, v = …: the first term in the B₃ parenthesis has numerator t (no power), as printed.
- PDF 309, third line of sums: α^{−16} without the subscript ν, in both sums.
- PDF 309, first sum: « 158^{IV}7693^{V}0, » with the comma set low.
- PDF 314, γ₁ and γ₂ both « n = −1 ». This is correct: (10) gives n ≈ −1 for both.
- PDF 315: « S'(γ_{ν+1}) aura elle-même le même signe que S'(γ) »: the last γ has no
  subscript.
- Spellings as printed: « sût », « précisement », « L'integrale » (no accent, PDF 302),
  « Evidemment » (PDF 303), « déstiné », « intricats », « présenté a l'Académie » (PDF 304),
  « fournis » (PDF 310, twice), « fonctionelle », « rappellant », « tandisque »,
  « parcequ'il », « d'ordres inférieures », « ou ε < … » (no accent, PDF 314),
  « qu'il y à des valeurs » (PDF 315), « de Euler », « de Abel », « la reste ».
- PDF 305: the series is printed log_e ξ(t) = **+**0.6989… + 231'… t² + …, all signs +.
  Kept as printed; this is a matter of Gram's sign convention for ξ, not a reading question.

## Judgments

- **ν vs v**: the summation index (A_ν, Σ over ν, γ_ν, f(ν)dν) is read as Greek ν (pointed
  base, hooked left serif). Gram's quantity « v » (« = iv », (6), « La quantité désignée par
  v », v = … on PDF 311–312) is read as italic v (rounded base, curl at the top right). Both
  are on PDF 311–312, where the reviewer can compare them.
- ≷ on PDF 315 (« S ≷ 0 », « C ≷ 0 »): > above <, `\gtrless`.
- « 1 . 2 », « 3 . 4 . n² » and the like are written `\cdot`. « k . 10⁻⁴ » is `k \cdot 10^{-4}`.
  In the series of PDF 305 the dot before tⁿ is kept as a period (`\;.\, t^{4}`).
- Decimal points, printed sometimes on the line and sometimes raised, are all ".".
- The decimal-place marks ' '' ''' IV V VI VII are kept: primes as `'`, Roman marks as
  `^{\mathrm{IV}}` etc.
- Lim with a limit under it: `\mathop{\mathrm{Lim}}\limits_{n = \infty}`. arctg and tg are
  `\operatorname{arctg}`, `\operatorname{tg}`. Real part R(s) as printed (italic R).
- Footnote PDF 304: the italic title of Gram's 1895 note is `<em>`, the journal name is
  `<pubtitle>`. « Comptes rendus » (PDF 302) and « Acta Mathematica » (PDF 303) are
  `<pubtitle>`. « les Oeuvres d'Abel » and « Bulletin de cette Académie » are left plain:
  roman in print, and one is a generic reference.
- No `<q>`: the article has no quotation marks.

## Renumbered divisions

None.

## References to other entries

None.

## Conventions to add

- Multiplication point between factors (« 1 . 2 . 3 . 4 », « 3 . 4 . n² »): `\cdot`.
- Greek ν vs italic v: ν has a pointed base and a hooked left serif; v has a rounded base and
  a curl at the top right (PDF 311–312, where Gram uses both).
- arctg, tg as `\operatorname{arctg}`, `\operatorname{tg}`. « Lim » with limit as
  `\mathop{\mathrm{Lim}}\limits_{…}`.
- Ditto mark » in a column of formulas: `\text{»}`.
- Old-style digits on worn pages: the ascenders of 6 and 8 and the descenders of 3, 4, 5, 7
  and 9 wear away first, and a faint 6 or 9 can look like 0.

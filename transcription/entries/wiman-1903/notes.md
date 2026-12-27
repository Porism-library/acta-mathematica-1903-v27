# Notes: wiman-1903 (Wiman, Über die metacyklischen Gleichungen von Primzahlgrad)

Printed pages 163-176, PDF 175-188. p. 176 (PDF 188) is blank (comment at the end of the file).

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 175 188`); manifest in `manifest.md`.
- Pass 2: prose from the OCR, corrected sentence by sentence against the page images (the OCR of this article is poor: "Jcbhaft", "Ager" for Abel, "Weger" for Weber, etc.); every formula read from zooms (300-600 dpi), `./scan lines` used for coordinates.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Structure: five `section`s (§ 1-§ 5, titles as printed, numbers kept: no renumbering). 7 footnotes, `fn` at the printed marks. No theorems, figures or bibliography.
- Equations: (1)-(18) `number="yes"` in order; (S), (T), (3') hand tags. (8) is a system of four lines with one label: a single `md number="yes"` holding an `aligned`. Unnumbered displays kept as `md`. Display count per page checked: 177: 1, 178: 5, 179: 2, 180: 5, 181: 6, 182: 8, 183: 7, 184: 7, 185: 1, 187: 2.
- Italic statements in the running text (PDF 179, 180, 183, 185, 187) are `em`; they are parts of sentences ("den Satz aussprechen, dass ..."), not set-off theorems.
- Small-capital names set in ordinary case (comment at the top); "Oeuvres", "Berl. Ber.", "Marb. Ber.", "Algebra", "oeuvr." as `pubtitle`.

## Unreadable / supplied (reviewer please check)

- PDF 180, the three displays after "Wäre nun für ein besonderes i": printed so faintly that only parentheses, commas and some exponents show. Supplied as the argument forces: `(ε^i,x)^p = (ε,x)^p`, `(ε^i,x) = ε^a(ε,x)`, `(ε,x)^{i-1} r_i = ε^a`. The letter `a` is taken from the clearly printed `ε^{ka}` on PDF 181 (italic a, open, with upright stem). UNREADABLE comment in the file.
- PDF 181, display after "Aus der Relation": nearly lost; supplied `(ε,x)^{k(i-1)} r_i^k = ε^{ka}` (visible: "(ε, x", "1)", "r_i", "= ε"). UNREADABLE comment.
- PDF 184, display after "Nach (8) hat man ja": left part faint; supplied `(ε^{g^{νe_2}},x)(ε,x)^{-g^{νe_2}} = k_{ν-1} k_{ν-2}^{g^{e_2}} … k_0^{g^{(ν-1)e_2}}` (the product of the lines of (8)). UNREADABLE comment.
- PDF 185, (16): the subscript of τ is faint; read `ν+i` (the text of PDF 184 speaks of "die Indices ν + i").
- PDF 180, (4): numerator faint; read `(ε^i, x)`.

## Looks wrong in the original (kept as printed)

- "das" for "dass": PDF 176 ("beruhen nun darauf, das die einzelnen Radikale"), PDF 180 ("erreichen, das ρ_1 = ..."). Zoomed: the page prints "das".
- PDF 187: "eine Gleichung von Grade" (not "vom"), as printed.
- PDF 185: Weber's quantities printed "k_0, k_1, …, k_{p-1}" for p − 1 quantities; zoomed, the subscript reads p−1. Kept.

## Judgments

- PDF 182 (`g^{p-1} − 1 ≡ −p`) and PDF 183 (`k_0^{q_{p-1-e_2}}`): the p of the exponent/subscript prints like an r (descender lost). Read p (broken type); comment in the file.
- PDF 178 (2): the subscript of x is κ (narrower, no curls), distinct from x in `(ε^i, x)`; written `\kappa`.
- PDF 182 and 183: the last factor's subscript is printed with the fraction (p−1)/e_2 in subscript position and "− 1" beside it (full size in the running text of PDF 182); read as the subscript `\frac{p-1}{e_2}-1` throughout (comment).
- PDF 184 (11) and (14): the denominator of the range "(p−1)/e_?" has a subscript that could be 2 or 3 at this resolution; read e_2 (it matches the other occurrences).
- PDF 187: denominator of "(p−1)/e_2" in "Gleichung von Grade" is faint; read e_2.
- PDF 185: the exponent of the first factor e^{2kπi/p}: the i is crowded against π; read 2kπi as in the second factor on the next line.
- δ (curled top, like ∂): PDF 178 footnote (`vom Grade δ`, twice more in that footnote) and PDF 186 (`δ < e_1`, `g^δ` twice). Read δ by context (a degree, an integer exponent); conventions say each occurrence of this glyph is to be flagged: flagged here.
- PDF 175, § 1 heading "Abel, Kronecker": the mark after Abel is small; read as a comma (OCR has a period).
- PDF 180: "Unter." at the line end (item "Unterkörper"): the hyphen prints like a period; read as the hyphen of "Unterkörper" (comment).
- PDF 175 footnote 1: »Thème favori« set as `<q>` (conventions).
- (S)/(T) on PDF 177: one display of two lines, each with its hand tag; "(i = 0, 1, …, p−1)" set on the T line, as printed.

## Renumbered divisions

None.

## Conventions to add

- ε (the Greek epsilon of the Lagrange resolvents, PDF 177 ff.) is written `\varepsilon`.
- ≢ (≡ with a vertical stroke, PDF 179, 181) is `\not\equiv`.
- ≦ (PDF 184) is `\leqq`, as stackel-1903 already does.
- A label covering a system of several lines (Wiman (8), PDF 182) is one `md number="yes"` containing `aligned`.
- Superscript "ten" in p^{ten} (ordinal) written `p^{\text{ten}}`.

# Notes: burnside-1903

W. Burnside, "On soluble irreducible groups of linear substitutions in a prime number of
variables", pp. 217–224 (PDF 229–236). It is transcribed whole, from the title at the head
of p. 217 to the end of § 5 at the foot of p. 224. Weber's article begins on p. 225.

## What was done

- Pass 1: read each page image beside the OCR (`./scan pagetext 229 236`) and wrote
  manifest.md.
- Pass 2: took the prose from the OCR and corrected it against 300-dpi zooms of every
  paragraph. The OCR of this article is poor: small capitals, italic letters and all the
  mathematics. Read every display at 600 to 1200 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Structure: the two opening paragraphs are the chapter's `introduction`. Articles 1–5 are
  sections `burnside-1903-art-1` … `-art-5`. Sections 1–4 have empty titles. Section 5 is
  titled "(Summary)", the run-in italic heading as printed. PreTeXt numbers the sections
  1–5, as printed, so nothing is renumbered.
- Byline: `<author>W. Burnside</author>`. "of Greenwich, England." is kept in a comment.
  The footer of p. 217 ("Acta mathematica. 27. Imprimé le 8 janvier 1903.", signature
  "28") is left out and noted in a comment.
- Four footnotes, with titles in `pubtitle`: *Berliner Sitzungsberichte* (twice), *Theory
  of Groups of finite order*, *Math. Ann.*
- "§ 2" on p. 222 is an `xref` with custom text to `burnside-1903-art-2`.
- Displays: 22, as printed: p. 218 4, p. 219 1, p. 220 5, p. 221 5, p. 222 2, p. 223 5;
  none on pp. 217 and 224. None is numbered.

## Faint displays: what was supplied (reviewer please check)

Many displays on pp. 218, 220, 221 and 222 are printed so faintly that some of their
symbols are gone. Each place has a comment in the source. Where the text or a parallel
display fixes the reading, I supplied it.

- **PDF 230 (p. 218)**: (ε₁z₁, …, ε_p z_p) and ε₁ = ε₂ = … = ε_r. The last subscripts
  are faint and are read from the text that follows.
- **PDF 232 (p. 220)**, the operation S: (α₁z₂, α₂z₃, …, α_{p−1}z_p, α_p z₁). The last two
  terms' subscripts are lost. `UNREADABLE` comment.
- **PDF 232**, the reduced S: (z₂, z₃, …, z_p, ηz₁). Only the z's and η are visible.
  `UNREADABLE` comment. The letter is η, the same glyph as the η of the conditions on
  p. 221.
- **PDF 232**: ζ and ζ′. Some subscripts are faint.
- **PDF 233 (p. 221)**: Σ₁^p β_i α^{t(i−1)} z_i. The exponent and the subscripts are lost
  but for a "1" near the end of the exponent. The form t(i−1) is a reading. `UNREADABLE`
  comment.
- **PDF 233**, the conditions: the first fraction β₂/β₁ is supplied from the pattern of
  the others, and the third numerator is read as β₄. The fourth member prints α^{2m}
  (not α^{−(p−2)m}): kept as printed.
- **PDF 233**, the result β_{i+1}/β₁ = α^{½ m i(i−1)} η^p. The numerator is specks only,
  and the ½ shows only its bar and its 2. `UNREADABLE` comment.
- **PDF 234 (p. 222)**: ζ_{m,n} = Σ_{i=0}^{p−1} α^{½ m i(i−1) + in} η^p z_{i+1}. The upper
  limit is lost (a "1" survives), and the middle of the exponent of α is broken.
  `UNREADABLE` comment.

**Question for a person (changes the mathematics), PDF 233 and 234:** the exponent of η
in the last display of p. 221 and in ζ_{m,n} on p. 222. On p. 222 it prints clearly as
*p*, with a speck some way above it. On p. 221 there is a stem with a stroke at the top
right, consistent with a worn *p*. I transcribed η^p in both. The algebra of the
conditions points to a fractional exponent (such as i/p) whose numerator and bar would
then be lost. I have not corrected it, because the page shows p. Someone with a better
copy should check.

## Readings and conventions used

- ε is written `\varepsilon` (the printed glyph is the rounded ε).
- Factor groups are written `G|J`. The bar is sometimes faint or broken on the scan (G H,
  H I on PDF 231–236). One comment at the head of the file says so.
- The roman numerals of sets (I)–(IV) on PDF 235–236 are small capitals, written as
  capitals I, II, III, IV, since PreTeXt has no small-caps element.
- "Abelian", "Frobenius" and "Gierster" are printed in small capitals, written in
  ordinary case.
- "p —— 1" (a long rule as minus, PDF 229 and 234) is written `p - 1`.
- PDF 235: the range "(i=1.2,...,p)" of z′_i prints a point as its first separator.
  Read as a comma (a faint mark, noted in a comment).
- PDF 232: "out on the z's, ζ becomes": a comma (the OCR reads a period).

## Looks wrong in the original (kept as printed)

- PDF 230: "Hence n₁, n₂ …, n_r" has no comma after n₂.
- PDF 230: "ε_{r+s}(s = 1, 2, … p − r)" has no comma before p − r.
- PDF 231: "There is therefore no linear functions … which is changed …" (the number
  agreement is as printed).

## Renumbered divisions

None.

## Conventions to add

- ε (rounded epsilon) → `\varepsilon`.
- Factor group with vertical bar → `G|J` (no spaces).
- Small-capital roman numerals in running text → ordinary capitals.

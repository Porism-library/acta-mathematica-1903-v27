# Manifest: baker-1903

H. F. Baker, "On a system of differential equations leading to periodic functions",
*Acta mathematica* 27, printed pages 135–156, PDF pages 147–168 (PDF = page + 12).

## 1. Front matter

- Title (PDF 147), in capitals: ON A SYSTEM OF DIFFERENTIAL EQUATIONS LEADING TO PERIODIC FUNCTIONS.
- Byline: "BY H. F. BAKER of CAMBRIDGE (Engl.)" → `<author>H. F. Baker</author>`, place in a comment.
- Imprint line at the foot of PDF 147 ("Acta mathematica. 27. Imprimé le 3 janvier 1903.") and the
  signature marks (18, 19, 20) on PDF 149, 157, 165: printer's matter, left out.
- No abstract, keywords, date line at the head. Closing date line "Cambridge (Engl.), 14 February, 1902."
  (PDF 168) and a postscript "[15 August. …]" in small type.

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| untitled opening paragraph | 147 | `introduction` | — |
| I. | 148–159 | `section`, empty title | `baker-1903-part-1` |
| II. | 160–168 | `section`, empty title | `baker-1903-part-2` |

## 3. Numbered items

None. The article numbers no equation, theorem or figure. Unnumbered blocks:

| item | PDF | class | xml:id |
|---|---|---|---|
| "Note." (italic run-in head, small type) | 159 | `note` | `baker-1903-note` |
| paragraph on weights (target of "p. 152") | 164 | `p` | `baker-1903-p-weight` |

The "fundamental formula" (PDF 156) is referred to by name only; it has no label.

## 4. Numbering

Journal volume: the article is numbered on its own. Nothing here needs `number="yes"`.
The two sections print "I.", "II."; PreTeXt numbers them 1, 2 (renumbered, see notes).

## 5. Macros and notation

No new macros. Notation used:
- `\wp_{\lambda\mu}(u)`, `\wp_{\lambda\mu\nu}`, `\wp_{\lambda\mu\nu\rho}` (Weierstrass ℘, printed as such).
- Sigma function printed with an old upright sigma glyph (like ϭ) → `\sigma`; once (PDF 163) an
  ordinary σ in `1/σ²`.
- `\varphi_i` (curly phi), `\chi_{p-i}`, `\Omega_{ij}`, `\varpi_{123}`, `\Delta_i`, `\Delta_{ij}`,
  `\nabla_{12}`, `\zeta_\lambda`, `\lambda_{ij}`, `\lambda_k`.
- Operator δ_i = Σ e_i^{r−1} ∂/∂u_r: written `\delta_i` (glyph judgment, see notes).
- Sums with a label instead of limits: `\sum^{1,2,3}`; a sum omitting i = k: `\sideset{}{^{(k)}}\sum_{i=1}^{p}`;
  a double sum with one label: `\mathop{\sum\sum}\limits_{k,\,i}^{1 \ldots p}`.
- Old solidus printed as a vertical bar (∂x_i|∂u_r, R(x)|[F(x)]², …) → `/`.
- Determinants with `vmatrix`; Pfaffian forms `\{\alpha\beta\gamma\delta\}`; symmetric functions `(2210)`.

## 6. Bibliography

No bibliography. Citations in the text and in the Note are inline (journal abbreviations as
`pubtitle`, one article title as `articletitle`).

## 7. Figures and tables

None. The table of equations on PDF 165–166 and the lists on PDF 164, 166, 167 are displays.

## 8. Render risks

`\sideset` (amsmath; MathJax supports it), `vmatrix`, `\wp`, `\varpi`, `\nabla`.

## 9. Unreadable (supplied where forced, with comments)

PDF 148 (F(x)/(x−x_i)), 149 (integral display; dx_i display), 150 (℘_{λμν} left side), 151 (δ_3 operator),
152 (δ_3Δ_12 expression), 153 (several denominators), 154 (δ_4 operator; subscripts 14, 24, 124),
155 (φ_1 subscript), 156 (top display; factor (e_1 − e_2)(e_4 − e_3)), 160 (determinant suffixes),
164 (|0245|), 165 (row (2211) signs), 166 ({0245}), 167 ((4'5') = 0). Details in notes.md.

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Kept as printed".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1903 article).

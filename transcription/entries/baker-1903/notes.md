# Notes: baker-1903

H. F. Baker, "On a system of differential equations leading to periodic functions",
printed pages 135–156, PDF 147–168. File: `source/entries/baker-1903.ptx`.

## What was done

- Pass 1: read the OCR text of PDF 147–168 and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page image; all mathematics read from zooms
  (300–1200 dpi, kept in `zoom/`). The scan is faint in places (PDF 148–157 especially), and
  several displays are partly lost in the print; those are supplied only where the mathematics
  forces them, each with an `UNREADABLE` or explanatory comment in the source.
- The explicit equations for p = 3 (PDF 167–168) and the postscript terms were checked against the
  article's own rule of isobaric weight (℘_{λμ} of weight λ + μ, λ_k of weight k): every term of
  every line has the weight of its left side. The values {αβγδ} on PDF 166 and (α'β') on PDF 167
  were checked against the formulae (α, α+1) = 2λ_{2α}, (α, α+2) = λ_{2α+1} and the printed
  formula for (α'β'). No reading was changed by these checks except where the print was illegible
  (listed below); they confirmed the readings.
- Pass 3: `./scan validate` clean; every reference has its target. No HTML/PDF build (not my job).
- No macros added to `source/main.ptx`. No figures.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | 1 | `baker-1903-part-1` |
| II. | 2 | `baker-1903-part-2` |

No text in this article or (as far as I know) elsewhere refers to them.

## Judgments for the reviewer

1. **The operator δ_i (PDF 149, 151, 152, 154, …)** — the convention file leaves δ/∂ unsettled.
   On PDF 149 the operator's definition `Σ e_i^{r−1} ∂/∂u_r = δ_i` prints both glyphs on one line:
   the partial sign of ∂/∂u_r is a round upright ∂, while the operator's glyph is slanted with its
   top curled back to the left. That second glyph is the same as the δ of (αβγδ) on PDF 160 and of
   the Pfaffian {αβγδ} on PDF 161. So I wrote the operator as `\delta_i` (δ_3, δ_4 throughout) and
   every partial derivative as `\partial`. A reviewer should confirm (zooms `p149f.png`, `p160b.png`,
   `p152c.png`).
2. **Sigma function**: printed with an old upright sigma (ϭ-like) everywhere except `1/σ²` on
   PDF 163, which is an ordinary σ; both written `\sigma`.
3. **Solidus**: the print uses a vertical bar for division in running text and some displays
   (∂x_i|∂u_r PDF 151; R(x)|[F(x)]² PDF 154; H² = … | λ_{2p+2} and Φ(x) = f(x)|[R(x)]² PDF 157;
   ℘ = −∂² log σ(u)|∂u_λ∂u_μ PDF 168). Written as `/` (clarity over typography).
4. **Proper names in small capitals** (Picard, Kummer, Klein, Abel, Bolza, Baker, Riemann, Jacobi):
   written in ordinary case, as the Painlevé entry does.
5. **Journal abbreviations** in the Note (Gött. Nachr., Amer. J. of Math., Math. Annal.,
   Camb. Phil. Proc.) and the *Proceedings of the Cambridge Philosophical Society* (PDF 147) as
   `pubtitle`; *Abelian Functions* / *Abel. Functions* as `pubtitle`; the italic article title
   *On the hyperelliptic sigma functions* as `articletitle` (PreTeXt may add quotation marks).
6. **The Note** (PDF 159, small type, italic run-in "Note.") is a `note` block; the postscript
   "[15 August. …]" (PDF 168, small type) is a plain paragraph keeping its square brackets; its
   first line of terms ("for ℘_2111 the term …"), set indented on a line of its own, is a display
   with `\text`.
7. **Display counts**: on PDF 148 the two identities in Δ (one line, then two lines) are one `md`
   of three `mrow`s; on PDF 157 R(x)/Φ(x) and ∇_12 are one `md` of two rows; on PDF 163 the two
   formulae for ℘_{λμ}(u) and Q_{λμνρ}(u) are one `md`; on PDF 158–159, the formula −4ΣΣΣ… = F F F[…]
   (two lines) is one `md`. Otherwise one `md` per printed display. The table of equations
   (PDF 165–166) and the differential equations (PDF 167–168) each run across a page break as one
   `md`, with the page comment between rows.
8. **Line breaks of long displays** follow the print where the print breaks them; the long
   one-line displays (PDF 153 double sum, PDF 155 first line, PDF 156 first line of the
   fundamental formula) are kept on one line as printed and may be wide in PDF.
9. **"4{..''}"** in the table of PDF 165–166 is transcribed literally as `4\{..''\}`.
10. **= signs of summation limits** on PDF 149–151 are faint and look like hyphens ("λ − 1"); read
    as =.

## Supplied where the print is broken or faded (each has a comment in the source)

- PDF 148: left side of `F(x)/(x − x_i) = x^{p−1} + …` (only fragments survive).
- PDF 149: the integral display defining x_i (integrands, upper limits, right side faded; the right
  margin's marks, probably "r = 1 … p", not readable and not supplied); the display for dx_i.
- PDF 150: left side `℘_{λμν}(u) =`; in `℘_{λμνρ}(u) = ∂℘_{λμν}(u)/∂u_ρ` the fraction bar is faint
  and its left end touches the =, read as no minus sign.
- PDF 151: the operator δ_3 display; denominator `(e_1 − e_2)^2 F(e_1)F(e_2)F(e_3)`.
- PDF 152: δ_4 display (bar, lower limit); in `(1/F(e_3)) δ_3 Δ_12` the second digit of the subscript
  cannot be told between 2 and 3 — read 12 as on PDF 154.
- PDF 153: numerator f(x_k)F(e_3) and the left-side brackets of the second display; numerators and an
  upper limit in the "wherefore" display; denominators of the "or" display and of the "Thus" display.
- PDF 154: δ_4 display; subscripts 14, 24, 124 in the δ_4Δ_12 line (worn); minus sign of the
  subscript t^{−1}.
- PDF 155: subscript of φ_1 in λ_23(φ_1 + φ_4) (broken to a dot).
- PDF 156: superscript and parentheses of Σ^{1,2,3}(φ_2φ_3 + φ_4φ_1) and second subscripts of the
  φs in the top display; the factor (e_1 − e_2)(e_4 − e_3) of the fundamental formula.
- PDF 157: upper limit x_k of the integral (faint).
- PDF 160: suffixes α−1, α−2, α−3 (etc.) of rows 2–4 of the determinant |αβγδ|.
- PDF 163: = sign after H.
- PDF 164: |0245| (second digit faded).
- PDF 165: in the rows (2222), (2220), (2211) the closing bracket and =; in row (2211) the sign
  between {0345} and {1245}, supplied as − (forced by |0345| = (2220) + (2211), |1245| = (2211)).
- PDF 166: left side and last subscript of {0245} = 2λ_1λ_8 (computed from the rule for (αβ)).
- PDF 167: (4'5') = 0 (computed from the printed formula for (α'β')).

## Kept as printed (apparent misprints, each confirmed on a zoom)

- PDF 151: left side `(1/F(e_3)) δ_3 Δ_{13}` (the expression derived on PDF 152–154 is δ_3Δ_12).
- PDF 151: third sum `\sum_{\mu=1}^{p}` where ν = 1 is meant (lower letter has μ's descender).
- PDF 153: `(e − x_k)^2` with no subscript on e (second line of the "wherefore" display).
- PDF 153: `F''(x_i)` (two primes) in the denominator of the double sum after "wherein k ≠ i".
- PDF 155: `(Δ_{14} + Δ_{24} + Δ_{31})` (Δ_34 expected) and `φ_1(e_2 − e_2)` in the first line.
- PDF 156: `e_1^{λ−1} e_1^{μ−1}` in the fifth line of the fundamental formula (e_2 expected).
- PDF 158: "satisfies the two conditions (1) … (2) … (3)".
- PDF 159: "the writers *Abelian Functions*" (no apostrophe; "writer's" on PDF 158).
- PDF 161: "(αβ) = 0" (presumably (αα) = 0).
- PDF 163: first product `℘_{μλ}℘_{ρλ}` in the bracket on the left of the differential equations
  (the corresponding Q formula has ℘_{μν}℘_{λρ}).
- PDF 163: "permissable"; PDF 164: "greater then" (twice); PDF 166: "socalled".
- PDF 165: Δ written −(℘_32℘_12 − ℘_31℘_22 + ℘_31² − ℘_33℘_11), on PDF 168 Δ = ℘_32℘_21 − ….
- PDF 161 and 166: {αβγ'δ'} on PDF 161, {α'β'γ'δ'} on PDF 166, as printed.

## Faint marks, sensible reading (no question for a person)

- PDF 150, 157: closing parentheses and fraction bars faint.
- PDF 162: closing parenthesis of Φ_1(y, z).
- PDF 168: subscript of λ_4 before ℘_22 and ℘_21 is the old-style 4 (also forced by weight).

## Conventions to add

- The operator δ_i of Baker's paper (glyph identical to the Pfaffian δ, distinct from the ∂ of
  ∂/∂u on the same line, PDF 149): `\delta`. This bears on the unsettled δ/∂ rule.
- Old vertical-bar solidus in running text and displays: write `/`.
- Weierstrass ℘ (Baker): `\wp`; the old upright sigma of the sigma function: `\sigma`.
- A sum labelled with its range above (Σ^{1,2,3}): `\sum^{1,2,3}`; a sum with a mark at its upper
  right (Σ^{(k)}): `\sideset{}{^{(k)}}\sum`.

## Effort

One session.

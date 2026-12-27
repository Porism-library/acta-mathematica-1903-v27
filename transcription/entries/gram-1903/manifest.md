# Manifest: gram-1903

J.-P. Gram, « Note sur les zéros de la fonction ζ(s) de Riemann », Acta mathematica 27,
printed pages 289–304, PDF pages 301–316.

## 1. Front matter

- Title (PDF 301), in capitals: NOTE SUR LES ZÉROS DE LA FONCTION ζ(s) DE RIEMANN. Set in
  ordinary case: « Note sur les zéros de la fonction <m>\zeta(s)</m> de Riemann ».
- Byline: PAR J.-P. GRAM À COPENHAGUE. → `<author>J.-P. Gram</author>`.
- No date, abstract, keywords or acknowledgements. The article ends on PDF 316 with no
  place or date.
- Structure: an introduction addressed to the Abel volume (PDF 301–304, to « … pour 1902. »),
  then a short centred rule (PDF 304), then the memoir presented to the Copenhagen Academy.
  No headings, no numbered articles.

## 2. Divisions

None. The chapter holds paragraphs only; the rule on PDF 304 is recorded by a comment.

## 3. Numbered items

| printed | what | PDF | id | numbering |
|---|---|---|---|---|
| (I) | Γ(s)ζ(s) = ∫₀^∞ x^{s−1}/(e^x − 1) dx | 301 | gram-1903-eq-I | \tag{I} |
| (I') | Γ(s)ζ(s) = ∫₀^∞ (1/(e^x−1) − 1/x) x^{s−1} dt | 302 | gram-1903-eq-Ip | \tag{I'} |
| (II) | Abel's summation formula | 303 | gram-1903-eq-II | \tag{II} |
| (1) | Euler–Maclaurin formula for ζ(s), 2 lines | 306 | gram-1903-eq-1 | number="yes" |
| (2) | ζ(½+ti) = … = C(t) + iS(t), 3 lines | 307 | gram-1903-eq-2 | number="yes" |
| (3) | ζ(½+ti) = C(t) + iS(t) = m e^{iφ(t)} | 310 | gram-1903-eq-3 | number="yes" |
| (4) | ζ(1−s)/ζ(s) = 2^{1−s}π^{−s} cos(πs/2) Γ(s) | 310 | gram-1903-eq-4 | number="yes" |
| (5) | ζ(½−ti)/ζ(½+ti) = e^{−2iφ} = … | 311 | gram-1903-eq-5 | number="yes" |
| (6) | −2φ = −t log 2π + arctg e^{−πt} − π/4 + v | 311 | gram-1903-eq-6 | number="yes" |
| (7) | −2φ(t) = … | 312 | gram-1903-eq-7 | number="yes" |
| (8) | −φ(t)/π = t/2π (log t/2π − 1) − 1/8 | 313 | gram-1903-eq-8 | number="yes" |
| (9) | β-equation | 314 | gram-1903-eq-9 | number="yes" |
| (10) | γ-equation | 314 | gram-1903-eq-10 | number="yes" |
| (11) | C' + iS' = … | 315 | gram-1903-eq-11 | number="yes" |
| (12) | S'(α)/C'(α) = tg φ(α) | 315 | gram-1903-eq-12 | number="yes" |
| (13) | C'(β) = −φ'(β)S(β) | 315 | gram-1903-eq-13 | number="yes" |
| (14) | S'(γ) = φ'(γ)C(γ) | 315 | gram-1903-eq-14 | number="yes" |

Theorem-like: one unnumbered italic statement on PDF 315 announced as « le théorème
suivant » → `theorem` (gram-1903-thm-signs), statement only, no proof heading.

Displays per page (printed = `md` elements in the file; (9) and (10) share one `md`):
- 301: 1 ((I))
- 302: 5 (Hermite's formula, 2 lines; ∫₀¹; ∫₁^∞; (I'); the −1<R(s)<0 formula)
- 303: 4 (two Γ formulas; (II); the summed formula, 2 lines)
- 304: 1 (α₁, α₂, α₃)
- 305: 1 (series for log ξ(t), 10 lines)
- 306: 6 (definition; (1); remainder form; R; A₁, A₂; R = A₁B₃ + …)
- 307: 4 (A_ν general; A_ν at x = ½; A₁–A₃, 3 lines; (2), 3 lines)
- 308: 2 (the two values of ζ, 2 lines; k₁, k₂)
- 309: 3 (table α₁–α₁₀; α₁₁–α₁₅; the three pairs of sums)
- 310: 4 ((3); functional equation; its other form; (4))
- 311: 5 ((5); −2φi = …; ½ log cos/cos; ½ log Γ/Γ, 4 lines; (6))
- 312: 5 (summation formula, 2 lines; ∫ arctg, 2 lines; ω-terms; v = …; (7))
- 313: 5 (table of φ(t); −2φ(t) ≈; (8); ζ(½+ti) = …; ±φ(t) = (2n+1)π/2)
- 314: 6 printed, 5 `md` (±φ(t) = nπ; (9) and (10); γ₁–γ₄; the 7/8 expression; Mangoldt's)
- 315: 6 (identity; (11); C'(α)+iS'(α); (12); (13); (14))
- 316: 0

## 4. Numbering

Journal volume (`porism.numbering="article"`). Arabic (1)–(14) are the article's run, in
order, so `number="yes"`. The Roman labels (I), (I'), (II) of the introduction are written
by hand with `\tag`.

## 5. Macros and notation

No macros added. ζ \zeta; ξ \xi (Riemann's ξ(t)); Γ \Gamma (italic in print); φ curly
\varphi (conventions); ν Greek nu for the summation index (A_ν, Σ over ν, γ_ν); v italic
for Gram's quantity v (PDF 311–312); α, β, γ for the roots; ω; R(s) real part as printed
(italic R). arctg and tg as `\operatorname{arctg}`, `\operatorname{tg}`; Lim with limits
as `\mathop{\mathrm{Lim}}\limits_{…}`. ≷ is `\gtrless`. Groups of four decimals marked
' '' ''' IV V VI VII (PDF 305, 309) kept: primes as `'`, Roman marks as
`^{\mathrm{IV}}` etc.

## 6. Bibliography

None. Footnotes: Hermite, *Comptes rendus* 1885 (PDF 302); Gram, « Note sur le calcul de la
fonction ζ(s) de Riemann », *Bulletin de l'Académie de Copenhague* 1895 (PDF 304).

## 7. Figures and tables

No figures. Three small number tables (α₁–α₁₀ PDF 309, φ(t) PDF 313, γ₁–γ₄ PDF 314) are set
as aligned displays (`md` with `mrow`s), as they are formulas on their own lines.

## 8. Render risks

`\gtrless` (amssymb). Roman superscripts in the decimal groups.

## 9. Unreadable / worn

See notes.md (worn hairlines: minus signs and fraction bars on PDF 306, 307, 316; faint
digits PDF 305, 308, 309).

## 10. Looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.

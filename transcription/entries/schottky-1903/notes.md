# Notes: schottky-1903

F. Schottky, *Über die Moduln der Thetafunctionen*, printed pp. 235–288, PDF 247–300. Written to `source/entries/schottky-1903.ptx`. No macros were added to `main.ptx`; no figures.

## What was done

- Read `job.yml`, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), `conventions.md`, the survey, and `fredholm-1903.ptx` for the house style.
- Each page was read in two 250-dpi zooms (top and bottom half), with 500–800-dpi zooms of every faint or dense display and of every glyph question. The OCR text layer is poor on this article (German, worn type) and was used only as a check; the prose was read from the images.
- The article starts on PDF 247 (its own title page) and ends on PDF 300 with a closing rule; the next entry (gram-1903) starts on PDF 301. Nothing shared with neighbours.
- A page comment `<!-- page N (PDF M) -->` is at the start of each printed page 235–288.
- `./scan validate`: clean, every reference has its target.

## Style choices (Conventions to add)

- **κ.** The permutation letter is printed as ϰ (the "curly" kappa, looks like an italic x; PDF 249 zoomed at 600 dpi). Written `\kappa` throughout. Conventions to add: ϰ → `\kappa`.
- **ρ, not p.** The genus is a Greek ρ (round bowl, descender, no serif; PDF 247), distinct from the italic p of p_α (PDF 262). Written `\rho`.
- **w.** The letter in √w_α is printed upright on some pages and italic on others (PDF 268–273, 290); written plain `w` everywhere.
- **Π as function.** The product is printed both as a large upright ∏ (written `\prod`) and as an italic capital Π applied to an argument, Π(e_μ) (written `\Pi(e_\mu)`), as printed.
- **mod.** "mod. 4" is written `\ \ \text{mod.}\ 4` to keep the printed period.
- **≤** printed with a straight bar under < → `\leq`; **≶** (α ≶ β, "α different from β") → `\lessgtr` (PDF 252, 297).
- **Products of numbers** "63 . 20", "20.63", "… (4³ − 1) . 20" → `\cdot`.
- **Ordinals** "0^ter", "n^ter", "ρ^ten", "2^n ten" → `<m>0^{\text{ter}}</m>` etc. (PreTeXt has no text superscript).
- **Proper names** in small capitals (Abel, Riemann, Frobenius, Göpel, Noether, Crelle, Poincaré) are ordinary case, as in fredholm-1903.
- **Index of summation** printed below Σ as "1, 2, 3" (sum over permutations of the indices) is kept as `\sum_{1,2,3}`.
- A **footnote with displays** (PDF 269): PreTeXt allows no `md` in `fn`, so the two displays are inline `\displaystyle` math, with a comment.

## Supplied readings (UNREADABLE comments) — a reviewer should check

The print is very light on the right side of many displays: subscripts, signs = and whole terms are missing or reduced to specks. Where the text forces the reading I supplied it, kept an `UNREADABLE` comment, and list it here. Those marked **(check)** are not forced in every detail.

- PDF 249: f_α = θ_{ακ}/θ_α (almost blank); φ_α = f_α/f_{αλ} = θ_{ακ}θ_{αλ}/(θ_α θ_{ακλ}) (numerator subscripts); φ_β display (subscripts).
- PDF 250: f_α(−u)/f_α(−u+ω) = f_α(u)/f_α(u−ω) (first numerator).
- PDF 252: (κ_α, κ_β) = +1 (subscripts and =).
- PDF 253: κ_n = κ_1κ_2…κ_{n−1} (= and subscripts).
- PDF 254: numerator θ_αθ_{ακ_ν} of the quotient; the last term θ_{ακ_n} of the closed series (subscript n not printed).
- PDF 257: P_α = ∏ θ_{ακ} (= and subscripts).
- PDF 259: Σ(A_α P_α) = 0.
- PDF 261: **(check)** A_1 c_{134}² = ± A_2 c_{234}² and Σ_{α=1}^4(± c²_{α1234} θ_α²) = 0 — both nearly blank; reconstructed from the permutation 34 = 1256 and the general form on the same page.
- PDF 263: A θ²_{678} = Σ_{α=1}^8 (A_α θ_α²) (= and subscripts); c_8² θ²_{678} = Σ_{α=1}^5 (± c²_{α67} θ_α²) (nearly blank).
- PDF 264: Σ_{α=1}^3 (± p_α²) = 0 (nearly blank; it is (6) repeated).
- PDF 267: lower limit x′, y′ of the integral (not printed; "beide Grenzen").
- PDF 268: **(check)** w_α = u_α u_{ακ} (only "w … u u" visible; confirmed by the same formula on PDF 270 and 272).
- PDF 274: (15) Σ_{α=1}^4 (± √(p_{αμν} p_{αμρ} p_{ανρ} w_α)) = 0 (subscripts under the root).
- PDF 278: ½(4^ρ − 2^ρ) (exponents).
- PDF 285: second determinant ±|a_κ b_κ c_κ; …| (subscripts and bars).
- PDF 290: √(v_1v_17), √(v_2v_27), √(v_3v_37) (subscripts; taken from the next equation).
- PDF 294: π_μ = ∏_κ(e_{μκ}) (subscript of π).
- PDF 298: **(check)** right side of (f′): ξ_1ξ_2ξ_3ξ_4/(ξ_5…ξ_0) · f_12 f_13 f_14 f_1234 — the subscripts 1 and 3 of two ξ, the 3 of f_13 and the 1234 are supplied (they agree with the display on PDF 299, where f_13 and f_1234 are legible).
- PDF 299: **(check)** g_{234,1} = ξ_1ξ_2ξ_3ξ_4 f_12f_13f_14f_1234 / (ξ_5ξ_6ξ_7ξ_8ξ_9ξ_0) (left side, first ξ subscript, denominator subscripts); **(check)** π_{αβ} = ∏(e_{αβκ}).

Lighter cases (a faint sign = or limit, a missing fraction bar) carry a plain comment, not UNREADABLE: PDF 250, 251, 255, 257, 258, 259, 260, 265, 268, 269, 270, 272, 273, 274, 284, 286, 287, 292, 297, 300.

## Worn glyphs read by sense (no change of meaning)

- Upper limits "4" and exponents "4" in old style often look like "1" (PDF 260 (2), 261, 264, 265, 268–274, 286). Read as 4 where the sum has four terms or the exponent follows from the text.
- Index of summation looks like ι on PDF 265, 268, 276; read α.
- PDF 271/273: A_4 (old-style 4, compared with w_4 beside it); PDF 288: v_4 in "v_2, v_3, v_4".
- PDF 286: "e_1, e_2, …, e_7": the last looks like c_7 (no bar visible); kept e_7 with a comment.
- PDF 289: the last factor f_{245} (old-style 4).

## Kept as printed (apparent misprints, each confirmed on a zoom)

- PDF 254: range "(ν = 1, 2, …, ν)" (n expected).
- PDF 257: "θ_12, θ_12, …, θ_78" (second term θ_13 expected?).
- PDF 257 vs 258: the second group is "g′" on PDF 257, "G′" on PDF 258.
- PDF 260: "deren Coefficienten sicht leicht bestimmen lassen" ("sich").
- PDF 263: "67 ist diejenigen Permutation".
- PDF 276: ∏_κ(θ_{αλ}) (θ_{ακ} expected).
- PDF 277: "alle diesen Formeln".
- PDF 280: right sides "ρ e_μ" and "ρ" of the 2^{2ρ−1}-th roots (R, defined just before, seems meant).
- PDF 285: D_{κλμ} = ± l_κ l_λ l_λ |…| (l_μ expected) and the corner entry printed c with a subscript like α (c_μ expected). **Reviewer:** the corner subscript is faint; it could be a worn μ.
- PDF 287: "überfahren" ("überführen").
- PDF 296: "Q_157, Q_256, Q_356" (Q_156 expected).
- PDF 297: "(a_α, b_α, e_α, d_α)" (c_α expected); f_{αβ} has l²_{αβ} in the denominator as printed; the line ends ". ." (one dot kept).
- PDF 298: the last factor f_{ακσν} (the letter looks like ν, τ might be expected).
- PDF 287: no upper limit is visible on Σ_{α=1}(± e_α f_{α45} f_{α67}) = 0.
- Spellings of the time kept: Functionen, definirt, existiren, complicieren, beruhn, stehn, hervorgehn, Thetafunktionen (PDF 254, with k), "ungelöst zulassen", "ein mal", "hinaus kommen".

## Radicals

- PDF 290: on √(r_α v_α v_{ακ}) and the radicals of the next displays the bar is short or missing; each root is written over the whole product, as the third term of the first display and the sense require (comment in the file).
- PDF 291: √π v_α = H_α — the bar covers π only, kept as `\sqrt{\pi}\,v_\alpha`.

## Cross-references

- "nach dem letzten Satz in § 1" (PDF 251): `xref` to the paragraph `schottky-1903-p-zweite-folgerung`, link text as printed.
- "Methode von § 5" (PDF 293), "am Schluss von § 4" (PDF 292): `xref` with the printed words to the sections.
- Equation references (7), (11), (17), (a), (b), (d), (f): `xref`.
- No references to other entries of the book.

## Renumbered divisions

None (§ 1–§ 7 are sections 1–7).

## Display count

Every formula set on its own line is an `md` (one `mrow` per line); the only exception is the footnote on PDF 269 (see above).

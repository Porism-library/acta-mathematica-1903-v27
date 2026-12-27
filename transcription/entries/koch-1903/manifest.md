# Manifest: koch-1903

Helge von Koch, *Sur le prolongement analytique d'une série de Taylor*, Acta mathematica 27,
printed pages 79–104, PDF pages 91–116 (PDF = page + 12). The entry begins at its heading at the
top of p. 79 and ends with the footnotes of p. 104; Volterra's article begins on a fresh page (PDF 117).

## 1. Front matter

- Title (p. 79): SUR LE PROLONGEMENT ANALYTIQUE D'UNE SÉRIE DE TAYLOR.
- Byline: "PAR HELGE VON KOCH à STOCKHOLM." → `<author>Helge von Koch</author>`, the place kept in a comment.
- No date, abstract or keywords. Printer's lines at the foot of pp. 79, 81, 89, 97 ("Acta mathematica. 26 bis. Imprimé le …") are left out.

## 2. Divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| (untitled opening, pp. 79–80) | `introduction` of the chapter | — |
| § 1. Démonstration d'une formule fondamentale (p. 80) | section 1 | koch-1903-sec-1 |
| § 2. Remarques diverses (p. 88) | section 2 | koch-1903-sec-2 |
| § 3. Prolongement analytique à l'intérieur de l'étoile méromorphe (p. 91) | section 3 | koch-1903-sec-3 |
| § 4. Recherche des points singuliers. — Conclusion (p. 100) | section 4 | koch-1903-sec-4 |
| articles 1–17 (run-in "1.", "2.", …, numbered through the paper) | subsections with empty titles | koch-1903-art-1 … koch-1903-art-17 |
| closing unnumbered paragraphs after art. 17 (p. 104) | `conclusion` of section 4 | — |

Articles by section: § 1: 1–6; § 2: 7–8; § 3: 9–15; § 4: 16–17.

## 3. Numbered and unnumbered items

Blocks:

| printed | page | class | xml:id |
|---|---|---|---|
| italic question "Quelle valeur prend …?" (unnumbered) | 80 | question | koch-1903-question |
| italic statement "On peut former …" (unnumbered) | 80 | theorem | koch-1903-thm-resultat |
| Théorème I | 86 | theorem, title "I" | koch-1903-thm-1 |
| Théorème II | 89 | theorem, title "II" | koch-1903-thm-2 |
| Théorème III (statement in roman type) | 90–91 | theorem, title "III" | koch-1903-thm-3 |
| italic problem "Former une expression …" (unnumbered) | 93 | problem | koch-1903-problem-meromorphe |
| Théorème IV | 96 | theorem, title "IV" | koch-1903-thm-4 |
| Théorème V | 98 | theorem, title "V" | koch-1903-thm-5 |
| italic statement "l'expression: lim lim P … plan." (unnumbered) | 100 | theorem | koch-1903-thm-plan |
| problem "Former le prolongement … uniforme." (unnumbered, roman) | 104 | problem | koch-1903-problem-uniforme |

Equations: printed labels (2)–(46), at the left margin, each once, except that (4) is printed again
inside Théorème I (p. 86). The first display of art. 1 (p. 80) shows no label. All labels are written
by hand (`\tag{n}`), ids koch-1903-eq-N (N = 2 … 46); the repeated (4) has no id.

| label | page | label | page | label | page |
|---|---|---|---|---|---|
| (2), (3) | 81 | (4), (5) | 82 | (6) | 83 |
| (7)–(10) | 85 | (4) again, (11)–(15) | 86 | (16), (17) | 87 |
| (18) | 88 | (19)–(21) | 89 | (22) | 91 |
| (23)–(25) | 93 | (26), (27) | 94 | (28)–(30) | 96 |
| (31)–(34) | 97 | (35)–(37) | 98 | (38)–(40) | 100 |
| (41)–(43) | 101 | (44)–(46) | 103 | | |

Footnotes (marks restart each page): p. 79 ¹ ² ³; p. 87 ¹; p. 93 ¹ ²; p. 95 ¹; p. 99 ¹; p. 103 ¹; p. 104 ¹ ².
Ids: koch-1903-fn-ouvrages, -mittag-leffler, -etoile, -plus-tard, -interieur-M, -fredholm,
-produit-symbolique, -phragmen, -facteur, -resume, -painleve.

No figures, no tables.

## 4. Numbering

Journal volume (`porism.numbering="article"`). Equation labels are hand-written because the run
does not visibly start at (1) (see Judgments). Theorems I–V carry the numeral as title.

## 5. Macros and notation

No new macros. Fraktur 𝔓 → `\mathfrak{P}`; the operator *Ass.* (italic) → `\mathit{Ass.}\,`;
old factorial sign (angle |ν) → `\nu!`; =|= → `\neq`; ≦, ≧ → `\leq`, `\geq`; Greek φ (curly) → `\varphi`.
"ss" in exponents and subscripts (for s², σ = s²) kept as printed.

## 6. Bibliography

None; references are in footnotes, kept there (books and journals as `pubtitle`, article titles as `articletitle`).
No reference points to another entry of this book.

## 7. Figures and tables

None.

## 8. Render risks

`\mathfrak{P}` (needs amssymb/eufrak in LaTeX; MathJax has it). `\tag` inside `mrow` of single and
multi-line displays. `\begin{cases}`, `\begin{array}` inside `mrow`.

## 9. Unreadable (faint print), all supplied with UNREADABLE comments

PDF 93 exponent of e in E(x,s); PDF 95 subscript and bracket of "0, x, a_k (k = 1, …, m)";
PDF 96 display ∫_(0) = 2πi[…]_{z^{-1}}; PDF 99 Ass. 1/(1−z) numerator; PDF 100 numerator of
Ass. 1/(a−z), exponent s in the next display, factorials in (18) and in "m! étant";
PDF 102 last subscript of a_1, …, a_m; PDF 105 the minus signs of (23).

## 10. What looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (historical text).

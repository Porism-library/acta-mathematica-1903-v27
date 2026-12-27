# Notes: painleve-1903

Paul Painlevé, *Sur les fonctions qui admettent un théorème d'addition*, printed pages
1–54, PDF 13–66. The whole entry is in `source/entries/painleve-1903.ptx`: the article heading
(PDF 13) to the closing line "Paris, le 15 février 1902." (PDF 66). The next entry (Liouville)
begins on a page of its own (PDF 67).

## What was done

- Pass 1: read the OCR of all 54 pages and looked at each page's layout; wrote `manifest.md`.
- Pass 2: transcribed page by page. Prose comes from the OCR, checked against 278–300 dpi zooms
  of every part of every page. All the mathematics was read from zooms, at 600–900 dpi where it
  was dense or worn. One `<!-- page N (PDF M) -->` comment for each of the 54 pages.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF build
  was made (left to the worker and the reviewer).
- No macros were added to `main.ptx`. No figures.

## Structure and numbering (judgments)

- Each numbered paragraph 1.–43. is a `subsection` with id `painleve-1903-art-N`, and its italic
  run-in title, if it has one, as the title (`<title/>` if not). The centred headings are
  `section`s. Nos 1–4 stand under no heading, so they sit in an untitled section
  (`painleve-1903-preliminaires`).
- The centred sub-headings "Premier cas", "Deuxième cas" (PDF 38, 39, 42, 47) and "Second
  sous-cas" (PDF 49) each fall just before a numbered paragraph, so they are that subsection's
  title: no. 23, 24, 26, 29, 31. "Premier sous-cas" (PDF 48) falls inside no. 30, so it is a
  titled `paragraphs` there.
- **The printed article number is not shown by default.** In a journal volume PreTeXt prints
  no prefix, so subsections get section-local numbers (1, 2, …), not the printed 1–43. The book's
  xsl can show "§ n" from the `-art-n` ids (`porism.section-number="printed"`), but
  `project.ptx` does not set it. A reviewer should decide whether to set it; it is outside this
  job's files. Every reference to a numbered paragraph ("nº 25", "nºs 12–16") is an `xref` with
  the printed words as custom text, so the references are right either way.
- Equations: (1)–(25) carry `number="yes"`. The printed run then skips (26)–(28) and goes on at
  (29) (PDF 35), so (29) and everything after it is hand-tagged with `\tag{..}`. Other labels by
  hand: (I)–(IV) in nos 16 (PDF 30–31); (I)–(VII) in no. 39 (PDF 61); (Σ), (T), (σ) (PDF 52–53);
  (τ), (τ₁), (σ₁), (σ′) (PDF 54–55); (τ₂), (σ″) (PDF 56). The page prints some labels twice: (18)
  again on PDF 31 and 33 (ids `eq-18-bis`, `eq-18-ter`), and (29) again on PDF 39 (`eq-29-bis`).
  References to (18) and (29) after those points go to the nearest earlier print.
- Footnotes are numbered on each page; `fn`, with `<!-- Original: footnote k, page p -->`.
  Several footnotes contain displays, which `fn` cannot hold. They are set inline with a comment
  (PDF 28 two notes, 34, 37, 49, 66).
- Statements set in italics without a heading are `theorem` (results) or `problem` (the
  "Déterminer…/Étudier…/Quelle est la nature…" questions of nos 7, 12, 17, 39). Lemme A
  (PDF 35, and restated PDF 36) and Lemme B (PDF 36–37) are `lemma` with titles "A", "B".
  PreTeXt adds "Theorem n" / "Problem n" headings the original does not print.
- Where a statement mixes roman and italic, `em` marks the part set apart from the rest (inside
  a theorem the italic is PreTeXt's, so `em` marks the roman part). Bold-italic emphasis
  ("rationnellement", "rationnelles", "biuniforme", "birationnelle", "distinctes") is `alert`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| (no heading) nos 1–4 | section 1 (untitled) | painleve-1903-preliminaires |
| Introduction d'un système de différentielles totales | section 2 | painleve-1903-differentielles-totales |
| Des courbes polaires des intégrales I, J | section 3 | painleve-1903-courbes-polaires |
| Examen d'un premier cas particulier | section 4 | painleve-1903-premier-cas-particulier |
| Examen d'un second cas particulier | section 5 | painleve-1903-second-cas-particulier |
| Deux lemmes relatifs aux fonctions méromorphes | section 6 | painleve-1903-deux-lemmes |
| Examen d'une courbe polaire non logarithmique | section 7 | painleve-1903-polaire-non-logarithmique |
| Examen d'une courbe polaire logarithmique | section 8 | painleve-1903-polaire-logarithmique |
| Conséquences … Théorème définitif | section 9 | painleve-1903-consequences |
| Sur le cas où les fonctions … sont uniformes … | section 10 | painleve-1903-cas-uniforme |
| Quelques applications du théorème de Weierstrass | section 11 | painleve-1903-applications |
| Extension aux fonctions de n variables | section 12 | painleve-1903-extension |
| nos 1–43 (printed "48." for 38) | subsections | painleve-1903-art-1 … painleve-1903-art-43 |

The original numbers none of the centred headings. Other entries cite nothing in this one.

## Conventions to add

- Small capitals in names (Weierstrass, Picard, Riemann, …) are typography: written in
  ordinary case.
- Spaced bold or bold-italic emphasis in the text is `alert`; italic is `em`.
- Guillemets: Painlevé prints quotations between » … « (or » … »). They are `<q>` where the
  quotation is inline (PDF 58, 60). Where a quoted statement contains a display (Picard's theorem,
  PDF 63; the proposition of PDF 23), `q` cannot wrap it, so it is a `theorem`, with a comment
  saying the page quotes it.
- "nº", "nºs" are written with º (U+00BA), and "1º, 2º" likewise. PreTeXt warns about the
  degree sign, and the page's mark is a raised o.
- The old not-equal sign (= crossed by a vertical stroke) is `\neq`. Where the page prints it
  with three bars (≢, PDF 46–48, 50) it is `\not\equiv`.
- The curled δ of this typeface (PDF 34 footnote, PDF 46) is read as `\delta`, never `\partial`,
  since the round-backed ∂ of the derivatives (PDF 17–18, 27, 32, 64–65) is a different glyph.
  This settles the conventions' open δ/∂ question for this entry only.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 19: "d'expriment" for "s'expriment".
- PDF 26: the two "I = dx/√…, J = dy/√…" have no integral sign. Also "couples le périodes".
- PDF 27, (18): "P(x, y, z)du" in the first line, where dx is meant.
- PDF 28: "algébrique en v, ou en e^{gv}, ou en ℘(x, g₂, g₃)": x where v is meant. Footnote 2:
  "√2(y − e₁)(y − e₂)(y − e₃)" with 2, where the surface on the next line has 4.
- PDF 30: "Z² = 4Y³ − g₂Y − g₂" (g₂ twice).
- PDF 33: "Inversement ℘(v), ℘(v) et U": the second has no prime.
- PDF 34 footnote 2: "dont méromorphes" for "sont".
- PDF 37 footnote: "x(u + h, y + k)" for v + k.
- PDF 41: "l'hypothèses".
- PDF 44: "Φ₁(u₁, h) = Φ(u₁, h + ε)" right after "Donnons à w la valeur constante c".
- PDF 46: "U′₁(u′₁)" with a prime on the argument.
- PDF 51: "e^{J₁} et e^{J₂}" where I₁, J₂ is meant.
- PDF 58: "Les fonction suniformes".
- PDF 59: "tend vsrs"; and paragraph 38 is printed "48.".
- PDF 63: "génerale" (no accent); the second footnote of the page is numbered 1 like the first,
  and the text prints no mark for it (attached after "par M. Picard.", where his result is first
  named).
- PDF 65: "indépendent".
- The "pages 25–38" of PDF 23 footnote 1 are cited as printed. They cover nos 22–31 (the
  link goes to the section "Examen d'une courbe polaire non logarithmique").

## For the reviewer: readings to check

- **PDF 32, no. 18 (a / α).** The text names the constants "α et β", and α is printed in
  ζ(α), ℘(α), ℘′(α). But in σ(v − a)/σ(v) e^{βv} and in ζ(v − a) the glyph at 800 dpi is the
  open-topped Latin a. Transcribed by glyph: `a` in σ(v − a), ζ(v − a) of the first display, α
  elsewhere. The same mixture is in no. 19 (U = e^{(ru+βv)} σ(v − a)/σ(v), with "α, β des
  constantes"), in the tableau (T) and on PDF 53. A reviewer may prefer α throughout, as the
  sense requires.
- **PDF 55, (σ′).** "en remplaçant u par u/a et X par X/a … du = dX + aYdY/Z" is Latin a by
  the glyph, then "pour α = 0" twice is α. Kept by glyph.
- **PDF 16, (2).** "y = e^v σ(u − a)/σ(u), (α c^te arbitraire)": a in the formula, α in the note.
  Kept by glyph.
- **PDF 34**: the exponent of e in "x = e^u σ(v − a)/σ(v)" is worn to a mark (UNREADABLE
  comment; u supplied as in the tableau of no. 4 and (T)). The numerator "x x₀" of x₁ is faint.
- **PDF 33**: "(t₁ = e^u": the closing parenthesis and the exponent's subscript are broken off;
  the exponent is kept as "u", where u₁ is presumably meant.
- **PDF 45**: u₁ = t/τ. The denominator is a small worn glyph, read τ from the sentence after.
- **PDF 46, no. 28**: the letter ϰ (kappa) in ϰ(y), ϰ′(y) (`\varkappa`); η in η(y).
- **PDF 48, (45)**: the label and the relation sign of the second line are worn (read "=").
- **PDF 59**: "y = ℘(v + u²)": the parentheses are faint; the reading agrees with (54).
- **PDF 63**: the last subscript in "[g, g₂, g₃ constantes numériques]" is a broken 3.
- **PDF 65**: e^{gu} (g) and e^{γu} (γ) distinguished on 900-dpi zooms.
- **PDF 34 footnote**: the numerator y in "y/y^{j−1}" has the straight tail of y, not the loop
  of γ (900 dpi).

## Faint marks kept at their sensible reading (no question raised)

PDF 32 (a stray mark after "périodes" like a footnote numeral, with one footnote on the page),
PDF 33 (a dot over "="), PDF 40 (closing parenthesis of ψ₁(u₁, w)), PDF 43 and 46 (worn
equals signs and brackets), PDF 53 (first "X = u"), PDF 59 (first "x ="), PDF 64 (first "=").

## Differences from the original

- PreTeXt prints section numbers and block headings the original does not (see above).
- Footnote displays are inline. The braces on the right of (IV)–(V) and (VI)–(VII) (PDF 61) are
  not reproduced: their shared notes are written on the second line of each pair.
- The byline "à Paris" is in a comment (a chapter `author` has no place for an affiliation).

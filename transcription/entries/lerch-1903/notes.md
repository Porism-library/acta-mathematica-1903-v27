# Notes: lerch-1903

Lerch, *Sur un point de la théorie des fonctions génératrices d'Abel*, printed pages 339–351
(PDF 351–363). Page 352 (PDF 364) is blank: a comment marks it.

## What was done

- Pass 1: read every page image beside the OCR text (`./scan pagetext 351 364`) and wrote `manifest.md`.
- Pass 2: wrote `source/entries/lerch-1903.ptx`. The prose comes from the OCR, checked against zooms
  of every paragraph. Every formula was read from zooms (300–600 dpi). In a few places I checked
  a faint sign against the algebra, but the page decides each reading; see below.
- Pass 3: `./scan validate` is clean, and every reference has its target. (The first run warned
  about a typed degree sign in an xref's text; it is now `<degree/>`.)
- Displays counted page by page against the scan: 351:1, 352:3, 353:4, 354:4, 355:3, 356:5,
  357:6, 358:8, 359:5, 360:6, 361:8, 362:8, 363:1. The file has the same counts.

## Structure

- Opening (PDF 351–352, no heading) → `introduction`.
- Parts I., II., III. → untitled `section`s `lerch-1903-sec-I`, `-sec-II`, `-sec-III`.
- The main theorem (PDF 359) is printed in upright type between guillemets » … «, with no heading.
  It is a `theorem` (`lerch-1903-thm-fondamental`), with a comment and without typed quotation marks,
  following the convention for a quoted statement that contains a display.
- Footnotes: `lerch-1903-fn-rozpravy` (PDF 351), `-fn-oeuvres` (PDF 352), `-fn-discontinues` (PDF 356).
- Equations (1)–(10) are numbered by PreTeXt. (2°) and (5°) are hand tags, `\tag{2^\circ}` and `\tag{5^\circ}`,
  and the reference to (5°) is an xref with custom text "(5<degree/>)".
- (10) (PDF 363) has a left brace over two equations, each printed on two lines. It is one `mrow` with
  `\left\{ \begin{aligned} … \end{aligned} \right.` and number="yes".
- PDF 362: the formulas for cos, for sin and for S are three displays one after another with no text
  between them. Each is its own `md`, as the page spaces them.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | Section 1 | lerch-1903-sec-I |
| II. | Section 2 | lerch-1903-sec-II |
| III. | Section 3 | lerch-1903-sec-III |

No reference in the book names these parts.

## Unreadable / supplied (keep the UNREADABLE comments)

- **PDF 358, last display**: very faint. Only the integral signs, χ, d, δ, ϑχ and dz can be made out.
  I supplied `\int_0^1 \chi(z)^2 dz = \delta\int_0^1 \vartheta\chi(z)dz`, which is what ∫χG dz = 0 and (7)
  give, in the form of the inequality at the top of PDF 359. A reviewer should check this.
- **PDF 362, last display**: very faint. The brackets and the signs of the integrands' exponents
  are invisible. I supplied `S = \frac{1}{2\Gamma(a)}[e^u\int_0^u e^{-x}x^{a-1}dx + e^{-u}\int_0^u e^x x^{a-1}dx]`,
  modelled on the second line of (10) on PDF 363, which prints the same bracket with a = 1 − s. A reviewer should check this.
- PDF 360, J = ∫₀^∞ Φ(u)e^{−au}du: the minus sign and the a of the exponent are barely visible.

## Faint marks kept at their sensible reading (no question raised)

- The upper limits ∞ of most integrals are printed very faint (PDF 351–363); each is read ∞ (or w, x, u
  where the page prints that letter).
- PDF 353, (3): the closing parenthesis after x₂ at the end of the first line is not printed. Supplied.
- PDF 353, (3): the minus sign at the head of the second line is faint. The page shows a dash, and
  the algebra needs a minus for (3) to reduce to the linear function.
- PDF 353: the "=" of the series for ½ − x is faint.
- PDF 354, end of the big formula: the final mark is faint. Read as a full stop, since the next sentence begins with a capital.
- PDF 360: the π of sπ/2 in Φ(u, ε) is faint.
- PDF 361: in the ε = 1 case, both = signs and the lower limit ν = 1 of the sum are faint. The "=" in "où ε = 1" is faint too.
- PDF 362: the = in S = ½uᵃ[…] is faint.

## Looks wrong in the original (kept as printed, with comments)

- PDF 353 "arrêtes" (for arêtes); "aujourdhui" (no apostrophe).
- PDF 356 footnote: "le rôle que jouit la fonction" (for joue).
- PDF 360 "plusieures autres".
- PDF 352 "ne corresponde pas", "elle soit unique": the author's subjunctives, kept and not flagged.

## Judgments for the reviewer

- **δ / ∂** (PDF 355, 356, 358, 359): the small quantity is printed with a curled-back top, like ∂.
  Written `\delta` by context. The conventions file leaves this open and asks for each occurrence to be flagged:
  δ/3 (PDF 355, twice, and in |L − L_k| < δ/3), every δ on PDF 356, δ on PDF 358 (the constant, |χ − G| < δ, (7),
  the faint display), and δ on PDF 359.
- **α / a** (PDF 358): the text prints "μα" with a clear α (PDF 357 "a = b + μα", PDF 358 "a′ = b − c + μα").
  In the formulas on PDF 358, the letter in the exponent of ∫e^{−μαx}…, in the substitution e^{−αx} = z,
  and in (b − c)/α and (1/α) log(1/z) in χ(z) is small. Its shape cannot be told from italic a. I wrote α
  throughout, as the progression the text defines. A reviewer should look at these four places.
- **α as the summation index** (PDF 354–355): in the subscripts the glyph is ambiguous between a and α.
  The text defines it as α ("(α = 0, 1, 2, …, n)", PDF 354), so it is α.
- **ε** (PDF 360–361) is written `\varepsilon` (a round epsilon).
- **ψ** (PDF 357–359): the stemmed glyph, written `\psi`, as the conventions say.
- **Factorial** (PDF 362, Euler's formula): printed in the old form ⌊ν (a bar to the left of and under ν).
  Written `\nu!`, with a comment.
- **Degree-like labels**: (2°) (PDF 352) and (5°) (PDF 357) are written with `^\circ`. The mark is a small raised o.
- "cos hyp", "sin hyp" are written `\cos\operatorname{hyp} u`, `\sin\operatorname{hyp} u`.
- The parenthesized ranges "(μ = 1, 2, 3, …)" set in small type at the right of two displays on PDF 358 are kept
  inside the display as `{\scriptstyle(…)}` after `\qquad`.
- The notation L(x | x₀x₁…xₙ / y₀y₁…yₙ) is `L\left( x \,\middle|\, \begin{matrix} … \end{matrix} \right)`.
  The footnote on PDF 356 prints it inline in the same form.
- Title: the capitals print "GENÉRATRICES" with no accent on the first E. Written "génératrices", as in the running heads.
- "2e classe" in footnote 1 (PDF 351): the e is printed as a superscript; written 2e.
- Small capitals (Weierstrass, Abel, Fourier, Lejeune-Dirichlet, Mac Laurin, Cauchy, Schloemilch, Euler,
  Sylow, Lie) are in ordinary case. "Lejeune-Dirichlet" keeps its hyphen, which falls at a line end (PDF 353).
  "co-ordonnées" (PDF 354), hyphenated at a line end, is written "coordonnées".
- "Sitzungsberichte" (PDF 351) and "Rozpravy české Akademie", "Oeuvres" (footnotes) are `pubtitle`.

## Conventions to add

- The old factorial sign ⌊ν is written ν! (PDF 362).
- A raised small o in an equation label, (2°), is written `\tag{2^\circ}`, and the label in a reference as "(2<degree/>)".
- "cos hyp u", "sin hyp u" are written `\cos\operatorname{hyp} u`.

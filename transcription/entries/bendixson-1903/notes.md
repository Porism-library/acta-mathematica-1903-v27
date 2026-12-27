# Notes: bendixson-1903

Bendixson, "Détermination des équations résolubles algébriquement", printed pp. 317–328
(PDF 329–340), transcribed into `source/entries/bendixson-1903.ptx`.

## What was done

- Pass 1: read every page image and the OCR text, then wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the image line by line. Read
  every formula from 300-dpi zooms (600–1200 dpi where a glyph was in doubt). Note that at
  600 dpi and over, `./scan zoom` boxes seemed to land some pixels away from where the
  150-dpi image puts them, so most work used 300-dpi zooms with small boxes.
- Paragraphs follow the page's indentation: a line that starts flush left after a display
  continues its paragraph (for example "Posons", "Supposons maintenant", "Observons",
  "Mettons maintenant", "Or chaque"), and only an indented line starts a new one.
- Display count per page (PDF 329–340): 2, 8, 9, 11, 11, 7, 4, 6, 10, 11, 8, 3. The file
  has the same counts.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Glyph decisions

- **ψ, not φ** (PDF 330 onward): the function ψ(t, x_1), ψ_1(t_1, t, x_1) has two arms
  open at the top around a stem that rises above them, which is the conventions file's ψ
  (zoomed at 1200 dpi, PDF 330). The curly letter of x_1 = φ(R', …), φ_1, …, φ_q (PDF 336
  on) is a different glyph: `\varphi`.
- **α** in "un nombre entier α" (PDF 331), "un tel nombre α" (PDF 332), "nombre α_2"
  (PDF 333): a rounded letter with a tail, written α. The exponents α_2, α'_2, α_ν of
  (6), (6'), (7) have the same shape.
- **β_2, β'_2**: the exponent of θ_1 in (6) and (6') (PDF 333–334). In (6') the β seems to
  carry a prime, like the α beside it (PDF 334, 900 dpi). Kept primed.

## Looks wrong in the original (kept as printed)

Each was checked on a zoom.

- PDF 335, (7), first line: the left side is θ_1 x_1 (= θ^{α_1}θ_1 x_1), without the θ that
  (4) has (θ_1θx_1). Zoomed at 600 dpi: no θ is printed.
- PDF 335, (7), last line: the two thetas on the left carry subscripts shaped like the α of
  the exponents, θ_α θ_{α−1}, not the ν of the right side (θ_{ν−1}, θ_ν). Kept as α.
  **Reviewer: check whether these are α or italic a. The sense wants ν (or ν, ν−1); the
  shape does not settle it.**
- PDF 335: R(ψ(t, θ_1^ν x_1) = R(ψ(t, x_1)): one closing parenthesis on the left.
- PDF 335: ψ(t, θ_1 x) in the run of text (x without its subscript 1).
- PDF 336: φ_2(R'_1, …, R^s, V_1): the first argument is printed R'_1, unlike the R' of
  the lines around it.
- PDF 338: λ[H(t, R', …, R^s, V_1, …, V_{q−2}V_{q−1})]: no comma between V_{q−2} and V_{q−1}.
- PDF 339: the second line of the first display begins "= [H(…" with no λ (or λ²) before
  the bracket. On PDF 338 the same line has λ.
- PDF 339: in ψ_1(t_1, t, x_1) = [t_1 − ψ(t, x_1)][t_1 − ψ_1(t, θ_1x_1] … the first factor has
  ψ, the others ψ_1, and the second factor closes with "]" and no ")".
- PDF 340: H(t, R', …, R^s, V_1, …, ω'_{q−1}V_{q−1}) in the text: the mark on ω is a slanted
  prime, clearly unlike the ν of ω^ν_{q−1} in the product just below (compared at 600
  dpi). Kept as ω'. **Reviewer: possibly a worn ν.**

## Worn or broken marks (sensible reading, with a comment in the file)

- PDF 329: the footnote mark cannot be seen anywhere (title, first line). The footnote is
  hung on "Le but du travail".
- PDF 330: f(x) = 0 with broken parentheses.
- PDF 331: λ^{n_1-1} in the first row of the array, where the minus does not show. A closing
  parenthesis after λψ(t, θx_1 is broken off. The ranges "(ν = 1, 2, 3, .." and "(ν = 1, 2, 3"
  run into the margin and their closing parentheses do not show; written
  (ν = 1, 2, 3, …) and (ν = 1, 2, 3).
- PDF 332: the subscript of θ on the left of the 1/n display is faint, read as 1. The x of
  x'' at the start of the last display is partly broken.
- PDF 333: the lone display ψ(t, θ_2θx_1) has worn parentheses and a speck after ψ.
- PDF 334: the closing parenthesis after μψ_1(t_1, t, θ_1x_1 is broken off.
- PDF 336: the equals sign in φ(…, ω_qV_q) = θφ(…) is worn to one bar.
- PDF 337: UNREADABLE right end of ψ(t, x_1) = … = H(t, R', …, R^s, V_1, …, V_{q-1}).
  Supplied as V_{q−1}) from ψ(t, x_2) = H(…, ω_{q−1}V_{q−1}) below. The range
  "ν = 1 ., p_{q−1}" is broken, read ν = 1, …, p_{q−1}.
- PDF 338–339: worn minus signs in the subscripts q−1, q−2 of the four-line displays.
- PDF 339: the accent of "quantités" does not show. The ψ at the margin of the cyclic display
  shows no subscript (written ψ). The subscript in (9) is read V_{q−3}; on PDF 340 the same
  expression prints V_{q−3} clearly.
- PDF 340: the upper limit of ∏ prints p, a subscript q, and a raised 1, with no sign
  visible between them. Read p_q − 1. **Reviewer: p_q − 1 or p_{q−1}? (The index set
  should match ω^ν_{q−1}, ν running over the p_{q−1} roots of unity, so p_{q−1} − 1 or
  p_{q−1} may be meant; the page shows only "p_q 1".)** The θ_1 in θ_2θ_1x_1 of the last
  display has a faint subscript.

## Other judgments

- Abel's two memoirs, named in italics in the text (PDF 329), are `pubtitle`, because the
  page sets them in italics like book titles. They get one comment saying they are not in
  this book.
- "la page 320" (PDF 338) is an `xref text="custom"` to the paragraph that holds the
  argument printed on p. 320 (it begins on p. 319, "Dans ce cas il existe donc …",
  `bendixson-1903-p-320`).
- The italic statement on PDF 335 ("Etant donnée une équation …", with system (7) and the
  paragraph "Inversement, …") is a `theorem` with no title. The end of "résoluble par
  radicaux" has no full stop on the page, and none was added.
- "c. q. f. d." (PDF 335) is kept as words at the end of its paragraph.
- "N°" in the footnote is written `N<degree/>` (PreTeXt's validation warns against the bare
  U+00B0).
- Unaccented capitals are kept as printed: "A l'aide" (PDF 333), "Etant" (PDF 335).
  "Écrivons" (PDF 337) has its accent.

## Renumbered divisions

None.

## Conventions to add

- Titles of memoirs or articles that the page sets in italics within the text: `pubtitle`
  (italic), not `articletitle` (which would add quotation marks the page does not print).
- An unindented line after a display continues the paragraph. Only an indented line starts
  a new `p`.

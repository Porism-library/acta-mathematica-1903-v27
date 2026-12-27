# Notes: hadamard-1903

Hadamard, « Deux théorèmes d'Abel sur la convergence des séries », printed pp. 177–183
(PDF 189–195); p. 184 (PDF 196) is blank.

## What was done

- Pass 1: all seven pages read on the page image with the OCR beside them; manifest in
  `manifest.md`.
- Pass 2: the whole entry in `source/entries/hadamard-1903.ptx`. Prose from the OCR checked
  against zooms (300 dpi) paragraph by paragraph; every formula read from zooms, the doubtful
  ones at 500–800 dpi. No sections (the article has none), no figures, no new macros.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, file against scan: PDF 189: 3; 190: 3; 191: 4; 192: 4; 193: 2; 194: 3;
  195: 0. Footnotes: 189: 1; 190: 2; 191: 2; 193: 2. All present.

## Structure and numbering

- The three statements printed "I.", "II.", "III." (in upright type, with no heading word) are
  `theorem` with titles I, II, III; the text cites them as "le théorème I" and "la proposition
  III" (xrefs, `text="custom"`).
- The italic restatement of III (PDF 190) is an unnumbered-in-print `proposition`; the italic
  question that follows is a `problem`, with its italic runs in `em` and the upright
  "(absolument ou non)" left plain, as the Painlevé entry did for its problem.
- Equations: (1), (2), (3), (4) are `number="yes"` (the article's run). Hand tags: (1') on PDF
  189; the repeated (2) in III, (1) and (2) in the question on PDF 190 (each `\tag{}` with its
  own id); and a second, different display labelled (4) on PDF 194
  (`hadamard-1903-eq-4-poly`). The text's later "(1)", "(2)" point to the first displays with
  those labels; "la série (4)" on PDF 194 points to the second (4), which it means.

## Unreadable places supplied (reviewer: please check)

- **PDF 191, title of Abel's *Recherches* (in the text, before footnote 1)**: the third term's
  fraction bar is not printed, and between "1" and the second "m" the page shows a small mark
  at mid-height, not the full-height ")(" that "m(m − 1)(m − 2)" would need. Transcribed as the
  page shows it, `\frac{m(m - 1 \cdot m - 2)}{1 \cdot 2 \cdot 3} x^3`, bar supplied. A reviewer
  may prefer (m − 1)(m − 2); this is the title of a work Hadamard cites, not his mathematics.
- **PDF 192, last display**: the minus, the equals sign and the three fraction bars did not
  print (light inking); supplied as
  Σ(1/ξ_{n+1} − 1/ξ_n) = Σ (ξ_n − ξ_{n+1})/(ξ_n ξ_{n+1}), which the two sides force.
- **PDF 193, display of Halphen's series**: the four fraction bars are lost, and of the second
  b's subscript only "1" shows; supplied b_{n+1}/(n+1)², matching the first bracket.
- **PDF 193, Σ a_n P_n(x)**: the upper limit is a faint stroke and the "=" of "n = 1" is lost;
  supplied ∞ and "=".

## What looks wrong in the original (kept as printed, each zoomed)

- PDF 189, Theorem I: "divergentee".
- PDF 191: "qui conduit Abel a ce résultat": "a" without the grave accent (780 dpi).
- PDF 191: italic "en méme temps", with an acute accent (800 dpi).
- PDF 192, first display: "(ξ₁ − ξ₂)t₁" as the second term, where the pattern of the sum and
  of its transform gives (ξ₂ − ξ₁)t₁ (650 dpi).

## Small marks kept at their sensible reading (no question raised)

- PDF 189, footnote: a speck before "pp."; the numeral after "tome" read I (as on PDF 191, 193).
- PDF 190: separators after ξ₀ and ξ₁ in the repeated (2) worn, read as commas; first
  subscript of the restatement's ξ₀ faint.
- PDF 194: a stray mark between "comme" and "on" (OCR "comme-on"), not a hyphen.
- PDF 195: a speck makes the first dot of "…" look like ":"; "ce cas seulement" printed tight.

## Letter shapes to check

- PDF 195: the subscript in "ξ₀, ξ₁, …, ξ_N, …" has the shape of an italic capital N (800 dpi);
  ν is not ruled out absolutely, but the glyph is as tall as the capitals.
- The function in "φ(ξ, η, ζ)" (PDF 193) is the curly φ: `\varphi` per the conventions.

## Other judgments

- Byline: "par M. Hadamard à Paris." → `<author>M. Hadamard</author>`, as job.yml and the
  placeholder have it ("M." = Monsieur), with the printed byline in a comment.
- "n°" is written "nº" (ordinal indicator), as the Painlevé entry has it; the degree sign
  draws a PreTeXt warning.
- The =|= sign (PDF 192, "lim ξ_n ≠ 0") is `\neq`.
- "1 . 2", "1 . 2 . 3" in Abel's title are `1 \cdot 2`, `1 \cdot 2 \cdot 3`.
- Titles in footnotes in `pubtitle`, also those printed letterspaced roman rather than italic
  (*Acta Mathematica*, *Vorlesungen über Zahlentheorie*, *Encyclopädie der Mathem.
  Wissenschaften*); Abel's Note title on PDF 189 is one `pubtitle` with its inner »…« as `q`.
- The theorems I–III are printed upright; PreTeXt sets them italic (typography).
- References outside the book (Abel's Theorem III of the *Recherches*, Halphen's nº 3, Acta 18)
  carry `<!-- XREF: ..., not in this book -->`. No references to other entries of the volume.

## Renumbered divisions

None.

## Conventions to add

- Superscript ordinals in French ("3e", "1e", "2e" édition): written as plain "3e" etc., since
  PreTeXt has no text superscript; a comment records it.
- "n°" (numéro): written "nº" (U+00BA), as in painleve-1903.
- Products in factorial denominators printed "1 . 2 . 3": `1 \cdot 2 \cdot 3`.

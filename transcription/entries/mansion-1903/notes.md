# Notes: mansion-1903

P. Mansion, "Sur la méthode d'Abel pour l'inversion de la première intégrale elliptique,
dans le cas où le module a une valeur imaginaire complexe", pp. 353–364 (PDF 365–376).

## What was done

- Pass 1: I read all 12 pages on the page images and in the OCR text, and wrote `manifest.md`.
- Pass 2: wrote `source/entries/mansion-1903.ptx`. The prose comes from the OCR, checked against
  zooms (300 dpi, and 600 dpi where it was doubtful). Every formula comes from the zooms.
  The figure was cropped to `assets/mansion-1903-figure-1` (PDF 370, box 132,224,148,80 pt).
- Added the macros `\sn`, `\cn`, `\dn` and `\am` (`\operatorname`) to `source/main.ptx`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 0, 3, 0, 4, 3, 3, 7, 8, 6, 6, 1, 2
  (PDF 365–376). The file has the same counts. On PDF 368 and 369 the two lines of
  "On aura …" are one `md` with two `mrow`s.

## Structure

- Articles 1–6 are `section`s (`mansion-1903-art-1` … `-art-6`). Sections 2–4 have an empty
  title, because their only heading is "Théorème I/II/III."
- Théorèmes I, II, III are `theorem`s titled I, II, III. The page prints no "Démonstration",
  so the argument follows as plain paragraphs.
- The parts I, II, … of nº 5 and nº 6 are `paragraphs` titled with the numeral
  (`mansion-1903-art-5-i` … `-art-6-v`). The text cites them as "nº 5, I", "nº 6, V", and
  those citations are xrefs to them.
- "Remarques. I. … II." in nº 4 is a `paragraphs` titled "Remarques"
  (`mansion-1903-remarques`), with "I." and "II." kept in the text. The footnote on PDF 366
  points to it ("les remarques du nº 4").
- The figure (PDF 370) stands in the middle of a sentence in the original. It is placed after
  that paragraph, with a comment. It has no number and no caption (`<caption/>`).
- Byline "par P. Mansion à Gand": the author is `P. Mansion`, and "à Gand" is in a comment.

## Equation numbering

(1)–(5) have `number="yes"`. There is no (6): the label after (5) is (7) (PDF 372, read at
600 dpi). So (7) and every later label, (8)–(15), are written with `\tag{}`, and the
references to them use `text="custom"`. The multi-line displays (8), (9), (11), (12), (14)
and (15) carry the tag on their first line.

## Unreadable or supplied (UNREADABLE comments in the file)

- **PDF 367**, "celui de 1 − k²t² sera compris entre o et −π + α": the minus sign before π
  is not inked; there is a blank space where it should be. It is supplied, because the
  preceding −π + α and the following −½π + ½α require it. **This changes the mathematics:
  please check.**
- PDF 366, second display: the right-hand radical is broken (only "√1  k' t²" can be seen),
  and the upper limit of the left integral is only a dot. Read as √(1 − k'²t²) and s, as the
  substitution s² = t²/(1 − t²) requires.
- Faint but forced readings (commented, nothing to decide): the integral z = ∫₀^φ dφ/√(1 − k²
  sin²φ) (PDF 371); the minus signs under the radicals in the long equation on PDF 370 and in
  the display of 5, II (PDF 372); the "=" of I = ∫ … (PDF 376).

## What looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 366: "en posant t₂ = [s² : (1 + s²)]". The subscript 2 is clear at 600 dpi; the
  substitution needs t².
- PDF 367: "quantitées augmentées" (sic).
- PDF 368: "Donc x croît en même que y = r sin β": the word "temps" is missing. Compare
  "en même temps que" on PDF 369.
- PDF 373: "z'i = ∫₀^s ds/(√(1+s²)√(1+k²s²))" has no factor i, which Théorème II has.
- PDF 373: "√(1 − k'² sin²ψ) = dn(z', k)": the k is not primed, though the module k' is the
  one "mis en évidence".
- PDF 373: "ou de φ de o à ½π": a curly φ, where this paragraph's variable is ψ.
- PDF 373: "croitre", without the circumflex. PDF 372 prints "croître".
- PDF 369 prints "est supérieur au module", and PDF 367 prints "supérieure": kept as each
  page has it.
- PDF 372/374: equation number (6) is missing (see above).

## Judgments for the reviewer

- PDF 371, ∫_t^T … = i∫_S^s …: on the zoom the limits are lower t, upper T (first integral)
  and lower S, upper s (second integral, upper limit faint). This agrees with the equation
  above it.
- Short radicals: nearly every radical has a bar over its first symbol only, or a broken
  bar. Each is written to the extent the mathematics requires, which is the extent seen
  where the bar is printed whole. One general comment at the head of the file says so.
  In "√(1 − t²)(m² + n²)" (PDF 368) and "√(1 + s²)(m'² + n'²)" (PDF 369) the radical covers
  1 ∓ t² or 1 + s² only, as the derivation requires; the radical's bar runs into the
  fraction bar.
- PDF 375, the addition formula: δ is set in the curled ∂-like form that conventions.md
  flags (δ / ∂). It is δ by context (S = α + β + γ + δ). In the fractions, α is set small and
  looks like an open a; it is α by context.
- PDF 373 (ψ): the stemmed glyph in u = sin ψ, dψ and cos ψ is \psi, following the
  conventions.
- "i . ∞" and "k . ∞" in (10) (PDF 374): the dot is printed on the baseline, and is written
  `i\,.\,\infty`.
- "tang ψ" (PDF 373) is written `\operatorname{tang}`.

## Conventions to add

- The abbreviation of numéro is written "nº" / "nºs" (ordinal indicator), as painleve-1903 does.
- A page range printed with a long dash (p. 404—405, pp. 90—91) is written with `<ndash/>`.
- Ordinals with a superscript in the text ("2e édition", "1ère partie") are written on the
  line, since PreTeXt has no superscript in text.
- Colon used as a division sign in the text, "(1 : √(1 − k²t²))", is kept as `:`.

## Renumbered divisions

None. The articles 1–6 keep their numbers as sections, and the parts I–V are
`paragraphs` titled with their numerals.

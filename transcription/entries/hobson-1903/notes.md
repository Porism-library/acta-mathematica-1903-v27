# Notes: hobson-1903, "On the integration of series" (E. W. Hobson)

Printed pages 209–216, PDF 221–228. The article starts at the head of p. 209 and ends partway down
p. 216, so it shares no page with stormer-1903 or burnside-1903.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 221 228`), then wrote `manifest.md`.
- Pass 2: wrote `source/entries/hobson-1903.ptx`. The prose comes from the OCR, checked against 300-dpi zooms of
  every paragraph. The OCR of the mathematics was unusable, so every formula, subscript and relation sign
  was read from the zooms, at 600 dpi where it was dense (PDF 223–227). Page comments mark printed pages 209–216.
- Figure (PDF 224): cropped with `./scan crop 224 112 196 206 90 1` → `assets/hobson-1903-figure-1.pdf/.svg`.
  I checked the crop's edges. It has no caption (`<caption/>`, with a comment) and a `description`.
  The original sets it in the middle of a paragraph (between "at every point in pp′" and "is greater than").
  PreTeXt allows no figure inside a `p`, so it follows that paragraph.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 6 displays (`md`): PDF 221: 1; PDF 222: 1 with 2 lines (the stacked s(x, y) and R(x, y)
  formulas, set as one aligned display); PDF 224: 1 (2 lines); PDF 227: 3 (2 + 1 + 2 lines). There are 2 footnotes,
  1 figure, and no numbered items, divisions or bibliography.

## Unreadable / supplied

- PDF 225, p. 213: the upper limit of the integral in "Σ∫u_n(x)dx" is only partly printed (a short stroke).
  I supplied x_1, as in the next integral, and left an `UNREADABLE` comment.

## Faint marks kept at their sensible reading (comments in the source)

- PDF 224: the minus sign in (x − δ, x + δ) is faint.
- PDF 225: the upper limit μ of the first sum in Σ₁^μ θ′ = Σ₁^μ θ − ε₂ is faint.
- PDF 225: a speck over the o of "non-uniform", which the OCR read as "uniférm".
- PDF 226: no bar is visible over y_1 in "ȳ_1, ȳ_2, …, ȳ_μ". I supplied the bar, as over ȳ_2 and ȳ_μ.
- PDF 227: a faint mark above the < in "where y < y_1". It may be part of a double bar (the inverted ≦ used on
  PDF 226), but I read it as <. **The reviewer may want to check this one, since < and ≤ differ.**

## Looks wrong in the original (kept as printed)

- PDF 223: "differ-" / "rent" across a line end, which joins to "differrent".
- PDF 224: "β_σ" twice ("β_σ at every point in pp′", "the minimum of β_σ at P"). α_σ is the function defined,
  and β(ρ) is something else.
- PDF 226: "devided".
- PDF 226: "provided y ≤ y" and "The numbers ȳ, y converge". The second letter has no bar either time
  (ȳ is presumably meant). The same happens on PDF 227 in "A, y_1, y are fixed" and "the smaller of the numbers y_1, y".
- PDF 227: in the last display, "(l − I + Στ)" has no prime (the display before it has Στ″).
- PDF 227: "choose y so that η < q/2l": by its shape the letter after "choose" is y, not η.
- PDF 226: in "l = Σ₁ t + Σ₁ θ′" both sums have the lower limit 1 and no upper limit.
- PDF 227: "|∫R(x, y)dx| through the intervals τ′" has no limits on the integral.

## Judgments for the reviewer

- **Relation signs (PDF 223–228).** The page prints ≤ in three forms: < with one bar under it (PDF 223, 224, 226),
  < with a double bar under it (≦: PDF 224, the second line of the display; PDF 226, "≤ (A+η)Σθ′"), and < with a
  double bar *over* it (an inverted ≦: PDF 226 "y ≤ ȳ", "|R(x, y)| ≤ A + η", "y ≤ y_1"; PDF 228 "y ≤ y_0").
  All mean "less than or equal to", and all are written `\leq`. Comments in the source say so.
- **χ / x (PDF 226, 227).** The sum of intervals on PDF 227 ("let χ be the sum of the latter", "χB", "Bχ",
  "χ < λ") is written χ: its shape differs from the italic x of the text. The last subscript of
  "τ_1, τ_2, …, τ_x" (PDF 226) looks like the text's italic x and is written x. It could also be χ.
- **δ (PDF 224, 226).** δ has the curled-back top that conventions.md flags (δ / ∂). It is δ by context in
  "(x − δ, x + δ)", "when δ diminishes to zero" and "Στ < I_{y_1} + δ, … δ an arbitrarily chosen positive number".
  The first and last of these have comments.
- **ε.** The page prints the rounded ε, which I wrote `\varepsilon`.
- **Σ.** The page prints a text-size Σ before τ, θ, t. I wrote it `\sum` throughout, so in displays it is larger than printed.
- **The limit "L" with "n = ∞" under it (PDF 225).** Written `\mathop{L}_{n=\infty} x_n`. The ∞ is small and poorly printed.
- **Small capitals.** Abel, Seidel, Stokes, Osgood, Baire are in ordinary case. The German words "Schwankung" and "Sprung"
  are printed upright and stay plain.
- **Paragraphing (PDF 227).** "Now it has been shewn by Osgood" starts at the margin after the display, so it
  continues the paragraph that begins "Thus the value of".
- **Title.** The original sets the title in capitals. It is written "On the integration of series", as the running head
  and the placeholder have it. The byline's "of Cambridge (England)" is kept in a comment.
- **Figure labels (PDF 224).** They are tiny and faint. I read them as O, a, p, P, m, m′, p′, b, x on the axis and X, Y inside,
  with one label at the left side of the small rectangle, perhaps η (the text says its height is η).

## Conventions to add

- ≤ in its printed forms (< over one bar, < over a double bar, a double bar over <): `\leq`.
- The rounded ε: `\varepsilon`.
- A text-size Σ used as a prefix ("Στ"): `\sum`.

## Renumbered divisions

None.

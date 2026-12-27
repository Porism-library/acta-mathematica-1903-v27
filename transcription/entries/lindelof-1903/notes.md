# Notes: lindelof-1903

Ernst Lindelöf, *Sur une formule sommatoire générale*, printed pp. 305–312 (PDF 317–324).
The entry begins at its heading on PDF 317 and ends on PDF 323; PDF 324 (p. 312) is blank.
The next entry (borel-1903) begins on PDF 325.

## What was done

- Pass 1: read every page image with `./scan pagetext 317 324`; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms; all mathematics read from
  zooms (300–600 dpi). Small capitals (Abel, Plana, Kronecker, Cauchy, Petersen,
  Mittag-Leffler, Taylor, Riemann, Bernoulli, Euler, Gram, Le Roy, Sylow-Lie) set in
  ordinary case. Guillemets » … « are `<q>`.
- Pass 3: `./scan validate` clean; every reference has its target.
- Counts: 3 sections (articles 1–3, empty titles); 4 numbered displays (1)–(4), `number="yes"`;
  15 unnumbered displays; 1 `hypothesis`; 6 `theorem`s; 1 table; 8 footnotes. Displays per
  page checked against the scan: 317: 1, 318: 3, 319: 1 (two lines), 320: 6, 321: 5,
  322: 1, 323: 1 (two lines).

## Structure (judgments to check)

- Byline: `<author>Ernst Lindelöf</author>`. The byline's "à Helsingfors" is kept only in a
  comment (PDF 317); a chapter's `author` has no place for it.
- Articles 1, 2, 3 are `section`s with `<title/>`, ids `lindelof-1903-art-1..3`. PreTeXt
  numbers them 1, 2, 3, as printed.
- PDF 318: the italic hypotheses 1°, 2° are a `hypothesis` block (with an `ol marker="1°"`).
  PreTeXt prints a heading the original does not.
- PDF 319: the italic conclusions (a)–(e) are five `theorem`s titled a … e (the text itself
  calls (c) "le théorème (c)"). The upright sentence "Ce résultat avait déjà été établi par
  M. Le Roy …", which runs on in (c)'s paragraph in the original, is a paragraph of its own
  after theorem (c). In (e) the parenthesis "(celle dont il est question dans le théorème
  (c))" is upright in the original; inside the theorem it prints italic. Its "(c)" is an
  `xref` to theorem (c) with `text="custom"`.
- PDF 319–320: the italic theorem "Supposons vérifiées les hypothèses suivantes: 1° … 2° …
  3° … Dans ces conditions …" is a single unnumbered `theorem`.
- PDF 323: the table has no caption; it is a `table` with an empty `title`. The faint vertical
  rules between some columns are left out. The headers of the 4th and 8th columns print
  the glyph of the quantity Ω (PDF 322), while the text calls the column ω: kept as Ω.
- Titles of works in the text and footnotes (all italic in the original) are `<pubtitle>`,
  memoir titles included, so that they keep their italics.
- Footnote 2 on PDF 322, "réimprimée ci-dessus, p. 289": an `xref` to the entry `gram-1903`
  with the link text "p. 289".

## Unreadable or supplied (please check)

- PDF 317, (1); PDF 318, the Taylor series; PDF 319, H(x); PDF 320, all three ζ integrals
  and the two-line display; PDF 321, R_k: the upper limit of the integral or sum prints as a
  faint small mark. Read as ∞ (the Abel–Plana integrals run from 0 to ∞). Commented.
- PDF 319, J(x) = ∫₀ φ(τ)x^τ dτ: no upper limit shows on the scan, not even a mark.
  ∞ supplied, with an `UNREADABLE` comment. **Raise:** a reviewer should confirm.
- PDF 320, second display ζ(s) = 2^{s−1}/(s−1) − 2∫…(¼+t²)^{−s/2}…: the minus sign of the
  exponent does not show (only s/2, with a gap before it; the first display shows its minus).
  The minus is supplied, with an `UNREADABLE` comment. **Raise:** it changes the formula.
- PDF 320: in the first display and in the two-line display, "ζ(s) =" prints faintly and
  broken; in the two-line display 1/2^s is faint too. Read as in (3). Fraction bars of the
  first display and of T_ν (PDF 321) do not show; the layout makes them fractions.
- PDF 323, the Ω column of the right half of the table, very faint. Kept as it shows, each
  with an `UNREADABLE` comment: y = 32 "180" and y = 38 "177" (no degree sign or minutes
  show); y = 40 "181°" (no decimal); y = 42 "2" only; y = 46 "179°.", y = 49 "−8°.",
  y = 50 "186°." (decimal figure missing); y = 48 "−5°." (stray mark before it, decimal
  illegible). **Raise:** the missing figures cannot be read from this scan.
- PDF 323, signs in the table: η(14) prints as a broken minus (dash and dot), read −0.104;
  η(49) and ξ(30) print a short faint dash, read as minus (−0.31, −0.124). **Raise η(49) and
  ξ(30)**: a sign changes the number.

## Faint marks kept at their sensible reading (no question)

- PDF 319, hypothesis 1° of the second theorem: τ ≥ 0, the bar of ≥ faint but visible at
  300 dpi (the first hypotheses on PDF 318 print τ > 0, without a bar: both as printed).
- PDF 321, C^{(4)}_{2k+2}: the opening parenthesis is broken.
- PDF 322, footnotes: the dates read "1902" (the old-style 9 is worn; OCR "1002").

## Looks wrong in the original (kept as printed)

- PDF 318, hypothesis 2°: −π/2 < ψ ≤ π/2 (strict on the left, ≤ on the right), as printed.
- PDF 322–323: the text names the table's column ω, while its header prints Ω.

## Conventions to add

- Products of the form "1 . 2 . . . (2ν − 1)" (baseline dots) written `1\cdot 2\cdots(2\nu-1)`.
- "ν^{ème}" written `\nu^{\text{ème}}`; "2^e Série" written "2e Série" (no superscript in text).
- Ranges printed with a dash (12—50, 14—14.25) are `<ndash/>` in prose and `\text{–}` in
  mathematics.
- Degrees and minutes in tables: `180^\circ\;1'`; decimal degrees as printed, `0^\circ.2`.
- "arctg" is `\operatorname{arctg}`.
- The ≤ / ≥ printed as < / > with a bar beneath: `\leq`, `\geq`.

## Renumbered divisions

None.

## Not done here

HTML and PDF builds (for the worker and reviewer), per the job.

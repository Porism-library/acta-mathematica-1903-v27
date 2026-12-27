# Notes: fredholm-1903

Ivar Fredholm, *Sur une classe d'équations fonctionnelles*, printed pages 365-390, PDF 377-402.
The entry starts at the article's heading on PDF 377 and ends with "C. Q. F. D." on PDF 402; the next
entry (abel-facsimile) begins on PDF 403.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext`); manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images, every display read from zooms
  (300-600 dpi; zooms in `zoom/`). Small capitals (Abel, Neumann, Dirichlet, Volterra, Hadamard)
  are written in ordinary case, as painleve-1903 does.
- Structure: untitled opening in `introduction`; § 1-6 as `section`s with their titles; the
  numbered paragraphs 1-18 (numbered straight through the sections) as `subsection`s with empty titles;
  the two italic statements (PDF 385, 387) as `theorem`s; three footnotes.
- Displays counted page by page against the scan: each page's count matches the file.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Renumbered divisions

PreTeXt numbers these by the chapter, not with the printed labels:

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 … § 6 | sections N.1 … N.6 (N = this chapter's number) | fredholm-1903-section-1 … -6 |
| paragraphs 1-18 (numbered straight through) | subsections N.1.1 … N.1.6 (1-6), N.2.1 … N.2.4 (7-10), N.3.1 (11), N.4.1 (12), N.5.1 (13), N.6.1 … N.6.5 (14-18) | fredholm-1903-art-1 … -18 |

The two references in the text to "§ 2" / "le paragraphe 2" (PDF 400) are `xref text="custom"` that keep
the printed words.

## Conventions to add

- **Old factorial sign** (|n, a vertical bar with an underline, PDF 379, 380, 381, 392): written `n!`
  (old sign with a modern equivalent of the same meaning).
- **Not-equal printed as = with a vertical stroke** (PDF 387): `\neq`.
- **Sign of variation** (§§ 3-4, PDF 391-394): the glyph has the curled-back ∂-like shape that the conventions
  describe for δ. Written `\delta` by context (a first variation: "la première variation", "δ log D_f").
  Conventions say δ/∂ is not settled: a reviewer should confirm. Occurrences: PDF 391 (one display),
  392 (all five displays), 393 ((18 bis)), 394 (every display but the first).
- **Subscripted equation labels** like (4₁), (5₁): `\tag{$4_1$}`, references `<xref text="custom"><m>(4_1)</m></xref>`.
- **Small "(λ = 1 … n)" side notes** at the right of a display: kept in the display after `\qquad`.

## Supplied or faint marks (sensible reading, comment in the file)

- PDF 380, last display: the factorial sign under the first n of 1/n! is worn away almost entirely (a speck at
  its lower left); read n!, like the second fraction. The faint exponent read ½ − α.
- PDF 381, fourth line of the expansion: the minus in (−1)ⁿ is worn away; supplied.
- PDF 382, third line of the first display: the leading minus and brackets of f(ξ₁, η₂) are too faint to see;
  minus supplied from the expansion on PDF 381.
- PDF 382, (4) and (5): very faint; the subscript f of D on the second lines is not visible, read D_f.
  (5) is read in the pattern of (4), as far as the marks allow; a reviewer should compare it with the
  scan at high zoom.
- PDF 386, (10): the upper limit of the sum is a blur, read n.
- PDF 388, (12) and (13): faint; sum limits read ν = 1 and n.
- PDF 399, the faint r^α · i(x₁ … y₁ …): exponent read α (the next line names α).
- PDF 400, last display: faint, read S_i S_f = S_f S_i.
- PDF 401, S_iφ₀(x) = …: the closing bracket after x is not inked (a gap where it belongs); supplied.
- PDF 397, S_k S_i = S_i S_k = S_f: the subscript is small and could be λ; read k (k(x, y) is defined on the
  line above, and PDF 400 prints S_k clearly).

## Questions for the reviewer (the reading changes the mathematics)

1. **PDF 382, label (5).** No label is visible beside the second display (only a speck where a label would
   stand). It is supplied as (5), with an UNREADABLE comment, because the text cites (5) on PDF 386 and (5₁) on
   PDF 383 as its case n = 1, and the labels then run (1) … (7) in order.
2. **PDF 388, (12).** After α(x) the page shows a single bar and then a blank before Σ. Written
   `α(x) = − Σ …`, like (13) beside it and as the derivation from (4) requires. It could be a bare "=" with
   half of it worn away.
3. **PDF 399, α or a in small type.** In the exponent λα/n − λ + 1 of the bound for i_λ, in λ > 1/(1 − α/n),
   and in n > 1/(1 − α) (PDF 397) and ν < 1/(1 − α), 1/(1 − α) − 1 < n − 1 < 1/(1 − α) (PDF 398), the
   small letter looks more like an italic a than α at this resolution. All are written α, the quantity the
   text defines; on the main line α is clear (να − ν + 1 < 0, PDF 398; 0 < α < 1). The numerators a, a_ν are
   the constant a ("il existe un nombre a").
4. **PDF 378, second "(c)".** Volterra's equation is labelled "(c)" like Fredholm's (c) on PDF 377. The glyph has
   a faint mark inside that could make it an (e), but at 600 dpi it reads (c). The text references to Volterra's
   equation on PDF 378 also read (c). Kept as (c), with an id of its own; both references point to it.

## Looks wrong in the original (kept as printed)

- PDF 379, § 1 heading: "l'équaton" (missing i), confirmed on the zoom.
- PDF 379: "un système d'équation linéaires".
- PDF 384: "Les transformations (7) forment une groupe".
- PDF 386: "Apellons"; PDF 387: "quelles que soient les coefficients".
- Equation labels (8) and (14) are never printed: (7') is followed by (9), and (13) by (15).
- PDF 382, second line of the first display: f(ξ, η₁) without a subscript on ξ.
- PDF 384, S_g S_f ψ(x) = ψ(x) (ψ, not φ): as printed.
- PDF 387: "0 si λ ≠ 0," (the sense wants λ ≠ μ).
- PDF 389, (15): the lower row reads "x, b₁ … bₙ" where the display above has "x, b₂ … bₙ".
- PDF 393: T_g T_f = S_G (S, not T).
- PDF 395, (4₁) and the recursion: integrals over τ end in "dt".
- PDF 395: "n = 2, 3, ." with a single dot.
- PDF 396, (24), and PDF 401, first display: the summation index prints n = 1 (μ = 1 in (23)).
- PDF 398: "να − ν + 1 < 0", followed by "c'est à dire tant que ν < 1/(1 − α)" (the two disagree).
- PDF 399: "prèsque"; "i_λ ne devient infini si λ > …" (no "plus"/"pas").
- PDF 401: ψ_ν (lower case) in S_fφ₀ = … and in the identity that follows, where Ψ_ν is meant.
- PDF 381, fourth line of the expansion: lower row "η₁ … η_{n−1}, ηₙ … x_ν", and the line ends in "…"
  with no sign.

## Other judgments

- PDF 386, (9): the large bracket prints as a lower-left corner before the first term and a straight bar after
  the last; set as `\biggl[ … \biggr]` over the two lines.
- PDF 391: the stacked condition 0 < (x − λ + 1 over y − ν + 1) < 1 is set with `\genfrac{}{}{0pt}{}`.
- PDF 395: (21) D_F = D_f D_g follows "on arrive au théorème" but is a plain display, not an italic
  statement, so it is kept as a display, not a `theorem`.
- The theorem on PDF 385 spans two paragraphs ("Cette fonction est donnée par l'équation: …" is also in
  italic), so both are in the statement.
- The second (4₁) (PDF 395): the reference "l'équation (4₁)" just below it points to this display.
- Stray specks read as nothing: PDF 387 "pour. qu'il" (speck after "pour"), PDF 401 "'Il s'ensuit".

## Not done here

HTML and PDF builds (done by the worker and the reviewer).

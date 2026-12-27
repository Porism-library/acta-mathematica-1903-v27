# Notes: goursat-1903

E. Goursat, *Sur un problème d'inversion résolu par Abel*, pp. 129–134 (PDF 141–146).

## What was done

- Pass 1: the five pages of text (PDF 141–145) read from the page images and OCR;
  PDF 146 (p. 134) is blank, as the survey says. Manifest in `manifest.md`.
- Pass 2: `source/entries/goursat-1903.ptx`. Prose from the OCR checked line by line on
  300-dpi zooms (the OCR of this article is poor, much of it read from the zooms
  directly); every formula from zooms (600 dpi on the faint displays of PDF 142).
- Structure: the unnumbered opening paragraphs are the chapter's `introduction`; the
  articles 1., 2., 3. are `section`s with empty titles (`goursat-1903-art-1` … `-art-3`),
  which print their numbers 1, 2, 3 as on the page.
- Equations (1)–(14) form one run, all `number="yes"` (`goursat-1903-eq-1` … `-eq-14`);
  every in-text reference "(2)", "(3)", "(1)", "(12)", "(13)" is an `xref`.
- Displays per page, checked against the file: PDF 141: 2, 142: 7, 143: 7, 144: 7, 145: 6.
- Byline "PAR E. GOURSAT à PARIS." → `<author>E. Goursat</author>`, with a comment.
- Small capitals "ABEL" written "Abel". Old-style 0 and 1 read as digits.
- Running heads, page numbers, the foot line of PDF 141 ("Acta mathematica. 27. Imprimé le
  3 janvier 1903.") and the signature "17" are left out.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added, no figures, no footnotes, no bibliography, no references to other entries.

## Faint or missing print, supplied (UNREADABLE comments in the file)

- PDF 142, display `f(ax') = ∫_0^{ax'} ψ(y)dy/(ax' − y)^{n'}`: printed very faint
  (parentheses, =, minus sign, exponent n' barely visible). Supplied as (3) with x → ax'.
- PDF 142, display `f(ax') = a^{1−n'} ∫_0^{x'} …`: the upper limit is not printed (only a
  dot). x' supplied, as the substitution requires (and as in (4)).
- PDF 143, second line of the first display, `= Γ(1−n)Γ(1−n')/Γ(2−n−n') (1−y')^{1−n−n'}`:
  faint; read as the same factor printed clearly in the next two displays.
- PDF 143, (8): lower limit 0 and the n of the exponent 1 − n are traces only; supplied.
- PDF 143, (9): lower limit 0 faint (comment only; the trace is there).
- PDF 144, (13): upper limit not printed, lower limit a trace; x and 0 supplied, as (9).
- PDF 145, last display (Abel's formula): upper limit printed broken, like an "r"; read as x.

## Specks (kept at the sensible reading, not questions)

- PDF 145, first display: a second isolated point after the final full stop; taken for a
  speck, one full stop transcribed.
- PDF 144 (x' = …) and PDF 145 (y = tx): the sign = prints heavy, like "==" in the OCR; it
  is a single =.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 143: "en prenaut les dérivées" for "prenant".
- PDF 144: "car si si l'on pose" (doubled "si").
- PDF 143: "On satisfait facilement à cette condition" follows (5) although no condition
  has been stated in the text before it (presumably that (5) reduce to an integral of ψ);
  kept as printed, nothing missing on the page.
- PDF 144: "La première intégrale" means the inner integral in x' of (10) (the one
  written second); as printed.

## Judgments for the reviewer

- PDF 141: "un mobile λ" — the letter is a Greek λ on the zoom (not italic A); kept.
- φ is the curly φ (`\varphi`), ψ is the stemmed letter (`\psi`) per the conventions;
  Γ is the italic capital gamma (`\Gamma`).
- PDF 142, (3): no punctuation after the display on the page; none added.
- PDF 144, display ψ(a) = […] sin nπ/π: no final punctuation printed; none added.
- PDF 141, (1): the bar of the radical covers a − x on the page: `\sqrt{a - x}`.

## Renumbered divisions

None (the articles 1, 2, 3 print as 1, 2, 3).

## Conventions to add

None.

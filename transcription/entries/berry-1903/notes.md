# Notes: berry-1903

Arthur Berry, "A generalisation of a theorem of M. Picard with regard to integrals of the
first kind of total differentials", printed pages 157–162, PDF 169–174.

## What was done

- Pass 1: read all six pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/berry-1903.ptx`. Prose from the OCR checked line by line against
  300-dpi zooms. Mathematics read from zooms, at 600–900 dpi where the print is faint.
  Page comments are at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, scan / file: 157: 3/3, 158: 4/4, 159: 5/5, 160: 4/4, 161: 6/6, 162: 8/8.
- No figures, no new macros, no bibliography (the references are in footnotes).

## Not settled: please check

1. **Faded inequality signs, PDF 174 (p. 162).** The print in the lower half of the page
   is faded (its "6h" reads like "oh", "9t" like "9/"). In this band five signs show as a
   plain ">" with no double bar:
   - for m = 3: "h > 2; or t > 1";
   - for m = 5: "6h + 9t > 22, 4h + 9t > 20" and the last alternative "or t > 3".
   Everywhere else on the page the same kind of statement is printed with ≧. The arithmetic
   also needs ≧: substituting m = 5 into "m(10 − 2m) + 4h + 9t ≧ 20" gives "4h + 9t ≧ 20". A speck
   is left under the first of them. I have written all five as `\geq`, each with a comment. This
   changes the mathematics, so a reviewer should confirm the reading on the scan (or a better copy).
   The clean signs "m > 2" (PDF 173) and "m > 5" (PDF 174) are plain > and are kept that way.
2. **The array (3), PDF 169.** The text cites "the determinants (3)" (PDF 171), but no label is
   printed beside the array. It is transcribed unnumbered, with `xml:id="berry-1903-eq-3"`, and the
   citation is an `xref` with `text="custom"` "(3)". Because (3) is not printed, (4)–(13) cannot be
   PreTeXt's next numbers, so they are hand-labelled with `\tag{4}` … `\tag{13}`; (1) and (2) are
   `number="yes"`.

## Faint or broken marks (kept at the sensible reading)

- PDF 169: the subscript of θ₃ in the list "θ₁, θ₂, θ₃, θ₄" is faint (it looks like 2 or 3); read as 3.
- PDF 169: a speck before "an" in "admits of an integral"; ignored.
- PDF 170: equation (4) is very faint (its label, the subscripts y, z, w and the "=" are barely visible).
  It is read as λf_x + μf_y + νf_z + ϖf_w = 0, the same as the clear line (5) below it.
- PDF 170: a speck after n′ in "on which the n′ points also lie"; ignored.
- PDF 174: after "h ≧ 2" there is a colon-like mark; written ";" (perhaps a worn semicolon or comma).
- PDF 174: a dot under "t ≧ 1" in the m = 5 line; ignored.

## Kept as printed (looks wrong in the original)

- PDF 172: "its presence effects both sides of (11)" ("effects" for "affects").
- PDF 169: the array ends with a full stop although the sentence goes on overleaf ("should vanish …").
- PDF 170: "generalize" in the text, although the title has "generalisation". Both are as printed.

## Judgments

- Byline: `<author>Arthur Berry</author>`. The place line "of CAMBRIDGE (Engl.)" is kept in a comment,
  because the chapter's `author` holds only the name.
- The italic result on PDF 172–173 ("a surface, the only singularities of which …") has no heading.
  Following the standing rule it is a `theorem` (`berry-1903-thm-1`), which begins with a small letter as printed.
  No proof follows it.
- ϖ (an ω with a bar over it) is written `\varpi`. It is a coordinate in the series λ, μ, ν, ϖ (PDF 170–171).
- The double-bar relations ≦ and ≧ are written `\leq` and `\geq` (plain, standard form). ≠ is `\neq`.
- "f_w . F" (PDF 171) keeps the printed dot: `f_w \,.\, F`.
- The entries of the arrays are printed with commas between them. These are kept in the matrices.
- Footnotes are numbered from 1 on each printed page (1 on p. 157; 1 and 2 on p. 161). PreTeXt numbers them in its own way.
- "Liouville's Journal" is a `pubtitle` as a whole. *Théorie des fonctions algébriques de deux
  variables indépendantes* and *Geometry of three Dimensions* are `pubtitle`. "Ib." is `em`, since it is italic in print.
- Printer's matter left out: the imprint lines "Acta mathematica. 27. Imprimé le 5 janvier 1903."
  (PDF 169, 173) and the signature "21" (PDF 173).
- References "§ 94", "§ 386" are to Salmon's book, outside this volume: no XREF.

## Conventions to add

- Proper names in small capitals (Abel, Picard, Liouville, Simart, Salmon) are written in ordinary
  case here, with a comment at the top of the entry. The survey allows `<sc>` or ordinary case,
  provided the whole book uses the same one. The book needs a rule.
- ≦ / ≧ (the double-bar inequality signs of the time): written `\leq` / `\geq`.
- ϖ (an ω with a bar over it): `\varpi`.

## Renumbered divisions

None (the article has no divisions).

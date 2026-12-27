# Notes: stackel-1903

P. Stäckel, "Beweis eines Satzes von Abel über die Gleichung xⁿ + yⁿ + zⁿ = 0",
printed pages 125–128, PDF 137–140. The entry fills its pages alone: it begins at the head of
PDF 137 and ends on PDF 140 with a closing rule; nothing of volterra-1903 or goursat-1903 is on them.

## What was done

- Pass 1: read the four page images beside the OCR (`./scan pagetext 137 140`); manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the images; every display read from zooms
  (300 dpi, and 600 dpi for the relation signs and the α). OCR errors corrected from the image
  (e.g. "Bezcichnen", "socben", "Kormel", "notwondig", "Hicraus", "lisst", "versehiedene", "Zabhlen", "schliesshich").
- Pass 3: `./scan validate`: clean; every reference has its target.
- Displays counted per page against the file: PDF 137: 3 (the first has two lines), PDF 138: 7, PDF 139: 9, PDF 140: 5. All match.

## Judgments for the reviewer

- **Title and byline** (PDF 137): printed in capitals; set in ordinary case, the formula in `<m>`; a Unicode
  `shorttitle` added (as gram-1903 does). Byline "von P. Stäckel in Kiel." in a comment, `<author>P. Stäckel</author>`.
- **The imprint line** at the foot of PDF 137 ("Acta mathematica. 26 bis. Imprimé le 22 octobre 1902.") is the
  journal's signature line, left out.
- **Small capitals** Abel, Holmboe (PDF 137, 140) set in ordinary case; the letter-spaced "Oeuvres" (PDF 137) is a `pubtitle`.
  The citation (Abel's letter to Holmboe, Oeuvres t. II) is outside this book: no XREF.
- **The theorem** (PDF 140): the statement "Sind x, y, z ... Relationen." is printed as an ordinary indented
  paragraph in upright type, announced as "ein Satz, der mit dem von Abel angegebenen im Wesentlichen identisch ist".
  Marked up as an unnumbered-in-print `theorem` (`stackel-1903-thm-abel`) per the standing rule; PreTeXt adds a heading
  (in the book's language, French: "Théorème"). Its "Erstens:" begins at the left margin with no indent, so it is read as
  a continuation of the same paragraph; likewise "Zweitens:" mid-line on PDF 139 and 140. "Erstens:" on PDF 138 is indented
  and begins a new paragraph.
- **α** (PDF 138, "genau α mal", k ≦ αn, k < αn, k = αn − 1, k = αn): Greek alpha by the shape at 600 dpi (crossing tail, no upright stem).
- **≦** (PDF 138, k ≦ αn): printed as less-than over a double bar; written `\leqq`, as fredholm-1903 and painleve-1903 do.
- **≷** (PDF 138, "für p ≷ n"): greater-than over less-than at 600 dpi; written `\gtrless`.
- **Low multiplication dot** ("uv . (u + v)", "u . u'", "(−1)^{…} . n"): kept as a period, written `\,.\,`. No other entry
  set a precedent.
- **"mod."** kept with its period: `(\text{mod.}\ (u + v)^2)`.
- **n^te** (PDF 138, "als n^te Potenz"): written `<m>n^{\text{te}}</m>`, the superscript ordinal as printed.
- **"Grenze für x = 0"** (PDF 137): printed with "=", kept.

## Faint print (kept at the sensible reading, with comments in the file)

- PDF 137, the display A_{(n−1)/2} = (−1)^{(n−1)/2} . n: the minus signs of both n−1 and the parentheses round −1 are
  broken; read as in the congruence that follows.
- PDF 138, last display x = u . u': very faint; read as in the parallel formulas on PDF 139 and 140.
- PDF 139, x + y = n^{n−1}wⁿ: the minus of the exponent is faint.
- PDF 140, second-case y: a speck after the denominator 2; not a mark of the text.

## What looks wrong in the original

Nothing found; all four pages read as mathematically consistent.

## Unreadable

Nothing.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- **≦**: `\leqq` (already the practice in fredholm-1903 and painleve-1903).
- **≷**: `\gtrless`.
- **Low multiplication dot** between factors (German entries): a period, `\,.\,`.
- **Language**: this entry is German in a book whose `xml:lang` is fr-FR; no `xml:lang` was set on the chapter (no
  other entry does so). A reviewer may want to decide this book-wide, since PreTeXt's generated words (the theorem's heading)
  come out in French.

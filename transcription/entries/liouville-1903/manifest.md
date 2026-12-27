# Manifest: liouville-1903

R. Liouville, *Sur une équation différentielle du premier ordre*, Acta mathematica 27 (1903),
printed pages 55–78 = PDF 67–90. Root element `chapter`, id `liouville-1903`.

## 1. Front matter

- Title (PDF 67), in capitals: "SUR UNE ÉQUATION DIFFÉRENTIELLE DU PREMIER ORDRE".
- Byline: "PAR R. LIOUVILLE À PARIS" → `<author>R. Liouville</author>`; place kept in a comment.
- No abstract, keywords or date at the head. Imprint lines at the feet of PDF 67, 69, 77, 85
  ("Acta mathematica. 26 bis. Imprimé le ...") and sheet signatures: printer's matter, left out.
- Closing dateline (PDF 90): "St Mandé, le 30 décembre 1901." kept as a last paragraph.

## 2. Divisions

| printed | PDF | element | id |
|---|---|---|---|
| (untitled opening) | 67–68 | `introduction` | — |
| § 1. Invariants et forme canonique | 68–71 | `section` | liouville-1903-sec-1 |
| § 2. Cas d'intégration | 71–75 | `section` | liouville-1903-sec-2 |
| § 3. Examen d'une équation particulière, admettant une transformation rationnelle en elle-même, mais aucune intégrale algébrique | 75–84 | `section` | liouville-1903-sec-3 |
| § 4. Nouvelles intégrations. — Liens qui existent, entre les équations différentielles proposées et certains systèmes linéaires | 84–90 | `section` | liouville-1903-sec-4 |

Section numbers 1–4 match PreTeXt's; nothing renumbered.

## 3. Numbered items

Equations (1)–(95), at the left margin, one run for the whole article. Irregularities:

- (1) printed twice (PDF 67): second is `liouville-1903-eq-1b`, `\tag{1}`.
- (2') (PDF 68): `liouville-1903-eq-2p`.
- (2) printed again where (5) is expected (PDF 69): `liouville-1903-eq-2b`, `\tag{2}`. No (5) anywhere.
- (23): label broken, read from sequence (PDF 72).
- (11) printed where (31) is expected (PDF 74): `liouville-1903-eq-31`, `\tag{11}`.
- (32): label illegible, read from sequence (PDF 74).
- (36') (PDF 78): `liouville-1903-eq-36p`.

Numbering: (1)–(4) are the next numbers in the run → `number="yes"`; from (6) on the run
is broken (no (5)), so every later label is written by hand (`\tag{N}`), ids
`liouville-1903-eq-N`.

Unnumbered blocks:
- Theorem set in italics without a heading (PDF 76): `theorem` `liouville-1903-theorem-transformation`.
- Proposition printed between guillemets (PDF 83): `proposition` `liouville-1903-proposition-second-order`.

No figures, tables or footnotes.

## 4. Numbering scheme

Journal volume, `porism.numbering="article"`; equation numbers as printed (see 3).

## 5. Macros and notation

No new macros. Notation: z^{(i.k)} with a full point between indices; p_{k.i}, R_{3.0},
S_{0.2}, ρ_{1.1} likewise; sums under (i+k ≦ 2), written \leq.

## 6. Bibliography

None as a list. Citations in the text: Abel, *Oeuvres* t. 2 n° 5; Comptes Rendus 6 sept. 1886,
12 sept. 1887; Appell, *Sur les invariants de quelques équations différentielles*, Journal de
Mathématiques t. 5 1889; Liouville, *Sur les invariants de certaines équations différentielles*,
Journal de l'Ecole Polytechnique 59 cahier 1890. Marked `pubtitle`/`articletitle` inline.

## 7. Figures and tables

None.

## 8. Render risks

`vmatrix` (89); `\left|...\right.` and `\left\lbrace...\right.` with `gathered` (20, 77–80, 83, 86);
multi-line `md alignment="gather"` with a `\tag` on one line (61, 62, 82, 84).

## 9. Unreadable

PDF 72 label (23); PDF 74 display (32) (sign and fraction bar not printed); PDF 79 (57) the "=";
PDF 81 (67) the "=" and faint signs; PDF 82 multiplier display exponent. Details in notes.md.

## 10. Looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1903 article).

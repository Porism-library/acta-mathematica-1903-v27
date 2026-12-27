# Manifest: borel-1903

Émile Borel, « Sur les périodes des intégrales abéliennes et sur un nouveau problème très
général », Acta mathematica 27, printed pages 313–316, PDF pages 325–328.

## 1. Front matter

- Title (PDF 325), in capitals: SUR LES PÉRIODES DES INTÉGRALES ABÉLIENNES ET SUR UN NOUVEAU
  PROBLÈME TRÈS GÉNÉRAL. Set in ordinary case, with the accents the capitals print.
- Byline: PAR EMILE BOREL À PARIS. → `<author>Emile Borel</author>` (no accent on the É, as printed).
- Date at the end (PDF 328): « Paris, janvier 1902. » Kept as a closing paragraph.
- No abstract, keywords, acknowledgements.

## 2. Divisions

Six numbered articles 1.–6., no titles. Each is a `section` with `<title/>`:

| printed | id | PDF |
|---|---|---|
| 1. | borel-1903-art-1 | 325 |
| 2. | borel-1903-art-2 | 325–326 |
| 3. | borel-1903-art-3 | 326–327 |
| 4. | borel-1903-art-4 | 327 |
| 5. | borel-1903-art-5 | 327–328 |
| 6. | borel-1903-art-6 | 328 |

## 3. Numbered items

| printed | what | PDF | id |
|---|---|---|---|
| (1) | m₁ω₁ + … + m_qω_q = 0 | 326 | borel-1903-eq-1 (number="yes") |
| (2) | A < φ(N) | 327 | borel-1903-eq-2 (number="yes") |
| (3) | m₁ω₁ + … + m_qω_q | 327 | borel-1903-eq-3 (number="yes") |

Unnumbered displays: elliptic integral (PDF 326), A = m₁² + … + m_q² (PDF 326), the
footnote's two integrals for π and 1 (PDF 326), |m₁ω₁ + … + m_qω_q| ≧ ψ(N) (PDF 327).

Display count: PDF 325: 0; PDF 326: 3 in text + 1 in footnote; PDF 327: 3; PDF 328: 0.

No theorem-like blocks.

## 4. Numbering

Journal volume, `porism.numbering="article"`: (1), (2), (3) are the article's run, so
`number="yes"`.

## 5. Macros and notation

None needed. φ is the curly \varphi; ψ the stemmed \psi (conventions). ≧ is \geqq.

## 6. Bibliography

None; two footnote citations (Jordan, *Cours d'Analyse*; *Comptes rendus* t. CXXVIII) and
Painlevé's *Leçons de Stockholm*, kept in footnotes with `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

None beyond \geqq (amssymb, standard in PreTeXt).

## 9. Unreadable

- PDF 326, footnote 1: lower limit of ∫ in π = 2∫ dx/√(1−x²) shows nothing; the upper limit 1
  is printed. Supplied 0 (forced by the mathematics) with an UNREADABLE comment.
- PDF 326, footnote 1: the upper limit e of 1 = ∫ dx/x is a worn fragment; supplied e.
- PDF 326, p. 314 line « ω₁, ω₂, …, ω_q, il y »: subscript q worn to a stroke; read q.

## 10. Looks wrong in the original (kept)

- PDF 327: « ω₁, ω₂, …; ω_q » with a semicolon after the dots (italic statement).
- PDF 327: « il n'y a doute que si l'on trouve » (no « de »).
- PDF 328: « au cas on l'on adjoint » (« on » for « où »).
- PDF 327: italic « reconnaitre » without circumflex (roman « reconnaître » a few lines
  above has it).

## 11. Judgments

- The ball terminals of the old integral sign look like dot limits; the elliptic integral
  on PDF 326 is read as having no limits.
- Ordinal « 2^me » in footnote 2 (PDF 326) as `<m>2^{\text{me}}</m>`, following Painlevé's
  `(n + 1)^{\text{e}}`.

- The footnote's displayed integrals (PDF 326) are an inline `<m>\displaystyle …</m>`:
  PreTeXt's `fn` admits no `md`.

## 12. Advice for the authors

None.

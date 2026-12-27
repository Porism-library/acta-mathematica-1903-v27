# Notes: volterra-1903

Vito Volterra, *Sur la stratification d'une masse fluide en équilibre*, printed pages 105–124
(PDF 117–136). The whole entry is transcribed in `source/entries/volterra-1903.ptx`, from the
heading on PDF 117 to the end of PDF 136. The next entry (stackel-1903) begins on PDF 137.
`./scan validate` is clean, and every reference has its target.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 117 136`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against the page at 300 dpi; all mathematics read from
  zooms (300–900 dpi; about 120 zooms in `zoom/`). Small capitals (Abel, Liouville, Sonine,
  Mac-Laurin, Jacobi, Henry, Poincaré, Crelle, Poisson) are written in ordinary case.
- Pass 3: `./scan validate` clean.
- Displays per page (page / PDF: count in the original = count in the file): 108/120: 5;
  109/121: 5; 110/122: 7; 111/123: 8; 112/124: 6; 113/125: 8; 114/126: 3; 115/127: 6;
  116/128: 6; 117/129: 7; 118/130: 5; 119/131: 8; 120/132: 2; 122/134: 5; 123/135: 2;
  124/136: 2. Pages 105–107, 121 have none. Lines set one under another as a single group
  (the two x², y² lines, Δh and Δ²h, the ∂H block, the two-line displays on PDF 124, the
  two lines of (4) on PDF 129, the two-line display on PDF 131, the long expression on
  PDF 136) are each one `md` with one `mrow` per line.

## Structure and judgments

- **Opening articles 1 and 2** (PDF 117–119) come before § I. PreTeXt allows neither a
  division nor `paragraphs` in an `introduction`, and making them sections would push
  I–III to sections 3–5. So they are ordinary paragraphs in the chapter's `introduction`
  that begin with the printed numbers as text, "1." and "2." (ids `volterra-1903-intro-1`,
  `-intro-2`). Nothing in the article refers to them. **Reviewer: check this choice.**
- Sections I, II, III are `section`s with empty titles. Their articles 1, 2, … are
  `subsection`s with empty titles (like koch-1903). The four Notes at the end are sections
  titled "Note Ière" … "Note IVème" (the "ère"/"ème" are superscripts on the page).
- Equations are numbered afresh in each Roman section, with letters (A), (B) across the
  article, so every label is hand-written with `\tag`. Labels with a subscript are written
  `\tag{$6_{\mathrm{a}}$}`, `\tag{$4_1$}`. Primes are apostrophes: `\tag{6'}`, `\tag{4'''}`.
  References to subscripted labels are `xref text="custom"` holding `<m>`, e.g.
  `(<m>6_{\mathrm{a}}</m>)`.
- The text calls the Roman sections "§", "Article" or "Art.": "le premier §", "au 1er §",
  "du 1er Article", "(Art. 1er)", "l'Art. précédant", "l'Art. II". Each is an `xref` to the
  section, with the printed words as its text.
- Footnotes whose text is printed as several paragraphs (PDF 117, 118) run on in one `fn`.
  Each place has a comment.
- The italic statement in Note III (PDF 135) is a `theorem` with no title.
- The cases list at the end of § I, 4 (PDF 122), "1er cas a = b ≷ c / 2ème cas a ≷ b", is
  a two-line display with `\text{...}` for the words.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | section 1 | volterra-1903-sec-I |
| II. | section 2 | volterra-1903-sec-II |
| III. | section 3 | volterra-1903-sec-III |
| Note Ière | section 4 | volterra-1903-note-1 |
| Note IIème | section 5 | volterra-1903-note-2 |
| Note IIIème | section 6 | volterra-1903-note-3 |
| Note IVème | section 7 | volterra-1903-note-4 |
| articles I.1–4, II.1–6, III.1–3 | subsections 1.1–1.4, 2.1–2.6, 3.1–3.3 | volterra-1903-sec-I-art-1 … |

## Relation signs (each read on a zoom)

- PDF 121, § I, 4: "ω ≶ 0": < over > → `\lessgtr`.
- PDF 122, cases list: both signs are faint. Read as > over < → `\gtrless` ("a = b ≷ c",
  "a ≷ b").
- PDF 128, § III, 1: "a ≶ b": < over > → `\lessgtr`.
  All three mean "≠". The two forms are kept as each place prints them. **Reviewer: the PDF
  122 signs are faint; check them.**
- PDF 127: ≦ (≤ with a double bar) is written `\leq`. The comment there records it.

## Worn or faint print: readings supplied (each has a comment in the file)

The forced readings below change nothing in the sense. Each is marked in the file and was
not a guess between alternatives.

- PDF 121, (A); PDF 122, both integrals; PDF 128, (2); PDF 129, (3): the upper limit is a
  broken ∞, written ∞.
- PDF 125, λ relations: two relation signs show one bar only; read as =.
- PDF 125, display in § II, 4: the upper limit shows only a dot (supplied as ȳ). The minus
  before ½ȳ and the = are faint. The reading −½ȳ + 3/2 ξ − εξ is the one the mathematics
  forces.
- PDF 126, art 5 display: the two = signs show one bar; read as =.
- PDF 127: in |ψ(y)|/|ψ₁| = 1 − (1 − ε)^{5/2} the parentheses, fraction bar, = and exponent
  are barely visible. In χ(1−ξ)ξ^{3/2} = … the exponents and parentheses are supplied from
  (7_c).
- PDF 129: the z exponent in Ω is worn (written 2). In (4) the second upper limit and the
  whole third integral are faint and are supplied from the first.
- PDF 130: the exponent of (b²+λ) in H is worn (written 3/2, as in (3′)). In the ∂H block,
  opening parentheses are worn away. The second upper limit of (4₁) is supplied. In f(ξ),
  "= −" is worn (supplied as in (7ₐ)). In the § III, 3 definitions the denominator of r²/a²
  and the numerator a² − c² of ε₂ are nearly gone (supplied).
- PDF 131: in Ω = ξ²/(a²u) the = is worn.
- PDF 132: the upper limit of the first display is a faint mark (supplied as u).

## Readings for a person to check (they change the mathematics)

1. **PDF 130, first line of the ∂H block**: "∂H/∂x² = ∂/∂ξ[…]". No minus sign is visible
   after the =, where the ∂H/∂y² and ∂H/∂z² lines (and both lines on PDF 124) print
   "= −∂/∂ξ". Transcribed without the minus, as the page shows it. It may be worn away.
2. **PDF 125, θ relation**: printed θ = a²y/ξ² (fraction bar invisible, superscripts worn;
   the a superscript could be 2 or 3). From (4), θ should be ξ²/(a²y), which is what
   PDF 131 prints for the analogous Ω = ξ²/(a²u). Transcribed as the page shows it.
3. **PDF 131, upper limit of (6)**: the faint glyph looks like ȳ rather than ū. Transcribed
   ȳ; probably ū is meant.
4. **PDF 126, upper limits of the first display and of (8)**: printed y. A bar (ȳ) may be
   worn away. Transcribed y.
5. **PDF 124, second two-line display**: the last factor is printed 1/((a²+λ)^{5/2}θ), the
   same as in the first display. Transcribed as printed.

## What looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 121, μ and h for a = b = c: both numerators read x² + y² + x² (the third term is
  clearly x, with no z shape). The next line has x² + y² + z².
- PDF 122: the constant is printed π²a²c (and then −π²c, π²cρ = χ), where (A) gives πa²c.
- PDF 125, text: "(6ª)" with the letter as a superscript, for (6ₐ). Kept as `6^{\mathrm{a}}`.
- PDF 131, long display: the integrand has χ(ξ) where (4′)–(4‴) have ψ(ξ).
- PDF 136: x₀/α = y₀/β = x₀/γ (the third numerator is x₀, not z₀).
- Spellings as printed: "Ecrivons" (no accent), "l'éllipsoïde" (PDF 121, 123), "déja",
  "verifiée" (PDF 121), "Leurs succès ressort", "bien d'applications", "fontions"
  (PDF 132), "l'Art. précédant", "une axe", "une troisième ellipsoïde … égale", "Resolution"
  (no accent, PDF 117 fn), "jusqu'à l'année 1884 M. Sonine a donné" (no "où"), "l'axe de
  rotation M′" (PDF 133).

## Letters

- α (Note IV, PDF 135–136): direction cosines α, β, γ. The denominators have α's closed
  bowl and tail.
- ∂ (PDF 123 onward): the partial-derivative glyph is read as ∂ by context. The
  conventions file leaves δ/∂ unsettled. No δ appears in this article.
- ε, ε₁, ε₂ written `\varepsilon`. Ω (capital omega, PDF 129–131) written `\Omega`.
- Superscript 2 in this font often looks like a 3 at 150 dpi (e.g. "r²/b²" on PDF 128). It
  was read at 750 dpi and is the same glyph as the other 2s. "a³ y^{3/2}" in (7_b) is a real 3.

## Conventions to add

- Equation labels with a subscript: `\tag{$6_{\mathrm{a}}$}`, and references to them as
  `xref text="custom"` holding `(<m>6_{\mathrm{a}}</m>)`.
- ≶ and ≷ printed for "≠": `\lessgtr` / `\gtrless`, as each place prints it.
- ≦ is written `\leq`.
- Numbered articles before the first section of an article, when there is no room for a
  division: the number kept as text at the start of the paragraph (see above). This needs
  a reviewer's decision for the book.

## Macros

None added.

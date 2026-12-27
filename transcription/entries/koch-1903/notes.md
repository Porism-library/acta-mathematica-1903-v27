# Notes: koch-1903

Helge von Koch, *Sur le prolongement analytique d'une série de Taylor*, pp. 79–104 (PDF 91–116).

## What was done

- Pass 1: read all 26 pages from the page images, with the OCR text (`./scan pagetext`) beside them;
  manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms; all mathematics read from zooms
  (300 dpi, and 600–1000 dpi for faint places). The written file is `source/entries/koch-1903.ptx`.
  Displays were counted page by page against the scan, and the counts match (the three
  formulas the footnote on p. 95 sets as displays are inline: see below).
- Pass 3: `./scan validate`: clean, every reference has a target.
- No macros were added to `main.ptx`. No figures.

## Structure

Introduction (pp. 79–80) → chapter `introduction`; § 1–§ 4 → sections 1–4 (`koch-1903-sec-N`);
articles 1–17, numbered through the paper → subsections with empty titles (`koch-1903-art-N`);
the closing unnumbered paragraphs after art. 17 (p. 104) → `conclusion` of section 4.
Théorèmes I–V → `theorem` with the numeral as `title`. Unheaded italic statements: the question on
p. 80 → `question`; the result on p. 80 and the statement in art. 15 (p. 100) → `theorem`; "Former …"
(pp. 93, 104) → `problem`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1–§ 4 | sections 1–4 (same numbers) | koch-1903-sec-1 … -sec-4 |
| articles 1–6 (n:os, numbered through the paper) | subsections 1.1–1.6 | koch-1903-art-1 … -art-6 |
| articles 7–8 | subsections 2.1–2.2 | koch-1903-art-7, -art-8 |
| articles 9–15 | subsections 3.1–3.7 | koch-1903-art-9 … -art-15 |
| articles 16–17 | subsections 4.1–4.2 | koch-1903-art-16, -art-17 |

(With `porism.section-number = printed` the `-art-N` ids show "§ N".) Every reference to an article
("n:o 6", "n:o 10", "n:o 12", "n:o 16") is an `xref` with the printed number as custom text.

## Judgments for the reviewer (with PDF pages)

1. **Equation labels are all hand-written** (`\tag{2}` … `\tag{46}`). The first display of art. 1
   (PDF 92, lim x^s e^{-x^s}) shows no label: the display is very faint, and at 600 dpi there is nothing
   where "(1)" would stand. Since the run then begins at (2), `number="yes"` would misnumber every
   display, so each label is a hand tag and each reference an `xref` with `text="custom"`. If a reviewer
   decides (1) was printed and lost, it could be supplied there, and the tags could become `number="yes"`.
2. **Exponent of s read as s^s** (PDF 100 "m > s^s" and the upper limit of (20) on PDF 101; PDF 110 "m > s^s"
   and the upper limit of (35); PDF 111 two upper limits, very faint). The exponent is a tiny glyph. At
   1000 dpi on PDF 110 it looks like an italic superscript s. On PDF 100 it could also be read as a 4. The
   argument (m! must outgrow ρ^{-ms}) needs s^s, and the same glyph appears in all these places.
   **A reviewer should check PDF 100.**
3. **Factorials supplied in (18)** (PDF 100): the fraction bars and the factorial angle signs under m and
   m − 1 are too faint to see. They are supplied as the same display on PDF 110 prints them clearly
   (Ge/|m, Gs/|m−1). Also supplied: **m!** in "Or, m! étant d'un ordre de grandeur supérieur à celui de m^m e^{-m}"
   (PDF 100). Nothing but "m" is visible there, but the sentence needs the factorial. UNREADABLE comments are in the file.
4. **K > |x| ≧ ρ** (PDF 98): the second relation is faint, a > with a broken stroke under it. It is read as ≧
   (compare (10), |x| ≧ ρ). **A reviewer should check it**: it could be a plain >.
5. **E(x, s) = x^σ e^{-x^τ}** (PDF 93): the exponent of e is not printed (two specks only). It is supplied from
   the series E(x/z, s) = (x/z)^σ − (1/1!)(x/z)^{σ+τ} + … on PDF 97 and the footnote on PDF 115 (x^{s²}e^{-x^s}).
6. Other faint places supplied with comments: PDF 95 "0, x, a_k (k = 1, 2, …, m)"; PDF 96 the display
   ∫_(0) = 2πi[…]_{z^{-1}}; PDF 99 Ass. 1/(1−z) = (1 − e z^{s²} e^{-z^s})/(1−z); PDF 100 the numerator of Ass. 1/(a−z)
   and the exponent s of (z/a) in the next display; PDF 102 last subscript m of a_1, …, a_m (Théorème III);
   PDF 105 the minus signs of (23) (from (39), PDF 112); PDF 108 the upper limit ∞ in Ass. f_1(u).
   Faint subscripts "s = ∞", "β = 1" under lim are written in full throughout, with comments where they barely show.
7. **[F(z)]_{z^{-1}}** in the prose of PDF 96: there the z^{-1} after the bracket sits nearly on the line.
   It is written as a subscript, as in the two displays that follow.
8. **Footnote on PDF 107** (p. 95, "En posant …"): it sets three formulas as displays, but `fn` admits no
   `md` (validation refuses it), so they are inline `<m>`. Footnotes of two paragraphs (PDF 91 notes 1 and 3)
   run on as one, since `fn` holds no paragraphs.
9. Théorème III (PDF 102) is set in roman type in the original, the other theorems in italics. It is still a
   `theorem`, so PreTeXt prints it in italics.
10. "fonction génératrice" (PDF 105): the opening guillemet is printed and the closing one is not (end of the
    line). It is set as `<q>`.
11. In the statement on PDF 92, "en tout point de L où f(x) est holomorphe": x as printed (the rest has z).
12. Letters a / α: α is the order of the pole (A_α, B_α, "α étant l'ordre"), read by shape and by the text,
    which names α. Everywhere else the letter is a. θ in l_θ, P_θ (PDF 103–104); θ_k (PDF 114).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 94: G_k(1/(z − a_k)) "désignant un polynôme en 1/(x − a_k)", where you would expect z.
- PDF 96: "remarquons q'on peut écrire".
- PDF 99: Ass.(K_1 f_1 + … + K_m f_m) = Σ_{ν=1}^{n} K_ν Ass. f_ν: upper limit n, not m.
- PDF 100: d^k/dx^k in the two displays Ass. 1/(1−z)^{k+1} and Ass. 1/(a−z)^{k+1}, where the variable is z.
- PDF 100: |c_0 + c_1 x + . . c_{ss+νs−1} x^{…}| has no + before the last term.
- PDF 103: "respectivement egaux" without the accent; PDF 104 "une valeur déterminé θ".
- PDF 106: "le contour S" (no subscript β) for β = 0.
- PDF 109: "Soit x en point régulier" (for "un").
- PDF 110: "Il résulte alors des formules (32) et (35)": (36) is the inequality meant.
- PDF 111: "Soit d'autré part" (an accent is clearly printed).
- PDF 111: "le nombre B (n:o 10) tend vers l'unité": B as printed (the text moves β to 1).
- PDF 97: in |c_ν| < gρ^{-ν} the c is upright (wrong font). It is written as the italic c_ν.

## Conventions to add

- ≦, ≧ (printed with a double bar beneath) → `\leq`, `\geq` (the plain form, by the standing rule; note that
  `painleve-1903` uses `\geqq`, so the book should choose one).
- =|= (an equals sign with a vertical stroke) → `\neq`.
- Old factorial sign (angle |ν, |m−1) → `\nu!`, `(m-1)!`.
- Fraktur 𝔓 (Taylor series 𝔓(z|a)) → `\mathfrak{P}`; the vertical bar in 𝔓(z|a) → `\mid`.
- Koch's operator *Ass.* → `\mathit{Ass.}\,`.
- The ordinals "1°", "2°" in prose → `1<degree/>` (validation-plus asks for `<degree/>`).
- A segment written "0 — 1", "a — x" in prose → `<m>0</m><ndash/><m>1</m>`.
- Two dots ". ." and three dots ". . ." in formulas → `\ldots` both.

## Not settled

Nothing is left unreadable without a supplied reading. Items 1–4 above are the readings that most need a
person's eye.

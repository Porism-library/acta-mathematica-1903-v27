# Notes: stormer-1903

Carl Störmer, « Quelques propriétés arithmétiques des intégrales elliptiques et leurs
applications à la théorie des fonctions entières transcendantes », printed pp. 185–208
(PDF 197–220). Transcribed into `source/entries/stormer-1903.ptx`.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 197 220`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against 300-dpi zooms of the page;
  all mathematics read from zooms (600 dpi where dense or worn). Zooms are in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays counted
  page by page against the scan: they agree on every page (24 pages, 111 displays).
- The entry runs from the title on PDF 197 to the end of p. 208 (PDF 220); Hobson's
  article begins on PDF 221. Running heads, page numbers and the imprint lines at the
  foot of pp. 185, 193, 201 ("Acta mathematica. 27. Imprimé le …") are left out.

## Structure

- Title (printed in capitals) and `<author>Carl Störmer</author>`; "à Christiania" in a
  comment.
- The unnumbered opening (PDF 197–199) is the chapter's `introduction`.
- Sections 1–5 as printed, ids `stormer-1903-sec-1` … `-sec-5`. Titles without the final
  period.
- Footnotes are `fn` at their marks, each with an `Original: footnote N, page P` comment.
  Journal and book titles in footnotes are `pubtitle` (also where the page sets them in
  roman: *Journal de Crelle*, *Annales de l'École Normale*, *Comptes Rendus*), article titles
  `articletitle`.
- Borel's quotation (PDF 214), printed between guillemets » … «, is `<q>` in its own
  paragraph (no display inside), per the conventions.

## Judgments a reviewer should check

1. **Block numbering (PDF 203–220).** The article prints Théorème 1–4 and Corollaire 1–3,
   and also sets two unheaded italic statements (PDF 203, the bound for ℘(nu); PDF 207–208,
   the sin u analogue of Théorème 1). Following the standing rule, the unheaded statements
   are `theorem` blocks too. All blocks share PreTeXt's one counter, so the build numbers
   them 1 (unheaded), 2 (Théorème 1), 3 (unheaded), 4 (Th. 2), 5 (Th. 3), 6 (Cor. 1),
   7 (Cor. 2), 8 (Th. 4), 9 (Cor. 3). The printed label of each is in its `Original`
   comment, and every reference in the text is an `xref` with `text="custom"` and the
   printed label ("le théorème I", "le corollaire 2"). The porism XSL can give a block its
   printed number only when its title is a Roman numeral, so these Arabic numbers could
   not be kept. A reviewer may want an XSL rule for Arabic numeral titles; see
   "Conventions to add".
2. **Equations.** (1)–(29) use `number="yes"`. (30,1), (30,2) are hand labels, so (31)–(38)
   are hand-tagged as well (otherwise the counter would print 30 for (31)). References to
   them are `xref text="custom"`.
3. **Corollary 3's list (PDF 220)** is `<ol marker="1°">`; the later 5°, 6° (in prose) are a
   `<ul marker="">` with the numerals typed (`5<degree/>`), since PreTeXt lists cannot
   start at 5. Théorème 4's A., B., C. is `<ol marker="A.">`.
4. **The run-in cases 1°., 2°., 3°. of section 5 (PDF 218–219)** are kept as plain
   paragraphs that begin with the numeral, with the italic words as `em`.
5. **"v" in (16) (PDF 205)**: the last line reads (i = 1, 2, 3, …, v). Zoomed at 600 dpi,
   the glyph is a rounded italic v with a curl, unlike the pointed ν of u_ν on the same
   page. Transcribed v, though ν is surely meant. **Reviewer: v or ν?**
6. **N^{(r)}_{r−1} (PDF 205, text after (16))**: the superscript reads (r) at 600 dpi;
   (i) or (ν) would be expected. Kept (r).
7. **R_μ (PDF 206)**: the subscript of R in "soit R_μ" and in |A| < 1 + R/|R_μ| is small and
   worn. It looks like μ (u with a descender at the left). It could be another letter.
   **Reviewer: check.**
8. **Italic p for ℘ (PDF 201, 203)**: the heading of section 2 prints |p(nu)| and p(u). The
   second display of the unheaded theorem on PDF 203 prints |p(nu)|, and the text after (11)
   prints "de p(u)". All are kept as printed, with comments. Since p = ℘(u) is the author's
   abbreviation (PDF 199), p(nu) may be a slip for ℘(nu).
9. **≦ and ≧**: printed as < or > with one or two bars above (PDF 200 "n ≦ 2^m + 3",
   PDF 201 (5), PDF 202 "≧ 1"). Written `\leq`, `\geq`.
10. **The tilde of ω̃ (PDF 215–219)** sometimes prints as a straight bar (2ω̄₁ in "Posons
    2ω̃₁ = μ + iν", in the quotient on PDF 216 and elsewhere). It is the same quantity, so
    it is written `\tilde{\omega}` throughout (comment at PDF 215).
11. **Weierstrass σ**: printed with the archaic glyph ϭ, except "σ_{(2)}(2ω̃_1)" at the top of
    PDF 219, which uses an ordinary σ. Written `\sigma` throughout.
12. **The sign in the quotient display (PDF 216)** prints as a single bar, like a minus.
    Read =, as "le quotient" and the sense require (comment). This changes the
    mathematics if read otherwise, so a reviewer should look.
13. **F'' (PDF 216, after (35))**: the F shows two primes and a speck that may be a third.
    Read F'', as in (30,2).

## Unreadable or worn places (supplied or left blank)

Each one has an `UNREADABLE` comment in the file.

- PDF 200, (4): the subscript of the last τ is broken ("n +" only). Supplied n+3, which
  follows from replacing n by n+1 in τ_{2n+1} < λτ⁴_{n+2}.
- PDF 201, first display "τ_n < τ_{2^m+3}": badly worn. The relation shows as <, though
  a bar above it, as in (5), may be lost. The subscript 2^m+3 is supplied from
  n ≦ 2^m + 3.
- PDF 202, 1/U_n = U_n^{(1)}·U_n^{(2)}…U_n^{(r−1)} / (U_n·U_n^{(1)}…U_n^{(r−1)}): faint. The
  bars and several superscripts are barely or not visible. Read from the traces and from
  "le dénominateur est la norme de U_n".
- PDF 206, |R'_s| > e^{…}: the exponent is worn away. **Left blank** (`e^{\qquad}`).
- PDF 208, u = ∫ dy/√(4y³ − g₂y − g₃): the limits are worn. Supplied z (lower) and ∞
  (upper) from "allant du point z à l'infini".
- PDF 208, the sum U = n₁∫ + …: the limits are worn. Supplied z_i, z'_i from (24).
- PDF 208, the line "où R = 4z³ − g₂z − g₃": worn. Supplied from Théorème 2 (PDF 209).
- PDF 209, u_i = ∫ dz/√R, u'_i = ∫ dz/√R: the limits are worn. Supplied z_i (or z'_i) to ∞,
  which U = n₁u₁ − n₁u'₁ + … requires.
- PDF 209, the sum in Théorème 2: the limits are worn. Supplied from (24).
- PDF 210, (25): the limits, parts of √(1 − z²) and the exponent are faint. The limits
  are supplied as in (24). The radicand comes from the traces and the legible third
  term. The exponent −λn comes from the traces and from the text, as in (22). **Reviewer:
  the exponent is the least certain part.**
- PDF 212, the continued fraction: faint. Read a₀, a₁, a₂, a_n.
- PDF 217, |e^{2η̃₁ω̃₁ + 2η̃₁ε}| > e^{−K'·|2ω̃₂|²}: badly worn. The left exponent is supplied
  from the formula above it. The right one is supplied from the traces and "K' étant
  indépendant", on the pattern of (34). **Reviewer: check.**
- PDF 218, ε' > e^{−θ(m)}: the exponent is worn. Supplied from the condition just above.
- PDF 218, last display |σ_{(1)}(2ω̃₂)| > e^{…}: the exponent is worn away (traces of an H
  and a parenthesis). **Left blank.**

Faint marks kept at their sensible reading, with comments: the dash in "p. 138–141"
(PDF 197), the minus in 2n−1 (PDF 200), the λ' of (9) that prints like x' (PDF 203), the
subscript n₁ of the first P (PDF 204), the exponent 2 in (35) (PDF 216), and the fraction
ω'₁/ω₁ (PDF 217). Stray specks after "on aura" (PDF 207) and before "Par ces calculs"
(PDF 219) are not transcribed.

## What looks wrong in the original (kept as printed)

- PDF 199, ψ₄: the bracket opened after −p' is never closed. The term 2g₂g₃p has g₂ where
  g'₂ might be expected.
- PDF 201/203: the italic p for ℘ (item 8 above).
- PDF 203, after (11): "des nombres algébriques données" (agreement).
- PDF 205, (16): N^{(i)} with no subscript 0 in the third line. Items 5 and 6 above.
- PDF 206: "différent de zero", with no accent.
- PDF 207, (21): "+ … n_ν u_ν", with no + before the last term.
- PDF 208: "allant du point z a l'infini", with no accent on a.
- PDF 216: "posons a_n| = r_n", with no opening bar.
- PDF 219: "on voit … avec les inégalités (34) et (35). que …", a stray full stop before
  "que".
- PDF 213: "a_n < α_n + Q_{n−1}/Q_n = …" is kept as printed.
- The running head of PDF 199 reads "arithmétique" (singular). It is not transcribed.

## Typographic differences

- "IV^e édition" (PDF 220) is written "IVe" (PreTeXt has no superscript in text).
- Small capitals in names (Abel, Painlevé, Borel, …) are written in ordinary case.
- Degree signs in "1°", "2°" … are `<degree/>`, except inside the `marker` attribute of
  Corollary 3's list.

## Renumbered divisions

None. Sections 1–5 keep their printed numbers.

## Conventions to add

- **≦ / ≧** (< or > with a bar or a double bar above): write `\leq`, `\geq`.
- **Weierstrass σ** printed as ϭ: write `\sigma`. **℘**: write `\wp`.
- **Arabic-numbered blocks in an article that also has unheaded statements** (Störmer's
  Théorème 1–4 and Corollaire 1–3): the shared counter cannot show the printed numbers.
  Here they are untitled blocks, with the printed label in the `Original` comment and
  `text="custom"` references. The book might prefer an XSL rule like the one for Roman
  numerals.
- **A Latin v / Greek ν comparison point**: PDF 205 prints both (u_ν in line 1; v at the
  end of (16)).

## Cross-references to other entries

None. Bendixson's memoir cited on PDF 198 is not in this volume (Öfversigt 1896).

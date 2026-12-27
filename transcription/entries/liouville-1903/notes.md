# Notes: liouville-1903

R. Liouville, *Sur une équation différentielle du premier ordre*, printed pp. 55–78, PDF 67–90.
File: `source/entries/liouville-1903.ptx`. `./scan validate`: clean, every reference has its target.

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md and identifiers.md, and the book's conventions.md.
- Went through each page: page image, `./scan lines` for positions, the OCR text for the prose,
  and zooms of every display (300 dpi, then 500–1000 dpi wherever a sign, exponent or letter
  was in doubt).
- The structure: an introduction and §§ 1–4 as `section`s (printed numbers equal PreTeXt's, so
  nothing was renumbered). One unheaded italic theorem (PDF 76) and one proposition between
  guillemets (PDF 83) are block elements.
- Display count checked page by page against the scan (the labels (1)–(95), less the missing (5),
  plus the repeated and primed labels, and the unnumbered displays); they agree.
- Process note: at the start of the job, before I re-read the command rules, I ran a few read-only
  shell commands outside `job.yml` (`cat`, `grep`, `sed -n`, `ls`) to read the job file, the skill,
  the survey and another entry. They changed nothing. Everything after that used `./scan` and the
  file tools only.
- Proper names printed in small capitals (Abel, Riccati, Appell, Halphen) are in ordinary case,
  as in the other entries.
- No macros added. No figures. No references to other entries.

## Equation numbering (reviewer, please check)

(1)–(4) carry `number="yes"`. The printed run then has no (5): the display that should be (5)
is labelled "(2)" (checked at 600 dpi, PDF 69). Since (6) is therefore not the next number,
every later label is written by hand with `\tag{...}`, and references to them are
`xref text="custom"`. Other irregular labels: a second "(1)" (PDF 67), "(2')" (PDF 68),
"(11)" where (31) is expected (PDF 74, checked at 800 dpi), "(36')" (PDF 78). The text's
"du type (1')" (PDF 74) refers to an equation the article never prints; kept as plain text
with a comment, not linked (perhaps (2') is meant).

## Unreadable or supplied (UNREADABLE comments in the file)

- PDF 72, (23): the second digit of the label is broken; read (23) from the sequence.
- PDF 74, (32): the display is very faint. The label can't be read (taken as (32)); the sign between
  `y^3` and `3y^2/x^2`, and that fraction's bar, are not visibly printed and are **left out**
  (`- y^3 \quad \frac{3y^2}{x^2}`). A reviewer with a better copy should supply the sign.
- PDF 79, (57): the `=` before 0 isn't visibly printed; supplied.
- PDF 81, (67): the `=` after the first integral isn't visible (supplied); the minus in
  `(A_1' - A_1'''/48)` and the last `z'` are barely visible.
- PDF 82: in the multiplier display `2^5 · z'^5/(z'^2 - 1/4)^2` the fraction bar and the exponent 5
  can't be seen; the 5 is supplied from the factor (2z − 1)^5 of (64).

## Faint marks read at their sensible value (comments in the file; not questions)

PDF 68 (3) denominator z; PDF 77 last display's closing parenthesis; PDF 78 (52) the fraction bar
is not visible and a speck follows "=" (read without a minus: computing λ₀ from (51) gives
+N(2z−1)²/x); PDF 79 (58) exponent of z read 2; PDF 80 (64) exponents read 5 / 2, 2 (the 5 agrees
with integrating (63)); PDF 81 the exponent of z' in the 1/2⁵ display; PDF 82 the faint integral;
PDF 84 (74) the faint "="; PDF 85 (77) third line's first index of z^{(0.3)}, and (79) the point in
p''_{3 0}; PDF 88 "associée" (a speck like a cedilla), "Je puis donc" (a speck like a hyphen);
PDF 89 "simple constante" (a speck like a hyphen).

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 69: label (2) for the expected (5).
- PDF 70 (12): `3s_3s_7 = 5s_6^2`. The subscript on the right has a 6's ascender at 1000 dpi; s_5 is
  expected (only odd s exist; cf. (11), (13)). **Reviewer: decide 5 or 6.**
- PDF 70: "il se présentent" (for "ils").
- PDF 71: "C. R de l'Ac." (no point after R).
- PDF 72 (18): the second invariant is printed **P** (a closed bowl at 600 dpi) where the text says
  T; and its first factor reads `x^3 - 2` where `x^2 - 2` (as in t) is expected. **Reviewer to check both.**
- PDF 73 (26): the second equation has no "= 0".
- PDF 74: label (11) for (31).
- PDF 78 (49): `S_0 = z^N(z - 1)` with no exponent N, where (48) has `(z-1)^N`.
- PDF 78 (51): the second derivative is `∂R_0/∂x` (checked at 900 dpi), where ∂y is expected.
- PDF 79 (59): `∂R_1/dz` (an italic d in the denominator, checked at 900 dpi).
- PDF 79: "degré d'homogénéité de R₁ étant −(N + 2)" while (60) has x^{N+2}.
- PDF 81: "l'équation précédent"; (68) has 1/2⁶ where the 1/2⁵ display has 1/2⁵ (author's arithmetic, kept).
- PDF 81 (67): the second term's sign as printed, `+ (A_1' - A_1'''/48)/(2z')` (integrating by parts
  gives the opposite sign); kept.
- PDF 86 (81): `β dz^{(1.0)}`: β with no subscript (checked at 800 dpi); the sum runs over i+k ≦ 1.
- PDF 86 (82): the opening parenthesis of `(R_{3.0}S_{0.2} − R_{0.2}S_{3.0})` is dropped below the
  line; set in place, with a comment.
- PDF 88: "algebrique" (no accent), "sept premiers conditions", "d'int'grabilité", "cells-ci".
- PDF 89: "l'agissait" (for "il s'agissait"); no full stop after "analogues à (90)".
- PDF 90: "distinces".

## Judgments a reviewer should check

- **a / α in (20), PDF 72.** The letter differentiated in each numerator (da₃/dx, da₂/dx, da₁/dx, da/dx)
  has the shape of italic a with an upright stem, while the other terms are clearly α with a tail
  (compared at 1000 dpi). Following the standing rule (go by the shape), the numerators are written
  `a`, the other terms `\alpha`. The mathematics means α throughout.
- **A₁ (PDF 79–81).** The capital in λ₁ = A₁x, (56)–(70) is an italic Latin A (no crossbar
  visible at 900 dpi); it might be a capital Λ beside λ₁. Written `A_1`.
- **δ / ∂ (PDF 88).** The determinant δ in (91) and "dδ" has the curled top that conventions.md
  leaves unsettled. Read as δ because it names the determinant.
- **y² in the proposition (PDF 83).** In `y' + α^{1/2}/√2 · y^? + ...` the exponent has the shape of a 7
  (perhaps a 2 that has lost its foot). Written `y^2`.
- **x³ in (18), P in (18), s₆ in (12)**: see above.
- **v (PDF 86, 89, 90).** The unknown v (dy/dx = v, (93)) is printed in upright roman type. Written
  as an ordinary math `v`.
- **Vertical bars as brackets.** (74) (PDF 84) and the 1/2⁵ display (PDF 81) enclose their terms between
  plain vertical bars; kept as `\left| ... \right|`.
- The systems (20), (77)–(80), (83), (86) are set with a left bar or brace, as the scan shows
  (`\left|` / `\left\lbrace` with `gathered`). (84) runs across the page turn from PDF 86 to 87.
  It is set as one seven-line `md` without its bar, so that the page comment can stand between
  its third and fourth lines; the hand label (84) is on the fourth line, where the page prints it.
- Two-line displays (61), (62), (82) use `md alignment="gather"` with the tag on the last line
  (the original centres the second line).
- "Sur les invariants de quelques équations différentielles" (Appell) and "Sur les invariants de certaines
  équations différentielles" are italic memoir titles: `articletitle`. Journal titles printed in spaced
  type are `pubtitle`. "l'Académie des Sciences" (PDF 75), also spaced, names the Academy, so it is
  plain text.
- Superscript abbreviations have no PreTeXt markup: "Mr" (M^r, PDF 69, 70, 74), "10e" (PDF 74),
  "St Mandé" (PDF 90), each with a comment. The degree sign in "n°", "1°", "2°", "4° degré", "6° degré"
  is `<degree/>`.
- "reconnait", "apparait", "connaitre", "disparaitre" are printed without the circumflex (checked on
  PDF 69); kept.

## Conventions to add

- The relation under the sums (≦, sometimes drawn as ≤) is written `\leq` throughout (same meaning,
  plain rendering).
- Double-index subscripts and superscripts printed with a full point (p_{k.i}, z^{(1.0)}, ρ_{1.1}) keep the point.
- Superscript abbreviations (M^r, S^t, 10^e) are written on the line ("Mr", "St", "10e") with a comment.

## Renumbered divisions

None.

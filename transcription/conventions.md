# Transcription conventions: Acta Mathematica, Volume 27

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/acta-mathematica-1903-v27-glyphs.png`.

## Glyphs

- **a / α**: At this resolution italic a is not a closed bowl: it prints open at the top, like '(l', a rounded left stroke beside an upright right stem (OCR reads it as '(l' or 'u'); α is rounder and has no upright stem: its right side opens into a crossing tail that leans to the right. Baker uses both side by side (a_{αβ}). Write: `a, \alpha`. (see PDF 161)
- **a / u**: Italic a and italic u look alike: both are open at the top with two upright strokes. In a the left stroke is a rounded curve, like '(' (the letter reads '(l'); in u the left stroke is straight and starts with a small hooked entry serif at the top, like 'ıı'. Both are used as variables (Painlevé's u, v; Baker's a_{αβ}; Kapteyn's a_1 … a_n), so decide by the shape of the left stroke and by context. Write: `a, u`. (see PDF 161, 14)
- **old-style 0 / o, 1 / I**: Numerals are old-style: the zero is a round o the height of a small letter (no oval digit shape), and the one is like a small capital I with serifs. Context always decides: read them as the digits 0 and 1 in formulas and dates, never as the letters o and I. Write: `0, 1`. (see PDF 370, 161)
- **φ (curly) / ψ**: Two letters are paired as function names: a curly open φ (write \varphi) and ψ. At 300 dpi the ψ has two arms curving up on either side of a long vertical stem, open at the top (a trident, not a closed bowl crossed by a stem); at 150 dpi it can look like an upright \phi. It is ψ: Fredholm's equation (a) and Painlevé's x = φ(u,v), y = ψ(u,v). Write \psi for the stemmed glyph throughout. Write: `\varphi, \psi`. (see PDF 14, 377)
- **u / μ**: μ is like an italic u but has a long descender at the left; u sits wholly on the baseline. Write: `u, \mu`. (see PDF 401, 14)
- **γ / r, y**: γ is a v-shaped letter whose stroke loops and runs below the baseline; r never descends, and y has a straight tail with no loop. Kapteyn writes β + γx + ... + λxⁿ. Write: `\gamma`. (see PDF 344, 161)
- **δ / ∂**: Two distinct sorts, printed on one line by Baker (PDF 149): ∂ is upright, and its stroke closes round in one heavy curve; δ leans, and its thin stem curls back over the bowl, so it can look like a ∂ on its own. The sign of variation in Fredholm, §§ 3–4 is δ; the derivatives in Volterra and Liouville are ∂. Write: `\delta, \partial`. (see PDF 149, 161, 391, 123, 88)
- **Quoted statements (» … «)**: The book prints quotations between guillemets » … «. A quotation inside running text, with no display in it, is `<q>…</q>` (the marks are not typed). A quoted statement set off as its own block (a theorem, proposition or problem), or one that spans a display, is that block element with no `q` and no typed marks: `q` cannot hold a display. Put an XML comment over the block saying that the original prints it between guillemets. (see PDF 23, 63; `<q>` on PDF 60)
- **Φ (italic capital)**: Capital phi is set slanted, like a Ф with an oval bowl crossed by a vertical stroke (Baker's Φ(x, y), Fredholm's Φ_λ); write \Phi. Do not read it as a Cyrillic letter or an O with a bar. Write: `\Phi`. (see PDF 161, 401)

- The old factorial sign (a stroke at the left of the number and one below it; Gram, PDF 302, von Koch, PDF 96,
  Fredholm, PDF 392, Lerch, PDF 362) is written `n!` everywhere, for the modern reader (decided in issue 19).

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.

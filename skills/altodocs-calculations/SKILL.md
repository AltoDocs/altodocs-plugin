---
name: altodocs-calculations
description: "Evaluate engineering formulas with physical units through AltoDocs, without saving: dependent expressions, unit conversion, checks, and a working line to check by hand. Use for a quick numerical answer in chat; for a saved, editable calculation use altodocs-mathcanvas instead."
---

# Unit-aware calculations

`evaluate_calculation` runs formulas through the same engine as MathCanvas and
answers with each result, its unit and its working. Nothing is read or saved.
It computes what it is given; it does not choose a design standard or certify
compliance.

## Before you calculate

- Check that every value and unit is known. Ask about what changes the result,
  such as whether a load is total or per metre, characteristic or design. Ask
  for everything missing in one message.
- Keep the user's inputs apart from any assumption they agreed to. Use
  attachments you can read as source data only.
- When the user wants the result kept, or will change it later, make a
  MathCanvas instead (see the last section).

## The request

```json
{
  "expressions": [
    {"key": "q", "latex": "q := 12\\frac{\\operatorname{kN}}{\\operatorname{m}}"},
    {"key": "L", "latex": "L := 6\\operatorname{m}"},
    {"key": "M", "latex": "M := \\frac{q \\cdot L^2}{8}", "unit": "kN m"}
  ]
}
```

- `expressions`: 1 to 200, evaluated in order. Each has a unique `key` (up to
  128 characters), `latex` (up to 2,000) and an optional `unit` to show the
  result in.
- `unitSystem`: optional, `metric` (default) or `imperial`. It chooses the
  units of results without a `unit` (kip, kip·ft, ksi, psf for imperial).
  Inputs may be in either system.
- A name reads the nearest definition before it. Define before use.

This example gives **54 kN m**; with L = 7 m it gives **73.5 kN m**. With
`"unit": "N m"` it shows 54000 N m: the same moment in another unit.

## Writing the latex field

Unlike the MathCanvas tools, this tool takes the engine's LaTeX. In JSON,
double every backslash.

| Meaning | Write |
| --- | --- |
| Define | `M := …` |
| Number with unit | `6\operatorname{m}`, `355\operatorname{MPa}` |
| Unit fraction | `12\frac{\operatorname{kN}}{\operatorname{m}}` |
| Unit power | `2850\operatorname{mm}^{2}` |
| Unit product | `3\operatorname{kN}\cdot\operatorname{m}` |
| Multiply | `q\cdot L` (always a dot between names) |
| Divide | `\frac{a}{b}` (never a slash) |
| Fraction times a factor | `\frac{1}{8}\cdot q` (never `\frac{1}{8}q`) |
| Power | `L^{2}`, `10^{-3}` |
| Subscript, Greek | `f_{yk}`, `\gamma_{M0}`, `\alpha`, `\Delta T` |
| Root | `\sqrt{x}`, `\sqrt[3]{x}` |
| Functions | `\max\left(a,b\right)`, `\min(a,b)`, `\sin(\alpha)`, `\ln(x)`, `\log_{10}(x)`, `\exp(x)`, `\left|x\right|` |
| π, standard gravity | `\pi`, `\operatorname{g_n}` |
| Check | `\operatorname{if}\left(U\leq 1,"OK","NOT OK"\right)` |
| Comparisons | `<`, `>`, `\leq`, `\geq`, `=`, `\ne` |
| Local value | `\max\left(b\leftarrow 0.97-0.0025\cdot\frac{f_{ck}}{\operatorname{MPa}},0.67\right)` |
| Percent | `5\%` (0.05) |

Unit names are those of MathCanvas: `mm`, `m`, `kN`, `MN`, `kPa`, `MPa`, `GPa`,
`kg`, `s`, `deg`, `foot`, `inch`, `kip`, `lbf`, `psi`, `ksi`, `psf`, and more.
There is no `kNm`, `ft` or `in`. The `unit` field is plain text: `kN m`,
`kN*m`, `MPa`, `cm^2`.

Refused, with a reason, never guessed: a slash (`q\cdot L^2/8`), a fraction
touching a factor, `\times`, `\div`, `\pm`, `\mathrm{kN}` as a unit, `\log`
without a base. Not defined: `e` (write `\exp(1)`), `g` (write
`\operatorname{g_n}` or define g first). Names written
side by side (`qL`) are one name.

Vectors: `y := \begin{bmatrix}62.5\\193.75\\325\end{bmatrix}\operatorname{mm}`
(or `\left[62.5;193.75;325\right]\operatorname{mm}`), an element
`y\left[2\right]`, a sum over an index `\sum_{k=1}^{3}y\left[k\right]`. The
first element is number 0 unless an expression above defines `ORIGIN := 1`. A
vector result comes back in `formatted` (`[62.5; 193.75; 325] mm`), with `value`
null. There are no ranges.

## Reading the answer

Each result has `key`, `variable` (the defined name with a leading underscore:
`_M` is M), `status` (`done` or `error`), `value`, `unit`, `formatted`,
`error` with, where the engine knows the fix, a `hint`, and for a formula that reads names `working`: how the engine read it
and the same formula with the values used. Give the working when the user
wants to check by hand.

- A request can succeed while some results are `error`. Check every `status`.
- Report an error with its message. Correct it only when the user's
  information settles the correction. Never replace an error with your own
  number.
- "Result cannot be expressed in …": the requested `unit` has the wrong
  dimension.
- A `hint` says what to change: a name used before the expression that
  defines it (put definitions first), or `g` used undefined (write gravity as
  `\operatorname{g_n}`, or define `g`).
- Other refusals: 422 the calculation took too long; 429 rate limit (wait for
  Retry-After); 503 the calculator is busy (try again shortly).

Return values with their units and the assumptions needed to read them. Never
claim a calculation ran when the tool was not available.

## When the result should be saved

Evaluation saves nothing. For a calculation the user keeps, shares or changes
later, follow the `altodocs-mathcanvas` skill: a standalone MathCanvas file, or
a worksheet block in a report (with the `altodocs-engineering-report` skill).
Those tools take plain math (`q := 12 kN/m`, `M := q*L^2/8`), not the LaTeX
above. Evaluate the saved sheet with `evaluate_worksheet` and give its link.
Keep the file type the user asked for. If the write tools are missing, say the
result is unsaved; never invent a link.

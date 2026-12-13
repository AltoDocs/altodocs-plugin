# What to type in a MathCanvas region

This is the plain math the worksheet tools accept. Write it as a person types
it. The server turns it into the editor's own form: units turn blue, `/` becomes
a drawn fraction, `*` becomes a dot, `gamma_M0` becomes γ with a subscript.
Never write LaTeX into a math region or a tool argument.

It applies to:

- `content` of a math region in `create_mathcanvas`, `add_region`,
  `update_region`, and the `add` and `update` actions of `edit_worksheet`;
- `expression` of `define_variable` and `add_calculation`;
- `name`, `value` and `unit` of `add_variable` (a name, a number, a unit).

`evaluate_calculation` is different: it takes engine LaTeX. See the
`altodocs-calculations` skill.

## The three kinds of math region

| You write | It is | It shows |
| --- | --- | --- |
| `L := 6 m` | a given value (a number with an optional unit) | `L := 6 m` |
| `M := q*L^2/8` | a definition (a formula) | `M := q·L²/8 = 54 kN·m` |
| `M/W =` or `M/W` | a calculation without a name | `M/W = …` |

- A definition always shows its value in the same region. Never add a second
  region such as `M =` only to show it.
- A given value shows no result. To show it converted, write it as a
  definition ending in ` =` and give a display unit:
  `L := 12 foot =` with display unit `m` shows `L := 12 ft = 3.66 m`.
- `:=` defines. A single `=` at the end asks for the value. Do not write
  `M = q*L^2/8`.

## Names

- Start with a letter; letters and digits after it: `L`, `L1`, `M0`, `Check`.
- One subscript after `_`: `M_Ed`, f_yk, `gamma_M0`, `x_1`.
- Two subscript parts: `A_s_prov` (shown A_s,prov), as a defined name and in
  every formula: `A_s_prov := 565 mm^2`.
- Greek: write the English name, `gamma_M0`, `alpha`, `psi_0`, sigma_c,
  `Delta_T`, or the letter itself, `γ_M0`, `ψ_0`, `ΔT`. Both read as the same name.
- A prime is part of the name, before or after the subscript: `f'_c`, `f_c'`.
  These are two different names; keep to one.
- Multiply names with `*`. `q L` and `qL` are read as one unknown name `qL`.
  `2 q` and `2*q` both work; prefer `*`.
- A name may shadow a unit: once `s := 200 mm` is defined above, `s` in later
  formulas means that value, not seconds. Avoid `N`, `m`, `s`, `g`, `e`, `T`, `C`
  as names unless the meaning is clear; `E` and `I_y` are fine.
- Define each name once. A second definition of the same name is allowed and
  silently wins for everything below it. Change the first one instead.

## Numbers

- Dot decimals: `2.5`. A comma is an error (`2,5`).
- Scientific: `2.1e5`. Powers of ten: `10^-3`.
- Negative: `-5 kN`, `x*-2`. `-x^2` is −(x²); write `(-x)^2` for the square of −x.
- Percent: `5%` is 0.05.

## Units

Write a unit after its number: `6 m`, `12 kN/m`, `3 kN*m` or `3 kN m`,
`2.5 kN/m^2`, `484 cm^3`, `5790 cm^4`, `25 kN/m^3`, `7850 kg/m^3`,
`9.81 m/s^2`, `30 deg`. Inside a formula a unit can stand alone:
`f_ck/MPa`, `sqrt(d/mm)` (for empirical code formulas).

Write powers with `^`: `mm^2`, `cm^4`. Not `mm2`, `mm²`, `m²` (refused or misread).

Units the engine knows (exact spelling):

- Length: `nm`, `um`, `mm`, `cm`, `dm`, `m`, `km`, `inch`, `foot`, `yard`, `mile`.
  There is no `ft` or `in`.
- Area and volume: `hectare`, `sqin`, `sqft`, `sqyd`, `acre`, `litre`, `mL`,
  `cuin`, `cuft`, `cuyd`, `gallon`; otherwise a length with a power.
- Mass: `mg`, `gram`, `kg`, `ton` (1000 kg), `ounce`, `pound`, `shortton`, `slug`.
- Time: `s`, `min`, `hr`, `day`, `week`, `year`.
- Force: `N`, `kN`, `MN`, `lbf`, `kip`.
- Pressure and stress: `Pa`, `kPa`, `MPa`, `GPa`, `bar`, `atm`, `psi`, `ksi`, `psf`.
- Moment: a force times a length, `kN*m`, `kip*foot`. There is no `kNm`.
- Energy and power: `J`, `kJ`, `MJ`, `Wh`, `kWh`, `cal`, `kcal`, `BTU`, `W`, `kW`, `MW`, `hp`.
- Temperature: `kelvin`, `celsius`, `fahrenheit`, `rankine`.
- Angle: `rad`, `deg`, `grad`. Trigonometric functions take radians or an angle unit.
- Frequency: `Hz`, `kHz`, `MHz`, `GHz`, `rpm`.
- Also electrical (`A`, `V`, `ohm`, …) and amount (`mol`, …).

Do not assume a unit is missing; write it and read the evaluation. A currency
(DKK, EUR) is not a unit: keep it in the text.

## Division and products: one meaning or none

The engine refuses notation with two readings rather than guess.

| Write | Not | Why |
| --- | --- | --- |
| `5 kN/(2 m)` or `(5 kN/2)*m` | `5 kN / 2 m` | the slash divides by 2 or by 2 m |
| `2 kN/(m s)` | `2 kN/m s` | the slash divides by m or by m s |
| `2*3`, `10000` | `2 3`, `10 000` | a number after a space is a product or one number |
| `q*L^2/8` | `q L^2/8` | `q L` is read as one name |
| `(1/2)*q` or `q/2` | `1/2 q` | a fraction is multiplied only with `*` |

`a/b/c` reads left to right as (a/b)/c, which is drawn as nested fractions;
prefer `a/(b*c)`.

## Operators and functions

`+ - * / ^` and brackets `( )`. Functions take brackets: `sqrt(x)`.

- Roots: `sqrt(x)`, `cbrt(x)`, `nthroot(x, n)`, `hypot(a, b)`.
- Powers and logs: `x^2`, `x^(1/2)`, `exp(x)`, `ln(x)`, `log10(x)`, `log2(x)`.
  A `log` without a base is refused.
- Trigonometry: `sin`, `cos`, `tan`, `cot`, `sec`, `csc`, `asin`, `acos`,
  `atan`, `atan2(y, x)`, and the hyperbolic ones. Inverse functions return radians.
- Rounding: `abs`, `sign`, `floor`, `ceil`, `round(x)`, `round(x, 2)`, `fix`.
- Several values: `max(a, b, …)`, `min(…)`, `sum`, `prod`, `mean`, `median`,
  `std`, `mod(a, b)`, `gcd`, `lcm`. `max(2 kN, 3000 N)` compares with units.
- Constants: `pi` (shown π) and `gravity` (standard gravity gₙ = 9.80665 m/s²,
  shown gₙ). There is no `e`: write `exp(1)`. A plain `g` or g_n is an
  undefined name; the error hint says so.

## Checks and conditions

- `if(condition, then, else)`. Comparisons: `<`, `>`, `<=`, `>=`, `=`, `!=`
  (also `≤ ≥ ≠`). Text in double quotes.
- A check: `Check_M := if(U_M <= 1, "OK", "NOT OK")` shows `"OK"`.
- Nest for more cases: `if(a > 4 kN, "big", if(a >= 3 kN, "mid", "small"))`.
- A bare comparison `U <= 1` gives true or false; prefer the `if` form.
- A value local to one formula: `name <- value` inside it, as Mathcad's ←.
  `beta_1 := max(b <- 0.97 - 0.0025*f_c/MPa, 0.67)`. `b` never enters the sheet.
  Put a space in `a < -2` so it is not read as `<-`.

## What there is not

- No vectors, matrices, ranges or iteration (`1..10`, `sum over i`). A value
  per member belongs in a schedule (see the `altodocs-engineering-report`
  skill); a table of options belongs in a combo box; an unknown on both sides
  belongs in a solve block (both in [structures](structures.md)).
- No conversion operator ("25 kN/m^3 to N/mm^3"). Set a display unit instead.
- No user-defined functions `f(x) := …`. `x(…)` is refused: write `x*(…)`.
- No `×`, `÷`, `±`.

## Display settings

Set `display` on a region (in `create_mathcanvas`, `add_region`,
`add_variable`, `define_variable`, `add_calculation`, `update_region`):

| Field | Values | Effect |
| --- | --- | --- |
| `unit` | a unit the result converts to, e.g. `kN*m`, `MPa`, `mm`, `cm^2`; null clears | shows the result in it |
| `decimals` | 0–15 (useful 0–4) | most decimals shown; trailing zeros dropped |
| `format` | `decimal`, `engineering`, `percentage` | notation |
| `engineeringPower` | multiple of 3 (3, 6, 9) | the power for engineering format |

- Display changes only what is shown; formulas below use the full value.
- `percentage` is for a unitless value only (0.85 shows 85 %); with a display
  unit it is refused.
- Without a display unit the worksheet's unit system chooses: metric gives kN,
  kN·m, kN/m, kN/m², MPa; areas and section moduli keep their length unit
  (`mm^2`, `cm^3`). Imperial gives kip, kip·ft, ksi, psf.
- `evaluate_worksheet` gives `formatted` as the sheet shows the result: in the
  display unit, with the region's decimals and format, two decimals when none
  is set. `value` keeps every digit. A given value shows no result on the
  sheet; its `formatted` is the value itself.

## Common errors and fixes

| Error or symptom | Cause | Fix |
| --- | --- | --- |
| `"q" is not defined` with a hint "defined further down" | the formula sits above its input | move the formula below, or the input above |
| `"qL" is not defined` | names written side by side | `q*L` |
| `reads two ways: bracket what the slash divides` | `5 kN / 2 m`, `2 kN/m s` | `5 kN/(2 m)`, `2 kN/(m s)` |
| `reads two ways: a number follows a space` | `2 3`, `10 000 kN`, `x 2` | `2*3`, `10000 kN`, `x*2` |
| `Put · next to a fraction` | a fraction touching a factor | `(1/2)*q` |
| `Division needs a fraction` | a slash in LaTeX content | write plain math, not LaTeX |
| `"g" is not defined` | `g` used for gravity | `gravity`, or define `g := 9.81 m/s^2` above |
| `"e" is not defined` | Euler's number | `exp(1)` |
| `Units do not match` | adding different dimensions | check the units of each term |
| `Unexpected operator ,` | decimal comma | dot decimal |
| `Syntax error in part "²"` | Unicode power | `^2` |
| `"kNm" is not defined` | not a unit | `kN*m` |
| `Percentage formatting requires a unitless value` | percentage with a display unit | remove the unit or the format |

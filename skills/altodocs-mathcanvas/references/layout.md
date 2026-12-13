# Laying out a good calculation sheet

A MathCanvas is a page with regions at fixed positions, in pixels from the top
left (`position: {left, top}`). There is no flow: you place every region, or
it goes below everything at left 0.

## Reading order decides the mathematics

- The engine reads regions top to bottom by their vertical centre, then left
  to right. A name reads only definitions before it in that order.
- A formula must sit below every definition it uses, even when it stands beside
  it in the same row. A short region next to a tall fraction can have the
  higher centre and be read first; it then fails with "is not defined" and a
  hint "defined further down".
- So keep one formula per row in one column. Put text, not math, beside a
  formula.
- Moving a region can change the mathematics. After a move, read
  `evaluation.errors`.

## The grid

- Start the main column at `left: 0`. A report already gives the worksheet its
  page margins; a standalone page has its own.
- Keep the whole sheet within about 670 px wide (the report's text column; a
  standalone A4 page is 794 px wide and 1123 px tall per printed page).
- The formula column runs from 0 to about 320. Notes go in a second column at
  `left: 340`, width about 300, at the same `top` as their formula.
- Row pitch: about 80 px per math row (the stored height of a region is
  taken as 60 plus a 20 gap); a formula with a fraction may need 100. A
  one-line text needs 40, a heading 50.
- A title at top 0; leave 20 px more before each new section heading.
- `tidy_layout` produces exactly this from what you placed: one column from
  left 0, rows 80 px apart, each note kept beside its formula. It uses stored
  sizes, not what the browser draws, so long formulas or notes can still touch.
  It refuses a sheet with pictures or Python cells.

## Notes and text

- Every input and every step gets a short note beside it: what it is and,
  for a value from a source, where it comes from ("yield strength, EN 10025-2").
  Three to eight words.
- Text regions are plain text at normal size. Use bold (`fontWeight: "bold"`)
  for section labels and a larger size (18) only for the title. No numbering
  scheme, colours or backgrounds unless asked.
- `add_text` defaults to 480 px wide; give notes `width: 300` so they fit
  beside the formula column.
- Never type a computed number into text. A number in text does not follow
  the sheet. Let the definition show it.

## One region per fact

- A definition shows its value (`M_Ed := q_Ed*L^2/8 = 47.6 kN·m`). Never add a
  second region (`M_Ed =`) to show it.
- Define each name once; change it where it is. `add_variable` and
  `define_variable` on an existing name update it in place.
- Show a converted input as a definition with a display unit
  (`L := 12 foot =`, display unit `m`), not as two rows.
- Let display settings round. Do not wrap results in `round(…)` for looks.

## Display choices

- Moments in `kN*m`, forces in `kN`, line loads in `kN/m`, stresses in `MPa`,
  deflections in `mm`, section properties in `cm^3`/`cm^4` or `mm^3`/`mm^4`,
  as the source states them.
- One or two decimals for results; two decimals for utilisations; none for
  counts. `decimals` sets the most shown; trailing zeros are dropped.
- A utilisation may show as a percentage (`format: "percentage"`), if the
  user prefers it. It must have no display unit.
- `showGrid` and `showBorder` off for a sheet that is printed.
- `unitSystem: "imperial"` for a sheet in US units; inputs can still be in any
  unit.

## The structure of an engineering sheet

1. **Title.** What is checked and where: "Beam B1: bending and deflection".
2. **Basis.** One or two lines: the standards and clauses used, the source of
   the inputs (drawing, report, the user's message) and any assumption the user
   agreed. Name a source by file and page when it is a PDF.
3. **Inputs.** Every given value, with unit and a note: geometry, loads (state
   characteristic or design), material values, partial factors. Values from the
   user or a source only. A missing value is asked for, not invented.
4. **Calculation.** One step per row, in the order a checker reads it, each
   with a note: load combination, action effects, resistances.
5. **Checks.** A utilisation per check, `U_M := M_Ed/M_Rd`, followed by
   `Check_M := if(U_M <= 1, "OK", "NOT OK")`. One check per failure mode.
6. **Conclusion.** One sentence in text that names what holds or fails, without
   typing the numbers the sheet shows.

Group each part under a bold label (Inputs; Bending, ultimate limit state;
Deflection, serviceability; Conclusion). A long sheet may split the
calculation into several labelled groups, each followed by its check.

## Checking the layout

After building or moving: read `evaluation.errors` from the write, then
`read_worksheet` to confirm positions and order, then `evaluate_worksheet` for
the results you report. A headless layout is not a visual review; say so when
the user cares how it looks.

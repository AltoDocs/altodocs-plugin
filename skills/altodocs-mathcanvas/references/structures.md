# Combo boxes, programs, solve blocks, Python cells and pictures

These are native MathCanvas structures, as in Mathcad. Use the native one;
never imitate it with text or with several plain regions.

| Need | Use |
| --- | --- |
| A check that gives text or a value by condition | a math region with `if(…)` (see [grammar](grammar.md)) |
| A value local to one formula | `name <- value` inside the formula |
| A value picked from a list (bar size, steel grade, exposure class) | a combo box: region type `choice` |
| One variable decided by several steps or cases | a program: region type `program` |
| A value found from an equation (unknown on both sides, quadratic, simultaneous equations) | a solve block: region type `solve` |
| A plot, a sketch or a computation in Python | a Python cell |
| A photo, screenshot or drawing detail | a worksheet picture |

## Writing structured regions

A combo box, program or solve block is one region whose `content` is a prefix
followed by JSON. Add it with `add_region` (or the `add` action of
`edit_worksheet`, or in `regions` of `create_mathcanvas`). Replace it whole
with `update_region` and a new `content`. Every `id` inside must be unique
within the region; use short words.

Inside this JSON the math is engine LaTeX, not plain math. Keep it simple:

- a number: `25`; a name: `L`, `f_{yk}`, `\gamma_{M0}`;
- a unit: `\operatorname{mm}`, `\operatorname{mm}^{2}`, `\operatorname{MPa}`
  (a plain `MPa` is not read as a unit here);
- a product: `k\cdot 2`; a fraction: `\frac{1}{2}\cdot a\cdot t^{2}`;
- a comparison: `L>6\operatorname{m}`, `\leq`, `\geq`, `\ne`;
- text: `"dry"` (in JSON, `"\"dry\""`). In JSON, escape every backslash.

Read the evaluation the write returns; a wrong field is refused with a reason.

### Combo box (`choice`)

```json
{"type": "choice", "content": "@choice:{\"version\":2,\"output\":\"Bar\",\"header\":\"bar\",\"columns\":[{\"id\":\"area\",\"unit\":\"\\\\operatorname{mm}^{2}\"},{\"id\":\"dia\",\"unit\":\"\\\\operatorname{mm}\"}],\"rows\":[{\"id\":\"b10\",\"label\":\"Ø10\",\"cells\":[\"78.5\",\"10\"]},{\"id\":\"b12\",\"label\":\"Ø12\",\"cells\":[\"113\",\"12\"]}],\"selected\":\"b10\"}"}
```

The JSON after `@choice:` is:

- `version`: 2; `output`: the variable name; `header`: a short label shown
  before the selection ("bar: Ø10"), or "".
- `columns`: 1 to 10 value columns, each `{id, unit}`; `unit` multiplies every
  cell of the column ("" for none).
- `rows`: 1 to 50, each `{id, label, cells}` with one cell per column: a
  number, simple math, or text in quotes.
- `selected`: the id of the picked row.

One value column defines the variable itself (f_yk). Several columns define
`Bar_1`, `Bar_2`, … in column order; use exactly those names below the box,
never the bare name. To change only the picked row, call `select_choice` with
the region ID and the row `id` from `read_worksheet`; the table stays.

### Program (`program`)

```json
{"type": "program", "content": "@program:{\"version\":1,\"output\":\"k_mod\",\"statements\":[{\"kind\":\"if\",\"id\":\"i1\",\"branches\":[{\"id\":\"b1\",\"condition\":\"L>6\\\\operatorname{m}\",\"statements\":[{\"kind\":\"assign\",\"id\":\"a1\",\"name\":\"k\",\"latex\":\"1.2\"}]},{\"id\":\"b2\",\"condition\":\"L>3\\\\operatorname{m}\",\"statements\":[{\"kind\":\"assign\",\"id\":\"a2\",\"name\":\"k\",\"latex\":\"1.1\"}]}],\"otherwise\":[{\"kind\":\"assign\",\"id\":\"a3\",\"name\":\"k\",\"latex\":\"1.0\"}]}],\"result\":\"k\"}"}
```

- `version`: 1; `output`: the worksheet variable it defines; `result`: the
  value returned (the "return" line).
- `statements`: rows of `{kind: "assign", id, name, latex}` (a local `k ← …`)
  or `{kind: "if", id, branches, otherwise}`. Each branch is
  `{id, condition, statements}`; the first branch is "if", later ones "else if";
  `otherwise` is "else" (may be empty).
- Up to 100 rows, nested at most 8 deep. Locals stay inside the program.
  Assign a local in every branch before using it after the `if`.

### Solve block (`solve`)

```json
{"type": "solve", "content": "@solve:{\"version\":1,\"unknowns\":[{\"id\":\"t\",\"name\":\"t\",\"guess\":\"\"}],\"constraints\":[{\"id\":\"e1\",\"latex\":\"d=\\\\frac{1}{2}\\\\cdot a\\\\cdot t^{2}\"},{\"id\":\"e2\",\"latex\":\"t>0\\\\operatorname{s}\"}]}"}
```

- `version`: 1; `unknowns`: 1 to 10 `{id, name, guess}`; `constraints`: 1 to 20
  `{id, latex}`, each one equation (`=`) or condition (`<`, `>`, `\leq`, `\geq`).
- No guess (`""`): one unknown in a linear or quadratic equation, or several
  unknowns with one linear equation each (support reactions:
  `R_A+R_B=q\cdot L`, `R_B\cdot L=\frac{q\cdot L^{2}}{2}`). Solved exactly.
  A quadratic defines `t_1` and `t_2`, smallest first; a condition such as
  `t>0\operatorname{s}` keeps one and defines `t`. Never invent guesses for a
  linear system.
- With a guess per unknown, carrying the answer's unit (`1\operatorname{m}`):
  anything else (a cube, a root, a logarithm, non-linear systems with as many
  equations as unknowns). Solved numerically; the guess picks the solution.
- Inside the block an unknown's name means the unknown; every other name is
  read from above. The solutions are worksheet names for the formulas below.
  `evaluate_worksheet` gives one result per name defined.

## Python cells

Use `add_python_cell`, `update_python_cell` and `delete_python_cell` (or the
`python_add`, `python_update` and `python_delete` actions of `edit_worksheet`)
for a real notebook on the canvas. A Python cell is its own layer, never a math
region.

- `cell`: `title`, `cells: [{code}]` (1 to 32 notebook cells, no ids when
  adding), optional `position`, `width` (default 620), `height` (default 360),
  `viewMode` (`document` or `code`) and `resultBindings`
  (`[{name, unit, enabled}]`: numeric results that feed math below).
- Scope: the cell's horizontal centreline divides inputs above from consumers
  below. Worksheet values arrive as globals in SI base units, whatever the
  display: 250 mm becomes `b = 0.25`, MPa becomes Pa. Read-back names drop the
  engine's leading underscore. Convert explicitly for plot labels. Never copy
  today's input values into the code.
- On update, reuse the notebook cell ids from `read_worksheet`
  (`include: ["python"]`, `pythonOutputs: "none"` for source only). Changing
  source, position or bindings clears saved output.
- The connector saves the source and never runs it. The app runs it when the
  worksheet is open. `evaluate_worksheet` does not run Python. Never report a
  Python output you did not read back as saved output.
- `tidy_layout` refuses a worksheet with Python cells or pictures: place
  regions yourself around them.

## Pictures

`add_worksheet_picture` places a picture among the regions. Its `source` is one of:

- a file you hold: `request_picture_upload`, one HTTP PUT of the file to the
  returned address, then `{"uploadId": "…"}`;
- a public https address: `{"url": "https://…"}`;
- a picture already in a report: `{"documentId": "…", "blockId": "…"}`;
- a page of a PDF in the same project: `{"fileId": "…", "page": 3}`, with an
  optional `area` (fractions from the top left);
- small bytes: `{"data": "<base64>", "mediaType": "image/png"}`.

Read the worksheet first and give `position` in free space beside the
calculation it explains. `width` and/or `height` (40–4000) is the box it is
fitted into, keeping its shape (360 wide by default). Optional `caption`.
Marks on it are drawn in AltoDocs. Never replace a picture the user meant with
a description.

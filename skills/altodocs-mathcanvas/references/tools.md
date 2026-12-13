# The worksheet tools, one by one

Every write takes `documentId`, a new `requestId` (UUID) and `expectedVersion`
(the saved version you read last). In a report also `canvasId` (the worksheet
block ID); a standalone file has one worksheet, so leave it out. Every write
also takes `dryRun: true`: it validates and evaluates without saving.

Every worksheet write answers with `saved`, the new `version`, the `url` and
`evaluation`: `{checked, evaluated, errors: [{regionId, error, hint}]}`, the
formulas the sheet now leaves failing. Read it after every write.

Regions placed without `position` go below everything, at left 0.

## Creating

**`create_mathcanvas`** makes a standalone MathCanvas file.

```json
{"requestId": "<uuid>", "documentId": "<new uuid>", "projectId": "<project>",
 "title": "Beam B1 bending check", "folder": "Calculations",
 "regions": [{"type": "text", "content": "Inputs"},
             {"type": "math", "content": "L := 6 m"}],
 "unitSystem": "metric", "showGrid": false, "showBorder": false}
```

- `regions`: up to 500, written as for `add_region`. Put the whole first draft
  here: one call, one version.
- `folder` is a path in the project ("Calculations/Beams"); omit for the root.
- Answer: `id`, `version` (1), `url` (a `/mathcanvas/` link). On a lost
  answer, repeat with the same `requestId`, `documentId` and arguments.

## Reading and evaluating

**`read_worksheet`**: `documentId`, optional `canvasId`, `offset`, `limit`
(default 100), `include` (`["regions"]`, `["images"]`, `["python"]` or a mix),
`pythonOutputs` (`all`, `text`, `none`). Gives `version`, `canvasId`,
`unitSystem`, `showGrid`, `showBorder` and every region with `id`, `type`,
`content`, `position`, size and display (`unitMemory`). Follow `nextOffset`.
Content comes back in the editor's LaTeX form. Read it; never copy it back
into a write. Write plain math instead.

**`evaluate_worksheet`**: `documentId`, optional `canvasId`. Evaluates math,
choice, program and solve regions in reading order. Each result has `key` (the
region ID), `variable` (the name with a leading underscore: `_M_Ed` is M_Ed),
`status` (`done` or `error`), `value`, `unit`, `formatted`, `error`, `hint` and
`working` (the formula as read and with values in it). `formatted` is the
result as the sheet shows it (display unit, decimals, format); `value` keeps
every digit. A combo box with several columns gives one result per column
(`regionId`, `columnId`); a solve block one per name it defines (`regionId`,
`solutionId`). It saves nothing and runs no Python.

**`get_document_info`**: the current version only, cheaply.

## Adding

**`add_variable`**: a given input. `name`, `value` (a number), optional `unit`,
`position`, `display`. `{"name": "f_yk", "value": 500, "unit": "MPa"}`.
A name that already exists is updated in place, not duplicated.

**`define_variable`**: a named formula that shows its value. `name`,
`expression` (plain math), optional `position`, `display`.
`{"name": "M_Ed", "expression": "q_Ed*L^2/8", "display": {"unit": "kN*m", "decimals": 1}}`.
Same-name: updated in place.

**`add_calculation`**: an unnamed formula with its value. `expression`,
optional `position`, `display`. Use `define_variable` when a later formula
needs the result.

**`add_text`**: a note, heading or label. `text`, optional `position`, `width`
(default 480), `textStyle` (`fontSize` 6–144, `fontWeight` `normal`/`bold`,
`fontStyle` `normal`/`italic`, `color` `#RRGGBB`). Plain text; a line break is
`\n`. No Markdown.

**`add_region`**: one region of any kind. `region`:
`{type, content, position, width, height, textStyle, display, backgroundColor}`.
`type` is `math`, `text`, `choice`, `program` or `solve` (the last three in
[structures](structures.md)). Math `content` is plain math. Do not use the
`latex` and `experimental` types.

## Changing

**`update_region`**: `regionId` and `patch` with any of `content`, `position`,
`width`, `height`, `textStyle`, `display`, `backgroundColor` (`#RRGGBB`, null
removes it). Omitted fields stay. The tool for changing a value, a formula, a
note, a place or a display unit; also in a report.
`{"regionId": "…", "patch": {"content": "L := 7 m"}}`.
`update_document_worksheet_expression` is its older form; do not use it.

**`rename_variable`**: `regionId` (the defining region) and `name`. Renames the
definition and every formula that uses it. Refused if the new name exists.
Never rename by editing text.

**`duplicate_region`**: `regionId`, optional `position`. A copy with a new ID.
A copied definition defines the same name twice: rename or change it at once.

**`delete_region`**: `regionId`. One region. Then read `evaluation.errors`:
formulas that used it now fail.

**`select_choice`**: `regionId` and `rowId` from `read_worksheet`. Picks a row
of a combo box; the table stays.

**`set_worksheet_settings`**: any of `showGrid`, `showBorder`, `unitSystem`
(`metric` or `imperial`). Values do not change; unpinned results change their
units.

**`tidy_layout`**: optional `gap` (default 20), `left` (0), `top` (0). The
editor's Arrange: one column from `left`, each note to the right of its formula
kept beside it, rows stacked by stored sizes. Refused when the sheet has a
picture or Python cell.

**`add_worksheet_picture`**, **`add_python_cell`**, **`update_python_cell`**,
**`delete_python_cell`**: see [structures](structures.md).

## Several changes at once

**`edit_worksheet`**: `operations`, 1 to 100, applied in order, saved as one
version or not at all. Each is an object with `action`:

| `action` | Fields | Same as |
| --- | --- | --- |
| `"add"` | `region` | `add_region` |
| `"update"` | `regionId`, `patch` | `update_region` |
| `"delete"` | `regionId` | `delete_region` |
| `"clear"` | none | removes every region (pictures, Python cells, settings stay) |
| `"duplicate"` | `regionId`, `position` | `duplicate_region` |
| `"rename"` | `regionId`, `name` | `rename_variable` |
| `"arrange"` | `gap`, `left`, `top` | `tidy_layout` |
| `"settings"` | `showGrid`, `showBorder`, `unitSystem` | `set_worksheet_settings` |
| `"variable"` | `name`, `value`, `unit`, `position`, `display` | `add_variable` |
| `"definition"` | `name`, `expression`, `position`, `display` | `define_variable` |
| `"calculation"` | `expression`, `position`, `display` | `add_calculation` |
| `"choice_select"` | `regionId`, `rowId` | `select_choice` |
| `"picture_add"` | `picture` | `add_worksheet_picture` |
| `"python_add"`, `"python_update"`, `"python_delete"` | `cell` / `cellId`, `patch` / `cellId` | the Python cell tools |

To rebuild a sheet: one call with `"clear"` first, then the new `"add"`
actions. Use `dryRun: true` first when the change is large; it returns the
`evaluation` of the edited sheet.

```json
{"documentId": "…", "requestId": "<uuid>", "expectedVersion": 4,
 "operations": [
   {"action": "update", "regionId": "…", "patch": {"content": "L := 7 m"}},
   {"action": "variable", "name": "b", "value": 300, "unit": "mm"},
   {"action": "arrange"}]}
```

## Answers that are not a save

| Answer | Meaning | Do |
| --- | --- | --- |
| 409 "Document changed; read again" | someone saved since your read | read again, reconsider the edit, send it with a new `requestId` and the new version |
| 422 with a reason | the edit was refused (bad notation, unknown region, ambiguous name) | fix what the reason names; nothing was saved |
| 503 with `retryable` | a passing fault | wait a few seconds, repeat the same `requestId` and arguments |
| 429 with Retry-After | rate limit | wait as told, repeat the same pending write |
| a lost answer (time-out, transport) | unknown whether it saved | repeat the same `requestId` and arguments; it is never applied twice |
| `evaluation.checked: false` | the formulas could not be checked now | call `evaluate_worksheet` |

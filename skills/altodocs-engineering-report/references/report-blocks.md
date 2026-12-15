# Report blocks: shapes, text, references, worksheets

Every tool that takes blocks (`create_document`, `append_document_blocks`,
`insert_document_block`, `replace_document_section`, and the append, insert
and replaceSection operations of `edit_document`) takes the same kinds. Fields
not shown are not accepted: a block with an unknown field is refused.

## Text blocks

```json
{"kind": "heading", "level": 1, "text": "Basis of design"}
{"kind": "paragraph", "text": "The beam carries the floor over the opening."}
{"kind": "quote", "text": "Text quoted from a source, with its source named."}
```

- Up to 20 000 characters per block. Headings are levels 1–6; keep a clean
  hierarchy, since sections and the table of contents follow it.
- Never write "Figure 3" or "section 2.1" as typed text: use a reference.

Formatting inside text: `**bold**`, `*italic*`, `~sub~` (γ~M0~), `^sup^`
(cm^3^), `$…$` for inline LaTeX maths, `[words](https://…)` for a web page.
`read_document` gives text back in the same notation, with each reference
followed by what it shows (`→"…"`); send text back as you read it.

## Lists and to-do lists

```json
{"kind": "list", "style": "number", "items": ["Check bearing length", "Confirm the span on site"]}
{"kind": "list", "style": "check", "items": ["[x] Loads agreed", "Section confirmed"]}
```

- `style`: "bullet", "number" or "check" (a to-do list). `ordered: true` is
  the older way to number. Items are strings, up to 500; in a to-do list
  `[x] ` at the start ticks an item.
- `update_document_list` keeps the block ID: `items` changes items by index
  (`{index, text}` or `{index, checked}`), `add` appends, `remove` takes
  indexes, `style` turns the list into bullets, numbers or a to-do list.
  `read_document` gives each item with its tick, so items ticked on site in
  AltoDocs can be read back.

## Tables

```json
{"kind": "table", "headers": ["Member", "Span [m]", "Section"], "rows": [["B1", "6.0", "IPE 300"], ["B2", "4.8", "IPE 240"]]}
```

- 1–50 columns, up to 500 rows; every row exactly as wide as the headers.
  Cells are text (up to 4 000 characters) and may hold references.
- Use a table for data you were given (a list from the user, CSV or
  spreadsheet values). Never type Project 271 facts or Load file values into
  one; use the live blocks below.
- `update_document_table_cell`: `row` and `column` count from 0, and row 0 is
  the header row. Adding or removing a row or column means replacing the
  table.

## Live blocks (they hold no values; they print their source)

```json
{"kind": "projectTable", "view": "klasser"}
{"kind": "projectTable", "view": "saerligelaster", "only": "SL2"}
{"kind": "sheetView", "fileId": "<spreadsheet id>", "sheetId": "<tab id>", "columns": "A:F", "rows": "1:24", "caption": "Member list", "displayType": "table"}
{"kind": "cadView", "fileId": "<2D drawing id>", "layoutId": "<layout id>", "annex": true, "title": "Plan, level 1"}
```

- `projectTable`: a Project 271 table. `view` is its id, for example
  "klasser" (classes), "normer" (standards), "afsnit" (construction
  sections), "aktoerer" (parties), "saerligelaster" (special actions),
  "udstyr", "kilderegister" (source register), "concrete", "steel"; an unknown
  id is refused with the full list. `only` shows one special action alone;
  `title` overrides the printed name.
- `sheetView`: a range of a spreadsheet of the same project, at most 20 000
  cells; `sheetId` from `list_spreadsheet_sheets` (default the first tab),
  `columns` like "A:D", `rows` like "1:10", shown as a numbered table or
  figure. Change the numbers in the spreadsheet, not in the report.
- `cadView`: an existing 2D drawing of the project (new ones are no longer
  made): its model, a paper layout
  (`cad_read_layouts` gives layout and viewport IDs) or one viewport.
  `annex: true` also prints the layout after the report.
- Load views are not a block kind: `insert_load_view` with the Load file
  (`fileId`, default the project's only one), `view` and `afterId`. Views:
  basis, densities, dead, sdl, live, wind, snow, seismic, imperfections, psi,
  combinations, cases, accidental, temporary, other, spec (with
  `specCaseId`), takedown (with `takedownId`), assignments, vertical,
  horizontal, reactions, verification. `parts` picks sections of a view (an
  unknown part is refused with the valid list). Read the Load file with
  `read_loads` first for the ids.

## Sketches

```json
{"kind": "drawing", "drawing": {"width": 800, "height": 400, "caption": "Loading on beam B1", "mmPerPixel": 10,
  "shapes": [{"id": "beam", "kind": "line", "startX": 100, "startY": 250, "endX": 700, "endY": 250, "width": 4},
             {"id": "q", "kind": "text", "x": 360, "y": 150, "text": "q = 4.5 kN/m"}]}}
```

A blank-background markup sketch: lines (with `arrow`), rectangles, circles,
dimensions and text, in pixels with (0,0) top-left; width 200–1600, height
150–1200, 1–150 shapes with unique ids. `mmPerPixel` makes a dimension print
its real length, in `unit` (`mm` by default, `cm`, `m`, `in`, or `ft` for feet
and inches). `update_document_drawing` replaces the whole drawing, so
repeat the shapes that stay. The method is in `altodocs-markup`.

## Pictures and figures

```json
{"kind": "picture", "source": {"uploadId": "<from request_picture_upload>"}, "caption": "North facade, existing lintel"}
{"kind": "figure", "caption": "Bearing detail at gridline 3", "fileName": "<the picture's file name>"}
```

Sources, marks and the empty-figure workflow: see `report-pictures`.

## Calculation blocks

```json
{"kind": "beam", "config": {}, "loadSetup": {}}
{"kind": "designApp", "app": "foundation", "input": {}}
{"kind": "frame"}
{"kind": "strutTie"}
{"kind": "schedule", "app": "beam", "name": "Floor beams"}
```

Each is analysed when saved. Shapes, fields and the tools that change them are
in `member-checks`.

## Worksheets inside a report

```json
{"kind": "worksheet", "regions": [
  {"type": "text", "content": "Line load on B1", "position": {"left": 0, "top": 0}},
  {"type": "math", "content": "g_k := 3.0 kN/m", "position": {"left": 0, "top": 40}},
  {"type": "math", "content": "q_k := 4.5 kN/m", "position": {"left": 0, "top": 90}},
  {"type": "math", "content": "L := 6.0 m", "position": {"left": 0, "top": 140}},
  {"type": "math", "content": "q_d := 1.35*g_k + 1.5*q_k", "position": {"left": 0, "top": 190}},
  {"type": "math", "content": "M_Ed := q_d*L^2/8", "position": {"left": 0, "top": 240}, "display": {"unit": "kN*m", "decimals": 1}}
]}
```

- Give `regions` (plain math, as typed) or `expressions`
  (`{key, latex, unit}`, LaTeX), never both; prefer `regions`. Use math and
  text regions; a definition shows its own value, so never add a second
  region to display it.
- Reading order is top to bottom by each region's vertical centre, then left
  to right: a formula must sit lower than everything it uses. Start the
  column at left 0 (the report gives the margins) and leave about 50 px per
  line.
- `display` sets a result's `unit`, `decimals` and `format` (decimal,
  engineering, percentage). `showGrid`, `showBorder` and `unitSystem`
  ("metric" or "imperial") are block options.
- After saving: `read_worksheet` (`documentId`, `canvasId` = the block ID)
  for region IDs, and `evaluate_worksheet` for results. Every worksheet edit
  answers `evaluation.errors`; fix each before you report.
- Change one formula with `update_region` (`regionId`, `patch`); add with
  `add_variable`, `define_variable`, `add_calculation`, `add_text`;
  `edit_worksheet` batches region actions, and its `clear` action empties the
  worksheet to rebuild it in one call. All take `canvasId`.
- `update_document_worksheet_expression` is an older form of `update_region`.
- Python cells are saved, never run by the tools: never report their output
  unless you read it back after the user ran them in AltoDocs.
- `evaluate_calculation` checks a formula without saving anything; it is not
  proof that the saved worksheet works.

## References and links

A reference is `[[ref:<target>|<format>]]`. Copy markers from
`list_reference_targets` rather than building them.

| Target | Formats and what they print |
| --- | --- |
| region:(worksheet block ID):(region ID) | varResult "q_k = 4.5 kN/m"; typeAndNumber the value with its unit; numberOnly the name |
| A heading's block ID | full "1.2 Loads" (default); typeAndNumber "section 1.2"; numberOnly "1.2" |
| A figure's or picture's block ID | full "Figure 3: caption"; typeAndNumber "Figure 3"; numberOnly "3" |
| annex:(attachment id) | typeAndNumber "Bilag A"; numberOnly "A"; full "Bilag A: name" |

- Markers work in paragraphs, headings, quotes, list items and table cells.
  A target that does not exist is refused when you write it. One that later
  disappears reads back as `→"?? …"`: fix or remove it.
- The words follow the template's language (Danish labels in a Danish
  report).
- `[[doc:<file id>]]` links a file of the same project (shown by its title),
  `[[doc:<file id>|words]]` with your words, `[[doc:<file id>#page=12|words]]`
  a page of a PDF. A Load file cannot be linked; link the report that shows
  its loads. File IDs come from `get_project_map`.
- A file that is also attached as an annex is named with its annex reference,
  not a link: the edit answers a warning when you link one.

# Sheets and reinforced concrete

## Drawings on sheets

`set_bim_project_info {name, number, client, …}` fills every title block. A
sheet is `add_bim_sheets {number, name, size: "ISO A1"}`;
`place_bim_views {sheet, view, scale}` puts a
plan, a section or the 3D view on it, and answers with a `warning` when the
view reaches past the paper (choose a smaller scale or a larger sheet).
A view takes more room than its `size` says: its level names, grid bubbles
and what it shows of a linked model are drawn too. So after placing, and
after moving a view with `modify_bim_elements {id, fields: {at}}`, read
`sheets` in the answer: it
names a view that reaches past the frame and views that lie over each other.
Move the view, place it at a smaller scale, or give the sheet a larger paper
(`modify_bim_elements {id, fields: {size: "ISO A0"}}`), then look at the sheet: `view_bim_model`
with its number. `export_bim_model` saves the sheets as one PDF in the
project. That PDF follows the model: every later save prints it again in its
place, so a report that has it as an annex shows the model as it is. To print
a PDF exported before again, export with its `fileId`.

## Reinforced concrete: bars, lists and detail drawings

- `reinforce_bim_members {host | hosts, cover, grade, grade_stirrup, …}` lays the bars the
  engineer gives (count, diameter, spacing: from the design, a calculation
  or the user; the engine sets none) inside the cover, checks that they fit
  and says what to change. Always give `grade` as the project names it
  (e.g. `"B500B"`); left out, it is CA-50, a Brazilian grade. Reinforcing a
  member again replaces the bars it laid. Members alike share a
  preset (`set_bim_reinforcement_presets {name, kind, params}`), used as
  `reinforce_bim_members {preset}`.
- `check: "EN 1992-1-1"` with `exposure` (X0, XC1 … XS3), `fck` and `fyk`
  adds `notes` to the item's answer, each naming a clause where the bars fall
  short of the usual detailing limits: cover, bar sizes and spacings,
  stirrups, least and most steel. They are notes on detailing, not a design:
  no resistance is checked. They use the standard's recommended values
  (structural class S4). In Denmark the cover is the Danish annex's
  (DS/EN 1992-1-1 DK NA, minimum cover by exposure class without structural
  classes; the values the app works with are at
  altodocs.io/eurocodes/en-1992-1-1/): take `cover` from the project's basis
  (A1) or the user, and read a cover note against the Danish annex instead of
  passing it on as a finding. Tell the user the other notes.
- Lists, read with `read_bim_model` (nothing changes):
  - `what: "steel_list"`: every bar by member and mark (N1, N2 …) with its
    shape, count, cut length and weight, and a summary by grade and diameter.
  - `what: "quantities"`: concrete m³, formwork m² and rebar kg (and kg/m³)
    by level and category (`list.by` splits by a parameter's values,
    `list.categories` keeps some).
  - `what: "cut_plan"`: the stock bars to buy and what is cut from each. It
    needs `list.stock_length` (mm): a purchase, so from the user or a
    document; `list.kerf`, `list.min_offcut` and `list.coil_to` refine it.
  `level` and `list.ids` (members or bars) narrow each. For the bending
  shop, `export_bim_model` writes the same as a download:
  `{format: "xlsx", table: {kind: "steel_list", level?, ids?, stock_length?}}`.
- `add_bim_rebar_details {hosts, sheet?, scale?, stations?, list?}` draws each
  reinforced member in detail: a beam's elevation with a section at each
  zone of stirrups, a column standing up, a footing or a floor in plan,
  every set of bars tagged `N1 3 ø20 C=5940` (mark, count, diameter, cut
  length) and its steel list under it. A member without bars is refused:
  reinforce it first. Its view is named after the member ("Beam 100006
  Detail") and is looked at by that name with
  `view_bim_model`. With `sheet` the details are placed on it and, when the
  sheet holds only details, laid out in rows from the top left as the model
  is saved: the item's `arranged` says so, or why not (they do not all fit:
  a larger paper or a second sheet). Look at the sheet before exporting it.
  To place them yourself, move each viewport with
  `modify_bim_elements {id, fields: {at}}` (the ids are in the answer) in the
  same change, and they are left where you put them. After the bars change,
  `add_bim_rebar_details {hosts}` on the same member draws it again in its
  place.

---
name: altodocs-bim
description: Build and change BIM models (BIMCraft .bimc files) in an AltoDocs project — levels, grids, steel columns and beams by catalogue profile, concrete slabs and footings, rule-based rebar with EN 1992-1-1 detailing notes, steel lists, concrete quantities, cut plans and reinforcement detail drawings, sections, sheets — start one from a Revit (.rvt) or IFC file the user has, read their quantities and schedules, find where two models clash, and save their drawings as PDF or the model as IFC4. Use when the user asks for a 3D building or structural model, gives a Revit or IFC file to build on, wants models combined or checked against each other, or asks for sections or IFC; not for 2D CAD drawings or structural analysis.
---

# BIM models

A BIM model is a `.bimc` file of a project, run by the BIMCraft engine on the
server. `create_bim_model` makes one (empty with Level 1 at 0 and Level 2 at
3000 mm, or read from an IFC model of the project with `fromIfcFileId`);
`edit_bim_model` changes one against the version you read. Both run a
**script**: the engine's own commands, one per line, as
`{command, params, as}`.

The two starting levels are moved or renamed, never made again: in a new
model Level 1 has id 100000 and Level 2 id 100001 (in any other model,
`read_bim_model` `summary` gives each level's `id`), and
`modify {id: 100001, elevation: 3500}` puts Level 2 at 3500 mm
(`name` renames it). A `level` with a name the model has is refused; the
number in that refusal is the new level's, not the one to move. Further
levels are `level {elevation, name}`.

## How the work goes

Models are built by prompting. The user does not model by hand: they say what
they want, and in AltoDocs they open the model to look at it (each model of
the project as a layer, filters by kind, type and level, a click for an
element's properties, clashes between models). So every change is yours to
make, and to make right the first time:

1. **Say what you will build before building it**, as numbers the user can
   check in one look: levels with elevations, the grid (axes and spacings),
   each kind of member with its type and how many, where it starts and ends.
   Take every number from the project's documents, the architect's model or
   the user. A number none of them gives is an assumption: say it, and send
   it in `assumptions` with the script (a line each, the number and what it
   stands for: "Pile spacing along the hall 3.0 m: no document gives it").
   The list is kept with the model and shown to the user beside it; send it
   again without a line once the user or a document settles it. A structure
   is regular: write it as spacings and counts, not as a list of coordinates.
2. **Build it in one script**, and run it: a script is one change, so a
   refused line saves nothing and the answer names the line. A `dryRun`
   first means sending the whole script twice, and tells no more than that.
   It is worth it only when a save sets other things going (a model whose
   sheets' PDF is printed again and whose views stand in reports), or to
   read a script's warnings before a version is made.
   Place members on the grid by arithmetic from the numbers above, so a
   changed spacing moves everything with it.
3. **Check it** before reporting: a picture (`view_bim_model`), the counts and
   quantities (`read_bim_model`, a `schedule` per category; for concrete
   `what: "quantities"` and `what: "steel_list"`), and
   `find_bim_clashes` against the models it stands in. Read what the save
   itself found: `sheets` (a view past its sheet's frame, or two views over
   each other), `exports` (the PDFs printed again, or why one was not),
   `register` (what Project 271 does not list) and `pictures`.
4. **Report** what was built as counts and quantities, what is provisional,
   and what is still open. Give the model's link.

### From photos or a sketch

When the user gives photos, a sketch or a description and says to estimate:

1. Read off what can be counted: storeys, bays in each direction, what the
   members are (columns, walls, flat slabs or beams), where the core stands.
2. Estimate each size the pictures do not give, from what is usual for that
   kind of building (a storey height, a bay, a slab thickness, a column
   size), and say it as a number.
3. Every estimated size goes in `assumptions`, a line each with what it was
   read from: "Storey height 3.5 m: estimated from the photo, a door is
   about 2.1 m". A size counted from the pictures is said as counted.
4. Build the regular structure by arithmetic from those numbers, in one
   script. Do not stop to ask for a size the user told you to estimate: build
   it, show it (`view_bim_model`), and list what was assumed, so the user
   corrects numbers instead of answering questions.
5. A model that will be analysed is built by the section "A model that will
   be analysed (FEM)" below.

A project's models usually come in this order: the architect's file (Revit or
IFC) as a model of its own; the structure as a second model that shows the
architect's; a combined model of them all for looking and for clashes; then
sections and sheets of the structure, and their place in the documentation.
The sections below follow that order.

## Starting from a file the user has

An architect's model usually reaches the user as a Revit file (`.rvt`) or an
IFC file. The user can drop either on the project in AltoDocs: a Revit file
becomes a BIM model there and then, an IFC file is kept as it is (make a BIM
model from it with `fromIfcFileId` when it is to be tidied, built on or
checked for clashes). Look for the model in the project before asking for the
file. When the user gives the file to you instead, send it with
`request_model_upload` and one HTTP PUT to the address it returns, then
`create_bim_model` with `fromUploadId`. The file never passes through you as
text; if your workspace cannot reach the address, say so, and that the user
can drop the file on the project in AltoDocs.

A Revit file comes in as a **starting geometry**, not a copy. Levels, walls
with their types, floors, roofs, doors and windows are read. Columns come in
as rectangles at their place and height: the section is not read. Stairs and
other families come in as boxes. Grid lines, model lines, groups and rebar are
left out: ask the user for the grid, or set it out from the walls. The answer
says so in `imported` and `skipped`: report both to the user in plain words,
never as a success without limits.

Then tidy before building, in this order:

1. `read_bim_model` with `what: "extents"`. It gives the model's box in plan,
   the elements standing **apart** from the rest (a stray point far away) and
   the **volumes**: things placed at a point with a footprint far larger than
   a member. After an import these are usually a neighbouring building, the
   terrain, or the air of a room modelled as one block, and they hide the
   building in every view.
2. Tell the user what you found, by what it is and how large, and ask before
   deleting anything that might be part of the building. Then `delete` them.
3. `view_bim_model`: the 3D view with `hide: ["levels"]`, a plan by its
   level's name, and a part of either with `region`.
4. Give imported columns and floors their real types before anything is
   scheduled from them, and add what the structure needs on the imported
   levels (grids, columns, beams, footings).

The architect's file is theirs: when they publish a new one, a new model is
made from it; your changes stay in your own model.

## A structural model beside the architect's

The architect's model and the structure are two models of the project. Keep
the imported model as the architect's (name it after their file, tidy it, add
nothing to it) and build the structure in a model of its own that shows the
architect's as a **reference**:

1. `create_bim_model` for the structure. Its script starts with
   `link {file: "<the architect model's documentId>", name: "Architect"}` and
   a `level` for each level of the architect's model that the structure uses,
   with the same name and elevation (its `summary` lists them).
2. The reference is grey in every view and in the app's 3D view (a picture
   of the structure alone: `view_bim_model` with `references: false`). It cannot be
   changed from the structure, and it is not counted, scheduled or exported
   with it: the structure's quantities are the structure's alone.
3. The reference follows its file. When the architect's model changes, the
   structure shows the new one at its next view or save.
4. A new revision from the architect is a new model made from their new file.
   In the structure, `delete` the old link's element and `link` the new
   model. Nothing of the structure hangs on the reference, so nothing is lost;
   then look where the two no longer agree.

### A large reference: a scan, a whole plant, a neighbour

Every save draws all views of the model again (each plan, section and sheet,
and the 3D view), with every element of what it links in them. A reference
of thousands of elements makes each save slow, however small the change.

- Link only what the model needs. From a scan or a large model, first make a
  copy cropped to the part the structure stands in (a model of its own, with
  the elements around the work and nothing else) and link that copy. A
  reference of a few hundred elements costs nothing; several thousand make a
  save take a minute.
- A save that took long says so in `slow`, with the seconds and what was
  drawn. Act on it before the model grows: crop the reference, or keep fewer
  views.
- A save that takes longer than a call can wait answers `saving: true`. The
  change is not lost and must not be sent again. Call `read_bim_model`: it
  waits for the save, answers with the new version, and carries the change's
  own answer (each line's result) in `earlierSave`, or why it was not saved.
- If your app itself reports that a call timed out, the change may still have
  been saved. Read the model's version before repeating anything: a version
  that rose holds the change.
- One model is worked on at a time: while a save runs, other calls on BIM
  models wait for it. Send calls one after the other, not side by side.

### All models of a project together

When the user wants the models seen together (the architect's, the structure,
a supplier's, the existing buildings), make a **combined model**: a model
whose script only links the others, one `link {file, name}` each, up to
twelve. It holds no elements of its own, so each model stays its owner's and
the combined one always shows their latest versions. An IFC file of the
project is linked the same way. In AltoDocs the person sees each linked model
in its own colours, can hide or fade any of them, looks through their
elements by kind, type and level (**Elements**), and sees where two of them
clash (**Clashes**). A new model there also becomes the combined one in one
click ("Show every model of the project here").

### Where two models clash

`find_bim_clashes` compares a model with every BIM model it links (the
structure with the architect's), or, in a combined model, the linked models
with each other; `with` names one other model. Two elements clash when they
share more than 10 mm in every direction; elements that only touch do not. The
answer counts the clashes by the kinds they are between and lists the deepest
with each element's model, id, type and level, and where it is.

- Run it after building or moving members, before you report that the
  structure fits.
- Sort what you find before telling the user. A **mistake of yours** (a beam
  through a window, a column in a doorway) is fixed with `edit_bim_model` and
  searched again. **The same thing in both models** (the architect drew the
  concrete wall the structure also holds) is no mistake: say so, by kind and
  number, and ask whether it stands. Anything else is the user's to decide:
  name it by what the two elements are and where.
- `accept_bim_clashes` records that a clash stands, with the user's reason.
  Only on the user's word for those clashes, never to make a list shorter. An
  accepted clash is counted, not listed, here and in the app.
- A linked IFC file is not compared by this tool (the answer names it in
  `notCompared`): make a BIM model from it first, or point the user to
  **Clashes** in the model's window, which compares IFC files too.
- **Inside one model** (new steel against the existing structure it stands
  in, beams against a stair): make a view filter for each part and give the
  two names in `within`. By phase:
  `filter {name: "New", categories: ["beams", "structural columns"], rules: [{field: "Phase Created", op: "equals", value: "New Construction"}]}`
  and the same with `"Existing"`; by kind: a filter per list of categories.
  Members that are joined share volume and are listed too (a beam framing
  into a column): tell those from real clashes by where they are, and say
  which are which.

### Materials are read by colour

A structural model is read at a glance by what each part is made of. Use the
user's convention when they give one; ours is: load-bearing concrete bright
green `#39ff14`, steel dark red `#8b0000`, insulation that belongs to the
structure orange `#ff8c00`. Name the materials in the project's language and
make them first:

- `material {name, color, cut?}`; `cut` is the pattern a section or plan
  shows where it cuts the material.
- **Reinforced concrete is cut white** (`cut: "none"`): its outline and its
  bars, nothing else, as structural drawings show it. The stipple
  (`cut: "concrete"`) is for unreinforced concrete only: blinding, lean-mix
  fill. Insulation is `cut: "insulation"`. So a project has two concrete
  materials: the reinforced one and one for blinding.
- **Footings and slabs on the ground stand on blinding**, 50 mm of the
  unreinforced material unless the user says otherwise: a floor of a blinding
  type under a slab (open where a footing stands), a strip footing of a
  blinding type 100 mm wider under each strip footing, and a pad 200 mm wider
  under each pad footing, painted with it. Say so in the notes of a detail.
- Walls, floors and roofs take it in their type's layers:
  `type {category: "wall", name, layers: [{function: "structure", material, thickness}]}`.
- **Steel is the library's own material `Metal`, given the steel colour**:
  `material {name: "Metal", color: "#8b0000"}`. A catalogue beam type is made
  without a `material` (`type {category: "beam", name, profile}`): it is of
  Metal then, and only a catalogue profile of Metal has a weight in
  schedules. Of any other material it weighs 0 there. A steel section that is
  not in the catalogue (a flat bar, a plate) names it:
  `type {category: "beam", name, width, depth, material: "Metal"}`; it has no
  weight in schedules: work it out from its section and length, and say so.
- Concrete beams and strip footings take their material in the type:
  `type {category: "beam", name, width, depth, material}`.
- Structural columns and pad footings have types without a material: after
  placing them, `paint {ids: [...], material}` (steel columns with `Metal`).
  Their weight does not depend on it. The paint's colour is in the pictures,
  the 3D model and an exported IFC file.

There is no command for a pile or a brace. A pile is a structural column of a
type named as one, placed below its footing (`structural_column {at, type,
level, base_offset, height}`) and painted as concrete; a brace is a beam from
one level to the next (`beam {points, type, level, offset, end_offset}`). Say so when you report quantities: piles are
scheduled among the structural columns.

### Stairs, railings and repeated members

- `stair {start, end, top_level, width, type}` builds a stair to the next
  level; its stair type says what it is made of. Concrete: `type {category:
  "stair", name, waist: 150}`, a slab under its steps. An open steel stair:
  `type {category: "stair", name, construction: "stringers", tread_thickness,
  riser_thickness: 0, stringer_width, stringer_depth, material: "Metal"}`,
  e.g. 12 by 250 flat-bar stringers down its sides. `landings`, `spiral`,
  `path`, `sketch` and `multistorey` give turned, curved and many-storey
  stairs (`list_bim_commands` gives each).
- A guardrail on a landing is `railing {path: [[x, y], …], level,
  base_offset}`: it runs along the points, at that height in mm over the
  level.
  A railing on a stair or a ramp made by `stair` or `ramp` is
  `railing {host}`. Its type sets the rail's height and the balusters'
  spacing (`type {category: "railing", name, height, spacing}`).
- `copy {ids, by: [dx, dy, dz]}` copies elements, `dz` mm higher; a script
  line's reply names the new ids (`@b = beam {…}` then `"ids": ["@b.ids.0"]`).
  There is no array: members that repeat along or up a building are a copy
  each, or a line each with their own `level` and `offset`. `modify` takes a
  level by its name (`level: "Level 3"`).

### Drawings on sheets

`project_info {name, number, client, …}` fills every title block. A sheet is
`sheet {number, name, size: "ISO A1"}`; `place {sheet, view, scale}` puts a
plan, a section or the 3D view on it, and answers with a `warning` when the
view reaches past the paper (choose a smaller scale or a larger sheet).
A view takes more room than its `size` says: its level names, grid bubbles
and what it shows of a linked model are drawn too. So after `place`, and
after moving a view with `modify {id, at}`, read `sheets` in the answer: it
names a view that reaches past the frame and views that lie over each other.
Move the view, place it at a smaller scale, or give the sheet a larger paper
(`modify {id, size: "ISO A0"}`), then look at the sheet: `view_bim_model`
with its number. `export_bim_model` saves the sheets as one PDF in the
project. That PDF follows the model: every later save prints it again in its
place, so a report that has it as an annex shows the model as it is. To print
a PDF exported before again, export with its `fileId`.

### Reinforced concrete: bars, lists and detail drawings

- `reinforce {host | hosts, cover, grade, grade_stirrup, …}` lays the bars the
  engineer gives (count, diameter, spacing: from the design, a calculation
  or the user; the engine sets none) inside the cover, checks that they fit
  and says what to change. Always give `grade` as the project names it
  (e.g. `"B500B"`); left out, it is CA-50, a Brazilian grade. Reinforcing a
  member again replaces the bars it laid. Members alike share a
  `reinforcement_preset {name, kind, params}`, used as `reinforce {preset}`.
- `check: "EN 1992-1-1"` with `exposure` (X0, XC1 … XS3), `fck` and `fyk`
  adds `notes` to the line's answer, each naming a clause where the bars fall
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
- `rebar_detail {hosts, sheet?, scale?, stations?, list?}` draws each
  reinforced member in detail: a beam's elevation with a section at each
  zone of stirrups, a column standing up, a footing or a floor in plan,
  every set of bars tagged `N1 3 ø20 C=5940` (mark, count, diameter, cut
  length) and its steel list under it. A member without bars is refused:
  reinforce it first. Its view is named after the member ("Beam 100006
  Detail"; `rename` gives it another name) and is looked at by that name with
  `view_bim_model`. With `sheet` the details are placed on it and, when the
  sheet holds only details, laid out in rows from the top left as the model
  is saved: the line's `arranged` says so, or why not (they do not all fit:
  a larger paper or a second sheet). Look at the sheet before exporting it.
  To place them yourself, move each viewport with `modify {id, at}` (the
  ids are in the answer) in the same script, and they are left where you
  put them. After the bars change, `rebar_detail {hosts}` on the same member draws it
  again in its place.

## A model that will be analysed (FEM)

A FEM model can be made from a BIM model where the FEM tools are listed
(they are not listed to every account; the skill altodocs-fem, read with
`read_skill`, holds that method). It reads the structure as it is modelled: walls and
floors by their centre lines and planes, columns and beams by their axes.
What does not meet in the BIM model does not carry in the analysis. So:

- **Floors are `structural: true`**, and their outline reaches every wall and
  column they rest on: to the walls' centre lines and over the columns'
  centres. A floor's top is at its level (or `offset` over it).
- **Walls stand storey over storey on the same line**, each from its level
  to the level above (`wall {points, level, top_level}`, or no height at
  all: up to the next level). The same for **columns**, level to level, one over the other. A
  wall or column given a `height` that stops short of the floor above
  carries nothing from it.
- **A hole is an opening, not a notch**: a stair or a shaft is the floor's
  `openings` (`floor {boundary, openings: [[[x,y],…]], …}`) or a `shaft`
  through several floors, with the outline left whole. Doors and windows are
  `door` and `window` in their wall. A door without a `type` is 900 x 2100 mm
  (the starter types are `Single 900 x 2100` and `Single 800 x 2100`); for
  another size make the type first (`type {category: "door", name, width,
  height}`).
- **Foundations**: `footing {at, level}` under each column and
  `strip_footing {points, level}` under each bearing wall, at the lowest
  level. The analysis holds a wall or column where it stands on the ground
  or on a footing; the footings themselves are not analysed.
- **Only what carries** goes in the model that is analysed: every wall of it
  is taken as a bearing wall. Partitions and cladding belong in the
  architect's model.
- Materials are read from the type: a steel profile ("HEB 240"), a type
  named as steel or made of a steel material, or an element painted with
  one, is steel (a steel material is `Metal`, or one named steel or stål);
  everything else is taken as concrete.

A changed BIM model does not change a FEM model made from it: a new FEM model
is made from the new version.

## A model in the structural documentation

In a project with Project 271 the model is part of the documentation (A3,
drawings and models), and the facts come first:

- Read `read_project_facts` and the project's documents before modelling.
  Build what they state: the system, the members named, the spacing. What they
  state without a size (a pile, a brace) is modelled with a type named as
  provisional; what they do not state at all is left out and named as open.
- Where the architect's model and Project 271 disagree (a length, a slope),
  say so. A size measured in the architect's model is recorded in Project 271
  with that model as its source.
- Then follow "A3: drawings and models" of the skill
  `altodocs-structural-documentation` (reference `documents`): the models and
  their sheets go in Project 271's register, the sheets' PDF is attached to
  A3.1.

### A view of the model in a report

A plan, a section, a sheet or the 3D view goes into a report as a picture
block whose source is the model: `{fileId: "<the model's documentId>", view:
"A-A"}`, the view named as `view_bim_model` names it (`references: false`
leaves the linked models out). The figure stays linked to the model: each time
`edit_bim_model` saves the model, the pictures of its views are drawn again in
the reports that show them, and its answer names those reports (`pictures`).
A report it could not reach (changed meanwhile, or a picture with marks made
in AltoDocs on it) is named with the reason; draw that picture again with
`edit_document` and the operation `pictureRedraw`. Never paste a screenshot of
a view in its place.

A figure frames its view (`fill_document_figure` with `framing`, or later
`update_document_picture` with `framing`): `hide` (categories left out:
`["levels", "roofs"]` to see the frames), `region` (two corners in mm: the part
shown), `azimuth` and `elevation` (a 3D view's angle) and `colours` (a colour
per view filter of the model). The framing is kept with the figure and applied
at every drawing. Look at it first with `view_bim_model` and the same fields.

- **A figure that explains, coloured from the model.** Make a view filter in
  the model per group the figure shows (`filter {name, categories, rules}`,
  e.g. one per construction section of Project 271, named as the section is:
  "KA1 Betonkonstruktioner"), then give each its colour in `colours`. The
  model holds which element is in which group; the figure only colours it.
  Colour by material in the convention above (concrete `#39ff14`, steel
  `#8b0000`): where a group mixes materials (a canopy of steel frames on
  concrete piles), make a filter per material instead, e.g. by `Type`
  `begins-with` "Pæl". A label's text takes a darker shade (`#2a7d14` for
  concrete) or the ink colour when it names a mixed group.
- **Labels and numbers on it** go on with `annotate_document_picture`, each
  label with `background: "white"`. Number what a table beside it lists (an
  interface G1, G2 … as Project 271 lists them), so the reader finds the row.
- **Give a region when it carries marks.** Without one, the view is fitted to
  the whole model and moves when the model grows; with one, the frame is fixed
  and the marks this tool drew are drawn again on the new view, still on what
  they point at.

## Reading a model

- `summary` names the levels with their elevations, the counts and the types.
- A `schedule` of a category is the short way to read many elements: a row
  each, with Type, Level and sizes.
- Totals by type (steel weight per profile, lengths per type): sort by the
  field, group, and mark what is summed:
  `schedule: {fields: ["Type", "Count", {name: "Length", total: true}, {name: "Weight", total: true}], sort: ["Type"], grouped: true}`.
  A row is then a type with its count and sums, and `totals` the whole.
  `grouped` without `sort` is one row for everything, and a field without
  `total` is empty where a group's values differ.
- `elements` gives each element's fields for a change, with levels by name. A
  long list comes in parts: go on from `nextOffset`.
- An element id from the user (they click an element in the app's viewer,
  whose card gives its id, type, level and sizes) is read with `elements`
  before it is changed. An element of a linked model is changed in that
  model's own file: the card names it.

## Commands

Never guess a command's parameters: read them with `list_bim_commands`
(`filter: "beam"`, or `commands: ["reinforce"]`). Millimetres; x east,
y north, z up.

- Steel: `type {category: "structuralcolumn" | "beam", name, profile: "HEB 240" | "IPE 300"}`,
  then `structural_column {at, type, level}` and `beam {points, closed?, type, level}`.
- Concrete: `type {category: "floor", name, thickness}`, `floor {boundary, openings?, type, level, structural: true}`
  (`openings`: the holes in it, each a loop of corners), `footing {at, type, level}` under a column,
  `strip_footing {points, type, level}` under a wall.
- Levels: `level {elevation, name}`; an existing one is moved with `modify {id, elevation}`.
- Rebar by rule: `reinforce {host | hosts, cover, grade, bottom, top, stirrup…}`; it
  checks that the bars fit and says what to change ("Reinforced concrete" above).
- Views: `section {start, end, name}`; sheets: `sheet {number, name}` then `place {sheet, view}`.

Name a line's result with `as` and refer to it later as `"@name.id"` (or
`"@name.ids.0"`), so one script builds the whole model. A script is one
change: a refused line saves nothing, and the answer names it, so a script
is run, not tried first (`dryRun` sends it twice; see "How the work goes").
Commands that read or write files are refused;
files come in and go out through these tools only, and `link` names a model
of the project by `file`, never by a path.

Check the work before reporting it: `view_bim_model` shows the 3D view, a
plan, a section or a sheet (`hide` leaves categories out of the picture and
`region` shows a part; neither changes the model); `read_bim_model` gives a
summary, extents, elements, a schedule (grouped rebar is a bar schedule), or
the steel list, quantities and cut plan.
`export_bim_model` saves sheets or views as a PDF, or the model as IFC4, as a
file of the project; give the link from the answer. It also makes a download
for the user: one view as `png`, `svg` or `dxf` (name it in `views`), the 3D
model as `glb`, `obj` or `stl`, or a table as `csv` or `xlsx`: a schedule
of a category (`schedule: {category}`) or a list (`table: {kind}`). That answer holds `download.url`, valid for
30 minutes: give the user that link, and say it is not a file of the project. The model is geometry,
quantities and drawings: no structural analysis is done and no member's
resistance is checked, and none may be claimed. The EN 1992-1-1 notes are
detailing notes only.

# The Load file

A project's loads live in its Load file: a file of its own that A1 prints
(chapter 6), A2 uses (load takedown, member loads) and beam blocks and
schedules take their loads from. Open the `loads` toolbox.

## How the tools are called

- `list_load_files` takes `projectId`. `create_load_file` takes `projectId`,
  `title` and optionally a `presetId`.
- Every tool that reads or changes the Load file takes `documentId` (the Load
  file) and its own input in `args`:
  `{"documentId": "<load file>", "args": {"kind": "live", "presetId": "A1"}}`.
- Four tools work on a **report** instead: `insert_load_view`,
  `apply_loads_to_beam`, `apply_loads_to_frame` and
  `read_verification_summary`. There `documentId` is the report; the writes
  also take `requestId` and `expectedVersion`. The Load file is `fileId` in a
  load view and `loadFileId` in the two apply tools.
- An answer with `saved: true` is saved. `saved: false` changed nothing, and
  `result.error` says why. There is no version check: make one change at a
  time and read back with `read_loads`.

## Before building

- `list_load_files`: a project normally keeps one. Project 271 names the one
  its documents use; `create_load_file` only when there is none. Creating an
  SBi 271 document starts one from Project 271's load facts if needed: the
  consequence class, wind, snow and seismic switched on as the form says, and
  one imposed area, for Project 271's imposed-load category (none when it is
  empty).
- The combination table follows the file's actions by itself. It is written
  with the first variable action (an imposed area, wind or snow switched on)
  and follows every later change; a file created with a preset, or started
  from Project 271's load facts, has it from the start. The answer's
  `warnings` say when rows were written. A table somebody edited by hand is
  kept: `set_loads_basis` with `combinationSet` (`"simple"` or `"full"`)
  writes the standard set again.
- What you state stands. A wind or snow case takes the `name` you send with
  `set_load_action`. A preset row (`presetId`) takes the `name`, `use`, `cat`,
  `qk`, `pointQk` and `ref` you send with it, and gives only the rest.
- `read_loads`: what is there, with every derived value and every problem the
  file reports. `read_loads` with `mode` (wind, snow, seismic, imperfection,
  or snow-drift) also returns that mode's input fields, units and choices.
- `read_loads_guide` once before building more than a single row: every
  preset, every view and the recipes. It serves both assistants; its first
  table says which tool does a job here where the app's assistant uses
  another.
- `get_file_links` before a change: which documents and members follow the
  file.

## Building it, in this order

1. **Basis** (`set_loads_basis`): `nationalAnnex` (DK), `enabled` (for
   example `{"wind": true, "snow": true}`), `applyKfi`, `limitStates` (ULS,
   SLS, ALS), `fire`, `combinationSet` (simple or full), `combineImposed`
   and `floorReduction`. Only the fields you send change. The consequence
   class is Project 271's: when Project 271 states one, every tool call
   copies it into the file (CC3+ becomes CC3), so a class set here does not
   last.
2. **Defined loads** (`add_load_row`, `update_load_row`, `delete_load_row`):
   `kind` is dead, sdl or live.
   - Dead, derived: `elementKind` (slab, wall, beam, column), a `material` or
     `materialId` from the densities, and the section (`thicknessMm`; `bMm`
     and `hMm`; `dMm`; or `areaMm2`; a column also `lengthM`). The file works
     out the self-weight.
   - Dead, typed: `value` and no material, for a weight from a declaration.
   - Superimposed dead: `value` with `applyAs` (surface, line, point) and
     `source` (flooring, facade, installations, machine, custom), or a
     material with `thicknessMm`.
   - Imposed: `presetId` (A1, B1, C1 … or a barrier) or `qk` with `cat`;
     `pointQk` for the point load.
   - Every row may carry `sourceId` (a source register ID) and `status`
     (Oplyst, Antaget, Afventer, Godkendt). Antaget and Afventer rows are open
     items in Project 271.
3. **Actions** (`set_load_action`): `modeId` (wind, snow, snow-drift,
   seismic, imperfection), `inputs` keyed as `read_loads` with `mode` lists
   them, `newCase` to add a case, `from` to copy one, `primary` for the case
   that feeds the combinations and the specifications. The answer gives the
   case id and its key results: quote those.
4. **Special loads** (`set_action_type`), below.
5. **Load specifications** (`add_load_spec`, `add_load_spec_rows`): one per
   surface or line build-up (roof, floor, deck), with `code` ("B.10"),
   `name`, `form` (surface, line, point), `orientation`, and `rows`. A row
   cites a defined load (`defId`), the calculated snow (`snow`: sUniform or
   sMax) or wind (`wind`), or carries `value` with `group` (dl, sdl, live,
   snow, wind, or "type:" and an action type's id). This is what members and
   the report cite ("B.10 Floor slab").
6. **The load path**, which is the analysis of A2.1 ([analysis](analysis.md)):
   - a beam: `set_load_assignment` (specification and tributary width);
   - a frame: `set_load_takedown`; with its column and rafter sections and
     its base fixity it also gives the column-base reactions;
   - a wall line or a column summed storey by storey to its footing:
     `set_line_takedown`;
   - the building's horizontal loads to its stabilising walls, or to a steel
     hall's bracing bays (walls of `kind: "bracing"`):
     `set_stability_takedown`.

Each item has an edit and a delete tool: `update_load_spec`,
`update_load_spec_row`, `delete_load_spec_row`, `delete_load_spec`,
`delete_load_action`, `delete_action_type`, `delete_load_assignment`
(`kind` beam, frame, line or stability). A delete that something still uses
is refused and names what still uses it.

## The Danish annex, as the file applies it

DS/EN 1990 DK NA:2024 and the DK NA of each part of EN 1991. These are the
file's values; quote them from `read_loads`, not from here.

- **Partial factors**: 1.2 on permanent actions in 6.10a (with no variable
  action), 1.0 in 6.10b, 0.9 favourable, 1.5 on variable actions; EQU 0.9
  and 1.1. K_FI is 0.9, 1.0 or 1.1 for CC1, CC2, CC3. Simple combinations
  give one row per leading action plus SLS characteristic and
  quasi-permanent. Full gives every subset. A new file is simple; a file saved
  before the choice existed is full.
- **ψ0 / ψ1 / ψ2**: A 0.5/0.3/0.2; B and G 0.6/0.4/0.2; C, D and F
  0.6/0.6/0.5; E 0.8/0.8/0.7; H roofs 0; snow 0.3/0.2/0; wind 0.3/0.2/0.
  Snow or wind with category E leading take 0.6/0.2/0; snow beside leading
  wind takes 0.
- **Imposed loads** (Tabel 6.2, qk kN/m² / Qk kN): A1 1.5/2.0; stairs 3.0/2.0;
  balconies 2.5/2.0; B 2.5/2.5; C1 2.5/3.0; C2 4.0/3.0; C3–C5 5.0/4.0; D1
  4.0/4.0; D2 5.0/7.0; E 7.5/7.0 (a minimum); F 2.5/20; G 5.0/90; H 0/1.5,
  not combined with snow or wind. The Danish A2 (0.5) and A3 (1.0) have no
  preset: type them with `qk` and `cat`. Barriers (Tabel 6.12): BAR-A and
  BAR-BC1 0.5, BAR-C2D 1.0, BAR-E 2.0, BAR-C5 3.0 kN/m.
- **Floor reduction**: α_n = (2 + (n − 2)ψ0) / n for more than two storeys of
  one category A–D, where the imposed load leads (§6.3.1.2(11)). It is a
  decision, and the file prints it: `floorReduction` with `applied`,
  `storeys` and `reason`. Without it the file prints "not stated, explicit
  decision required". Apply it only when the engineer says so and the
  storeys share one category. A line takedown uses it with `liveReduction`.
- **Snow**: no zones; s_k = 1.0 kN/m², C_t 1.0. The topography factor C_top
  of C_e = C_top · C_s is 0.8 for windswept (Vindblæst), 1.0 for normal and
  1.25 for sheltered (Afskærmet). The roof factor μ1 is 0.8 up to 30° and
  falls to 0 at 60°. Roof types: saddle, monopitch, trough, cylindrical; drift
  at a step is the snow-drift mode. A case's exposure is `inputs.exposure` in
  `set_load_action`: `"windswept"`, `"normal"` or `"sheltered"`; anything
  else is refused. Unset, a roof takes the file's project-wide snow basis and
  a drift section its roof's. `read_loads` with `mode: "snow"` shows each
  case's `exposure`, and C_e is in its results. The Load file does not take
  Project 271's snow topography (`laster.sne_topografi`): when Project 271
  states one, set the roof's exposure to match. The project-wide basis itself
  (s_k, C_t) is changed in the app.
- **Wind**: v_b,0 is 24 m/s, rising to 27 m/s at the west coast over 25 km,
  worked out from the site's position (24 with a warning when there is
  none). c_dir per 30° sector (N 0.8 … V and VNV 1.0); c_season 1.0. Terrain
  categories 0, I, II, III, IV, set per sector (`cats`, 12 values, N first):
  the file suggests them from the map, and the engineer must check them. The
  largest q_p over the sectors is used. Inputs include `l`, `b`, `h`,
  `buildingType` (walls, flat-roof, monopitch, duopitch, canopy), `pitch`,
  `address`, `lat`, `lon`, `qpSource` (site or manual) and `cpi`. The site
  inputs are checked like the others: `cats` must be 12 values, each 0, I,
  II, III or IV, or the call is refused. A warning that a key "is stored as
  sent" and the result "is the same with it" means exactly that: the key is
  not one the mode reads.
- **Seismic**: the 1.5 % horizontal mass load of G + ψ2Q (DK NA Tabel A1.3) is
  the seismic mode, an accidental situation that never combines with wind.
- **Imperfection**: method general with `material` (concrete or steel), `l`
  (height), `m` (columns) and `levels`, each storey with the vertical surface
  specifications it carries and their plan areas. Areas come from the
  drawings.

## Special loads

A crane, a rail vehicle, attached equipment, a machine or an impact is an
action type (`set_action_type`). Start from a `template`; each comes marked
Antaget:

| Template | Nature | ψ0/ψ1/ψ2, γ |
| --- | --- | --- |
| crane | variable | 1.0/0.9/0.5, 1.5 |
| railVehicle | variable | 0.8/0.8/0, 1.45 |
| attachedEquipment | variable | 0.7/0.5/0.3 |
| machinery | variable | 1.0/0.9/0.8 |
| impact | accidental | γ 1.0 |

- Give `reference` (where ψ and γ come from) and, when it is one of Project
  271's special loads, `specialLoadId` ("SL1"). Its status and source then
  follow Project 271: never set them on the type. An ID that is not in
  Project 271's list is refused.
- Use `excludes` for actions it never acts with, `canLead` and `active`.
  `dryRun: true` shows which combination rows the change adds or removes.
- The type joins the combinations once a specification row (group "type:"
  and its id) or a reaction case is of it. Until then its use is "no-values".
  A reaction table (`set_reaction_table`) holds forces another party hands
  over, per support point and case.
- A crane runway with fatigue needs the engineer's decision on the execution
  class (see [Project 271](project-271.md)).

## Presets

`apply_load_preset` with `presetId` writes typical defined loads, one
specification and one assignment or takedown, and returns their ids and a
**review list**. The presets: beam-floor-residential, beam-floor-office,
beam-roof-light, frame-roof-light, wall-footing-residential,
bearing-line-office, column-footing-office, beam-under-wall,
building-stability.

After a preset, tell the user every value on the review list. Always also:

- the layer build-ups and thicknesses against the drawings;
- the imposed category against the building's use;
- the wind: a preset that writes wind writes a manual q_p of 0.75 kN/m², and
  only where the file has no wind yet. Replace it with the site's wind;
- building-stability types its seismic load as 1.5 %; its wall positions,
  lengths and heights are placeholders;
- every span, width, height and footing size.

## Reading the answers

`read_loads` returns:

- `basis`: class, annex, enabled actions, K_FI, limit states, combination
  set, and the floor reduction with its printed statement;
- `combinations.rows` with their factors, and any clash;
- `actionTypes.items` with `use` (combined, no-values, off) and
  `reactionTables`;
- `definitions`: dead, sdl, live, densities, live presets, totals;
- `actions.modes` with each case's key results; `actions.derived`;
  `actions.unavailable` names a case that cannot compute and why;
- `specs.items` with their sums and problems;
- `assignments.beams`, `assignments.lines` (total per level, α_n, design
  values, base load, column points, column and footing checks, problems),
  `assignments.stability` (per direction: level loads, distribution to
  walls, equilibrium, each wall's governing check, problems and warnings);
- `takedowns.items` with the frame's column-base reactions;
- `notes`: a disabled wind or snow, no combinations, an empty
  specification, a self-weight that cannot be derived.

Report the governing values, each wall's utilisation and every problem and
note, quoted.

## Stale member loads

A beam that took loads from an assignment keeps a copy. When the Load file
changes, the app marks it: "Load file changed — refresh", "Changed in this
member — refresh", "Removed from the Load file" or "Load file unavailable —
saved loads kept". The connector does not show these marks. After changing
a specification, an action or an assignment, use `get_file_links` and call
`apply_loads_to_beam` again with the same `assignmentId` for each beam that
uses it (or `apply_loads_to_frame` with the `takedownId`). A schedule whose
rows take loads from beams above lists them in `staleRows`
(`read_document_schedule`); `update_document_schedule` with
`refreshMemberLoads: true` takes them again.

## Rules

- Every length, height, span, tributary width, position and load not in the
  file comes from the user or their documents. Ask; never assume a typical
  value. `set_line_takedown` and `set_stability_takedown` replace the whole
  takedown: read it first and send back everything you do not change.
- Characteristic values live here. Design values are formed by the member
  (its combinations); never quote a specification's design table as a
  member's load.
- A surface load (kN/m²) becomes a line load (kN/m) only through a tributary
  width.

## Two examples

Invented projects; every number came from the user or a drawing.

**A one-storey house with a timber roof and a steel beam.**

1. `set_loads_basis`: `{"nationalAnnex": "DK", "enabled": {"wind": true,
   "snow": true}, "floorReduction": {"applied": false, "reason": "One
   storey"}}`.
2. `add_load_row` for the roof: a typed dead load (`kind` dead,
   `elementKind` slab, `value` 0.5) and installations (`kind` sdl, `value`
   0.1, `applyAs` surface, `source` installations), each with `sourceId`.
3. `set_load_action` snow: `{"modeId": "snow", "inputs": {"roofType":
   "saddle", "l1": 14, "l2": 9, "h": 5.5, "alpha1": 25, "alpha2": 25}}`.
   Then wind: `{"modeId": "wind", "inputs": {"address": "…", "l": 14,
   "b": 9, "h": 5.5, "buildingType": "duopitch", "pitch": 25}}`. Report
   the q_p and ask the engineer to check the sector terrain categories.
4. `add_load_spec`: `{"code": "B.1", "name": "Roof", "rows": [{"defId":
   "…"}, {"defId": "…"}, {"snow": "sUniform"}]}`.
5. `set_load_assignment`: `{"assignment": {"id": "R1", "name": "Ridge
   beam", "memberName": "B1", "tributary": {"kind": "width", "widthM":
   4.5}, "range": {"kind": "full"}, "sources": [{"id": "s1", "kind":
   "spec", "specId": "B.1"}]}}`.
6. In the A2.1 report: `apply_loads_to_beam` with `loadFileId`, `blockId`
   and `assignmentId` "R1". Read the beam back and report its utilisations.
7. `insert_load_view` with view basis, snow, wind, combinations and spec
   in A1.1 chapter 6.

**A steel hall with portal frames, bracing bays and a crane.**

1. Basis as above, with `limitStates` ULS, SLS and ALS if an impact is
   present.
2. Defined loads: roof sheeting and purlins typed from the supplier's
   datasheet, with `sourceId` and `status`.
3. `set_load_action` wind with the hall's `l`, `b`, `h`, `duopitch` and the
   pitch; snow with the same roof. Imperfection with `material` steel, `l`,
   `m` and one level carrying the roof specification over its plan area.
4. `set_action_type` with `template` crane, `specialLoadId` "SL1" and
   `reference` (the crane standard and the supplier's datasheet). Then
   `add_load_spec` for the crane runway, a line specification with rows of
   `group` "type:" and that type's id, values from the datasheet.
5. `add_load_spec` for the roof: sheeting, purlins, snow.
6. `set_load_takedown` per frame type: `{"name": "Frame 3 (interior)",
   "windCaseId": "…", "snowCaseId": "…", "loads": [{"specId": "…",
   "target": "roof"}], "positionM": 18, "spacingM": 6,
   "frameRoof": "pitched", "columnMember": {"family": "HEA", "section":
   "HEA 300", "grade": "S355"}, "rafterMember": {"family": "IPE",
   "section": "IPE 400", "grade": "S355"}, "bases": "hinged"}`.
   `read_loads` then gives the column-base reactions.
7. `set_stability_takedown` along the hall: one level (the roof wind girder)
   with its `storeyHeightM` and facade `strips`, one direction with the
   hall's length, `wind` from the file (`kind` wind, `axis` ns or ew),
   `method` beam, and each bracing bay as a wall with `kind` bracing, its
   position `x`, its bay width `lengthM`, its `levelIds`, and `columnDead`
   from a column takedown or typed. Report the base shear, ΔN, the diagonal
   force and the uplift at each bay's column feet.
8. In A2.1: `apply_loads_to_frame` with `takedownId` for the frame blocks;
   `insert_load_view` with view takedown for each frame and the bracing,
   and the views vertical, horizontal and reactions.

## Showing loads in a document

A document never types a load table. `insert_load_view` places a live view of
the Load file: basis, densities, dead, sdl, live, wind, snow, seismic,
imperfections, psi, combinations, cases, accidental, temporary, other, spec
(with `specCaseId`), takedown (with `takedownId`), assignments, and for A2.1
the whole building: vertical, horizontal and reactions; verification prints
the verification summary. `read_document` shows what each view prints now.
A1.1 chapter 6 is made of such views. Lead into each with one sentence saying
what it shows.

# Member checks in a report

Five block kinds check structural members. Each is analysed by AltoDocs when it
is saved, and every tool that changes one answers with the block as it now is:
report utilisations, verdicts and failing checks from that answer or from a
read-back, never from your own arithmetic. Loads are characteristic, one value
per load type or case: the block combines them.

Which one:

- One beam on supports (steel catalogue section, or a custom E and I):
  `beam`.
- One footing, retaining wall, column, in-situ slab or stringer-model wall:
  `designApp`.
- A 2D frame (portal, braced bay, truss): `frame`.
- A D-region (deep beam, corbel, pile cap, dapped end, frame corner):
  `strutTie`.
- Many members of one type, or one worksheet run for every row of a table:
  `schedule`.

## Beam

Lengths and positions in the unit `units.length` names, "mm" or "m"; forces
kN, line loads kN/m, moments kN.m; downward loads negative. `Lcr`, a bearing
length, the deflection limit, E and I stay in mm units whichever it is. At
most two beams per call.

```json
{"kind": "beam",
 "config": {
  "beamId": "B1", "beamDescription": "Floor beam over the opening, gridline 3",
  "beam_length": 6000,
  "member": {"material": "steel", "family": "IPE", "section": "IPE 300", "grade": "S355", "restrained": false, "C1": 1.13, "loadLevel": "top", "C2": 0.45},
  "deflectionLimitSpanRatio": 300,
  "units": {"length": "mm", "force": "kN", "distributed": "kN/m", "moment": "kN.m", "E": "MPa", "I": "mm4", "deflection": "mm", "stiffness": "kN/mm"},
  "supports": [{"id": "A", "location": 0, "type": "pin"}, {"id": "B", "location": 6000, "type": "roller"}],
  "loadCases": [{"id": "g", "name": "Permanent", "category": "dl"}, {"id": "q", "name": "Imposed", "category": "live"}],
  "loads": [
   {"id": "g1", "name": "Floor, permanent", "type": "UDLV", "magnitude": -3.0, "start_location": 0, "end_location": 6000, "loadCase": "Permanent"},
   {"id": "q1", "name": "Floor, imposed", "type": "UDLV", "magnitude": -4.5, "start_location": 0, "end_location": 6000, "loadCase": "Imposed"}]},
 "loadSetup": {"version": 2, "usePresetId": "B1", "consequenceClass": "CC2",
  "combinationIds": ["uls-610a", "uls-610b-live", "sls-char"], "combinationId": "uls-610b-live"}}
```

- **Name it**: `beamId` is the designation on the drawings ("B1"; a Load file
  beam assignment for "B1" finds it), `beamDescription` what it is. Both
  print and read back as the block's text.
- **Member**: steel families IPE, IPE-A, IPE-O, HEA, HEB, HEM, IPN, UPN, UPE,
  RHS, SHS, CHS; grades S235–S460 ("IPE300" and "S355JR" are understood). An
  unknown name is refused with the family's list. A custom member
  (`{"material": "custom"}` with E in MPa and I in mm4 beside it) is analysed
  but not checked for resistance.
- **Partial factors**: `annex` on the member, `"DK"` the Danish annex (γM0
  1.10, γM1 1.20; the default when left out) or `"EN"` the EN 1993-1-1
  recommended values (1.00, 1.00), for a project outside Denmark.
- **Lateral-torsional buckling**: `restrained: true` means fully restrained.
  Otherwise give `C1` for the moment shape (about 1.13 uniform load, 1.35
  central point load; default 1) and, for a load on the top flange,
  `loadLevel: "top"` with `C2` (about 0.45 uniform). `Lcr` (mm) defaults to the
  span. Bearing (`bearing`: stiff length and type a, b or c) is checked only
  when given.
- **Supports**: pin, roller or fixed, at most 12, unique positions. A
  cantilever is a beam with an overhang past its last support.
- **Loads**: point and moment (`location`), full or partial line load
  (UDLV, from start to end location) and trapezoidal (TrapezoidalLoadV, with an
  end magnitude). Each names its load case by name or id; categories are dl,
  sdl, live, snow, wind, custom.
- **Deflection**: without `deflectionLimitSpanRatio` (L/n, per span; an
  overhang uses twice its length) or `deflectionLimitMm`, deflection is not
  checked. It needs an SLS combination.
- **Combinations**: the standard Danish set is built from the use category
  (`usePresetId`: "A1" residential, "B1" office, "E1" storage, "H1" a roof
  reached for maintenance only) and the
  consequence class (which sets K_FI). Its ids: "uls-610a", "uls-610b-live",
  "uls-610b-snow", "uls-610b-wind", "uls-610b-wind-fav", "sls-char",
  "sls-char-snow", "sls-char-wind", "sls-freq", "sls-qp", "als-fire",
  "als-accidental", "als-seismic". Include the row where each variable load
  you have leads. `combinationId` must be one of `combinationIds`.
- **Factors the user states** (for example 1.35G + 1.5Q): use
  "custom-uls" and "custom-sls" in `combinationIds` and define them in
  `customCombinations`: `{"id": "custom-uls", "label": "1.35G + 1.5Q", "type":
  "ULS", "factors": {"dl": 1.35, "sdl": 0, "live": 1.5, "snow": 0, "wind": 0}}`.
  Never swap the user's factors for a preset.
- **Two situations** (today, and with a new load): give each its own
  combination or load case; the read gives every combination's moment, shear
  and deflection. Never rebuild the beam in a worksheet to compare.
- **Read-back**: `read_document` gives the beam's `analysis` (status,
  governing results, every combination, deflection check, the resistance
  verification or why none was made, reactions per case); the outline line
  gives its verdict. `preview_block` shows its result diagram. Status "stale"
  means the model changed after the analysis.
- **Change**: `update_document_beam` replaces the whole model (send config and
  loadSetup complete). The read gives the saved model as JSON text in
  `content.attrs.beamConfig` and `loadSetup`, in metres (`units.length` "m"):
  parse both, change what changes in that unit (a 7 m span is 7) and send
  them back as they are. Nothing is converted by hand.
- **Load file loads**: `apply_loads_to_beam` with `loadFileId` and a beam
  assignment (`assignmentId`, preferred: applying it again refreshes it) or a
  load specification (`specCaseId`, with `widthM` for a surface load). It
  answers what it applied and the analysis.

## Design apps

```json
{"kind": "designApp", "app": "slab"}
```

`app`: `foundation` (pad or strip footing), `retaining-wall`, `column` (steel,
timber or concrete), `slab` (in-situ concrete slab by finite elements on walls,
columns and piles, round or rectangular openings), `stringer` (a wall or deep
beam by a stringer model). Without `input` the block holds the app's example,
which is not the user's member: always set the real input.

1. Insert the block (with `input` if you know the form, else without).
2. `read_document_design_app`: the input as stored (`input`, the shape the
   change tool takes), every field in use with its path, unit and choices, the
   columns of each list, the actions, the verdict and every check.
3. `update_document_design_app`: `input` with only what changes, nested as the
   read gives it (a list is sent whole, every row with every value); `run` an
   action after the input (a slab's "bars" designs its reinforcement and
   "mesh" checks its mesh; a footing's "size" and "bars"); `reportLength`
   "short" (drawing, loads and key results as pictures under the verdict line,
   no tables), "standard" (also the verification table, diagrams, input and
   assumptions) or "full"; then single parts with `report` (drawing, loads,
   checks, references, keyResults, diagrams, maps, input, results, allChecks,
   notes: true or false).
4. Report the verdict and every failing check from the answer.

In a report of several members, give each design app `reportLength: "short"`.
An unknown field, a wrong value or an input the calculation refuses changes
nothing and says why.

## Frame

A new `{"kind": "frame"}` is the default portal, solved. `read_document_frame`
gives its members with end points, the node map (node number → x, y), member
numbers, load cases, analysis basis, supports, loads, member design and
results. Read it before every change.

`update_document_frame` changes, in this order: properties, members,
supports, loads. Metres, kN, kN/m, kN·m; negative Fy and q act downward.

- Properties: `frameTitle`, `frameId` ("F1"), `member` (steel family,
  section, grade) or custom `EA`/`EI`, `loadCases` (the complete list, keep
  their ids; category dl, sdl, live, snow, wind, custom), `selfWeight`
  (`{"loadCase": "…"}`), `secondOrder` (when α_cr < 3), `loadSetup` (only the
  fields to change), `design` (restraint spacing of columns and rafters,
  vertical and sway limits), deflection limits, `steelAnnex` (the partial
  factors of every steel member: "DK" Danish annex, the default, or "EN"
  recommended values; read back with the factors used).
- `elements` replaces all members: each `{"location": [[0, 0], [0, 5]]}` with
  an optional own `member`, `releases` (pinned ends) and `axial`
  ("tension-only" for bracing). Nodes are numbered again from the
  coordinates: the first element's first point is node 1, each new point the
  next. Supports and loads in the same call use these numbers.
- `supports` replaces all: per node, fixed, hinged, roll, guided or spring.
- `loads`: each kind given (point loads at nodes, line loads on members by
  1-based member number, node moments, loads inside a member) replaces that
  kind; one left out stays; an empty list clears it. Each names its load case.

`apply_loads_to_frame` takes a Load file's frame takedown (which replaces the
frame's members and loads unless `keepGeometry`) or one load specification on
chosen members (`elementIds` from the read). Report from its `frame`.

## Strut-and-tie

Insert `{"kind": "strutTie"}`, then `read_document_strut_tie` (input, fields
in use with units, the shapes) and `update_document_strut_tie` with `preset`
(a shape from the read) and `input` (mm, kN, MPa, the bars of each tie; lists
replaced whole). The answer holds the forces, every check and the verdict.

## Schedule

```json
{"kind": "schedule", "app": "beam", "name": "Floor beams"}
```

`app`: beam (steel), column (steel, timber, concrete), foundation (footings),
slab (the report's Slab design apps as rows) or worksheet (a MathCanvas run per
row). A new schedule has no rows.

1. `read_document_schedule`: shared settings with fields and choices, the
   columns of a row (their keys and units), every row with its id and result,
   `sizes`, and for column and footing schedules the supports of the members
   above.
2. `update_document_schedule`: `shared` (only what changes), `addRows`
   (`{"values": {column key: value}}`), `updateRows` (id and the values to
   change), `removeRows`, or `rows` (replaces every row). A beam row is a name,
   a span in m, a section and one characteristic line load per load type in
   kN/m, for example `{"name": "B1", "span": 6.0, "section": "IPE 300", "dl":
   3.0, "live": 4.5}`; use the keys the read gives.
3. Report the verdict and name every row that fails or is not calculated,
   from the `schedule` in the answer.

More:

- `loadFileId`: rows from the Load file's beam assignments; a new row waits
  for its span, which you ask the user for.
- `memberLoads` (`[{"rowId": …, "supports": [{"blockId": …, "support": …}]}]`)
  gives a column or footing row the reactions of the beams above;
  `refreshMemberLoads: true` takes them again after a beam changed.
- `lightestSections` ("all" or row ids) picks the lightest passing section
  (a footing: smallest plan size); `sizing` caps utilisation and the number of
  sizes.
- `print`: summary (Short), governing (Standard) or all (Full); `perGroup`
  one governing member per section size; `exampleRow` the row shown in full
  (null: the governing).
- `annex: true` sends every check of every row to an annex of the report
  (Bilag A, B …, listed and appended by `export_document_pdf`); the block then
  names that annex. Not with `print` all, which prints every check in place.
  `annex: false` turns it off (it is not removed through
  `update_document_attachments`).
- A slab schedule: `takeBlocks: "all"` (or block ids) takes the Slab blocks;
  `staleRows` in the read names rows whose block changed.
- A worksheet schedule: the report must already hold the worksheet. Give
  `worksheet` with `inputs` (names of its typed definitions, such as "L" and
  "q_k"), `results`, `checks` (utilisations passing at 1 or less), and
  optionally `units`, `headings`, `canvasId` (one of several worksheets) or
  `documentId` (a worksheet file of the project). Then add rows keyed by the
  input names.

## Verification summary

`read_verification_summary` lists every beam and frame of a report and every
schedule row: section, length, governing check, utilisation, deflection,
pass or fail and where its loads came from. Use it to answer which members fail
or have room; the outline gives each block's line too.

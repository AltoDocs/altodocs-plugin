# Analysis: A2.1 for the whole building, A2.2 member by member

A2 proves that the structure carries its loads: that every load reaches the
ground (A2.1) and that every member is strong and stiff enough (A2.2). It takes
loads, combinations and factors from A1.1 by name and never derives them again.
Every number in it is one a tool returned.

## Which tool for which member

| Member or work | Tool | Notes |
| --- | --- | --- |
| Vertical load takedown (bearing lines, columns, footings) | Load file: `set_line_takedown` | Prints in A2.1 through the `vertical` view |
| A plane steel frame of a hall, with its base reactions | Load file: `set_load_takedown` (`columnMember`, `rafterMember`, `bases`) | Prints in A2.1; the frame's member check is a frame block |
| Horizontal load takedown (diaphragms to walls or bracing bays) | Load file: `set_stability_takedown` | Prints in A2.1 through the `horizontal` view |
| One steel beam, any loads, several spans, cantilevers | Beam block (kind `beam`) | Analysed when saved |
| A timber or concrete beam | Beam block with a custom E and I for forces and deflection, and a worksheet for the resistance; or a MathCanvas schedule | The beam block checks the resistance of catalogue steel only |
| Many steel beams of one type with uniform loads | Schedule, app `beam` | One row per beam |
| Many columns (steel, timber, concrete) with axial load | Schedule, app `column` | |
| Many pad footings with vertical load | Schedule, app `foundation` | |
| Many slabs | Schedule, app `slab`, taking the report's Slab blocks | Each slab is first a design app |
| One hand formula for many members | Schedule, app `worksheet` (a MathCanvas schedule) | |
| One column with end moments, one footing with horizontal load or moment | Design app `column` or `foundation` | |
| A cantilever retaining wall | Design app `retaining-wall` | |
| An in-situ concrete slab on walls, columns or piles | Design app `slab` (finite elements) | |
| A wall or deep beam as a stringer model | Design app `stringer` | |
| A steel portal or plane frame | Frame block (kind `frame`) | EN 1993-1-1 member design |
| A corbel, deep beam, pile cap, dapped end, frame corner | Strut-and-tie block (kind `strutTie`) | EN 1992-1-1, 6.5 |
| Anything else (a joint, an anchorage, a timber connection) | A worksheet (kind `worksheet`), results from `evaluate_worksheet` | |

Insert a block with `insert_document_block` (after a heading's block ID) or
`append_document_blocks`. A block with no input of the user's holds the app's
example, never the user's member: give it the member's input at once.

## A2.1 Statiske beregninger, bygværk

`create_sbi_document` with `template: "a2"`. The headings, each kept
(`Ikke relevant.` with one clause where one does not apply), after the
document information, sign-off and the classes table:

1. **Hovedstatik for bygværket.** *Statisk system*: the static systems and
   models tied to grid lines, each sketch named; for a software model, how
   the general model becomes the program's. *Lodret lastnedføring*: one
   sub-heading per building, and under it one block per frame: the `takedown`
   view with the frame's `takedownId`. The block is one page (the frame drawn
   with its loads and base forces, the load on its way down, the design forces
   at the bases) and has no heading of its own, so the sub-heading names the
   frame. A building of bearing lines takes the `vertical` view, which prints
   every line. Write one sentence on the load path and why the chosen frames
   or bearing lines govern, and never a typed table or a paragraph that
   repeats the view's numbers. A frame's full calculation (`parts:
   ["ladder"]`) is not part of A2.1 and not an annex of it: it stands in the
   A2.2 of the frame's construction section, under the frame's *Laster*.
   *Vandret lastnedføring*, with sub-headings
   *Vindlast*, *Imperfektioner*, *Seismisk påvirkning* (each one sentence
   referring to A1.1's heading; seismic `Ikke relevant.` with the reason when
   the project's combinations hold none) and *Fordeling til de stabiliserende
   konstruktioner* (the `horizontal` view); write the stabilising system in
   both directions and the conclusion on stability. *Reaktioner og
   ligevægt*: the `reactions` view (every reaction at the foundations, V, H
   and M, its situation, where delivered, and an equilibrium sentence per
   takedown); write reactions delivered to adjacent sections or directly to
   the ground, and the conclusion that the reactions are statically admissible
   and in equilibrium with the loads, vertically and horizontally.
2. **Robusthed.** The calculations for each failure scenario A1.1 lists:
   extent of collapse, a stable system after removal of a member, alternative
   load paths. `Ikke relevant.` with the reason when none is required.
3. **Almene statiske beregninger.** Calculations used by members across
   sections, such as a recurring joint.
4. **Verifikation af IKT-beregninger.** That the programs fit the purpose and
   agree with the behaviour A1 assumes; the checks as annexes.
5. **Påvirkning af tilstødende bygværker.** The effects on existing and
   planned neighbours, permanent and during execution. `Ikke relevant.` when
   there is none.
6. **Bilag.** Software output, product data, test documentation.

The three load views print the Load file live (`insert_load_view` places them
in an older A2.1). Wind, imperfections and seismic action are A1.1's; never
print their tables again in A2.1. Typed status columns and lists of what is
still missing stay out: Project 271's open items hold them. A view that says
something is missing (a frame without sections, a bay without its column
load) is answered in the Load file, never with typed numbers.

How to calculate the takedown (the Load file holds it; the `loads` reference
has the tools):

- One bearing line, wall or diaphragm at a time, finished with its check before
  the next; each contribution on its own line, then the sum.
- Every horizontal load case is calculated. One not carried forward is
  justified with numbers. For stability, the smallest vertical load that can
  act with the horizontal load. Both situations (wind with imperfection,
  seismic with imperfection) are carried through.
- A steel hall: each frame is a frame takedown with its column and rafter
  sections and base fixity (from the user or the drawings, never assumed);
  its bracing bays are walls of `kind: "bracing"`. A canopy is a frame of
  `frameType: "canopy"` with its own canopy wind case.
- A steel structure's imperfection is the general method of DS/EN 1993-1-1
  §5.3.2 with material steel; the 0.25 % rule is the concrete code's. It is not
  the 1.5 % horizontal mass load of the seismic mode.
- Quote `read_loads` with the name of the frame, line or wall. Use a
  worksheet only for what the Load file does not hold.

## A2.2 Statiske beregninger, konstruktionsafsnit x

`create_sbi_document` with `template: "a2"` and `section`. Headings:
**Grundlag** (refer to A1.2.x and the parts of A1.1 and A2.1 that apply;
restate nothing), **Hovedstatik for konstruktionsafsnittet** (the section's
system, loads and reactions as A2.1 does for the building; `Ikke relevant.`
when the section is only separate members with known actions), **Eftervisning
af ydeevne**, **Bilag**.

Under **Eftervisning af ydeevne** stands one **Konstruktionsdel** heading with
seven sub-headings. Give each member, or each member type, its own copy: rename
the heading to the member ID and name ("B3 Steel beam, gridline C"), and for
the next member insert a new heading at the same level with the seven again.
All seven stay, in this order:

| # | Heading | What goes there | From |
| --- | --- | --- | --- |
| 1 | Konstruktionsdels-ID | The ID as on the drawings and in the control plans; where the member sits in the section | The user, A3 |
| 2 | Grundlag | Geometry, material, classes, partial factors, by reference to A1 | A reference to A1.1's heading, never the values again |
| 3 | Statisk system | Supports, spans, load types, reaction types | The block's own drawing; one sentence |
| 4 | Laster | Every load, combination and load case, and where each comes from | `apply_loads_to_beam` (its rows keep their sources), a schedule's rows from the Load file, or a load view of the assignment (`insert_load_view`, view `takedown` with its id; for a frame with `parts: ["ladder"]`, its full calculation) |
| 5 | Snitkræfter og reaktioner | Section forces for the critical cases, and the reactions passed on | The beam, frame, design app or schedule block |
| 6 | Styrke (ULS) | Resistance against action in the critical section, utilisation | The block's checks; a worksheet for a check the block does not make |
| 7 | Anvendelse (SLS) | Deflection or another limit against A1.1's requirement | The block's deflection check against the limit from A1.1, 4.2 |

The block goes under *Snitkræfter og reaktioner*; parts 6 and 7 carry the
conclusion lines quoting it. A schedule is one member type: its seven parts
cover every row, and part 1 lists the IDs. Write a part that holds only text
with `replace_document_section`; never replace the part that holds the
calculation block (the block would go with it): insert after it instead.

### The conclusion

Each verification ends with an explicit conclusion (SBi 271, boxes 1 and 2),
in this form, with the numbers the block returned:

- `M_Ed = 90 kNm < M_Rd = 120 kNm → OK`, then `Utilisation ULS 75 % ≤ 100 % OK`
- `u = 12 mm < L/300 = 20 mm → OK`
- A check that fails reads `→ NOT OK` with its utilisation. Never soften it,
  and never change an input to make it pass: report it and ask.

Say where on the member each check is made. Say what was not checked
(lateral torsional buckling with an assumed restraint, the bearing, the
joint). A pass is not a design approval.

## A beam, step by step

1. Collect: the member ID and description, the span and supports (from the
   drawings or the user), the section and grade, whether the compression
   flange is restrained, the deflection limit (A1.1, 4.2), and the loads.
2. Loads: if the Load file assigns loads to this beam (`read_loads` lists the
   beam assignments), they come from there. Otherwise ask; never assume one.
3. Insert the beam block: lengths in mm; `member` steel with `family`,
   `section` ("IPE 300"), `grade`, `restrained` (and `Lcr`, `C1` when not
   restrained); `deflectionLimitSpanRatio` (300 for L/300); `supports`;
   `loadCases` with their category; `loads`, vertical loads NEGATIVE
   downward. `loadSetup`: the use category (`usePresetId`), the consequence
   class from `read_project_facts`, and the combinations, such as
   `"uls-610a"`, `"uls-610b-live"`, `"uls-610b-snow"`, `"uls-610b-wind"`,
   `"sls-char"`. For factors the user states, `"custom-uls"` and
   `"custom-sls"` with `customCombinations`.
4. `apply_loads_to_beam` with the Load file and the `assignmentId`: the rows
   keep their sources, and applying it again refreshes them.
5. Read the answer, or `read_document`: each combination's moment, shear and
   deflection, each utilisation, the deflection check, what was not checked.
6. Write parts 1–7 around it, with the conclusion lines.

`update_document_beam` replaces the whole input, so send everything. At most
two beams per call. Compare two situations (today and with the change) by
giving each its own combination.

## A schedule, step by step

Members of one type that differ only in size and loads are one schedule block,
not a block each. It is a table the user can also type into, paste into and
import.

1. Insert kind `schedule` with `app` and `name` ("Floor beams").
2. `read_document_schedule`: the shared settings with their choices, the
   columns of a row, every row's id.
3. `update_document_schedule`: `shared` (material, support, deflection limit),
   then the rows. Loads are **characteristic**, one per load type, downwards
   POSITIVE (unlike a beam block): a beam's uniform line loads in kN/m, a
   column's or footing's axial load in kN. Never a design load: the block
   combines by EN 1990.
   - Beams: ID, span (m), section, line loads. Rows from the Load file's beam
     assignments with `loadFileId`; each waits for its span.
   - Columns: ID, length (m), section or b and h (mm), loads. Footings: ID,
     plan size (m), loads. Columns stand under beams and footings under
     columns: `memberLoads` takes the reactions of the members above; after a
     change above, the read names the row in `staleRows`, and
     `refreshMemberLoads: true` takes them again. Never copy numbers.
   - Slabs: `takeBlocks: "all"` takes the report's Slab design apps as rows;
     the table changes thickness and uniform loads, the Slab block the rest.
   - A MathCanvas schedule: write the worksheet first, its inputs as typed
     values; then `worksheet` names the inputs per row, the results shown and
     the checks (utilisations passing at 1 or less).
4. Sizes: `lightestSections` ("all" or row ids) gives each row the lightest
   section of its family that passes (a footing: the smallest plan size);
   `sizing` holds it to a highest utilisation (`maxUtilisation: 0.9`) and a
   number of sizes (`maxSizes: 3`). Few sizes are what gets built: offer it
   when a schedule ends with many. `sizes` in the answer shows each size, how
   many, how much material, and how hard it is used; say where a size is
   barely used.
5. Print: `print` is `summary` (the table), `governing` (the governing member
   in full), `annex` (governing here, every check of every member in a table
   at the end) or `all`; `perGroup` prints one governing member per size;
   `exampleRow` chooses the member shown in full.
6. Report the verdict from the answer: how many pass, every row that fails or
   is not calculated, by ID.

A beam with point loads, a partial load or several spans is a beam block of
its own; a column with end moments or a footing with horizontal load is a
design app.

## A design app, step by step

1. Insert kind `designApp` with `app` and `input` for what you know of the
   member. Without `input` it holds the app's example.
2. `read_document_design_app`: the input as stored, every field in use with
   its unit and choices, the actions, the verdict, every check.
3. `update_document_design_app`: part of the `input` (a list is replaced
   whole, every row with every value), then an action with `run` (a footing's
   `size` and `bars`; a slab's `bars` designs the reinforcement, `mesh` solves
   again on a finer mesh and says how far each check moves), and what the
   report shows (`reportLength` short, standard or full). Loads are
   characteristic, per load type.
4. A slab: the rectangle `lxM` × `lyM` less its `openings`, its edges (free,
   simple, fixed), `walls`, `columns` and piles; each column and opening names
   its `shape`, rectangular or round. Several slabs of a report become one
   slab schedule.
5. Report each check that fails and what was not checked.

## A frame, step by step

1. Insert kind `frame`: it starts as a default portal. Never report that
   example as the user's frame.
2. With a frame takedown in the Load file: `apply_loads_to_frame` with the
   `takedownId` gives the frame its section, shape, the strip it carries,
   every wind and snow case, the permanent loads and the combinations, and
   solves it (`keepGeometry` keeps members drawn by hand). A single load
   specification goes on chosen members with `specCaseId` and `elementIds`.
3. Otherwise `read_document_frame` (node map, element numbers, load cases),
   then `update_document_frame`: members, supports, loads, the analysis basis.
   Coordinates in m, forces in kN.
4. Report from `frame` in the answer: each member's utilisation, α_cr, the
   displacements, the reactions. The base reactions should agree with the Load
   file's takedown of the same frame; if they do not, say so.

## A strut-and-tie model

Insert kind `strutTie`, then `read_document_strut_tie` for its shapes and
fields, and `update_document_strut_tie` with `preset` (the shape) and `input`
(dimensions in mm, loads in kN, materials in MPa, the bars of each tie).
Report the forces, each check and the verdict from its answer.

## Worksheets

Inputs as variables with units, results as formulas of them (`M_Ed =
q_d*L^2/8`, `U = M_Ed/M_Rd`). Evaluate, and quote only evaluated values.
Itemised lists: each item its own named result, the total the sum of the
names. Every region at the left edge, results inline by ending the formula
with `=`, a short note beside each line, the grid on. Python cells are saved
here and run only in the app.

## Reading results back

`read_verification_summary` gives every beam, frame and schedule row of a
report: section, governing check, utilisation, deflection, pass or fail, and
where the loads came from. Read it to answer which members fail or have room,
and before calling an A2.2 done. Values do not link between blocks: when a
member changes, update every block that repeats its numbers. A schedule's
rows taken from the Load file or from members above are the exception; the
read marks them stale.

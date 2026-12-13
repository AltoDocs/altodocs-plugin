# The documents

The documents after SBi 271: what each is for, which ones the project owes now,
in what order to make them, and how to write them. Heading-by-heading guides:
[A1](a1-basis.md) (`a1-basis`), [A2](analysis.md) (`analysis`),
[B1–B3](b-control.md) (`b-control`), [the note](note.md) (`note`).

## What each one is for

`.1` is for the whole building. `.2.x` belongs to construction section x: the
section numbers are fixed in Project 271 (A1.1, 1.3) and reused by every
family. Explain a document to a user by its plain words before its code.

| Code | Name | In plain words | Holds | Never holds |
| --- | --- | --- | --- | --- |
| A1.1 / A1.2.x | Konstruktionsgrundlag | The design basis: everything the calculations must assume | Classes, sections, site and ground, how the structure works, materials, loads, combinations | Calculations |
| A2.1 | Statiske beregninger, bygværk | Proof that the whole building stands and every load reaches the ground | Structural system, vertical and horizontal load takedown, reactions and equilibrium, robustness, software verification | Member checks |
| A2.2.x | Statiske beregninger, konstruktionsafsnit | Proof that each member of a section is strong and stiff enough | One verification per member or member type | Prerequisites restated from A1 |
| A3.1 / A3.2.x | Konstruktionstegninger og modeller | What will be built: drawings and models | Form, position, dimensions, member IDs, the register | How the structure works |
| A4 | Konstruktionsændringer | Each change after A1–A3 were finished, with proof it is still safe | The change, its reason, its documentation | New design outside the change |
| A5 | Konstruktion som udført | What was actually built, for the owner to keep | Members, materials, execution records | Design never built |
| B1.1 / B1.2.x | Statisk projektredegørelse | Who does what | Parties, roles, distribution, coordination, document register | Technical assumptions or calculations |
| B2.1 / B2.2 | Statisk kontrolplan, projektering / udførelse | The plan for checking the design and the work on site | What is checked, by whom, how deep, when | Results of control |
| B3.1 / B3.2 | Statisk kontrolrapport, projektering / udførelse | What the checking found and how it was put right | Control done, deviations, follow-up | Control nobody recorded |
| Notat | Statisk notat | One small change to an existing, documented structure (SBi 271, 7.2) | The change, its loads, the check of the affected members | A copy of the existing documentation |

## What the project owes now

`list_sbi_documents` is the authority: it lists what Project 271's phase,
scope and structural class ask for. The rules behind it, so you can explain
them:

| Phase (Project 271) | What the list adds |
| --- | --- |
| Dispositionsforslag, Projektforslag | A1.1, A2.1, A3.1, B1.1, preliminary |
| Myndighedsprojekt (the permit) | the same as the start edition; from KK2 also B2.1.1, B2.2.1, B3.1.1 and the start declaration |
| Udbudsprojekt, Udførelsesprojekt | per construction section A1.2.x, A2.2.x, A3.2.x, B1.2.x, and from KK2 B2.1.2.x and B3.1.2.x; A4.1, used when changes arise |
| Udførelse | from KK2 B3.2.1, and each work's control plans and reports (the contractors') |
| Aflevering | from KK2 A5.x per work (the contractors') and the end declaration |

Each phase keeps what the earlier ones owe. KK1 owes no B2, no B3 and no
declarations. KK4 adds the third party's plans, reports and declarations.
Details by class: [B1–B3](b-control.md).

Each row of the list has a `state`:

- `created`: it exists; the row links it.
- `notCreated`: Project 271 makes it; the row's `create` holds the exact
  arguments for `create_sbi_document`.
- `elsewhere`: not yours to make: a supplier's section documents, a
  contractor's plan, report or A5, a checker's record, a signature. Say who
  delivers it.
- `retired`: the phase no longer asks for it.

A section whose designer is a supplier (Project 271 section list) gets no
documents from you: its A1.2, A2.2, A3.2 and B1.2 are the supplier's
delivery. Register them when they arrive.

A document created before the phase owes it is saved but stands outside the
list (the answer's `packageNote` says so). Once the phase asks for it, list it
with `attach_sbi_document` and its code; never create a second. The same for a
report written by hand before Project 271 listed it.

## Order and why

1. **A1.1** first: every later document cites it.
2. **B1.1**: the parties and the sections, which the control plans need.
3. **B2.1.1 and B2.2.1** (KK2 and up): the control is planned before it is done.
4. **A2.1**: the load takedown from the Load file, which needs A1.1's loads.
5. **A3.1**: the drawing register and the drawings, which show A2's results.
6. Per section, once the phase owes them: **A1.2.x → A2.2.x → A3.2.x**, then
   **B1.2.x** and **B2.1.2.x**. Members are checked in A2.2 before they are
   drawn in A3.2.
7. **B3** as control is done; **A4** when something changes after A1–A3 were
   finished; at handover **A5** (the contractors') and the declarations (the
   certified engineer's).

Never a whole package in one go: finish and read back one document before the
next. A document can be created before its facts are complete; its tables
follow Project 271 and the Load file afterwards.

## Creating one

`create_sbi_document` with a new `requestId` and `documentId`, the `template`
from the list's `create`, and `section` for a per-section document. It makes
the same document as Project 271's own Create: the SBi 271 headings, the
project's naming and folder, a place in the list, live tables in every table
slot, the site map, and empty figures with captions where only the project
has the picture. It never makes a second of a document the list holds; with
`again: true` it does, when the user asks for a new one.

The answer, and what to do with each part:

- the name and link: give them to the user;
- `strLogic` and `loadFile`: what the tables read. If the project had no Load
  file, one is created from Project 271's load facts (`created: true`); say so;
- `missing`: required facts Project 271 lacks, printed as `AFVENTER`. Ask for
  them in one message;
- `sectionsToWrite`: each heading still to write with SBi 271's note for it.
  The notes are not in the document. Keep them while you write; when they are
  gone, the heading guides of this skill say the same;
- `inPackage` false with `packageNote`: read the note (no Project 271 yet,
  phase does not owe it, a contractor's document).

## Live tables

Document information, classes, sections, parties, sources, special loads,
materials, loads, control plans: blocks that print Project 271, the material
system and the Load file whenever the document is opened, in the editor, the
PDF and Word.

- Never type such a table, or a fact from one, into text. To change what it
  prints, change Project 271 or the Load file.
- `read_document` shows what each prints now ("It prints now: …"). "It prints
  nothing yet" means its source lacks the facts: the heading guides name the
  Project 271 section for each table.
- A table the document lacks (an older document, an A1.2) is inserted live:
  `insert_document_block` with kind `projectTable` and its view (`klasser`,
  `afsnit`, `saerligelaster` …), or `insert_load_view` for a Load file view.
  Never a typed copy.
- A section that holds a live table cannot be rewritten whole:
  `replace_document_section` refuses it. Add text with
  `insert_document_block` after the heading or after the table, and change a
  paragraph with `update_document_text`.

## Writing a section well

Only when the user asks, from this project's facts only.

1. **Find it.** `read_document` with `outline: true` gives the headings and
   block IDs. Read the section's note (`sectionsToWrite` or the heading guide).
2. **Lead sentence.** Open each live table with one short sentence saying what
   it shows, without repeating its facts: "The table lists the construction
   sections, who designs each, and their classes."
3. **Only what the tables do not hold.** A reason, a principle, a load path
   in words, a choice and why. If the table says it, do not.
4. **References, never typed numbers.** Headings carry no typed number: the
   app numbers them. Refer to another heading with
   `[[ref:<heading block ID>|full]]` (`list_reference_targets` gives the IDs);
   check each reads back as `→"…"`, not `→"?? …"`. Name another file with a
   link, `[[doc:<file id>]]` or `[[doc:<file id>#page=<n>|words]]`; file ids
   from `get_project_map`.
5. **Numbers** only as a tool returned them: the Load file, a beam block, a
   schedule, a worksheet. Name where each came from.
6. **Open facts.** A missing fact is `(AFVENTER)` at its spot, with who owes
   it, and goes into your one message of questions. Record it in Project 271
   when it arrives; never leave a guessed value standing.
7. **Every required heading stays.** One that does not apply says
   `Ikke relevant.` and one clause why. A table that prints nothing because
   nothing exists (no special loads) is not a reason to delete the heading.
8. **Short.** A checker reads it: what is built and whether it holds. No
   praise, no repetition, no summary of what the tables show.

A2 cites A1 precisely: loads, combinations and values by the names A1.1 gives
them. Member IDs are the same in A2, on A3's drawings and in the control
plans.

## A3: drawings and models

A3 is the drawing and model register of Project 271 (section "tegningsliste")
with the drawings themselves. The structure's 3D model is a BIM model of the
project: build and change it by the skill `altodocs-bim`, from Project 271's
facts and the documents, never from typical values.

A3.1's headings: **Konstruktionstegninger** with *Tegningsfortegnelse* (the
live register `tegninger`) and *Tegningernes omfang* (which kinds of drawing
the set holds: site plan, overviews, plans, sections, elevations, details);
**Konstruktionsmodeller** with *Modellernes indhold og relation til
konstruktionerne* (what each model represents, its units and orientation,
where drawings supplement it). A3.2.x holds the section's own drawings
(the same register, filtered to the section) and models.

1. Register each model (type Konstruktionsmodel, its title the model file's)
   and each sheet (number, title, type, scale, what it shows, status) as a row
   of the register with `update_project_facts`.
2. An architect's model the structure refers to is a row of the source
   register with `fil`, the model file. A size measured in it is a row of
   `kilder.fakta` naming that source; a size or position you had to choose (a
   pile length, a braced bay) is a row with status Antaget, so it stays an
   open item.
3. Before the sheets go out, `find_bim_clashes` on the structural model: what
   runs into the architect's model is fixed in the structure, or stands on the
   user's word (`accept_bim_clashes`). Say how many clashes are left and
   between what; sheets are not coordinated while any is open.
4. `export_bim_model` saves the model's sheets as one PDF in the project.
5. Create A3.1 (`template: "a3"`) and attach the sheets' PDF with
   `update_document_attachments`, so A3.1 prints with the drawings.

When the model changes, export the sheets again and attach the new PDF in
place of the old one; the register row gets its new revision and date.

## A4 and A5

**A4 Konstruktionsændringer** (`template: "a4"`): *Oversigt over
konstruktionsændringer* (table `aendringer`, each change recorded in Project
271, section "aendringer"); then per change *Konstruktionsændring* with
*Beskrivelse af ændringen* (what and why), *Berørt dokumentation* (links to
the parts of A1, A2 and A3 it alters, and what is replaced) and
*Dokumentation af ændringen* (the check, with the same tools as A2.2); finally
*Ændringernes samvirken* (that the changes together do not reduce safety or
use unacceptably). Repeat the change pattern per change.

**A5 Konstruktion som udført** (`template: "a5"`) is the contractor's: the
package does not list it as yours. Create it only as a skeleton when the user
asks: *Arbejder og konstruktionsdele* (table `arbejder`), *Konstruktionsdele*,
*Materialer*, *Udførelse*, each holding the contractor's records.

## Figures and evidence

A figure from a source document is a picture of the stored PDF's page
(`{fileId, page, area}`) with `sourceId` and, for a special load,
`specialLoadId`: its source line prints from the register. A figure only the
project has (a plan, a section) comes from the project's BIM model when there
is one (the skill `altodocs-bim`, "A view of the model in a report"): it
follows the model. Without a model it waits as an empty figure with its
caption for the user to drop the file on, or `fill_document_figure` fills it
with a picture you have. Never redraw a finished drawing as a sketch.

The figures A1.1 asks for, from a model:

- **Construction sections and interfaces (1.3)**: the 3D view,
  `hide: ["levels", "roofs"]`, coloured by material (concrete green, steel
  red) by a view filter each, a white-box label per section, and a number at
  each interface as Project 271's interface table numbers it.
- **Site plan (3.1)**: the combined model's plan cut to the site (`region`),
  the buildings labelled.
- **Close-ups of an interface**: the 3D view cut to a small `region` around it.
- **Static systems (4.1)** and **load plans (6.4)**: the plan with the grid
  lines, or with the load areas marked.

## Before reporting a document as done

Read it back (`read_document`). Every required heading is present and in
order; every reference resolves; every worksheet evaluates without errors;
every number in a conclusion equals the evaluated one; no table prints
"nothing yet" that Project 271 could fill; every empty figure is named to the
user. Declarations, signatures and the outcome of a control stay with the
engineer: leave their named, dated places empty.

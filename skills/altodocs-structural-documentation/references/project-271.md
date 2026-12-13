# Project 271: the project's facts and control panel

Project 271 is entered once per project, and every document prints from it. It
also keeps the project's control state: what is open, what disagrees, what the
phase still asks for. Read it before stating any fact.

## Reading it

`read_project_facts` with `projectId` returns:

- `exists`: false when the project has no Project 271 yet. Reading never
  creates one; the first `update_project_facts` does.
- `form`: the facts as recorded.
- `values`: what the code derives from them: the classes, K_FI, the load
  values, the document numbers. Quote these; never derive one.
- `loadValuesFrom` and `loadConflicts`: the Load file the load values come
  from, and where it disagrees with the form.
- `sections`: each section with its `id`, `title` and `filled` of `fields`.
  Few filled means work to do.
- `openItems`: the project's to-do list (below).
- `strLogicFiles`: only when the project holds more than one Project 271.

Give `section` with a section's `id` to read that section alone, with its exact
field paths, types and choices. Read the section before you write to it.

## Writing it

`update_project_facts` takes `projectId`, a `requestId` (a new UUID), and
`patch`, `rows` or both.

- `patch` is a nested part of the form. Objects merge into what is saved. A
  list sent in `patch` replaces the whole saved list: never send a list there
  unless you mean to replace it.
- `rows` changes one row of a list and leaves the others. Each entry is
  `{list, op, where | index, row, at}`. `op` is add, update or remove. `where`
  is a set of fields that match exactly one row, such as `{"id": "B2"}` or
  `{"nr": "101"}`; `index` is the position from 0. For add, `row` is the new
  row and `at` the position (default: the end). For update, `row` holds only
  the fields to change.
- A list inside a row names that row in brackets:
  `buildings[id=B2].constructions` or `laster.saerlige[id=SL4].spoergsmaal`.
  A position also works: `buildings[0].constructions`.
- Rows apply after the patch, in order, in one save. If one fails, nothing is
  saved and the error says what the list holds. Read it and correct the call.
- Values are checked. A select field takes one of its choices exactly as the
  section read lists it, including punctuation. Copy it; do not retype it. A
  number field takes a number. A yes/no field takes true or false, not text.
- The answer holds `changed`, those groups as saved, and every derived value.
  Use them instead of reading the whole form again.
- After a transport failure, repeat the call with the same `requestId` and
  arguments. The answer then says `replayed: true`. After a refusal, change the
  call and use a new `requestId`.

Take the choice that is true for this project. Write a line of your own in a
combo field only when no choice fits. Leave a field empty when nobody has
stated the fact.

## A new Project 271 is not empty

The first write to a project creates its Project 271, and it starts with:

- **One empty building, `B1`, and one empty bygværk, `BV1`.** Fill each with
  `op: "update"` and `where: {"id": "B1"}`, or with `op: "add"` and that id:
  an add whose id is the still-empty first row fills that row. Once a row
  holds something, an add with its id is refused and says to update it; a
  second building needs an id of its own. The empty first rows of lists
  without ids (a work, a control form) are updated by position: read the
  section and update the row that is there.
- **Values nobody gave you**: the phase (Myndighedsprojekt), the design life
  (50 years), the geotechnical category (GK2), and in some sections standard
  choices (IKT tools, tolerances, the height system). Name each in your one
  message of questions so the user confirms or changes it; never present one
  as a fact the user stated.
- **The language** (`project.language`, Dansk or Engelsk) decides the
  language of every SBi document's headings and tables. Set it before
  `create_sbi_document`.

## Examples

All names, numbers and IDs below are invented.

Add a second building and one of its parts:

```json
{"projectId": "…", "requestId": "…", "rows": [
  {"list": "buildings", "op": "add", "row": {
    "id": "B2", "name": "Lagerhal", "building_type": "Nybyggeri",
    "bearing_system": "Rammer", "stories_above": 1, "stories_below": 0,
    "span_m": 18, "height_m": 7.5, "complexity": "Simpel",
    "experience_level": "Traditionel",
    "anvendelse": "<copy the choice from the section read>"}},
  {"list": "buildings[id=B2].constructions", "op": "add", "row": {
    "structural_type": "Stålkonstruktioner", "structural_element": "Stålrammer",
    "description": "Rammer pr. 6 m, spænder 18 m", "stage": "Ny"}}
]}
```

Add a construction section and its interface with another:

```json
{"rows": [
  {"list": "afsnit.liste", "op": "add", "row": {
    "nr": "102", "navn": "Stålkonstruktioner",
    "beskrivelse": "Rammer, gitterspær og vindkryds",
    "structural_use": "Permanent, primær",
    "projekteres_af": "Bygværksprojekterende"}},
  {"list": "afsnit.graenseflader", "op": "add", "row": {
    "afsnit_a": "101 Fundamenter", "afsnit_b": "102 Stålkonstruktioner",
    "type": "Søjlefod på fundament",
    "laster": "Lodrette og vandrette reaktioner fra rammerne",
    "ansvar": "Ankerbolte projekteres af afsnit 102 og støbes i af 101",
    "status": "Antaget"}}
]}
```

Register a drawing as a source and record a span measured on it:

```json
{"rows": [
  {"list": "kilder.liste", "op": "add", "row": {
    "id": "ARK-201", "titel": "Snit A-A", "fag": "Arkitekt",
    "revision": "B", "dato": "2026-10-14", "status": "Gældende",
    "fil": "<the project file's id>"}},
  {"list": "kilder.fakta", "op": "add", "row": {
    "felt": "buildings[id=B2].span_m", "beskrivelse": "B2 spændvidde, c/c søjler",
    "kilde": "ARK-201", "side": "1", "status": "Oplyst",
    "note": "Målsat på tegningen"}}
]}
```

Add a special load with an open question, then close the question later:

```json
{"rows": [
  {"list": "laster.saerlige", "op": "add", "row": {
    "id": "SL1", "navn": "Traverskran 5 t", "type": "Kran (EN 1991-3)",
    "virker_paa": "B2, kranbane og søjler", "kilde": "LEV-004", "side": "12",
    "status": "Oplyst", "ansvarlig": "Bygherre",
    "beskrivelse": "Hjultryk og sporvidde efter leverandørens datablad"}},
  {"list": "laster.saerlige[id=SL1].spoergsmaal", "op": "add", "row": {
    "spoergsmaal": "Skal kranbanen dimensioneres for udmattelse?",
    "ansvarlig": "Bygherre", "status": "Åben"}}
]}
```

```json
{"rows": [{"list": "laster.saerlige[id=SL1].spoergsmaal", "op": "update",
  "index": 0, "row": {"status": "Besluttet",
  "beslutning": "Ingen udmattelse; kranen bruges under 10 løft om dagen",
  "kilde": "MØD-07", "side": "2"}}]}
```

A single field goes in `patch`:
`{"patch": {"profile": {"project_phase": "Projektforslag"}}}`.

## The first hour

Read `read_project_facts`, `get_project_map` and `list_sbi_documents`. Fill
what the project's files state, with file and page. Then ask the user, in one
message, only for what is still missing. The usual list:

1. Is this the full documentation or a note on an existing structure? Which
   phase is the project in?
2. Project name, number, address, client.
3. The parties: who designs the building, who designs each section, who is
   the certified engineer and who checks (names, firms, certificate numbers).
4. Each building: what it is used for, new or existing, storeys above and
   below ground, the largest span, height and depth. Which building governs
   the classes, if there are several.
5. Is the structure simple or complex, traditional or not? Is it a simple
   house or a one-storey agricultural or industrial building?
6. How the work is split into construction sections, and who designs each.
7. The geotechnical report and the ground: foundation principle, groundwater,
   neighbouring buildings.
8. Site facts for loads: terrain, distance to the west coast, exposure.
9. Special loads: cranes, vehicles, machines, attached equipment, impact.
10. Which documents (drawings, reports, datasheets) the facts come from, so
    they can go into the source register.

## Classes: what drives them

The code derives every class from the facts. Quote `values`; never work one
out or type one into a document. To explain a class, or to tell the user
which fact would change it, use the inputs below. All classes come from the
**first building** in `buildings`. Put the governing building first, or ask the
user which governs.

- **Consequence class** (`values.KONSEKVENSKLASSE`): DS/INF 1990:2024 tabel 2,
  from the building's anvendelse (13 choices, labelled "1. …" to "13. …"),
  its largest span, its height over ground, its depth under ground and its
  storeys above ground. Storeys below set to 0 means depth 0. It is the lowest
  class whose every limit holds. Without anvendelse or any size, there is no
  consequence class.
- **Structural class** (`values.KONSTRUKTIONSKLASSE`): SBi 271 tabel 2, from
  the consequence class, the complexity (Simpel or Kompleks) and the
  experience level (Traditionel or Utraditionel). When the two are empty, the
  class is derived as simple and traditional: `values`, the class table and
  the documents show that class. Where the other answer gives another class
  (CC2: KK3), `openItems` then has one item of kind `assumption` (id
  KONSTRUKTIONSKLASSE, status Antaget) that names the building, the empty
  field and the other class. Quote the class with that reservation, ask the
  user for both, and record them on the building; the item then goes. It
  blocks nothing. Simple and traditional:
  CC1 KK1, CC2 KK2, CC3 KK3, CC3+ KK4. Otherwise: CC1 KK1, CC2 KK3, CC3 KK3,
  CC3+ KK4. The two KK1 boxes (a simple house; a one-storey agricultural,
  industrial or storage building with at most 40 m span) give KK1 only at CC2
  for a simple, traditional building. "Reducer konstruktionsklasse ét niveau"
  lowers it one level, never below KK1, with its reason.
- **Reliability class and K_FI**: CC1 gives RC1 and 0.9, CC2 RC2 and 1.0, CC3
  and CC3+ RC3 and 1.1. The safety class prints as Lav, Normal or Høj.
- **Execution class** (`values.EXC`): DK NA tabel C.1 for static loading:
  CC1 and CC2 give EXC2, CC3 and CC3+ EXC3. It is relevant when a steel grade
  is recorded or a building part's type is steel. The form has no field for
  fatigue loading. With fatigue (a busy crane runway) CC2 needs EXC3: ask the
  engineer and record the decision on the works.
- **Geotechnical category**: as stated in 3 Forundersøgelser; GK2 when empty.
- **A class stated by hand**: a consequence or structural class chosen on the
  building that differs from the derived one is an override. Its reason is
  "Begrundelse/noter for klassevalg"; A1.1 prints the override as a deviation.
  Record it only when the engineer states it.
- With two or more buildings that state class inputs, A1.1 2.2 prints a class
  table per building. The package's governing structural class is the highest
  of the buildings' stated classes and the sections' own class.

## The sections, field by field

Section ids are given in brackets: pass them as `section`. "Prints in" names
the document and chapter that print the field.

### 0 Front matter

- **Projektfase** (dokumentationsprofil): `profile.scope` (full package or
  "Notat (tillæg til eksisterende dokumentation)"), `profile.project_phase`,
  `profile.revision`, `profile.issue_date`, `profile.status`. They decide the
  document list and print in each document's information block.
- **Generelt** (general): the project's name (required for every document),
  abbreviation, number, address, parcel number, municipality, client, language,
  height system. From the contract or the user. Prints in every document's
  information block.
- **Aktører** (aktoerer): `aktoerer.liste`, one row per party: rolle (Bygherre,
  Bygværksprojekterende, Afsnitsprojekterende, Certificeret statiker,
  Certificeret tredjepartskontrollant, Projekteringsleder, IKT-leder, Andet),
  firma, navn, initialer, certifikatNr (certified roles only), ydelse,
  relation. Prints in B1.1 2.1, the signature fields of A1.1, A2.1 and B1.1,
  and the checkers in B2 and B3. The older "Projektorganisation (tidligere)"
  (organisation) is kept for old projects; fill the parties here.

### 1 The work and its sections

- **Bygværker** (bygvaerker): each structure with one building designer and
  one set of documentation.
- **Bygninger og bygningsdele** (buildings): one row per building: id, name,
  address, placement, footprint, building_type (Nybyggeri, Ombygning,
  Tilbygning, Renovering, "Nybyggeri og renovering", "Eksisterende bygning"),
  bearing_system, functions now and later, storeys, span, height, depth,
  anvendelse, the class inputs above, and `constructions`, its parts (type,
  element, function, main dimension, form, stage Ny, Eksisterende or
  "Eksisterende, ændres"). From the architect's drawings and the brief. Prints
  in A1.1 1.1 and 1.2 and B1.1 1.1.
- **Konstruktionsafsnit** (afsnitliste): `afsnit.liste`, one row per
  construction section: nr, navn, beskrivelse, the building it belongs to,
  type, use, projekteres_af (Bygværksprojekterende or Leverandør, then the
  supplier and its PDF's title), cc and kk when they differ from the
  building's, document_ref, the parts, the drawings and how it works. From the
  engineer's division of the work. The numbers are reused by every later
  document. Prints in A1.1 1.3, B1.1 2.2, B2.1.1 2.2 and the section's own
  documents. "Konstruktionsafsnit (udvidet)" (structural_design_sections) is
  an older table; use `afsnit.liste`.
- **Grænseflader** (graenseflader): `afsnit.graenseflader`, one row per
  meeting of two sections, or of a section and another trade: afsnit_a,
  afsnit_b, type, udformning, laster, tolerancer, funktionskrav, ansvar,
  opmaerksomhed, laster_fra, kilde, status. Prints in A1.1 1.3 and B1.1 3.3.
- **Udførelse** (udfoerelse) prints in A1.1 1.4. **Repræsentation** and
  **Tegningsliste** (repraesentation, tegningsliste) print in 1.5.

### 2 Grundlag (grundlag)

Cut-off date, units, coordinate system (2.1); the class interplay (2.2);
special safety requirements and tests (2.3); ICT (2.4); references (2.5).

### 3 Forundersøgelser (forundersoegelser)

From the geotechnical report, surveys and the existing building's papers.

- 3.1 site: ground level, description, services in the ground, neighbouring
  sites.
- 3.2 ground: geotechnical category, the report's reference, foundation
  principle and limits, groundwater, keeping the pit dry.
- 3.3 climate and environment, and its report.
- 3.4 existing structures: whether the work touches one (eksisterende),
  building against one, notes, its documentation, new documentation, and
  whether the change is significant (the 5 % rule).
- 3.5 adjacent structures; 3.6 planned future work.

### 4 Konstruktioner (konstruktioner)

The engineer's statements. 4.1 the stabilising system, diaphragms, deck type,
movement joints, assumptions, connections, the model; 4.3 functional
requirements; 4.4 robustness (approach, key elements, failure scenarios); 4.5
design life (50 years when empty), measures and sensitive parts; 4.6 fire
(action, requirements, fire category 1–6, risk class 1–4, collapse,
reference); 4.7 temporary states; 4.8 operation and maintenance. Many fields
offer typical sentences: pick the one that is true, or ask.

### 5 Materialer (materialer, materialeforhold)

Concrete C20/25 to C50/60, steel S235, S275 or S355, reinforcement B550B,
B500B or K500, exposure classes, timber service class 1–3, timber, masonry,
and material conditions (`materialeforhold.liste`). From the engineer or
product data. Prints in A1.1 chapter 5 with the partial factors in `values`.

### 6 Laster (laster, geometri)

The facts the Load file starts from: Load file, imposed category A–E, floor
load, terrain category 0–IV, basic wind velocity ("24 m/s (normal)" or "27 m/s
(randzone mod Vesterhavet)"), snow exposure (Vindblæst, Normal, Afskærmet),
whether seismic action matters, and the building's width, length and roof
pitch. Once a Load file exists the form hides this group, and its load values
come from the Load file ([loads](loads.md)).

### Special loads and equipment (saerlige)

`laster.saerlige` (below) and `laster.udstyr`: one row per piece of equipment
with a load: id UD1…, building, name, load, the special load it belongs to,
source, page, status. Prints in A1.1 6.10.

### Kilderegister (kilder)

`kilder.liste` and `kilder.fakta` (below). Prints in A1.1 2.5.

### Package settings

- **Dokumentnumre** (doknumre): `prefix`, `pattern` with the tokens
  {prefiks}, {kode}, {dok} and {nr}, and `overrides`, a fixed number per
  document designation. Change only when the user asks.
- **Bilag** (bilag): the annexes A1.1 lists.

### B1–B3: the project process and control

- **Forløb** (forloeb): the course of the project, B1.1 1.3.
- **Projektering** (projektering): design organisation and procedures, B1.1
  3.1, 3.3, 4.1 and 4.2.
- **Works** (works): each work with its execution class EXC1–EXC4, B1.1 2.3 and
  B2.2.1 2.2. From the Udførelse phase each work owes its own control
  documents.
- **Ændringer** (aendringer): structural changes, B1.1 chapter 5 and A4.
- **Kontrolskemaer** (control_forms): B2.1.1 chapter 4 and B3.1.1 chapter 2.
- **Kontroldokumentation, kontrolafsnit, kontrolpunkter** (kontroldokumentation,
  kontrolafsnit, kontrolpunkter): the control plans; the points print in B2.2.1
  3.2 and their results in B3.2.1 chapter 3.
- **Afvigelser** (afvigelser): id AF1…, what it concerns, the deviation,
  significant Ja or Nej, status Åben or Lukket, the follow-up. Prints in B3.1.1
  chapter 3 and B3.2.1 chapter 4. The follow-up is the designer's or the
  contractor's. Record what they state; never close a deviation yourself.

## Every fact rests on a document

- Each source is a row of `kilder.liste`: id, titel, fag, revision, dato,
  status (Gældende, Afventer, Erstattet) and `fil`, the ID of the project file
  (or `link` outside the project). A file the user attached goes into the
  project first (`request_file_upload`, then `add_project_file`). A Word file
  is added as the PDF its author issued, never converted by you.
- Read stored PDFs with `search_project` and `read_file_text`, and name the file
  and page of every fact taken from one. A special load, a piece of equipment
  and an open question record the page in `side` beside `kilde` ("12", "27 og
  29"); the table prints "LEV-004 …, side 12". Never type the page into the
  text. When two files disagree, or the only source is old, ask which holds
  before recording it.
- A single value (a span, a length, a level) has no source field of its own:
  record where it comes from as a row of `kilder.fakta` (felt is its form path,
  then beskrivelse, kilde, side, status, note). Status Antaget or Afventer
  keeps it an open item.
- An email or a chat message is not a source. A fact it states stays open
  until a document states it: ask for the document.
- Show a source's table or drawing as **evidence**: a picture block whose
  source is the stored PDF's page (`{fileId, page, area}`), with `sourceId`
  (the register entry) and, for a special load, `specialLoadId`. The figure
  prints its source line from the register, and the special load's section
  lists it. Never type a "Kilde:" line.

## Special loads

A crane, a tram, an overhead line, an impact on a buffer stop: each is a row of
`laster.saerlige`: id (SL1, SL2 …), navn, type (Kran (EN 1991-3), Skinnekøretøj,
"Køretøj / truck", Påkørsel, "Prellbuk / stød", "Fastgjort udstyr (fx
køreledning)", "Maskine / vibrationer", "Tank / væsketryk", Andet), what it
acts on, source and page, status (Oplyst, Antaget, Afventer, Godkendt), who
answers for it, and a description.

- A decision still owed is an **open question** of its own
  (`laster.saerlige[id=…].spoergsmaal`: spoergsmaal, ansvarlig, status Åben or
  Besluttet, kilde, side, and beslutning once decided). It stays an open item
  after the data has arrived.
- A1.1 prints each special load as a section of its own (type, source, status,
  responsible, open questions, decisions, the figures that document it). Never
  write those facts as text. Under a special load's own heading, insert the
  table of that load alone: block kind `projectTable`, view `saerligelaster`,
  `only` its ID ("SL4"). Equipment with loads (`laster.udstyr`) prints in the
  table `udstyr` (A1.1 6.10).
- The older free text "Evt. særlige laster (fritekst)" is replaced by the
  list. When the list has rows and the text is still there, `openItems` names
  it as a `conflict`: move what the list lacks into the list, then empty the
  text with `patch`.
- In the Load file its action type names it (`specialLoadId`): its status and
  source then follow Project 271 ([loads](loads.md)).

## Open items and how to close them

`openItems` is the project's to-do list: answer it before writing prose. Each
item has `kind`, `id`, `label`, `status`, `where` and sometimes `source` or
`how` (what closes it, in words).

| Kind | What it is | How it closes |
| --- | --- | --- |
| value | A derived value with no source yet (AFVENTER) | Its `how` says what closes it, and `where` whose it is: a field of Project 271, `loadFile`, or `document` |
| assumption | The structural class in `values` was derived while the building's complexity or experience level is empty | Ask the user; record both on the building (`how` names the fields) |
| fact | A row of `kilder.fakta` that is Antaget or Afventer | A document states it: set kilde, side and status Oplyst |
| specialLoad | A special load that is Antaget or Afventer | The source arrives: kilde, side, status Oplyst or Godkendt |
| question | An open question on a special load (id like "SL1.1") | The decision is made: status Besluttet and the beslutning |
| equipment | A row of `laster.udstyr` that is Antaget or Afventer | As a special load |
| interface | A row of `afsnit.graenseflader` that is Antaget or Afventer | Both sides agree: status Oplyst or Godkendt |
| source | A source register row with status Afventer | The document arrives: add the file, status Gældende |
| deviation | A row of `afvigelser` with status Åben | The designer or contractor states the follow-up |
| loadRow | A Load file row that is Antaget or Afventer | Fix it in the Load file ([loads](loads.md)) |
| conflict | Two places that disagree | Ask which holds; record it where it is owned |

The value items, and where each closes:

- QP_VAERDI: the Load file has wind (`set_load_action`, mode wind), or
  Project 271 states the terrain category, the basic wind velocity and the
  building's height.
- IMPERFEKTIONS_PCT: the Load file's imperfection case (`set_load_action`,
  mode imperfection). Its factor is then in `values`.
- LASTPLAN_TEGNINGSLISTE: a load plan is registered, as a row of the drawing
  register (`repraesentation.tegningsliste`) whose title or type says
  "Lastplan", or as a row of `bilag.liste` titled "Lastplaner".
- SEISMISK_PCT (when seismic action is marked relevant): the share of the
  vertical load, entered in the Load file in the app. No tool sets it.
- K0 and GAMMA_JORD have `where: "document"` and status "Skrives i
  dokumentet". They are not facts Project 271 lacks and nothing closes them:
  they are soil values of the geotechnical report, written in A1.1 section
  5.1. Say so once and do not try to close them.

The conflicts the form finds:

- 3 Forundersøgelser says the work touches an existing building, but every
  building is "Nybyggeri"; or it says "Ingen" while a building is a
  renovation, extension or existing building.
- A party in `aktoerer.liste` has another firm for the same role in the older
  project organisation.
- The old special-load text still holds words beside the list.
- The Load file disagrees with the form (terrain category, basic wind
  velocity, imposed category). The form's 27 m/s choice is one value; the
  Load file grades the coastal velocity from 27 down to 24 m/s over 25 km. A
  site near that zone can disagree for that reason. Ask the engineer which
  holds.

## Phases and the document list

First the scope (`profile.scope`). A small change to an existing structure
with full structural documentation is a note: `"Notat (tillæg til
eksisterende dokumentation)"` owes one document, the note, whatever the phase
(SBi 271, 7.2). Empty is the full package, and then the phase decides which
documents are owed (`list_sbi_documents`). The phase defaults to
Myndighedsprojekt.

| Phase | Documents it adds |
| --- | --- |
| Dispositionsforslag, Projektforslag | A1.1, A2.1, A3.1, B1.1 (preliminary) |
| Myndighedsprojekt (building permit) | A1.1 as the permit's start edition; for KK2–KK4 also B2.1.1, B2.2.1, B3.1.1 and the starterklæring |
| Udbudsprojekt, Udførelsesprojekt | Per construction section A1.2, A2.2, A3.2, B1.2 (KK2–KK4 also B2.1.2, B3.1.2); A4.1 |
| Udførelse | Control of the works: B3.2.1, B2.2 and B3.2 per work |
| Aflevering | A5 per work and the sluterklæring |

The structural class decides how much control is owed. KK1 owes no control
plans or reports and no declarations. KK4 adds third-party control documents
(B2.1.3, B3.1.3, B2.2.3, B3.2.3) and their start and end declarations. Quote
the class from `values`.

The app holds the package back while something blocks it, and
`list_sbi_documents` says what in `issues`: each with `severity` (`blocking`,
or `warning` for what the package should have), the `field` of Project 271
that closes it, and the message as the app shows it. An empty list means
nothing stands in the way. What blocks:

- the project's name is missing;
- no structural class can be found;
- from Myndighedsprojekt on, at KK2 or above, no Certificeret statiker in the
  parties;
- from Udbudsprojekt on, no construction sections;
- from Udførelse on, no works.

## Two Project 271 files

A project can hold more than one (a copy made to try a variant). Reading uses
the project's own, the oldest, and lists them all in `strLogicFiles`. Pass
`strLogicId` to read or change another. Before changing one or creating a
document, ask the user which is meant, naming them by title.

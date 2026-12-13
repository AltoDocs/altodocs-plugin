---
name: altodocs-structural-documentation
description: How a structural project is documented in AltoDocs, from the first fact to the signed documents. Project 271 (the project's facts and control panel), the Load file, the analysis (load takedown, member checks) and the documents after SBi 271 (A1 basis, A2 calculations, A3 drawings, B1 project statement, B2 control plans, B3 control reports). Load before recording project facts, building loads, analysing members, or creating, writing or reviewing any of these documents, and when asked what a project still lacks.
---

# Structural documentation in AltoDocs

A structural project is documented so that someone who was not there can check
it: every design prerequisite stated once, every calculation citing them, every
drawing matching the calculations, and the control recorded. SBi-anvisning 271
(Danish practice) sets out that documentation. Its structure works for any
structural project, so AltoDocs uses it as the backbone. Many users do not know
it: explain a document by what it is for, in plain words, before using its code
(the table in [the documents reference](references/documents.md) has both).

## The four layers

Every piece of information has one owner. Everything else reads it from there.

| Layer | What it holds | Where |
| --- | --- | --- |
| 1. Project 271 | The project's facts and its control panel: phase, parties, buildings, construction sections, the class chain, site and ground, structure, materials, special loads, the source register, open items, the document list | One per project. `read_project_facts`, `update_project_facts` |
| 2. Load file | The loads: basis, defined loads, wind and snow, combinations, load specifications, vertical and horizontal load takedown, reactions | A file of its own. `loads` toolbox |
| 3. Analysis | The numbers: load takedown in the Load file, members in beam, frame and design-app blocks and schedules, anything else in worksheets | Reports and the Load file |
| 4. Documents | A1–A5, B1–B3: live tables that print layers 1–3, plus the prose and calculations only that document holds | Reports made from the templates. `list_sbi_documents`, `create_sbi_document` |

A fact flows down, never up. A document never states a fact that layer 1 or 2
does not hold; to change what a document prints, change the layer that owns it.

## The order of work

1. **Find the project.** `list_projects` names the one open in the app
   (`openProject`). Say which project you work in. Then `get_project_map`
   (its files and what uses what), `read_project_facts` (facts, derived values,
   open items, how filled each section is) and `list_sbi_documents` (what the
   phase asks for and what exists).
2. **Fill Project 271 from the project's own documents.** Scope and phase,
   parties, buildings, construction sections, then site, ground, structure,
   materials and special loads. Every fact rests on a document in the source
   register. Details: [Project 271](references/project-271.md).
3. **Build the Load file.** Basis, loads, combinations, specifications, then the
   load path. Details: [loads](references/loads.md).
4. **Create and write the documents `list_sbi_documents` owes, in dependency
   order**, never in numbering order: A1.1 → B1.1 → B2.1.1 and B2.2.1 (from
   KK2) → A2.1 → A3.1; then, once the phase reaches the detailed design, per
   construction section A1.2.x → A2.2.x → A3.2.x → B1.2.x and B2.1.2.x. Finish
   and read back one document before the next. Details:
   [documents](references/documents.md), then the guide of the document:
   [A1](references/a1-basis.md), [A2](references/analysis.md),
   [B1–B3](references/b-control.md).
5. **Report what is still open**: the open items of Project 271, the facts a
   document still waits for (`missing`), the sections still to write.

A small job does not need everything: do the part the user asks for, in this
order, and say which earlier step it depends on.

## Walkthrough: a small new building

An example of the whole route: a one-storey steel workshop with two frames
and pad footings, the user's architect drawings and soil report in hand,
phase Myndighedsprojekt.

1. `list_projects`, then `get_project_map`, `read_project_facts`,
   `list_sbi_documents`. The PDFs the user gave you go into the project:
   `request_file_upload`, then `add_project_file`. Read them with
   `search_project` and `read_file_text`, noting file and page.
2. `update_project_facts`: scope (the full package), phase, language,
   parties, the building, the construction sections the user or the documents
   name (when nobody has, propose a division in your questions and record it
   once confirmed), the source register (each PDF a row with its file),
   site and ground from the soil report, materials. The building `B1` is
   already there: update it. Read back `values`: the consequence and
   structural class (KK2 in this example). Quote them. While the building's
   complexity and experience level are empty, the structural class is derived
   as simple and traditional, and an `assumption` item in `openItems` says
   so: quote the class with that reservation.
3. One message of questions, every gap at once: the client's name and the
   address if no document states them; the frame spacing and the eaves height
   where the drawings are silent; base fixity; the deflection limits; who
   checks the design; the construction sections; the building's complexity
   and experience level, both, when no document states them (the structural
   class assumes simple and traditional until they are recorded); and every
   value Project 271 filled in by itself (design life, geotechnical
   category). Only a question that stops the start (which of several
   workspaces) is asked before working.
4. The Load file: `list_load_files` (none yet: the first SBi document starts
   one from Project 271's load facts, or `create_load_file`),
   `read_loads_guide`, `set_loads_basis`, `set_load_action` for wind and snow,
   `add_load_spec` for the roof build-up, `set_load_takedown` for each frame,
   `set_stability_takedown` for the bracing, `read_loads` to check.
5. `create_sbi_document` with `template: "a1"`. Ask for what its `missing`
   adds; write its sections by the [A1 guide](references/a1-basis.md);
   `read_document` to check. Then `"b1"`, `"b2"` and `"b2-2"` (owed in KK2),
   then `"a2"` (A2.1: the load views print the takedown; write the static
   system and the conclusions), then the structural model (skill
   `altodocs-bim`), its sheets with `export_bim_model`, and `"a3"` with the
   sheets attached.
6. When the user says the detailed design has started, record the phase
   (Udførelsesprojekt): the list now owes A1.2.1, A2.2.1, A3.2.1, B1.2.1 and
   B2.1.2.1. In A2.2.1 (`template: "a2"`, `section: "1"`): a frame block per
   frame with `apply_loads_to_frame`, a beam schedule for the purlins, a
   `foundation` design app per footing with the frame's base reactions per
   load type. Write the seven parts per member; `read_verification_summary`
   before reporting.

Each step ends with a short report: what changed, the link, what is still open.

## A note instead of the package

Not every job is a new building. A small change to an existing structure that
already has full structural documentation (a new load hung from existing
beams, a replaced beam, a hole for an installation) is documented by **one
note** (*statisk notat*), a supplement to the existing calculations
(SBi 271, 7.2 and 1.4.6). It never gets the A1.1–B3 package.

- Decide it first, from what the user describes; ask when it is unclear.
  Record it in Project 271: `profile.scope` is
  `"Notat (tillæg til eksisterende dokumentation)"`. `list_sbi_documents` then
  owes the note alone, and `create_sbi_document` with template `notat` makes it.
  A note already written as an ordinary report is listed as the note with
  `attach_sbi_document` (code `NOTAT`); never write it again.
- The existing documentation is the basis: register it in the source register
  and take its figures and numbers from it with file and page.
- The new load is a special load in Project 271, with its open questions. A
  Load file is needed only when the change alters the building's own loads.
- Details: [the note](references/note.md).

## Rules that are never broken

1. **Never invent a fact.** Site facts, geometry, spans, loads, classes, names,
   numbers and dates come from the user or the project's files. If one is
   missing, ask for all missing items in one message. In a document, an open
   fact prints as `AFVENTER` where it belongs.
2. **Documents are the sources, not messages.** A fact needs a document in the
   source register (a report, a drawing, a datasheet, minutes). A fact that only
   an email or a chat states stays open until a document states it: record it
   with a row of `kilder.fakta`, status Afventer, and ask for the document.
   The engineer's own decisions (the parties, the construction sections, a
   chosen limit) are recorded as the user states them.
3. **The code derives the classes.** Consequence class, structural class,
   execution class and K_FI come from `read_project_facts` (`values`). Quote
   them; never work one out yourself. In a job without Project 271 (a single
   calculation), a class or factor the user states is used as given and
   named as given.
4. **One place per fact.** Record it where it is owned; never type it again
   into a document. Live tables are not typed into.
5. **Quote results, do not recompute them.** Load values and takedowns from
   `read_loads`, member results from the saved block, worksheet results from
   `evaluate_worksheet`. A number in prose is one a tool returned.
6. **Two sources that disagree are a question.** `read_project_facts` lists them
   as open items of kind `conflict`. Ask which holds; never pick one. The same
   for the project map's `checks`: a report Project 271 no longer lists beside
   the one it lists, or another revision of a registered source. Ask the user
   which counts; never delete or pick yourself.
7. **Each document holds only its own kind of content.** A1 holds no
   calculations, A2 restates no prerequisites, B1 no technical assumptions.
8. **Declarations and signatures stay with the engineer.** Leave the named,
   dated places; never fill them or state that a control found nothing.
9. **One language per document**, the one it is written in; a new one in the
   language of the request. Dot decimals in calculations.
10. **Only this project's facts and the standards.** No wording, names or
    numbers from other firms' documents, and no company, person or project that
    is not a fact of this project.

## How to answer

- After a change, say in one or two sentences what changed and give the link
  the tool returned. A created document is a start: name what it still waits
  for and how many sections are left to write. Never call a document finished
  before reading it back.
- Name files and projects by their titles, never by an ID.
- If a tool refused what it should have taken, read back unclearly or made you
  work around it, end with a short list of those points, so the user can pass
  them on to AltoDocs.

## References (read the one the work needs)

- [references/project-271.md](references/project-271.md): Project 271 section
  by section, sources and evidence, special loads, open items, phases.
- [references/loads.md](references/loads.md): building the Load file, special
  loads as action types, the load takedown.
- [references/documents.md](references/documents.md): every document, what the
  phase and class owe, the order, creating, live tables, writing a section
  well, A3, A4, A5, figures.
- [references/a1-basis.md](references/a1-basis.md): A1.1 and A1.2 heading by
  heading: the live table, what you write, what never.
- [references/analysis.md](references/analysis.md): A2.1 and A2.2 heading by
  heading, which tool for which member, the steps for a beam, a schedule, a
  design app and a frame, the conclusion.
- [references/b-control.md](references/b-control.md): B1, B2 and B3 heading by
  heading, and what the structural class changes in the control.
- [references/note.md](references/note.md): the note for a small change to a
  documented structure.

Without a skill mechanism, read a reference with `read_skill` and its
`reference` (`project-271`, `loads`, `documents`, `a1-basis`, `analysis`,
`b-control`, `note`).

# The note: one change to an existing, documented structure

The one document of a project whose scope is a note (`profile.scope`
"Notat (tillæg til eksisterende dokumentation)"), created with
`template: "notat"`. A supplement to the existing documentation, not a new
one: it refers to that documentation by page and shows only what the change
alters (SBi 271, 1.4.6). Its name says it is a note: `create_sbi_document`
names it "Statisk notat — …" by the project's naming; a note written by hand
starts "Notat – ". Its first line says it is a note, a supplement to the
existing documentation. Show only what a checker needs.

Before it: the scope is recorded in Project 271 (the main page, "A note
instead of the package"), the existing documentation is a row of the source
register with its file, and the new load is a special load. A note already
written as an ordinary report is listed with `attach_sbi_document` (code
`NOTAT`), never written again.

Its sections, in order:

1. **Formål og konklusion.** In plain words: what is checked, the utilisation
   the existing documentation shows, the utilisation with the change, why they
   differ, and the condition the answer rests on. First, so a reader has it
   without reading further. No calculation here.
2. **Grundlag.** The source register (the existing documentation with date
   and revision) and the classes, as live tables. Write only what differs from
   the existing documentation.
3. **Den eksisterende konstruktion.** The affected part and its load path as
   the existing documentation shows it, with its figures as pictures of the
   stored PDF's pages (`sourceId`). Quote its result for the affected members;
   never recalculate the existing documentation's own check.
4. **Ændringen og dens laster.** Where the change is and the load it adds, as
   a special load in Project 271 with its open questions (its table prints
   here). Decide, by SBi 271, 1.4.6, which members' load effects change by
   more than 5 %: those are the ones the next section checks.
5. **Eftervisning.** ONE beam block or worksheet per affected member, with the
   new load. Where a share of the load is uncertain, take the safe side in that
   one check. Supports and primary members in one sentence with their numbers
   (the extra load in per cent and the existing utilisation).
6. **Krav til udførelse.** What the check assumes of the work and what is
   checked on site.
7. **Forbehold og åbne punkter.** The conditions and who confirms them; a
   question about the load is recorded on the special load.

Worksheets in a note: every region at the left edge (x = 0), a result shown
inline by ending the formula with `=`, a short note beside each formula, the
grid on, no numbered headings inside.

Attach the existing documentation with `update_document_attachments` (an annex,
labelled Bilag A, B …) and name it with a link to the file, never by a typed
annex letter. A note is controlled as A4.

# Report recipes

Common jobs as tool sequences. Each assumes the inputs are known; ask for
missing ones first, in one message. Use a new `requestId` for every write and
the latest `version` you hold.

## 1. A short calculation report: a worksheet and a beam check

When the user asks for a worksheet only, the worksheet is the check: leave
out the beam block (steps on "Beam B1"), or offer it in the reply.

1. `list_projects`; say which project you use.
2. `create_document` with: heading "Purpose and basis", a paragraph naming
   the member, the standards and the sources; heading "Loads"; a `worksheet`
   with the characteristic loads and the line load on the beam (inputs above
   formulas, left 0); heading "Beam B1"; a `beam` block with the span,
   section, supports, the same characteristic loads per load case, the
   combinations and the deflection limit; heading "Conclusion" with a short
   paragraph.
3. `evaluate_worksheet` with `canvasId` = the worksheet's block ID, from
   `added` in the answer of `create_document` (the block of type
   "math-canvas"). Fix every error with `update_region`.
4. `read_document` (`find`: "B1", or `outline: true`): read the beam's
   governing check, utilisation and deflection.
5. `list_reference_targets`, then `update_document_text` on the conclusion:
   write the results as references to the worksheet values and state the
   beam's verdict, its utilisation and what was not checked.
6. Reply with the result, the assumptions and the link.

## 2. A revision: the span changes

1. `read_document` with `outline: true`, then the blocks that hold the span:
   worksheet, beam, sketch, table, conclusion.
2. `read_worksheet` for the region that defines the span.
3. One `edit_document` call: the worksheet region (operation worksheet,
   action update), the beam (operation beam, the whole model as read, in its
   own unit, positions of supports and loads moved too), the sketch's label
   (operation drawing),
   the table cell (operation tableCell). Conclusion text last, after reading
   the new results.
4. `evaluate_worksheet` and read the beam back; then `update_document_text`
   for the conclusion. Say what changed and which check now governs.

## 3. A photo with marks

1. The photo is a file you hold: `request_picture_upload`, one HTTP PUT of the
   file, then `insert_document_block` with a `picture` block (`uploadId`,
   caption) after the right block. A file attached to the chat:
   `insert_document_picture`. Neither possible: an empty `figure` with its
   caption and file name, and tell the user to drop the file on it.
2. `preview_block` with `grid: true` on the new block (its ID is in the
   answer's `added`).
3. `annotate_document_picture`: arrows, circles and labels with
   `background: "white"`; a dimension needs `mmPerPixel` from a known length.
4. `preview_block` again and correct marks that miss their target.

## 4. Make a report look like another

1. `list_documents` to find both reports by title; ask if several fit.
2. `update_document_template` on the target with `fromDocumentId` = the model
   report, plus the target's own title page fields (project title,
   document type, date) from facts you have.
3. `read_document_template` to confirm; say which parts were taken.
4. For every future report, offer `update_document_defaults` with the same
   `fromDocumentId`.

## 5. A member list as a schedule

1. Read the list (a table the user gave, a project spreadsheet with
   `read_spreadsheet`, or a Load file's beam assignments).
2. `insert_document_block` with `{"kind": "schedule", "app": "beam", "name":
   "Floor beams"}`.
3. `read_document_schedule`: the shared settings (material, grade, restraint,
   deflection limit) and the row columns.
4. `update_document_schedule`: `shared` with the settings the user gave, and
   `addRows` with one row per member: name, span in m, section,
   characteristic line loads per load type. Or `loadFileId` to take the Load
   file's beam assignments, then the spans the user gives.
5. If the user wants sizes chosen: `lightestSections: "all"` (with `sizing`
   for a utilisation cap). Choose `print` (summary, governing, all), and
   `annex: true` when every check of every row should stand in an annex.
6. Report the verdict line, every failing or uncalculated row, and the sizes
   chosen, from the answer's `schedule`.
7. Columns or footings below: a second schedule with `memberLoads` from the
   supports its read lists.

## 6. Finish and print with annexes

1. `read_document` with `outline: true`: no EMPTY figures left unexplained, no
   beam stale or failing without a note.
2. `update_document_attachments` with the project PDFs (calculations from
   others, soil report) as annexes; name each in text with its
   `[[ref:annex:…|typeAndNumber]]` marker from `list_reference_targets`.
3. `read_document_template`. Fill the title page from what you know (title,
   subtitle, date; a field nobody gave stays empty) and set the style's
   language to the report's, or take another report's look. A report never
   set up prints placeholder text on its title page: `placeholders` names the
   fields.
4. `export_document_pdf` with a new `pdfDocumentId`. If the answer lists
   `placeholders`, set or empty those fields and print again with
   `replacePdfId`. Give the link, and name what `skipped` lists.

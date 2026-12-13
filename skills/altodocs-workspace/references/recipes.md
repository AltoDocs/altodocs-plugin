# Recipes

Each recipe is a short sequence. Read every answer before the next call, and
give the user titles and links, never IDs.

## Start a new job

The user describes a new job ("a new extension at …, start a project").

1. `list_projects`. If a project for this job already exists, use it and say
   so. Never put the job into another job's project.
2. `list_workspaces`. Use the workspace the user's other jobs are in; ask by
   name when more than one fits.
3. `create_project` with new `projectId` and `requestId` UUIDs, the name the
   user gave (or the address and the kind of work), and `caseId` when they
   gave a job number. Say that you created it.
4. `get_project`, then `create_folder` for each folder the job needs, passing
   each answer's `state` on as the next `expectedState`. Make only the folders
   the user asked for, or a few plain ones when they left it to you (for
   example "Sources", "Calculations", "Drawings"); say which.
5. Create the first files the user asked for, each with its own tool and
   `folder`: `create_document`, `create_mathcanvas`, `create_spreadsheet`.
   No tool makes a drawing: new 2D drawings are no longer made, and a DWG/DXF
   drawing the user makes in CAD in AltoDocs. Each answer names the folder the
   file was saved in. Facts,
   loads and SBi 271 documents follow `altodocs-structural-documentation`.
6. Reply with the project's name and one link per file created.

## Bring a client's PDFs in and find a value

The user gives you PDFs (a geotechnical report, earlier calculations, drawings)
and asks for a value ("what bearing capacity does the soil report give?").

1. Find the project (`list_projects`, `openProject`) or create it.
2. For each PDF: `request_file_upload`, the PUT, `add_project_file` into the
   sources folder. See [uploads](uploads.md); if the address cannot be
   reached, the user drags the files in and you continue from step 3.
3. `search_project` with the words the document would use, in its language,
   narrowed with `types: ["pdf"]`. Try a second term before you conclude it is
   not there.
4. `read_file_text` from the hit (`start` = the passage, or "page 12") to read
   the value in its context: units, conditions, the table it sits in.
5. A value in a table, drawing or scan that the text does not give:
   `view_file_page` on that page, with `area` for a part.
6. Answer with the value, its unit, the file and the page. Two documents that
   disagree are a question for the user, not a choice for you. Recording it as
   a project fact is `altodocs-structural-documentation` work.

## Reorganise a project

The user asks to tidy a project ("put the calculations in one folder, rename
the old drawings").

1. `get_project_map` for every file and its folder, and `get_project` for the
   folders and the `state`.
2. Say the plan in a few lines (which folders, which files move, which names
   change) and wait for the user's yes when it touches more than a few files.
3. Folders first: `create_folder` for each new one, `rename_folder` for one
   that changes name.
4. Files one at a time: `get_document_info`, then `move_document` with
   `targetProjectId` set to the same project and `folder` always given, or
   `rename_document`. A Load file, Project 271 or a CAD (CADCraft) drawing cannot be
   moved by the tools: name them so the user moves them in AltoDocs.
5. Empty folders left behind: `remove_empty_folder` only when the user wants
   them gone.
6. Report what moved, the final names (a name taken in a folder becomes
   "Name (2)") and anything the tools refused.

Moving a file to another project: `get_file_links` first. Links between files
work within one project, so a report that shows the file loses it.

## Recover a trashed file

The user misses a file ("the beam sheet is gone").

1. `get_project_map` (it is not there), then `list_trash` for the project.
   Match by title; ask by title when several fit.
2. `restore_document` with the `version` and `propertiesVersion` from
   `list_trash` (or from `get_document_info` with `includeTrashed: true`) and
   a new `requestId`.
3. The file returns to its folder, with its content and history. Give its
   link; if its name was taken meanwhile it came back as "Name (2)": say so.

A file trashed more than 30 days ago is deleted for good and cannot be
recovered; `deletedAfter` is the date for each file still in Trash. A Load
file, Project 271 or CAD (CADCraft) drawing in Trash is listed with a `restoreNote`:
the user restores it from Trash in AltoDocs.

## Copy an earlier job as a starting point

1. Find the earlier project. Ask whether the user wants the whole project
   (`duplicate_project`, new name) or only some files (`duplicate_document`
   into the new project, with `targetProjectId` and `folder`).
2. A copied file keeps the earlier job's facts and values. Say that they must
   be checked for the new job, and change nothing in the copy unless asked.

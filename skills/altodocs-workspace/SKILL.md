---
name: altodocs-workspace
description: Find, organise and read AltoDocs projects and files from chat. Use to find a project or file, start a new job (project, folders, first files), create or copy projects, make, rename or remove folders, rename, move, copy, trash or restore files, add a PDF to a project, and search or read across a project's files and PDFs. Not for writing a file's content, which is the skill for that file type.
---

# Projects, folders and files

AltoDocs keeps an engineer's work in projects. A project is one job. It holds
files in folders: reports, MathCanvas worksheets, spreadsheets, drawings,
a Load file, Project 271, PDFs, BIM and IFC models. This skill is how you find
your way, keep the project tidy and read across it. Writing the content of a
file is the work of the skill for that file type.

## Rules

1. **Answer first.** What the conversation already answers needs no tool.
   Open files only for what only a file holds; change them only when asked.
2. **Name things by title.** Never show an ID to the user. When a name fits
   several projects or files, ask which one, by title.
3. **Never guess an ID or a link.** Take IDs from a tool answer. Give the user
   the `url` the tool returned, after the save is confirmed.
4. **Read the version just before a write.** Projects and folders need
   `get_project`; files need `get_document_info`. Send what you read unchanged.
5. **One job, one project.** Never put one job's files in another job's
   project. When the work needs a project that does not exist, create it and
   say so. Never ask the user to create one.
6. **Do what was asked.** Do not clean up, rename or trash other files. Offer
   extras in your reply.
7. **Report what the tool saved,** not what you sent. A file name can change
   on save (see Names); say the final name.

## Find your way

- **`list_projects` first.** It gives every project this connection can use.
  Its first page also carries `howAltoDocsWorks` (how a project is organised)
  and, when the user has a project open in the app, `openProject` with a short
  brief: its files by type, its Load files, its Project 271 facts and which
  SBi 271 documents exist. "This project" means `openProject`; say which
  project you use.
- **Paging.** `list_projects`, `list_workspaces`, `list_documents` and
  `list_trash` return `nextCursor`. Pass it as `after` for the next page
  (`limit` up to 50). Projects come sorted by name.
- **`get_project_map`** is the whole project in one answer: every file of every
  type with its folder, headings, link and what it holds, what uses what, and
  `checks`. Read it first for any request about a project or more than one
  file. Raise `budget` (up to 40000) for a large project; detail is dropped
  first when it does not fit.
- **`list_documents`** lists a project's files of every type, each with its
  saved `type` (see [file types](references/file-types.md)) and link, and
  finds them by a part of their title (`q`, any case). It gives no folders and
  nothing of what a file holds: `get_project_map` has both.
- **`get_document_info`** reads one file's type, title, folder, `version`,
  `propertiesVersion`, whether it is in Trash (then also `trashedAt` and
  `deletedAfter`), and its link, without its content.
- **`get_project`** reads a project's name, its workspace, its `folders` (every
  folder the app shows) and its `state`: the name and the registered folder
  paths, which every project and folder change takes back unchanged.
- **`list_workspaces`** lists the user's workspaces: their personal one and
  each organisation, with `kind`.

## Read across a project

These read the saved files. Nothing is guessed.

- **`search_project`** finds words in every file at once: report text and
  tables, worksheet text and formulas, load names, spreadsheet cells, the pages
  of stored PDFs, the texts, layers and block names of drawings, the storeys
  and element names of IFC models. It matches words, not meaning: use the term
  the documents use, in their language, and try a second word before you say
  nothing is there. `types` narrows the search by saved type (see
  [file types](references/file-types.md)).
- **`read_file_text`** reads one file on from a hit, passage by passage: a PDF
  page by page, a report block by block. `start` takes a passage number or a
  label such as "page 12". `file` takes an ID, or a title that only one file
  has.
- **`view_file_page`** shows a page of a project PDF as a picture: a drawing,
  a plan, a section, a figure, a scanned page. Give `area` to look closer at a
  part. Find the page with `search_project` first.
- **`get_file_links`** shows what one file uses, what uses it, in which block,
  and every file a change would reach. Read it before changing or trashing a
  Load file, a spreadsheet or Project 271, and before moving any file to
  another project.
- **`find_link_path`** answers "does this file depend on that one?" without
  opening both.
- **Project decisions**: `read_project_decisions` before writing for a
  project, and follow them; `record_project_decision` records a lasting
  decision the user just stated, as one short sentence.
- **`link_documents`** records a reference from one file to another with a
  relationship label (`unlink_documents` removes it); `get_file_links` and
  `get_project_map` then show it from both ends.
- **The source library** (standards notes and guides): `list_source_documents`
  gives the index, `read_source_document` reads one, section by section. State
  only what its text says.
- **Project facts** (parties, classes, sections, site, materials) are
  Project 271's: `read_project_facts`. For that work, read the
  `altodocs-structural-documentation` skill.

When you state something from a PDF, name the file and the page. A map entry
under `notRead` is known by its title only: say so and do not describe it;
call again when its reason says the time ran out. A scanned PDF without text
has nothing to search: look at its pages with `view_file_page`. When `checks`
names two revisions of a source, or a report Project 271 no longer lists
beside the one it lists, ask the user which counts; never pick or trash one
yourself.

## Projects

- **Create** when the work needs a project that does not exist: choose the
  workspace with `list_workspaces` (when more than one fits and the user named
  none, ask by name before creating: it is the one question that cannot wait
  for the end of the job), then
  `create_project` with new UUIDs for `projectId` and `requestId`, the
  `organizationId` and a name. `caseId` takes the job number when the user
  gives one. The new project is usable at once. It needs an editing seat in
  that workspace.
- **Copy** with `duplicate_project` when the user asks for one: new UUIDs for
  `copyId` and `requestId`, and a new name. It copies the live files with their
  history and media. Sharing is reset to the user alone.
- **Rename** with `rename_project` and `expectedState`. It needs the right to
  manage the project.
- A connection made without project creation is refused with "Reconnect with
  project creation permission". Tell the user to connect AltoDocs again from
  their AI app; never ask for a password or a token.

## Folders

A folder path is relative, with `/` between levels: `Calculations/Beams`. No
empty, `.` or `..` parts, at most 500 characters.

1. Read `get_project` and pass its `state` unchanged as `expectedState`.
2. Call `create_folder`, `rename_folder` or `remove_empty_folder`. Each
   answer returns the new `state`: use it for the next folder change.

- `create_folder` makes the parent folders too.
- `rename_folder` moves the whole subtree with its files. It refuses a
  destination that already exists.
- `remove_empty_folder` refuses a folder that holds any file, Trash included.
  Files in Trash leave it when the user empties Trash in AltoDocs, or after
  30 days.
- A folder made by saving a file into it (for example the folder a printed PDF
  goes to) is in `folders` but not in `state`. `rename_folder` takes it like
  any other folder. `remove_empty_folder` refuses it, since it holds files: it
  is gone once they are moved.
- Make a new job's folders with `create_folder` before you save files into
  them.

## Files

Each file type is made by its own tool; [file types](references/file-types.md)
lists them, their links and what the tools below accept.

`rename_document`, `move_document`, `duplicate_document`, `trash_document` and
`restore_document` take reports, MathCanvas worksheets, spreadsheets, 2D
drawings, PDFs, BIM models, IFC models and FEM models. A Load file,
Project 271 and a CAD (CADCraft) drawing are refused: the user does that in AltoDocs.

1. Read `get_document_info` just before (with `includeTrashed: true` for a
   file in Trash).
2. Send its `version` as `expectedVersion` and its `propertiesVersion` as
   `expectedPropertiesVersion`, with a new `requestId`.
3. Read the answer: final title, folder and link.

- **Rename** keeps content, history and folder.
- **Move** goes to `targetProjectId` (the same project to change folder) and
  `folder`. Leaving `folder` out, or null, puts the file at the project root:
  give the folder you mean. Links between files work within a project: check
  `get_file_links` before moving a file to another project.
- **Copy** with `duplicate_document` needs a new `copyId` UUID. It keeps the
  original's folder unless you give `folder` (null is the root), and can go to
  another project with `targetProjectId`. Sharing is never copied.
- **Trash** with `trash_document`. Say that the file can be restored for 30
  days and is then deleted for good. Check `get_file_links` first: a report
  that shows the file loses it.
- **Restore** with `restore_document`. `list_trash` lists every trashed file
  with both versions, when it was trashed (`trashedAt`) and when it is deleted
  for good (`deletedAfter`): give the user that date. The file returns to its
  folder.

**Names.** Two files in one folder never share a name. A create, rename, copy,
move or restore into a folder that already holds the name saves it as
"Name (2)"; the answer says so in `titleNote`. Tell the user the name it got.

## Adding files

A PDF the user gave you as a file goes into its project: `request_file_upload`,
one HTTP PUT of the file from your workspace, then `add_project_file`. Its text
is read at once. Pictures go into reports through `request_picture_upload`,
and a Revit or IFC file starts a BIM model through `request_model_upload`.
Never retype a file's contents as text. Steps, limits and what to do when the
upload address cannot be reached: [uploads](references/uploads.md).

## Failures

- **Lost answer or `retryable: true`.** Repeat the exact call: the same
  `requestId`, the same new IDs, the same arguments. A saved change answers
  `replayed: true` and is not done twice. New IDs on a retry make a
  duplicate project or file.
- **"Request ID reused".** You sent a known `requestId` with other arguments.
  A new change needs a new `requestId`.
- **Conflict (409: "changed; read again").** Someone changed it since you
  read. Read again, decide whether the change still makes sense, then send it
  with the new versions and a new `requestId`. Never copy a version out of an
  error.
- **Too many requests (429).** Wait the seconds `Retry-After` gives, then
  repeat the same call. Make writes one at a time.
- **Unavailable or not found.** The file or project is not reachable through
  this connection. The user may have limited the connection to certain
  projects: they change it under Settings → Connected apps in AltoDocs. Never
  try other IDs.
- **Refused (422) or not supported.** Report the reason as given. Do not work
  around it by recreating, copying or retyping a file.
- **Part of Professional, or the free plan is full.** An account without a
  Professional seat works on the free plan: it reads its projects and makes
  and edits reports, calculations, spreadsheets, Load files and drawings, with
  a limit on how many files it holds. Printing to PDF and BIM models are part
  of Professional. Say what the refusal says, once, with its link, and go on
  with what the free plan does: a file that is saved can be opened and printed
  in AltoDocs by the user.

## What the tools cannot do

No sharing or membership changes, no deleting a project, no deleting a file
for good (Trash keeps it 30 days; the user can empty Trash in AltoDocs), no
billing or seats. No tool reaches the organisation library or the community
templates: the user takes a template in AltoDocs, then you work on the file.
Say so plainly and name the place in the app.

## Recipes

Start a new job, bring a client's PDFs in and find a value, reorganise a
project, recover a trashed file: [recipes](references/recipes.md).

If your tool list has `open_toolbox`, the upload and page tools sit in the
`project-files` toolbox.

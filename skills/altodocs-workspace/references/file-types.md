# File types

Every file of a project has a saved type. `get_project_map` names each file by
a readable kind ("report", "drawing"); `search_project` `types` takes the saved
type in the second column.

| Kind | Saved type | Made with | Folder on create | Rename, move, copy, Trash by tools |
| --- | --- | --- | --- | --- |
| Report (document) | `gen2` | `create_document`; an SBi 271 document with `create_sbi_document` | `folder`; an SBi 271 document goes to its package's folder | Yes |
| MathCanvas worksheet | `mathcanvas` | `create_mathcanvas` | `folder` | Yes |
| Spreadsheet | `sheets` | `create_spreadsheet` | `folder` | Yes |
| 2D drawing | `cad` | no longer made: read and changed with the `cad_*` tools | — | Yes |
| Load file | `loads` | `create_load_file` | `folder` | No: in AltoDocs |
| Project 271 | `a11_parameters` | the first `update_project_facts` | Project root | No: in AltoDocs |
| PDF | `pdf` | `add_project_file`; `export_document_pdf`; `export_bim_model` | `folder`; a printed report goes to "Eksporter" unless you name one | Yes |
| BIM model | `bimc` | `create_bim_model` | `folder` | Yes |
| IFC model | `ifc` | `export_bim_model` (IFC4), or uploaded by the user in AltoDocs | — | Yes |
| CAD drawing (CADCraft, DWG/DXF) | `cadcraft` | the user, in CAD in AltoDocs; no tools | — | No: in AltoDocs |
| FEM model | `fem` | the FEM tools, only on accounts that have FEM models | — | Yes |

Notes:

- **Search by type.** A 2D drawing is `cad`; `cadcraft` finds only CAD
  (CADCraft) drawings. To search all drawings, give both.
- **No new drawing by tools.** New 2D drawings are no longer made, and CAD
  (CADCraft) has no tools: for a new DWG/DXF drawing the user makes it in CAD
  themselves. A sketch is a markup sketch in a report; a building's plans and
  sections come from its BIM model.
- **A markup sketch is not a file.** It is a drawing block inside a report
  (`altodocs-markup`).
- **One Load file per project, as a rule.** Check `list_load_files` first; a
  title already used is refused.
- **One Project 271 per project.** It is created by the first fact recorded.
  When a project has more than one, ask which one the user means.
- **A report's title** is made unique in its folder: "Name (2)".
- **Pictures** are blocks in a report or on a worksheet, not files of their
  own.

## Which skill writes the content

| File | Skill |
| --- | --- |
| Report, its tables, pictures, worksheets, beams, schedules, PDF print | `altodocs-engineering-report` |
| SBi 271 documents, Project 271, Load file, load takedown, member checks | `altodocs-structural-documentation` |
| MathCanvas worksheet | `altodocs-mathcanvas` |
| Spreadsheet | `altodocs-spreadsheets` |
| 2D drawing (changes to an existing one) | `altodocs-cad` |
| Sketch or marks on a picture in a report | `altodocs-markup` |
| BIM model, Revit or IFC file | `altodocs-bim` |

## Links

Every answer that names a file carries its `url`. Give that one; never build a
link by hand. What each opens:

| Kind | Opens |
| --- | --- |
| Report | The report editor. A block link (from `read_document`) opens that section |
| MathCanvas, spreadsheet, 2D drawing, Load file, CAD drawing, FEM model | The file's own editor |
| PDF, BIM model, IFC model | The project's file viewer |
| Project 271 | Project 271's page |

A link opens only for someone who can open the project. Sharing is the
user's, in AltoDocs.

## What each read tool takes

| Tool | Files |
| --- | --- |
| `list_documents` | Every file of the project: title, saved type, link |
| `get_document_info` | Reports, MathCanvas, spreadsheets, 2D drawings, PDFs, BIM, IFC and FEM models |
| `list_trash` | Every trashed file; one the file tools do not take says so in `restoreNote` |
| `get_project_map`, `search_project`, `read_file_text` | Every file of the project |
| `view_file_page` | PDFs |
| `read_document` | Reports |
| `read_worksheet` | MathCanvas worksheets |
| `read_spreadsheet` | Spreadsheets |
| `cad_read_drawing` | 2D drawings |
| `read_loads` | Load files |
| `read_project_facts` | Project 271 |
| `read_bim_model` | BIM models |

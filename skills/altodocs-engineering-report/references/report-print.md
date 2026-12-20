# Printing a report: template, defaults, annexes, PDF

What a report looks like on paper is its print template (Preview / Print ▸
Template in AltoDocs). PDF, package and Word exports all print it.

## Read and set the template

`read_document_template` gives the title page fields, which pages show which
logo, the logos it holds (type and size), the header, the table of contents
and `style`. `seeded: false` means the report has never been opened for
printing and starts from the user's global document defaults.

`placeholders` names the fields that still hold the standard template's own
words and print them: "cover1.date" (JANUARY 2026), "cover1.client" (CLIENT
NAME), "cover1.projectTitle" (PROJECT TITLE), "cover1.subtitle" (SUBTITLE OR
DESCRIPTION), and on a page that shows the company details or the project
table the `cover2` fields ("Company Name", "PRJ-001" …). The client and the
project title also print in the header of every page. Set each to what is
known, or to "" when nobody gave it; Preview / Print in AltoDocs prints the
same words, so nothing fills them for you.

`update_document_template` changes only what you give:

| Part | Fields |
| --- | --- |
| `logos` | `company` (cover pages and page header) and `document` (cover pages): `{"uploadId": "…"}` from `request_picture_upload` (PNG, JPEG) or `request_file_upload` (PDF), or `{"data": "<base64>", "mediaType": "image/png"}`; at most 5 MB; null removes one |
| `cover1` (title page) | show, projectTitle, subtitle, client, date, documentType, showDocumentLogo, showCompanyLogo, showCompanyInfo, showProjectTable, documentLogoWidthMm (10–200) |
| `cover2` (project information page) | show, the same four switches, companyName, address1, address2, phone, website, and the project table: projektNr, dokumentNr, version, udgivelsesdato, beskrivelse, udarbejdet, kontrolleret, godkendt |
| `page3` | show: a blank page after the cover pages |
| `header` (every content page) | enabled, showLogo, showClientName, showProjectName, showDocumentType, showSubtitle, showPageNumbers, and an override text for client, project name, document type and subtitle (empty takes the title page's) |
| `toc` | enabled, maxHeadingLevel (1–4) |
| `style` | accentColor ("#c0392b"), applyAccentToHeadings, language ("da" or "en": the language the report prints in, which sets the title page's labels and the words of captions and references, "Figure 1", "Section 3", "Annex A"), pageSize ("a4" or "letter"), sideMarginMm (10–40, null for the standard column) |

- `fromDocumentId`: take the look of another report: its logos, company
  details, what each page and the header show, the table of contents and the
  style; never its title, client, date, numbers or names. Use it when the user
  says "make it look like that one". Fields given beside it apply after.
- `fromGlobalDefaults: true` starts again from the user's defaults; fields
  given beside it apply after.
- Fill the title page from facts you have (the user, Project 271). Never
  invent a client, a document number or a name in "checked" or "approved".

## The user's global document defaults

Settings ▸ Document defaults: what every NEW report's template starts from.
`read_document_defaults` reads them (`set: false`: none saved yet).
`update_document_defaults` takes the same parts as the template (no
`fromGlobalDefaults`), or `fromDocumentId` to copy them from a report that
already looks right. A default logo is a PNG or JPEG up to 600 kB. Use it when
the user wants their company, logos or colour set once for all documents.
Reports that already have a template keep it: give each of those
`update_document_template` with `fromGlobalDefaults` or `fromDocumentId`.

## Annexes and front matter

`update_document_attachments` chooses the PDFs a report prints with it:

```json
{"add": [{"fileId": "<PDF of the project>", "placement": "back", "name": "Soil investigation report"}]}
```

- `placement` "back" (default): an annex after the report, labelled Bilag A,
  B … in order; "front": before the report, unlabelled. `name` is what the
  annex list prints (default the file's title).
- `remove` takes attachment ids (the project file stays), `placement` moves
  one between front and back, `order` gives every attachment id once in the
  new order.
- Only PDFs of the report's own project. A PDF the user gave you goes into the
  project first: `request_file_upload`, one HTTP PUT, `add_project_file`.
- `read_document` lists the attachments with their ids and labels. In text,
  name an annex as `[[ref:annex:<attachment id>|typeAndNumber]]`, which
  prints "Bilag A" and follows the list when it is reordered; never type the
  letter.
- A drawing sheet or a load case attached from its block is changed on that
  block, not here.

## Print to PDF

`export_document_pdf` with `documentId`, a new `pdfDocumentId` (a UUID you
choose; the same one on a retry), and optionally `folder` (default
"Eksporter") and `fileName` (without ".pdf"; default the report's title).

- The PDF is saved as a file of the report's project; give the user the
  returned link.
- It prints the template, worksheet answers as the app shows them, the
  calculation blocks' pictures, Project 271's tables as they are now, and the
  attached PDFs with their labels.
- What only the app can draw is left out and listed in `skipped`: pictures,
  Python cells and sheets on worksheets, CAD figures, material and Load file
  tables, attachments that are a drawing's sheet or a load case, and an
  attachment that would make the PDF too large. When `skipped` is not empty,
  say what is missing and that Preview / Print in AltoDocs prints it whole.
- Read the report back and fix empty figures, broken references and failing
  checks before printing a version meant for others.
- The answer's `placeholders` lists the template fields that still print
  placeholder words in this PDF. Set or empty them, then print again.
- Print again into the same file with `replacePdfId` (the `documentId` of a
  PDF this tool printed from this report; leave `pdfDocumentId`, `folder` and
  `fileName` out): the file keeps its name, folder and link, and answers
  `printedAgain: true`. Any other file is refused. A new `pdfDocumentId`
  saves a second file, named "… (2)" when the name is taken.
- Printing is not issuing: never state that a report is checked, approved or
  compliant.

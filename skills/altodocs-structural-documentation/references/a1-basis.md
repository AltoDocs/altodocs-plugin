# A1 Konstruktionsgrundlag, heading by heading

A1 states every prerequisite the design rests on, once, so that A2 can cite it
and a checker can test it. It holds no calculation. A1.1 is the whole
building's, written by the building's structural designer; A1.2.x is section
x's and holds only what A1.1 does not already cover. In plain words for a user:
"the design basis: what we build, what it rests on, which rules, materials and
loads apply".

Most of A1.1 is live tables. Your work is the few sentences around them, the
figures, and getting the facts into Project 271 so the tables print them.

## How to read this page

For each heading, in the order `create_sbi_document` (`template: "a1"`) makes
them:

- **Tables**: the live tables under it, with the Project 271 section that
  fills each (`read_project_facts` with that `section`). A table that "prints
  nothing yet" is filled there, never in the document.
- **Write**: what only text can add. Only what the tables do not hold.
- **Never**: what does not belong there.
- **Ikke relevant**: when the heading keeps only `Ikke relevant.` and one
  clause why.

Headings are created without numbers (the app numbers them); the numbers here
are for orientation. An English project gets the same headings in English.
The answer's `sectionsToWrite` gives SBi 271's own note per heading; this page
is the same guidance when that answer is gone.

## Front matter

- **Document information** (`dokument`): project, document title and number,
  issuer, revision, dates. Filled from sections "general",
  "dokumentationsprofil", "doknumre". Each `missing` name of the create answer
  (such as `BYGHERRE`, `ADRESSE`, `INIT_UDARB`) prints `AFVENTER` here until
  Project 271 holds it.
- **Sign-off** (`signering`): author, checker, approver from "aktoerer". The
  same person cannot be author and checker. The checker printed is the party
  with the role Certificeret tredjepartskontrollant, or, without one, the
  Certificeret statiker; the author's initials are the Bygværksprojekterende's.
  So with one engineer in every role, one name prints in every place: ask who
  checks (from KK2 a part is checked by someone who did not design it; at KK1
  the author's own control is enough) and record that person as a party.
  Never fill a signature or a date of approval yourself.

## 1 Bygværk

**1.1 Bygværkets art og anvendelse.** What is built and what it is used for.
Tables: the site map (follows Project 271's address by itself), `bygninger`
("bygvaerker", "buildings"). Write: new build, extension, alteration or
renovation if the table does not say it; the use now and in the long term.
Figure: an empty figure "plan and section showing the extent" is placed; fill
it with `fill_document_figure` from a BIM model view or a page of the user's
drawing. Every empty figure of A1.1 is filled the same way, or left for the
user to drop the file on.

**1.2 Konstruktioners art og opbygning.** The load-bearing system as a whole,
then each part from foundation to roof. Tables: `hovedsystem`,
`bygningsdele` ("buildings"). Write: only how the parts work together, if the
tables leave it unclear. Figure: form, build-up, materials and foundations.
Never: sizes found by calculation.

**1.3 Konstruktionsafsnit.** The construction sections, who designs each, and
where they meet. Tables: `afsnit` and `afsnitsdele` ("afsnitliste"),
`graenseflader` ("graenseflader"). Write: why the division is made where it
is. Figure: the 3D view coloured by section with the interfaces numbered (see
the documents reference, "Figures and evidence"). The section numbers set here
are reused by every `.2.x` document; never renumber a section once documents
exist.

**1.4 Udførelse.** Execution and erection principles that matter for
understanding and calculating the structure; essential tolerances. Table:
`udfoerelse` ("udfoerelse").

**1.5 Beskrivelser, modeller og tegninger.** How the structure is represented
in specifications, drawings and models. Tables: `repraesentation`
("repraesentation"), `arbejdsbeskrivelser` ("works"), `tegninger`
("tegningsliste"). The drawing register and model description go in as annexes.

## 2 Grundlag

**2.1 Normer og standarder.** Standards with edition and cut-off date; units,
level system, grid or coordinate system. Tables: `normer` (worked out from the
chapter's facts), `enheder` ("grundlag"). Write: for an alteration, the basis
the existing structure was designed to. Cite every standard with edition and
year.

**2.2 Konsekvensklasser og konstruktionsklasser.** Tables: `klasser`
(worked out from each building's class inputs, with their reasons and the
control levels that follow), `bygningsklasser`. When classes differ, the
interaction between parts in different classes is the Project 271 field
`grundlag.klasse_samvirken`, and the table prints it. Write: the lead
sentences. Never: derive, argue or change a class; quote what
`read_project_facts` `values` gives.

**2.3 Sikkerhed.** Reliability class, execution class, geotechnical category,
exposure; special safety requirements and testing (fields of "grundlag",
printed in the table). Tables: `sikkerhed`, `miljoe`. Where there is no
special requirement, record "none" in Project 271 rather than leaving it open.

**2.4 IKT-værktøjer.** Every program used for drawing, modelling, calculation
and data: maker, name, version, use, assumptions, methods. Table: `ikt`
("grundlag"). Ask the user what they use; the AltoDocs calculation blocks the
A2 documents use are one of them. Never invent a version.

**2.5 Referencer.** Guidance, handbooks and databases relied on; the source
register of the client's and other disciplines' documents. Tables:
`referencer` ("grundlag"), `kilderegister` ("kilder").

## 3 Forundersøgelser

**3.1 Grunden og lokale forhold.** Levels, position on the site, services in
the ground, neighbouring conditions. Table: `grundforhold`
("forundersoegelser"). Figure: site plan.

**3.2 Geotekniske forhold.** Geotechnical category and report, soil layers,
groundwater and uplift, founding principle. Tables: `geoteknik`, `grund`,
`vand`, `fundering` ("forundersoegelser"). Attach the geotechnical report as
an annex (`update_document_attachments`). Never: a soil value the report does
not state.

**3.3 Klima- og miljøtekniske forhold.** Contamination or aggressive ground
that affects foundations or durability. Table: `omgivelser`. Ikke relevant:
when the reports state nothing of the kind.

**3.4 Eksisterende konstruktioner.** For alterations: condition, the original
documentation, whether the changes are significant, whether it is documented
again. Table: `eksisterende`. Ikke relevant: a new build on a free site.

**3.5 Tilstødende eksisterende bygværker.** The effect of neighbours on the
building and of the building on them, temporary and permanent. Table:
`tilstoedende`. Ikke relevant: no neighbour close enough to matter (the user
says so).

**3.6 Tilstødende påtænkte bygværker.** Planned neighbours from adopted plans.
Table: `paataenkte`. Ikke relevant: none planned.

## 4 Konstruktioner

**4.1 Statisk virkemåde.** How the structure works: static systems tied to
grid lines, vertical and horizontal load paths to the foundations, how
stability is achieved, each section's behaviour, restraint deformations,
force transfer between sections, the software model and its verification.
Tables: `principper`, `virkemaade` ("konstruktioner"), `afsnitsvirkemaade`
("afsnitliste"). Write: the load path in words with grid lines, one sentence
per direction, if the tables do not carry it. Figure: sketches of the static
systems for vertical and horizontal loads (a BIM model view). Never: a
calculation; that is A2.1.

**4.2 Anvendelseskrav.** Deflection, vibration and crack limits, each with
the combination it is checked in. Table: `krav`. These limits are what A2.2
part 7 checks against: the deflection limit of a beam block must equal the
one stated here.

**4.3 Funktionskrav.** Requirements beyond the standards (tightness, crack
widths, minimum sizes). Table: `funktionskrav`. Ikke relevant: none beyond
the standards.

**4.4 Robusthed.** The robustness principle for the consequence class, the
method, and for high consequence class each failure scenario and the key
elements. Tables: `robusthed`, `svigtscenarier`. Calculations go to A2.1
chapter "Robusthed".

**4.5 Levetid.** Design working life; parts sensitive to durability. Table:
`levetid`.

**4.6 Brand.** Fire category and risk class, kind of fire action,
requirements per member, allowed collapse, the fire strategy. Tables:
`brandprincip`, `brand`. Refer to the fire strategy by its row in the source
register; never restate it.

**4.7 Udførelse.** Temporary states that differ from the final behaviour, and
safety during execution. Table: `midlertidige`.

**4.8 Drift og vedligehold.** Activities the working life assumes, with
interval. Table: `drift`.

## 5 Konstruktionsmaterialer

Opening table `materialeforhold` ("materialeforhold"): shrinkage, creep,
relaxation, assumptions, product data per material. Then one heading per
material, each with its material tables (section "materialer"):
**5.1 Grund og jord**, **5.2 Beton** (concrete, exposure, reinforcement,
precast, partial factors), **5.3 Stål** (grades, execution class, corrosion
protection), **5.4 Træ**, **5.5 Murværk**, **5.6 Andre
konstruktionsmaterialer**. Partial factors are worked out by the code from
the national annex; quote, never type them. Ikke relevant: a material the
structure does not use.

## 6 Laster

Every table here is a live view of the project's Load file; correct a load in
the Load file (`loads` toolbox), never here. The chapter opens with the
basis view (load types and their character).

- **6.1 Lastkombinationer**: ψ factors and combinations.
- **6.2 Lasttilfælde**: the load cases; write which are critical and why
  others are left out, if any are.
- **6.3 Permanente laster**: densities, self-weight, other permanent loads.
- **6.4 Nyttelaster**: imposed loads; where there is none. Figure: load plans
  (the floor or roof plan with load areas marked).
- **6.5 Naturlaster**, with sub-headings **Vindlast** and **Snelast**: wind
  and snow as the Load file works them out.
- **6.6 Geometriske imperfektioner**, **6.7 Ulykkeslaster**, **6.8 Seismisk
  last**, **6.9 Midlertidige laster**: Ikke relevant where the Load file holds
  none and the user confirms there is none, with the reason.
- **6.10 Andre laster**: settlement, temperature, fatigue, actions from other
  sections; then the special loads (`saerligelaster`, "saerlige") and the
  equipment with loads (`udstyr`).

**Special loads.** The `saerligelaster` table prints each special load as a
titled part of its own: type, what it acts on, source with page, status, open
questions, decisions, and the labels of the figures that document it. Those
figures are pictures of the source's pages carrying `specialLoadId`; place
them after the table. A question or a decision is a row of the load in
Project 271, never text here. Where one load is needed alone (the crane beam's
check in an A2.2, a note), insert a `projectTable` with view `saerligelaster`
and `only` its ID ("SL2"). Elsewhere, name a special load with a reference to
the heading of 6.10, never a typed number.

## Bilag

Table `bilag` ("bilag"): the reports Project 271 names where they are used,
and the other annexes (drawing register, load specifications and plans, model
register, software account, geotechnical report, fire strategy, reference
list: SBi 271, 2.2.9). List only annexes that exist. Attach the PDFs with
`update_document_attachments`; name each in text with a link to its file.

## A1.2.x, one construction section

`create_sbi_document` with `template: "a1"` and `section` (the number from
the section list). Headings: document information, then **Konstruktionsafsnit**
(the section's extent, parts and interfaces), **Grundlag** (standards, classes,
software, references special to it; classes from A1.1), **Forundersøgelser**,
**Konstruktioner** (behaviour, requirements, robustness, life, fire,
execution, maintenance), **Konstruktionsmaterialer**, **Laster** (loads special
to it, including actions from adjacent sections).

- Write only what A1.1 does not cover. A heading A1.1 fully covers says so in
  one sentence with a link to A1.1 (`[[doc:<file id>]]`).
- A section designed by the building's own designer often has its whole basis
  in A1.1: then each heading is that one sentence.
- Where a section-specific fact needs a table, insert the live one
  (`projectTable` for Project 271, `insert_load_view` for a load), never a
  typed copy.
- A supplier-designed section's A1.2 is the supplier's; it is not created
  here (it is listed as `elsewhere`).

## A1 is done when

- Every heading is there, in order, with text or `Ikke relevant.`.
- No table prints "nothing yet" that Project 271 could fill; each remaining
  `AFVENTER` is in your one message of questions, with who owes it.
- Every figure placeholder is filled or named as waiting for the user.
- The classes printed equal `read_project_facts` `values`.
- No calculation stands in A1.

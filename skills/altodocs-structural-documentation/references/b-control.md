# B1, B2 and B3: who does what, and how it is checked

The A documents describe the structure; the B documents describe the project.
In plain words for a user: B1 says who does what, B2 plans the checking before
it happens, B3 reports what the checking found and how it was put right.

The B documents are almost all live tables. They print Project 271, and the
control plans print what the structural class demands. Your work is to get the
facts into Project 271 and to write the few sentences the tables do not hold.
Facts here are decisions of the engineer and the client (who checks, how
deviations are handled): many Project 271 fields offer choices that follow SBi
271 (`read_project_facts` with the section gives them as `options`). Offer the
ones that fit, and record what the user confirms; nothing is filled by itself.

## What the structural class decides

The governing structural class (the highest KK of the buildings and sections,
from `read_project_facts` `values`) sets the control. Quote it; never derive
it. The tables `kontroltyper`, `kontrolniveauer`, `bygvaerkskontrol`,
`kontrolplan` and `udfoerelseskontrol` work out the rows below by themselves.

| | KK1 | KK2 | KK3 | KK4 |
| --- | --- | --- | --- | --- |
| Control of the design | The author's own control only | Own control, and an independent control of A1 and B2; the rest checked by someone who did not design that part | Own control and independent control of everything | As KK3, plus third-party control |
| Control level (SBi 271, table 18) | Not graded | A1 maximum; A2, A3, A4, B1, B2 extended; A5, B3 minimum | A1, A2.1, A3.1, B1 maximum; the rest extended | All maximum, A5 extended |
| Least share of an extended control | | 10 % | 25 % | 50 % |
| Special control of execution | Not required | Independent | Independent | Independent and third party |
| Certified structural engineer, start and end declarations | No | Yes | Yes | Yes, and the third party's own |
| B documents owed | B1 only | B1, B2, B3 | B1, B2, B3 | B1, B2, B3, and the third party's B2.1.3, B3.1.3, B2.2.3, B3.2.3 |

The control levels are the Danish terms *minimumskontrol*, *udvidet kontrol*
and *maksimumskontrol*; independent control is *uafhængig kontrol*, own
control *egenkontrol*, third-party control *tredjepartskontrol*.

## B1 Statisk projektredegørelse

`create_sbi_document` with `template: "b1"`. Owed in every phase. Holds no
technical assumption: refer to A1.1 for those.

- **Document information, sign-off.**
- **1 Bygværk.** *1.1 Bygværkets art*: one or two sentences on what is built,
  referring to A1.1; tables `bygninger`, `klasser`. *1.2 Bygværkets
  opbygning*: the division into construction sections, referring to A1.1's
  heading on them; table `afsnit`. *1.3 Byggeprojektets forløb*: the stages
  and phases; table `forloeb` (section "forloeb").
- **2 Organisation.** *2.1 Organisationsstruktur*: table `aktoerer`
  ("aktoerer"): roles, firms, names, certificates, services. *2.2 Fordeling af
  projektering*: who designs each section; table `fordeling` ("afsnitliste").
  *2.3 Fordeling af udførelse*: who executes which work; table `arbejder`
  ("works").
- **3 Projektering.** *3.1 Opbygning af dokumentation*: table
  `dokumentationsform` ("projektering"). *3.2 Dokumentation af
  konstruktionsafsnit*: which documents each section delivers, and who;
  table `afsnitsdokumenter`. *3.3 Koordinering af projektering*: tables
  `projektkoordinering` ("projektering") and `graenseflader`.
- **4 Udførelse.** *4.1 Dokumentation af udførelse*: tables
  `udfoerelsesdokumentation` and `arbejdsdokumenter`. *4.2 Koordinering af
  udførelse*: table `udfoerelseskoordinering`.
- **5 Konstruktionsændringer.** Changes after A1–A3 were finished; table
  `aendringer` ("aendringer"); refer to A4. Until a change is recorded the
  table prints nothing: leave it, and type nothing in its place.
- **6 Fortegnelse over dokumentationen.** The document register; table
  `dokumenter` (the documents this phase owes, with numbers from "doknumre").
  Approval dates, status and revision come from each document's status in the
  app; never type them.
- **Bilag**: overview drawings, organisation with contacts, document register.

**B1.2.x** (one per section, from the detailed design): *Konstruktionsafsnittet*,
*Organisation for konstruktionsafsnittet* (who designs and executes it; where
another organisation designs a small part, the interfaces), *Projektering af
konstruktionsafsnittet*, *Ændringer af konstruktionsafsnittet*, *Fortegnelse
over dokumentationen* (table `dokumenter`). These sections hold no live table
except the last, so `replace_document_section` can write them.

## B2.1 Statisk kontrolplan, projektering

`create_sbi_document` with `template: "b2"` (B2.1.1). Owed from KK2, from the
permit phase on. Plans the control of the design documents before it happens.
Never holds a control result.

- **1 Generelt.** *1.1 Beskrivelse af kontrolarbejdet*: tables `klasser`,
  `kontrolfokus` (section "kontroldokumentation": the focus of the control and
  the requirements of the checkers of the design). Write: the purpose and
  extent of the control beyond the tables. *1.2 Kontroltyper*: table
  `kontroltyper`, worked out from the class. *1.3 Kontrolniveauer*: table
  `kontrolniveauer` (prints nothing in KK1). *1.4 Kontrollanten*: who checks,
  their independence and qualifications; table `kontrollanter` ("aktoerer").
  *1.5 Opfølgning*: table `kontrolfrister` (the follow-up, and each control
  form's deadline from section "control_forms").
- **2 Krav til kontrol.** *2.1 Kontrol bygværk*: table `bygvaerkskontrol`,
  every building document with its control type and level, worked out.
  *2.2 Kontrol konstruktionsafsnit*: table `kontrolplan`, one row per section
  from the section list and its class.
- **3 Dokumentation.** *3.1 Krav til dokumentation*: table `kontrolkrav`.
  *3.2 Dokumentation af proceskontrol*: table `proceskontrol`. *3.3
  Dokumentation af afvigelser og opfølgning*: table `afvigelseshaandtering`.
  All three from "kontroldokumentation", the design's own fields.
- **4 Fortegnelse.** Table `kontrolformularer` ("control_forms"): the control
  forms with subject, type and phase.

**B2.1.2.x** (per section, KK2 and up, detailed design): *Generelt*, *Krav til
kontrol*, *Dokumentation*, *Fortegnelse*, written for that section; no live
table but the document information.

A table that prints nothing here usually means Project 271 has no class yet
(the governing KK) or no section list: fix that first.

## B2.2 Statisk kontrolplan, udførelse

`create_sbi_document` with `template: "b2-2"` (B2.2.1). Owed with B2.1.1. The
building's plan for checking the work on site and in the factory. Each
contractor writes the plans for its own works (B2.2.2.x); those are listed as
`elsewhere`, never created here.

- **1 Generelt.** *1.1*: table `kontrolfokus` (execution's own checker
  requirements). *1.2 Kontroltyper*: table `udfoerelseskontrol` (general
  control by the contractor; special control independent or third party by
  class; the least share sampled). *1.3 Kontrolniveau*: one sentence quoting
  the class, no table. *1.4 Kontrollanten*: `kontrollanter`. *1.5 Opfølgning*:
  `afvigelseshaandtering` (execution's own field).
- **2 Almene kontroller.** *2.1 Generelt*: what the general control covers.
  *2.2 Udførelsesklasser*: table `arbejder`, each work with its execution
  class, referring to A1.1. *2.3 Kontrolafsnit*: table `kontrolafsnit`
  ("kontrolafsnit").
- **3 Særlige kontroller.** *3.1 Generelt*: when special control is required.
  *3.2 Kontrolpunkter*: table `kontrolpunkter` ("kontrolpunkter"), each point
  with subject, member, basis, method, extent, acceptance criterion, time,
  documentation, checker and follow-up (SBi 271, table 13). A control point
  comes from the design: a joint, a bearing, a tolerance the calculations
  depend on. Propose them from A2 and A3 (by member ID); the user confirms.
- **4 Dokumentation af kontrol.** *4.1* table `kontrolkrav`; *4.2* and *4.3*:
  how general and special controls are documented; *4.4* table
  `afvigelseshaandtering`; *4.5*: who checks the control documentation.
- **5 Fortegnelse.** The annexes of the plan.

## B3.1 Statisk kontrolrapport, projektering

`create_sbi_document` with `template: "b3"` (B3.1.1). The record of the
control actually done. The checker owns its content.

- **1 Generelt.** *1.1 Kontrolplan*: one sentence linking B2.1.1; table
  `klasser`. *1.2 Organisation*: tables `kontrollanter`, `kontrolbemanding`.
  *1.3 Kontroltyper og -niveauer*: tables `kontroltyper`, `kontrolniveauer`.
  *1.4 Kontrolomfang*: table `bygvaerkskontrol`. *1.5 Redegørelse for brug af
  assisterende kontrollanter*: only as the user states it. *1.6 Væsentlige
  afvigelser*: written by the checker. Leave it.
- **2 Dokumentation af kontrol.** Tables `dokumentkontrol` and
  `kontrolregistrering` print the control recorded on each document in the
  app (its status and control); `kontrolformularer`. No tool records a
  control: the checker does it in AltoDocs.
- **3 Opfølgning på afvigelser.** Table `afvigelser` ("afvigelser"): each
  deviation, whether it is significant, open or closed, and its follow-up.
  Record a deviation only as the checker's document states it. Write only the
  significance of the significant ones, as the checker states it.
- **4 Fortegnelse.** The control documents.

## B3.2 Statisk kontrolrapport, udførelse

`create_sbi_document` with `template: "b3-2"` (B3.2.1), owed from the
execution phase in KK2 and up. *1.1 Kontrolplan* (link B2.2.1), *1.2
Organisering* (`kontrollanter`), *1.3* assistant checkers, *1.4 Væsentlige
afvigelser* (the checker's), *2 Dokumentation af almen kontrol* (the list of
the contractors' records), *3 Dokumentation af særlig kontrol* (table
`kontrolresultater`: the result written on each control point in Project 271),
*4 Opfølgning på afvigelser* (`afvigelser`), *5 Fortegnelser*.

A control result is a fact with a source: a record, a protocol, a report from
site. Record it on its control point (`update_project_facts`, `rows` on list
`kontrolpunkter`: time done, conforming, result, deviation) only from such a
document, registered in the source register.

## What you never do in a B document

- Fill a signature, an approval, a declaration, or a checker's conclusion.
- State that a control found nothing, or close a deviation, on your own.
- Write a control level or type the table works out. If it looks wrong, the
  class or the section list in Project 271 is wrong: ask.
- Create a contractor's or supplier's plan or report, or a third party's
  document. They are listed, and delivered by their owners.
- Create the start or end declaration (`START`, `SLUT`): the certified
  structural engineer writes and signs them. You may list what they rest on:
  the classes, the documents and their state, the control done.

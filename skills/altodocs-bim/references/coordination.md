# Several models of one project

## A large reference: a scan, a whole plant, a neighbour

Every save draws all views of the model again (each plan, section and sheet,
and the 3D view), with every element of what it links in them. A reference
of thousands of elements makes each save slow, however small the change.

- Link only what the model needs. From a scan or a large model, first make a
  copy cropped to the part the structure stands in (a model of its own, with
  the elements around the work and nothing else) and link that copy. A
  reference of a few hundred elements costs nothing; several thousand make a
  save take a minute.
- A save that took long says so in `slow`, with the seconds and what was
  drawn. Act on it before the model grows: crop the reference, or keep fewer
  views.
- A save that takes longer than a call can wait answers `saving: true`. The
  change is not lost and must not be sent again. Call `read_bim_model`: it
  waits for the save, answers with the new version, and carries the change's
  own answer (each item's result) in `earlierSave`, or why it was not saved.
- If your app itself reports that a call timed out, the change may still have
  been saved. Read the model's version before repeating anything: a version
  that rose holds the change.
- One model is worked on at a time: while a save runs, other calls on BIM
  models wait for it. Send calls one after the other, not side by side.

## All models of a project together

When the user wants the models seen together (the architect's, the structure,
a supplier's, the existing buildings), make a **combined model**: a model
that only links the others, `link_bim_models` with an item `{file, name}`
each, up to twelve. It holds no elements of its own, so each model stays its owner's and
the combined one always shows their latest versions. An IFC file of the
project is linked the same way. In AltoDocs the person sees each linked model
in its own colours, can hide or fade any of them, looks through their
elements by kind, type and level (**Elements**), and sees where two of them
clash (**Clashes**). A new model there also becomes the combined one in one
click ("Show every model of the project here").

## Where two models clash

`find_bim_clashes` compares a model with every BIM model it links (the
structure with the architect's), or, in a combined model, the linked models
with each other; `with` names one other model. Two elements clash when they
share more than 10 mm in every direction; elements that only touch do not. The
answer counts the clashes by the kinds they are between and lists the deepest
with each element's model, id, type and level, and where it is.

- Run it after building or moving members, before you report that the
  structure fits.
- Sort what you find before telling the user. A **mistake of yours** (a beam
  through a window, a column in a doorway) is fixed with the BIM tools and
  searched again. **The same thing in both models** (the architect drew the
  concrete wall the structure also holds) is no mistake: say so, by kind and
  number, and ask whether it stands. Anything else is the user's to decide:
  name it by what the two elements are and where.
- `accept_bim_clashes` records that a clash stands, with the user's reason.
  Only on the user's word for those clashes, never to make a list shorter. An
  accepted clash is counted, not listed, here and in the app.
- A linked IFC file is not compared by this tool (the answer names it in
  `notCompared`): make a BIM model from it first, or point the user to
  **Clashes** in the model's window, which compares IFC files too.
- **Inside one model** (new steel against the existing structure it stands
  in, beams against a stair): make a view filter for each part and give the
  two names in `within`. By phase, `set_bim_view_filters` with the item
  `{name: "New", categories: ["beams", "structural columns"], rules: [{field: "Phase Created", op: "equals", value: "New Construction"}]}`
  and the same with `"Existing"`; by kind: a filter per list of categories.
  Members that are joined share volume and are listed too (a beam framing
  into a column): tell those from real clashes by where they are, and say
  which are which.

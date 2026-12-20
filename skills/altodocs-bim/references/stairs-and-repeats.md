# Stairs, railings and repeated members

- `add_bim_stairs {start, end, top_level, width, type}` builds a stair to the
  next level; its stair type says what it is made of. Concrete:
  `set_bim_types {category: "stair", name, details: {waist: 150}}`, a slab
  under its steps. An open steel stair: `set_bim_types {category: "stair",
  name, material: "Metal", details: {construction: "stringers",
  tread_thickness, riser_thickness: 0, stringer_width, stringer_depth}}`,
  e.g. 12 by 250 flat-bar stringers down its sides. `landings` gives turned
  stairs; `details` takes `spiral`, `path`, `sketch` and `multistorey` for
  curved and many-storey ones.
- A guardrail on a landing is `add_bim_railings {path: [[x, y], …], level,
  base_offset}`: it runs along the points, at that height in mm over the
  level. A railing on a stair is `add_bim_railings {host}`. Its type sets the
  rail's height and the balusters' spacing (`set_bim_types {category:
  "railing", name, height, details: {spacing}}`).
- `copy_bim_elements {ids, by: [dx, dy, dz]}` copies elements, `dz` mm higher;
  its answer names the new ids. An item given `as: "b"` is referred to by a
  later item of the same change as `"@b.id"` (or `"@b.ids.0"`, a beam's or a
  wall's first). There is no array: members that repeat along or up a
  building are a copy each, or an item each with their own `level` and
  `offset`. `modify_bim_elements` takes a level by its name
  (`fields: {level: "Level 3"}`).

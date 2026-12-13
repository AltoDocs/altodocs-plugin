# A complete sheet, step by step

An invented example: a simply supported steel beam checked for bending and
deflection. The values are illustrative. In real work every input comes from
the user or a cited source.

The user asks: "Make a MathCanvas in project Demo checking a 6 m simply
supported steel beam: permanent 4.5 kN/m, imposed 3 kN/m, W_pl 484 cm³,
I_y 5790 cm⁴, S355, γ_G 1.35, γ_Q 1.5, γ_M0 1.0, deflection limit L/300."

## 1. Find the project

`list_projects` gives the project's ID. Use the one the user named; say which.

## 2. Create the file with the whole first draft

One `create_mathcanvas` call holds every region, already laid out: title,
basis, inputs with notes, calculation, checks, conclusion. Formula column at
left 0, notes at left 340, 80 px per row (100 for a fraction).

```json
{"requestId": "<new uuid>", "documentId": "<new uuid>", "projectId": "<project ID>",
 "title": "Beam B1 bending and deflection",
 "regions": [
   {"type":"text","content":"Beam B1: bending and deflection","position":{"left":0,"top":0},"textStyle":{"fontSize":18,"fontWeight":"bold"}},
   {"type":"text","content":"Simply supported steel beam under uniform load. Basis: EN 1990 (6.10), EN 1993-1-1 (6.2.5). Inputs as given by the user.","position":{"left":0,"top":50},"width":640},
   {"type":"text","content":"Inputs","position":{"left":0,"top":120},"textStyle":{"fontWeight":"bold"}},
   {"type":"math","content":"L := 6 m","position":{"left":0,"top":160}},
   {"type":"text","content":"span","position":{"left":340,"top":160},"width":300},
   {"type":"math","content":"g_k := 4.5 kN/m","position":{"left":0,"top":240}},
   {"type":"text","content":"permanent line load, characteristic","position":{"left":340,"top":240},"width":300},
   {"type":"math","content":"q_k := 3 kN/m","position":{"left":0,"top":320}},
   {"type":"text","content":"imposed line load, characteristic","position":{"left":340,"top":320},"width":300},
   {"type":"math","content":"gamma_G := 1.35","position":{"left":0,"top":400}},
   {"type":"text","content":"partial factor, permanent","position":{"left":340,"top":400},"width":300},
   {"type":"math","content":"gamma_Q := 1.5","position":{"left":0,"top":480}},
   {"type":"text","content":"partial factor, imposed","position":{"left":340,"top":480},"width":300},
   {"type":"math","content":"W_pl := 484 cm^3","position":{"left":0,"top":560}},
   {"type":"text","content":"plastic section modulus","position":{"left":340,"top":560},"width":300},
   {"type":"math","content":"I_y := 5790 cm^4","position":{"left":0,"top":640}},
   {"type":"text","content":"second moment of area","position":{"left":340,"top":640},"width":300},
   {"type":"math","content":"f_y := 355 MPa","position":{"left":0,"top":720}},
   {"type":"text","content":"yield strength","position":{"left":340,"top":720},"width":300},
   {"type":"math","content":"gamma_M0 := 1.0","position":{"left":0,"top":800}},
   {"type":"text","content":"partial factor, resistance","position":{"left":340,"top":800},"width":300},
   {"type":"math","content":"E := 210 GPa","position":{"left":0,"top":880}},
   {"type":"text","content":"modulus of elasticity","position":{"left":340,"top":880},"width":300},
   {"type":"text","content":"Bending, ultimate limit state","position":{"left":0,"top":980},"textStyle":{"fontWeight":"bold"}},
   {"type":"math","content":"q_Ed := gamma_G*g_k + gamma_Q*q_k","position":{"left":0,"top":1020},"display":{"unit":"kN/m","decimals":2}},
   {"type":"text","content":"design line load","position":{"left":340,"top":1020},"width":300},
   {"type":"math","content":"M_Ed := q_Ed*L^2/8","position":{"left":0,"top":1100},"display":{"unit":"kN*m","decimals":1}},
   {"type":"text","content":"design moment","position":{"left":340,"top":1100},"width":300},
   {"type":"math","content":"M_Rd := W_pl*f_y/gamma_M0","position":{"left":0,"top":1200},"display":{"unit":"kN*m","decimals":1}},
   {"type":"text","content":"bending resistance","position":{"left":340,"top":1200},"width":300},
   {"type":"math","content":"U_M := M_Ed/M_Rd","position":{"left":0,"top":1300},"display":{"decimals":2}},
   {"type":"text","content":"utilisation, bending","position":{"left":340,"top":1300},"width":300},
   {"type":"math","content":"Check_M := if(U_M <= 1, \"OK\", \"NOT OK\")","position":{"left":0,"top":1400}},
   {"type":"text","content":"Deflection, serviceability","position":{"left":0,"top":1500},"textStyle":{"fontWeight":"bold"}},
   {"type":"math","content":"q_s := g_k + q_k","position":{"left":0,"top":1540},"display":{"unit":"kN/m","decimals":2}},
   {"type":"text","content":"characteristic line load","position":{"left":340,"top":1540},"width":300},
   {"type":"math","content":"w := 5*q_s*L^4/(384*E*I_y)","position":{"left":0,"top":1620},"display":{"unit":"mm","decimals":1}},
   {"type":"text","content":"mid-span deflection","position":{"left":340,"top":1620},"width":300},
   {"type":"math","content":"w_lim := L/300","position":{"left":0,"top":1720},"display":{"unit":"mm","decimals":1}},
   {"type":"text","content":"limit, span/300","position":{"left":340,"top":1720},"width":300},
   {"type":"math","content":"U_w := w/w_lim","position":{"left":0,"top":1820},"display":{"decimals":2}},
   {"type":"text","content":"utilisation, deflection","position":{"left":340,"top":1820},"width":300},
   {"type":"math","content":"Check_w := if(U_w <= 1, \"OK\", \"NOT OK\")","position":{"left":0,"top":1920}},
   {"type":"text","content":"Conclusion: the beam holds in bending and deflection when both checks read OK.","position":{"left":0,"top":2020},"width":640}
 ]}
```

The answer: `saved: true`, `version: 1` and the file's `url`.

## 3. Evaluate the saved sheet

`evaluate_worksheet` with the `documentId`. Every result must be `done`:

| Name | Result |
| --- | --- |
| q_Ed | 10.575 kN/m |
| M_Ed | 47.588 kN·m (the sheet shows 47.6) |
| M_Rd | 171.82 kN·m |
| U_M | 0.277, Check_M "OK" |
| w | 10.409 mm |
| w_lim | 20 mm |
| U_w | 0.520, Check_w "OK" |

If one is `error`, read its `error` and `hint`, fix the region with
`update_region` (see the error table in [grammar](grammar.md)) and evaluate
again.

## 4. Answer the user

"The beam holds: bending utilisation 0.28 and deflection 10.4 mm against
20 mm (utilisation 0.52). Inputs as you gave them. [Beam B1 bending and
deflection](url)." No region IDs, no file IDs, no LaTeX.

## 5. A follow-up: "Change the span to 7 m"

1. `read_worksheet` with `include: ["regions"]`: find the region whose content
   defines L, and the current `version`.
2. `update_region` with that `regionId`, `expectedVersion` and
   `patch: {"content": "L := 7 m"}`. Its `evaluation.errors` is empty.
3. `evaluate_worksheet`: M_Ed 64.772 kN·m, U_M 0.377; w 19.284 mm against
   w_lim 23.333 mm, U_w 0.826; both checks "OK".
4. Answer with the before and after, and the same link.

Nothing else changes: the formulas follow the new span, and the limit L/300
follows it too. Never retype a result; never add a second L.

## Variations

- **Built step by step instead:** `create_mathcanvas` with only the title,
  then `add_variable` for each input (`name`, `value`, `unit`), then
  `define_variable` for each step with its `display`, `add_text` for each note
  with a `position` beside its formula. More calls, same result. Finish with
  `tidy_layout` when there are no pictures or Python cells.
- **A sheet in imperial units:** create with `unitSystem: "imperial"` and
  inputs such as `P := 10 kip`, `L := 12 foot`; `M := P*L/4` shows 30 kip·ft.
- **The same calculation in a report:** put the same `regions` in a block
  `{"kind": "worksheet", "regions": [...]}` of `create_document` or
  `append_document_blocks`, then `evaluate_worksheet` with the report's
  `documentId` and the block's ID as `canvasId`.

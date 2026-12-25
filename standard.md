# HawkWorks Avionics Plate Standard — recovered specification

- **Document status:** DRAFT for review — recovered from the Fusion 360 export, not yet verified against hardware or reviewed by the original team
- **Version:** `draft-1` (2026-12-25; supersedes `draft-0` placeholder)
- **Source of truth:** [`Viterbo Payload Standard.step`](https://github.com/viterbo-hawkworks/payload-standard/blob/main/source/fusion-export-2026-12-25/Viterbo%20Payload%20Standard.step) (corrected export, 2026-12-25 02:31), solid named `Avionics Plate`
- **Executable model:** `avionics_plate()` in the [CadQuery package](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad)
- **Introduced by:** third-year HW-6XX project (HW-610 / HW-620 / HW-630)

![Avionics Plate top view](docs/images/avionics_plate_top.png)

## 1. Scope

This document records the recovered geometry of the **Avionics Plate**. It is the companion to the [HawkWorks Payload Standard](https://github.com/viterbo-hawkworks/payload-standard/blob/main/standard.md), which covers the Bottom Plate and the shared assembly stack. All dimensions are in millimetres and were extracted from the corrected Fusion 360 STEP export. Items marked **[TBC]** are not established by the export.

## 2. Coordinate system

Same frame as the Bottom Plate: origin at the plate centre, +X right (toward the ±100 mm corner with the mounting hole at (+100, 0)), +Y up, +Z upward toward the Avionics Plate. The Avionics Plate occupies **z = 11.00 .. 14.00 mm** in the assembly (bottom face z = 11, top face z = 14).

## 3. Requirements

### 3.1 Outline and plate

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| **AVP-M-001** | Outline | 45°-rotated square ("diamond") with **R5 rounded tips**. Corner arc centres at **(±100, 0), (0, ±100)**; straight edges tangent at 45°; tips reach **±105 mm** on the X/Y axes. Overall bounding box **210 × 210 mm**. (Equivalent to offsetting the 100 mm-radius diamond outward by 5 mm with round joins.) | STEP solid `Avionics Plate`; bbox −105..105 in X and Y; `test_avionics_plate_matches_recovered_export` |
| **AVP-M-002** | Thickness | **3.00 mm**, occupying z = 11.00..14.00 in the assembly (bottom 11.00 mm above the Bottom Plate top face) | STEP; CadQuery model matches volume 64,086.68 mm³ (64,086.61 mm³ in Python model) |
| **AVP-M-003** | Material / finish | **[TBC]** — not specified in the export | — |

### 3.2 Cut-outs

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| **AVP-M-004** | Connector cut-out — ellipse | **Ellipse 35.0 (X) × 15.0 (Y) mm**, centred at **(0, +80)**, through. Present identically in the Bottom Plate (PAY-M-008), aligned in plan | STEP; bbox x −17.5..17.5, y 72.5..87.5; area 412.3 mm² |
| **AVP-M-005** | Connector cut-out — rounded slot | **50.0 (X) × 20.0 (Y) mm, corner radius 5.0 mm**, centred at **(0, −55)** (x −25..25, y −65..−45), through. Present identically in the Bottom Plate (PAY-M-009), aligned in plan | STEP; plane/cylinder faces; area 978.5 mm² |

### 3.3 Holes

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| **AVP-M-006** | Mounting holes | **4 × Ø3.0 mm through holes** at **(+100, 0), (0, +100), (−100, 0), (0, −100)** (at the corner arc centres). Attach with M3 screws through the sleeves into the four press-fit threaded standoffs (see Payload Standard PAY-S-002/003) | STEP; cylindrical faces r = 1.5 mm |
| **AVP-M-007** | Centre hole pattern A | **4 × Ø6.0 mm through holes** at **(+12.2, +15.7), (−12.2, +15.7), (+12.2, −15.7), (−12.2, −15.7)** — rectangular pattern 24.4 × 31.4 mm; same positions as the 4 × Ø6.0 holes in the Bottom Plate (PAY-M-007) | STEP; cylindrical faces r = 3.0 mm |
| **AVP-M-008** | Centre hole pattern B | **4 × Ø2.0 mm through holes** at **(+21.5, −26.0), (−21.5, −26.0), (+21.5, +32.0), (−21.5, +32.0)** — 43 mm (X) × 58 mm (Y) pattern, offset +3 mm in Y from the plate centre | STEP; cylindrical faces r = 1.0 mm |

### 3.4 Mounting in the assembly

![Assembly stack-up section](docs/images/assembly_elevation.png)

The Avionics Plate is the top of the 3-layer stack in the recovered model:

| Layer | z range (mm) | Thickness / height | Part |
|---|---:|---:|---|
| Bottom Plate | −3.00 .. 0.00 | 3.00 | 380 × 480 × 3 mm plate (Payload Standard) |
| Sleeve / spacer (×4) | 0.00 .. 11.00 | 11.00 | OD 10.0 / ID 5.5, at (±100,0),(0,±100) |
| **Avionics Plate** | **11.00 .. 14.00** | **3.00** | this standard |
| Press-fit standoff (×4, below plate) | flange −3.64 .. −3.00, body to +10.55 | 14 mm class | McMaster-Carr 93090A646, Ø5.4 body, hex flange 6.4 across flats |
| Implied M3 screw (×4, not in export) | top of Avionics Plate z = 14.00 into standoff | **[TBC]** length | Screw head not modelled; M3 screws through the Ø3 mounting holes into standoff threads are implied by geometry |

## 4. Versioning and change control

- `draft-0` (2026-12-25): placeholder skeleton, no content.
- `draft-1` (2026-12-25): recovered from corrected Fusion 360 export; all AVP-M-001..008 values above.
- Proposed: tag `v1.0` once reviewed against hardware/original team; later geometry changes require a new version with compatibility notes.

## 5. Open questions

1. What connectors pass through the ellipse at (0, +80) and the rounded slot at (0, −55)? Which face of the plate do they exit, and does the Bottom Plate cut-out duplicate them for pass-through?
2. What mounts in the 4 × Ø6.0 holes at (±12.2, ±15.7), and in the 4 × Ø2.0 holes at (±21.5, −26) / (±21.5, +32)?
3. Why is the plate a 45° diamond of this exact size (210 mm tip-to-tip, arc centres at 100 mm)?
4. Material, thickness tolerance, finish, and manufacturing method are all TBC.
5. Is there any electrical function on the plate (grounding, copper, shielding), or is it purely mechanical? The STEP export contains no material/electrical properties.
6. Does the Avionics Plate actually carry the Pixhawk 6X directly, or via the unfinished carrier PCB described in the `avionics-plate` repo? The exported plate has no Pixhawk-6X-specific mounting pattern beyond the 4 × Ø6 and 4 × Ø2 hole sets — confirm what those mount.
7. Confirm screw length for the four top M3 screws (through 3 mm Avionics Plate + into standoff thread) and whether washers are used.
8. Verify the physical plate against the model (outline, cut-outs, hole patterns).

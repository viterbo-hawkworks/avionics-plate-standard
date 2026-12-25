# Provenance

| Date | Source | What it covers | Reliability |
|---|---|---|---|
| 2026-12-25 | Jon Fortney (alumnus), in conversation while setting up the org | That a new avionics plate standard was introduced by the third-year HW-6XX project alongside a payload standard; that the unfinished KiCad board was meant to act as both Pixhawk 6X carrier and avionics plate | First-hand recollection that the standard existed |
| 2026-12-25 | **`Viterbo Payload Standard.step`** (corrected export 02:31), archived in [`payload-standard/source/fusion-export-2026-12-25/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25) | Solid `Avionics Plate`: rounded 45° diamond 210 × 210 × 3 mm at z = 11..14; mounting holes; ellipse and rounded-slot cut-outs; two centre hole patterns; surrounding sleeves and standoffs establishing the stack | **Primary source** — geometry measured directly from the STEP. Reproduced by `avionics_plate()` in the CadQuery package; volume 64,086.68 mm³ from the export vs 64,086.61 mm³ in Python. Not yet verified against physical hardware. |

## What was extracted and how

- Faces of solid `Avionics Plate` (31 faces: 10 planes, 20 cylinders, 1 BSpline surface wrapping the ellipse) were measured with OpenCASCADE.
- Outline: planar edges at 45° tangent to R5 arcs centred at (±100, 0), (0, ±100); bbox −105..105.
- Cut-outs: ellipse bbox x −17.5..17.5, y 72.5..87.5 (35 × 15 centred (0,80)); rounded slot planes x ±25, y −65/−45 with r=5 cylinders at (±20,−60),(±20,−50) (50 × 20 R5 centred (0,−55)).
- Holes: r=1.5 at (±100,0),(0,±100); r=3.0 at (±12.2,±15.7); r=1.0 at (±21.5,−26) and (±21.5,+32).
- Only the corrected 02:31 export was used; the earlier 02:16 export already had the Avionics Plate geometry but missed the connector cut-outs in the Bottom Plate.

## Not yet verified

- Physical measurement of an actual Avionics Plate.
- Material, finish, tolerances, and purpose of the hole patterns/cut-outs.
- Review by other original team members or Viterbo.

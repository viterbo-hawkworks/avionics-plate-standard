# Changelog

## [draft-1] — 2026-12-25

- Recovered full geometry of the `Avionics Plate` solid from the corrected Fusion 360 export (02:31).
- Wrote recovered requirements AVP-M-001..008 into `standard.md`:
  - rounded 45° diamond, 210 × 210 mm bounding box, R5 tips (arc centres at (±100,0),(0,100)...), 3 mm thick at z = 11..14
  - 4 × Ø3.0 mounting holes at cardinal points
  - ellipse cut-out 35 × 15 at (0,+80); rounded slot 50 × 20 R5 at (0,−55)
  - 4 × Ø6.0 holes at (±12.2, ±15.7)
  - 4 × Ø2.0 holes at (±21.5, −26) and (±21.5, +32)
- Documented mounting stack with 4 sleeves (OD10/ID5.5×11) and McMaster 93090A646 press-fit threaded standoffs.
- Added schematic images, provenance, recovery notes; linked CadQuery `avionics_plate()` model and exported STEP/STL.

## [draft-0] — 2026-12-25

- Repository created as a recovery stub.
- Added skeleton `standard.md`, recovery plan, provenance.
- No requirements recovered yet.

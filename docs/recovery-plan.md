# Recovery Notes — Avionics Plate Standard

**Status as of 2026-12-25:** geometry recovered from the corrected Fusion 360 export. Remaining work is design-intent review, material/manufacturing decisions, and physical verification.

## Recovered

- [x] Source archive: `Viterbo Payload Standard.step` / `.f3z` / `.zip` (corrected export 02:31) archived in [`payload-standard/source/fusion-export-2026-12-25/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25)
- [x] Avionics Plate solid identified in the STEP and all features measured
- [x] Mounting stack established (bottom plate, sleeves, standoffs, z = 11..14)
- [x] Requirements written to [`../standard.md`](../standard.md)
- [x] CadQuery model `avionics_plate()` and regression test in [`payload-standard/cad/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad)
- [x] Schematic drawings in [`images/`](images/)
- [x] STEP/STL exports in [`payload-standard/exports/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/exports)
- [x] Connected the recovered mechanical plate to the separate, still-unrecovered KiCad carrier PCB repo (`avionics-plate`)

## Still to do

- [ ] **Review with Jon / original team**: purpose of the two cut-outs, the 4 × Ø6 holes, the 4 × Ø2 holes, and the diamond outline.
- [ ] **Material, finish, tolerances, manufacturing process** — TBC, record as an ADR when chosen.
- [ ] **Physical check** against a real plate if one exists.
- [ ] **Clarify how the Pixhawk 6X and carrier fit**: does the carrier PCB replace this plate, stack on top of it, or was this plate designed around a planned Pixhawk 6X location? The export alone shows no carrier footprint.
- [ ] **Fasteners**: confirm M3 screw lengths/washers for the four top mounting screws.
- [ ] Ratify as `v1.0` when reviewed; tag the repo.

## What not to do

- Do not guess at the purpose of the hole patterns or cut-outs in `standard.md` — keep them as open questions until confirmed.
- Do not modify the archived originals; update the CadQuery model + docs + tests if a verified correction is needed.

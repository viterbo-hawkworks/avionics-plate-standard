# HawkWorks Avionics Plate Standard

**Status: RECOVERED from the Fusion 360 export (corrected 2026-12-25 02:31). Draft for review — not yet independently verified against physical hardware or by the original team.**

The third-year HW-6XX project (which produced **HW-610**, **HW-620**, and **HW-630**) introduced a new **avionics plate standard** alongside a new payload standard. The **Avionics Plate** geometry was recovered from Jon Fortney's Fusion 360 assembly *"Viterbo Payload Standard"* on 2026-12-25. The untouched originals are archived in [`payload-standard/source/fusion-export-2026-12-25/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25), and the executable model is the `avionics_plate()` function in the [shared CadQuery package](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad).

![Avionics Plate — top view](docs/images/avionics_plate_top.png)

## Summary of recovered geometry

- A **3 mm thick, 45°-rotated square ("diamond")** with **R5 rounded tips**, bounding box **210 × 210 mm** (tips at ±105 mm on the X/Y axes; corner arc centres at (±100, 0), (0, ±100)).
- Sits at **z = 11..14** above the Bottom Plate top face (11 mm gap set by four OD 10 / ID 5.5 × 11 mm sleeves on the cardinal positions), attached by M3 screws through four Ø3.0 mm holes into 4 × McMaster-Carr 93090A646 press-fit threaded standoffs.
- **Two connector cut-outs**:
  - Ellipse **35 × 15 mm** centred at **(0, +80)**
  - Rounded rectangle **50 × 20 mm, R5** centred at **(0, −55)**
- **Hole patterns**:
  - 4 × **Ø3.0 mm** mounting holes at (±100, 0), (0, ±100)
  - 4 × **Ø6.0 mm** at (±12.2, ±15.7)
  - 4 × **Ø2.0 mm** at (±21.5, −26) and (±21.5, +32) — a 43 × 58 mm pattern

Full requirement table in [`standard.md`](standard.md).

## What you will find here

| File | Contents |
|---|---|
| [`standard.md`](standard.md) | Recovered Avionics Plate requirements (outline, thickness, cut-outs, holes, stack) |
| [`docs/images/`](docs/images/) | Schematic top view, assembly top view, stack-up section |
| [`docs/provenance.md`](docs/provenance.md) | Sources and extraction/verification notes |
| [`docs/recovery-plan.md`](docs/recovery-plan.md) | What is recovered, what is still open, questions for the original team |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |

## Related repositories

- [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) — Bottom Plate / payload interface standard, archived Fusion export, **Python CAD (`cad/`)**, downloadable STEP/STL exports
- [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) — the **unfinished KiCad carrier PCB** (a separate PCB project; its KiCad files are still unrecovered — the mechanical Avionics Plate above is the part recovered in Fusion 360)
- [`hw-610`](https://github.com/viterbo-hawkworks/hw-610), [`hw-620`](https://github.com/viterbo-hawkworks/hw-620), [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) — the aircraft built to these standards
- [HawkWorks Handbook](https://github.com/viterbo-hawkworks/hawkworks-handbook) — program context

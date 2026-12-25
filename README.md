# HawkWorks Avionics Plate Standard

**Status: DRAFT — recovery stub. Not a usable specification.**

No requirements from the original standard have been recovered yet, so **nothing in this repository is complete, verified, or safe to design to**. Do not cut, print, drill, or wire an avionics plate based on this repo.

## What this standard is

The third-year HW-6XX project (which produced **HW-610**, **HW-620**, and **HW-630**) introduced a new **avionics plate standard** alongside a new payload standard. It defines the avionics plate interface for the aircraft — most likely the plate that the flight controller and other avionics mount to, and how that plate locates and attaches to the airframe. The exact scope is **TBC**.

## Current state

- [x] Repository created as a place for the standard (2026-12-25)
- [ ] Original standard text, drawing, or slides recovered
- [ ] Requirements reconstructed from the aircraft and avionics hardware
- [ ] Relationship to the KiCad carrier PCB clarified
- [ ] Reviewed against built examples (HW-610/620/630)
- [ ] Ratified and tagged `v1.0`

## What you will find here

| File | Contents |
|---|---|
| [`standard.md`](standard.md) | The standard itself — currently a skeleton listing what must be defined |
| [`docs/recovery-plan.md`](docs/recovery-plan.md) | Where the missing information might be and how to turn it into a ratified standard |
| [`docs/provenance.md`](docs/provenance.md) | Where current content came from |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |

## How to help

If you have the original avionics plate standard, drawings, plates, slides, or remember how the plate worked: open an issue or see the [recovery plan](docs/recovery-plan.md). Start at the [HawkWorks Handbook](https://github.com/viterbo-hawkworks/hawkworks-handbook) for program context.

## Related repositories

- [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) — the companion standard introduced by the same project
- [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) — the unfinished KiCad Pixhawk 6X carrier / avionics plate PCB, one implementation intended to satisfy this standard
- [`hw-610`](https://github.com/viterbo-hawkworks/hw-610), [`hw-620`](https://github.com/viterbo-hawkworks/hw-620), [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) — the aircraft built to these standards

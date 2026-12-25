# HawkWorks Avionics Plate Standard — draft 0 (recovery skeleton)

- **Document status:** DRAFT — skeleton only, no requirements recovered
- **Version:** none ratified (placeholder: `draft-0`)
- **Introduced by:** third-year HW-6XX project (HW-610 / HW-620 / HW-630)
- **Date started:** 2026-12-25

> **Warning:** This is a list of questions, not a standard. Every section below is to be recovered and verified before any version is tagged. Do not treat headings or examples as requirements.

## 1. Purpose and scope

To be recovered. Expected scope: defines the avionics plate — its outline and mounting to the airframe, what mounts to it (including the Pixhawk 6X flight controller and related avionics), and any electrical/mechanical requirements — as introduced on HW-610/620/630. Whether it applies to other airframes, and whether it covers a standalone plate, a PCB, or both, is **TBC**.

## 2. Conformance language

Once requirements exist, this document will state what MUST / SHOULD / MAY means for an avionics plate or aircraft claiming conformance. No conformance claim is currently possible.

## 3. Definitions

To be recovered: avionics plate, carrier, mounting pattern, etc. It is not yet recorded whether "avionics plate" and "flight controller carrier" were separate parts or one part; the unfinished KiCad board was described as intended to act as **both** the Pixhawk 6X carrier and the avionics plate.

## 4. What the standard must define

| Area | What must be specified | Status |
|---|---|---|
| Plate outline and envelope | Overall size/shape limits, thickness, cut-outs, clearance to airframe and payload | TBC |
| Airframe attachment | Mounting points to the airframe, hole pattern, fasteners/inserts, orientation, vibration isolation | TBC |
| Flight controller mounting | How the Pixhawk 6X (or its carrier) mounts, standoff/hole pattern, orientation, access to ports | TBC |
| Other avionics mounting | Provision for GPS, receivers, telemetry, companion computer, power distribution, etc. | TBC |
| Materials and construction | Material, thickness, finish, PCB vs machined plate vs printed part | TBC |
| Electrical | Power input/distribution, grounding/bonding, fusing, connectors and strain relief | TBC |
| Thermal / airflow | Clearances and airflow requirements around avionics | TBC |
| Marking and identification | Labels, revision marking, pinout legends | TBC |
| Verification | Fit checks, electrical checks, flight-test acceptance | TBC |

### 4.1 Plate outline and attachment — questions to answer

- Was there a standard plate outline/drawing? Dimensions and tolerances?
- Where and how does the plate attach to the HW-6XX frame (holes, standoffs, adhesive, rails)?
- Is there a required plate thickness or material?
- What access holes/cutouts are required (battery straps, wiring, USB, SD card)?

### 4.2 Flight controller and avionics mounting — questions to answer

- How is the Pixhawk 6X mounted (directly or through the carrier PCB)? Which hole pattern?
- Which other avionics are mounted on the plate, and where?
- Are there keep-out zones or orientation constraints (e.g. compass/GPS away from power wiring)?

### 4.3 Electrical interface — questions to answer

- What power enters the plate and how is it distributed/protected?
- What connectors/pinouts does the plate standard require (if any)?
- Grounding/bonding requirements?

### 4.4 Relationship to the `avionics-plate` PCB

The unfinished KiCad board in [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) was intended to be both the Pixhawk 6X carrier and the avionics plate. This standard (once recovered) is the interface contract; the PCB is one implementation. Whether the standard requires a PCB or permits other constructions is **TBC**.

## 5. Versioning and change control

Once the recovered content is agreed, proposed approach:

- Tag a Git release (`v1.0`) for each ratified version of the standard; the text of `standard.md` on that tag is the normative version.
- Record changes in [`CHANGELOG.md`](../CHANGELOG.md).
- Substantive changes to a ratified version should record who approved them and why (an ADR or issue link).
- Do not silently change hole patterns or dimensions after aircraft have been built; issue a new version and record compatibility.

## 6. Open questions

See [`docs/recovery-plan.md`](../docs/recovery-plan.md) and the program [open questions](https://github.com/viterbo-hawkworks/hawkworks-handbook/blob/main/docs/open-questions.md).

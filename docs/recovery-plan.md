# Recovery Plan — Avionics Plate Standard

This standard exists in memory only right now. The job is to find the original, or reconstruct it from the built hardware and the KiCad project, and then ratify it as a real document.

## 1. Search for original sources

- [ ] Original standard document / drawing / presentation (Viterbo course files, Google Drive, email attachments)
- [ ] HW-610 / HW-620 / HW-630 design reports and presentations
- [ ] The unfinished KiCad avionics plate project (see [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate))
- [ ] CAD models and drawings of the aircraft showing the plate and its mounting
- [ ] Photos of the avionics installation and plate on each aircraft
- [ ] The physical aircraft and any prototype plates

## 2. Recover facts area by area

For every number or rule, record where it came from (document, measured part, interview) in [`provenance.md`](provenance.md).

- **Outline and attachment:** measure the actual plate/mounting points in each aircraft; photograph; note hole positions, standoffs, plate thickness, material, clearances, and cut-outs. Compare across HW-610, HW-620, HW-630.
- **Flight controller mounting:** determine the Pixhawk 6X mounting pattern used, orientation, and whether a carrier was used.
- **Other avionics:** list every device that mounted on or wired through the plate, with connector/port details.
- **Electrical:** trace power distribution, grounding, fusing, and connectors; record pinouts from actual harnesses/labels or the KiCad schematic, not guesses.
- **Why a new standard?** Record what the old avionics arrangement was and what problem the plate standard solved (e.g. common mounting, cleaner wiring, simpler assembly) — ask original team members.
- **Relationship to the PCB:** clarify whether the plate standard described a mechanical plate only, an electronic carrier, or a combined part; and whether all three teams used the same standard.

## 3. Draft, review, ratify

1. Fill in `standard.md` with **Proposed** requirements and mark their sources.
2. Have at least one original team member and the current HawkWorks advisor/students review it.
3. Resolve conflicts between aircraft (intentional team difference vs deviation).
4. Replace "Proposed" with ratified text, update `CHANGELOG.md`, tag `v1.0`.

## Questions for original team members

- What exactly did "avionics plate standard" standardize — the plate shape, the mounting hole pattern, the flight controller carrier, or all of it?
- Did all three teams use the same plate outline and mounting points?
- How did the plate attach to the HW-600/HW-610/620/630 frame?
- How did the plate standard and payload standard relate? Did they share mounting points?
- Was the KiCad carrier PCB an official implementation of the standard, a proposed replacement, or one student's project?

## What not to do

- Do not copy a generic flight controller mounting pattern or plate dimension and present it as the HawkWorks standard.
- Do not assume the PCB and the plate standard are identical until that is confirmed.
- Do not delete a statement because it is uncertain — mark it **TBC** and note what would settle it.

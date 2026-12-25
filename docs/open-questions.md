# Open Questions

**Source note:** Started 2026-12-25. These are the gaps in the record that matter most. When an item is answered, replace it with a short answer plus a link to where the evidence lives — don't delete the question.

## High priority (blocks current work)

1. **Which aircraft is being revived right now, by whom?**
   Who are the current students, which airframe or subsystem are they working on, and what do they already have? Add them to the fleet register and the relevant repo.
2. **Where is the unfinished KiCad avionics plate project?**
   Which computer, account, or drive holds the project? What state is it in (schematic only, layout in progress, ERC/DRC status)? Has a board ever been ordered?
3. **Where is the hardware?**
   Location, condition, and custodian for each aircraft and for the HW-602 parts. See [Where is everything](where-is-everything.md).
4. **What exactly does the payload standard require?** — **Design intent and required-vs-reference classification documented** in [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard/blob/main/standard.md) (core: M3 holes on a 10 mm X-grid with locked hole positions/spacing; as many holes as fit; reference Bottom Plate 380 × 480 × 3 mm with 41 grid points, wire cut-outs, 4 × Ø6 / 4 × Ø2 holes, inserts, diamond Avionics Plate on 11 mm spacing; Avionics Plate material is up to the builder). Still open: top plate reference drawing (not yet supplied), electrical function.
5. **What exactly does the avionics plate standard require?** — It is **Part B of the Payload Standard** in [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard/blob/main/standard.md#part-b-avionics-plate): reference rounded diamond 210 × 210 × 3 mm at z = 11..14, 4 × Ø3.0 mounting holes (positions locked), the two standard wire cut-outs, 4 × Ø6.0 and 4 × Ø2.0 holes. The Avionics Plate is a dedicated plate designed with a payload so both can be bench-tested and mounted on any drone quickly; diamond shape chosen to leave room around the standard carrier. Relation to the KiCad carrier PCB (files not yet uploaded) still open.

## History and naming

6. **What was AV-500?** Which aircraft (if any) carried that name, and when did `HW-` numbering take over?
7. **What distinguishes an "airframe class" (second digit)?** Was it physical configuration, mission, team, or something else? What made HW-610, HW-620, and HW-630 different classes?
8. **Which aircraft were rebuilt into HW-610/620/630?** All three from original HW-600 airframes, or some new airframes?
9. **What were the build dates and order of the early fleet?** HW-600/800 → HW-601, HW-400/401, HW-602?
10. **Was any later HawkWorks aircraft or project started after the HW-6XX third-year project?**

## Technical records

11. **Pixhawk 6X details:** exact hardware variant, firmware (ArduPilot/PX4), parameter files, and airframe configuration for each aircraft.
12. **What electronics were on each aircraft?** ESCs, motors, props, batteries, power modules, GPS, radios, payloads, telemetry.
13. **What was the prior avionics arrangement** before the avionics plate standard and Pixhawk 6X upgrade?
14. **What happened to the HW-610/620/630 designs after the project?** Were they flown, tested, or judged? Any results?
15. **What was the payload the standards were written for?**

## Program and people

16. **Who was involved?** Advisors, students per year/team, and who should be credited.
17. **What competition or course was the third-year project part of?**
18. **What is the current status of the HawkWorks program?** Does it have a GitHub presence, faculty sponsor, or existing storage today?
19. **Licensing:** what does Viterbo want, and do original contributors agree?
20. **What should be checked for privacy before publishing?** Student names, grades, personal contact details.

## Answered

*(none yet)*

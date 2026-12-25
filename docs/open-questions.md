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
10. **Was any later HAWK WORKS drone aircraft or project started after the HW-6XX third-year project?**
11. **Who first wrote out the HAWK WORKS acronym?** The public 2021 poster lists Dr. Emily Vanderfleet and Mr. Richard C. Harned with the HAWK WORKS title; who proposed the exact wording "Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success" is TBC.
12. **When did the nickname become the official name, and were there earlier logo versions?** The original HAWK WORKS logos were made by Jon Fortney; earlier drafts, colors, and any approval paperwork are not yet archived.
13. **Where are the original HAWK WORKS logo source files and University approval records?** The current repository assets are a digital reconstruction. Confirm the official sport-specific lockup with Viterbo Marketing and Communications before handover.

## Technical records

14. **Pixhawk 6X details:** exact hardware variant, firmware (ArduPilot/PX4), parameter files, and airframe configuration for each aircraft.
15. **What electronics were on each aircraft?** ESCs, motors, props, batteries, power modules, GPS, radios, payloads, telemetry.
16. **What was the prior avionics arrangement** before the avionics plate standard and Pixhawk 6X upgrade?
17. **What happened to the HW-610/620/630 designs after the project?** Were they flown, tested, or judged? Any results?
18. **What was the payload the standards were written for?**

## Program and people

19. **Who was involved in the drone stream?** Advisors, students per year/team, and who should be credited.
20. **What competition or course was the third-year project part of?**
21. **What drone work, if any, is active within HAWK WORKS today?** The University program is active and publicly listed; the current status of the drone stream, its faculty sponsor, and existing storage are TBC.
22. **Licensing:** what does Viterbo want, and do original contributors agree? This includes the documentation, CAD, and the original HAWK WORKS logo work.
23. **What should be checked for privacy before publishing?** Student names, grades, personal contact details.
24. **Where are the ELeMEnt-Health trishaw records?** CAD, drawings, prototype notes, photos, partner feedback, and which years and teams worked on it. These are expected to be added to the organization next.
25. **What was the Skinner box project?** Course, team, year, research question, design files, results, and what should be public. These records are expected to be added next.
26. **Which other HAWK WORKS projects should have public records here?** HAWK WORKS Connect, ARCH, RESULTS, HEAT, BE-SAFE, and future capstone teams are listed on the official program page; decide which records belong in this organization and where they live.

## Answered

- **What does HAWK WORKS stand for?** **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success.** Source: [Viterbo HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works), accessed 2026-12-25. See [Name origin](name-origin.md).
- **What is HAWK WORKS?** Viterbo University's interdisciplinary innovation and capstone program, spanning engineering, applied math and analytics, computer science, and University Studies, with projects across many disciplines. The drone fleet is one project stream within it, not the whole program. See [Name origin](name-origin.md) and [History](history.md).
- **Where did the name come from?** It began as a nickname from Richard Harned, inspired by Lockheed's Skunk Works and Viterbo's V-Hawks; the formal backronym came later. The nickname origin is alumnus recollection; the acronym is confirmed by the University. See [Name origin](name-origin.md).
- **Who founded HAWK WORKS?** Public Viterbo materials list **Dr. Emily Vanderfleet** and **Mr. Richard C. Harned** with the program, and a 2024 Lumen article describes Harned as a co-founder. The full founding roster beyond these two is TBC.
- **How is the name styled?** **HAWK WORKS**, two words, all capitals, per the University's usage. Lowercase `viterbo-hawkworks` is kept for the GitHub organization and URLs. See [Naming](naming.md) and the [brand guide](brand.md).

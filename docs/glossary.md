# Glossary

**Source note:** Terms used across the HAWK WORKS repositories. HAWK WORKS program terms are from Viterbo University's public HAWK WORKS page; aircraft terms were reconstructed on 2026-12-25 and remain open to correction.

| Term | Meaning |
|---|---|
| **HAWK WORKS** | Viterbo University's interdisciplinary innovation and capstone program, and the brand under which Viterbo engineering projects are built. Official styling: two words, all capitals. |
| **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success** | The official expansion of the HAWK WORKS acronym. |
| **HAWK WORKS project stream** | A distinct line of HAWK WORKS work with its own repository or repositories. The drone and avionics stream is documented now; the ELeMEnt-Health trishaw, Skinner box, and future projects belong in this organization too. |
| **HAWK WORKS drone stream** | The drone and avionics projects within HAWK WORKS: the HW-400–HW-800 fleet, Payload Standard, Pixhawk 6X reference, and avionics-plate PCB. |
| **ELeMEnt-Health** | Experiential Learning for Multidisciplinary Entrepreneurship in Healthcare — the HAWK WORKS trishaw project with nursing, business, and engineering students and community partners such as Bethany St. Joseph Corporation. Project records are to be added to this organization. |
| **Skinner box** | HAWK WORKS project; details, team, and records are TBC and will be added to this organization. |
| **Skunk Works** | Lockheed Martin's official pseudonym for its Advanced Development Programs, the small, autonomous team behind aircraft such as the U-2, SR-71, and F-117. The inspiration for the HAWK WORKS nickname; HAWK WORKS is not affiliated with Lockheed Martin. |
| **V-Hawks / V-Hawk** | Viterbo University's athletics teams and mascot (Vic the V-Hawk). Always hyphenated and capitalized. The official V-Hawk mascot appears in the HAWK WORKS marks. |
| **HawkWorks / HAWKWORKS / Hawk Works** | Earlier informal spellings of HAWK WORKS found in old material and initial drafts. Historical only; use **HAWK WORKS** in new prose. |
| **HW-xyz** | Aircraft designation: `HW-` + propeller count digit + airframe class digit + unit-in-class digit. See [Naming](naming.md). |
| **AV-500** | Possible earlier designation used before `HW-` numbering; exact aircraft and meaning TBC. |
| **Airframe class** | The second digit of an HW designation; groups related airframes. What defines a class is TBC. |
| **Airframe class repo** | One GitHub repository per airframe class, named `hw-<props><class>x` (e.g. `hw-60x`); each aircraft in the class has a unit folder named with its full designation (e.g. `hw-600/`). |
| **HW-6XX** | Shorthand for the six-propeller HAWK WORKS aircraft family (HW-600/601/602 and the third-year HW-610/620/630). |
| **HW-600 / HW-601 / HW-602** | Early hexacopter class 0 airframes: original, twin, and never-built parts project. |
| **HW-400 / HW-401** | Quadcopter training aircraft. |
| **HW-800** | Early octocopter. |
| **HW-610 / HW-620 / HW-630** | The three third-year team aircraft rebuilt from the HW-600 project. |
| **Third-year project** | The project that turned the HW-600s into HW-610/620/630 and introduced the payload standard, avionics plate standard, Pixhawk 6X, and carrier PCB. Exact year/course TBC. |
| **Payload standard** | The HAWK WORKS Payload Standard in `payload-standard`. Its core requirement is M3 holes in an X-pattern on a 10 mm grid (14.142 mm diagonal spacing); Part A is the Bottom Plate / payload interface and Part B is the Avionics Plate. |
| **Team Guppy** | The first-year payload team; had to support two different drone setups (HW-600 and HW-800), which motivated the Payload Standard. |
| **Top plate reference** | Reference-only top plate (~3 mm acrylic/plexiglass, same outline, 100 × 70 mm oval above the FC, about 30 mm above the bottom plate); drawing not in the repo yet. |
| **Avionics plate standard** | Part B of the Payload Standard in `payload-standard`: the rounded-diamond Avionics Plate and its cut-outs and hole patterns. |
| **Avionics plate** | The plate that carries/organises avionics in the aircraft; geometry documented in `payload-standard` (Part B). |
| **Pixhawk 6X** | The flight controller adopted for the third-year HW-6XX upgrade. |
| **Carrier board** | The PCB meant to carry the Pixhawk 6X and double as the avionics plate (the `avionics-plate` project). |
| **Payload** | Whatever the aircraft carries for a mission; its interface is governed by the payload standard. |
| **ADR** | Architecture Decision Record — a short note capturing a decision and its context in `docs/decisions/`. |
| **TBC** | "To be confirmed" — intentionally marks a gap rather than guessing. |
| **Provenance** | Where a piece of information or a file came from, who provided it, and how reliable it is. |

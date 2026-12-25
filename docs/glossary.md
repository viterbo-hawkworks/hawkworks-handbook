# Glossary

**Source note:** Terms used across the HawkWorks repositories. Definitions reconstructed 2026-12-25; corrections welcome.

| Term | Meaning |
|---|---|
| **HawkWorks / HAWKWORKS** | Viterbo University's student drone program. |
| **HW-xyz** | Aircraft designation: `HW-` + propeller count digit + airframe class digit + unit-in-class digit. See [Naming](naming.md). |
| **AV-500** | Possible earlier designation used before `HW-` numbering; exact aircraft and meaning TBC. |
| **Airframe class** | The second digit of an HW designation; groups related airframes. What defines a class is TBC. |
| **HW-6XX** | Shorthand for the six-propeller HawkWorks aircraft family (HW-600/601/602 and the third-year HW-610/620/630). |
| **HW-600 / HW-601 / HW-602** | Early hexacopter class 0 airframes: original, twin, and never-built parts project. |
| **HW-400 / HW-401** | Quadcopter training aircraft. |
| **HW-800** | Early octocopter. |
| **HW-610 / HW-620 / HW-630** | The three third-year team aircraft rebuilt from the HW-600 project. |
| **Third-year project** | The project that turned the HW-600s into HW-610/620/630 and introduced the payload standard, avionics plate standard, Pixhawk 6X, and carrier PCB. Exact year/course TBC. |
| **Payload standard** | The HawkWorks Payload Standard in `payload-standard`. Its core requirement is M3 holes in an X-pattern on a 10 mm grid (14.142 mm diagonal spacing); Part A is the Bottom Plate / payload interface and Part B is the Avionics Plate. |
| **Team Guppy** | The first-year payload team; had to support two different drone setups (HW-600 and HW-800), which motivated the Payload Standard. |
| **Top plate reference** | Reference-only top plate described by the creator (~3 mm plexiglass, same outline, 100 × 70 mm oval above the FC, 30 mm above the bottom plate); drawing not yet uploaded. |
| **Avionics plate standard** | Part B of the Payload Standard in `payload-standard`: the rounded-diamond Avionics Plate and its cut-outs and hole patterns. |
| **Avionics plate** | The plate that carries/organises avionics in the aircraft; geometry documented in `payload-standard` (Part B). |
| **Pixhawk 6X** | The flight controller adopted for the third-year HW-6XX upgrade. |
| **Carrier board** | The PCB meant to carry the Pixhawk 6X and double as the avionics plate (the `avionics-plate` project). |
| **Payload** | Whatever the aircraft carries for a mission; its interface is governed by the payload standard. |
| **ADR** | Architecture Decision Record — a short note capturing a decision and its context in `docs/decisions/`. |
| **TBC** | "To be confirmed" — intentionally marks a gap rather than guessing. |
| **Provenance** | Where a piece of information or a file came from, who provided it, and how reliable it is. |

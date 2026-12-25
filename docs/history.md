# History

**Source note:** The HAWK WORKS program background is drawn from Viterbo University's public HAWK WORKS page and the 2021 Celebration of Faculty Scholarship abstract book. The drone timeline is reconstructed from Jon Fortney's recollection (alumnus, former HAWK WORKS student) as recorded on 2026-12-25. It has not yet been checked against original documents, slides, photos, or hardware. Dates are approximate or unknown on purpose. See [Provenance](provenance.md).

## HAWK WORKS: the program behind the drones

HAWK WORKS is Viterbo University's interdisciplinary innovation and capstone program. It brings together students and faculty from across campus to identify needs — particularly in healthcare — design and construct solutions, and move projects toward commercialization. It was co-founded by **Dr. Emily Vanderfleet** and **Mr. Richard C. Harned**, and its projects live within the engineering, applied math and analytics, and computer science Design Capstone course sequences, with University Studies (UNST) courses running alongside for students in other majors.

The name came from **Richard Harned**, a retired Viterbo engineering professor with a Navy test-pilot and engineering background, who nicknamed the program after Lockheed's **Skunk Works**. Viterbo is home to the **V-Hawks**, so "Hawk" + "Works" was a natural fit; the official backronym — **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success** — came later. See [Name origin](name-origin.md).

Publicly listed HAWK WORKS projects from 2021 onward include **ELeMEnt-Health** (adaptive trishaws with Bethany St. Joseph Corporation), **BE-SAFE** (floodplain ecology with Mississippi Valley Conservancy), **HAWK WORKS Connect** (volunteer coordination software), **ARCH** (Mayo Clinic Health System), **RESULTS** (support for unsheltered residents with the City of La Crosse), and **HEAT** (heat-exchanger alignment with Chart Energy and Chemical).

The aircraft in this handbook belong to one HAWK WORKS project stream: the engineering drone and avionics projects. HAWK WORKS itself is broader than drones. This GitHub organization is the home for all HAWK WORKS project records; the ELeMEnt-Health trishaw, the Skinner box, and future projects will be added alongside the aircraft.

## Before the HW-6XX name

Within the drone stream, early aircraft may have carried an **AV-500** designation before the program standardised on `HW-` numbers. Whether AV-500 was one aircraft, a family, or just a proposed name is **[TBC]**. See [Naming](naming.md) and [Open questions](open-questions.md).

## Phase 1 — HW-600 and HW-800

In the first year of the drone stream, there were three teams: **two drone teams**, each with its own requirements and budget, which built:

- **HW-600** — 6-propeller airframe (hexacopter).
- **HW-800** — 8-propeller airframe (octocopter).

Jon Fortney was on the **payload team ("Team Guppy")**. A major pain point was that the payload team effectively had to build to two entirely different hardware setups. Removing that frustration motivated the third-year **Payload Standard**. Build dates, detailed designs, and team rosters are **[TBC]**.

## Phase 2 — More 6XX, training aircraft, and a plane that never flew

- **HW-601** — built as a twin to HW-600.
- **HW-400 and HW-401** — training aircraft (4-propeller / quadcopter class).
- **HW-602** — parts were acquired or owned, but the aircraft was **never constructed**.

Order of events and whether any of these overlapped with Phase 1 are **[TBC]**.

## Phase 3 — The third-year HW-6XX project (HW-610 / HW-620 / HW-630)

The main third-year project was to take the **HW-600** aircraft and turn them into three new aircraft:

- **HW-610**
- **HW-620**
- **HW-630**

Three different student teams each produced one aircraft, so the three examples were effectively competing designs built to a shared project brief. **[TBC: exact course, competition, year, and what each team's distinguishing design was.]**

Jon Fortney was a student instructor for the drone section of third-year systems engineering. The project introduced or required:

- the new **Payload Standard** (which includes the Avionics Plate) — see [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard);
- an upgrade of the flight controller to the **Pixhawk 6X** — the standard itself is flight-controller agnostic, but the reference design is built around the well-documented, open-source Holybro Pixhawk 6X; four 6X units with standard carriers were bought for the project;
- an unfinished KiCad **avionics plate PCB** intended to act as both the Pixhawk 6X carrier and the avionics plate — see [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate).

**[TBC]** whether all three HW-610/620/630 aircraft were rebuilt from original HW-600 airframes or whether any new airframes were built; what happened to the aircraft and parts after the project; and whether any later HAWK WORKS drone work continued the numbering.

## Where the story is now

At the time this handbook was started (2026-12-25), current students are working on reviving at least one past project. Which airframe, in what condition, and what has already been tried are **not yet recorded here** — that is one of the first things to fill in. See [Open questions](open-questions.md).

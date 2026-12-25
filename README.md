<div align="center">
  <img src="assets/brand/banner.png" alt="HAWK WORKS Handbook — Viterbo University" width="100%">
</div>

# HAWK WORKS Handbook

**Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success**

Program-wide record for Viterbo University **HAWK WORKS** and **all of its project streams** — the drone and avionics work, the **ELeMEnt-Health trishaw**, the **Skinner box** project, and whatever comes next. This handbook ties the projects together: what they were, how things are named, where the records live, what is still unclear, and how the organization is handed over to Viterbo.

## What HAWK WORKS is

HAWK WORKS is **Viterbo University's interdisciplinary innovation and capstone program** and the brand under which Viterbo engineering projects are built. Students and faculty from disciplines across campus come together to identify areas in need of innovation — particularly in healthcare — design and construct solutions, and elevate projects into commercialized products so their impact can reach more people.

HAWK WORKS projects sit inside the engineering, applied math and analytics, and computer science Design Capstone course sequences, with University Studies (UNST) courses running in parallel for students from other majors. Teams set short-term goals, run team reviews, evaluate one another's teamwork, and present their work to local engineers, nurse practitioners, and business professionals. The program was co-founded by **Dr. Emily Vanderfleet** and **Mr. Richard C. Harned**.

The name began as a nickname from **Richard Harned**, a retired Viterbo engineering professor with a Navy test-pilot and engineering background, inspired by Lockheed's **Skunk Works**. At Viterbo, home of the **V-Hawks**, "Hawk" + "Works" stuck; the formal backronym came later. Read the full story in [Name origin](docs/name-origin.md) and the official program summary on [Viterbo's HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works).

> **Scope of this GitHub organization.** This is the home for **HAWK WORKS project records — not just avionics or drones**. The drone and avionics project stream is the most complete today: the payload standard, the Pixhawk carrier work, and the HW-400 through HW-800 aircraft. The **ELeMEnt-Health trishaw** and **Skinner box** project records are being added next, and future HAWK WORKS projects belong here too. The organization is maintained by alumni as an interim custodian and is **not yet an official Viterbo University account**; see [OWNERSHIP.md](OWNERSHIP.md).

## Start here

| Page | What it covers |
|---|---|
| [Name origin](docs/name-origin.md) | The Skunk Works nickname, the official acronym, what HAWK WORKS is, and the official program summary |
| [Brand guide](docs/brand.md) | HAWK WORKS name style, Viterbo colors, typography, V-Hawk mascot rules, README and 3D-viewer branding |
| [History](docs/history.md) | HAWK WORKS background and the aircraft from the early fleet to the third-year HW-6XX project |
| [Fleet register](docs/fleet-register.md) | Every known airframe and its repository |
| [Where is everything](docs/where-is-everything.md) | Repository map, hardware custody, sources still to check |
| [Open questions](docs/open-questions.md) | Gaps worth filling in |
| [How to contribute](docs/how-to-contribute.md) | Corrections, files, sources |
| [Ownership and handover](OWNERSHIP.md) | Interim custodian and how Viterbo takes over |
| [Decisions](docs/decisions/README.md) and [Provenance](docs/provenance.md) | Why things are the way they are, and where the information came from |

## Project streams

HAWK WORKS is broader than any one project. Each stream gets its own repository or repositories, with links and program-wide context collected here.

| Project stream | What it is | Records |
|---|---|---|
| **Drone and avionics** | HW-400 through HW-800 fleet, Payload Standard, Pixhawk 6X carrier reference, unfinished avionics-plate PCB | **Live now** — see [Repositories](#repositories) and the [fleet register](docs/fleet-register.md) |
| **ELeMEnt-Health trishaw** | Adaptive trishaw work with nursing, business, and engineering students and community partners such as Bethany St. Joseph Corporation | Public on the [official HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works); project records to be added here next |
| **Skinner box** | HAWK WORKS project record | To be added here next |
| **Other HAWK WORKS projects** | HAWK WORKS Connect, ARCH, RESULTS, HEAT, BE-SAFE, and future teams | Public on the official page; records not yet in this organization |

## Quick history: drone and avionics stream

- HAWK WORKS grew out of Viterbo's engineering capstone work; its first publicly listed projects (2021–22) were **ELeMEnt-Health** and **BE-SAFE**, followed by **HAWK WORKS Connect**, **ARCH**, **RESULTS**, and **HEAT**. The drone fleet is one project stream in that program.
- In the first year of the drone stream, two teams built **HW-600** and **HW-800** to different requirements. The payload team ("Team Guppy") had to support two different hardware setups — friction that led to the Payload Standard.
- Later came **HW-601** (HW-600's twin), **HW-400 / HW-401** (training quadcopters), and **HW-602** (parts only, never built).
- In the third-year project, three teams rebuilt the HW-600s into **HW-610**, **HW-620**, and **HW-630** to the new **Payload Standard**, moving to the **Pixhawk 6X**. The project also started the unfinished KiCad carrier PCB. Jon Fortney was student instructor for the drone section of third-year systems engineering.
- An earlier **AV-500** designation may exist — details are still TBC.

## Repositories

| Repo | Contents |
|---|---|
| [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook) | This repo: program background, naming, brand guide, fleet register, custody, open questions, handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Payload Standard (Bottom Plate / payload interface + Avionics Plate): spec, original Fusion 360 files, Python CAD, exports, [3D viewer](https://viterbo-hawkworks.github.io/payload-standard/) |
| [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference) | Pixhawk 6X / PAB carrier reference, pinouts, official CAD, [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/) |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Unfinished KiCad Pixhawk 6X carrier PCB (KiCad files not uploaded yet) |
| [`hw-40x`](https://github.com/viterbo-hawkworks/hw-40x) | 4-prop class 0: HW-400 and HW-401 training quadcopters |
| [`hw-60x`](https://github.com/viterbo-hawkworks/hw-60x) | 6-prop class 0: HW-600, HW-601, and the unbuilt HW-602 |
| [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x) | 6-prop class 1: HW-610 third-year team build |
| [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x) | 6-prop class 2: HW-620 third-year team build |
| [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x) | 6-prop class 3: HW-630 third-year team build |
| [`hw-80x`](https://github.com/viterbo-hawkworks/hw-80x) | 8-prop class 0: HW-800 early octocopter |

The repositories above cover the **drone and avionics** stream. Repositories for the **ELeMEnt-Health trishaw**, the **Skinner box**, and future HAWK WORKS projects will be listed here and in [Where is everything](docs/where-is-everything.md) as they are created.

## Keeping it useful

- **Project-specific facts go in that project's repo.** For drones, each airframe class has one repo (`hw-<props><class>x`) and aircraft-specific facts go in that aircraft's unit folder inside the class repo (for example `hw-60x/hw-600/` or `hw-61x/hw-610/`). Rules shared across the fleet go in `payload-standard`.
- **Program-wide material goes here** — history, naming, brand, the project-stream index, and cross-project context.
- Write **HAWK WORKS** in prose (two words, capitals); lowercase `hawkworks` stays in URLs, repo names, and filenames. See the [brand guide](docs/brand.md).
- Leave **TBC** where something is unknown rather than guessing.
- Record why a choice was made when it will matter later (see [docs/decisions](docs/decisions/README.md)).
- When correcting something, add the correction and date instead of silently overwriting the old claim.

## License

No license has been chosen yet; see [OWNERSHIP.md](OWNERSHIP.md). The Viterbo University name, V-Hawk mascot, logos, and HAWK WORKS name are Viterbo University trademarks and are not licensed with the repository content; see the [brand guide](docs/brand.md#trademarks-and-permissions).

---

<p align="center">
  <img src="assets/brand/viterbo-university-logo.png#gh-light-mode-only" width="140" alt="Viterbo University">
  <img src="assets/brand/viterbo-university-logo-white.png#gh-dark-mode-only" width="140" alt="Viterbo University">
</p>
<p align="center">
  <sub><strong>HAWK WORKS</strong> · Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success<br>
  Viterbo University · La Crosse, Wisconsin · <a href="https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works">Program page</a> · <a href="https://github.com/viterbo-hawkworks">Organization</a></sub>
</p>

<div align="center">
  <img src="assets/brand/banner.png" alt="HAWK WORKS Handbook — Viterbo University" width="100%">
</div>

# HAWK WORKS Handbook

**Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success**

Program record for Viterbo University **HAWK WORKS** and all of its project streams: the drone and avionics work, the ELeMEnt-Health trishaw, the Skinner box, and whatever comes next. This handbook holds the cross-project material: history, naming, brand, custody, and the handover to Viterbo.

## What HAWK WORKS is

HAWK WORKS is Viterbo University's interdisciplinary innovation and capstone program. Students and faculty from across campus identify needs, especially in healthcare, design and build solutions, and try to move projects into use beyond the classroom.

Projects run inside the engineering, applied math and analytics, and computer science Design Capstone sequences, with University Studies courses alongside for students in other majors. The program was co-founded by **Dr. Emily Vanderfleet** and **Mr. Richard C. Harned**.

The name began as a nickname from **Richard Harned**, a retired Viterbo engineering professor with a Navy test-pilot and engineering background, after Lockheed's **Skunk Works**. Viterbo is home to the **V-Hawks**, so "Hawk" plus "Works" stuck. The backronym came later. Full story: [Name origin](docs/name-origin.md) and [Viterbo's HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works).

This GitHub organization is the record for all HAWK WORKS projects, not just drones. The drone and avionics stream is the most complete today; the trishaw and Skinner box records are next. It is maintained by alumni as an interim custodian and is not yet an official Viterbo University account. See [OWNERSHIP.md](OWNERSHIP.md).

## Start here

| Page | What it covers |
|---|---|
| [Name origin](docs/name-origin.md) | Skunk Works nickname, official acronym, program summary, participation |
| [Brand guide](docs/brand.md) | Name style, Viterbo colors and type, V-Hawk mascot rules, README and viewer branding |
| [History](docs/history.md) | Program background and the aircraft from the early fleet to the HW-6XX project |
| [Fleet register](docs/fleet-register.md) | Every known airframe and its repo |
| [Where is everything](docs/where-is-everything.md) | Repository map, brand assets, hardware custody, sources to check |
| [Open questions](docs/open-questions.md) | Gaps worth filling in |
| [How to contribute](docs/how-to-contribute.md) | Corrections, files, sources |
| [Ownership and handover](OWNERSHIP.md) | Interim custodian and how Viterbo takes over |
| [Decisions](docs/decisions/README.md) · [Provenance](docs/provenance.md) | Why things are this way, and where the information came from |

## Project streams

| Project stream | Status | Records |
|---|---|---|
| Drone and avionics | Documented | [Repositories](#repositories) · [Fleet register](docs/fleet-register.md) |
| ELeMEnt-Health trishaw | Records coming next | Public on the [official program page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works); project records to be added here |
| Skinner box | Records coming next | To be added here |
| Other HAWK WORKS projects | On the official program page | HAWK WORKS Connect, ARCH, RESULTS, HEAT, BE-SAFE, and future teams; records not yet in this organization |

## Quick history: drone and avionics stream

- HAWK WORKS grew out of Viterbo's engineering capstone work. Its first public projects (2021–22) were **ELeMEnt-Health** and **BE-SAFE**, followed by **HAWK WORKS Connect**, **ARCH**, **RESULTS**, and **HEAT**.
- In the first year of the drone stream, two teams built **HW-600** and **HW-800** to different requirements. The payload team ("Team Guppy") had to support both hardware setups, which led to the Payload Standard.
- Later came **HW-601** (HW-600's twin), **HW-400 / HW-401** (training quadcopters), and **HW-602** (parts only, never built).
- In the third-year project, three teams rebuilt the HW-600s as **HW-610**, **HW-620**, and **HW-630** to the new **Payload Standard**, with the **Pixhawk 6X** and an unfinished KiCad carrier PCB. Jon Fortney was student instructor for the drone section of third-year systems engineering.
- An earlier **AV-500** designation may exist; details are TBC.

## Repositories

| Repo | Contents |
|---|---|
| [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook) | This repo: program background, naming, brand guide, fleet register, custody, open questions, handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Payload Standard (Bottom Plate and Avionics Plate): spec, original Fusion 360 files, Python CAD, exports, [3D viewer](https://viterbo-hawkworks.github.io/payload-standard/) |
| [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference) | Pixhawk 6X / PAB reference, pinouts, KiCad library and carriers, [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/) |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Unfinished KiCad Pixhawk 6X carrier PCB (files not uploaded yet) |
| [`hw-40x`](https://github.com/viterbo-hawkworks/hw-40x) | 4-prop class 0: HW-400 and HW-401 training quadcopters |
| [`hw-60x`](https://github.com/viterbo-hawkworks/hw-60x) | 6-prop class 0: HW-600, HW-601, and the unbuilt HW-602 |
| [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x) | 6-prop class 1: HW-610 third-year team build |
| [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x) | 6-prop class 2: HW-620 third-year team build |
| [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x) | 6-prop class 3: HW-630 third-year team build |
| [`hw-80x`](https://github.com/viterbo-hawkworks/hw-80x) | 8-prop class 0: HW-800 early octocopter |

Repos for the ELeMEnt-Health trishaw, Skinner box, and future HAWK WORKS projects will be added here and in [Where is everything](docs/where-is-everything.md) as they are created.

## Keeping it useful

- Project-specific facts go in that project's repo. For drones, each airframe class has one repo (`hw-<props><class>x`) and each aircraft has a unit folder inside it (for example `hw-60x/hw-600/`). Rules shared across the fleet go in `payload-standard`.
- Program-wide material goes here: history, naming, brand, the project-stream index, and cross-project context.
- Write **HAWK WORKS** in prose. Keep lowercase `hawkworks` for URLs, repo names, and filenames. See the [brand guide](docs/brand.md).
- Leave **TBC** where something is unknown. Record why a decision was made in [docs/decisions](docs/decisions/README.md). When correcting a claim, add the correction and date instead of overwriting it.
- See [How to contribute](docs/how-to-contribute.md) for where specific kinds of files belong.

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

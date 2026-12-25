# HawkWorks Handbook

Program-wide record for Viterbo University HawkWorks: what the aircraft were, how they are named, where things are, what is still unclear, and how the org gets handed to Viterbo.

## Start here

- [History](docs/history.md) — the aircraft and how the program got to the third-year HW-6XX project
- [Fleet register](docs/fleet-register.md) — every known airframe and its repo
- [Where is everything](docs/where-is-everything.md) — repo map, hardware custody, sources still to check
- [Open questions](docs/open-questions.md) — gaps worth filling in
- [How to contribute](docs/how-to-contribute.md) — corrections, files, sources
- [Ownership and handover](OWNERSHIP.md) — interim custodian and how Viterbo takes over
- [Decisions](docs/decisions/README.md) and [Provenance](docs/provenance.md)

## Quick history

- HawkWorks is Viterbo's student drone program.
- Year 1: two drone teams built **HW-600** and **HW-800**. The payload team ("Team Guppy") had to support two different hardware setups — that friction led to the Payload Standard.
- Then came **HW-601** (HW-600's twin), **HW-400 / HW-401** (training quadcopters), and **HW-602** (parts only, never built).
- Year 3: three teams rebuilt the HW-600s into **HW-610**, **HW-620**, and **HW-630**, with the new **Payload Standard**, a move to the Pixhawk 6X, and an unfinished KiCad carrier PCB. Jon Fortney was student instructor for the drone section of third-year systems engineering.
- Earlier names may include **AV-500** — details still TBC.

## Repositories

| Repo | Contents |
|---|---|
| [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook) | This repo: history, naming, fleet register, custody, open questions, handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Payload Standard (Bottom Plate / payload interface + Avionics Plate): spec, original Fusion 360 files, Python CAD, exports |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Unfinished KiCad Pixhawk 6X carrier PCB (KiCad files not uploaded yet) |
| [`hw-600`](https://github.com/viterbo-hawkworks/hw-600), [`hw-601`](https://github.com/viterbo-hawkworks/hw-601), [`hw-602`](https://github.com/viterbo-hawkworks/hw-602) | Early 6-prop class-0 aircraft, twin, and unbuilt parts project |
| [`hw-400`](https://github.com/viterbo-hawkworks/hw-400), [`hw-401`](https://github.com/viterbo-hawkworks/hw-401) | Training quadcopters |
| [`hw-610`](https://github.com/viterbo-hawkworks/hw-610), [`hw-620`](https://github.com/viterbo-hawkworks/hw-620), [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) | Third-year team builds |
| [`hw-800`](https://github.com/viterbo-hawkworks/hw-800) | Early 8-prop aircraft |

## Keeping it useful

- Airframe-specific facts go in that airframe's repo; rules shared across the fleet go in `payload-standard`; program-wide notes go here.
- Leave **TBC** where something is unknown rather than guessing.
- Record why a choice was made when it will matter later (see [docs/decisions](docs/decisions/README.md)).
- When correcting something, add the correction and date instead of silently overwriting the old claim.

## License

No license chosen yet; see [OWNERSHIP.md](OWNERSHIP.md).

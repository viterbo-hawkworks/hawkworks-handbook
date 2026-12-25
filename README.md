# HawkWorks Handbook

**What this is:** the front door to the Viterbo University HawkWorks drone program's surviving record — its airframes, standards, decisions, and where everything lives.

**Why it exists:** HawkWorks has repeatedly lost the thread between cohorts. Teams inherit hardware and files without the story behind them: what each aircraft was, why choices were made, what was finished, and what was left half-done. This handbook and the repositories around it exist so the next student can pick up where the last one stopped.

**Status (2026-12-25):** freshly started and mostly empty. Everything here is **reconstructed from alumni recollection** (Jon Fortney) unless marked otherwise, and has **not** been checked against original files, documents, or hardware yet. Treat it as a map with the unexplored parts clearly marked.

**Who it is for:** students reviving or continuing HawkWorks work, faculty advisors, and alumni who can correct or add to the record.

**Next step for a new reader:** read [the short history](docs/history.md), then find your airframe in the [fleet register](docs/fleet-register.md).

## The 10-second version

- HawkWorks is Viterbo University's student drone program.
- Early drone fleet: **HW-600** and **HW-800** (which may have had earlier names, possibly including **AV-500**).
- Next: **HW-601** (twin of HW-600), **HW-400 / HW-401** (training aircraft), and **HW-602** (never built; parts were owned).
- Third-year project: three teams took the **HW-600** airframes and produced **HW-610, HW-620, and HW-630**, with a new **payload standard**, a new **avionics plate standard**, a move to **Pixhawk 6X**, and an unfinished KiCad **avionics plate / 6X carrier PCB**.

Full details, sources, and open questions are in the links below.

## Repository map

| Repository | What it holds |
|---|---|
| [`viterbo-hawkworks/.github`](https://github.com/viterbo-hawkworks/.github) | Organization profile and front page |
| `hawkworks-handbook` (this repo) | Program history, naming rules, fleet register, where-is-everything, open questions, ownership and handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Recovered draft — requirements, original Fusion export, Python CAD, exports | Third-year payload standard: Bottom Plate, 41-point grid, stack and hardware |
| [`avionics-plate-standard`](https://github.com/viterbo-hawkworks/avionics-plate-standard) | Recovered draft — requirements | Third-year avionics plate standard: rounded diamond plate, cut-outs and hole patterns |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Stub — KiCad files still missing | The unfinished KiCad Pixhawk 6X carrier PCB and its design log |
| [`hw-600`](https://github.com/viterbo-hawkworks/hw-600) | Early 6-prop airframe; basis of the third-year rebuilds |
| [`hw-601`](https://github.com/viterbo-hawkworks/hw-601) | Twin of HW-600 |
| [`hw-602`](https://github.com/viterbo-hawkworks/hw-602) | Never constructed; parts inventory only |
| [`hw-400`](https://github.com/viterbo-hawkworks/hw-400) | Training aircraft |
| [`hw-401`](https://github.com/viterbo-hawkworks/hw-401) | Second training aircraft |
| [`hw-610`](https://github.com/viterbo-hawkworks/hw-610) | Third-year build, team/class 1 |
| [`hw-620`](https://github.com/viterbo-hawkworks/hw-620) | Third-year build, team/class 2 |
| [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) | Third-year build, team/class 3 |
| [`hw-800`](https://github.com/viterbo-hawkworks/hw-800) | Early 8-prop airframe |

A raw archive repository for unmodified scans, photos, and old files is planned but does not exist yet; see [Where is everything](docs/where-is-everything.md).

## Handbook contents

- [History](docs/history.md) — what happened, in order, as far as we know it
- [Naming](docs/naming.md) — how `HW-xyz` designations work and what the known names decode to
- [Fleet register](docs/fleet-register.md) — every known airframe, its status, and its repository
- [Where is everything](docs/where-is-everything.md) — repo map, physical custody, known sources still to recover
- [Open questions](docs/open-questions.md) — the things nobody should guess at
- [Glossary](docs/glossary.md) — terms used across the program
- [How to contribute](docs/how-to-contribute.md) — how to add or correct information without losing the old record
- [Decisions](docs/decisions/README.md) — why the org and docs are set up the way they are (ADRs)
- [Provenance](docs/provenance.md) — where the content came from and how trustworthy it is
- [Ownership and handover](OWNERSHIP.md) — interim custodian, intended home, and how to hand the org to Viterbo

## How this stays useful

1. **Write it down where the next person will look.** Airframe-specific facts go in that airframe's repo; cross-airframe rules go in a standard; program-level knowledge goes here.
2. **Say "TBC" instead of guessing.** An honest blank can be filled in. A confident wrong number gets built into hardware.
3. **Record why, not just what.** Decisions go in `docs/decisions/` (or the relevant repo's docs) with the alternatives that were considered.
4. **Keep old claims when you correct them.** Amend with a dated note rather than silently overwriting history.
5. **Link, don't duplicate.** One canonical home per fact, linked from everywhere else.

## Licensing

No license has been chosen yet. Until Viterbo and the original contributors decide, treat the contents as all rights reserved. See [OWNERSHIP.md](OWNERSHIP.md).

# Where Is Everything

**Source note:** Current state as of 2026-12-25. This page is expected to change often — update it whenever files, hardware, or people move.

## GitHub repositories (this organization)

| Repository | Status | What should live there |
|---|---|---|
| [`.github`](https://github.com/viterbo-hawkworks/.github) | Live | Organization profile / front page and its brand assets |
| [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook) | Live | Program background, history, naming, brand guide, fleet register, custody, open questions, handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Live | Payload Standard (includes the Avionics Plate): spec, original Fusion 360 files, build123d model, STEP/STL exports, 3D viewer |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Stub | The unfinished KiCad Pixhawk 6X carrier PCB and its design log — KiCad files not yet uploaded |
| [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference) | Live | Pixhawk 6X module + PAB carrier reference: X1/X2 pinouts, mechanical placement, baseboard blocks, stock baseboard pinouts, official-source links, 3D viewer |
| [`hw-40x`](https://github.com/viterbo-hawkworks/hw-40x) | Stub | 4-prop class 0: HW-400 and HW-401 training quadcopters, one folder per aircraft |
| [`hw-60x`](https://github.com/viterbo-hawkworks/hw-60x) | Stub | 6-prop class 0: HW-600, HW-601, HW-602, one folder per aircraft |
| [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x) | Stub | 6-prop class 1: HW-610 third-year team build |
| [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x) | Stub | 6-prop class 2: HW-620 third-year team build |
| [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x) | Stub | 6-prop class 3: HW-630 third-year team build |
| [`hw-80x`](https://github.com/viterbo-hawkworks/hw-80x) | Stub | 8-prop class 0: HW-800 early octocopter |
| `hw-400`, `hw-401`, `hw-600`, `hw-601`, `hw-602`, `hw-610`, `hw-620`, `hw-630`, `hw-800` | Archived | Old per-aircraft repos; redirects to the class repos above |
| `hawkworks-archive` *(planned)* | Not created | Raw, unmodified dumps of old files, scans, photos, and exports, kept separate from curated docs |
| `avionics-plate-standard` | Archived | Redirect to `payload-standard`; the Avionics Plate is Part B of the Payload Standard |

### Other HAWK WORKS project streams (to be added)

This organization is for **all HAWK WORKS projects**, not just the drone and avionics stream. The next project records are expected here; repository names are TBC until they are created.

| Project stream | Status | Where it should live |
|---|---|---|
| **ELeMEnt-Health trishaw** | Records coming next | Project repo name TBC; link it here and in the handbook README when created |
| **Skinner box** | Records coming next | Project repo name TBC; link it here and in the handbook README when created |
| **Other HAWK WORKS projects** (HAWK WORKS Connect, ARCH, RESULTS, HEAT, BE-SAFE, future teams) | Public on the [official HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works); records not yet in this organization | A project repo per project when records are ready; link it here |

### How to choose where something goes

- **One aircraft (build, repairs, config, history, photos)?** → that aircraft's unit folder inside its class repo (for example `hw-60x/hw-600/` or `hw-61x/hw-610/`).
- **A whole airframe class, or a new unit in an existing class?** → the class repo (`hw-<props><class>x`), one folder per aircraft.
- **Rule or interface shared across aircraft (payload mounting, avionics plate layout)?** → `payload-standard`.
- **The carrier PCB itself (schematic, layout, BOM, fab outputs)?** → `avionics-plate`.
- **Third-party hardware reference the carrier is designed against (Pixhawk 6X, PAB bus, baseboard pinouts)?** → `pixhawk-6x-reference`.
- **A non-drone HAWK WORKS project (ELeMEnt-Health trishaw, Skinner box, etc.)?** → its own project repo when created; link it from this handbook and the organization README.
- **Program-wide history, naming, brand, custody, people, or "where is X"?** → this handbook.
- **Raw material straight from a drive/email/scanner, not yet sorted?** → the planned archive repo; link it from the relevant repo afterwards.

## Brand assets

| Asset | Where | Notes |
|---|---|---|
| HAWK WORKS banners, lockups, V-Hawk mascot, favicon, Viterbo University signatures | `assets/brand/` in each repo; canonical kit in this handbook's [`assets/brand/`](../assets/brand/) | Reconstructed from the 2021 Viterbo Brand Guidelines for these repositories; see the [brand guide](brand.md) |
| Organization profile banner and signatures | [`.github/profile/assets/brand/`](https://github.com/viterbo-hawkworks/.github/tree/main/profile/assets/brand) | Used by the organization profile README |
| Original HAWK WORKS logo source files (pre-reconstruction) | **TBC** — not yet recovered | Jon Fortney made the original logos; earlier drafts, source files, and University approval records still need to be archived |
| Viterbo University official logo files | <https://www.viterbo.edu/logos> (Viterbo login required) | The copies here were taken from the public 2021 brand guidelines PDF for this record; Viterbo Marketing and Communications owns the official source files |

## Physical hardware and files — current custody

**Not yet inventoried.** Nobody has recorded where the aircraft, parts, tools, or old files are. This table starts empty on purpose; fill it in as the information is recovered.

| Item | Location | Custodian / contact | Condition | Notes |
|---|---|---|---|---|
| HW-600 | TBC | TBC | TBC | |
| HW-601 | TBC | TBC | TBC | |
| HW-602 parts | TBC | TBC | TBC | Never-assembled aircraft |
| HW-400 | TBC | TBC | TBC | |
| HW-401 | TBC | TBC | TBC | |
| HW-610 | TBC | TBC | TBC | |
| HW-620 | TBC | TBC | TBC | |
| HW-630 | TBC | TBC | TBC | |
| HW-800 | TBC | TBC | TBC | |
| KiCad avionics plate project | TBC | TBC | TBC | Unknown which computer/account holds it |
| Fusion 360 export "Viterbo Payload Standard" (STEP, F3Z, ZIP) | Archived in [`payload-standard/source/fusion-export-2026-12-25/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25) | Jon Fortney | Original files (corrected 02:31 export) | Includes Bottom Plate, Avionics Plate, sleeves, standoffs, M3 inserts; supersedes 02:16 export which lacked the Bottom Plate connector holes |
| Old reports, slides, photos, flight logs | TBC | TBC | TBC | |

## Known sources to recover from

These are places the missing material is likely to exist. None have been searched or recovered yet as of 2026-12-25 unless noted.

- [ ] Jon Fortney's old Viterbo Google account / Drive (or other alumni accounts)
- [ ] Viterbo email attachments and shared drives
- [ ] HAWK WORKS faculty advisor(s) and program files
- [ ] Old team members (roster not yet recorded)
- [ ] Lab storage, shelves, and parts bins
- [ ] Old laptops / desktops / SD cards / flight controllers
- [ ] The physical aircraft themselves (labels, boards, wiring, firmware versions)
- [ ] Course sites (e.g. Moodle/Canvas) and submitted reports/slides
- [ ] Photos and videos from build sessions, tests, and competitions
- [ ] Old GitHub accounts or repos created by individual students
- [ ] Original HAWK WORKS logo files, brand approvals, and the official University logo package

When material is found, add a row to the table above and put the files in the right repository (or the archive repo) with a note in its provenance section saying where it came from and who provided it.

## People and roles

**Partly recorded.** HAWK WORKS was co-founded by **Dr. Emily Vanderfleet** and **Mr. Richard C. Harned**; Jon Fortney is the interim custodian of this organization and was a student instructor for the drone section of third-year systems engineering. A fuller table of known alumni, faculty, and current students — with what they worked on and how to reach them — is still needed. Only add people who are happy to be listed publicly.

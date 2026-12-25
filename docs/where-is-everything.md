# Where Is Everything

**Source note:** Current state as of 2026-12-25. This page is expected to change often — update it whenever files, hardware, or people move.

## GitHub repositories (this organization)

| Repository | Status | What should live there |
|---|---|---|
| [`.github`](https://github.com/viterbo-hawkworks/.github) | Live | Organization profile / front page |
| [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook) | Live | Program history, naming, fleet register, custody, open questions, handover |
| [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) | Published | Third-year payload standard (includes the Avionics Plate): specification, original Fusion 360 files, CadQuery model, STEP/STL exports |
| [`avionics-plate`](https://github.com/viterbo-hawkworks/avionics-plate) | Stub | The unfinished KiCad Pixhawk 6X carrier PCB and its design log — KiCad files not yet uploaded |
| [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference) | Compiled (2026-12-25) | Pixhawk 6X module + PAB carrier reference: X1/X2 pinouts, mechanical placement, baseboard blocks, stock baseboard pinouts, official-source links |
| [`hw-600`](https://github.com/viterbo-hawkworks/hw-600) | Stub | Everything specific to HW-600 |
| [`hw-601`](https://github.com/viterbo-hawkworks/hw-601) | Stub | Everything specific to HW-601 |
| [`hw-602`](https://github.com/viterbo-hawkworks/hw-602) | Stub | Planned design and parts inventory for the unbuilt HW-602 |
| [`hw-400`](https://github.com/viterbo-hawkworks/hw-400) | Stub | Everything specific to HW-400 |
| [`hw-401`](https://github.com/viterbo-hawkworks/hw-401) | Stub | Everything specific to HW-401 |
| [`hw-610`](https://github.com/viterbo-hawkworks/hw-610) | Stub | Everything specific to HW-610 |
| [`hw-620`](https://github.com/viterbo-hawkworks/hw-620) | Stub | Everything specific to HW-620 |
| [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) | Stub | Everything specific to HW-630 |
| [`hw-800`](https://github.com/viterbo-hawkworks/hw-800) | Stub | Everything specific to HW-800 |
| `hawkworks-archive` *(planned)* | Not created | Raw, unmodified dumps of old files, scans, photos, and exports, kept separate from curated docs |

### How to choose where something goes

- **One airframe only?** → that airframe's repo.
- **Rule or interface shared across aircraft (payload mounting, avionics plate layout)?** → `payload-standard`.
- **The carrier PCB itself (schematic, layout, BOM, fab outputs)?** → `avionics-plate`.
- **Third-party hardware reference the carrier is designed against (Pixhawk 6X, PAB bus, baseboard pinouts)?** → `pixhawk-6x-reference`.
- **Program-wide history, naming, custody, people, or "where is X"?** → this handbook.
- **Raw material straight from a drive/email/scanner, not yet sorted?** → the planned archive repo; link it from the relevant repo afterwards.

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

These are places the missing material is likely to exist. None have been searched or recovered yet as of 2026-12-25.

- [ ] Jon Fortney's old Viterbo Google account / Drive (or other alumni accounts)
- [ ] Viterbo email attachments and shared drives
- [ ] HawkWorks faculty advisor(s) and program files
- [ ] Old team members (roster not yet recorded)
- [ ] Lab storage, shelves, and parts bins
- [ ] Old laptops / desktops / SD cards / flight controllers
- [ ] The physical aircraft themselves (labels, boards, wiring, firmware versions)
- [ ] Course sites (e.g. Moodle/Canvas) and submitted reports/slides
- [ ] Photos and videos from build sessions, tests, and competitions
- [ ] Old GitHub accounts or repos created by individual students

When material is found, add a row to the table above and put the files in the right repository (or the archive repo) with a note in its provenance section saying where it came from and who provided it.

## People and roles

**Not yet recorded.** A table of known alumni, faculty, and current students — with what they worked on and how to reach them — is needed. Only add people who are happy to be listed publicly.

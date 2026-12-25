# How to Contribute

This record only works if the people who were there add what they know. You do not need to be a programmer or a Git expert — a GitHub issue or an email with facts and photos is enough.

## The easy ways to help

1. **Open an issue** in the most relevant repository. Say what you know (or what is wrong), how you know it, and roughly when. Someone with write access can merge it into the docs.
2. **Send files** (photos, reports, CAD, KiCad, slides, flight logs) to a maintainer, or ask to be added as a contributor and upload them directly.
3. **Correct a TBC.** If you see a **[TBC]**, **[Unknown]**, or a guess in the docs and you know the answer, say so with a source where possible.

## What good information looks like

- **Say what you actually remember vs. what you are inferring.** "I think" and "I know" are both useful; keep them labelled.
- **Add a source and date.** Example: "From the 2022 PDR slides, provided by X on 2026-12-25."
- **Keep old claims when correcting them.** Add the correction with a date instead of deleting the old statement, e.g. "2027-01-10: corrected prop count — earlier entry was wrong."
- **Use TBC when unsure.** A blank is easier to fix than a confident wrong number.
- **Write HAWK WORKS, not HawkWorks.** Two words, all capitals, in prose; lowercase `hawkworks` stays in URLs, repo names, and filenames. See the [brand guide](brand.md).
- **Don't publish private information.** No student IDs, grades, personal phone numbers, or contact details without the person's permission. Get agreement before posting photos with identifiable people.

## Where things go

| Kind of information | Where |
|---|---|
| Facts about one aircraft (build, repairs, config, history, photos) | That aircraft's folder inside its class repo (e.g. `hw-60x/hw-600/`, `hw-61x/hw-610/`) |
| Rules or interfaces shared across aircraft (payload, avionics plate) | `payload-standard` |
| The PCB design files, schematic changes, BOM, fab outputs | `avionics-plate` |
| Non-drone HAWK WORKS projects (ELeMEnt-Health trishaw, Skinner box, etc.) | That project's own repo when created; link it from the handbook |
| Program-wide history, naming, brand, custody, people, "where is X" | `hawkworks-handbook` |
| Brand assets, banner requests, naming questions | `hawkworks-handbook/assets/brand/` and its [brand guide](brand.md) |
| Raw unsorted dumps of old files | Planned `hawkworks-archive` repo; link from the curated repos |

## Suggested folders once files start arriving

Airframe class repositories have one folder per aircraft (for example `hw-60x/hw-600/`); put aircraft-specific folders inside that aircraft's folder, and class-wide notes in the repo root README. Other repositories start as a single README; when real material arrives, use predictable folders:

```
docs/          notes, reports, decisions, provenance
hardware/      CAD, drawings, KiCad projects, BOMs, fab outputs
hardware/kicad/  KiCad project(s) for electronics repos
firmware/      parameters, scripts, configs, source
photos/        images, with a short note on what/when/who
```

Keep originals untouched; add descriptions in a README or provenance file alongside them.

## Decisions

If you are making a choice that future students will ask "why?" about, write a short decision record in `docs/decisions/` using the format in [docs/decisions/README.md](decisions/README.md).

## If you are using Git directly

- Open a pull request rather than pushing straight to `main` for content changes, so corrections can be reviewed.
- Keep each pull request focused on one topic.
- Never commit passwords, keys, or personal data.

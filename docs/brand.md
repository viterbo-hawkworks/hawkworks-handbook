# HAWK WORKS Brand Guide

**Status:** Working guide for the `viterbo-hawkworks` organization (adopted 2026-12-25). It applies the [Viterbo University Brand Guidelines (03/2021)](https://www.viterbo.edu/sites/default/files/2021-03/ViterboBrandGuidelines2021_0.pdf) and its athletics logo rules to HAWK WORKS repositories, READMEs, and 3D viewers.

> **Interim use.** This organization is alumni-maintained and **not yet an official Viterbo University resource**. Viterbo University and V-Hawk marks are used to identify the HAWK WORKS program while the record is being recovered. Viterbo Marketing and Communications should review the branding as part of handover; see [Trademarks and permissions](#trademarks-and-permissions).

## Name and voice

- **Official name:** **HAWK WORKS** — two words, all capitals, with a space. Use it in prose, headings, captions, banners, and page titles.
- **Full name / acronym:** **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success (HAWK WORKS)**. Use the full expansion on first mention on major pages, then HAWK WORKS.
- **Code, URLs, and filenames:** keep lowercase — `viterbo-hawkworks`, `hawkworks-handbook`, `hawkworks-wordmark-white.svg`. Repository names do not change.
- **Not:** HawkWorks, HAWKWORKS, Hawk Works, or Hawkworks in new or edited prose. Keep those spellings only when quoting an old document or recording an earlier name.
- **HAWK WORKS is bigger than drones.** It is Viterbo's interdisciplinary innovation and capstone program and the brand under which Viterbo engineering projects are built. This GitHub organization is the home for **all HAWK WORKS project records** — the drone and avionics work, the ELeMEnt-Health trishaw, the Skinner box, and future projects. Do not call HAWK WORKS "the student drone program"; say "HAWK WORKS is Viterbo University's interdisciplinary innovation and capstone program" and describe the organization as the record of HAWK WORKS projects, of which the drone and avionics stream is one.
- **Voice:** bold, warm, forward-thinking, and plain-spoken. Viterbo's brand themes are Franciscan and spiritual, whole person, welcoming, and bold; HAWK WORKS communications should feel inspirational, friendly, and practical. Write so the next student can act on it. Say what is known, mark what is not with **TBC**, and avoid hype.

### The name in one paragraph

> The name began as a nickname from **Richard Harned**, a retired Viterbo engineering professor with a Navy test-pilot and engineering background, after Lockheed's **Skunk Works** — a small, autonomous team that moved quickly and built what had not been built before. At Viterbo, home of the **V-Hawks**, "Hawk" plus "Works" was the natural fit. The formal backronym, **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success**, came later. See [Name origin](name-origin.md).

## Color palette

The 2021 Viterbo Brand Guidelines define three primary colors, used in roughly even balance, and two secondary colors used sparingly. Viterbo Navy is the primary and preferred color for athletics and HAWK WORKS.

| Role | Color | Hex | RGB | PMS | Use |
|---|---|---|---|---|---|
| Primary | **Viterbo Red** | `#A51E36` | 165, 30, 54 | 201 | VITERBO wordmark on light backgrounds; accents, rules, emphasis on white |
| Primary | **Viterbo Navy** | `#1F2F5F` | 31, 47, 95 | 280 | Primary brand color; banners, mastheads, headings, links, buttons |
| Primary | **White** | `#FFFFFF` | 255, 255, 255 | — | Wordmark and body text on Navy; page surfaces |
| Secondary | **Gray (15% black)** | `#CCCCCC` | 220, 220, 220 | — | Structure, dividers, borders, quiet labels |
| Secondary | **Flood Blue** | `#74C4D6` | 116, 196, 214 | 630 | Thin rules, eyebrows on Navy, small highlights only |

Rules of thumb:

- Keep Navy as the dominant color. White text on Navy is the default dark surface; never set Viterbo Red text directly on Viterbo Navy or Navy text on Red.
- Red is an accent on white surfaces and the VITERBO wordmark on light backgrounds. On Navy, use white wordmarks with the full-color V-Hawk mascot (its white safety stroke keeps it readable).
- Flood Blue is a secondary color: thin accents and eyebrow text, never large fields.
- Do not introduce gradients or recolors inside the V-Hawk mascot or wordmark.

## Shape and angle

The angle of the "V" in the Viterbo icon is **55°** (with a 35° complement). Viterbo designs may use this angle to imply progress, change, and forward movement.

- Our banners, presentation covers, and diagrams use 55° diagonal panels and stripes, with a thin Flood Blue stripe and a Navy-to-darker-Navy gradient.
- The angle is a design option, not a requirement on every page. Technical drawings stay dimensionally honest — do not add decorative angles over CAD screenshots.

## Typography

The official Viterbo families are **Vista Sans** (body and headlines) and **Vista Slab** (display accents). Both are commercial fonts and are **not bundled** in these repositories.

| Purpose | Official guidance | What we use on GitHub / the web |
|---|---|---|
| Display headline | Vista Sans Black, all caps, tracking 60–80+ | Arial Bold / Arial Black fallback, all caps, slight positive tracking |
| Subhead / label | Vista Sans Bold or Medium, often all caps | Arial Bold, uppercase, tracked labels |
| Body | Vista Sans Book / Regular, 8–13 pt in print | System UI sans; normal sentence case |
| Formal accent | Vista Slab for display headlines | Use sparingly in print/PDF only; do not fake with a different slab |

If you have Vista Sans installed and are producing a PDF or slide deck, use it. In Markdown and the viewers, Arial is the approved alternate font in the Viterbo guidelines. Do not commit font files.

## HAWK WORKS marks

The original HAWK WORKS logos were created by **Jon Fortney** (alumnus, original HAWK WORKS logo designer) and follow the Viterbo Athletics logo layout and rules, using the official V-Hawk mascot. The assets in this organization are a digital reconstruction of that system for GitHub and the web.

### What is in each repository (`assets/brand/`)

| File | What it is | Background |
|---|---|---|
| `banner.png` | Repository banner: 1600 × 300 px (org hero is 1600 × 430) | Viterbo Navy, white type, Flood Blue accent, full-color V-Hawk |
| `hawkworks-lockup-color.png` | Primary stacked lockup: V-Hawk, VITERBO in Viterbo Red, HAWK WORKS in Viterbo Navy | White / light |
| `hawkworks-lockup-white.png` | Dark-background lockup: full-color V-Hawk with white safety stroke, VITERBO and HAWK WORKS in white | Viterbo Navy, black, dark gray |
| `hawkworks-wordmark-white.svg` | Horizontal masthead lockup for the 3D viewer (V-Hawk + HAWK WORKS + VITERBO UNIVERSITY) | Viterbo Navy masthead |
| `hawkworks-wordmark-color.svg` | Same horizontal lockup in Navy for light backgrounds | White / light |
| `hawkworks-favicon.svg` | Navy rounded-square icon with the V-Hawk mascot | Browser / app icon only |
| `hawkworks-mascot.png` | Official V-Hawk mascot with white safety stroke, facing right | Any approved lockup or stand-alone use where the V-Hawk brand is already established |
| `viterbo-university-logo.png` | Viterbo University stacked logo (red icon, Navy wordmark) | White / light |
| `viterbo-university-logo-white.png` | All-white Viterbo University stacked logo | Navy / dark backgrounds |

Canonical copies also live in the [`.github` organization profile assets](https://github.com/viterbo-hawkworks/.github/tree/main/profile/assets/brand). The handbook's `assets/brand/` is the reference kit for future repositories.

### How the lockup is built

- The **V-Hawk mascot is used unmodified** from the official Viterbo Athletics artwork in the 2021 Brand Guidelines (page 17–18), including its white safety stroke, always facing right.
- The **VITERBO wordmark** is taken unmodified from the official stacked athletics logo in the same document. On Navy, the one-color white version is used as allowed by the guidelines.
- **HAWK WORKS** is set below VITERBO in Arial Bold, centered and kept inside the width of the VITERBO wordmark, following the athletics stacked sport-specific layout ("V-Hawks" may be replaced by the sport/program name beneath "Viterbo", not extending past the V and O edges). This is the same pattern used for Athletics, Baseball, Track & Field, and other sport-specific marks in the guidelines.
- The **Viterbo University** lockup is used only as the University signature in footers and the brand guide. It is not combined with the V-Hawk into a single invented University logo.
- Normalize asset colors to the official hex values: Viterbo Red `#A51E36`, Viterbo Navy `#1F2F5F`, white `#FFFFFF`; the mascot keeps its official gray tones.

### Do

- Give the lockup generous clear space — at least the height of the "V" in VITERBO on every side.
- Use the color lockup on white/light backgrounds and the white-wordmark lockup on Viterbo Navy (or another approved dark background).
- Keep the V-Hawk facing right and at its original proportions.
- Use the favicon/mascot alone only where the V-HAWK / HAWK WORKS brand is already established (for example a browser tab or the stand-alone mascot on a banner).
- Put the HAWK WORKS banner at the top of a repository README and the Viterbo University signature in the footer.

### Don't

- Don't redraw, trace, recolor, stretch, rotate, crop, outline, add gradients to, or remove the white safety stroke from the V-Hawk mascot or the official Viterbo wordmark.
- Don't recreate the University's primary logo by rearranging pieces or placing the V-Hawk into the Viterbo circle icon.
- Don't use the **V icon** or **V-Hawk icon** (the "V" with the mascot head) with a wordmark — those secondary icons are never used with a wordmark.
- Don't set Viterbo Red and Viterbo Navy text directly on top of one another or place the lockup on a busy photo without guaranteed contrast.
- Don't use "Skunk Works" as a HAWK WORKS logo, lockup, or domain name. It is the name of Lockheed Martin's Advanced Development Programs and is used only to explain the nickname's origin.
- Don't present this organization as an official Viterbo University account or imply University endorsement before handover is complete.

## Repository README pattern

Every repository README opens with its `assets/brand/banner.png` and closes with the Viterbo University signature and a one-line program footer:

```markdown
<div align="center">
  <img src="assets/brand/banner.png" alt="HAWK WORKS — <repository title>" width="100%">
</div>

# <Repository title>

...content...

---

<p align="center">
  <img src="assets/brand/viterbo-university-logo.png#gh-light-mode-only" width="140" alt="Viterbo University">
  <img src="assets/brand/viterbo-university-logo-white.png#gh-dark-mode-only" width="140" alt="Viterbo University">
</p>
<p align="center">
  <sub><strong>HAWK WORKS</strong> · Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success<br>
  Viterbo University · La Crosse, Wisconsin · <a href="https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works">Program page</a> · <a href="https://github.com/viterbo-hawkworks/hawkworks-handbook">Handbook</a></p>
```

Banner eyebrows and subtitles follow the repository type:

- Airframe class repo: `HAWK WORKS · AIRFRAME CLASS`
- Individual aircraft unit folder inside a class repo: `HAWK WORKS · AIRCRAFT RECORD`
- Standards and references: `HAWK WORKS · ENGINEERING STANDARD` or `ENGINEERING REFERENCE`
- Other HAWK WORKS projects (trishaw, Skinner box, etc.): `HAWK WORKS · PROJECT RECORD`
- Program: `VITERBO UNIVERSITY · HAWK WORKS`

New project repositories follow the same banner and footer pattern with their own project title, and are added to the project-stream tables in the handbook README and [Where is everything](where-is-everything.md).

## 3D viewers

Both HAWK WORKS viewers use the shared `FortneyManufacturingLLC/hardware-viewer` with a per-manifest `brand` override. No viewer fork or custom CSS is carried in the HAWK WORKS repositories.

```json
"brand": {
  "wordmark": "assets/brand/hawkworks-wordmark-white.svg",
  "favicon": "assets/brand/hawkworks-favicon.svg",
  "wordmark_width": 260,
  "theme": {
    "primary": "#1f2f5f",
    "primary_dark": "#141f42",
    "primary_soft": "#e9edf4",
    "accent": "#a51e36",
    "masthead_top": "#2a4079",
    "masthead_bottom": "#18264d",
    "masthead_border": "#74c4d6",
    "stage": "#eef2f7"
  }
}
```

| Theme key | Viewer role | Viterbo value |
|---|---|---|
| `primary` | Headings, links, active view/layer buttons, primary buttons, spec values | Viterbo Navy `#1f2f5f` |
| `primary_dark` | Primary hover states, toasts | Deep Navy `#141f42` |
| `primary_soft` | Pale Navy tint | `#e9edf4` |
| `accent` | Kicker, heading emphasis, status dot, stage mark, inspector top rule, selection marker | Viterbo Red `#a51e36` |
| `masthead_top` / `masthead_bottom` | Masthead gradient above and below Navy | `#2a4079` / `#18264d` |
| `masthead_border` | Rule under the masthead | Flood Blue `#74c4d6` |
| `stage` | Canvas backdrop | `#eef2f7` |

The masthead uses the white lockup on Navy. Red appears only as an accent on white surfaces, never as text on the Navy masthead. After editing a manifest, rebuild both HTML outputs and refresh `docs/images/viewer-hero.png`; see each viewer's `docs/viewer.md`.

## Source notes and provenance

| Source | What it supports |
|---|---|
| [Viterbo Brand Guidelines, 03/2021](https://www.viterbo.edu/sites/default/files/2021-03/ViterboBrandGuidelines2021_0.pdf) | Colors (p. 11), typography (p. 12), Viterbo logo and 55° angle (pp. 3–8), athletics logos (pp. 17–23) |
| [Official HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works) | Official name, acronym, program summary, participation instructions, current projects |
| [Lumen: "Engineering capstone projects proving valuable for students and community"](https://lumen.viterbo.edu/1554/campuslife/engineering-capstone-projects-proving-valuable-for-students-and-community) (2024-03-07) | Richard Harned as HAWK WORKS co-founder and program projects |
| [Celebration of Faculty Scholarship abstract book (2021)](https://www.viterbo.edu/sites/default/files/2021-10/Abstract_book_2021_CoFS_Final-forPrint.pdf) | Dr. Emily Vanderfleet and Mr. Richard C. Harned listed with the HAWK WORKS poster |
| Jon Fortney (alumnus, original HAWK WORKS logo designer) | Original logo system, naming history, the athletics-mascot basis for HAWK WORKS marks |
| Official brand-guide PDF vector artwork | V-Hawk mascot, VITERBO wordmark, Viterbo University lockup used in `assets/brand/` |

## Trademarks and permissions

- **Viterbo University**, the Viterbo University logo, **V-Hawks**, **V-Hawk**, the V-Hawk mascot, and **HAWK WORKS** are trademarks of Viterbo University. They are used here to identify the HAWK WORKS program and its record. They are **not** licensed under any open license that may later be chosen for the repositories' own content.
- The Viterbo University [Resources and Downloads page](https://www.viterbo.edu/communications/resources-and-downloads) directs trademark permissions to Viterbo Marketing and Communications and says logos may not be altered. Before this organization is transferred to Viterbo, the University should confirm the HAWK WORKS lockup and repository use.
- **Skunk Works** is a Lockheed Martin trademark. HAWK WORKS is not affiliated with, sponsored by, or endorsed by Lockheed Martin.
- **Fortney Manufacturing LLC / FortneyMFG** names and marks belong to Fortney Manufacturing LLC. The shared hardware viewer is used through its public, unmodified, GPL-3.0-only code and documented `brand` override; its marks are not used in HAWK WORKS repositories.

## Checklist for a new repository

- [ ] `assets/brand/banner.png` at the top of the README; title and eyebrow follow this guide.
- [ ] Viterbo University signature and program footer at the bottom.
- [ ] Prose says **HAWK WORKS**, not HawkWorks/HAWKWORKS.
- [ ] Navy primary, Red accent, Flood Blue secondary only; 55° angles in graphics.
- [ ] Two viewer brand SVGs in `assets/brand/` and `brand` (including `theme`) in `viewer.json` if the repo has a 3D viewer.
- [ ] Brand assets are attributed to Viterbo University and not given an open-source license.
- [ ] Note whether the repo is live, stub, archived, or planned in the handbook's [Where is everything](where-is-everything.md), and add the project to the project-stream table in the handbook README if it is a new HAWK WORKS stream.

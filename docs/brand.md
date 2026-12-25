# HAWK WORKS Brand Guide

**Status:** working guide for the `viterbo-hawkworks` organization (adopted 2026-12-25). It applies the [Viterbo University Brand Guidelines (03/2021)](https://www.viterbo.edu/sites/default/files/2021-03/ViterboBrandGuidelines2021_0.pdf) and its athletics logo rules to HAWK WORKS repositories, READMEs, and 3D viewers.

> **Interim use.** This organization is alumni-maintained and not yet an official Viterbo University resource. Viterbo University and V-Hawk marks identify the HAWK WORKS program while the record is being recovered. Viterbo Marketing and Communications should review the branding at handover; see [Trademarks and permissions](#trademarks-and-permissions).

## Name and voice

- **Official name:** **HAWK WORKS**, two words, all capitals. Use it in prose, headings, captions, banners, and page titles.
- **Full name:** **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success (HAWK WORKS)**. Use the expansion on first mention on major pages, then HAWK WORKS.
- **Code and URLs:** lowercase `viterbo-hawkworks`, `hawkworks-handbook`, `hawkworks-wordmark-white.svg`. Repository names do not change.
- **Old spellings:** HawkWorks, HAWKWORKS, Hawk Works, and Hawkworks appear only in quotations or historical notes.
- **Scope:** HAWK WORKS is Viterbo's interdisciplinary innovation and capstone program and the brand under which Viterbo engineering projects are built. This organization holds records for all HAWK WORKS projects: the drone and avionics work, the ELeMEnt-Health trishaw, the Skinner box, and future projects. Do not call HAWK WORKS "the student drone program."
- **Voice:** plain, direct, and practical. Write so the next student can act on it. Mark unknowns with **TBC** and skip hype. Viterbo's brand themes are Franciscan and spiritual, whole person, welcoming, and bold; its written style is inspirational, friendly, and forward-thinking.

### The name in one paragraph

**Richard Harned**, a retired Viterbo engineering professor with a Navy test-pilot and engineering background, nicknamed the program after Lockheed's **Skunk Works**, a small team expected to move quickly and build new things. At Viterbo, home of the **V-Hawks**, "Hawk" plus "Works" stuck. The backronym came later. See [Name origin](name-origin.md).

## Color palette

The 2021 guidelines define three primary colors, used in roughly even balance, and two secondary colors, used sparingly. Viterbo Navy is the primary color for athletics and HAWK WORKS.

| Role | Color | Hex | RGB | PMS | Use |
|---|---|---|---|---|---|
| Primary | Viterbo Red | `#A51E36` | 165, 30, 54 | 201 | VITERBO wordmark on light backgrounds; accents and emphasis on white |
| Primary | Viterbo Navy | `#1F2F5F` | 31, 47, 95 | 280 | Primary brand color; banners, mastheads, headings, links, buttons |
| Primary | White | `#FFFFFF` | 255, 255, 255 | — | Wordmark and body text on Navy; page surfaces |
| Secondary | Gray (15% black) | `#CCCCCC` | 220, 220, 220 | — | Structure, dividers, borders, quiet labels |
| Secondary | Flood Blue | `#74C4D6` | 116, 196, 214 | 630 | Thin rules, eyebrows on Navy, small highlights |

- Keep Navy dominant. White text on Navy is the default dark surface. Never set Red text directly on Navy or Navy text on Red.
- Red is an accent on white surfaces and the VITERBO wordmark on light backgrounds. On Navy, use white wordmarks with the full-color V-Hawk mascot; its white safety stroke keeps it readable.
- Flood Blue is a secondary color: thin accents and eyebrow text, never large fields.
- Do not add gradients or recolors inside the V-Hawk mascot or wordmark.

## Shape and angle

The "V" in the Viterbo icon is **55°** (35° complement). Viterbo designs may use this angle for progress, change, and forward movement.

- Banners, covers, and diagrams use 55° diagonal panels and stripes, a thin Flood Blue stripe, and a Navy-to-darker-Navy gradient.
- The angle is optional, not required on every page. Keep technical drawings and CAD screenshots free of decorative overlays.

## Typography

The official families are **Vista Sans** (body and headlines) and **Vista Slab** (display accents). Both are commercial fonts and are not bundled here.

| Purpose | Official guidance | GitHub and web fallback |
|---|---|---|
| Display headline | Vista Sans Black, all caps, tracking 60–80+ | Arial Bold or Arial Black, all caps, slight positive tracking |
| Subhead or label | Vista Sans Bold or Medium, often all caps | Arial Bold, uppercase, tracked |
| Body | Vista Sans Book or Regular, 8–13 pt in print | System UI sans, sentence case |
| Formal accent | Vista Slab for display headlines | Print/PDF only; do not substitute another slab |

Use Vista Sans in PDFs and slide decks if installed. Arial is the approved alternate in the Viterbo guidelines. Do not commit font files.

## HAWK WORKS marks

**Jon Fortney** (alumnus) made the original HAWK WORKS logos, following the Viterbo Athletics stacked layout and using the official V-Hawk mascot. The files here are a digital reconstruction of that system for GitHub and the web.

### Repository brand kit (`assets/brand/`)

| File | What it is | Background |
|---|---|---|
| `banner.png` | Repository banner, 1600 × 300 px (org hero: 1600 × 430) | Viterbo Navy, white type, Flood Blue accent, full-color V-Hawk |
| `hawkworks-lockup-color.png` | Stacked lockup: V-Hawk, VITERBO in Red, HAWK WORKS in Navy | White / light |
| `hawkworks-lockup-white.png` | Full-color V-Hawk with white safety stroke, VITERBO and HAWK WORKS in white | Navy, black, dark gray |
| `hawkworks-wordmark-white.svg` | Horizontal viewer lockup: V-Hawk + HAWK WORKS + VITERBO UNIVERSITY | Navy masthead |
| `hawkworks-wordmark-color.svg` | Same horizontal lockup in Navy | White / light |
| `hawkworks-favicon.svg` | Navy rounded-square icon with the V-Hawk mascot | Browser / app icon only |
| `hawkworks-mascot.png` | Official V-Hawk mascot with white safety stroke, facing right | Stand-alone use where the V-Hawk brand is established |
| `viterbo-university-logo.png` | Viterbo University stacked logo, red icon and Navy wordmark | White / light |
| `viterbo-university-logo-white.png` | All-white Viterbo University stacked logo | Navy / dark |
| `hawkworks-avatar.png` | Square navy avatar with the V-Hawk mascot | Org profile picture |

Canonical copies live in [`.github/profile/assets/brand/`](https://github.com/viterbo-hawkworks/.github/tree/main/profile/assets/brand). The handbook's `assets/brand/` is the reference kit for new repositories.

### How the lockup is built

- **V-Hawk mascot:** unmodified from the official athletics artwork in the 2021 Brand Guidelines (pp. 17–18), including the white safety stroke, always facing right.
- **VITERBO wordmark:** unmodified from the official stacked athletics logo in the same document. On Navy, the one-color white version is used as the guidelines allow.
- **HAWK WORKS wordmark:** Arial Bold beneath VITERBO, centered inside the width of the VITERBO wordmark. This follows the sport-specific stacked layout in the guidelines: the program name sits under "Viterbo" and does not extend past the V and O edges.
- **Viterbo University signature:** used only in footers and this guide. Do not combine it with the V-Hawk into a new University logo.
- **Colors:** official hex values only. The mascot keeps its official gray tones.

### Do and don't

- Give the lockup clear space of at least the height of the "V" in VITERBO on every side.
- Use the color lockup on white or light backgrounds and the white-wordmark lockup on Navy or another approved dark background. Keep the V-Hawk facing right and at its original proportions.
- Use the favicon or mascot alone only where the HAWK WORKS / V-HAWK brand is already established, such as a browser tab or the mascot on a banner.
- Do not redraw, trace, recolor, stretch, rotate, crop, outline, add gradients to, or remove the white safety stroke from the V-Hawk mascot or the official Viterbo wordmark.
- Do not rebuild the University's primary logo by rearranging pieces or placing the V-Hawk inside the Viterbo circle icon.
- Do not use the V icon or V-Hawk icon with a wordmark; those secondary icons are never used with one.
- Do not set Red and Navy text directly on top of one another or put the lockup on a busy photo without guaranteed contrast.
- Do not use "Skunk Works" as a HAWK WORKS logo, lockup, or domain name. It is Lockheed Martin's name for its Advanced Development Programs and is referenced only to explain the nickname.
- Do not present this organization as an official Viterbo University account or imply University endorsement before handover.

## Repository README pattern

Every repository README opens with `assets/brand/banner.png` and closes with the Viterbo University signature and program footer:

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
</p>
```

Banner eyebrows by repository type:

- Airframe class repo: `HAWK WORKS · AIRFRAME CLASS`
- Aircraft unit folder: `HAWK WORKS · AIRCRAFT RECORD`
- Standards and references: `HAWK WORKS · ENGINEERING STANDARD` or `ENGINEERING REFERENCE`
- Other HAWK WORKS projects: `HAWK WORKS · PROJECT RECORD`
- Program: `VITERBO UNIVERSITY · HAWK WORKS`

New project repositories use the same banner and footer with their own title, and are added to the project-stream tables in the handbook README and [Where is everything](where-is-everything.md).

## 3D viewers

Both HAWK WORKS viewers use the shared `FortneyManufacturingLLC/hardware-viewer` with a per-manifest `brand` override. No viewer fork or custom CSS lives in the HAWK WORKS repos.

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
| `primary_dark` | Primary hover states, toasts | `#141f42` |
| `primary_soft` | Pale Navy tint | `#e9edf4` |
| `accent` | Kicker, heading emphasis, status dot, stage mark, inspector top rule, selection marker | Viterbo Red `#a51e36` |
| `masthead_top` / `masthead_bottom` | Masthead gradient above and below Navy | `#2a4079` / `#18264d` |
| `masthead_border` | Rule under the masthead | Flood Blue `#74c4d6` |
| `stage` | Canvas backdrop | `#eef2f7` |

The masthead uses the white lockup on Navy. Red appears only on white surfaces, never as text on the Navy masthead. After editing a manifest, rebuild both HTML outputs and refresh `docs/images/viewer-hero.png`; see each viewer's `docs/viewer.md`.

## Sources

| Source | What it supports |
|---|---|
| [Viterbo Brand Guidelines, 03/2021](https://www.viterbo.edu/sites/default/files/2021-03/ViterboBrandGuidelines2021_0.pdf) | Colors (p. 11), typography (p. 12), Viterbo logo and 55° angle (pp. 3–8), athletics logos (pp. 17–23) |
| [Official HAWK WORKS page](https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works) | Official name, acronym, program summary, participation, projects |
| [Lumen, 2024-03-07](https://lumen.viterbo.edu/1554/campuslife/engineering-capstone-projects-proving-valuable-for-students-and-community) | Richard Harned as co-founder; program projects |
| [Celebration of Faculty Scholarship abstract book, 2021](https://www.viterbo.edu/sites/default/files/2021-10/Abstract_book_2021_CoFS_Final-forPrint.pdf) | Dr. Emily Vanderfleet and Mr. Richard C. Harned listed with the HAWK WORKS poster |
| Jon Fortney (alumnus, original HAWK WORKS logo designer) | Original logo system, naming history, mascot basis |
| Brand-guide PDF vector artwork | V-Hawk mascot, VITERBO wordmark, Viterbo University lockup in `assets/brand/` |

## Trademarks and permissions

- **Viterbo University**, its logo, **V-Hawks**, **V-Hawk**, the V-Hawk mascot, and **HAWK WORKS** are Viterbo University trademarks. They identify the program and its record and are not licensed under any open license chosen for repository content.
- Viterbo's [Resources and Downloads page](https://www.viterbo.edu/communications/resources-and-downloads) directs trademark permissions to Viterbo Marketing and Communications and says logos may not be altered. Confirm the HAWK WORKS lockup and repository use before transferring the organization to Viterbo.
- **Skunk Works** is a Lockheed Martin trademark. HAWK WORKS is not affiliated with, sponsored by, or endorsed by Lockheed Martin.
- **Fortney Manufacturing LLC / FortneyMFG** names and marks belong to Fortney Manufacturing LLC. Its hardware viewer is used through unmodified GPL-3.0-only code and the documented `brand` override; its marks are not used in HAWK WORKS repositories.

## Checklist for a new repository

- [ ] `assets/brand/banner.png` at the top of the README; title and eyebrow follow this guide.
- [ ] Viterbo University signature and program footer at the bottom.
- [ ] Prose says **HAWK WORKS**, not HawkWorks/HAWKWORKS. No generic marketing filler; lead with the facts.
- [ ] Navy primary, Red accent, Flood Blue secondary only; 55° angles in graphics.
- [ ] Two viewer brand SVGs in `assets/brand/` and `brand` (with `theme`) in `viewer.json` if the repo has a 3D viewer.
- [ ] Brand assets are attributed to Viterbo University and not given an open-source license.
- [ ] Repo status recorded in [Where is everything](where-is-everything.md), and new project streams added to the handbook README.

# Naming

**Source note:** The program name, acronym, and official styling come from Viterbo University's HAWK WORKS page and the Viterbo Brand Guidelines (2021). The aircraft designation rule is as stated by Jon Fortney (alumnus) on 2026-12-25. The decoding of individual designations into prop count / class / unit follows that rule plus what is known about each aircraft; entries marked **[TBC]** need confirmation from original records. See [Provenance](provenance.md).

## The program name

- **Official name:** **HAWK WORKS** — two words, all capitals, with a space. This is the University's styling and the style used across these repositories.
- **Full name / acronym:** **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success (HAWK WORKS)**.
- **Origin:** a nickname from Richard Harned, inspired by Lockheed's Skunk Works and Viterbo's V-Hawks; the backronym came later. See [Name origin](name-origin.md).
- **Earlier / informal spellings:** `HawkWorks`, `HAWKWORKS`, and `Hawk Works` appear in older material and in the original 2026-12-25 drafts of these repositories. Treat them as historical spellings; do not use them in new prose.
- **Code and URLs:** the GitHub organization is `viterbo-hawkworks` and repository names are lowercase (`hawkworks-handbook`, `hw-60x`, `payload-standard`). Lowercase is for machine identifiers, not prose.
- **"Hawks" and "V-Hawks":** Viterbo's athletics teams are the **V-Hawks** (always hyphenated, capital H). The mascot is **Vic the V-Hawk**; V-Hawk is always hyphenated and capitalized. Do not call the engineering program "the Hawks" as a substitute for HAWK WORKS.
- **"Skunk Works":** Lockheed Martin's official pseudonym for its Advanced Development Programs. Use it only to explain the nickname's origin; it is not part of the HAWK WORKS name.

## Aircraft designation rule

HAWK WORKS aircraft designations use **`HW-`** (for HAWK WORKS) followed by **three digits**:

```
HW-xyz
   | | |
   | | +-- third digit: unit number within the class (0 = first)
   | +---- second digit: airframe class
   +------ first digit: propeller count / propulsion configuration
```

In plain words, as originally given:

> "HW for HAWK WORKS, first digit is prop number, second digit is airframe class, third digit is number in that class."

So a designation reads **`HW-<props><class><unit>`**.

### Worked examples

| Designation | Props | Class | Unit in class | Reading |
|---|---|---|---|---|
| HW-400 | 4 | 0 | 0 | Quadcopter, class 0, first unit |
| HW-401 | 4 | 0 | 1 | Quadcopter, class 0, second unit |
| HW-600 | 6 | 0 | 0 | Hexacopter, class 0, first unit |
| HW-601 | 6 | 0 | 1 | Hexacopter, class 0, second unit (twin of HW-600) |
| HW-602 | 6 | 0 | 2 | Hexacopter, class 0, third unit — never built |
| HW-610 | 6 | 1 | 0 | Hexacopter, class 1, first unit — third-year team build |
| HW-620 | 6 | 2 | 0 | Hexacopter, class 2, first unit — third-year team build |
| HW-630 | 6 | 3 | 0 | Hexacopter, class 3, first unit — third-year team build |
| HW-800 | 8 | 0 | 0 | Octocopter, class 0, first unit |

Whether "first digit = prop number" means literally the number of propellers (as assumed above) or something like a propulsion-class code is **[TBC]** — the known aircraft are consistent with literal prop counts (4, 6, 8).

## What "airframe class" means

**[TBC]** The second digit clearly separates groups of aircraft (for example, the three third-year teams ended up as HW-610, HW-620, and HW-630 — one class each), but what physically or organizationally defines a class (size, endurance target, layout, team, mission) has not been recorded yet. Common designs stayed in class 0 (HW-600, HW-601, HW-602; HW-400, HW-401; HW-800).

## Airframe class repositories

Each airframe class gets one GitHub repository, named with `x` in the unit position: `hw-<props><class>x`. Individual aircraft live in folders inside the class repo, named with the full designation, so a class can hold more than one unit without a new repo.

| Repo | Class | Unit folders |
|---|---|---|
| [`hw-40x`](https://github.com/viterbo-hawkworks/hw-40x) | 4-prop class 0 | `hw-400/`, `hw-401/` |
| [`hw-60x`](https://github.com/viterbo-hawkworks/hw-60x) | 6-prop class 0 | `hw-600/`, `hw-601/`, `hw-602/` |
| [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x) | 6-prop class 1 | `hw-610/` |
| [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x) | 6-prop class 2 | `hw-620/` |
| [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x) | 6-prop class 3 | `hw-630/` |
| [`hw-80x`](https://github.com/viterbo-hawkworks/hw-80x) | 8-prop class 0 | `hw-800/` |

An individual aircraft can be split into its own repo later if it grows enough material to justify it. The old per-aircraft stub repos are archived and redirect to these class repos. See [ADR 0003](decisions/0003-one-repo-per-airframe-class.md).

## Earlier names

- **AV-500** — one possible earlier designation used before `HW` numbering settled. Exact aircraft, meaning, and whether it was ever official: **[TBC]**.

## Rules of thumb for new documentation

- Write **HAWK WORKS** in prose and in headings. Write `viterbo-hawkworks` only for the GitHub organization or URLs.
- Write aircraft designations with the hyphen and uppercase: `HW-610`, not `hw610` or `HW610`. Repositories are lowercase with an `x` in the unit position (class repo `hw-61x`); unit folders use the full lowercase designation (`hw-610/`).
- When a designation or name is uncertain, write it with a question mark and record the uncertainty in the relevant repository rather than guessing.
- New aircraft should not invent a number until the class definition is recovered — see [Open questions](open-questions.md).
- Brand naming, colors, and logo rules are in the [brand guide](brand.md).

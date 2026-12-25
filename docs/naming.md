# Naming

**Source note:** The naming rule below is as stated by Jon Fortney (alumnus) on 2026-12-25. The decoding of individual designations into prop count / class / unit follows that rule plus what is known about each aircraft; entries marked **[TBC]** need confirmation from original records. See [Provenance](provenance.md).

## The rule

HawkWorks aircraft designations use **`HW-`** (for HawkWorks) followed by **three digits**:

```
HW-xyz
   | | |
   | | +-- third digit: unit number within the class (0 = first)
   | +---- second digit: airframe class
   +------ first digit: propeller count / propulsion configuration
```

In plain words, as originally given:

> "HW for hawkworks, first digit is prop number, second digit is airframe class, third digit is number in that class."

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

## Earlier names

- **AV-500** — one possible earlier designation used before `HW` numbering settled. Exact aircraft, meaning, and whether it was ever official: **[TBC]**.
- The program name appears written as **HAWKWORKS**, **HawkWorks**, or similar; this organization uses **HawkWorks** in prose and lowercase `viterbo-hawkworks` in URLs.

## Rules of thumb for new documentation

- Write designations with the hyphen and uppercase: `HW-610`, not `hw610` or `HW610` (repository names are lowercase: `hw-610`).
- When a designation is uncertain, write it with a question mark and record the uncertainty in the relevant repository rather than guessing.
- New aircraft should not invent a number until the class definition is recovered — see [Open questions](open-questions.md).

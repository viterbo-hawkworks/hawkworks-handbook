# 0003 — One repository per airframe class, not per aircraft

- **Date:** 2026-12-25
- **Status:** Accepted
- **Deciders:** Jon Fortney (alumnus, interim custodian)

## Context

The first version of the organization created a separate stub repository for every aircraft designation (`hw-400`, `hw-401`, `hw-600`, `hw-601`, `hw-602`, `hw-610`, `hw-620`, `hw-630`, `hw-800`). All nine are README-only stubs created from alumni recollection on 2026-12-25.

That is more repositories than the material justifies. Classes with more than one unit — 4-prop class 0 (HW-400, HW-401) and 6-prop class 0 (HW-600, HW-601, HW-602) — do not need a repo per unit, and a future second unit in class 1, 2, or 3 would otherwise force another repo. At the same time, the three third-year teams are separate airframe classes, so their records should not be merged together.

## Decision

1. Use **one repository per airframe class**, named with `x` in the unit position: `hw-<props><class>x`.
   - `hw-40x`: 4-prop class 0 (HW-400, HW-401)
   - `hw-60x`: 6-prop class 0 (HW-600, HW-601, HW-602)
   - `hw-61x`: 6-prop class 1 (HW-610)
   - `hw-62x`: 6-prop class 2 (HW-620)
   - `hw-63x`: 6-prop class 3 (HW-630)
   - `hw-80x`: 8-prop class 0 (HW-800)
2. Put each aircraft in its own **unit folder** at the class repo root, named with its full lowercase designation (`hw-610/`, `hw-600/`, etc.). Unit folders hold the aircraft's README, assets, and future `docs/`, `hardware/`, `firmware/`, `photos/`.
3. Archive the old per-aircraft stub repos and leave a redirect README pointing to the class repo and the unit folder. Keep the redirect and its banner; do not delete the history.
4. An individual aircraft can still be split into its own repo later if it grows enough material to justify it.

## Consequences

- Six airframe repos instead of nine, and all current and future units fit into an existing class repo.
- Links to old per-aircraft repos redirect to archived pages, so the handbook, `.github` profile and other repos point directly at the class repo/unit folder.
- `hw-61x`, `hw-62x` and `hw-63x` are class-named even though each has only one known unit today.
- The class repos carry the shared brand kit; each unit folder keeps its own aircraft banner and brand kit so its README stays self-contained.

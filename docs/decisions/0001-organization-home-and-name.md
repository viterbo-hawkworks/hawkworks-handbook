# 0001 — Create the Viterbo HAWK WORKS GitHub organization as an interim, low-friction home

- **Date:** 2026-12-25
- **Status:** Accepted
- **Deciders:** Jon Fortney (alumnus, interim custodian)

## Context

HAWK WORKS projects have been hard to continue because the next cohort cannot find what exists, what state it is in, or why past decisions were made. There was no shared GitHub home for the program. Some past students are working on HAWK WORKS projects again, including reviving an earlier one.

There is not yet a known Viterbo GitHub account or faculty sponsor to own the organization, and waiting for the university risks the work never starting. GitHub also has no single "transfer organization" action for free/team orgs, so the organization should be structured so that handover to Viterbo is cheap whenever it happens.

## Decision

1. Create a GitHub organization named **`viterbo-hawkworks`** (the name `hawkworks` was already taken by an unrelated GitHub user) on the free plan, owned initially by Jon Fortney's GitHub account (`jon-fortneyengineering`).
2. Make the documentation repositories **public**, so anyone can read them and future students can find them.
3. Structure the org as small, single-purpose repositories: a front door (`.github`), this handbook, one repo per airframe, one per standard, and one for the avionics plate PCB. *(2026-12-25: amended by [ADR 0003](0003-one-repo-per-airframe-class.md) — airframes are now grouped one repo per airframe class, with unit folders inside.)*
4. Keep the handover cheap:
   - no org-level secrets, org-level projects, GitHub Apps, custom Pages domains, or Packages;
   - every repository self-contained with its own README and provenance;
   - ownership and handover instructions written down in `OWNERSHIP.md`.
5. Do **not** choose a license yet; decide with Viterbo and contributors.
6. Mark all reconstructed content as unverified (`TBC`) rather than inventing details.

## Consequences

- Students and alumni can start using the repositories and adding information immediately.
- The organization is not an official Viterbo University resource until Viterbo accepts ownership/custody; the org description and `OWNERSHIP.md` state this.
- Handover to Viterbo can be done by adding a Viterbo owner (always possible), adding the org to a Viterbo Enterprise (if Viterbo has GitHub Enterprise Cloud and does not use Enterprise Managed Users), or transferring repositories one by one (always possible).
- If Viterbo IT later uses Enterprise Managed Users, organization-level "adoption" may be harder than plain repository transfers — but repository transfers still work, and the self-contained repo design was chosen partly for that case.

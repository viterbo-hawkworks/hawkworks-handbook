# Ownership and Handover

**Interim custodian:** Jon Fortney ([@jon-fortneyengineering](https://github.com/jon-fortneyengineering))
**Intended home:** Viterbo University (HAWK WORKS program)
**Created:** 2026-12-25

This GitHub organization (`viterbo-hawkworks`) was created by an alumnus so the HAWK WORKS project record would not depend on one person's memory or hard drive. It is **not yet an official Viterbo University repository** and has no formal relationship with the university at this time. HAWK WORKS is Viterbo University's interdisciplinary innovation and capstone program; this organization is its project record, starting with the drone and avionics stream.

## What we want to happen

Viterbo (a faculty advisor, the HAWK WORKS program, or university IT) takes ownership of this organization and its repositories, with as little friction as possible. Until then Jon acts as interim custodian and will add Viterbo people as owners or maintainers as soon as they are identified.

## How handover works on GitHub

GitHub does not offer a single "transfer this organization" button for free or team-plan orgs. The practical options, in order of preference:

1. **Add Viterbo as an organization owner (works regardless of Viterbo's GitHub plan).**
   - Jon adds Viterbo's chosen GitHub account as an **owner** of `viterbo-hawkworks`.
   - Once Viterbo is comfortable, Jon is removed as an owner (or stays on as a maintainer if useful).
   - The organization keeps its name, URL, repositories, issues, and history.

2. **Bring the organization into a Viterbo GitHub Enterprise (if Viterbo has GitHub Enterprise Cloud).**
   - An enterprise owner at Viterbo can invite an existing organization into their enterprise; an organization owner here approves it.
   - The org then sits under Viterbo's enterprise with its billing, policies, and SSO, at the same URLs.
   - Note: this path may not be available if Viterbo uses Enterprise Managed Users; check with Viterbo IT.

3. **Transfer repositories individually (always works).**
   - Each repository is transferred to an organization Viterbo owns.
   - Issues, pull requests, releases, wiki, commit history, settings, secrets, webhooks, and LFS move; old URLs redirect.
   - Organization-level settings, team access, custom Pages domains, and org-level secrets would need to be recreated in the destination. This is why we avoid relying on org-level only features.

## What was deliberately kept simple so handover stays cheap

- Free organization plan, public repositories.
- No org-level secrets, org-level project boards, GitHub Apps, custom Pages domains, or Packages that would break on a repo-level transfer.
- Every repository is self-contained: its README, provenance, and links work even if moved alone.
- The organization name (`viterbo-hawkworks`) was chosen to be the name Viterbo would want to keep. (`hawkworks` was already taken by an unrelated GitHub user.)
- An organization-level profile repo (`.github`) holds the front page.

## Licensing and content ownership

- No license has been selected yet. The content is a mix of alumni recollection and (eventually) student work created at Viterbo, so the license should be chosen with Viterbo and, where needed, the original contributors.
- Suggested starting point for discussion (not a decision): open licenses for written documentation and hardware design files once the owners agree.
- Design files, reports, and photos contributed later should record who created them and under what permissions they are posted.
- **Brand assets are separate from content licensing.** The Viterbo University name, V-Hawk mascot, University logos, and the HAWK WORKS name are Viterbo University trademarks. The repository brand kit reconstructs the HAWK WORKS lockup from the 2021 Viterbo Brand Guidelines for this interim record; it is not offered under an open license and should be reviewed by Viterbo Marketing and Communications before handover. See [`docs/brand.md`](docs/brand.md).

## What Viterbo needs to do

- Tell us who the maintainer/owner account(s) should be (faculty advisor, program account, or IT-managed org).
- Say whether Viterbo IT wants to bring the org under a university GitHub Enterprise.
- Decide the licensing/notice policy for student work.
- Review and approve (or replace) the HAWK WORKS repository brand assets and confirm the use of Viterbo and V-Hawk marks.
- Keep this file updated when ownership changes.

## Contact

Open an issue in any repository in this organization, or contact Jon Fortney at the email on his GitHub profile.

# 0002 — Adopt the Viterbo HAWK WORKS identity across repositories, READMEs and 3D viewers

- **Date:** 2026-12-25
- **Status:** Accepted
- **Deciders:** Jon Fortney (HAWK WORKS alumnus, original HAWK WORKS logo designer, interim org custodian)

## Context

The repositories were created quickly as a recovery record, with plain READMEs and two 3D viewers using a first-party diamond wordmark. That did not reflect the program's real identity:

- Viterbo University's official styling is **HAWK WORKS** (two words, capitals), expanded as **Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success**.
- HAWK WORKS is the University's interdisciplinary innovation and capstone program. The drone and avionics projects in this organization are one project stream within it, not the whole program.
- Jon Fortney made the original HAWK WORKS logos following the Viterbo Athletics logo layout and using the official V-Hawk mascot. The earlier repository wordmark (a diamond echoing the Avionics Plate) was a placeholder, not that logo.
- Viterbo's [2021 Brand Guidelines](https://www.viterbo.edu/sites/default/files/2021-03/ViterboBrandGuidelines2021_0.pdf) define the colors, typography, 55° angle, Viterbo University signature, V-Hawk mascot, and athletics lockup rules. Those rules ask that the mascot never be altered, always face right, and that sport/program-specific stacked wordmarks sit beneath "Viterbo" within the width of the V and O.

## Decision

1. **Name and scope.** Use **HAWK WORKS** in prose across the organization; describe it as Viterbo University's interdisciplinary innovation and capstone program and this organization as the home for HAWK WORKS project records, beginning with the drone and avionics stream and open to every other HAWK WORKS project (ELeMEnt-Health trishaw, Skinner box, and future work). Lowercase `viterbo-hawkworks` remains the organization/repo namespace.
2. **Program story.** Add the official acronym, program summary, participation instructions, and the name-origin story (Richard Harned, Skunk Works, V-Hawks, the later backronym) to the organization profile and handbook, with sources and TBC markers where the record is recollection.
3. **Visual identity.** Apply the 2021 Viterbo palette (Viterbo Red `#A51E36`, Viterbo Navy `#1F2F5F`, white; Gray `#CCCCCC` and Flood Blue `#74C4D6` sparingly), the 55° angle in banner graphics, and Arial fallback typography (Vista Sans is not bundled). Build the HAWK WORKS lockup from the official V-Hawk mascot and VITERBO wordmark extracted from the 2021 guidelines, with **HAWK WORKS** typeset beneath VITERBO inside the wordmark width. Keep the mascot unmodified, facing right, with its white safety stroke.
4. **Every repository gets the same pattern.** `assets/brand/banner.png` at the top of each README, the Viterbo University signature and HAWK WORKS footer at the bottom, and a shared `assets/brand/` kit with color/white lockups, mascot, favicon, and University signatures. The [brand guide](../brand.md) is the reference.
5. **3D viewers use the shared viewer's brand override.** Extend the upstream `FortneyManufacturingLLC/hardware-viewer` manifest `brand` object with optional `wordmark_width` and `theme` colours, then set them in each `viewer.json` so the masthead, headings, accents, and stage follow Viterbo Navy/Red. No viewer fork is created in the HAWK WORKS repositories.
6. **Respect the marks.** Viterbo University, V-Hawk, and HAWK WORKS names and logos remain Viterbo University trademarks, separate from any content license. The organization is still an interim, alumni-maintained record; Viterbo Marketing and Communications should review the lockup and use at handover. `Skunk Works` is named only as the nickname's origin and is not used as HAWK WORKS branding.
7. **Refresh the live viewers.** Rebuild both viewer HTML outputs and screenshots from the updated manifests, and update repository descriptions and topics to match.

## Consequences

- The organization immediately reads as Viterbo's HAWK WORKS program rather than a generic engineering archive; students and alumni can recognize it and find the official program page.
- The old diamond wordmark and docs/assets/hawkw-*.svg files are retired. Anything that linked to them directly needs the new `assets/brand/` paths.
- Viewer theming depends on the upstream `brand.theme` feature; it must be merged/pushed to `hardware-viewer` before the HAWK WORKS Pages workflows rebuild, or the Pages build will reject the manifests.
- Brand assets are more complete but carry trademark obligations. They are documented as Viterbo University marks, not open-licensed project art.
- Branding does not resolve the underlying historical gaps: the original logo files, official University review, and full program records are still TBC in [Where is everything](../where-is-everything.md) and [Open questions](../open-questions.md).

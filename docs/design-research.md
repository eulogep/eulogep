# Design research — 2026-12-11

## Scope
Improve the profile as an exhibition of real products, not a generic developer CV. Keep private source private; only selected presentation assets are exposed. Work on the existing review branch.

## Reference scan
- https://github.com/abhisheknaiidu/awesome-github-profile-readme — curated profile collection, CC0-1.0 for collection (not blanket license for linked profiles).
- https://github.com/Jenesyx/pretty-github — editorial layouts and locally generated assets; inspiration only, license not audited.
- https://github.com/brunosimon/folio-2025 — immersive portfolio; MIT code license (asset rights separate). Adapt principle of exploration, do not copy assets.
- https://simonwillison.net/2020/jul/10/self-updating-profile-readme/ — self-updating profile; future automation pattern.
- https://github.com/lowlighter/metrics — technical data visualizations; evaluate maintenance and token scope before adoption.
- https://docs.github.com/en/account-and-profile/concepts/personal-profile — GitHub native Markdown, images and GIF support.

## Decision
Use a custom technical schematic and a product exhibition with real screenshots. Prefer repo-local artwork and simple links; no external widget runtime, copied template code or new package dependencies. Preserve individual product identities. Distinguish screenshots, brand artwork and illustrative product journeys.

## Evidence
MatchCV screenshot inspected visually; public screenshot paths fetched successfully for C-Tech Archives, Engineer Learning OS and MJTV. BISO and Residence Hub presentation SVGs retrieved from project documentation, checked for script/foreignObject/external URL patterns, not live UI captures. No source code or internal configuration transferred.

## Verification and remaining work
Read README after update; verify removal of dominant Arcade image and presence of all six gallery entries. GitHub browser rendering, dark/light modes, mobile layout, demo availability and actual live screenshots of the remaining products are not yet verified. Public repo inventory is a snapshot, not an original-product count. No merge or deployment without human approval.

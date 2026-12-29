---
id: animation.pipeline.asset-handoff.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.pipeline.asset-handoff
translation_status: ai_edited
title: 'Asset Handoff: Names, Versions, Cache'
summary: Handoff states names, versions, cache, and dependencies. Miss one and the
 next person rebuilds.
slug: asset-handoff
aliases:
- asset-handoff
canonical_site: animation
canonical_path: /en/article/asset-handoff/
status: published
diagram: /images/diagrams/en/asset-handoff.svg
diagram_alt: 'Structure diagram for Asset Handoff: Names, Versions, Cache.'
diagram_caption: 'Follow the arrows for Asset Handoff: Names, Versions, Cache: begin with Name assets project_asset_version; move on to Deliver to a shared drive with a dependency list and cache path.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.blockout, animation.deep.deep-2d-layer-depth, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S63
- S59
- S63
content_type: practical-guide
formats: ["animation-comic"]
stages: ["keyframes"]
---
<p>A handoff must open on someone else&#x27;s machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use "final final" as a version.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="asset-handoff-core">
 <img src="/images/diagrams/en/asset-handoff.svg" alt="Structure diagram for Asset Handoff: Names, Versions, Cache.">
 <figcaption>Follow the arrows for Asset Handoff: Names, Versions, Cache: begin with Name assets project_asset_version; move on to Deliver to a shared drive with a dependency list and cache path.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-asset-handoff-deep-check">
 <img src="/images/diagrams/en/animation-asset-handoff-check-en.svg" width="1280" height="720" alt="Asset Handoff: Names, Versions, Cache three-step field check diagram">
</figure>

## What the rig needs
<p><strong>Handoff states names, versions, cache, and dependencies. Miss one and the next person rebuilds.</strong></p>

<p><strong>Names, versions and paths must open on their own</strong></p>
<p>A handoff must open on someone else's machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use "final final" as a version.</p><p>Give each asset one line: who made it, what it is for, what it depends on, which version is current. The receiver should rebuild from the note without asking you.</p>

## Scope and limits

<p>A handoff is not zipping the entire project. Deliver only assets and caches for the current shot; archive old versions, or the package becomes too big to touch.</p>
<ul><li>Do not leave assets on a personal desktop; the next person cannot find them</li></ul>

## How to do it

<ol><li>Name assets project_asset_version.</li><li>Deliver to a shared drive with a dependency list and cache path.</li><li>Have the next person open it once before taking over.</li></ol>

## Worked example

<p>Illustrative pass for "Asset Handoff: Names, Versions, Cache": first Name assets project_asset_version; next Deliver to a shared drive with a dependency list and cache path; finally Have the next person open it once before taking over. Inspect the output against this pass signal: Asset names include project, asset, and version and sort cleanly. Fix the source step for "Asset Handoff: Names, Versions, Cache" if the signal fails.</p>

## Reusable output

<a href="../../assets/templates/asset-handoff-record.en.md" download>Download the Asset Handoff: Names, Versions, Cache work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Asset names include project, asset, and version and sort cleanly. | Pass / fail, with date |
| Check 2 | The shared drive holds a dependency list and cache path. | Pass / fail, with date |
| Check 3 | The next person opens the asset from the list without asking the original artist. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Names, versions and paths must open on their own" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check terminology and method against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->

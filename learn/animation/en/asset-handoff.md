---
id: animation.pipeline.asset-handoff.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.pipeline.asset-handoff
translation_status: reviewed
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
diagram_caption: Watch "Name assets project_asset_version." and "Deliver to a shared
  drive with a dependency"; judge whether the speed split between foreground, midground
  and background reads in one move.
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
---
<!-- DEEP_DIVE_START -->
<p>A handoff must open on someone else&#x27;s machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use "final final" as a version.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="asset-handoff-core">
  <img src="/images/diagrams/en/asset-handoff.svg" alt="Structure diagram for Asset Handoff: Names, Versions, Cache.">
  <figcaption>Watch "Name assets project_asset_version." and "Deliver to a shared drive with a dependency"; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-asset-handoff-deep-check">
  <img src="/images/diagrams/en/animation-asset-handoff-check-en.svg" width="1280" height="720" alt="Asset Handoff: Names, Versions, Cache three-step field check diagram">
  <figcaption>Compare these three checks before starting: Name assets project_asset_version; Deliver to a shared drive with a dependency…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:A handoff must open on someone else's machine without you: relative texture paths, versioned caches, filenames with scene and date

Conclusion:Handoff states names, versions, cache, and dependencies. Miss one and the next person rebuilds.

<p><strong>Names, versions and paths must open on their own</strong></p>
<p>A handoff must open on someone else's machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use "final final" as a version.</p><p>Give each asset one line: who made it, what it is for, what it depends on, which version is current. The receiver should rebuild from the note without asking you.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Name assets project_asset_version and deliver to a shared drive with a dependency list and cache path | A handoff is not zipping the entire project. Deliver only assets and caches for the current shot; archive old versions, or the package becomes too big to touch |
| Field conditions | Field practice: Name assets project_asset_version and deliver to a shared drive with a dependency list and cache path | Do not leave assets on a personal desktop; the next person cannot find them |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>A handoff is not zipping the entire project. Deliver only assets and caches for the current shot; archive old versions, or the package becomes too big to touch.</p>

## Do this

<p>Name assets project_asset_version and deliver to a shared drive with a dependency list and cache path. The next person runs it once before starting.</p>

<p>Asset handoff states naming, version, cache, and dependencies; miss one and the next person rebuilds.</p><ol><li>Name assets project_asset_version.</li><li>Deliver to a shared drive with a dependency list and cache path.</li><li>Have the next person open it once before taking over.</li></ol>

## Worked example

Conditions: Handoff states names

| Step | Operation | Observable result |
|---|---|---|
| 1 | Name assets project_asset_version | Asset names include project, asset, and version and sort cleanly. |
| 2 | Deliver to a shared drive with a dependency list and cache path | The shared drive holds a dependency list and cache path. |
| 3 | Have the next person open it once before taking over | The next person opens the asset from the list without asking the original artist |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: 3 layers exported as 6 files at 24 fps for 5 shots; check 2 versions before handoff.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| A handoff is not zipping the entire project. | Name assets project_asset_version. | Deliver to a shared drive with a dependency list and cache path | Asset names include project, asset, and version and sort cleanly. |
| Do not leave assets on a personal desktop; the next person cannot find them | Have the next person open it once before taking over. | Check 1 is only staged ("Asset names include project, asset, and version and sort cleanly | The shared drive holds a dependency list and cache path. |
| Handoff states names | A handoff must open on someone else's machine without you: relative texture paths, versioned caches, filenames with scene and date | Do not leave assets on a personal desktop; the next person cannot find them | The next person opens the asset from the list without asking the original artist |

## Failure and fix

<p>Do not leave assets on a personal desktop; the next person cannot find them.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Asset names include project, asset, and version and sort cleanly"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The shared drive holds a dependency list and cache path"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not leave assets on a personal desktop; the next person cannot find them.</li></ul>

## Reusable output

<a href="../../assets/templates/asset-handoff-record.en.md" download>Download the Asset Handoff: Names, Versions, Cache work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A handoff is not zipping the entire project.", with "Name assets project_asset_version." as the first action and "Asset names include project, asset, and version and sort cleanly." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Name assets project_asset_version.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Asset names include project, asset, and version and sort cleanly.</li><li><strong>2.</strong> The shared drive holds a dependency list and cache path.</li><li><strong>3.</strong> The next person opens the asset from the list without asking the original artist.</li></ul>

<ul><li>Asset names include project, asset, and version and sort cleanly.</li><li>The shared drive holds a dependency list and cache path.</li><li>The next person opens the asset from the list without asking the original artist.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong>Condition: an asset folder to hand to the next person. Action: write one line stating author, purpose, dependencies and current version. Pass signal: the next person can open it alone and name the current version. Failure: a missing dependency or version forces a full rebuild. Next: fill in the dependency and version fields before handoff.</p>



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-urethral-stunt" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-urethral-stunt-800.webp" alt="Licensed stock context photo related to Asset Handoff: Names, Versions, Cache (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Asset Handoff: Names, Versions, Cache. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-27" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-27-800.webp" alt="Licensed stock context photo related to Asset Handoff: Names, Versions, Cache (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Asset Handoff: Names, Versions, Cache. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [A Scene Has No Change](https://tvcn.org/en/article/method-scene-boring/) upstream, [Asset management: structure, proxies, versions](https://post.tvcn.org/en/article/deep-asset-management/) downstream and [Layout: Camera and Asset Handoff](https://animation.tvcn.org/en/article/layout/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Names, versions and paths must open on their own" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->


---
id: post.editing.versioning.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.versioning
translation_status: reviewed
title: 'Versioning: Never Name It Final'
summary: Name versions by date, platform, duration, and change reason. Never 'final
  final.'
slug: versioning
aliases:
- versioning
canonical_site: post
canonical_path: /en/article/versioning/
status: published
diagram: /images/diagrams/en/versioning.svg
diagram_alt: 'Structure diagram for Versioning: Never Name It Final.'
diagram_caption: Watch "Name files date_platform_duration_v3, e.g. 20261122_web_60s_v3."
  and "Log what changed, why, and who approved it."; judge whether removing one shot
  makes the scene faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.vfx-composite, post.delivery.archive, shoot.camera.composition]
depth: deep
deep_minutes: 5
source_kind: sourced
sources:
- S34
- S60
- S30

---
<p>Use v001, v002, never "final" or "final2." Every export gets one line: which scene, which shot, why. Without a note, a version number is just a number.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="versioning-core">
  <img src="/images/diagrams/en/versioning.svg" alt="Structure diagram for Versioning: Never Name It Final.">
  <figcaption>Watch "Name files date_platform_duration_v3, e.g. 20261122_web_60s_v3." and "Log what changed, why, and who approved it."; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-asset-management-core">
  <img src="/images/diagrams/en/deep-asset-management.svg" width="1280" height="720" alt="Comparison diagram of Versioning: Never Name It Final and Asset management: structure, proxies, versions.">
  <figcaption>Compare <a href="https://post.tvcn.org/en/article/deep-asset-management/">Asset management: structure, proxies, versions</a>: see how structure, proxies and versions are separated, then verify here that your file names carry date, platform, duration and change reason; "final" alone does not count.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Keep current and previous in the working folder, archive older ones

Conclusion:Name versions by date, platform, duration, and change reason. Never 'final final.'

<p><strong>Version numbers only go up, with a change note</strong></p>
<p>Keep current and previous in the working folder, archive older ones. State which version is the master at delivery so the client opens the right file.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Name files date_platform_duration_v3 and log every change: what changed, why, and who approved it | More versions is not better. One purpose per pass, name it immediately; ten versions a day means no version control |
| Field conditions | Field practice: Name files date_platform_duration_v3 and log every change: what changed, why, and who approved it | Do not use "latest" as a filename; in three months nobody knows what it is latest over |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>More versions is not better. One purpose per pass, name it immediately; ten versions a day means no version control.</p>

## Do this

<p>A work folder holding v1, v2, v3 and a file called latest tells nobody which version is the master after 3 months. Put 4 fields in the name (date_platform_duration_v3), write 1 reason per change, and keep only the current and previous versions in the work folder.</p>

<ol><li>Name the first export 20261122_web_60s_v1, never final</li><li>Give each change 1 purpose and export the next version at once</li><li>Write 3 log rows: what changed, why, and who approved it</li><li>Keep v3 and v2 in the work folder and archive v1</li><li>Pick v1 and v3 and name 3 differences</li><li>State v3 as the master and attach 1 change log</li></ol>

## Worked example

Conditions: a composite drill of a 60-second web cut exported as v1, v2 and v3, with 3 change-log rows, v3 and v2 in the work folder and v1 archived, not a client case.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Name the first export 20261122_web_60s_v1, never final | 1 filename carries 4 fields: date, platform, duration and version |
| 2 | Give each change 1 purpose and export the next version at once | 3 exports match 3 purposes with 0 casual extra edits |
| 3 | Write 3 log rows: what changed, why, and who approved it | 3 rows answer 3 questions with 0 rows saying only optimized |
| 4 | Keep v3 and v2 in the work folder and archive v1 | 2 current files plus 1 archived file with 0 files named latest |
| 5 | Pick v1 and v3 and name 3 differences | 3 differences trace to the log with 0 answers from memory |
| 6 | State v3 as the master and attach 1 change log | 1 master and 1 log with 0 wrong files opened by the client |

Failure contrast: if step 4 leaves v1, v2 and v3 together under a name like latest, 0 people can tell which is the master after 3 months. Keep v3 and v2, archive v1 and attach 1 log with 3 rows.
Final decision: 4 fields in the filename, 3 log rows, 2 current files plus 1 archive and 0 wrong files opened; 10 versions in a day with no reasons recorded equal 0 versions.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 60, 3, 1, 20261122, 6, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| More versions is not better. | Name files date_platform_duration_v3, e.g. 20261122_web_60s_v3. | Log what changed, why, and who approved it. | The filename contains date, platform, duration, and version and sorts cleanly |
| Do not use "latest" as a filename; in three months nobody knows what it is latest over | Keep one current delivery and archive the rest; do not rely on memory | Check 1 is only staged ("The filename contains date, platform, duration, and version and sorts cleanly | The log shows why each change happened and who approved it |
| Name versions by date | Keep current and previous in the working folder, archive older ones | Do not use "latest" as a filename; in three months nobody knows what it is latest over | Pick an old version and you can state how it differs from the current one |

## Failure and fix

<ul><li><strong>final final:</strong>the name carries mood instead of facts and nobody knows which is latest; use date_platform_duration_v3.</li><li><strong>Only the word optimized:</strong>3 log rows cannot answer why the change happened and 0 approvers are named; write what, why and who in every row.</li><li><strong>Every version in the work folder:</strong>v1, v2 and v3 sit together and the client opens the wrong one; keep 2 current files and archive v1.</li></ul>

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The filename contains date, platform, duration, and version and sorts cleanly.</li><li><strong>2.</strong> The log shows why each change happened and who approved it.</li><li><strong>3.</strong> Pick an old version and you can state how it differs from the current one.</li></ul>

<ul><li>The filename contains date, platform, duration, and version and sorts cleanly.</li><li>The log shows why each change happened and who approved it.</li><li>Pick an old version and you can state how it differs from the current one.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Name files date_platform_duration_v3, e.g. 20261122_web_60s_v3.". Note one timecode and one difference before keeping it.</p>

## Reusable output

<a href="../../assets/templates/versioning-record.en.md" download>Download the versioning work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<!-- DEEP_DIVE_START -->
## Deep dive
<p><strong>About 5 minutes.</strong> Version control is not saving more files; it is knowing three months later which one can ship and which was a draft.</p>
### Set the naming rule first
<p>Project_date_version_status: tvcn_20261121_v03_review. Never use final, final2, or really-final; those words lie eventually.</p><p>Multiple versions in one day get letters, v03a and v03b, and never overwrite. Overwrite once and the client's "previous version" is gone forever.</p>
### Lock and change
<p>After picture lock, every change goes into a change log: who asked, what changes, which shots are affected. A verbal change becomes triple work in post.</p><p>Put client approval in email or a document, not just a call. A record is not distrust; it makes everyone responsible to the same version.</p>
### The delivery package
<p>The package includes master, textless, captions, cover, and project archive. Miss one and you rebuild next time; rebuilding always costs more than archiving.</p><p>Open the project once before archiving and confirm no media is offline. The file exists but the link is broken, which means nothing was saved.</p>
### Writing the change sheet
<p>Five columns: date, requester, change, affected shots, status. One row per change, no prose.</p><p>Keep the sheet at the project root so everyone reads the same one. A "change this" in chat is not a record.</p>
### The archive structure
<p>Archive by media, projects, exports, documents. One folder per type, no more than three levels deep.</p><p>Put a README at the root with software versions, plug-ins, and restore steps. Three months later you will need it.</p>
### Ten version checks before delivery
<ul><li>Filename has project, date, version, status</li><li>No final or final2</li><li>Same-day versions use letters</li><li>Picture is locked</li><li>Changes logged in a change sheet</li><li>Client approval kept in writing</li><li>Delivery package has a checklist</li><li>Master, textless, and captions all present</li><li>Project archived</li><li>Open the archive and check media before closing</li></ul><p>With version control, delivery is not luck; it is opening the right folder.</p>
### When you have five minutes
<ul><li>Filename has project, date, version, status</li><li>No final or final2</li><li>Lock picture before delivery</li><li>Log changes in a change sheet</li><li>Delivery package has a checklist</li><li>Open the archive before closing</li></ul><p>Version control is not for tidiness; it is so the previous version can actually be found.</p>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-post-recording-sound-am-1965-78-20-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-400.webp 640w, /assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-800.webp" alt="Licensed stock context photo related to Versioning: Never Name It Final (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Versioning: Never Name It Final. <span class="media-credit">Photo: Metropolitan Phonograph Co. · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-production-of-a-post-house-met-dp879410" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-400.webp 640w, /assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-800.webp" alt="Licensed stock context photo related to Versioning: Never Name It Final (not a test of this page)" width="1280" height="870" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Versioning: Never Name It Final. <span class="media-credit">Photo: Thomas Rowlandson · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Producing & Management](https://tvcn.org/en/article/path-producing/) upstream, [Asset Handoff: Names, Versions, Cache](https://animation.tvcn.org/en/article/asset-handoff/) downstream and [The Rough Cut: Make the Film Work First](https://post.tvcn.org/en/article/rough-cut/) sideways.

## References and further reading

- [S34] [Adobe: Premiere Pro Guide](https://helpx.adobe.com/premiere-pro/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Version numbers only go up, with a change note" section against official Premiere Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple: Final Cut Pro Guide](https://support.apple.com/guide/final-cut-pro/welcome/mac) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against official Final Cut Pro guide, not a verdict on workflow quality; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->


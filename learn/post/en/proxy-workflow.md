---
id: post.editing.proxy-workflow.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.proxy-workflow
translation_status: ai_edited
title: 'Proxy Workflow: Cut First, Quality Later'
summary: Proxies do not lower the final quality; they let the edit move. Keep the
 originals untouched.
slug: proxy-workflow
aliases:
- proxy-workflow
canonical_site: post
canonical_path: /en/article/proxy-workflow/
status: published
diagram: /images/diagrams/en/proxy-workflow.svg
diagram_alt: 'Structure diagram for Proxy Workflow: Cut First, Quality Later.'
diagram_caption: 'Read this Proxy Workflow: Cut First, Quality Later diagram from start to finish: Test 3 4K streams on 1 machine before generating proxies; after that, Generate quarter-resolution proxies and keep original filename, timecode and reel.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.delivery.qc, post.sound.room-tone, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S70
- S35
- S29
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci
 Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping;
 lost proxies require relinking.'
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
---
<p>Proxies solve "the machine cannot cut the originals," not "quality can drop." Keep the original filename, timecode and reel name, finish the cut, relink to the originals, then export the master.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-workflow-core">
 <img src="/images/diagrams/en/proxy-workflow.svg" alt="Structure diagram for Proxy Workflow: Cut First, Quality Later.">
 <figcaption>Read this Proxy Workflow: Cut First, Quality Later diagram from start to finish: Test 3 4K streams on 1 machine before generating proxies; after that, Generate quarter-resolution proxies and keep original filename, timecode and reel.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
 <img src="/images/diagrams/en/deep-dialogue-edit.svg" width="1280" height="720" alt="Comparison diagram of Proxy Workflow: Cut First, Quality Later and Dialogue Editing: Let the Pause Speak.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/deep-dialogue-edit/">Dialogue Editing: Let the Pause Speak</a>: check whether Four beats of dialogue editing Structure diagram: follow the ord, then verify Proxies do not lower the final quality here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

<p><strong>Proxies do not lower the final quality; they let the edit move. Keep the originals untouched.</strong></p>

<p><strong>A proxy is an editing copy, not a delivery file</strong></p>
<p>Choose proxy resolution from timeline needs, not always the smallest. On multicam, test how many streams one machine can play before choosing a bitrate.</p>

## Scope and limits

<p>Every proxy must map to one original. Renaming, dropping timecode or mixing frame rates turns relinking into manual file hunting. Before delivery, confirm the master points at originals, not proxies.</p>
<ul><li>Do not treat proxies as masters; deliver before relinking and the quality shows</li></ul>

## How to do it

<ol><li>Test 3 4K streams on 1 machine before generating proxies</li><li>Generate quarter-resolution proxies and keep original filename, timecode and reel</li><li>Put proxies on a separate SSD and set originals read-only</li><li>Cut all 3 cameras against proxies and record 3 in-points</li><li>Relink to originals and sample 3 random shots for resolution and detail</li><li>Check media links once more before export</li></ol>

## Worked example

<p>A hypothetical run for "Proxy Workflow: Cut First, Quality Later" (teaching sample, not a client case): Step 1, Test 3 4K streams on 1 machine before generating proxies. Step 2, Generate quarter-resolution proxies and keep original filename, timecode and reel. Step 3, Put proxies on a separate SSD and set originals read-only. Then check the result: Proxies and originals live on separate drives and the originals are read-only. If "Proxy Workflow: Cut First, Quality Later" fails, rework the matching step before delivery.</p>

## Failure and fix

<ul><li><strong>Proxy as master:</strong>delivery before relinking leaves 1 of 3 shots soft; check that 0 master links point to proxies.</li><li><strong>Renamed or retimed files:</strong>relink turns into a manual hunt and 3 cameras no longer match; keep filename, timecode and reel on every proxy.</li><li><strong>Only 1 shot relinked:</strong>the other 2 stay at quarter resolution; sample 3 shots and confirm all return to 4K.</li></ul>

## Reusable output

<a href="../../assets/templates/proxy-workflow-record.en.md" download>Download the Proxy Workflow: Cut First, Quality Later work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Proxies and originals live on separate drives and the originals are read-only. | Pass / fail, with date |
| Check 2 | The timeline references proxies only, with one-to-one names and paths. | Pass / fail, with date |
| Check 3 | After relinking, three random shots return to original resolution and detail. | Pass / fail, with date |

## Deep dive
<p><strong>About 5 minutes.</strong> A proxy is not a quality downgrade; it makes the edit run. The original stays untouched; the proxy only buys responsiveness.</p>
### When you need proxies
<p>Above 4K, multicam, or an older machine: if playback stutters, make proxies. A smooth 1080 single track does not need them; do not add process for its own sake.</p><p>Set proxy resolution to the timeline. Do not make a proxy larger than the timeline; 1080 proxies are enough for a 1080 cut.</p>
### How to generate proxies
<p>Keep filename, timecode, and reel name identical; put them in a separate Proxy folder. Never overwrite the originals or change their folder structure.</p><p>Spot-check three shots after generating; confirm audio and color survived. A proxy can be soft, but it cannot lose sound.</p>
### Relink and export
<p>Lock the cut before relinking to originals. After relink, check speed changes, captions, and transitions; proxy and original can differ by a frame.</p><p>Always export from the originals; proxies stay in the project. Treat a proxy as a master and quality drops exactly when it matters.</p>
### Proxy naming and folders
<p>Originals in Camera, proxies in Proxy, projects in Project. Keep the three folders separate.</p><p>Add _proxy to the proxy filename so relink is obvious. Never rename the originals.</p>
### Multicam proxies
<p>Make multicam proxies at the same resolution and frame rate, or the timeline refuses them.</p><p>Sync once after generating and confirm audio and camera mapping before editing.</p>
### Ten proxy-workflow checks
<ul><li>Only for high resolution or multicam</li><li>Proxy filenames match originals</li><li>Proxies in a separate folder</li><li>Never overwrite originals</li><li>Keep timecode and reel names</li><li>Spot-check three shots after generating</li><li>Edit with proxies</li><li>Lock the cut before relinking</li><li>Check speed and captions after relink</li><li>Export from originals</li></ul><p>A proxy is scaffolding, not the building. Take it down after the cut; do not deliver from inside it.</p>
### When you have five minutes
<ul><li>Only for high resolution or multicam</li><li>Proxy names match originals</li><li>Keep proxies in a separate folder</li><li>Spot-check three shots</li><li>Lock before relinking</li><li>Export from originals</li></ul><p>Proxies let the edit run; originals let the film stand at the end. A broken proxy can be rebuilt; a lost original has no second take.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-video-editing-machine-of-padmashree-dr-robin-banerje" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-400.webp 640w, /assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-800.webp" alt="Licensed stock context photo related to Proxy Workflow: Cut First, Quality Later (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy Workflow: Cut First, Quality Later. <span class="media-credit">Photo: পাপৰি বৰা · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-4-400.webp 640w, /assets/media/derived/photo-post-splice-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-4-800.webp" alt="Licensed stock context photo related to Proxy Workflow: Cut First, Quality Later (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy Workflow: Cut First, Quality Later. <span class="media-credit">Photo: White74 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A proxy is an editing copy, not a delivery file" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check terminology and method against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

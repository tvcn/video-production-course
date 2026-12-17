---
id: post.editing.proxy-workflow.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.proxy-workflow
translation_status: reviewed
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
diagram_caption: Watch "Generate ProRes Proxy or quarter-resolution files on a" and
  "Set the originals to read-only and edit only"; judge whether removing one shot
  makes the scene faster rather than muddier.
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
---
<p>Proxies solve "the machine cannot cut the originals," not "quality can drop." Keep the original filename, timecode and reel name, finish the cut, relink to the originals, then export the master.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="proxy-workflow-core">
  <img src="/images/diagrams/en/proxy-workflow.svg" alt="Structure diagram for Proxy Workflow: Cut First, Quality Later.">
  <figcaption>Watch "Generate ProRes Proxy or quarter-resolution files on a" and "Set the originals to read-only and edit only"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/en/deep-dialogue-edit.svg" width="1280" height="720" alt="Comparison diagram of Proxy Workflow: Cut First, Quality Later and Dialogue Editing: Let the Pause Speak.">
  <figcaption>Compare <a href="https://post.tvcn.org/en/article/deep-dialogue-edit/">Dialogue Editing: Let the Pause Speak</a>: check whether Four beats of dialogue editing Structure diagram: follow the ord, then verify Proxies do not lower the final quality here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Choose proxy resolution from timeline needs, not always the smallest. On multicam, test how many streams one machine can play before choosing a bitrate

Conclusion:Proxies do not lower the final quality; they let the edit move. Keep the originals untouched.

<p><strong>A proxy is an editing copy, not a delivery file</strong></p>
<p>Choose proxy resolution from timeline needs, not always the smallest. On multicam, test how many streams one machine can play before choosing a bitrate.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use ProRes Proxy or quarter-resolution proxies on a separate SSD | Every proxy must map to one original. Renaming, dropping timecode or mixing frame rates turns relinking into manual file hunting. Before delivery, confirm the master points at originals, not proxies |
| Field conditions | Field practice: Generate ProRes Proxy or quarter-resolution files on a separate SSD | Do not treat proxies as masters; deliver before relinking and the quality shows |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Every proxy must map to one original. Renaming, dropping timecode or mixing frame rates turns relinking into manual file hunting. Before delivery, confirm the master points at originals, not proxies.</p>

## Do this

<p>Three cameras of 4K originals will not cut smoothly. Proxies make the edit move; they do not lower the master. Test 3 streams on 1 machine, generate quarter-resolution proxies, and sample 3 shots after relinking so 0 proxy files reach the master.</p>

<ol><li>Test 3 4K streams on 1 machine before generating proxies</li><li>Generate quarter-resolution proxies and keep original filename, timecode and reel</li><li>Put proxies on a separate SSD and set originals read-only</li><li>Cut all 3 cameras against proxies and record 3 in-points</li><li>Relink to originals and sample 3 random shots for resolution and detail</li><li>Check media links once more before export</li></ol>

## Worked example

Conditions: a composite drill of 3 cameras of 4K originals, quarter-resolution proxies on a separate SSD, 3 streams played on 1 machine and 3 random shots checked after relinking, not a client case.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Test 3 4K streams on 1 machine before generating proxies | at least 2 of 3 streams drop frames, confirming the need for proxies |
| 2 | Generate quarter-resolution proxies and keep original filename, timecode and reel | 3 cameras each get 1 proxy set with 0 renamed files |
| 3 | Put proxies on a separate SSD and set originals read-only | 2 file types on 2 drives with 0 writes to originals |
| 4 | Cut all 3 cameras against proxies and record 3 in-points | 3 streams play with 0 dropped frames and 3 in-points remain traceable |
| 5 | Relink to originals and sample 3 random shots for resolution and detail | 3 shots return to 4K with 0 proxies left in the master |
| 6 | Check media links once more before export | 0 links point to proxies and 1 list records the relink |

Failure contrast: if step 5 relinks only 1 of 3 shots before export, 2 shots stay soft in the finished file. All 3 sampled shots must return to 4K before mastering.
Final decision: 3 proxy sets map one-to-one, 3 streams play with 0 drops, 3 sampled shots return to 4K and 0 master links point to proxies; never deliver proxies in place of originals.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 3, 1, 3, 1, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Every proxy must map to one original. | Generate ProRes Proxy or quarter-resolution files on a separate SSD. | Set the originals to read-only and edit only against proxies. | Proxies and originals live on separate drives and the originals are read-only |
| Do not treat proxies as masters; deliver before relinking and the quality shows | Relink to originals before delivery and confirm no proxy slipped into the master | Check 1 is only staged ("Proxies and originals live on separate drives and the originals are read-only | The timeline references proxies only, with one-to-one names and paths. |
| Proxies do not lower the final quality; | Choose proxy resolution from timeline needs, not always the smallest. On multicam, test how many streams one machine can play before choosing a bitrate | Do not treat proxies as masters; deliver before relinking and the quality shows | After relinking, three random shots return to original resolution and detail |

## Failure and fix

<ul><li><strong>Proxy as master:</strong>delivery before relinking leaves 1 of 3 shots soft; check that 0 master links point to proxies.</li><li><strong>Renamed or retimed files:</strong>relink turns into a manual hunt and 3 cameras no longer match; keep filename, timecode and reel on every proxy.</li><li><strong>Only 1 shot relinked:</strong>the other 2 stay at quarter resolution; sample 3 shots and confirm all return to 4K.</li></ul>

## Reusable output

<a href="../../assets/templates/proxy-workflow-record.en.md" download>Download the Proxy Workflow: Cut First, Quality Later work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Proxies and originals live on separate drives and the originals are read-only.</li><li><strong>2.</strong> The timeline references proxies only, with one-to-one names and paths.</li><li><strong>3.</strong> After relinking, three random shots return to original resolution and detail.</li></ul>

<ul><li>Proxies and originals live on separate drives and the originals are read-only.</li><li>The timeline references proxies only, with one-to-one names and paths.</li><li>After relinking, three random shots return to original resolution and detail.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Generate ProRes Proxy or quarter-resolution files on a". Note one timecode and one difference before keeping it.</p>

<!-- DEEP_DIVE_START -->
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
Read [Source Check: Who Posted It First?](https://context.tvcn.org/en/article/source-check/) upstream, [Proxy Creation: Match the Timeline](https://tools.tvcn.org/en/article/proxy-create/) downstream and [Dialogue Editing: Let the Pause Speak](https://post.tvcn.org/en/article/deep-dialogue-edit/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "A proxy is an editing copy, not a delivery file" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->


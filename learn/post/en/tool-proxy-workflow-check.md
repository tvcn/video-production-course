---
id: post.tool.tool-proxy-workflow-check.en
site: post
type: tool
lang: en
route_role: core
translation_key: post.tool.tool-proxy-workflow-check
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Proxy workflow check tool: 5 items to keep media linked"
summary: "A five-item check before editing with proxies: naming, frame rate, timecode, color space and relinking to originals."
slug: tool-proxy-workflow-check
aliases: [tool-proxy-workflow-check]
canonical_site: post
canonical_path: /en/article/tool-proxy-workflow-check/
status: published
difficulty: beginner
stage: edit
format: checklist
diagram: /images/diagrams/en/cr-tool-proxy-workflow-check-en.svg
diagram_alt: "Four-step check diagram for Proxy workflow check tool: 5 items to keep media linked"
diagram_caption: "See five proxy checks: filename, frame rate, timecode, color space and folder structure; only resolution drops."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: before turning 4K footage into 1080p proxies, run five checks that filename, frame rate, timecode, color space and original relink stay intact so the final conform works.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-proxy-workflow-check-core">
  <img src="/images/diagrams/en/cr-tool-proxy-workflow-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Proxy workflow check tool: 5 items to keep media linked">
  <figcaption>See five proxy checks: filename, frame rate, timecode, color space and folder structure; only resolution drops.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: proxies reduce resolution and bitrate only; filename, frame rate, timecode, color space and folder structure stay unchanged, and one relink test runs before real editing.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 4K originals, 1080p proxies, solo editor | Five-item checklist | Live multi-camera high-frame-rate conforms |
| Proxy bitrate about one quarter of source | Relink test and folder check | Single source cards with no backup |

## How to do it
1. After confirming two backups of originals, generate 1080p proxies at about one quarter of source bitrate.
2. Check proxy filenames match originals, preserving original characters and reel names before the extension.
3. Verify frame rate, timecode and color space match originals, comparing first and last frames on three clips.
4. Open the project pointing at proxies, then run one relink test to originals and confirm all three clips reconnect.
<a href="../../assets/templates/tool-proxy-workflow-check-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 100 GB of 4K originals, proxies at about one quarter, five checks. Recalc: proxy size about 100 GB / 4 = 25 GB; five checks with one record each; three clips sampled at first and last frames for six frames. Retest: relink succeeds for all three clips with matching timecode.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| In the proxy workflow check proxy names gained a suffix | Transcoder renamed automatically | Disable auto rename and rebuild proxies with original names |
| Proxy frame rate turns 30fps | Transcoded with defaults | Set back to the original 24fps and rebuild |
| Relink to originals fails | Footage folder was moved | Make a folder map and relink |
| Color looks washed out | Proxy used Rec.709 while source is Log | Rebuild proxies in the source color space |

## Failure and fix
- Symptom: Proxies stutter; Cause: Bitrate set too low; Fix: Raise proxy bitrate to one quarter of source.
- Symptom: Timecode starts at zero; Cause: Reset during transcode; Fix: Preserve source timecode and rebuild.
- Symptom: Proxy folder outgrows plan; Cause: Original resolution kept; Fix: Confirm 1080p before transcoding.

<figure data-media-id="post-tool-proxy-workflow-check-deep-check">
  <img src="/images/diagrams/en/post-tool-proxy-workflow-check-check-en.svg" width="1280" height="720" alt="Proxy workflow check tool: 5 items to keep media linked — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "In the proxy workflow check proxy names gained a suffix", with "Transcoder renamed automatically" as the first action and "Disable auto rename and rebuild proxies with original names" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Two backups of originals exist before proxies" and note the date, conditions and observed result while running "After confirming two backups of originals, generate 1080p proxies at about one quarter of source bitrate.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Two backups of originals exist before proxies
- [ ] Proxies are 1080p at about one quarter bitrate
- [ ] Filename, frame rate and timecode match originals
- [ ] Color space and folder structure match originals
- [ ] Three clips compared at first and last frames, six frames
- [ ] Relink test reconnects all three clips

## Same-site next reads
<a href="../article-edit-rhythm-beat/">Editing rhythm: placing cuts on 3-second and 6-second breathing points</a> · <a href="../case-doc-roughcut/">Case breakdown: 4 steps from 90 minutes of documentary footage to a 5-minute rough cut</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 4K originals, 1080p proxies, solo editor (confirm by: Five-item checklist) |
| Equipment and setting | After confirming two backups of originals |
| Observed result | Two backups of originals exist before proxies |
| Failure condition | Symptom: Proxies stutter; Cause: Bitrate set too low; Fix: Raise proxy bitrate to one quarter of source. |



<figure class="article-photo" data-media-id="photo-post-a-fabulous-birthday-23491654620" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-a-fabulous-birthday-23491654620-400.webp 640w, /assets/media/derived/photo-post-a-fabulous-birthday-23491654620-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-a-fabulous-birthday-23491654620-800.webp" alt="Licensed stock context photo related to Proxy workflow check tool: 5 items to keep media linked (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy workflow check tool: 5 items to keep media linked. <span class="media-credit">Photo: Fabrice Florin from Mill Valley, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->

---
id: post.tool.tool-sound-deliver-check.en
site: post
type: tool
lang: en
route_role: core
translation_key: post.tool.tool-sound-deliver-check
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Sound delivery check tool: 3 tracks and 3 metrics"
summary: "A sound delivery tool: check dialogue, effects and music tracks against three metrics, peaks, loudness and silent errors."
slug: tool-sound-deliver-check
aliases: [tool-sound-deliver-check]
canonical_site: post
canonical_path: /en/article/tool-sound-deliver-check/
status: published
difficulty: beginner
stage: deliver
format: checklist
diagram: /images/diagrams/en/cr-tool-sound-deliver-check-en.svg
diagram_alt: "Four-step check diagram for Sound delivery check tool: 3 tracks and 3 metrics"
diagram_caption: "See three tracks and three metrics: dialogue peak -3 dBFS, loudness -14 LUFS and no accidental silence over 1 second."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>Task: before platform delivery, split sound into dialogue, effects and music tracks, check peaks, total loudness and accidental silence on each, and play back on three devices.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-sound-deliver-check-core">
  <img src="/images/diagrams/en/cr-tool-sound-deliver-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Sound delivery check tool: 3 tracks and 3 metrics">
  <figcaption>See three tracks and three metrics: dialogue peak -3 dBFS, loudness -14 LUFS and no accidental silence over 1 second.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: dialogue gets its own track, with one each for effects and music; dialogue peaks under -3 dBFS, total loudness near the platform target of -14 LUFS, and any unintended silence over one second must be fixed.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Finished film under 3 minutes with 3 tracks | Ten-minute check before export | Theatrical 5.1 surround mixes |
| Three metrics on three playback devices | Headphones, phone and speaker once each | Unlicensed music or mixes without final approval |

## How to do it
1. Confirm dialogue, effects and music sit on separate tracks; mute others to check dialogue alone and flag any silence over one second.
2. Read peaks per track: dialogue peaks below -3 dBFS, effects and music no hotter than dialogue.
3. Measure total loudness, target about -14 LUFS for the platform and confirm dialogue stays clear.
4. Listen once on headphones, phone speaker and desktop speaker, log three issues and fix them before export.
<a href="../../assets/templates/tool-sound-deliver-check-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 3 minutes or 180 seconds, 3 tracks, 3 devices. Recalc: 180 seconds x 2 listening passes (solo check plus full listen) = 360 seconds; one peak reading per track gives 3; one listen on each of 3 devices gives 3 rounds. Retest: three dialogue spots sound clear on headphones.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| In the sound delivery tool dialogue peaks at 0 dBFS | Input gain set too high | Lower dialogue 3 dB and add one limiter |
| Total loudness reads only -20 LUFS | Loudness ignored on export | Raise overall to about -14 LUFS and remeasure |
| A 2-second silence appears at minute 2 | Gap in the effects track | Fill with ambience or cut the empty span |
| Dialogue is unclear on phone speaker | Music masks mids | Lower music 6 dB and relisten |

## Failure and fix
- Symptom: Dialogue sibilance harsh; Cause: Highs too bright; Fix: Add light de-essing and relisten.
- Symptom: Music loop clicks; Cause: Cut point has no fades; Fix: Add 10-millisecond fades at the loop.
- Symptom: Left and right unbalanced; Cause: Effects panned hard left; Fix: Center effects and check image.

<figure data-media-id="post-tool-sound-deliver-check-deep-check">
  <img src="/images/diagrams/en/post-tool-sound-deliver-check-check-en.svg" width="1280" height="720" alt="Sound delivery check tool: 3 tracks and 3 metrics — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "In the sound delivery tool dialogue peaks at 0 dBFS", with "Input gain set too high" as the first action and "Lower dialogue 3 dB and add one limiter" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Dialogue, effects and music exist as 3 separate tracks" and note the date, conditions and observed result while running "Confirm dialogue, effects and music sit on separate tracks; mute others to check dialogue alone and flag any silence over one second.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Dialogue, effects and music exist as 3 separate tracks
- [ ] Dialogue peaks stay under -3 dBFS
- [ ] Effects and music peaks stay below dialogue
- [ ] Total loudness sits near -14 LUFS
- [ ] No accidental silence over 1 second
- [ ] One listen each on headphones, phone and speaker, logged

## Same-site next reads
<a href="../tool-proxy-workflow-check/">Proxy workflow check tool: 5 items to keep media linked</a> · <a href="../article-edit-rhythm-beat/">Editing rhythm: placing cuts on 3-second and 6-second breathing points</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Finished film under 3 minutes with 3 tracks (confirm by: Ten-minute check before export) |
| Equipment and setting | Confirm dialogue |
| Observed result | Dialogue, effects and music exist as 3 separate tracks |
| Failure condition | Symptom: Dialogue sibilance harsh; Cause: Highs too bright; Fix: Add light de-essing and relisten. |



<figure class="article-photo" data-media-id="photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-400.webp 640w, /assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-800.webp" alt="Licensed stock context photo related to Sound delivery check tool: 3 tracks and 3 metrics (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound delivery check tool: 3 tracks and 3 metrics. <span class="media-credit">Photo: Katie Chan · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->

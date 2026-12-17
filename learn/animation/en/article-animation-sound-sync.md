---
id: animation.article.article-animation-sound-sync.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.article-animation-sound-sync
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Animation lip-sync and sound sync: keeping 24fps drift within 1 frame"
summary: "Align animation picture and sound at 24fps with three audio tracks and one sync sheet: lock dialogue first, add action sound, then check drift stays within one frame."
slug: article-animation-sound-sync
aliases: [article-animation-sound-sync]
canonical_site: animation
canonical_path: /en/article/article-animation-sound-sync/
status: published
difficulty: beginner
stage: animation
format: guide
diagram: /images/diagrams/en/cr-article-animation-sound-sync-en.svg
diagram_alt: "Four-step check diagram for Animation lip-sync and sound sync: keeping 24fps drift within 1 frame"
diagram_caption: "See one 24fps frame at about 41.7 milliseconds: dialogue start, mouth open and contact frame land on the same cell."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: an animator needs to align three audio tracks, dialogue, action sound and music, in a 15-second 24fps short, logging dialogue start frames and keeping final drift within one frame.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="article-animation-sound-sync-core">
  <img src="/images/diagrams/en/cr-article-animation-sound-sync-en.svg" width="1280" height="720" alt="Four-step check diagram for Animation lip-sync and sound sync: keeping 24fps drift within 1 frame">
  <figcaption>See one 24fps frame at about 41.7 milliseconds: dialogue start, mouth open and contact frame land on the same cell.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: record final dialogue and mark each line's start frame, place effects on the contact frame, and keep music 6 dB lower as a bed; at 24fps one frame is about 42 milliseconds and drift stays within one frame.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 15-second animation at 24fps with 3 audio tracks | Sync sheet and timeline markers | Episodes requiring multi-language dubbing sync |
| At least 2 mouth keyframes per line | Compare start frame line by line | Features mixing live sync sound with animation |

## How to do it
1. Record final dialogue and mark the first and last frames of every line at 24fps; copy them to the sync sheet.
2. Set at least two mouth keyframes per line, align the first sound frame with mouth open, and fix keyframes whenever drift exceeds 1 frame.
3. Place action effects on contact frames such as handshake, footstep or door close; listen once with music muted to confirm hit points.
4. Lower the music bed by 6 dB, check peaks and overall loudness across three tracks, then export the master with the sync sheet.
<a href="../../assets/templates/article-animation-sound-sync-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 15 seconds, 24fps, 3 tracks, 1 line per cue. Recalc: 15 seconds x 24fps = 360 frames; one frame is 1/24 second or about 41.7 milliseconds; the 3 tracks are dialogue, effects and music; 2 frame marks per line across 5 lines gives 10 marks. Retest: listen once with music off and confirm 5 first-frame errors stay within 1 frame.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| In animation lip-sync the second line trails by 2 frames | One mouth keyframe was late | Move the mouth-open frame 1 frame earlier and relisten |
| Action sound fires early | Effect sits on the prep frame, not contact | Move it to the contact frame and relisten once |
| Music buries dialogue | Music level set by ear with no meter | Lower music 6 dB and check the peak meter |
| Loudness jumps around | Effect peaks exceed dialogue by 3 dB | Add one limiter to effects and export again |

## Failure and fix
- Symptom: Dialogue drops a syllable; Cause: Plosive hit the mic; Fix: Record that line 15 centimeters from the mouth.
- Symptom: Mouth motion looks mechanical; Cause: Only one open-close keyframe; Fix: Add one transition keyframe and re-align.
- Symptom: Effects feel floaty; Cause: Project frame rate is 30fps; Fix: Set both project and effects back to 24fps.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "In animation lip-sync the second line trails by 2 frames", with "One mouth keyframe was late" as the first action and "Move the mouth-open frame 1 frame earlier and relisten" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Symptom: Dialogue drops a syllable; Cause: Plosive hit the mic; Fix: Record that line 15 centimeters from the mouth.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "15 seconds at 24fps, 360 frames total" and note the date, conditions and observed result while running "Record final dialogue and mark the first and last frames of every line at 24fps; copy them to the sync sheet.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] 15 seconds at 24fps, 360 frames total
- [ ] 3 separate tracks: dialogue, effects and music
- [ ] Every line's first and last frames are marked on the sync sheet
- [ ] At least 2 mouth keyframes per line with start drift under 1 frame
- [ ] Music sits 6 dB below dialogue and effects peak within 3 dB
- [ ] One music-off listen confirms all 5 lines are clear

## Same-site next reads
<a href="../case-stop-motion-ad/">Case breakdown: a 15-second clay stop-motion ad handoff at 24fps</a> · <a href="../case-mg-product-launch/">Case breakdown: 4-layer rhythm in a 30-second motion-graphics product launch</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 15-second animation at 24fps with 3 audio tracks (confirm by: Sync sheet and timeline markers) |
| Equipment and setting | Record final dialogue and mark the first and las |
| Observed result | 15 seconds at 24fps, 360 frames total |
| Failure condition | Symptom: Dialogue drops a syllable; Cause: Plosive hit the mic; Fix: Record that line 15 centimeters from the mouth. |



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-liver-parts" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-liver-parts-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-liver-parts-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-liver-parts-800.webp" alt="Licensed stock context photo related to Animation lip-sync and sound sync: keeping 24fps drift within 1 frame (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Animation lip-sync and sound sync: keeping 24fps drift within 1 frame. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-26" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-26-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-26-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-26-800.webp" alt="Licensed stock context photo related to Animation lip-sync and sound sync: keeping 24fps drift within 1 frame (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Animation lip-sync and sound sync: keeping 24fps drift within 1 frame. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->

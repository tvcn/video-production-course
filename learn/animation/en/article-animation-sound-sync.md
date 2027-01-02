---
id: animation.article.article-animation-sound-sync.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.article-animation-sound-sync
translation_status: ai_edited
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
diagram_caption: 'This figure maps Animation lip-sync and sound sync: keeping 24fps drift within 1 frame in order — Record final dialogue and mark the first and last frames of every line at 24fps; copy them to the sync sheet; then Set at least two mouth keyframes per line, align the first sound frame with mouth open, and fix keyframes whenever drift exceeds 1 frame.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>Task: an animator needs to align three audio tracks, dialogue, action sound and music, in a 15-second 24fps short, logging dialogue start frames and keeping final drift within one frame.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="article-animation-sound-sync-core">
 <img src="/images/diagrams/en/cr-article-animation-sound-sync-en.svg" width="1280" height="720" alt="Four-step check diagram for Animation lip-sync and sound sync: keeping 24fps drift within 1 frame">
 <figcaption>This figure maps Animation lip-sync and sound sync: keeping 24fps drift within 1 frame in order — Record final dialogue and mark the first and last frames of every line at 24fps; copy them to the sync sheet; then Set at least two mouth keyframes per line, align the first sound frame with mouth open, and fix keyframes whenever drift exceeds 1 frame.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The frame-by-frame answer
<p><strong>record final dialogue and mark each line's start frame, place effects on the contact frame, and keep music 6 dB lower as a bed; at 24fps one frame is about 42 milliseconds and drift stays within one frame.</strong></p>

## Scope and limits

<ul><li>Episodes requiring multi-language dubbing sync</li><li>Features mixing live sync sound with animation</li></ul>

## How to do it

<ol><li>Record final dialogue and mark the first and last frames of every line at 24fps; copy them to the sync sheet.</li><li>Set at least two mouth keyframes per line, align the first sound frame with mouth open, and fix keyframes whenever drift exceeds 1 frame.</li><li>Place action effects on contact frames such as handshake, footstep or door close; listen once with music muted to confirm hit points.</li><li>Lower the music bed by 6 dB, check peaks and overall loudness across three tracks, then export the master with the sync sheet.</li></ol>

## Worked example

Set-up: 15 seconds, 24fps, 3 tracks, 1 line per cue. Recalc: 15 seconds x 24fps = 360 frames; one frame is 1/24 second or about 41.7 milliseconds; the 3 tracks are dialogue, effects and music; 2 frame marks per line across 5 lines gives 10 marks. Retest: listen once with music off and confirm 5 first-frame errors stay within 1 frame.

## Failure and fix

The failures below cover the most common ways Animation lip-sync and sound sync goes wrong; for “Animation lip-sync and sound sync: keeping 24fps drift within 1 frame”, the symptom list pairs each problem with its cause and fix check.
- Symptom: Dialogue drops a syllable; Cause: Plosive hit the mic; Fix: Record that line 15 centimeters from the mouth.
- Symptom: Mouth motion looks mechanical; Cause: Only one open-close keyframe; Fix: Add one transition keyframe and re-align.
- Symptom: Effects feel floaty; Cause: Project frame rate is 30fps; Fix: Set both project and effects back to 24fps.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | 15 seconds at 24fps, 360 frames total | Pass / fail, with date |
| Check 2 | 3 separate tracks: dialogue, effects and music | Pass / fail, with date |
| Check 3 | Every line's first and last frames are marked on the sync sheet | Pass / fail, with date |
| Check 4 | At least 2 mouth keyframes per line with start drift under 1 frame | Pass / fail, with date |
| Check 5 | Music sits 6 dB below dialogue and effects peak within 3 dB | Pass / fail, with date |
| Check 6 | One music-off listen confirms all 5 lines are clear | Pass / fail, with date |

## Same-site next reads

<a href="../case-stop-motion-ad/">Case breakdown: a 15-second clay stop-motion ad handoff at 24fps</a> · <a href="../case-mg-product-launch/">Case breakdown: 4-layer rhythm in a 30-second motion-graphics product launch</a>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

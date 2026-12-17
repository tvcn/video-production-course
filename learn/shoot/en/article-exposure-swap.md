---
id: shoot.article.article-exposure-swap.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.article.article-exposure-swap
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Exposure swaps: doubling ISO equals one stop of shutter"
summary: "One worked example of swapping exposure controls: ISO 100 to 200 adds 1 stop, shutter 1/50 to 1/100 removes 1 stop, and brightness stays the same."
slug: article-exposure-swap
aliases: [article-exposure-swap]
canonical_site: shoot
canonical_path: /en/article/article-exposure-swap/
status: published
difficulty: beginner
stage: gear
format: guide
diagram: /images/diagrams/en/cr-article-exposure-swap-en.svg
diagram_alt: "Four-step check diagram for Exposure swaps: doubling ISO equals one stop of shutter"
diagram_caption: "See the one-stop swap: shutter 1/50 to 1/100 halves light, ISO 100 to 200 doubles gain, brightness holds."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [shoot.camera.exposure, shoot.sound.wireless-lav, shoot.lighting.ratio]
---
<!-- DEEP_DIVE_START -->
<p>Task: indoors at 1/50 second and ISO 100 with normal exposure, you want 1/100 second to reduce motion blur; calculate what ISO restores brightness.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="article-exposure-swap-core">
  <img src="/images/diagrams/en/cr-article-exposure-swap-en.svg" width="1280" height="720" alt="Four-step check diagram for Exposure swaps: doubling ISO equals one stop of shutter">
  <figcaption>See the one-stop swap: shutter 1/50 to 1/100 halves light, ISO 100 to 200 doubles gain, brightness holds.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: shutter from 1/50 to 1/100 removes one stop of light and ISO 100 to 200 adds one stop back; brightness holds, at the cost of slightly more noise.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Indoor ambient or continuous light, one camera | One swap example and two comparison stills | ND filters and studio flash sync |
| Normal exposure at 1/50 and ISO 100 | Recalculate by the doubling rule | High-speed or long-exposure specialty work |

## How to do it
1. Shoot a baseline at 1/50 and ISO 100, confirm normal brightness and no clipped histogram.
2. Move shutter from 1/50 to 1/100, losing 1 stop, and take a frame to confirm it darkens.
3. Double ISO from 100 to 200 for 1 stop back with aperture unchanged and take a comparison frame.
4. Compare histograms and noise in both frames, logging shutter, ISO and the one-stop swap conclusion.
<a href="../../assets/templates/article-exposure-swap-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: baseline 1/50, ISO 100, aperture fixed. Recalc: shutter 1/50 to 1/100 is 1 stop or half the light; ISO 100 to 200 is 1 stop or double gain; 1/2 x 2 = 1, brightness unchanged. Retest: two frames differ in mean brightness by 5% or less, with slightly more noise at ISO 200.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| In the exposure swap the frame darkens at 1/100 | ISO left at 100 | Double ISO to 200 to restore 1 stop |
| ISO 200 shows visible noise | Indoor light too dim | Stay at 1/50 or add one lamp to return to ISO 100 |
| Histogram clips highlights | ISO reached 400 with exposure compensation added | Return to 200 with aperture fixed |
| 1/100 still shows motion blur | Subject moves fast | Move to 1/200 and double ISO again to 400 |

## Failure and fix
- Symptom: Two controls change and frame overexposes; Cause: Aperture moved too; Fix: Lock aperture and swap only shutter and ISO.
- Symptom: Noise too heavy; Cause: ISO raised 2 stops; Fix: Add one lamp or drop shutter 1 stop instead.
- Symptom: Histogram unreliable; Cause: Auto exposure active; Fix: Switch to manual exposure and relock before comparing.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "In the exposure swap the frame darkens at 1/100", with "ISO left at 100" as the first action and "Double ISO to 200 to restore 1 stop" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Symptom: Two controls change and frame overexposes; Cause: Aperture moved too; Fix: Lock aperture and swap only shutter and ISO.". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Baseline is 1/50, ISO 100, aperture fixed" and note the date, conditions and observed result while running "Shoot a baseline at 1/50 and ISO 100, confirm normal brightness and no clipped histogram.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Baseline is 1/50, ISO 100, aperture fixed
- [ ] Shutter 1/50 to 1/100 stated as 1 stop less light
- [ ] ISO 100 to 200 stated as 1 stop more gain
- [ ] Recalc 1/2 x 2 = 1 for equal brightness
- [ ] Two frames differ in mean brightness by 5% or less
- [ ] Logs noise change at ISO 200 and a verdict

## Same-site next reads
<a href="../article-wind-sound/">Windproof location sound: 3 fixes and one 30-second test</a> · <a href="../history-weather-window/">Exterior shooting and weather windows: from watching the sky to 3-hour window sheets</a>
<p>Further reading: <a href="https://shoot.tvcn.org/en/article/exposure/">Exposure</a> · <a href="https://shoot.tvcn.org/en/article/wireless-lav/">Wireless lav</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Indoor ambient or continuous light, one camera (confirm by: One swap example and two comparison stills) |
| Equipment and setting | Shoot a baseline at 1/50 and ISO 100 |
| Observed result | Baseline is 1/50, ISO 100, aperture fixed |
| Failure condition | Symptom: Two controls change and frame overexposes; Cause: Aperture moved too; Fix: Lock aperture and swap only shutter and ISO. |





<figure class="article-photo" data-media-id="photo-shoot-52nd-ces-conducts-large-scale-runway-lighting-restor" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-52nd-ces-conducts-large-scale-runway-lighting-restor-400.webp 640w, /assets/media/derived/photo-shoot-52nd-ces-conducts-large-scale-runway-lighting-restor-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-52nd-ces-conducts-large-scale-runway-lighting-restor-800.webp" alt="Licensed stock context photo related to Exposure swaps: doubling ISO equals one stop of shutter (not a test of this page)" width="1280" height="851" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Exposure swaps: doubling ISO equals one stop of shutter. <span class="media-credit">Photo: U.S. Air Force photo by Airman 1st Class Gretchen McCarty · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-track-up-to-dolly-lane-geograph-org-uk-7325643" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-track-up-to-dolly-lane-geograph-org-uk-7325643-400.webp 640w, /assets/media/derived/photo-shoot-track-up-to-dolly-lane-geograph-org-uk-7325643-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-track-up-to-dolly-lane-geograph-org-uk-7325643-800.webp" alt="Licensed stock context photo related to Exposure swaps: doubling ISO equals one stop of shutter (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Exposure swaps: doubling ISO equals one stop of shutter. <span class="media-credit">Photo: Bill Boaden · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->

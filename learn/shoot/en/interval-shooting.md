---
id: shoot.camera.interval-shooting
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.camera.interval-shooting
translation_status: source
title: "Time-lapse: Set the Interval, Lock Exposure"
summary: For time-lapse, work out interval x duration / frame rate = clip seconds before you start, then lock exposure and white balance; if adjacent frames jump in brightness, the clip is spoiled.
slug: interval-shooting
aliases:
- interval-shooting
- time-lapse
canonical_site: shoot
canonical_path: /en/article/interval-shooting/
status: published
diagram: /images/diagrams/en/interval-shooting.svg
diagram_alt: 'Three-step structure diagram for time-lapse: set the interval, lock exposure.'
diagram_caption: 'Time-lapse: Set the Interval, Lock Exposure, shown as a working diagram: Set the playback (project) frame rate, for example 25fps; after that, Set the interval, for example 2 seconds; with a 2-hour shoot of 7200 seconds that is 7200 / 2 = 3600 frames.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Camera Team
last_verified: '2026-11-30'
review_due: '2027-05-30'
depth: deep
deep_minutes: 9
sources: [S127, S132, S151]
related: [shoot.camera.frame-rate, shoot.camera.exposure, post.delivery.mastering]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Time-lapse is not video played fast. You shoot one frame every so often and play them back at normal speed. Work out the clip length first, then lock exposure; auto exposure changing frame by frame will ruin the result when the light shifts.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="interval-shooting-core">
 <img src="/images/diagrams/en/interval-shooting.svg" alt="Three-step structure diagram for time-lapse: set the interval, lock exposure.">
 <figcaption>Time-lapse: Set the Interval, Lock Exposure, shown as a working diagram: Set the playback (project) frame rate, for example 25fps; after that, Set the interval, for example 2 seconds; with a 2-hour shoot of 7200 seconds that is 7200 / 2 = 3600 frames.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-interval-shooting-deep-check">
 <img src="/images/diagrams/en/shoot-interval-shooting-check-en.svg" width="1280" height="720" alt="Time-lapse: Set the Interval, Lock Exposure three-step field check diagram">
</figure>

## Conclusion first

<p><strong>For time-lapse, work out interval x duration / frame rate = clip seconds before you start, then lock exposure and white balance; if adjacent frames jump in brightness, the clip is spoiled.</strong></p>
<p>work out clip seconds before you start: a 2-second interval over 2 hours at 25fps gives about 144 seconds.</p>

## Length first, exposure second

<p>The order of decisions is: derive clip seconds from interval, shooting duration and playback frame rate, confirm batteries and storage are enough, then set exposure and white balance to manual so frames do not drift.</p>

## Scope and limits

<p>When light changes, accept some local over- or under-exposure rather than letting auto mode change settings frame by frame.</p>
<ul><li>Not every subject fits: fast action needs normal high-frame-rate capture; time-lapse suits slow, continuous change</li><li>Auto exposure nudges brightness each frame, so the clip breathes; auto white balance makes colour jump</li><li>Example numbers are for demonstration only and do not replace on-site tests or the camera manual</li></ul>

## How to do it

<ol><li>Set the playback (project) frame rate, for example 25fps.</li><li>Set the interval, for example 2 seconds; with a 2-hour shoot of 7200 seconds that is 7200 / 2 = 3600 frames.</li><li>Compute clip seconds: 3600 / 25 = 144 seconds.</li><li>Work out battery and storage margin from 144 seconds and keep 1x spare.</li><li>Set exposure to manual (M mode) and white balance to a fixed K value, then shoot 3 test frames.</li><li>Keep the camera fixed and shoot at the interval; do not touch settings midway.</li><li>Review the first 10 and last 10 frames of the clip for brightness and colour jumps.</li></ol>

## Worked example

Set-up: a 25fps clip, a 2-second interval, a 2-hour shoot (7200 seconds), fixed camera capturing moving cloud shadows. Not a client case. The example numbers are for demonstration only, not measured data.

| Step | Action | Observable result |
|---|---|---|
| 1 | Set the delivery project to 25fps | 1 frame rate, timeline and clip agree |
| 2 | Set a 2-second interval and compute 7200 / 2 = 3600 frames | 1 sum holds, interval 2s written in the log |
| 3 | Compute 3600 / 25 = 144 seconds | 1 clip length, 0 places guessing length after the shoot |
| 4 | Derive battery and storage from 2 hours, keep 1x spare | 1 margin record each for battery and storage, 0 battery swaps |
| 5 | Exposure in M mode, fixed white balance, shoot 3 test frames | 3 frames match in brightness, 0 colour jumps |
| 6 | Keep camera fixed and shoot at the interval | 2 hours with 0 setting changes and 0 camera movement |
| 7 | Review first 10 and last 10 frames | 20 frames match in brightness and colour; reshoot any segment that flickers |

What goes wrong: if step 5 uses auto exposure, the camera stops down as the sun rises and the clip breathes in and out; switch to M mode with fixed white balance, then reshoot one 30-frame sample and confirm no jumping before the full run.

Final decision: a 2-second interval, 3600 frames over 7200 seconds, a 144-second clip at 25fps, exposure and white balance manual throughout, and no jump across 20 frames; all five pass before the settings count as correct. Auto exposure is not used at any checked position.

## Failure and repair

<ul><li><strong>Auto-exposure flicker:</strong> the camera changes brightness each frame and the clip breathes; use M mode with fixed white balance and reshoot one 30-frame sample to confirm.</li><li><strong>Wrong duration:</strong> treating 2 hours of shooting as 2 hours of output leaves battery and card short; compute 7200 / 2 / 25 = 144 seconds before starting.</li><li><strong>Camera bumped:</strong> a settings change midway moves the camera and the image jumps; lock the head and set all parameters once before starting.</li></ul>

## Reusable output

<a href="../../assets/templates/interval-shooting-record.en.md" download>Download the time-lapse work record template (Markdown)</a>

The template carries a condition table, the interval/duration/frame-rate sums, an exposure-lock record and a verification section; it records only observable facts, never parameters or style labels as a substitute for judgement.

## Checks before delivery

<ul><li>1. The log carries interval, shooting duration and clip seconds together, and the sum recomputes (here 7200 / 2 / 25 = 144 seconds).</li><li>2. Exposure and white balance are manual, with no brightness or colour jump across 20 frames.</li><li>3. Battery and storage margin is planned from total duration, with no mid-run swap or card-full stop.</li><li>4. One 30-frame sample is replayed at delivery size and frames do not flicker.</li><li>5. The log notes the camera, interval, resolution and date, so another operator can repeat it.</li></ul>

<figure class="article-photo" data-media-id="photo-shoot-video-assistant-referee-en-el-estadio-azteca-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-400.webp 640w, /assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp" alt="Licensed stock context photo related to Time-lapse: Set the Interval, Lock Exposure (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Time-lapse: Set the Interval, Lock Exposure. <span class="media-credit">Photo: ProtoplasmaKid · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-vancouver-film-school-production-site-2011-02-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-400.webp 640w, /assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp" alt="Licensed stock context photo related to Time-lapse: Set the Interval, Lock Exposure (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Time-lapse: Set the Interval, Lock Exposure. <span class="media-credit">Photo: vancouverfilmschool · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S127] [LEE Filters: Colour Effect Filters](https://www.leefilters.com/lighting/colour-effect-1.html). Reference checked 2026-12-16. Covers photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail.
- [S132] [Adorama: Adorama Learning Center](https://www.adorama.com/alc/). Reference checked 2026-12-16. Covers photo and video learning articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S151] [BBC Academy: BBC Academy](https://www.bbc.co.uk/academy/en). Reference checked 2026-12-16. Covers broadcast production and editorial training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)

<!-- SOURCES_END -->

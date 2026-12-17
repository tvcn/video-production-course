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
diagram_caption: Check "a 2-second interval over 2 hours at 25fps gives about 144 seconds" and "lock exposure and white balance to manual so frames do not jump"; decide whether clip length and frame-to-frame brightness can both hold.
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
---
<!-- DEEP_DIVE_START -->
<p>Time-lapse is not video played fast. You shoot one frame every so often and play them back at normal speed. Work out the clip length first, then lock exposure; auto exposure changing frame by frame will ruin the result when the light shifts.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="interval-shooting-core">
  <img src="/images/diagrams/en/interval-shooting.svg" alt="Three-step structure diagram for time-lapse: set the interval, lock exposure.">
  <figcaption>Check "a 2-second interval over 2 hours at 25fps gives about 144 seconds" and "lock exposure and white balance to manual so frames do not jump"; decide whether clip length and frame-to-frame brightness can both hold.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-interval-shooting-deep-check">
  <img src="/images/diagrams/en/shoot-interval-shooting-check-en.svg" width="1280" height="720" alt="Time-lapse: Set the Interval, Lock Exposure three-step field check diagram">
  <figcaption>Compare these three checks before starting: Set the playback (project) frame rate; Set the interval. If any item is off, redo it before moving on.</figcaption>
</figure>

## Conclusion first

Task: work out clip seconds before you start: a 2-second interval over 2 hours at 25fps gives about 144 seconds.

Conclusion: For time-lapse, work out interval x duration / frame rate = clip seconds before you start, then lock exposure and white balance; if adjacent frames jump in brightness, the clip is spoiled.

<p><strong>Length first, exposure second</strong></p>
<p>The order of decisions is: derive clip seconds from interval, shooting duration and playback frame rate, confirm batteries and storage are enough, then set exposure and white balance to manual so frames do not drift.</p>

## When it applies

| Input / condition | Confirm from | Where it does not apply or common error |
|---|---|---|
| Core use | This page's example: 2s interval, 2h shoot, 25fps gives 3600 frames, about 144 seconds | Not every subject fits: fast action needs normal high-frame-rate capture; time-lapse suits slow, continuous change |
| On-site condition | Fixed camera position while light changes with sunrise or clouds | Auto exposure nudges brightness each frame, so the clip breathes; auto white balance makes colour jump |
| Source boundary | The experience note and reproducible example on this page | Example numbers are for demonstration only and do not replace on-site tests or the camera manual |

<p>When light changes, accept some local over- or under-exposure rather than letting auto mode change settings frame by frame.</p>

## How to do it

<p>A 2-second interval over 2 hours is 7200 / 2 = 3600 frames; at 25fps that is 3600 / 25 = 144 seconds. Write both sums in the shot log: the first sets how long you shoot, the second sets how long the clip runs. Confirm batteries and storage cover 2 hours before you start.</p>

<ol><li>Set the playback (project) frame rate, for example 25fps.</li><li>Set the interval, for example 2 seconds; with a 2-hour shoot of 7200 seconds that is 7200 / 2 = 3600 frames.</li><li>Compute clip seconds: 3600 / 25 = 144 seconds.</li><li>Work out battery and storage margin from 144 seconds and keep 1x spare.</li><li>Set exposure to manual (M mode) and white balance to a fixed K value, then shoot 3 test frames.</li><li>Keep the camera fixed and shoot at the interval; do not touch settings midway.</li><li>Review the first 10 and last 10 frames of the clip for brightness and colour jumps.</li></ol>

## Worked example

Conditions: a 25fps clip, a 2-second interval, a 2-hour shoot (7200 seconds), fixed camera capturing moving cloud shadows. Not a client case. The example numbers are for demonstration only, not measured data.

| Step | Action | Observable result |
|---|---|---|
| 1 | Set the delivery project to 25fps | 1 frame rate, timeline and clip agree |
| 2 | Set a 2-second interval and compute 7200 / 2 = 3600 frames | 1 sum holds, interval 2s written in the log |
| 3 | Compute 3600 / 25 = 144 seconds | 1 clip length, 0 places guessing length after the shoot |
| 4 | Derive battery and storage from 2 hours, keep 1x spare | 1 margin record each for battery and storage, 0 battery swaps |
| 5 | Exposure in M mode, fixed white balance, shoot 3 test frames | 3 frames match in brightness, 0 colour jumps |
| 6 | Keep camera fixed and shoot at the interval | 2 hours with 0 setting changes and 0 camera movement |
| 7 | Review first 10 and last 10 frames | 20 frames match in brightness and colour; reshoot any segment that flickers |

Failure contrast: if step 5 uses auto exposure, the camera stops down as the sun rises and the clip breathes in and out; switch to M mode with fixed white balance, then reshoot one 30-frame sample and confirm no jumping before the full run.

Final decision: a 2-second interval, 3600 frames over 7200 seconds, a 144-second clip at 25fps, exposure and white balance manual throughout, and no jump across 20 frames; all five pass before the settings count as correct. Auto exposure is used in 0 places.

## Decision table

| On-site situation | Preferred action | Alternative action | Verification method |
|---|---|---|---|
| You know interval and duration and need clip length | frames = duration / interval; clip seconds = frames / frame rate | Fix clip seconds first and derive how long to shoot | This page's 7200 / 2 / 25 = 144 seconds can be recomputed independently |
| Light changes (sunrise, cloud shadows) | Lock exposure and white balance to manual, accept some clipping | Remove flicker in post, but still keep a manual record on site | Adjacent frames match in brightness and colour, 0 auto-mode jumps |
| Fixed camera, limited power | Derive battery and storage from total duration, keep 1x spare | Shorten the shoot or widen the interval | Record carries interval, total duration and margin together |

## Failure and repair

<ul><li><strong>Auto-exposure flicker:</strong> the camera changes brightness each frame and the clip breathes; use M mode with fixed white balance and reshoot one 30-frame sample to confirm.</li><li><strong>Wrong duration:</strong> treating 2 hours of shooting as 2 hours of output leaves battery and card short; compute 7200 / 2 / 25 = 144 seconds before starting.</li><li><strong>Camera bumped:</strong> a settings change midway moves the camera and the image jumps; lock the head and set all parameters once before starting.</li></ul>

## Reusable output

<a href="../../assets/templates/interval-shooting-record.en.md" download>Download the time-lapse work record template (Markdown)</a>

The template carries a condition table, the interval/duration/frame-rate sums, an exposure-lock record and a verification section; it records only observable facts, never parameters or style labels as a substitute for judgement.

## Verification

<p>Judge this page on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The log carries interval, shooting duration and clip seconds together, and the sum recomputes (here 7200 / 2 / 25 = 144 seconds).</li><li><strong>2.</strong> Exposure and white balance are manual, with no brightness or colour jump across 20 frames.</li><li><strong>3.</strong> Battery and storage margin is planned from total duration, with no mid-run swap or card-full stop.</li><li><strong>4.</strong> One 30-frame sample is replayed at delivery size and frames do not flicker.</li><li><strong>5.</strong> The log notes the camera, interval, resolution and date, so another operator can repeat it.</li></ul>

## Extension

<p><strong>10-minute exercise:</strong> shoot a 30-frame sample at a fixed camera, 2-second interval; one version with auto exposure and one with manual lock, compare brightness frame by frame, and keep the one that can be delivered directly.</p>

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Time-lapse: Set the Interval, Lock Exposure checked the conclusion and limits sections, 0 boundary bullets, 19 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.





<figure class="article-photo" data-media-id="photo-shoot-video-assistant-referee-en-el-estadio-azteca-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-400.webp 640w, /assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp" alt="Licensed stock context photo related to Time-lapse: Set the Interval, Lock Exposure (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Time-lapse: Set the Interval, Lock Exposure. <span class="media-credit">Photo: ProtoplasmaKid · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-vancouver-film-school-production-site-2011-02-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-400.webp 640w, /assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp" alt="Licensed stock context photo related to Time-lapse: Set the Interval, Lock Exposure (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Time-lapse: Set the Interval, Lock Exposure. <span class="media-credit">Photo: vancouverfilmschool · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S132] [Adorama: Adorama Learning Center](https://www.adorama.com/alc/). Official entry registered on 2026-12-16. Checks Checks photo and video learning articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S151] [BBC Academy: BBC Academy](https://www.bbc.co.uk/academy/en). Official entry registered on 2026-12-16. Checks Checks broadcast production and editorial training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

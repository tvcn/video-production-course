---
id: post.deep.deep-subtitle-delivery
site: post
type: article
lang: en
route_role: core
translation_key: post.deep.deep-subtitle-delivery
translation_status: ai_edited
translation_reviewed: 2026-11-28
title: 'Subtitle delivery: SDH, multilingual, audio description'
summary: Turn locked picture, dialogue, key sounds and visual information into separate, verifiable deliverables; decide region, player and format before choosing subtitle and description tracks.
slug: deep-subtitle-delivery
aliases:
- deep-subtitle-delivery
canonical_site: post
canonical_path: /en/article/deep-subtitle-delivery/
status: published
diagram: /images/diagrams/en/deep-subtitle-delivery.svg
diagram_alt: Flowchart showing separate SDH, multilingual subtitle and audio description branches from locked picture to regional player acceptance.
diagram_caption: Choose the format and safe area for the release region and player first, then decide which tracks ship separately; the three branches must not become one tiny bilingual cue.
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 12
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.assets.dit-data-handoff, post.editing.edit-pacing, shoot.deep.deep-camera-move]
sources:
- S68
- S06
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["finish"]
---
<p>Subtitle delivery is not transcription alone. SDH gives deaf and hard-of-hearing viewers dialogue, speaker identity and important sounds; each translation track must stand on its own; audio description supplies visual information needed to follow the film. They share a timebase, but they cannot share one catch-all text track.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-subtitle-delivery-core">
  <img src="/images/diagrams/en/deep-subtitle-delivery.svg" width="1280" height="720" alt="Flowchart showing separate SDH, multilingual subtitle and audio description branches from locked picture to regional player acceptance.">
  <figcaption>Choose the format and safe area for the release region and player first, then decide which tracks ship separately; the three branches must not become one tiny bilingual cue.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="cutting-points-core">
  <img src="/images/diagrams/en/cutting-points.svg" width="1280" height="720" alt="Comparison diagram of Subtitle delivery: SDH, multilingual, audio description and Cut Points: Hand Off Information, Action, Eye Line and Sound.">
  <figcaption>Compare <a href="https://learn.tvcn.org/en/article/cutting-points/">Cut Points: Hand Off Information, Action, Eye Line and Sound</a>: check whether Four checks cover information, action, eye line and sound, then verify Turn locked picture here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

<h2>Task and answer</h2>
<p>The task is to turn one locked master into usable SDH, multilingual subtitles and, where required, audio description. Freeze the picture version, timebase and release region first, then build a delivery matrix. Verify subtitle text, sound labels, translation and description separately. A successful upload does not prove that the result is readable or audible.</p>
<p>The worked example below uses a fictional 75-second exercise. Its numbers demonstrate timecodes, file naming and reading-rate calculations. They are not client results or platform review outcomes.</p>

<h2>When to use it</h2>
<div class="table-scroll"><table class="data-table"><caption>Conditions to settle before authoring</caption><thead><tr><th>Condition</th><th>Where to confirm it</th><th>Common mistake or limit</th></tr></thead><tbody>
<tr><td>Picture is locked and the version behind every cue is identified</td><td>Edit project version, reference filename, duration and frame rate</td><td>Timing the final subtitles against an unlocked proxy, then exporting against another cut</td></tr>
<tr><td>Release country or region, account region and target player are written down</td><td>Distribution brief, official platform help pages and upload account</td><td>Treating one region's format, line or automatic-caption policy as global</td></tr>
<tr><td>The order distinguishes SDH, translation, or both</td><td>Accessibility request, distribution agreement and audience languages</td><td>Calling a foreign-dialogue translation SDH while omitting speakers and key sounds</td></tr>
<tr><td>The description path is a separate audio track, alternate web playback or script only</td><td>Player capability, platform audio specification and brief</td><td>Delivering narration without the matching master or a way to play it</td></tr>
<tr><td>Dialogue, speaker list and important sounds are traceable</td><td>Script, sound list, final mix and picture</td><td>Guessing speakers from automatic transcription or omitting a sound because it is hard to hear</td></tr>
</tbody></table></div>
<p>Platform rules apply to the target account and release region. On 2026-11-28, this article reviewed W3C format and accessibility material, not any single platform's upload backend. Recheck the official help pages for the relevant region before upload and record the date.</p>

<h2>Delivery inputs and outputs</h2>
<div class="table-scroll"><table class="data-table"><caption>A matrix prevents missing tracks and wrong versions</caption><thead><tr><th>Input</th><th>Preflight check</th><th>Output</th><th>Acceptance evidence</th></tr></thead><tbody>
<tr><td>Locked reference video</td><td>Version, frame rate, start timecode, aspect ratio and duration</td><td>Timing reference; commercial delivery need not include another copy</td><td>Subtitles align at the opening, middle and ending</td></tr>
<tr><td>Dialogue and speaker list</td><td>Audition every line; mark off-screen voice, phone and narration</td><td>One complete SDH track per language</td><td>Speakers are identifiable and key dialogue is not missing</td></tr>
<tr><td>Important sound list</td><td>Decide whether doors, alarms and music changes affect understanding</td><td>Sound labels integrated into SDH</td><td>Key sound information survives with picture muted</td></tr>
<tr><td>Language versions and glossary</td><td>Names, brands and forms of address agree; each track uses one primary language</td><td>Independent subtitle file for each language</td><td>Language label, filename and track title agree</td></tr>
<tr><td>Visual information and final mix</td><td>Find essential action, on-screen text and spatial relations in dialogue gaps</td><td>Description script and, when required, a separate description mix</td><td>Description does not cover key dialogue and has a defined playback path</td></tr>
<tr><td>Destination specification</td><td>Format, encoding, language labels, safe area, naming and packaging</td><td>Delivery package, manifest and change record</td><td>Full playback after import into the target player or test page</td></tr>
</tbody></table></div>

<h2>How to do it</h2>
<ol>
<li>Freeze the timing reference. Record the reference filename, frame rate, start timecode and duration. Subtitles, description scripts and issue records must all cite that version.</li>
<li>Separate the audience tasks. SDH carries dialogue, speakers and important sounds; each translation stays in one language; description covers visual information in its own document.</li>
<li>Check content before timing. Compare every line with the final mix and flag uncertainty. Establish speakers and sound sources before moving cue boundaries.</li>
<li>Break cues by meaning. Judge pauses and reading speed while watching the picture. Move a whole cue boundary when needed instead of shrinking the type.</li>
<li>Position for the target frame. Check the subtitle safe area, the project's line limit and key action. Test landscape web video and portrait phone video separately.</li>
<li>Choose format by destination. Prefer WebVTT for a web player after checking its documentation; use SRT for exchange. Convert to TTML or IMSC1 only when the destination requires it, then verify again.</li>
<li>Validate in an unfamiliar playback path. Import the exported files and play from beginning to end. Check language labels, sync, readability and the route into description; record every issue.</li>
</ol>
<p>The order contains expensive rework early. Until picture version and regional specification are fixed, cue layout and positioning may all change.</p>

<h2>Format decisions</h2>
<div class="table-scroll"><table class="data-table"><caption>Choose by use before choosing by extension</caption><thead><tr><th>Delivery situation</th><th>First choice</th><th>Alternative</th><th>How to verify</th></tr></thead><tbody>
<tr><td>Own website or HTML5 player</td><td>External WebVTT track with language and default-track settings from player documentation</td><td>SRT exchange master; TTML when platform styling is required</td><td>Load in the target browser and check line breaks, placement and track switching</td></tr>
<tr><td>A partner requests a generic subtitle exchange</td><td>SRT with speaker and important-sound labels intact</td><td>CSV glossary or proofing copy as support, never as a subtitle replacement</td><td>Import into the editing system and player; check timecodes and encoding</td></tr>
<tr><td>The platform requires TTML or IMSC1</td><td>Convert from the approved subtitle master while preserving language and timing maps</td><td>A platform-supported subtitle authoring workflow</td><td>Use platform preview to inspect font substitution, line height and placement</td></tr>
<tr><td>No selectable subtitle track is available</td><td>Open captions as an explicitly approved alternative</td><td>Retain the switchable SRT or WebVTT master</td><td>Check obstruction and readability on the smallest target screen</td></tr>
<tr><td>Two languages are required</td><td>Two independent, complete subtitle tracks</td><td>Two separate playback versions</td><td>Switch to each language and confirm no residual text from the other</td></tr>
<tr><td>Audio description is required</td><td>Separate description audio plus script, packaged for the player's capabilities</td><td>A described video version or alternate web playback</td><td>Play the described version in full and confirm key sounds remain audible</td></tr>
</tbody></table></div>
<p>These are engineering choices, not platform promises. Upload support, forced narratives, default language and audio-track count must come from the current official specification for the destination region.</p>

<h2>Worked example: 75 seconds with two SDH tracks and English description</h2>

Set-up: a fictional 1920×1080, 25 fps exercise starting at 00:00:00:00 and lasting 75 seconds. Lin searches a kitchen table for keys, a door slams off-screen, then Lin runs to the exit; the brief requires English SDH, Spanish SDH, an English description script and 1 full-length description mix.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Check the reference: 75.000 seconds, 25 fps, starting at 00:00:00:00 | 1 frame-rate and start record with 0 unlocked proxies used for final timing |
| 2 | First cue 10 characters over 2.8 seconds: 10÷2.8=3.57 characters per second | 1 reading-rate figure with the whole sentence kept |
| 3 | English 28 characters without spaces over 2.8 seconds: 28÷2.8=10.00 | 1 comparison figure with 0 overlapping lines |
| 4 | Sound label 7 characters over 2.4 seconds: 7÷2.4=2.92 | 1 label synced to the on-screen sound source |
| 5 | Place description at 00:00:18-00:00:22 in a 4-second gap | 1 dialogue-free window with 0 description over speech |
| 6 | Deliver WebVTT masters, SRT copies and a 75-second WAV | 1 manifest records version, region, format and review date |

What goes wrong: if step 5 description covers key dialogue, it was written before the mix with no reserved window. Mark no-go zones in the final mix, fit the description into the 4-second gap or deliver a separate described version and listen through once in full.
Final decision: matching frame rate and start, 1 rate figure per SDH track and 0 description over dialogue in the 4-second gap; deliver as separate tracks, never burned-in bilingual.

<h2>Failures and fixes</h2>
<div class="table-scroll"><table class="data-table"><caption>Different symptoms require different repairs</caption><thead><tr><th>Symptom</th><th>Actual cause</th><th>Fix</th></tr></thead><tbody>
<tr><td>The opening aligns but the ending drifts earlier or later</td><td>Subtitles were authored at 24 fps against 25 fps picture, or the reference version changed</td><td>Recheck frame rate and reference hash; rebuild the timing map from the locked master and sample opening, middle and ending</td></tr>
<tr><td>Automatic transcription is accurate but speakers remain unclear</td><td>Only words were proofread; no speaker or off-screen source map exists</td><td>Add speaker labels and verify phone, narration and off-screen sources; check sustained readability on the target picture</td></tr>
<tr><td>Both languages shrink into two lines and disappear on a phone</td><td>Translation was treated as an add-on to SDH instead of a separate track</td><td>Split the language tracks, rebreak cues by meaning and remove the incentive to shrink type</td></tr>
<tr><td>Description covers a key line</td><td>Description was written before the final mix and no exclusion window was reserved</td><td>Mark forbidden windows against the final mix; shorten or relocate description, or create a separate described version, then listen in full</td></tr>
<tr><td>Import changes fonts, loses styling or strips sound labels</td><td>The destination format or player does not support the source treatment</td><td>Keep a plain-text master and rebuild minimal styling to the destination specification; approve only after preview</td></tr>
<tr><td>The web player works but platform upload fails</td><td>WebVTT was assumed to be universal</td><td>Stop repeated uploads; convert to the official regional specification and record format, account region and review date</td></tr>
</tbody></table></div>

<h2>Acceptance checklist</h2>
<ul>
<li>[ ] Reference version, frame rate, start timecode and duration match the record.</li>
<li>[ ]One opening, middle and ending sample each show no cumulative subtitle or description drift.</li>
<li>[ ]Every SDH cue includes required dialogue, speaker identity and sounds that affect understanding.</li>
<li>[ ]Each language is complete and independent; filename, language label and track title agree.</li>
<li>[ ]Obstruction, line count and reading speed are checked on the target frame and smallest target screen.</li>
<li>[ ]Description uses only permitted windows and does not mask key dialogue or sound.</li>
<li>[ ]The route to separate audio, a described version or alternate playback has been clicked and tested.</li>
<li>[ ]Official platform specifications for the target region have been rechecked and dated; unsupported items are listed.</li>
<li>[ ]The manifest, failure fixes and unresolved issues travel with the package.</li>
</ul>

<h2>Reusable output</h2>
<p>Duplicate the record template for each locked master and release region. It includes the input-output matrix, format decisions, timecoded issues, platform review dates and sign-off fields.</p>
<p><a href="../../../assets/templates/deep-subtitle-delivery-record.en.md" download>Download the subtitle delivery record template (Markdown)</a></p>

<h2>Limits</h2>
<li>A two-line limit or a project reading-rate ceiling is a production constraint, not a universal regional or platform rule. Confirm actual values in the brief and destination specification.</li>
<li>SDH, translation and audio description serve different audience tasks. Translation does not automatically add important sounds, and a description script is not automatically a playable full audio track.</li>
<li>Automatic transcription, machine translation and speech synthesis can create drafts, but speakers, terminology, timing windows and final playback still require human review.</li>
<li>This article reports no client acceptance, platform upload test or human readability trial. The example demonstrates only a reproducible file and timecode structure.</li>
<li>W3C material supports format and accessibility concepts, not creative recommendations or platform acceptance. Community guidelines are not a method source for this article.</li>
</ul>

<figure class="article-photo" data-media-id="photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-400.webp 640w, /assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-bitwig3-2-1-arranger-devices-screen-sample-magic-dem-800.webp" alt="Licensed stock context photo related to Subtitle delivery: SDH, multilingual, audio description (not a test of this page)" width="1280" height="698" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitle delivery: SDH, multilingual, audio description. <span class="media-credit">Photo: Kyler Chin · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-140517-n-hg258-004-14021226777" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-140517-n-hg258-004-14021226777-400.webp 640w, /assets/media/derived/photo-post-140517-n-hg258-004-14021226777-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-140517-n-hg258-004-14021226777-800.webp" alt="Licensed stock context photo related to Subtitle delivery: SDH, multilingual, audio description (not a test of this page)" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitle delivery: SDH, multilingual, audio description. <span class="media-credit">Photo: United States Navy Band from Washington, D.C., USA · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- DEEP_DIVE_END -->

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Ofcom: Guidelines on providing TV and on-demand access services](https://www.ofcom.org.uk/siteassets/resources/documents/tv-radio-and-on-demand/broadcast-codes/other-codes/ofcoms-guidelines-on-providing-tv-and-on-demand-access-services.pdf) — checked 2026-12-27. Supports the subtitle accuracy, readability and audio-description quality requirements statements in "Subtitle delivery: SDH, multilingual, audio description"; follow the current official page for exact terms and values.
- [S68] [W3C: WebVTT specification](https://www.w3.org/TR/webvtt1/) — Accessed 2026-11-28. Used to check WebVTT timecodes, cue structure and track text; not used to prove platform acceptance or validate the example reading rate.
- [S06] [W3C: Captions and subtitles](https://www.w3.org/WAI/media/av/captions/) — Accessed 2026-11-28. Used to check caption, speaker, important-sound and accessibility concepts; actual format, line count and playback remain subject to the project and regional specification. Sources and further reading

<!-- SOURCES_END -->

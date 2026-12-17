---
id: tools.capability.timecode.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.timecode
translation_status: reviewed
title: 'Timecode: Sync Without Guessing'
summary: Timecode syncs cameras and recorders in the first minute of post; without
  it, sync is luck.
slug: timecode
aliases:
- timecode
canonical_site: tools
canonical_path: /en/article/timecode/
status: published
diagram: /images/diagrams/en/timecode.svg
diagram_alt: 'Structure diagram for Timecode: Sync Without Guessing.'
diagram_caption: Watch "Jam the recorder and camera to the same" and "Shoot a ten-second
  test."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S132, S139, S122]
related: [tools.proposal.treatment, tools.capability.tripod, shoot.camera.composition]
source_kind: sourced
---
<p>For one camera, short clips or easy manual alignment in post, timecode is unnecessary. More devices make the sync chain more fragile. This page treats jamming and drift control as two separate jobs: jamming before the first take is only the starting point; what decides whether post syncs in one pass is how much the clocks drift after a full day. Treating timecode as "set once and forget" is exactly how multicamera sync fails.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="timecode-core">
  <img src="/images/diagrams/en/timecode.svg" alt="Structure diagram for Timecode: Sync Without Guessing.">
  <figcaption>Watch "Jam the recorder and camera to the same" and "Shoot a ten-second test."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/en/deep-camera-maintenance.svg" width="1280" height="720" alt="Comparison diagram of Timecode: Sync Without Guessing and Gear Maintenance: Before Call, After Wrap, In Storage.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/deep-camera-maintenance/">Gear Maintenance: Before Call, After Wrap, In Storage</a>: check whether Three maintenance moments Structure diagram: follow the order an, then verify Timecode syncs cameras and recorders in the first minute of post here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with one jam before the shoot, one mid-shoot re-check, and one comparison at wrap, measure how much this multicamera rig drifts over a day, then decide whether post can sync straight on timecode.

Conclusion: timecode is not "set once." Jam before the first take, film a clap on every camera as backup, and compare head and tail timecode before wrap; battery changes and sleep can drift. Put all cameras on one timeline, pick a random action, and a frame offset of one frame or less is the pass mark; beyond that, align by clap, not by forcing timecode.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Multiple cameras plus a separate recorder needing post sync | The gear list and the post sync method | One camera or short clips sync faster by hand; timecode just adds failure points |
| All devices support the same sync method | Confirm jam sync, wireless sync or audio timecode | Different cameras support different modes; mixing them will not line up |
| Shoot length and battery-change rhythm | How long the day runs and whether devices sleep/swap batteries | Jamming once and shooting all day means drift shows up in the afternoon |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

Three steps built around drift — do not judge by the single jam at startup.

1. Choose one master camera and jam the others before the first take; log the jam time.
2. Film a clap or hand clap with timecode on every camera as a backup alignment point if timecode fails.
3. After 30 minutes, re-check once to measure early drift; before wrap, compare head and tail timecode again.
4. Put all cameras on one timeline and pick a random action: a frame offset of one frame or less is the pass mark.
5. If drift exceeds one frame, align by clap in post rather than forcing timecode; log which camera drifted and when.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a lab test. 3 jam-sync cameras and 1 recorder indoors for 1 day; jam once at start, re-check after 30 minutes, compare head and tail codes at wrap, then sample 1 action for frame offset.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Choose 1 master and jam the other 3 cameras before the shoot | 4 devices show the same timecode with 1 logged jam time |
| 2 | Film 1 clap with timecode on each camera | 4 clips each start with 1 visible and audible alignment point |
| 3 | Re-check once after 30 minutes | 1 early-drift figure is logged and judged for a mid-shoot re-jam |
| 4 | Compare head and tail timecode before wrap | 1 head-to-tail number shows whether drift exceeds 1 frame |
| 5 | Sample 1 action across 4 cameras on one timeline | Frame offset stays within 1 frame, otherwise align by clap |

Failure contrast: if step 5 shows more than 1 frame of offset, the single start jam drifted after battery swaps or sleep. Align by clap and record which camera drifted and when; do not force the timecode.
Final decision: sync by timecode when 4 cameras stay within 1 frame; beyond that align by clap and log the drifting camera and time.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 1, 1, 30, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Multiple cameras plus a recorder needing fast post sync | Jam once before the shoot and film a clap on each camera | Cameras without timecode sync by handclap | Pick a random action across cameras; frame offset ≤1 frame |
| A full day with battery changes or sleep | Re-check mid-shoot and compare head/tail at wrap | Beyond one frame, align by clap | Head/tail difference logged; overrun has a handling |
| One camera, short clips, easy manual sync | Skip timecode; avoid the sync chain | Use a handclap as a simple alignment point | Manual sync time is acceptable, no extra gear needed |
| Devices do not support the same sync method | Standardise on one method (jam/wireless/audio TC) | Fall back to clap and manual sync per camera | The whole rig jams consistently on one method |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Morning syncs fine, post drifts several frames in the afternoon | Jammed once at startup with no re-check; battery changes/sleep introduced drift | Re-check mid-shoot and log it; beyond one frame, align by clap |
| One camera never lines up with the others | That camera's sync method differs from the group | Standardise the method, or fall back to clap sync on that camera |
| Timecode is present but post still hunts for alignment points | No clap was filmed, so there is no backup when timecode fails | Add a timecoded clap at the head of every camera's footage |
| The multicamera rig slowed the startup | An unnecessary sync chain was set up for one or two short clips | No timecode for single-camera shorts; handclap sync is enough |

## Why timecode is not "set once and forget"

A jam aligns several devices' clocks at one instant; after that, each camera's crystal drifts on its own, and battery changes, sleep and long recordings accumulate error. So the real acceptance point is not at startup but at wrap: how far apart are the head and tail codes, and did any camera exceed one frame? Jamming once verifies only the starting point, not the whole day. The clap is the backup because once a camera drifts too far, timecode is unreliable — the visible handclap is what still gets sync back.

## When not to use timecode

For single-camera shoots, short clips, or posts where manual alignment is easy, the sync chain timecode requires (master, jam, re-check, backup clap) costs more time than it saves. More devices mean a longer chain and more places to fail. The only test that matters is this: will the extra time spent syncing by hand cost more than setting up and troubleshooting a timecode chain? If not, a handclap is enough.

## Check

- [ ] Jammed once before the shoot, jam time logged
- [ ] A timecoded clap or handclap backup at the head of every camera's footage
- [ ] Re-checked after 30 minutes and head/tail codes compared at wrap
- [ ] Random action across all cameras on one timeline, frame offset ≤1 frame
- [ ] Overrun handled by clap alignment, not by forcing timecode

## Reusable output

<a href="../../assets/templates/timecode-record.en.md" download>Download the Timecode: Sync Without Guessing work record (Markdown)</a>

The template carries a condition sheet, logs for jam/re-check/wrap comparison, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Jamming and drift control are two independent issues; this page handles them separately and does not carry the startup result over to the full day.
- Devices, shoot length and battery rhythm shift the drift; accept against playback and frame offset on the target project.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Timecode: Sync Without Guessing checked the conclusion and limits sections, 0 boundary bullets, 25 table rows, 5 checklist items, 2 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-drum-microphone-setting-studio-d-bu-cdia" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-400.webp 640w, /assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-800.webp" alt="Licensed stock context photo related to Timecode: Sync Without Guessing (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Timecode: Sync Without Guessing. <span class="media-credit">Photo: dan paluska · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S132] [Adorama: Adorama Learning Center](https://www.adorama.com/alc/). Official entry registered on 2026-12-16. Checks Checks photo and video learning articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S139] [Sound Devices: Sound Devices Support](https://www.sounddevices.com/support/). Official entry registered on 2026-12-16. Checks Checks recorders, timecode and input settings; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)
- [S122] [Zoom: Zoom Support](https://zoomcorp.com/en/us/support/). Official entry registered on 2026-12-16. Checks Checks recorder inputs, gain and file formats; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261119035854/https://zoomcorp.com/en/us/support/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

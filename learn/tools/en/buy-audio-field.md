---
id: tools.guide.buy-audio-field.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-audio-field
translation_status: reviewed
title: 'Field Recorder: Channels, 32-bit Float, and Timecode'
summary: A field recorder is not about track count. It is about whether one lost channel has a backup, a wrong gain can be saved, and post can sync to timecode.
slug: buy-audio-field
aliases:
- buy-audio-field
canonical_site: tools
canonical_path: /en/article/buy-audio-field/
status: published
diagram: /images/diagrams/en/buy-audio-field.svg
diagram_alt: 'Check map for Field Recorder: Channels, 32-bit Float, and Timecode: conditions, pass lines and records.'
diagram_caption: 'Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S27
- S23
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-audio-first, tools.guide.buy-batteries, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-audio-field-core">
  <img src="/images/diagrams/en/buy-audio-field.svg" width="1280" height="720" alt="Check map for Field Recorder: Channels, 32-bit Float, and Timecode: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Field Recorder: Channels, 32-bit Float, and Timecode from a spec sheet into a purchase decision you can put in a project file.

Conclusion: A field recorder is not about track count. It is about whether one lost channel has a backup, a wrong gain can be saved, and post can sync to timecode. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Field recording job | Fits list on this page: multi-channel, 32-bit float, timecode | Spec reduced to track count with no backup channel |
| Real rig | Check table: backup channel, wrong-gain recovery, timecode sync | Clipped gain without 32-bit float cannot be rescued |
| Post handoff | Timecode alignment test, invoice and warranty | No timecode means manual sync for every multi-camera take |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Channel | Two independent gain channels with no crosstalk | Two-person dialogue |
| 32-bit | Loud speech does not clip and playback is recoverable | Low gain plus shout test |
| Timecode | No drift between camera and recorder over 30 seconds | Timecode cable |
| Power | Swappable batteries for an eight-hour day | Battery compartment |
| Backup | Card removal does not stop recording / safety track | Dual-card test |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Recompute: camera and recorder hold timecode for 30 seconds with 0 drift, batteries last an 8-hour day, and all 5 checks including 2 independent gain channels pass before purchase.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Multicamera footage will not line up in post | The recorder has no timecode, or the cable to the camera is loose | Connect the timecode cable, shoot 30 seconds to confirm no drift, then roll |
| One channel clips and the whole interview is lost | Single-card recording with no safety track | Enable dual-card or a safety track; pull a card to confirm recording continues |
| A wrong gain cannot be rescued | 32-bit was treated as magic while the mic placement was wrong | Test low gain plus a shout for recoverability, and reposition the mic |
| Recording stops midway through the day | Battery runtime cannot cover a full day, with no swap window | Test for an eight-hour swappable day; carry enough spare batteries |

## Reusable output

<a href="../../../assets/templates/buy-audio-field-record.en.md" download>Download the Field Recorder: Channels, 32-bit Float, and Timecode check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Two people indoors: two channels are enough. Multicam/multiple outdoor subjects: at least four channels plus timecode. 32-bit float saves gain errors, not a misplaced mic; do not treat it as magic.</p><p><strong>Fits:</strong></p><ul><li>Two/multiple speakers, independent gain</li><li>Multicam timecode sync</li><li>Uncontrolled exterior, 32-bit safety</li></ul><p><strong>Does not fit:</strong></p><ul><li>Solo voiceover, phone is enough</li><li>Only camera reference audio</li><li>No post, direct delivery</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Connect two mics, one normal and one 20dB low, then shout to see whether 32-bit saves it. Pull one card and check recording continues on the other. Feed timecode to camera and shoot 30 seconds to sync.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Channel</td><td>Two independent gain channels with no crosstalk</td><td>Two-person dialogue</td></tr><tr><td>32-bit</td><td>Loud speech does not clip and playback is recoverable</td><td>Low gain plus shout test</td></tr><tr><td>Timecode</td><td>No drift between camera and recorder over 30 seconds</td><td>Timecode cable</td></tr><tr><td>Power</td><td>Swappable batteries for an eight-hour day</td><td>Battery compartment</td></tr><tr><td>Backup</td><td>Card removal does not stop recording / safety track</td><td>Dual-card test</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,500–4,000</td><td>2-channel + 32-bit + basic mic</td><td>Timecode/dual card often missing</td></tr><tr><td>Main</td><td>¥4,000–10,000</td><td>4-channel + timecode + dual card + monitor</td><td>Wireless/mics extra</td></tr><tr><td>Advanced</td><td>¥10,000–30,000</td><td>8-channel, pro timecode, redundant power</td><td>Weight and rig</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Camera + small 32-bit recorder</li><li>Rent a multichannel recorder</li><li>Dual-system with clap sync</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Two mics, independent gain</li><li>Low gain + shout for 32-bit</li><li>Pull a card mid-record</li><li>30-second timecode test</li><li>Price batteries and cards</li></ol><figure data-media-id="tools-buy-audio-field-deep-check">
  <img src="/images/diagrams/en/tools-buy-audio-field-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Multicamera footage will not line up in post The recorder has no timecode, or the cable to the camera is loose Connect the timecode cable, shoot 30 seconds to confirm no drift, then roll". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "At least two independent gains." and note the date, conditions and observed result while running "Two mics, independent gain". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>At least two independent gains.</li><li>32-bit saves a loud clipping take.</li><li>Timecode stable for 30 seconds.</li><li>Card pull keeps recording or safety track.</li><li>Full-day power is swappable.</li><li>Headphone monitoring exists.</li></ul>


> Intent split: this page covers the practical details of "Field Recorder: Channels, 32-bit Float, and Timecode"; start with <a href="https://tools.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->





<figure class="article-photo" data-media-id="photo-tools-adapted-lens-on-mirrorless-camera-side-view" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-adapted-lens-on-mirrorless-camera-side-view-400.webp 640w, /assets/media/derived/photo-tools-adapted-lens-on-mirrorless-camera-side-view-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-adapted-lens-on-mirrorless-camera-side-view-800.webp" alt="Licensed stock context photo related to Field Recorder: Channels, 32-bit Float, and Timecode (not a test of this page)" width="1280" height="947" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Field Recorder: Channels, 32-bit Float, and Timecode. <span class="media-credit">Photo: Hallo3800 · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-neumann-u87-condenser-microphone-on-the-piano-studio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-neumann-u87-condenser-microphone-on-the-piano-studio-400.webp 640w, /assets/media/derived/photo-tools-neumann-u87-condenser-microphone-on-the-piano-studio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-neumann-u87-condenser-microphone-on-the-piano-studio-800.webp" alt="Licensed stock context photo related to Field Recorder: Channels, 32-bit Float, and Timecode (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Field Recorder: Channels, 32-bit Float, and Timecode. <span class="media-credit">Photo: Will Fisher from Richmond, VA, United States · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Audio Starter Kit](https://tvcn.org/en/article/tool-card-audio-kit/) upstream, [Set Safety: Cables, Heights, Roads](https://shoot.tvcn.org/en/article/set-safety/) downstream and [Buy Audio First: Mic, Noise Floor, and Gain](https://tools.tvcn.org/en/article/buy-audio-first/) sideways.

## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->


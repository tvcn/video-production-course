---
id: tools.guide.buy-audio-field.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-audio-field
translation_status: ai_edited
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
diagram_caption: 'The diagram lays out Field Recorder: Channels, 32-bit Float, and Timecode as a working sequence: first, Two mics, independent gain; next, Low gain + shout for 32-bit.'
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
test_context: 'Review setup for Field Recorder: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-audio-first, tools.guide.buy-batteries, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-audio-field-core">
 <img src="/images/diagrams/en/buy-audio-field.svg" width="1280" height="720" alt="Check map for Field Recorder: Channels, 32-bit Float, and Timecode: conditions, pass lines and records.">
 <figcaption>The diagram lays out Field Recorder: Channels, 32-bit Float, and Timecode as a working sequence: first, Two mics, independent gain; next, Low gain + shout for 32-bit.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>A field recorder is not about track count. It is about whether one lost channel has a backup, a wrong gain can be saved, and post can sync to timecode. For Field Recorder, confirm the real rig and conditions first, then tick every item in the check table; when a “Field Recorder: Channels, 32-bit Float, and Timecode” check fails, price and one standout spec are not reasons to buy.</strong></p>
<p>use one reproducible check to turn Field Recorder: Channels, 32-bit Float, and Timecode from a spec sheet into a purchase decision you can put in a project file.</p>

## Scope and limits

Review setup for Field Recorder: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.
<ul><li>Spec reduced to track count with no backup channel</li><li>Clipped gain without 32-bit float cannot be rescued</li><li>No timecode means manual sync for every multi-camera take</li></ul>

## Worked example

| Check | Pass line | Record |
|---|---|---|
| Channel | Two independent gain channels with no crosstalk | Two-person dialogue |
| 32-bit | Loud speech does not clip and playback is recoverable | Low gain plus shout test |
| Timecode | No drift between camera and recorder over 30 seconds | Timecode cable |
| Power | Swappable batteries for an eight-hour day | Battery compartment |
| Backup | Card removal does not stop recording / safety track | Dual-card test |

Check the figures: camera and recorder hold timecode for 30 seconds with 0 drift, batteries last an 8-hour day, and all 5 checks including 2 independent gain channels pass before purchase.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Multicamera footage will not line up in post | The recorder has no timecode, or the cable to the camera is loose | Connect the timecode cable, shoot 30 seconds to confirm no drift, then roll |
| One channel clips and the whole interview is lost | Single-card recording with no safety track | Enable dual-card or a safety track; pull a card to confirm recording continues |
| A wrong gain cannot be rescued | 32-bit was treated as magic while the mic placement was wrong | Test low gain plus a shout for recoverability, and reposition the mic |
| Recording stops midway through the day | Battery runtime cannot cover a full day, with no swap window | Test for an eight-hour swappable day; carry enough spare batteries |

## Reusable output

<a href="../../../assets/templates/buy-audio-field-record.en.md" download>Download the Field Recorder: Channels, 32-bit Float, and Timecode check record (Markdown)</a>

<h2>First decision: which link is missing</h2><p>Two people indoors: two channels are enough. Multicam/multiple outdoor subjects: at least four channels plus timecode. 32-bit float saves gain errors, not a misplaced mic; do not treat it as magic.</p><p><strong>Fits:</strong></p><ul><li>Two/multiple speakers, independent gain</li><li>Multicam timecode sync</li><li>Uncontrolled exterior, 32-bit safety</li></ul><p><strong>Does not fit:</strong></p><ul><li>Solo voiceover, phone is enough</li><li>Only camera reference audio</li><li>No post, direct delivery</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Connect two mics, one normal and one 20dB low, then shout to see whether 32-bit saves it. Pull one card and check recording continues on the other. Feed timecode to camera and shoot 30 seconds to sync.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Channel</td><td>Two independent gain channels with no crosstalk</td><td>Two-person dialogue</td></tr><tr><td>32-bit</td><td>Loud speech does not clip and playback is recoverable</td><td>Low gain plus shout test</td></tr><tr><td>Timecode</td><td>No drift between camera and recorder over 30 seconds</td><td>Timecode cable</td></tr><tr><td>Power</td><td>Swappable batteries for an eight-hour day</td><td>Battery compartment</td></tr><tr><td>Backup</td><td>Card removal does not stop recording / safety track</td><td>Dual-card test</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. The price bands below describe the minimum kit for a real Field Recorder project, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,500–4,000</td><td>2-channel + 32-bit + basic mic</td><td>Timecode/dual card often missing</td></tr><tr><td>Main</td><td>¥4,000–10,000</td><td>4-channel + timecode + dual card + monitor</td><td>Wireless/mics extra</td></tr><tr><td>Advanced</td><td>¥10,000–30,000</td><td>8-channel, pro timecode, redundant power</td><td>Weight and rig</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Camera + small 32-bit recorder</li><li>Rent a multichannel recorder</li><li>Dual-system with clap sync</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If a Field Recorder check fails, do not tell yourself post will fix it.</p><ol><li>Two mics, independent gain</li><li>Low gain + shout for 32-bit</li><li>Pull a card mid-record</li><li>30-second timecode test</li><li>Price batteries and cards</li></ol>## Checks before buying

- [ ] Two mics, independent gain
- [ ] Low gain + shout for 32-bit
- [ ] Pull a card mid-record
- [ ] 30-second timecode test
- [ ] Price batteries and cards
- [ ] Total “Field Recorder: Channels, 32-bit Float, and Timecode” spend checked beyond the sticker price: cards, batteries, adapters, stands, software, repair.
- [ ] For “Field Recorder: Channels, 32-bit Float, and Timecode”, the check used real camera files and footage rather than a spec sheet.

<figure data-media-id="tools-buy-audio-field-deep-check">
 <img src="/images/diagrams/en/tools-buy-audio-field-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check terms, method and boundaries against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terms, method and boundaries against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->

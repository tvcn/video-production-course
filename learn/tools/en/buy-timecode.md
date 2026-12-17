---
id: tools.guide.buy-timecode.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-timecode
translation_status: reviewed
title: 'Buying Timecode: Drift, Sync, and Battery'
summary: Timecode is not automatic for multicam, but when needed, drift and sync stability matter more than looks. Test eight-hour drift before deciding how many units.
slug: buy-timecode
aliases:
- buy-timecode
canonical_site: tools
canonical_path: /en/article/buy-timecode/
status: published
diagram: /images/diagrams/en/buy-timecode.svg
diagram_alt: 'Check map for Buying Timecode: Drift, Sync, and Battery: conditions, pass lines and records.'
diagram_caption: 'Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S23
- S67
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-tripod, tools.guide.buy-tripod-fluid, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-timecode-core">
  <img src="/images/diagrams/en/buy-timecode.svg" width="1280" height="720" alt="Check map for Buying Timecode: Drift, Sync, and Battery: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying Timecode: Drift, Sync, and Battery from a spec sheet into a purchase decision you can put in a project file.

Conclusion: Timecode is not automatic for multicam, but when needed, drift and sync stability matter more than looks. Test eight-hour drift before deciding how many units. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Eight-hour drift | Start with the answer: test drift before choosing count | Bought on looks and price; multi-cam still won't align |
| Sync method | Check table: jam, continuous sync, battery life | Sync lost mid-day and post must align by hand |
| Device compatibility | Camera/recorder ports, firmware, warranty | Right clock, wrong connector: it never enters the workflow |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Drift | 8 hours <1 frames | Long-run comparison |
| Sync | Three cameras share code, no offset | Three-camera test |
| Battery | No timecode break during battery swap | Battery swap mid-shoot |
| Interface | Camera and recorder can connect | On-site cabling |
| Metadata | Readable in post | Import test |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Quantified recheck: record 8-hour drift under 1 frame, three-camera sync and at least 2 hours of continuous logging as three checkable values; if one has no record, it does not pass.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Three cameras drift apart by the afternoon | The timecode generator drifts; long-term stability was never tested | Run an eight-hour drift test; beyond one frame, replace it or align by clap |
| Timecode breaks when swapping batteries | The unit lacks battery-swap holdover | Test continuity across a swap; if it breaks, use a model with holdover |
| Master and recorder ports will not connect | The connector does not match the camera/recorder | Check ports before the shoot; if incompatible, change the cable or model |
| Post cannot read timecode metadata | Timecode was not written into file metadata | Shoot a clip and confirm post can read it; if not, change the setting |

## Reusable output

<a href="../../../assets/templates/buy-timecode-record.en.md" download>Download the Buying Timecode: Drift, Sync, and Battery check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Single camera with a clap does not need timecode. Buy when multicam, multiple days, no clap, or automatic audio sync is required. Confirm whether the camera/recorder accepts timecode or only outputs; output-only needs an extra sync strategy.</p><p><strong>Fits:</strong></p><ul><li>Multicam/multi-day</li><li>No clap/automatic sync</li><li>Separate audio recording</li></ul><p><strong>Does not fit:</strong></p><ul><li>Single camera with clap</li><li>Camera has no TC interface</li><li>No multicam in post</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Start three devices together, run eight hours (or at least two), and compare code. Swap batteries mid-run and check hold. Write timecode into audio files and import to post to see whether it is recognized.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Drift</td><td>8 hours &lt;1 frames</td><td>Long-run comparison</td></tr><tr><td>Sync</td><td>Three cameras share code, no offset</td><td>Three-camera test</td></tr><tr><td>Battery</td><td>No timecode break during battery swap</td><td>Battery swap mid-shoot</td></tr><tr><td>Interface</td><td>Camera and recorder can connect</td><td>On-site cabling</td></tr><tr><td>Metadata</td><td>Readable in post</td><td>Import test</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥300–800</td><td>One basic unit</td><td>Limited drift/interfaces</td></tr><tr><td>Main</td><td>¥800–2,000</td><td>Two/three-unit kit + cables</td><td>Battery/mounts</td></tr><tr><td>Advanced</td><td>¥2,000–6,000</td><td>Multi-camera sync, pro TC</td><td>Frequency/metadata</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Clap + manual sync</li><li>Recorder built-in TC</li><li>Rent a TC kit</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Confirm camera TC interface</li><li>Run three devices 2–8 hours</li><li>Swap battery mid-run</li><li>Import and read metadata</li><li>Price cables/mounts</li></ol><figure data-media-id="tools-buy-timecode-deep-check">
  <img src="/images/diagrams/en/tools-buy-timecode-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Three cameras drift apart by the afternoon The timecode generator drifts; long-term stability was never tested Run an eight-hour drift test; beyond one frame, replace it or align by clap". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "&lt;1 frame drift in 8 hours." and note the date, conditions and observed result while running "Confirm camera TC interface". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>&lt;1 frame drift in 8 hours.</li><li>Three cameras share code.</li><li>Battery swap does not break code.</li><li>Camera/recorder connects.</li><li>Post reads metadata.</li><li>Cables/mounts included.</li></ul>

<!-- BUY_DECISION_TABLE -->
<h2>Decision table: choose by budget and use</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Your situation</th><th>Choose</th><th>Do not buy / watch</th></tr></thead><tbody><tr><td>Budget is ¥300–800 and the job needs: One basic unit</td><td>Take the Entry band and verify it item by item with this page's test protocol</td><td>Limited drift/interfaces</td></tr><tr><td>Budget is ¥800–2,000 and the job needs: Two/three-unit kit + cables</td><td>Take the Main band and verify it item by item with this page's test protocol</td><td>Battery/mounts</td></tr><tr><td>Budget is ¥2,000–6,000 and the job needs: Multi-camera sync, pro TC</td><td>Take the Advanced band and verify it item by item with this page's test protocol</td><td>Frequency/metadata</td></tr><tr><td>One-off shoot or unclear needs</td><td>Rent or borrow first and verify with this page's checklist</td><td>Do not buy the advanced band for a single project</td></tr></tbody></table></div>



<figure class="article-photo" data-media-id="photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-400.webp 640w, /assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-800.webp" alt="Licensed stock context photo related to Buying Timecode: Drift, Sync, and Battery (not a test of this page)" width="1280" height="554" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Timecode: Drift, Sync, and Battery. <span class="media-credit">Photo: Fotografie und Bildbearbeitung von PantheraLeo1359531 😺 (talk) / Konsolenhardware von Nintendo · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-digico-quantum-852-digital-mixing-console-202507-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-400.webp 640w, /assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-800.webp" alt="Licensed stock context photo related to Buying Timecode: Drift, Sync, and Battery (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Timecode: Drift, Sync, and Battery. <span class="media-credit">Photo: TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Music performance case: clear rights, sync picture and sound](https://tvcn.org/en/article/case-music-performance-composite/) upstream, [Multicam: sync, coverage, blocking](https://shoot.tvcn.org/en/article/deep-multicam/) downstream and [Buying Batteries: Capacity, Communication, and Safety](https://tools.tvcn.org/en/article/buy-batteries/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
<!-- SOURCES_END -->


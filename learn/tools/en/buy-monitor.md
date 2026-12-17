---
id: tools.guide.buy-monitor.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-monitor
translation_status: reviewed
title: 'Buying a Monitor: Brightness, Gamut, and Latency'
summary: A monitor is not a bigger screen. It must be bright enough outdoors, calibratable, and low-latency for focus; if one fails, the camera screen is better.
slug: buy-monitor
aliases:
- buy-monitor
canonical_site: tools
canonical_path: /en/article/buy-monitor/
status: published
diagram: /images/diagrams/en/buy-monitor.svg
diagram_alt: 'Check map for Buying a Monitor: Brightness, Gamut, and Latency: conditions, pass lines and records.'
diagram_caption: 'Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S24
- S26
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-monitor-hdr, tools.guide.buy-nas-raid, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-monitor-core">
  <img src="/images/diagrams/en/buy-monitor.svg" width="1280" height="720" alt="Check map for Buying a Monitor: Brightness, Gamut, and Latency: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying a Monitor: Brightness, Gamut, and Latency from a spec sheet into a purchase decision you can put in a project file.

Conclusion: A monitor is not a bigger screen. It must be bright enough outdoors, calibratable, and low-latency for focus; if one fails, the camera screen is better. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Outdoor brightness | Start with the answer: visible on location | Fine indoors, unreadable in sunlight |
| Colour and calibration | Check table: gamut, calibration, LUT | Grading to an uncalibrated screen shifts everything later |
| Latency and power | Focus assist lag, HDMI lock, battery and warranty | Lag or wrong focus peaking slows the follow focus |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Brightness | Shadows remain visible in outdoor daylight | Window side or outdoors |
| Color gamut | Rec.709 No obvious color cast on the chart | Calibrated color chart |
| LUT | 3D LUT Loads correctly | Log Footage |
| Latency | No obvious lag on moving subjects | Lateral move or hand wave |
| Interface | SDI/HDMI With locked power | On-site cabling |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Quantified recheck: record brightness (1000 nits), 3D LUT loading and a Rec.709 color chart as three checkable values; if one has no record, it does not pass.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Shadow detail is invisible in daylight | Brightness is insufficient; looking fine indoors says nothing outdoors | Shoot in daylight and check shadows; if unreadable, use a brighter monitor or hood |
| Rec.709 colour chart does not match, monitoring is off | The panel is uncalibrated or inaccurate | Compare against a chart; if it shifts noticeably, calibrate or use a wider-gamut monitor |
| Moving subjects smear and focus cannot be judged | Display latency is high and focus judgement is distorted | Film a moving subject and check lag; if it trails, use a low-latency monitor |
| The power connector loosens and it dies mid-shoot | Locking SDI/HDMI and power were not confirmed | Use locking connectors and power, and check the connection before rolling |

## Reusable output

<a href="../../../assets/templates/buy-monitor-record.en.md" download>Download the Buying a Monitor: Brightness, Gamut, and Latency check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>500 nits is enough indoors; outdoors needs 1000+ or a hood. Do not buy on specs: bring the camera, your Log footage, load a LUT, and shoot a moving object to check latency.</p><p><strong>Fits:</strong></p><ul><li>Exterior/high light, high nits</li><li>Grade/multicam, LUT and calibration</li><li>Focus pulling, low latency</li></ul><p><strong>Does not fit:</strong></p><ul><li>Indoor locked-off, camera screen is enough</li><li>Client viewing only, no calibration</li><li>Very low budget, buy light/audio first</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Take the monitor to a window/outdoors and see whether shadows remain visible at 1000 nits. Connect the camera, load the project LUT, compare with the camera screen. Shoot a moving object and check smear/lag.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Brightness</td><td>Shadows remain visible in outdoor daylight</td><td>Window side or outdoors</td></tr><tr><td>Color gamut</td><td>Rec.709 No obvious color cast on the chart</td><td>Calibrated color chart</td></tr><tr><td>LUT</td><td>3D LUT Loads correctly</td><td>Log Footage</td></tr><tr><td>Latency</td><td>No obvious lag on moving subjects</td><td>Lateral move or hand wave</td></tr><tr><td>Interface</td><td>SDI/HDMI With locked power</td><td>On-site cabling</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,000–3,000</td><td>5–7 inch, 500 nits, HDMI</td><td>Limited outdoors/calibration</td></tr><tr><td>Main</td><td>¥3,000–8,000</td><td>7 inch, 1000 nits, SDI, LUT</td><td>Battery/hood extra</td></tr><tr><td>Advanced</td><td>¥8,000–25,000</td><td>High brightness, wide gamut, pro calibration</td><td>Rig and power</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Camera screen + hood</li><li>Rent a high-bright monitor</li><li>Recorder with monitoring first</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Bring camera and Log footage</li><li>View at a window at 1000 nits</li><li>Load 3D LUT and compare</li><li>Moving object latency</li><li>Confirm SDI/power</li></ol><figure data-media-id="tools-buy-monitor-deep-check">
  <img src="/images/diagrams/en/tools-buy-monitor-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Shadow detail is invisible in daylight Brightness is insufficient; looking fine indoors says nothing outdoors Shoot in daylight and check shadows; if unreadable, use a brighter monitor or hood". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Shadows visible outdoors." and note the date, conditions and observed result while running "Bring camera and Log footage". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>Shadows visible outdoors.</li><li>Rec.709 can be calibrated.</li><li>3D LUT loads correctly.</li><li>No obvious focus lag.</li><li>SDI/HDMI and locking power.</li><li>Battery/hood in total price.</li></ul>

<!-- BUY_DECISION_TABLE -->
<h2>Decision table: choose by budget and use</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Your situation</th><th>Choose</th><th>Do not buy / watch</th></tr></thead><tbody><tr><td>Budget is ¥1,000–3,000 and the job needs: 5–7 inch, 500 nits, HDMI</td><td>Take the Entry band and verify it item by item with this page's test protocol</td><td>Limited outdoors/calibration</td></tr><tr><td>Budget is ¥3,000–8,000 and the job needs: 7 inch, 1000 nits, SDI, LUT</td><td>Take the Main band and verify it item by item with this page's test protocol</td><td>Battery/hood extra</td></tr><tr><td>Budget is ¥8,000–25,000 and the job needs: High brightness, wide gamut, pro calibration</td><td>Take the Advanced band and verify it item by item with this page's test protocol</td><td>Rig and power</td></tr><tr><td>One-off shoot or unclear needs</td><td>Rent or borrow first and verify with this page's checklist</td><td>Do not buy the advanced band for a single project</td></tr></tbody></table></div>



<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-trase" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-trase-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-trase-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-trase-800.webp" alt="Licensed stock context photo related to Buying a Monitor: Brightness, Gamut, and Latency (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying a Monitor: Brightness, Gamut, and Latency. <span class="media-credit">Photo: Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-blackmagic-design-pocket-cinema-camera-4k-491402-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491402-2-400.webp 640w, /assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491402-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491402-2-800.webp" alt="Licensed stock context photo related to Buying a Monitor: Brightness, Gamut, and Latency (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying a Monitor: Brightness, Gamut, and Latency. <span class="media-credit">Photo: Dennis Dudda · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [AI Asset and Commercial-Rights Checks](https://tvcn.org/en/article/method-ai-rights/) upstream, [Lighting Ratio: Measure the Relationship Before You Shoot](https://shoot.tvcn.org/en/article/ratio/) downstream and [Buying Wireless Lavs: Range, Dropouts, and Latency](https://tools.tvcn.org/en/article/buy-wireless-lav/) sideways.

## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S26] [ITU-R BT.2020](https://www.itu.int/rec/R-REC-BT.2020/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against BT.2020 UHD parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202192158/https://www.itu.int/rec/R-REC-BT.2020/en)
<!-- SOURCES_END -->


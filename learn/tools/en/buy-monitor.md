---
id: tools.guide.buy-monitor.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-monitor
translation_status: ai_edited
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
diagram_caption: 'Diagram at a glance — Buying a Monitor: Brightness, Gamut, and Latency: Bring camera and Log footage; after that, View at a window at 1000 nits.'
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
test_context: 'Review setup for Buying a Monitor: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-monitor-hdr, tools.guide.buy-nas-raid, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-monitor-core">
 <img src="/images/diagrams/en/buy-monitor.svg" width="1280" height="720" alt="Check map for Buying a Monitor: Brightness, Gamut, and Latency: conditions, pass lines and records.">
 <figcaption>Diagram at a glance — Buying a Monitor: Brightness, Gamut, and Latency: Bring camera and Log footage; after that, View at a window at 1000 nits.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The tool answer
<p><strong>A monitor is not a bigger screen. It must be bright enough outdoors, calibratable, and low-latency for focus; if one fails, the camera screen is better. For Buying a Monitor, confirm the real rig and conditions first, then tick every item in the check table; do not order “Buying a Monitor: Brightness, Gamut, and Latency” on price or a single spec while any check is failing.</strong></p>
<p>use one reproducible check to turn Buying a Monitor: Brightness, Gamut, and Latency from a spec sheet into a purchase decision you can put in a project file.</p>

## Scope and limits

Review setup for Buying a Monitor: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.
<ul><li>Fine indoors, unreadable in sunlight</li><li>Grading to an uncalibrated screen shifts everything later</li><li>Lag or wrong focus peaking slows the follow focus</li></ul>

## Worked example

| Check | Pass line | Record |
|---|---|---|
| Brightness | Shadows remain visible in outdoor daylight | Window side or outdoors |
| Color gamut | Rec.709 No obvious color cast on the chart | Calibrated color chart |
| LUT | 3D LUT Loads correctly | Log Footage |
| Latency | No obvious lag on moving subjects | Lateral move or hand wave |
| Interface | SDI/HDMI With locked power | On-site cabling |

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

<h2>First decision: which link is missing</h2><p>500 nits is enough indoors; outdoors needs 1000+ or a hood. Do not buy on specs: bring the camera, your Log footage, load a LUT, and shoot a moving object to check latency.</p><p><strong>Fits:</strong></p><ul><li>Exterior/high light, high nits</li><li>Grade/multicam, LUT and calibration</li><li>Focus pulling, low latency</li></ul><p><strong>Does not fit:</strong></p><ul><li>Indoor locked-off, camera screen is enough</li><li>Client viewing only, no calibration</li><li>Very low budget, buy light/audio first</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Take the monitor to a window/outdoors and see whether shadows remain visible at 1000 nits. Connect the camera, load the project LUT, compare with the camera screen. Shoot a moving object and check smear/lag.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Brightness</td><td>Shadows remain visible in outdoor daylight</td><td>Window side or outdoors</td></tr><tr><td>Color gamut</td><td>Rec.709 No obvious color cast on the chart</td><td>Calibrated color chart</td></tr><tr><td>LUT</td><td>3D LUT Loads correctly</td><td>Log Footage</td></tr><tr><td>Latency</td><td>No obvious lag on moving subjects</td><td>Lateral move or hand wave</td></tr><tr><td>Interface</td><td>SDI/HDMI With locked power</td><td>On-site cabling</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. The price bands below describe the minimum kit for a real Buying a Monitor project, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,000–3,000</td><td>5–7 inch, 500 nits, HDMI</td><td>Limited outdoors/calibration</td></tr><tr><td>Main</td><td>¥3,000–8,000</td><td>7 inch, 1000 nits, SDI, LUT</td><td>Battery/hood extra</td></tr><tr><td>Advanced</td><td>¥8,000–25,000</td><td>High brightness, wide gamut, pro calibration</td><td>Rig and power</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Camera screen + hood</li><li>Rent a high-bright monitor</li><li>Recorder with monitoring first</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If a Buying a Monitor check fails, do not tell yourself post will fix it.</p><ol><li>Bring camera and Log footage</li><li>View at a window at 1000 nits</li><li>Load 3D LUT and compare</li><li>Moving object latency</li><li>Confirm SDI/power</li></ol>## Checks before buying

- [ ] Bring camera and Log footage
- [ ] View at a window at 1000 nits
- [ ] Load 3D LUT and compare
- [ ] Moving object latency
- [ ] Confirm SDI/power
- [ ] “Buying a Monitor: Brightness, Gamut, and Latency” ownership cost checked: media, batteries, adapters, stands, software and repair.
- [ ] “Buying a Monitor: Brightness, Gamut, and Latency” must be verified with your camera and footage, not just the spec sheet.

<figure data-media-id="tools-buy-monitor-deep-check">
 <img src="/images/diagrams/en/tools-buy-monitor-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S24] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — Accessed 2026-11-26. Used to check terms, method and boundaries against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S26] [ITU-R BT.2020](https://www.itu.int/rec/R-REC-BT.2020/en) — Accessed 2026-11-26. Used to check terms, method and boundaries against BT.2020 UHD parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202192158/https://www.itu.int/rec/R-REC-BT.2020/en)

<!-- SOURCES_END -->

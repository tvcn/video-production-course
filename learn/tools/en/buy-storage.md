---
id: tools.guide.buy-storage.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-storage
translation_status: ai_edited
title: 'Buying Project Storage: Speed, Capacity, and Backup'
summary: Storage is not "bigger is better." It is "the shoot does not stop, the offload does not lose data, and the project is findable later." Calculate a real shoot day before buying.
slug: buy-storage
aliases:
- buy-storage
canonical_site: tools
canonical_path: /en/article/buy-storage/
status: published
diagram: /images/diagrams/en/buy-storage.svg
diagram_alt: 'Check map for Buying Project Storage: Speed, Capacity, and Backup: conditions, pass lines and records.'
diagram_caption: 'This figure maps Buying Project Storage: Speed, Capacity, and Backup in order — Calculate worst shoot day; then Record 30 min at project bitrate.'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S70
- S29
- S57
test_context: 'Review setup for Buying Project Storage: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-23
depth: deep
deep_minutes: 9
related: [tools.guide.buy-storage-cards, tools.guide.buy-timecode, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-storage-core">
 <img src="/images/diagrams/en/buy-storage.svg" width="1280" height="720" alt="Check map for Buying Project Storage: Speed, Capacity, and Backup: conditions, pass lines and records.">
 <figcaption>This figure maps Buying Project Storage: Speed, Capacity, and Backup in order — Calculate worst shoot day; then Record 30 min at project bitrate.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The working answer
<p><strong>Storage is not "bigger is better." It is "the shoot does not stop, the offload does not lose data, and the project is findable later." Calculate a real shoot day before buying. For Buying Project Storage, confirm the real rig and conditions first, then tick every item in the check table; with “Buying Project Storage: Speed, Capacity, and Backup”, one failed check outweighs a low price or a flashy specification.</strong></p>
<p>use one reproducible check to turn Buying Project Storage: Speed, Capacity, and Backup from a spec sheet into a purchase decision you can put in a project file.</p>

## Scope and limits

Review setup for Buying Project Storage: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.
<ul><li>Bought a large drive without knowing daily copy count</li><li>One project drive; loss is total</li><li>Footage disappears into CAM0001 folders after delivery</li></ul>

## Worked example

| Check | Pass line | Record |
|---|---|---|
| Continuous write | At least twice the project bitrate with no drop for 30 minutes | Full disk or large files |
| Capacity | Two copies still leave headroom on the worst shoot day | Project-day calculation |
| Interface | Actual copy speed meets the target | 100GB Timing |
| Heat dissipation | Continuous work without overheating or throttling | 30 minutes |
| Warranty | 3–5 Years; drive replaceable and recoverable | Invoice/serial number |

Check the figures: sustained write stays at 2 times the project bitrate for 30 minutes, capacity covers 2 copies of the worst shoot day, and both a 100GB timing and a 3 to 5 year warranty are logged before purchase.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Copying footage is far slower than the rated speed | Real interface throughput is insufficient; only drive capacity was read | Measure actual copy speed; if short, change the interface or use a faster drive |
| The drive slows and heats up during a long copy | Cooling cannot sustain continuous writes | Use a drive that holds speed without throttling, or add cooling / copy in batches |
| The drive runs out on the worst shoot day | Capacity was sized for an average day, with no margin | Buy enough for two copies of the worst day with room left over |
| Old project footage cannot be found later | No archive index or long-term warranty | Build a catalogue and choose a drive with a 3–5 year, recoverable warranty |

## Reusable output

<a href="../../../assets/templates/buy-storage-record.en.md" download>Download the Buying Project Storage: Speed, Capacity, and Backup check record (Markdown)</a>

<h2>First decision: which link is missing</h2><p>Calculate a shoot day: camera bitrate × hours × cameras × copies. 4K 10-bit 422 is roughly 100–200 GB/hour; three cameras for eight hours is 2.4–4.8 TB before copies. Size for the worst day, not "enough this year."</p><p><strong>Fits:</strong></p><ul><li>Multicam/high-bitrate projects</li><li>On-set offload and backup</li><li>Long-term project archive</li></ul><p><strong>Does not fit:</strong></p><ul><li>Single-camera 1080p lightweight work</li><li>One drive for everything</li><li>Using NAS as an on-set drive</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Record 30 minutes at the project bitrate or copy a 100GB file and log real write speed and throttling. Do not trust the interface label: USB-C is not Thunderbolt, and a spinning drive cannot saturate 10GbE.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Continuous write</td><td>At least twice the project bitrate with no drop for 30 minutes</td><td>Full disk or large files</td></tr><tr><td>Capacity</td><td>Two copies still leave headroom on the worst shoot day</td><td>Project-day calculation</td></tr><tr><td>Interface</td><td>Actual copy speed meets the target</td><td>100GB Timing</td></tr><tr><td>Heat dissipation</td><td>Continuous work without overheating or throttling</td><td>30 minutes</td></tr><tr><td>Warranty</td><td>3–5 Years; drive replaceable and recoverable</td><td>Invoice/serial number</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. The price bands below describe the minimum kit for a real Buying Project Storage project, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,000–3,000</td><td>2–4TB portable SSD + backup drive</td><td>Limited capacity/sustained write</td></tr><tr><td>Main</td><td>¥3,000–8,000</td><td>4–8TB fast SSD + two backups</td><td>Interface and heat</td></tr><tr><td>Advanced</td><td>¥8,000–25,000</td><td>NAS/array + 10GbE + offsite</td><td>Ops and power</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Two ordinary SSDs for double backup</li><li>Rent an on-set DIT</li><li>Existing drives + cloud backup</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If a Buying Project Storage check fails, do not tell yourself post will fix it.</p><ol><li>Calculate worst shoot day</li><li>Record 30 min at project bitrate</li><li>Time a 100GB copy</li><li>Confirm interface and power</li><li>Check warranty/data recovery</li></ol>## Checks before buying

- [ ] Calculate worst shoot day
- [ ] Record 30 min at project bitrate
- [ ] Time a 100GB copy
- [ ] Confirm interface and power
- [ ] Check warranty/data recovery
- [ ] Total “Buying Project Storage: Speed, Capacity, and Backup” spend checked beyond the sticker price: cards, batteries, adapters, stands, software, repair.
- [ ] “Buying Project Storage: Speed, Capacity, and Backup” was tested with your own camera and footage, not a spec sheet alone.

<figure data-media-id="tools-buy-storage-deep-check">
 <img src="/images/diagrams/en/tools-buy-storage-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check terminology and method against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terms, method and boundaries against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check terms, method and boundaries against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->

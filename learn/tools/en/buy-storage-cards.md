---
id: tools.guide.buy-storage-cards.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-storage-cards
translation_status: reviewed
title: 'Buying Camera Cards: VPG, Sustained Write, and Heat'
summary: "A card's peak read speed is irrelevant; sustained write decides whether frames drop. Match the camera's minimum sustained write, buy one step above, and rotate at least two cards."
slug: buy-storage-cards
aliases:
- buy-storage-cards
canonical_site: tools
canonical_path: /en/article/buy-storage-cards/
status: published
diagram: /images/diagrams/en/buy-storage-cards.svg
diagram_alt: 'Check map for Buying Camera Cards: VPG, Sustained Write, and Heat: conditions, pass lines and records.'
diagram_caption: 'Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.'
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
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-timecode, tools.guide.buy-tripod, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-storage-cards-core">
  <img src="/images/diagrams/en/buy-storage-cards.svg" width="1280" height="720" alt="Check map for Buying Camera Cards: VPG, Sustained Write, and Heat: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying Camera Cards: VPG, Sustained Write, and Heat from a spec sheet into a purchase decision you can put in a project file.

Conclusion: A card's peak read speed is irrelevant; sustained write decides whether frames drop. Match the camera's minimum sustained write, buy one step above, and rotate at least two cards. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Sustained write | Start with the answer: one grade above camera minimum | Read speed only; 4K drops frames mid-take |
| Rotation and heat | Check table: two-card rotation, thermal throttle, capacity math | One card fills up and throttles below spec |
| Authenticity and warranty | Channel, invoice, retail batch, returns | Grey-channel card claims VPG60 but retail batch fails |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| VPG | Meets the camera's minimum required grade | Manual or card marking |
| Continuous write | No dropped frames recording to a full card | Maximum bitrate |
| Capacity | Single-camera setup–2 hours | Bitrate and card capacity |
| Heat build-up | 30 No warning or overheating during the test | Continuous recording |
| Recovery | Recovery service or warranty | Serial/invoice |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Recompute: capacity covers 1 to 2 hours for one camera and 30 minutes of continuous recording raises no warning; all 5 checks pass before purchase.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| High-bitrate recording drops frames midway | Sustained write is insufficient; the rated read speed is irrelevant | Buy a card one VPG grade above the camera's requirement; retest a full card |
| The card warns and gets hot after thirty minutes | Cooling cannot sustain the target bitrate | Use a better-cooled card or lower the bitrate; retest for thirty minutes |
| Only one card, and recording stops when it fills | No rotation card or backup was planned | Keep at least two cards rotating, sized for one to two hours per camera |
| Footage is unrecoverable when a card fails | No recovery service or warranty was checked | Choose a brand with recovery/warranty, and back up important footage promptly |

## Reusable output

<a href="../../../assets/templates/buy-storage-cards-record.en.md" download>Download the Buying Camera Cards: VPG, Sustained Write, and Heat check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Check the camera manual for minimum card class and bitrate; "shoots 8K" is not a standard. CFexpress Type B suits high bitrate. SD UHS-II handles 4K 10-bit but sustained write varies; V90 is steadier than V60, but confirm the camera uses it.</p><p><strong>Fits:</strong></p><ul><li>High-bitrate 4K/6K/8K</li><li>Multicam/long takes</li><li>Fast offload</li></ul><p><strong>Does not fit:</strong></p><ul><li>Light 1080p only</li><li>Camera only supports UHS-I</li><li>One card as the only backup</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Record a full card at the project's highest bitrate and check for dropped frames/errors. Record 30 minutes and feel the card temperature. Time a 100GB offload. Short clips hide heat issues that appear after 20 minutes.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>VPG</td><td>Meets the camera's minimum required grade</td><td>Manual or card marking</td></tr><tr><td>Continuous write</td><td>No dropped frames recording to a full card</td><td>Maximum bitrate</td></tr><tr><td>Capacity</td><td>Single-camera setup–2 hours</td><td>Bitrate and card capacity</td></tr><tr><td>Heat build-up</td><td>30 No warning or overheating during the test</td><td>Continuous recording</td></tr><tr><td>Recovery</td><td>Recovery service or warranty</td><td>Serial/invoice</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥300–800</td><td>128GB V60/V90 SD</td><td>May not handle high bitrate</td></tr><tr><td>Main</td><td>¥800–2,500</td><td>256–512GB CFexpress B / V90</td><td>Reader extra</td></tr><tr><td>Advanced</td><td>¥2,500–6,000</td><td>1TB CFexpress/pro card</td><td>Camera compatibility</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Two 128GB cards rotated</li><li>Rent fast cards for high bitrate</li><li>External SSD instead of some cards</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Check camera minimum class</li><li>Full card at max bitrate</li><li>30-min heat check</li><li>Time 100GB offload</li><li>Confirm reader and warranty</li></ol><figure data-media-id="tools-buy-storage-cards-deep-check">
  <img src="/images/diagrams/en/tools-buy-storage-cards-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "High-bitrate recording drops frames midway Sustained write is insufficient; the rated read speed is irrelevant Buy a card one VPG grade above the camera's requirement; retest a full card". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Card meets camera minimum." and note the date, conditions and observed result while running "Check camera minimum class". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>Card meets camera minimum.</li><li>Full card records without drops.</li><li>Capacity covers 1–2 hours per camera.</li><li>No heat warning in 30 min.</li><li>At least two cards rotated.</li><li>Recovery/warranty exists.</li></ul>



<figure class="article-photo" data-media-id="photo-tools-masa-mixer-empty" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-masa-mixer-empty-400.webp 640w, /assets/media/derived/photo-tools-masa-mixer-empty-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-masa-mixer-empty-800.webp" alt="Licensed stock context photo related to Buying Camera Cards: VPG, Sustained Write, and Heat (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Camera Cards: VPG, Sustained Write, and Heat. <span class="media-credit">Photo: Armando Gómez · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-video-switcher-001" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-video-switcher-001-400.webp 640w, /assets/media/derived/photo-tools-video-switcher-001-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-video-switcher-001-800.webp" alt="Licensed stock context photo related to Buying Camera Cards: VPG, Sustained Write, and Heat (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Camera Cards: VPG, Sustained Write, and Heat. <span class="media-credit">Photo: Amuzujoe · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Client career: career, first client, quote](https://tvcn.org/en/article/deep-client-career/) upstream, [Set Safety: Cables, Heights, Roads](https://shoot.tvcn.org/en/article/set-safety/) downstream and [Buying Project Storage: Speed, Capacity, and Backup](https://tools.tvcn.org/en/article/buy-storage/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Buying steps: bring footage, not spec sheets" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->


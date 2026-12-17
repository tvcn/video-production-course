---
id: tools.guide.buy-batteries.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-batteries
translation_status: reviewed
title: 'Buying Batteries: Capacity, Communication, and Safety'
summary: A battery is not "it powers on." Third-party packs may hide percentage, cut out, or swell. On a shoot day, batteries are safety equipment, not a place to save.
slug: buy-batteries
aliases:
- buy-batteries
canonical_site: tools
canonical_path: /en/article/buy-batteries/
status: published
diagram: /images/diagrams/en/buy-batteries.svg
diagram_alt: 'Check map for Buying Batteries: Capacity, Communication, and Safety: conditions, pass lines and records.'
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
- S29
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-camera-budget, tools.guide.buy-camera-cine, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-batteries-core">
  <img src="/images/diagrams/en/buy-batteries.svg" width="1280" height="720" alt="Check map for Buying Batteries: Capacity, Communication, and Safety: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying Batteries: Capacity, Communication, and Safety from a spec sheet into a purchase decision you can put in a project file.

Conclusion: A battery is not "it powers on." Third-party packs may hide percentage, cut out, or swell. On a shoot day, batteries are safety equipment, not a place to save. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| One-day power draw | Fits list: real draw of body, monitor and lights | Nameplate capacity with no count of swaps per day |
| Third-party communication | Check table: percentage, remaining time, cutoff curve | Packs hide percentage or cut out mid-take |
| Safety and supply | Invoice, warranty, swelling return record | Grey-channel packs have no warranty; samples do not prove retail units |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Capacity | Measured at 80% of the rated value | Continuous recording |
| Voltage | No sudden drop under load | Read during recording |
| Communication | Charge and temperature display normal | In-camera |
| Charging | Certified charger with normal timing | Charging record |
| Swelling | No swelling, leakage or odor | Appearance/feel |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Recompute: measured capacity reaches 80% of the rating, and all 5 checks pass before purchase; price alone or 1 specification does not count as complete.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Charge jumps, then the camera dies at 20 percent | An off-brand pack's communication protocol does not match, or cells are mismatched | Use an OEM/certified pack; record continuously to shutdown to retest runtime |
| Runtime halves and voltage sags in the cold | Lithium internal resistance rises at low temperature; the rated capacity no longer holds | Keep spares warm, and carry 2.5× the day's expected draw |
| The pack swells or gets hot while charging | Ageing cells or a poor BMS — a safety risk | Stop using it immediately, dispose of it as hazardous waste, do not recharge |
| A cheap pack claims high capacity but will not finish a take | Only the Wh figure was read, not effective capacity under load | Record to shutdown; if measured capacity is under 80% of the claim, replace it |

## Reusable output

<a href="../../../assets/templates/buy-batteries-record.en.md" download>Download the Buying Batteries: Capacity, Communication, and Safety check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Prefer OEM or certified third-party for camera packs; for V-mount, check cells and BMS, not only Wh. Carry at least 2.5× expected draw for a shoot day, with margin in extreme temperatures. Stop using any pack that swells, cuts out, or miscommunicates.</p><p><strong>Fits:</strong></p><ul><li>Full-day shoots, reliable power</li><li>Cold/heat environments</li><li>Multicam, common batteries</li></ul><p><strong>Does not fit:</strong></p><ul><li>Short clips only</li><li>Uncertified bargain packs</li><li>Already swollen old packs</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Fully charge, record until shutdown, and log actual runtime vs rating. Watch voltage under load. Check percentage/temperature in camera. Feel charge temperature and inspect for swelling.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Capacity</td><td>Measured at 80% of the rated value</td><td>Continuous recording</td></tr><tr><td>Voltage</td><td>No sudden drop under load</td><td>Read during recording</td></tr><tr><td>Communication</td><td>Charge and temperature display normal</td><td>In-camera</td></tr><tr><td>Charging</td><td>Certified charger with normal timing</td><td>Charging record</td></tr><tr><td>Swelling</td><td>No swelling, leakage or odor</td><td>Appearance/feel</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥150–400</td><td>Certified third-party small pack</td><td>Limited communication/life</td></tr><tr><td>Main</td><td>¥400–1,200</td><td>OEM/certified high capacity</td><td>Rotate several</td></tr><tr><td>Advanced</td><td>¥1,200–3,000</td><td>V-mount/pro BMS</td><td>Charger and transport</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Rent V-mount for a project</li><li>Dummy battery + mains</li><li>Charging station + several small packs</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Record to shutdown</li><li>Read voltage under load</li><li>Check camera communication</li><li>Charge heat/swelling</li><li>Calculate 2.5× daily draw</li></ol><figure data-media-id="tools-buy-batteries-deep-check">
  <img src="/images/diagrams/en/tools-buy-batteries-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Charge jumps, then the camera dies at 20 percent An off-brand pack's communication protocol does not match, or cells are mismatched Use an OEM/certified pack; record continuously to shutdown to retest runtime". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "80% of rated capacity." and note the date, conditions and observed result while running "Record to shutdown". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>80% of rated capacity.</li><li>Voltage holds under load.</li><li>Percentage/temperature readable.</li><li>No abnormal charge heat.</li><li>No swelling/leak.</li><li>2.5× daily draw in spares.</li></ul>



<figure class="article-photo" data-media-id="photo-tools-lens-ring-gaskets-01" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lens-ring-gaskets-01-400.webp 640w, /assets/media/derived/photo-tools-lens-ring-gaskets-01-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lens-ring-gaskets-01-800.webp" alt="Licensed stock context photo related to Buying Batteries: Capacity, Communication, and Safety (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Batteries: Capacity, Communication, and Safety. <span class="media-credit">Photo: CEphoto, Uwe Aranas · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixing-console-details-46099045164" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixing-console-details-46099045164-400.webp 640w, /assets/media/derived/photo-tools-mixing-console-details-46099045164-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixing-console-details-46099045164-800.webp" alt="Licensed stock context photo related to Buying Batteries: Capacity, Communication, and Safety (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Batteries: Capacity, Communication, and Safety. <span class="media-credit">Photo: Dejan Krsmanovic · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Sports case: unrepeatable moments, telephoto and safety](https://tvcn.org/en/article/case-sports-composite/) upstream, [Set Safety: Cables, Heights, Roads](https://shoot.tvcn.org/en/article/set-safety/) downstream and [Buying a Cinema Camera: "Can Shoot" Is Not "Can Deliver"](https://tools.tvcn.org/en/article/buy-camera-cine/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->


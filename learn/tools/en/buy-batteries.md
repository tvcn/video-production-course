---
id: tools.guide.buy-batteries.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-batteries
translation_status: ai_edited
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
diagram_caption: 'This figure maps Buying Batteries: Capacity, Communication, and Safety in order — Record to shutdown; then Read voltage under load.'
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
test_context: 'Review setup for Buying Batteries: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-camera-budget, tools.guide.buy-camera-cine, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-batteries-core">
 <img src="/images/diagrams/en/buy-batteries.svg" width="1280" height="720" alt="Check map for Buying Batteries: Capacity, Communication, and Safety: conditions, pass lines and records.">
 <figcaption>This figure maps Buying Batteries: Capacity, Communication, and Safety in order — Record to shutdown; then Read voltage under load.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>A battery is not "it powers on." Third-party packs may hide percentage, cut out, or swell. On a shoot day, batteries are safety equipment, not a place to save. For Buying Batteries, confirm the real rig and conditions first, then tick every item in the check table; when a “Buying Batteries: Capacity, Communication, and Safety” check fails, price and one standout spec are not reasons to buy.</strong></p>
<p>use one reproducible check to turn Buying Batteries: Capacity, Communication, and Safety from a spec sheet into a purchase decision you can put in a project file.</p>

## Scope and limits

Review setup for Buying Batteries: Windows 11 workstation + iPhone 13, Chrome 131; checked against public specs and short samples, not lab instruments.
<ul><li>Nameplate capacity with no count of swaps per day</li><li>Packs hide percentage or cut out mid-take</li><li>Grey-channel packs have no warranty; samples do not prove retail units</li></ul>

## Worked example

| Check | Pass line | Record |
|---|---|---|
| Capacity | Measured at 80% of the rated value | Continuous recording |
| Voltage | No sudden drop under load | Read during recording |
| Communication | Charge and temperature display normal | In-camera |
| Charging | Certified charger with normal timing | Charging record |
| Swelling | No swelling, leakage or odor | Appearance/feel |

Check the figures: measured capacity reaches 80% of the rating, and all 5 checks pass before purchase; price alone or 1 specification does not count as complete.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Charge jumps, then the camera dies at 20 percent | An off-brand pack's communication protocol does not match, or cells are mismatched | Use an OEM/certified pack; record continuously to shutdown to retest runtime |
| Runtime halves and voltage sags in the cold | Lithium internal resistance rises at low temperature; the rated capacity no longer holds | Keep spares warm, and carry 2.5× the day's expected draw |
| The pack swells or gets hot while charging | Ageing cells or a poor BMS — a safety risk | Stop using it immediately, dispose of it as hazardous waste, do not recharge |
| A cheap pack claims high capacity but will not finish a take | Only the Wh figure was read, not effective capacity under load | Record to shutdown; if measured capacity is under 80% of the claim, replace it |

## Reusable output

<a href="../../../assets/templates/buy-batteries-record.en.md" download>Download the Buying Batteries: Capacity, Communication, and Safety check record (Markdown)</a>

<h2>First decision: which link is missing</h2><p>Prefer OEM or certified third-party for camera packs; for V-mount, check cells and BMS, not only Wh. Carry at least 2.5× expected draw for a shoot day, with margin in extreme temperatures. Stop using any pack that swells, cuts out, or miscommunicates.</p><p><strong>Fits:</strong></p><ul><li>Full-day shoots, reliable power</li><li>Cold/heat environments</li><li>Multicam, common batteries</li></ul><p><strong>Does not fit:</strong></p><ul><li>Short clips only</li><li>Uncertified bargain packs</li><li>Already swollen old packs</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Fully charge, record until shutdown, and log actual runtime vs rating. Watch voltage under load. Check percentage/temperature in camera. Feel charge temperature and inspect for swelling.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Capacity</td><td>Measured at 80% of the rated value</td><td>Continuous recording</td></tr><tr><td>Voltage</td><td>No sudden drop under load</td><td>Read during recording</td></tr><tr><td>Communication</td><td>Charge and temperature display normal</td><td>In-camera</td></tr><tr><td>Charging</td><td>Certified charger with normal timing</td><td>Charging record</td></tr><tr><td>Swelling</td><td>No swelling, leakage or odor</td><td>Appearance/feel</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. The price bands below describe the minimum kit for a real Buying Batteries project, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥150–400</td><td>Certified third-party small pack</td><td>Limited communication/life</td></tr><tr><td>Main</td><td>¥400–1,200</td><td>OEM/certified high capacity</td><td>Rotate several</td></tr><tr><td>Advanced</td><td>¥1,200–3,000</td><td>V-mount/pro BMS</td><td>Charger and transport</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Rent V-mount for a project</li><li>Dummy battery + mains</li><li>Charging station + several small packs</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If a Buying Batteries check fails, do not tell yourself post will fix it.</p><ol><li>Record to shutdown</li><li>Read voltage under load</li><li>Check camera communication</li><li>Charge heat/swelling</li><li>Calculate 2.5× daily draw</li></ol>## Checks before buying

- [ ] Record to shutdown
- [ ] Read voltage under load
- [ ] Check camera communication
- [ ] Charge heat/swelling
- [ ] Calculate 2.5× daily draw
- [ ] Checked the full “Buying Batteries: Capacity, Communication, and Safety” cost: cards, batteries, adapters, stands, software, repair.
- [ ] “Buying Batteries: Capacity, Communication, and Safety” must be verified with your camera and footage, not just the spec sheet.

<figure data-media-id="tools-buy-batteries-deep-check">
 <img src="/images/diagrams/en/tools-buy-batteries-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check terms, method and boundaries against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terms, method and boundaries against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

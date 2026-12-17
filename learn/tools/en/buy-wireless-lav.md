---
id: tools.guide.buy-wireless-lav.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-wireless-lav
translation_status: reviewed
title: 'Buying Wireless Lavs: Range, Dropouts, and Latency'
summary: A "500m" wireless lav range is open line-of-sight, not a mall or concert. Test dropouts, noise, latency, and battery in your real scene before choosing.
slug: buy-wireless-lav
aliases:
- buy-wireless-lav
canonical_site: tools
canonical_path: /en/article/buy-wireless-lav/
status: published
diagram: /images/diagrams/en/buy-wireless-lav.svg
diagram_alt: 'Check map for Buying Wireless Lavs: Range, Dropouts, and Latency: conditions, pass lines and records.'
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
related: [tools.producing.call-sheet, tools.tutorial.camera-black-balance, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-wireless-lav-core">
  <img src="/images/diagrams/en/buy-wireless-lav.svg" width="1280" height="720" alt="Check map for Buying Wireless Lavs: Range, Dropouts, and Latency: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying Wireless Lavs: Range, Dropouts, and Latency from a spec sheet into a purchase decision you can put in a project file.

Conclusion: A "500m" wireless lav range is open line-of-sight, not a mall or concert. Test dropouts, noise, latency, and battery in your real scene before choosing. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Real distance | Start with the answer: 500 m is line-of-sight, not a mall | Treating open-field range as venue range, then dropping out |
| Noise and latency | Check table: dropouts, noise floor, latency, battery | Range is fine but hiss or lip-sync drift kills the take |
| Spectrum and supply | Local band compliance, invoice, warranty, spare battery | Non-compliant band or grey-channel warranty; dies on show day |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Distance | No break throughout a real venue | Walking test |
| Break point | No break when blocked or turning away | Mall/crowd |
| Latency | Clap or lip-sync deviation acceptable | Clap playback |
| Battery | Covers an eight-hour shoot day | Runtime record |
| Interference | Two kits at the same site without interference | Two-kit test |

Recompute: walk the full set without a dropout, survive a turn and occlusion, cover 8 hours on one battery, run 2 kits together, and clear all 5 checks.

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| "500 m" drops out in the real venue | The claim is line-of-sight in open air, not an obstructed space | Walk the whole venue; if it drops, change frequency or add an antenna |
| Audio cuts when the subject turns or is blocked | Transmitter and receiver lose line of sight | Reposition the mic and receiver; test a turn with no dropout before rolling |
| Lip-sync does not match the sound | Wireless latency is too high | Clap and check the offset; if obvious, switch to a lower-latency system |
| Two kits interfere in the same room | The two systems share a frequency | Set different frequencies and record both together to confirm no crosstalk |

## Reusable output

<a href="../../../assets/templates/buy-wireless-lav-record.en.md" download>Download the Buying Wireless Lavs: Range, Dropouts, and Latency check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Check the scene: 2.4GHz is fine for indoor interviews; malls, concerts, and multiple kits favor UHF or digital systems with frequency hopping. Do not buy the cheapest dual kit; a dropout re-shoots the film. Test clothing rub and wind on the lav itself.</p><p><strong>Fits:</strong></p><ul><li>Interview/voiceover/events</li><li>Solo/duo moving</li><li>Untethered audio</li></ul><p><strong>Does not fit:</strong></p><ul><li>Many kits in one venue</li><li>Heavy RF/long range</li><li>Broadcast-level redundancy</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Walk the real venue: turn away, cover with a hand, go behind a crowd, approach metal. Record 30 seconds each and listen for dropouts/noise. Clap for latency. Run two kits together for cross-interference.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Distance</td><td>No break throughout a real venue</td><td>Walking test</td></tr><tr><td>Break point</td><td>No break when blocked or turning away</td><td>Mall/crowd</td></tr><tr><td>Latency</td><td>Clap or lip-sync deviation acceptable</td><td>Clap playback</td></tr><tr><td>Battery</td><td>Covers an eight-hour shoot day</td><td>Runtime record</td></tr><tr><td>Interference</td><td>Two kits at the same site without interference</td><td>Two-kit test</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥800–2,000</td><td>2.4GHz dual kit</td><td>Mall/multi-kit dropouts</td></tr><tr><td>Main</td><td>¥2,000–6,000</td><td>Digital/UHF dual + backup mic</td><td>Battery/accessories</td></tr><tr><td>Advanced</td><td>¥6,000–20,000</td><td>Pro wireless, multi-kit, timecode</td><td>Frequency coordination</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Wired lav + recorder</li><li>Rent pro wireless</li><li>Shotgun + recorder</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Walk the real venue</li><li>Cover/turn dropout</li><li>Clap latency</li><li>Two-kit interference</li><li>Price batteries/backup mic</li></ol><figure data-media-id="tools-buy-wireless-lav-deep-check">
  <img src="/images/diagrams/en/tools-buy-wireless-lav-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is ""500 m" drops out in the real venue The claim is line-of-sight in open air, not an obstructed space Walk the whole venue; if it drops, change frequency or add an antenna". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "No dropout in the real venue." and note the date, conditions and observed result while running "Walk the real venue". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>No dropout in the real venue.</li><li>No loss behind body/turns.</li><li>Lip-sync latency is acceptable.</li><li>Battery covers 8 hours.</li><li>Two kits do not cross.</li><li>Lav has no clothing rub/wind noise.</li></ul>


> Intent split: this page covers the practical details of "Buying Wireless Lavs: Range, Dropouts, and Latency"; start with <a href="https://tools.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-44" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-44-400.webp 640w, /assets/media/derived/photo-tools-44-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-44-800.webp" alt="Licensed stock context photo related to Buying Wireless Lavs: Range, Dropouts, and Latency (not a test of this page)" width="1280" height="918" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Wireless Lavs: Range, Dropouts, and Latency. <span class="media-credit">Photo: Dmitry Makeev · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixing-and-mastering" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixing-and-mastering-400.webp 640w, /assets/media/derived/photo-tools-mixing-and-mastering-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixing-and-mastering-800.webp" alt="Licensed stock context photo related to Buying Wireless Lavs: Range, Dropouts, and Latency (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Wireless Lavs: Range, Dropouts, and Latency. <span class="media-credit">Photo: Max Rayden · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Screen Size and Viewing Distance: Calculate Before Framing](https://context.tvcn.org/en/article/screen-size/) upstream, [Wireless Lav: Hide It, Back It Up](https://shoot.tvcn.org/en/article/wireless-lav/) downstream and [Buying a Monitor: Brightness, Gamut, and Latency](https://tools.tvcn.org/en/article/buy-monitor/) sideways.

## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->


---
id: tools.guide.buy-nas-raid.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-nas-raid
translation_status: reviewed
title: 'Buying NAS/RAID: Throughput, Rebuild, and Noise'
summary: NAS is not "plug in and safe." RAID is not backup; rebuilds slow everything, and drive noise/power affect a studio. Calculate throughput and rebuild time first.
slug: buy-nas-raid
aliases:
- buy-nas-raid
canonical_site: tools
canonical_path: /en/article/buy-nas-raid/
status: published
diagram: /images/diagrams/en/buy-nas-raid.svg
diagram_alt: 'Check map for Buying NAS/RAID: Throughput, Rebuild, and Noise: conditions, pass lines and records.'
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
related: [tools.guide.buy-post-software, tools.guide.buy-storage, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-nas-raid-core">
  <img src="/images/diagrams/en/buy-nas-raid.svg" width="1280" height="720" alt="Check map for Buying NAS/RAID: Throughput, Rebuild, and Noise: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying NAS/RAID: Throughput, Rebuild, and Noise from a spec sheet into a purchase decision you can put in a project file.

Conclusion: NAS is not "plug in and safe." RAID is not backup; rebuilds slow everything, and drive noise/power affect a studio. Calculate throughput and rebuild time first. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Throughput and rebuild | Start with the answer: calculate throughput and rebuild time | Capacity only; a rebuild stalls the project overnight |
| Backup boundary | Check table: RAID is not backup, offsite copy | RAID treated as the only copy; deletion is unrecoverable |
| Studio environment | Noise, power, drive batch and warranty | Drive noise ruins sound; mixed batches fail rebuild |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Throughput | 10GbE Sustained 500MB/s+ | 100GB Copy |
| Rebuild | Rebuild time acceptable and work continues during it | Drive removal test |
| RAID | RAID5/6 + Hot spare | Configuration check |
| Noise | 1 Distance does not affect recording or work | Measured |
| Power | UPS Survives a brief power cut | Power-cut test |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 50, 10, 6, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Copying footage crawls with several people at once | Throughput is insufficient; only capacity was compared | Measure 500MB/s+ sustained over 10GbE; if short, upgrade the link or add SSD cache |
| The array is nearly unusable during a rebuild | Rebuild performance collapse was not planned for | Time a rebuild and confirm work can continue; otherwise use a faster RAID level |
| RAID was treated as a backup and data is gone | RAID is not a backup; deletes and array failure are unrecoverable | Add a separate backup and an off-site copy; a hot spare is not a backup |
| Fan noise covers dialogue in the studio | NAS noise was not considered in a work area | Measure at one metre; if disruptive, move it to a quiet room or a silent model |

## Reusable output

<a href="../../../assets/templates/buy-nas-raid-record.en.md" download>Download the Buying NAS/RAID: Throughput, Rebuild, and Noise check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Calculate concurrency: how many editors on 4K? 10GbE is the floor; 1GbE is archive-only. RAID 5 suits four+ drives but rebuilds slowly; RAID 6 is safer. RAID is not backup; keep an offsite/offline copy. Size noise and cooling for the studio.</p><p><strong>Fits:</strong></p><ul><li>Multicam/multi-editor</li><li>Long-term archive</li><li>Centralized backup</li></ul><p><strong>Does not fit:</strong></p><ul><li>Single-camera lightweight</li><li>RAID as the only copy</li><li>No UPS/ops</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Copy 100GB over 10GbE and log sustained speed. Pull a drive and measure rebuild time and performance drop. Listen at 1m in the studio. Cut power once and check UPS hold.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Throughput</td><td>10GbE Sustained 500MB/s+</td><td>100GB Copy</td></tr><tr><td>Rebuild</td><td>Rebuild time acceptable and work continues during it</td><td>Drive removal test</td></tr><tr><td>RAID</td><td>RAID5/6 + Hot spare</td><td>Configuration check</td></tr><tr><td>Noise</td><td>1 Distance does not affect recording or work</td><td>Measured</td></tr><tr><td>Power</td><td>UPS Survives a brief power cut</td><td>Power-cut test</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥3,000–8,000</td><td>2-bay NAS + 2×8TB</td><td>Limited throughput/redundancy</td></tr><tr><td>Main</td><td>¥8,000–20,000</td><td>4–6 bay + 10GbE + RAID5</td><td>Drives extra</td></tr><tr><td>Advanced</td><td>¥20,000–60,000</td><td>8+ bay, RAID6, UPS, offsite</td><td>Ops/power</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>DAS + two backups</li><li>Cloud + local drives</li><li>Rent post storage</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Count concurrent editors</li><li>10GbE 100GB copy</li><li>Pull drive for rebuild</li><li>Listen at 1m</li><li>Cut power for UPS</li></ol><figure data-media-id="tools-buy-nas-raid-deep-check">
  <img src="/images/diagrams/en/tools-buy-nas-raid-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Copying footage crawls with several people at once Throughput is insufficient; only capacity was compared Measure 500MB/s+ sustained over 10GbE; if short, upgrade the link or add SSD cache". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "500MB/s+ on 10GbE." and note the date, conditions and observed result while running "Count concurrent editors". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>500MB/s+ on 10GbE.</li><li>Workable during rebuild.</li><li>RAID5/6 + hot spare.</li><li>Noise at 1m is acceptable.</li><li>UPS holds through a short cut.</li><li>Separate offsite/offline backup.</li></ul>


> Intent split: this page covers the practical details of "Buying NAS/RAID: Throughput, Rebuild, and Noise"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-orthikon-television-camera-1957-29408138332" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-orthikon-television-camera-1957-29408138332-400.webp 640w, /assets/media/derived/photo-tools-orthikon-television-camera-1957-29408138332-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-orthikon-television-camera-1957-29408138332-800.webp" alt="Licensed stock context photo related to Buying NAS/RAID: Throughput, Rebuild, and Noise (not a test of this page)" width="1280" height="878" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying NAS/RAID: Throughput, Rebuild, and Noise. <span class="media-credit">Photo: Archives of the Finnish Broadcasting Company Yle · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-photographer-with-camera-and-tripod-51832409816" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photographer-with-camera-and-tripod-51832409816-400.webp 640w, /assets/media/derived/photo-tools-photographer-with-camera-and-tripod-51832409816-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photographer-with-camera-and-tripod-51832409816-800.webp" alt="Licensed stock context photo related to Buying NAS/RAID: Throughput, Rebuild, and Noise (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying NAS/RAID: Throughput, Rebuild, and Noise. <span class="media-credit">Photo: ShenandoahNPS · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Data Security: Client Privacy and Leaks](https://context.tvcn.org/en/article/data-security/) upstream, [Render: Samples and Noise](https://animation.tvcn.org/en/article/render/) downstream and [Buying a Tripod: Payload, Torsion, and Height](https://tools.tvcn.org/en/article/buy-tripod/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Test protocol: reproducible, no invented scores" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Buying steps: bring footage, not spec sheets" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->


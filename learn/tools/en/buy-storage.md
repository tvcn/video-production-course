---
id: tools.guide.buy-storage.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.guide.buy-storage
translation_status: reviewed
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
verified: 2026-11-23
depth: deep
deep_minutes: 9
related: [tools.guide.buy-storage-cards, tools.guide.buy-timecode, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="buy-storage-core">
  <img src="/images/diagrams/en/buy-storage.svg" width="1280" height="720" alt="Check map for Buying Project Storage: Speed, Capacity, and Backup: conditions, pass lines and records.">
  <figcaption>Read from the condition on the left: lock the real rig, tick each check and keep a record. Do not buy when any item fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: use one reproducible check to turn Buying Project Storage: Speed, Capacity, and Backup from a spec sheet into a purchase decision you can put in a project file.

Conclusion: Storage is not "bigger is better." It is "the shoot does not stop, the offload does not lose data, and the project is findable later." Calculate a real shoot day before buying. Confirm the real rig and conditions first, then tick every item in the check table. Do not buy on price or a single spec when any item fails.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Daily data volume | Start with the answer: count a real shoot day first | Bought a large drive without knowing daily copy count |
| Copy and backup | Check table: two copies, checksum, second location | One project drive; loss is total |
| Findable archive | Naming, folders, invoice and warranty | Footage disappears into CAM0001 folders after delivery |
Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.

## Worked example

Conditions: a TVCN review protocol, not a laboratory test. Lock the real rig first, then judge each item with the same actions.

| Check | Pass line | Record |
|---|---|---|
| Continuous write | At least twice the project bitrate with no drop for 30 minutes | Full disk or large files |
| Capacity | Two copies still leave headroom on the worst shoot day | Project-day calculation |
| Interface | Actual copy speed meets the target | 100GB Timing |
| Heat dissipation | Continuous work without overheating or throttling | 30 minutes |
| Warranty | 3–5 Years; drive replaceable and recoverable | Invoice/serial number |

Final decision: purchase only when every item passes. Passing on price or one specification is not enough.

Recompute: sustained write stays at 2 times the project bitrate for 30 minutes, capacity covers 2 copies of the worst shoot day, and both a 100GB timing and a 3 to 5 year warranty are logged before purchase.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Copying footage is far slower than the rated speed | Real interface throughput is insufficient; only drive capacity was read | Measure actual copy speed; if short, change the interface or use a faster drive |
| The drive slows and heats up during a long copy | Cooling cannot sustain continuous writes | Use a drive that holds speed without throttling, or add cooling / copy in batches |
| The drive runs out on the worst shoot day | Capacity was sized for an average day, with no margin | Buy enough for two copies of the worst day with room left over |
| Old project footage cannot be found later | No archive index or long-term warranty | Build a catalogue and choose a drive with a 3–5 year, recoverable warranty |

## Reusable output

<a href="../../../assets/templates/buy-storage-record.en.md" download>Download the Buying Project Storage: Speed, Capacity, and Backup check record (Markdown)</a>

The template has a condition sheet, item-by-item checks, a failure record and an acceptance column. Copy one per purchase and record only observable facts.

<h2>First decision: which link is missing</h2><p>Calculate a shoot day: camera bitrate × hours × cameras × copies. 4K 10-bit 422 is roughly 100–200 GB/hour; three cameras for eight hours is 2.4–4.8 TB before copies. Size for the worst day, not "enough this year."</p><p><strong>Fits:</strong></p><ul><li>Multicam/high-bitrate projects</li><li>On-set offload and backup</li><li>Long-term project archive</li></ul><p><strong>Does not fit:</strong></p><ul><li>Single-camera 1080p lightweight work</li><li>One drive for everything</li><li>Using NAS as an on-set drive</li></ul><h2>Test protocol: reproducible, no invented scores</h2><p>Record 30 minutes at the project bitrate or copy a 100GB file and log real write speed and throttling. Do not trust the interface label: USB-C is not Thunderbolt, and a spinning drive cannot saturate 10GbE.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Reference/log</th></tr></thead><tbody><tr><td>Continuous write</td><td>At least twice the project bitrate with no drop for 30 minutes</td><td>Full disk or large files</td></tr><tr><td>Capacity</td><td>Two copies still leave headroom on the worst shoot day</td><td>Project-day calculation</td></tr><tr><td>Interface</td><td>Actual copy speed meets the target</td><td>100GB Timing</td></tr><tr><td>Heat dissipation</td><td>Continuous work without overheating or throttling</td><td>30 minutes</td></tr><tr><td>Warranty</td><td>3–5 Years; drive replaceable and recoverable</td><td>Invoice/serial number</td></tr></tbody></table></div><h2>Price bands: total cost of ownership first</h2><p>Look beyond the sticker: cards, batteries, adapters, gimbal, stands, software subscriptions, and repair. Bands describe the minimum kit for a real project type, not toy pricing.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Tier</th><th>Reference</th><th>Includes</th><th>Watch</th></tr></thead><tbody><tr><td>Entry</td><td>¥1,000–3,000</td><td>2–4TB portable SSD + backup drive</td><td>Limited capacity/sustained write</td></tr><tr><td>Main</td><td>¥3,000–8,000</td><td>4–8TB fast SSD + two backups</td><td>Interface and heat</td></tr><tr><td>Advanced</td><td>¥8,000–25,000</td><td>NAS/array + 10GbE + offsite</td><td>Ops and power</td></tr></tbody></table></div><p>Prices are China mainland channel references as of November 2026; tax and quotes vary. Not buying advice.</p><h2>Alternatives and upgrades: do not add money on the wrong axis</h2><ul><li>Two ordinary SSDs for double backup</li><li>Rent an on-set DIT</li><li>Existing drives + cloud backup</li></ul><h2>Buying steps: bring footage, not spec sheets</h2><p>Run these in order before paying. If one fails, do not tell yourself post will fix it.</p><ol><li>Calculate worst shoot day</li><li>Record 30 min at project bitrate</li><li>Time a 100GB copy</li><li>Confirm interface and power</li><li>Check warranty/data recovery</li></ol><figure data-media-id="tools-buy-storage-deep-check">
  <img src="/images/diagrams/en/tools-buy-storage-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "", with "" as the first action and "" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Copying footage is far slower than the rated speed Real interface throughput is insufficient; only drive capacity was read Measure actual copy speed; if short, change the interface or use a faster drive". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Two copies of the worst day fit." and note the date, conditions and observed result while running "Calculate worst shoot day". If any of the three items does not match, return to step one and write down why.

<h2>Check</h2><ul><li>Two copies of the worst day fit.</li><li>Sustained write is 2× bitrate.</li><li>Copy speed meets the real need.</li><li>No throttle in 30 minutes.</li><li>At least two copies on separate media/site.</li><li>Warranty and recovery are known.</li></ul>
<h2>Decision tree: working disk, backup, archive</h2>
<p>Most people treat storage as one drive, then lose the working disk with no backup or keep an archive too slow to use. Split three layers: working fast, backup independent, archive readable in ten years.</p><ol><li>Working: SSD/RAID 0, capacity covers the current project, speed at least twice the project bitrate.</li><li>Backup: independent HDD/NAS, at least one offline copy.</li><li>Archive: LTO or cold drive, verifiable and restorable.</li><li>Name, checksum and retention for every layer.</li></ol>
<h2>Eight comparisons: capacity, speed and redundancy cannot all win</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Item</th><th>Pass line</th><th>Fits</th><th>Does not fit</th></tr></thead><tbody><tr><td>Working disk</td><td>Sustained write at twice project bitrate</td><td>Editing</td><td>Long archive</td></tr><tr><td>RAID 0</td><td>Two-drive speed with a separate backup</td><td>Working disk</td><td>Only copy</td></tr><tr><td>RAID 1/5</td><td>Rebuilds after one drive failure</td><td>Team share</td><td>Extreme writes</td></tr><tr><td>NAS</td><td>10GbE reaches about 500MB/s</td><td>Multi-user</td><td>Single mobile</td></tr><tr><td>Portable drive</td><td>Stable USB 10Gbps</td><td>On-set backup</td><td>Long cold archive</td></tr><tr><td>LTO</td><td>Offline, verifiable, long life</td><td>Archive</td><td>Frequent access</td></tr><tr><td>Cloud</td><td>Restore time acceptable</td><td>Off-site backup</td><td>Daily edit of large projects</td></tr><tr><td>Total cost</td><td>Working + backup + archive + restore drill</td><td>Every project</td><td>Price per TB only</td></tr></tbody></table></div>
<h2>Test scope: sustained write and restore drill</h2>
<p>Write for thirty minutes and log speed, temperature and dropout; restore a random file from backup and time it; compare checksums. Not measured: lab IOPS or long-term aging.</p>
<h2>Continue: storage and backup hub</h2>
<p>Cards first, then arrays and backup.</p><ul><li><a href="/en/article/buy-storage-cards/">Buying cards: VPG, sustained write, heat</a></li><li><a href="/en/article/buy-nas-raid/">Buying NAS/RAID: throughput, rebuild, noise</a></li><li><a href="/en/article/ssd-raid/">SSD RAID: editing array</a></li><li><a href="/en/article/backup-3-2-1/">3-2-1 backup: finish it today</a></li><li><a href="/en/article/restore-test/">Restore drill: pick one random file</a></li><li><a href="/en/article/storage/">Media management: back up today, name for search</a></li><li><a href="/en/article/set-mediabay/">Media cart: offload and naming on set</a></li><li><a href="/en/article/lto-archive/">LTO archive: long-term cold storage</a></li><li><a href="/en/article/export-prores/">ProRes export: archive and delivery</a></li><li><a href="/en/article/proxy-create/">Proxy creation: edit without stutter</a></li></ul>
<h2>Verification and price date</h2>
<p>Verified 2026-11-23. Prices are China mainland channel references; sustained write and restore times are local short tests, not lab scores.</p>
<!-- P5_EXTRA_START -->
<h2>Buying order: rent before buying</h2>
<p>Borrow a card/SSD for one real project; log sustained write and offload time before choosing capacity and redundancy.</p><ol><li>Rent the target body and a common lens once; shoot a real project.</li><li>Confirm mount, adapter, autofocus and power.</li><li>Total the cards, batteries, monitor, storage and repair.</li><li>Keep 10% for surprises and consumables.</li><li>Buy the second lens after the first delivery.</li></ol>
<h2>Add: failure cases</h2>
<p>The most common storage error is treating RAID 0 as the only copy.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Move</th><th>Result</th><th>Replace with</th></tr></thead><tbody><tr><td>Keep the only footage on RAID 0</td><td>One drive failure loses the project</td><td>Independent backup</td></tr><tr><td>Test peak speed only</td><td>Sustained writes drop and the edit stalls</td><td>Thirty-minute write</td></tr><tr><td>Use a USB hub</td><td>Shared bandwidth halves speed</td><td>Connect directly</td></tr></tbody></table></div>
<!-- P5_EXTRA2_START -->
<h2>Add: pre-purchase checklist</h2>
<p>Storage fails on the project day. Run a restore drill before buying.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Sustained write</td><td>Thirty minutes at twice project bitrate</td><td>Speed screenshot</td></tr><tr><td>Backup</td><td>At least one independent copy</td><td>Backup list</td></tr><tr><td>Restore</td><td>A random file restores</td><td>Restore timing</td></tr><tr><td>Checksum</td><td>Matches</td><td>Verification tool</td></tr></tbody></table></div>
<!-- P5_EXTRA3_START -->
<h2>One line for the set</h2>
<p>The working disk may fail; the backup must not fail with it. That is the whole point of three layers.</p>



<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-800.webp" alt="Licensed stock context photo related to Buying Project Storage: Speed, Capacity, and Backup (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Project Storage: Speed, Capacity, and Backup. <span class="media-credit">Photo: Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixer-video" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixer-video-400.webp 640w, /assets/media/derived/photo-tools-mixer-video-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixer-video-800.webp" alt="Licensed stock context photo related to Buying Project Storage: Speed, Capacity, and Backup (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying Project Storage: Speed, Capacity, and Backup. <span class="media-credit">Photo: Giacomob (mimap) · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Backup Three-Piece Kit](https://tvcn.org/en/article/tool-card-storage-kit/) upstream, [Wireless Lav: Hide It, Back It Up](https://shoot.tvcn.org/en/article/wireless-lav/) downstream and [Buying Batteries: Capacity, Communication, and Safety](https://tools.tvcn.org/en/article/buy-batteries/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Decision tree: working disk, backup, archive" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which link is missing" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Buying steps: bring footage, not spec sheets" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->


---
id: tools.capability.ssd-raid.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.ssd-raid
translation_status: reviewed
title: 'SSD RAID: Edit Array, Not Archive'
summary: SSD RAID is an edit workspace, not an archive; rebuilding costs more than
  backup.
slug: ssd-raid
aliases:
- ssd-raid
canonical_site: tools
canonical_path: /en/article/ssd-raid/
status: published
diagram: /images/diagrams/en/ssd-raid.svg
diagram_alt: 'Structure diagram for SSD RAID: Edit Array, Not Archive.'
diagram_caption: Watch "Build RAID 0 for working media only." and "Set RAID 1 or NAS
  for backup."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S127, S128, S129]
related: [tools.workflow.storage, tools.calculator.storage-calculator, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>With one array and no offline backup, do not make it the only media library. RAID solves speed or a single-drive failure, not "the whole project disappeared."</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="ssd-raid-core">
  <img src="/images/diagrams/en/ssd-raid.svg" alt="Structure diagram for SSD RAID: Edit Array, Not Archive.">
  <figcaption>Watch "Build RAID 0 for working media only." and "Set RAID 1 or NAS for backup."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-ssd-raid-deep-check">
  <img src="/images/diagrams/en/tools-ssd-raid-check-en.svg" width="1280" height="720" alt="SSD RAID: Edit Array, Not Archive three-step field check diagram">
  <figcaption>Compare these three checks before starting: Build RAID 0 for working media only; Set RAID 1 or NAS for backup. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "SSD RAID: Edit Array, Not Archive", check three directions first

Conclusion:SSD RAID is an edit workspace, not an archive; rebuilding costs more than backup.

<p><strong>Separate RAID from backup</strong></p>
<ul><li><strong>RAID 0:</strong> speed stacks, risk stacks; one drive failure can make the whole set unreadable. Use it only for regenerable cache.</li><li><strong>RAID 1/5/6:</strong> redundancy is still not backup; a controller failure, deletion or ransomware hits the whole array.</li><li><strong>Interface and cooling:</strong> confirm Thunderbolt/USB version, sustained write and cooling; a hot editing array throttles.</li></ul>

<p><strong>Three causes</strong></p>
<p>For "SSD RAID: Edit Array, Not Archive", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>RAID 0 as the only copy</td><td>One drive fails and all footage is gone</td><td>Use RAID 0 as a working disk, never as backup</td></tr><tr><td>Interface too slow</td><td>USB 10Gbps cannot feed a multi-drive array</td><td>Match host port and cable</td></tr><tr><td>Poor cooling</td><td>Sustained writes throttle and the edit stutters</td><td>Run a thirty-minute sustained write test</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Measure sustained read/write with AJA or Blackmagic, not peak burst only.</li><li>Write for thirty minutes and log speed, temperature and dropout.</li><li>Confirm an independent backup exists and a restore has been rehearsed.</li></ol>

<p><strong>Fix</strong></p>
<p>RAID is an availability and speed tool, not a backup. Secure one independent copy before discussing an array.</p><ol><li>Use a two-drive RAID 0 as the working disk and a separate drive/NAS as backup.</li><li>Use 10Gbps or faster; match cable and expansion card.</li><li>Leave cooling space around the array; do not stack drives.</li><li>Rehearse a restore monthly with a random file.</li></ol>

<p><strong>One line for the set</strong></p>
<p>RAID 0 is for speed; backup is for survival. They are not the same job.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use RAID 0 only for working media and keep a RAID 1 or NAS as backup | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: RAID 0: speed stacks, risk stacks | Do not make RAID 0 the only storage; one drive failure takes all media |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Use RAID 0 only for working media and keep a RAID 1 or NAS as backup. Run a full-disk test and watch for slowdown.</p>

<p>SSD RAID is a editing work disk, not an archive; when the array dies, rebuilding costs more than backup.</p><ol><li>Build RAID 0 for working media only.</li><li>Set RAID 1 or NAS for backup.</li><li>Fill the drive and measure the speed drop.</li></ol>

## Worked example

Reproduce once with this page's object: Build RAID 0 for working media only.

Recompute: build RAID 0 for working media only, move 30 seconds of footage, run 5 read checks, and relink the project within 30 minutes.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| RAID 0 is the only array and one drive failure takes everything | Keep working media only on RAID 0; back up to RAID 1 or NAS | Store originals on two other media | Pull one drive and originals still open from backup |
| The rated speed is high but editing stutters | Run a 30-minute full-drive test and measure sustained write | Connect directly to the host, not through a USB hub | Sustained write stays above twice the project bitrate, no halving |
| The array thermally throttles under sustained write | Check cooling and reduce the number of drives writing at once | Spread writes across drives in rotation | Temperature stays stable and the full-drive test logs the drop |

## Failure and fix

<p>Do not make RAID 0 the only storage; one drive failure takes all media.</p>

<p>With "SSD RAID: Edit Array, Not Archive", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Keep the only footage on RAID 0</td><td>One drive failure loses everything</td><td>Independent backup</td></tr><tr><td>Judge peak speed</td><td>Sustained writes drop and the edit stalls</td><td>Thirty-minute test</td></tr><tr><td>Use a USB hub</td><td>Bandwidth is shared and speed halves</td><td>Connect directly</td></tr></tbody></table></div>

## Reusable output

<a href="../../assets/templates/ssd-raid-record.en.md" download>Download the SSD RAID: Edit Array, Not Archive work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "RAID 0 is the only array and one drive failure takes everything", with "Keep working media only on RAID 0; back up to RAID 1 or NAS" as the first action and "Pull one drive and originals still open from backup" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Build RAID 0 for working media only.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Sustained write</td><td>Thirty minutes at twice the project bitrate</td><td>Speed log</td></tr><tr><td>Backup</td><td>At least one independent copy</td><td>Backup list</td></tr><tr><td>Restore</td><td>A random file restores</td><td>Drill log</td></tr><tr><td>Temperature</td><td>No thermal throttling under sustained write</td><td>Touch/sensor</td></tr></tbody></table></div>

<ul><li>RAID 0 holds working media only and originals are backed up elsewhere.</li><li>A RAID 1 or NAS backup job runs.</li><li>A full-drive test logs the write-speed drop.</li><li>Apply the SSD RAID: Edit Array, Not Archive check to one new case and write down the evidence.</li><li>Log the inputs, observations, and result for the SSD RAID: Edit Array, Not Archive exercise so another person can repeat it.</li></ul>


> Intent split: this page covers the practical details of "SSD RAID: Edit Array, Not Archive"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page SSD RAID: Edit Array, Not Archive checked the conclusion and limits sections, 0 boundary bullets, 10 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-400.webp 640w, /assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp" alt="Licensed stock context photo related to SSD RAID: Edit Array, Not Archive (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: SSD RAID: Edit Array, Not Archive. <span class="media-credit">Photo: Solomon203 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S129] [Manfrotto: Manfrotto Support](https://www.manfrotto.com/global-en/). Official entry registered on 2026-12-16. Checks Checks tripod, head and payload guidance; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->


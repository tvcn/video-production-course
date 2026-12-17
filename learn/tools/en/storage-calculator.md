---
id: tools.calculator.storage-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.storage-calculator
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Storage Calculator: Separate GB Before Scheduling Cards'
summary: 'A decimal 128GB card at 200Mbps with a 10 percent reserve gives about 76.8 minutes; plan the original and two backups separately without converting capacity to GiB twice.'
slug: storage-calculator
aliases:
- storage-calculator
canonical_site: tools
canonical_path: /en/article/storage-calculator/
status: published
diagram: /images/diagrams/en/storage-calculator.svg
diagram_alt: 'Teaching assumptions of a decimal 128GB card at 200Mbps with 10 percent reserve give about 76.8 minutes; original and two backups are budgeted separately and formatted capacity is checked elsewhere'
diagram_caption: 'Follow decimal capacity on the left through bitrate and reserve to record time: 128GB keeps 12.8GB of planning headroom and yields about 76.8 minutes. Three copies need three independent destinations; 76.8 minutes alone does not mean backup is complete. Original TVCN explanatory diagram, not a test result.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S135, S128, S126]
related: [tools.guide.buy-storage, tools.guide.buy-storage-cards, tools.deep.deep-backup-321]
source_kind: sourced
test_context: "Copy and formula review only: no write test was performed on cards, cameras, readers or backup systems. The 128GB, 200Mbps, 10 percent reserve and three-copy plan are teaching assumptions, not market data or a device-performance report."
known_failures: "Known limits: the calculator uses decimal GB and does not model file-system overhead, extra audio, containers, variable bitrate, segmented recording, sustained card speed or heat. Entering GiB as GB deducts capacity twice, and a reserve percentage is not measured free space."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="storage-calculator-core">
  <img src="/images/diagrams/en/storage-calculator.svg" width="1280" height="720" alt="Teaching assumptions of a decimal 128GB card at 200Mbps with 10 percent reserve give about 76.8 minutes; original and two backups are budgeted separately and formatted capacity is checked elsewhere">
  <figcaption>Follow decimal capacity on the left through bitrate and reserve to record time: 128GB keeps 12.8GB of planning headroom and yields about 76.8 minutes. Three copies need three independent destinations; 76.8 minutes alone does not mean backup is complete. Original TVCN explanatory diagram, not a test result.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-storage-calculator-deep-check">
  <img src="/images/diagrams/en/tools-storage-calculator-check-en.svg" width="1280" height="720" alt="Storage Calculator: Separate GB Before Scheduling Cards three-step field check diagram">
  <figcaption>Compare these three checks before starting: Record bitrate from the current camera mode…; Record nominal capacity from the card label…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The task is to turn card capacity, bitrate and reserve into an executable recording window. With the default teaching assumptions—nominal decimal 128GB, 200Mbps and a 10% reserve—one card gives an estimated **76.8 minutes**. A 70-minute plan leaves about 6.8 minutes in the model.

128GB is decimal capacity, not the same thing as 128GiB on an operating-system display. A nominal 128GB is about 119.2GiB by binary conversion alone, before formatting reduces usable space further. Keep 128 in the calculator instead of converting to GiB and deducting capacity again. The original plus two backups are three independent destinations, each needing its own capacity and copy window.

<!-- CALCULATOR -->

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Nominal capacity of 128GB | Card label, packaging or manufacturer specification | Entering an operating-system GiB value as decimal GB |
| Recording bitrate of 200Mbps | Current camera mode and a project test file | Replacing bitrate with the "4K" resolution label |
| Reserve of 10% | Project storage plan; a teaching assumption here | Assuming it already covers every formatting and file overhead |
| Target continuous record time | Shot list, rehearsal and longest planned take | Dividing a whole day by card count without changeover and backup |
| Card type and sustained write ability | Camera compatibility list, manufacturer data and a long-record test | Looking only at capacity or peak speed |
| File system and formatted free space | Camera format menu and computer disk information | Mixing nominal capacity, GiB and available bytes |
| Backup destinations and copy time | Each drive's free space, reader speed and verification workflow | Calling multiple folders on one drive independent backups |

Use it for constant or nearly constant average-bitrate recording estimates and for comparing capacity, bitrate and reserve. Variable bitrate, proxies, extra audio tracks, special containers and high frame rates need actual files or a fuller bitrate model. This page does not certify sustained card performance.

## How to do it

1. Record bitrate from the current camera mode rather than guessing from "4K"; enter 200Mbps for the teaching example.
2. Record nominal capacity from the card label and confirm decimal GB; enter 128 rather than a GiB display value.
3. Record formatted available bytes and file system separately for field checks; do not put them into the decimal-capacity field.
4. Write the 10% reserve as a project assumption and list which changeover, file-tail, audio or container costs it is meant to cover.
5. Enter 128, 200 and 10, read about 76.8 minutes and keep both the unrounded result and displayed rounding in the record.
6. Schedule the longest take plus changeover margin. A 70-minute plan uses about 15.47GB of planning capacity per hour, with reserve retained.
7. List available capacity and expected copy windows separately for the original, Backup A and Backup B; backup is complete only when all copies finish.
8. Record a test of the planned duration with the target camera and card, then inspect files, segmentation, heat and actual use before signing off the window.

Unit consistency comes before scheduling because GB/GiB mistakes create precise-looking but false answers. Separating backup capacity prevents a card that is still recording from being mistaken for safely copied media.

## Worked example

Conditions: all values are teaching assumptions. One nominal 128GB decimal-capacity card, average video bitrate 200Mbps, reserve 10%, planned continuous recording 70 minutes and two independent backup drives. No real write or backup-speed test was performed.

### Full substitution

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 1GB = 8000Mb; convert nominal capacity to Mb | 128 × 8000 = 1,024,000Mb |
| 2 | Storage per second = 200Mbps ÷ 8 | 25MB/s |
| 3 | Storage per minute = 25 × 60 | 1500MB = 1.5GB/min |
| 4 | Theoretical time without reserve = 1,024,000 ÷ 200 ÷ 60 | ≈ 85.333 minutes |
| 5 | Reserve = 128 × 10% | 12.8GB; planning capacity is 115.2GB |
| 6 | Calculator result = 128 × 8000 ÷ 200 ÷ 60 × 0.90 | 76.8 minutes |
| 7 | Planned use for 70 minutes = 70 × 1.5 | 105GB; 10.2GB remains against 115.2GB |
| 8 | Budget each of the three destinations separately | Up to 115.2GB per destination, 345.6GB total, not on one card |

Final decision: provisionally schedule 70 minutes of continuous recording with about 6.8 minutes of model margin, but only after a target-device long-record test. If 200Mbps is a variable-bitrate peak rather than an average, or formatting and extra tracks exceed the assumptions, shorten the card plan, change cards or retest instead of reusing 76.8 minutes.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Longest take exceeds the card estimate | Split the take, change cards or lower average bitrate | Increase capacity and recalculate | New plan is below the tested recording window |
| Camera displays about 119GiB | Check nominal 128GB against binary conversion | Record decimal specification as the input basis | 128GB ÷ 2³⁰ converts to about 119.2GiB |
| Formatted free space is lower | Record formatting and file-system use separately | Increase reserve and reschedule cards | Menu bytes match the record |
| Variable-bitrate shots vary widely | Measure actual file average bitrate and peak | Recalculate conservatively at a higher average | Comparable-shot file size can be reproduced |
| Original has room but backup drives do not | Add independent destinations or reduce the batch | Complete both backups in batches before formatting | Backup A and B have complete files and verification records |
| Long recording stops or splits | Check sustained writing, format, heat and compatibility | Use a validated card or shorten each segment | Target-format long-record test passes |
| Camera time differs from the calculator | Check actual files for the current format | Re-enter average bitrate and round conservatively | Actual usage and model variance are documented |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| A 128GB card calculates to about 64 minutes | Capacity was first converted to about 119GiB and then treated as decimal GB | Restore 128 in the calculator and record GiB/free space separately |
| Entering 10 produces about 76.8 minutes | 10 means 10%, not 10 minutes or 0.1% | Confirm units and recalculate 1 − 10/100 = 0.9 |
| Theoretical 85 minutes cannot be recorded | Formatting, extra tracks, segmentation or sustained-write limits | Correct the plan with actual files and a target-card long-record test |
| Three "backups" occupy one drive | Multiple folders were mistaken for independent copies | Distribute across independent media and verify each copy |
| Remaining time changes after a new shot | Variable bitrate follows scene complexity | Update average bitrate from the new shot's actual usage |
| Copy finishes but files will not open | Interrupted copy, missing verification or damaged source | Stop formatting the original, recopy and verify integrity |
| Total capacity is enough but the shoot still stops | No changeover, copy or battery windows were scheduled | Add card-change and backup blocks to the shot schedule |

### Avoid

Do not treat nominal capacity as formatted free space. Do not convert units twice to match a computer display. Do not replace project records with camera remaining time. Do not format the original before backup verification. Do not use a capacity calculation as proof of card speed.

## Acceptance checklist

- [ ] Capacity is explicitly decimal GB; 128 was not converted to about 119GiB and then entered again.
- [ ] 200Mbps comes from the current mode or actual files, not a "4K" label.
- [ ] The 10% reserve is a stated planning assumption; formatting and extra overhead have separate checks.
- [ ] 128×8000÷200÷60×0.9 recalculates to 76.8 minutes with consistent rounding.
- [ ] The 70-minute plan uses about 105GB and leaves about 6.8 minutes of model margin.
- [ ] Original, Backup A and Backup B each have a destination, free-capacity figure and copy window.
- [ ] Card type, file system, long-record segmentation and actual file use are confirmed by a field test.
- [ ] The example is labelled as teaching assumptions, not market data, platform rules or measured results.

## Reusable output

<a href="../../../assets/templates/storage-calculator-record.en.md" download>Download the storage-time and backup verification record template (Markdown)</a>

The template covers unit basis, formatted free space, bitrate source, reserve assumption, card window, three destinations and measured variance. Add a row for each card or recording mode and retain earlier records after a change.

## Limits

- The formula uses decimal GB: 1GB = 8000Mb. A nominal 128GB converts to about 119.2GiB; formatted usable capacity must be recorded separately.
- The 10% reserve is a teaching assumption, not a universal measured value for file systems, audio, containers, variable bitrate or device overhead.
- 128GB, 200Mbps, 70 minutes and three copies are demonstrations. This page contains no real device-write test, market data or platform rules.
- Final acceptance uses a long recording with the target camera, card and format, plus temperature notes, actual files and backup verification.

> Intent split: this page covers units, substitution and field verification for "Storage Calculator: Separate GB Before Scheduling Cards"; the owner is `tools.guide.buy-storage`. Read <a href="https://tools.tvcn.org/en/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level storage decision, then return here for a single-card window. This page does not replace storage purchasing.

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-400.webp 640w, /assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-800.webp" alt="Licensed stock context photo related to Storage Calculator: Separate GB Before Scheduling Cards (not a test of this page)" width="1280" height="932" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Storage Calculator: Separate GB Before Scheduling Cards. <span class="media-credit">Photo: Matson Collection · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S135] [Panasonic: Lumix Support](https://www.panasonic.com/global/consumer/lumix/support.html). Official entry registered on 2026-12-16. Checks Checks camera manuals and recording specs; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S126] [Rosco: Rosco](https://www.rosco.com/). Official entry registered on 2026-12-16. Checks Checks colour-temperature and lighting gel data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20120506085914/http://rosco.com:80/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

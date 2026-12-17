---
id: tools.capability.lto-archive.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.lto-archive
translation_status: reviewed
title: 'LTO Archive: Cold, Cheap, Slow'
summary: LTO is for cold archive, not same-day editing; calculate restore time before
  cost per TB.
slug: lto-archive
aliases:
- lto-archive
canonical_site: tools
canonical_path: /en/article/lto-archive/
status: published
diagram: /images/diagrams/en/lto-archive.svg
diagram_alt: 'Structure diagram for LTO Archive: Cold, Cheap, Slow.'
diagram_caption: Watch "Time a 1 TB restore from LTO to" and "If it exceeds the project
  cycle, it cannot"; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S127, S118, S128]
related: [tools.capability.matte-box, tools.capability.mirrorless-video, shoot.camera.composition]
source_kind: sourced
---
<p>For random access, frequent edits or projects under 10TB, LTO is not economical. Use drives plus cold cloud first; move to tape when the archive really grows. This page treats restore time and cost per TB as two separate jobs: tape is cheap, but one retrieval takes hours — first confirm how fast you can get footage back, then talk about how much it saves. Reading only the per-TB price is how cold storage gets mistaken for a working disk.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lto-archive-core">
  <img src="/images/diagrams/en/lto-archive.svg" alt="Structure diagram for LTO Archive: Cold, Cheap, Slow.">
  <figcaption>Watch "Time a 1 TB restore from LTO to" and "If it exceeds the project cycle, it cannot"; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="storage-core">
  <img src="/images/diagrams/en/storage.svg" width="1280" height="720" alt="Comparison diagram of LTO Archive: Cold, Cheap, Slow and Media Management: Back Up Today, Name for Finding.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/storage/">Media Management: Back Up Today, Name for Finding</a>: check whether A card is copied to a work drive, then verify LTO is for cold archive, not same-day editing here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with one 1 TB restore timing and one cost-per-TB calculation, check LTO's retrieval speed and long-term cost separately, then decide whether it belongs in cold storage or as a working disk.

Conclusion: LTO suits long-term cold archive, not same-day editing. First time how long a 1 TB restore to disk takes — beyond the project cycle it cannot be a working disk; only once restore time is acceptable do you calculate cost per TB and storage conditions (generation compatibility, catalogue and checksums, two off-site copies). Reverse the order and the "tape is cheap" argument will mislead you.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Archive is large enough and mainly cold | Total volume and access frequency | Under 10TB or needing random access, drives plus cloud are cheaper |
| Restore time fits the project cycle | Time a 1 TB restore to disk | A 1 TB restore takes hours; do not use LTO as an editing disk |
| A catalogue, checksums and off-site rotation exist | Whether the software builds a catalogue and checksums, with two off-site copies | Tape without a catalogue is just a tape; a restore won't know which volume holds a file |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

Measure restore first, cost second, storage process last. Do not reverse the order.

1. Time a real 1 TB copy from LTO to disk and record the number.
2. Compare restore time with the project cycle: beyond the cycle it is cold storage only, never a working disk.
3. Confirm generation compatibility: a new drive usually reads one generation back, not forward — plan the migration path.
4. Confirm the software builds a catalogue and checksums — a restore needs to know which volume and partition holds a file.
5. Calculate cost per TB and confirm at least two off-site copies with a planned migration to new media.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a lab test. 1 LTO tape and 1 drive, timed while restoring 1 TB to disk; a 12 TB archive with a 2-day cycle and 2 off-site copies.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Copy 1 TB from LTO to disk with a timer and log 1 elapsed figure | The 1 TB restore has a measured time, not an estimate |
| 2 | Compare that time with the 2-day project cycle | 1 line says cold storage only or working disk |
| 3 | Check generation compatibility: the drive reads tapes from 1 generation back, and log 1 migration path | 1 path has an owner and a date |
| 4 | Check the catalogue and checksums and locate 1 file down to volume and partition | 1 file is located without relying on memory |
| 5 | Calculate cost per TB and confirm 2 off-site copies | 1 per-TB figure exists and 2 copies have storage records |

Failure contrast: if step 4 cannot locate the file's volume, the write had no catalogue or checksums. Rebuild the index with catalogue software and redo the archive in 1 pass; do not find tapes by memory.

Final decision: the 1 TB restore fits the cycle, the catalogue locates 1 file and 2 off-site copies exist; only when all 3 checks pass is LTO used for cold storage. Otherwise use drives plus cold cloud.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 12, 2, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Same-day editing and random access to footage | Use an array as the working disk; LTO only for cold archive | Small projects use drives plus cloud directly | Working-disk random access latency is acceptable |
| Archive over 10TB, mainly long-term preservation | Adopt LTO and measure restore time first | Drives plus cold cloud combination | 1 TB restore time is acceptable within the project cycle |
| Tapes have no catalogue or checksums | Switch to archival software with catalogue/checksums and reindex | Manual file lists (not recommended) | A file can be located to a volume and partition |
| Only one tape, no off-site copy | Add a second copy off-site | Keep key footage in cold cloud as well | At least two off-site copies and a clear migration path |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Trying to edit straight from LTO and stalling on restore | Cold storage was treated as a working disk, ignoring sequential access | Restore footage to disk before editing; LTO stores finished archives only |
| Cannot find which volume a file is on at restore | No catalogue or checksums were written | Rebuild the index with catalogue/checksum software and redo the archive |
| A new drive cannot read old tapes | Generation incompatibility; new drives read only one generation back | Migrate to new-generation media on schedule; keep a compatible drive |
| Tape is damp or stored badly | Storage conditions were ignored | Control temperature/humidity and dust, keep two off-site copies, migrate regularly |

## Why restore time comes before cost per TB

Tape's low per-TB price is its advantage for cold storage — but only while you rarely retrieve it. LTO reads sequentially, so restoring 1 TB takes hours, which is exactly why it cannot be a working disk: today's cut cannot wait. If you buy tape on the per-TB price and then discover restore is too slow, you end up buying a working-disk setup as well — more expensive overall. Measure restore time first, confirm it fits the project cycle, then calculate per-TB cost, so that "cheap" applies to the right job: long-term cold storage.

## When LTO is not economical

When you need random access, frequent edits, or a project under 10TB, LTO's cost and complexity are not worth it: the drive, tapes, archival software and off-site process are all extra burden. Start with drives plus cold cloud, and move to tape only when the archive has genuinely grown and the footage is "write once, rarely read." The only test that matters is this: does the retrieval frequency of this batch and the wait you can tolerate match tape's cold-storage nature? If it is long-term archive you rarely touch, LTO pays off; if you pull it daily, keep it on disk.

## Check

- [ ] A 1 TB restore is timed
- [ ] Restore time compared with the project cycle; cold storage vs working disk is clear
- [ ] Software builds a catalogue and checksums; a file can be located to a volume/partition
- [ ] Generation compatibility and migration path confirmed; cost per TB recorded
- [ ] At least two off-site copies, with storage conditions (temperature, humidity, dust) arranged

## Reusable output

<a href="../../assets/templates/lto-archive-record.en.md" download>Download the LTO Archive: Cold, Cheap, Slow work record (Markdown)</a>

The template carries a condition sheet, logs for restore and cost, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Restore time and cost per TB are two independent judgments; this page measures restore before cost and does not carry the "cheap" result over to usability.
- Archive size, access frequency and storage conditions shift the thresholds; accept against measured restore and budget on the target project.

> Intent split: this page covers the practical details of "LTO Archive: Cold, Cheap, Slow"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-sound-technician-with-mixer-boom-slate-and-multiple" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sound-technician-with-mixer-boom-slate-and-multiple-400.webp 640w, /assets/media/derived/photo-tools-sound-technician-with-mixer-boom-slate-and-multiple-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sound-technician-with-mixer-boom-slate-and-multiple-800.webp" alt="Licensed stock context photo related to LTO Archive: Cold, Cheap, Slow (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: LTO Archive: Cold, Cheap, Slow. <span class="media-credit">Photo: Pattymooney · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S118] [FCC: Wireless Microphones](https://www.fcc.gov/wireless-microphones). Official entry registered on 2026-12-16. Checks Checks wireless audio spectrum and power rules; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

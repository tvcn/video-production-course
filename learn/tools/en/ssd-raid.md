---
id: tools.capability.ssd-raid.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.ssd-raid
translation_status: ai_edited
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
diagram_caption: 'This figure maps SSD RAID: Edit Array, Not Archive in order — Build RAID 0 for working media only; then Set RAID 1 or NAS for backup.'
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
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<p>With one array and no offline backup, do not make it the only media library. RAID solves speed or a single-drive failure, not "the whole project disappeared."</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="ssd-raid-core">
 <img src="/images/diagrams/en/ssd-raid.svg" alt="Structure diagram for SSD RAID: Edit Array, Not Archive.">
 <figcaption>This figure maps SSD RAID: Edit Array, Not Archive in order — Build RAID 0 for working media only; then Set RAID 1 or NAS for backup.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-ssd-raid-deep-check">
 <img src="/images/diagrams/en/tools-ssd-raid-check-en.svg" width="1280" height="720" alt="SSD RAID: Edit Array, Not Archive three-step field check diagram">
</figure>

## The tool answer
<p><strong>SSD RAID is an edit workspace, not an archive; rebuilding costs more than backup.</strong></p>
<p>For "SSD RAID: Edit Array, Not Archive", check three directions first</p>

## Separate RAID from backup

<ul><li><strong>RAID 0:</strong> speed stacks, risk stacks; one drive failure can make the whole set unreadable. Use it only for regenerable cache.</li><li><strong>RAID 1/5/6:</strong> redundancy is still not backup; a controller failure, deletion or ransomware hits the whole array.</li><li><strong>Interface and cooling:</strong> confirm Thunderbolt/USB version, sustained write and cooling; a hot editing array throttles.</li></ul>

## Three causes

## On-set diagnosis

<ol><li>Measure sustained read/write with AJA or Blackmagic, not peak burst only.</li><li>Write for thirty minutes and log speed, temperature and dropout.</li><li>Confirm an independent backup exists and a restore has been rehearsed.</li></ol>

## Fix

<p>RAID is an availability and speed tool, not a backup. Secure one independent copy before discussing an array.</p><ol><li>Use a two-drive RAID 0 as the working disk and a separate drive/NAS as backup.</li><li>Use 10Gbps or faster; match cable and expansion card.</li><li>Leave cooling space around the array; do not stack drives.</li><li>Rehearse a restore monthly with a random file.</li></ol>

## One line for the set

<p>RAID 0 is for speed; backup is for survival. They are not the same job.</p>

## Scope and limits

<ul><li>Do not make RAID 0 the only storage; one drive failure takes all media</li></ul>

## How to do it

<ol><li>Build RAID 0 for working media only.</li><li>Set RAID 1 or NAS for backup.</li><li>Fill the drive and measure the speed drop.</li></ol>

## Worked example

Use the page's object for one clean pass first: Build RAID 0 for working media only.

Check the figures: build RAID 0 for working media only, move 30 seconds of footage, run 5 read checks, and relink the project within 30 minutes.

## Failure and fix

<p>Do not make RAID 0 the only storage; one drive failure takes all media.</p>

<p>With "SSD RAID: Edit Array, Not Archive", these three moves make it worse. Pick one replacement action for SSD RAID and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Keep the only footage on RAID 0</td><td>One drive failure loses everything</td><td>Independent backup</td></tr><tr><td>Judge peak speed</td><td>Sustained writes drop and the edit stalls</td><td>Thirty-minute test</td></tr><tr><td>Use a USB hub</td><td>Bandwidth is shared and speed halves</td><td>Connect directly</td></tr></tbody></table></div>

## Reusable output

<a href="../../assets/templates/ssd-raid-record.en.md" download>Download the SSD RAID: Edit Array, Not Archive work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | RAID 0 holds working media only and originals are backed up elsewhere. | Pass / fail, with date |
| Check 2 | A RAID 1 or NAS backup job runs. | Pass / fail, with date |
| Check 3 | A full-drive test logs the write-speed drop. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-400.webp 640w, /assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp" alt="Licensed stock context photo related to SSD RAID: Edit Array, Not Archive (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: SSD RAID: Edit Array, Not Archive. <span class="media-credit">Photo: Solomon203 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S127] [LEE Filters: Colour Effect Filters](https://www.leefilters.com/lighting/colour-effect-1.html). Reference checked 2026-12-16. Covers photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail.
- [S128] [Sundance Institute: Artist Accelerator](https://www.sundance.org/artist-accelerator/). Reference checked 2026-12-16. Covers photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail.
- [S129] [Manfrotto: Manfrotto Support](https://www.manfrotto.com/global-en/). Reference checked 2026-12-16. Covers tripod, head and payload guidance; it does not replace a field test, and current specs or terms on the official site prevail.

<!-- SOURCES_END -->

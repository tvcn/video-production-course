---
id: tools.workflow.storage.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.workflow.storage
translation_status: ai_edited
translation_reviewed: 2026-11-28
title: "Media Management: Back Up Today, Name for Finding"
summary: "Create three retained copies on the shoot day, verify and restore from backup before formatting a card, and name files by date, project, scene, camera and card; includes capacity math, decision tables and a record template."
slug: storage
aliases: [storage, media management, backup]
canonical_site: tools
canonical_path: /en/article/storage/
status: published
difficulty: beginner
stage: workflow
format: workflow
tools: [media, output, budget]
authors: ["TVCN Tools Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/storage.svg
diagram_alt: "A card is copied to a work drive, offline drive and off-site copy before verification and restore tests authorise card formatting"
diagram_caption: 'This figure maps Media Management: Back Up Today, Name for Finding in order — Stop writes before wrap: confirm the last clip has finished writing, then record card ID, file count and total size; then Make three retained copies: card to work drive, work drive to offline drive, and offline drive to an off-site drive or cloud.'
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [tools.calculator.storage-calculator, tools.producing.stripboard, shoot.camera.composition]
depth: deep
deep_minutes: 7
sources:
- S70
- S29
- S57

content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="storage-core">
 <img src="/images/diagrams/en/storage.svg" width="1280" height="720" alt="A card is copied to a work drive, offline drive and off-site copy before verification and restore tests authorise card formatting">
 <figcaption>This figure maps Media Management: Back Up Today, Name for Finding in order — Stop writes before wrap: confirm the last clip has finished writing, then record card ID, file count and total size; then Make three retained copies: card to work drive, work drive to offline drive, and offline drive to an off-site drive or cloud.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-backup-321-core">
 <img src="/images/diagrams/en/deep-backup-321.svg" width="1280" height="720" alt="Comparison diagram of media storage and three independent 3-2-1 copies.">
 <figcaption>Compare the three independent copies in <a href="https://learn.tvcn.org/en/article/deep-backup-321/">3-2-1 Backup</a>: check whether the working disk, offline disk and off-site copy can each be restored, then verify here that all three pass before the card is formatted; copied is not recoverable.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The tool answer
A successful backup is not a copy operation that reached 100%. By the end of the shoot day, keep three independently readable copies: a work drive, an offline drive and an off-site drive or cloud copy. Compare checksums, or at least file counts and total sizes, then restore a file from backup and play it. Format the card only after both checks pass.

Names should carry at least date, project, scene, camera and card. Keep originals, proxies, project files and exports in separate folders. Footage that cannot be found or opened is not in a backed-up state.

### The 3-2-1 rule

Three copies, two media types and one off-site copy are the floor. A card can be the temporary source during transfer, but it stops counting as a retained copy once formatted. RAID and two-way sync are not independent backups: deletion or encryption can propagate to every copy.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Recorded minutes, camera count and actual bitrate | Call sheet, camera recording settings, test clips | Guessing capacity from a 4K label and ignoring high frame rates or extra cameras |
| Destination and medium for each copy | Storage plan and a physical check of the work, offline and off-site destinations | Keeping three drives in one bag or relying on one NAS entry point |
| Naming and folder owner | Project brief and an agreement between production and post | Reusing IMG_0001, New Folder or final version names |
| Verification and restore method | Checksum output, playback from backup, project restore record | Treating a completed progress bar as proof |
| Authority to format the card | Written release from the camera or data manager | Letting anyone format as soon as copying appears to finish |

Use this for single-camera through small multicamera shoots and projects that must hand off to post. It does not settle cloud-provider compliance, archive retention periods or editing-system performance; confirm those separately.

<!-- DEEP_DIVE_START -->
## Go deeper: for people already shooting

### Naming rules

Use date_project_scene_camera_card_take, for example 20261128_river_S02_B_C003_T02.mov. The date is the shoot date, not the copy date. Use the agreed project code and match scene, camera and card identifiers to the camera report. Useful root folders are footage, audio, graphics, project, proxy and export; filenames do not need to repeat the whole path.

After a rename, update the camera report, edit project and proxy references. Do not change only the display name in a file browser. Reserve incrementing version numbers for exports that create new files; record delivery status in the manifest rather than calling something final.

### Project archive

Keep a manifest at the project root with project name, shoot dates, cameras, bitrates, file counts, total sizes, checksums and the location of all three copies. For generated assets, also keep the model or service version, prompt, seed, references and generation record. Without them, a file can be proven to exist but not fully reproduced.

## How to do it

### An executable version of "back up today"

1. Stop writes before wrap: confirm the last clip has finished writing, then record card ID, file count and total size.
2. Make three retained copies: card to work drive, work drive to offline drive, and offline drive to an off-site drive or cloud. Do not leave the off-site copy permanently connected at the shoot location.
3. Compare automatically: match checksums file by file. If the tool cannot do that, compare counts and total sizes and list every difference.
4. Restore a sample: from the offline drive, restore one file from the start, middle and end to an empty folder. Open each one and check duration, picture and sound.
5. Apply names and folders: organise the copies with the agreed convention and update the manifest. Do not transcode originals for tidiness.
6. Release the card last: the data manager signs the record before formatting. On failure, keep the card, recopy and never delete from the source just because a copy job reported success.

Copy first, verify second, restore third and format last. This keeps the source available until the backup has been shown to work. Formatting before those checks turns a copy error into potential permanent loss.

### Capacity arithmetic

Estimate original video in decimal GB:

**File GB ≈ bitrate Mbps × duration seconds ÷ 8 ÷ 1000**

Add every camera first, then multiply by retained copies and planning headroom:

**Total GB = Σ(each camera bitrate × its duration) ÷ 8 ÷ 1000 × copies × (1 + headroom ratio)**

Budget audio, proxies, graphics, project caches and variable-bitrate peaks separately. Allocate capacity to each destination; the three-copy total is not the capacity needed on one drive.

## Worked example

Set-up: a hypothetical two-day shoot with two cameras recording 480 minutes each per day; camera A at 200 Mbps and camera B at 100 Mbps; three retained copies; 20% planning headroom. Every number below is demonstration arithmetic, not a measured project.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Camera A for one day: 200 × 480 × 60 ÷ 8 ÷ 1000 | 720 GB |
| 2 | Camera B for one day: 100 × 480 × 60 ÷ 8 ÷ 1000 | 360 GB |
| 3 | Originals for two days: (720 + 360) × 2 | 2,160 GB |
| 4 | Three retained copies: 2,160 × 3 | 6,480 GB |
| 5 | Add 20% headroom: 6,480 × 1.20 | 7,776 GB, about 7.78 TB |
| 6 | Reserve at each destination: 2,160 × 1.20 | 2,592 GB |

Decision: a nominal 4 TB medium at each destination is sufficient for this demonstration, with one work, one offline and one off-site. Before buying, still check usable capacity, sustained write and file system. Adding a 400 Mbps camera for the same time adds 1,440 GB per day of originals, so the plan must be recalculated rather than reused unchanged.

## When to choose which

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Checksums match and restore playback passes | Sign off, then format the card | None | The record contains checksum and restore evidence |
| Counts match but a file will not open | Keep the card, recopy and change port or cable | Restore from another copy for comparison | The failed file plays fully and matches the camera report |
| The off-site network is down | Finish work and offline copies; delay card formatting | Complete the off-site copy the next day | Reverify after the network returns and record completion time |
| The work drive is full but the offline drive has space | Stop writes and move completed projects | Switch to a confirmed spare drive | Counts and total sizes match in both folders |
| The NAS reports sync complete | Still create an offline copy | Add a versioned or read-only snapshot | Files open with the NAS disconnected |
| The camera team asks to format immediately | Let the data manager apply the release gate | Issue a verified spare card first | Keep the source card or complete every release item |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Copying finished but restored files are zero bytes | Writes were interrupted or the destination failed; progress does not prove content | Keep the card, use another destination and compare checksums again |
| Files exist but the edit project shows offline media | A rename or move broke project paths | Relink from the original structure and update the manifest |
| All three copies disappear together | Copies share an account, building or deletion path | Add an independent offline or off-site copy and break the deletion chain |
| A drive fills during the shoot | Camera count, bitrate changes, proxies or headroom were omitted | Recalculate from actual bitrate and move completed projects before rolling |
| Several files are called final | Filenames track versions but not delivery state | Use incrementing versions and put delivery state in the manifest |
| A sample clip plays but the project cannot be rebuilt | Only media was copied, not the project, plugins and font list | Collect dependencies and restore the project to an empty folder |

## Acceptance checklist

- [ ] The work drive, offline drive and off-site destination each hold a retained copy with different failure exposure.
- [ ] File counts, total sizes and checksums match at every destination, with all differences resolved.
- [ ] At least three files restored from backup, covering the start, middle and end, play fully.
- [ ] The card-format release records an owner and date.
- [ ] A randomly selected clip can be found within one minute using the naming rule.
- [ ] Capacity includes every camera, three copies and 20% planning headroom.
- [ ] Originals, proxies, projects, exports and generated-asset records are archived separately.

## Reusable output

<a href="../../../assets/templates/storage-record.en.md" download>Download the media backup and restore record template (Markdown)</a>

The template covers copy locations, capacity arithmetic, checksum samples, restore tests, card-format release and failures. Copy it for each shoot day instead of overwriting an earlier failure with the latest success.

## Limits

- The capacity formula uses decimal GB and average bitrate. Variable bitrate, audio, proxies, file systems and formatting overhead change actual use.
- Twenty percent is a planning recommendation, not a measured safety line. Sustained write, temperature, power and disk health need separate checks.
- Matching checksums do not establish artistic or legal value; provenance, rights and generated-media disclosure require separate review.
- A cloud copy may depend on account access, region, version retention and network conditions. An uploaded status alone is not acceptance.
- No drive, card or cloud service was performance-tested for this page. Example figures are demonstration calculations.
- Final acceptance means the target edit system can relink, the target player can play every deliverable and required files can be archived to the delivery standard.

<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-400.webp 640w, /assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-800.webp" alt="Licensed stock context photo related to Media Management: Back Up Today, Name for Finding (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Media Management: Back Up Today, Name for Finding. <span class="media-credit">Photo: Tony Webster · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-groundwater-monitoring-borehole-in-a-field-geogr" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-400.webp 640w, /assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-800.webp" alt="Licensed stock context photo related to Media Management: Back Up Today, Name for Finding (not a test of this page)" width="1280" height="964" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Media Management: Back Up Today, Name for Finding. <span class="media-credit">Photo: TCExplorer · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Source-registry access date 2026-11-26. Used to check container, codec and frame-checksum terminology in "Capacity arithmetic" and "verification and restore"; it is not a backup specification and proves no drive or copy speed on this page. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Recommendations](https://support.google.com/youtube/answer/1722171?hl=en) — Source-registry access date 2026-11-26. Used to check output-file codec and playback terminology in "Project archive"; it does not set naming rules, copy counts or card-release decisions. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specifications](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Source-registry access date 2026-11-26. Supports the instruction to obtain bitrate and recording mode from the specific device specification; the example is not claimed as a measurement from that camera. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->

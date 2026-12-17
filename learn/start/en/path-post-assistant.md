---
id: main.path.path-post-assistant
site: main
type: path
lang: en
route_role: core
translation_key: main.path.path-post-assistant
translation_status: reviewed
title: 'Post-Production Assistant Path'
summary: 'From footage naming, proxies and sync through rough-cut organisation, basic colour and audio, delivery QC and archive handover, build the workflow that editors trust.'
slug: path-post-assistant
aliases:
- path-post-assistant
canonical_site: main
canonical_path: /en/article/path-post-assistant/
status: published
diagram: /images/diagrams/en/path-post-assistant.svg
diagram_alt: 'Seven-step workflow diagram for Post-Production Assistant Path.'
diagram_caption: 'Run steps 1 to 7 in order; each leaves an inspectable output, and the next step should wait until it exists.'
difficulty: intermediate
stage: field-note
format: learning-path
authors:
- TVCN Editorial
last_verified: '2026-12-16'
review_due: '2027-06-16'
sources: [S106, S111]
depth: deep
deep_minutes: 9
related: [main.path.path-post, post.article.post-archive-lto-verify, post.article.post-proxy-crash-recovery]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->

<p>Prepare a computer that runs the edit software, two working drives, a naming convention, a delivery spec sheet and ffprobe or an equivalent inspection tool. Confirm frame rate, resolution, colour space and final delivery date before touching the first clip.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="path-post-assistant-core">
  <img src="/images/diagrams/en/path-post-assistant.svg" alt="Seven-step workflow diagram for Post-Production Assistant Path.">
  <figcaption>Run steps 1 to 7 in order; each leaves an inspectable output, and the next step should wait until it exists.</figcaption>
</figure>
<figure data-media-id="path-post-assistant-check">
  <img src="/images/diagrams/en/path-post-assistant-check.svg" alt="Post-Production Assistant Path acceptance sequence diagram.">
  <figcaption>After the seven steps, use this sequence to check every deliverable: it opens, recalculates and can be handed to the next person.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Conclusion first

Task: A post assistant is valuable not for extra clicks but for making footage findable, synced and reversible before it reaches the timeline. This path helps someone in their first two years run a fixed workflow for organisation, proxies, sync, rough-cut support, delivery QC and archive so editors rework less.

Conclusion: The first rule of post assisting is reversibility: originals stay read-only, working files live separately and every export carries a version. Lock naming and frame rate before proxies and sync, then verify delivery specs with a tool rather than a player that looks fine.

<p><strong>How this path runs</strong></p>
<p>From footage naming, proxies and sync through rough-cut organisation, basic colour and audio, delivery QC and archive handover, build the workflow that editors trust.</p><ol>
<li><strong>Step 1: Project structure and naming</strong>: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01_RAW set to read-only. Separate working files, proxies, audio, graphics, exports and archive. Write frame rate, resolution and colour space into a README so timecode and exports stay consistent. <em>Output: Folder tree, README spec page and read-only originals.</em></li>
<li><strong>Step 2: Verify, backup and proxy</strong>: Record file count and total size during copy, verify source against destination with a checksum tool, and only format cards after two backups exist. Generate proxies at half or quarter resolution with original frame rate and timecode intact, matching source filenames in a separate folder so the editor does not relink wrongly. <em>Output: Two-backup verification log, proxy files and source-to-proxy map.</em></li>
<li><strong>Step 3: Sync and multicam</strong>: Find a clap, flash or audio waveform peak as the sync point and check each camera stays within one frame. If no clear marker exists, use timecode or recorder waveform. Create a multicam sequence named scene_shot_camera and mark unsynced backup angles separately instead of mixing them into the master sequence. <em>Output: Synced sequence, per-scene offset and backup-angle labels.</em></li>
<li><strong>Step 4: Rough-cut support and logging</strong>: Tag clips as usable, backup or reject, and write a one-line summary plus timecode range for usable takes. Split interviews into subclips by question and group B-roll by action and location. When the editor opens the timeline, any clip should reveal its camera, card and source timecode. <em>Output: Tagged and summarised library, interview subclips and action-based B-roll groups.</em></li>
<li><strong>Step 5: Basic colour and audio prep</strong>: Do technical matching first: align white balance, exposure and colour space across cameras in a scene before a colourist adds style. For audio, check tracks and sample rate at 48 kHz and 24 bit, marking clipping, noise floor and missing channels. Do not hide missing sound with heavy noise reduction; flag it so the editor can decide on pickup or replacement. <em>Output: Matched timeline, audio issue list and 48 kHz/24 bit project.</em></li>
<li><strong>Step 6: Delivery QC</strong>: Before export, check resolution, frame rate, colour space, loudness, subtitles, filename and duration against the spec sheet. After export, read actual stream values with ffprobe, then watch the whole file for black frames, freezes, drift and subtitle misplacement. Note the viewing environment for alpha or HDR projects and never treat a review copy as a master. <em>Output: Tick-off QC sheet, ffprobe output and full-playback issue list.</em></li>
<li><strong>Step 7: Archive and handover</strong>: At wrap, archive project files, originals, proxies, audio, graphics, export versions, licences and QC records in separate folders. Produce a handover sheet listing project paths, software versions, plugin dependencies, open issues and three places the next person should inspect. Keep two archives and test readability every three months. <em>Output: Archive folder, handover sheet and inspection log.</em></li>
</ol>

<p><strong>Three exercises</strong></p>
<ol>
<li><strong>Exercise 1: Build a folder tree</strong>: Create the full structure with twenty dummy clips, rename them and write a README with originals set to read-only. <em>Output: A handover-ready tree and README.</em></li>
<li><strong>Exercise 2: Sync two cameras</strong>: Sync two clips by clap or waveform, record the frame offset and check the exported sequence. <em>Output: Synced sequence and offset table.</em></li>
<li><strong>Exercise 3: Run ffprobe QC</strong>: Export a fifteen-second test file and verify resolution, frame rate, duration and audio sample rate with ffprobe. <em>Output: QC sheet and command output.</em></li>
</ol>

<p><strong>Deliverables</strong></p>
<ul>
<li>Project folder tree and README spec page</li>
<li>Two-backup verification log</li>
<li>Source-to-proxy map</li>
<li>Synced multicam sequence</li>
<li>Tagged and summarised media library</li>
<li>Audio issue list and 48 kHz project</li>
<li>QC sheet, ffprobe output and archive handover sheet</li>
</ul>

<p><strong>Next step</strong></p>
<p>After this path, continue to path-post for advanced grading and mixing or read the proxy and crash-recovery guide to apply reversibility on a real job.</p>

## When it applies

| Input / condition | How to confirm | Not suitable or common error |
|---|---|---|
| Project specs | Frame rate, resolution, colour space and due date are written in README | Discovering a different frame rate after the edit starts |
| Storage and backup | Two separate working drives plus archive space, with originals read-only | Editing only on the system drive with no rollback |
| Software and plugins | Editing, proxy, audio and export tools work and versions are logged | The next person lacks a critical plugin after handover |
| Access and rights | The assistant may access originals and archive to the standard | Footage lives in a personal cloud folder that may disappear |

## Steps

1. **Project structure and naming**: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01_RAW set to read-only. Separate working files, proxies, audio, graphics, exports and archive. Write frame rate, resolution and colour space into a README so timecode and exports stay consistent. Output: Folder tree, README spec page and read-only originals.
2. **Verify, backup and proxy**: Record file count and total size during copy, verify source against destination with a checksum tool, and only format cards after two backups exist. Generate proxies at half or quarter resolution with original frame rate and timecode intact, matching source filenames in a separate folder so the editor does not relink wrongly. Output: Two-backup verification log, proxy files and source-to-proxy map.
3. **Sync and multicam**: Find a clap, flash or audio waveform peak as the sync point and check each camera stays within one frame. If no clear marker exists, use timecode or recorder waveform. Create a multicam sequence named scene_shot_camera and mark unsynced backup angles separately instead of mixing them into the master sequence. Output: Synced sequence, per-scene offset and backup-angle labels.
4. **Rough-cut support and logging**: Tag clips as usable, backup or reject, and write a one-line summary plus timecode range for usable takes. Split interviews into subclips by question and group B-roll by action and location. When the editor opens the timeline, any clip should reveal its camera, card and source timecode. Output: Tagged and summarised library, interview subclips and action-based B-roll groups.
5. **Basic colour and audio prep**: Do technical matching first: align white balance, exposure and colour space across cameras in a scene before a colourist adds style. For audio, check tracks and sample rate at 48 kHz and 24 bit, marking clipping, noise floor and missing channels. Do not hide missing sound with heavy noise reduction; flag it so the editor can decide on pickup or replacement. Output: Matched timeline, audio issue list and 48 kHz/24 bit project.
6. **Delivery QC**: Before export, check resolution, frame rate, colour space, loudness, subtitles, filename and duration against the spec sheet. After export, read actual stream values with ffprobe, then watch the whole file for black frames, freezes, drift and subtitle misplacement. Note the viewing environment for alpha or HDR projects and never treat a review copy as a master. Output: Tick-off QC sheet, ffprobe output and full-playback issue list.
7. **Archive and handover**: At wrap, archive project files, originals, proxies, audio, graphics, export versions, licences and QC records in separate folders. Produce a handover sheet listing project paths, software versions, plugin dependencies, open issues and three places the next person should inspect. Keep two archives and test readability every three months. Output: Archive folder, handover sheet and inspection log.

## Worked example

Conditions: two cameras with 128 GB each at 200 Mbps, proxies at quarter resolution and one fifth of source bitrate. Originals total 256 GB; two backups plus fifteen-percent margin need 256 × 2 × 1.15 = 588.8 GB, about 590 GB. Proxies take 256 ÷ 5 = 51.2 GB; with 20 GB reserved for project and exports, the working drive needs 256 + 51.2 + 20 = 327.2 GB free.

| Step | Operation | Observable result |
|---|---|---|
| 1 | 2 cameras × 128 GB | 256 GB of originals |
| 2 | 256 GB × 2 copies × 1.15 margin | 588.8 GB for two backups |
| 3 | 256 GB ÷ 5 | About 51.2 GB of proxies |
| 4 | 256 + 51.2 + 20 GB | 327.2 GB free on the working drive |

<!-- RECALC_CHECK -->
<p>Recalc method: Recalc method: backup capacity = originals × 2 × (1 + margin); working-drive need = originals + proxies + project and export reserve; substitute actual file sizes and bitrate ratio to verify.</p>

## Decision table

| Situation | First action | Alternative | Verification |
|---|---|---|---|
| Lip sync is still half a frame off after sync | Nudge line by line and log offsets rather than moving the whole clip | Do not stretch audio speed to hide it | Spot-check three talking shots and keep every offset within one frame |
| Proxy links break or show glitches | Relink the proxy folder and verify filenames and timecode | Do not transcode originals directly on the timeline | Play thirty seconds and confirm the offline-media list is empty |
| Export plays but loudness is over spec | Read loudness and true peak with a meter and re-export to platform target | Do not judge by ear alone | Record ffprobe and meter values in the QC sheet |
| The next editor lacks a plugin and cannot open the project | Export XML/AAF plus a flattened reference and list plugin versions and alternatives | Do not drop only the project file into a shared folder | Have the next editor open it on a new machine and play one minute with no offline media |

## Failure and repair

<ul><li>Use relative paths, keep original names and run an offline check before handover — Offline list is empty and spot playback works.</li><li>Check with ffprobe and a loudness meter, then re-export to spec — Every QC row has command output or screenshot evidence.</li><li>Separate 01_RAW through 09_ARCHIVE and record paths and versions — Restore on another machine from the handover sheet and open the project.</li><li>Label backup angles separately and rebuild a consistently named sequence — Any clip traces back to camera, card and timecode.</li></ul>

| Symptom | Root cause | Repair action |
|---|---|---|
| The proxy folder moved without relinking or filenames were changed | The editor opens the project to a wall of offline media | Offline list is empty and spot playback works |
| Only a player preview was checked, not actual codec, loudness and frame rate | The platform rejects the export | Every QC row has command output or screenshot evidence |
| Working and archive folders were mixed and the handover sheet omitted paths | Original footage cannot be found after archive | Restore on another machine from the handover sheet and open the project |
| Unsynced footage entered the master sequence and scene/camera names vary | Multicam cut has chaotic rhythm | Any clip traces back to camera, card and timecode |

<figure data-media-id="main-path-post-assistant-deep-check">
  <img src="/images/diagrams/en/main-path-post-assistant-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Lip sync is still half a frame off after sync", with "Nudge line by line and log offsets rather than moving the whole clip" as the first action and "Spot-check three talking shots and keep every offset within one frame" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "The proxy folder moved without relinking or filenames were changed The editor opens the project to a wall of offline media Offline list is empty and spot playback works". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Folder tree and README state frame rate, resolution and colour space" and note the date, conditions and observed result while running "**Project structure and naming**: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01". If any of the three items does not match, return to step one and write down why.

## Acceptance

<ul>
<li>Folder tree and README state frame rate, resolution and colour space</li>
<li>Originals are read-only and two backups verified</li>
<li>Proxies keep source frame rate and timecode and relink correctly</li>
<li>Multicam offsets stay within one frame</li>
<li>Every usable clip has a summary and timecode range</li>
<li>Export is checked by both ffprobe and full playback</li>
<li>Archive handover sheet lets another machine restore the project</li>
</ul>

## Reusable output

<a href="../../assets/templates/path-post-assistant-record.en.md" download>Download the Post-Production Assistant Path working record template (Markdown)</a>

The template includes conditions, step records, failure causes and acceptance; record observable facts only.

<!-- SOURCES_START -->
## Sources and method notes

- [S106] [Frame.io blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Used for frame.io blog: post collaboration, proxy and delivery workflows. This does not replace on-site testing; current official specifications and terms prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S111] [DaVinci Resolve training](https://www.blackmagicdesign.com/products/davinciresolve/training). Official entry registered on 2026-12-16. Used for daVinci Resolve training: editing, grading, audio and delivery workflow. This does not replace on-site testing; current official specifications and terms prevail. · [Archived snapshot](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

Method note: Frame.io blog and DaVinci Resolve training resources inform proxy, collaboration, delivery and archive workflow; software behaviour follows the installed version documentation. Figures, steps and filenames are TVCN teaching scenarios, not claims of external field tests or client results.
<!-- SOURCES_END -->


---
id: main.path.path-post-assistant
site: main
type: path
lang: en
route_role: core
translation_key: main.path.path-post-assistant
translation_status: ai_edited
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
content_type: practical-guide
formats: []
stages: ["initiation"]
---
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

<p><strong>The first rule of post assisting is reversibility: originals stay read-only, working files live separately and every export carries a version. Lock naming and frame rate before proxies and sync, then verify delivery specs with a tool rather than a player that looks fine.</strong></p>
<p>A post assistant is valuable not for extra clicks but for making footage findable, synced and reversible before it reaches the timeline. This path helps someone in their first two years run a fixed workflow for organisation, proxies, sync, rough-cut support, delivery QC and archive so editors rework less.</p>

## How this path runs

<ol>
<li><strong>Step 1: Project structure and naming</strong>: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01_RAW set to read-only. Separate working files, proxies, audio, graphics, exports and archive. Write frame rate, resolution and colour space into a README so timecode and exports stay consistent. <em>Output: Folder tree, README spec page and read-only originals.</em></li>
<li><strong>Step 2: Verify, backup and proxy</strong>: Record file count and total size during copy, verify source against destination with a checksum tool, and only format cards after two backups exist. Generate proxies at half or quarter resolution with original frame rate and timecode intact, matching source filenames in a separate folder so the editor does not relink wrongly. <em>Output: Two-backup verification log, proxy files and source-to-proxy map.</em></li>
<li><strong>Step 3: Sync and multicam</strong>: Find a clap, flash or audio waveform peak as the sync point and check each camera stays within one frame. If no clear marker exists, use timecode or recorder waveform. Create a multicam sequence named scene_shot_camera and mark unsynced backup angles separately instead of mixing them into the master sequence. <em>Output: Synced sequence, per-scene offset and backup-angle labels.</em></li>
<li><strong>Step 4: Rough-cut support and logging</strong>: Tag clips as usable, backup or reject, and write a one-line summary plus timecode range for usable takes. Split interviews into subclips by question and group B-roll by action and location. When the editor opens the timeline, any clip should reveal its camera, card and source timecode. <em>Output: Tagged and summarised library, interview subclips and action-based B-roll groups.</em></li>
<li><strong>Step 5: Basic colour and audio prep</strong>: Do technical matching first: align white balance, exposure and colour space across cameras in a scene before a colourist adds style. For audio, check tracks and sample rate at 48 kHz and 24 bit, marking clipping, noise floor and missing channels. Do not hide missing sound with heavy noise reduction; flag it so the editor can decide on pickup or replacement. <em>Output: Matched timeline, audio issue list and 48 kHz/24 bit project.</em></li>
<li><strong>Step 6: Delivery QC</strong>: Before export, check resolution, frame rate, colour space, loudness, subtitles, filename and duration against the spec sheet. After export, read actual stream values with ffprobe, then watch the whole file for black frames, freezes, drift and subtitle misplacement. Note the viewing environment for alpha or HDR projects and never treat a review copy as a master. <em>Output: Tick-off QC sheet, ffprobe output and full-playback issue list.</em></li>
<li><strong>Step 7: Archive and handover</strong>: At wrap, archive project files, originals, proxies, audio, graphics, export versions, licences and QC records in separate folders. Produce a handover sheet listing project paths, software versions, plugin dependencies, open issues and three places the next person should inspect. Keep two archives and test readability every three months. <em>Output: Archive folder, handover sheet and inspection log.</em></li>
</ol>

## Three exercises

<ol>
<li><strong>Exercise 1: Build a folder tree</strong>: Create the full structure with twenty dummy clips, rename them and write a README with originals set to read-only. <em>Output: A handover-ready tree and README.</em></li>
<li><strong>Exercise 2: Sync two cameras</strong>: Sync two clips by clap or waveform, record the frame offset and check the exported sequence. <em>Output: Synced sequence and offset table.</em></li>
<li><strong>Exercise 3: Run ffprobe QC</strong>: Export a fifteen-second test file and verify resolution, frame rate, duration and audio sample rate with ffprobe. <em>Output: QC sheet and command output.</em></li>
</ol>

## Deliverables

<ul>
<li>Project folder tree and README spec page</li>
<li>Two-backup verification log</li>
<li>Source-to-proxy map</li>
<li>Synced multicam sequence</li>
<li>Tagged and summarised media library</li>
<li>Audio issue list and 48 kHz project</li>
<li>QC sheet, ffprobe output and archive handover sheet</li>
</ul>

## Next step

<p>After this path, continue to path-post for advanced grading and mixing or read the proxy and crash-recovery guide to apply reversibility on a real job.</p>

## Scope and limits

<ul><li>Discovering a different frame rate after the edit starts</li><li>Editing only on the system drive with no rollback</li><li>The next person lacks a critical plugin after handover</li><li>Footage lives in a personal cloud folder that may disappear</li></ul>

## How to do it

<ol><li>**Project structure and naming**: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01_RAW set to read-only. Separate working files, proxies, audio, graphics, exports and archive. Write frame rate, resolution and colour space into a README so timecode and exports stay consistent. Output: Folder tree, README spec page and read-only originals.</li><li>**Verify, backup and proxy**: Record file count and total size during copy, verify source against destination with a checksum tool, and only format cards after two backups exist. Generate proxies at half or quarter resolution with original frame rate and timecode intact, matching source filenames in a separate folder so the editor does not relink wrongly. Output: Two-backup verification log, proxy files and source-to-proxy map.</li><li>**Sync and multicam**: Find a clap, flash or audio waveform peak as the sync point and check each camera stays within one frame. If no clear marker exists, use timecode or recorder waveform. Create a multicam sequence named scene_shot_camera and mark unsynced backup angles separately instead of mixing them into the master sequence. Output: Synced sequence, per-scene offset and backup-angle labels.</li><li>**Rough-cut support and logging**: Tag clips as usable, backup or reject, and write a one-line summary plus timecode range for usable takes. Split interviews into subclips by question and group B-roll by action and location. When the editor opens the timeline, any clip should reveal its camera, card and source timecode. Output: Tagged and summarised library, interview subclips and action-based B-roll groups.</li><li>**Basic colour and audio prep**: Do technical matching first: align white balance, exposure and colour space across cameras in a scene before a colourist adds style. For audio, check tracks and sample rate at 48 kHz and 24 bit, marking clipping, noise floor and missing channels. Do not hide missing sound with heavy noise reduction; flag it so the editor can decide on pickup or replacement. Output: Matched timeline, audio issue list and 48 kHz/24 bit project.</li><li>**Delivery QC**: Before export, check resolution, frame rate, colour space, loudness, subtitles, filename and duration against the spec sheet. After export, read actual stream values with ffprobe, then watch the whole file for black frames, freezes, drift and subtitle misplacement. Note the viewing environment for alpha or HDR projects and never treat a review copy as a master. Output: Tick-off QC sheet, ffprobe output and full-playback issue list.</li><li>**Archive and handover**: At wrap, archive project files, originals, proxies, audio, graphics, export versions, licences and QC records in separate folders. Produce a handover sheet listing project paths, software versions, plugin dependencies, open issues and three places the next person should inspect. Keep two archives and test readability every three months. Output: Archive folder, handover sheet and inspection log.</li></ol>

## Failure and repair

<ul><li>Use relative paths, keep original names and run an offline check before handover — Offline list is empty and spot playback works.</li><li>Check with ffprobe and a loudness meter, then re-export to spec — Every QC row has command output or screenshot evidence.</li><li>Separate 01_RAW through 09_ARCHIVE and record paths and versions — Restore on another machine from the handover sheet and open the project.</li><li>Label backup angles separately and rebuild a consistently named sequence — Any clip traces back to camera, card and timecode.</li></ul>

| Symptom | Root cause | Repair action |
|---|---|---|
| The proxy folder moved without relinking or filenames were changed | The editor opens the project to a wall of offline media | Offline list is empty and spot playback works |
| Only a player preview was checked, not actual codec, loudness and frame rate | The platform rejects the export | Every QC row has command output or screenshot evidence |
| Working and archive folders were mixed and the handover sheet omitted paths | Original footage cannot be found after archive | Restore on another machine from the handover sheet and open the project |
| Unsynced footage entered the master sequence and scene/camera names vary | Multicam cut has chaotic rhythm | Any clip traces back to camera, card and timecode |

## Worked example

<p>Sample dry run for "Post-Production Assistant Path" (illustrative only): (1) **Project structure and naming**: Before opening the edit software, build folders by project_date_camera_card_reel and place originals in 01_RAW set to read-only. Separate working files, proxies, audio, graphics, exports and archive. Write frame rate, resolution and colour space into a README so timecode and exports stay consistent. (2) **Verify, backup and proxy**: Record file count and total size during copy, verify source against destination with a checksum tool, and only format cards after two backups exist. Generate proxies at half or quarter resolution with original frame rate and timecode intact, matching source filenames in a separate folder so the editor does not relink wrongly. (3) **Sync and multicam**: Find a clap, flash or audio waveform peak as the sync point and check each camera stays within one frame. If no clear marker exists, use timecode or recorder waveform. Create a multicam sequence named scene_shot_camera and mark unsynced backup angles separately instead of mixing them into the master sequence. Check Folder tree and README state frame rate, resolution and colour space. If the check fails for "Post-Production Assistant Path", redo the related step rather than hiding the gap.</p>

## Acceptance

<ul><li>Folder tree and README state frame rate, resolution and colour space</li><li>Originals are read-only and two backups verified</li><li>Proxies keep source frame rate and timecode and relink correctly</li><li>Multicam offsets stay within one frame</li><li>Every usable clip has a summary and timecode range</li><li>Export is checked by both ffprobe and full playback</li><li>Archive handover sheet lets another machine restore the project</li></ul>

## Reusable output

<a href="../../assets/templates/path-post-assistant-record.en.md" download>Download the Post-Production Assistant Path working record template (Markdown)</a>

<figure data-media-id="main-path-post-assistant-deep-check">
  <img src="/images/diagrams/en/main-path-post-assistant-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S106] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company). Reference checked 2026-12-16. Used for frame.io blog: post collaboration, proxy and delivery workflows. This does not replace on-site testing; current official specifications and terms prevail.
- [S111] [DaVinci Resolve training](https://www.blackmagicdesign.com/products/davinciresolve/training). Reference checked 2026-12-16. Used for daVinci Resolve training: editing, grading, audio and delivery workflow. This does not replace on-site testing; current official specifications and terms prevail. · [Archived snapshot](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

<!-- SOURCES_END -->

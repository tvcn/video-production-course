---
id: tools.tutorial.backup-3-2-1.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.backup-3-2-1
translation_status: reviewed
title: '3-2-1 Backup: Finish It Today'
summary: 'Do 3-2-1 today: three copies, two media, one offsite; tomorrow the card
  may be gone.'
slug: backup-3-2-1
aliases:
- backup-3-2-1
canonical_site: tools
canonical_path: /en/article/backup-3-2-1/
status: published
diagram: /images/diagrams/en/backup-3-2-1.svg
diagram_alt: 'Structure diagram for 3-2-1 Backup: Finish It Today.'
diagram_caption: Watch "Copy the card to SSD the same day." and "Copy to a second
  drive."; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.calculator.bitrate-calculator, tools.tutorial.boom-swing, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S70
- S29
- S57
source_kind: sourced
---
<p>3-2-1 is not "upload to cloud and done." On a shoot day make at least three copies: card/camera, on-set drive, and another offline drive or cloud. One copy sits in a different building.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="backup-3-2-1-core">
  <img src="/images/diagrams/en/backup-3-2-1.svg" alt="Structure diagram for 3-2-1 Backup: Finish It Today.">
  <figcaption>Watch "Copy the card to SSD the same day." and "Copy to a second drive."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Every copy must read: randomly play one file and check name and duration

Conclusion:Do 3-2-1 today: three copies, two media, one offsite; tomorrow the card may be gone.

<p><strong>Three copies, two media, one off-site, same day</strong></p>
<p>Every copy must read: randomly play one file and check name and duration. "Copy completed" is not a backup.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Copy the card to an SSD, then to another drive, then to NAS or cloud | RAID is not backup, and a sync folder is not backup. A deletion syncs; ransomware encrypts the whole set. Keep at least one offline, read-only or versioned copy |
| Field conditions | Field practice: Copy the card to SSD the same day | Do not plan to back up tomorrow; if the card is lost, three copies never happen. 20-second audio demo: one check point and the most common failure. Transcript and steps are in the article |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>RAID is not backup, and a sync folder is not backup. A deletion syncs; ransomware encrypts the whole set. Keep at least one offline, read-only or versioned copy.</p>

## Do this

<p>Copy the card to an SSD, then to another drive, then to NAS or cloud. Format the card only after three copies exist.</p>

<p>3-2-1 backup finishes the same day: three copies, two media types, one offsite; wait until tomorrow and the media may be gone.</p><ol><li>Copy the card to SSD the same day.</li><li>Copy to a second drive.</li><li>Upload to NAS or cloud, and format the card only after three copies.</li></ol>

## Worked example

Conditions: do 3-2-1 today: 3 copies, 2 media types and 1 offsite copy. Every copy must read back: take 1 random file from each of 3 copies, replay it and check 2 items, filename and duration. "Copy complete" is 0 backup.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Copy the card to 1 SSD the same day and check 1 file count | 3 copies finish the same day with matching counts |
| 2 | Copy to a second drive and confirm 2 media types are readable | 2 types hold 1 copy each, with 1 drive offsite or in cloud |
| 3 | Upload to NAS or cloud in 1 session; format the card only after 3 copies | The card is formatted only after 3 copies pass 2 checks |
| 4 | Pick 1 random file from each of 3 copies and replay it; check 2 items | 3 copies each produce 1 readback with 2 items verified |
| 5 | Confirm 3 copies all read before formatting 1 card | 0 cards are formatted before verification |
| 6 | Ask 1 colleague to redo 3-2-1 in 10 minutes | They finish with 0 questions and 3 copies verified |

Failure contrast: if 1 replayed file fails in step 4, do not count "copy complete" as a backup; recopy that 1 file, replay 1 file from each of 3 copies again, and delay formatting 1 card until 3 copies all read.

Final decision: a backup exists only when 3 copies, 2 media types and 1 offsite copy each read 1 file; RAID and sync folders count as 0 copies.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 2, 1, 3, 2, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| RAID is not backup, and a sync folder is not backup | Copy the card to SSD the same day. | Copy to a second drive. | Three copies complete the same day with matching file counts. |
| Do not plan to back up tomorrow; if the card is lost, three copies never happen | Upload to NAS or cloud, and format the card only after three copies | Check 1 is only staged ("Three copies complete the same day with matching file counts | Two media types are used, one offsite or cloud. |
| Do 3-2-1 today: three copies | Every copy must read: randomly play one file and check name and duration | Do not plan to back up tomorrow; if the card is lost, three copies never happen | The card is formatted only after all three are confirmed. |

## Failure and fix

<p>Do not plan to back up tomorrow; if the card is lost, three copies never happen.</p><figure class="article-audio"><audio controls preload="none" src="../../../assets/audio/en/tool-backup-3-2-1.en.mp3"></audio><figcaption>20-second audio demo: one check point and the most common failure. Transcript and steps are in the article.</figcaption></figure>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Three copies complete the same day with matching file counts"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Two media types are used, one offsite or cloud"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not plan to back up tomorrow; if the card is lost, three copies never happen.</li></ul>

## Reusable output

<a href="../../assets/templates/backup-3-2-1-record.en.md" download>Download the 3-2-1 Backup: Finish It Today work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three copies complete the same day with matching file counts.</li><li><strong>2.</strong> Two media types are used, one offsite or cloud.</li><li><strong>3.</strong> The card is formatted only after all three are confirmed.</li></ul>

<ul><li>Three copies complete the same day with matching file counts.</li><li>Two media types are used, one offsite or cloud.</li><li>The card is formatted only after all three are confirmed.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Copy the card to SSD the same day.". Record two numbers: what you need and what the gear actually gives.</p>

<!-- DEEP_DIVE_START -->
## Deep dive
<p><strong>About 5 minutes.</strong> Backup is not dragging files to another drive. It is making sure tomorrow can still open and export them.</p>
### The same-day backup routine
<p>Offload, verify, rename, make two media copies, and keep one away from the machine. Name files date_project_camera_card; never "final." Open three random files after the copy instead of trusting the progress bar.</p><p>Skip it today and tomorrow starts from zero. Confirm both copies before formatting the card.</p>
### Run a restore drill
<p>Once a month, pick a random project and open it from backup: find the original media and export one minute. Record how long it took and what was missing. An untested backup is only reassurance.</p><p>Put the restore steps on one page at the root of the project drive. In six months you will forget the password, the software version, and where the adapter went.</p>
### Cards, drives, and the cloud
<p>A card is transport, not storage; the working drive is the copy being edited; backup drives and an offsite copy are insurance. Each has a job and none replaces another.</p><p>Cloud is for small files and final delivery, not hundreds of gigabytes of raw footage a day. Upload time is also a cost.</p>
### Naming and folders
<p>A project root holds four things: media, projects, exports, documents. Media by date_camera, projects by version, exports by platform. Do not leave everything on the desktop.</p><p>Ban "final," "final2," and "really final." Use date and version so three months later you still know what shipped.</p>
### Ten steps for every offload
<ul><li>Confirm the card plays back before copying</li><li>Copy to the first working drive</li><li>Verify file count and decode with a checksum tool</li><li>Rename date_project_camera_card</li><li>Copy to a second backup drive</li><li>Move one copy off this machine</li><li>Open three random files and play them</li><li>Confirm both copies before formatting the card</li><li>Put restore steps at the project root</li><li>Run one restore drill per month</li></ul><p>Backup is not dragging files across; it is making sure tomorrow can still open, export, and deliver. Before formatting the card, open both copies once; open, play, and export is what makes a backup real.</p>
<!-- DEEP_DIVE_END -->


> Intent split: this page covers the practical details of "3-2-1 Backup: Finish It Today"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-dolly-2008-07-20-1605z" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-dolly-2008-07-20-1605z-400.webp 640w, /assets/media/derived/photo-tools-dolly-2008-07-20-1605z-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-dolly-2008-07-20-1605z-800.webp" alt="Licensed stock context photo related to 3-2-1 Backup: Finish It Today (not a test of this page)" width="1280" height="1024" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3-2-1 Backup: Finish It Today. <span class="media-credit">Photo: NASA image created by Jesse Allen, using data obtained from the Goddard Land Processes data archives (LAADS). Caption by Jesse Allen. · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-photographic-lenses-and-tubes-2025" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-400.webp 640w, /assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-800.webp" alt="Licensed stock context photo related to 3-2-1 Backup: Finish It Today (not a test of this page)" width="1280" height="824" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3-2-1 Backup: Finish It Today. <span class="media-credit">Photo: Carlos Valenzuela Montuy · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Backup Three-Piece Kit](https://tvcn.org/en/article/tool-card-storage-kit/) upstream, [Backup Recovery: Rehearse One Restore](https://post.tvcn.org/en/article/backup-recovery/) downstream and [3-2-1 backup: from card to off-site](https://tools.tvcn.org/en/article/deep-backup-321/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Three copies, two media, one off-site, same day" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->


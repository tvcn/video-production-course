---
id: tools.deep.deep-backup-321
site: tools
type: article
lang: en
route_role: core
translation_key: tools.deep.deep-backup-321
translation_status: source
title: '3-2-1 backup: from card to off-site'
summary: Backup is not one copy; three copies, two media types and one off-site copy bring footage home.
slug: deep-backup-321
aliases:
- deep-backup-321
canonical_site: tools
canonical_path: /en/article/deep-backup-321/
status: published
diagram: /images/diagrams/en/deep-backup-321.svg
diagram_alt: 'Decision map for 3-2-1 backup: from card to off-site: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 3-2-1 Backup: Finish It Today on the left: set the input with Three copies complete the same day with matching file counts, act with Two media types are used, one offsite or cloud, and accept with The card is formatted only after all three are confirmed. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.deep.deep-camera-lens-kit, tools.deep.deep-live-stream-chain, shoot.camera.axis-line]
sources:
- S70
- S29
- S57
source_kind: sourced
---

<p>After a shoot day, copy cards to 2 drives, upload a third copy off-site, and verify the checksum of 3 sample files before formatting any card.</p>
<p>Backup is not one copy; three copies, two media types and one off-site copy bring footage home. This page joins 3-2-1 Backup: Finish It Today, NAS: Shared Storage, Shared Rules and LTO Archive: Cold, Cheap, Slow into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-backup-321-core">
  <img src="/images/diagrams/en/deep-backup-321.svg" width="1280" height="720" alt="Decision map for 3-2-1 backup: from card to off-site: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 3-2-1 Backup: Finish It Today on the left: set the input with Three copies complete the same day with matching file counts, act with Two media types are used, one offsite or cloud, and accept with The card is formatted only after all three are confirmed. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="storage-core">
  <img src="/images/diagrams/en/storage.svg" width="1280" height="720" alt="Comparison diagram of 3-2-1 backup: from card to off-site and Media Management: Back Up Today, Name for Finding.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/storage/">Media Management: Back Up Today, Name for Finding</a>: check whether A card is copied to a work drive, then verify Backup is not one copy here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer


Task: turn one day's card into three copies you can find and count before wrap, and leave a record another person can follow. Conclusion: set the input with three copies completed the same day and matching file counts, run one minimal action with two media types and one copy offsite or in the cloud, and judge hand-off with the card formatted only after all three are confirmed. If a check fails, repair that one point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 3-2-1 Backup: Finish It Today | Single page, material list and on-site record | Do not plan to back up tomorrow; if the card is lost, three copie… |
| Intermediate result of NAS: Shared Storage, Shared Rules | Single page, sample or project file | Do not give everyone read-write; two simultaneous edits erase a v… |
| Hand-off gate of LTO Archive: Cold, Cheap, Slow | Single page and a third review | Do not use LTO as an editing disk; a 1 TB restore takes hours and… |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it


1. Count the files on the card as N and play back one sample; do not format the card until N is written down.
2. Make three copies the same day: one working disk, one second disk, one offsite or cloud copy; count files on each.
3. Continue only when all three counts equal N; if one is short, find the missing file and count all three again.
4. Check that the three copies span at least two media types and one is offsite or in the cloud; three copies on one NAS do not count.
5. Give write access to one maintainer and make the rest read-only; keep today's edit media on NAS or SSD.
6. Use the 1 TB LTO only for long-term archive; format the card only after three confirmations and let the next person find all three copies.

## Worked example


Conditions: a TVCN exercise, not a client case or a measurement. The object is one 1 TB card; the file count is N, taken from an actual count on site rather than assumed.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Count card files as N and play back 1 sample | N is recorded and the sample decodes normally |
| 2 | Copy to a working disk, a second disk and offsite or cloud the same day; count each | 3 separate file counts are recorded |
| 3 | Compare each of the 3 counts with N | All 3 equal N; a short copy is repaired before moving on |
| 4 | Check media types and storage locations | At least 2 media types, 1 offsite or in the cloud |
| 5 | Remove unnecessary write access; keep today's media on NAS or SSD | No 2 people overwrite the same file; the 1 TB LTO is not used for today's edit |
| 6 | Format the card after 3 confirmations; ask the next person to find all 3 | They independently find 3 copies and count N files in each |

Failure contrast: if the cloud copy is one file short of N at step 3, return to 3 copies completed the same day with matching file counts. Restore only that missing file, then count all 3 again. Do not format the card while one copy is short, and do not count the LTO archive as the third copy: restoring 1 TB from LTO takes hours and cannot stand in for a copy usable today.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 2, 3, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| You plan to back up tomorrow but the card could be lost first | Complete three copies the same day and check the file counts match | Return to the 3-2-1 Backup: Finish It Today page | Three copies have matching counts and the card is not formatted before they are confirmed |
| Everyone has read-write and two people edit the same file | Assign permissions by role; give write access only to those who need it | Isolate the permission conflict in a 10-minute test | No file is overwritten by two people at once and versions are traceable |
| LTO is being used as an editing disk and a 1 TB restore takes hours | Keep LTO for long-term cold storage; edit from NAS or SSD | Keep today's media on the local array | Media needed today needs no restore from LTO |
| The next person cannot find one of the backups from the record | Complete the three locations, media and log | Agree a same-condition check and walk through it | They independently find all three copies from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The card was lost and not one of the three copies existed | The backup was pushed to "tomorrow" instead of done the same day | Make all three copies before wrap and format the card only after confirming them |
| Two people's edits overwrote each other and the version was lost | Everyone had read-write and permissions were not assigned by role | Remove unnecessary write access and leave one person maintaining the master |
| You tried to pull media from LTO and cannot edit for half a day | A cold-storage medium was treated as an online editing disk | Keep today's media on NAS/SSD; use LTO only for long-term archive |
| The next person cannot find a backup from the record | Locations, media and logs were not kept | Archive the failed record and add a log of all three locations so they can check independently |

## Acceptance checklist

- [ ] Three copies complete the same day with matching file counts
- [ ] Two media types are used, one offsite or cloud
- [ ] The card is formatted only after all three are confirmed
- [ ] Confirm the card plays back before copying
- [ ] Copy to the first working drive
- [ ] Verify file count and decode with a checksum tool
- [ ] Each gate and drill result is ticked in the record; the location, media and file count of all three copies and the failure record are archived with the reason traceable.

## Reusable output


<a href="../../../assets/templates/deep-backup-321-record.en.md" download>Download the 3-2-1 backup: from card to off-site record template (Markdown)</a> The template carries this page's own fields: the card file count N, the file count and location of each of the three copies, media types, the offsite or cloud flag, write-access assignment and the moment the card was formatted. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-tools-vision-mixer-22114818135" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-vision-mixer-22114818135-400.webp 640w, /assets/media/derived/photo-tools-vision-mixer-22114818135-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-vision-mixer-22114818135-800.webp" alt="Licensed stock context photo related to 3-2-1 backup: from card to off-site (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3-2-1 backup: from card to off-site. <span class="media-credit">Photo: Alex Liivet from Chester, United Kingdom · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-eta-mixer-1986" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-eta-mixer-1986-400.webp 640w, /assets/media/derived/photo-tools-eta-mixer-1986-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-eta-mixer-1986-800.webp" alt="Licensed stock context photo related to 3-2-1 backup: from card to off-site (not a test of this page)" width="1280" height="961" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3-2-1 backup: from card to off-site. <span class="media-credit">Photo: Liilia Moroz · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Backup Three-Piece Kit](https://tvcn.org/en/article/tool-card-storage-kit/) upstream, [Backup Recovery: Rehearse One Restore](https://post.tvcn.org/en/article/backup-recovery/) downstream and [3-2-1 Backup: Finish It Today](https://tools.tvcn.org/en/article/backup-3-2-1/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Method" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->

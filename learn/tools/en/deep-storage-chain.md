---
id: tools.deep.deep-storage-chain
site: tools
type: article
lang: en
route_role: core
translation_key: tools.deep.deep-storage-chain
translation_status: source
title: 'Storage chain: card, SSD, NAS and LTO'
summary: Storage is not one drive; it is a chain from card to work disk, backup and offline media.
slug: deep-storage-chain
aliases:
- deep-storage-chain
canonical_site: tools
canonical_path: /en/article/deep-storage-chain/
status: published
diagram: /images/diagrams/en/deep-storage-chain.svg
diagram_alt: 'Decision map for Storage chain: card, SSD, NAS and LTO: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from storage on the left: set the input with RAID 0 holds working media only and originals are backed up elsewhere, act with A RAID 1 or NAS backup job runs, and accept with A full-drive test logs the write-speed drop. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.delivery.delivery-specs, tools.calculator.dof-calculator, shoot.deep.deep-camera-move]
sources:
- S70
- S29
- S57
source_kind: sourced
---
<p>Storage is not one drive; it is a chain from card to work disk, backup and offline media. This page joins storage, SSD RAID: Edit Array, Not Archive and 3-2-1 Backup: Finish It Today into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-storage-chain-core">
  <img src="/images/diagrams/en/deep-storage-chain.svg" width="1280" height="720" alt="Decision map for Storage chain: card, SSD, NAS and LTO: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from storage on the left: set the input with RAID 0 holds working media only and originals are backed up elsewhere, act with A RAID 1 or NAS backup job runs, and accept with A full-drive test logs the write-speed drop. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="storage-core">
  <img src="/images/diagrams/en/storage.svg" width="1280" height="720" alt="Comparison diagram of Storage chain: card, SSD, NAS and LTO and Media Management: Back Up Today, Name for Finding.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/storage/">Media Management: Back Up Today, Name for Finding</a>: check whether A card is copied to a work drive, then verify Storage is not one drive here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer


Task: join card, working array, offsite copy and archive into a storage chain where media can always be found, and leave a record another person can follow. Conclusion: set the input with three copies completed the same day and matching file counts, run one minimal action with two media types and one copy offsite or in the cloud, and judge hand-off with the card formatted only after all three are confirmed. If a check fails, repair that one point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for storage | Single page, material list and on-site record | Do not make RAID 0 the only storage; one drive failure takes all … |
| Intermediate result of SSD RAID: Edit Array, Not Archive | Single page, sample or project file | Do not plan to back up tomorrow; if the card is lost, three copie… |
| Hand-off gate of 3-2-1 Backup: Finish It Today | Single page and a third review | Only the result is kept, not the condition |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it


1. Count the card files as N and play back one sample; RAID 0 is a working disk only, never the sole store.
2. Make three copies the same day: the SSD RAID array, a second disk, and an offsite or cloud copy; count each.
3. Continue only when all three counts equal N; if one is short, restore the missing file and count again.
4. Confirm at least two media types with one offsite or in the cloud; log capacity, media, speed and location for each copy.
5. Have the next person pick any copy, find it and open one file; keep the 1 TB LTO for long-term archive.
6. Format the card only after three confirmations and archive the location log with any failed attempt.

## Worked example


Conditions: a TVCN exercise, not a client case or a measurement. The object is one 1 TB card, one SSD RAID working array and 1 offsite copy; the file count N comes from an actual count on site.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Count card files as N and play back 1 sample; confirm RAID 0 is working media only | N is recorded, the sample decodes, and RAID is not the only store |
| 2 | Copy to SSD RAID, a second disk and offsite or cloud the same day; count each | 3 separate file counts are recorded |
| 3 | Compare all 3 counts with N | All 3 equal N; a short copy is repaired before continuing |
| 4 | Confirm media types and log capacity, media, speed and location for each | At least 2 media types with 1 offsite; another person can find each copy |
| 5 | Have someone open 1 file from any copy; reserve LTO for archive | The file opens; any 1 TB LTO restore time is logged outside today's edit time |
| 6 | Format the card after 3 confirmations; archive location and failure logs | They find all 3 copies and count N files in each |

Failure contrast: if the working array copy is short of N at step 2, return to 3 copies completed the same day with matching file counts. Restore only the missing file and count all 3 again. Do not treat two disks inside a RAID as two backups: a RAID 0 failure loses all media on that array.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 1, 0, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| RAID 0 is the only storage and one drive failure takes everything | Use RAID as a working disk and keep separate independent backups | Return to the storage page | Three copies complete the same day with matching file counts |
| You plan to back up tomorrow but the card could be lost first | Make three copies before wrap and format the card only after confirming | Isolate backup alone in a 10-minute test | Three copies have matching counts and the card is not formatted first |
| Only "storage is enough" is recorded, not capacity and media | Log capacity, media, speed and location | Check one actual file as a closer observation point | The next person can find and read the media from the record |
| The next person cannot find the media | Complete the three locations, media and log | Agree a same-condition check and walk through it | They independently find all three copies from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| One drive failed and all media on RAID 0 was lost | Redundancy-free RAID 0 was treated as the only storage | Use RAID as a working disk and keep three independent backups |
| The card was lost and not one of the three copies existed | Backup was pushed to "tomorrow" instead of done the same day | Make three copies before wrap and format the card only after confirming |
| Only "enough" was recorded and the next person cannot find the media | Capacity, media and location were not logged | Add a capacity/media/location log and verify by reading one actual file |
| The next person cannot find the media from the record | Failed versions and location logs were not kept | Archive the failed record and add a location log so they can check independently |

## Acceptance checklist

- [ ] RAID 0 holds working media only and originals are backed up elsewhere
- [ ] A RAID 1 or NAS backup job runs
- [ ] A full-drive test logs the write-speed drop
- [ ] Three copies complete the same day with matching file counts
- [ ] Two media types are used, one offsite or cloud
- [ ] The card is formatted only after all three are confirmed
- [ ] Each gate and drill result is ticked in the record; the location, capacity, media and speed of all three copies and the failure record are archived with the reason traceable.

## Reusable output


<a href="../../../assets/templates/deep-storage-chain-record.en.md" download>Download the Storage chain: card, SSD, NAS and LTO record template (Markdown)</a> The template carries this page's own fields: the card file count N, each copy's file count, confirmation that RAID 0 is working media only, media types and offsite flag, capacity and speed per copy, 1 TB LTO restore time and the moment the card was formatted. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-tools-sports-broadcasting-camp-aug-2018-482a7120-442753536" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7120-442753536-400.webp 640w, /assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7120-442753536-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7120-442753536-800.webp" alt="Licensed stock context photo related to Storage chain: card, SSD, NAS and LTO (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Storage chain: card, SSD, NAS and LTO. <span class="media-credit">Photo: Moody College of Communication from Austin, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-portes-affiches-lumineux-leds-lille-04-moirage" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-portes-affiches-lumineux-leds-lille-04-moirage-400.webp 640w, /assets/media/derived/photo-tools-portes-affiches-lumineux-leds-lille-04-moirage-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-portes-affiches-lumineux-leds-lille-04-moirage-800.webp" alt="Licensed stock context photo related to Storage chain: card, SSD, NAS and LTO (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Storage chain: card, SSD, NAS and LTO. <span class="media-credit">Photo: Lamiot · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Backup Three-Piece Kit](https://tvcn.org/en/article/tool-card-storage-kit/) upstream, [Motion Graphics Systems: From One Line to a Grammar](https://animation.tvcn.org/en/article/deep-motion-graphics/) downstream and [Location sound chain: mic to backup](https://tools.tvcn.org/en/article/deep-location-sound-chain/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Method" section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->

---
id: tools.delivery.delivery-specs.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.delivery.delivery-specs
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Delivery Specifications: Turn Requirements into Acceptable Files"
summary: "Confirm specifications for each destination, lock one master, then derive the required versions. Inspect the actual files, play them through and collect a receipt; pause delivery when a required field is missing."
slug: delivery-specs
aliases: [delivery, export settings, deliverables, specs]
canonical_site: tools
canonical_path: /en/article/delivery-specs/
status: published
difficulty: beginner
stage: deliver
format: workflow
tools: [edit, output]
authors: ["TVCN Tools Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/delivery-specs.svg
diagram_alt: "Destination requirements feed a specification sheet, which controls the master and derived versions; actual files pass playback and receipt checks, and export stops when a required field is missing."
diagram_caption: "Check the source for each destination, then whether the master and derivatives share one specification sheet, and finally the actual files and recipient receipt; return to confirmation when any required field is missing."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [tools.calculator.dof-calculator, tools.tutorial.dual-system-sync, shoot.camera.composition]
depth: deep
deep_minutes: 7
sources:
- S29
- S28
test_context: "This is a delivery workflow with a teaching calculation. No real client files, platform upload results or device tests were performed; the example bitrate, capacity and filenames are illustrative."
known_failures: "Platform requirements change. Encoders, source material, colour pipelines, playback devices and recipient environments can all change the result; a specification sheet cannot replace file inspection."
content_type: practical-guide
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="delivery-specs-core">
  <img src="/images/diagrams/en/delivery-specs.svg" width="1280" height="720" alt="Destination requirements feed a specification sheet, which controls the master and derived versions; actual files pass playback and receipt checks, and export stops when a required field is missing.">
  <figcaption>Check the source for each destination, then whether the master and derivatives share one specification sheet, and finally the actual files and recipient receipt; return to confirmation when any required field is missing. Original TVCN explanatory diagram, not a location photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-master-delivery-core">
  <img src="/images/diagrams/en/deep-master-delivery.svg" width="1280" height="720" alt="Comparison diagram of delivery specs and a master-QC-platform chain.">
  <figcaption>Compare the master-QC-platform chain in <a href="https://post.tvcn.org/en/article/deep-master-delivery/">Master Delivery</a>: check whether destination, specs, derivative files and receipts line up, then verify here that a missing spec stops the send; a transferable file is not an accepted delivery.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Task and answer

The task is not to export a timeline; it is to give a named recipient the agreed version on the intended device. Confirm specifications separately for platforms, clients, events and archives, then lock one master that will not change. Platform versions, vertical versions and subtitle files derive from that master. Pause export when a required specification is missing, and do not close delivery until the actual files pass inspection and playback and the recipient confirms receipt.

A successful export only means the encoder finished. It does not prove the resolution, frame rate, sound, subtitles, colour or file pairing are correct. Final acceptance applies to the file the recipient opens, not the preview window.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Each destination and its primary file | Project brief, current platform upload page, event technical sheet, written client confirmation | Using one file for every destination |
| Frame, pixel dimensions and frame rate | Capture specification, current platform requirements, sequence settings | Enlarging 1080p to 4K or mixing 25 and 29.97 fps in one film |
| Codec, container, bitrate or quality tier | Platform documentation, recipient player, encoder preset | Judging by extension alone or choosing the lowest bitrate |
| Colour and HDR pipeline | Grading project, monitoring chain, delivery specification | Labelling an SDR file as HDR without an HDR conversion |
| Sample rate, channels, loudness and peaks | Mix project, platform target, event technical lead | Treating the presence of sound as sound acceptance |
| Subtitle type, language and safe area | Subtitle sheet, platform instructions, client confirmation | Sending both burned-in and sidecar versions or placing text under platform UI |
| Filename, folder and receipt owner | Agreed delivery manifest | Naming files final2 or sending without confirming receipt |

Use this for editors, post-production staff, producers and content teams. You should distinguish frame shape, pixel dimensions, frame rate, bitrate, colour space and channel layout. This page defines a specification and acceptance record; it does not replace current cinema DCP, broadcast or platform technical requirements.

## How to do it

1. Create one row per destination: list what the platform, client, event and archive need, with an owner and confirmation date for each. When a client says anything is fine, write your defaults and request written confirmation.
2. Fill required fields: frame shape, pixel dimensions, frame rate, codec, container, bitrate or quality tier, colour, audio, subtitles, runtime and naming rule. Mark unknowns as pending rather than guessing.
3. Lock the master: export one high-quality master from the finished grade and mix, recording the project version, colour pipeline and audio layout. Do not create a batch of derivatives before the master passes.
4. Derive destination versions: use a separate preset and output folder for each destination while keeping the master unchanged. Vertical reframing, subtitle languages, covers and platform crops each receive a version.
5. Inspect actual files: reopen each export in a file-information tool or post application and compare every field with the specification sheet. Check the opening, ending, transitions and subtitle-dense sections.
6. Play through and spot-listen: watch from start to finish on the target viewing device. Look for black or frozen frames, peaks, clipping, sync errors and subtitle overflow. A normal preview does not replace file playback.
7. Assemble the package: identify the master, subtitles, cover and notes. Share a project, version, date and specification prefix across filenames. Include only current deliverables and move old versions elsewhere.
8. Collect a receipt: ask the named recipient to confirm the file opens, sound and subtitles are present, and the primary file is identifiable. Record unresolved items and owners; leave delivery open without a receipt.

Confirm destinations before defining the master, and define the master before generating derivatives. This prevents one specification change from forcing every version to be re-exported. Create a new record for each specification change instead of overwriting a released version.

## Worked example

Conditions: this teaching setup is a 90-second product film with a finished Rec.709 SDR grade and stereo mix. It needs a client review version and a website version, both 1920×1080 at 25 fps; the client review package also includes sidecar Chinese subtitles. The example H.264 average video bitrate is assumed to be 20 Mbps. It is not a platform recommendation and no real upload was performed.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Create a row for each destination with required fields, owner and confirmation state | Client review and website versions remain separate; pending fields block export |
| 2 | Estimate video load from 90 seconds and the assumed average 20 Mbps | 20 Mbps ÷ 8 × 90 = 225 MB; an idealised average, not a measured file size |
| 3 | Add a 20% planning allowance for transfer and intermediate files | 225 MB × 1.2 = 270 MB; allow separate space for the master, subtitles and recipient copy |
| 4 | Lock a 1080p25 master with Rec.709 SDR, 48 kHz stereo and its project version recorded | Master named harbor_master_v03_20261128_1080p25.mov; the project specification determines the codec |
| 5 | Derive an H.264 MP4 website version and a review package with sidecar subtitles | Master, subtitles and notes share the harbor_v03_20261128_1080p25 prefix |
| 6 | Reopen both actual files, compare parameters and play all 90 seconds | Record actual picture, sound, subtitle and filename results; leave unperformed checks pending |
| 7 | Play the website version after platform processing and obtain client confirmation of opening and subtitles | Close delivery only when both receipts are complete; return each failed item to its version |

The decision is to retain one master and deliver separately to two destinations. If the website changes the frame rate to 29.97, confirm the conversion method and recheck motion and lip sync rather than renaming the file. If the client requires burned-in subtitles, create a separate version and recheck the safe area. If HDR is required, reopen grading, monitoring and the receiving pipeline instead of changing a colour label.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 90, 709, 1920, 1080, 25, 264 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Platform provides no complete specification | Record the current upload page and confirmation date; ask the owner for missing fields | Use a conservative default confirmed in writing by both parties | Check the source and confirmation state in the specification row |
| Client asks for HD | Offer specific resolution, frame rate, codec and colour choices | Send a low-resolution watermarked review first | Obtain written confirmation of the selected values |
| Both landscape and vertical are needed | Reframe and derive each from the same master | Deliver landscape first and schedule vertical separately | Play the vertical version fully on a phone and inspect subtitles |
| Target device is old | Prioritise compatible codec, channels and container | Also supply a compatibility version | Open and play the file on the actual target device |
| Another subtitle language is added | Add the subtitle file and manifest row; raise the version if needed | Deliver confirmed languages now and schedule the rest later | Check encoding, timing, punctuation and pairing with the master |
| Exported file fails the specification | Stop distribution, fix the preset and re-export | Derive again from the master without overwriting the released version | Re-read actual parameters and replay changed sections |
| Recipient cannot open the file or finds no sound | Preserve the original and inspect container, codec and channels | Export a compatibility version with a difference note | Obtain a new opening and sound receipt |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Platform preview looks right but the download is cropped | Only the preview was checked, not the exported frame or platform processing | Read the downloaded file parameters, derive for the target frame and inspect the platform version |
| Motion stutters periodically at the opening | Timeline, export or platform version frame rates disagree | Unify sequence and output rates; when conversion is required, inspect motion and lip sync section by section |
| File is large but moving areas remain soft | Average bitrate is too low or the platform compressed it again | Set bitrate or quality from the content and receiving specification; compare shadows and motion in actual files |
| Monitoring looks normal but the recipient sees grey | Colour space, range or player interpretation is inconsistent | Compare project tags, export tags, recipient interpretation and the reference display |
| Dialogue jumps in level or peaks distort | The mix was not accepted against a loudness target, or export gain changed | Return to the mix, correct dynamics and gain, then re-export and measure the actual file |
| Phone UI covers subtitles | The safe area was judged on a desktop preview rather than the target interface | Reflow for the target UI, export a burned-in version and verify it on a phone |
| Filename says final but nobody knows the primary file | Version numbers and the delivery manifest were not unified | Name with project, increasing version, date and specification; identify the master in the notes |
| Upload completes but revisions continue | The processed platform version and recipient receipt were never checked | Play the actual platform version, log timecode, device and recipient, then repair the affected version |

## Acceptance checklist

- [ ] Every destination has a source, owner and confirmation date; no required field is guessed.
- [ ] One master is locked, and every destination version derives from it.
- [ ] Actual files pass frame, dimensions, frame rate, codec, container, colour, audio and subtitle inspection.
- [ ] Runtime, filenames, folders and the manifest agree.
- [ ] Full playback on the target device has checked black frames, freezes, sync, clipping and subtitle overflow.
- [ ] The processed platform version has been played, not only the local export.
- [ ] Delivery notes identify the primary file, attachments, known limits and revision route.
- [ ] The named recipient confirms the file opens, sound and subtitles work, and the primary file is clear.
- [ ] Old versions and project files are absent from the current delivery folder.

## Reusable output

Download and duplicate the [delivery specification and receipt record template](../../../assets/templates/delivery-specs-record.en.md). Use one row per destination and one file record per export. Add a retest after each repair instead of overwriting the previous result.

| Destination | Primary file | Required specification | Actual-file inspection | Full playback | Receipt |
|---|---|---|---|---|---|
| Teaching example: client review | harbor_v03_20261128_1080p25_review.mp4 | 1080p25, Rec.709 SDR, stereo, sidecar subtitles | Pending execution | Pending execution | Pending recipient confirmation |
|  |  |  |  |  |  |

## Limits

- No real client files, platform uploads, playback-device tests or client receipts were performed for this page. The example demonstrates records and calculations, not measured results.
- The 20 Mbps bitrate and 20% allowance are teaching assumptions. Real bitrate depends on the image, encoder, mode and platform processing; confirm capacity from actual files.
- Rec.709 SDR, 48 kHz and stereo are example conditions, not universal requirements. Cinema, broadcast, HDR and event systems need their own technical acceptance.
- Filenames, subtitle safe areas and loudness targets change with recipient and region. Current delivery specifications, actual files and the target viewing chain govern.
- This page does not promise platform approval or replace copyright, privacy, music, font or talent-rights review.

## Go deeper: for people already shooting

Write the intended destinations and required specifications into the next shooting brief. Discovering vertical, HDR or specific channel requirements only in post can force rework in framing, monitoring, sound and lighting; confirming delivery conditions before the shoot is cheaper than repairing them afterward.

> Intent split: this page covers multi-destination specifications, actual-file acceptance and receipts. Use a dedicated encoding or troubleshooting guide when a specific compression fault needs diagnosis.

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-400.webp 640w, /assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-800.webp" alt="Licensed stock context photo related to Delivery Specifications: Turn Requirements into Acceptable Files (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Delivery Specifications: Turn Requirements into Acceptable Files. <span class="media-credit">Photo: Moody College of Communication from Austin, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-400.webp 640w, /assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-800.webp" alt="Licensed stock context photo related to Delivery Specifications: Turn Requirements into Acceptable Files (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Delivery Specifications: Turn Requirements into Acceptable Files. <span class="media-credit">Photo: CEphoto, Uwe Aranas · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [Streaming](https://context.tvcn.org/en/article/streaming/) upstream, [Master Delivery](https://post.tvcn.org/en/article/deep-master-delivery/) downstream and [Publish Checklist](https://tools.tvcn.org/en/article/publish-checklist/) sideways.

## Sources / Experience note

- [S29] [YouTube: Upload Encoding Recommendations](https://support.google.com/youtube/answer/1722171?hl=en) — Existing source record dated 2026-11-26; not revisited during this rewrite. Used to locate upload encoding, container and audio/video fields. It is not a universal platform standard; current documentation and project specifications govern. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Existing source record dated 2026-11-26; not revisited during this rewrite. Used to show that professional delivery benefits from itemised specifications and asset notes. Partner requirements are not general website or client-delivery rules. · No public snapshot (checked 2026-12-16)

Experience note: this page turns specification confirmation, mastering, derivation, file inspection and receipts into a reusable workflow. It claims no real platform upload, device test or client acceptance. Replace every example field with current project information.

<!-- SOURCES_END -->


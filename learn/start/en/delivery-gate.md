---
id: main.method.delivery-gate
site: main
type: article
lang: en
route_role: core
translation_key: main.method.delivery-gate
translation_status: translation
title: "Delivery factory: one master, six files"
summary: Delivery is not one export. From one locked master, deliver landscape, vertical, thumbnail, captions, review copy and receipt, each with a spec and a check.
slug: delivery-gate
aliases: [delivery-gate]
canonical_site: main
canonical_path: /en/article/delivery-gate/
status: published
diagram: /images/diagrams/en/delivery-gate.svg
diagram_alt: Flow from one master to six delivery files.
diagram_caption: See the branches from master to six files, compare each check, and build your own delivery list.
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN editors]
last_verified: '2026-12-01'
review_due: '2027-06-01'
depth: deep
deep_minutes: 9
related: [main.method.role-handoff, post.delivery.mastering, tools.delivery.delivery-specs]
verified: 2026-12-01
source_kind: experience
sources: []
---
<!-- DEEP_DIVE_START -->
## At a glance

Task: turn a locked film into a file package a client can use. Conclusion: lock the master first, then derive landscape, vertical, thumbnail, captions, review copy and a receipt; each must state which version it came from and who checks it.

<!-- DIAGRAM_START -->
<figure data-media-id="delivery-gate-core">
  <img src="/images/diagrams/en/delivery-gate.svg" alt="Flow from one master to six delivery files.">
  <figcaption>See the branches from master to six files, compare each check, and build your own delivery list.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Six deliverables

| Deliverable | Derived from | Spec check | Acceptance action |
|---|---|---|---|
| Landscape master | Locked timeline, lossless or high bitrate | Frame rate, aspect and colour space match the project | Replay start, middle and end |
| Vertical cut | Same timeline with new aspect, no new project | Subject inside the safe area, captions clear of platform UI | Shrink to phone size and check once |
| Thumbnail | A frame from the master, not a new design | Claim readable at 200 pixels | Pass the small-image test before delivery |
| Captions | Dialogue script and shot timecodes | Each line within the working line, speakers labelled | Watch once with sound off |
| Review copy | Master with watermark and version date | Versioned, commentable, not usable as master | Filename carries v1/v2 and date |
| Receipt | Completed delivery checklist | File names, specs, checksums and time | Receiver confirms, then archive |

## How to do it

1. Lock the master timeline with a version name and export the uncompressed or high-bitrate master.
2. Derive the vertical cut, cover, subtitles, review cut and receipt from that same master; do not start a new project.
3. Run each acceptance action: three-point playback for the master, phone-size check for vertical, 200 px check for the cover, muted read-through for subtitles.
4. Put version and date in every filename; watermark the review cut and mark it review.
5. Fill the receipt with filenames, specs, checksums and time, then archive after the recipient confirms.

## Decision table

| Situation | Preferred action | Do not |
|---|---|---|
| Client wants the vertical cut before the timeline is locked | Lock the v2 master first, then derive the vertical cut | Start a separate vertical project and change content |
| Platform UI covers subtitles after compression | Re-lay subtitles inside the vertical safe area and re-export | Rename the file or let the platform crop it |
| Review cut gets forwarded to a public group | Add a visible watermark and name it review-v2-date | Name the review cut final |
| Delivery filenames are a mess | Use project_version_aspect_date and fill the receipt | Rely on chat history to remember the final version |

## Reusable output

<a href="../../assets/templates/delivery-gate-record.en.md" download>Download the Delivery Factory work record template (Markdown)</a>

The template holds master version, the six-deliverable list, acceptance actions and a receipt; copy one per delivery.

## Worked example

Condition: a 75-second phone film locked at v2-sub, for one client and one platform.

| Step | Action | Observable result |
|---|---|---|
| 1 | Lock the v2-sub timeline and export the master | Three-point replay has no dropped or black frames |
| 2 | Derive the vertical cut from the same timeline, centred | Captions stay clear at phone size |
| 3 | Grab the thumbnail from second 37 of the master | Person and action readable at 200 pixels |
| 4 | Export captions and check with sound off | Speaker labels clear, long lines fixed |
| 5 | Export the review copy with a version number | Filename carries v2 and 2026-12-01 |
| 6 | Fill the receipt and archive | Six file names and checksums complete |

Recompute: derive 6 deliverables from 1 master, pass 3 replay points, verify 2 aspects, and leave 0 files without a version number.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The client publishes the review copy | The filename did not state its role | Add a watermark and name it review-v2 |
| Vertical captions sit under platform buttons | Only the landscape safe area was checked | Re-lay captions to the vertical safe area |
| The thumbnail is unreadable when small | It was designed at full size | Redo it and check at 200 pixels |

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Client wants the vertical cut before the timeline is locked", with "Lock the v2 master first, then derive the vertical cut" as the first action and "Start a separate vertical project and change content" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "All six deliverables are present" and note the date, conditions and observed result while running "Lock the master timeline with a version name and export the uncompressed or high-bitrate master.". If any of the three items does not match, return to step one and write down why.

## Acceptance

- [ ] All six deliverables are present
- [ ] Every file carries a version and source version
- [ ] The receipt includes checksums and is archived
- [ ] The next person can find each version by filename
- [ ] Master passes three-point playback and vertical subtitles clear platform UI at phone size

## Limits

This six-file package helps one person or a small team hand off a single master. It does not replace a platform encoding spec and does not make rights decisions for you. When a platform changes its specs or a client supplies a delivery sheet, follow the written requirement and keep only the versioning and receipt practice from this page.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Delivery factory: one master, six files checked the conclusion and limits sections, 0 boundary bullets, 21 table rows, 4 checklist items, 1 figures and 0 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Delivery factory: one master, six files (confirm by: the conditions table on this page) |
| Equipment and setting | Lock the master timeline with a version name and |
| Observed result | All six deliverables are present |
| Failure condition | the page no longer applies when conditions change or checks fail |



<figure class="article-photo" data-media-id="photo-main-summer-film-school-2025-30" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-summer-film-school-2025-30-400.webp 640w, /assets/media/derived/photo-main-summer-film-school-2025-30-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-summer-film-school-2025-30-800.webp" alt="Licensed stock context photo related to Delivery factory: one master, six files (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Delivery factory: one master, six files. <span class="media-credit">Photo: Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-400.webp 640w, /assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-800.webp" alt="Licensed stock context photo related to Delivery factory: one master, six files (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Delivery factory: one master, six files. <span class="media-credit">Photo: Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: the six deliverables and their checks combine existing delivery-risk, subtitle and accessibility methods on this site, turning a single export into an inspectable file package. Filenames, version fields and receipts are teaching conventions, not one client workflow or a claim about platform specs.
<!-- SOURCES_END -->

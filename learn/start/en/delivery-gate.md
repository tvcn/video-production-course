---
id: main.method.delivery-gate
site: main
type: article
lang: en
route_role: core
translation_key: main.method.delivery-gate
translation_status: ai_edited
title: "Delivery factory: one master, six files"
summary: Delivery is not one export. From one locked master, deliver landscape, vertical, thumbnail, captions, review copy and receipt, each with a spec and a check.
slug: delivery-gate
aliases: [delivery-gate]
canonical_site: main
canonical_path: /en/article/delivery-gate/
status: published
diagram: /images/diagrams/en/delivery-gate.svg
diagram_alt: Flow from one master to six delivery files.
diagram_caption: 'Follow the arrows for Delivery factory: one master, six files: begin with Lock the master timeline with a version name and export the uncompressed or high-bitrate master; move on to Derive the vertical cut, cover, subtitles, review cut and receipt from that same master; do not start a new project.'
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
content_type: practical-guide
formats: []
stages: ["initiation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
## At a glance

<p><strong>lock the master first, then derive landscape, vertical, thumbnail, captions, review copy and a receipt; each must state which version it came from and who checks it.</strong></p>
<p>turn a locked film into a file package a client can use.</p>

<!-- DIAGRAM_START -->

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

<ol><li>Lock the master timeline with a version name and export the uncompressed or high-bitrate master.</li><li>Derive the vertical cut, cover, subtitles, review cut and receipt from that same master; do not start a new project.</li><li>Run each acceptance action: three-point playback for the master, phone-size check for vertical, 200 px check for the cover, muted read-through for subtitles.</li><li>Put version and date in every filename; watermark the review cut and mark it review.</li><li>Fill the receipt with filenames, specs, checksums and time, then archive after the recipient confirms.</li></ol>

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

Check the figures: derive 6 deliverables from 1 master, pass 3 replay points, verify 2 aspects, and leave 0 files without a version number.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The client publishes the review copy | The filename did not state its role | Add a watermark and name it review-v2 |
| Vertical captions sit under platform buttons | Only the landscape safe area was checked | Re-lay captions to the vertical safe area |
| The thumbnail is unreadable when small | It was designed at full size | Redo it and check at 200 pixels |

## Acceptance

<ul><li>All six deliverables are present</li><li>Every file carries a version and source version</li><li>The receipt includes checksums and is archived</li><li>The next person can find each version by filename</li><li>Master passes three-point playback and vertical subtitles clear platform UI at phone size</li></ul>

## Limits

This six-file package helps one person or a small team hand off a single master. It does not replace a platform encoding spec and does not make rights decisions for you. When a platform changes its specs or a client supplies a delivery sheet, follow the written requirement and keep only the versioning and receipt practice from this page.

<figure data-media-id="delivery-gate-core">
 <img src="/images/diagrams/en/delivery-gate.svg" alt="Flow from one master to six delivery files.">
 <figcaption>See the branches from master to six files, compare each check, and build your own delivery list.</figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, budget, schedule and crew roles need to be scaled to the time and gear you can actually get, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

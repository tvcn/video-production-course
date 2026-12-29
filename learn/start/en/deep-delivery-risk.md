---
id: main.deep-delivery-risk
site: main
type: article
lang: en
route_role: core
translation_key: main.deep-delivery-risk
translation_status: ai_edited
title: 'Delivery Risk: From Master to Client Sign-Off'
summary: 'Delivery is not pressing export. It is a traceable chain from one master through platform specs and derived versions to a client receipt.'
slug: deep-delivery-risk
aliases:
- deep-delivery-risk
canonical_site: main
canonical_path: /en/article/deep-delivery-risk/
status: published
diagram: /images/diagrams/en/deep-delivery-risk.svg
diagram_alt: 'Check whether master, specs, derivatives and receipt are separate. If any link depends on chat history, delivery is not complete.'
diagram_caption: 'This figure maps Delivery Risk: From Master to Client Sign-Off in order — Lock the master: tag the only version that passed QC with date, resolution, gamut, loudness and filename; label everything else as a derivative; then Build a spec sheet: one row for platform, client and internal each, with resolution, frame rate, bitrate, gamut, safe area.'
difficulty: intermediate
stage: deep-guide
format: handbook
depth: deep
deep_minutes: 8
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [main.method.method-client-revision, main.method.method-deadline, post.deep.deep-master-delivery]
verified: 2026-11-26
source_kind: sourced
sources:
- S28
- S29
content_type: practical-guide
formats: []
stages: ["initiation", "delivery"]
---
<p>The team relaxes when the cut is done; risk starts exactly there. Who holds the master, which version the platform wants, and whether "received" means approved — if any one is vague, rework lands in the last hour.</p>
<!-- DIAGRAM_START -->
<h2 id="diagram">Diagram</h2>
<figure class="diagram" data-media-id="deep-delivery-risk-core">
 <img src="/images/diagrams/en/deep-delivery-risk.svg" alt="Check whether master, specs, derivatives and receipt are separate. If any link depends on chat history, delivery is not complete.">
 <figcaption>This figure maps Delivery Risk: From Master to Client Sign-Off in order — Lock the master: tag the only version that passed QC with date, resolution, gamut, loudness and filename; label everything else as a derivative; then Build a spec sheet: one row for platform, client and internal each, with resolution, frame rate, bitrate, gamut, safe area.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="path-post-core">
 <img src="/images/diagrams/en/path-post.svg" width="1280" height="720" alt="Comparison diagram of Delivery Risk: From Master to Client Sign-Off and Edit, Grade & Sound.">
 <figcaption>Compare <a href="https://tvcn.org/en/article/path-post/">Edit, Grade & Sound</a>: check whether Ingest, assembly, rough cut, sound, grade, QC and delivery advan, then verify Delivery is not pressing export here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Before you begin
<p><strong>Delivery is not pressing export. It is a traceable chain from one master through platform specs and derived versions to a client receipt.</strong></p>

## On location

<p>An eight-minute film needs four versions: landscape master, vertical 60-second cut, platform 4K and a 1080p internal copy. The editor names the file `final_v3_ok.mp4` and sends it by chat; the client replies "received". Two weeks later the platform rejects the vertical safe area, and the client says they approved content, not dimensions. The team re-exports and discovers the colourist has already changed the master.</p>

## What to look for

<ul><li><strong>The master is not unique:</strong> the project still holds `final_v4` and `final_v4_really`; nobody knows which is the delivery source.</li><li><strong>Specs live only in chat:</strong> resolution, bitrate, safe area and loudness have no sheet, so a platform rejection turns into guesswork.</li><li><strong>The receipt has no scope:</strong> the client says "received/OK" without saying whether they approved picture, dimensions, subtitles or music.</li></ul>

## What to do

<ol><li>Lock the master: tag the only version that passed QC with date, resolution, gamut, loudness and filename; label everything else as a derivative.</li><li>Build a spec sheet: one row for platform, client and internal each, with resolution, frame rate, bitrate, gamut, safe area, loudness and subtitle format.</li><li>Derive from the master, never from an old project; name each file with version, language, platform and date, for example `film_v1_zh_4k_20261126.mp4`.</li><li>Send a package manifest: files, matching specs, checksums, review link and expiry; the manifest also gets a version number.</li><li>Scope the receipt: ask the client to confirm or change picture, dimensions, subtitles, music and credit line item by item; do not accept one "OK".</li></ol>

## Scope and limits

<p>This applies to projects with a platform, a client and multiple versions. It does not replace the acceptance clause in the contract or the platform review. If the client insists on seeing it first, send a low-resolution review copy, label it as not for delivery, and include timecode and a watermark.</p>

## Worked example

Set-up: 1 unique master (tag plus date, resolution, colour space and loudness), a 3-row spec sheet (platform/client/internal), 3 derived versions, and 1 delivery manifest with a version number.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Tag the 1 QC-approved version with date, resolution, colour space, loudness and filename | Only 1 master tag remains on the timeline and 0 stray `final_v4` files |
| 2 | Write a 3-row spec sheet, 1 row each for platform, client and internal, with 7 parameters | 3 rows are complete and 4 items (resolution, bitrate, safe area, loudness) leave the chat log |
| 3 | Derive 3 versions from the master, each tagged with version, language, platform and date | All 3 derived files trace back to the same 1 master tag |
| 4 | Attach 1 manifest: files, specs, checksums, viewing links and expiry, with its own version | The client checks 3 derived files against 1 manifest with 0 verbal notes |
| 5 | Collect 1 scoped receipt confirming 3 items: version count, platform count and expiry | The receipt names 3 versions and 3 platforms and 0 bare "received/OK" replies |

What goes wrong: If step 3 exports 3 versions from the old `final_v4` project, they do not trace to the master in any checked field. Return to step 1, keep 1 master, derive 3 files again and rebuild 1 manifest.

## Failure and fix

<ul><li><strong>Sending only a link:</strong> the link points to a folder that will be overwritten, so what the client saw yesterday is not what they download today.</li><li><strong>Treating chat as approval:</strong> "received" becomes "approved", and there is no quotable confirmation when something fails.</li><li><strong>Re-uploading after rejection:</strong> if the spec sheet is not fixed first, the same error repeats on the next platform.</li></ul>

## Check

<ul><li>There is one master tag; every other file traces back to it.</li><li>The spec sheet covers every delivery target and matches the actual files.</li><li>The client receipt names each approved item, not just "received".</li><li>The package has a manifest, checksums and an expiry.</li></ul>

## Deep dive
<p><strong>About 8 minutes.</strong> This section places the same judgement for Delivery Risk in two different conditions, then gives a counterexample and a reusable model. For Delivery Risk, it does not repeat the page; it decides when to change the method.</p>
### Condition A: direct platform delivery
<p>For direct platform delivery, the spec sheet is the gate. Copy the current platform spec into your own sheet instead of trusting last time; every field needs a source and date. Check the export with tools, not eyes: resolution, frame rate, bitrate, gamut, loudness, subtitles and filename. Put the results in the package so a rejection points to a field.</p><p>Platform review time is not controllable, so hold a rejection window on the delivery day. Not a spare day, but time for one fix and one re-upload. If no rejection comes, use the window for archive.</p>
### Condition B: client uploads
<p>When the client uploads, the team is not delivering a file; it is delivering the client's ability to deliver. Add a one-page runbook: which dashboard, which category, cover dimensions, title length and whether a subtitle file is needed. Have the client's operator do it once while the team watches, and confirm every step.</p><p>The most common failure is not a bad file but the wrong version uploaded. Put platform and version in the filename and the email subject; when the client forwards it, that record becomes part of the receipt.</p>
### Counterexample: after the client says received
<p>A team got two words, "received", and closed the project. Three months later the client wanted a credit change. The old link had been overwritten by a new project. No master tag, no checksum, no scoped receipt; the team had to reverse-engineer from a platform-compressed download.</p><p>The client did not fail; the team treated "received" as acceptance. Make the receipt a five-item table: picture, dimensions, subtitles, music and credit. Each item gets "confirm" or "change". Delivery is complete only when all five are confirmed; confirming picture alone completes only picture.</p>
### Reusable model
<p><strong>Master → spec sheet → derivatives → manifest → receipt.</strong> One master; specs in rows by target; derivatives from the master; a manifest that makes files verifiable; a receipt that scopes approval. If one link is missing, delivery was sent, not completed.</p><p>At wrap, put the manifest, receipt and master tag into the archive package. Open that package before opening chat history on the next delivery. The most valuable item is not the video; it is the reusable spec sheet and receipt template.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-main-pixelmusica-video-production-team" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-pixelmusica-video-production-team-400.webp 640w, /assets/media/derived/photo-main-pixelmusica-video-production-team-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-pixelmusica-video-production-team-800.webp" alt="Licensed stock context photo related to Delivery Risk: From Master to Client Sign-Off (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Delivery Risk: From Master to Client Sign-Off. <span class="media-credit">Photo: Le Martel · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S28] [No Film School: How to Start a Video Production Company](https://nofilmschool.com/how-start-video-production-company) — accessed 2026-11-26. Used to check the terms, method or rule in the "What to look for" section; not the page's field numbers, gear models or conclusions, and not a substitute for a test or contract.
- [S29] [YouTube Upload Specs: YouTube Upload Specs](https://support.google.com/youtube/answer/1722171?hl=en) — accessed 2026-11-26. Used to check terms, method and boundaries; not the page's field numbers, gear models or conclusions, and not a substitute for a test or contract. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

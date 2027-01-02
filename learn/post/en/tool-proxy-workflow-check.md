---
id: post.tool.tool-proxy-workflow-check.en
site: post
type: tool
lang: en
route_role: core
translation_key: post.tool.tool-proxy-workflow-check
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Proxy workflow check tool: 5 items to keep media linked"
summary: "A five-item check before editing with proxies: naming, frame rate, timecode, color space and relinking to originals."
slug: tool-proxy-workflow-check
aliases: [tool-proxy-workflow-check]
canonical_site: post
canonical_path: /en/article/tool-proxy-workflow-check/
status: published
difficulty: beginner
stage: edit
format: checklist
diagram: /images/diagrams/en/cr-tool-proxy-workflow-check-en.svg
diagram_alt: "Four-step check diagram for Proxy workflow check tool: 5 items to keep media linked"
diagram_caption: 'Proxy workflow check tool: 5 items to keep media linked, shown as a working diagram: After confirming two backups of originals, generate 1080p proxies at about one quarter of source bitrate; after that, Check proxy filenames match originals, preserving original characters and reel names before the extension.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>Task: before turning 4K footage into 1080p proxies, run five checks that filename, frame rate, timecode, color space and original relink stay intact so the final conform works.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="tool-proxy-workflow-check-core">
 <img src="/images/diagrams/en/cr-tool-proxy-workflow-check-en.svg" width="1280" height="720" alt="Four-step check diagram for Proxy workflow check tool: 5 items to keep media linked">
 <figcaption>Proxy workflow check tool: 5 items to keep media linked, shown as a working diagram: After confirming two backups of originals, generate 1080p proxies at about one quarter of source bitrate; after that, Check proxy filenames match originals, preserving original characters and reel names before the extension.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The post fix
<p><strong>proxies reduce resolution and bitrate only; filename, frame rate, timecode, color space and folder structure stay unchanged, and one relink test runs before real editing.</strong></p>

## Scope and limits

<ul><li>Live multi-camera high-frame-rate conforms</li><li>Single source cards with no backup</li></ul>

## How to do it

<ol><li>After confirming two backups of originals, generate 1080p proxies at about one quarter of source bitrate.</li><li>Check proxy filenames match originals, preserving original characters and reel names before the extension.</li><li>Verify frame rate, timecode and color space match originals, comparing first and last frames on three clips.</li><li>Open the project pointing at proxies, then run one relink test to originals and confirm all three clips reconnect.</li></ol>

## Worked example

Set-up: 100 GB of 4K originals, proxies at about one quarter, five checks. Recalc: proxy size about 100 GB / 4 = 25 GB; five checks with one record each; three clips sampled at first and last frames for six frames. Retest: relink succeeds for all three clips with matching timecode.

## Failure and fix

- Symptom: Proxies stutter; Cause: Bitrate set too low; Fix: Raise proxy bitrate to one quarter of source.
- Symptom: Timecode starts at zero; Cause: Reset during transcode; Fix: Preserve source timecode and rebuild.
- Symptom: Proxy folder outgrows plan; Cause: Original resolution kept; Fix: Confirm 1080p before transcoding.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Two backups of originals exist before proxies | Pass / fail, with date |
| Check 2 | Proxies are 1080p at about one quarter bitrate | Pass / fail, with date |
| Check 3 | Filename, frame rate and timecode match originals | Pass / fail, with date |
| Check 4 | Color space and folder structure match originals | Pass / fail, with date |
| Check 5 | Three clips compared at first and last frames, six frames | Pass / fail, with date |
| Check 6 | Relink test reconnects all three clips | Pass / fail, with date |

## Same-site next reads

<a href="../article-edit-rhythm-beat/">Editing rhythm: placing cuts on 3-second and 6-second breathing points</a> · <a href="../case-doc-roughcut/">Case breakdown: 4 steps from 90 minutes of documentary footage to a 5-minute rough cut</a>

<figure data-media-id="post-tool-proxy-workflow-check-deep-check">
 <img src="/images/diagrams/en/post-tool-proxy-workflow-check-check-en.svg" width="1280" height="720" alt="Proxy workflow check tool: 5 items to keep media linked — three-step field check diagram">
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

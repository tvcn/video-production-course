---
id: post.article.post-loudness-dialogue-first.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-loudness-dialogue-first
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Dialogue-first mixing: making music and effects yield at -16 LUFS"
summary: "Mix dialogue first against the loudness target: programme at -16 LUFS, true peak under -3dBTP, music ducking 6dB under speech and effects keeping one accent instead of masking words."
slug: post-loudness-dialogue-first
aliases: [post-loudness-dialogue-first]
canonical_site: post
canonical_path: /en/article/post-loudness-dialogue-first/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-loudness-dialogue-first-en.svg
diagram_alt: "Four-step check diagram for Dialogue-first mixing: making music and effects yield at -16 LUFS"
diagram_caption: 'The diagram lays out Dialogue-first mixing: making music and effects yield at -16 LUFS as a working sequence: first, Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP; next, Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
content_type: practical-guide
formats: []
stages: ["script", "sound", "finish"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="post-loudness-dialogue-first-core">
 <img src="/images/diagrams/en/cr-post-loudness-dialogue-first-en.svg" width="1280" height="720" alt="Four-step check diagram for Dialogue-first mixing: making music and effects yield at -16 LUFS">
 <figcaption>The diagram lays out Dialogue-first mixing: making music and effects yield at -16 LUFS as a working sequence: first, Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP; next, Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-loudness-dialogue-first-deep-check">
 <img src="/images/diagrams/en/post-post-loudness-dialogue-first-check-en.svg" width="1280" height="720" alt="Dialogue-first mixing: making music and effects yield at -16 three-step field check diagram">
</figure>

## What the cut needs
<p><strong>Mix order: bring dialogue to -16 LUFS with peaks under -3dBTP, then duck music 6dB under speech and keep effect peaks clear of the speech band.</strong></p>

## Scope and limits

<ul><li>Not covered by “Dialogue-first mixing: making music and effects yield at -16 LUFS”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP.</li><li>Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump.</li><li>Place effects: keep at most one accent effect per scene, separate its band from speech and leave 100ms before and after key lines.</li><li>Measure the mix: after export measure integrated loudness, true peak and intelligibility, and check every line once on a phone speaker.</li></ol>

## Worked example

Set-up: dialogue -16 LUFS, music -20 LUFS ducked 6dB, effects -18 LUFS. Recalc: dialogue to music gap is -16 minus -20 = 4dB; after ducking music is -26 LUFS, a 10dB gap; true peak cap -3dBTP; 100ms before and after a line gives 200ms. Retest: integrated loudness within -16 plus or minus 1 LUFS and true peak at or below -3dBTP.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Set dialogue: solo the dialogue track, bring average loudness near -16 LUFS and verify true peak stays below -3dBTP. | Pass / fail, with date |
| Check 2 | Duck music: add sidechain compression to music, cutting 6dB under speech with a 50ms attack and 300ms release so the bed does not pump. | Pass / fail, with date |
| Check 3 | Place effects: keep at most one accent effect per scene, separate its band from speech and leave 100ms before and after key lines. | Pass / fail, with date |
| Check 4 | Measure the mix: after export measure integrated loudness, true peak and intelligibility, and check every line once on a phone speaker. | Pass / fail, with date |

## Same-site next reads

<a href="../post-subtitle-burn-vs-srt/">Burned-in or sidecar subtitles: choosing across three platform specs</a> · <a href="../post-color-management-aces/">Multicam colour management: bringing three cameras into one timeline</a>

<figure class="article-photo" data-media-id="photo-post-studio-2-48-track-desk-53720747939" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-400.webp 640w, /assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-2-48-track-desk-53720747939-800.webp" alt="Licensed stock context photo related to Dialogue-first mixing: making music and effects yield at -16 LUFS (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Dialogue-first mixing: making music and effects yield at -16 LUFS. <span class="media-credit">Photo: Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, editing, grading and sound settings shift with the software version, playback device and monitoring environment, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

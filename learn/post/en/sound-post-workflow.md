---
id: post.sound.sound-post-workflow.en
site: post
type: article
lang: en
route_role: core
translation_key: post.sound.sound-post-workflow
translation_status: ai_edited
title: 'Sound Post: The Order from Dialogue to Final Mix'
summary: 'Sound post does not start with music. The order is: dialogue audible, ambience continuous, effects supporting, music last; each step has a checkable result.'
slug: sound-post-workflow
aliases:
- sound-post-workflow
canonical_site: post
canonical_path: /en/article/sound-post-workflow/
status: published
diagram: /images/diagrams/en/sound-post-workflow.svg
diagram_alt: Sound-post workflow diagram
diagram_caption: 'Diagram: treat each layer separately, combine last. Filling with music first hides dialogue problems.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S27
- S35
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.subtitles, post.titles.title-design, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["sound"]
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="sound-post-workflow-core">
  <img src="/images/diagrams/en/sound-post-workflow.svg" alt="Sound-post workflow diagram">
  <figcaption>Diagram: treat each layer separately, combine last. Filling with music first hides dialogue problems.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What the cut needs
<p><strong>Sound post does not start with music. The order is: dialogue audible, ambience continuous, effects supporting, music last; each step has a checkable result.</strong></p>

## Steps to run

1. Dialogue is clear without captions
2. Ambience is continuous across every cut
3. Effects match screen direction
4. Music never buries a key line
5. Loudness matches platform; three devices checked
6. DX/AMB/SFX/MX delivered as stems

<p><strong>First decision: which layer first</strong></p>
<p>Watch the film without music: is every line clear, is ambience continuous, does a cut drop into silence. If dialogue is unclear, fix dialogue; if ambience breaks, add room tone; if effects fight, lower effects. Music is the last emotional layer, not the first.</p><p>Split everything into DX dialogue, AMB ambience, SFX effects, MX music. Stems are not for a tidy session; they let you replace one layer without touching the rest.</p>

## Dialogue: keep breath before denoise

<p>Dialogue cleanup does three things: remove low rumble, tame obvious sibilance, and fix level jumps. Do not remove all breath and mouth detail for "clean"; it starts to sound dubbed. Denoise in small sections, not one setting for the whole track.</p><p>The goal is not identical level on every line; it is consistency within a scene. Two people a metre apart should not sound as loud as ten metres apart. The audience needs space.</p>

## Ambience and effects: continuity before richness

<p>Lay continuous ambience first: at least ten seconds of room tone per scene, no drop at cuts. Effects serve action and information: doors, steps, cloth, phone vibration. Do not put a punchy effect on every action; the audience starts watching sound instead of story.</p><p>Effect direction must match frame: off-screen voices and steps outside a door do not sit in the centre. Stereo is not filling the field; it is telling the audience where things are.</p>

## Music and final mix: enters last, leaves last

<p>Add music last, after dialogue and effects pass. The first music rule is never bury a line: no chorus is worth losing a key sentence. Drop music 3–6 dB where needed; do not make the audience guess.</p><p>Check loudness at the final mix: dialogue-led films often sit around -16 LUFS, or follow the platform. Check phone speaker, headphones, and TV, not only the studio monitors.</p>

## Worked example

Case: a 3-minute interview mixed on 4 tracks: dialogue DX, ambience AMB, effects FX and music MX. Clean dialogue first, with peaks near -12 dBFS; keep room tone continuous; sit music about 12 dB under dialogue (around -24 dBFS) so every sentence stays clear; deliver at -16 LUFS.

Recheck: before summing the 4 tracks, read each one: dialogue -12 dBFS, music -24 dBFS, master -16 LUFS. Listen again in the same order; if any line is unclear with subtitles off, return to the dialogue track.

## Failure and fix

<p>A brand film laid full music in the rough cut because the client "felt" it. At the final mix, dialogue was buried, so music came down globally and the film went flat. The team then cleaned dialogue and rebuilt music in sections, doubling the work.</p><p>Music is not a cover-up. Fix dialogue first, ambience second, and save music for the end so it has room to do real emotional work.</p>

## Reusable output

<a href="../../assets/templates/sound-post-workflow-record.en.md" download>Download the Sound Post: The Order from Dialogue to Final Mix work record (Markdown)</a>

<figure data-media-id="post-sound-post-workflow-deep-check">
  <img src="/images/diagrams/en/post-sound-post-workflow-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
</figure>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Dialogue is clear without captions. | Pass / fail, with date |
| Check 2 | Ambience is continuous across every cut. | Pass / fail, with date |
| Check 3 | Effects match screen direction. | Pass / fail, with date |
| Check 4 | Music never buries a key line. | Pass / fail, with date |
| Check 5 | Loudness matches platform; three devices checked. | Pass / fail, with date |
| Check 6 | DX/AMB/SFX/MX delivered as stems. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-post-spring-autumn-bronze-lidded-tripod-ding" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-400.webp 640w, /assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp" alt="Licensed stock context photo related to Sound Post: The Order from Dialogue to Final Mix (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: The Order from Dialogue to Final Mix. <span class="media-credit">Photo: Gary Todd · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-of-you-only-die-twice-summer-2017" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-400.webp 640w, /assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp" alt="Licensed stock context photo related to Sound Post: The Order from Dialogue to Final Mix (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: The Order from Dialogue to Final Mix. <span class="media-credit">Photo: Fschoepf · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which layer first" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Dialogue: keep breath before denoise" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

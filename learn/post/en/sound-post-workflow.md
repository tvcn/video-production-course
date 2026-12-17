---
id: post.sound.sound-post-workflow.en
site: post
type: article
lang: en
route_role: core
translation_key: post.sound.sound-post-workflow
translation_status: reviewed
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
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="sound-post-workflow-core">
  <img src="/images/diagrams/en/sound-post-workflow.svg" alt="Sound-post workflow diagram">
  <figcaption>Diagram: treat each layer separately, combine last. Filling with music first hides dialogue problems.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:Sound post does not start with music. The order is: dialogue audible, ambience continuous, effects supporting, music last; each step has a checkable result.

<p><strong>Steps to run</strong></p>
1. Dialogue is clear without captions
2. Ambience is continuous across every cut
3. Effects match screen direction
4. Music never buries a key line
5. Loudness matches platform; three devices checked
6. DX/AMB/SFX/MX delivered as stems

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>First decision: which layer first</strong></p>
<p>Watch the film without music: is every line clear, is ambience continuous, does a cut drop into silence. If dialogue is unclear, fix dialogue; if ambience breaks, add room tone; if effects fight, lower effects. Music is the last emotional layer, not the first.</p><p>Split everything into DX dialogue, AMB ambience, SFX effects, MX music. Stems are not for a tidy session; they let you replace one layer without touching the rest.</p>

<p><strong>Dialogue: keep breath before denoise</strong></p>
<p>Dialogue cleanup does three things: remove low rumble, tame obvious sibilance, and fix level jumps. Do not remove all breath and mouth detail for "clean"; it starts to sound dubbed. Denoise in small sections, not one setting for the whole track.</p><p>The goal is not identical level on every line; it is consistency within a scene. Two people a metre apart should not sound as loud as ten metres apart. The audience needs space.</p>

<p><strong>Ambience and effects: continuity before richness</strong></p>
<p>Lay continuous ambience first: at least ten seconds of room tone per scene, no drop at cuts. Effects serve action and information: doors, steps, cloth, phone vibration. Do not put a punchy effect on every action; the audience starts watching sound instead of story.</p><p>Effect direction must match frame: off-screen voices and steps outside a door do not sit in the centre. Stereo is not filling the field; it is telling the audience where things are.</p>

<p><strong>Music and final mix: enters last, leaves last</strong></p>
<p>Add music last, after dialogue and effects pass. The first music rule is never bury a line: no chorus is worth losing a key sentence. Drop music 3–6 dB where needed; do not make the audience guess.</p><p>Check loudness at the final mix: dialogue-led films often sit around -16 LUFS, or follow the platform. Check phone speaker, headphones, and TV, not only the studio monitors.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Dialogue is clear without captions | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

Dialogue is clear without captions

## Worked example

Case: a 3-minute interview mixed on 4 tracks: dialogue DX, ambience AMB, effects FX and music MX. Clean dialogue first, with peaks near -12 dBFS; keep room tone continuous; sit music about 12 dB under dialogue (around -24 dBFS) so every sentence stays clear; deliver at -16 LUFS.

Recheck: before summing the 4 tracks, read each one: dialogue -12 dBFS, music -24 dBFS, master -16 LUFS. Listen again in the same order; if any line is unclear with subtitles off, return to the dialogue track.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Music fills the rough cut and buries dialogue in the final mix | Clean dialogue first, then rebuild music in sections | Ambience is continuous across every cut | Dialogue is clear without captions. |
| Pulling music down globally leaves the film flat | Save music for the end and leave room for dynamics | A brand film laid full music in the rough cut because the client felt it | Effects match screen direction and music has dynamics. |
| The client feels the music is covering weak dialogue or ambience | Fix dialogue first, then ambience, before adding music | Music is not a cover-up | With music off, dialogue and ambience still hold. |

## Failure and fix

<p>A brand film laid full music in the rough cut because the client "felt" it. At the final mix, dialogue was buried, so music came down globally and the film went flat. The team then cleaned dialogue and rebuilt music in sections, doubling the work.</p><p>Music is not a cover-up. Fix dialogue first, ambience second, and save music for the end so it has room to do real emotional work.</p>

## Reusable output

<a href="../../assets/templates/sound-post-workflow-record.en.md" download>Download the Sound Post: The Order from Dialogue to Final Mix work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<figure data-media-id="post-sound-post-workflow-deep-check">
  <img src="/images/diagrams/en/post-sound-post-workflow-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Music fills the rough cut and buries dialogue in the final mix", with "Clean dialogue first, then rebuild music in sections" as the first action and "Dialogue is clear without captions." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Dialogue is clear without captions." and note the date, conditions and observed result while running "Dialogue is clear without captions.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Low: dialogue cleanup, ambience, one music track, ¥2,000–6,000. Mid: full stems, effects, final mix, loudness, ¥6,000–20,000. High: 5.1/Atmos, ADR, Foley, multiple versions, ¥20,000–80,000+.</p>

<ul><li>Dialogue is clear without captions.</li><li>Ambience is continuous across every cut.</li><li>Effects match screen direction.</li><li>Music never buries a key line.</li><li>Loudness matches platform; three devices checked.</li><li>DX/AMB/SFX/MX delivered as stems.</li></ul>



<figure class="article-photo" data-media-id="photo-post-spring-autumn-bronze-lidded-tripod-ding" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-400.webp 640w, /assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp" alt="Licensed stock context photo related to Sound Post: The Order from Dialogue to Final Mix (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: The Order from Dialogue to Final Mix. <span class="media-credit">Photo: Gary Todd · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-of-you-only-die-twice-summer-2017" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-400.webp 640w, /assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp" alt="Licensed stock context photo related to Sound Post: The Order from Dialogue to Final Mix (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: The Order from Dialogue to Final Mix. <span class="media-credit">Photo: Fschoepf · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Dialogue subtext: one person can play](https://story.tvcn.org/en/article/deep-dialogue-subtext/) upstream, [Sound rig: dual system, wireless, boom](https://shoot.tvcn.org/en/article/deep-sound-rig/) downstream and [Sound: Dialogue First, Music Later](https://post.tvcn.org/en/article/sound/) sideways.

## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: which layer first" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Dialogue: keep breath before denoise" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
<!-- SOURCES_END -->


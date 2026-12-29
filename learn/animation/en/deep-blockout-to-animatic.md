---
id: animation.deep.deep-blockout-to-animatic
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-blockout-to-animatic
translation_status: source
title: 'From blockout to animatic: a reviewable animation chain'
summary: Space and duration first, performance second; blockout and animatic are two different review gates.
slug: deep-blockout-to-animatic
aliases:
- deep-blockout-to-animatic
canonical_site: animation
canonical_path: /en/article/deep-blockout-to-animatic/
status: published
diagram: /images/diagrams/en/deep-blockout-to-animatic.svg
diagram_alt: 'Decision map for From blockout to animatic: a reviewable animation chain: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Follow the arrows for From blockout to animatic: a reviewable animation chain: begin with Use boxes to set figure and door height, mark head, chest and pelvis as 3 blocks and ask someone to name them; move on to Put the camera screenshot, focal length and 10-second duration into the animatic first frame and check frame by frame.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-compositing-2d3d, animation.deep.deep-loop-cycle-design, formats.brand.brand-film]
sources:
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>Space and duration first, performance second; blockout and animatic are two different review gates. This page joins Blockout: Proportions and Camera First, Animatic Pipeline: Voice, Timing, Board and Modeling: Silhouette Before Polygons into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure class="article-diagram" data-media-id="deep-blockout-to-animatic-core">
 <img src="/images/diagrams/en/deep-blockout-to-animatic.svg" width="1280" height="720" alt="Decision map for From blockout to animatic: a reviewable animation chain: conditions, three gates, same-condition comparison and acceptance.">
</figure>

<figure class="article-diagram" data-media-id="deep-animation-acting-core">
 <img src="/images/diagrams/en/deep-animation-acting.svg" width="1280" height="720" alt="Comparison diagram of From blockout to animatic: a reviewable animation chain and Animation Acting: Give the Character an Intention.">
 <figcaption>Follow the arrows for From blockout to animatic: a reviewable animation chain: begin with Use boxes to set figure and door height, mark head, chest and pelvis as 3 blocks and ask someone to name them; move on to Put the camera screenshot, focal length and 10-second duration into the animatic first frame and check frame by frame.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The animation answer
<p><strong>the box figure must show head, chest and pelvis as 3 readable blocks; camera screenshot, focal length and a 10-second duration go into the animatic first frame; record dialogue before laying out shots and subdivide only after the low-poly silhouette matches. Any mismatch sends the work back to that stage.</strong></p>
<p>connect box proportions, animatic timing and model silhouette in one session, and deliver a sheet with a camera screenshot and a shot-duration table.</p>

## Scope and limits

<ul><li>Do not animate performance before the camera is locked; it will be reworked.</li><li>Do not draw everything before voice; a pace change re-times every shot.</li><li>Do not fix a silhouette with subdivision; more polygons will not fix it.</li></ul>

## How to do it

<ol><li>Use boxes to set figure and door height, mark head, chest and pelvis as 3 blocks and ask someone to name them.</li><li>Put the camera screenshot, focal length and 10-second duration into the animatic first frame and check frame by frame.</li><li>Record dialogue first, then lay out 2 shots in a 10-second window; a tempo change touches only the matching shot.</li><li>Turn the character into a black silhouette, overlay the blockout and change 1 outline point at low polygon count.</li><li>Subdivide only after 2 silhouette edges match, and compare 2 silhouettes before and after subdivision.</li><li>Attach the duration table and camera screenshot; ask the next person to rebuild once from the table.</li></ol>

## Worked example

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Boxes set figure and door height; mark 3 blocks and ask for naming | 3 blocks named without notes; door and figure proportions agree |
| 2 | Camera screenshot, focal length and 10 seconds enter the animatic first frame | 0 differences between frame values and screenshot; duration does not drift |
| 3 | Record dialogue, then lay out 2 shots in a 10-second window | 1 tempo change affects only its own shot; the other shot stays put |
| 4 | Silhouette overlaps blockout; change 1 outline point at low polygon count | 2 silhouette edges match; subdivision does not change the shape |
| 5 | Attach duration table and camera screenshot; ask for 1 rebuild | Final camera matches blockout; timing matches the original in 1 pass |

What goes wrong: if the first frame differs from the screenshot in 1 item at step 2, return to the fixed blockout camera and change only timing, not framing. Drawing all shots before dialogue means 1 tempo change forces a relayout of the whole 10-second window.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The camera changes after animation and every shot must be reworked | Blockout never treated the camera as a deliverable | Lock the camera still and duration before restoring performance |
| A voice pace change knocks every shot marker out of place | Pictures were fixed before sound | Set the voice, then re-block shots in ten-second windows |
| More polygons still do not make the character look right | Subdivision was used in place of a silhouette check | Return to low polygons, fix the outline, then subdivide after an overlay match |
| A colleague cannot reproduce the animatic timing | The record kept the final cut but not the shot durations or camera still | Add the duration sheet and camera still, then rebuild from the sheet |

## Acceptance checklist

- [ ] 3 box blocks are named and door height matches figure proportion
- [ ] Camera screenshot, focal length and 10 seconds are in the first frame with 0 differences
- [ ] Dialogue comes first; 2 shots fit a 10-second window and 1 tempo change stays local
- [ ] 2 silhouette edges match before subdivision
- [ ] Duration table and camera screenshot let the next person rebuild once with matching timing
- [ ] Final camera matches blockout; failed versions are archived with reasons.

## Reusable output

<a href="../../assets/templates/deep-blockout-to-animatic-record.en.md" download>Download the blockout-to-animatic record template (Markdown)</a> Page-specific fields: 3 box blocks, camera screenshot and focal length, a 10-second first frame, 2 shots laid out after dialogue, a 2-edge silhouette match, and a shot-duration table. Record only observable facts, not "close enough".

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-axial-skeleton" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-axial-skeleton-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-axial-skeleton-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-axial-skeleton-800.webp" alt="Licensed stock context photo related to From blockout to animatic: a reviewable animation chain (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: From blockout to animatic: a reviewable animation chain. <span class="media-credit">Photo: https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-35" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-35-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-35-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-35-800.webp" alt="Licensed stock context photo related to From blockout to animatic: a reviewable animation chain (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: From blockout to animatic: a reviewable animation chain. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check terminology and method against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->

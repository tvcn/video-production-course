---
id: animation.deep.deep-rig-handoff
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-rig-handoff
translation_status: source
title: 'Rig handoff: from movable to deliverable'
summary: A rig is delivered when extreme poses, naming and weights can be picked up by the next artist.
slug: deep-rig-handoff
aliases:
- deep-rig-handoff
canonical_site: animation
canonical_path: /en/article/deep-rig-handoff/
status: published
diagram: /images/diagrams/en/deep-rig-handoff.svg
diagram_alt: 'Decision map for Rig handoff: from movable to deliverable: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from Rigging: Make the Joints Turn on the left: set the input with Shoulder, elbow, and knee reach their limits without mesh collapse, act with Collapse was fixed with weights, not covered by extra bones, and accept with Ten-frame rotation playback shows no tearing or pinching. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.3d.layout, animation.3d.lighting-3d, formats.deep.deep-brand-film]
sources:
- S62
- S59
source_kind: sourced
---
<p>A rig is delivered when extreme poses, naming and weights can be picked up by the next artist. This page joins Rigging: Make the Joints Turn, Armature: It Must Stand Before It Acts and Asset Handoff: Names, Versions, Cache into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-rig-handoff-core">
  <img src="/images/diagrams/en/deep-rig-handoff.svg" width="1280" height="720" alt="Decision map for Rig handoff: from movable to deliverable: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from Rigging: Make the Joints Turn on the left: set the input with Shoulder, elbow, and knee reach their limits without mesh collapse, act with Collapse was fixed with weights, not covered by extra bones, and accept with Ten-frame rotation playback shows no tearing or pinching. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-animation-qc-core">
  <img src="/images/diagrams/en/deep-animation-qc.svg" width="1280" height="720" alt="Comparison diagram of Rig handoff: from movable to deliverable and Animation QC: from shot to asset.">
  <figcaption>Compare <a href="https://animation.tvcn.org/en/article/deep-animation-qc/">Animation QC: from shot to asset</a>: check whether Lock versions, then verify A rig is delivered when extreme poses here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: connect joint rigging, static stance and asset versions in one session, and deliver a sheet with extreme-pose frames for shoulder, elbow and knee, a weight version and a 10-frame test.

Conclusion: shoulder, elbow and knee rotate to their limits with no mesh collapse; fix collapse in weights rather than adding bones; 10 rotation frames show no tearing. Hand off the skeleton screenshot, weight version and 10-frame test together.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for Rigging: Make the Joints Turn | Single page, material list and on-site record | Do not add bones to fix collapse; wrong weights get messier with every extra bone. |
| Intermediate result of Armature: It Must Stand Before It Acts | Single page, sample or project file | Do not let the armature stay soft; it collapses within ten frames. |
| Hand-off gate of Asset Handoff: Names, Versions, Cache | Single page and a third review | Do not leave assets on a personal desktop; the next person cannot repeat the result |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Rotate shoulder, elbow and knee to their limits, capturing 1 frame each to inspect the silhouette.
2. Change weights at 1 collapsed spot and keep the bone count unchanged.
3. Lock the static skeleton and play 10 standing frames to see foot weight and height.
4. Walk 3 steps and find the 1st pinching joint frame by frame; edit only that spot.
5. Play 10 rotation frames and mark the 1st tearing frame; hold 1 pose for 10 frames to check drift.
6. Attach the skeleton screenshot, weight version and 10-frame test; ask for 1 reproduction by version number.

## Worked example

Conditions: TVCN-written drill, not a client case or a field test. Each of 3 joints has 1 extreme frame, standing and rotation use 10 frames each, 3 steps are checked frame by frame, and weights carry 1 version number.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Rotate shoulder, elbow and knee to limits; capture 1 frame each | 3 extreme frames keep their silhouettes; collapse is locatable |
| 2 | Change weights at 1 collapsed spot; bone count stays fixed | Collapse is gone with 0 new bones |
| 3 | Lock static skeleton; play 10 standing frames | Height stays the same in 10 frames; foot weighting is visible |
| 4 | Walk 3 steps; find the 1st pinching joint frame by frame | No joint locks in 3 steps; skin edges stay continuous |
| 5 | Play 10 rotation frames; mark the 1st tearing frame; hold 1 pose for 10 frames | No tearing or pinching; 0 drift across 10 frames |
| 6 | Attach skeleton screenshot, weight version and 10-frame test; ask for 1 reproduction | The next person opens the same version with 0 follow-up questions |

Failure contrast: if 1 added bone leaves the collapse unchanged in step 2, return to weights, remove the bone and edit 1 weight group before testing 10 frames again. Extra bones cannot cover a weight fault, and the next person will find a skeleton that does not match the versioned file.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 3, 1, 10, 3, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The mesh collapses at a joint limit and the first instinct is to add bones | Fix the weights at the collapse point and keep the original bone count | Return to the previous weight version and change one joint | Shoulder, elbow and knee reach their limits without a broken outline |
| The armature is soft and the pose sags within ten frames | Lock a static stand pose before adding performance | Play ten frames of standing only | Standing height holds and the armature does not bend in those ten frames |
| Skin tears or pinches during a ten-frame rotation | Find the first frame and joint where pinching appears, then change only that weight | Step frame by frame to locate the seam | Rotation playback keeps a continuous skin edge with no sudden fold |
| A colleague opens the file with a different weight version | Deliver the armature still, weight version and ten-frame test together | Ask them to fetch the file by version number | They open the same version and reproduce the ten-frame playback |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| More bones do not fix the collapse | Bones were added in place of a weight check | Return to the original bone count and fix the collapse weight |
| The pose sags within ten frames | The armature was not locked before performance | Lock the static armature, then run a ten-frame standing test |
| Skin tears during rotation | Pinching at one joint was never checked on its own | Find the first pinched joint and change only that weight |
| A colleague has a different weight version | The hand-off kept the final render but no version or armature still | Add the version, armature still and ten-frame test |

## Acceptance checklist

- [ ] Shoulder, elbow and knee reach limits; 3 frames show no collapse
- [ ] Collapse is fixed in weights with 0 added bones
- [ ] 10 standing frames keep height; 3 steps show no locked joint
- [ ] 10 rotation frames show no tearing or pinching; 1 held pose has 0 drift over 10 frames
- [ ] Skeleton screenshot, weight version and 10-frame test are handed off together
- [ ] The next person reproduces from 1 version number; failures are archived with reasons.

## Reusable output

<a href="../../assets/templates/deep-rig-handoff-record.en.md" download>Download the rig hand-off record template (Markdown)</a> Page-specific fields: 1 extreme frame each for 3 joints, 1 weight-group edit, 10 standing and 10 rotation frames, 3-step pinch check, drift over 10 held frames, and 1 weight version number. Record only observable facts, not "smooth" or "off".

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.



<figure class="article-photo" data-media-id="photo-animation-gait-laboratory" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-gait-laboratory-400.webp 640w, /assets/media/derived/photo-animation-gait-laboratory-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-gait-laboratory-800.webp" alt="Licensed stock context photo related to Rig handoff: from movable to deliverable (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Rig handoff: from movable to deliverable. <span class="media-credit">Photo: D. Gordon E. Robertson · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-6-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-6-800.webp" alt="Licensed stock context photo related to Rig handoff: from movable to deliverable (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Rig handoff: from movable to deliverable. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Scene stitch: transition, insert, board](https://story.tvcn.org/en/article/deep-scene-stitch/) upstream, [DIT and Data Handoff: The First Handoff from Set to Post](https://post.tvcn.org/en/article/dit-data-handoff/) downstream and [Loop design: walk, run and breathing](https://animation.tvcn.org/en/article/deep-loop-cycle-design/) sideways.

## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

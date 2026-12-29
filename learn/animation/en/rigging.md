---
id: animation.3d.rigging.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.3d.rigging
translation_status: ai_edited
title: 'Rigging: Make the Joints Turn'
summary: Rigging makes joints turn correctly before skin looks good; if the joint
 fails, weights cannot save it.
slug: rigging
aliases:
- rigging
canonical_site: animation
canonical_path: /en/article/rigging/
status: published
diagram: /images/diagrams/en/rigging.svg
diagram_alt: 'Structure diagram for Rigging: Make the Joints Turn.'
diagram_caption: 'The diagram lays out Rigging: Make the Joints Turn as a working sequence: first, Rotate shoulder, elbow, and knee, ten frames each; next, If the mesh collapses, fix weights before adding bones.'
difficulty: beginner
stage: field-note
format: handbook
deep_minutes: 8
depth: deep
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.2d.run-cycle, animation.stop-motion.stop-motion, formats.documentary.documentary-template]
sources:
- S62
- S59
test_context: 'Review setup: Windows 11; public Blender 4.x / After Effects 2025 workflows;
 not every version behaves the same.'
known_failures: 'Known failures: plugin/version gaps break rigs or renders; font and
 asset licenses need separate checks.'
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>A rig must first do three things: elbows and knees bend one way, shoulders lift, head turns. Limit each joint and test weights before adding dozens of controls.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="rigging-core">
 <img src="/images/diagrams/en/rigging.svg" alt="Structure diagram for Rigging: Make the Joints Turn.">
 <figcaption>The diagram lays out Rigging: Make the Joints Turn as a working sequence: first, Rotate shoulder, elbow, and knee, ten frames each; next, If the mesh collapses, fix weights before adding bones.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-rig-handoff-core">
 <img src="/images/diagrams/en/deep-rig-handoff.svg" width="1280" height="720" alt="Comparison diagram of Rigging: Make the Joints Turn and Rig handoff: from movable to deliverable.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/deep-rig-handoff/">Rig handoff: from movable to deliverable</a>: see how a rig handoff turns "pullable" into "handover-ready", then verify here that your joints turn correctly first; fine weights are useless if the joint will not turn.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The motion fix
<p><strong>Rigging makes joints turn correctly before skin looks good; if the joint fails, weights cannot save it.</strong></p>

## The joint turns, the weights do not tear

<p>Test extreme poses: arms overhead, deep squat, turn. Check armpits, knees and hips for tearing. Fix weights first, not with corrective shapes.</p>

## Scope and limits

<p>Complexity is not professionalism. A simple skeleton that survives the shots beats a feature-rich rig that breaks every time.</p>
<ul><li>Do not add bones to fix collapse; wrong weights get messier with more bones</li></ul>

## How to do it

<ol><li>Rotate shoulder, elbow, and knee, ten frames each.</li><li>If the mesh collapses, fix weights before adding bones.</li><li>Only animate after all three joints reach their limits.</li></ol>

## Worked example

Set-up: Rotate shoulder, elbow and knee for 10 frames each (30 frames total), fix any collapse with 1 weight set and no new bones, and keep 1 rig version.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Rotate 3 joints — shoulder, elbow and knee — for 10 frames each | 3 joints give 30 frames and each reaches 1 limit |
| 2 | Fix collapse with 1 weight set only, add 0 bones | 0 new bones appear and the collapse clears after 1 weight set |
| 3 | Replay 30 frames and find 1 first pinching frame | 30 frames show 0 tears and the pinch is locatable to 1 frame |
| 4 | Keep 1 rig version and hand it to 1 animator to open | They retrieve the same 3 joints from 1 version number |

What goes wrong: If step 2 adds 2 bones to cover the collapse, 30 frames reveal a new pinch. Remove the 2 bones, change 1 weight set and replay 30 frames.

## Reusable output

<a href="../../assets/templates/rigging-record.en.md" download>Download the Rigging: Make the Joints Turn work record (Markdown)</a>

## Check

<ul><li>Shoulder, elbow, and knee reach their limits without mesh collapse.</li><li>Collapse was fixed with weights, not covered by extra bones.</li><li>Ten-frame rotation playback shows no tearing or pinching.</li></ul>

## Deep dive
<p><strong>About 8 minutes.</strong> This section does not repeat the method above. It adds three things: two conditions, a counterexample and a reusable model, so you can decide when to change the method.</p>
### Condition A: simple character, few controls
<p>A simple character does not need a full facial rig; do four body points first: centre of gravity, feet, hands and head. The centre decides which way the body falls, feet decide contact, hands decide grip, head decides looking. With four points moving, the character can play most shots.</p><p>Fewer controls make animators more willing to use them. Give every control a clear name and colour, not the default; default names mean nothing at handoff. Even a simple rig gets a limit test: rotate every joint to maximum and check for intersections.</p>
### Condition B: complex character or face
<p>A complex character layers controls: body, fingers, face, cloth and props each on a layer; do not crowd every control into one panel. Animators need fast finding, not total visibility. Expose five to eight common controls per layer and hide the rest in a secondary panel.</p><p>Facial rigging starts with an expression range sheet: what this character can and cannot do; what it cannot do is solved by animation, texture or camera, not forced into the rig. A rig is not better when it has more; it is better when it is more predictable.</p>
### Counterexample: every control on one layer
<p>Every control sits on one panel: thirty fingers, sixty face, twenty body. The animator spends minutes finding one finger; after three days they use the face instead of the fingers, and the character forgets how to hold things.</p><p>The fix is not deleting controls; group them: common, secondary, debug; the common group holds eight. Grouping is not convenience; it puts attention on performance instead of button hunting.</p>
### Reusable model
<p><strong>Control map → limit test → naming → handoff.</strong> Draw the map, run the limit test, standardise names, write the handoff note. With all four, the rig is an asset, not one person's memory.</p><p>At handoff, have another animator do three actions without the note: grab, walk, look. If they cannot, the rig or naming has a problem. A rig is not for you; it is for the next person.</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-quantic-dream-mocap-studio-david-cage" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-400.webp 640w, /assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-quantic-dream-mocap-studio-david-cage-800.webp" alt="Licensed stock context photo related to Rigging: Make the Joints Turn (not a test of this page)" width="1280" height="858" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Rigging: Make the Joints Turn. <span class="media-credit">Photo: FR · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "The joint turns, the weights do not tear" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->

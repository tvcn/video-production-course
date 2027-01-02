---
id: animation.template.template-rig-checklist.en
site: animation
type: template
lang: en
route_role: core
translation_key: animation.template.template-rig-checklist
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "Rig handoff checklist: a 3-bone-chain test template"
summary: "A one-page character rig handoff sheet: confirm a rig with three bone chains, five test poses and one restart recheck."
slug: template-rig-checklist
aliases: [template-rig-checklist]
canonical_site: animation
canonical_path: /en/article/template-rig-checklist/
status: published
difficulty: intermediate
stage: animation
format: checklist
diagram: /images/diagrams/en/cr-template-rig-checklist-en.svg
diagram_alt: "Four-step check diagram for Rig handoff checklist: a 3-bone-chain test template"
diagram_caption: 'The diagram lays out Rig handoff checklist: a 3-bone-chain test template as a working sequence: first, Record character name, version and the three bone-chain names, marking the root control of each; next, Pose all five test poses, logging one check area and any mesh clipping per pose.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>Task: before handing a character rig to an animator, record three bone chains, five test poses and one reopen-the-project recheck on a single sheet so broken controls surface before handoff.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="template-rig-checklist-core">
 <img src="/images/diagrams/en/cr-template-rig-checklist-en.svg" width="1280" height="720" alt="Four-step check diagram for Rig handoff checklist: a 3-bone-chain test template">
 <figcaption>The diagram lays out Rig handoff checklist: a 3-bone-chain test template as a working sequence: first, Record character name, version and the three bone-chain names, marking the root control of each; next, Pose all five test poses, logging one check area and any mesh clipping per pose.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-template-rig-checklist-deep-check">
 <img src="/images/diagrams/en/animation-template-rig-checklist-check-en.svg" width="1280" height="720" alt="Rig handoff checklist: a 3-bone-chain test template three-step field check diagram">
</figure>

## The animation answer
<p><strong>test each of three bone chains once and cover five poses: arm raise, squat, head turn, finger curl and prop grab; sign the sheet only after every test passes.</strong></p>

## Scope and limits

<ul><li>Cloth or hair dynamics simulation</li><li>Live multi-person facial capture rigs</li></ul>

## How to do it

<ol><li>Record character name, version and the three bone-chain names, marking the root control of each.</li><li>Pose all five test poses, logging one check area and any mesh clipping per pose.</li><li>Save, reopen the project and drive each chain once to confirm controller weights survived.</li><li>List failures for fixing, retest after repair and sign, attaching one contact sheet of the five poses.</li></ol>

## Worked example

Set-up: one character, 3 bone chains, 5 poses. Recalc: 3 chains x 1 reopen test = 3 rechecks; 5 poses x 2 check cells (motion and clipping) = 10 cells; handout is 1 sheet plus 1 contact sheet, 2 items. Retest: after reopening, all 3 root controls select correctly.

## Failure and fix

- Symptom: Controls fail after reopening; Cause: Script was not packed with the project; Fix: Embed the script and save again.
- Symptom: Knees flip outward in the squat; Cause: Pole vector target is missing; Fix: Add one knee pole target and retest.
- Symptom: Contact sheet misses a pose; Cause: Only 4 poses were captured; Fix: Add pose 5 before signing.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Header lists character, version and 3 bone chains | Pass / fail, with date |
| Check 2 | All 5 test poses are captured with check areas noted | Pass / fail, with date |
| Check 3 | Motion and clipping cells are filled for each pose | Pass / fail, with date |
| Check 4 | All 3 chains pass once after a project reopen | Pass / fail, with date |
| Check 5 | Failures carry fix notes and retest dates | Pass / fail, with date |
| Check 6 | One sheet and one five-pose contact sheet are present | Pass / fail, with date |

## Same-site next reads

<a href="../template-mg-storyboard/">Motion-graphics storyboard: a 3-scene, 4-layer template</a> · <a href="../history-cel-to-digital/">From cel to digital paint: 3 shifts in animation production</a>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

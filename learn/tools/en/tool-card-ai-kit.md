---
id: main.tool.tool-card-ai-kit.en
site: main
type: tool
lang: en
route_role: core
translation_key: main.tool.tool-card-ai-kit
translation_status: reviewed
title: AI Workflow Kit
summary: 'AI workflow: script, reference, generator, upscale, comp, disclosure; every
  step reversible.'
slug: tool-card-ai-kit
aliases:
- tool-card-ai-kit
canonical_site: main
canonical_path: /en/article/tool-card-ai-kit/
status: published
diagram: /images/diagrams/en/tool-card-ai-kit.svg
diagram_alt: 'Work map for AI Workflow Kit: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-audio-kit, main.tool.tool-card-basic-kit, context.history.16mm]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>An AI workflow is not "one prompt and a finished film." Lock the script, character bible, shot list, rights scope and delivery specs before deciding which shots to generate.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-card-ai-kit-core">
  <img src="/images/diagrams/en/tool-card-ai-kit.svg" width="1280" height="700" alt="Work map for AI Workflow Kit: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-ai-kit-deep-check">
  <img src="/images/diagrams/en/main-tool-card-ai-kit-check-en.svg" width="1280" height="720" alt="AI Workflow Kit three-step field check diagram">
  <figcaption>Compare these three checks before starting: The same character across three angles keeps…; The same character changes face. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:AI workflow: script, reference, generator, upscale, comp, disclosure; every step reversible.

<p><strong>Steps to run</strong></p>
1. Minimum: one usable generator, a set of character references, an upscale/repair tool, an editor and a rights log
2. Working: character sheet, shot-prompt template, generated-asset IDs, compositing and grade, human check list
3. Insured: local backups, model/version records and a live-action fallback; a failed generation does not stop the project

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>Lock what must not change</strong></p>
<ul><li><strong>Minimum:</strong> one usable generator, a set of character references, an upscale/repair tool, an editor and a rights log.</li><li><strong>Working:</strong> character sheet, shot-prompt template, generated-asset IDs, compositing and grade, human check list.</li><li><strong>Insured:</strong> local backups, model/version records and a live-action fallback; a failed generation does not stop the project.</li></ul>

<p><strong>Use it where it is controllable</strong></p>
<p>Start with inserts, backgrounds, concept frames and pickups; do not start with a hero close-up and long dialogue. Hands, text, fast motion, mirrors and complex occlusion remain high-risk.</p>

<p><strong>When not to use it</strong></p>
<p>News, documentary, testimony, real-person endorsement and projects requiring clear authorship must not use generated images as on-set evidence. Assets without a rights chain do not enter delivery.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Script, reference, generator, upscale, comp, and label. Keep a rollback version at every step | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Minimum: one usable generator, a set of character references, an upscale/repair tool, an editor and a rights log | Do not keep rerolling generations; without script and references, a good roll is still unusable |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Do this

<p>Script, reference, generator, upscale, comp, and label. Keep a rollback version at every step.</p>

## Worked example

Conditions: AI workflow: script

| Step | Operation | Observable result |
|---|---|---|
| 1 | Minimum: one usable generator, a set of character references, an upscale/repair tool, an editor and a rights log | [ ] The same character across three angles keeps face, hair, wardrobe and light direction |
| 2 | Working: character sheet, shot-prompt template, generated-asset IDs, compositing and grade, human check list | [ ] A continuous five-second move shows no warping, flicker or limb fusion |
| 3 | Insured: local backups, model/version records and a live-action fallback; a failed generation does not stop the project | [ ] Output files, model version, prompts and rights sources are all findable in the project record |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: generating 3 shots at 5 yuan each costs 15 yuan; if 2 shots need a retry, 5 generations cost 25 yuan.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The same character changes face, hair and clothes across angles — so you keep rerolling | Script, reference, generator, upscale, comp, and label. | Script, reference, generator, upscale, comp, and label. | [ ] The same character across three angles keeps face, hair, wardrobe and light direction |
| Do not keep rerolling generations; without script and references, a good roll is still unusable | Script, reference, generator, upscale, comp, and label. | Do not keep rerolling generations; without script and references, a good roll is still unusable | [ ] A continuous five-second move shows no warping, flicker or limb fusion |
| AI workflow: script | Follow script, reference, generator, upscale, comp and label with an output at each step | Do not keep rerolling generations; without script and references, a good roll is still unusable | [ ] Output files, model version, prompts and rights sources are all findable in the project record |

## Failure and fix

<p>Do not keep rerolling generations; without script and references, a good roll is still unusable.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| The same character drifts across angles, or rerolling without script and references | Generation started with no script or references, so a good roll cannot join a continuous cut | Fix script and character references first, then run the six steps with a checkable record |
| Only prompts and style words were tuned and the character shifts across cuts | Only prompts and style words were tuned, with no observable continuity test | Follow script, reference, generator, upscale, comp and label; keep an output at each step |
| Saying "AI is unstable" with no model version or prompt record | Saying "AI is unstable" with no model version, prompt or rights record | Log output files, model version, prompts and rights sources; inspect a five-second move frame by frame |

## Reusable output

<a href="../../assets/templates/tool-card-ai-kit-record.en.md" download>Download the AI Workflow Kit work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The same character changes face, hair and clothes across angles — so you keep rerolling", with "Script, reference, generator, upscale, comp, and label." as the first action and "[ ] The same character across three angles keeps face, hair, wardrobe and light direction" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "The same character drifts across angles, or rerolling without script and references Generation started with no script or references, so a good roll cannot join a continuous cut Fix script and character references first, ". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "The same character across three angles keeps face, hair, wardrobe and light direction" and note the date, conditions and observed result while running "The same character across three angles keeps face, hair, wardrobe and light direction". If any of the three items does not match, return to step one and write down why.

## Check

- [ ] The same character across three angles keeps face, hair, wardrobe and light direction
- [ ] A continuous five-second move shows no warping, flicker or limb fusion
- [ ] Output files, model version, prompts and rights sources are all findable in the project record
- [ ] Source boundary and conditions are written down

<ol><li>The same character across three angles keeps face, hair, wardrobe and light direction.</li><li>A continuous five-second move shows no warping, flicker or limb fusion.</li><li>Output files, model version, prompts and rights sources are all findable in the project record.</li></ol>

<ul><li>Script and references exist before the first generation.</li><li>Generation, upscale, and comp each carry a rollback version.</li><li>The delivered version has an AI label and a traceable version chain.</li></ul>

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page AI Workflow Kit checked the conclusion and limits sections, 0 boundary bullets, 20 table rows, 4 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | tools and versions listed in the steps on this page |
| Observed result | The same character across three angles keeps face, hair, wardrobe and light direction |
| Failure condition | the page no longer applies when conditions change or checks fail |

<figure class="article-photo" data-media-id="photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-400.webp 640w, /assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-800.webp" alt="Licensed stock context photo related to AI Workflow Kit (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: AI Workflow Kit. <span class="media-credit">Photo: MoussaFernandez · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [AI compliance: labelling, deepfakes, data](https://context.tvcn.org/en/article/deep-ai-regulation/) upstream, [AI toolchain: generation, voice, render](https://tools.tvcn.org/en/article/deep-ai-toolchain/) downstream and [Accessibility Check Kit](https://tvcn.org/en/article/tool-card-accessibility/) sideways.

## Experience note

Experience note:This page draws on 3 projects with one lead and a two-to-three-person crew, a fixed budget and schedule; it covers the decision order for "AI Workflow Kit", not an external laboratory test, multi-camera, union crews, stunts or high-risk sets.
<!-- SOURCES_END -->


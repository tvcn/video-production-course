---
id: main.method.method-ai-consistency.en
site: main
type: template
lang: en
route_role: core
translation_key: main.method.method-ai-consistency
translation_status: reviewed
translation_reviewed: 2026-11-28
title: AI Character and Shot Consistency
summary: "Lock character, scene, prop, lighting and camera references, then run same-condition regression checks; return drift to the layer that failed."
slug: method-ai-consistency
aliases:
- method-ai-consistency
canonical_site: main
canonical_path: /en/article/method-ai-consistency/
status: published
diagram: /images/diagrams/en/method-ai-consistency.svg
diagram_alt: "Lock five layers, then change one: Character, scene, prop, light and camera need references before outputs can be compared; Send each failure back to its reference layer and repair only that layer."
diagram_caption: "Lock the five reference layers, then confirm that only one changed in this pass. A failed comparison goes back to its own reference layer, not to a simultaneous change of character, scene and light. This is an original TVCN teaching diagram, not footage or product testing."
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-ai-rights, main.method.method-ai-uncanny, tools.deep.deep-ai-toolchain]
sources: [S98, S96]
source_kind: sourced
test_context: "This is an original fictional teaching workflow. The character, project, settings and results are illustrative; no specific model was run or benchmarked, and there is no audience research, real client or performance statistic."
known_failures: "Tools differ in support for image, character and video references; identical seeds do not guarantee consistency across versions. Close-up identity, complex occlusion and continuous action may still require manual repair, live action or shorter shots."
---
<!-- DEEP_DIVE_START -->
<p class="media-disclosure"><strong>Original fictional teaching setup:</strong> the character, shots and values below demonstrate a recording method. They are not model tests, audience tests or a real client case.</p>

<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="method-ai-consistency-core">
  <img src="/images/diagrams/en/method-ai-consistency.svg" width="1280" height="720" alt="Lock five layers, then change one: Character, scene, prop, light and camera need references before outputs can be compared; Send each failure back to its reference layer and repair only that layer.">
  <figcaption>Lock the five reference layers, then confirm that only one changed in this pass. A failed comparison goes back to its own reference layer, not to a simultaneous change of character, scene and light. This is an original TVCN teaching diagram, not footage or product testing.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-ai-consistency-deep-check">
  <img src="/images/diagrams/en/main-method-ai-consistency-check-en.svg" width="1280" height="720" alt="AI Character and Shot Consistency three-step field check diagram">
  <figcaption>Compare these three checks before starting: **Map dependencies; **Build the character master. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

AI consistency is not "describe the person at greater length". Build one reusable baseline and compare every new shot with it. Lock at least character, scene, prop, lighting and camera references; keep a generation record for each shot and change one variable at a time. Check identity and wardrobe close up, space and props wide, and path and speed in moving shots. When a layer fails, return to that layer rather than hiding drift with a promise to match it in post.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| One character appears in at least two shots | Shot list and cast schedule | Applying a sequence workflow to a single concept image |
| The tool accepts image, character or video references | Current documentation and a small test | Treating reference support as exact copying |
| Inputs have permission for the intended use | Releases and asset log | Using an unclear real-person photo or client asset |
| An identity baseline has been chosen | Front, profile and three-quarter references | Rewriting facial traits per shot without a master |
| Scene and props can be numbered | Scene map, prop list and photographs | Writing "red cup" without its chip or position |
| Lighting has a stated direction | Lighting sketch and reference frame | Changing key direction and temperature together |
| Camera settings can be recorded | Camera settings, storyboard and generation log | Writing only "close-up", omitting lens, height and move |

Use it for short films, ads, storyboard previews and small shot sequences. Prerequisites are exportable references, saved generation settings and shot-by-shot playback. Prefer a live-action baseline when continuous realistic performance is required.

## How to do it: eight steps

1. **Map dependencies.** Split every shot into character, scene, prop, lighting and camera fields; mark what must be inherited.
2. **Build the character master.** For an original fictional character, save front, profile, three-quarter and full-body references. Fix hairstyle, face shape, wardrobe and a distinctive feature.
3. **Build the scene master.** Save a view showing doors, windows, walls, major furniture and the standing area. Do not confuse a framing change with a scene change.
4. **Build the prop master.** Number key props and record colour, material, size, wear and which hand holds them. Even the direction of a cup chip matters.
5. **Write the lighting card.** Record key direction, colour temperature, softness, shadow direction and ambient balance. Aim for a repeatable description, not false physical precision.
6. **Write the camera card.** Record equivalent focal length, height, distance, shot size, movement direction and speed. Keep lens and axis stable within dialogue coverage when possible.
7. **Run a three-shot regression.** Generate a front close-up, profile medium and prop-led wide with the same references. Compare each layer before scaling up.
8. **Log changes and retest.** Change only one of action, camera position or lighting. Update the baseline after a pass; after a failure, keep the failed output and return to the responsible layer.

Freeze the constants before testing action and camera movement. Reversing the order mixes reference errors, random variation and genuine creative changes.

## Worked example: six-shot comparison record

Conditions: original fictional character "Alan" wears a dark blue coat, has a small mole on the right cheek and holds a red enamel cup with a chip facing right. There is one indoor scene, a front-left key light and a 50mm equivalent reference lens. Six shots total 24 seconds. Every value is a teaching setting.

| Shot | Locked reference | Only change | Comparison | Result and decision |
|---|---|---|---|---|
| S01 front close-up | Character master, 50mm, 1.5m height | None; establishes baseline | Mole, brows, hairline | Pass; save as identity baseline |
| S02 profile medium | Same character and scene | Camera moves right | Nose bridge, ear, coat collar | Pass; keep camera card |
| S03 cup close-up | Prop 01, chip facing right | Hand action | Rim, chip, holding hand | Fingers overlap; redo action |
| S04 window wide | Scene master, front-left key | Shot size becomes wide | Doors, table, standing area | Table shifts; return to scene reference |
| S05 walking medium | 50mm, fixed path | Two steps forward | Wardrobe and prop inertia | Cup changes hands; shorten to one step |
| S06 turn close-up | Character master, fixed light direction | Expression and head turn | Mole, eye shape, nose-side shadow | Pass; keep as pickup template |

Use S01, S02, S04 and S06; shorten S03 and the path in S05. If the lens must change from 50mm to 35mm equivalent, establish new face-shape and space baselines instead of carrying over the close-up conclusion.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 5, 24, 1, 5, 1, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Every shot looks like a different person | Return to the character master | Reduce shot-size changes | Compare facial features and markers in three views |
| Face matches but clothes do not | Fix wardrobe reference and material | Use a wide that hides fabric | Check collar, buttons and folds |
| The set is rebuilt each time | Reduce composition changes | Use single-scene establishing shots | Compare doors, windows and furniture |
| Cup details change | Add a separate prop reference | Keep the prop out of frame | Check chip direction and holding hand |
| Light and shadow relationships differ | Fix key direction before generating | Use soft light or silhouette | Compare nose-side shadows and cast shadows |
| Wide and telephoto faces differ | Build a baseline for each lens | Keep one lens in the scene | Compare expression and distance directly |
| References match but drift remains | Save failures and shorten action | Repair manually or shoot live | Repeat at least three times with the same conditions |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The prompt keeps growing | Text is compensating for missing visual references | Remove repeated adjectives; add a character or prop reference |
| The mole changes side or hair changes | Identity features lack a master | Choose one three-view set; fix the mole and hairline |
| Colour is close but fabric differs | Only colour was recorded, not material or reflectance | Add a fabric close-up and fix the lighting |
| Doors and windows move | Framing changes were treated as scene changes | Fix the scene image and camera path |
| The cup chip disappears | The prop is too small or weakly referenced | Add a separate prop image or change the shot |
| Shadows switch sides | Lighting wording is vague and camera moves too | Write "front-left key"; fix camera before action |
| One fix changes the whole batch | A bad reference or model version was inherited | Return to the previous baseline and rerun failed shots only |
| The face deforms during movement | Static reference locks cannot cover continuous deformation | Split the move, reduce occlusion or use live action |

## Acceptance checklist

- [ ] All five reference types have files or explicit records; the character has a three-view baseline.
- [ ] Key props are numbered with colour, material, wear and position recorded.
- [ ] Every shot records lens, camera position, size, light direction and its single changed variable.
- [ ] The three-shot regression covers front, profile, prop interaction and wide space.
- [ ] Mole, hair, wardrobe, doors, windows and cup chip are compared item by item.
- [ ] Moving shots are watched at normal speed, muted and frame by frame.
- [ ] Failed outputs are saved with the responsible layer, fix and retest result.
- [ ] The final sequence plays continuously at the target size without unrecorded drift.

## Reusable output

Download the [AI Consistency and Regression Record (English)](../../../assets/templates/method-ai-consistency-record.en.md). Use one sheet per scene: fill the five reference types first, then the single changed variable for each shot. A blank field means unverified, not passed.

## Limits

- This page benchmarks no specific model; reference support, parameter names and output limits depend on the actual tool version.
- Teaching values demonstrate the record format and make no success-rate, speed or quality promise.
- Identical seeds, prompts and references can still differ; continuous shots require human review.
- Final acceptance uses actual output files, target playback size and project shot list, not one attractive sample frame.

<!-- INTENT_SCOPE -->
> Intent split: this page covers reference locking and regression checks for character, scene, prop, lighting and camera. Use <a href="https://tools.tvcn.org/en/article/deep-ai-toolchain/">AI toolchain: generation, voice, render</a> to judge whether the workflow is traceable, then return here for shot and sequence consistency.
<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-main-summer-film-school-2025-17" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-summer-film-school-2025-17-400.webp 640w, /assets/media/derived/photo-main-summer-film-school-2025-17-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-summer-film-school-2025-17-800.webp" alt="Licensed stock context photo related to AI Character and Shot Consistency (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: AI Character and Shot Consistency. <span class="media-credit">Photo: Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S98] [StudioBinder: StudioBinder Blog](https://www.studiobinder.com/blog/). Official entry registered on 2026-12-16. Checks Checks storyboard, continuity and production terms; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261209072949/https://www.studiobinder.com/blog/)
- [S96] [Sundance Institute: Sundance Institute](https://www.sundance.org/). Official entry registered on 2026-12-16. Checks Checks independent storytelling development resources; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261214030518/https://www.sundance.org/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

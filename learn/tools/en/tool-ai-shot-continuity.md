---
id: tools.template.tool-ai-shot-continuity.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-ai-shot-continuity
translation_status: ai_edited
title: "Shot continuity checklist template: live baseline vs AI regeneration"
summary: "Six continuity items: light direction and ratio, colour temperature, focal length and perspective, motion and axis, wardrobe and props, sound; fill the live baseline first, then pass each AI shot item by item."
slug: tool-ai-shot-continuity
aliases: [tool-ai-shot-continuity]
canonical_site: tools
canonical_path: /en/article/tool-ai-shot-continuity/
status: published
diagram: /images/diagrams/en/tool-ai-shot-continuity.svg
diagram_alt: Shot continuity checklist chart: live baseline and AI regeneration columns for six items.
diagram_caption: Fill the middle column before shooting and photograph it; every AI shot passes six items before entering the edit.
difficulty: intermediate
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-one-scene-night-lighting, formats.case.case-one-scene-night]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: keep live and locally generated shots from "jumping" when cut together. Take six continuity items, how to write each live baseline, how to check regenerated shots, and a filled example.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-ai-shot-continuity-core-en">
 <img src="/images/diagrams/en/tool-ai-shot-continuity.svg" width="1280" height="720" alt="Shot continuity checklist: six items — light direction and ratio, colour temperature, focal length and perspective, motion and axis, wardrobe and props, sound — with live baseline and AI check columns.">
 <figcaption>Fill the middle column before shooting and photograph it; every AI shot passes six items before entering the edit.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Continuity is not "looks similar", but six writable parameters: **light direction and ratio, colour temperature and tone, focal length and perspective, motion and axis, wardrobe and props, sound**. Record the live baseline before shooting; check each generated shot item by item; failing shots are regenerated or shot live.

## Template: six-item checklist

| Item | Live baseline (fill first) | AI / regenerate check |
| --- | --- | --- |
| Light direction and ratio | Key 45° front-left, ratio about 3:1 | Generated background matches key; add contact shadow |
| Colour temperature | 3200K warm, shadows slightly cyan | One white balance, no per-shot jumps |
| Focal length and perspective | 50mm medium, eye level | State focal length and camera height; avoid wide distortion |
| Motion and axis | Talent moves left to right, axis on the left | Keep the same screen direction |
| Wardrobe and props | Blue coat, wooden table, white cup | Reference image locks colours and prop positions |
| Sound | Live ambience, clear dialogue | Matching room tone on AI shots, no new sources |

| Shot | Light and ratio | Colour | Focal | Axis | Result |
| --- | --- | --- | --- | --- | --- |
| S03 live | 45° front-left, 3:1 | 3200K | 50mm eye level | left to right | Baseline |
| S08 AI | Prompt says "front-left" | Graded to 3200K | Prompt "50mm, eye level" | left to right | Pass |
| S09 AI | Generated front-right light | Cool 4000K | 35mm too wide | Reversed | Fail; rewrite prompt and regenerate twice |

1. **Fill the baseline at the first take.** On the first live shot of each scene, photograph and note light direction, colour temperature, focal length, axis and props.
2. **Generate with the sheet in hand.** Write each prompt against the baseline column; anything you cannot state, test before locking.
3. **Tick after compositing.** Put live and AI shots side by side in the editor, check the six items, add contact shadow or rim light where needed.
4. **Handle failures.** Regenerate the same shot at most 2 times; if it still fails, shoot live or replace it with an insert that does not depend on continuity.

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Cut "jumps" | Light direction or colour temperature mismatch | Grade to the baseline or add rim light and contact shadow |
| Character moves the wrong way | Screen direction missing from prompt | Add "moving left to right" and regenerate with the same seed |
| Wide distortion does not match | Focal length not stated | Specify 50mm eye level and avoid "wide angle" |
| Prop colour changed | No reference image | Upload reference or grade that area locally |
| Sound gives it away | AI shot carries new sound sources | Cover with the live ambience bed and delete extra effects |

## Checklist

- [ ] Baseline for each scene filled in all six items and photographed.
- [ ] Every AI shot ticked item by item with a named reviewer.
- [ ] Failing shots have a regeneration or switch-to-live record.
- [ ] Three adjacent-shot pairs spot-checked for jumps across the film.

- This is a template; it cannot promise any model generates in one pass. Regeneration counts belong in the schedule sheet at /en/article/tool-ai-budget-time/.
- Shots with frontal faces should be shot live; never present generated results as live footage.

A continuity sheet is more than a wardrobe colour note; it should let you reproduce the same scene during pickups or regeneration. The three most-missed fields are light direction, prop position and character state.

| Field | What to record | Failure if omitted | Use before regenerating |
| --- | --- | --- | --- |
| Light and colour temperature | Which side the key hits, warm or cool, where shadows fall | Bright and dark sides of the face flip between shots | Put key side into the prompt; keep references with the same light direction |
| Prop position | Whether cup, book or door sign sits left or right and what covers it | Cup is in the left hand in one shot and the right in the next | Shoot front and reverse prop references; reshoot hands if needed |
| Character state | Wardrobe, hair, whether holding something, emotional level | Collar, cuff or mood changes mid-scene | Check a look card and a do-not-change list shot by shot |

**Method:** keep three thumbnails per shot — first frame, last frame and reference image — named with the shot ID. Before generating or shooting, compare with the previous shot's last frame rather than memory. **Fix on failure:** if only background or edges drift, try a crop or subtle grade; if wardrobe, hand prop or key direction changed, do not force it in post — regenerate or pick up one shot and note the cause in the continuity sheet so the next shot avoids it.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Hugging Face Diffusers documentation](https://huggingface.co/docs/diffusers/index) — checked 2026-12-27. Supports the model limits for image-to-image and continuity control statements in "Shot continuity checklist template: live baseline vs AI regeneration"; follow the current official page for exact terms and values.
- [2. Wan2.1 official repository (local models and licences)](https://github.com/Wan-Video/Wan2.1) — official public page

<!-- SOURCES_END -->

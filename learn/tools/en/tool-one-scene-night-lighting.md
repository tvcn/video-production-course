---
id: tools.template.tool-one-scene-night-lighting.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-one-scene-night-lighting
translation_status: ai_edited
title: "Night-scene lighting sheet template: live settings next to prompt wording"
summary: "Five positions — key, rim, ambient, ratio and shadow, colour balance — each with a live example and matching prompt wording; fill the sheet before shooting and compare item by item after generation."
slug: tool-one-scene-night-lighting
aliases: [tool-one-scene-night-lighting]
canonical_site: tools
canonical_path: /en/article/tool-one-scene-night-lighting/
status: published
diagram: /images/diagrams/en/tool-one-scene-night-lighting.svg
diagram_alt: Night-scene lighting sheet chart: key, rim, ambient, ratio and shadow, colour balance with live settings and prompt wording.
diagram_caption: Fill live settings into the call sheet first; after generation compare item by item, then rewrite the prompt or shoot live.
difficulty: intermediate
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-shot-continuity, formats.case.case-one-scene-night]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["script", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: write a lighting sheet for a night scene so the live unit and local generation use the same light. Take a five-row position table, live examples, prompt wording and a check method.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-one-scene-night-lighting-core-en">
 <img src="/images/diagrams/en/tool-one-scene-night-lighting.svg" width="1280" height="720" alt="Five-position night lighting sheet: key, rim, ambient, ratio and shadow, colour balance, with live settings and prompt wording.">
 <figcaption>Fill live settings into the call sheet first; after generation compare item by item, then rewrite the prompt or shoot live.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Whether a night scene "looks real" depends on three things agreeing: **key-light direction, lighting ratio and colour temperature**. Set a live baseline (for example key 3200K, 45° front-left, ratio 3:1), write the same meaning into the prompt, then compare item by item after generation; change the prompt or shoot live when they disagree.

## Template: five positions

| Position | Live example | Prompt wording |
| --- | --- | --- |
| Key | Softbox 3200K, 45° front-left, about 400 lux | warm key light from front-left, soft, 3200K |
| Rim | Small 5600K LED from back-right on the shoulder line | cool rim light from back-right outlining shoulders |
| Ambient | Distant street lamps and warm shop window for depth | distant street lamps and warm shop window bokeh |
| Ratio and shadow | Face ratio 3:1, soft shadows | soft shadows, 3:1 lighting ratio, no harsh flash look |
| Colour balance | White balance 3200K, shadows slightly cyan | cinematic teal shadows, warm highlights, consistent white balance |

| Shot | Key | Rim | Colour/ratio | Result |
| --- | --- | --- | --- | --- |
| 1 close-up | Softbox 3200K, 45° front-left | 5600K from back-right shoulder | 3200K, 3:1 | Pass |
| 2 back view | Streetlight practical from right | Light bounce fill | 3200K, 4:1 | Pass |
| 3 AI wide | Prompt: streetlight from right | Prompt: rim light | Prompt: 3200K, teal shadows | First run cool; passed after rewrite |

1. **Fill before shooting.** For each position write fixture, colour temperature, direction and ratio; photograph the setup.
2. **Light live first.** Set key and rim on the person, check the ratio on the monitor, then shoot the first take.
3. **Translate to prompt.** For AI wides, translate column three directly and add "no faces" to prevent identity drift.
4. **Compare after generation.** Check the five items against the live reference; grade first, rewrite the prompt if grading cannot fix it.

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Face grey or blown out | Key too close or ratio too high | Move key back and add diffusion; return ratio to 3:1 |
| Background and face temperatures clash | White balance set for practical lights | Set white balance to the 3200K key and keep warm background depth |
| AI image looks like a flash photo | Prompt contains harsh or flash wording | Add soft shadows, no harsh flash look |
| Heavy night noise | ISO pushed to compensate for low light | Add a small practical and cap ISO |
| Rim on the wrong side | Direction missing from prompt | State back-right or back-left and fix the seed |

## Checklist

- [ ] All five positions have a live setting and matching prompt.
- [ ] White balance follows the key; ratio matches the mood.
- [ ] Live and AI images agree on key direction and colour temperature.
- [ ] Rim direction is consistent across the three shot types.
- [ ] Lighting sheet and setup photo archived for reshoots.

- Settings here are teaching examples; calibrate on site with your own fixtures; electricity and working at height follow local safety rules and permits.
- Front-face close-ups are shot live; AI covers wides, backs and inserts only.

Night shooting is not about making the frame bright; it is about making the viewer believe the light comes from inside the scene. Take a three-shot alley scene: camera A holds a medium shot of the character, camera B follows the back walking toward a street lamp, camera C frames a shop-window insert.

| Shot | Key source | Fill | Must check |
| --- | --- | --- | --- |
| A medium | Street lamp or warm window as side-back light | Bounce 1 stop on the face, without a second hard shadow | Skin not green; catchlight in the eyes |
| B back walking | Street lamp as rim light | Light ground bounce, keep shadow detail | Light direction matches A; the lamp never flips sides |
| C window insert | Interior window light and street spill | No character needed | Colour temperature matches A and B; highlights not clipped |

**What fails and how to fix it:** when a cool street lamp mixes with warm interior light, choose one base colour temperature and let the other act as an accent. If the fill makes the face look theatrical, bounce it off the ceiling or a pale wall instead of aiming it straight at the subject. Do not open ISO to maximum first: lock the shutter (for example 1/50s), open the aperture and add light, then raise ISO and check noise at 100% on playback.

**Acceptance:** across all three shots, face brightness and lamp direction do not jump; shadows keep detail without extreme lifting in post; before the next take, review the previous shot to confirm light position and colour temperature have not drifted.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [ARRI: Lighting official resources](https://www.arri.com/en/lighting) — checked 2026-12-27. Supports the fixtures, colour temperature and power limits for night lighting statements in "Night-scene lighting sheet template: live settings next to prompt wording"; follow the current official page for exact terms and values.
- [S-EXT2] [ITU-R BT.2100: HDR television production and exchange](https://www.itu.int/rec/R-REC-BT.2100/en) — checked 2026-12-27. Supports the reference standards for low-light and HDR images statements in "Night-scene lighting sheet template: live settings next to prompt wording"; follow the current official page for exact terms and values.

<!-- SOURCES_END -->

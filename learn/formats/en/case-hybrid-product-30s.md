---
id: formats.case.case-hybrid-product-30s.en
site: formats
type: case
lang: en
route_role: core
translation_key: formats.case.case-hybrid-product-30s
translation_status: ai_edited
title: "Teaching debrief: 30-second product film with live subject and local AI backgrounds"
summary: "No studio and no model: 4 tabletop product shots live, 4 environment plates generated locally and composited; compares set building, talent and QA with an all-live plan and explains 2 reworked plates."
slug: case-hybrid-product-30s
aliases: [case-hybrid-product-30s]
canonical_site: formats
canonical_path: /en/article/case-hybrid-product-30s/
status: published
diagram: /images/diagrams/en/case-hybrid-product-30s.svg
diagram_alt: Three-stage comparison for the 30-second product film: set, talent and product, composite and QA, all-live plan versus hybrid plan.
diagram_caption: The hybrid plan trades set-building time for generation and composite QA time; it saves hours, not the checks.
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, FFmpeg]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-shot-continuity, tools.template.tool-ai-budget-time]
source_kind: sourced
content_type: case-study
formats: ["product-ecommerce"]
stages: ["initiation", "script", "storyboard", "keyframes", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>Task: shoot a 30-second e-commerce film for a small countertop appliance with no studio and no model. This teaching debrief compares "build a set and shoot live" with "live subject plus local AI backgrounds" on cost, hours and acceptance.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-hybrid-product-30s-core-en">
 <img src="/images/diagrams/en/case-hybrid-product-30s.svg" width="1280" height="720" alt="Three-stage comparison for the 30-second product film: set, talent and product, composite and QA, all-live plan versus hybrid plan.">
 <figcaption>The hybrid plan trades set-building time for generation and composite QA time; it saves hours, not the checks.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** A 30-second product film can be made with "tabletop live shooting plus local AI environment plates": shoot hands and product close-ups only, never a frontal face, then composite 4 locally generated backgrounds in the edit. It saves about 1 day compared with renting and building a set, but adds 2 hours of shot-by-shot checks on light direction, shadow and perspective. Teaching example with estimated prices.

## Two plans compared

| Stage | All-live plan | Hybrid plan (this case) |
| --- | --- | --- |
| Set | One studio day to build, roughly 3000 to 6000 yuan | 2 hours tabletop; 4 backgrounds generated locally, 0 API cost |
| Talent and product | A model needs likeness clearance and booking | Hands and product close-ups only, no frontal face |
| Composite and QA | Light controlled on set, one pass | Check light direction, contact shadow, perspective per shot; 2 of 4 plates redone |
| Total | about 1.5 days plus set cost | about 1 day including 2 hours of QA |

| Item | Time | Note |
| --- | --- | --- |
| Tabletop shoot | 2 hours | One table, two lights, one camera |
| Local background generation | 1.5 hours | 24GB VRAM, 12 runs for 4 usable plates |
| Composite and grade | 2 hours | 2 plates redone, contact shadows added |
| Subtitles and export | 1 hour | One 16:9 and one 9:16 version |
| Total | about 6.5 hours | One person can finish |

## How to composite in four steps

1. **Shoot live first.** Place the product on the table, key light 45° front-left, shoot 4 close-ups and keep a clean empty-table plate.
2. **Write background prompts.** Each says "no people, table height matches live plate, key from front-left, 4000K".
3. **Composite and align.** Key the product over the generated background, align perspective before lighting, add a contact shadow so the product sits on the surface.
4. **Accept and label.** Check shadow direction, table edge and reflections per shot; label AI-generated backgrounds in credits or description.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Product looks like it floats | No contact shadow or wrong shadow direction | Paint a contact shadow matching the key light |
| Table perspective mismatches | Generated camera height differs from live | State eye level and table height in prompt, or swap the plate |
| Product colour shifts | White balance not unified in composite | Grade plate to the live product's colour temperature |
| Two plates redone | Stray text or hands in background | Add "no text, no people" to prompt and inspect every plate |

## Checklist

- [ ] 4 live product shots finished and a clean table plate kept.
- [ ] 4 AI backgrounds each have a record card and prompt.
- [ ] Light direction, contact shadow and perspective checked per shot.
- [ ] Film and 9:16 vertical version pass subtitle and loudness checks.
- [ ] AI-generated background note appears in credits or description.

- Teaching example: price ranges and hours are estimates, not vendor quotes or client measurements.
- Product appearance must match the real item; do not write exaggerated efficacy claims; labelling and ad rules follow the platform.
- For the continuity sheet see /en/article/tool-ai-shot-continuity/; for the budget sheet see /en/article/tool-ai-budget-time/.

The baseline for a product film is that everything the viewer sees about the product must be true. A 30-second hybrid product film can hand backgrounds, mood and some inserts to AI, but these parts should stay live or use real material:

| Content | Can AI do it? | Why | How to verify |
| --- | --- | --- | --- |
| Pack copy, logo, ingredients or specs | No AI redraw | One wrong character becomes a false claim or infringement | Live close-ups; grade only, never repaint |
| Product colour and material | Careful | AI shifts shade, texture and reflections | Compare side by side with the real item; keep a colour reference |
| Hand action | Shoot live first | Finger count and grip easily fail | Check every finger and the logic of opening and closing |
| Background and bokeh | Yes, AI can | It carries no product facts | Match light direction to the live product and show no invented brands |

**Three things to confirm with the brand:** (1) AI backgrounds must not contain non-existent partner brands, certification marks or user testimonials; (2) “first”, “best” or “100%” claims need evidence and cannot be implied by pictures; (3) if the project requires it, state the AI scope clearly — background and inserts generated, product shot live. **On failure:** when colour temperature or light direction conflicts between the live product and the AI background, fix the background or regenerate it instead of pushing the product toward an untrue “brighter” colour; deliver the original live footage with the graded version for the client to compare.

<!-- SOURCES_START -->
## References and further reading

- [2. Wan2.1 official repository (Apache 2.0)](https://github.com/Wan-Video/Wan2.1) — official public page
- [3. FFmpeg official documentation (compositing and export)](https://ffmpeg.org/documentation.html) — official public page

<!-- SOURCES_END -->

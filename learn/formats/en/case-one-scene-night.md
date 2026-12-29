---
id: formats.case.case-one-scene-night.en
site: formats
type: case
lang: en
route_role: core
translation_key: formats.case.case-one-scene-night
translation_status: ai_edited
title: "Teaching debrief: one night scene across live, AI-generated and hybrid routes"
summary: "The same 4 night shots made three ways: 2 hours live, 18 local AI tries, hybrid backgrounds only; compare light, identity, sound, hours and cost, then split shots by role."
slug: case-one-scene-night
aliases: [case-one-scene-night]
canonical_site: formats
canonical_path: /en/article/case-one-scene-night/
status: published
diagram: /images/diagrams/en/case-one-scene-night.svg
diagram_alt: Three-route comparison for one night scene: live version, AI-only version, hybrid version, with practice and cost.
diagram_caption: The three routes do not replace one another; split shots by role: live people, generated background, continuity checked item by item.
difficulty: intermediate
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, CAC]
depth: deep
deep_minutes: 10
related: [main.path.path-local-ai-film, tools.template.tool-one-scene-night-lighting, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: case-study
formats: ["narrative-short"]
stages: ["initiation", "story", "script", "storyboard", "keyframes", "sound", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>Task: make the same 4-shot night scene three ways — live, local AI-generated and hybrid — and answer whether night scenes should be shot or generated. You get a shot-splitting table plus methods for night lighting and continuity checks.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-one-scene-night-core-en">
 <img src="/images/diagrams/en/case-one-scene-night.svg" width="1280" height="720" alt="Three routes for the same night scene: live with one practical and a bounce, AI-only with 4 generated shots, hybrid with live talent and AI background.">
 <figcaption>The three routes do not replace one another; split shots by role: live people, generated background, continuity checked item by item.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Do not hand a whole night scene to AI, and do not insist on shooting everything live. The steadiest route is hybrid: **shoot people close-ups and action live, generate wide views and street backgrounds locally**. The live version has real light direction but is limited by location and weather; the AI-only version saves the location but drifts faces and streetlight directions; the hybrid version combines both strengths in about 5 hours. Teaching example.

## Three routes compared

| Dimension | Live | AI only | Hybrid (recommended) |
| --- | --- | --- | --- |
| Method | One practical and a bounce, 4 shots on location | 4 shots from a local model, 18 tries | 3 live shots of people plus 1 AI night wide and street |
| Light direction | Real and natural | Streetlight direction changes every take | Prompt follows live baseline, controllable |
| Identity | Consistent | Visible face drift | People shot live, fully consistent |
| Hours and cost | 2 hours, location needed | 3 hours, 0 API cost, no location | about 5 hours including composite and checks |
| Sound | Location ambience usable | Must add ambience separately | Location ambience plus matching room tone on AI shots |

## Worked example: deciding the 4 shots

| Shot | Content | Choice | Reason |
| --- | --- | --- | --- |
| 1 | Lead at the alley mouth, close-up | Live | Face and expression must be real |
| 2 | Lead walking toward the streetlight, back view | Live | Action and axis need control |
| 3 | Wide street and buildings | Local AI | High angle unavailable; generate the wide |
| 4 | Reflective shop window insert | AI or live | Shoot live if time allows, otherwise AI fill |

1. **Set the baseline.** Live key at 3200K warm, white balance 3200K; record key direction and illuminance.
2. **Shoot people.** Finish the 3 close-up and back-view shots; keep a 30-second empty ambience plate for AI reference.
3. **Write prompts.** Use "warm street lamp from frame right, teal shadows, 3200K, no faces" and generate the wide.
4. **Composite and check.** Use the continuity sheet on light, colour temperature, perspective, axis and noise; grade when off.
5. **Finish sound.** Lay the same ambience bed under AI shots; check dialogue and music through the mix workflow.

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| AI-only faces change every shot | No locked reference or seed | Generate backs, hands or wides only; shoot people live |
| Streetlight jumps left and right | Prompt lacks light direction | State "streetlight from frame right" and fix the seed |
| Person looks pasted on | Edge light on talent ignores background | Add a bounce in the background direction or a rim light on the plate |
| Night footage too noisy | ISO pushed too far | Cap ISO and add a small soft practical |
| Ambience gives it away | AI shot carries extra sound sources | Cover with one live ambience bed; remove extra effects |

## Checklist

- [ ] All people shots are live; faces and expressions consistent.
- [ ] AI shots are wides, backs or inserts only, no frontal faces.
- [ ] Light, colour temperature, perspective, axis and noise pass per shot.
- [ ] One ambience bed; dialogue clear.
- [ ] End credit notes AI-generated shots.

- Teaching example: hours and try counts are demo settings, not field measurements.
- Safety first on night shoots: electricity, ladders and road filming follow local rules and location permits; never take risks for a shot.
- Lighting sheet: /en/article/tool-one-scene-night-lighting/; continuity sheet: /en/article/tool-ai-shot-continuity/.

Whether the night scene is live, AI or hybrid, the usual post problem is not brightness but three continuity lines: light direction, colour temperature and room tone.

| Continuity line | Live notes | AI or hybrid notes | Post check |
| --- | --- | --- | --- |
| Light direction | Note lamp, window and fill positions on set | Put key direction in the prompt; background and subject lit from the same side | Watch shots side by side; the bright side of the face must not flip |
| Colour temperature | Lock white balance or shoot a grey card | Do not let each generation pick a new tint | Match skin and street-lamp colour to one reference shot |
| Sound | Record 30 seconds of room tone separately | Layer matching ambience and reflection under AI shots | Room tone must not jump cleaner or louder at cuts |

**The hidden cost of hybrid:** pure AI shots save a location, but streetlights, signs and background walkers differ every generation, so you must keep one reference set and check continuity. Compositing live characters over an AI background needs matching edge light, depth of field and grain, which often takes longer than generation itself. **Choose by shot:** give close-ups and performance to live shooting, distant streets and unbuildable backgrounds to AI. If only one route fits the budget, pick live close-ups with recorded room tone, because audiences are least forgiving about the reality of a face. **Acceptance:** watch the cut in a dim room and notice any shot that suddenly becomes brighter or cleaner; fix continuity before adding music.

<!-- SOURCES_START -->
## References and further reading

- [2. Wan2.1 official repository (Apache 2.0)](https://github.com/Wan-Video/Wan2.1) — official public page
- [3. Cyberspace Administration of China et al., Measures for Labelling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — official public page

<!-- SOURCES_END -->

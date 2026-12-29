---
id: tools.template.tool-ai-hybrid-call-sheet.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-ai-hybrid-call-sheet
translation_status: ai_edited
title: "Live + AI hybrid call sheet template: one row says who does what and when"
summary: "A call sheet for hybrid jobs: add four columns to the time slot and live unit rows — post/AI in parallel, contains AI, reviewer, record card number — with a filled four-slot example."
slug: tool-ai-hybrid-call-sheet
aliases: [tool-ai-hybrid-call-sheet]
canonical_site: tools
canonical_path: /en/article/tool-ai-hybrid-call-sheet/
status: published
diagram: /images/diagrams/en/tool-ai-hybrid-call-sheet.svg
diagram_alt: Four-slot example of a live plus AI hybrid call sheet: slot, live unit, post and AI in parallel.
diagram_caption: The call sheet adds contains-AI, reviewer and record card number columns; no generated shot enters the edit without a card.
difficulty: beginner
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-budget-time, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: one call sheet that controls both the live unit and local AI post, so "waiting for generation" never stalls the set and unlogged AI shots never enter the film. Take the column table and a filled example.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-ai-hybrid-call-sheet-core-en">
 <img src="/images/diagrams/en/tool-ai-hybrid-call-sheet.svg" width="1280" height="720" alt="Four-slot example of a live plus AI hybrid call sheet: slot, live unit, post and AI in parallel.">
 <figcaption>The call sheet adds contains-AI, reviewer and record card number columns; no generated shot enters the edit without a card.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** The point of a hybrid call sheet is **traceable columns for AI shots**: contains AI, reviewer, record card number. No generated shot enters the edit without a card; before the live unit wraps, post hands over the day's candidates and reasons.

## Template columns

| Column | What to fill | Example |
| --- | --- | --- |
| Slot | Start and end time | 09:00–11:00 |
| Live unit | Camera, shot numbers, content | Product close-ups, shots 1–4 |
| Post / AI in parallel | Generation or sorting tasks for the day | Sort background plates; check light and colour temperature |
| Contains AI | Yes / no | Yes (shots 8–9) |
| Reviewer | Name | Wang |
| Record card no. | One per shot | REC-008, REC-009 |

| Slot | Live unit | Post / AI in parallel |
| --- | --- | --- |
| 09:00–11:00 | Product close-ups, 4 shots | Sort generated background plates; check light and colour temperature |
| 11:00–13:00 | Hands action, 3 shots | Offload morning footage; mark good takes and backups |
| 14:00–16:00 | Bounce-light inserts, 2 shots | Generate 2 insert candidates (shots 8–9) with record cards |
| 16:00–17:00 | Review footage; confirm next day list | 14 runs, 2 selects; file seeds and prompts |

## How to use it in four steps

1. **Fill the shot list before call.** Mark every shot live, AI insert or hybrid.
2. **Number AI shots.** Give each generated shot a record card number starting at REC-001 and write it in the matching slot.
3. **Check in hourly.** Live and post report progress; if generation stalls, switch that shot to live or change the plan immediately.
4. **Archive before wrap.** Back up record cards with the footage; discard any shot without a card.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Set waits for generation | Generation scheduled inside shooting time | Run generation in gaps or overnight; keep the set on tasks that do not depend on it |
| Cannot trace which run produced a shot | No record card number | Rebuild the card from file timestamps; no card means no edit after that |
| Light mismatches force reshoots | Continuity sheet not filled before shooting | Fill the baseline (light, colour temperature, focal length) first and photograph it |
| Reviewer absent | Call sheet lacks reviewer column | Assign one reviewer per AI shot; no reviewer means no use |

## Checklist

- [ ] Every slot has both a live unit row and a post row.
- [ ] Every AI shot has a record card number and a reviewer.
- [ ] Day's record cards and footage backed up before wrap.
- [ ] Next day list confirmed by both live and post leads.

- This page is a template and filling guide; it does not replace local filming permits, electrical safety or working-time rules.
- Synthetic content labels and clearances follow platform rules and the Measures for Labelling AI-Generated Synthetic Content.

When live shots and AI shots share one call sheet, the point is that camera, cast and post all know what must leave the room today. Here is a two-day layout you can copy into your own sheet.

| Block | Live unit | AI / post unit | Records due that day |
| --- | --- | --- | --- |
| Day 1 AM | Look check, camera test, live character close-ups | Confirm character look cards and scene references | 3 look stills; at least 2 usable takes per shot |
| Day 1 PM | Inserts, hands and props | Generate 3 style samples and lock parameters | Shot IDs, duration and backup manifest |
| Day 2 AM | Pickups only if needed | Batch-generate remaining AI shots; log seeds and failures per take | Generation log: model, version, runtime, failure reason |
| Day 2 PM | No new shooting; scratch audio only | Rough cut, subtitles, sound, client review | v1 cut plus revision list |

**Handoff rules:** name live files date-scene-shot; keep prompt, seed, reference image, parameters and raw output together for every AI shot; when a shot changes, update the shared sheet rather than agreeing in chat. **What goes wrong:** generating AI before look references are locked leaves wardrobe, light direction and background mismatched; treating AI as infinitely repeatable without reserving GPU time blocks the last day on renders.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Hugging Face Diffusers documentation](https://huggingface.co/docs/diffusers/index) — checked 2026-12-27. Supports the local model versions and input limits in hybrid workflows statements in "Live + AI hybrid call sheet template: one row says who does what and when"; follow the current official page for exact terms and values.
- [2. Wan2.1 official repository (local models and licences)](https://github.com/Wan-Video/Wan2.1) — official public page

<!-- SOURCES_END -->

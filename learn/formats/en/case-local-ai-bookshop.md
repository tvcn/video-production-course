---
id: formats.case.case-local-ai-bookshop.en
site: formats
type: case
lang: en
route_role: core
translation_key: formats.case.case-local-ai-bookshop
translation_status: ai_edited
title: "Teaching debrief: 60-second bookshop film with 6 live shots and 3 local AI inserts"
summary: "Two people, 24GB VRAM and two days: 6 live shots keep the shop real while local AI supplies 3 inserts; shot split, cost, hours and fixes for a first hybrid short."
slug: case-local-ai-bookshop
aliases: [case-local-ai-bookshop]
canonical_site: formats
canonical_path: /en/article/case-local-ai-bookshop/
status: published
diagram: /images/diagrams/en/case-local-ai-bookshop.svg
diagram_alt: Three-column chart for the 60-second bookshop film: live shots, local AI inserts, and cost and hours.
diagram_caption: Live shooting covers people and the shop sign; AI adds only 3 inserts; API cost 0 and about 2 days of work.
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, CAC]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-hybrid-call-sheet, story.screenplay.logline]
source_kind: sourced
content_type: case-study
formats: ["narrative-short"]
stages: ["initiation", "story", "script", "storyboard", "keyframes", "sound", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>Task: an independent bookshop wants a 60-second promo film on a two-person, two-day budget. This teaching debrief shows how live shots and local AI inserts split the work, how cost and hours add up, and where rework is most likely.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-local-ai-bookshop-core-en">
 <img src="/images/diagrams/en/case-local-ai-bookshop.svg" width="1280" height="720" alt="Three-column chart for the 60-second bookshop film: 6 live shots, 3 local AI inserts, cost and hours.">
 <figcaption>Live shooting covers people and the shop sign; AI adds only 3 inserts; API cost 0 and about 2 days of work.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** This bookshop film suits "live subject plus local AI inserts". People, the shop sign and reader profiles must be shot live; turning pages, a rainy window and a restored old photo are generated locally. API cost is 0 and the work takes about 2 days (16 hours). This is a teaching debrief with demo figures.

Numbers check: a 60-second bookshop film uses 6 live shots and 3 local AI inserts; 14 generation runs produce 3 selects, and the job totals about 16 hours at 0 API cost.

## Shot split

| Shot | Type | Content | Why split this way |
| --- | --- | --- | --- |
| 1–6 | Live | Owner flipping pages, shop sign, shelf pan, reader profile, counter close-up, night exterior | Frontal faces, real ambience and sign text are error-prone for AI |
| 7 | Local AI | Close-up of turning pages | Macro page flips are hard to hold steady; AI works as an atmospheric insert |
| 8 | Local AI | Rainy window at night | Rain outdoors is uncontrollable; one generated backup |
| 9 | Local AI | Restored old photo motion | Only one old photo exists; AI adds slight movement |

| Item | Hours or cost | Note |
| --- | --- | --- |
| Live shoot | 1 day, 2 people | One mirrorless body, one zoom lens, warm shop light |
| Local generation | 3 hours, 0 API cost | 14 runs for 3 selects, 24GB VRAM, 5s 480P |
| Edit and grade | 4 hours | Grade to about 4000K |
| Music and subtitles | 1.5 hours | Cleared library plus subtitle QC |
| Total | about 16 hours | about 2 working days for two people |

1. **Recce before shooting.** Note light positions and colour temperature in the shop; shoot 30 seconds of clean sign plate.
2. **Shoot live first.** Finish all 6 shots in one pass, back up twice the same day and label files.
3. **Then generate.** Prompts say "natural light, warm tone, no frontal faces, shallow depth of field"; keep 3 candidates per shot.
4. **Composite and accept.** Compare colour temperature, grain and light direction shot by shot; grade rather than regenerate when off.
5. **Deliver with records.** End credit says AI-assisted imagery was used; file record cards and music clearances together.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Garbled text on AI book pages | Models distort lettering on pages | Prompt for "text-free pages" or blur them |
| Window light direction opposite to live shots | Light direction missing from prompt | Add "street lamp from frame right" and retry 3 times |
| Owner says it "looks too fake" | AI inserts are too clean | Add light film grain and noise to match live plates |
| Subtitles flagged by platform | Subtitle timing drifts from speech | Run the five-step subtitle QC in /en/article/tool-ai-subtitle-qc/ |

## Checklist

- [ ] The 6 live shot filenames match the shot list one to one.
- [ ] Each of the 3 AI inserts has a record card (prompt, seed, model version, reason).
- [ ] Whole film shares one colour temperature and grain; no frontal faces in AI shots.
- [ ] An AI-assisted note appears in credits or description.
- [ ] Music and font clearances are archived.

## Common failures and mistakes to avoid

- This is a teaching debrief: hours, cost and try counts are demo settings, not measured client data; recalculate with /en/article/tool-ai-budget-time/ for your project.
- Local model licences and VRAM follow official repositories; labelling follows the Measures for Labelling AI-Generated Synthetic Content and platform rules.
- Full learning path: [the local AI film set path](/en/article/path-local-ai-film/).

After the first cut of the 60-second bookshop film, the client asked for three typical changes: swap one of the 3 AI inserts, shorten the voice-over, and add a line saying some inserts are AI-generated. The editor can answer with a revision-boundary table instead of reworking everything.

| Request | Action | Why | Time |
| --- | --- | --- | --- |
| Swap 1 AI insert | Regenerate 1 shot and replace it, matching light direction and grade | One shot changes without breaking the structure | About 40 minutes including acceptance |
| Shorten voice-over by 10 seconds | Re-time subtitle line breaks and music accents; no reshoot | Live character shots stay untouched | About 1 hour |
| Add AI disclosure | Add one line in the end card and one in the publish copy; update the log | Tells viewers where inserts came from | About 15 minutes |

**What fails and where to stop:** if the client asks to replace the real bookshop sign or book covers with generated images, decline and explain that visible facts in a real location or product should not be replaced by generation. The same applies to any AI shot inside a news or testimony passage: reshoot or cut it. Deliver the shot-split sheet, AI usage log and licence list with the master so the client can check them before reposting.

<!-- SOURCES_START -->
## References and further reading

- [2. Wan2.1 official repository (Apache 2.0)](https://github.com/Wan-Video/Wan2.1) — official public page
- [3. Cyberspace Administration of China et al., Measures for Labelling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — official public page

<!-- SOURCES_END -->

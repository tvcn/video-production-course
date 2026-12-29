---
id: main.path.path-local-ai-film.en
site: main
type: path
lang: en
route_role: core
translation_key: main.path.path-local-ai-film
translation_status: ai_edited
title: 'The Local AI Film Set Path: Connecting Traditional Production to Local AI Output'
summary: A seven-station learning path from one-line story, boards and look cards, shot split, local generation, voice and subtitles to delivery records, with VRAM and schedule formulas for a 60-second sample.
slug: path-local-ai-film
aliases: [path-local-ai-film]
canonical_site: main
canonical_path: /en/article/path-local-ai-film/
status: published
diagram: /images/diagrams/en/path-local-ai-film.svg
diagram_alt: Seven-station learning path diagram for local AI filmmaking: story, boards and looks, shot split, local generation, voice and music, edit and subtitles, delivery and records.
diagram_caption: Each of the seven stations maps to one desk at /studio/ on the AI site; finish a station before moving to the next.
difficulty: beginner
stage: field-note
format: learning-path
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, FFmpeg]
depth: deep
deep_minutes: 12
related: [story.screenplay.logline, tools.template.tool-ai-budget-time, formats.case.case-local-ai-bookshop]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["initiation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: take a 60-second short film from idea to deliverable on a 24GB GPU machine. After this path you can split a traditional production into seven stations and know what each delivers, how it is accepted, where AI helps and where you must return to live shooting or human review.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="path-local-ai-film-core-en">
 <img src="/images/diagrams/en/path-local-ai-film.svg" width="1280" height="720" alt="Seven-station learning path for local AI filmmaking: story, boards and looks, shot split, local generation, voice and music, edit and subtitles, delivery and records.">
 <figcaption>Each of the seven stations maps to one desk at /studio/ on the AI site; finish a station before moving to the next.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Local AI output is not "type a prompt and wait". It connects six traditional skills — writing a story, drawing boards, planning shots, controlling continuity, making sound and passing acceptance — to models that run on your own machine. Finish all seven stations and you get more than an opinion about AI: a 60-second film with a shot list, record cards, clearances and labels.

**When this applies:** You have a machine with 12GB VRAM or more (24GB recommended), can edit in a tool such as CapCut or DaVinci Resolve, and are willing to keep records. Without a GPU you can still do the first three stations and shoot the rest live.

**When it does not:** Projects needing broadcast-grade reliable delivery, 100 per cent frame control, or organisations that ban generative content.

## Seven stations

| Station | Learn | Deliverable | Acceptance |
| --- | --- | --- | --- |
| 1 Story | One-line story, 10-minute beat sheet | Logline plus 5 beats | Lead, want and obstacle each fit in one noun |
| 2 Boards & looks | 6-panel board, character look card and references | Board plus look card | Each panel states framing, focal length, light direction |
| 3 Shot split | Mark shots live, AI insert or hybrid | Shot list plus continuity sheet | Every AI shot states its reason and fallback |
| 4 Local generation | Pick a model, budget VRAM, test 5s clips | Three 5s samples plus record cards | Duration, failure count and seed logged per clip |
| 5 Voice & music | Human voice or local TTS, music clearance | Two audio tracks plus consent/label record | Every voice source traceable; synthetic voice labelled |
| 6 Edit & subtitles | Rough-cut rhythm, subtitle QC, audio check | 60s cut v1 | Subtitle line 16 chars or fewer, CPS 9 or less, clear dialogue |
| 7 Delivery | Export master and vertical version, archive records | Film plus AI usage log | Licences, labels and record cards all present |

The seven stations map to desks on the AI site: [story desk](https://ai.tvcn.org/studio/story/), [boards desk](https://ai.tvcn.org/studio/storyboard/), [shoot desk](https://ai.tvcn.org/studio/video/), [local stack desk](https://ai.tvcn.org/studio/stack/install/), [sound desk](https://ai.tvcn.org/studio/voice/), [edit desk](https://ai.tvcn.org/studio/edit/) and [delivery desk](https://ai.tvcn.org/studio/deliver/). Four teaching debriefs accompany the path: [bookshop 60-second film](/en/article/case-local-ai-bookshop/), [30-second product film](/en/article/case-hybrid-product-30s/), [one night scene three routes](/en/article/case-one-scene-night/) and [documentary subtitles and narration](/en/article/case-ai-subtitle-voice-doc/); templates start with the [budget and schedule sheet](/en/article/tool-ai-budget-time/).

Setup: 24GB VRAM, target 60 seconds, 9 shots (6 live + 3 local AI inserts), two-person team. Teaching budget, not a machine benchmark.

| Stage | Hours | VRAM | Note |
| --- | --- | --- | --- |
| 1 Story and beats | 2 h | none | One-line rewritten 3 times |
| 2 Boards and looks | 3 h | none | 6 hand-drawn panels suffice |
| 3 Shot list and continuity | 1.5 h | none | Mark live or AI per shot |
| 4 Local generation | 3 h | 24GB, 5s 480P | 3 shots × 4 tries = 12 runs |
| 5 Voice and music | 2 h | CPU for local TTS | Human voice extra |
| 6 Edit and subtitles | 4 h | none | Keep 30 min for subtitle QC |
| 7 Delivery and records | 1 h | none | One master and one vertical cut |
| Total | about 16.5 h | one 24GB GPU | about 2 working days for two people |

Worked example: at 4 minutes per run, 4 tries and 3 shots, pure generation takes about 48 minutes; add model loading and retries and a 3-hour budget is safer.

## Checklist

1. **Day 1:** Write the one-line story and 5 beats; read it aloud to a friend and rewrite until it is understood.
2. **Day 2:** Draw 6 board panels and a look card per character (age, hair, coat colour, what must not change).
3. **Day 3:** Fill the shot list: which shots are live, which are AI inserts; complete the continuity sheet.
4. **Day 4:** Install a local model, run a 5s 480P sample, log duration, failures and seed.
5. **Day 5:** Record voice or run local TTS; sort music clearances; label synthetic voice as required.
6. **Day 6:** Rough cut, subtitle QC, mix; export the 60s film and a 30s vertical cut.
7. **Day 7:** Archive record cards, clearances and labels; write a 200-word debrief on which step took longest.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Stuck at station 1, story unclear | Wanting a "feeling" rather than an event | Rewrite as "who wants what and what blocks them" |
| Character looks different between AI shots | No look card or reference | Lock reference and seed; generate backs or hands only |
| Generation runs late into the night | Schedule not computed from minutes × tries | Lower resolution or shot count; deliver a 3-shot version first |
| Platform asks for changes to sound | Unlicensed music or unlabelled synthetic voice | Switch to cleared music and add an explicit label |
| Film cannot be delivered | One of record card, clearance or label missing | Use the station 7 checklist and fix every gap |

- [ ] One-line story and 5 beats exist and a non-creator can retell them.
- [ ] 6 board panels and look cards are done, each with framing, focal length and light direction.
- [ ] Shot list marks live / AI / hybrid and attaches the continuity sheet.
- [ ] Local samples have record cards: model, version, prompt, seed, duration, failures.
- [ ] Voice and music have consent and label records.
- [ ] The film passes subtitle QC and audio check; master and vertical versions exported.
- [ ] Delivery includes the AI usage log and clearance list.

## Limits

- This is a learning path, not a promise of a feature film in a day; hour figures are teaching budgets, recalculate for your machine and team.
- Local model licences, VRAM and capability follow official repositories and model cards; see [a short history of open video models](https://his.tvcn.org/en/article/open-video-model-history/) for licence differences.
- Labelling duties follow the Measures for Labelling AI-Generated Synthetic Content and platform rules.

<!-- SOURCES_START -->
## References and further reading

- [2. Wan2.1 official repository (Apache 2.0, models and VRAM notes)](https://github.com/Wan-Video/Wan2.1) — official public page
- [3. FFmpeg official documentation (transcoding, subtitles and audio tracks)](https://ffmpeg.org/documentation.html) — official public page
- [4. Cyberspace Administration of China et al., Measures for Labelling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — official public page

<!-- SOURCES_END -->

---
id: tools.template.tool-ai-budget-time.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-ai-budget-time
translation_status: ai_edited
title: "Local AI budget and schedule sheet template: VRAM first, hours second"
summary: "Put minutes per run × tries per shot × shots into the budget: 24GB, 16GB and under-12GB tiers with schedule factors, copyable fields and a 10-shot sample calculation."
slug: tool-ai-budget-time
aliases: [tool-ai-budget-time]
canonical_site: tools
canonical_path: /en/article/tool-ai-budget-time/
status: published
diagram: /images/diagrams/en/tool-ai-budget-time.svg
diagram_alt: Three-tier chart for local AI budget and schedule: 24GB, 16GB and under 12GB tiers with suggested tasks and formulas.
diagram_caption: Pick the task by VRAM tier first, then compute hours from minutes × tries × shots.
difficulty: beginner
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-hybrid-call-sheet, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["initiation", "keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: produce a signable budget and schedule sheet for a local AI generation job. You leave with three things: a VRAM tier table, a schedule formula and copyable columns.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-ai-budget-time-core-en">
 <img src="/images/diagrams/en/tool-ai-budget-time.svg" width="1280" height="720" alt="Three-tier chart for local AI budget and schedule: 24GB, 16GB and under 12GB tiers with suggested tasks and formulas.">
 <figcaption>Pick the task by VRAM tier first, then compute hours from minutes × tries × shots.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** A schedule is calculated, not asked of the model: **total = minutes per run × tries per shot × shots × 1.3 (loading and retry factor)**. Fix the tier by VRAM, put the computed number in the budget, and only then agree a delivery date.

## Template: VRAM tier table

| VRAM tier | Start with | Schedule formula |
| --- | --- | --- |
| 24GB | One 5s 480P shot, 2 to 5 minutes per run | 3 tries per shot; 10 shots = 30 runs, about 2 hours |
| 16GB | Smaller or quantised model, lower resolution or frames | Raise tries to 4 per shot; add at least 33% to the budget |
| Under 12GB | Reference stills and short tests only, not final shots | Shoot final shots live; AI for boards only |

Setup: 24GB VRAM, 10 shots, 4 minutes per run, 3 tries per shot, factor 1.3.

| Item | Calculation | Result |
| --- | --- | --- |
| Pure generation | 4 min × 3 tries × 10 shots | 120 minutes |
| With loading and retries | 120 × 1.3 | 156 minutes (about 2.6 hours) |
| Add edit and subtitles | 156 min + 4 hours | about 6.6 hours |
| Two-person live day in parallel | 1 day extra | about 2 working days total |

## How to fill the sheet in four steps

1. **Measure one run first.** Run one 5s sample at the smallest tier and write the minutes in column one.
2. **Set tries.** Use 3 per shot for a first job; 4 to 5 for frontal faces or complex motion.
3. **Compute total time.** Apply the formula and add the 30 per cent factor for loading, errors and restarts.
4. **Put it into the contract or schedule.** List VRAM, shots, tries, minutes per run and total hours in five rows; both sides confirm before work starts.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Schedule estimated at half the real time | Retries not counted | Use the 1.3 factor, log actual failure rates and correct next time |
| Out of VRAM mid-job | Tier picked too high | Drop resolution or switch to a smaller model to protect the deadline |
| Half a day lost loading models | Frequent model switching | Load one model once and run all its shots before switching |
| Quote squeezed | Recording and QA hours left out | List record cards, subtitle QC and label checks as separate hours |

## Checklist

- [ ] Sheet states VRAM, model, resolution and minutes per run.
- [ ] Tries per shot and shot count filled; total hours computed by formula.
- [ ] Loading and retry factor (1.3 recommended) listed separately.
- [ ] Edit, subtitle, record and QA hours listed separately.
- [ ] Schedule can be compared line by line with measured logs.

- Times in the table are teaching formula examples, not measurements on this machine; replace them with your own sample measurements.
- VRAM figures follow official repositories and model cards; for licence differences see https://his.tvcn.org/en/article/open-video-model-history/ .

## Sources and evidence

A budget sheet is not finished after one calculation. Run a sensitivity check: raise resolution from 480P to 720P, lengthen a shot from 5 to 8 seconds, raise attempts from 3 to 5, and turn on quantisation or offloading. Recalculate the total for each change.

| Variable | Change | Schedule effect | How to record it |
| --- | --- | --- | --- |
| Resolution | 480P to 720P | Time per run rises and 24GB cards may hit OOM | Add a resolution column; never reuse 480P timings for 720P |
| Shot length | 5 to 8 seconds | Time per run and retry rate both rise | Put target duration on every shot, not one blanket 5-second rule |
| Attempts | 3 to 5 | Total runs scale up | Carry failure rate in the sheet instead of assuming a first-pass success |
| Memory strategy | full load / quantised / offload | each run can get slower, but avoids an OOM stop | record model version and quantisation in the header; re-estimate after any change |

**What goes wrong:** the sheet says one day, while pickups, subtitles and client revisions are pushed to day two — that schedule will fail. Keep an acceptance and revision row in the table. On a 12GB or smaller GPU, do not force final shots through; test with reference images and 3-second samples, then shoot the hero shots live or reduce the shot count.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [Hugging Face Diffusers documentation](https://huggingface.co/docs/diffusers/index) — checked 2026-12-27. Supports the memory and runtime limits of local diffusion pipelines statements in "Local AI budget and schedule sheet template: VRAM first, hours second"; follow the current official page for exact terms and values.
- [2. Wan2.1 official repository (model tiers and VRAM notes)](https://github.com/Wan-Video/Wan2.1) — official public page

<!-- SOURCES_END -->

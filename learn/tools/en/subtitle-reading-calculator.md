---
id: tools.calculator.subtitle-reading-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.subtitle-reading-calculator
translation_status: reviewed
title: Subtitle Reading Speed and Dwell Time Calculator
summary: Use characters per line, characters per second and a 1.2-second minimum dwell to split subtitles; 28 Chinese characters at 6.5 CPS need 4.3 seconds, so two 14-character lines still test the limit.
slug: subtitle-reading-calculator
aliases:
- subtitle-reading-calculator
canonical_site: tools
canonical_path: /en/article/subtitle-reading-calculator/
status: published
diagram: /images/diagrams/en/subtitle-reading-calculator.svg
diagram_alt: 'Decision map for Subtitle Reading Speed and Dwell Time Calculator: task, constraint and characters per second and dwell time per subtitle acceptance line'
diagram_caption: 'Read left to right: check a line stays under 16 Chinese characters and dwell is never below 1.2 seconds, compare key moves with reading speed, complete meaning and alignment with cuts, then check characters per second and dwell time per subtitle at CPS at or below 6.5 and dwell at least 1.2 seconds; redo any mismatch.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-12-17'
review_due: '2027-06-17'
depth: deep
deep_minutes: 10
sources:
- S100
- S101
- S105
related:
- story.directing.directing-debut
- post.editing.edit-pacing
- main.case.case-music-video
source_kind: sourced
translation_reviewed: '2026-12-17'
---
<!-- DEEP_DIVE_START -->
Subtitles are not a transcript cut evenly by character count: viewers must finish reading and understanding each line before the shot changes. The field conditions are: a line stays under 16 Chinese characters and dwell is never below 1.2 seconds. Available resources are about 0 CNY, 1 schedule slots, 10 shots and 1 crew positions, with an SRT subtitle sheet that passes reading-speed checks as the final deliverable.

## Conclusion

Task on this page: Subtitles are not a transcript cut evenly by character count: viewers must finish reading and understanding each line before the shot changes. Verdict: protect reading speed, complete meaning and alignment with cuts first and use characters per second and dwell time per subtitle reaching CPS at or below 6.5 and dwell at least 1.2 seconds as the release line; when it fails, fall back to rewrite the core meaning into two 12-character subtitles and log the gap instead of forcing an SRT subtitle sheet that passes reading-speed checks.

<figure class="article-diagram" data-media-id="tools-subtitle-reading-calculator-core">
  <img src="/images/diagrams/en/subtitle-reading-calculator.svg" width="1280" height="720" alt="Decision map for Subtitle Reading Speed and Dwell Time Calculator: a 28-character Chinese dialogue subtitle, a line stays under 16 Chinese characters and dwell is never below 1.2 seconds and the characters per second and dwell time per subtitle acceptance line CPS at or below 6.5 and dwell at least 1.2 seconds">
  <figcaption>Read the three columns from left to right: check a 28-character Chinese dialogue subtitle and the limit a line stays under 16 Chinese characters and dwell is never below 1.2 seconds, compare whether the key moves align with reading speed, complete meaning and alignment with cuts, then check characters per second and dwell time per subtitle at CPS at or below 6.5 and dwell at least 1.2 seconds; redo any box that does not match.</figcaption>
</figure>

## Scope and limits

| Condition | Verdict | Action |
|---|---|---|
| a 28-character Chinese dialogue subtitle with a line stays under 16 Chinese characters and dwell is never below 1.2 seconds | Run the main workflow on this page | Protect reading speed, complete meaning and alignment with cuts |
| Budget 0 CNY or 1 schedule slots compressed | Downgrade to the minimum deliverable | Cut meaningless filler words and sentences crossing a camera cut |
| the subtitle proofing timeline becomes uncontrollable or word-for-word timing forcing one subtitle across two shots appears | Stop the current plan | Switch to rewrite the core meaning into two 12-character subtitles and retest characters per second and dwell time per subtitle |

## Decision table

| Situation | Priority action | Alternative | Check |
|---|---|---|---|
| a line stays under 16 Chinese characters and dwell is never below 1.2 seconds | Protect reading speed, complete meaning and alignment with cuts | Switch to rewrite the core meaning into two 12-character subtitles | Check whether characters per second and dwell time per subtitle meets CPS at or below 6.5 and dwell at least 1.2 seconds |
| Budget 0 CNY or 1 schedule slots overrun | Cut meaningless filler words and sentences crossing a camera cut | Reduce to 10 shots | Confirm an SRT subtitle sheet that passes reading-speed checks is still complete |
| word-for-word timing forcing one subtitle across two shots appears | Pause and retest characters per second and dwell time per subtitle | Redo at the subtitle proofing timeline | Have a second person restate characters per second and dwell time per subtitle |
| characters per second and dwell time per subtitle fails before delivering an SRT subtitle sheet that passes reading-speed checks | Return to step 2 and fix | Shrink the scope of an SRT subtitle sheet that passes reading-speed checks | Tick the acceptance checklist item by item |

## How to do it

1. State the task, calculate dwell time per subtitle and decide whether to rewrite or split and delivery boundary: an SRT subtitle sheet that passes reading-speed checks.
2. List the plan against 0 CNY, 1 schedule slots and 10 shots, marking reading speed, complete meaning and alignment with cuts.
3. Work at the subtitle proofing timeline and record a baseline for characters per second and dwell time per subtitle while preparing rewrite the core meaning into two 12-character subtitles as backup.
4. Check characters per second and dwell time per subtitle against CPS at or below 6.5 and dwell at least 1.2 seconds, log word-for-word timing forcing one subtitle across two shots in the risk column and name the stop condition.
5. Before export, tick every acceptance item, confirm one version of an SRT subtitle sheet that passes reading-speed checks and archive the record.

## Worked example

Conditions: a 28-character Chinese dialogue subtitle, budget 0 CNY, 1 schedule slots, 10 shots and 1 crew positions; this is a recomputable teaching exercise.

| Item | Setting | Result |
|---|---|---|
| Task | calculate dwell time per subtitle and decide whether to rewrite or split | Deliver an SRT subtitle sheet that passes reading-speed checks |
| Limit | a line stays under 16 Chinese characters and dwell is never below 1.2 seconds; 0 CNY / 1 schedule slots / 10 shots / 1 positions | Accept at CPS at or below 6.5 and dwell at least 1.2 seconds |
| Risk | word-for-word timing forcing one subtitle across two shots | Switch to rewrite the core meaning into two 12-character subtitles and retest characters per second and dwell time per subtitle |

Recalculate: 10 shots, 1 checks, 1 positions, a CPS at or below 6.5 and dwell at least 1.2 seconds acceptance line and a 10 percent tolerance; if any value drifts past 10 percent, re-enter the decision table instead of keeping the old verdict.

## Failures and fixes

| Failure | Fix |
|---|---|
| word-for-word timing forcing one subtitle across two shots pushing characters per second and dwell time per subtitle away from CPS at or below 6.5 and dwell at least 1.2 seconds | Fix: pause, redo with rewrite the core meaning into two 12-character subtitles and retest characters per second and dwell time per subtitle |
| Adding meaningless filler words and sentences crossing a camera cut late pushes 1 schedule slots over | Fix: remove meaningless filler words and sentences crossing a camera cut and reorder around reading speed, complete meaning and alignment with cuts |
| an SRT subtitle sheet that passes reading-speed checks is missing items or mixes versions | Fix: check an SRT subtitle sheet that passes reading-speed checks against template fields and export one locked version |

## Acceptance checklist

- [ ] calculate dwell time per subtitle and decide whether to rewrite or split is clear at a glance in an SRT subtitle sheet that passes reading-speed checks
- [ ] a line stays under 16 Chinese characters and dwell is never below 1.2 seconds is recorded and rewrite the core meaning into two 12-character subtitles is ready
- [ ] characters per second and dwell time per subtitle meets CPS at or below 6.5 and dwell at least 1.2 seconds and a second person can restate it
- [ ] Deviations from 0 CNY and 1 schedule slots are logged
- [ ] All 10 shots or items are numbered against the delivery list
- [ ] When word-for-word timing forcing one subtitle across two shots appears, the team knows where to stop and whom to tell

## Reusable template

<a href="../../assets/templates/subtitle-reading-calculator-record.en.md" download>Download the Subtitle Reading Speed and Dwell Time Calculator work record template (Markdown)</a>

The template covers the task card, decision log, failure fixes, acceptance ticks and recalculation row, matching the fields on this page.

<figure data-media-id="tools-subtitle-reading-calculator-deep-check">
  <img src="/images/diagrams/en/subtitle-reading-calculator-check.svg" width="1280" height="720" alt="Subtitle Reading Speed and Dwell Time Calculator three-step check diagram">
  <figcaption>Compare this three-step check map: look at whether step 1 states the limit, step 2 aligns with reading speed, complete meaning and alignment with cuts, and step 3 reaches characters per second and dwell time per subtitle at CPS at or below 6.5 and dwell at least 1.2 seconds; if you see drift or a mismatch, stop and redo.</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-audio-mixer-wide-shot" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-wide-shot-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-wide-shot-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-wide-shot-800.webp" alt="Licensed stock context photo related to Subtitle Reading Speed and Dwell Time Calculator (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitle Reading Speed and Dwell Time Calculator. <span class="media-credit">Photo: Lchader · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

## Further reading

Further reading: <a href="https://story.tvcn.org/article/directing-debut/">Directing Debut: Protect Performance Before Coverage</a>; <a href="https://post.tvcn.org/article/edit-pacing/">Pacing Is Not Speed; It Is When They Want the Next Line</a>; <a href="https://main.tvcn.org/article/case-music-video/">Music Video Case: Three Motifs Hold the Song</a>. Compare the upstream concept, downstream execution and lateral tool, then return to this checklist.

<!-- SOURCES_START -->
## Sources and method

- [S100] [American Film Institute: AFI film education](https://www.afi.com/). Official entry checked on 2026-12-16 for film education programmes and archive entry points; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261212202513/https://www.afi.com/
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry checked on 2026-12-16 for youth film programmes and production learning paths; it does not replace a field test and current terms on the official site govern. · No public snapshot (checked 2026-12-16)
- [S105] [BAFTA: official site](https://www.bafta.org/). Official entry checked on 2026-12-16 for UK film and television education programmes; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261213174135/https://www.bafta.org/

Method: the figures, steps and file names on this page are TVCN teaching exercise settings, not external field tests or client results; sources are used to check terms, norms and method boundaries.
<!-- SOURCES_END -->

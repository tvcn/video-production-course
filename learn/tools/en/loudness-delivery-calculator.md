---
id: tools.calculator.loudness-delivery-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.loudness-delivery-calculator
translation_status: reviewed
title: Platform Loudness and True-Peak Calculator
summary: From a -14 LUFS or -16 LUFS target, a -1 dBTP ceiling and measured values, calculate gain and headroom; a -11.2 LUFS programme needs a 2.8 dB cut to reach -14 LUFS.
slug: loudness-delivery-calculator
aliases:
- loudness-delivery-calculator
canonical_site: tools
canonical_path: /en/article/loudness-delivery-calculator/
status: published
diagram: /images/diagrams/en/loudness-delivery-calculator.svg
diagram_alt: 'Decision map for Platform Loudness and True-Peak Calculator: task, constraint and integrated loudness and true-peak offset acceptance line'
diagram_caption: 'Read left to right: check dialogue clarity cannot change and only linear gain plus light limiting are allowed, compare key moves with meeting integrated loudness and staying below true-peak ceiling, then check integrated loudness and true-peak offset at target within 1 LUFS and peak at or below -1 dBTP; redo any mismatch.'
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
- story.directing.child-actors
- post.delivery.qc
- main.case.case-food-composite
source_kind: sourced
translation_reviewed: '2026-12-17'
---
<!-- DEEP_DIVE_START -->
The most common delivery rejection is loudness rather than picture, so target, measurement and gain offset must be calculated together. The field conditions are: dialogue clarity cannot change and only linear gain plus light limiting are allowed. Available resources are about 0 CNY, 1 schedule slots, 8 shots and 2 crew positions, with a platform master with a loudness report as the final deliverable.

## Conclusion

Task on this page: The most common delivery rejection is loudness rather than picture, so target, measurement and gain offset must be calculated together. Verdict: protect meeting integrated loudness and staying below true-peak ceiling first and use integrated loudness and true-peak offset reaching target within 1 LUFS and peak at or below -1 dBTP as the release line; when it fails, fall back to apply 2.8 dB linear reduction first, then true-peak limiting and log the gap instead of forcing a platform master with a loudness report.

<figure class="article-diagram" data-media-id="tools-loudness-delivery-calculator-core">
  <img src="/images/diagrams/en/loudness-delivery-calculator.svg" width="1280" height="720" alt="Decision map for Platform Loudness and True-Peak Calculator: a 60-second cut measuring -11.2 LUFS and -0.3 dBTP, dialogue clarity cannot change and only linear gain plus light limiting are allowed and the integrated loudness and true-peak offset acceptance line target within 1 LUFS and peak at or below -1 dBTP">
  <figcaption>Read the three columns from left to right: check a 60-second cut measuring -11.2 LUFS and -0.3 dBTP and the limit dialogue clarity cannot change and only linear gain plus light limiting are allowed, compare whether the key moves align with meeting integrated loudness and staying below true-peak ceiling, then check integrated loudness and true-peak offset at target within 1 LUFS and peak at or below -1 dBTP; redo any box that does not match.</figcaption>
</figure>

## Scope and limits

| Condition | Verdict | Action |
|---|---|---|
| a 60-second cut measuring -11.2 LUFS and -0.3 dBTP with dialogue clarity cannot change and only linear gain plus light limiting are allowed | Run the main workflow on this page | Protect meeting integrated loudness and staying below true-peak ceiling |
| Budget 0 CNY or 1 schedule slots compressed | Downgrade to the minimum deliverable | Cut heavy compression and loudness-war boosts |
| the mastering check in the mixing room becomes uncontrollable or watching RMS instead of LUFS and triggering platform attenuation appears | Stop the current plan | Switch to apply 2.8 dB linear reduction first, then true-peak limiting and retest integrated loudness and true-peak offset |

## Decision table

| Situation | Priority action | Alternative | Check |
|---|---|---|---|
| dialogue clarity cannot change and only linear gain plus light limiting are allowed | Protect meeting integrated loudness and staying below true-peak ceiling | Switch to apply 2.8 dB linear reduction first, then true-peak limiting | Check whether integrated loudness and true-peak offset meets target within 1 LUFS and peak at or below -1 dBTP |
| Budget 0 CNY or 1 schedule slots overrun | Cut heavy compression and loudness-war boosts | Reduce to 8 shots | Confirm a platform master with a loudness report is still complete |
| watching RMS instead of LUFS and triggering platform attenuation appears | Pause and retest integrated loudness and true-peak offset | Redo at the mastering check in the mixing room | Have a second person restate integrated loudness and true-peak offset |
| integrated loudness and true-peak offset fails before delivering a platform master with a loudness report | Return to step 2 and fix | Shrink the scope of a platform master with a loudness report | Tick the acceptance checklist item by item |

## How to do it

1. State the task, bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom and delivery boundary: a platform master with a loudness report.
2. List the plan against 0 CNY, 1 schedule slots and 8 shots, marking meeting integrated loudness and staying below true-peak ceiling.
3. Work at the mastering check in the mixing room and record a baseline for integrated loudness and true-peak offset while preparing apply 2.8 dB linear reduction first, then true-peak limiting as backup.
4. Check integrated loudness and true-peak offset against target within 1 LUFS and peak at or below -1 dBTP, log watching RMS instead of LUFS and triggering platform attenuation in the risk column and name the stop condition.
5. Before export, tick every acceptance item, confirm one version of a platform master with a loudness report and archive the record.

## Worked example

Conditions: a 60-second cut measuring -11.2 LUFS and -0.3 dBTP, budget 0 CNY, 1 schedule slots, 8 shots and 2 crew positions; this is a recomputable teaching exercise.

| Item | Setting | Result |
|---|---|---|
| Task | bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom | Deliver a platform master with a loudness report |
| Limit | dialogue clarity cannot change and only linear gain plus light limiting are allowed; 0 CNY / 1 schedule slots / 8 shots / 2 positions | Accept at target within 1 LUFS and peak at or below -1 dBTP |
| Risk | watching RMS instead of LUFS and triggering platform attenuation | Switch to apply 2.8 dB linear reduction first, then true-peak limiting and retest integrated loudness and true-peak offset |

Recalculate: 8 shots, 1 checks, 2 positions, a target within 1 LUFS and peak at or below -1 dBTP acceptance line and a 10 percent tolerance; if any value drifts past 10 percent, re-enter the decision table instead of keeping the old verdict.

## Failures and fixes

| Failure | Fix |
|---|---|
| watching RMS instead of LUFS and triggering platform attenuation pushing integrated loudness and true-peak offset away from target within 1 LUFS and peak at or below -1 dBTP | Fix: pause, redo with apply 2.8 dB linear reduction first, then true-peak limiting and retest integrated loudness and true-peak offset |
| Adding heavy compression and loudness-war boosts late pushes 1 schedule slots over | Fix: remove heavy compression and loudness-war boosts and reorder around meeting integrated loudness and staying below true-peak ceiling |
| a platform master with a loudness report is missing items or mixes versions | Fix: check a platform master with a loudness report against template fields and export one locked version |

## Acceptance checklist

- [ ] bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom is clear at a glance in a platform master with a loudness report
- [ ] dialogue clarity cannot change and only linear gain plus light limiting are allowed is recorded and apply 2.8 dB linear reduction first, then true-peak limiting is ready
- [ ] integrated loudness and true-peak offset meets target within 1 LUFS and peak at or below -1 dBTP and a second person can restate it
- [ ] Deviations from 0 CNY and 1 schedule slots are logged
- [ ] All 8 shots or items are numbered against the delivery list
- [ ] When watching RMS instead of LUFS and triggering platform attenuation appears, the team knows where to stop and whom to tell

## Reusable template

<a href="../../assets/templates/loudness-delivery-calculator-record.en.md" download>Download the Platform Loudness and True-Peak Calculator work record template (Markdown)</a>

The template covers the task card, decision log, failure fixes, acceptance ticks and recalculation row, matching the fields on this page.

<figure data-media-id="tools-loudness-delivery-calculator-deep-check">
  <img src="/images/diagrams/en/loudness-delivery-calculator-check.svg" width="1280" height="720" alt="Platform Loudness and True-Peak Calculator three-step check diagram">
  <figcaption>Compare this three-step check map: look at whether step 1 states the limit, step 2 aligns with meeting integrated loudness and staying below true-peak ceiling, and step 3 reaches integrated loudness and true-peak offset at target within 1 LUFS and peak at or below -1 dBTP; if you see drift or a mismatch, stop and redo.</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-audio-mixer-close-up" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-close-up-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-close-up-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-close-up-800.webp" alt="Licensed stock context photo related to Platform Loudness and True-Peak Calculator (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform Loudness and True-Peak Calculator. <span class="media-credit">Photo: Lchader · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

## Further reading

Further reading: <a href="https://story.tvcn.org/article/child-actors/">Directing Children: Give a Task, Not a Line Reading</a>; <a href="https://post.tvcn.org/article/qc/">QC: Black Frames, Frozen Frames, Dead Audio</a>; <a href="https://main.tvcn.org/article/case-food-composite/">Food case: colour, freshness and thirty seconds</a>. Compare the upstream concept, downstream execution and lateral tool, then return to this checklist.

<!-- SOURCES_START -->
## Sources and method

- [S100] [American Film Institute: AFI film education](https://www.afi.com/). Official entry checked on 2026-12-16 for film education programmes and archive entry points; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261212202513/https://www.afi.com/
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry checked on 2026-12-16 for youth film programmes and production learning paths; it does not replace a field test and current terms on the official site govern. · No public snapshot (checked 2026-12-16)
- [S105] [BAFTA: official site](https://www.bafta.org/). Official entry checked on 2026-12-16 for UK film and television education programmes; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261213174135/https://www.bafta.org/

Method: the figures, steps and file names on this page are TVCN teaching exercise settings, not external field tests or client results; sources are used to check terms, norms and method boundaries.
<!-- SOURCES_END -->

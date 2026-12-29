---
id: tools.calculator.loudness-delivery-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.loudness-delivery-calculator
translation_status: ai_edited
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
diagram_caption: 'Diagram at a glance — Platform Loudness and True-Peak Calculator: State the task, bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom and delivery boundary: a platform; after that, List the plan against 0 CNY, 1 schedule slots and 8 shots, marking meeting integrated loudness and staying below true-peak ceiling.'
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
content_type: practical-guide
formats: []
stages: ["initiation", "sound", "generation", "finish"]
---
The most common delivery rejection is loudness rather than picture, so target, measurement and gain offset must be calculated together. The field conditions are: dialogue clarity cannot change and only linear gain plus light limiting are allowed. Available resources are about 0 CNY, 1 schedule slots, 8 shots and 2 crew positions, with a platform master with a loudness report as the final deliverable.

## Conclusion

<p><strong>protect meeting integrated loudness and staying below true-peak ceiling first and use integrated loudness and true-peak offset reaching target within 1 LUFS and peak at or below -1 dBTP as the release line; when it fails, fall back to apply 2.8 dB linear reduction first, then true-peak limiting and log the gap instead of forcing a platform master with a loudness report.</strong></p>
<p>The most common delivery rejection is loudness rather than picture, so target, measurement and gain offset must be calculated together.</p>

## Scope and limits

| Condition | Verdict | Action |
|---|---|---|
| a 60-second cut measuring -11.2 LUFS and -0.3 dBTP with dialogue clarity cannot change and only linear gain plus light limiting are allowed | Run the main workflow on this page | Protect meeting integrated loudness and staying below true-peak ceiling |
| Budget 0 CNY or 1 schedule slots compressed | Downgrade to the minimum deliverable | Cut heavy compression and loudness-war boosts |
| the mastering check in the mixing room becomes uncontrollable or watching RMS instead of LUFS and triggering platform attenuation appears | Stop the current plan | Switch to apply 2.8 dB linear reduction first, then true-peak limiting and retest integrated loudness and true-peak offset |

## How to do it

<ol><li>State the task, bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom and delivery boundary: a platform master with a loudness report.</li><li>List the plan against 0 CNY, 1 schedule slots and 8 shots, marking meeting integrated loudness and staying below true-peak ceiling.</li><li>Work at the mastering check in the mixing room and record a baseline for integrated loudness and true-peak offset while preparing apply 2.8 dB linear reduction first, then true-peak limiting as backup.</li><li>Check integrated loudness and true-peak offset against target within 1 LUFS and peak at or below -1 dBTP, log watching RMS instead of LUFS and triggering platform attenuation in the risk column and name the stop condition.</li><li>Before export, tick every acceptance item, confirm one version of a platform master with a loudness report and archive the record.</li></ol>

## Worked example

Set-up: a 60-second cut measuring -11.2 LUFS and -0.3 dBTP, budget 0 CNY, 1 schedule slots, 8 shots and 2 crew positions; this is a recomputable teaching exercise.

| Item | Setting | Result |
|---|---|---|
| Task | bring programme loudness to the platform target while keeping at least 1 dB true-peak headroom | Deliver a platform master with a loudness report |
| Limit | dialogue clarity cannot change and only linear gain plus light limiting are allowed; 0 CNY / 1 schedule slots / 8 shots / 2 positions | Accept at target within 1 LUFS and peak at or below -1 dBTP |
| Risk | watching RMS instead of LUFS and triggering platform attenuation | Switch to apply 2.8 dB linear reduction first, then true-peak limiting and retest integrated loudness and true-peak offset |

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

## Reusable output

<a href="../../assets/templates/loudness-delivery-calculator-record.en.md" download>Download the Platform Loudness and True-Peak Calculator work record template (Markdown)</a>

<figure data-media-id="tools-loudness-delivery-calculator-deep-check">
 <img src="/images/diagrams/en/loudness-delivery-calculator-check.svg" width="1280" height="720" alt="Platform Loudness and True-Peak Calculator three-step check diagram">
 <figcaption>Compare this three-step check map: look at whether step 1 states the limit, step 2 aligns with meeting integrated loudness and staying below true-peak ceiling, and step 3 reaches integrated loudness and true-peak offset at target within 1 LUFS and peak at or below -1 dBTP; during the “Platform Loudness and True-Peak Calculator” review, stop and redo a step whenever the evidence drifts from the stated result.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="tools-loudness-delivery-calculator-core">
 <img src="/images/diagrams/en/loudness-delivery-calculator.svg" width="1280" height="720" alt="Decision map for Platform Loudness and True-Peak Calculator: a 60-second cut measuring -11.2 LUFS and -0.3 dBTP, dialogue clarity cannot change and only linear gain plus light limiting are allowed and the integrated loudness and true-peak offset acceptance line target within 1 LUFS and peak at or below -1 dBTP">
 <figcaption>Read the three columns from left to right: check a 60-second cut measuring -11.2 LUFS and -0.3 dBTP and the limit dialogue clarity cannot change and only linear gain plus light limiting are allowed, compare whether the key moves align with meeting integrated loudness and staying below true-peak ceiling, then check integrated loudness and true-peak offset at target within 1 LUFS and peak at or below -1 dBTP; redo any box that does not match.</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-audio-mixer-close-up" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-close-up-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-close-up-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-close-up-800.webp" alt="Licensed stock context photo related to Platform Loudness and True-Peak Calculator (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Platform Loudness and True-Peak Calculator. <span class="media-credit">Photo: Lchader · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S100] [Film Independent: Artist Development Programs](https://www.filmindependent.org/programs/). Official entry checked on 2026-12-16 for film education programmes and archive entry points; it does not replace a field test and current terms on the official site govern.
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry checked on 2026-12-16 for youth film programmes and production learning paths; it does not replace a field test and current terms on the official site govern.
- [S105] [International Documentary Association: Programs](https://www.documentary.org/programs). Official entry checked on 2026-12-16 for UK film and television education programmes; it does not replace a field test and current terms on the official site govern.

<!-- SOURCES_END -->

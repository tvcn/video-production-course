---
id: "tools.guide.buy-monitor-hdr.en"
site: "tools"
type: "article"
lang: "en"
route_role: core
translation_key: "tools.guide.buy-monitor-hdr"
translation_status: "reviewed"
title: 'Buying an HDR Monitor: Verify Five Separate Jobs'
summary: "Separate on-set monitoring, HDR delivery, metadata QC, calibration and budget, then use one verified chain, shadow-to-highlight samples and a calibration report to decide whether to buy, rent or pause; no specific product is recommended."
slug: "buy-monitor-hdr"
aliases:
- buy-monitor-hdr
canonical_site: "tools"
canonical_path: "/en/article/buy-monitor-hdr/"
status: "published"
diagram: "/images/diagrams/en/buy-monitor-hdr.svg"
diagram_alt: "Pass five gates before buying: Peak brightness cannot replace purpose, signal, metadata, calibration and budget; If a gate fails, log the gap and retest; do not buy from one headline number."
diagram_caption: "Pass purpose, signal, metadata, calibration and budget one gate at a time. A high peak-brightness number replaces none of them; log the missing gate and retest. This is an original TVCN teaching diagram, not footage or product testing."
difficulty: "intermediate"
stage: "handbook"
format: "guide"
deep_minutes: 7
depth: "deep"
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
sources: [S127, S136, S137, S133]
related: [tools.capability.scope-monitor, tools.delivery.delivery-specs, tools.tutorial.color-checker]
source_kind: sourced
test_context: "Purpose separation, PQ/HLG and metadata QC workflow, and teaching-budget arithmetic reviewed on 2026-11-28. No monitor, signal generator, probe or platform was instrument-tested; 1000nit, D65, 30-minute warm-up, 10% brightness and the 29100 budget are teaching assumptions, not quotes or product findings."
known_failures: "Known failures: visual samples reveal functional problems but cannot certify luminance, gamut, EOTF or ΔE; correct PQ/HLG tags do not prove the transform; local dimming, panel finish, firmware, ambient light and calibration drift affect judgement. Rental terms, prices, warranty and availability require supplier confirmation."
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
  <img src="/images/diagrams/en/buy-monitor-hdr.svg" width="1280" height="720" alt="Pass five gates before buying: Peak brightness cannot replace purpose, signal, metadata, calibration and budget; If a gate fails, log the gap and retest; do not buy from one headline number.">
  <figcaption>Pass purpose, signal, metadata, calibration and budget one gate at a time. A high peak-brightness number replaces none of them; log the missing gate and retest. This is an original TVCN teaching diagram, not footage or product testing.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="scope-monitor-core">
  <img src="/images/diagrams/en/scope-monitor.svg" width="1280" height="720" alt="Comparison diagram of HDR monitor buying and scope-monitor checks.">
  <figcaption>Compare waveform and vectorscope checks in <a href="https://tools.tvcn.org/en/article/scope-monitor/">Scope Monitor</a>: check whether clipped highlights and colour shifts can be located in the signal, then verify that five purposes and the budget each have evidence here; peak brightness does not replace mastering and delivery checks.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

First decide which result you need: on-set exposure and composition, an HDR master, delivery QC, or all three. **Monitoring** answers "can I judge this on set," **delivery** answers "does the file meet the recipient's requirements," **metadata** answers "are signal identity and tags correct," **calibration** answers "is the current display state documented," and **budget** answers "can we sustain the whole workflow." One "1000nit" claim proves none of the others.

The teaching case uses PQ, D65 and a 1000nit target peak for an HDR master. Every value is an assumption, not a universal platform requirement. If you only need ordinary monitoring, rent or use a calibrated reference display first. Signing a master or delivery requires target-mode calibration, instrument evidence, metadata QC and a controlled environment. This article recommends no specific product.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Job: monitoring, master or delivery QC | Project brief and sign-off responsibility | Treating on-set visibility as delivery compliance |
| Target transfer, gamut, peak and EOTF | Recipient's current written delivery spec | Assuming every platform requires 1000nit or Dolby Vision |
| Source state and display transform | Camera menus, proxies, grading nodes and LUT version | Applying an HDR monitoring mode directly to Log |
| Input, bandwidth and color management | Monitor and converter specifications | Matching resolution but ignoring depth, gamut and range |
| Metadata and display intent | File inspector, signal generator and playback chain | Assuming a normal picture proves correct tags |
| Calibration support and report | Probe-compatible mode, report and calibration log | Treating a bundled 3D LUT as complete calibration |
| Viewing environment | Shading, ambient level, reflections and viewing-angle record | Judging in showroom light or enhanced modes |
| Total ownership budget | Purchase/rental, probe, mount, cable and maintenance list | Comparing panel sticker prices only |

For producers, cinematographers, colorists and delivery staff preparing to buy, rent or accept a monitor. You need access to file metadata, the target mode and calibration records. This page provides no brand ranking, price band or laboratory certification.

## How to do it

1. Write five separate boxes: on-set monitoring, HDR master, delivery-file QC, metadata QC and budget approval. Supply evidence for each; none substitutes for another.
2. Copy the recipient's current spec, including transfer, source gamut, white point, peak, bitrate, container and subtitles. Until confirmed, treat the work as a test and do not sign delivery.
3. Draw the chain: camera or player, cable/converter, grading output and monitor input. Record range, bit depth, color space, LUT or display-transform version at each stage.
4. In the target input and display mode, disable dynamic contrast, sharpening and ambient compensation. The teaching case uses PQ, D65 and a 1000nit target, with a 30-minute device-procedure warm-up.
5. Play shadow, midtone and highlight samples through the same verified chain. Check near-black separation, skin continuity and highlight roll-off; this finds functional problems but proves neither gamut nor luminance.
6. Calibrate in the final operating mode and save a report listing instrument, firmware, mode, white point, EOTF/gamma, gamut, luminance, environment and date. A 3D LUT is a correction tool, not the report itself.
7. Check file and display separately: inspect tags, confirm transport recognition with a controlled signal and observe mapping on the target player. Check PQ/HLG, MaxCLL/MaxFALL and other fields against the delivery spec.
8. Put panel, calibration, mount/cables, shading, backup or rental, shipping and future calibration into one budget. A failed gate means repair, another workflow or a pause; peak brightness cannot cancel a failure.

The order is delivery target→chain→display mode→picture→calibration→metadata→budget because mastering depends on the final signal path. Starting from peak numbers or showroom demos confuses player transforms, ambient light and uncalibrated state with panel capability.

## Worked example

Conditions: all values are teaching assumptions. The project will finish and sign a PQ, D65, Rec.2020-source-gamut HDR master with a 1000nit target peak. An external signal chain and calibratable monitor operate in a controlled room. The budget ceiling is 30000; calibration thresholds are project exercises, not industry or product standards. Reproduce the check with 5 checks, a 30 minute warm-up and 100 nit, 400 nit and 1000 nit patterns; record measured values instead of writing pass by eye.

### Full substitution and check table

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Split the 30000 task into five purposes | Monitoring, mastering, delivery QC, metadata QC and calibration each have an owner |
| 2 | Record teaching target: PQ, D65, Rec.2020, 1000nit | Test card created; a real project must replace this with recipient specs |
| 3 | Connect source→playback/grading output→monitor; lock range and transform | Input identified correctly; transformed Log source enters PQ monitoring |
| 4 | Warm target mode for 30 minutes; inspect shadow/midtone/highlight bands | Near-black separates, skin remains continuous and highlights do not cut to white; functional observation only |
| 5 | Check mapping and sustained display with 100, 400 and 1000nit patterns | Record actual instrument values; never mark "pass" by eye alone |
| 6 | Teaching limits: |Δx| and |Δy|≤0.005; EOTF and gamut use report limits | Report must give measured values, limits, instrument and date or it fails |
| 7 | Separately check PQ, source gamut, white point and target-peak metadata in the file and with a controlled signal | Tags, transport recognition and actual display transform agree |
| 8 | Budget: panel 18000+calibration 2500+shading 2000+mount/cables 1500+two later calibrations 3600+teaching reserve 1500 | Total 29100; 900 unallocated; not a market quote |

Final decision: the teaching case reaches purchase approval only when all five purpose groups have evidence and the total stays under 30000. If it supports only on-set monitoring, rent mastering and delivery services instead of also charging rental to the panel purchase. Missing calibration reports, metadata or delivery specifications mean a pause regardless of claimed peak. A mastering monitor does not replace recipient automated QC, just as file inspection does not replace display checks in the target environment.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Only exposure and composition on set | Rent or use a calibrated reference display | Build a lightweight monitoring chain | Shadows, skin and highlights are readable in target mode |
| Formal HDR master and sign-off | Add target-mode calibration and room control | Outsource to a documented suite | Report, instrument and delivery spec refer to the same mode |
| Picture looks normal but metadata is suspect | Pause sign-off; inspect file and chain | Remux or rebuild the transform | Tags, recognition and display intent agree |
| PQ/HLG switch behaves oddly | Check source, input mode and transform | Isolate stages with a known signal | Each output matches the intended transfer |
| Peak is high but near-black collapses | Check black, EOTF, room and calibration | Change mode or rent reference equipment | Instrument report and near-black pattern both pass |
| Work is mostly SDR | Accept the SDR mode and calibration first | Keep an HDR rental allowance | SDR white, EOTF and daily footage pass |
| Panel is cheap but the kit exceeds budget | Compare rental, calibration and purchase totals | Upgrade in phases | Project-period or five-year cost recalculates |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Highlights are bright but shadowed faces block up | Peak-only judgement; EOTF, black or calibration ignored | Recalibrate target mode and repeat three-band samples |
| One file looks different on two displays | Range, transform, metadata or mode mismatch | Freeze the chain, swap one stage at a time and log versions |
| PQ/HLG switches but picture is wrong | File tags and mode differ, or source is still Log | Verify source state, display transform and input recognition |
| Color chart looks close by eye | Room light and visual adaptation hide error | Measure the same mode with a probe and save the report |
| Color changes after calibration | Dynamic display features override calibration | Disable features, save the mode and remeasure |
| Small 1000nit window works but large areas dim | Peak, sustained luminance or local dimming differ | Instrument-test target area and duration |
| Budget covers only the panel | Calibration, room, cables and future service were omitted | Rent or defer instead of treating the panel as the report |

### Avoid

Do not replace project footage with showroom demos; do not treat "HDR support" as target-mode calibration; do not treat correct file metadata as correct display; do not judge ΔE, gamut coverage or sustained luminance by eye; do not rank products by peak.

## Acceptance checklist

- [ ] Monitoring, mastering, delivery QC, metadata QC, calibration and budget each have an owner and evidence.
- [ ] Current recipient specifications are on the test card; teaching PQ/HLG and peak values are not presented as universal.
- [ ] Range, bit depth, gamut and display transform are recorded for every signal-chain stage.
- [ ] Target mode has judgment-altering features disabled, with warm-up and room conditions logged.
- [ ] Shadow, midtone and highlight samples pass functional review without being called instrument certification.
- [ ] Calibration report lists mode, instrument, firmware, date, white point, EOTF/gamma, gamut and measured luminance.
- [ ] File tags, controlled-signal recognition and the target player's actual display transform are checked separately.
- [ ] The 29100 teaching budget recalculates and contains no product recommendation; failures have a repair, rental or pause decision.

## Reusable output

<a href="../../../assets/templates/buy-monitor-hdr-record.en.md" download>Download the HDR monitor purpose, signal-chain and acceptance record (Markdown)</a>

The template covers five purpose groups, delivery specs, stage-by-stage signal chain, three-band picture tests, calibration-report index, metadata fields, total ownership budget and purchase gates. Use one record per candidate and never mix reports from different modes.

## Limits

- This page recommends no product and provides no market quote; PQ, HLG, Rec.2020, D65, 1000nit, 30 minutes and every amount are teaching assumptions.
- Visual sample review finds obvious functional problems only; luminance, gamut, EOTF, white point and ΔE need suitable instruments and procedures.
- File tags, signal transport, display transform and calibration are different stages; one passing stage does not prove another.
- Final acceptance combines the recipient's written spec, actual files on one signal chain, target-mode calibration evidence and a controlled environment.



<figure class="article-photo" data-media-id="photo-tools-battery-point-lighthouse-september-2013" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-battery-point-lighthouse-september-2013-400.webp 640w, /assets/media/derived/photo-tools-battery-point-lighthouse-september-2013-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-battery-point-lighthouse-september-2013-800.webp" alt="Licensed stock context photo related to Buying an HDR Monitor: Verify Five Separate Jobs (not a test of this page)" width="1280" height="790" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying an HDR Monitor: Verify Five Separate Jobs. <span class="media-credit">Photo: Frank Schulenburg · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-400.webp 640w, /assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-800.webp" alt="Licensed stock context photo related to Buying an HDR Monitor: Verify Five Separate Jobs (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Buying an HDR Monitor: Verify Five Separate Jobs. <span class="media-credit">Photo: Dennis Dudda · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S136] [Atomos: Atomos Support](https://www.atomos.com/support/). Official entry registered on 2026-12-16. Checks Checks monitor-recorders and timecode guides; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260807113229/https://www.atomos.com/support/)
- [S137] [SmallHD: SmallHD Support](https://smallhd.com/). Official entry registered on 2026-12-16. Checks Checks on-set monitor setup and power; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S133] [Kodak: Kodak Motion Education](https://www.kodak.com/en/motion/products/). Official entry registered on 2026-12-16. Checks Checks film stock, exposure and scanning resources; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

---
id: tools.calculator.proxy-media-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.proxy-media-calculator
translation_status: reviewed
title: 'Proxy Media Size and Storage Calculator: Four Footprints Before Editing'
summary: Estimate drive use from source bitrate, a quarter-size proxy, clip duration and backup copies; two hours of 100 Mbps 4K with quarter proxies and two backups needs about 900 GB.
slug: proxy-media-calculator
aliases:
- proxy-media-calculator
canonical_site: tools
canonical_path: /en/article/proxy-media-calculator/
status: published
diagram: /images/diagrams/en/proxy-media-calculator.svg
diagram_alt: 'Decision map for Proxy Media Size and Storage Calculator: Four Footprints Before Editing: task, constraint and free-drive headroom as a share of total need acceptance line'
diagram_caption: 'Read left to right: check proxy long edge stays at or below 1280 and original timecode must be preserved, compare key moves with number of source backups and proxy usability, then check free-drive headroom as a share of total need at at least 20 percent; redo any mismatch.'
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
- story.screenplay.character-arc
- post.sound.sound-post-workflow
- main.article.main-shoot-day-contingency
source_kind: sourced
translation_reviewed: '2026-12-17'
---
<!-- DEEP_DIVE_START -->
Before a 4K shoot even starts it can fill a drive, so the four numbers for source, proxies, cache and backups must be settled before editing. The field conditions are: proxy long edge stays at or below 1280 and original timecode must be preserved. Available resources are about 0 CNY, 1 schedule slots, 4 shots and 2 crew positions, with a storage plan table covering source, proxy, cache and backups as the final deliverable.

## Conclusion

Task on this page: Before a 4K shoot even starts it can fill a drive, so the four numbers for source, proxies, cache and backups must be settled before editing. Verdict: protect number of source backups and proxy usability first and use free-drive headroom as a share of total need reaching at least 20 percent as the release line; when it fails, fall back to generate proxies only for interviews and long takes, with one offline cold backup drive and log the gap instead of forcing a storage plan table covering source, proxy, cache and backups.

<figure class="article-diagram" data-media-id="tools-proxy-media-calculator-core">
  <img src="/images/diagrams/en/proxy-media-calculator.svg" width="1280" height="720" alt="Decision map for Proxy Media Size and Storage Calculator: Four Footprints Before Editing: two hours of 4K source with quarter-size proxies, proxy long edge stays at or below 1280 and original timecode must be preserved and the free-drive headroom as a share of total need acceptance line at least 20 percent">
  <figcaption>Read the three columns from left to right: check two hours of 4K source with quarter-size proxies and the limit proxy long edge stays at or below 1280 and original timecode must be preserved, compare whether the key moves align with number of source backups and proxy usability, then check free-drive headroom as a share of total need at at least 20 percent; redo any box that does not match.</figcaption>
</figure>

## Scope and limits

| Condition | Verdict | Action |
|---|---|---|
| two hours of 4K source with quarter-size proxies with proxy long edge stays at or below 1280 and original timecode must be preserved | Run the main workflow on this page | Protect number of source backups and proxy usability |
| Budget 0 CNY or 1 schedule slots compressed | Downgrade to the minimum deliverable | Cut full-resolution transcodes and duplicate cache copies |
| the storage planning meeting before editing becomes uncontrollable or proxies and cache filling the system drive appears | Stop the current plan | Switch to generate proxies only for interviews and long takes, with one offline cold backup drive and retest free-drive headroom as a share of total need |

## Decision table

| Situation | Priority action | Alternative | Check |
|---|---|---|---|
| proxy long edge stays at or below 1280 and original timecode must be preserved | Protect number of source backups and proxy usability | Switch to generate proxies only for interviews and long takes, with one offline cold backup drive | Check whether free-drive headroom as a share of total need meets at least 20 percent |
| Budget 0 CNY or 1 schedule slots overrun | Cut full-resolution transcodes and duplicate cache copies | Reduce to 4 shots | Confirm a storage plan table covering source, proxy, cache and backups is still complete |
| proxies and cache filling the system drive appears | Pause and retest free-drive headroom as a share of total need | Redo at the storage planning meeting before editing | Have a second person restate free-drive headroom as a share of total need |
| free-drive headroom as a share of total need fails before delivering a storage plan table covering source, proxy, cache and backups | Return to step 2 and fix | Shrink the scope of a storage plan table covering source, proxy, cache and backups | Tick the acceptance checklist item by item |

## How to do it

1. State the task, calculate total drive use for source, proxies, cache and backups before the shoot and delivery boundary: a storage plan table covering source, proxy, cache and backups.
2. List the plan against 0 CNY, 1 schedule slots and 4 shots, marking number of source backups and proxy usability.
3. Work at the storage planning meeting before editing and record a baseline for free-drive headroom as a share of total need while preparing generate proxies only for interviews and long takes, with one offline cold backup drive as backup.
4. Check free-drive headroom as a share of total need against at least 20 percent, log proxies and cache filling the system drive in the risk column and name the stop condition.
5. Before export, tick every acceptance item, confirm one version of a storage plan table covering source, proxy, cache and backups and archive the record.

## Worked example

Conditions: two hours of 4K source with quarter-size proxies, budget 0 CNY, 1 schedule slots, 4 shots and 2 crew positions; this is a recomputable teaching exercise.

| Item | Setting | Result |
|---|---|---|
| Task | calculate total drive use for source, proxies, cache and backups before the shoot | Deliver a storage plan table covering source, proxy, cache and backups |
| Limit | proxy long edge stays at or below 1280 and original timecode must be preserved; 0 CNY / 1 schedule slots / 4 shots / 2 positions | Accept at at least 20 percent |
| Risk | proxies and cache filling the system drive | Switch to generate proxies only for interviews and long takes, with one offline cold backup drive and retest free-drive headroom as a share of total need |

Recalculate: 4 shots, 1 checks, 2 positions, a at least 20 percent acceptance line and a 10 percent tolerance; if any value drifts past 10 percent, re-enter the decision table instead of keeping the old verdict.

## Failures and fixes

| Failure | Fix |
|---|---|
| proxies and cache filling the system drive pushing free-drive headroom as a share of total need away from at least 20 percent | Fix: pause, redo with generate proxies only for interviews and long takes, with one offline cold backup drive and retest free-drive headroom as a share of total need |
| Adding full-resolution transcodes and duplicate cache copies late pushes 1 schedule slots over | Fix: remove full-resolution transcodes and duplicate cache copies and reorder around number of source backups and proxy usability |
| a storage plan table covering source, proxy, cache and backups is missing items or mixes versions | Fix: check a storage plan table covering source, proxy, cache and backups against template fields and export one locked version |

## Acceptance checklist

- [ ] calculate total drive use for source, proxies, cache and backups before the shoot is clear at a glance in a storage plan table covering source, proxy, cache and backups
- [ ] proxy long edge stays at or below 1280 and original timecode must be preserved is recorded and generate proxies only for interviews and long takes, with one offline cold backup drive is ready
- [ ] free-drive headroom as a share of total need meets at least 20 percent and a second person can restate it
- [ ] Deviations from 0 CNY and 1 schedule slots are logged
- [ ] All 4 shots or items are numbered against the delivery list
- [ ] When proxies and cache filling the system drive appears, the team knows where to stop and whom to tell

## Reusable template

<a href="../../assets/templates/proxy-media-calculator-record.en.md" download>Download the Proxy Media Size and Storage Calculator: Four Footprints Before Editing work record template (Markdown)</a>

The template covers the task card, decision log, failure fixes, acceptance ticks and recalculation row, matching the fields on this page.

<figure data-media-id="tools-proxy-media-calculator-deep-check">
  <img src="/images/diagrams/en/proxy-media-calculator-check.svg" width="1280" height="720" alt="Proxy Media Size and Storage Calculator: Four Footprints Before Editing three-step check diagram">
  <figcaption>Compare this three-step check map: look at whether step 1 states the limit, step 2 aligns with number of source backups and proxy usability, and step 3 reaches free-drive headroom as a share of total need at at least 20 percent; if you see drift or a mismatch, stop and redo.</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-blackmagic-cinema-camera" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-blackmagic-cinema-camera-400.webp 640w, /assets/media/derived/photo-tools-blackmagic-cinema-camera-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-blackmagic-cinema-camera-800.webp" alt="Licensed stock context photo related to Proxy Media Size and Storage Calculator: Four Footprints Before Editing (not a test of this page)" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Proxy Media Size and Storage Calculator: Four Footprints Before Editing. <span class="media-credit">Photo: MMuzammils · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

## Further reading

Further reading: <a href="https://story.tvcn.org/article/character-arc/">Character Arc: Not Better, Different Choices</a>; <a href="https://post.tvcn.org/article/sound-post-workflow/">Sound Post: The Order from Dialogue to Final Mix</a>; <a href="https://main.tvcn.org/article/main-shoot-day-contingency/">Shoot-day contingencies: hours reserved for rain, gear failure and late talent</a>. Compare the upstream concept, downstream execution and lateral tool, then return to this checklist.

<!-- SOURCES_START -->
## Sources and method

- [S100] [American Film Institute: AFI film education](https://www.afi.com/). Official entry checked on 2026-12-16 for film education programmes and archive entry points; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261212202513/https://www.afi.com/
- [S101] [BFI: BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy). Official entry checked on 2026-12-16 for youth film programmes and production learning paths; it does not replace a field test and current terms on the official site govern. · No public snapshot (checked 2026-12-16)
- [S105] [BAFTA: official site](https://www.bafta.org/). Official entry checked on 2026-12-16 for UK film and television education programmes; it does not replace a field test and current terms on the official site govern. · Archived snapshot: https://web.archive.org/web/20261213174135/https://www.bafta.org/

Method: the figures, steps and file names on this page are TVCN teaching exercise settings, not external field tests or client results; sources are used to check terms, norms and method boundaries.
<!-- SOURCES_END -->

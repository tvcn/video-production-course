---
id: tools.capability.wireless-video.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.wireless-video
translation_status: reviewed
title: 'Wireless Video: Latency and Interference'
summary: Test latency and interference before sending to director or focus puller;
  a dropped signal stops the set.
slug: wireless-video
aliases:
- wireless-video
canonical_site: tools
canonical_path: /en/article/wireless-video/
status: published
diagram: /images/diagrams/en/wireless-video.svg
diagram_alt: 'Work map for Wireless Video: Latency and Interference: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 6
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S138, S145, S118]
related: [tools.capability.zoom-lens, tools.capability.ai-audio-tool, shoot.sound.wireless-lav]
source_kind: sourced
---

<p>Test the wireless video link at 10 m, note the latency on a clap, and pick a 5 GHz channel before shooting.</p>
<p>Test latency and interference before sending to director or focus puller; a dropped signal stops the set. Wireless video sells convenience, not reliability — it will not suit follow focus just because the box says "low latency," and working in an empty room today says nothing about tomorrow's Wi-Fi and crowds. This page breaks "can I use it" into three measurable things: end-to-end latency, where the dropouts fall across the set, and what happens when signal is lost. Measure before you decide who gets the feed, instead of putting the whole crew on one link that stops everyone at once.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="wireless-video-core">
  <img src="/images/diagrams/en/wireless-video.svg" width="1280" height="700" alt="Work map for Wireless Video: Latency and Interference: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-wireless-lav-core">
  <img src="/images/diagrams/en/buy-wireless-lav.svg" width="1280" height="720" alt="Comparison diagram of Wireless Video: Latency and Interference and Buying Wireless Lavs: Range, Dropouts, and Latency.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/buy-wireless-lav/">Buying Wireless Lavs: Range, Dropouts, and Latency</a>: see how range, dropouts and latency are measured for a wireless lav, then verify here that you measured latency and interference on the video link before deciding who gets the feed; a dropped signal stops the set.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: measure three things in order — end-to-end latency, dropouts across every position, then backup and power. Keep a checkable record at each step; if a step fails, stop there.

Conclusion: who gets the wireless feed depends on measured latency and dropouts, not on advertising. Director monitoring and follow focus are different needs: focus is extremely latency-sensitive, the director wants a stable picture. Measure both, then give independent links where needed. A critical live show must have a wired backup — never make wireless the only link.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| End-to-end latency is acceptable | Time a phone filming both the monitor and a stopwatch | "Low latency" is marketing; focus and live have very different limits |
| No serious blockage or contention on set | Walk all camera positions, corridors and crowded areas | Working in an empty room is not the set; Wi-Fi and crowds compete for bands |
| TX and RX can hot-swap batteries | Confirm on set that batteries can be changed without a reboot, and keep a wired link ready | Without a wired backup, do not use it for a critical live show |
| Source boundary | Experience note at the end | This page does not cover model pricing, band regulations or unit-level QC |

## Do this

Three steps, in order. Keep a record; if a step fails, stop there.

1. Measure latency: film the monitor and a live stopwatch together on a phone, and derive the real end-to-end delay. Do not read "low latency" off the spec sheet.
2. Walk for dropouts: carry the receiver through every camera position, corner and crowded area, and mark on a floor plan where the picture stutters or drops frames.
3. Separate the feeds: director monitoring and focus monitoring each get their own independent link; do not share one transmitter.
4. Treat dropouts: at the marked spots add antennas, raise the receiver, or switch to a free channel, then walk again to confirm they cleared.
5. Verify backup and power: confirm TX and RX can hot-swap batteries, and add a wired monitor feed as a fallback for critical live work.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab measurement. 1 wireless kit plus 1 wired monitor as a control at an indoor spot with Wi-Fi and a crowd; film monitor and stopwatch together for 1 latency reading, then walk all positions and mark 2 dropouts.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Film monitor and stopwatch together on a phone for 1 reading | 1 concrete end-to-end latency figure verified in 2 checks, not a "low latency" label |
| 2 | Walk the receiver through 3 positions and corners | 2 stutter spots are marked on the floor plan |
| 3 | Give the director and focus puller 1 independent feed each | 2 feeds do not depend on each other; losing 1 leaves the other |
| 4 | Add antennas and change channel at 2 dropouts, then walk again | Original dropouts are gone or reduced, with 2 passes to compare |
| 5 | Add 1 wired monitor for the critical segment | If wireless drops, the director still has picture from the wired feed |

Failure contrast: if dropouts remain after step 4, on-site Wi-Fi and the crowd are occupying the band. Change to a clear channel or a directional antenna and walk again in 1 pass; an empty-room test cannot stand in for this.
Final decision: latency within tolerance, 2 dropouts cleared and 1 wired fallback; all 3 must hold or return to wired or local recording.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 1, 2, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Focus needs low-latency monitoring | Measure end-to-end latency first; assign to focus only if it meets the limit | If latency is too high, use wired focus monitoring | Measured stopwatch number, not a spec claim |
| A fixed position drops out repeatedly | Add an antenna, raise the receiver or switch to a free channel | Move the camera position to avoid the spot | Rewalk the route; did the original dropout clear |
| Director and focus want to share one link | Split into two independent links | At least give the critical user a wired feed | Lose one link; the other stays up |
| Critical live show with no wired backup | Add a wired monitor fallback, or do not use wireless as the only link | Switch to local recording with offline review | Unplug wireless; is picture still available |
| Dense Wi-Fi and crowds on site | Move to a free band and use directional antennas | Shorten transmitter-to-receiver distance | The walk log shows fewer dropouts |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Focus says the picture lags "half a beat" | End-to-end latency exceeds what focus tolerates, misled by "low latency" marketing | Measure it; if too high, switch focus monitoring to wired |
| Picture stutters at one spot | Blockage or band contention at that position | Add an antenna, raise the receiver or change channel, then walk again |
| One dropout stops both director and focus | Both feeds share one transmitter | Split into two links; give the critical user wired first |
| Signal drops mid-live, batteries cannot be swapped | No wired backup and no hot-swap power | Add a wired fallback and a hot-swappable power setup |
| Fine in an empty room, all macro-blocking on set | Wi-Fi and crowds contend for the band | Retest under real conditions, switch to a free band or directional antenna |

## Why director and focus cannot share one link

Director and focus need different things from video. The director wants a stable composition and can tolerate the occasional dropped frame; focus wants real-time feedback — with high latency, the focus he pulls matches a past frame, so every correction is half a beat late. Putting both on one transmitter forces the two needs to compromise: you dare not buffer for the sake of latency, yet you add delay for the sake of stability. Worse, sharing means one dropout stops both — work that should have paused for one person now halts the whole set. Separate links let each tolerance be met on its own and contain a fault within one feed.

## When not to use wireless video

Wireless video is convenience, not a reliability guarantee. For critical live shows, long throws, or heavy interference (dense Wi-Fi, large crowds, lots of metal), dropouts are unpredictable — exactly when the set can least afford to stop. Prefer wired monitoring or local recording with offline review: wire does not lose signal, and local recording keeps the original as a fallback. The test is — how costly is one dropout here? If a single interruption ruins an unrepeatable shot or a live broadcast, do not make wireless the only link.

## Check

- [ ] Latency and dropouts measured and logged across the whole set
- [ ] Latency written as a number, not a "low latency" label
- [ ] Director and focus monitoring are two independent feeds
- [ ] Dropout spots have a response (antenna or channel change), with before/after evidence
- [ ] Critical segments have a wired backup and batteries can be hot-swapped

## Reusable output

<a href="../../assets/templates/wireless-video-record.en.md" download>Download the Wireless Video: Latency and Interference work record (Markdown)</a>

The template has a condition sheet, a walk-test log for the three measurements, a dropout map, failure attribution and a check column. Record only observable facts.

## Boundaries

- This page draws on anonymously composited gear trials and on-set playbacks, not lab tests, and does not map to a single model.
- It excludes model pricing, band regulations, warranty and unit-level QC; check official specs, local rules and return terms.
- Latency and dropout thresholds change with environment, distance and band; this page offers a measurement method, not universal numbers.
- Verify against the actual walk-test on the target set and the delivery standard.



<figure class="article-photo" data-media-id="photo-tools-boat-crane-near-savudrija" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-boat-crane-near-savudrija-400.webp 640w, /assets/media/derived/photo-tools-boat-crane-near-savudrija-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-boat-crane-near-savudrija-800.webp" alt="Licensed stock context photo related to Wireless Video: Latency and Interference (not a test of this page)" width="1280" height="846" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Wireless Video: Latency and Interference. <span class="media-credit">Photo: This Photo was taken by Miha Peče. Feel free to use my photos, but please mention me as the author. I would much appreciate if you send me an email pc.osx.li... · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S138] [Teradek: Teradek Support](https://teradek.com/). Official entry registered on 2026-12-16. Checks Checks wireless video transmitters and latency; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S145] [Accsoon: Accsoon Support](https://accsoon.com/). Official entry registered on 2026-12-16. Checks Checks wireless video and phone monitoring setup; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20230925033918/https://accsoon.com/support/)
- [S118] [FCC: Wireless Microphones](https://www.fcc.gov/wireless-microphones). Official entry registered on 2026-12-16. Checks Checks wireless audio spectrum and power rules; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

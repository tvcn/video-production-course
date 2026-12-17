---
id: tools.test.test-protocols.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.test.test-protocols
translation_status: reviewed
title: 'Test Protocol Library: Ten Reproducible On-Set Tests'
summary: Reproducible steps, raw-data fields and pass lines for ten tests. Without gear, write "not measured"; do not invent numbers.
slug: test-protocols
aliases:
- test-protocols
canonical_site: tools
canonical_path: /en/article/test-protocols/
status: published
diagram: /images/diagrams/en/test-protocols.svg
diagram_alt: 'Test Protocol Library: Ten Reproducible On-Set Tests diagram'
diagram_caption: 'The record structure: condition, reading, failure.'
difficulty: intermediate
stage: handbook
format: protocol
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S23
- S31
test_context: "Review environment: Windows 11 + Chrome 131; this page defines the protocol and record fields only; no lab measurement was run."
known_failures: "Known failure modes: results across machines, firmware or lenses are not directly comparable; ambient temperature and card model affect writes."
verified: 2026-11-23
depth: deep
deep_minutes: 9
related: [tools.capability.timecode, tools.proposal.treatment, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>Reproducible steps, raw-data fields and pass lines for ten tests. Without gear, write "not measured"; do not invent numbers.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="test-protocols-core">
  <img src="/images/diagrams/en/test-protocols.svg" alt="Test Protocol Library: Ten Reproducible On-Set Tests diagram">
  <figcaption>The record structure: condition, reading, failure.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:These ten protocols are for people with gear, not a lab score sheet

Conclusion:Reproducible steps, raw-data fields and pass lines for ten tests. Without gear, write "not measured"; do not invent numbers.

<p><strong>How to use: say "not measured" when it is not measured</strong></p>
<p>These ten protocols are for people with gear, not a lab score sheet. Each record includes machine, firmware, lens, software version, environment, method, raw data, failure condition and cost. Without gear, write public specs and steps, not numbers. "Not measured" is a boundary, not a flaw.</p><ol><li>Change one variable at a time; lock everything else.</li><li>Shoot a baseline first, then the variable; at least two takes per condition.</li><li>Record failures, not only successes.</li><li>Never overwrite originals; name by date and condition.</li></ol>

<p><strong>Raw data sheet: one row per test</strong></p>
<p>Download the CSV template and log row by row. Fields: date, test ID, machine/firmware, lens, software, room temperature, method, variable, raw reading, pass/fail, failure condition, file path. Leave a reading blank rather than writing "normal".</p><p><a href="../../assets/test-protocol-template.csv">Download the test log template (CSV)</a></p>

<p><strong>01 Rolling shutter / jelly</strong></p>
<p><strong>Purpose:</strong> Whether straight lines skew during a fast pan, and how read speed relates to shutter.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Tripod, 24mm wide, pan left and right for two seconds; repeat at 1/50, 1/100 and 1/200 on the same vertical line.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>At 1/50, lines remain acceptable and do not turn into a leaning tower.</td></tr></tbody></table></div><p class="muted">Known failure: Reading the spec sheet only, with no pan. This page records the method; it does not print unmeasured data.</p>

<p><strong>02 Low-light noise and dual native ISO</strong></p>
<p><strong>Purpose:</strong> Shadow noise, the dual-native ISO switch point, and whether skin stays usable.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Fix aperture and shutter, step ISO from native to 3200 on a grey card and a face; disable denoise.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>ISO 3200 skin is readable; shadows show no obvious blocking.</td></tr></tbody></table></div><p class="muted">Known failure: Judging on a screen without logging ISO. This page records the method; it does not print unmeasured data.</p>

<p><strong>03 Autofocus breathing and tracking</strong></p>
<p><strong>Purpose:</strong> Whether eye/object transitions hunt and whether low light still tracks.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Walk a person from 1m to 3m and out of frame; repeat in low light and backlight.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Transitions do not hunt; low light still tracks.</td></tr></tbody></table></div><p class="muted">Known failure: Shooting only static objects. This page records the method; it does not print unmeasured data.</p>

<p><strong>04 Lens breathing and parfocal</strong></p>
<p><strong>Purpose:</strong> Whether focus shifts or the frame zooms during a zoom.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Lock the camera, focus on a chart, zoom from wide to tele and back.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Focus remains acceptable through the zoom; no obvious scale change.</td></tr></tbody></table></div><p class="muted">Known failure: Judging a single frame without zooming. This page records the method; it does not print unmeasured data.</p>

<p><strong>05 Preamp noise and gain</strong></p>
<p><strong>Purpose:</strong> Recorder/mic preamp noise and gain structure.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Record 30 seconds of room tone, normal speech and a close shout in a quiet room.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Normal speech peaks at -12dBFS; quiet gaps have no obvious hiss.</td></tr></tbody></table></div><p class="muted">Known failure: Listening without soloing the track. This page records the method; it does not print unmeasured data.</p>

<p><strong>06 ND colour cast</strong></p>
<p><strong>Purpose:</strong> Whether ND shifts colour, vignettes, or matches its marked stop.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Shoot a white wall/grey card with and without ND at the same aperture; repeat at the wide end.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>White wall stays neutral; corners do not darken noticeably.</td></tr></tbody></table></div><p class="muted">Known failure: Trusting the filter marking without a white wall. This page records the method; it does not print unmeasured data.</p>

<p><strong>07 Sustained card/SSD write and heat</strong></p>
<p><strong>Purpose:</strong> Whether sustained writes drop speed, overheat or disconnect.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Write for thirty minutes at twice the project bitrate; log speed and temperature.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Thirty minutes at twice the project bitrate.</td></tr></tbody></table></div><p class="muted">Known failure: Measuring a ten-second peak only. This page records the method; it does not print unmeasured data.</p>

<p><strong>08 Monitor brightness and latency</strong></p>
<p><strong>Purpose:</strong> Whether brightness, colour and latency suit focus and grading.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Feed the same signal to monitor and computer; clap for latency; check brightness under a hood.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Latency within one frame; brightness and colour can be calibrated.</td></tr></tbody></table></div><p class="muted">Known failure: Reading specs without a side-by-side. This page records the method; it does not print unmeasured data.</p>

<p><strong>09 Gimbal follow and rebound</strong></p>
<p><strong>Purpose:</strong> Whether follow mode lags, rebounds, or stays stable while walking.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Balance, walk a 10m line, orbit a person and climb stairs; three takes each.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>No obvious rebound on a 10m line; stairs do not hit a limit.</td></tr></tbody></table></div><p class="muted">Known failure: Spinning in place without walking. This page records the method; it does not print unmeasured data.</p>

<p><strong>10 Export time and hardware bottleneck</strong></p>
<p><strong>Purpose:</strong> Export time, GPU/CPU/disk bottleneck, and failure conditions.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Method</th><th>Raw log</th><th>Pass line</th></tr></thead><tbody><tr><td>Export the same 4K 10-bit timeline to H.264 and ProRes; log time and utilisation.</td><td>Machine, firmware, lens, software, room temperature; record the failure condition.</td><td>Export completes and time is reproducible; one benchmark is not a conclusion.</td></tr></tbody></table></div><p class="muted">Known failure: One export with no environment log. This page records the method; it does not print unmeasured data.</p>
<!-- P5_EXTRA_START -->

<p><strong>Add: how to write one row</strong></p>
<p>Example: 2026-11-23; test RS-01; body A7S3 / firmware 2.0; lens 24mm; software NLE 1.0; room 22°C; method "2-second pan, 1/50"; variable "shutter 1/100"; raw reading "line bends 18px"; result "fail"; failure condition "fast pan"; path "/tests/RS-01.mp4". Leave a cell blank rather than writing "normal".</p>

## Conditions

<p>Failure is not "it looked bad"; it is a reproducible condition: which body, firmware, lens, temperature, card and setting. If the failure condition is vague, the test cannot be reproduced or used for a buying decision.</p><ol><li>Write the pass line first, then the failure point.</li><li>Someone else must be able to reproduce it with the same steps.</li><li>Keep failure files separately; never overwrite.</li></ol>

## Do this

Change one variable at a time; lock everything else

## Worked example

Conditions: Reproducible steps

| Step | Operation | Observable result |
|---|---|---|
| 1 | Change one variable at a time; lock everything else | [ ] Test Protocol Library: Ten Reproducible On-Set Tests |
| 2 | Shoot a baseline first, then the variable; at least two takes per condition | [ ] Source boundary and conditions are written down |
| 3 | Record failures, not only successes | [ ] Test Protocol Library: Ten Reproducible On-Set Tests |
| 4 | Never overwrite originals; name by date and condition | [ ] Test Protocol Library: Ten Reproducible On-Set Tests |

Recompute: for each of 10 protocols change only 1 variable at a time and keep at least 2 takes per condition; log a baseline of 30 seconds and a variable clip of 10 seconds, recording failures and successes in one sheet.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| These ten protocols are for people with gear, not a lab score sheet | Change one variable at a time; lock everything else | Shoot a baseline first, then the variable; at least two takes per condition | [ ] Test Protocol Library: Ten Reproducible On-Set Tests |
| These ten protocols are for people with gear, not a lab score sheet | Record failures, not only successes | These ten protocols are for people with gear, not a lab score sheet | [ ] Source boundary and conditions are written down |
| Reproducible steps | These ten protocols are for people with gear, not a lab score sheet | Example: 2026-11-23; test RS-01; body A7S3 / firmware 2.0; lens 24mm | [ ] Test Protocol Library: Ten Reproducible On-Set Tests |

## Failure and fix

These ten protocols are for people with gear, not a lab score sheet

<figure data-media-id="tools-test-protocols-deep-check">
  <img src="/images/diagrams/en/tools-test-protocols-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Reproducible steps", with "These ten protocols are for people with gear, not a lab score sheet" as the first action and "[ ] Test Protocol Library: Ten Reproducible On-Set Tests" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Test Protocol Library: Ten Reproducible On-Set Tests" and note the date, conditions and observed result while running "Test Protocol Library: Ten Reproducible On-Set Tests". If any of the three items does not match, return to step one and write down why.

## Check

- [ ] Test Protocol Library: Ten Reproducible On-Set Tests
- [ ] Source boundary and conditions are written down

<!-- P5_EXTRA_START -->

- Apply the Test Protocol Library: Ten Reproducible On-Set Tests check to one new case and write down the evidence.
- Log the inputs, observations, and result for the Test Protocol Library: Ten Reproducible On-Set Tests exercise so another person can repeat it.
- State one case where Test Protocol Library: Ten Reproducible On-Set Tests does not apply and name the method to use instead.

## Reusable output

<a href="../../assets/templates/test-protocols-record.en.md" download>Download the test protocols work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.



<figure class="article-photo" data-media-id="photo-tools-redonecamera" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-redonecamera-400.webp 640w, /assets/media/derived/photo-tools-redonecamera-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-redonecamera-800.webp" alt="Licensed stock context photo related to Test Protocol Library: Ten Reproducible On-Set Tests (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Test Protocol Library: Ten Reproducible On-Set Tests. <span class="media-credit">Photo: Non-dropframe (talk) / Non-dropframe at en.wikipedia · CC BY 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-blackmagic-pocket-cinema-camera-4k-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-blackmagic-pocket-cinema-camera-4k-2-400.webp 640w, /assets/media/derived/photo-tools-blackmagic-pocket-cinema-camera-4k-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-blackmagic-pocket-cinema-camera-4k-2-800.webp" alt="Licensed stock context photo related to Test Protocol Library: Ten Reproducible On-Set Tests (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Test Protocol Library: Ten Reproducible On-Set Tests. <span class="media-credit">Photo: Wikimedia Commons contributor · CC-BY-SA-4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [The Crew Is Fighting](https://tvcn.org/en/article/method-crew-conflict/) upstream, [Hard light on location: hard, mixed, practical](https://shoot.tvcn.org/en/article/deep-hard-light/) downstream and [Media Bay: Offload and Name on Set](https://tools.tvcn.org/en/article/set-mediabay/) sideways.

## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "How to use: say "not measured" when it is not measured" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "02 Low-light noise and dual native ISO" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
<!-- SOURCES_END -->


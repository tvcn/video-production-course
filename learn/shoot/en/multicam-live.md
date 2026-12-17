---
id: shoot.multicam.multicam-live.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.multicam.multicam-live
translation_status: reviewed
title: 'Multicam and Live: Lock Timecode, Return, and Recording First'
summary: Multicam is not more cameras. It is three cameras on one timeline, one return, and one audio plan. If any link lacks a backup, directing turns into guessing.
slug: multicam-live
aliases:
- multicam-live
canonical_site: shoot
canonical_path: /en/article/multicam-live/
status: published
diagram: /images/diagrams/en/multicam-live.svg
diagram_alt: Multicam and live signal-chain diagram
diagram_caption: 'Diagram: every signal needs a source, a record, and a monitor. A program feed without ISO recording is not multicam.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Tech Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S67
- S28
- S23
test_context: 'Review setup: Windows 11 workstation; Sony FX3 / Canon R5 public menus and samples; lens claims follow page labels, not every lens tested.'
known_failures: 'Known failures: menus and firmware differ; uncalibrated color temperature/monitors cause misreads.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [shoot.multicam.multicam-sync, shoot.camera.nd-filter, post.color.color]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="multicam-live-core">
  <img src="/images/diagrams/en/multicam-live.svg" alt="Multicam and live signal-chain diagram">
  <figcaption>Diagram: every signal needs a source, a record, and a monitor. A program feed without ISO recording is not multicam.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:Multicam is not more cameras. It is three cameras on one timeline, one return, and one audio plan. If any link lacks a backup, directing turns into guessing.

<p><strong>Steps to run</strong></p>
1. Every camera has one role, and at least one holds the wide
2. All cameras share frame rate, shutter, and white balance
3. Timecode or clap sync is proven in rehearsal
4. Program and ISO record separately, with two cards or recorders
5. Tally, return, and comms are rehearsed at least once
6. Failure plan names people and replacement cables

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>First decision: when multicam is worth it</strong></p>
<p>Use multicam only when something happens once and cannot be repeated: a ceremony, a match, a performance; when a continuous take matters; or when someone must switch live for an audience. An interview that merely wants another angle is cheaper and safer shot twice with one camera.</p><p>Write a camera-role sheet: A holds the wide and the main action, B holds reactions and close-ups, C holds inserts, hands, or roams. Each camera answers one question so the director knows when to cut. Three medium shots are one camera.</p>

<p><strong>Signal chain: draw the interfaces before the frames</strong></p>
<p>Draw the chain on one page: where each camera leaves, which switcher it enters, where it records, and which monitor gets return. Consumer HDMI connectors have no lock and fail when bumped; use SDI where possible, and add a locking sleeve plus a spare HDMI cable where not. Test any run over 15 metres before dressing the set.</p><p>Keep program and ISO recording separate: program is what the audience sees; clean ISO is what post can rescue. Program only leaves no second choice; ISO only means no one sees the finished show. Two recorders, two cards—not one card counted twice.</p>

<p><strong>Timecode and sync: put three cameras on one timeline</strong></p>
<p>The most expensive multicam error is not composition; it is three tracks that do not align. Use one timecode generator when possible. If not, clap in front of every camera and align by audio waveform in post. That is a rescue, not a workflow.</p><p>Lock frame rate, shutter, and white balance before rolling. Mixed frame rates confuse switchers and recorders; mixed white balance makes skin jump on every cut. Shoot ten seconds of the same grey card on every camera so post has one manual anchor.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Multicam and Live: Lock Timecode, Return, and Recording First"; it does not replace Multicam Sync: Timecode and a Camera Map, ND Filter: Wide Open in Daylight, Color: Match First, Style Second. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Run one full rehearsal before recording: the director calls "camera three standby," every operator answers, tally lights, and return appears | This page only covers "Multicam and Live: Lock Timecode, Return, and Recording First"; it does not replace Multicam Sync: Timecode and a Camera Map, ND Filter: Wide Open in Daylight, Color: Match First, Style Second. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Every camera has one role, and at least one holds the wide | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

Every camera has one role, and at least one holds the wide

## Worked example

Case: a 2-hour industry forum with 3 cameras and 1 switcher. Before rolling, lock all 3 cameras to one timecode generator and record ISO on every camera; feed the switcher from 1 separate audio recorder. Rehearse Tally and return feeds once, then confirm all 3 pictures are in sync on the return monitor using the same count. If one camera's audio drifts 12 seconds, relink the edit to the independent recorder track.

Recheck: 2 hours, 3 cameras, 1 timecode source, 1 independent recorder. Check the recorded files against these four conditions; any camera without locked timecode or ISO is not a multicam deliverable.

## Decision table
| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Three cameras shoot independently and nobody owns the wide | Give every camera one role and keep at least one on the wide | Prepare three failure plans: which line to swap if one dies | Every camera has one role and at least one holds the wide |
| Same frame rate, shutter and white balance but no one has proven timecode | In rehearsal the director calls camera three standby and each operator answers | Run this through a two-hour industry forum rehearsal | All cameras share frame rate, shutter, and white balance |
| Multicam is not more cameras | In rehearsal confirm each answer, tally light, and return feed | The real cost was not one timecode cable; it was three people aligning waveforms for two days | Timecode or clap sync is proven in rehearsal |

## Failure and fix

<p>Run one full rehearsal before recording: the director calls "camera three standby," every operator answers, tally lights, and return appears. Without this, everyone hunts for their own frame when the show starts. Put return where the operator can see it without turning away from the lens.</p><p>Prepare three failure plans: which cable replaces a dead one, who takes over a dead camera, and what covers a lost audio feed. Put names on the plan, not "everyone watch out." Live has no retake, only cuts.</p>

<p>A two-hour industry forum used three cameras with no timecode and audio only on A. The show looked fine on set; in post, B and C drifted twelve seconds, applause no longer matched, and every cut was off. The fix was to rebuild on A audio and discard most of B and C.</p><p>The real cost was not one timecode cable; it was three people aligning waveforms for two days. Put "sync test" in the multicam budget, or the saved cable money returns double in post.</p>

## Reusable output

<a href="../../assets/templates/multicam-live-record.en.md" download>Download the Multicam and Live: Lock Timecode, Return, and Recording First work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<figure data-media-id="shoot-multicam-live-deep-check">
  <img src="/images/diagrams/en/shoot-multicam-live-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Same frame rate, shutter and white balance but no one has proven timecode", with "In rehearsal the director calls camera three standby and each operator answers" as the first action and "All cameras share frame rate, shutter, and white balance" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Every camera has one role, and at least one holds the wide." and note the date, conditions and observed result while running "Every camera has one role, and at least one holds the wide.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Low: one switcher, two cameras, camera audio, ¥3,000–8,000/day for an internal stream. Mid: three cameras, SDI, timecode, separate audio, ISO record, ¥8,000–20,000/day. High: four-plus cameras, director team, comms, return, dual recorders, ¥20,000–60,000/day. Excludes venue, dedicated network, and travel.</p>

<ul><li>Every camera has one role, and at least one holds the wide.</li><li>All cameras share frame rate, shutter, and white balance.</li><li>Timecode or clap sync is proven in rehearsal.</li><li>Program and ISO record separately, with two cards or recorders.</li><li>Tally, return, and comms are rehearsed at least once.</li><li>Failure plan names people and replacement cables.</li></ul>





<figure class="article-photo" data-media-id="photo-shoot-hugo-jaeggi-film-crew-bw" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-400.webp 640w, /assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-800.webp" alt="Licensed stock context photo related to Multicam and Live: Lock Timecode, Return, and Recording First (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam and Live: Lock Timecode, Return, and Recording First. <span class="media-credit">Photo: Jérôme Depierre · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-400.webp 640w, /assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-800.webp" alt="Licensed stock context photo related to Multicam and Live: Lock Timecode, Return, and Recording First (not a test of this page)" width="1280" height="764" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Multicam and Live: Lock Timecode, Return, and Recording First. <span class="media-credit">Photo: Mblegacy · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Directing Debut: Protect Performance Before Coverage](https://story.tvcn.org/en/article/directing-debut/) upstream, [Blockout: Proportions and Camera First](https://animation.tvcn.org/en/article/blockout/) downstream and [Multicam: sync, coverage, blocking](https://shoot.tvcn.org/en/article/deep-multicam/) sideways.

## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "First decision: when multicam is worth it" section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Signal chain: draw the interfaces before the frames" section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Timecode and sync: put three cameras on one timeline" section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->


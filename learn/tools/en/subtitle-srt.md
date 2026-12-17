---
id: tools.tutorial.subtitle-srt.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.subtitle-srt
translation_status: reviewed
title: 'SRT Subtitles: Encoding, Timing, Punctuation'
summary: SRT needs UTF-8, timing, and punctuation; wrong encoding shows garbage on
  platform.
slug: subtitle-srt
aliases:
- subtitle-srt
canonical_site: tools
canonical_path: /en/article/subtitle-srt/
status: published
diagram: /images/diagrams/en/subtitle-srt.svg
diagram_alt: 'Structure diagram for SRT Subtitles: Encoding, Timing, Punctuation.'
diagram_caption: Watch "Save as UTF-8." and "Time to the millisecond."; judge whether
  the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.sync-multicam, tools.test.test-protocols, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S68
- S29
- S29
---
<!-- DEEP_DIVE_START -->
<p>SRT subtitles protect UTF-8 encoding, timing, and punctuation; wrong encoding shows garbage on platforms.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="subtitle-srt-core">
  <img src="/images/diagrams/en/subtitle-srt.svg" alt="Structure diagram for SRT Subtitles: Encoding, Timing, Punctuation.">
  <figcaption>Watch "Save as UTF-8." and "Time to the millisecond."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-subtitle-srt-deep-check">
  <img src="/images/diagrams/en/tools-subtitle-srt-check-en.svg" width="1280" height="720" alt="SRT Subtitles: Encoding, Timing, Punctuation three-step field check diagram">
  <figcaption>Compare these three checks before starting: Save as UTF-8; Time to the millisecond. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:For "SRT Subtitles: Encoding, Timing, Punctuation", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows

Conclusion:SRT needs UTF-8, timing, and punctuation; wrong encoding shows garbage on platform.

<p><strong>Three causes</strong></p>
<p>For "SRT Subtitles: Encoding, Timing, Punctuation", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Cause</th><th>Signal on set</th><th>Five-minute test</th></tr></thead><tbody><tr><td>Wrong encoding</td><td>UTF-8 saved as GBK shows garbage on the platform</td><td>Export UTF-8 without BOM</td></tr><tr><td>Timeline drift</td><td>Wrong frame rate or start time makes later lines drift</td><td>Convert by frame rate and check in a player</td></tr><tr><td>Line length/punctuation</td><td>Long lines and mixed punctuation exhaust the reader</td><td>12–16 characters per line, two lines max</td></tr></tbody></table></div>

<p><strong>On-set diagnosis</strong></p>
<ol><li>Confirm UTF-8 in a text editor, not the system default.</li><li>Watch the whole file in the target player and note the first drift.</li><li>Measure the longest line; split anything over sixteen characters.</li></ol>

<p><strong>Fix</strong></p>
<p>SRT is the simplest subtitle format and the easiest place to fail on encoding, frame rate and line length. Make it readable before translating it.</p><ol><li>Use UTF-8 without BOM; do not save from Word.</li><li>Convert the timeline at the project frame rate and check first and last cues.</li><li>Keep 12–16 characters per line, two lines max; never break mid-word.</li><li>Use one punctuation system consistently, not a mix.</li></ol>

<p><strong>Boundary</strong></p>
<p>This page only covers "SRT Subtitles: Encoding, Timing, Punctuation"; it does not replace Multicam Sync: Timecode and Clap, Test Protocol Library: Ten Reproducible On-Set Tests, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Save as UTF-8 with millisecond timing | This page only covers "SRT Subtitles: Encoding, Timing, Punctuation"; it does not replace Multicam Sync: Timecode and Clap, Test Protocol Library: Ten Reproducible On-Set Tests, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Save as UTF-8 | Do not save Chinese SRT as ANSI; platforms show question marks |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Save as UTF-8 with millisecond timing. Keep each subtitle under two lines and sixteen characters per line.</p>

<ol><li>Save as UTF-8.</li><li>Time to the millisecond.</li><li>No more than two lines per caption, sixteen characters per line.</li></ol>

## Worked example

Reproduce once with this page's object: Save as UTF-8.

Recompute: save as UTF-8, align captions to 1 frame, check timecodes on 3 lines, and review 30 seconds of footage within 5 minutes.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "SRT Subtitles: Encoding, Timing, Punctuation"; it does not replace Multicam Sync: Timecode and Clap, Test Protocol Library: Ten Reproducible On-Set Tests, Composition: Tell the Eye Where to Look | Save as UTF-8. | Time to the millisecond. | The file is UTF-8 and Chinese renders correctly. |
| Do not save Chinese SRT as ANSI; platforms show question marks | No more than two lines per caption, sixteen characters per line | Check 1 is only staged ("The file is UTF-8 and Chinese renders correctly | Timing is to the millisecond with no overlaps. |
| SRT needs UTF-8 | For "SRT Subtitles: Encoding, Timing, Punctuation", check three directions first. Change one variable, record a 30-second comparison, and see which link the change follows | With "SRT Subtitles: Encoding, Timing, Punctuation", these three moves make it worse | Captions stay within two lines of sixteen characters with punctuation. |

## Failure and fix

<p>Do not save Chinese SRT as ANSI; platforms show question marks.</p>

<p>With "SRT Subtitles: Encoding, Timing, Punctuation", these three moves make it worse. Pick one replacement action and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Ship machine translation</td><td>Word order and terms are wrong and the viewer cannot follow</td><td>Do at least one human pass</td></tr><tr><td>Fill one line</td><td>The viewer cannot finish reading and the subtitle covers the image</td><td>Split into two lines</td></tr><tr><td>Overlapping cues</td><td>Two subtitles appear at once</td><td>Check in/out times</td></tr></tbody></table></div>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("The file is UTF-8 and Chinese renders correctly"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Timing is to the millisecond with no overlaps"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not save Chinese SRT as ANSI; platforms show question marks.</li></ul>

## Reusable output

<a href="../../assets/templates/subtitle-srt-record.en.md" download>Download the SRT Subtitles: Encoding, Timing, Punctuation work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "SRT Subtitles: Encoding, Timing, Punctuation"; it does not replace Multicam Sync: Timecode and Clap, Test Protocol Library: Ten Reproducible On-Set Tests, Composition: Tell the Eye Where to Look", with "Save as UTF-8." as the first action and "The file is UTF-8 and Chinese renders correctly." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Save as UTF-8.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Acceptance is not "it feels better"; all four must be identifiable, playable and logged.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Check</th><th>Pass line</th><th>Log</th></tr></thead><tbody><tr><td>Encoding</td><td>UTF-8 without BOM; no garbling</td><td>Text editor</td></tr><tr><td>Sync</td><td>First and last cue within one frame</td><td>Player check</td></tr><tr><td>Line length</td><td>No line over sixteen characters; two lines max</td><td>Longest-line count</td></tr><tr><td>Punctuation</td><td>One system throughout</td><td>Read-through</td></tr></tbody></table></div><aside class="regional-note"><p><strong>Regional note for US / UK / EU readers</strong></p><p>This English page keeps mainland-China examples where they are part of the method. Read platform names as examples, not as the only market: Douyin ↔ TikTok/Reels, Bilibili ↔ YouTube, Xiaohongshu ↔ Instagram/Pinterest; RMB figures are not converted here. Voltage, plug, warranty, import duty and radio certification differ by market; check the local spec sheet before ordering gear or batteries.</p></aside>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The file is UTF-8 and Chinese renders correctly.</li><li><strong>2.</strong> Timing is to the millisecond with no overlaps.</li><li><strong>3.</strong> Captions stay within two lines of sixteen characters with punctuation.</li></ul>

<ul><li>The file is UTF-8 and Chinese renders correctly.</li><li>Timing is to the millisecond with no overlaps.</li><li>Captions stay within two lines of sixteen characters with punctuation.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Save as UTF-8.". Record two numbers: what you need and what the gear actually gives.</p>



<figure class="article-photo" data-media-id="photo-tools-compulite-animator" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-compulite-animator-400.webp 640w, /assets/media/derived/photo-tools-compulite-animator-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-compulite-animator-800.webp" alt="Licensed stock context photo related to SRT Subtitles: Encoding, Timing, Punctuation (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: SRT Subtitles: Encoding, Timing, Punctuation. <span class="media-credit">Photo: Stage Lighting Museum/Dan Redler · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-400.webp 640w, /assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-ravensburg-konzerthaus-lichtpult-strand-lighting-800.webp" alt="Licensed stock context photo related to SRT Subtitles: Encoding, Timing, Punctuation (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: SRT Subtitles: Encoding, Timing, Punctuation. <span class="media-credit">Photo: Photo: Andreas Praefcke · CC BY 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [The Subtitles Are Hard to Read](https://tvcn.org/en/article/method-subtitle-bad/) upstream, [Music Video Structure: The Song Is the Timeline](https://formats.tvcn.org/en/article/music-video-structure/) downstream and [Multicam Sync: Timecode and Clap](https://tools.tvcn.org/en/article/sync-multicam/) sideways.

## References and further reading

- [S68] [W3C: WebVTT](https://www.w3.org/TR/webvtt1/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against WebVTT caption format, not platform review rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->


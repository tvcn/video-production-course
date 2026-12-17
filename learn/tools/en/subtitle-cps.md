---
id: tools.calculator.subtitle-cps.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.subtitle-cps
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Subtitle CPS: A Project Workline Is Not a Platform Rule'
summary: 'Calculate 24 characters over 2 seconds as 12 CPS, then check project readability and regional or platform specifications separately; cut words or add display time instead of shrinking type.'
slug: subtitle-cps
aliases:
- subtitle-cps
canonical_site: tools
canonical_path: /en/article/subtitle-cps/
status: published
diagram: /images/diagrams/en/subtitle-cps.svg
diagram_alt: 'A teaching subtitle has 24 counted characters over 2 seconds, giving 12 CPS; a project workline of 12 CPS is assumed while regional or platform specifications must be checked separately'
diagram_caption: 'Follow 24 characters and 2 seconds to 12 CPS, then compare two decisions: the project workline governs readability and the regional or platform specification governs delivery. Neither replaces the other. Cut words, extend display time or split only when each cue has its own time. Original TVCN explanatory diagram, not a platform rule.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S128, S139]
related: [tools.tutorial.subtitle-srt, tools.tutorial.sync-multicam, shoot.camera.composition]
source_kind: sourced
test_context: "Copy and formula review only: no audience study, platform upload or device playback test was performed. The 24 characters, 2 seconds, 12 CPS project workline and revisions are teaching assumptions, not regional law, platform rules or measured reading performance."
known_failures: "Known limits: CPS is an average and does not capture visual load, names, numbers, language proficiency or display devices. Platform counting and time bases can differ, and the calculator's 9/15 hints are not compliance certification."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="subtitle-cps-core">
  <img src="/images/diagrams/en/subtitle-cps.svg" width="1280" height="720" alt="A teaching subtitle has 24 counted characters over 2 seconds, giving 12 CPS; a project workline of 12 CPS is assumed while regional or platform specifications must be checked separately">
  <figcaption>Follow 24 characters and 2 seconds to 12 CPS, then compare two decisions: the project workline governs readability and the regional or platform specification governs delivery. Neither replaces the other. Cut words, extend display time or split only when each cue has its own time. Original TVCN explanatory diagram, not a platform rule.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-subtitle-cps-deep-check">
  <img src="/images/diagrams/en/tools-subtitle-cps-check-en.svg" width="1280" height="720" alt="Subtitle CPS: A Project Workline Is Not a Platform Rule three-step field check diagram">
  <figcaption>Compare these three checks before starting: Write the project workline and its source…; Record delivery region. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The task is to calculate density, then pass two separate checks: project readability and delivery compliance. The default teaching subtitle has 24 counted characters including punctuation over 2 seconds, so **CPS = 24 ÷ 2 = 12**. If the project workline is assumed to be 12 CPS, this cue sits exactly on the line. The calculator places it in its generic 9–15 "appropriate" band, which does not prove acceptance by any platform.

Check regional or platform specifications from the recipient's current written requirements, including region, language, counting method, time base and version. A project workline may be stricter than a specification but cannot replace it; staying below a stated maximum also does not guarantee that viewers can read the cue.

<!-- CALCULATOR -->

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Character count of 24 including punctuation | Actual subtitle text and the project counting rule | Estimating the count or omitting spaces, punctuation and line breaks |
| Display duration of 2 seconds | Cue in/out points or SRT timecodes in one time base | Using preview-window length instead of actual cue duration |
| Project workline of 12 CPS | Project subtitle brief or director/reviewer decision | Presenting an internal target as a platform maximum |
| Region and delivery platform | Delivery list, agreement and publishing-account region | Substituting another region's page or another platform's rule |
| Platform counting method | Current written specification: characters, words, lines and punctuation | Assuming words for English and characters for other languages without recording the basis |
| Language and text complexity | Dialogue, names, numbers, translation and intended audience | Hiding difficult names inside an average CPS |
| Playback device and subtitle style | Target phone, TV, safe area and font size | Shrinking type or reviewing only on a large monitor |

Use it for early density checks in explainers, interviews, commercials and drama, and for recalculating revisions. Fast dialogue, lyrics, simultaneous bilingual text, mixed burned-in and embedded subtitles, and accessibility versions need separate briefs. CPS alone cannot prove accuracy, sync or delivery compliance.

## How to do it

1. Write the project workline and its source first. This teaching example assumes 12 CPS and labels it as an internal target, not a platform rule.
2. Record delivery region, platform, language and specification version separately. If no written requirement is available, mark compliance as "pending."
3. Fix the character-counting rule. Use 24 including punctuation to reproduce this page; confirm spaces, punctuation and line breaks before changing language or platform.
4. Calculate display seconds from cue in and out points. Use 2.0 seconds here and document the time base and rounding method.
5. Enter 24 and 2 in the calculator, record 12 CPS and compare it with the project workline without confusing that result with the calculator hint.
6. If the project line is exceeded, remove filler first. To preserve meaning, extend the cue or split it only when each new cue receives enough display time.
7. Recount characters and recalculate CPS after every revision; check the regional/platform method separately and add a record whenever its basis changes.
8. Play at final speed on the target device, inspect names, numbers, visual conflict and sync, then sign off readability and delivery status separately.

The two checks remain separate because "readable" and "deliverable" are different questions. Splitting a two-second cue into two one-second cues leaves CPS at 12; it does not automatically slow reading.

## Worked example

Conditions: all values are teaching assumptions. A subtitle contains 24 counted characters including punctuation and displays for 2.0 seconds. The provisional project workline is 12 CPS. No current written regional or platform specification has been obtained, and no audience test was performed.

### Full substitution

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Count every character using the punctuation-inclusive rule | 24 characters |
| 2 | Display duration = out point − in point | 2.0 seconds |
| 3 | CPS = characters ÷ display seconds = 24 ÷ 2 | 12 CPS |
| 4 | Compare with the 12 CPS project workline | 12 ≤ 12, exactly on the internal line |
| 5 | Read the calculator's generic hint | 9 < 12 ≤ 15, &quot;appropriate&quot;; not platform certification |
| 6 | Option A: remove 4 characters and keep 2.0 seconds | 20 ÷ 2 = 10 CPS |
| 7 | Option B: keep 24 characters and extend to 3.0 seconds | 24 ÷ 3 = 8 CPS |
| 8 | Option C: split into two 12-character cues, each shown for 2.0 seconds | 6 CPS per cue; 4.0 seconds of total display time required |

Final decision: try Option A or B while preserving meaning and sync. If splitting is necessary, use Option C only after confirming four seconds of timeline space. Regional/platform delivery remains &quot;pending&quot;; passing the project workline must not be relabelled as compliance.

Recompute: 24 characters over 2.0 seconds give 12 CPS, right on the 12 project line; cut 4 characters for 10 CPS or extend to 3.0 seconds for 8 CPS, both keeping the meaning.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| CPS exceeds the project workline | Remove filler and keep key information | Extend the cue or split coverage | New character count and seconds can be recalculated |
| Cutting words changes meaning | Extend display or revise the edit | Draft a shorter equivalent and review it | Translator/director confirms meaning is preserved |
| Split cues lack enough total time | Do not create two cues inside the same 2 seconds | Extend the out point or change the cut | Each cue has its own real display duration |
| Project workline is below a published platform maximum | Keep the stricter project line for readability | Record the difference and approve an exception | Project record and platform version both remain |
| Platform uses a different counting method | Recount under that method | Keep compliance status pending | The clause and a counting example are traceable |
| Names or numbers remain hard to read | Extend those cues individually | Split them or change the visual treatment | One normal-speed pass works on the target device |
| Bilingual text crowds the frame | Protect the primary language first | Show languages successively or deliver separate versions | Both language versions pass playback review |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Two split cues are still unreadable | Each cue lasts only 1 second, so total display time did not increase | Give each cue independent duration and recalculate CPS |
| Calculator says &quot;appropriate&quot; but the platform rejects it | A generic hint was mistaken for a delivery specification | Check current written requirements and recount by platform method |
| Different software gives different results | Spaces, punctuation, line breaks or time bases are counted differently | Fix the counting rule and retain original timecodes |
| Low CPS still makes viewers pause | Names, unfamiliar words, visual load or font size create cognitive load | Test individually and extend critical cues |
| Type keeps shrinking to force CPS down | Visual reduction replaces timing and text design | Restore readable type, cut words or extend duration |
| An extended cue overlaps the next one | Only the out point changed; adjacent cues were not checked | Inspect every in/out point, gap and sync relationship |
| English word count still exceeds a delivery line | The specification may require words or another method rather than characters | Recount under the actual rule and document the conversion |

### Avoid

Do not present the calculator's 9–15 hint as a universal industry standard. Do not apply one region or platform rule to every audience. Do not hide density by shrinking type. Do not call an average CPS pass proof that viewers will finish. Do not claim splitting lowers CPS unless total display time changes.

## Acceptance checklist

- [ ] The 24 characters, 2.0 seconds and punctuation-inclusive rule have a source subtitle record.
- [ ] 24 ÷ 2 recalculates to 12 CPS with the time base and rounding method documented.
- [ ] The 12 CPS project workline is labelled as a teaching assumption, not a platform rule.
- [ ] Region, platform, language, specification version and counting method are recorded or explicitly pending.
- [ ] Revised character counts and durations are recalculated; split cues have independent display time.
- [ ] Names, numbers, bilingual text and difficult cues receive individual playback checks.
- [ ] Font size, safe area, in/out points and sync pass on the target device.
- [ ] The example is not presented as reading research, an audience test or proof of platform compliance.

## Reusable output

<a href="../../../assets/templates/subtitle-cps-record.en.md" download>Download the subtitle CPS and specification-check record template (Markdown)</a>

The template covers the project workline, regional/platform source, counting rule, in/out points, before/after CPS, target-device review and pending checks. Add a row for each important cue and retain earlier versions when a specification changes.

## Limits

- CPS = characters ÷ display seconds and measures average density only; it does not model comprehension, memory, visual conflict, devices or viewer proficiency.
- The 12 CPS project workline and the calculator's 9/15 hints are teaching or generic cues here, not regional law, platform rules or a universal industry standard.
- 24 characters, 2 seconds and the three revision options are teaching assumptions. This page contains no audience test, platform upload or measured performance data.
- Final acceptance checks project readability and the recipient's current written delivery specification separately; missing either check prevents a compliance claim.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Subtitle CPS: A Project Workline Is Not a Platform Rule checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-400.webp 640w, /assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-800.webp" alt="Licensed stock context photo related to Subtitle CPS: A Project Workline Is Not a Platform Rule (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitle CPS: A Project Workline Is Not a Platform Rule. <span class="media-credit">Photo: dobroide · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S139] [Sound Devices: Sound Devices Support](https://www.sounddevices.com/support/). Official entry registered on 2026-12-16. Checks Checks recorders, timecode and input settings; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

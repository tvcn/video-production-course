---
id: post.editing.subtitles.en
site: post
type: article
lang: en
route_role: core
translation_key: post.editing.subtitles
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Subtitles: Help Them Read, Not Just Transcribe"
summary: "Lock the master and counting rules before compressing, breaking and timing text. Keep names, numbers and negations; rewrite or retime overloaded cues instead of shrinking type."
slug: subtitles
aliases: [subtitles, caption layout, caption timing]
canonical_site: post
canonical_path: /en/article/subtitles/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: [edit, output]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/subtitles.svg
diagram_alt: "Subtitle workflow: lock the master and counting rules, compress and break by meaning, calculate reading speed, check safe placement, export and verify in the target player."
diagram_caption: "Confirm the language and viewing task before breaking lines by meaning; compress, split or retime overloaded cues rather than shrinking type, then verify in the target player. Original TVCN process diagram, not a platform rule."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.titles.title-design, post.vfx.tracking, shoot.camera.composition]
sources:
- S68
- S06
- S29
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="subtitles-core">
  <img src="/images/diagrams/en/subtitles.svg" width="1280" height="720" alt="Subtitle workflow: lock the master and counting rules, compress and break by meaning, calculate reading speed, check safe placement, export and verify in the target player.">
  <figcaption>Confirm the language and viewing task before breaking lines by meaning; compress, split or retime overloaded cues rather than shrinking type, then verify in the target player. Original TVCN process diagram, not a platform rule.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-subtitles-deep-check">
  <img src="/images/diagrams/en/post-subtitles-check-en.svg" width="1280" height="720" alt="Subtitles: Help Them Read, Not Just Transcribe three-step field check diagram">
  <figcaption>Compare these three checks before starting: Create a master card; Write the counting rules. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Subtitles are a semantic layer for reading, not a verbatim transcript. Lock the master, target language, playback destination and counting rules before compressing, breaking, timing and placing text. Names, numbers, negations and speaker changes must survive. When a cue cannot be read, remove filler, split at a complete thought or use a natural pause before extending its duration. Do not force it in by shrinking type.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| The master is locked and identifiable | Filename, controlled version or SHA-256, duration | Timing against an old cut and drifting after export |
| Frame rate, start timecode and timebase are clear | Sequence settings and master technical data | Converting 24 fps frame counts directly to 25 fps |
| The subtitle task is defined | Brief: translation, SDH, open captions or platform track | Putting hearing-access information into an ordinary translation track |
| Language and regional requirements are known | Current official platform page, account region and review date | Substituting another region's rules or community experience |
| Counting rules are repeatable | Project sheet: punctuation, spaces, Han characters and Latin letters | Changing the algorithm whenever a cue fails |
| Minimum screen and safe area are known | Target aspect ratio, phone preview and player cropping | Checking only a large 16:9 screen |

Use this workflow for short films, interviews, documentaries, lessons and social video. Basic sentence breaking, timecode and subtitle import/export are prerequisites. Title design, tracking and composition remain separate jobs; subtitles cannot repair missing narrative information in those layers.

## How to do it

1. Create a master card. Record version, frame rate, start timecode, duration, aspect ratio, destination, language, subtitle type and release region. Pause format selection while the specification is unresolved.
2. Write the counting rules. State whether visible characters, letters, digits, spaces and punctuation count, plus line and reading-rate limits and the smallest screen. Attach a source to every limit; do not present suggestions as platform rules.
3. Keep the semantic spine. Mark names, numbers, units, negations, turns and speaker changes before deleting repetition, filler and nonessential verbal habits. Translation also needs terminology and target-language review.
4. Group by meaning. Give each cue one readable unit and break at clauses, turns or action boundaries, not between an article and noun, number and unit, or negation and the word it modifies. Group first, then check line length.
5. Calculate reading speed. Duration equals out point minus in point; characters per second equals visible characters under the project rule divided by duration. If overloaded, compress first, split second and use inter-line pauses third. Do not change text and timing together and then judge by feel.
6. Place and identify speakers. Avoid mouths, hands and key action; use sufficient contrast and a stable weight. Mark two-person dialogue with a name or position, never color alone. Check vertical layouts against player controls.
7. Export and re-import. Choose the format required by the destination, then import it back or upload a test package. Check language labels, line breaks, encoding, timecode and retained styling.
8. Run continuous acceptance. Play from start to finish on the smallest target screen and actual player. Check sync, readability, obstruction and sound information; opening, middle and ending spot checks do not replace full playback.

Rules before rewriting prevent repeated disputes over counting. Meaning before layout prevents a line-length target from splitting a negation or name.

## Worked example: turning one fast line into two cues

Conditions: fictional 24 fps non-drop-frame master, 16:9 picture and a phone preview. The English project temporarily uses no more than 42 visible letters and digits per line, two lines per cue and a 17-character-per-second ceiling. These are project working lines, not platform standards. The draft is "The delivery date is not confirmed; we need to confirm responsibility before signing." It contains 71 letters and digits when spaces and punctuation are excluded.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Show all 71 counted characters for 4.0 seconds | 71 ÷ 4.0 = 17.75 characters per second, above the project line |
| 2 | Compress to "Delivery date unconfirmed." and "Confirm responsibility before signing." | The cues contain 23 and 34 counted characters; the date, responsibility and signing condition survive |
| 3 | Hold the first cue for 2.4 seconds and the second for 2.4 seconds; the second uses a 0.8-second post-line pause | 23 ÷ 2.4 ≈ 9.6; 34 ÷ 2.4 ≈ 14.2 characters per second |
| 4 | Display each cue on one line and keep "not" attached to its meaning | Both lines stay below 42 counted characters; stance precedes condition |
| 5 | Re-import the export and inspect the phone preview and bottom controls | Log sync, language label, breaks and obstruction; return only to the step that failed |

The decision is to keep the two compressed cues without shrinking type or deleting the condition. If the source has no 0.8-second pause, the second cue cannot run into the next line; resegment, remove more filler or create picture space. If the destination publishes different counting or speed rules, replace the project working lines with that region's current official specification.

## Decision table: judge whether text, timing or placement changes first

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Meaning is right but one line is too long | Split at a complete thought | Remove filler that does not change action | Read each cue alone without breaking a negation or modifier |
| Speed exceeds the limit but speech is fast | Compress filler and use pauses between lines | End before the next line begins | Recalculate characters and duration for each cue |
| A name or number is easy to misread | Keep the full name, number and unit | Standardise spelling in the term list | Verify character by character on the smallest screen and player |
| Speaker changes are unclear | Add a name or position marker | Use clear turn order and layout | Identify speakers with color removed |
| Text covers a mouth or key action | Move it to a secondary area | Reframe picture or adjust the subtitle backing | Check mouth, hands and props in the target aspect ratio |
| Open captions conflict with separate-track requirements | Export separately for each use | Keep a clean master and editable project | Re-import both versions and check version and language |
| Automatic captions miss proper names | Proof every line against the term list | Use a transcript as an aid, not an unquestioned master | Check negations, numbers, names and speakers |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Viewers read only half the meaning | A break separates a negation, number or modifier | Reorder by semantic unit, then check line length |
| A number becomes another number | Similar glyphs, a missing unit or deletion during compression | Restore the complete number and unit; proof against the term list |
| Subtitles drift later through the film | Timing used an old master or changed frame rate and start timecode | Return to the master card, unify timebase and realign |
| Text is unreadable on a phone | Type was shrunk or uses low-contrast thin strokes | Compress text first, then increase contrast and use a stable weight |
| Two speakers cannot be distinguished | Color is the only cue and layout gives no clue | Add a name or position so the distinction survives without color |
| Breaks and styling disappear after export | The format does not support them or encoding is wrong | Use a destination-supported format and re-import to verify |
| SDH misses a plot-critical sound | It was treated as an ordinary dialogue script | Add speakers and important sound events from the final mix without masking dialogue |

## Acceptance checklist: Checks

- [ ] Master version, frame rate, start timecode, duration, aspect ratio and language are recorded.
- [ ] Counting, line, speed and safe-area rules have sources and stay consistent across the project.
- [ ] Names, numbers, units, negations, turns and speaker changes are preserved.
- [ ] Every cue breaks at a complete thought without splitting key phrases.
- [ ] Text is readable on the smallest target screen and actual player without covering mouths, hands or key action.
- [ ] SDH and translation tasks are separated, with no irrelevant information mixed in.
- [ ] Re-imported or uploaded files retain encoding, breaks, timecode and language labels.
- [ ] Full playback passes, with opening, middle and ending sync samples checked.

## Reusable output: Extend the workflow

Download the subtitle production and delivery record. It includes a master card, specification sources, meaning-retention log, per-cue speed calculation, placement checks, failure fixes and a file manifest for each language and delivery batch.

<a href="../../../assets/templates/subtitles-record.en.md" download>Download the subtitle production and delivery record (Markdown)</a>

## Boundary and Limits

- Line, speed and duration values in this article are working lines for a fictional example, not universal platform rules. Use the destination's current official specification for its region.
- CPS is an average and cannot replace separate judgement for proper names, fast dialogue, children or complex syntax.
- WebVTT is a subtitle file format; it does not guarantee identical styling, positioning or sound-description support in every player.
- SDH, translation subtitles, open captions and audio description are different delivery tasks; none is a universal substitute for another.
- The example claims no audience test, reading-success rate, client approval or platform acceptance. Its results come only from the stated text, duration and rules.



<figure class="article-photo" data-media-id="photo-post-wwoz-broadcast-board-21-oct-2019" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-400.webp 640w, /assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-wwoz-broadcast-board-21-oct-2019-800.webp" alt="Licensed stock context photo related to Subtitles: Help Them Read, Not Just Transcribe (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitles: Help Them Read, Not Just Transcribe. <span class="media-credit">Photo: Infrogmation of New Orleans · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-martin-grade-florida-scenic-route-ii-color-v" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-400.webp 640w, /assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-martin-grade-florida-scenic-route-ii-color-v-800.webp" alt="Licensed stock context photo related to Subtitles: Help Them Read, Not Just Transcribe (not a test of this page)" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Subtitles: Help Them Read, Not Just Transcribe. <span class="media-credit">Photo: Rob Olivera · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [The Subtitles Are Hard to Read](https://tvcn.org/en/article/method-subtitle-bad/) upstream, [Course Video: Make Them Learn, Not Just Finish](https://formats.tvcn.org/en/article/deep-course-video/) downstream and [Pacing Is Not Speed; It Is When They Want the Next Line](https://post.tvcn.org/en/article/edit-pacing/) sideways.

## References and further reading

- [S68] [W3C: WebVTT](https://www.w3.org/TR/webvtt1/) — Accessed 2026-11-28. Used to check cue timing, file structure and format limits; it does not validate the example's character counts, reading speed or platform acceptance. · [Archived snapshot](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S06] [W3C: Captions and Subtitles](https://www.w3.org/WAI/media/av/captions/) — Accessed 2026-11-28. Used to check guidance on readability, speakers, sound information and different caption needs; delivery still follows the destination specification. · [Archived snapshot](https://web.archive.org/web/20261215230225/https://www.w3.org/WAI/media/av/captions/)
- [S29] [YouTube: Upload Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-28. Used to check upload-file and encoding delivery boundaries; it does not define universal subtitle line, timing or regional acceptance rules. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->


---
id: "main.method.method-subtitle-bad.en"
site: "main"
type: "template"
lang: "en"
route_role: core
translation_key: "main.method.method-subtitle-bad"
translation_status: ai_edited
title: "The Subtitles Are Hard to Read"
summary: "Fix subtitle errors by aligning the timebase, breaking lines by meaning, checking names and numbers, clearing obstructions and reimporting; verify the actual export in the target player."
slug: "method-subtitle-bad"
aliases:
- method-subtitle-bad
canonical_site: "main"
canonical_path: "/en/article/method-subtitle-bad/"
status: "published"
diagram: "/images/diagrams/en/method-subtitle-bad.svg"
diagram_alt: "Subtitle repair loop: align the timebase, break lines by meaning, verify names and numbers, check obstructions, reimport and review."
diagram_caption: 'This figure maps The Subtitles Are Hard to Read in order — **Record the reference; then **Check drift.** Locate a speech onset near the beginning, middle and end; compare caption onset. If error grows, address frame rate or proxies first.'
difficulty: "beginner"
stage: "field-note"
format: "handbook"
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-thumbnail-weak, main.method.method-title-boring, context.history.16mm]
source_kind: experience
test_context: "This page teaches subtitle repair. Timecodes, 25 fps, line widths, positions and character counts are teaching assumptions, not uniform platform rules or software and device measurements."
known_failures: "Variable frame rate, start offsets, proxies, software versions and player rendering produce different results. Automatic recognition can alter names and numbers, while export may replace or stack old captions; review the target file."
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<p>When subtitles are hard to read or wrong, do not reach for a thicker outline. Confirm the <strong>timebase</strong>: sequence rate, timeline start, source start and export start. Then fix <strong>semantic line breaks, proper names, numbers and obstructions</strong>, disable old subtitle layers and reimport. Every parameter and example is a teaching assumption.</p>
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="method-subtitle-bad-core">
 <img src="/images/diagrams/en/method-subtitle-bad.svg" width="1280" height="720" alt="Five-step subtitle diagram: timebase alignment, semantic line breaks, name and number checking, obstruction review and reimport playback.">
 <figcaption>This figure maps The Subtitles Are Hard to Read in order — **Record the reference; then **Check drift.** Locate a speech onset near the beginning, middle and end; compare caption onset. If error grows, address frame rate or proxies first.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-subtitle-bad-deep-check">
 <img src="/images/diagrams/en/main-method-subtitle-bad-check-en.svg" width="1280" height="720" alt="The Subtitles Are Hard to Read three-step field check diagram">
</figure>

## The tool answer
Put captions and speech on the same timeline before editing wording or position. Establish a reference with a clear speech onset, sequence rate, start timecode and export start. Break lines at meaningful phrases, keep names, numbers and negations intact, proofread automatic captions, avoid mouths, hands and interface overlays, and disable old tracks before reimport. A correct preview is not a correct delivery file.

## When to use it

| Condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Sequence rate is known | Project settings | Inferring rate from a filename |
| Source start is known | Log, sync point or waveform | Assuming every clip starts at zero |
| Time display convention is clear | Software and timecode settings | Confusing frames with seconds |
| Variable-rate footage is handled | Media inspection and sequence setup | Accumulating drift over time |
| Text can be verified | Script, speaker confirmation or authority | Trusting automatic recognition |
| Name and number list exists | Brands, people, terms and source material | Guessing homophones by sound |
| Safe area is previewed | Target ratio and player interface | Using only the editing monitor |
| Export can be checked | Delivered file and player | Reviewing only the timeline |

Use it for talking heads, interviews, teaching and documentary captions. Live streams, multilingual accessibility versions and mandatory platform styles need their current service requirements.

## How to do it

1. **Record the reference.** Write sequence rate, start timecode, source rate, first sync point and export start; leave subtitle wording unchanged for now.
2. **Check drift.** Locate a speech onset near the beginning, middle and end; compare caption onset. If error grows, address frame rate or proxies first.
3. **Align time.** Convert subtitle timing to the project reference instead of dragging individual lines to hide a system offset; retain the original subtitle file.
4. **Break by meaning.** Split at natural phrase boundaries; keep subject with verb, number with unit, names intact and negation with what it negates.
5. **Proofread text.** Check names, figures, units, dates and negatives against the script; always review automatic captions manually.
6. **Place captions.** Check mouths, hands, subjects and interface overlays at the target ratio; move the text before adding a restrained plate or shadow.
7. **Reimport.** Disable or remove old subtitle tracks, import the revision and inspect language, encoding, style and start time to prevent stacking.
8. **Review the export.** Watch the full target-player file, focusing on the opening, drift, fast speech, bright backgrounds and ending; record the actual version.

Timing precedes layout because moving every line separately during a global offset creates new local errors.

## Worked example

Teaching conditions: a 25 fps sequence starts at 01:00:00:00. Speech begins at 01:00:12:00 while the caption begins at 01:00:11:20. The offset is five frames, or 0.2 seconds; numbers and widths are teaching values.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 12:00 − 11:20 at 25 frames/s | Five frames, or 0.2 seconds |
| 2 | Compare opening, middle and ending sync points | All three are five frames early |
| 3 | Move all revised captions five frames later | Start becomes 01:00:12:00 |
| 4 | Break "We checked 3 devices on November 28, 2026" | Numbers stay with units and context |
| 5 | Automatic text turns "Lin Yao" into "Lin Yaw" | Script confirms "Lin Yao" |
| 6 | Target preview shows captions covering a hand | Move captions above the action |
| 7 | Disable old track and import revision | One effective subtitle layer |
| 8 | Review actual export in the target player | No drift or double captions |

If only the ending error grows, it is not a uniform offset; continue checking variable frame rate, proxies and export conversion.

## When to choose which

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Whole film is early or late | Correct the shared timebase | Correct export start | Opening, middle and ending sync |
| Drift increases toward the end | Check variable rate and proxies | Transcode and rebuild captions | Recheck a long clip's ending |
| A long sentence is unreadable | Break into two meaningful lines | Trim nonessential wording | Read once at normal speed |
| A name or number is uncertain | Check script and original source | Ask the speaker | Verify the item list |
| Captions cover mouth or hands | Move the caption region | Reframe or add a local plate | Target-ratio preview |
| Double captions appear after import | Disable old tracks and duplicates | Reimport a clean version | No doubling in the export |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Opening is right but ending drifts | Variable frame rate or mismatched timebase | Unify the sequence, transcode and resync |
| Individual lines differ slightly | Inconsistent speech-onset judgments | Define one sync method before batch correction |
| Long lines cannot be read | Broken phrases or short display time | Reflow to two lines and adjust duration |
| Names and numbers keep failing | Automatic output is unproofread | Build an item list and check each entry |
| Captions cover essential action | Fixed position was not checked per shot | Adjust each shot's safe position |
| Preview is right but export shows old text | Old layers remain or cache is stale | Remove duplicates and re-export |

## Acceptance checklist

- [ ] Sequence, source and export timebases are recorded.
- [ ] Opening, middle and ending reference points are synchronized.
- [ ] Lines follow meaning without splitting names, numbers or negation.
- [ ] Names, terms, figures, units and dates are checked item by item.
- [ ] Captions avoid mouths, hands and interface overlays at the target ratio.
- [ ] Old tracks are disabled and the revision is not stacked.
- [ ] Font, encoding and language are correct in the actual file.
- [ ] Full target-player review passes and the file version is recorded.

## Reusable output

Download the [Subtitle Reference and Proofreading Record](../../assets/templates/method-subtitle-bad-record.en.md) to log three sync points, names and numbers, line breaks and obstructions, then record the reimported version.

## Limits

- 25 fps, a 0.2-second offset, timecodes and line widths are teaching assumptions; confirm them for each system and source.
- Experience covers four subtitle revision reviews with scripts, source files and target players; there is no recognition-accuracy or software comparison test.
- Interface and accessibility requirements change; accept against the current player and delivery specification, not a universal character limit.
- Automatic captions do not replace proofreading. Legal, medical or financial text needs appropriate professional verification.

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->

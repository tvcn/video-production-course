---
title: "Station 03 Storyboard: a 10-row, 11-column shot list before any generation"
summary: "Studio station 3: turn the script into a 10-row, 11-column shotlist.csv and the single-source timeline.json: shot ID, start, end, duration, shot size, camera move, beat, keyframe, video take quota, key visual and narration. Includes column rules, splitting rules, a copy-ready checklist prompt, the full The Ferry Lamp shot list with 24 first-round takes plus one S03 rerun, and a ready-to-use CSV template."
lang: en
slug: studio-storyboard
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "STATION 03 · STORYBOARD"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 3
studio_phase: station
studio_outputs: ["03_storyboard/shotlist.csv", "03_storyboard/storyboard.md", "timeline.json"]
local_stack: "Spreadsheet editor (Excel, LibreOffice, VS Code) plus an optional local LLM to check for missing columns"
hardware_tier: "Any tier"
license_risk: "none"
benchmark_ref: ""
task: {"output":"shotlist.csv (10 rows × 11 columns), storyboard.md and timeline.json","time":"20 minutes","cost":"0 CNY","difficulty":"Beginner","not_for":"People who want to change the shot list while generating"}
related: [ai.studio-script, ai.studio-keyframes, ai.studio-video, ai.studio-downloads]
---

## The short version: if it is not in the row, it will not be in the film

A storyboard for AI filmmaking is not a sketch; it is a production contract. Every row has to tell the keyframe artist, the video generator and the editor the same thing. For a 50-second film, use **10 rows × 11 columns** and one machine-readable timeline.

The 11 columns: `shot_id, start_s, end_s, duration_s, scale, move, beat, keyframe, video_takes, key_visual, voice_over`.

- **Duration is fixed at 5 s per row**: cut points are 0/5/10/15/20/25/30/35/40/45/50. If a row needs 7 seconds, split the action, don't bend the grid.
- **Take quota is decided now**: hero shots S01/S06/S07/S10 get 3 takes; the other six get 2. First round = 24 takes. Any failed shot can add one targeted rerun.
- **Keyframe and voice-over columns point to files**, not descriptions: the same IDs are used in stations 04, 05, 06 and 08.

**Not for**: people who want to improvise shots during generation. Changing a row later means regenerating keyframes and takes.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Three-scene script | [Station 02](/en/studio/script/) | No event or narration per row |
| Five VO timecodes | Script table | Voice column impossible |
| Character and prop rules | Brief | Shots contradict continuity |
| Timeline template | [Downloads](/en/studio/downloads/) | No single source of truth |

## Local route (main path)

1. **Create the header row.** Use exactly the 11 column names above; lowercase with underscores so scripts can read them.
2. **Fill one row per beat.** Time: start at 0, add 5 each row. Scale: wide, medium, close-up, over-shoulder, medium-close. Move: slow push-in, static with slight drift, static, slow truck, slow pull-back.
3. **Bind files and quotas.** `keyframe` names the final first-frame file; `video_takes` is 3 or 2; S03's column notes the no-people rule.
4. **Mirror rows into `timeline.json`.** Add narration, 10 sound effects and 5 subtitles in the same file. Other stations read the JSON, never a hand-typed copy.
5. **Check the arithmetic.** Sum durations = 50; every VO starts and ends inside its own shot; every SFX start is inside its shot; no shot has two main actions.
6. **Write `storyboard.md`**: three head jumps (S04→S05, S06→S07, S09→S10), risk shots and the take plan.

## Copyable checking prompt

```text
You are a continuity checker. Here is a 10-row shot list for a 50-second landscape film. Return a table listing only problems: (1) rows where start + duration ≠ end; (2) total duration ≠ 50.00 s; (3) narration that starts or ends outside its own shot; (4) shots with more than one main action; (5) missing take quota or missing keyframe file. Do not rewrite the story.
```

## Worked example: The Ferry Lamp shot list

| Shot | Time | Scale / move | Beat | Keyframe | Takes | Key visual | Voice |
|---|---|---|---|---|---|---|---|
| S01 | 0–5 s | Extreme wide / slow push-in | Opening | S01 q1 | 3 | Dusk dock, Lao Zhou's back hangs the lamp on a post | VO-1 |
| S02 | 5–10 s | Medium / static with slight drift | Routine | S02 q1 | 2 | Side view wiping lamp glass, grey towel on shoulder | VO-2 |
| S03 | 10–15 s | Close-up / static | Wind rises | S03 q2 | 3 | Flame bends in wind, first rain on the post, **no person** | — |
| S04 | 15–20 s | Wide / static | Obstacle | S04 q2 | 2 | Storm, his back faces the river, white waves, empty rope, only one lamp | VO-3 |
| S05 | 20–25 s | Over-shoulder medium-close / slow push-in | Discovery | S05 q2 | 2 | Small boat lamp flashes three times; back of head only, no face | — |
| S06 | 25–30 s | Close-up / static | Decision | S06 q1 | 3 | Two hands shield the flame; a match lights the wick | — |
| S07 | 30–35 s | Extreme wide / slow truck | Turn | S07 q1 | 3 | Dock lamp blazes; the boat turns toward the light (poster frame 32.4 s) | VO-4 |
| S08 | 35–40 s | Medium-wide / static | Landing | S08 q1 | 2 | Ahai steps onto the dock, wipes rain, looks at the lamp | — |
| S09 | 40–45 s | Close-up / static | Handover | S09 q1 | 2 | Old hand offers the lamp handle; young hand takes and grips it | — |
| S10 | 45–50 s | Extreme wide / slow pull-back | Aftertaste | S10 q2 | 3 | Dawn mist, cable bridge, two backs, the remaining lamp, a ferry passes | VO-5 |

**Totals**: 10 shots, 50 s, 10 cut points, first-round quota 24 takes (S01/S06/S07/S10 ×3, others ×2), plus one S03 rerun = 25 takes in the log.

<figure class="studio-figure" data-studio-figure="station-storyboard">
  <img src="/assets/studio/diagrams/station-storyboard-en.svg" alt="Storyboard and timeline: ten shots of five seconds, ten cut points from 0 to 50 seconds, five narration cues and ten sound effects" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Ten rows × five seconds: every later station reads the same cut grid <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Acceptance checklist

- [ ] CSV has 10 data rows and exactly the 11 named columns
- [ ] Duration sum = 50.00 s; cut points 0/5/10/15/20/25/30/35/40/45/50
- [ ] Five VO lines and ten SFX fall inside their own shots
- [ ] Take quota written: 24 first round + S03 rerun slot; hero shots 3 takes
- [ ] S03 no people, S04 one lamp, S05 no face written in the row
- [ ] `timeline.json` matches the CSV row by row
- [ ] `storyboard.md` lists the three key jumps and risk shots

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Total adds to 51 seconds | A row uses 6 s while the grid is 5 s | Split the action into two rows or cut a beat | Re-sum all durations in the CSV |
| S05 and S06 look like the same shot | Discovery and decision not separated | S05 ends on the boat lamp; S06 is hands and fire | Give S06 a different scale and prop focus |
| A shot has no take quota | Quota left for later | Set 2–3 takes per row now | Reserve 1 extra rerun for a failure shot |
| Voice starts after the cut | VO in point copied without checking the next shot | Move the in point inside the shot | Re-check the narration table and timeline |
| CSV and timeline diverge | Two hand-edited copies | Make `timeline.json` the only source | Regenerate tables from the JSON |

## Cost and time

| Item | Reference |
|---|---|
| Shot list and timeline | About 20 minutes |
| Money | 0 CNY |
| First-round take budget | 24 takes + 1 rerun = 25 |

## Sources and next step

- Studio shotlist template: [Downloads](/en/studio/downloads/)
- JSON format reference: https://www.json.org/
- CSV format reference (RFC 4180): https://www.rfc-editor.org/rfc/rfc4180

Next: [Station 04 Keyframes](/en/studio/keyframes/) — turn 5 boards and 10 first frames into consistent characters.
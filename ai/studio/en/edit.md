---
title: "Station 07 Editing: cut ten shots into a 50-second rough cut with an FFmpeg script"
summary: "Studio station 7: a command-line editing route. The single timeline source of truth, timeline.json, fixes ten 5-second shots and cut points 0/5/…/50. render-cut.mjs scales each good shot to fill 1920×1080, normalises to 24 fps, strips audio and hard-cuts a 50.000-second edit_v1.mp4, with a log. DaVinci Resolve / Kdenlive are optional for viewing only."
lang: en
slug: studio-edit
section: studio
type: studio
level: beginner
deep_minutes: 10
hero_eyebrow: "STATION 07 · EDIT"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 7
studio_phase: station
studio_outputs: ["07_edit/edit_v1.mp4", "07_edit/timeline.csv", "07_edit/render-cut.log", "07_edit/edit-notes.md"]
local_stack: "Node + FFmpeg (primary, render-cut.mjs); DaVinci Resolve free / Kdenlive optional"
hardware_tier: "A/B/C all work (1080p24 cutting needs little VRAM)"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"A 50-second rough cut edit_v1.mp4, render-cut.log and edit-notes.md","time":"About 15 minutes","cost":"0 CNY","difficulty":"Beginner: copy a command, read the log","not_for":"Anyone grading or adding effects during the rough cut"}
related: [ai.studio-video, ai.studio-finish, ai.studio-voice, ai.studio-storyboard]
---

## The short version: a rough cut only answers three questions

Order, duration, rhythm. A rough cut is not a final cut, not a grade and not a subtitle pass. It simply puts the ten chosen shots on the timeline in order so you can judge whether 50 seconds works.

- **Single source of truth**: `timeline.json` holds ten shots, five seconds each, cut points `0/5/10/15/20/25/30/35/40/45/50`, grade `1920×1080`, frame rate 24 fps.
- **No audio in the rough cut** (`-an`): sound is placed on the same timeline at Stations 05 and 08; the rough cut only checks picture joins.
- **render-cut.mjs** scales each 1280×704 good shot up to fill 1920×1080, locks 24 fps, uses CRF 15 and outputs exactly 50.000 s.
- **Reference measurement**: 14.4 s to render on the reference machine.

**Not for**: people who want to colour-grade, add transitions and burn subtitles while rough-cutting. Make the ten joins stand up first.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| `06_takes/good/S01.mp4 … S10.mp4` | [Station 06](/en/studio/video/) | Nothing to cut |
| `timeline.json` | Project root / pack | No cut points, size or frame rate |
| `render-cut.mjs` | `assets/studio/scripts/` | Manual cuts risk wrong frames and runtime |
| Output folder | `07_edit/` | Versions and logs mix up |

## Local route (main path)

1. **Check `timeline.json`**: ten shots; cut points `[0,5,10,15,20,25,30,35,40,45,50]`; 1920×1080 at 24 fps; total 50.000 s.
2. **Check good clips**: `06_takes/good/` has `S01.mp4 … S10.mp4`, named exactly by shot ID.
3. **Run the script**: `node scripts/render-cut.mjs --timeline timeline.json --shots 06_takes/good --out 07_edit/edit_v1.mp4`, keep `render-cut.log`.
4. **Inspect joins**: view the film or grab midpoint frames; focus on S04→S05 (back to over-shoulder), S06→S07 (match close-up to blazing lamp) and S09→S10 (handover to dawn bridge).
5. **Write `edit-notes.md`**: which joins work, which shot needs a new take. Never change a shot's duration secretly; change `timeline.json` and keep the total at 50 s.
6. **Optional GUI**: use Resolve or Kdenlive only to watch and take notes, not to replace the script output.

**Run it**

```powershell
node scripts/render-cut.mjs `
  --timeline timeline.json `
  --shots 06_takes/good `
  --out 07_edit/edit_v1.mp4

# grab a single midpoint frame to check order
ffmpeg -y -ss 2.5 -i 07_edit/edit_v1.mp4 -frames:v 1 07_edit/check_02.5s.png
```

## Copyable checking prompt

```text
Here is a 50-second landscape shot list (10 rows, 5 seconds each). Check three things and return a table:
1) do the ten durations sum to 50.00 s and do start and end times meet;
2) do the five narration lines (in points 0.6/5.8/15.5/30.6/45.4 s) fall inside their shots;
3) do the ten sound effects start inside their shots and within 0.25 s of their action points.
Shot list: {paste shotlist.csv}
```

<figure class="studio-figure" data-studio-figure="station-edit">
  <img src="/assets/studio/diagrams/station-edit-en.svg" alt="Editing timeline: video track with ten shots of five seconds for 50 seconds; narration track with five lines at 0.6, 5.8, 15.5, 30.6 and 45.4 seconds; music bed; ambience; ten effects; output edit_v1" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Five tracks over 50 seconds: ten hard cuts, five VO lines and ten action effects <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| Shot | Time | Source clip | Join / note |
|---|---|---|---|
| S01 | 0–5 s | `good/S01.mp4` (t3) | Opening: dusk dock, hanging the lamp, slow push-in |
| S02 | 5–10 s | `good/S02.mp4` (t2) | Wide to medium: wiping the lamp glass |
| S03 | 10–15 s | `good/S03.mp4` (t3) | Flame bent by wind, rain drops; no people |
| S04 | 15–20 s | `good/S04.mp4` (t1) | Storm wide: back facing river, white waves, one lamp |
| S05 | 20–25 s | `good/S05.mp4` (t1) | Over-shoulder: boat lamp flashes three times |
| S06 | 25–30 s | `good/S06.mp4` (t1) | Close-up: shielding flame and lighting wick |
| S07 | 30–35 s | `good/S07.mp4` (t2) | Match cuts to blazing lamp; boat turns; poster frame 32.4 s |
| S08 | 35–40 s | `good/S08.mp4` (t2) | Medium-wide: Ahai steps onto dock, wipes rain |
| S09 | 40–45 s | `good/S09.mp4` (t2) | Close-up: lamp handle passes to young hand |
| S10 | 45–50 s | `good/S10.mp4` (t1) | Dawn wide: bridge, two backs, remaining lamp, ferry |

Output `edit_v1.mp4`: 1920×1080, 24 fps, 50.000 s, no audio track.

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/07-edit-timeline.jpg" alt="Contact sheet of ten frames at 2.5 seconds from each shot of the final film, S01 to S10 in order" width="1936" height="444" loading="lazy" decoding="async"><figcaption>Station 07 check: one midpoint frame from each of the ten shots (S01–S10) to verify order and joins. <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

## Acceptance checklist

- [ ] `timeline.json` has ten shots, ten cut points, 1920×1080, 24 fps matching the shot list
- [ ] Five VO lines and ten SFX fall inside their shots in `timeline.json`
- [ ] `06_takes/good/` has ten clips named `S01.mp4 … S10.mp4`
- [ ] `edit_v1.mp4` is 50.000 s ±0.1 s, 1920×1080, 24 fps, no audio
- [ ] Three key jumps inspected and noted in `edit-notes.md`
- [ ] `render-cut.log` kept with command and timing
- [ ] No shot duration changed or effects added during rough cut

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Film is 49 or 51 s | One source take is 5.04 s and not trimmed | Check the script trims by `duration_s` | Verify 5 s per shot in `timeline.json` and rerun |
| Picture distorts or has black bars | 1280×704 source scaled with wrong aspect rule | Read `timeline.grade` 1920×1080 for fill-and-crop | Check `ffprobe` width, height and pixel aspect |
| No sound in the rough cut | `-an` is intentional | Do not add audio here | Mix at Station 08 from `timeline.json` |
| A character jumps pose at a cut | Wrong take copied into `good/` | Check `good/S0X.mp4` against `take-selection.json` | Replace the clip and rerun |
| A shot is black or frozen | Corrupt or short source take | Check duration and frames with `ffprobe` | Regenerate one take at Station 06 |

## Cost and time

| Item | Reference |
|---|---|
| 50 s 1080p24 render | 14.4 s |
| Inspect joins and take notes | About 10 minutes |
| Money | 0 CNY |

## Sources and next step

- FFmpeg documentation: https://ffmpeg.org/
- ffprobe documentation: https://ffmpeg.org/ffprobe.html
- DaVinci Resolve (optional GUI): https://www.blackmagicdesign.com/products/davinciresolve
- Kdenlive (optional GUI): https://kdenlive.org/

Next: [Station 08 Finish](/en/studio/finish/) — turn the rough cut into `final.mp4`, `final.srt` and `qc.md`.
---
title: "Station 02 Script: turn ten beats into three shootable scenes, timecodes and subtitle cards"
summary: "Studio station 2: turn the beat sheet into a shootable script and narration table: three scenes (dusk ferry, storm night, dawn), five narration lines with measured in/out points, five subtitle cards and writing limits. Includes three copy-ready prompts, the full The Ferry Lamp script and an acceptance checklist."
lang: en
slug: studio-script
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "STATION 02 · SCRIPT"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 2
studio_phase: station
studio_outputs: ["02_script/script.md", "02_script/narration.md"]
local_stack: "Text template + human final pass; Ollama + Qwen2.5 optional"
hardware_tier: "Any tier; templates need no GPU"
license_risk: "none"
benchmark_ref: ""
task: {"output":"script.md (three scenes, narration timecodes, subtitle cards) and narration.md","time":"15–20 minutes","cost":"0 CNY","difficulty":"Beginner","not_for":"Writers who love abstract emotions and dialogue in scripts"}
related: [ai.studio-story, ai.studio-storyboard, ai.studio-voice, ai.studio-brief]
---

## The short version: a script you can actually shoot in 50 seconds

The script is where a story stops being an idea and becomes production instructions. For *The Ferry Lamp* it has exactly three scenes, five narration lines, five subtitle cards and three visual prompts. No dialogue, no stage directions that need a crew, no shot longer than 5 seconds.

- **Three scenes**: Scene 1 dusk ferry dock (S01–S03), Scene 2 storm night (S04–S09), Scene 3 dawn (S10).
- **Five narration lines** with measured in/out times, not guesses: 0.6–4.107, 5.8–9.217, 15.5–19.385, 30.6–33.768, 45.4–48.7 seconds.
- **Subtitle cards are not the script text**: they are post-production overlays with 0.12 s tail padding; subtitle 1 runs 0.600–4.227 s, and so on.
- **Writing rules**: 12–16 Chinese characters per line; under 14 words in English; no line explains a picture; do not name camera moves in narration.

**Not for**: scripts built on abstract emotions, heavy dialogue or actions that need more than 5 seconds.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Ten-beat table | [Station 01 Story](/en/studio/story/) | No scene list |
| Hard visual rules | Brief and story | Shots contradict each other |
| Timing grid | `timeline.json` cut points: 0/5/10/…/50 | Subtitles drift |
| Character names | Brief: Lao Zhou, Ahai | Inconsistent prompts |

## Local route (main path)

1. **Group ten beats into scenes.** Scene 1 dusk ferry dock: S01–S03. Scene 2 storm night: S04–S09. Scene 3 dawn: S10. Write one paragraph per scene describing location, weather, who is in frame and what changes.
2. **Write the narration table in two columns**: `narration.md` (plain Chinese lines) and the script table with in/out time, duration and shot number.
3. **Set subtitle cards from narration.** In point = narration in point; out point = narration out + 0.12 s. Example: VO-1 0.6–4.107 s → SUB-1 0.600–4.227 s.
4. **Draft three visual prompts**: one for the keyframes, one for video motion, one negative list. Keep each prompt to one action and one camera move.
5. **Read the whole script aloud.** Every line must finish before its shot ends; if not, cut words. Then hand off to storyboard: each scene becomes rows in `shotlist.csv`.

## Copyable prompts

```text-zh-CN
[Scene paragraph prompt]
Rewrite the following beats as one scene paragraph of 60–90 Chinese characters. State place, weather, who is in frame, and what changes. No dialogue, no camera jargon, no inner thoughts. Beats: {paste beats}
```

```text-zh-CN
[Narration timing prompt]
Here are five narration lines and a 50-second cut grid of ten 5-second shots. Check each line: (1) 12–16 Chinese characters; (2) read slowly, 3.2–3.9 seconds; (3) starts and ends inside its shot. Return a table and flag every line that overflows.
```

```text-zh-CN
[Subtitle prompt]
Given the narration table (in, out, text), add 0.12 s to each out point and output five SRT blocks with millisecond timecodes. Do not change the text.
```

## Worked example: The Ferry Lamp

| Scene | Shots | Place / weather | What changes |
|---|---|---|---|
| 1 Dusk ferry dock | S01–S03 | Old wooden dock, grey-blue river, thin mist at dusk | Lao Zhou hangs and wipes the lamp; wind rises and the first rain falls |
| 2 Storm night | S04–S09 | Same dock in heavy rain, white waves, empty mooring rope | He sees a boat's lamp, relights the lamp, the boat turns, Ahai lands, the lamp is handed over |
| 3 Dawn | S10 | Dawn mist, cable-stayed bridge, ferry passing | Two backs, the remaining lamp on the post, a new day |

**Narration and subtitle cards**

| ID | Shot | Narration in–out | Duration | Subtitle in–out | Text |
|---|---|---|---|---|---|
| VO-1 / SUB-1 | S01 | 0.6–4.107 s | 3.507 s | 0.600–4.227 s | 明天大桥通车，这个渡口就要撤了。 |
| VO-2 / SUB-2 | S02 | 5.8–9.217 s | 3.417 s | 5.800–9.337 s | 三十年，我每晚都在这儿点一盏灯。 |
| VO-3 / SUB-3 | S04 | 15.5–19.385 s | 3.885 s | 15.500–19.505 s | 可今晚最后一条船，还没回来。 |
| VO-4 / SUB-4 | S07 | 30.6–33.768 s | 3.168 s | 30.600–33.888 s | 只要灯还亮着，就有人能找到岸。 |
| VO-5 / SUB-5 | S10 | 45.4–48.7 s | 3.300 s | 45.400–48.820 s | 桥通了，这盏灯得有人接着点。 |

**Three visual prompts (draft)**

```text-zh-CN
[Keyframe prompt · S04]
暴雨夜，老式木质渡口码头，六十岁摆渡人老周背影站在码头边望向江面，清瘦黝黑、短灰白发、深藏青粗布对襟外套、脖搭灰白毛巾；江面白浪翻涌，空缆绳在风雨中摇晃，木桩上仅挂着一盏黄铜煤油防风灯，暖黄灯光，冷青暴雨夜，电影感，写实，16:9，横屏，无文字，无水印。
```

```text-zh-CN
[Video motion prompt · S04]
首帧定稿；固定镜头；暴雨中老周背影静静望向江面，雨丝密集斜落，白浪起伏，空缆绳在风中摇晃，木桩上仅一盏煤油灯微微摆动，暖黄灯火稳定不灭，电影感，写实，16:9。
```

```text-zh-CN
[Negative prompt · general]
可读文字，字幕，水印，Logo，多余手指，手部畸形，人物脸变形，五官漂移，多余灯，卡通，过曝，画面闪烁，镜头抖动。
```

<figure class="studio-figure" data-studio-figure="station-script">
  <img src="/assets/studio/diagrams/station-script-en.svg" alt="Script structure: three scenes and five narration lines on a 50-second timeline, with subtitle cards matching narration in and out points" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Three scenes, five VO lines, five subtitle cards derived from the same timecodes <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Acceptance checklist

- [ ] Three scenes cover S01–S10 with no missing shot
- [ ] Five narration lines recorded in `narration.md` and in the script table
- [ ] Each narration line < 4 s; all five fit inside their own shots
- [ ] Five subtitle cards use narration in + 0.12 s tail
- [ ] Three prompt drafts exist: keyframe, motion, negative
- [ ] No dialogue, no readable text, no extra character introduced

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Subtitle disappears before the voice ends | Out point copied from a guessed duration | Use measured TTS duration from the script table | Regenerate `final.srt` from `timeline.json` |
| A line runs 5 seconds | Too many modifiers | Cut adjectives, keep the verb and the turn | Re-time it inside the 5 s shot |
| Scene 2 feels like one long blur | Six shots with no change in goal | Split into obstacle, discovery, decision, turn, landing, handover | Give each shot one distinct event |
| Prompt asks for two things at once | Camera move plus complex action | Keep one camera move and one main action | Move the second action to another shot |

## Cost and time

| Item | Reference |
|---|---|
| Script and narration table | 15–20 minutes |
| Money | 0 CNY |
| GPU | None required for this station |

## Sources and next step

- Final Cut-style script formatting guide: https://www.desktop-documentaries.com/screenplay-format.html
- Qwen2.5 official repository: https://github.com/QwenLM/Qwen2.5
- Subtitle timing reference (SRT): https://en.wikipedia.org/wiki/SubRip

Next: [Station 03 Storyboard](/en/studio/storyboard/) — turn the script into a 10-row shotlist with take quotas.
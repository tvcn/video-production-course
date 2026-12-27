---
title: "Station 06 Shot generation: pass the licence gate first, then pick the best takes"
summary: "Studio station 6: choose video models in the order licence gate → highest quality → fewest restrictions. The Ferry Lamp uses LTX-2.5 landscape image-to-video (1280×704, 121 frames, 24 fps; free commercial below roughly US$10M annual revenue, recorded in the ledger). Wan 2.2 5B (Apache-2.0) is the zero-restriction fallback; MiniMax H3 is local comparison only, never published or used in the film. 25 takes: 24 first round plus one S03 no-people rerun; 10 shots selected."
lang: en
slug: studio-video
section: studio
type: studio
level: intermediate
deep_minutes: 13
hero_eyebrow: "STATION 06 · SHOT GENERATION"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 6
studio_phase: station
studio_outputs: ["06_takes/raw/ (25 candidate takes)", "06_takes/good/S01.mp4 … S10.mp4", "10_logs/shot-log.csv", "10_logs/takes-log.jsonl"]
local_stack: "ComfyUI + LTX-2.5 (film) / Wan 2.2 5B (Apache-2.0 unrestricted fallback) / MiniMax H3 (local comparison only)"
hardware_tier: "Tier A 24GB runs LTX-2.5; tier B 12–16GB runs Wan 2.2 5B; tier C cloud top-up"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"Ten chosen clips, 25 candidate takes and shot-log.csv / takes-log.jsonl","time":"60–90 minutes (about 26 min pure LTX compute for 25 takes plus selection)","cost":"0 CNY (ignore local electricity)","difficulty":"Intermediate: run the workflow, inspect frames, read logs","not_for":"Anyone who expects one take per shot or refuses to compare takes"}
related: [ai.studio-keyframes, ai.studio-edit, ai.studio-stack-models, ai.studio-benchmarks]
---

## The short version: licence gate first, quality second

Video generation is the most expensive and most licence-sensitive step. The selection order cannot be reversed: **first the licence gate** (unrestricted free commercial first; limited free commercial only if written down), **then quality**, **then fewer restrictions at equal quality**.

- **LTX-2.5** ran *The Ferry Lamp*: landscape image-to-video at 1280×704, 121 frames, 24 fps, 5.04 s natively then hard-cut to 5.000 s. Its community licence is free commercial for entities below roughly US$10M annual revenue, with a no-direct-competition clause; that is recorded in the ledger. It is **not** unlimited.
- **Zero-restriction projects**: use **Wan 2.2 5B (Apache-2.0)** or another Apache-2.0/MIT video model. **MiniMax H3** stays as local comparison only: never published, never in the film. Non-commercial or research weights are banned.
- **2–3 takes per shot**: hero shots S01/S06/S07/S10 get 3 takes; the other six get 2. Inspect 3–5 frames per take and write down why each rejected take lost.

**Not for**: people who expect the first take to be final, or who skip the licence and publish outputs of a non-commercial model.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Ten first frames | [Station 04](/en/studio/keyframes/) | No starting image for I2V |
| Ten-row shot list and quota | [Station 03](/en/studio/storyboard/) | Unknown takes or actions |
| Five narration durations | [Station 05](/en/studio/voice/) | Pacing mismatches |
| Output folders | `06_takes/raw`, `06_takes/good`, `10_logs` | Candidates and finals mix up |

## Local route (main path)

1. **Confirm workflow and model**: `workflows/ltx25-i2v-1280x704-5s.json` (1280×704, 121 frames, 24 fps); check licence and VRAM (reference peak 23,936 MiB).
2. **Run the first round of 24 takes**: 3 each for S01/S06/S07/S10, 2 each for the other six. Log seed, `elapsed_s`, `queue_s` and `peak_vram_mib` for every take in `takes-log.jsonl`.
3. **Inspect 3–5 frames per take** (for example 0.5 s, 2.5 s, 4.6 s): check face and hand drift, composition, lamp exposure, unwanted people.
4. **Fix the source before a rerun**: in S03, both t1 and t2 grew a strange old man in a headscarf inside the lamp close-up. The content source still lacked the no-people rule and the shot-specific negative. Sync the prompt, add `S03.vneg`, and rerun **only S03** once (t3).
5. **Copy the chosen clips** into `06_takes/good/S01.mp4 … S10.mp4`; keep all raw takes.
6. **Self-check and hand off**: ten good clips total 50 s at 24 fps, 1280×704; write `take-selection.json` and move to Station 07.

**Standard single-take command**

```powershell
node scripts/run-comfy-workflow.mjs workflows/ltx25-i2v-1280x704-5s.json `
  --image out/keyframes/v2_kf_s01_q1_00001_.png `
  --prompt "首帧定稿；镜头极缓慢推近渡口与码头尽头的煤油灯，黄昏微风轻晃灯身，河面薄雾缓慢流动，老周背影抬手把灯挂稳后放下手，动作克制自然，镜头平稳，写实电影感，16:9。" `
  --seed 20261535 --length 121 --prefix studio/v2_s01_take3 --out out/takes
```

## Copyable prompts

```text
[Shot motion prompt template]
Keep the first frame unchanged; {camera: static / very slow push-in / slow truck / slow pull-back}; {one main action};
{environment motion: rain / wind / mist / lamp flame}; {constraints: only one lamp / no people / back view only};
steady camera, realistic cinematic look, 16:9.
```

```text
[General negative]
readable text, subtitles, watermark, logo, deformed face, drifting features, extra fingers, bad hands, static rain, flicker, jump cut, camera shake, cartoon, overexposure
```

```text
[S03 shot-specific negative · no strangers appearing in a lamp close-up]
person, human figure, face, old man, man, headscarf, shawl, hands, glasses, beard, extra lamp, readable text, subtitles, watermark, logo, cartoon, overexposure, flicker, camera shake
```

<figure class="studio-figure" data-studio-figure="station-video">
  <img src="/assets/studio/diagrams/station-video-en.svg" alt="Station 6 video generation flow: ten first frames enter the LTX-2.5 landscape workflow, 2 to 3 takes per shot, ten selected by frame inspection; H3 local comparison only, Wan 2.2 fallback" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Licence first, multiple takes second: 25 raw takes yield 10 selected shots <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| Item | Measurement |
|---|---|
| Model / workflow | LTX-2.5 I2V, `ltx25-i2v-1280x704-5s.json`, 1280×704, 24 fps, 121 frames = 5.04 s → hard cut 5.000 s |
| Take count | First round 24 (S01/S06/S07/S10 ×3, others ×2) + one S03 rerun = **25**, `takes-log.jsonl` 25/25 ok |
| Compute / VRAM | Single take 58.4–78.2 s; 25 takes 1,566.1 s (about 26.1 min); peak 23,936 MiB; shared queue 21,893.1 s separately |
| Chosen takes | S01 t3, S02 t2, S03 t3, S04 t1, S05 t1, S06 t1, S07 t2, S08 t2, S09 t2, S10 t1 |
| Other models | MiniMax H3 local comparison only, not published; Wan 2.2 5B (Apache-2.0) fallback, not used |

**Why each take won**

| Shot | Pick | Why | Main reason rejected takes lost |
|---|---|---|---|
| S01 | t3 | Slow push-in and turn to camera steadiest; hanging action natural | t2 ends with heavier beard and open jacket |
| S02 | t2 | Same quality as t1, slightly steadier cloth and grip | t1 slightly weaker |
| S03 | t3 | After rerun, only the brass lamp on the post; bent flame, sparks and rain; no person | t1/t2 grew a strange old person in headscarf or shawl |
| S04 | t1 | Back centred, white waves clear, only one lamp | t2 towel lifts but figure turned sideways |
| S05 | t1 | Over-shoulder profile warmed by boat lamp; back of head only, no face | t2 boat lamp blocked by face |
| S06 | t1 | Two hands shield the flame, match reaches wick, relight clear | t2 hands drop, t3 match too low |
| S07 | t2 | Lamp on the left, boat on the right; lamp stays left after push-in | Other takes drift in composition |
| S08 | t2 | Ahai steps onto dock and wipes rain; face stable | t1 eye and mouth distort mid-clip |
| S09 | t2 | Old hand offers handle to open young palm, then closes | t1 both pinch opposite ends; no handover |
| S10 | t1 | Dawn fog, cable bridge, two backs, remaining lamp, ferry passes | t2 boat too large, t3 no boat |

**Known fixes**: shared GPU queue waits were listed separately from execution time. The two S03 failures and the one rerun are kept in the log, not deleted. Native 1280×704 is upscaled later, not called native 1080p.

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/06-takes-mid.jpg" alt="Contact sheet of all 25 LTX-2.5 takes at 2.6 seconds, in shot and take order, including the S03 no-people rerun and failed takes" width="1940" height="1116" loading="lazy" decoding="async"><figcaption>Station 06 output: 25 LTX-2.5 takes at the 2.6 s midpoint, including rejected versions and the failed S03 takes. <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

## Acceptance checklist

- [ ] `takes-log.jsonl` logs model, seed, elapsed, queue, peak VRAM and status for every take
- [ ] First-round quota matches the shot list (3/2/2/2/2/3/3/2/2/3); S03 rerun has its own entry
- [ ] At least 3 frames inspected per take; selection and rejection reasons written
- [ ] `06_takes/good/S01.mp4 … S10.mp4` complete and named by shot ID
- [ ] No face or hand drift; lamp not blown out; S03 has no people, S04 has one lamp
- [ ] All 25 raw takes kept for traceability
- [ ] Video model licence logged; no non-commercial or research model; H3 outputs not public

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| A lamp close-up grows a strange old man | Prompt says close-up but not “no people”; negative lacks person terms | Sync the source prompt to “only the brass lamp on the post, no people” | Add shot-specific negatives and rerun that one shot once |
| A face looks like two different people | Unstable first frame or a bad take | Replace the keyframe with a steadier back or side view | Generate one more take for that shot |
| Actions feel rushed in 5 s | Two actions packed into one shot | Remove secondary action in the shot list | Rewrite motion prompt to one main action |
| One take takes minutes to finish | Shared queue wait counted as model speed | Log `queue_s` separately from `elapsed_s` | Schedule batches away from long jobs |
| A better-looking model is non-commercial | Looking only at quality | Read the model card and licence | Use Wan 2.2 or another in-gate model |

## Cost and time

| Item | Reference |
|---|---|
| 25 LTX-2.5 takes | 1,566.1 s (about 26.1 min) compute |
| Single take | 58.4–78.2 s |
| Shared queue (separate) | 21,893.1 s |
| Peak VRAM | 23,936 MiB |
| Selection by hand | About 30–40 min (not separately timed) |

## Sources and next step

- Wan 2.2 (Apache-2.0 fallback): https://github.com/Wan-Video/Wan2.2
- ComfyUI documentation: https://docs.comfy.org/
- ComfyUI repository: https://github.com/comfyanonymous/ComfyUI

Next: [Station 07 Edit](/en/studio/edit/) — hard-cut the ten good shots into a 50-second rough cut.
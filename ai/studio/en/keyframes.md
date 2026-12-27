---
title: "Station 04 Keyframes: lock boards first, then render ten landscape first frames"
summary: "Studio station 4: use the Qwen-Image 2512 ComfyUI workflow (Apache-2.0, 1280×720 landscape) to generate five reference boards (Lao Zhou ×2, Ahai, dusk dock, storm dock) and ten first frames; four shots (S03/S04/S05/S10) get a second q2 pass. Includes exact prompts, negatives, seeds, selection reasons, the 19-task reference-machine measurements and an acceptance checklist."
lang: en
slug: studio-keyframes
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "STATION 04 · KEYFRAMES"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 4
studio_phase: station
studio_outputs: ["04_keyframes/boards/ (5 boards)", "04_keyframes/final/shot_s01_final.png … shot_s10_final.png", "10_logs/keyframes.csv", "10_logs/keyframe-selection.json"]
local_stack: "ComfyUI 0.50.0 + Qwen-Image 2512 (Apache-2.0) + run-comfy-workflow.mjs"
hardware_tier: "A: 24GB VRAM (peak 23,678 MiB); B: lower resolution/quantised or cloud; C: cloud top-up"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"5 reference boards, 10 first frames at 1280×720, q1/q2 candidates and a keyframe log","time":"40–60 minutes","cost":"0 CNY","difficulty":"Intermediate: swap prompts, read seeds, pick frames","not_for":"Anyone who skips the boards and starts batch sampling"}
related: [ai.studio-storyboard, ai.studio-video, ai.studio-stack-models, ai.studio-stack-licenses]
---

## The short version: boards first, ten frames second, four reruns third

Keyframes decide whether the film holds together. If Lao Zhou wears glasses in one frame or the storm dock has two lamps, no video model can fix it. Station 04 therefore does **one thing**: lock identity and setting, then render ten landscape first frames.

- **Model**: Qwen-Image 2512 only, Apache-2.0, ComfyUI workflow `qwen-image-2512-t2i-1280x720.json`; output 1280×720 landscape.
- **Boards (5)**: Lao Zhou t1/t2, Ahai, dusk ferry dock, storm ferry dock. The lamp is described in the dock boards and every shot prompt; no separate prop board was run in V2.
- **Tasks (19) = 5 boards + 10 first frames (q1) + 4 second passes (q2)** for S03, S04, S05 and S10.
- **Final pick**: boards K1_laozhou_t2, K2, K3, K4; first frames S01/S02/S06/S07/S08/S09 use q1, and S03/S04/S05/S10 use q2.

**Hard licence rule**: use unrestricted free commercial models first (Apache-2.0 / MIT), and never put non-commercial or research weights (FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1) into the pipeline. Qwen-Image 2512 is Apache-2.0.

**Not for**: people who skip the boards and go straight to batch sampling; fixing a character later costs ten times more.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Ten-row shot list | [Station 03](/en/studio/storyboard/) | Unknown frames and anchors |
| Character descriptions | Brief: Lao Zhou, Ahai; no glasses, no beard | Faces drift between shots |
| Workflow and runner | `workflows/qwen-image-2512-t2i-1280x720.json`, `scripts/run-comfy-workflow.mjs` | Can't submit tasks or log seeds |
| Output folders | `04_keyframes/boards`, `04_keyframes/final`, `10_logs/` | Candidates and finals mix up |

## Local route (main path)

1. **Start ComfyUI** on `127.0.0.1:8188` and confirm the workflow loads.
2. **Render five boards** with seeds 20261231 (Lao Zhou t1), 20261232 (Lao Zhou t2), 20261231 (Ahai), 20261231 (dusk dock), 20261231 (storm dock). Record prompt, seed, elapsed and peak VRAM in `keyframes-log.jsonl`.
3. **Pick the identity anchors**: Lao Zhou t2 because the face is lean and weathered, no glasses, no beard, navy jacket and grey towel read clearly; reject t1 if the beard is heavier.
4. **Render ten first frames (q1)** with seeds S01 20261234, S02 20261241, S03 20261248, S04 20261255, S05 20261262, S06 20261269, S07 20261276, S08 20261283, S09 20261290, S10 20261297.
5. **Render q2 only where q1 fails a hard rule**:
   - S03 q1: glasses and beard drift, flame looks strange → q2 seed **20262248**, no people, only the brass lamp on the post.
   - S04 q1: Lao Zhou wears glasses and there are two lamps → q2 seed **20262255**, no glasses, one hung lamp, white waves, empty rope.
   - S05 q1: face shows a moustache and a raised bright lamp, contradicting S06 → q2 seed **20262262**, grey hair and towel from behind, small boat lamp.
   - S10 q1: Ahai becomes a child in a blue jacket and Lao Zhou wears glasses → q2 seed **20262297**, two backs side by side facing the cable bridge.
6. **Copy finals** into `04_keyframes/final/shot_sXX_final.png` and write `keyframe-selection.json` with chosen candidate, seed and reason.

**Run one task**

```powershell-zh-CN
node scripts/run-comfy-workflow.mjs workflows/qwen-image-2512-t2i-1280x720.json `
  --prompt "暴雨夜，老式木质渡口码头，六十岁摆渡人老周背影站在码头边望向江面，清瘦黝黑、短灰白发、不戴眼镜、不留胡须、深藏青粗布对襟外套、脖搭灰白毛巾；江面白浪翻涌，空缆绳在风雨中摇晃，木桩上仅挂着一盏黄铜煤油防风灯，暖黄灯光，冷青暴雨夜，电影感，写实，16:9，横屏，无文字，无水印。" `
  --seed 20262255 --prefix studio/v2_kf_s04_q2 --out out/keyframes
```

## Copyable prompts

```text-zh-CN
[Character anchor · Lao Zhou]
约六十岁中国摆渡人老周，清瘦黝黑，短灰白发，不戴眼镜、不留胡须，深藏青粗布对襟外套、袖口卷起，脖搭灰白毛巾，神情克制，写实电影感，自然光，16:9，无文字。
```

```text-zh-CN
[Character anchor · Ahai]
约二十二岁中国青年阿海，短黑发，肤色偏深，深橄榄绿旧雨披（帽兜放下），内穿深灰粗布衣，裤脚湿透，神情朴实，写实电影感，16:9，无文字。
```

```text-zh-CN
[Shared negative]
可读文字，字幕，水印，Logo，多余手指，手部畸形，人物脸变形，五官漂移，卡通，动漫，过曝，塑料质感，多余灯，眼镜，胡须，现代建筑，错误肤色。
```

<figure class="studio-figure" data-studio-figure="station-keyframes">
  <img src="/assets/studio/diagrams/station-keyframes-en.svg" alt="Keyframes flow: five boards first, then ten 1280x720 first frames, then four q2 reruns for S03 S04 S05 S10; final ten frames feed LTX-2.5" width="960" height="440" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Five boards + ten first frames + four q2 reruns = 19 Qwen-Image 2512 tasks <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Worked example: The Ferry Lamp

| Task group | Count | Seeds | Outcome |
|---|---|---|---|
| Boards | 5 | Lao Zhou 20261231 / 20261232, Ahai 20261231, dusk 20261231, storm 20261231 | Adopted K1_laozhou_t2, K2, K3, K4 |
| First frames q1 | 10 | S01 20261234, S02 20261241, S03 20261248, S04 20261255, S05 20261262, S06 20261269, S07 20261276, S08 20261283, S09 20261290, S10 20261297 | S01, S02, S06, S07, S08, S09 adopted |
| Second pass q2 | 4 | S03 20262248, S04 20262255, S05 20262262, S10 20262297 | All four adopted |
| Total | **19** | — | 5 boards + 10 final frames |

**Reference-machine measurements**: 19 tasks, 6.0–20.2 s per task, 157.8 s execution in total, 21,993.8 s shared queue, peak 23,678 MiB.

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/04-boards.jpg" alt="Five reference boards generated by Qwen-Image 2512: Lao Zhou take 1 and take 2, Ahai, dusk ferry dock and storm ferry dock" width="1200" height="600" loading="lazy" decoding="async"><figcaption>The five boards and candidates: identity and palette are locked before the ten shot frames. <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/04-keyframes.jpg" alt="Contact sheet of Qwen-Image 2512 first frames for the ten shots, including q1 and q2 candidates for S03, S04, S05 and S10" width="1200" height="600" loading="lazy" decoding="async"><figcaption>Ten final first frames plus the rejected q1 candidates: the four reruns fixed glasses, extra lamps, faces and age. <span class="media-credit">AI-generated · reference-machine sample</span></figcaption></figure>

## Acceptance checklist

- [ ] Five boards exist and at least one identity anchor per character is chosen
- [ ] Ten final first frames at 1280×720, named `shot_s01_final.png … shot_s10_final.png`
- [ ] Lao Zhou: no glasses, no beard, grey short hair, navy jacket, grey towel in every shot
- [ ] Ahai: about 22, dark olive rain cape, dark grey clothes in S08–S10
- [ ] S03 has no person; S04 has exactly one lamp; S05 shows back of head only
- [ ] `keyframes-log.jsonl` records prompt, seed, elapsed_s, queue_s, peak_vram_mib for all 19 tasks
- [ ] `keyframe-selection.json` records chosen candidate, seed and reason
- [ ] Model licence is Apache-2.0 / MIT or otherwise cleared; no non-commercial weights used

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Lao Zhou gets glasses or a beard | Negative prompt lacks 眼镜/胡须, or q1 reused | Add 不戴眼镜、不留胡须 to positive and 眼镜、胡须 to negative | Rerun only that shot's keyframe; do not rerun the whole set |
| S03 grows an old man in a headscarf | “Close-up” without an explicit no-person rule | Rewrite prompt to “only the brass lamp on the post, no people” | Put 人物、人影、人脸、老人 in the shot-specific negative |
| S04 shows two lamps | Composition brought in a second light | Rewrite as “only one hung lamp on the post” | Inspect the frame before sending to video |
| Faces drift between S01 and S05 | No character board used | Go back to the anchor board and copy its exact description | Use back view or over-shoulder where possible |
| 24GB card runs out of memory | Image workflow and another workflow resident | Close idle ComfyUI workflows | Lower resolution or use a quantised build; record peak_vram_mib |

## Cost and time

| Item | Reference |
|---|---|
| 19 tasks on RTX 5090 Laptop 24GB | 157.8 s execution + 21,993.8 s queue |
| Per task | 6.0–20.2 s |
| Peak VRAM | 23,678 MiB |
| Money | 0 CNY |

## Sources and next step

- Qwen-Image official repository: https://github.com/QwenLM/Qwen-Image
- ComfyUI documentation: https://docs.comfy.org/
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- Reference run: [Reference run](/en/studio/run/)

Next: [Station 05 Voice](/en/studio/voice/) — narrate, score and sound the film, or go to [Station 06 Video](/en/studio/video/) to animate these ten frames.
---
title: "工位 05 声音：5 句旁白、50 秒配乐、动态环境声与 10 个动作音效"
summary: "实战片场第 5 站：用 Qwen3-TTS 0.6B CustomVoice（Apache-2.0，CPU）为 5 句旁白各出 3 条 take 选优；ACE-Step 1.5 turbo（Apache-2.0）出 2 条 50 秒配乐选 1；用 numpy/scipy 自制 50 秒动态环境声与 10 个动作音效，全部 48 kHz / 24 bit WAV 分轨保存。含时间码对齐表、音色授权登记、ASR 回听、可复制提示词与验收清单。"
lang: zh
slug: studio-voice
section: studio
type: studio
level: intermediate
deep_minutes: 10
hero_eyebrow: "工位 05 · 声音"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 5
studio_phase: station
studio_outputs: ["05_audio/vo_1.wav … vo_5.wav", "05_audio/vo.wav", "05_audio/bgm.wav", "05_audio/amb_weather.wav", "05_audio/sfx_*.wav × 10", "05_audio/audio-cue.md"]
local_stack: "Qwen3-TTS 0.6B CustomVoice（旁白，CPU）+ ACE-Step 1.5 turbo（配乐，GPU）+ numpy/scipy（环境声与音效自制）+ faster-whisper small（回听核对）"
hardware_tier: "旁白与 ASR 纯 CPU 可跑；配乐生成需要 14GB 级显存（参考机峰值 14,600 MiB）"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"vo.wav（5 句）、bgm.wav（50s）、amb_weather.wav（50s）、10 个 sfx wav 与 audio-cue.md","时间":"30–45 分钟","花费":"0 元（全本地生成 + 自制合成）","难度":"中级：要处理音色授权、分轨与电平","不适合":"想克隆明星或主播声音的人"}
related: [ai.studio-keyframes, ai.studio-edit, ai.studio-finish, ai.studio-stack-licenses]
---

## 先看结论：四条轨分开存，旁白单独一轨

声音不是最后“配个乐”，它决定剪辑节奏。05 工位一次做齐四条轨：**旁白（5 句）、配乐（50s）、环境声（50s 动态）、动作音效（10 个）**，全部 48 kHz / 24-bit WAV 分轨保存，再按 `timeline.json` 摆位。

- 旁白：**Qwen3-TTS 0.6B CustomVoice（Apache-2.0）**，5 句各出 3 条 take（共 15 条），逐条 ASR 回听选优；选片 `VO-1:3 / VO-2:3 / VO-3:3 / VO-4:2 / VO-5:3`，裁首尾静音、RMS 统一约 −19 dBFS。
- 配乐：**ACE-Step 1.5 turbo（Apache-2.0）**出 2 条 50 秒纯音乐，选 take 1；先测 LUFS 再决定混音增益，不拍脑袋写 −14 dB。
- 环境声与 10 个动作音效：**numpy + scipy 程序化自制**，无第三方采样，台账写“自制”；不冒充录音棚素材。
- 音色授权：只用明确授权的合成音色或本人录音；不使用未经授权的他人声音，台账单独记一行。

**不适合谁**：想克隆明星/主播声音、或不标来源直接把网上音效混进成片的人。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| 5 句旁白与入点 | `02_script/script.md` | 不知道每句何时进、何时出 |
| 画面动作时间 | `03_storyboard/shotlist.csv`、`timeline.json` | 音效对不上动作，混音后还要返工 |
| 音色与许可口径 | 音色授权说明、模型许可页 | 台账缺项，交付时不能商用 |
| 输出目录 | `05_audio/`、`10_logs/` | 分轨与日志混在一起，后期找不到版本 |

## 本地路线（主栏）

1. **生成旁白 take**：用 Qwen3-TTS 0.6B CustomVoice（`speaker=Uncle_Fu`，CPU），5 句各生成 3 条 take，文件名 `vo_1_take1.wav … vo_5_take3.wav`，全部 48 kHz / 24-bit 单声道。
2. **ASR 回听选片**：用 faster-whisper small（CPU int8）逐条转写，核对是否漏字/改字；选片后裁掉首尾静音，统一 RMS 约 −19 dBFS，写进 `10_logs/vo-selection.json`。
3. **生成配乐**：ACE-Step 1.5 turbo 生成 2 条 50 秒 instrumental（66 bpm、D minor，无鼓无人声），测 LUFS 后选 take 1，进 `timeline.json` 的 `beds`：增益 +3.0 dB、淡入 1.5s / 淡出 2.0s。
4. **自制环境声与音效**：用 numpy/scipy 合成 50 秒动态天气床 `amb_weather.wav`（黄昏河面→风起雨落→暴雨→雨歇清晨，原始 −17.2 LUFS，混音 −8 dB、淡入 0.6s）；合成 10 个动作音效，按表摆位。
5. **按 `timeline.json` 摆位**：旁白 5 句起点分别是 0.6 / 5.8 / 15.5 / 30.6 / 45.4 秒；10 个音效起点落在动作前摇 ≤ 0.25 秒内，衰减尾音允许溢出切点 ≤ 1 秒。
6. **混成一轨 `vo.wav` 与 `audio-cue.md`**：记录每个文件的来源、许可、时长、增益与时间码；06 剪辑与 08 混音都以 `timeline.json` 为准。

**可复制：TTS 旁白提示（每句单独生成，不一次念完整段）**

```text
语气克制、平静，像在讲一件旧事；语速偏慢，句尾不要上扬：
明天大桥通车，这个渡口就要撤了。
```

```text
语气平稳，带一点疲惫的坚持；在“三十年”后略停：
三十年，我每晚都在这儿点一盏灯。
```

**可复制：BGM 提示词**

```text
cinematic ambient folk score, solo cello, soft felt piano, distant warm strings, slow emotional build from lonely dusk through tense rain to hopeful release, instrumental, no vocals, no drums, 66 bpm, D minor, 50 seconds
```

## 完整代入例：《渡口的灯》

**旁白成品（5 句）**

| 序号 | 镜号 | 入点–出点 | 时长 | 选中 take | 文字 |
|---|---|---|---|---|---|
| VO-1 | S01 | 0.6–4.107s | 3.507s | take 3 | 明天大桥通车，这个渡口就要撤了。 |
| VO-2 | S02 | 5.8–9.217s | 3.417s | take 3 | 三十年，我每晚都在这儿点一盏灯。 |
| VO-3 | S04 | 15.5–19.385s | 3.885s | take 3 | 可今晚最后一条船，还没回来。 |
| VO-4 | S07 | 30.6–33.768s | 3.168s | take 2 | 只要灯还亮着，就有人能找到岸。 |
| VO-5 | S10 | 45.4–48.7s | 3.300s | take 3 | 桥通了，这盏灯得有人接着点。 |

**配乐与环境床**

| 轨 | 文件 | 来源 / 许可 | 成片摆位 |
|---|---|---|---|
| BGM | `bgm.wav` | ACE-Step 1.5 turbo（Apache-2.0），2 选 1，take 1，50 秒 | +3.0 dB；淡入 1.5s / 淡出 2.0s |
| AMB | `amb_weather.wav` | numpy/scipy 自制，50 秒动态天气床 | −8.0 dB；淡入 0.6s |

**10 个动作音效（全部自制合成）**

| 编号 | 文件 | 镜号 | 起点 | 时长 | 动作点 | 增益 |
|---|---|---|---|---|---|---|
| SFX-1 | sfx_lamp_hang.wav | S01 | 2.15s | 1.4s | 2.20s 挂灯 | −8 dB |
| SFX-2 | sfx_wipe.wav | S02 | 5.80s | 2.2s | 5.90s 擦布 | −12 dB |
| SFX-3 | sfx_gale.wav | S03 | 10.10s | 2.8s | 10.30s 风起 | −9 dB |
| SFX-4 | sfx_thunder.wav | S03 | 11.40s | 4.2s | 11.60s 闷雷 | −10 dB |
| SFX-5 | sfx_rope.wav | S04 | 15.80s | 2.4s | 16.00s 缆绳 | −10 dB |
| SFX-6 | sfx_match.wav | S06 | 25.55s | 1.8s | 25.65s 划火柴 | −7 dB |
| SFX-7 | sfx_flame.wav | S06 | 26.35s | 2.6s | 26.50s 火苗重燃 | −8 dB |
| SFX-8 | sfx_boat_bump.wav | S08 | 35.20s | 2.8s | 35.30s 船碰码头 | −7 dB |
| SFX-9 | sfx_steps.wav | S08 | 36.35s | 2.8s | 36.45s 跨码头脚步 | −9 dB |
| SFX-10 | sfx_lamp_handle.wav | S09 | 41.45s | 1.6s | 41.55s 递灯提环 | −6 dB |

<figure class="studio-figure" data-studio-figure="station-voice">
  <img src="/assets/studio/diagrams/station-voice.svg" alt="工位 05 声音四轨结构：旁白轨五句落在 0.6–4.107 秒、5.8–9.217 秒、15.5–19.385 秒、30.6–33.768 秒、45.4–48.7 秒；音乐轨 0 到 50 秒淡入淡出；环境轨动态天气床铺底；音效轨十个动作点对齐画面" width="960" height="400" loading="lazy" decoding="async">
  <figcaption>图 1 · 五条声音轨：旁白、配乐、动态环境、10 个动作音效，全部按 50 秒时间线摆位 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

**参考机实测**

| 项目 | 实测 / 记录 |
|---|---|
| 旁白 TTS | Qwen3-TTS 0.6B CustomVoice，15 条 take / 245.9 秒（CPU）；5 句各选 1 条 |
| 配乐 BGM | ACE-Step 1.5 turbo，2 条合计 20.3 秒（GPU）；选 take 1，成片增益 +3 dB |
| 环境与音效 | 自制 50 秒 `amb_weather.wav` + 10 个 `sfx_*.wav`（numpy/scipy，无第三方采样） |
| ASR 回听 | faster-whisper small CPU int8：15 条 take 与成片各回听，合计 27.3 秒 |

**踩坑与修复**：TTS 的 `vo_3_take1` 漏了“可”字，靠逐条 ASR 回听才发现并弃用；BGM 初版只写“−14 dB”没测 LUFS，后来改成先测原始电平再回写 `beds` 增益并重跑混音。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/05-audio-waveforms.jpg" alt="四条音频波形自上而下：旁白整轨、配乐、动态环境声、成片混音" width="1200" height="600" loading="lazy" decoding="async"><figcaption>05 工位波形：旁白整轨（黄）、50 秒配乐（蓝）、动态环境声（绿）、成片混音（红），取自真实 WAV。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 验收清单

- [ ] 旁白、配乐、环境声、音效分轨保存，全部 48 kHz / 24-bit WAV
- [ ] 5 句旁白每句 ≤ 5 秒、互不重叠，起点落在各自镜头内
- [ ] 每句旁白至少 2 条 take，经 ASR 回听无漏字/改字
- [ ] 10 个音效起点在动作前摇 ≤ 0.25 秒内；尾音溢出切点 ≤ 1 秒
- [ ] BGM 与 AMB 的增益来自实测 LUFS，不是拍脑袋写的
- [ ] 所有声音素材登记进 `license-ledger.csv`（含自制声明或 CC0 来源）
- [ ] 人声授权可追溯，不使用未经授权的他人声音
- [ ] `audio-cue.md` 与 `timeline.json` 的时间码一致

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 旁白听不清、被 BGM 盖住 | BGM 增益凭感觉写，没测原始 LUFS | 先测 BGM 与旁白 RMS/LUFS | 回写 `timeline.json` 的 `beds` 增益并重跑 `mix-audio.mjs` |
| 一句 TTS 漏字或读错 | 只看波形没回听文本 | 用 faster-whisper 逐条转写比对原文 | 换同句另一条 take，或调整标点重生成 |
| 音效比动作早半秒或晚半秒 | 按镜头起点摆位，没看动作点 | 把 `start_s` 对准 `action_at_s` 前 0.1–0.2 秒 | 回写 `timeline.json` 的 `sfx` 并重跑混音 |
| 环境声从头到尾一个音量 | 静态噪声循环，没有随剧情起伏 | 按“黄昏→风起→暴雨→清晨”做动态包络 | 分段合成后拼接，混音里用 −8 dB 铺底 |
| 想直接下“免费音效包” | 没核对许可与署名 | 先用 res.tvcn.org 的 CC0 条目并留证据 | 取不到就自制合成，台账写“自制” |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 旁白 TTS（15 条，CPU） | 245.9 秒 |
| BGM（2 条，GPU） | 20.3 秒，显存峰值 14,600 MiB |
| ASR 回听（15 条 + 成片，CPU） | 27.3 秒 |
| 环境声 + 10 音效自制 | 随脚本生成（未单独计时） |
| 花费 | 0 元（全本地 + 自制） |

## 参考来源与下一步

- Qwen3-TTS 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen3-TTS
- ACE-Step 官方仓库（Apache-2.0）：https://github.com/ace-step/ACE-Step
- faster-whisper 官方仓库（MIT）：https://github.com/SYSTRAN/faster-whisper
- 免费可商用素材库：[res.tvcn.org](https://res.tvcn.org/)

下一步：[工位 06 镜头生成](/studio/video/)，用 10 张首帧和 5 句旁白时长去生成 10 镜 × 2–3 条 take。
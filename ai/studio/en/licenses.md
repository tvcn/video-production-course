---
title: "Licensing and compliance: how to keep four ledgers for models, fonts, music and effects"
summary: "A practical licensing page for local AI filmmaking: pass the “unrestricted free commercial first” gate, then classify each item into four levels: unrestricted, capped, territory/attribution and non-commercial. Covers LTX-2.5's roughly US$10M revenue cap and no-direct-competition clause, MiniMax H3 kept local-only and absent from the film, and banned non-commercial or research licences such as FLUX.1 dev, FLUX.2 klein 9B and Qwen-Image 2.1. Includes The Ferry Lamp ledger, a fillable license-ledger.csv template and a pre-publication checklist."
lang: en
slug: studio-stack-licenses
section: studio
type: studio
level: intermediate
deep_minutes: 11
hero_eyebrow: "LOCAL STACK · LICENSES"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
task: {"output":"A filled license-ledger.csv: every piece of software, weight, asset and voice has a licence name, evidence file and risk level","time":"30 minutes to start; about 2 minutes per new item","cost":"0 CNY","difficulty":"Intermediate: read the LICENSE and model card","not_for":"Anyone who wants to skip this and publish commercially"}
related: [ai.studio-stack-models, ai.studio-deliver, ai.studio-downloads, ai.studio-stack-install]
---

## The short version: pass the free-commercial gate, then record the limit type

Licensing is not a table you fill in before delivery; it is the **first gate before downloading a model**. Order is fixed: unrestricted free commercial first → quality → fewest restrictions. Models that are free but capped or territory-limited are used only when explicitly accepted and logged. Non-commercial or research licences are excluded.

- **Preferred (level 1, unrestricted)**: Apache-2.0 / MIT / CC0 — keep copyright and licence notices, no revenue, territory or attribution gate.
- **Second (level 2 capped / level 3 territory)**: LTX-2.5 (free commercial below roughly US$10M annual revenue, no direct competition; logged in *The Ferry Lamp*); MiniMax H3 (local comparison only, never published or in the film).
- **Banned (level 4 non-commercial / research)**: FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS / ChatTTS, MusicGen. Do not use in commercial work; replace any output already generated.
- **Two other traps**: voices and fonts. Use only a licensed synthetic speaker or your own voice; use an open OFL font for subtitles (the sample used LXGW WenKai Medium, OFL 1.1), never an unlicensed commercial font.

<figure class="studio-figure" data-studio-figure="license-flow">
  <img src="/assets/studio/diagrams/license-flow-en.svg" alt="Four-step licence decision: is it free commercial, is it unrestricted, are limited terms acceptable, non-commercial or research licences banned; then log in license-ledger.csv" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Four steps: exclude non-commercial first, then separate unrestricted from capped <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Four licence levels

| Level | Test | Typical licence / models | Commercial terms |
|---|---|---|---|
| 1 Unrestricted | Apache-2.0 / MIT / CC0, no revenue, territory or attribution gate | Qwen-Image 2512, Wan 2.2, Qwen3-TTS, ACE-Step 1.5, Qwen2.5, faster-whisper, numpy/scipy self-made | Keep notices; preferred |
| 2 Capped free commercial | Free but with revenue/size cap or competition limit | LTX-2.5 (about < US$10M revenue; no direct competitor product) | Record revenue basis, link and check date; pay above cap |
| 3 Territory / attribution / disclosure | Excludes regions or requires UI credit / AI disclosure | MiniMax H3 (excludes EU/UK/South Korea/US and has a US$20M cap plus disclosure terms — check current terms) | Not published in this sample, not in the film |
| 4 Non-commercial / research | Study, research or non-commercial only | FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS, MusicGen | Never in commercial work; replace outputs |

**Two confusions to avoid**: FLUX.2 klein 4B and 9B do not share a licence (4B Apache-2.0, 9B FLUX NCL non-commercial), but *The Ferry Lamp* uses neither. H3 is not “free and unrestricted”; even local runs cannot be published commercially without checking its terms.

## The Ferry Lamp ledger (as written in `license-ledger.csv`)

| Asset role | Asset / model | Version / file | Licence | Commercial terms |
|---|---|---|---|---|
| Film visuals | LTX-2.5 I2V | `ltx25-i2v-1280x704-5s.json`, 1280×704, 24 fps, 121 frames, 5 s | LTX-2.5 licence (limited free commercial) | Free below roughly US$10M entity revenue; current terms; no direct competition; logged |
| Keyframes and boards | Qwen-Image 2512 | `qwen-image-2512-t2i-1280x720.json` | Apache-2.0 | Free commercial with notice; AI-generated |
| Narration | Qwen3-TTS 0.6B CustomVoice | speaker Uncle_Fu, CPU | Apache-2.0 | Free commercial; synthetic voice, not a real person, no cloning |
| Score | ACE-Step 1.5 turbo | `bgm.wav` take 1, 50 s, D minor 66 bpm | Apache-2.0 | Free commercial; instrumental, no vocals |
| Ambience + 10 effects | Self-made procedural audio | `amb_weather.wav` + `sfx_*.wav` × 10 | Project original | Commercially usable; numpy/scipy synthesis, no third-party samples |
| ASR check | faster-whisper small | CPU int8 | MIT | QC only, not in film |
| Title / subtitle font | LXGW WenKai Medium | v1.530 | SIL OFL 1.1 | Free commercial, embeddable; keep OFL text when redistributing |
| Text (story / script / shot list) | The Ferry Lamp original | `00_brief/… 03_storyboard/…` | Project original | Fictional characters, no third-party novel or script |
| Tools | ComfyUI / FFmpeg / Node.js | 0.50.0 / 9.0.1 / v26.8.1 | GPL-3.0 / LGPL-GPL / MIT | Tools do not claim film copyright; obey licences when redistributing tools |
| Comparison model (not in film) | MiniMax H3 / Wan 2.2 | Local comparison only | Per model terms | H3 not published or in film; Wan 2.2 (Apache-2.0) unrestricted fallback |

## Copyable template: `license-ledger.csv`

```csv
asset_role,asset_or_model,version_or_file,license,commercial_use,limits_or_notes,evidence
Film visuals,LTX-2.5 i2v,ltx25-i2v-1280x704-5s.json,LTX-2.5 licence (limited free commercial),Free below about US$10M entity revenue,Check current terms; no direct competition; logged,workflows/ltx25-i2v-1280x704-5s.json
Keyframes / boards,Qwen-Image 2512,qwen-image-2512-t2i-1280x720.json,Apache-2.0,Free commercial,Keep licence and copyright notices; AI-generated,workflows/qwen-image-2512-t2i-1280x720.json
Narration TTS,Qwen3-TTS 0.6B CustomVoice,Qwen3-TTS-12Hz-0.6B-CustomVoice · Uncle_Fu · CPU,Apache-2.0,Free commercial,Synthetic voice; no real-person cloning,10_logs/tts-log.json
Score BGM,ACE-Step 1.5 turbo,bgm.wav · take1 · 50s,Apache-2.0,Free commercial,Instrumental no vocals,10_logs/bgm-log.json
Ambience and effects,Self-made procedural audio,amb_weather.wav + sfx_*.wav × 10,Project original,Commercially usable,numpy/scipy synthesis; no third-party samples,10_logs/make_audio_assets.py
ASR check,faster-whisper small,CPU int8,MIT,Free commercial,QC only; not in film,10_logs/asr-result.json
Subtitle font,LXGW WenKai Medium,v1.530,SIL OFL 1.1,Free commercial,Keep OFL text on redistribution,10_logs/fonts/LXGWWenKai-Medium.ttf
```

## Pre-publication checklist

1. **List every model and asset actually used** in the film and pack; put comparison models in a separate “not in film” row.
2. **Open the upstream licence text**, not just a model-card summary; record licence name, link, date and file version.
3. **State the entity and use**: for LTX-2.5 record the revenue basis and the no-direct-competition clause; if over the cap or unacceptable, rerun video with Wan 2.2 5B.
4. **Check fonts and voices**: subtitles and title use OFL or cleared fonts; TTS uses a licensed speaker or your own voice, never cloning.
5. **Keep evidence**: the `evidence` column points to a file path or URL; store licence texts in `10_logs/licenses/`.
6. **Disclose AI**: mark AI-generated where the platform or client requires; keep copyright notices for LTX-2.5 and Apache-2.0 assets in the delivery docs.

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Film taken down for a non-commercial weight | Model card skipped | Open the licence text and check for NC/research terms | Regenerate the station with an Apache-2.0 model; remove old output |
| Thinking LTX-2.5 is fully unrestricted | Only remembered “free below US$10M” | Read the no-direct-competition clause and current terms | Log it; switch to Wan 2.2 5B for zero restriction |
| H3 comparison clips found in the pack | Treated local test as publishable | Remove H3 outputs from pack and site | Mark “not public, not in film” in the ledger |
| Subtitle font infringes | Used a commercial system font | Switch to LXGW WenKai or Source Han (OFL) | Reburn subtitles and rerun QC |
| Effects come from an unknown “free pack” | No CC0/CC-BY proof on source page | Find the original licence page | If absent, delete and synthesise replacements |

## Cost and time

| Item | Reference |
|---|---|
| First ledger | About 30 minutes |
| Each new model or asset | About 2 minutes |
| Licence cost for this film | 0 CNY (LTX-2.5 in-limit; Apache-2.0 / MIT / OFL / self-made) |
| Cost of a licence mistake | Takedown and rework, far above ledger time |

## Sources and next step

- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License 1.1: https://openfontlicense.org/
- Wan 2.2 (Apache-2.0): https://github.com/Wan-Video/Wan2.2
- Qwen-Image (Apache-2.0): https://github.com/QwenLM/Qwen-Image
- LXGW WenKai (OFL 1.1): https://github.com/lxgw/LxgwWenKai

Next: take the ledger into [Station 09 Delivery](/en/studio/deliver/), or return to the [model matrix](/en/studio/stack/models/).
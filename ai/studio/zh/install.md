---
title: "安装与联调：8 个检查点，从零装好本地 AI 出片环境"
summary: "本地 AI 出片环境的安装顺序与 8 个联调检查点：显卡驱动、FFmpeg、Node/Python、ComfyUI、图像模型 Qwen-Image 2512（Apache-2.0）、视频模型 Wan 2.2 5B（Apache-2.0 无限制）或 LTX-2.5（本片实跑，限额条款）、旁白 Qwen3-TTS 0.6B CustomVoice 与 faster-whisper（MIT）、剪辑混音 QC 脚本。附可直接提交的横屏 API 工作流、统一 runner、只读自检脚本与参考机实测读数。"
lang: zh
slug: studio-stack-install
section: studio
type: studio
level: beginner
deep_minutes: 12
hero_eyebrow: "本地栈 · INSTALL"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "none"
task: {"产出":"一个通过 8 个检查点的本地环境 + 目录规范 + hardware-log.md 的联调记录","时间":"A 档 1–2 小时；B / C 档 40–90 分钟","花费":"0 元（只花带宽与磁盘）","难度":"入门到进阶：复制命令、看报错、按表处理","不适合":"完全没有命令行经验、也不愿看报错的用户（建议先走云端补位）"}
related: [ai.studio-stack-hardware, ai.studio-stack-models, ai.studio-stack-licenses, ai.studio-choose]
---

## 先看结论：按顺序装，一次只验证一样

安装最容易翻车的地方，是“一口气装完再排查”。正确节奏是**装一样、测一样、记一行读数**；任何一步没通过，不进入下一步。

1. **先装基础**：显卡驱动 → FFmpeg → Node.js（≥ 22，参考机 v26.8.1）→ Python（3.10+）。
2. **再装引擎**：ComfyUI 0.50.0（端口 8188，`/system_stats` 能访问）；Ollama 可选，只有想用 LLM 写草稿才装（参考机未装，主样片人工定稿）。
3. **先验证链路再下大模型**：图像先跑通 **Qwen-Image 2512**（Apache-2.0）1280×720；视频优先验证 **Wan 2.2 5B**（Apache-2.0 无限制）720p；要复现《渡口的灯》再下 LTX-2.5（限额免费商用，约 17.4GB + 文本编码器 14.3GB，已登记）。
4. **声音最后装**：Qwen3-TTS 0.6B CustomVoice（Apache-2.0，CPU 也能跑）+ faster-whisper small（MIT）。
5. **用资料包脚本联调**：`check-local-ai.ps1` 只读自检；`run-comfy-workflow.mjs`、`render-cut.mjs`、`mix-audio.mjs`、`qc-report.mjs` 四个生产脚本跑一次最小闭环。

<figure class="studio-figure" data-studio-figure="install-order">
  <img src="/assets/studio/diagrams/install-order.svg" alt="8 步安装顺序：显卡驱动、FFmpeg、Node 与 Python、ComfyUI、Qwen-Image 2512 图像模型、Wan 2.2 5B 或 LTX-2.5 视频模型、Qwen3-TTS 与 faster-whisper、剪辑混音 QC 脚本；每一步先验证再进入下一步" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>图 1 · 安装顺序：基础 → 引擎 → 图像 → 视频 → 声音 → 脚本联调 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 8 个检查点（Windows 主线）

| # | 装什么 | 怎么装 / 命令 | 通过标准 | 失败先查 |
|---|---|---|---|---|
| 1 | 显卡驱动 | 官网装 NVIDIA Game Ready / Studio 驱动（参考机 621.47） | `nvidia-smi` 能看到显卡与显存 | 是否核显输出、驱动是否装成旧版 |
| 2 | FFmpeg | 下载完整构建解压并把 `bin` 加进 PATH（参考机 9.0.1） | `ffmpeg -version`、`ffprobe -version` 都有输出，含 libx264 / aac / loudnorm | PATH 顺序、是否只装了缩水版 |
| 3 | Node / Python | Node ≥ 22（参考机 v26.8.1）；Python 3.10+ 并建虚拟环境 | `node -v`、`python --version` 正常 | 多版本冲突，固定一个终端窗口 |
| 4 | ComfyUI | 按官方 Windows 安装包或手动部署，监听 `127.0.0.1:8188` | 浏览器打开或 `curl http://127.0.0.1:8188/system_stats` 返回 JSON；参考机 0.50.0 | 端口被占、模型目录未配置 |
| 5 | 图像模型 | 放 Qwen-Image 2512 权重；提交 `workflows/qwen-image-2512-t2i-1280x720.json` | 1280×720 横图 1 分钟内出、无黑图；记峰值显存（参考机 23,678 MiB） | 显存不足→关其他程序/换低比特版/降分辨率 |
| 6 | 视频模型 | 无限制先测 `workflows/wan22-ti2v-5b-i2v-720p-5s.json`；复现主片用 `workflows/ltx25-i2v-1280x704-5s.json` | 单条 5 秒视频能播、帧数正确；LTX 单条参考 58.4–78.2 秒、峰值 23,936 MiB | 显存不足→B 档改 Wan 5B 576p；首次加载慢看日志 |
| 7 | 旁白与字幕 | Qwen3-TTS 0.6B CustomVoice（CPU 可跑）+ faster-whisper small | 生成 1 句 48 kHz WAV；ASR 能转写出这行字 | 缺少 ffmpeg 在 PATH、模型下载不完整 |
| 8 | 脚本联调 | 跑 `check-local-ai.ps1`；用 `scripts/render-cut.mjs` 等跑最小测试 | 产出粗剪 mp4、mix.wav、qc.md；`qc-report.mjs` 能读出 7 项 | 路径含空格、Node 版本过低、工作目录不对 |

## 可复制命令（最小联调）

```powershell
# 0) 只读自检（资料包 scripts 目录）
pwsh .\scripts\check-local-ai.ps1

# 1) 图像：Qwen-Image 2512 横屏 1280×720（在 assets/studio 目录下）
node scripts/run-comfy-workflow.mjs workflows/qwen-image-2512-t2i-1280x720.json `
  --prompt "黄昏的江南渡口，青灰色木桩上挂着一只黄铜煤油防风灯，暖黄灯光与冷青河面，远山薄雾，无人物，无文字，写实电影感，16:9，横屏。" `
  --seed 20261231 --out out/keyframes

# 2) 视频：LTX-2.5 横屏 5 秒（无限制项目改为 wan22-ti2v-5b-i2v-720p-5s.json）
node scripts/run-comfy-workflow.mjs workflows/ltx25-i2v-1280x704-5s.json `
  --image out/keyframes/v2_k3_dusk_00001_.png `
  --prompt "首帧定稿；镜头极缓慢推近，黄昏渡口，老周背对镜头把煤油灯挂上木桩，动作克制自然，镜头平稳，写实电影感，16:9。" `
  --seed 20261535 --length 121 --out out/takes

# 3) 剪辑 / 混音 / QC 脚本帮助
node scripts/render-cut.mjs --help
node scripts/mix-audio.mjs --help
node scripts/qc-report.mjs --help
```

## 参考机读数（2026-12-27）

| 项 | 读数 |
|---|---|
| 硬件 | Ultra 9 275HX · RTX 5090 Laptop 24,463 MiB · 63.4GB 内存 · Windows 11 |
| 软件 | 驱动 621.47 · ComfyUI 0.50.0 · FFmpeg 9.0.1 · Node v26.8.1 · Ollama 未装 |
| 模型（本片实际用） | Qwen-Image 2512、LTX-2.5、Qwen3-TTS 0.6B CustomVoice、ACE-Step 1.5 turbo、faster-whisper small |
| 模型（备选/对照） | Wan 2.2 5B 未启用；MiniMax H3 仅本地对照、不入片 |
| 实测峰值 | Qwen-Image 23,678 MiB · LTX-2.5 23,936 MiB · ACE-Step 14,600 MiB |
| 实测耗时 | Qwen-Image 19 任务 157.8 秒；LTX 25 条 1,566.1 秒；Qwen3-TTS 15 条 245.9 秒（CPU） |

## 完整代入例：《渡口的灯》环境怎么配

| 检查点 | 本片实际配置 | 产物 / 证据 |
|---|---|---|
| 1 驱动 | 621.47，24,463 MiB 显存 | `10_logs/environment.json` |
| 2 FFmpeg | 9.0.1，libx264 + AAC + loudnorm | `qc.json`、`ffprobe-final.json` |
| 3 Node | v26.8.1 | 脚本运行日志 |
| 4 ComfyUI | 0.50.0，API 工作流提交 | `keyframes-log.jsonl`、`takes-log.jsonl` |
| 5 图像 | Qwen-Image 2512，19 任务出 5 板 + 10 首帧 + 4 张 q2 | `04_keyframes/final/`、`keyframes.csv` |
| 6 视频 | LTX-2.5 1280×704，25 条 take | `06_takes/good/S01–S10.mp4`、`take-selection.json` |
| 7 声音 | Qwen3-TTS 15 条 + faster-whisper 回听 + ACE-Step 2 条 + 自制 11 个音频 | `05_audio/`、`tts-log.json`、`bgm-log.json` |
| 8 脚本 | `render-cut.mjs` 14.4 秒 / `mix-audio.mjs` 0.45 秒 / `qc-report.mjs` 2.01 秒 | `07_edit/`、`08_finish/qc.md` |

## 验收清单

- [ ] 8 个检查点全部通过，并把版本与读数写进 `hardware-log.md`
- [ ] `nvidia-smi` 显存读数与档位匹配（A 档 24GB / B 档 12–16GB / C 档云补位）
- [ ] ComfyUI `/system_stats` 可访问，端口与本机一致
- [ ] 图像工作流能出 1280×720 横图，视频工作流能出 5 秒横屏
- [ ] 旁白能出 48kHz WAV，ASR 能回听
- [ ] 4 个生产脚本能跑通，`qc-report.mjs` 能读出 7 项
- [ ] 已确认模型许可，非商用/研究许可模型没有进环境说明与项目目录
- [ ] 先测的是 Wan 2.2 5B 或 Qwen-Image 2512 这类 Apache-2.0 模型；LTX-2.5 限额条款已知晓并登记

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| `nvidia-smi` 不是内部命令 | NVIDIA 驱动没装或 PATH 异常 | 重装官方驱动并重启 | 确认不是只用核显输出 |
| `ffmpeg -version` 找不到 loudnorm | 装了精简版构建 | 换完整构建（含 libx264/aac/loudnorm） | 重新加进 PATH 并在新终端验证 |
| ComfyUI 提交工作流 400/500 | 模型文件不在工作流指定目录或节点缺失 | 看 ComfyUI 控制台第一条报错 | 对照 `workflows/README.md` 核对模型名与路径 |
| 24GB 显存还是 OOM | 图像/视频工作流同时驻留或桌面占显存 | 重启 ComfyUI，一次只开一个工作流 | 用 `nvidia-smi` 看占用，必要时降分辨率或换 Wan 2.2 5B |
| TTS 出不了声 | 依赖没装或模型路径不对 | 看 Qwen3-TTS 安装日志 | 先用 CPU 跑通 1 句再调 |
| 脚本报 Node 版本错误 | Node < 22 或全局包缺失 | 升级 Node 到 22+ | 在 `assets/studio` 目录下按脚本说明装依赖 |

## 成本与耗时

| 档位 | 安装 + 联调 | 模型磁盘 | 主要组合 |
|---|---|---|---|
| A（24GB） | 1–2 小时 | 约 120–160GB（主用 + 对照全下） | Qwen-Image 2512 + LTX-2.5 或 Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5 |
| B（12–16GB） | 约 1 小时 | 约 35–40GB | Qwen2.5 7B + Wan 2.2 5B 576p/720p + Qwen3-TTS（CPU）+ faster-whisper |
| C（无独显） | 40–90 分钟 | 仅声音与脚本 < 10GB | 本地做文本/声音/字幕/剪辑，视频走云补位 |

## 参考来源与下一步

- ComfyUI 官方文档：https://docs.comfy.org/
- ComfyUI 官方仓库：https://github.com/comfyanonymous/ComfyUI
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- FFmpeg 官方下载：https://ffmpeg.org/download.html

下一步：装完先跑[工位 04 关键帧](/studio/keyframes/)，或回[本地模型矩阵](/studio/stack/models/)确认下载清单。
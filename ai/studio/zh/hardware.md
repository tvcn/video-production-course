---
title: "本地硬件与系统：三档配置、三系统差异与只读检测"
summary: "本地 AI 出片的硬件与系统底盘：A / B / C 三档配置、Windows / macOS / Linux 差异、显存与可跑模型对照（Qwen-Image 2512 峰值 23,678 MiB、LTX-2.5 峰值 23,936 MiB、ACE-Step 1.5 峰值 14,600 MiB、Wan 2.2 5B 作为无限制兜底）、只读检测命令，以及 RTX 5090 Laptop 24GB 参考机的真实检测与《渡口的灯》实测记录（2026-12-27）。"
lang: zh
slug: studio-stack-hardware
section: studio
type: studio
level: beginner
deep_minutes: 9
hero_eyebrow: "本地栈 · HARDWARE"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "none"
task: {"产出":"一份填好的 hardware-log.md：档位、显卡、显存、内存、磁盘、工具版本","时间":"5–10 分钟","花费":"0 元","难度":"入门：复制命令、粘贴结果","不适合":"已经确定只用云端的人"}
related: [ai.studio-choose, ai.studio-stack-install, ai.studio-stack-models, ai.studio-benchmarks]
---

## 先看结论：24GB 显存是“能全本地跑完 50 秒横屏片”的舒适线

《渡口的灯》在 RTX 5090 Laptop 24GB 上全本地跑完：Qwen-Image 2512 峰值 23,678 MiB、LTX-2.5 峰值 23,936 MiB、ACE-Step 1.5 峰值 14,600 MiB，已经贴近 24GB 上限，所以**显存预算必须按实测 MiB 算，不能按标称 24GB 算**。

- **A 档（24GB 显存）**：全流程本地方案。图像 Qwen-Image 2512；视频本片用 LTX-2.5（限额免费商用），要求完全无限制改 Wan 2.2 5B（Apache-2.0）；旁白 Qwen3-TTS 0.6B CustomVoice（CPU）；配乐 ACE-Step 1.5（Apache-2.0）；字幕/回听 faster-whisper small（MIT）。
- **B 档（12–16GB 显存）**：图像 16GB 可试 Qwen-Image 2512 低分辨率/量化版，12GB 走云补位；视频用 Wan 2.2 5B 576p / 720p；旁白与 ASR 纯 CPU 可跑；剪辑导出不受影响。
- **C 档（8GB、核显或无独显）**：本地做文本、旁白、ASR、字幕、剪辑与 QC，图像和视频走云补位。
- **不要同时驻留图像与视频工作流**：参考机跑 LTX 时只剩约 500 MiB 余量；同时开 Qwen-Image 与 LTX 会直接 OOM。

<figure class="studio-figure" data-studio-figure="hardware-tiers">
  <img src="/assets/studio/diagrams/hardware-tiers.svg" alt="硬件三档：A 档 24GB 显存全流程本地，Qwen-Image 2512 峰值 23678 MiB、LTX-2.5 峰值 23936 MiB；B 档 12 到 16GB 用 Wan 2.2 5B 与 CPU 声音；C 档 8GB 或无独显只做本地声音文字与剪辑，视频走云补位" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · A / B / C 三档：显存决定视频与图像能不能全本地 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 三档配置与推荐栈

| 档位 | 硬件参考 | 文本 | 图像 | 视频 | 声音与字幕 | 磁盘 |
|---|---|---|---|---|---|---|
| **A** | Windows/Linux + NVIDIA 24GB（RTX 3090 / 4090 / 5090 Laptop 等），64GB 内存 | Qwen2.5 14B Q4_K_M（可选） | Qwen-Image 2512（峰值 23,678 MiB） | 本片：LTX-2.5（限额条款）；零限制：Wan 2.2 5B（Apache-2.0） | Qwen3-TTS（CPU）+ ACE-Step 1.5 + faster-whisper | 约 120–160GB |
| **B** | NVIDIA 12–16GB；Apple 芯片 32GB 统一内存以上（偏 B） | Qwen2.5 7B Q4_K_M（16GB 可试 14B Q4） | 16GB 试 Qwen-Image 2512 降分辨率/量化版；12GB 云补位 | Wan 2.2 5B 576p / 720p；不把 LTX-2.5 当稳定生产 | Qwen3-TTS（CPU）+ faster-whisper；ACE-Step 视显存 | 约 35–40GB |
| **C** | 8GB 显存、核显、无独显或 Apple 16GB 内存 | 本地 Qwen2.5 3B/7B 写草稿 | 云补位 | 云补位 | Qwen3-TTS（CPU）+ faster-whisper + FFmpeg 本地完成 | < 10GB（声音与脚本） |

**按显存细分**

| 显存 | 文本 | 图像 | 视频 | 结论 |
|---|---|---|---|---|
| 8GB | Qwen2.5 7B Q4_K_M（紧） | 云补位 | 不建议 | 走 C 档：本地声音/字幕/剪辑 |
| 12GB | Qwen2.5 7B Q4_K_M | 云补位或降分辨率试跑 | Wan 2.2 5B 480p / 576p | B 档入门 |
| 16GB | Qwen2.5 14B Q4_K_M | Qwen-Image 2512 降分辨率/量化版 | Wan 2.2 5B 576p / 720p | B 档舒适 |
| 24GB | Qwen2.5 14B Q4_K_M | Qwen-Image 2512（峰值约 23.7GB） | LTX-2.5（峰值 23.9GB）或 Wan 2.2 5B | A 档；一次只开一个视频工作流 |

## 三系统差异

- **Windows 11 + NVIDIA**：教程主线，CUDA 生态最完整。参考机驱动 621.47、FFmpeg 9.0.1、ComfyUI 0.50.0、Node v26.8.1。注意 PATH 与 PowerShell 引号写法。
- **Linux + NVIDIA**：同样 CUDA 路线，显存占用通常更干净；脚本用 `.sh` 自检与 `sha256sum`。
- **macOS Apple 芯片**：无 CUDA，走 MLX / MPS。32GB 统一内存以上可跑 7B–14B Q4 文本、轻量图像与 Wan 2.2 5B 试片；LTX-2.5 与 24GB 级工作流不当作稳定生产，视频走云补位。
- **无独显的 Windows 笔记本**：本地跑 CPU 的 Qwen3-TTS 与 faster-whisper 可以完成声音与字幕，剪辑导出用 FFmpeg，画面生成走云补位。

## 只读检测：把结果贴进 `hardware-log.md`

```powershell
# Windows PowerShell（只读，不改任何设置）
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB,1)}}
Get-PSDrive -PSProvider FileSystem | Select-Object Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
ffmpeg -version | Select-Object -First 1
node -v
```

```bash
# Linux
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
free -h && df -h && ffmpeg -version | head -n 1 && node -v

# macOS（统一内存，无 nvidia-smi）
system_profiler SPHardwareDataType SPDisplaysDataType | grep -E "Chip|Memory|Cores"
df -h / && ffmpeg -version | head -n 1 && node -v
```

## 完整代入例：参考机实测读数（2026-12-27）

| 项目 | 实测读数 |
|---|---|
| 机器 | Ultra 9 275HX · 63.4GB 内存 · RTX 5090 Laptop 24,463 MiB · Windows 11 |
| 软件 | 驱动 621.47 · ComfyUI 0.50.0 · FFmpeg 9.0.1 · Node v26.8.1 · Ollama 未装 |
| 图像（Qwen-Image 2512） | 19 任务，单任务 6.0–20.2 秒，合计 157.8 秒；峰值 23,678 MiB |
| 视频（LTX-2.5，1280×704 / 121 帧） | 25 条 take，单条 58.4–78.2 秒，合计 1,566.1 秒；峰值 23,936 MiB |
| 配乐（ACE-Step 1.5 turbo） | 2 条，合计 20.3 秒；峰值 14,600 MiB |
| 旁白（Qwen3-TTS 0.6B，CPU） | 15 条 take，合计 245.9 秒 |
| ASR（faster-whisper small，CPU int8） | 15 条 take 27.3 秒；成片 load 43.72 秒 + 转写 3.41 秒 |
| 共享 GPU 排队（另计） | 关键帧 366.6 分钟 + LTX 364.9 分钟 = 731.4 分钟 |
| 整片成片 | 50.000 秒 / 1920×1080 / 24fps / −14.23 LUFS / TP −1.29 dBTP / QC 7/7 |

## 验收清单

- [ ] 已跑只读检测并填好 `hardware-log.md`（档位、显卡、显存、内存、磁盘、工具版本）
- [ ] 显存档位与所选模型匹配：24GB 才把 LTX-2.5 列为主力；12–16GB 用 Wan 2.2 5B
- [ ] 磁盘剩余 ≥ 模型体积 + 工程体积 + 20GB 缓存余量
- [ ] 出片时一次只开一个视频工作流，关闭闲置图像工作流
- [ ] 记录了本机单任务耗时与 `peak_vram_mib`，不是只抄参考机数字
- [ ] macOS / 无独显机器已明确哪些工位走云补位

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 标称 24GB 却频繁 OOM | 系统/桌面占显存，实际可用只有 22–23GB | 关浏览器硬件加速、关其他 GPU 程序 | 一次只跑一个工作流；降分辨率或换 Wan 2.2 5B |
| 16GB 卡跑 Qwen-Image 2512 失败 | 该模型峰值约 23.7GB | 降分辨率/换量化版仍不够就走云补位 | 视频用 Wan 2.2 5B，不硬上 LTX-2.5 |
| Mac 按 Windows CUDA 教程装失败 | 平台路线不同 | 走 MLX / MPS 与轻量路线 | 大模型走云补位，本地做声音/字幕/剪辑 |
| 磁盘装到一半满 | 多个量化版本 + 缓存未清 | 清 ComfyUI 旧模型与缓存 | 预算按模型体积 ×2 留余量 |
| 单条很快、批量很慢 | 把共享排队误当成本机速度 | 分开记录 `queue_s` 与 `elapsed_s` | 批量放夜间或独占 GPU |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 检测与填表 | 5–10 分钟，0 元 |
| A 档模型下载 | 约 120–160GB 磁盘 |
| B 档模型下载 | 约 35–40GB 磁盘 |
| 参考机整片 GPU 纯执行 | 1,744.2 秒 ≈ 29.1 分钟（不含排队 731.4 分钟） |
| 整片显存峰值 | 23,936 MiB |

## 参考来源与下一步

- NVIDIA 驱动下载：https://www.nvidia.com/download/index.aspx
- ComfyUI 官方文档：https://docs.comfy.org/
- FFmpeg 官方下载：https://ffmpeg.org/download.html
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2

下一步：[本地安装与 8 个检查点](/studio/stack/install/)，或回[5 步选择器](/studio/choose/)。
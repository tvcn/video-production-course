---
title: "系统与硬件选择器：5 步拿到你的本地 AI 推荐栈"
summary: "按操作系统、显卡、显存、内存、磁盘和创作目标，5 步选出你的本地 AI 推荐栈：Qwen2.5 + Qwen-Image 2512 + LTX-2.5 / Wan 2.2 5B 兜底 + Qwen3-TTS 0.6B CustomVoice + ACE-Step 1.5 + faster-whisper。附 9 条规则、只读检测方法和不登录不上传的本地计算说明；新项目按“完全免费商用无限制优先，限额免费商用须登记，非商用/研究许可禁用”过门槛。"
lang: zh
slug: studio-choose
section: studio
type: studio
level: beginner
deep_minutes: 8
hero_eyebrow: "选择器 · CHOOSE YOUR STACK"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: tool
hardware_tier: "A/B/C"
license_risk: "none"
task: {"产出":"你的档位（A/B/C）、推荐工具与模型、禁止项、必须先测项","时间":"2–5 分钟","花费":"0 元，不需要登录","难度":"入门：会选单选项即可","不适合":"不想检测、只想直接看结论的人（可直接读下面的规则表）"}
related: [ai.studio-stack-hardware, ai.studio-stack-install, ai.studio-stack-models, ai.studio-benchmarks]
---

## 先看结论：先认档位，再选模型，最后才谈出片

本地 AI 出片卡住，九成不是“模型不够强”，而是**档位错配**：12GB 显存硬上 24GB 级视频模型，或者 32GB 统一内存的 Mac 选了 Windows 教程里的 CUDA 方案。这个选择器只做一件事：用 5 个问题把你归到 A / B / C 三档，给出推荐栈、禁止项和“必须先测项”。

- 所有计算都在你的浏览器里完成，**不登录、不读设备、不上传**；结果只保存在本机 `localStorage`，也可以复制成分享链接发给同事。
- 选型顺序固定：**先过许可门槛 → 过门槛后质量优先 → 同质量选限制更少**。新项目首选完全免费商用、无使用限制的 Apache-2.0 / MIT 模型；限额免费商用只在要求放宽时使用并写进台账；非商用/研究许可直接排除。
- 参考机主样片《渡口的灯》是 A 档实跑：Qwen-Image 2512 出 5 板 + 10 首帧，LTX-2.5 出 25 条 1280×704 take，Qwen3-TTS 0.6B 出 5 句旁白，ACE-Step 1.5 出配乐，numpy/scipy 自制 10 个音效，FFmpeg 导出 50 秒 1080p24 成片（−14.23 LUFS，QC 7/7）。

<figure class="studio-figure" data-studio-figure="choose-flow">
  <img src="/assets/studio/diagrams/choose-flow.svg" alt="5 步选择流程：操作系统、显卡与显存、内存与磁盘、创作目标、许可门槛，最后得到 A、B 或 C 档推荐栈" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 5 个问题定档位：先看硬件与目标，再过许可门槛 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

<!--STUDIO:choose-->

## 5 步选择（照顺序回答）

1. **操作系统**：Windows / Linux + NVIDIA 走 CUDA（教程主线）；macOS Apple 芯片 32GB 统一内存以上归 B 档（偏慢，视频用 Wan 2.2 5B 试片，大模型走云补位）。
2. **显卡与显存**：24GB 及以上为 A 档；12–16GB 为 B 档；8GB、核显或无独显为 C 档（本地做文本/声音/剪辑，视频走云补位）。
3. **内存与磁盘**：A 档建议 64GB 内存 + 200GB 空闲磁盘；B 档建议 32GB 内存 + 80GB 空闲磁盘；磁盘不够先清 ComfyUI 缓存再下模型。
4. **创作目标**：要 50 秒横屏成片（像《渡口的灯》）→ A 档；只要 5 秒单镜测试或 720p 短片 → B 档；只要剧本/分镜/字幕/剪辑 → C 档也能做。
5. **许可门槛**：能不能接受“有年营收限额的免费商用”？不能接受 → 视频只选 Wan 2.2 5B（Apache-2.0），图像只选 Apache-2.0/MIT 模型；能接受 → 可把 LTX-2.5 列入候选并登记限额条款。

## 三档推荐栈（按许可门槛整理）

| 档位 | 硬件参考 | 文本（可选） | 图像 | 视频 | 声音与字幕 |
|---|---|---|---|---|---|
| **A** | 24GB 显存（RTX 3090 / 4090 / 5090 Laptop 等），64GB 内存 | Qwen2.5 14B Q4_K_M（Apache-2.0，可选） | Qwen-Image 2512（Apache-2.0，峰值约 23.7GB） | 零限制：Wan 2.2 5B（Apache-2.0）；本片实跑：LTX-2.5（限额免费商用，已登记） | Qwen3-TTS 0.6B CustomVoice（Apache-2.0，CPU）+ ACE-Step 1.5（Apache-2.0）+ faster-whisper small（MIT） |
| **B** | 12–16GB 显存；Apple 芯片 32GB 统一内存 | Qwen2.5 7B Q4_K_M（16GB 可试 14B Q4） | 16GB 可试 Qwen-Image 2512 降分辨率/量化版；12GB 走云补位 | Wan 2.2 5B 576p / 720p（Apache-2.0） | Qwen3-TTS 0.6B CustomVoice（CPU 也能跑）+ ACE-Step 1.5 + faster-whisper small |
| **C** | 8GB 显存、核显、无独显或 Apple 16GB 内存 | 本地 Qwen2.5 3B/7B 写草稿，或云端 | 云端按许可自查 | 云端按许可自查；剪辑/字幕/声音仍可本地 | Qwen3-TTS（CPU）+ faster-whisper（CPU）+ FFmpeg 剪辑导出 |

**按质量排序的候选（过许可门槛后）**

- **视频**：需要高画质且能接受限额 → LTX-2.5（约年营收 <US$10M 免费商用，不得直接竞争，已入《渡口的灯》台账）；要求完全无限制 → Wan 2.2 5B（Apache-2.0）；MiniMax H3 只做本地同题对照，不公开输出、不入成片。
- **图像**：Qwen-Image 2512（Apache-2.0）主线，中文语义强、横屏 1280×720 人脸与服饰稳定；《渡口的灯》5 张参考板 + 10 张终选首帧全部由它生成。
- **旁白与配乐**：Qwen3-TTS 0.6B CustomVoice（Apache-2.0）15 条 take 选 5；ACE-Step 1.5 turbo（Apache-2.0）2 条 50 秒选 1。
- **明确禁用（非商用 / 研究许可）**：FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS / ChatTTS、MusicGen。

## 只读检测：先看你机器真实底子

```powershell
# Windows PowerShell：看显卡、显存、内存与磁盘（只读，不改任何设置）
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive -PSProvider FileSystem | Select-Object Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
ffmpeg -version | Select-Object -First 1
```

```bash
# Linux：同样的只读信息
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
free -h && df -h
ffmpeg -version | head -n 1
```

**参考机读数**（RTX 5090 Laptop 24GB 实跑配置）：Ultra 9 275HX · 63.4GB 内存 · 24,463 MiB 显存 · 驱动 621.47 · FFmpeg 9.0.1 · ComfyUI 0.50.0 · Node v26.8.1；LTX 阶段显存峰值 23,936 MiB，Qwen-Image 峰值 23,678 MiB，BGM 峰值 14,600 MiB。

## 完整代入例：《渡口的灯》怎么选档

| 问题 | 《渡口的灯》的答案 | 结论 |
|---|---|---|
| 操作系统与显卡 | Windows 11 + RTX 5090 Laptop 24GB | 走 CUDA 主线，A 档 |
| 内存与磁盘 | 63.4GB 内存；工程 + 模型 + 样例约 100GB+ | 满足 A 档 |
| 创作目标 | 50 秒横屏 16:9、10 镜、5 句旁白、强故事 | 只有 A 档能全本地一次跑完 |
| 许可门槛 | 能接受 LTX-2.5 限额条款并如实登记；平台素材同时要求完全免费商用 | 图像/声音全选 Apache-2.0；视频如实登记 LTX-2.5，零限制改 Wan 2.2 |
| 必须先测项 | LTX-2.5 单条 5 秒耗时与显存；Qwen-Image 2512 单张 1280×720 耗时；Qwen3-TTS CPU 单句耗时 | 跑完再批量排队 |

## 验收清单

- [ ] 已用只读命令读到显卡、显存、内存、磁盘与 FFmpeg 版本
- [ ] 已定档位 A/B/C，并知道本档能跑什么、不能跑什么
- [ ] 已按许可门槛筛选模型：完全无限制优先，限额免费商用已知道要登记
- [ ] 视频候选只来自 Apache-2.0 / MIT 或已确认限额条款的模型
- [ ] 明确排除 FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS、ChatTTS、MusicGen
- [ ] 已经跑过至少 1 个单条测试并记下峰值显存与耗时

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 12GB 显存硬上 LTX-2.5 爆显存 | 按教程默认 A 档配置走 | 改为 B 档：视频用 Wan 2.2 5B 576p/720p | 图像/大视频走云补位，本地只做声音与剪辑 |
| 只看到模型效果，没看许可 | 直接下 HF 热门权重 | 回[许可与合规](/studio/stack/licenses/)逐项核对 | 非商用/研究许可立即移除；改用 Apache-2.0 模型重出 |
| 商用项目里混进限额模型却没登记 | 忘了 LTX-2.5 不是无限制许可 | 在 `license-ledger.csv` 补条款、链接与核验日期 | 要求零限制就换 Wan 2.2 5B 重出镜头 |
| macOS 上跑 Windows CUDA 教程 | 系统与教程错配 | 走 MLX 或轻量路线，视频先试 Wan 2.2 5B | 大模型走云补位 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 选择器本身 | 2–5 分钟，0 元，不需要登录 |
| A 档模型下载 | 约 120–160GB 磁盘（主用 + 对照全下） |
| B 档模型下载 | 约 35–40GB 磁盘 |
| A 档实跑整套《渡口的灯》 | GPU 纯执行 29.1 分钟 + 人工 6–10 小时 |

## 参考来源与下一步

- Wan 2.2 官方仓库（Apache-2.0）：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen3-TTS
- ACE-Step 官方仓库（Apache-2.0）：https://github.com/ace-step/ACE-Step

下一步：[硬件档位与显存预算](/studio/stack/hardware/) 或直接看[本地安装](/studio/stack/install/)。
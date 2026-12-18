---
related: [ai.tools-auto-edit, ai.tools, ai.start-route]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "ComfyUI 安装 + 第一条 5 秒：从 0 到能跑的本地工作流"
summary: "不要一上来就装 20 个节点、下 5 个模型。只装一个前端、一个 Manager、一套 Wan 2.2 5B，先跑 480p 5 秒，再谈 720p。"
lang: zh
slug: "tools-comfyui"
section: "tools"
type: "ai"
level: "advanced"
deep_minutes: 11
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/tools/comfyui/"
legacy_path: "/tools/comfyui/"
translation_key: "ai.tools-comfyui"
hero_eyebrow: "工具与模型 / 任务页"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"产出":"5 秒 480/720p 片段 + 工作流 JSON + 显存/耗时记录。","时间":"4–8 小时（第一次）","花费":"¥0 + 电费","难度":"进阶","不适合":"没有独显/只有核显的人；先用云，不要硬装。"}
meta: ["任务页","TVCN AI Desk","编辑 2026-12-18"]
---
## 安装前检查：三件事

第一，确认显卡型号和显存：任务管理器/GPU-Z 看，不要凭记忆。第二，确认驱动是最新稳定版，不要用 beta。第三，确认 SSD 空间：Wan 2.2 5B + 文本编码器 + VAE + 缓存，至少留 60–100GB。

如果显存 8GB，先接受"480/720p、5 秒、单镜头"；不要一开始就 1080p/14B。

| 项目 | 最低 | 推荐 | 说明 |
| --- | --- | --- | --- |
| 显存 | 8GB（5B 可卸载） | 16GB | 24GB 可跑 14B/H3 768p |
| 内存 | 32GB | 64GB | 视频工作流吃内存 |
| SSD | 100GB | 200GB+ | 模型/缓存/素材 |
| 系统 | Windows 10/11 | Windows 11 | Linux 也可 |
| 驱动 | 最新稳定版 | Studio/Game Ready 稳定 | 不要 beta |

## Desktop 还是 Portable

ComfyUI Desktop 自带 Python/环境，适合新手；Portable 是压缩包，适合不想装启动器/多版本的人。两者都不要和旧 WebUI 混装。

装完先打开模板库，确认能加载官方 Wan 2.2 工作流；不要先装自定义节点。

| 版本 | 适合 | 优点 | 注意 |
| --- | --- | --- | --- |
| Desktop | 新手/单版本 | 自带环境、更新方便 | 安装包大 |
| Portable | 进阶/多版本 | 解压即用、可控 | 要自己管 Python/路径 |
| 手动 venv | 开发/自定义 | 最灵活 | 最容易崩 |

## 模型目录：放错是"不显示"的第一原因

Wan 2.2 通常需要 diffusion model、text encoder（umt5）、VAE。把文件放到 ComfyUI 的 `models/diffusion_models`、`models/text_encoders`、`models/vae`；LoRA 放 `models/loras`。不要把所有文件丢在 `models/checkpoints`。

下载源优先官方/Comfy-Org/HuggingFace/ModelScope；核对文件名、大小、SHA256。不要用来路不明的"整合包"。

| 文件 | 目录 | 常见错误 |
| --- | --- | --- |
| Wan 2.2 5B 权重 | models/diffusion_models | 放 checkpoints |
| umt5 文本编码器 | models/text_encoders | 缺文件/放错 |
| VAE | models/vae | 用错 VAE |
| LoRA（可选） | models/loras | 触发词没写 |

## 第一条 5 秒：固定参数，先不要创作

先用官方模板，不改节点；只改提示词、分辨率、时长、seed。480p、5 秒、单镜头、batch 1。跑通后再 720p，再考虑 10 秒。

如果报错，先看 ComfyUI 控制台最后 20 行；80% 是缺节点/模型路径/显存。不要重装整个环境。

## 升级路径：5B → 14B → H3/LTX

5B 跑通后，再下 14B（16GB 起，量化更稳）；14B 跑通后再考虑 H3 768p（24GB+64GB 起，权重约 42.5GB）或 LTX 量化。每升一档，先跑同一条提示，记录耗时/显存/质量，不要凭感觉。

## 先决条件

- Windows 10/11 或 Linux；NVIDIA 显卡优先，驱动更新。
- 8GB 显存可跑 Wan 2.2 5B（可卸载），16GB 更稳；内存 32GB 起，64GB 更稳。
- 至少 100GB 空余 SSD；模型/缓存很大。
- Chrome/Edge、7-Zip；不要用 IE。

## 这一步用什么工具

- **ComfyUI**（本地） — 本地图像/视频工作流、批量、私密 价格: 免费开源；限制: 要显卡/模型/节点；新手第一周痛苦 [工具卡](index.md#tool-tool.comfyui) used\_in P03, P21, P24
- **ComfyUI Manager**（本地） — 装节点、查缺失、更新 价格: 免费；限制: 装错版本会崩 [工具卡](index.md#tool-tool.comfyui-manager) used\_in P21, P24

## 这一步用什么模型

- **Wan 2.2 5B**（本地ComfyUI） — 零成本入门、批量试错 长度: 5s起；分辨率: 480/720；音频: 无；参考: 图生/文生 [模型卡](../../models/zh/index.md#model.wan22-5b) 免费
- **Wan 2.2 14B**（本地ComfyUI） — 本地高质量、私密 长度: 5s起；分辨率: 480/720；1080放大；音频: 无；参考: 图生/文生；控制强 [模型卡](../../models/zh/index.md#model.wan22-14b) 免费
- **HunyuanVideo 1.5**（本地ComfyUI） — 本地电影感、8.3B轻量 长度: 5-10s；分辨率: 480/720；1080超分；音频: 无；参考: 文生/图生 [模型卡](../../models/zh/index.md#model.hunyuan15) 免费

## 操作步骤

1. 查显卡/显存/内存/SSD；截图记录。
2. 更新显卡驱动；装 7-Zip/Chrome。
3. 装 ComfyUI Desktop 或 Portable；只装一个。
4. 打开模板库，确认官方 Wan 2.2 工作流能加载。
5. 装 ComfyUI Manager；先不装其他节点。
6. 下载 Wan 2.2 5B + umt5 + VAE；核对 SHA256。
7. 按目录放模型；重启 ComfyUI，刷新节点。
8. 加载官方模板；480p、5 秒、batch 1。
9. 写一条简单提示，跑 1 条；记录耗时/显存。
10. 成功后 720p 再跑 1 条；保存工作流 JSON。
11. 导出 mp4，剪映拼接/字幕，确认能播。
12. 把配置/模型/参数写进项目记录。

## 可复制提示词 / 参数

**第一条测试提示词**

```text
一个安静的室内场景，窗边有一张木桌，桌上放着一杯热水，热气缓慢上升。
镜头：固定中景，轻微手持。
光：柔和窗光从右，真实质感。
时长：5 秒，16:9，24fps。
负面：不要人物、不要文字、不要镜头翻滚、不要过曝、不要塑料感。
```

**参数记录模板**

```text
日期：____
GPU：____ / 显存：____ / 内存：____
ComfyUI 版本：____
模型：Wan 2.2 5B / 14B / Hunyuan 1.5
分辨率：480p / 720p；时长：5s；batch：1
seed：____；采样器：____；步数：____
耗时：____ 秒；显存峰值：____ GB
结果：可用 / 淘汰 / 失败类型：____
```

## 验收清单

- 5 秒 ±0.5 秒；能播放；无大面积闪烁。
- 工作流 JSON 能重新加载并复现。
- 记录显卡/显存/耗时/模型/参数。
- 模型目录正确，重启后仍能识别。
- 没有装无关节点/整合包。
- 导出 mp4 能在剪映/播放器打开。

## 卡住了怎么查

| 症状 | 原因 | 先改 | 再改 |
| --- | --- | --- | --- |
| 模型不显示 | 目录错/文件名错 | 看 Manager 缺失列表 | 重放目录/刷新 |
| 显存不足 OOM | 分辨率/模型太大 | 降 480p/5B/量化 | 关其他 GPU 程序 |
| 节点缺失 | 工作流依赖自定义节点 | 装 Manager 查缺失 | 换官方模板 |
| 输出黑屏/花屏 | VAE/文本编码器错 | 换官方 VAE | 核对模型配套 |
| 生成极慢 | CPU 卸载/显存不足 | 看任务管理器 | 降分辨率/换 5B |
| 视频闪烁 | 长镜头/高运动 | 拆 3–5 秒 | 降运动/换模型 |

## 时间与成本

| 项目 | 口径 | 说明 |
| --- | --- | --- |
| ComfyUI | ¥0 | 开源 |
| Wan 2.2 5B | ¥0 | Apache 2.0 |
| 电费 | ¥0.5–2/小时 | 按整机功耗 |
| 时间 | 4–8 小时 | 第一次安装 |

## 本页口径

- 版本与日期：工具/模型参数按  2026-12-18 复核 官方公开页与页面卡片核对；价格、额度、排队与地区可用性会变，执行前再看官方页。 下次价格与版本复核：2027-01-01。
- 许可：工具/模型的许可与商用条款以官方页为准；页面里的“免费/开源/按官方”只是检索标签，不是授权结论。
- 复现口径：步骤、提示词、参数与验收清单可复现；平台队列、模型版本与账号额度不可复现，结果按失败表复测。
- 素材标识：实拍样片标注“非 AI 生成”；官方截图标注“官方公开页”；没有标注的图片是示意，不是本页实测输出。

## 本页下载物

- [ComfyUI 配置记录.md](../../assets/templates/comfyui-setup.md) 目录/模型/参数/显存记录
- [16镜头ShotList.csv](../../assets/templates/16-shot-list.csv) 本地跑通后接短剧

## 下一步

5 秒跑通后，去 [/models/wan-ltx/](../../models/zh/wan-ltx.md) 选 14B/LTX，或回 [/drama/shots/](../../drama/zh/shots.md) 接短剧。

**相关阅读**

- [Wan/LTX 深页 →](../../models/zh/wan-ltx.md)
- [模型矩阵 →](../../models/zh/index.md)
- [预算 →](../../start/zh/budget.md)
- [短剧镜头 →](../../drama/zh/shots.md)

## 常见失败与误读

常见失败是显存爆掉、节点版本冲突和模型文件放错目录；误读是看到别人截图能跑就认为自己的配置也能跑。先记录 1 次最小复现，不要一上来装几十个插件。

## 具体算例

例如在 8GB 笔记本上装 ComfyUI 和 1 个视频节点包，用 1 张静帧生成 1 条 3 秒 768p 片段；显存峰值超过 7GB 或耗时超过 12 分钟，就把镜头减到 2 秒或改云端，不要直接堆批次。

**参考来源**（参考来源，价格与可用性以官方页为准。）

- [ComfyUI 系统要求](https://docs.comfy.org/zh/installation/system_requirements)
- [ComfyUI Wan 2.2](https://docs.comfy.org/zh/tutorials/video/wan/wan2_2)

---
related: [ai.tools-auto-edit, ai.tools-comfyui, ai.start-route]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "工具全景：每一步用什么软件"
summary: "工具不是按\"最强\"排，是按\"这一步要什么\"选。先看任务，再看工具；先跑通，再订阅；先一个前端，再全家桶。"
lang: zh
slug: "tools"
section: "tools"
type: "ai"
level: "beginner"
deep_minutes: 18
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/tools/"
legacy_path: "/tools/"
translation_key: "ai.tools"
hero_eyebrow: "工具与模型 / 知识库"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"产出":"一张按任务分的工具链 + 21 张工具卡。","时间":"20–30 分钟","花费":"¥0","难度":"零基础","不适合":"想收集所有工具的人；工具越多，产出越少。"}
meta: ["知识库","TVCN AI Desk","编辑 2026-12-18"]
---
## 先分清：软件、模型、工作流

ComfyUI 是软件/前端，不是模型；Wan、H3、LTX 是模型/权重；工作流是节点连接和参数。剪映是剪辑软件，不是生成模型；Seedance/Kling 是云服务，背后是模型。

买错通常不是买错模型，是买错层级：以为装了 ComfyUI 就能生成，结果还要下权重；以为买了模型就能剪，结果还要剪映。

| 层级 | 例子 | 作用 | 不负责 |
| --- | --- | --- | --- |
| 软件/前端 | ComfyUI、剪映、DaVinci | 操作界面/剪辑 | 不提供模型权重 |
| 模型/权重 | Wan 2.2、H3、LTX-2.5、SDXL | 生成画面 | 不负责剪辑/字幕 |
| 云服务 | 即梦、可灵、海螺、Runway | 模型+队列+计费 | 不保证永久可用 |
| 工作流 | 节点连接、参数、批量 | 可复现 | 不替代创作 |

## 按任务选工具

| 任务 | 主工具 | 替代 | 不要 |
| --- | --- | --- | --- |
| 90 秒短剧 | 小云雀 + Seedance/Kling/H3 + 剪映 | Wan 本地 + DaVinci | 一个模型硬扛 16 镜头 |
| 15 秒 | 即梦 + 剪映 | 可灵/Wan 5B | 先装 ComfyUI |
| 产品 | H3/Seedance + 剪映 | Kling + FLUX 关键帧 | Runway（无音频/短） |
| 口播 | 可灵/HeyGen/Hedra + 剪映 | LatentSync 本地 | 先做脸后写稿 |
| 本地/私密 | ComfyUI + Wan/Hunyuan/LTX | 云补 2K | 8GB 硬跑 14B |
| 自动粗剪 | 剪映/小云雀/AIMIX | Descript/Opus | 指望一键成片 |

## 官方公开页截图：先看限制

![ComfyUI 官方文档系统要求页截图](../../assets/evidence/comfyui.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**ComfyUI 系统要求**

看支持的 NVIDIA / AMD / Intel / Apple 后端、Python 3.13 与浏览器要求；先确认你的显卡在不在列表里。这是安装门槛，不是生成质量。

[打开官方页 ↗](https://docs.comfy.org/zh/installation/system_requirements)

![MiniMax H3 开源公告页截图，显示 2K 与 15 秒规格](../../assets/evidence/minimax-h3.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**MiniMax H3 开源说明**

看 System Overview 里的 2K、15 秒与原生立体声；这是模型能力上限，不是你的成片质量。页脚日期为 2026-08-03。

[打开官方页 ↗](https://www.minimax.io/news/minimax-h3-open-source)

![Kling 4.0 官方用户指南页截图](../../assets/evidence/kling-40.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**Kling 4.0 用户指南**

看 4.0 对复杂动作、跨参考一致性与可控性的表述；页内标注 2026-11-04 更新。指南是官方说明，不等于你的实拍结果。

[打开官方页 ↗](https://kling.ai/quickstart/kling-4-model-user-guide)

![Seedance 2.5 官方产品页截图，显示 30 秒与参考素材规格](../../assets/evidence/seedance-25.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**Seedance 2.5 产品页**

看单次 30 秒、最多 50 个参考素材（30 图 / 10 视频 / 10 音频）和积分计费提示；30 秒是上限，不是每段都稳定。

[打开官方页 ↗](https://www.seedance.tv/zh/seedance-2-5)

![HeyGen 官方价格页截图，显示 Free、Creator、Pro 月价](../../assets/evidence/heygen.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**HeyGen 价格页**

看 Free / Creator $29 / Pro $49 的月价与 credits；Pro 卡提到 Seedance 2.5 接入。价格会变，购买前按当天页面复核。

[打开官方页 ↗](https://docs.heygen.com/pricing)

![Runway 官方价格页截图，显示四档套餐与 credits](../../assets/evidence/runway.png)

— 官方公开页 · 原始截图 · 读取 2026-11-25

**Runway 价格页**

看 Free 125 credits、Standard $12/625、Pro $28/2250、Max $76/9500（年付口径）以及 4K / 无水印限制；credits 不等于成片秒数。

[打开官方页 ↗](https://runway.com/pricing)

## 免费商用实拍样片：不是 AI 生成，用来做对照

![示例视频封面](../../assets/samples/pexels-rain-window-13619802.jpg)

[▶ 示例视频（MP4）](../../assets/samples/pexels-rain-window-13619802.mp4)

— 免费商用实拍素材 · 非 AI 生成 · 960×540 · 10s

**雨滴滑过玻璃窗**

10 秒裁切，960×540，30fps，无音轨。适合对照纹理、运动连续性、压缩和雨声拟音；不是模型生成。

Joey D. / Pexels [许可 ↗](https://www.pexels.com/license/) [Pexels ↗](https://www.pexels.com/video/raindrops-on-a-window-glass-13619802/) [下载 MP4 ↓](../../assets/samples/pexels-rain-window-13619802.mp4)

![示例视频封面](../../assets/samples/pexels-coffee-pour-6950167.jpg)

[▶ 示例视频（MP4）](../../assets/samples/pexels-coffee-pour-6950167.mp4)

— 免费商用实拍素材 · 非 AI 生成 · 960×540 · 10s

**慢动作咖啡倒入杯中**

10 秒裁切，960×540，25fps，无音轨。适合对照手部、液体、高光和企业产品片的质感；不是模型生成。

Sascha Weber / Pexels [许可 ↗](https://www.pexels.com/license/) [Pexels ↗](https://www.pexels.com/video/close-up-of-coffee-being-poured-into-cup-6950167/) [下载 MP4 ↓](../../assets/samples/pexels-coffee-pour-6950167.mp4)

## 三套工具链，不要混着买

| 条件 | 工具链 | 月成本 |
| --- | --- | --- |
| 零显卡 | 即梦/可灵 + 剪映 + 免费网盘 | ¥0–100 |
| 16GB | ComfyUI + Wan 2.2 5B + 剪映 + H3 云补 | ¥0–200 + 电费 |
| 24GB+ | ComfyUI + Wan 14B/Hunyuan/LTX + DaVinci + H3 云 | ¥100–500 + 电费 |

## 常见误买

- 先买年度订阅，再发现自己一周只做一条。
- 同时开即梦/可灵/海螺/Runway 四家会员，实际只用一家。
- 买 8GB 显卡想跑 14B；显存不够，量化也慢。
- 把 Topaz 当生成模型；它只做放大/修复。
- 把"免费开源"当"免费商用"；许可证要读。

## 先决条件

- 你上一页的路线卡和预算。
- 一个当前任务：短剧/15 秒/产品/口播/品牌/教程/旅拍。
- 知道自己有没有 16GB 显卡。

## 21 张工具卡

- **ComfyUI**（本地） — 本地图像/视频工作流、批量、私密 价格: 免费开源；限制: 要显卡/模型/节点；新手第一周痛苦 [工具卡](index.md#tool-tool.comfyui) used\_in P03, P21, P24
- **ComfyUI Manager**（本地） — 装节点、查缺失、更新 价格: 免费；限制: 装错版本会崩 [工具卡](index.md#tool-tool.comfyui-manager) used\_in P21, P24
- **即梦 AI**（云） — Seedance 视频、图片、分镜、角色库 价格: 积分/会员；限制: 积分；高分辨率贵；功能随版本变 [工具卡](index.md#tool-tool.jimeng) used\_in P12, P13, P07, P23
- **可灵 AI**（云） — Kling 视频、动作、对口型、续拍 价格: 积分/会员；限制: 积分贵；地区限制；4K分版本 [工具卡](index.md#tool-tool.kling) used\_in P08, P09, P23
- **海螺 AI / MiniMax**（云） — H3 文生/图生/参考生、原生音频 价格: 按量/会员；限制: 15秒；2K托管；本地768p [工具卡](index.md#tool-tool.hailuo) used\_in P08, P22
- **Runway**（云） — Gen-4.5 电影感、Aleph 编辑、B-roll 价格: $0.12/秒起；限制: 2-10秒、720p、无原生音频 [工具卡](index.md#tool-tool.runway) used\_in P15, P16
- **Google Veo / Gemini**（云） — Veo 3.1 电影感、4K、原生音频 价格: $0.15-0.40/秒；限制: 4/6/8秒；贵；渠道退役快 [工具卡](index.md#tool-tool.veo) used\_in P15, P18
- **小云雀**（云） — 短剧Agent：剧本→角色→故事板→预演→生成→配音→返工 价格: 按平台；限制: 新平台；复杂镜头仍要人 [工具卡](index.md#tool-tool.xiaoyunque) used\_in P04, P05, P06, P25
- **剪映专业版**（桌面） — 剪辑、字幕、音频、AI文字成片、智能粗剪、长改短 价格: 免费+会员；限制: 高级AI/素材会员；复杂调色弱 [工具卡](index.md#tool-tool.jianying) used\_in P10, P12, P13, P25, P27
- **CapCut**（桌面/移动） — AutoCut、自动字幕、长视频拆条 价格: 免费+订阅；限制: 地区/网络；高级订阅 [工具卡](index.md#tool-tool.capcut) used\_in P25, P27
- **DaVinci Resolve**（桌面） — 专业剪辑、调色、Fairlight音频 价格: 免费版+Studio；限制: 学习曲线；吃硬件 [工具卡](index.md#tool-tool.davinci) used\_in P10, P27
- **Premiere Pro**（桌面） — 行业剪辑、团队交接 价格: 订阅；限制: 订阅；AI另计；稳定性看机器 [工具卡](index.md#tool-tool.premiere) used\_in P27
- **AIMIX 智剪**（桌面） — 对话式剪辑、按文稿剪、30条短片、FCP XML/SRT 价格: 点数/订阅；限制: 点数；复杂创作仍要人 [工具卡](index.md#tool-tool.aimix) used\_in P25
- **Descript**（桌面/云） — 按文本剪、删口癖、自动转录 价格: 订阅；限制: 英文强，中文一般 [工具卡](index.md#tool-tool.descript) used\_in P17, P25
- **Opus Clip**（云） — 长视频自动切短视频、评分选段 价格: 订阅；限制: 评分不等于叙事；需人工 [工具卡](index.md#tool-tool.opus) used\_in P25
- **ElevenLabs**（云） — 配音、克隆、多语言 价格: 字符/订阅；限制: 克隆授权；情绪有限；按字符 [工具卡](index.md#tool-tool.elevenlabs) used\_in P09, P14
- **豆包语音/讯飞**（云） — 中文TTS、配音 价格: 字符/订阅；限制: 音色/情绪按产品；商用条款 [工具卡](index.md#tool-tool.doubao-tts) used\_in P09, P14
- **HeyGen**（云） — 数字人、口型同步 价格: 订阅；限制: 长台词崩；侧脸/遮挡难；授权标注 [工具卡](index.md#tool-tool.heygen) used\_in P14
- **Hedra**（云） — 数字人、口型同步 价格: 订阅；限制: 长台词崩；授权标注 [工具卡](index.md#tool-tool.hedra) used\_in P14
- **LatentSync / Wav2Lip**（本地） — 本地补口型、隐私/批量 价格: 免费；限制: 质量看素材；嘴型可能僵 [工具卡](index.md#tool-tool.latentsync) used\_in P09, P14
- **Topaz Video AI**（桌面） — 放大、降噪、补帧 价格: 买断/订阅；限制: 贵；过度放大塑料感 [工具卡](index.md#tool-tool.topaz) used\_in P26, P27

## 操作步骤

1. 写当前任务和交付规格。
2. 按"按任务选工具"表选主工具 + 替代。
3. 只装一个前端/一个剪辑；不要三套。
4. 先用免费额度/最低档跑通一条。
5. 记录实际用时/花费，再决定订阅。
6. 把工具写进路线卡，不写"以后可能用"。

## 验收清单

- 能说出软件/模型/工作流的区别。
- 当前任务只有 2–4 个工具，不是 10 个。
- 没有同时开四家会员。
- 本地配置与显存匹配。
- 知道每个工具的替代品。
- 知道"开源≠免费商用"。

## 卡住了怎么查

| 症状 | 原因 | 先改 | 再改 |
| --- | --- | --- | --- |
| 工具装太多 | 怕不够用 | 只留主+替代 | 30 天不用就卸 |
| 模型不显示 | 目录放错/缺节点 | 看 ComfyUI 报错 | 装 Manager 查缺失 |
| 订阅浪费 | 冲动年付 | 先月付 | 用满 3 个月再年付 |
| 云排队 | 免费额度/高峰 | 换时段/平台 | 草稿本地 |

## 时间与成本

| 项目 | 口径 | 说明 |
| --- | --- | --- |
| 零基础 | ¥0–100/月 | 一个云账号+剪映 |
| 16GB | ¥0–200/月 + 电费 | 本地为主 |
| 24GB+ | ¥100–500/月 + 电费 | 云补终版 |

## 本页口径

- 版本与日期：工具/模型参数按  2026-12-18 复核 官方公开页与页面卡片核对；价格、额度、排队与地区可用性会变，执行前再看官方页。 下次价格与版本复核：2027-01-01。
- 许可：工具/模型的许可与商用条款以官方页为准；页面里的“免费/开源/按官方”只是检索标签，不是授权结论。
- 复现口径：步骤、提示词、参数与验收清单可复现；平台队列、模型版本与账号额度不可复现，结果按失败表复测。
- 素材标识：实拍样片标注“非 AI 生成”；官方截图标注“官方公开页”；没有标注的图片是示意，不是本页实测输出。

## 本页下载物

- [路线卡模板.md](../../assets/templates/route-card.md) 把工具链写进路线卡

## 下一步

选完工具去 [/models/](../../models/zh/index.md) 选模型；不要先下载权重。

**相关阅读**

- [AI 实验室 →](../../lab/zh/index.md)
- [模型矩阵 →](../../models/zh/index.md)
- [ComfyUI →](comfyui.md)
- [自动剪辑 →](auto-edit.md)
- [预算 →](../../start/zh/budget.md)

## 常见失败与误读

常见失败是显存爆掉、节点版本冲突和模型文件放错目录；误读是看到别人截图能跑就认为自己的配置也能跑。先记录 1 次最小复现，不要一上来装几十个插件。

## 具体算例

例如按“写—拍—生成—剪—交”5 步配工具：脚本用文档协作，素材用图库台账，生成先用云端试 3 条，剪辑保留 1 套字幕与导出模板；每一步只留 1 个主工具和 1 个备用，别一次装 21 个。

**参考来源**（参考来源，价格与可用性以官方页为准。）

- [ComfyUI 文档](https://docs.comfy.org/)
- [AIMIX](https://www.aimix.pro/aimix-v1-4-9-ai-editing-update.html)

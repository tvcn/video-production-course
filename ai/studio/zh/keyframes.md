---
title: "工位 04 定妆与关键帧：先锁老周、阿海和渡口，再出 10 张首帧"
summary: "实战片场第 4 站：用 ComfyUI + Qwen-Image 2512（Apache-2.0）先出 5 张角色/场景板——老周三视图两版、阿海三视图、黄昏渡口、暴雨渡口——再逐镜生成 10 张 1280×720 首帧，身份或构图不稳的 S03/S04/S05/S10 二选一重出。含提示词、负面词、锚点一致性核对、19 个任务参考机实测与验收清单。"
lang: zh
slug: studio-keyframes
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "工位 04 · 定妆与关键帧"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 4
studio_phase: station
studio_outputs: ["04_keyframes/boards/", "04_keyframes/final/shot_s01_final.png … shot_s10_final.png", "10_logs/keyframes.csv", "10_logs/keyframes-log.jsonl"]
local_stack: "ComfyUI + Qwen-Image 2512（Apache-2.0，1280×720 横屏）"
hardware_tier: "A 档 24GB 可跑 Qwen-Image 2512（峰值 23.7GB）；B/C 档可降到 960×540 或云端补位"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"5 张角色/场景参考板、10 张 1280×720 首帧、关键帧选片表与日志","时间":"40 分钟","花费":"0 元","难度":"中级：要会换提示词、看种子、挑图","不适合":"不做定妆照就直接批量抽卡的人"}
related: [ai.studio-storyboard, ai.studio-video, ai.studio-stack-models, ai.studio-stack-licenses]
---

## 先看结论：定妆照是“同一张脸”的唯一凭据

图生视频不会记住上一镜长什么样，它只认你喂给它的那一张首帧。所以 04 工位只干两件事：**先锁角色与场景的视觉锚点，再逐镜出首帧**。

- 模型只选**完全免费商用、许可宽松**的本地模型：《渡口的灯》关键帧全部用 **Qwen-Image 2512（Apache-2.0）**；FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1 等非商用/研究许可模型不进管线。
- 老周与阿海各写死一段外貌锚点（年龄、发型、服装、无眼镜/无胡须），每张提示词原文复制，不靠 LoRA、不靠“参考上一张”。
- 横屏 1280×720 直接出首帧；LTX-2.5 用 1280×704 做 i2v，**不在关键帧阶段放大**，减少一次失真。
- 不该出现人的镜头（S03 木桩马灯特写）在首帧与负向词里都写明“无人物”。

**不适合谁**：想跳过定妆照、用纯文生视频直接出 10 镜的人；以及把非商用模型混进主线的人。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| `03_storyboard/shotlist.csv` | 工位 03 | 不知道 10 镜各要什么首帧 |
| 角色与场景设定 | `01_story/story-beats.md` | 老周、阿海每镜一个样 |
| ComfyUI 与横屏工作流 | `workflows/qwen-image-2512-t2i-1280x720.json` | 出了 720×1280 竖图，LTX 横屏吃不下 |
| 输出目录 | `04_keyframes/boards/`、`04_keyframes/final/`、`out/keyframes/` | 草稿与终稿混在一起，选片无法追溯 |

## 本地路线（主栏）

1. **先出 5 张板**：老周三视图两版（`K1_laozhou_t1` / `t2`，seed 20261231 / 20261232）、阿海三视图（`K2_ahai`）、黄昏渡口场景板（`K3_dock_dusk`）、暴雨渡口场景板（`K4_dock_storm`）。
2. **目视选板**：老周选 `t2`（正面灰白发与深藏青外套清楚、背面站姿自然）；其余 4 张直接用。
3. **逐镜出 10 张首帧**（q1）：用同一段角色锚点 + 该镜关键画面 + 负面词；输出 1280×720 PNG。
4. **逐张核对三件事**：人物年龄/服装/有无眼镜胡须是否一致；灯是否在预定位置；画面里有没有可读文字或多余人物。
5. **不稳的镜二选一重出（q2）**：S03 改为只拍木桩马灯、明确“不出现任何人物”；S04/S05/S10 各重出一版，共 4 张 q2。
6. **锁定终稿**：把 10 张定稿复制为 `04_keyframes/final/shot_s01_final.png … shot_s10_final.png`，选片理由与 seed 写入 `10_logs/keyframe-selection.json`。

**直接跑：3 条命令（先确保 ComfyUI 已启动）**

```powershell
# 在 assets/studio 目录下
# 1) 角色板：老周三视图（第二版）
node scripts/run-comfy-workflow.mjs workflows/qwen-image-2512-t2i-1280x720.json `
  --prompt "角色设定三视图：老周，约60岁中国男性，清瘦，黝黑风吹日晒的脸，短灰白发，法令纹深，不戴眼镜不蓄胡须，深藏青色粗布对襟外套，袖口卷起，脖子搭一条褪色灰白毛巾；正面、侧面、背面全身三视图并排，素色浅灰背景，柔和棚拍光，写实电影质感，16:9 横构图，画面无文字无水印。" `
  --seed 20261232 --prefix studio/v2_k1_laozhou_t2 --out out/keyframes

# 2) 单镜首帧：S03 无人物木桩马灯特写（q2 重出版）
node scripts/run-comfy-workflow.mjs workflows/qwen-image-2512-t2i-1280x720.json `
  --prompt "特写镜头：一盏点亮的黄铜煤油马灯挂在江边木桩的铁钩上，占据画面左侧；火苗被江风吹得斜向一侧，雨点打在玻璃罩上，背景是暗下来的蓝灰色风暴天空和虚化江面；画面中不出现任何人物、不要手、不要脸；16:9 横屏电影感，冷蓝灰风暴色调，灯焰暖黄，高细节。" `
  --seed 20262248 --prefix studio/v2_kf_s03_q2 --out out/keyframes

# 3) 图生视频入口（工位 06 用）：拿终稿首帧喂 LTX-2.5
# node scripts/run-comfy-workflow.mjs workflows/ltx25-i2v-1280x704-5s.json --image <首帧> --prompt "<镜头提示词>" --seed <seed> --out out/takes
```

## 可复制提示词 / 模板

```text
[K2 · 阿海三视图] 角色设定三视图：阿海，约22岁中国年轻男性，短黑发，肤色偏深，深橄榄绿色旧雨披（帽兜放下），里面深灰粗布衣，裤脚湿透；正面、侧面、背面全身三视图并排，站姿自然，素色浅灰背景，柔和棚拍光，写实电影质感，16:9 横构图，画面无文字无水印。
负面：可读文字，汉字，英文字母，招牌，字幕，水印，Logo，现代高楼，汽车，电线杆，塑料雨衣，多余人物，畸形手指，五官崩坏，卡通，插画，过曝，低清晰度，画面脏。
```

```text
[K3 · 黄昏渡口场景板] 1990年代中国南方乡村渡口黄昏全景：木板码头伸入薄雾河面，码头尽头一根旧木桩上挂着一盏点亮的黄铜煤油防风灯，左侧泊着一条旧木渡船，远处层叠青山与薄雾，冷蓝灰暮色与暖黄灯光对比，湿润木板反光，无人物，写实电影质感，35mm胶片感，16:9 横构图，画面无文字无招牌无水印。
负面：可读文字，人物，招牌，汽车，现代高楼，卡通，过曝，低清晰度。
```

```text
[K4 · 暴雨渡口场景板] 1990年代中国南方乡村渡口暴雨夜全景：木板码头、旧木桩、翻滚的黑河与白浪、密集雨丝、冷蓝黑雨夜，无人物，无文字无招牌，写实电影质感，35mm胶片感，16:9 横构图。
负面：可读文字，人物，招牌，多余灯，卡通，过曝。
```

**S03 专项负向词（防止凭空生成陌生人）**：

```text
人物，人影，人脸，老人，男人，头巾，披肩，手，手指，眼镜，胡须，多余灯，可读文字，字幕，水印，Logo，卡通，过曝，画面闪烁，镜头抖动。
```

<figure class="studio-figure" data-studio-figure="station-keyframes">
  <img src="/assets/studio/diagrams/station-keyframes.svg" alt="定妆与关键帧流程：先出 5 张设定板，再出 10 张 1280×720 首帧，S03/S04/S05/S10 各补一张 q2 重跑，共 19 个任务；终选 10 张首帧交给 LTX-2.5" width="960" height="440" loading="lazy" decoding="async">
  <figcaption>图 1 · 5 张设定板 + 10 张首帧 + 4 张 q2 重跑 = 19 个 Qwen-Image 2512 任务 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/04-boards.jpg" alt="5 张角色与场景参考板联系表：老周两版、阿海、黄昏渡口、暴雨渡口" width="1560" height="590" loading="lazy" decoding="async"><figcaption>04 工位产物：Qwen-Image 2512 生成的角色与场景参考板（1280×720）。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 完整代入例：《渡口的灯》

| 项目 | 实测 / 记录 |
|---|---|
| 模型与工作流 | Qwen-Image 2512（Apache-2.0）· `qwen-image-2512-t2i-1280x720.json` · 1280×720 PNG |
| 任务构成 | 5 张板（老周 t1/t2、阿海、K3 黄昏、K4 暴雨）+ 10 张逐镜 q1 + 4 张 q2 重出（S03/S04/S05/S10）= **19 个任务** |
| 成功率与耗时 | 19/19 成功；单任务执行 6–20.2 秒，合计 157.8 秒；排队 21,993.8 秒（共享队列） |
| 显存峰值 | 23,678 MiB（nvidia-smi 整卡采样） |
| 终选板 | K1_laozhou_t2、K2_ahai、K3_dock_dusk、K4_dock_storm |
| 终选首帧 | S01 q1 · S02 q1 · S03 q2 · S04 q2 · S05 q2 · S06 q1 · S07 q1 · S08 q1 · S09 q1 · S10 q2 |
| 重出原因 | S03 首轮背景凭空出现陌生人，改无人物 q2；S04/S05/S10 优化背影/不露脸/晨雾桥构图 |
| 产物 | 10 张首帧 + 5 张参考板；无文字招牌；`10_logs/keyframes.csv`、`keyframes-log.jsonl` |

**踩坑与修复（如实记录）**

1. 横屏工作流不是把竖屏 JSON 改个尺寸：latent 与 LTX 节点宽高必须成对改，`run-comfy-workflow.mjs` 的 KNOWN 映射也要补新文件名。
2. S03 的 `content.mjs` 提示词一度还是旧版“背景老周抬头看天”，而同镜首帧终稿是 q2 无人物版，结果 06 工位生成出戴头巾的陌生老人。修复是先把 04/06 的内容源同步成同一句“仅木桩马灯、无人物”，再加专项负向词重跑。
3. 提示词里继续避开可读文字（渡口木牌不写汉字），防止招牌乱码；人物一致性靠同一段外貌锚点重复写。

<figure class="studio-figure"><img src="/assets/studio/sample/evidence/04-keyframes.jpg" alt="《渡口的灯》10 镜终稿关键帧 5×2 联系表" width="1936" height="444" loading="lazy" decoding="async"><figcaption>10 张逐镜首帧（按 S01–S10 从左到右、从上到下排列），供 LTX-2.5 做 5 秒图生视频。 <span class="media-credit">AI 生成 · 参考机实跑主样片</span></figcaption></figure>

## 验收清单

- [ ] 5 张参考板齐全：老周两版、阿海、黄昏渡口、暴雨渡口，且角色板与首帧同源
- [ ] 10 张首帧齐全、1280×720，命名 `shot_s01_final.png … shot_s10_final.png`
- [ ] 老周/阿海每镜的年龄、发型、服装、无眼镜/无胡须与定妆照一致
- [ ] 煤油灯在画面中的位置符合分镜；S03 画面里没有人物、没有手、没有脸
- [ ] 所有首帧无可读文字、乱码招牌、水印、Logo
- [ ] 选片理由、seed 与重出原因写入 `keyframe-selection.json` 与 `keyframes.csv`
- [ ] 只用 Apache-2.0 / MIT 等宽松许可模型，非商用模型未进管线
- [ ] 草稿与终稿分开存放，失败版本保留在 raw 目录可追溯

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 10 张首帧里老周像两个人 | 每镜只写“老爷爷”没复制外貌锚点 | 固定锚点词（灰白发、深藏青外套、灰白毛巾、无眼镜无胡须）与 seed | 把角色三视图作为参考图工作流再跑，或换更稳构图（背影/特写） |
| 不该有人的镜头凭空长出一位老人 | 提示词与负向词只说“特写”没说“无人物” | 首帧写明“画面中不出现任何人物、不要手、不要脸” | 06 工位给该镜单独加人物负向词并重跑 |
| 首帧是 720×1280 竖图 | 用错旧竖屏工作流或节点宽高没成对改 | 换成 `qwen-image-2512-t2i-1280x720.json` | 检查 latent 与解码节点宽高、runner 的 KNOWN 映射 |
| 灯的位置每镜乱跳 | 关键画面没写“灯在画面左/右” | 在提示词里写死灯的位置与朝向 | 重新出问题镜头的 q2，不改其他镜 |
| 想用 FLUX dev / Qwen-Image 2.1 提质量 | 没先看许可 | 回模型门槛：非商用/研究许可直接禁用 | 在 Apache-2.0 / MIT 模型里换质量更高的版本 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 参考机 19 个任务纯执行 | 157.8 秒（6–20.2 秒/任务） |
| 共享队列等待 | 21,993.8 秒（不混入执行耗时） |
| 显存峰值 | 23,678 MiB |
| 选片与重出 | 人工抽看约 20–30 分钟（未单独计时） |

## 参考来源与下一步

- ComfyUI 官方文档：https://docs.comfy.org/
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image
- Qwen-Image 2512 模型卡：https://huggingface.co/Qwen/Qwen-Image

下一步：[工位 05 声音](/studio/voice/)，先把 5 句旁白、配乐、环境声与 10 个动作音效做出来，再进 06 生成镜头——先有声音，剪辑时更容易卡时长。
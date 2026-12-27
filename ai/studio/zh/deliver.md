---
title: "工位 09 交付与归档：6 件交付物、SHA-256 清单与许可台账"
summary: "实战片场第 9 站：把《渡口的灯》装进可验收、可复现、可商用的交付包。目录按 00–09 十层归档：剧本/分镜/关键帧/声音/25 条 raw take 与 10 条 good/粗剪与成片/日志/交付；核心 6 件交付物是 final.mp4、final.srt、cover.png、poster、timeline.json、qc 报告；每个文件写字节数与 SHA-256，许可台账逐项登记模型、字体、音乐、音效。附实测压缩包清单与验收清单。"
lang: zh
slug: studio-deliver
section: studio
type: studio
level: beginner
deep_minutes: 10
hero_eyebrow: "工位 09 · 交付"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 9
studio_phase: station
studio_outputs: ["09_delivery/ferry-lamp-delivery-20261227.zip", "09_delivery/README.md", "09_delivery/manifest.json", "09_delivery/SHA256SUMS.txt", "09_delivery/license-ledger.csv"]
local_stack: "PowerShell Compress-Archive / tar + Get-FileHash / sha256sum（打包与校验）；无需额外软件"
hardware_tier: "A/B/C 通用（纯文件操作）"
license_risk: "check"
benchmark_ref: ""
task: {"产出":"交付 zip、README、manifest.json、SHA256SUMS.txt、license-ledger.csv、evidence 6 图","时间":"约 20 分钟","花费":"0 元","难度":"入门：会复制命令、会对清单","不适合":"交一堆散文件、没有校验和或许可台账的人"}
related: [ai.studio-finish, ai.studio-downloads, ai.studio-stack-licenses, ai.studio-stack-models]
---

## 先看结论：交付不是“发个视频”，是让别人能验收、能复现、能商用

交付包要同时回答三个问题：**成片是什么（规格 + 校验和）？怎么再做一遍（脚本 + 日志 + 时间线）？能不能商用（许可台账）？**

- **核心 6 件交付物**：`08_finish/final.mp4`、`08_finish/final.srt`、`08_finish/cover.png`、海报帧（`final-poster.jpg` / `final-poster-web.jpg`）、`timeline.json`、`08_finish/qc.md` + `qc.json`。
- **两层包别混**：交付 zip 是给甲方/合作者的完整包（约 71.65 MiB）；站点样板包 `ferry-lamp-sample-kit.zip` 是去掉大体积中间文件的轻量包（77 文件 / 30.16 MiB），用于跟着教材复现。
- **校验和与台账必带**：每个文件登记字节数 + SHA-256，写在 `manifest.json` 与 `SHA256SUMS.txt`；模型、字体、音乐、音效、素材逐条进 `license-ledger.csv`，自制写“自制”，限额许可写明条款。

**不适合谁**：只交一个 `final.mp4`、不给时间线、日志或许可说明的人。

## 输入与前置检查

| 输入 | 从哪里来 | 没有会怎样 |
|---|---|---|
| `08_finish/` 成片、字幕、海报、封面、QC | 工位 08 | 没有可交付的核心成品 |
| 工程目录 `00_plan … 10_logs` | 全流程 | 别人无法复现，返工找不到源头 |
| `timeline.json` | 工程根 | 时间线、旁白、音效位置没有单一真源 |
| `license-ledger.csv` | 各工位随手登记 | 交付时补不齐许可，不能声明可商用 |
| 打包命令 | PowerShell `Compress-Archive` 或 `tar` | 散文件传丢，校验和与包内文件对不上 |

## 本地路线（主栏）

1. **冻结版本**：确认 `qc.md` 7/7 通过、成片 SHA-256 已记录；冻结后不再改 `final.mp4`，任何重出都换新日期版本号并重写清单。
2. **写 `README.md`**：一句话说明、成片规格、10 镜清单、选片表、许可要点、参考机实测（耗时/显存/响度）、如何复现 6 条命令、已知瑕疵（如 S10 远景隐约镜框为保留小瑕疵）。
3. **写 `manifest.json`**：顶层含 `project`、`version`、`generated_at`、`files`（路径 / 字节数 / SHA-256）、`deliverables` 6 件索引、`license_summary`；同时输出 `SHA256SUMS.txt`（标准 `sha256  path` 两列）。
4. **归档目录核对**：`00_plan / 01_story / 02_script / 03_storyboard / 04_keyframes / 05_audio / 06_takes（raw + good）/ 07_edit / 08_finish / 09_delivery / 10_logs` 齐全；`required-files.txt` 列出必备文件。
5. **打 zip 并复算哈希**：把工程目录打成 `09_delivery/ferry-lamp-delivery-20261227.zip`，立刻用 `Get-FileHash` / `sha256sum` 复算 zip 并记录到交付说明。
6. **另出轻量样板包**：`ferry-lamp-sample-kit.zip`（不含 raw take、模型权重、ComfyUI 本体），随包带 `.sha256` 与 `.manifest.json`，用于站点下载与复现。

**直接跑**

```powershell
# 在工程根目录（ferry-lamp-film）下
# 1) 给关键交付物写 SHA-256 清单
Get-ChildItem 08_finish\final.mp4, 08_finish\final.srt, 08_finish\cover.png, timeline.json -File |
  ForEach-Object { "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash.ToLower(), $_.Name } |
  Tee-Object 09_delivery\SHA256SUMS.txt

# 2) 打完整交付包（含 00–10 工程目录，约 72 MiB）
Compress-Archive -Path 00_plan,01_story,02_script,03_storyboard,04_keyframes,05_audio,06_takes,07_edit,08_finish,09_delivery,10_logs,timeline.json,README.md `
  -DestinationPath 09_delivery\ferry-lamp-delivery-20261227.zip -CompressionLevel Optimal

# 3) 复算压缩包哈希
(Get-FileHash 09_delivery\ferry-lamp-delivery-20261227.zip -Algorithm SHA256).Hash.ToLower()
```

## 可复制提示词 / 模板

```text
[manifest.json 结构模板]
{
  "project": "ferry-lamp-film",
  "title": "渡口的灯 The Ferry Lamp",
  "version": "2026-12-27",
  "spec": { "duration_s": 50.0, "width": 1920, "height": 1080, "fps": 24, "loudness_lufs": -14.23, "true_peak_dbtp": -1.29 },
  "deliverables": ["08_finish/final.mp4", "08_finish/final.srt", "08_finish/cover.png", "08_finish/final-poster.jpg", "timeline.json", "08_finish/qc.md"],
  "files": [
    { "path": "08_finish/final.mp4", "bytes": 72282965, "sha256": "02a944b9ce5acd397324a5ca24cc33295edb92850df6a016e52f8d3c48f34c03" }
  ],
  "license_summary": "见 license-ledger.csv；LTX-2.5 限额免费商用，其余 Apache-2.0 / MIT / OFL 1.1 / 自制"
}
```

<figure class="studio-figure" data-studio-figure="station-deliver">
  <img src="/assets/studio/diagrams/station-deliver.svg" alt="工位 09 交付结构：00 到 09 十个归档层与交付压缩包，核心六件交付物 final.mp4、final.srt、cover.png、海报、timeline.json、qc 报告，附 SHA-256 清单与许可台账" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>图 1 · 交付不止成片：目录结构、六件交付物、校验和与许可台账 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 完整代入例：《渡口的灯》

**核心六件交付物（实测）**

| 交付物 | 文件 | 规格 / 字节数 | SHA-256（前 16 位） |
|---|---|---|---|
| 成片 | `08_finish/final.mp4` | 50.000s · 1920×1080 · 24fps · 72,282,965 B | `02a944b9ce5acd39…` |
| 字幕 | `08_finish/final.srt` | 5 条 · 394 B | `f3851bbbee29b718…` |
| 封面图 | `08_finish/cover.png` | 1920×1080 · 1,516,302 B | `a3a40497d6f4a323…` |
| 海报帧 | `final-poster.jpg` / `final-poster-web.jpg` | 193,659 B / 1280×720 | 记入 `SHA256SUMS.txt` |
| 单一时间线 | `timeline.json` | 10 镜 / 5 句旁白 / 10 音效 / 5 字幕 | 记入 `SHA256SUMS.txt` |
| QC 报告 | `08_finish/qc.md`、`qc.json` | 7 / 7 通过；−14.23 LUFS / TP −1.29 dBTP | 记入 `SHA256SUMS.txt` |

**打包产物与站点资产（实测）**

| 包 / 资产 | 内容 | 大小 / 文件数 | SHA-256 |
|---|---|---|---|
| `ferry-lamp-delivery-20261227.zip` | 00–10 工程目录 + 时间线 + README + 清单 | 75,133,118 B（71.65 MiB） | `15584dd21a067240eb8a48d5b7956ff2b4496f561fd8a3496625f5c256f6015d` |
| `ferry-lamp-sample-kit.zip` | 轻量样板包（脚本、工作流、模板、日志、终选素材，不含 raw take / 权重 / ComfyUI） | 77 文件 · 31,626,359 B（30.16 MiB） | `220e297fb718ea272873e2ece0306cb54051404ed43acaff101a0e4843f39cbb` |
| 站点样板资产 | `content/.../assets/studio/sample/`（含 .sha256 / .manifest.json） | 70 文件 · 79,783,472 B（76.09 MB） | 见 `sample-kit.zip.sha256` |
| 入门包 | `local-ai-film-pack.zip` v2.2.0（starter pack） | 85 文件 · 168,488 B | `75bbd008e44f60d438885697e510b5baa27f9904df5c55e071f082531f0125db` |

**许可台账（逐项）**

| 资产 | 来源 / 模型 | 许可 | 商用口径 |
|---|---|---|---|
| 10 条镜头视频 | LTX-2.5（本地 i2v） | 限额免费商用（约年营收 < US$10M；不得直接竞争） | 已登记，台账如实注明 |
| 10 张首帧 + 5 张板 | Qwen-Image 2512 | Apache-2.0 | 可商用，无附加限制 |
| 5 句旁白 | Qwen3-TTS 0.6B CustomVoice（Uncle_Fu） | Apache-2.0 | 可商用 |
| 配乐 | ACE-Step 1.5 turbo（2 条选 1） | Apache-2.0 | 可商用 |
| 环境声 + 10 音效 | numpy / scipy 自制 | 自制（项目原创） | 可商用，无第三方采样 |
| ASR 回核 | faster-whisper small | MIT | 仅回听，不入成片 |
| 字幕字体 | LXGW WenKai Medium v1.530 | SIL OFL 1.1 | 可嵌入成片与再分发 |
| 对照模型 | MiniMax H3（仅本地对照） | 未入片、未公开 | 不随包分发、不用于成片 |
| 兜底模型 | Wan 2.2 5B | Apache-2.0 | 本片未启用；零限制新项目首选 |

**证据图 6 张**：`04-boards.jpg`、`04-keyframes.jpg`、`05-audio-waveforms.jpg`、`06-takes-mid.jpg`、`07-edit-timeline.jpg`、`08-final-poster.jpg`，随包放 `09_delivery/evidence/`。

## 验收清单

- [ ] 00–09 与 `10_logs/` 目录齐全，`required-files.txt` 内必备文件全部存在
- [ ] 6 件核心交付物齐全且版本一致（没有“海报是旧版、成片是新版”）
- [ ] `manifest.json` 与 `SHA256SUMS.txt` 覆盖全部交付文件，复算一致
- [ ] zip 包生成后复算 SHA-256 并与交付说明一致
- [ ] `license-ledger.csv` 每个素材都有许可/自制说明与来源
- [ ] LTX-2.5 限额条款已写明；非商用/研究许可模型未进成片；H3 未入片
- [ ] README 写明成片规格、10 镜选片、6 条复现命令、已知瑕疵
- [ ] 证据图 6 张齐全，均为真实产物抽帧/波形，不含伪造数据

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 对方解压后说哈希对不上 | zip 重新压缩过，或 `SHA256SUMS.txt` 是旧版 | 不要改包内文件，按 `SHA256SUMS.txt` 校验包内文件 | 重新生成 `manifest.json` 并复算 zip 哈希写回交付说明 |
| 包体过大发不出去 | 把 raw take、模型权重、ComfyUI 本体都打进去了 | 完整包另出轻量 `sample-kit.zip`（不含 raw / 权重 / ComfyUI） | README 写清两个包的用途与大小 |
| 台账里“音效来源”空着 | 自制音效没登记 | 逐条补“自制（numpy/scipy 合成）”并写脚本路径 | 若用了外部采样，补来源链接与许可 |
| 成片重出后清单没更新 | 改了 `final.mp4` 没重跑哈希 | 重算字节数与 SHA-256 | 重打 zip 并更新 `manifest.json`、`SHA256SUMS.txt`、README |
| `local-ai-film-pack.zip` 版本与 manifest 文件数不一致 | 增删文件后忘了重打 starter pack | 重跑打包脚本 | 同步 manifest 的 `files` 数与版本号并重测 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 写 README / manifest / 台账核对 | 约 15 分钟 |
| 打 zip + 复算哈希 | 约 1–2 分钟（72 MiB 本地） |
| 全套工程 GPU 纯执行合计 | 1,744.2 秒（约 29.1 分钟；关键帧 157.8 + BGM 20.3 + LTX 1,566.1） |
| 全套工程 GPU 峰值显存 | 23,936 MiB（LTX 阶段） |
| 花费 | 0 元 |

## 参考来源与下一步

- GNU coreutils `sha256sum` 手册：https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html
- Microsoft Learn `Get-FileHash`：https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash
- SIL Open Font License 1.1：https://openfontlicense.org/
- Apache License 2.0：https://www.apache.org/licenses/LICENSE-2.0

下一步：[资料包与模板下载](/studio/downloads/)，或回到 [10 个工位总览](/studio/) 用模板开自己的项目。
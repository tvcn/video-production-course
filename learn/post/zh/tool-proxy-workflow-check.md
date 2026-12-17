---
id: post.tool.tool-proxy-workflow-check
site: post
type: tool
lang: zh
route_role: core
translation_key: post.tool.tool-proxy-workflow-check
translation_status: source
title: "代理流程检查工具：5 项确认不掉素材"
summary: "给剪辑前代理流程用的 5 项检查工具：命名、帧率、时码、色彩空间和回链原素材逐项确认。"
slug: tool-proxy-workflow-check
aliases: [tool-proxy-workflow-check]
canonical_site: post
canonical_path: /article/tool-proxy-workflow-check/
status: published
difficulty: beginner
stage: edit
format: checklist
diagram: /images/diagrams/zh/cr-tool-proxy-workflow-check-zh.svg
diagram_alt: "代理流程检查工具：5 项确认不掉素材 四步检查示意图"
diagram_caption: "看代理流程 5 项检查：文件名、帧率、时码、色彩空间、文件夹结构，只降分辨率不换其他变量。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：剪辑前把 4K 素材转成 1080p 代理时，需要按 5 项检查确认文件名、帧率、时码、色彩空间和原素材回链都没有变，避免剪完无法套底。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-proxy-workflow-check-core">
  <img src="/images/diagrams/zh/cr-tool-proxy-workflow-check-zh.svg" width="1280" height="720" alt="代理流程检查工具：5 项确认不掉素材 四步检查示意图">
  <figcaption>看代理流程 5 项检查：文件名、帧率、时码、色彩空间、文件夹结构，只降分辨率不换其他变量。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：代理只降分辨率和码率，文件名、帧率、时码、色彩空间、文件夹结构 5 项保持不变；剪完先做 1 次原素材回链测试，再进入正式剪辑。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 4K 原素材、1080p 代理、单人剪辑 | 5 项检查表 | 需要多机位高帧率现场套底的直播剪辑 |
| 代理码率约原素材 1/4 | 回链测试与目录对照 | 涉及未备份的唯一素材卡 |

## 怎么做
1. 确认原素材已经做 2 份备份后，再生成 1080p 代理，代理码率控制在原素材约 1/4。
2. 检查代理文件名与原素材一致，保留扩展名前的原始字符和卷号。
3. 核对帧率、时码和色彩空间 3 项均与原素材一致，抽 3 个片段对比首尾帧。
4. 在剪辑软件里指向代理开工程，再执行 1 次回链原素材测试，确认 3 个片段都能重新链接。
<a href="../../assets/templates/tool-proxy-workflow-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：4K 原素材 100 GB、代理约 1/4、5 项检查。复算：代理体积约 100 GB ÷ 4 = 25 GB；5 项检查每项 1 次记录；抽查 3 个片段首尾共 6 帧。复测：回链测试 3 个片段 100% 成功且时码一致。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 代理流程检查工具中代理文件名多了后缀 | 转码软件自动改名 | 关掉自动改名并按原名重生成代理 |
| 代理帧率变成 30fps | 按默认设置转码 | 改回原素材 24fps 并重建代理 |
| 回链原素材失败 | 素材移动过文件夹 | 做 1 个目录映射表并重新链接 |
| 色彩空间变灰 | 代理用了 Rec.709 而原素材是 Log | 按原素材色彩空间重新生成代理 |

## 失败与修复
- 症状：代理有卡顿；原因：码率设得太低；修复：把代理码率提高到原素材 1/4 再试。
- 症状：时码从 0 开始；原因：转码时重置时码；修复：选择保留源时码并重生成。
- 症状：代理占用空间超预期；原因：保留了原始尺寸；修复：确认分辨率为 1080p 后再转。

<figure data-media-id="post-tool-proxy-workflow-check-deep-check">
  <img src="/images/diagrams/zh/post-tool-proxy-workflow-check-check-zh.svg" width="1280" height="720" alt="代理流程检查工具：5 项确认不掉素材 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“代理流程检查工具中代理文件名多了后缀”，优先动作是“转码软件自动改名”，验证时看“关掉自动改名并按原名重生成代理”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“原素材已有 2 份备份后才生成代理”作为第一项，配合“确认原素材已经做 2 份备份后，再生成 1080p 代理，代理码率控制在原素材约 1/4。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 原素材已有 2 份备份后才生成代理
- [ ] 代理为 1080p、码率约为原素材 1/4
- [ ] 文件名、帧率、时码 3 项与原素材一致
- [ ] 色彩空间和文件夹结构 2 项与原素材一致
- [ ] 抽 3 个片段对比首尾 6 帧
- [ ] 回链原素材测试 3 个片段全部成功

## 同站延伸
<a href="../article-edit-rhythm-beat/">剪辑节奏：按 3 秒与 6 秒呼吸点排镜头</a> · <a href="../case-doc-roughcut/">案例拆解：90 分钟纪录片素材剪成 5 分钟粗剪的 4 步</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 4K 原素材、1080p 代理、单人剪辑（确认方式：5 项检查表） |
| 设备与环境 | 确认原素材已经做 2 份备份后 |
| 观测结果 | 原素材已有 2 份备份后才生成代理 |
| 失效条件 | 症状：代理有卡顿；原因：码率设得太低；修复：把代理码率提高到原素材 1/4 再试。 |



<figure class="article-photo" data-media-id="photo-post-a-fabulous-birthday-23491654620" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-a-fabulous-birthday-23491654620-400.webp 640w, /assets/media/derived/photo-post-a-fabulous-birthday-23491654620-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-a-fabulous-birthday-23491654620-800.webp" alt="代理流程检查工具：5 项确认不掉素材 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理流程检查工具：5 项确认不掉素材。 <span class="media-credit">摄影：Fabrice Florin from Mill Valley, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->

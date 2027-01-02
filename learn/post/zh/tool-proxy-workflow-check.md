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
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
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
设定：4K 原素材 100 GB、代理约 1/4、5 项检查。复算：代理体积约 100 GB ÷ 4 = 25 GB；5 项检查每项 1 次记录；抽查 3 个片段首尾共 6 帧。复测：回链测试 3 个片段 100% 成功且时码一致。

## 怎么选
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
</figure>

## 验收
- [ ] 原素材已有 2 份备份后才生成代理
- [ ] 代理为 1080p、码率约为原素材 1/4
- [ ] 文件名、帧率、时码 3 项与原素材一致
- [ ] 色彩空间和文件夹结构 2 项与原素材一致
- [ ] 抽 3 个片段对比首尾 6 帧
- [ ] 回链原素材测试 3 个片段全部成功

## 同站延伸
<a href="../article-edit-rhythm-beat/">剪辑节奏：按 3 秒与 6 秒呼吸点排镜头</a> · <a href="../case-doc-roughcut/">案例拆解：90 分钟纪录片素材剪成 5 分钟粗剪的 4 步</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->

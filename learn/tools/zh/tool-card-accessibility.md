---
id: main.tool.tool-card-accessibility
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-accessibility
translation_status: source
title: 无障碍检查
summary: 无障碍检查：字幕、对比度、口述影像、音量、闪烁；交付前逐项过。
slug: tool-card-accessibility
aliases:
- tool-card-accessibility
canonical_site: main
canonical_path: /article/tool-card-accessibility/
status: published
diagram: /images/diagrams/zh/tool-card-accessibility.svg
diagram_alt: '无障碍检查 决策图：从最低档到工作档、保险档，再到同条件验收。'
diagram_caption: '从左侧「最低档」向右看：先把「准确的字幕文件、可读的字幕样式、关键信息的文字补充」当作上线底线，再用「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」补齐工作档，最后用「多语言字幕、音频描述混音、闪屏检测、真实用户测试」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-ai-kit, main.tool.tool-card-audio-kit, context.history.16mm]
source_kind: experience
content_type: practical-guide
formats: ["public-service"]
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>无障碍检查：字幕、对比度、口述影像、音量、闪烁；交付前逐项过。 本页把「最低档」「工作档」「保险档」接成一条交付链：先定最低档，再补工作档，最后按风险决定是否进入保险档。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="tool-card-accessibility-core">
  <img src="/images/diagrams/zh/tool-card-accessibility.svg" width="1280" height="720" alt="无障碍检查 决策图：从最低档到工作档、保险档，再到同条件验收。">
  <figcaption>从左侧「最低档」向右看：先把「准确的字幕文件、可读的字幕样式、关键信息的文字补充」当作上线底线，再用「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」补齐工作档，最后用「多语言字幕、音频描述混音、闪屏检测、真实用户测试」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-accessibility-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-accessibility-check-zh.svg" width="1280" height="720" alt="无障碍检查 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>无障碍检查先让字幕、对比度和闪烁检测三项都过；再按平台要求补音频描述与逐项勾稽；高风险或对外交付才进入真实用户测试，并把失败项写进记录。</strong></p>
<p>用一次 20 分钟检查，把「无障碍检查」从口头建议变成三档可勾选清单，并产出一条保底配置、一条候选配置和一份失败记录。</p>

## 适用范围与边界

本页适合已经有基础设备、需要在交付前做一次结构化自检的创作者。它不替代专业检测，也不把某一套器材当成唯一答案。
<ul><li>别只查字幕；对比度和闪烁不过，画面本身就不能看</li><li>交付清单没有逐项打勾就发布</li><li>交付记录缺少失败项</li></ul>

## 操作步骤

<ol><li>先把「最低档」的「准确的字幕文件、可读的字幕样式、关键信息的文字补充」写成三行条件表：素材、环境、验收判据。</li><li>只按最低档做 20 分钟基线检查，不提前加入「工作档」的项目。</li><li>用「工作档」补做工作档：把「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」逐项打勾，未过项单独记录。</li><li>按风险决定是否进入「保险档」：高风险或对外交付时核对「多语言字幕、音频描述混音、闪屏检测、真实用户测试」。</li><li>每轮只改一个变量，把失败版本和成功版本一起存档。</li><li>让下一个人按清单复做 10 分钟；他能复述顺序与判据才算完成。</li></ol>

## 完整例子

设定：TVCN 编写的复合演练，不是客户案例或实测；单次 20 分钟，基线与候选版本只差一个变量，按三档逐项判定。

| 步骤 | 操作 | 结果与判据 |
|---|---|---|
| 1 | 按「最低档」写下「准确的字幕文件、可读的字幕样式、关键信息的文字补充」并锁定素材 | 三行齐全，下一个人能读出输入 |
| 2 | 做基线 A，只检查最低档 | 最低档全过才继续，否则停在单点 |
| 3 | 做候选 B，加入「工作档」的「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」 | 两版只多一个变量 |
| 4 | 高风险时核对「保险档」的「多语言字幕、音频描述混音、闪屏检测、真实用户测试」 | 能逐项打勾则保留，否则撤销 |

最终决定：保留三档全过的保底配置；候选配置只有在同一条件下仍显示可观察收益时才替换它，否则退回保底并记录失败原因。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 字幕看着没问题，观众说听不到关键音效 | 字幕只写了台词，没有音效说明 | 补上说话人和关键音效的文字 |
| 对比度靠眼睛判断，换屏幕就不达标 | 没有量化工具，也没有记录背景色值 | 用对比度工具量正文与背景并记录数值 |
| 闪烁检测被跳过，成片在平台上被限流 | 交付前五项没有逐项勾完 | 补做闪屏检测并保存检测截图 |
| 保险档条款没写进合同，返工无依据 | 只按经验清单检查，没有对照平台条款 | 把客户或平台条款逐条映射到清单项 |

## 验收清单

- [ ] 字幕有说话人和关键音效，语速合规
- [ ] 文字对比度、口述影像、音量三项都过
- [ ] 闪烁频率合规，交付前五项全部打勾
- [ ] 按「最低档」「工作档」「保险档」三档逐项勾选，并记录未过项。
- [ ] 保底配置与候选配置各有清单，失败原因可追溯。

## 可复用产出

<a href="../../assets/templates/tool-card-accessibility-record.zh.md" download>下载无障碍检查记录模板（Markdown）</a>

模板包含三档条件表、A/B 变量日志、逐项勾选、失败记录和验收栏。每次复制一份，只记录可观察事实。

## 边界

- 适用范围：本页只处理「无障碍检查」。如果问题其实是AI 工作流、录音入门组合、16mm：电影从影院走到教室，请先读对应页面；本页不代替那些页面做判断，也不在这里展开。
- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；结果都是判据，不是测量数据。
- 设备版本、平台规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->

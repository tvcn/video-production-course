---
id: tools.template.tool-ai-voice-license
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-ai-voice-license
translation_status: source
title: "配音与声音授权清单模板：真人、克隆、合成三件事分开写"
summary: "五行授权清单：声音来源、使用范围、期限与地域、AI 标识、署名与买断；每行写清要填什么、没写会怎样，并给一份真人配音加本地 TTS 的填表示例。"
slug: tool-ai-voice-license
aliases: [tool-ai-voice-license]
canonical_site: tools
canonical_path: /article/tool-ai-voice-license/
status: published
diagram: /images/diagrams/zh/tool-ai-voice-license.svg
diagram_alt: 配音与声音授权清单五行对照图：授权项、要写什么、没写会怎样。
diagram_caption: 把五行抄进合同附件，口头同意不算授权。
difficulty: beginner
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [CAC, Studio]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-subtitle-qc, formats.case.case-ai-subtitle-voice-doc]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：给一个项目的声音做授权清单，分清真人口播、声音克隆与 TTS 合成三种情况。读完拿走五行清单、每行的填法与一份完整填表示例。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-ai-voice-license-core">
  <img src="/images/diagrams/zh/tool-ai-voice-license.svg" width="1280" height="720" alt="配音与声音授权清单五行对照：授权项、要写什么、没写会怎样。">
  <figcaption>把五行抄进合同附件，口头同意不算授权。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 声音授权分三件事写清楚：**声音是谁的（来源）、能怎么用（范围与期限）、是不是合成（AI 标识）**。真人配音、声音克隆与 TTS 合成不能混在一句“已获授权”里，必须逐项落到纸面。

| 授权项 | 要写什么 | 没写会怎样 |
| --- | --- | --- |
| 声音来源 | 配音演员姓名、样音来源；TTS 模型名与版本 | 来源不明，被投诉时无法举证 |
| 使用范围 | 哪些项目、哪些平台、是否商用、是否可二次剪辑 | 超范围使用被要求下架或追加费用 |
| 期限与地域 | 授权起止日期、适用地区 | 到期后继续投放形成侵权风险 |
| AI 标识 | 是否合成、标识加在片头、片尾还是简介位置 | 不符合《人工智能生成合成内容标识办法》 |
| 署名与买断 | 是否署名、能否买断、是否允许改声或换声 | 署名争议或改声争议 |

## 完整例子：一张填好的授权表

| 授权项 | 真人配音（旁白） | 本地 TTS（无障碍朗读） |
| --- | --- | --- |
| 声音来源 | 配音员李××，附试音文件 | 本地 TTS 模型 X，版本 1.2，自有授权声明 |
| 使用范围 | 本项目正片与竖版，官网与视频号 | 仅本项目无障碍音轨，不用于广告 |
| 期限与地域 | 2026-12-27 至 2028-12-26，中国大陆 | 随项目永久存档，不上线分发 |
| AI 标识 | 否 | 片尾与简介标注“朗读音轨为合成语音” |
| 署名与买断 | 片尾署名；不买断 | 不适用 |

1. **列声音清单。** 把项目里所有声音列出来：旁白、角色配音、TTS、采样音乐人声。
2. **逐条填五行。** 每条声音一张表；没有的写“无”，不要留空。
3. **附授权文件。** 真人配音附签字同意书或合同，TTS 附模型许可与账号授权截图。
4. **交付前复核。** 对照成片检查：署名是否正确、标识是否在约定位置、是否超出授权平台。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 成片被投诉声音侵权 | 克隆了未授权声音 | 立即下线，补书面同意或换音色重新配音 |
| 平台要求补标识 | TTS 音轨未标识 | 在片头或片尾加显式标识，元数据补隐式标识 |
| 广告投流被拒 | 授权只写了官网未写投放平台 | 补签平台范围或改用已授权范围版本 |
| 配音员要求下架 | 超过约定期限或范围 | 按合同续期或下架替换 |

## 验收清单

- [ ] 每条声音都有五行授权表，无空格。
- [ ] 真人配音有签字文件，TTS 有模型许可与账号授权。
- [ ] 合成语音按约定位置加了显式标识。
- [ ] 交付前核对署名、平台范围与期限。

- 本页是授权清单模板，不构成法律意见；具体合同请按当地法律审阅。
- 《人工智能生成合成内容标识办法》2025-09-01 施行，音频与视频标识要求以官方原文为准。

声音授权不是填完表就结束。项目上线后最常见的三种情况，要在最初就写好应对方式：

| 情况 | 先做什么 | 留下什么证据 | 不能做什么 |
| --- | --- | --- | --- |
| 授权快到期 | 在到期前 30 天确认是否续约、是否下架或替换音轨 | 原合同、续约邮件、替换版本 | 到期后继续投放却只口头说“在用” |
| 要扩到新平台或新广告 | 把新用途、新地区、新期限写进补充确认 | 补充协议或书面确认记录 | 把“官网视频”授权直接挪去电视或付费投流 |
| 被平台或第三方投诉 | 先停用争议音轨，核对来源、授权链与标识 | 授权文件、生成记录、发布日志 | 和投诉方争辩前先删证据或覆盖原文件 |

**合成语音的额外检查：** 如果使用本地 TTS 或声音克隆，除了授权表，还要保留模型卡、版本号、输入文本记录和成片 AI 标识位置；如果配音员要求撤回或限定用途，立即停止新分发并评估已发布内容的下架或替换方案。**边界：** 本表是项目执行清单，不构成法律意见；商业投放前请按项目所在地区核对最新规定与合同条款。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [国家网信办：《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 2026-12-27 核对。用于支撑《配音与声音授权清单模板：真人、克隆、合成三件事分开写》中AI 合成语音标识与平台责任相关表述；具体条款与参数以官方现行页面为准。
- [1. 中国政府网，《人工智能生成合成内容标识办法》](https://www.gov.cn/zhengce/zhengceku/202503/content_7014286.htm) — 官方公开页面

<!-- SOURCES_END -->

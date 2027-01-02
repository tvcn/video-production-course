---
id: main.tool.tool-card-live-kit
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-live-kit
translation_status: source
title: 直播推流
summary: 直播推流：相机、采集卡、有线网络、备用热点、本地录制；先保不中断。
slug: tool-card-live-kit
aliases:
- tool-card-live-kit
canonical_site: main
canonical_path: /article/tool-card-live-kit/
status: published
diagram: /images/diagrams/zh/tool-card-live-kit.svg
diagram_alt: '直播推流 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-storage-kit, main.tool.tool-card-travel-kit, context.history.16mm]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>直播断掉，观众不会等你重开；声音爆掉，画面再清楚也没人看。清单顺序应是网络、音频、备份录制、机位、灯光。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-card-live-kit-core">
  <img src="/images/diagrams/zh/tool-card-live-kit.svg" width="1280" height="700" alt="直播推流 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-live-kit-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-live-kit-check-zh.svg" width="1280" height="720" alt="直播推流 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>直播推流：相机、采集卡、有线网络、备用热点、本地录制；先保不中断。</strong></p>

## 执行步骤

1. 按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动
2. 让主播正常说话，确认直播端和备份录制端都不爆、不延迟
3. 拔掉主网络，确认备用网络能接管；再插回，确认不会重复推流

## 先保网络和声音，再谈画面

<ul><li><strong>最低档：</strong>一台相机、一张采集卡、一台笔记本、有线网络、一个领夹或调音台输出；先做 15 分钟私密测试。</li><li><strong>工作档：</strong>第二路网络（热点或路由器）、独立录音、备份录制、监看耳机和波形；能发现掉帧与爆音。</li><li><strong>保险档：</strong>硬件编码器、UPS、第二台相机和独立备份机；主链路坏了能切。</li></ul>

## 开播前测试

<ol><li>按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动。</li><li>让主播正常说话，确认直播端和备份录制端都不爆、不延迟。</li><li>拔掉主网络，确认备用网络能接管；再插回，确认不会重复推流。</li></ol>

## 不要用无线碰运气

<p>能插网线就插网线；无线只做备份。不要等开播才发现上行不够，也不要把备份录制放在同一台没有独立电源的机器上。</p>

## 适用范围与边界

<p>本页的适用范围是「直播推流」。像备份三件套、旅拍轻装、16mm：电影从影院走到教室这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>
<ul><li>别只靠现场 Wi-Fi；断一次，整场直播就没了</li></ul>

## 完整例子

<p>教学假设：1 小时直播。先接有线网络推流，备用热点测速；相机接采集卡，本地同时录完整文件；开播前按实际码率推 15 分钟私密流记录掉帧；彩排断网切换，确认 10 秒内恢复。</p>

## 失败与修复

<p>别只靠现场 Wi-Fi；断一次，整场直播就没了。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 只靠现场 Wi-Fi，或以为推流成功就等于有备份 | 把场馆 Wi-Fi 当唯一网络，没做断网预案 | 相机、采集卡、有线网络、备用热点、本地录制，先测速再开播 |
| 以为推流成功就等于有备份 | 把推流软件显示“直播中”当成已经落盘，没有同时开启本地录制 | 推流的同时本地录一份完整文件，演练一次断网切换 |
| 说“网络不稳”，却没有切换秒数和恢复记录 | 只凭体感判断网络，没实测过备用链路，也没写下切换与恢复步骤 | 断网演练记录切换秒数，10 秒内恢复才算过关 |

## 可复用产出

<a href="../../assets/templates/tool-card-live-kit-record.zh.md" download>下载直播推流工作记录模板（Markdown）</a>

## 验收

<ul><li>有线网络推流，备用热点已测速。</li><li>本地同时录制一份完整文件。</li><li>断网演练记录切换秒数，能在 10 秒内恢复。</li></ul>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->

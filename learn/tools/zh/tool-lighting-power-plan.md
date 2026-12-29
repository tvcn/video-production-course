---
id: tools.template.tool-lighting-power-plan
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-lighting-power-plan
translation_status: source
title: "灯光功率与用电安全计划表"
summary: "小团队室内布光的功率与用电计划：设备功率、回路分配、延长线规格与 4 步安全检查，避免跳闸和过热。"
slug: tool-lighting-power-plan
aliases: [tool-lighting-power-plan]
canonical_site: tools
canonical_path: /article/tool-lighting-power-plan/
status: published
diagram: /images/diagrams/zh/tool-lighting-power-plan.svg
diagram_alt: 灯光功率与用电安全四步图
diagram_caption: 先算总功率与电流，再分配插座；220V 下 10A 约 2200W，单回路不超过 80%。
difficulty: beginner
stage: field-note
format: worksheet
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-OSHA]
depth: deep
deep_minutes: 7
related: [formats.case.case-night-run, tools.template.tool-location-scout]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：灯越多不代表画面越好，先算清功率和回路。220V 下一个普通 10A 插座约 2200W，留 20% 余量只用到约 1760W。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-lighting-power-plan-core">
  <img src="/images/diagrams/zh/tool-lighting-power-plan.svg" width="1280" height="720" alt="灯光功率与用电安全四步图">
  <figcaption>先算总功率与电流，再分配插座；220V 下 10A 约 2200W，单回路不超过 80%。</figcaption>
</figure>
<!-- DIAGRAM_END -->

现场跳闸常因多个大灯插在同一插线板，或延长线线径不够发热。用一张表把每盏灯、每个回路写清，拍摄前 5 分钟就能复核。

| 项目 | 计算/规格 | 红线 |
| --- | --- | --- |
| 单灯功率 | 看铭牌或电源适配器 W 数 | LED 100W 灯不要按 30W 估算 |
| 回路负载 | 总功率 ÷ 220V = 电流 A | 单 10A 回路不超过 8A（约 1760W） |
| 延长线 | 线径至少 1.0–1.5mm²，带过载保护 | 不串联多个插线板 |
| 安全检查 | 接地、防水、防绊倒 | 不在潮湿地面裸接 |

## 操作步骤

1. **逐盏登记功率**：把每盏灯的铭牌 W 数写下来相加，含烟机、监看等小设备；不要凭印象估。
2. **按回路分组**：把大灯分到不同墙面插座，单个 10A 回路控制在 8A 以内；空调专线不共用。
3. **选对线材并固定**：用带过载保护的延长线，沿墙固定，过道用胶带压平；不把线盘绕在一起散热。
4. **开机前摸线测温**：先全亮 5 分钟，手背靠近插头与线材检查是否异常发热；有焦味立即断电。

例如 2 盏 200W LED 加 1 盏 100W 灯：总功率 500W，220V 下约 2.3A，可放在同一 10A 回路；但加上 1500W 电暖器后总 2000W 约 9.1A，超过 8A 安全线，必须把电暖器移到另一回路。

## 常见失败与误读

- 把 2000W 电暖器和大灯接在同一插线板，开机 3 分钟跳闸
- 延长线盘成一圈给大功率灯供电，热量散不出去
- 用无接地的两芯线接金属灯架，漏电风险高

- [ ] 所有灯具功率已登记并计算电流
- [ ] 单回路 ≤8A，空调专线不共用
- [ ] 延长线合规、无串联、无盘绕
- [ ] 全亮 5 分钟无异常发热与焦味

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. B&H Explora 摄影与灯光公开教程](https://www.bhphotovideo.com/explora（核对曝光、灯光与录音基础）) — 官方公开页面
- [2. Adobe Premiere Pro 用户指南](https://helpx.adobe.com/premiere-pro/user-guide.html（核对剪辑、色彩与导出设置）) — 官方公开页面
- [3. 美国职业安全与健康管理局 OSHA 安全资料](https://www.osha.gov/（核对用电与现场安全常识）) — 官方公开页面

<!-- SOURCES_END -->

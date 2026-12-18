---
id: tools.calculator.dof-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.dof-calculator
translation_status: source
title: 景深计算器：先定走位，再收光圈
summary: 用 35mm、f/2.8、对焦 3m、CoC 0.03mm 估算近界 2.49m、远界 3.76m、景深约 1.27m，再按人物走位和实拍焦点决定是否调整。
slug: dof-calculator
aliases:
- dof-calculator
canonical_site: tools
canonical_path: /article/dof-calculator/
status: published
diagram: /images/diagrams/zh/dof-calculator.svg
diagram_alt: 教学假设下，35mm、f/2.8、对焦 3m、CoC 0.03mm 得到近界 2.49m、远界 3.76m；先核对走位是否落入区间，再用监视器实拍确认
diagram_caption: 看左侧输入、中间焦点平面和右侧近远界：3m 是测量距离，2.49–3.76m 是模型范围；据此限定走位，再实拍核对，不把公式当清晰度保证。图中为 TVCN 原创示意，不是实拍。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S134, S128]
related: [tools.tutorial.follow-focus-practice, shoot.camera.composition, tools.tutorial.exposure-check]
source_kind: sourced
test_context: "文案与公式复算：未使用相机、镜头或测距仪实测；35mm、f/2.8、3m、CoC 0.03mm 及走位范围均为教学假设，不是设备测试或拍摄报告。"
known_failures: "已知失败：简化几何模型不包含镜头像差、衍射、拍摄格式、观看尺寸与主体运动；CoC 选错、单位混用或把传感器平面距离当作镜头前端距离都会使结果失真。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="dof-calculator-core">
  <img src="/images/diagrams/zh/dof-calculator.svg" width="1280" height="720" alt="教学假设下，35mm、f/2.8、对焦 3m、CoC 0.03mm 得到近界 2.49m、远界 3.76m；先核对走位是否落入区间，再用监视器实拍确认">
  <figcaption>看左侧输入、中间焦点平面和右侧近远界：3m 是测量距离，2.49–3.76m 是模型范围；据此限定走位，再实拍核对，不把公式当清晰度保证。图中为 TVCN 原创示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-dof-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-dof-calculator-check-zh.svg" width="1280" height="720" alt="景深计算器：先定走位，再收光圈 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先画机位、人物焦点标记和前后走位；在相机菜单确认实际焦距和实际光圈。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务是把“人物能否在镜头前移动”变成可核对的距离区间。按计算器默认教学假设——35mm、f/2.8、对焦 3m、CoC 0.03mm——近界约 2.49m、远界约 3.76m，景深约 1.27m，即页面约 1.3m 的读数。

不要直接把 1.27m 全部当作走位预算。先确认 3m 是从镜头前端、传感器平面还是其他基准量起，再给前后各留实拍余量；人物超出区间时，先改走位或焦点，再考虑收光圈。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 实际焦距 35mm | 镜头刻度、相机 EXIF 或菜单；记录变焦状态 | 用等效焦距代实际焦距 |
| 实际光圈 f/2.8 | 拍摄菜单、镜头环与曝光记录 | 把 T 值、快门或 ISO 填进光圈 |
| 对焦距离 3m | 现场卷尺、激光测距或已标定机位图 | 从镜头前端量却按传感器平面计算 |
| 画幅与 CoC 0.03mm | 项目约定的清晰度标准；本页默认全画幅教学值 | 认为 0.03mm 是所有画幅和输出尺寸的固定规则 |
| 人物前后走位范围 | 排练时地面标记与摄影机机位图 | 只算一个静态主体，忽略前后移动 |
| 观看与交付尺寸 | 成片分辨率、监视器和审片环境 | 把小屏能看的画面直接承诺为影院或大屏清晰 |
| 镜头与录制状态 | 镜头型号、增距/裁切、稳定器与录制格式 | 变焦、增距或机位改变后沿用旧结果 |

适合拍摄前估算静态或缓慢走位人物的景深，以及比较“改光圈、改距离、改焦距”哪一个动作更可行。它不替代自动对焦、跟焦或镜头制造商的特殊资料；微距、极高放大率、变形镜头和严格光学设计需另做模型。

## 怎么做

1. 先画机位、人物焦点标记和前后走位标记，写清每个距离的测量起点。
2. 在相机菜单确认实际焦距和实际光圈；本教学例填 35、2.8，不用等效焦距。
3. 测量镜头前端到人物眼睛所在平面的距离，记录为 3m；若 3m 来自机位图，标出原始依据。
4. 按拍摄格式和预期观看尺寸选择 CoC；复现本页时保留 0.03mm，并在记录中注明它是假设。
5. 打开计算器，确认四项与记录一致，读取近界、远界、超焦距和景深。
6. 把人物走位端点与近远界逐项比较；超出时先移动地面标记或重排动作。
7. 仍要保留原动作时，比较收小光圈、后退或换焦距，每次只改一个变量并重新计算。
8. 用实际镜头拍一条完整走位，在目标监视尺寸放大检查眼睛、手和关键道具，最后签记通过的区间。

这个顺序先固定真实空间，再让参数服务动作。若先为了大景深把光圈收得很小，可能曝光不足或引入衍射，最后还是无法执行镜头。

## 完整例子

条件：以下全部是教学假设。全画幅拍摄，实际焦距 35mm、光圈 f/2.8、对焦距离 3m、CoC 0.03mm；没有真实相机或镜头测试，人物计划在 2.8–3.4m 之间缓慢移动。

### 代入与核对

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 统一单位：s = 3m × 1000 | s = 3000mm |
| 2 | 超焦距 H = f² ÷ (N × c) + f = 35² ÷ (2.8 × 0.03) + 35 | H ≈ 14,618.33mm = 14.62m |
| 3 | 近界 = H × s ÷ (H + s − f) | ≈ 2494.12mm = 2.49m |
| 4 | s < H，远界 = H × s ÷ (H − s + f) | ≈ 3763.30mm = 3.76m |
| 5 | 景深 = 远界 − 近界 | 1.269m，显示约 1.27m（约 1.3m） |
| 6 | 走位前界 2.8m 与近界比较 | 2.80 > 2.49，前界在内 |
| 7 | 走位后界 3.4m 与远界比较 | 3.40 < 3.76，后界在内 |
| 8 | 留实拍余量并复看：前余 0.31m、后余 0.36m | 模型上可行，仍须实拍确认后再锁定 |

最终决定：暂定 2.8–3.4m 的走位，不先收光圈。若实拍发现关键道具出焦，或 3m 的测量基准与公式不一致，就退回第 1–3 步修正；不要把模型余量当成模糊的安全保证。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 人物前界已低于近界 | 前移走位标记或重排动作 | 收小光圈并重新计算 | 前界大于近界，实拍眼睛不虚 |
| 人物后界已超过远界 | 后移标记或缩短后走位 | 后退机位并重测距离 | 后界小于远界，动作末端仍在焦 |
| 收光圈后曝光不足 | 先补光或调整快门、ISO | 退回原光圈并改走位 | 曝光正确且关键主体实拍清晰 |
| 3m 基准无法确认 | 从镜头前端重新测量 | 用相机距离读数并注明限制 | 记录中有明确起点和工具 |
| 更换镜头或开启增距 | 重填实际焦距及画幅参数 | 分开拍一个固定走位版本 | 新结果与旧结果并列，不覆盖 |
| 主体快速旋转或横向运动 | 优先安排跟焦 | 扩大景深并降低动作速度 | 完整动作回放没有关键帧失焦 |
| 大屏交付且边缘要求高 | 减小理论走位余量并实拍放大 | 收光圈、缩短动作或分区拍 | 目标尺寸下关键部位通过复核 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 页面约 1.3m，手算却接近 1.7m | 用了旧公式 H+s 或 H−s，漏掉 −f | 严格使用页面 H+s−f 与 H−s+f 后复算 |
| 景深突然变成“无限远” | 对焦距离达到或超过所用超焦距定义 | 检查 s 与 H；确认拍摄计划是否需要该分支 |
| 人物走近反而更不清楚 | 走位越过近界，或对焦仍停在 3m | 重画近界，移动焦点或限制走位 |
| 收小光圈没有解决边缘发软 | 镜头像差、衍射、格式或观看尺寸成为限制 | 回到原光圈比较实拍，检查镜头与输出条件 |
| 手机与相机结果差很多 | 等效焦距、裁切或 CoC 被混用 | 记录实际焦距、裁切倍率和所选 CoC |
| 同一条动作有时清楚有时虚 | 跟焦点、走位速度或光圈在 take 间变化 | 固定参数，标记起止点，逐 take 回放核对 |
| 数学结果精确却无法复现 | 距离基准、卷尺误差或公式单位不一致 | 重测并保留工具、起点和取整方式 |

### 别踩

不要把传感器平面距离填成镜头前端距离；不要用“全画幅”三个字自动证明 0.03mm 适合本次输出；不要在改变焦距、光圈或走位后继续引用旧读数；不要用计算器替代跟焦排练。

## 验收清单

- [ ] 镜头实际焦距、实际光圈、画幅和裁切状态已记录。
- [ ] 对焦距离有测量起点，3m 没有被当作镜头前端或传感器平面之外的模糊值。
- [ ] CoC 0.03mm 标为复现本页的教学假设，换输出尺寸时重新确认。
- [ ] 四项默认输入与计算器一致，H、近界、远界和景深可复算。
- [ ] 近界约 2.49m、远界约 3.76m、景深约 1.27m，取整差异已说明。
- [ ] 人物走位端点逐项落在区间内，并保留实拍余量。
- [ ] 变更焦距、光圈、距离或镜头后已重新计算，不沿用旧结果。
- [ ] 实际镜头与目标监视尺寸下的完整走位通过复核，示例未被写成实测。

## 可复用产出

<a href="../../assets/templates/dof-calculator-record.zh.md" download>下载景深与走位记录模板（Markdown）</a>

模板包含参数来源、距离基准、近远界、走位余量、参数变更和实拍签记。每个镜头复制一份；出现新 take 或新镜头时新增一行，保留原读数。

## 边界

- 页面采用含 f 修正项的简化超焦距模型；它不模拟像差、衍射、镜组结构、散景形状或严格光学设计。
- 0.03mm 是本页复现用的教学 CoC，不是适用于所有传感器、镜头、分辨率和观看距离的行业规则。
- 35mm、f/2.8、3m 与走位 2.8–3.4m 都是教学假设；本页没有设备实测、市场数据或平台规格。
- 最终以实际镜头、录制格式和目标观看尺寸下的画面清晰度验收；公式值只用于安排走位和比较方案。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《景深计算器：先定走位，再收光圈》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 37 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-400.webp 640w, /assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sts-41-pilot-cabana-holds-16mm-camera-on-ov-103-s-mi-800.webp" alt="景深计算器：先定走位，再收光圈 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="838" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：景深计算器：先定走位，再收光圈。 <span class="media-credit">摄影：NASA · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S134] [Fujifilm：Fujifilm X 支持](https://fujifilm-x.com/en-us/support/)。官方入口登记于 2026-12-16。用于核对核对相机说明书与固件下载；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S128] [LEE Filters：LEE Filters](https://www.leefilters.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->


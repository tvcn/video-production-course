---
id: tools.capability.led-panel
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.led-panel
translation_status: source
title: LED 面板灯：显色与亮度
summary: LED 面板灯先看显色指数和实际亮度，不看包装上的瓦数；人脸发绿就是显色不对。
slug: led-panel
aliases:
- led-panel
canonical_site: tools
canonical_path: /article/led-panel/
status: published
diagram: /images/diagrams/zh/led-panel.svg
diagram_alt: LED 面板灯：显色与亮度的结构示意图。
diagram_caption: 看“灯调到 5600K、100% 拍白纸和手背”和“看手背是否发绿”两处，判断这盏灯能不能当主光。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S124, S134, S127]
related: [tools.capability.light-stand, tools.tutorial.lighting-one-light, shoot.virtual-production.led-virtual-production]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>需要强方向、远距离或大面积时，面板灯的输出和控光不如 COB 加柔光箱。它适合近距、低功率和快速布置。本页把「显色」和「亮度」当成两件独立的事：人脸发绿是显色问题，加再多瓦数也救不回来；1 米照度不够是亮度问题，换更高显色的灯也补不上。两项分开测，才知道这盏灯该当主光还是只能当补光。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="led-panel-core">
  <img src="/images/diagrams/zh/led-panel.svg" alt="LED 面板灯：显色与亮度的结构示意图。">
  <figcaption>看“灯调到 5600K、100% 拍白纸和手背”和“看手背是否发绿”两处，判断这盏灯能不能当主光。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="camera-choice-core">
  <img src="/images/diagrams/zh/camera-choice.svg" width="1280" height="720" alt="LED 面板灯：显色与亮度与相机怎么选：先看约束，不看品牌的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/camera-choice/">相机怎么选：先看约束，不看品牌</a>：看“交付、时长、机动性、镜头、供电存储和预算六项约束先被确认，再依次通过交付、拍摄日和系统成本三道门槛，最后才比较候选机”，再回本页核“LED 面板灯先看显色指数和实际亮度，不看包装上的瓦数”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>先看显色，再看实际亮度，不看包装上的瓦数。灯调到 5600K、100% 拍白纸和手背，手背发绿或偏品红就是显色不对——再亮也只能当补光；显色过关后再测 1 米照度，够不够当主光。两项各自成立，这盏灯才算在这一场能用。</strong></p>
<p>用一张白纸、一只手背和一次 1 米照度测量，分别判断这盏面板灯的显色对不对、亮度够不够当主光，再决定它在这一场里的位置。</p>

## 适用范围与边界

<ul><li>强方向、远距离、大面积时面板灯不如 COB 加柔光箱</li><li>只拍黑白物体时显色问题看不出来，测肤色才暴露</li><li>低亮时闪烁和色偏最明显，要从高到低扫一遍</li><li>本页不覆盖具体型号的价格、固件兼容与个体品控</li></ul>

## 操作步骤

<ol><li>灯调到 5600K、100%，用固定白平衡拍一张白纸和手背。</li><li>看手背和肤色是否发绿或偏品红，再拍红布和绿植确认颜色是否脏。</li><li>从高到低扫一遍调光，找低亮时的闪烁、色偏和跳档。</li><li>测 1 米照度，判断够不够当主光。</li><li>看面板自带柔光布是否均匀，能否加格栅；近距打脸时边缘漏光会露馅。</li><li>显色过关但亮度不够：留作补光；显色不过：换灯，不要用后期校正救。</li></ol>

## 完整例子

综合演练（围绕“LED 面板灯：显色与亮度”，TVCN 自拟）：以下把条件、步骤与验收连起来走一遍，不冒充客户案例。1 盏 LED 面板灯、1 张白纸、1 只手背、1 块红布与 1 盆绿植；固定白平衡拍 3 张样张，调光从 100% 扫到 10% 分 3 档，测 1 米照度 1 次。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 灯设 5600K、100%，固定白平衡拍白纸与手背各 1 张 | 2 张同白平衡样张可并排比对 |
| 2 | 加拍红布与绿植各 1 张，看手背和肤色是否发绿或偏品红 | 3 张样张中 1 处色偏能被明确指出 |
| 3 | 调光从 100% 扫到 10%，分 3 档各拍 1 张 | 3 档里有 0 处闪烁、0 次跳档，或记录到异常档位 |
| 4 | 测 1 米照度 1 次，记下数值并判断是否够当主光 | 1 个照度数值可与选灯要求对照 |
| 5 | 近距打脸看柔光布边缘 1 处漏光，装格栅后再拍 1 张 | 2 张对比中边缘亮边消失或仍需换灯 |
| 6 | 显色不过换灯 1 次；显色过但亮度不足则留作补光并记录 1 条用途 | 换灯或改用途 2 种处理都有记录 |

失败对照：第 4 步若只看包装瓦数、不测 1 米照度，标称再高也可能欠 1 档；按 1 米实测数值选型，不要用后期提亮救偏绿肤色。

最终决定：显色过关、1 米照度够、低亮 3 档无闪烁，3 条都过才当主光；显色不过换灯，只差亮度留作补光。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 画面里人脸发绿 | 灯的显色不对，廉价面板常把绿色推脏 | 换显色更好的灯；后期校正救不了肤色 |
| 灯标称瓦数高但拍出来不够亮 | 瓦数不等于 1 米照度，当场测实际输出 | 以实测照度选型，不够就换灯或拉近 |
| 低亮度下画面闪烁或有跳档 | 调光电路在低亮区间不稳定 | 换调光平滑的灯，或高亮加 ND 降曝 |
| 近距打脸时边缘出现亮边 | 面板柔光布不均或未加格栅 | 加格栅、调整距离，或改用带控光的灯 |

## 为什么显色和亮度要分开测

显色决定颜色对不对，亮度决定够不够用，两者是独立的物理属性，却都被包装上的"瓦数"混在一起暗示。手背发绿是显色问题，加再多瓦数只会把绿色放大；1 米照度不够是亮度问题，换一盏显色更好的灯也补不上光量。分开测，是为了让每一次修复都能归因：偏色就换显色，欠曝就换亮度，不会把两件事混成一笔"这灯不行"的糊涂账。

## 什么时候面板灯不是首选

需要强方向、远距离投射或大面积布光时，面板灯的输出和控光不如 COB 加柔光箱：面板发光面积大但不好聚，投射距离一远就衰减。面板灯真正适合的是近距、低功率、要快速布置的采访和口播场景。判断标准只有一个——这一场需要的方向和距离，面板灯能不能在不损失显色的前提下给到？如果不能，就换 COB，不要为了省布置时间牺牲光质。

## 验收

<ul><li>5600K、100% 下白纸和手背有固定白平衡样张</li><li>手背偏绿或偏品红能被明确指出（或确认无偏色）</li><li>从高到低调光一遍，无闪烁、色偏或跳档</li><li>1 米照度有数值，判断是否够当主光</li><li>已确认柔光布均匀度与格栅适配</li></ul>

## 可复用产出

<a href="../../assets/templates/led-panel-record.zh.md" download>下载LED 面板灯：显色与亮度工作记录模板（Markdown）</a>

模板含条件表、显色与亮度两组测试的记录、失败归因与验收栏；“LED 面板灯：显色与亮度”的判断依据是可观察事实，而不是漂亮参数或风格标签。

## 边界

- 「LED 面板灯」不含具体型号的价格、保修、固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 显色与亮度是两类独立问题，本页分别测试，不把其中一项的结论套用到另一项。
- 拍摄对象、距离与调光习惯会改变临界值；最终以目标项目上的回放和交付标准验收。

> 意图分工：本页负责「LED 面板灯：显色与亮度」的可执行细节；同集群先读 <a href="https://learn.tvcn.org/article/buy-light-kit/">购买灯光套装：先买柔，再买亮</a> 建立总判断，再回到本页。

<figure class="article-photo" data-media-id="photo-tools-fluorescence-in-calcite" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-fluorescence-in-calcite-400.webp 640w, /assets/media/derived/photo-tools-fluorescence-in-calcite-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-fluorescence-in-calcite-800.webp" alt="LED 面板灯：显色与亮度 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LED 面板灯：显色与亮度。 <span class="media-credit">摄影：Jan Pavelka · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S124] [Aputure：Aputure 说明书](https://aputure.com/en-US/pages/downloads)。参考资料核对日期：2026-12-16。用于核对 LED 灯具供电、调光与附件；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S134] [Fujifilm：Fujifilm X 支持](https://fujifilm-x.com/en-us/support/)。参考资料核对日期：2026-12-16。用于核对相机说明书与固件下载；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。

<!-- SOURCES_END -->

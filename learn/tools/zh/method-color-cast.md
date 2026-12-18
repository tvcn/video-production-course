---
id: main.method.method-color-cast
site: main
type: template
lang: zh
route_role: core
translation_key: main.method.method-color-cast
translation_status: source
title: 偏色诊断与相邻镜头匹配
summary: "先统一白平衡、光源与监看链路，再用灰卡和相邻镜头对照；LUT 只负责既定监看或风格转换，不代替现场纠偏。"
slug: method-color-cast
aliases:
- method-color-cast
canonical_site: main
canonical_path: /article/method-color-cast/
status: published
diagram: /images/diagrams/zh/method-color-cast.svg
diagram_alt: "先找偏色来源，再修画面：白平衡、光源、灰卡、监看和相邻镜头逐层排查；问题在哪层产生，就回到哪层修；匹配只在故障处理后进行。"
diagram_caption: "按白平衡、光源、灰卡、监看、相邻镜头的顺序找偏色来源；问题在哪一层产生就回哪一层修，镜头匹配放到最后。图中为 TVCN 原创教学示意，不是实拍或产品实测。"
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.method.method-continuity-break, main.method.method-crew-conflict, context.history.16mm]
sources: [S100, S101, S105]
source_kind: sourced
test_context: "本文是原创虚构教学流程，场景、相机设置、灰卡读数与匹配结果均为演示设定；没有真实客户素材、显示器校准、LUT 实测或观众色彩研究。"
known_failures: "不同 Log、Gamut、LUT 和显示器不能直接互换比较；灰卡也会受光照、曝光、材质和镜头影响。全局偏色可校正不代表混合光、肤色或相邻镜头的局部差异自动消失。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<p class="media-disclosure"><strong>原创虚构教学：</strong>以下场景与数值只用于说明排查顺序，不是真实客户素材、设备测试或观众色彩研究。</p>

<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="method-color-cast-core">
  <img src="/images/diagrams/zh/method-color-cast.svg" width="1280" height="720" alt="先找偏色来源，再修画面：白平衡、光源、灰卡、监看和相邻镜头逐层排查；问题在哪层产生，就回到哪层修；匹配只在故障处理后进行。">
  <figcaption>按白平衡、光源、灰卡、监看、相邻镜头的顺序找偏色来源；问题在哪一层产生就回哪一层修，镜头匹配放到最后。图中为 TVCN 原创教学示意，不是实拍或产品实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-color-cast-deep-check">
  <img src="/images/diagrams/zh/main-method-color-cast-check-zh.svg" width="1280" height="720" alt="偏色诊断与相邻镜头匹配 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：**确认问题范围；**锁定拍摄模式。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

偏色先查白平衡、光源和监看链路，不要第一反应套 LUT。拍摄端用灰卡确认中性参考，关掉或统一冲突光源；监看端确认 Log、色彩空间与 LUT 没有错配。成片再与相邻镜头比较肤色、白位、黑位和光照方向。LUT 只用于约定的监看或风格转换，不能修好错误的白平衡与混合光。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 能调整白平衡与拍摄模式 | 相机菜单与项目设置 | 在已混合 Log 的素材上随意改参数 |
| 同一场景有可控光源 | 灯位图与现场开关 | 同时开关主光、补光与窗外光 |
| 灰卡处于主体实际光照 | 灰卡位置与拍摄记录 | 把灰卡放在阴影里替人物测光 |
| 知道 Log、Gamut 与监看 LUT | 摄影、剪辑与监看设置 | 把 Rec.709 LUT 套在 Log 素材上比较 |
| 监看设备状态可重复 | 校准日期、亮度与环境光 | 用一部手机判定所有屏幕都偏色 |
| 相邻镜头共享人物或场景 | 剪辑顺序与场记 | 单镜头好看就宣布整场匹配 |
| 交付色彩规格明确 | 客户 brief 与平台文件要求 | 把创意 LUT 当技术转换 |

适合现场可重拍、素材可回溯和有明确监看链路的项目。若冲突光源不可控，应记录偏差并改用稳定机位、统一时段或实拍参考，不靠后期色轮硬猜。

## 怎么做：八步排查与匹配

1. **确认问题范围。** 先看是单镜头、同机位一组还是整场偏色；确认不是预览软件、浏览器或播放器色彩管理造成。
2. **锁定拍摄模式。** 记录相机、Log、Gamut、白平衡与曝光；同一场尽量不中途换模式。
3. **拍主体灰卡。** 将灰卡放在人物位置、相同光照与朝向，拍一条含灰卡和人物的参考，不反光、不遮挡。
4. **统一白平衡。** 以主体光照为基准设置白平衡；需要冷暖分离时明确主光与背景方案，不盲目追着灰卡改所有灯。
5. **处理冲突光源。** 关掉不需要的实用灯、屏幕或窗外光；保留混合光时用色纸、距离或遮挡控制，并记录。
6. **检查监看 LUT。** 确认输入 Log、LUT 用途、输出空间与显示设备匹配；技术转换与创意 LUT 分开命名，监看 LUT 不烘焙进原始素材。
7. **做灰卡与镜头匹配。** 后期先统一技术变换，再以灰卡建立中性参考；对照相邻镜头的肤色、白位、黑位、饱和度和光向，先整体后局部。
8. **导出回查。** 用目标色彩空间的文件在至少两种一致条件下的播放器回看，并检查相邻切点；只通过单张示波器不等于通过镜头匹配。

先保证输入与监看说的是同一种颜色语言，再比较画面；否则会把显示差异误判为拍摄偏色。

## 完整例子：同一室内的相邻两镜

条件：原创虚构访谈片段，人物“周先生”穿灰色毛衣；主光为左侧柔光，右侧台灯偏暖，窗外光偏冷。A 镜关台灯，B 镜保留台灯；相机与 Log 相同，灰卡置于人物面部高度。所有设置为教学设定。

| 步骤 | 操作与对照 | 结果 | 决定 |
|---|---|---|---|
| 1 | 确认偏色只在 B 镜右脸 | A 镜正常，B 镜右脸偏黄 | 范围缩小到混合光 |
| 2 | 在 A、B 人物位置各拍灰卡 | 灰卡均无镜面反光 | 建立两条参考 |
| 3 | A 镜白平衡设为 4300K | 灰卡中性，肤色稳定 | 作为本场基准 |
| 4 | B 镜保持相同白平衡 | 灰卡仍中性，右脸更暖 | 不改白平衡掩盖台灯 |
| 5 | 关闭 B 镜台灯并补左侧柔光 | 右脸与 A 镜接近 | 采用新 B 镜 |
| 6 | 核对 Log 与监看 LUT | 技术监看一致，创意 LUT 旁路 | 排除链路错配 |
| 7 | A/B 按剪辑点连续播放 | 灰毛衣与鼻侧阴影连续 | 相邻镜头通过 |

最终重拍 B 镜并沿用 A 镜白平衡。若台灯必须保留，就以台灯为创意光源另拍稳定版本，同时接受两侧色温差，不再追求两镜完全一致。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3、430、4、5 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 所有镜头一起偏色 | 查监看链路与预览管理 | 用校准显示器复核 | 原始文件与导出对照 |
| 同一相机不同机位偏色 | 查白平衡与混合光 | 拍灰卡后重拍 | 灰卡与人物位置一致 |
| 只有人物半边偏黄 | 处理冲突光源 | 保留创意混合光并稳定它 | 看鼻侧与左右脸分界 |
| 灰卡中性但肤色仍怪 | 查光线、曝光与色彩变换 | 用肤色参考辅助判断 | 灰卡加人物同时观察 |
| 现场正常导出偏绿 | 查输入 Log 与 LUT 顺序 | 重新配置输出空间 | 原始、监看、导出三方对照 |
| 单镜正常切镜跳动 | 做相邻镜头匹配 | 调整剪辑点或统一重拍 | 连续播放切点两侧 |
| LUT 能遮住但肤色发脏 | 回到拍摄端 | 放弃该风格或改镜头 | 旁路 LUT 看原始画面 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 套 LUT 后更青 | 输入 Log 与 LUT 不匹配 | 确认技术空间，旁路创意 LUT |
| 白平衡数值正确仍偏色 | 灯光混合或监看链路不同 | 处理光源并检查显示设置 |
| 灰卡测了但人物仍黄 | 灰卡不在人物光照或朝向 | 移到主体平面，同方向重拍 |
| 白纸越调越花 | 纸张不是稳定中性参考且受曝光影响 | 换灰卡，固定光线与曝光 |
| 左右脸一冷一暖 | 窗外光与实用灯冲突 | 关灯、控窗、色纸或改机位 |
| 同一场肤色逐镜变化 | 光位、白平衡与曝光分别改变 | 固定基准并逐镜匹配 |
| 导出比监看暗红 | 监看 LUT 被烘焙或输出变换重复 | 检查节点顺序与色彩标签 |
| 示波器正常但切镜难看 | 数值中性不等于感知与光线匹配 | 回看相邻镜头的光向与对比 |

## 验收清单

- [ ] 相机、Log、Gamut、白平衡与曝光均有记录。
- [ ] 主体位置的灰卡参考可见、无反光且与人物同光。
- [ ] 冲突光源已关闭、统一或作为稳定创意方案记录。
- [ ] 监看 LUT 的输入、用途、输出空间和设备状态已确认。
- [ ] 技术转换与创意 LUT 分开，原始素材未被监看 LUT 覆盖。
- [ ] 灰卡、肤色、白位、黑位与饱和度完成对照。
- [ ] 相邻镜头连续播放时光向、对比与肤色可接受。
- [ ] 导出文件在目标色彩空间与规格下回查通过。

## 可复用产出

下载 [偏色与相邻镜头匹配记录表（中文）](../../assets/templates/method-color-cast-record.zh.md)。一个场景一份，先记拍摄端和监看链路，再做 A/B 相邻镜头对照；空白项表示未验证。

## 边界

- 本文不校准则台显示器，也不评测具体 LUT；技术配置必须以设备、素材标签和交付规格为准。
- 教学白平衡与场景数值不适用于所有灯光、镜头或色彩空间。
- 灰卡提供中性参考，不能自动解决混合光、肤色偏好、曝光和局部色偏。
- 最终以实际导出文件、目标播放环境和相邻镜头连续播放验收，不以 LUT 预览或单帧数值代替。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《偏色诊断与相邻镜头匹配》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 37 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-400.webp 640w, /assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-10-800.webp" alt="偏色诊断与相邻镜头匹配 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：偏色诊断与相邻镜头匹配。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S100] [American Film Institute：AFI 电影教育](https://www.afi.com/)。官方入口登记于 2026-12-16。用于核对核对电影教育项目与影片档案入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S101] [BFI：BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy)。官方入口登记于 2026-12-16。用于核对核对青年影像项目与制作学习路径；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S105] [BAFTA：BAFTA 官网](https://www.bafta.org/)。官方入口登记于 2026-12-16。用于核对核对英国电影与电视教育项目；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261213174135/https://www.bafta.org/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->


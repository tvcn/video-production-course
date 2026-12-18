---
id: post.color.primary-correction
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.primary-correction
translation_status: source
title: 一级校正：曝光与白平衡
summary: 一级校正先解决曝光和白平衡，别用风格掩盖技术问题。
slug: primary-correction
aliases:
- primary-correction
canonical_site: post
canonical_path: /article/primary-correction/
status: published
diagram: /images/diagrams/zh/primary-correction.svg
diagram_alt: 一级校正：曝光与白平衡的结构示意图。
diagram_caption: 看“先拍灰卡或色卡，黑位压到 0 到 5，白位不超过 100”和“同场镜头逐条对齐曝光和白平衡，再看肤色线”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.assets.project-structure, post.assets.proxy-cache, shoot.camera.composition]
depth: deep
deep_minutes: 6
sources:
- S24
- S25
- S30
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere
  Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
---
<p>一级校正只做曝光、白平衡和对比度的统一：先把每个镜头的黑位、白位和肤色对齐，再谈风格。用示波器看，不靠眼睛在暗房里猜。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="primary-correction-core">
  <img src="/images/diagrams/zh/primary-correction.svg" alt="一级校正：曝光与白平衡的结构示意图。">
  <figcaption>看“先拍灰卡或色卡，黑位压到 0 到 5，白位不超过 100”和“同场镜头逐条对齐曝光和白平衡，再看肤色线”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="color-core">
  <img src="/images/diagrams/zh/color.svg" width="1280" height="720" alt="一级校正：曝光与白平衡与调色：先统一，再风格的对照示意图。">
  <figcaption>对照<a href="https://post.tvcn.org/article/color/">调色：先统一，再风格</a>：看“先确认输入、工作、显示和交付空间，再用灰卡区域区分偏色和亮度”，再回本页核“一级校正先解决曝光和白平衡，别用风格掩盖技术问题”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：顺序：曝曝光归一 → 白平衡归一 → 对比度归一 → 镜头之间跳切检查

结论：一级校正先解决曝光和白平衡，别用风格掩盖技术问题。

<p><strong>先把所有镜头拉回同一条起跑线</strong></p>
<p>顺序：曝光归一 → 白平衡归一 → 对比度归一 → 镜头之间跳切检查。任何一步没统一，二级校正只会把偏色锁死。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先拍一张灰卡或色卡：黑位压到 0 到 5，白位不超过 100；同场镜头逐条对齐，再看肤色线 | 一级校正不是“每个镜头都调成一样亮”。不同景别、不同光位允许有差异；统一的是基准，不是画面情绪 |
| 现场条件 | 现场做法：先拍灰卡或色卡，黑位压到 0 到 5，白位不超过 100 | 别用 LUT 掩盖技术问题；它会把问题染得更好看 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>一级校正不是“每个镜头都调成一样亮”。不同景别、不同光位允许有差异；统一的是基准，不是画面情绪。</p>

## 怎么做

<p>2 台机器拍同一场戏，4 个镜头接在一起会跳：一条偏绿，一条偏红。一级校正只做曝光和白平衡的统一；先用灰卡把黑位压到 0–5、白位不超过 100，再谈风格。</p>

<ol><li>同场拍 1 张灰卡，在示波器上读黑位 0–5、白位 ≤100。</li><li>按 4 个镜头逐条对齐曝光，记 4 个中灰读数。</li><li>用同一张灰卡定 1 个白平衡，逐镜头核对肤色线。</li><li>技术问题清零后才加对比，黑位保持 0–5 不压死。</li><li>关掉风格 LUT 检查 1 遍，再开 LUT 看 1 遍。</li><li>2 台机器各导出 1 帧并排对照。</li></ol>

## 完整例子

条件：2 台机器、同场 4 个镜头、灰卡黑位 0–5 与白位 ≤100、4 条肤色线落在 1 个区域、关掉风格 LUT 检查 1 遍的复合演练，不是客户案例。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 同场拍 1 张灰卡，在示波器上读黑位 0–5、白位 ≤100 | 2 个读数都落在区间，0 处靠肉眼估 |
| 2 | 按 4 个镜头逐条对齐曝光，记 4 个中灰读数 | 4 个读数相差 ≤ 2 IRE，跳切 0 处亮度突变 |
| 3 | 用同一张灰卡定 1 个白平衡，逐镜头核对肤色线 | 4 条肤色线落在 1 个区域，0 条偏绿或偏红 |
| 4 | 技术问题清零后才加对比，黑位保持 0–5 不压死 | 示波器 0 处削底，暗部 0 处糊成一块 |
| 5 | 关掉风格 LUT 检查 1 遍，再开 LUT 看 1 遍 | 关 LUT 时画面仍成立，2 遍差别只在风格 |
| 6 | 2 台机器各导出 1 帧并排对照 | 2 帧白位差 ≤ 2 IRE，肤色线 0 处分裂 |

失败对照：第 5 步若直接套 LUT 掩盖偏色，2 台机器的肤色线会分到 2 个区域；退回灰卡重定白平衡，让 4 条线落在 1 个区域后再加风格。

最终决定：黑位 0–5、白位 ≤100、4 个镜头差 ≤ 2 IRE、关 LUT 仍成立，4 条都过才算一级校正完成；不同景别允许亮度差异，但基准 0 处漂移。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 2、4、0、5、100、4 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 一级校正不是“每个镜头都调成一样亮” | 先拍灰卡或色卡，黑位压到 0 到 5，白位不超过 100 | 同场镜头逐条对齐曝光和白平衡，再看肤色线。 | 同场镜头的黑位和白位对齐，切点不跳。 |
| 别用 LUT 掩盖技术问题；它会把问题染得更好看。 | 技术问题清零后，才加对比和风格。 | 只做到“同场镜头的黑位和白位对齐 | 肤色线落在同一区域，没有一条偏绿一条偏红。 |
| 一级校正先解决曝光和白平衡 | 顺顺序：曝光归一 → 白平衡归一 → 对比度归一 → 镜头之间跳切检查 | 别用 LUT 掩盖技术问题；它会把问题染得更好看。 | 关掉风格 LUT 后，画面技术仍然成立。 |

## 失败与修复

<ul><li><strong>用 LUT 掩盖偏色：</strong>2 台机器肤色线分到 2 个区域，风格越重越难回头；退回灰卡重定 1 个白平衡。</li><li><strong>黑位压到 0 以下：</strong>暗部糊成一块，示波器上削底；把黑位拉回 0–5，先清零技术问题。</li><li><strong>每个镜头单独调白平衡：</strong>4 条肤色线各走各的，跳切更明显；用同 1 张灰卡定基准，再逐镜头核对。</li></ul>

## 可复用产出

<a href="../../assets/templates/primary-correction-record.zh.md" download>下载一级校正：曝光与白平衡工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 同场镜头的黑位和白位对齐，切点不跳。</li><li><strong>2.</strong> 肤色线落在同一区域，没有一条偏绿一条偏红。</li><li><strong>3.</strong> 关掉风格 LUT 后，画面技术仍然成立。</li></ul>

<ul><li>同场镜头的黑位和白位对齐，切点不跳。</li><li>肤色线落在同一区域，没有一条偏绿一条偏红。</li><li>关掉风格 LUT 后，画面技术仍然成立。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先拍灰卡或色卡，黑位压到 0 到 5，白位不超过 100”；记下一个时间码和一处差异，再决定是否保留。</p>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 6 分钟。</strong> 一级校正只做三件事：曝光对齐、白平衡统一、对比还原。别在这一步做风格。</p>
### 先对齐，再谈好看
<p>同一场戏先找最准的一条做参考，其他镜头向它靠。看波形，不靠眼睛；眼睛会被前后镜头骗。</p><p>户内户外分开调，不要把窗和外景拉成同一个亮度。观众知道窗外更亮，压平反而假。</p>
### 白平衡用中性灰
<p>白墙会偏色，灰卡更准。没有灰卡，用白纸但别过曝；过曝的白纸已经不是白。</p><p>混合光里没有绝对正确，选一个主光源，让其他颜色保留。把所有颜色拉成白色，房间就死了。</p>
### 对比不要压死
<p>提黑位会发灰，压黑位会丢细节。先看示波器，再决定；黑位不是越黑越高级。</p><p>LUT 放在一级之后，别用 LUT 掩盖曝光问题。一级错了，后面所有节点都在给错误打补丁。</p>
### 镜头匹配的顺序
<p>先曝光，再白平衡，再对比，最后肤色。顺序反了，每调一项都会推翻前一项。</p><p>一场戏调完，切到下一场前先回放三个镜头，确认没有跳。</p>
### 肤色和记忆色
<p>天空、草地、肤色是记忆色，偏一点观众就知道。先保肤色，再保天空。</p><p>不要把肤色调到一样白。不同人的肤色本来不同，统一会假。</p>
### 一级校正，十项过一遍
<ul><li>每场选一条参考镜头</li><li>先对曝光</li><li>再对白平衡</li><li>再对肤色</li><li>再看黑位</li><li>再看高光</li><li>混合光保留环境颜色</li><li>LUT 放在一级之后</li><li>用示波器检查</li><li>整场连续回放</li></ul><p>一级校正的目标不是“好看”，是“看不出镜头之间的接缝”。</p>
### 只剩五分钟时
<ul><li>每场选一条参考镜头</li><li>先对曝光</li><li>再对白平衡</li><li>再对肤色</li><li>看黑位和高光</li><li>LUT 放在一级之后</li></ul><p>一级校正做对了，后面的风格才有地基；地基歪了，越调越假。先让一场戏里的脸看起来是同一个人，再谈风格。这场戏的脸，要像同一个人，不是两个色温的人。</p>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-post-vsdc-video-cropping" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-vsdc-video-cropping-400.webp 640w, /assets/media/derived/photo-post-vsdc-video-cropping-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-vsdc-video-cropping-800.webp" alt="一级校正：曝光与白平衡 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：一级校正：曝光与白平衡。 <span class="media-credit">摄影：Fever Dream · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-production-studio-rack-4039601190" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-rack-4039601190-400.webp 640w, /assets/media/derived/photo-post-production-studio-rack-4039601190-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-rack-4039601190-800.webp" alt="一级校正：曝光与白平衡 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：一级校正：曝光与白平衡。 <span class="media-credit">摄影：Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [场与场之间：用动作接，不用字幕](https://story.tvcn.org/article/scene-transition-writing/)，下游读 [Log 与曝光：波形、假色、ND](https://shoot.tvcn.org/article/deep-log-exposure/)，横向读 [LUT：起点不是终点](https://post.tvcn.org/article/lut/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「先把所有镜头拉回同一条起跑线」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->



---
id: post.editing.versioning
site: post
type: article
lang: zh
route_role: core
translation_key: post.editing.versioning
translation_status: source
title: 版本管理：别用“final 真的 final”
summary: 版本管理用日期、平台、时长和改动原因命名，别用“final 真的 final”。
slug: versioning
aliases:
- versioning
canonical_site: post
canonical_path: /article/versioning/
status: published
diagram: /images/diagrams/zh/versioning.svg
diagram_alt: 版本管理：别用“final 真的 final”的结构示意图。
diagram_caption: 看“文件名用日期_平台_时长_v3，例如 20261122_web_60s_v3”和“改动写进版本表：改了什么、为什么、谁批准”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.vfx-composite, post.delivery.archive, shoot.camera.composition]
depth: deep
deep_minutes: 5
source_kind: sourced
sources:
- S34
- S60
- S30

content_type: practical-guide
formats: []
stages: ["delivery"]
---
<p>文件名用 v001、v002，不用“最终”“最终2”。每次输出写一行变更：改了哪一场、哪个镜头、为什么。没有变更说明，版本号只是数字。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="versioning-core">
  <img src="/images/diagrams/zh/versioning.svg" alt="版本管理：别用“final 真的 final”的结构示意图。">
  <figcaption>看“文件名用日期_平台_时长_v3，例如 20261122_web_60s_v3”和“改动写进版本表：改了什么、为什么、谁批准”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-asset-management-core">
  <img src="/images/diagrams/zh/deep-asset-management.svg" width="1280" height="720" alt="版本管理：别用“final 真的 final”与资产管理：结构、代理、版本的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-asset-management/">资产管理：结构、代理、版本</a>：看结构、代理、版本三层怎么分；再回本页核自己的文件名有没有日期、平台、时长和改动原因，只写 final 不算。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>版本管理用日期、平台、时长和改动原因命名，别用“final 真的 final”。</strong></p>

## 版本号只增不减，说明写“改了什么”

<p>只保留当前版和上一版在工作目录，旧版归档；交付时明确哪一版是母版，避免客户打开错文件。</p>

## 适用范围与边界

<p>版本不是越多越好。每次改一个目的，改完立刻命名；一天出十个版本，等于没有版本。</p>
<ul><li>别用“最新版”当文件名；三个月后没人知道它最新在哪</li></ul>

## 操作步骤

<ol><li>第一次输出就命名 20261122_web_60s_v1，不用“最终”。</li><li>每次改动只做 1 个目的，改完立即输出下一版。</li><li>版本表写 3 行：改了什么、为什么、谁批准。</li><li>工作目录只留 v3 与 v2，v1 移进归档。</li><li>随机抽 v1 与 v3 各 1 份，说出 3 处差别。</li><li>交付时明确 v3 是母版，附 1 份版本表。</li></ol>

## 常见错误

<p>若「文件名包含日期、平台、时长和版本号，能直接排序」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 失败与修复

<ul><li><strong>final 真的 final：</strong>文件名只剩情绪，3 个月后没人知道哪个最新；改成日期_平台_时长_v3。</li><li><strong>只写“优化”：</strong>3 行版本表都回答不了为什么改，批准人 0 个；每行写清改了什么、为什么、谁批准。</li><li><strong>所有版本都在工作目录：</strong>v1、v2、v3 并列，客户打开错文件；工作目录只留 2 版，v1 归档。</li></ul>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 文件名包含日期、平台、时长和版本号，能直接排序。 | 通过/不通过，记日期 |
| 检查 2 | 版本表能查出每次改动的原因和批准人。 | 通过/不通过，记日期 |
| 检查 3 | 随机拿一个旧版，能说出它和当前版的差别。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/versioning-record.zh.md" download>下载versioning工作记录模板（Markdown）</a>

## 深读
<p><strong>约 5 分钟。</strong> 版本管理不是多存几个文件，是让三个月后还知道哪个能交、哪个只是草稿。</p>
### 命名先定规则
<p>项目名_日期_版本_状态：tvcn_20261121_v03_review。不要用 final、final2、真的final，这些词最后都会说谎。</p><p>同一天多个版本用字母，v03a、v03b，别覆盖。覆盖之后，客户说的“上一版”就永远找不回来。</p>
### 锁定和变更
<p>画面锁定后，任何改动进变更表：谁要、改什么、影响哪些镜头。口头改动到了后期，往往变成三倍工作量。</p><p>客户确认写进邮件或文档，不要只口头。确认记录不是不信任，是让所有人对同一版负责。</p>
### 交付包
<p>交付包含母版、无字幕版、字幕、封面、工程归档。少一样，下次就要重做；重做的成本永远比归档高。</p><p>归档前打开一次工程，确认素材没有离线。文件在，链接断了，等于没存。</p>
### 变更表怎么写
<p>五列：日期、提出人、内容、影响镜头、完成状态。每条一行，不写散文。</p><p>变更表放在项目根目录，所有人看同一份。微信里的“改一下”不算记录。</p>
### 归档的目录
<p>归档分素材、工程、输出、文档。每类一个文件夹，不嵌套超过三层。</p><p>根目录放一个 README，写软件版本、插件、恢复步骤。三个月后你会需要它。</p>
### 交付前，版本十项检查
<ul><li>文件名含项目、日期、版本、状态</li><li>禁止 final 和 final2</li><li>同一天版本用字母</li><li>画面已锁定</li><li>变更写进变更表</li><li>客户确认留文字</li><li>交付包有清单</li><li>母版、无字幕、字幕齐全</li><li>工程已归档</li><li>归档前打开检查素材</li></ul><p>版本管理做到位，交付就不是碰运气，是打开对的文件夹。</p>
### 只剩五分钟时
<ul><li>文件名写项目、日期、版本、状态</li><li>禁止 final 和 final2</li><li>画面锁定再交付</li><li>变更写进变更表</li><li>交付包有清单</li><li>归档前打开检查</li></ul><p>版本管理不是为了好看，是为了让“上一版”真的找得到。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-recording-sound-am-1965-78-20-6" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-400.webp 640w, /assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-6-800.webp" alt="版本管理：别用“final 真的 final” 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：版本管理：别用“final 真的 final”。 <span class="media-credit">摄影：Metropolitan Phonograph Co. · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-production-of-a-post-house-met-dp879410" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-400.webp 640w, /assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879410-800.webp" alt="版本管理：别用“final 真的 final” 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="870" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：版本管理：别用“final 真的 final”。 <span class="media-credit">摄影：Thomas Rowlandson · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S34] [Adobe：Premiere Pro 官方指南](https://helpx.adobe.com/premiere-pro/user-guide.html) — 2026-11-26 访问。用于核对「版本号只增不减，说明写“改了什么”」一节的术语/方法/规则（Premiere Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple：Final Cut Pro 官方指南](https://support.apple.com/guide/final-cut-pro/welcome/mac) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Final Cut Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->

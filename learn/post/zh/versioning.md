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
  <figcaption>对照<a href="https://post.tvcn.org/article/deep-asset-management/">资产管理：结构、代理、版本</a>：看结构、代理、版本三层怎么分；再回本页核自己的文件名有没有日期、平台、时长和改动原因，只写 final 不算。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：只保留当前版和上一版在工作目录，旧版归档

结论：版本管理用日期、平台、时长和改动原因命名，别用“final 真的 final”。

<p><strong>版本号只增不减，说明写“改了什么”</strong></p>
<p>只保留当前版和上一版在工作目录，旧版归档；交付时明确哪一版是母版，避免客户打开错文件。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：文件名用日期_平台_时长_v3，改动写进版本表：改了什么、为什么、谁批准 | 版本不是越多越好。每次改一个目的，改完立刻命名；一天出十个版本，等于没有版本 |
| 现场条件 | 现场做法：文件名用日期_平台_时长_v3，例如 20261122_web_60s_v3 | 别用“最新版”当文件名；三个月后没人知道它最新在哪 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>版本不是越多越好。每次改一个目的，改完立刻命名；一天出十个版本，等于没有版本。</p>

## 怎么做

<p>工作目录里同时躺着 v1、v2、v3 和“最新版”，3 个月后没人说得清哪一版是母版。版本管理先写清日期_平台_时长_v3 这样的 4 个字段，每次改动写 1 行原因，工作目录只留当前版和上一版。</p>

<ol><li>第一次输出就命名 20261122_web_60s_v1，不用“最终”。</li><li>每次改动只做 1 个目的，改完立即输出下一版。</li><li>版本表写 3 行：改了什么、为什么、谁批准。</li><li>工作目录只留 v3 与 v2，v1 移进归档。</li><li>随机抽 v1 与 v3 各 1 份，说出 3 处差别。</li><li>交付时明确 v3 是母版，附 1 份版本表。</li></ol>

## 完整例子

条件：一段 60 秒 web 片输出 v1、v2、v3 共 3 版、3 行改动表、工作目录只留 v3 与 v2、v1 归档的复合演练，不是客户案例。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 第一次输出就命名 20261122_web_60s_v1，不用“最终” | 1 个文件名含日期、平台、时长、版本 4 个字段 |
| 2 | 每次改动只做 1 个目的，改完立即输出下一版 | 3 次输出对应 3 个目的，0 次“顺手再改” |
| 3 | 版本表写 3 行：改了什么、为什么、谁批准 | 3 行都能回答 3 个问题，0 行只写“优化” |
| 4 | 工作目录只留 v3 与 v2，v1 移进归档 | 2 个当前文件 + 1 个归档，0 个“最新版”文件名 |
| 5 | 随机抽 v1 与 v3 各 1 份，说出 3 处差别 | 3 处差别都能从版本表查到，0 处靠记忆 |
| 6 | 交付时明确 v3 是母版，附 1 份版本表 | 1 个母版、1 张表，客户 0 次打开错文件 |

失败对照：第 4 步若把 v1、v2、v3 都留在工作目录并叫“最新版”，3 个月后 0 人能判断哪版是母版；只留 v3 与 v2，v1 归档，交付包附 1 张 3 行版本表。

最终决定：文件名 4 个字段、版本表 3 行、2 个当前文件 + 1 份归档、客户 0 次打开错文件，4 条都过才算版本清楚；一天出 10 版没写原因，等于 0 版。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 60、3、3、1、20261122、6 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 版本不是越多越好。每次改一个目的，改完立刻命名 | 文件名用日期_平台_时长_v3 | 改动写进版本表：改了什么、为什么、谁批准。 | 文件名包含日期、平台、时长和版本号，能直接排序。 |
| 别用“最新版”当文件名；三个月后没人知道它最新在哪。 | 只保留一个当前交付版，旧版进归档，别靠记忆。 | 只做到“文件名包含日期、平台、时长和版本号 | 版本表能查出每次改动的原因和批准人。 |
| 版本管理用日期、平台、时长和改动原因命名 | 只保留当前版和上一版在工作目录，旧版归档 | 别用“最新版”当文件名；三个月后没人知道它最新在哪。 | 随机拿一个旧版，能说出它和当前版的差别。 |

## 失败与修复

<ul><li><strong>final 真的 final：</strong>文件名只剩情绪，3 个月后没人知道哪个最新；改成日期_平台_时长_v3。</li><li><strong>只写“优化”：</strong>3 行版本表都回答不了为什么改，批准人 0 个；每行写清改了什么、为什么、谁批准。</li><li><strong>所有版本都在工作目录：</strong>v1、v2、v3 并列，客户打开错文件；工作目录只留 2 版，v1 归档。</li></ul>

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 文件名包含日期、平台、时长和版本号，能直接排序。</li><li><strong>2.</strong> 版本表能查出每次改动的原因和批准人。</li><li><strong>3.</strong> 随机拿一个旧版，能说出它和当前版的差别。</li></ul>

<ul><li>文件名包含日期、平台、时长和版本号，能直接排序。</li><li>版本表能查出每次改动的原因和批准人。</li><li>随机拿一个旧版，能说出它和当前版的差别。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“文件名用日期_平台_时长_v3，例如 20261122_web_60s_v3”；记下一个时间码和一处差异，再决定是否保留。</p>

## 可复用产出

<a href="../../assets/templates/versioning-record.zh.md" download>下载versioning工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。

<!-- DEEP_DIVE_START -->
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
上游读 [制片与项目管理](https://tvcn.org/article/path-producing/)，下游读 [资产交接：命名、版本、缓存](https://animation.tvcn.org/article/asset-handoff/)，横向读 [粗剪：先让片子成立](https://post.tvcn.org/article/rough-cut/)。

## 参考与延伸阅读

- [S34] [Adobe：Premiere Pro 官方指南](https://helpx.adobe.com/premiere-pro/user-guide.html) — 2026-11-26 访问。用于核对「版本号只增不减，说明写“改了什么”」一节的术语/方法/规则（Premiere Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple：Final Cut Pro 官方指南](https://support.apple.com/guide/final-cut-pro/welcome/mac) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Final Cut Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->



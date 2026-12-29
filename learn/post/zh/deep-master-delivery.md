---
id: post.deep.deep-master-delivery
site: post
type: article
lang: zh
route_role: core
translation_key: post.deep.deep-master-delivery
translation_status: source
title: 母版交付：Master、QC、平台
summary: 交付不是导出一个文件；母版、QC 和平台规格要一次对齐，否则上线后还要返工。
slug: deep-master-delivery
aliases:
- deep-master-delivery
canonical_site: post
canonical_path: /article/deep-master-delivery/
status: published
diagram: /images/diagrams/zh/deep-master-delivery.svg
diagram_alt: '母版交付：Master、QC、平台 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「母版：交付前定一个唯一版本」向右看：先用「母版是最高质量格式，文件名明确写 master」定输入，再用「所有平台版都能追溯到同一个母版，没有反向覆盖」做动作，最后用「母版在干净机器上能打开、播放和回套项目」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.deep.deep-sound-mix, post.deep.deep-subtitle-delivery, shoot.camera.axis-line]
sources:
- S28
- S29
- S13
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["finish"]
---
<p>交付不是导出一个文件；母版、QC 和平台规格要一次对齐，否则上线后还要返工。 本页把「母版：交付前定一个唯一版本」「技术检查：黑帧、静帧、断音」「平台多版本交付：一版母版，多版安全区」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-master-delivery-core">
  <img src="/images/diagrams/zh/deep-master-delivery.svg" width="1280" height="720" alt="母版交付：Master、QC、平台 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「母版：交付前定一个唯一版本」向右看：先用「母版是最高质量格式，文件名明确写 master」定输入，再用「所有平台版都能追溯到同一个母版，没有反向覆盖」做动作，最后用「母版在干净机器上能打开、播放和回套项目」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-delivery-risk-core">
  <img src="/images/diagrams/zh/deep-delivery-risk.svg" width="1280" height="720" alt="母版交付：Master、QC、平台与交付风险：从母版到客户回执的对照示意图。">
  <figcaption>对照<a href="https://tvcn.org/article/deep-delivery-risk/">交付风险：从母版到客户回执</a>：看“交付链的四段 结构图：看各步之间的顺序与判断点 母版：唯一、锁死 规格：平台与客户各一版 派生：文件名带版本 回执：谁确认、确认”，再回本页核“交付不是导出一个文件”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>根目录只有 1 个 master 加日期版本的文件；每个平台版都能指回同一母版，修改只发生在副本；母版在干净机器上能打开、播放、回套项目三项都过。</strong></p>
<p>在一次工作会话里把母版、技术检查和平台多版本接成闭环，交出一张写有 master 文件名、追溯表和干净机器三项测试的记录。</p>

## 适用范围与边界

<ul><li>别用“最新版”当文件名；交付要能追溯</li><li>16:9 转 9:16 直接中心裁，产品被裁掉、字幕压手。</li><li>补救是从母版重新构图；拍摄时留竖版中景，后期才有东西可裁。</li></ul>

## 操作步骤

<ol><li>文件名写 master 加日期和版本，根目录只留 1 个。</li><li>用校准监视器与耳机标出黑帧、静帧、断音各 1 处时间码。</li><li>从母版按安全区重新构图 9:16，不做中心裁。</li><li>平台版从母版导出，填 1 张追溯表。</li><li>检查字幕不出画与左右声道 2 项。</li><li>在干净机器做打开、播放、回套 3 项测试。</li></ol>

## 完整例子

这一段是围绕“母版交付：Master、QC、平台”的模拟练习，条件为课堂假设，不代表真实委托、实测结果或成功率。根目录 1 个母版，2 个平台版，9:16 从母版重裁 1 次，干净机器做 3 项测试。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 文件名写 master 加日期与版本，根目录只留 1 个 | 按名字找到唯一母版，旧版 2 个已归档 |
| 2 | 校准监视器与耳机标出黑帧/静帧/断音各 1 处时间码 | 3 类问题各有时间码并修掉，笔记本喇叭 0 次作依据 |
| 3 | 从母版按安全区重裁 9:16，不中心裁 1 次 | 产品在安全区内，字幕 0 处压手 |
| 4 | 2 个平台版从母版导出并填 1 张追溯表 | 每版指回同 1 母版，母版 0 次被覆盖 |
| 5 | 检查字幕不出画与左右声道 2 项 | 2 项在校准监视器与耳机上可核对 |
| 6 | 干净机器做打开、播放、回套 3 项测试 | 0 条脱机媒体，0 个黑帧静帧断音 |

失败对照：第 3 步若中心裁后只剩半个产品，回到母版按安全区重裁 1 版，再用竖版中景复核 1 次。不要用平台版反向覆盖母版，那样 2 个平台版就指不回同一来源。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 交付找不到指定母版 | 用“最新版”当文件名 | 改成 master 加日期版本 |
| 竖版只剩半个产品 | 中心裁代替重新构图 | 从母版按安全区重裁 |
| 母版被平台版覆盖 | 修改直接发生在母版上 | 平台版只从副本导出 |
| 换机器打开失败 | 母版未做干净机器验证 | 打开、播放、回套三项重测 |

## 验收清单

- [ ] 文件名含 master、日期与版本，根目录只有 1 个
- [ ] 黑帧、静帧、断音各 1 处时间码已标出并修掉
- [ ] 9:16 从母版重裁，产品在安全区内，字幕 0 处压手
- [ ] 2 个平台版都能指回同 1 母版，母版 0 次被覆盖
- [ ] 字幕不出画与左右声道 2 项通过校准设备复查
- [ ] 干净机器打开、播放、回套 3 项通过；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-master-delivery-record.zh.md" download>下载母版交付记录模板（Markdown）</a> 模板包含本页专属字段：master 加日期版本文件名、黑帧/静帧/断音各 1 个时间码、9:16 安全区重裁、2 个平台版追溯表、字幕与声道 2 项、干净机器 3 项测试。每份只记录可观察事实，不用「最新版」这类无法追溯的名称。

<figure class="article-photo" data-media-id="photo-post-the-built-in-flash-of-a-slr-camera-pentax-mz-30-firi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-built-in-flash-of-a-slr-camera-pentax-mz-30-firi-400.webp 640w, /assets/media/derived/photo-post-the-built-in-flash-of-a-slr-camera-pentax-mz-30-firi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-built-in-flash-of-a-slr-camera-pentax-mz-30-firi-800.webp" alt="母版交付：Master、QC、平台 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：母版交付：Master、QC、平台。 <span class="media-credit">摄影：W.carter · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-imaginated-memories-of-meeting-gatsby-before-col" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-before-col-400.webp 640w, /assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-before-col-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-imaginated-memories-of-meeting-gatsby-before-col-800.webp" alt="母版交付：Master、QC、平台 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：母版交付：Master、QC、平台。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->

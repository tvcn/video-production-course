---
id: post.assets.project-structure
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.project-structure
translation_status: source
title: 项目结构：文件夹比软件重要
summary: 项目结构先定文件夹和命名，软件换了还能找到素材。
slug: project-structure
aliases:
- project-structure
canonical_site: post
canonical_path: /article/project-structure/
status: published
diagram: /images/diagrams/zh/project-structure.svg
diagram_alt: 项目结构：文件夹比软件重要的结构示意图。
diagram_caption: 看“根目录建 01_media、02_project、03_exports、04_docs”和“文件名用日期_场次_机位，别用“最终版”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
deep_minutes: 7
depth: deep
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.assets.proxy-cache, post.editing.proxy-workflow, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S60
content_type: practical-guide
formats: []
stages: []
---
<p>项目根下只放三样：01_素材、02_工程、03_交付。素材按日期和场景分，工程按剪辑/调色/声音分，交付按平台和日期分。任何文件都能从路径判断它属于哪一步。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="project-structure-core">
  <img src="/images/diagrams/zh/project-structure.svg" alt="项目结构：文件夹比软件重要的结构示意图。">
  <figcaption>看“根目录建 01_media、02_project、03_exports、04_docs”和“文件名用日期_场次_机位，别用“最终版”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-asset-management-core">
  <img src="/images/diagrams/zh/deep-asset-management.svg" width="1280" height="720" alt="项目结构：文件夹比软件重要与资产管理：结构、代理、版本的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-asset-management/">资产管理：结构、代理、版本</a>：看结构、代理、版本怎么组织文件夹；再回本页核自己的命名在软件换了以后还找不找得到素材，找不到就是结构没定好。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>项目结构先定文件夹和命名，软件换了还能找到素材。</strong></p>

## 先建三层文件夹，再谈命名

<p>文件名用“日期_场景_镜号_版本”，不要用“最终”“修改后”。版本号只增不减，回收站里也能看出先后。</p>

## 适用范围与边界

<p>结构不是给人看的装饰。别人拿到硬盘，能否在五分钟内找到原素材和最新工程，才是验收标准。</p>
<ul><li>别把素材放在桌面；系统重装就没了</li></ul>

## 操作步骤

<ol><li>根目录建 4 个文件夹：01_media、02_project、03_exports、04_docs。</li><li>素材按 2 个日期与 3 个场次分层，文件名用日期_场景_镜号_版本。</li><li>原始设只读，代理放 01_media 下的独立子目录。</li><li>当天做 3 份备份：本地、移动盘、云端各 1 份。</li><li>让第 2 个人在 5 分钟内找出原素材和最新工程。</li><li>换 1 台机器按原路径打开工程。</li></ol>

## 失败与修复

<ul><li><strong>素材放桌面：</strong>系统重装后 0 个路径可用，原素材只剩祈祷；回到 01_media 按日期与场次分层。</li><li><strong>用“最终版”命名：</strong>5 个文件里有 2 个叫最终，3 个月后没人知道哪个最新；改成日期_场景_镜号_版本。</li><li><strong>代理和原始混放：</strong>原始被误改，回套时 0 个文件可追；原始设只读，代理进独立子目录。</li></ul>

## 可复用产出

<a href="../../assets/templates/project-structure-record.zh.md" download>下载项目结构：文件夹比软件重要工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 四个根文件夹存在，媒体、项目、导出、文档各归其位。 | 通过/不通过，记日期 |
| 检查 2 | 文件名包含日期、场次和机位，能直接排序。 | 通过/不通过，记日期 |
| 检查 3 | 换一台机器或换软件后，仍能按路径找到原始素材。 | 通过/不通过，记日期 |

## 深读
<p><strong>约 7 分钟。</strong> 这一节不重复前面的做法，只补三个东西：两种条件、一个反例、一个可复用模型；读完能判断什么时候换做法。</p>
### 条件 A：个人项目
<p>个人项目最容易“桌面即项目”：素材在下载文件夹，工程在桌面，导出在另一个盘。三天后自己都找不到。个人结构不求复杂，只求三件事：一个项目根目录、四个固定子目录、一个版本命名规则。</p><p>四个子目录：01_footage、02_project、03_audio、04_export；所有文件只进这四个，不再新建“新建文件夹”。版本用日期+序号，不用 final。个人项目也要备份，至少一份在另一块盘。</p>
### 条件 B：团队/交接
<p>团队项目的第一原则是“别人能接手”。目录名用英文/数字，不用个人缩写；每个目录放一个 README，写清素材来源、帧率、色彩、代理、时间码、联系人。交接时先交 README，再交工程。</p><p>团队版本要有一个“锁版”目录：所有已通过的版本进 05_lock，其他人只读。不要在锁版上继续改；要改，复制到 06_rev，改完再锁。锁版让“哪一版被批准”有答案。</p>
### 反例：文件夹叫 final
<p>一个项目有 final、final2、final_ok、final_真的、final_交客户。两个月后客户要改一个字，团队打开五个 final，不知道哪个是母版。最后从平台下载了一个压缩版反推。</p><p>修法不是再建一个 final_final，而是用日期+状态：20261126_lock、20261127_rev、20261128_client。日期让顺序可见，状态让责任可见。final 不是版本名，是形容词。</p>
### 可复用模型
<p><strong>根目录 → 四目录 → README → 锁版。</strong> 根目录让项目独立，四目录让文件有家，README 让交接有说明，锁版让批准有答案。四步都在，项目才不会跟着人走。</p><p>每季度做一次“陌生人测试”：让一个没参与的人只靠目录和 README 找到母版、代理和交付文件。找不到，结构还要改。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-flickr-proteusbcn-eurovision-song-contes-2004-istamb" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-flickr-proteusbcn-eurovision-song-contes-2004-istamb-400.webp 640w, /assets/media/derived/photo-post-flickr-proteusbcn-eurovision-song-contes-2004-istamb-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-flickr-proteusbcn-eurovision-song-contes-2004-istamb-800.webp" alt="项目结构：文件夹比软件重要 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：项目结构：文件夹比软件重要。 <span class="media-credit">摄影：Daniel Aragay from Vacarisses, Catalunya · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-a-cinematic-rose-in-two-strip-technicolor" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-a-cinematic-rose-in-two-strip-technicolor-400.webp 640w, /assets/media/derived/photo-post-a-cinematic-rose-in-two-strip-technicolor-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-a-cinematic-rose-in-two-strip-technicolor-800.webp" alt="项目结构：文件夹比软件重要 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="545" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：项目结构：文件夹比软件重要。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「先建三层文件夹，再谈命名」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

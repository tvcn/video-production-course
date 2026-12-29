---
id: shoot.deep.deep-log-exposure
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.deep.deep-log-exposure
translation_status: source
title: Log 与曝光：波形、假色、ND
summary: Log 不是万能；曝光、ND 和假色要一起定，否则后期只剩一张灰片。
slug: deep-log-exposure
aliases:
- deep-log-exposure
canonical_site: shoot
canonical_path: /article/deep-log-exposure/
status: published
diagram: /images/diagrams/zh/deep-log-exposure.svg
diagram_alt: 'Log 与曝光：波形、假色、ND 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「Log 素材：拍的时候想后期」向右看：先用「人脸略高于中灰，暗部没有死黑，高光没有贴顶」定输入，再用「每个场景都拍了色卡，后期能按同一 Transform 还原」做动作，最后用「回放时能说出这张 Log 素材的曝光意图，而不是“先拍了再说”」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [shoot.deep.deep-multicam, shoot.deep.deep-set-safety, post.delivery.archive]
sources:
- S31
- S52
- S53
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Log 不是万能；曝光、ND 和假色要一起定，否则后期只剩一张灰片。 本页把「Log 素材：拍的时候想后期」「伪色：一眼看高光」「ND 滤镜：白天大光圈怎么拍」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DIAGRAM_START -->

## 图解

<figure class="article-diagram" data-media-id="deep-log-exposure-core">
  <img src="/images/diagrams/zh/deep-log-exposure.svg" width="1280" height="720" alt="Log 与曝光：波形、假色、ND 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「Log 素材：拍的时候想后期」向右看：先用「人脸略高于中灰，暗部没有死黑，高光没有贴顶」定输入，再用「每个场景都拍了色卡，后期能按同一 Transform 还原」做动作，最后用「回放时能说出这张 Log 素材的曝光意图，而不是“先拍了再说”」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="exposure-core">
  <img src="/images/diagrams/zh/exposure.svg" width="1280" height="720" alt="Log 与曝光：波形、假色、ND与曝光三角：先把高光保住的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/exposure/">曝光三角：先把高光保住</a>：看“五步曝光流程：锁定帧率与快门，测主体高光和暗部，按景深选光圈，用 ND 或补光控制反差，最后设置 ISO 并回放”，再回本页核“Log 不是万能；曝光、ND 和假色要一起定，否则后期只剩一张灰片”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>输入以「人脸略高于中灰，暗部没有死黑，高光没有贴顶」锁定；动作以「每个场景都拍了色卡，后期能按同一 Transform 还原」检查；交接以「回放时能说出这张 Log 素材的曝光意图，而不是先拍了再说」判定。三项中任何一项不成立，就回到对应单页修那个点，不要拿整条链掩盖它。</strong></p>
<p>用灰卡和波形把 Log 素材的曝光定下来，交出一份后期能按同一 Transform 还原、接手人看得懂意图的记录。</p>

## 适用范围与边界

<ul><li>别把灰片当风格；曝光不对、没有色彩管理，Log 只会更难救</li><li>别把伪色当滤镜；红色是警告，不是风格</li><li>别用 ND 压暗后不回调光圈或快门；可变 ND 也别一拧到最黑</li></ul>

## 操作步骤

<ol><li>用灰卡定曝光，让人脸落在中灰偏上 1 档左右，波形上高光不贴顶、暗部不压到死黑。</li><li>开伪色看高光，把红色当警告：只在最亮处收 1 档，确认窗户和灯泡之外没有大片红色。</li><li>每个场景先拍 1 帧色卡，再拍主体，后期按同一 Transform 还原加倍率一致性。</li><li>白天大光圈加 ND 时记下档位，同步回调光圈或快门，避免加 ND 后整体欠曝。</li><li>用一句话写下曝光意图，附灰卡帧与波形截图，请接手人按记录还原一次。</li></ol>

## 完整例子

为把“Log 与曝光：波形、假色、ND”练成可检查的动作，本页设一个编辑推演场景；它不是真实项目，也不冒充实测结果。人脸以中灰偏上 1 档为基线，最亮处先收 1 档看是否贴顶；每个场景拍 1 帧色卡，加 ND 时档位与曝光三角同步记录。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 灰卡定曝光，人脸落在中灰偏上 1 档，收 1 档看高光 | 波形上人脸在中灰偏上 1 档，高光没贴顶、暗部没死黑 |
| 2 | 开伪色，最亮处收 1 档再看 1 次分布 | 窗户和灯泡之外没有大片红色警告 |
| 3 | 每个场景拍 1 帧色卡再拍 1 张主体 | 后期按同一 Transform 还原，各场色调一致 |
| 4 | 加 ND 记 1 个档位并回调光圈或快门 1 档 | 回放不欠曝，曝光意图仍读得出 |
| 5 | 附灰卡帧、波形截图与 1 句曝光意图，请人还原 1 次 | 两人定出的曝光相差不超过 1 档 |

失败对照：第 1 步若暗部提亮后全是噪点，回到「拍摄时别刻意欠曝、给暗部留信息」这条判据，用灰卡重定让人脸回到中灰偏上 1 档。不要把伪色映射当风格参考去救噪点，那样高光余量会一并丢失。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 灰片暗部提亮后全是噪点 | 拍摄时刻意欠曝，没给暗部留信息 | 用灰卡重定曝光，暗部不压到死黑 |
| 伪色一片红，没有可用高光余量 | 把伪色映射当风格参考，没用来找 clip | 回到波形找最先贴顶的区域，降曝光 |
| 白天大光圈加 ND 后整体偏暗 | 加了 ND 没补回光圈或快门 | 记录 ND 档位并同步修正曝光三角 |
| 后期接手无法判断曝光意图 | 现场没留灰卡帧和曝光记录 | 附灰卡帧、波形截图和一句话曝光意图 |

## 验收清单

- [ ] 人脸略高于中灰，暗部没有死黑，高光没有贴顶
- [ ] 每个场景都拍了色卡，后期能按同一 Transform 还原
- [ ] 回放时能说出这张 Log 素材的曝光意图，而不是先拍了再说
- [ ] 最亮处收 1 档后窗户、灯泡、白墙仍保留层次
- [ ] 人脸落在中灰偏上 1 档，两人还原曝光相差不超过 1 档
- [ ] 每项判据与演练结果都已勾选记录；灰卡帧、波形截图与曝光意图各有存档，失败原因可追溯。

## 可复用产出

<a href="../../assets/templates/deep-log-exposure-record.zh.md" download>下载Log 与曝光：波形、假色、ND记录模板（Markdown）</a> 模板包含本页专属字段：人脸中灰偏上 1 档的波形读数、最亮处收 1 档的伪色变化、每场 1 帧色卡、ND 档位与曝光三角回调、1 句曝光意图。每场复制一份，只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

<figure class="article-photo" data-media-id="photo-shoot-clapper-bridge-110" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-clapper-bridge-110-400.webp 640w, /assets/media/derived/photo-shoot-clapper-bridge-110-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-clapper-bridge-110-800.webp" alt="Log 与曝光：波形、假色、ND 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="862" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Log 与曝光：波形、假色、ND。 <span class="media-credit">摄影：Chris Light · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-macro-home-studio-img-4432" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-macro-home-studio-img-4432-400.webp 640w, /assets/media/derived/photo-shoot-macro-home-studio-img-4432-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-macro-home-studio-img-4432-800.webp" alt="Log 与曝光：波形、假色、ND 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Log 与曝光：波形、假色、ND。 <span class="media-credit">摄影：Rama · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony：FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（FX6 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。

<!-- SOURCES_END -->

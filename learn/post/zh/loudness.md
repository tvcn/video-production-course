---
id: post.sound.loudness
site: post
type: article
lang: zh
route_role: core
translation_key: post.sound.loudness
translation_status: source
title: 响度：平台目标与真峰值
summary: 响度按平台目标交付，真峰值留余量；声音大不等于声音好。
slug: loudness
aliases:
- loudness
canonical_site: post
canonical_path: /article/loudness/
status: published
diagram: /images/diagrams/zh/loudness.svg
diagram_alt: 响度：平台目标与真峰值的结构示意图。
diagram_caption: 看“先混到平台目标，常用 -14 LUFS、真峰值 -1 dB”和“真峰值压到 -1 dB，再留 0.5 到 1 dB 余量”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.color.lut, post.delivery.mastering, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S27
- S35
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere
  Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: ["public-service"]
stages: ["sound", "finish"]
---
<p>先让对白在正常监听下清楚，再把整体响度对到平台目标；不要用拉总音量救对白。导出前看真峰值，给编码留 1–2 dB 余量，避免平台二次压缩削顶。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="loudness-core">
  <img src="/images/diagrams/zh/loudness.svg" alt="响度：平台目标与真峰值的结构示意图。">
  <figcaption>看“先混到平台目标，常用 -14 LUFS、真峰值 -1 dB”和“真峰值压到 -1 dB，再留 0.5 到 1 dB 余量”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="sound-post-core">
  <img src="/images/diagrams/zh/sound-post.svg" width="1280" height="720" alt="响度：平台目标与真峰值与声音后期：终混、母版与接收链路测量的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/sound-post/">声音后期：终混、母版与接收链路测量</a>：看“上方是锁定预混、核对路由声道、制作母版和测量”，再回本页核“响度按平台目标交付，真峰值留余量”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>响度按平台目标交付，真峰值留余量；声音大不等于声音好。</strong></p>

## 对白优先，响度按平台，真峰值留余量

<p>不同平台目标不同，交付前查当前规格；同一母版投多个平台时，分别导出版本，不要一版通投。</p>

## 适用范围与边界

<p>响度不是越响越好。把音乐拉满、对白靠字幕，短期刺激，长期没人愿意听完。对白听不清时，先回混音，不要只加总增益。</p>
<ul><li>别把响度当竞争力；压限器压扁了，对白会更累</li></ul>

## 操作步骤

<ol><li>按平台目标测 1 次 60 秒混音，目标 −14 LUFS。</li><li>隔 30 秒再测 1 次，记 2 个真峰值。</li><li>真峰值再留 0.5–1 dB 余量，输出 1 版母版。</li><li>抽 2 处对白与 1 处音乐，看短时响度。</li><li>用手机外放放 1 遍，再回到表上读 1 次。</li><li>如果超线，退回对白和动态，不用限幅器硬顶。</li></ol>

## 完整例子

<p>教学假设：60 秒短片混音目标 -14 LUFS。先测一次记读数，隔 30 秒再测并记两个真峰值；留 0.5 到 1 dB 余量输出母版；抽两处对白和一处音乐听短时响度，若对白被压扁就回调压限。</p>

## 失败与修复

<ul><li><strong>硬顶到 0 dBTP：</strong>限幅器把音乐压平，对白跟着发闷；退回混音，把目标放回 −1 dBTP 再留 0.5–1 dB。</li><li><strong>只看平均值：</strong>平均 −14 LUFS 达标，但瞬态冲到 0 dBTP；必须补测 2 次真峰值。</li><li><strong>耳机里调完不测：</strong>耳机与手机外放差 1 个听感，2 处对白在小喇叭里消失；外放复核 1 遍再交付。</li></ul>

## 可复用产出

<a href="../../assets/templates/loudness-record.zh.md" download>下载响度：平台目标与真峰值工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 整片积分响度落在平台目标附近，不是凭耳朵猜。 | 通过/不通过，记日期 |
| 检查 2 | 真峰值不超过 -1 dB，没有连续红区。 | 通过/不通过，记日期 |
| 检查 3 | 对白仍然清楚，音乐和环境没有把动态压死。 | 通过/不通过，记日期 |

## 深读
<p><strong>约 5 分钟。</strong> 响度不是把音量拧大，而是让对白在平台、耳机和外放上都站得住。</p>
### LUFS 不是音量旋钮
<p>LUFS 是整条片的平均响度，不是某一秒的音量。平台常用 -14 到 -16 LUFS，真峰值控制在 -1 dB 左右；具体以平台最新说明为准。</p><p>先让对白站住，再加音乐和环境。音乐一进来就把对白推高，最后整条片会又吵又听不清。</p>
### 检查顺序
<p>先 solo 对白听一遍，加音乐听一遍，加环境再听一遍；然后手机外放、耳机、笔记本各播一次。响度表只告诉你数字，听不懂的句子还是要回剪。</p><p>把最安静的一句和对最吵的一句各记一个时间码，交付前直接跳过去听。两个极端都成立，中间通常不会太差。</p>
### 手机外放是最终考场
<p>把片子放到手机上，音量开到一半，走到两米外听。听不清的句子，不是观众的问题，是混音的问题。</p><p>手机外放会砍掉低频，音乐里的低频越多，对白越糊。先保中频，再谈氛围。</p>
### 音乐和环境声的比例
<p>对白场里，音乐只做底，环境声填房间；没有对白的段落，音乐才可以走到前面。不要用音乐从头铺到尾，观众会累。</p><p>每加一层声音， Solo 一次对白，确认它还站得住。站不住就降新加的那层，不要推对白。</p>
### 交付前，用这十步听一遍
<ul><li>先 solo 对白，确认每句都能听懂</li><li>加音乐再听一遍</li><li>加环境再听一遍</li><li>手机外放，音量一半，站到两米外</li><li>耳机听一遍，注意齿音和爆音</li><li>笔记本外放再听一遍</li><li>记下最安静那句的时间码</li><li>记下最吵那句的时间码</li><li>交付前直接跳到这两个点复查</li><li>确认真峰值没有超过负一</li></ul><p>响度表只能证明数字对，不能证明观众听懂。最后一遍一定要用耳朵，不是眼睛。最后让一个没看过片子的人听一遍，问他哪一句没听清，那通常就是你要修的地方。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-audiovisualstudio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-audiovisualstudio-400.webp 640w, /assets/media/derived/photo-post-audiovisualstudio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-audiovisualstudio-800.webp" alt="响度：平台目标与真峰值 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：响度：平台目标与真峰值。 <span class="media-credit">摄影：Oscar · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-400.webp 640w, /assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-800.webp" alt="响度：平台目标与真峰值 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：响度：平台目标与真峰值。 <span class="media-credit">摄影：Ting Yuet Tsang 08 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「对白优先，响度按平台，真峰值留余量」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

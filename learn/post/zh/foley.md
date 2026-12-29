---
id: post.sound.foley
site: post
type: article
lang: zh
route_role: core
translation_key: post.sound.foley
translation_status: source
title: Foley：脚步、衣服、门把手
summary: Foley 不是配背景音，它把画面里的动作重新做成声音：脚步、衣服、门把手。
slug: foley
aliases:
- foley
canonical_site: post
canonical_path: /article/foley/
status: published
diagram: /images/diagrams/zh/foley.svg
diagram_alt: Foley：脚步、衣服、门把手的结构示意图。
diagram_caption: 看“拍完先录脚步、衣服摩擦、门把手三样”和“静音对画面，确认每一下都落在动作上”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.color.hdr, post.color.hdr-workflow, shoot.camera.composition]
depth: deep
deep_minutes: 6
source_kind: sourced
sources:
- S27
- S35

content_type: practical-guide
formats: []
stages: ["sound"]
---
<p>Foley 的第一关是同步：脚步落地的帧、衣服摩擦的帧、杯子放下的帧。先把动作对上，再加重量和材质；不同步的 Foley 比没有更假。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="foley-core">
  <img src="/images/diagrams/zh/foley.svg" alt="Foley：脚步、衣服、门把手的结构示意图。">
  <figcaption>看“拍完先录脚步、衣服摩擦、门把手三样”和“静音对画面，确认每一下都落在动作上”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="edit-pacing-core">
  <img src="/images/diagrams/zh/edit-pacing.svg" width="1280" height="720" alt="Foley：脚步、衣服、门把手与节奏不是快，是观众什么时候想听下一句的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/edit-pacing/">节奏不是快，是观众什么时候想听下一句</a>：看“每镜按问题、回答和新问题标注”，再回本页核“Foley 不是配背景音，它把画面里的动作重新做成声音：脚步、衣服、门把手”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>Foley 不是配背景音，它把画面里的动作重新做成声音：脚步、衣服、门把手。</strong></p>

## 先对动作，再谈创意

<p>分层做：接触声、运动声、环境声分开录，剪辑时分别调；不要一条音轨包办。</p>

## Foley 三件套：脚、衣、物

<p>Foley 不是“加音效”，是把画面里的动作做出可听的重量。先做脚步，再做衣服摩擦，最后做道具接触；三者分开录，后期才能调。</p>
<ol><li>脚步按地面材质分：木、水泥、地毯；每只脚单独录，不要两只一起。</li><li>衣服摩擦只在动作明显时加，不要全程铺；音量比对白低 12–18dB。</li><li>门把手、杯子、纸张用近场话筒，录干声；不要加混响，混响留给混音。</li></ol>
<p>验收：关掉音乐，只听 Foley 和对白，能判断人物体重和空间材质；听不出，先补脚步。</p>

## 适用范围与边界

<p>Foley 不是“加声音就丰富”。画面没有的动作，不要硬加；观众会感到声画分离。</p>
<ul><li>别用 Foley 填满安静段；动作有声音，安静也有重量</li></ul>

## 操作步骤

<ol><li>静音看 30 秒片段，标出脚步、衣服、门把手 3 类可见动作。</li><li>按木地板、水泥、地毯分开录 3 种脚步，一只脚一只脚录。</li><li>衣服摩擦只跟可见动作，录 2 遍取 1 遍，音量比对白低 12–18 dB。</li><li>门把手和杯子用近场话筒录 1 条干声，不加混响。</li><li>静音对画面 1 遍，再开声对 1 遍。</li><li>混进环境声与对白，抽 2 处对白检查清晰度。</li></ol>

## 完整例子

<p>教学假设：30 秒室内短片段。静音看一遍标出脚步、衣服、门把手；分别录木地板、水泥、地毯脚步；衣服摩擦只跟可见动作，音量比对白低 12 到 18 dB；若安静段被效果声填满，就删掉多余层。</p>

## 失败与修复

<ul><li><strong>衣服铺满全片：</strong>30 秒里每一秒都有摩擦声，对白被中频盖住；只在可见动作上留 1 层，并压低 12–18 dB。</li><li><strong>两只脚一起录：</strong>3 种地面分不出材质，脚步变成一团；一只脚录 1 条，3 种地面各留 1 条。</li><li><strong>给 Foley 加混响：</strong>近场声音变远，动作贴不到画面；用 1 条干声，混响留给最终混音。</li></ul>

## 可复用产出

<a href="../../assets/templates/foley-record.zh.md" download>下载Foley：脚步、衣服、门把手工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 脚步、衣服、门把手三类声音都能对上具体动作。 | 通过/不通过，记日期 |
| 检查 2 | 静音看画面时，每一下都有声，且没有早半帧。 | 通过/不通过，记日期 |
| 检查 3 | 混进对白后，字仍然清楚，Foley 没有抢中频。 | 通过/不通过，记日期 |

## 深读
<p><strong>约 6 分钟。</strong> Foley 不是补脚步声，是让画面有重量。观众听见的往往不是动作，是动作落在什么上面。</p>
### 先铺房间声
<p>每场先录三十秒空房间，把对白的底填平。没有房间声，剪点会像真空，观众会觉得画面在跳。</p><p>房间声要跟场景一致，厨房和卧室不能共用。空间大小、墙面软硬、远处噪声都要对。</p>
### 脚步和衣服
<p>脚步分鞋底、地面、节奏三层。木地板、水泥、地毯声音不同，先看画面再选。</p><p>衣服摩擦用小布块在话筒前揉，别用成品音效硬贴。成品音效一听就是别人的衣服。</p>
### 同步不是对齐一帧
<p>先对动作的起点，再听重心。差两帧，观众觉得轻；差五帧，觉得假。数字对齐不等于感觉对齐。</p><p>录的时候看画面，不要只看波形；Foley 是表演。表演对了，波形自然会跟上。</p>
### Foley 的录法
<p>话筒离声源二十到三十厘米，太近会爆，太远像资料库。</p><p>每一条录三遍：正常、轻、重。剪辑需要重量变化。</p>
### 环境声和 Foley 的分工
<p>环境声铺底，Foley 做点。底太厚，点就听不见；底太薄，点像贴在画面上。</p><p>先铺底，再加点，每加一层 solo 一次。</p>
### Foley 录完，十项检查
<ul><li>先录三十秒房间声</li><li>脚步分鞋底、地面、节奏</li><li>衣服摩擦单独录</li><li>道具声单独录</li><li>录音时看画面表演</li><li>对齐动作起点</li><li>误差控制在两帧内</li><li>不同场景换声底</li><li>不要全用成品音效</li><li>混音前 solo 检查</li></ul><p>Foley 做得好，观众不会注意到声音；做得差，他们会觉得演员在空气里走路。</p>
### 只剩五分钟时
<ul><li>先录房间声</li><li>脚步分鞋底、地面、节奏</li><li>衣服摩擦单独录</li><li>录的时候看画面</li><li>动作起点对齐</li><li>混音前 solo 检查</li></ul><p>Foley 不是音效库，是演员不在场时，身体留下的那点重量。先让脚步落在地上，再让声音变好听。脚步先落地。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-panasonic-hdd-and-dvd-video-recorder-dmr-eh56-edited" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-panasonic-hdd-and-dvd-video-recorder-dmr-eh56-edited-400.webp 640w, /assets/media/derived/photo-post-panasonic-hdd-and-dvd-video-recorder-dmr-eh56-edited-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-panasonic-hdd-and-dvd-video-recorder-dmr-eh56-edited-800.webp" alt="Foley：脚步、衣服、门把手 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="558" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Foley：脚步、衣服、门把手。 <span class="media-credit">摄影：File:Panasonic HDD and DVD video recorder DMR-EH56.jpg: Pittigrilli derivative work: Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-rose-hips-in-two-strip-technicolor" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-rose-hips-in-two-strip-technicolor-400.webp 640w, /assets/media/derived/photo-post-rose-hips-in-two-strip-technicolor-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-rose-hips-in-two-strip-technicolor-800.webp" alt="Foley：脚步、衣服、门把手 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="692" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Foley：脚步、衣服、门把手。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「先对动作，再谈创意」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「Foley 三件套：脚、衣、物」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

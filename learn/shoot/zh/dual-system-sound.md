---
id: shoot.sound.dual-system-sound
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.sound.dual-system-sound
translation_status: source
title: 双系统录音：合板不靠猜
summary: 双系统录音要么拍手合板，要么时间码同步；两样都没有，后期只能猜。
slug: dual-system-sound
aliases:
- dual-system-sound
canonical_site: shoot
canonical_path: /article/dual-system-sound/
status: published
diagram: /images/diagrams/zh/dual-system-sound.svg
diagram_alt: 双系统录音：合板不靠猜的结构示意图。
diagram_caption: 看“开机时拍三次手，让摄影机和录音机都收到”和“让录音机对时间码，或每条结尾报一次场号和镜号”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.camera.exposure, shoot.exposure.false-color, post.color.color]
depth: deep
deep_minutes: 6
sources:
- S27
- S23
source_kind: sourced
content_type: practical-guide
---
<p>相机自带麦克风只做参考，外接录音机录干净对白。开机前拍手或报镜号，让两条文件有共同同步点；不要只靠相机声对齐。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="dual-system-sound-core">
  <img src="/images/diagrams/zh/dual-system-sound.svg" alt="双系统录音：合板不靠猜的结构示意图。">
  <figcaption>看“开机时拍三次手，让摄影机和录音机都收到”和“让录音机对时间码，或每条结尾报一次场号和镜号”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-sound-rig-core">
  <img src="/images/diagrams/zh/deep-sound-rig.svg" width="1280" height="720" alt="双系统录音：合板不靠猜与声音吊杆：双系统、无线、杆操的对照示意图。">
  <figcaption>对照<a href="https://shoot.tvcn.org/article/deep-sound-rig/">声音吊杆：双系统、无线、杆操</a>：看双系统与无线备份怎么同场记录；再回本页核自己的同步方式是拍手还是时间码，两样都没有就只能猜。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：录音机设置 48kHz/24bit，保留原始 WAV

结论：双系统录音要么拍手合板，要么时间码同步；两样都没有，后期只能猜。

<p><strong>双系统先录“参考声”，再录“干净声”</strong></p>
<p>录音机设置 48kHz/24bit，保留原始 WAV；现场不要降噪、不要压缩，后期再做。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：开机时拍三次手，或让录音机对时码。每条结尾报一次场号，后期就不用猜 | 双系统不是“有两份声音”。如果外接麦没戴好、增益不对，干净声也会废；现场必须监听 |
| 现场条件 | 现场做法：开机时拍三次手，让摄影机和录音机都收到 | 别指望后期靠波形自动对齐；没有拍手或时码，漂移会越修越大 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>双系统不是“有两份声音”。如果外接麦没戴好、增益不对，干净声也会废；现场必须监听。</p>

## 怎么做

<p>两份声音不等于同步。录音机设 48 kHz / 24 bit，开机 jam 1 次时间码、拍 3 次手、结尾报 1 次场号镜号；后期按帧对齐，30 分钟里 3 处唇音抽查都不偏。</p>

<ol><li>录音机设 48 kHz / 24 bit，保留原始 WAV。</li><li>开机前 jam 1 次时间码，摄影机与录音机显示同一帧。</li><li>每条开头拍 3 次手，画面和声音都收到。</li><li>每条结尾报 1 次场号与镜号。</li><li>后期先按拍手帧对齐，再按时间码复核。</li><li>播完 30 分钟整条，中途 3 处抽查唇音。</li></ol>

## 完整例子

条件：2 台摄影机 + 1 台录音机、48 kHz / 24 bit WAV、3 次拍手、时间码差 0 帧、1 条 30 分钟素材抽查 3 处的复合演练，不是客户案例。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 录音机设 48 kHz / 24 bit，保留原始 WAV | 2 个参数正确，0 处现场降噪或压缩 |
| 2 | 开机前 jam 1 次时间码，摄影机与录音机显示同一帧 | 2 台设备时间码差 0 帧 |
| 3 | 每条开头拍 3 次手，画面和声音都收到 | 3 次拍手可听可见，0 条缺标记 |
| 4 | 每条结尾报 1 次场号与镜号 | 2 个编号进音频尾，0 条靠猜 |
| 5 | 后期先按拍手帧对齐，再按时间码复核 | 2 种对齐结果差 ≤ 1 帧 |
| 6 | 播完 30 分钟整条，中途 3 处抽查唇音 | 3 处偏移 0 帧，0 处越走越偏 |

失败对照：第 3 步若跳过拍手又没时间码，30 分钟后波形对齐越修越偏；补拍 3 次拍手并 jam 1 次时间码，重新对齐后再查 3 处。

最终决定：48 kHz / 24 bit、3 次拍手、0 帧时间码差、30 分钟 3 处抽查 0 偏移，4 条都过才算双系统同步成立；外接麦没戴好先现场监听。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 2、1、48、24、3、0 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 双系统不是“有两份声音” | 开机时拍三次手，让摄影机和录音机都收到。 | 让录音机对时间码，或每条结尾报一次场号和镜号。 | 每条素材的开头有三次拍手，画面和声音都能看到。 |
| 别指望后期靠波形自动对齐 | 后期先对拍手帧或时码，再逐条检查声画偏移。 | 只做到“每条素材的开头有三次拍手 | 时间码或场号记录完整，后期能按场次找到对应音频。 |
| 双系统录音要么拍手合板 | 录音机设置 48kHz/24bit，保留原始 WAV | 别指望后期靠波形自动对齐 | 对齐后整条播放，唇音没有越走越偏。 |

## 失败与修复

<ul><li><strong>没有同步标记：</strong>30 分钟后波形越修越偏；补拍 3 次拍手并 jam 1 次时间码。</li><li><strong>现场降噪或压缩：</strong>原始 WAV 被改写，干净声也废；保留 48 kHz / 24 bit 原档。</li><li><strong>只靠录音机：</strong>外接麦没戴好，增益错了也听不出；开机前戴好并监听 1 遍。</li></ul>

## 可复用产出

<a href="../../assets/templates/dual-system-sound-record.zh.md" download>下载双系统录音：合板不靠猜工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 每条素材的开头有三次拍手，画面和声音都能看到。</li><li><strong>2.</strong> 时间码或场号记录完整，后期能按场次找到对应音频。</li><li><strong>3.</strong> 对齐后整条播放，唇音没有越走越偏。</li></ul>

<ul><li>每条素材的开头有三次拍手，画面和声音都能看到。</li><li>时间码或场号记录完整，后期能按场次找到对应音频。</li><li>对齐后整条播放，唇音没有越走越偏。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用同一扇窗拍三条 10 秒，只改“开机时拍三次手，让摄影机和录音机都收到”；比较高光、肤色和背景，选一条能直接剪的。</p>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 6 分钟。</strong> 双系统录音真正的成本不是设备，是合板。合板对了，声音才有意义。</p>
### 合板前先拍三样
<p>每次换场先拍手、拍板、拍摄影机上的时间码；没有时间码就拍手，手要清楚、脆、离麦近。场记板写场次、镜号、条数，别只写日期。</p><p>相机机头麦一定要开，哪怕不能用；它是最后一条救命线，能对嘴型。</p>
### 没有时间码怎么对
<p>先看波形尖峰，再听爆破音，最后看嘴型；三步只差一两帧就够。多机位先对主收音，再把其他机位贴过去。长镜头每十分钟检查一次漂移。</p><p>合完先抽查三条：一条对白、一条动作、一条环境。三条都对，再开始剪；不对就回现场找场记表。</p>
### 时间码不是万能
<p>时间码能省合板时间，但电池、帧率、线材任何一处不对，它就会安静地错。每次换卡、换电池后，重新拍一次板。</p><p>长镜头每十分钟看一次漂移。声音比画面早半帧，观众会觉得演员口型怪；晚半帧，会觉得机器坏。</p>
### 多机位合板顺序
<p>先对主收音，再把 A 机贴上去，最后贴 B 机和 C 机。不要同时对三台，否则错了不知道从哪改。</p><p>合完给每条轨改名：场次_镜号_机位_条数。剪辑打开就能用，不用再猜“Audio 3”是哪台。</p>
### 双系统开机前，十项确认
<ul><li>换场先拍手，手要清楚、脆、离麦近</li><li>再拍板，板上的字要能读</li><li>再拍摄影机上的时间码</li><li>场记板写场次、镜号、条数</li><li>相机机头麦一定开着</li><li>录音机增益留足余量</li><li>多机位先对主收音</li><li>合板先看波形尖峰</li><li>再听爆破音，最后看嘴型</li><li>长镜头每十分钟检查一次漂移</li></ul><p>合板错了，最好的表演也会变成配音片。现场十秒，后期十小时。合板后随机抽三个转场，各听前后五秒，确认声音没有提前或延后，再继续剪。先听再剪，别一边合板一边剪。</p>
<!-- DEEP_DIVE_END -->





<figure class="article-photo" data-media-id="photo-shoot-philipp-humm-on-the-last-faust-set" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-400.webp 640w, /assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-philipp-humm-on-the-last-faust-set-800.webp" alt="双系统录音：合板不靠猜 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：双系统录音：合板不靠猜。 <span class="media-credit">摄影：The Humm Collection · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-film-set-in-moscow-20240618-152950" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-400.webp 640w, /assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-film-set-in-moscow-20240618-152950-800.webp" alt="双系统录音：合板不靠猜 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：双系统录音：合板不靠猜。 <span class="media-credit">摄影：Lesless · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [无对白场景：不靠台词讲完一段](https://story.tvcn.org/article/deep-silent-scene/)，下游读 [环境音：同条件录音、切点连续与场景转换](https://post.tvcn.org/article/room-tone/)，横向读 [无线领夹：藏麦与备份](https://shoot.tvcn.org/article/wireless-lav/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「双系统先录“参考声”，再录“干净声”」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->



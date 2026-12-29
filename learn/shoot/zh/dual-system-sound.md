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
formats: []
stages: ["sound", "generation"]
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
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-sound-rig/">声音吊杆：双系统、无线、杆操</a>：看双系统与无线备份怎么同场记录；再回本页核自己的同步方式是拍手还是时间码，两样都没有就只能猜。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>双系统录音要么拍手合板，要么时间码同步；两样都没有，后期只能猜。</strong></p>

## 双系统先录“参考声”，再录“干净声”

<p>录音机设置 48kHz/24bit，保留原始 WAV；现场不要降噪、不要压缩，后期再做。</p>

## 适用范围与边界

<p>双系统不是“有两份声音”。如果外接麦没戴好、增益不对，干净声也会废；现场必须监听。</p>
<ul><li>别指望后期靠波形自动对齐；没有拍手或时码，漂移会越修越大</li></ul>

## 操作步骤

<ol><li>录音机设 48 kHz / 24 bit，保留原始 WAV。</li><li>开机前 jam 1 次时间码，摄影机与录音机显示同一帧。</li><li>每条开头拍 3 次手，画面和声音都收到。</li><li>每条结尾报 1 次场号与镜号。</li><li>后期先按拍手帧对齐，再按时间码复核。</li><li>播完 30 分钟整条，中途 3 处抽查唇音。</li></ol>

## 常见错误

<p>把「每条素材的开头有三次拍手，画面和声音都能看到。」留到最后一刻检查，往往已经晚了。发现不通过就返工，别把问题带进成片；越晚发现，失败的成本越高。</p>

## 完整例子

<p>教学假设：双系统录访谈。录音机设 48kHz/24bit 保留 WAV；开机前 jam 时间码；每条开头拍手 3 次、结尾报场号镜号；后期若波形对不上，就靠拍手或时码对齐，不靠猜。</p>

## 失败与修复

<ul><li><strong>没有同步标记：</strong>30 分钟后波形越修越偏；补拍 3 次拍手并 jam 1 次时间码。</li><li><strong>现场降噪或压缩：</strong>原始 WAV 被改写，干净声也废；保留 48 kHz / 24 bit 原档。</li><li><strong>只靠录音机：</strong>外接麦没戴好，增益错了也听不出；开机前戴好并监听 1 遍。</li></ul>

## 可复用产出

<a href="../../assets/templates/dual-system-sound-record.zh.md" download>下载双系统录音：合板不靠猜工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 每条素材的开头有三次拍手，画面和声音都能看到。 | 通过/不通过，记日期 |
| 检查 2 | 时间码或场号记录完整，后期能按场次找到对应音频。 | 通过/不通过，记日期 |
| 检查 3 | 对齐后整条播放，唇音没有越走越偏。 | 通过/不通过，记日期 |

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
## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「双系统先录“参考声”，再录“干净声”」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->

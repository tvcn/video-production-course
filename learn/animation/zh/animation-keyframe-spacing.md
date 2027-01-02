---
id: animation.article.animation-keyframe-spacing
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.article.animation-keyframe-spacing
translation_status: source
title: "关键帧间距：3 种间距让同一个动作快慢不同"
summary: "二维动画动作快慢不靠加帧数，而靠关键帧间距：等距匀速、中间密两头疏做慢入慢出、中间疏两头密做加速，画 3 版同一动作对照就懂。"
slug: animation-keyframe-spacing
aliases: [animation-keyframe-spacing]
canonical_site: animation
canonical_path: /article/animation-keyframe-spacing/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/zh/cr-animation-keyframe-spacing-zh.svg
diagram_alt: "关键帧间距：3 种间距让同一个动作快慢不同 四步检查示意图"
diagram_caption: "看 3 种间距：等距匀速、中间密慢入慢出、中间疏加速，同一动作 8 张画 3 版。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["kids-storybook", "animation-comic"]
stages: ["storyboard", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="animation-keyframe-spacing-core">
  <img src="/images/diagrams/zh/cr-animation-keyframe-spacing-zh.svg" width="1280" height="720" alt="关键帧间距：3 种间距让同一个动作快慢不同 四步检查示意图">
  <figcaption>看 3 种间距：等距匀速、中间密慢入慢出、中间疏加速，同一动作 8 张画 3 版。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 同样八张画，为什么速度完全不同

新手常把“动作快”理解成“多画几张”，可真正决定快慢的是关键姿势之间留了多少张、每张隔多远。比如拿同一个挥手动作做三次：首尾两张固定，中间放六张，只改这六张的疏密。

第一版等距排，每两张之间隔一样久，手会像被绳子匀速拉着走，没有启动也没有停。第二版把中间四张往动作中段靠，首尾各留两张稀疏的过渡，手先慢慢抬起来，到中间加速掠过，再慢慢收住，这就是慢入慢出。第三版反过来，两端密、中间一张跨很大，手会弹出去，适合挥打、惊讶反应或卡通式夸张。

## 操作步骤：在纸上排一遍

设挥手共 8 张，帧号 1 到 8，第 1 张手在左下，第 8 张在右上：

1. 先固定第 1 张和第 8 张，写下总张数 8，这一步只定起点、终点和时长。
2. 排一版等距：第 2、3、4、5、6、7 张依次落在 1/7、2/7……的位置，每格位移一样，当作速度基线。
3. 排慢入慢出：第 2、3 张靠近起点，第 4、5 张跨过中段，第 6、7 张靠近终点；中间那两张可以占到全程的一半以上。
4. 排加速版：第 2、3 张紧贴起点，第 4、5 张拉开，第 6、7 张贴近终点；也可以把最大的一张放在前半段，做“突然弹出、被拉住”的感觉。
5. 把三版并排播放，请一个没看过你草稿的人指哪版是加速、哪版像慢动作。指不出来，往往不是观众不懂，而是间距差得不够。

三种排法可以直接对照着改：

| 间距方案 | 中间六张怎么放 | 看起来像什么 | 适合的动作 |
| --- | --- | --- | --- |
| 等距 | 每格位移相同，均匀铺开 | 匀速拉动，没有启动也没有停 | 机械移动、传送带、匀速平移 |
| 慢入慢出 | 首尾两张贴近端点，中段两张跨最大步 | 先慢慢起步，中间加速，再慢慢收住 | 挥手、转头、起身、坐下 |
| 加速（两端密） | 开头贴近起点，中段突然拉开，结尾收住 | 突然弹出、被拉住、带一点惊慌 | 挥打、惊吓反应、卡通式夸张 |

## 交片前的检查清单

- [ ] 第 1 张和第 8 张的姿势已经钉死，总张数和帧率也写在旁边。
- [ ] 用同一段 8 张动作并排看过三种间距，观众能一眼分出匀速、慢入慢出和加速。
- [ ] 慢下来的地方位移真的变小了，而不是每格还画得很满。
- [ ] 手腕、手指和肩膀有先后，不是整条手臂平移。
- [ ] 走路或跑步循环单独检查了首尾接缝，没有只盯单程速度。

<a href="../../assets/templates/animation-keyframe-spacing-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 间距和帧率不是一回事

同样这 8 张，放在 12 fps 时间线上是 0.67 秒，放在 24 fps 上是 0.33 秒。改帧率只改变整段动作的总时长，不改变“先慢后快”的内部比例。所以先定总时长和帧率，再调疏密；反过来做，动作不是变快，而是整段被压短。

如果动作需要更细的加速，不必硬挤在 8 张里。加一张 breakdown 放在速度变化最大的地方，比把六张平均分配更有效。走路、跑步这类循环动作还要单独检查首尾接缝，别只盯着单程的速度。想补下一步，可以接着读[预备动作：3 帧反方向让动作更有力](../animation-anticipation-3f/)和[走路循环 12 帧：4 个关键姿势怎么排](../animation-walk-cycle-12/)。

## 三个常见翻车点

**每格都画得很满。** 慢入慢出的那几格如果位移还很大，观众看到的仍是匀速；慢下来的地方要敢于“少动”。

**只有间距变了，姿势没变。** 挥手不是整条手臂平移，手腕、手指和肩膀要有先后。否则间距再对，看起来也像纸片在滑。

**在软件里拉缓动曲线，却不看关键姿势。** 曲线只是帮你分配时间，不能替你决定手在中段应该是伸直还是弯曲。先在纸上排完，再进软件调曲线。

<figure class="article-photo" data-media-id="photo-animation-aktor-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-aktor-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-aktor-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-aktor-motion-capture-800.webp" alt="关键帧间距：3 种间距让同一个动作快慢不同 相关场景与器材的图库示意照片" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：关键帧间距：3 种间距让同一个动作快慢不同。 <span class="media-credit">摄影：Gabriela Cybulska · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->

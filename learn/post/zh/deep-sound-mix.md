---
id: post.deep.deep-sound-mix
site: post
type: article
lang: zh
route_role: core
translation_key: post.deep.deep-sound-mix
translation_status: source
title: 声音混音：对白、响度、拟音
summary: 混音不是把声音调大；对白、响度和拟音要各就各位，观众才不累。
slug: deep-sound-mix
aliases:
- deep-sound-mix
canonical_site: post
canonical_path: /article/deep-sound-mix/
status: published
diagram: /images/diagrams/zh/deep-sound-mix.svg
diagram_alt: '声音混音：对白、响度、拟音 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「声音后期：从对白到终混的顺序」向右看：先用「整片积分响度落在平台目标附近，不是凭耳朵猜」定输入，再用「真峰值不超过 -1 dB，没有连续红区」做动作，最后用「对白仍然清楚，音乐和环境没有把动态压死」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.deep.deep-subtitle-delivery, post.assets.dit-data-handoff, shoot.deep.deep-camera-move]
sources:
- S27
- S35
source_kind: sourced
---
<p>混音不是把声音调大；对白、响度和拟音要各就各位，观众才不累。 本页把「声音后期：从对白到终混的顺序」「响度：平台目标与真峰值」「Foley：脚步、衣服、门把手」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-sound-mix-core">
  <img src="/images/diagrams/zh/deep-sound-mix.svg" width="1280" height="720" alt="声音混音：对白、响度、拟音 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「声音后期：从对白到终混的顺序」向右看：先用「整片积分响度落在平台目标附近，不是凭耳朵猜」定输入，再用「真峰值不超过 -1 dB，没有连续红区」做动作，最后用「对白仍然清楚，音乐和环境没有把动态压死」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/zh/deep-dialogue-edit.svg" width="1280" height="720" alt="声音混音：对白、响度、拟音与对白剪辑：让停顿说话的对照示意图。">
  <figcaption>对照<a href="https://post.tvcn.org/article/deep-dialogue-edit/">对白剪辑：让停顿说话</a>：看“对白剪辑的四拍 结构图：看各步之间的顺序与判断点 信息：这一句给了什么 反应：听的人怎么变 呼吸：停顿放在哪 重叠：谁抢谁的话”，再回本页核“混音不是把声音调大”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：在一次工作会话里把对白、响度测量和 Foley 接成闭环，交出一张写有平台目标、真峰值和对白可懂度的记录。

结论：整片积分响度按平台目标测，不凭耳朵猜；真峰值不超过 −1 dB，没有连续红区；对白仍然清楚，音乐和环境没有把动态压死。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「声音后期：从对白到终混的顺序」的输入 | 对应单页、素材清单与现场记录 | 粗剪就铺满音乐，终混时对白被盖、降完又变平。 |
| 「响度：平台目标与真峰值」的中间结果 | 对应单页、样片或工程文件 | 音乐不是遮羞布。对白不清，先修对白；环境不连续，先补底噪。把音乐留到最后，才有空间做真正的情绪 |
| 「Foley：脚步、衣服、门把手」的交接判据 | 对应单页与第三次复核 | 别把响度当竞争力；压限器压扁了，对白会更累 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做

1. solo 对白听 1 遍，逐句标出听不清的 2 处并修掉。
2. 补连续底噪跨过 1 个切点，只留环境声听 1 遍。
3. 用表测积分响度与真峰值各 1 次，只调 1 处增益复测。
4. 加音乐前留 1 处安静，再听 1 遍。
5. 加脚步、衣服、门把手 3 类 Foley，按画面左右摆 1 次。
6. 加环境后再听 1 遍，记录 2 处动态仍在。

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。solo 对白 1 遍，1 个切点补底噪，响度与真峰值各测 1 次，3 类 Foley 按画面摆位。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | solo 对白听 1 遍，标出 2 处听不清并修掉 | 2 处修完不看字幕也能听懂 |
| 2 | 补连续底噪跨过 1 个切点，只留环境声听 1 遍 | 切点前后底噪 0 处断开 |
| 3 | 用表测积分响度与真峰值各 1 次，只调 1 处增益 | 响度接近平台目标，真峰值不超过 −1 dB |
| 4 | 音乐前留 1 处安静，再听 1 遍 | 观众指出音乐进入对应的是哪 1 个动作变化 |
| 5 | 加脚步/衣服/门把手 3 类 Foley，按画面左右摆 1 次 | 观众能指出声音从哪 1 边来 |
| 6 | 加环境后再听 1 遍，记录 2 处动态 | 对白仍清楚，音乐环境没有把动态压死 |

失败对照：第 3 步若真峰值连续红区，回到平台目标按表测积分响度与真峰值，只调 1 处增益再测 1 次。不要在粗剪就铺满音乐，那样对白被盖后再降音乐，动态就平了。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、1、1、3、1、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 粗剪就铺满音乐，终混时对白被盖、降完又变平 | 先修对白清晰度，音乐留到最后 | 只降音乐一版作对照 | 对白不用字幕也能听清 |
| 环境声在切点断掉 | 补连续底噪跨过切点 | 只留环境声试听一遍 | 切点前后底噪不断 |
| 响度靠耳朵猜，真峰值连续爆表 | 用表测积分响度与真峰值 | 只调一处增益复测 | 积分响度接近平台目标，真峰值不超过 -1 dB |
| 音效与画面方向不符 | 按画面左右移动摆位 | 只修一个脚步声 | 观众能指出声音从哪边来 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 音乐盖住对白 | 音乐先于对白定下来 | 先修对白，再加音乐 |
| 切点处环境声消失 | 底噪没有跨切点铺 | 补连续底噪 |
| 响度爆表或片子发闷 | 用耳朵代替测量 | 按平台目标测积分响度和真峰值 |
| 声音方向与画面相反 | 音效摆位没按画面走 | 按左右移动重摆 |

## 验收清单

- [ ] solo 对白 1 遍，2 处听不清已修，不看字幕能听懂
- [ ] 1 个切点前后底噪 0 处断开
- [ ] 积分响度接近平台目标，真峰值不超过 −1 dB
- [ ] 音乐进入前有 1 处安静，观众能指出对应动作
- [ ] 3 类 Foley 按画面左右摆位，方向可指认
- [ ] 加环境后仍保留 2 处动态；失败版与原因各有存档。

## 可复用产出

<a href="../../assets/templates/deep-sound-mix-record.zh.md" download>下载声音终混记录模板（Markdown）</a> 模板包含本页专属字段：solo 对白 2 处修整、1 个切点底噪、平台目标与真峰值 −1 dB 读数、音乐前 1 处安静、脚步/衣服/门把手 3 类 Foley、加环境后的 2 处动态。每份只记录可观察事实，不用「差不多」这类无法测量的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-post-a-studio-camera-g-rlitz-germany-1930-s-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-a-studio-camera-g-rlitz-germany-1930-s-02-400.webp 640w, /assets/media/derived/photo-post-a-studio-camera-g-rlitz-germany-1930-s-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-a-studio-camera-g-rlitz-germany-1930-s-02-800.webp" alt="声音混音：对白、响度、拟音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音混音：对白、响度、拟音。 <span class="media-credit">摄影：Спасимир (Spasimir Pilev) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-active-2-tape-machine-in-studio-2-53720843350" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-active-2-tape-machine-in-studio-2-53720843350-400.webp 640w, /assets/media/derived/photo-post-active-2-tape-machine-in-studio-2-53720843350-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-active-2-tape-machine-in-studio-2-53720843350-800.webp" alt="声音混音：对白、响度、拟音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1106" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音混音：对白、响度、拟音。 <span class="media-credit">摄影：Steve Knight from Halstead, United Kingdom · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [对白潜台词：一个人也能演](https://story.tvcn.org/article/deep-dialogue-subtext/)，下游读 [声音吊杆：双系统、无线、杆操](https://shoot.tvcn.org/article/deep-sound-rig/)，横向读 [色彩管线：管理、一级、LUT](https://post.tvcn.org/article/deep-color-pipeline/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
<!-- SOURCES_END -->

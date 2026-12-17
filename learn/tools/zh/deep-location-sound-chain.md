---
id: tools.deep.deep-location-sound-chain
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.deep.deep-location-sound-chain
translation_status: source
title: 现场声音链：从麦克风到备份
summary: 现场声音不是一支麦克风，而是麦克风、无线、录音机、备份和场记的一条链。
slug: deep-location-sound-chain
aliases:
- deep-location-sound-chain
canonical_site: tools
canonical_path: /article/deep-location-sound-chain/
status: published
diagram: /images/diagrams/zh/deep-location-sound-chain.svg
diagram_alt: '现场声音链：从麦克风到备份 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「录音机：32-bit 浮点」向右看：先用「小声对白峰值在 -12 dB 左右，底噪可听」定输入，再用「故意削波后 32-bit 能恢复可懂度」做动作，最后用「风噪测试证明浮点救不回被风吞掉的对白」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.deep.deep-one-light-kit, tools.deep.deep-post-workstation, shoot.camera.axis-line]
sources:
- S27
- S23
source_kind: sourced
---
<p>现场声音不是一支麦克风，而是麦克风、无线、录音机、备份和场记的一条链。 本页把「录音机：32-bit 浮点」「枪麦：指向性与离轴」「无线领夹系统：频段与备份」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-location-sound-chain-core">
  <img src="/images/diagrams/zh/deep-location-sound-chain.svg" width="1280" height="720" alt="现场声音链：从麦克风到备份 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「录音机：32-bit 浮点」向右看：先用「小声对白峰值在 -12 dB 左右，底噪可听」定输入，再用「故意削波后 32-bit 能恢复可懂度」做动作，最后用「风噪测试证明浮点救不回被风吞掉的对白」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="field-recorder-core">
  <img src="/images/diagrams/zh/field-recorder.svg" width="1280" height="720" alt="现场声音链：从麦克风到备份与录音机：32-bit 浮点的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/field-recorder/">录音机：32-bit 浮点</a>：看录音机的 32 位浮点怎么给整条链留余量；再回本页核自己的麦克风、无线、录音机、备份和场记有没有接成一条链，只升级一支麦克风不算。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论


任务：把录音机、枪麦和无线领夹接成一条现场能用的声音链，交出一份别人能照着搭起来的记录。

结论：输入以「小声对白峰值在 −12 dB 左右，底噪可听」锁定；动作以「故意削波后 32-bit 能恢复可懂度」检查；交接以「风噪测试证明浮点救不回被风吞掉的对白」判定。三项中任何一项不成立，就回到对应单页修那个点，不要拿整条链掩盖它。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「录音机：32-bit 浮点」的输入 | 对应单页、素材清单与现场记录 | 别把 32-bit 当万能保险；风噪和位置错误，它一样救不回来 |
| 「枪麦：指向性与离轴」的中间结果 | 对应单页、样片或工程文件 | 别用后期降噪救远距离枪麦；对白已经被环境盖住了 |
| 「无线领夹系统：频段与备份」的交接判据 | 对应单页与第三次复核 | 别用出厂频段直接开录；现场干扰一撞，整条对白就废 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做


1. 小声说台词，把峰值控制在 −12 dB 左右，回放时底噪可听但不盖过对白。
2. 故意把一条录到削波，回放确认 32-bit 文件仍可懂，与正常那条一起存。
3. 同一句台词在 1 米、2 米、3 米各录一条，回放时指出从哪一米起环境声盖住对白。
4. 室外有风时先戴防风再录一条，和没戴防风那条对比；浮点救不回被风吞掉的字就记下来。
5. 到场扫频 2 分钟选干净频段，连录 2 分钟无断点，同时录一条独立备份轨。
6. 把麦距、防风、频段与备份设置存档，让下一个人按记录搭出同样链路。

## 完整例子


条件：TVCN 编写的演练，不是客户案例或实测。对象是一句重复台词，分别在 1 米、2 米、3 米录制；小声峰值按 −12 dB 设置，到场扫频 2 分钟。这些数字是执行时可调的条件，不是宣称的测量结果。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 小声说台词，把峰值控制在 −12 dB 左右并回放 | 底噪可听但不盖过对白；不达标就先调麦距或增益 |
| 2 | 故意录一条削波，与正常那条一起回放 | 削波那条仍能听懂，作为电平余量的证据存档 |
| 3 | 同一句在 1 米、2 米、3 米各录一条 | 能指出从哪一米起环境声盖住对白；超过 2 米的镜头准备领夹或吊杆 |
| 4 | 有风时戴防风录一条，与未戴防风那条对比 | 浮点没削波但风声仍盖住字，就记为「浮点救不回」 |
| 5 | 扫频 2 分钟选频段，连录 2 分钟，并录一条备份轨 | 选中的频段无断点，备份轨独立可用；出厂频段不直接开录 |
| 6 | 存档麦距、防风、频段与备份设置，请下一个人复现 | 对方按记录搭出同样链路并得到同样的对白 |

失败对照：第 4 步若戴防风后风声仍盖住对白，回到「风噪测试证明浮点救不回被风吞掉的对白」。只调麦向或换领夹其中一个变量，再录同一句；不要因为 32-bit 没有削波就判定这条可用。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3、12、2、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 以为 32-bit 能救，结果风噪和错位置照样救不回 | 先摆好麦克风、戴防风，再谈电平余量 | 先退回「录音机：32-bit 浮点」单页 | 小声对白峰值在 −12 dB 左右，底噪可听但不盖过对白 |
| 枪麦离得太远，对白被环境盖住 | 把枪麦靠近声源、对准嘴，别指望后期降噪 | 缩短到 10 分钟，只验证麦距这一点 | 同一句靠近后清晰，被环境盖住的部分明显减少 |
| 用出厂频段开录，撞上干扰整条废 | 到场扫频 2 分钟，选干净频段并录备份轨 | 干扰严重就换有线或领夹 | 换频段后连录 2 分钟无断点，备份轨独立可用 |
| 交接后对方接不出同样的声音链 | 补齐麦距、防风、频段与备份记录 | 约定同条件复核时间，当场核对一次 | 对方按记录独立搭出同样的链路 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 浮点录的削波救回了，风声却救不回 | 风噪是声学问题，不是电平问题 | 戴防风、调麦向，浮点只当电平余量用 |
| 远距离枪麦的对白被环境吞掉 | 麦距太远，降噪救不回已经盖住的对白 | 靠近声源并对准，必要时换领夹 |
| 出厂频段一开录就全是干扰 | 没到场扫频，撞上拥挤频段 | 扫频 2 分钟换干净频段，并录一条备份轨 |
| 下一个人接不出同样的声音链 | 麦距、防风、频段与备份没记录 | 存档失败样本并补写链路日志，让对方独立复现 |

## 验收清单

- [ ] 小声对白峰值在 -12 dB 左右，底噪可听
- [ ] 故意削波后 32-bit 能恢复可懂度
- [ ] 风噪测试证明浮点救不回被风吞掉的对白
- [ ] 1 米、2 米、3 米各有一条同台词录音
- [ ] 回放能听出超过 2 米后对白被环境盖住
- [ ] 超过 2 米的镜头准备了领夹或吊杆替代
- [ ] 每项判据与演练结果都已勾选记录；麦距、防风、频段与备份记录各有存档，失败原因可追溯。

## 可复用产出


<a href="../../assets/templates/deep-location-sound-chain-record.zh.md" download>下载现场声音链：从麦克风到备份记录模板（Markdown）</a> 模板包含本页专属字段：−12 dB 峰值设定、1/2/3 米同台词录音、削波恢复的可懂度、防风前后对比、2 分钟扫频与 2 分钟连录、备份轨是否独立可用。每场复制一份，只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-tools-data-transfer-switch-video-and-keyboard-8613" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-data-transfer-switch-video-and-keyboard-8613-400.webp 640w, /assets/media/derived/photo-tools-data-transfer-switch-video-and-keyboard-8613-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-data-transfer-switch-video-and-keyboard-8613-800.webp" alt="现场声音链：从麦克风到备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：现场声音链：从麦克风到备份。 <span class="media-credit">摄影：Raimond Spekking · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-f" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-f-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-f-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-f-800.webp" alt="现场声音链：从麦克风到备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：现场声音链：从麦克风到备份。 <span class="media-credit">摄影：Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [现场吵架](https://tvcn.org/article/method-crew-conflict/)，下游读 [声音吊杆：双系统、无线、杆操](https://shoot.tvcn.org/article/deep-sound-rig/)，横向读 [3-2-1 备份：从卡到异地](https://tools.tvcn.org/article/deep-backup-321/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->

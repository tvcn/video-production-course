---
id: tools.tutorial.gimbal-balance
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.gimbal-balance
translation_status: source
title: 稳定器调平：开机前五分钟
summary: 稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。
slug: gimbal-balance

depth: deep
deep_minutes: 8
aliases:
- gimbal-balance
canonical_site: tools
canonical_path: /article/gimbal-balance/
status: published
diagram: /images/diagrams/zh/gimbal-balance.svg
diagram_alt: 稳定器调平：开机前五分钟的结构示意图。
diagram_caption: 看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.handheld-brace, tools.capability.headphone-monitor, shoot.camera.composition]
source_kind: sourced
sources:
- S31
- S52
- S53
- S32
content_type: practical-guide
---
<p>稳定器调平顺序：锁轴、装相机、调前后和左右、看三轴是否都停在任意角度。每次换镜头或加滤镜都要重调；不平衡的电机耗电、发热、抖动。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="gimbal-balance-core">
  <img src="/images/diagrams/zh/gimbal-balance.svg" alt="稳定器调平：开机前五分钟的结构示意图。">
  <figcaption>看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/zh/deep-camera-maintenance.svg" width="1280" height="720" alt="稳定器调平：开机前五分钟与器材维护：开机前、收工后与存放的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/deep-camera-maintenance/">器材维护：开机前、收工后与存放</a>：看“维护的三个时间点 结构图：看各步之间的顺序与判断点 开机前：卡口、传感器、电池 收工后：清洁、散热、归档 存放：防潮、半电、记录”，再回本页核“稳定器调平按三轴依次做，每次锁轴再调下一轴”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：调平后先低速走一圈，听电机有没有异响；再上快速跟随。

结论：稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。

<p><strong>先断电、再调平，最后装镜头</strong></p>
<p>调平后先低速走一圈，听电机有没有异响；再上快速跟随。</p>

<p><strong>调平顺序：先锁轴，再开机</strong></p>
<p>稳定器调平不是“开机自动校准”。先机械调平，再通电；顺序错了，电机会一直顶，画面会抖。</p>
<ol><li>锁住俯仰、横滚、航向三个轴，先调俯仰前后，再调横滚左右，最后调航向。</li><li>每个轴调好后手动倾斜 45°，看相机是否停在原位；不停就继续移重心。</li><li>开机后再做自动校准；换镜头、换电池后重新调平。</li></ol>
<p>验收：关机状态下，任意角度松手，相机都应基本停住；如果一边倒，不要靠电机硬撑。</p>

## 适用条件

<p>调平不能代替步伐。走路上下起伏，稳定器只能救一部分；先练“脚跟先着地、膝盖微屈”的走法。</p>

## 怎么做

<p>锁航向轴调俯仰，锁俯仰调横滚，最后调航向；每次调完轻推，看是否回中。</p>

<ol><li>锁航向轴，调俯仰。</li><li>锁俯仰，调横滚。</li><li>最后调航向，每次调完轻推看是否回中。</li></ol>

## 边界

- 调平解决的是电机负载，不替代步伐；走路起伏大时稳定器只能救一部分。
- 不适用于未关机先通电校准、或没锁轴就调下一轴的操作；超重机身先核对官方载荷再调平。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。1 台稳定器、3 轴锁扣和含镜头、遮光斗、线材的 3 件完整配置；每轴倾斜 45 度停 2 秒测 1 次，通电后听电机 10 秒。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 断电锁住 3 轴，装 3 件完整配置，先调俯仰前后 | 放手后俯仰停住，0 轴自行摆动 |
| 2 | 锁俯仰调横滚左右，再把横滚倾斜 45 度停 2 秒 | 横滚回到同一位置，2 次检查 0 处偏移 |
| 3 | 锁横滚调航向，再逐轴轻推 1 次并记录停点 | 3 轴都能回中，0 轴持续偏 |
| 4 | 通电做 1 次自动校准，听电机 10 秒 | 10 秒内 0 次持续嗡鸣，只有微调声 |
| 5 | 换镜头或电池后重调 3 轴 1 次，低速走 5 米回放 | 5 米回放中 0 处抖动、0 次异响 |

失败对照：第 4 步若电机持续嗡鸣，说明第 3 步还有 1 轴没调平；关机重调该轴 1 次，别把自动校准重复做 2 次——电机一直顶会发热耗电。

最终决定：3 轴各在 45 度松手停住、开机 10 秒无持续嗡鸣，2 条都过才算调平完成。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、3、3、45、2、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 调平不能代替步伐。走路上下起伏，稳定器只能救一部分 | 锁航向轴，调俯仰。 | 锁俯仰，调横滚。 | 按航向、俯仰、横滚的顺序逐轴锁紧调整。 |
| 别三轴一起松着调；一松全动，永远调不平。 | 最后调航向，每次调完轻推看是否回中。 | 只做到“按航向、俯仰、横滚的顺序逐轴锁紧调整”的形式 | 每轴调完轻推都能回中，不持续偏。 |
| 稳定器调平按三轴依次做 | 调平后先低速走一圈，听电机有没有异响；再上快速跟随。 | 别三轴一起松着调；一松全动，永远调不平。 | 开机前完成调平，电机没有持续修正声。 |

## 失败与修复

<p>别三轴一起松着调；一松全动，永远调不平。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“按航向、俯仰、横滚的顺序逐轴锁紧调整”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“每轴调完轻推都能回中，不持续偏”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别三轴一起松着调；一松全动，永远调不平。</li></ul>

## 可复用产出

<a href="../../assets/templates/gimbal-balance-record.zh.md" download>下载稳定器调平：开机前五分钟工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 按航向、俯仰、横滚的顺序逐轴锁紧调整。</li><li><strong>2.</strong> 每轴调完轻推都能回中，不持续偏。</li><li><strong>3.</strong> 开机前完成调平，电机没有持续修正声。</li></ul>

<ul><li>按航向、俯仰、横滚的顺序逐轴锁紧调整。</li><li>每轴调完轻推都能回中，不持续偏。</li><li>开机前完成调平，电机没有持续修正声。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“锁航向轴，调俯仰”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- DEEP_DIVE_START -->
<section class="editorial-depth">
<h2>深读：调平不是“水平”，是重心</h2>
<p><strong>约 6 分钟。</strong> 稳定器的三轴电机只负责抵消晃动，不负责托住相机。调平的目标是让相机在断电、手松开时不会往任何方向倒；只要重心偏了，电机就会一直用力，画面开始抖、发热、掉电。</p>
<h2>三个轴，三个重心</h2>
<p><strong>俯仰轴：</strong>前后配平。镜头越重、越往前伸，相机越容易低头；先把快装板前后移到“松手不点头”的位置。</p>
<p><strong>横滚轴：</strong>左右配平。电池、监视器、跟焦器都会改变左右重心；不要只调一边，松手看它是否水平漂移。</p>
<p><strong>航向轴：</strong>上下配平。云台臂的高度决定它是不是“顶得住的倒立摆”；太低会头重，太高会头轻。</p>
<h2>两种条件，两种做法</h2>
<p><strong>轻机身 + 小镜头（<1.5 kg）：</strong>先调俯仰，再调横滚，最后调航向；电机力度从低往高加，不要一上来拉满。</p>
<p><strong>重机身 + 长镜头（>2.5 kg）：</strong>先确认云台承重上限，再给镜头加支撑；调平后必须做 30 秒断电测试，看它会不会缓慢倾倒。</p>
<h2>失败对照</h2>
<table class="spec-table col-3"><thead><tr><th>失败</th><th>为什么会发生</th><th>先改哪一步</th></tr></thead><tbody><tr><td>调平后仍然抖</td><td>电机力度太低，或重心没真的归零</td><td>松手看漂移方向，再回头调对应轴</td></tr><tr><td>开机就发热</td><td>重心偏，电机持续对抗重力</td><td>先断电调平，再开机</td></tr><tr><td>俯仰点头</td><td>镜头前伸，快装板太靠后</td><td>快装板前移 5–10 mm，重新锁紧</td></tr><tr><td>航向漂移</td><td>云台臂高度不对，或线材拉扯</td><td>调臂高，理线，再做 360° 旋转测试</td></tr></tbody></table>
<h2>十项验收</h2>
<ol><li>断电后，相机在俯仰、横滚、航向三个方向都不倒。</li><li>松手 3 秒，画面不向任何一侧漂移。</li><li>快装板锁紧，镜头支撑到位。</li><li>电池、监视器、线材都已装上后再调平。</li><li>电机力度从低档开始，没有一开机就顶死。</li><li>做 360° 航向旋转，线材不扯、不卡。</li><li>连续拍 30 秒，手不用扶，画面没有低频摆动。</li><li>换镜头后重新调平，不沿用上一支的参数。</li><li>知道承重上限，不拿它托超过标称的机器。</li><li>收工前把电机力度归零，避免运输中发热。</li></ol>
<h2>替代方案</h2>
<p>如果调平后仍然抖，不要继续加电机力度。先换更轻的镜头、加配重或改用肩托；如果现场只能手持，关掉稳定器比“半吊子稳定”更可靠。稳定器不是许可，它只解决它那一类晃动。</p>
</section>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-tools-lens-camera-industar-26-m" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lens-camera-industar-26-m-400.webp 640w, /assets/media/derived/photo-tools-lens-camera-industar-26-m-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lens-camera-industar-26-m-800.webp" alt="稳定器调平：开机前五分钟 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1047" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：稳定器调平：开机前五分钟。 <span class="media-credit">摄影：Dmitry Makeev · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-rode-wireless-go-ii-microphone" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-400.webp 640w, /assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-rode-wireless-go-ii-microphone-800.webp" alt="稳定器调平：开机前五分钟 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：稳定器调平：开机前五分钟。 <span class="media-credit">摄影：-stk · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [纪录案例：不可重来的九十分钟](https://tvcn.org/article/case-documentary-composite/)，下游读 [稳定器：走路的节奏](https://shoot.tvcn.org/article/stabilizer/)，横向读 [开机曝光检查：波形、斑马、假色](https://tools.tvcn.org/article/exposure-check/)。

## 参考与延伸阅读

- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对「先断电、再调平，最后装镜头」一节的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对「调平顺序：先锁轴，再开机」一节的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony：FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（FX6 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）

<!-- SOURCES_END -->



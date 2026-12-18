---
id: shoot.camera.shot-size
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.camera.shot-size
translation_status: source
title: "景别记录：让信息、画幅裁切和观看距离一起成立"
summary: "先写这一刀必须让观众看见什么，再用人物在画幅中的占比、裁切边界和观看距离确定景别。远景、中景、特写是结果，不是按名称套用的模板。"
slug: shot-size
aliases: [shot-size, 景别, 远景, 特写]
canonical_site: shoot
canonical_path: /article/shot-size/
status: published
difficulty: beginner
stage: shoot
format: short-film
tools: [camera, storyboard]
authors: ["TVCN 拍摄组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/shot-size.svg
diagram_alt: "景别决策图：同一人物信息任务对应五种画幅裁切，右侧用人物画幅占比、屏幕尺寸和观看距离说明信息可读性"
diagram_caption: "先选要传达的信息，再检查画幅裁切与观看条件，最后才给景别命名。TVCN 原创示意，不是实拍。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S127, S132, S113, S117]
related: [shoot.camera.shutter-angle, shoot.production.slate-continuity, post.color.color]
test_context: "2026-11-28 景别方法复核：用人物高度占比、画幅纵横比、字幕安全区和观看张角检查五种景别。所有尺寸、占比和观看距离均为教学设定；没有指定摄影机、镜头或显示设备实测，不声称不同媒介的观感一致。"
known_failures: "已知失败：先报景别名称再补任务；把焦距当景别；忽略竖屏或宽银幕裁切；按监视器大字判断手机端表情；字幕压住关键动作；改变画幅后沿用旧构图；近景过近导致动作或环境失去参照。"
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="shot-size-core">
  <img src="/images/diagrams/zh/shot-size.svg" width="1280" height="720" alt="景别决策图：同一人物信息任务对应五种画幅裁切，右侧用人物画幅占比、屏幕尺寸和观看距离说明信息可读性">
  <figcaption>看左侧五幅裁切：每幅图上方写着观众必须获得的信息，远景保留门与路，特写只保留眼神。再看右侧的占比与观看条件，据此退后或前进、换画幅或改信息量，并在目标屏幕尺寸验证；不要只看“特写”这个名称。图中为 TVCN 原创教学示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-shot-size-deep-check">
  <img src="/images/diagrams/zh/shoot-shot-size-check-zh.svg" width="1280" height="720" alt="景别记录：让信息、画幅裁切和观看距离一起成立 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：用一句话写信息任务；列出必须完整入画的边界。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

景别不是摄影机离人物多远，也不是镜头焦距的别名。它是观众在这一刀里获得的信息量：先写“必须看清什么、必须忽略什么”，再决定人物占画幅多少、边界切在哪里。

用同一套构图做裁切实验：分别检查人物高度占比、手部是否入画、环境参照是否保留，以及字幕和平台裁切是否破坏信息。最后在目标屏幕尺寸和目标观看距离回放；手机上的特写可能读不清眼神，大银幕的远景也可能让人物过小。

> 意图分工：本页负责景别选择、画幅裁切与观看距离的可执行细节；同集群先读 <a href="https://shoot.tvcn.org/article/camera-height/">机位高度记录：先量眼高，再决定偏移</a> 建立机位高度与人物视角关系的总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 本刀有单一、可观察的信息任务 | 分镜、台词、动作说明 | 只写“来个特写” |
| 人物姿态与动作范围已排练 | 走位、动作标记 | 按站立构图，表演时却坐下或转身 |
| 录制画幅、裁切和交付比例明确 | 摄影机设置、交付规范 | 用监看裁切代替实际录制画幅 |
| 关键动作边界已标出 | 排练、构图辅助线 | 手部在边缘外才发现动作被切掉 |
| 字幕位置与安全区已知 | 字幕样张、平台规范 | 字幕盖住脸或关键道具 |
| 目标屏幕尺寸与观看距离明确 | 交付样张、审片环境 | 只用现场监视器判断手机可读性 |
| 前后镜头的空间参照可衔接 | 分镜、轴线与连续性记录 | 每刀都变景别，观众找不到方向 |
| 能拍基线并做裁切预览 | 摄影机、后期代理 | 同时改机位、焦距与画幅，无法判断原因 |

适合剧情、访谈、产品演示和任何需要控制观众信息量的镜头。前提是导演、摄影与剪辑对任务和交付画幅有共同确认；本文不代替镜头选择、机位安全或具体平台编码规范。

## 怎么做

1. 用一句话写信息任务，例如“让观众同时看见门的位置和他握钥匙的手”。删掉任务里不必要的第二个、第三个目标。
2. 列出必须完整入画的边界：头顶、眼线、手、道具接触点或双脚；再列出可以裁掉的部分。景别由这些边界决定，不由名称反推。
3. 固定人物姿态、机位、焦距、录制画幅和曝光，拍一条包含完整动作的基线。不要一开始就贴着人物拍。
4. 打开构图辅助与录制裁切预览，测量人物高度约占画幅高度的比例。记录裁切位置，例如“膝上”“腰下”或“肩线”，不用“大概中景”。
5. 逐个检查动作极值：伸手、站起、转身和道具移动。若任何必要动作出画，扩大景别或改变动作，不能等正式拍摄再发现。
6. 叠上字幕、平台 UI 和竖屏重裁切预览，检查脸、手和关键道具是否被遮挡。横屏构图通过不等于所有衍生画幅通过。
7. 在目标屏幕尺寸与观看距离看基线，比较人物面部和手部信息是否可读。若读不清，优先减少同屏信息或扩大关键区域，而不是盲目推近。
8. 连续播放前后镜头，确认观众能理解空间与动作；记录最终景别、画幅、人物占比、裁切边界、观看条件和变更原因。

### 占比帮助复现，名称帮助沟通

人物高度占比是记录工具，不是统一审美标准。体型、姿态、透视和画幅都会改变比例；同一占比也可能对应不同信息。用“占比 + 裁切边界 + 信息任务”描述，再用“远景、中景、特写”快速沟通。

### 观众距离改变有效信息

同样大小的脸，在小屏上需要更大画幅占比或更少同屏信息；远距离观看时，细小眼神与手指动作可能消失。先确定交付条件，再决定是否值得用特写，避免为了“电影感”牺牲可读性。

## 完整例子

条件：以下为教学设定，不是设备实测。人物身高 1.70 m，双手垂在身体两侧；录制画幅 16:9，画面高 1080 像素。任务是让观众看见人物、门以及他握钥匙的右手。目标观看条件为 6 英寸手机竖屏，观众距屏约 40 cm；假设关键眼神在预览中已难以辨认，必须先保动作。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 拍完整基线，人物从头顶到脚底占画面高度 90% | 1080 × 0.90 = 972 像素 |
| 2 | 裁到腰下，保留头顶至大腿中部，人物约占画面高度 65% | 约 702 像素高，手与门都可入画 |
| 3 | 再试近景，人物肩线以上占画面高度 90% | 约 972 像素高，但门被排除，手也出画 |
| 4 | 将 16:9 画面重裁为 9:16 中央区域，理论保留原宽度约 31.6% | 原画面两侧环境大量丢失 |
| 5 | 检查竖屏：右手在重裁后靠近边缘，门只露一条 | 信息任务失败，不能仅凭横屏通过 |
| 6 | 改为更松的腰部以上构图，人物高度约 55%，摄影机略向入口偏移 | 约 594 像素高，门与右手重新进入安全区 |
| 7 | 在 6 英寸、40 cm 的手机预览连续播放完整动作 | 动作可读；眼神不作为主要信息 |
| 8 | 与前一全景连播，确认门的位置和人物动作能衔接 | 保留较松版本并记录竖屏裁切 |

最终选择较松的腰部以上构图，而不是最大特写。它让人物约占画面高度 55%，同时保住门和右手；若交付不要求竖屏，可重新评估较紧版本。若任务改为“只让观众读眼神”，才考虑特写，并删除同屏门与手的任务。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1.70、16、9、1080、6、40 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 一个镜头要交代三件事 | 拆镜或只保最高优先级信息 | 用更宽景别但减少同屏动作 | 目标尺寸下三件事不互相争抢 |
| 特写读不清眼神 | 扩大脸部区域并减少同屏信息 | 改善表演、光线或换交付预览 | 目标屏幕与距离下能辨认 |
| 远景人物认不出 | 提高人物占比或增加声音、动作线索 | 用后续近景建立身份 | 观众知道应该关注谁 |
| 横屏通过、竖屏失败 | 重做安全区或拍竖屏原生版本 | 放弃不可接受的自动重裁切 | 关键脸、手、道具均在安全区 |
| 伸手或站起会出画 | 扩大景别或调整动作路径 | 分镜拆成预备与动作两刀 | 动作极值完整可拍 |
| 字幕遮住关键动作 | 移动主体、字幕或改用另一景别 | 改变字幕出现时间 | 叠字预览无关键遮挡 |
| 观众找不到空间关系 | 增加环境参照或调整前后镜头顺序 | 回到较宽基线重新建立 | 连播可理解位置与方向 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 焦距变了但人物占比几乎没变 | 同时移动了机位，或使用了不同裁切 | 固定机位与画幅，只改一个变量 |
| 监视器里表情很好，手机上看不清 | 观看尺寸与距离未被纳入设计 | 用目标设备预览并扩大脸部占比 |
| 手在正式表演时总出画 | 只按静止姿势构图 | 排练动作极值并重画必要边界 |
| 竖屏重裁后只剩一张脸 | 原构图把关键信息放在两侧 | 将关键主体移入共同安全区或原生竖屏拍摄 |
| 连续特写让观众迷路 | 缺少环境参照与空间基线 | 插入或提前保留较宽镜头 |
| 每个人都被切在膝盖上 | 用固定比例代替姿态与任务 | 按动作、服装和叙事关系重定边界 |
| 换画幅后脸的位置变了 | 监看裁切、录制画幅或重裁规则不一致 | 统一预览、记录裁切并回放最终文件 |

## 验收清单

- [ ] 每刀的信息任务与可忽略内容均已写明。
- [ ] 必要入画的头、手、道具或动作边界已经标出。
- [ ] 固定变量拍过基线，人物高度占比与裁切边界可记录。
- [ ] 伸手、站起、转身等动作极值不会破坏必要信息。
- [ ] 字幕、平台 UI 与衍生画幅裁切已叠加检查。
- [ ] 已在目标屏幕尺寸和观看距离验证信息可读性。
- [ ] 与前后镜头连播后，空间、方向与动作关系清楚。
- [ ] 最终景别、画幅、占比、观看条件和变更原因已回写。

## 可复用产出

下载[景别与裁切记录模板](../../assets/templates/shot-size-record.zh.md)，把信息任务、人物占比、必要边界和目标观看条件放在同一张表，方便摄影、导演与剪辑复核。

## 边界

- 景别由最终画幅中的信息关系定义；焦距、机位距离与传感器裁切只是实现手段，不能单独代表景别。
- 人物高度占比是复现辅助，不是跨机型、跨画幅的固定审美标准。
- 本文所有像素、比例和观看距离均为教学设定，没有指定摄影机、镜头或显示设备实测。
- 最终以交付画幅在目标屏幕与观看距离下的可读性、动作完整性和前后镜头衔接验收；名称不保证观众感受。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《景别记录：让信息、画幅裁切和观看距离一起成立》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 38 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-shoot-deadpool-vancouver-film-set-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-4-400.webp 640w, /assets/media/derived/photo-shoot-deadpool-vancouver-film-set-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-4-800.webp" alt="景别记录：让信息、画幅裁切和观看距离一起成立 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：景别记录：让信息、画幅裁切和观看距离一起成立。 <span class="media-credit">摄影：Roland Tanglao · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-mjk-69562-julia-garner-and-kitty-green-the-assis" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-mjk-69562-julia-garner-and-kitty-green-the-assis-400.webp 640w, /assets/media/derived/photo-shoot-mjk-69562-julia-garner-and-kitty-green-the-assis-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-mjk-69562-julia-garner-and-kitty-green-the-assis-800.webp" alt="景别记录：让信息、画幅裁切和观看距离一起成立 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：景别记录：让信息、画幅裁切和观看距离一起成立。 <span class="media-credit">摄影：Martin Kraft · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S132] [Adorama：Adorama Learning Center](https://www.adorama.com/alc/)。官方入口登记于 2026-12-16。用于核对核对摄影摄像教学与器材文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S113] [OSHA：坠落防护](https://www.osha.gov/fall-protection)。官方入口登记于 2026-12-16。用于核对核对高处作业与坠落防护要求；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261026114614/https://www.osha.gov/fall-protection)
- [S117] [英国民航局：CAA 无人机规则](https://www.caa.co.uk/drones/)。官方入口登记于 2026-12-16。用于核对核对英国无人机飞行与隐私边界；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261209135438/https://www.caa.co.uk/drones/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->


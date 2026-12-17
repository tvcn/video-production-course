---
id: post.tool.tool-sound-deliver-check
site: post
type: tool
lang: zh
route_role: core
translation_key: post.tool.tool-sound-deliver-check
translation_status: source
title: "声音交付检查工具：3 条音轨与 3 个指标"
summary: "给成片声音交付用的检查工具：对白、音效、音乐 3 条音轨分别核对峰值、响度和静音错误 3 个指标。"
slug: tool-sound-deliver-check
aliases: [tool-sound-deliver-check]
canonical_site: post
canonical_path: /article/tool-sound-deliver-check/
status: published
difficulty: beginner
stage: deliver
format: checklist
diagram: /images/diagrams/zh/cr-tool-sound-deliver-check-zh.svg
diagram_alt: "声音交付检查工具：3 条音轨与 3 个指标 四步检查示意图"
diagram_caption: "看 3 条音轨与 3 个指标：对白峰值 -3 dBFS、总响度 -14 LUFS、无 1 秒意外静音。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：成片交平台前要检查声音，需把对白、音效、音乐分成 3 条音轨，逐轨核对峰值、总响度和有没有意外静音，再在 3 个设备上回放。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="tool-sound-deliver-check-core">
  <img src="/images/diagrams/zh/cr-tool-sound-deliver-check-zh.svg" width="1280" height="720" alt="声音交付检查工具：3 条音轨与 3 个指标 四步检查示意图">
  <figcaption>看 3 条音轨与 3 个指标：对白峰值 -3 dBFS、总响度 -14 LUFS、无 1 秒意外静音。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：对白单独 1 轨、音效与音乐各 1 轨；对白峰值不超过 -3 dBFS，总响度按平台目标 -14 LUFS 附近，任何 1 秒以上的意外静音都要修。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 成片 3 分钟以内、3 条音轨 | 导出前 10 分钟检查 | 需要影院 5.1 环绕混音的院线片 |
| 3 个指标、3 个播放设备 | 耳机、手机、音箱各 1 次 | 涉及未授权音乐或混音师未定稿的项目 |

## 怎么做
1. 在工程里确认对白、音效、音乐各自独立成轨，静音时只留对白，标出任何 1 秒以上静音。
2. 逐轨看峰值表：对白峰值控制在 -3 dBFS 以内，音效与音乐不超过对白峰值。
3. 测整片总响度，按平台目标调到 -14 LUFS 附近，检查对白是否仍清晰。
4. 分别用耳机、手机外放、桌面音箱各听 1 遍，记录 3 个问题并修完再导出。
<a href="../../assets/templates/tool-sound-deliver-check-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：3 分钟 = 180 秒、3 条音轨、3 个设备。复算：180 秒 × 2 次回放（静音检查加整片监听）= 360 秒监听；3 条轨各 1 个峰值读数共 3 个；3 个设备各听 1 遍共 3 轮。复测：耳机回放抽查 3 处对白均清晰无破音。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 声音交付检查工具发现对白峰值到 0 dBFS | 录音增益开得太大 | 把对白轨降 3 dB 并加 1 个限幅器 |
| 整片响度只有 -20 LUFS | 导出时没看响度 | 整体提升到 -14 LUFS 附近再测 |
| 第 2 分钟有 2 秒静音 | 音效轨缺口 | 补 1 条环境声或剪短空段 |
| 手机外放听不清对白 | 音乐盖过中频 | 把音乐压低 6 dB 并复听 |

## 失败与修复
- 症状：对白有齿音；原因：高频过亮；修复：加 1 个轻度齿音处理再听。
- 症状：音乐循环点有咔哒声；原因：剪点没做淡入淡出；修复：在循环点加 10 毫秒淡入淡出。
- 症状：左右声道不平衡；原因：音效只放左声道；修复：把音效居中并检查声像。

<figure data-media-id="post-tool-sound-deliver-check-deep-check">
  <img src="/images/diagrams/zh/post-tool-sound-deliver-check-check-zh.svg" width="1280" height="720" alt="声音交付检查工具：3 条音轨与 3 个指标 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“声音交付检查工具发现对白峰值到 0 dBFS”，优先动作是“录音增益开得太大”，验证时看“把对白轨降 3 dB 并加 1 个限幅器”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“对白、音效、音乐 3 条音轨独立存在”作为第一项，配合“在工程里确认对白、音效、音乐各自独立成轨，静音时只留对白，标出任何 1 秒以上静音。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 对白、音效、音乐 3 条音轨独立存在
- [ ] 对白峰值不超过 -3 dBFS
- [ ] 音效与音乐峰值不超过对白
- [ ] 整片总响度在 -14 LUFS 附近
- [ ] 无 1 秒以上意外静音
- [ ] 耳机、手机、音箱 3 个设备各听 1 遍并记录

## 同站延伸
<a href="../tool-proxy-workflow-check/">代理流程检查工具：5 项确认不掉素材</a> · <a href="../article-edit-rhythm-beat/">剪辑节奏：按 3 秒与 6 秒呼吸点排镜头</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 成片 3 分钟以内、3 条音轨（确认方式：导出前 10 分钟检查） |
| 设备与环境 | 在工程里确认对白、音效、音乐各自独立成轨 |
| 观测结果 | 对白、音效、音乐 3 条音轨独立存在 |
| 失效条件 | 症状：对白有齿音；原因：高频过亮；修复：加 1 个轻度齿音处理再听。 |



<figure class="article-photo" data-media-id="photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-400.webp 640w, /assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-photosel-ls21e52-softbox-studio-lighting-kit-2-800.webp" alt="声音交付检查工具：3 条音轨与 3 个指标 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音交付检查工具：3 条音轨与 3 个指标。 <span class="media-credit">摄影：Katie Chan · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->

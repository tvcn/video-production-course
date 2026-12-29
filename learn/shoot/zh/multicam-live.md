---
id: shoot.multicam.multicam-live
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.multicam.multicam-live
translation_status: source
title: 多机位与直播：先把时间码、返送和录制锁死
summary: 多机位不是多摆两台机器，而是让三台机器进同一条时间线、同一套返送、同一份录音。任何一个环节没有备份，现场就会从“导播”变成“猜”。
slug: multicam-live
aliases:
- multicam-live
canonical_site: shoot
canonical_path: /article/multicam-live/
status: published
diagram: /images/diagrams/zh/multicam-live.svg
diagram_alt: 多机位与直播信号链专题图解
diagram_caption: 示意：每一条信号都要有源、有记录、有监看；只画了导播输出，没有 ISO 录制，就不算多机位。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 技术组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S67
- S28
- S23
test_context: 复核环境：Windows 11 工作站；Sony FX3 / Canon R5 公开菜单与样片对照；镜头以页面标注为准，不声称每支都实测。
known_failures: 已知失败：不同机型菜单/固件差异；现场色温与监视器未校准会导致误判。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [shoot.multicam.multicam-sync, shoot.camera.nd-filter, post.color.color]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="multicam-live-core">
  <img src="/images/diagrams/zh/multicam-live.svg" alt="多机位与直播信号链专题图解">
  <figcaption>示意：每一条信号都要有源、有记录、有监看；只画了导播输出，没有 ISO 录制，就不算多机位。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>多机位不是多摆两台机器，而是让三台机器进同一条时间线、同一套返送、同一份录音。任何一个环节没有备份，现场就会从“导播”变成“猜”。</strong></p>

## 执行步骤

1. 每台机位都有一句职责，且至少一台保全景
2. 所有机位同一帧率、同一快门、同一白平衡
3. 时码或拍手同步方案已在彩排中验证
4. Program 与 ISO 分开录制，且有两张卡/两台录机
5. Tally、返送、通话至少彩排一次
6. 故障预案写到人名和替换线

## 信号链：先画接口，再谈构图

<p>把信号链画成一张纸：每台机位从哪里出、进哪台切换台、录到哪里、返送到哪块屏。消费级 HDMI 接头没有锁，现场一碰就掉；能上 SDI 就上 SDI，不能上就給 HDMI 加保护套和备用线。线长超过 15 米，先试一遍再布。</p><p>导播输出和 ISO 录制必须分开：导播切给观众的是 program，后期要救的是每台机的 clean feed。只录 program，后期没有第二条路；只录 ISO 不录 program，现场看不到最终效果。两台录机、两张卡，别把同一张卡当成两个备份。</p>

## 时间码与同步：让三台机器进同一条时间线

<p>多机位后期最贵的错误不是构图，是三条音轨对不上。能上时码发生器就用同一套时间码；不能上，就在每台机位前拍一次手，后期用音频波形对齐。后者只能救急，不能当流程。</p><p>帧率、快门、白平衡三件事开机前统一。混合帧率会让导播台和录机互相不认识；混合白平衡会让切机位时肤色跳。每台机位拍 10 秒同一张灰卡，后期至少有一个人工校正的锚点。</p>

## 操作步骤

<ol><li>开机前给三台机位接统一时码或打板，录 30 秒同步测试，确认漂移为 0。</li><li>独立录多轨音频并把返送送给导播，现场监听 B、C 机位声音是否进录且电平正常。</li><li>正式开录前核对每台机存储卡、电池与录制状态，记录场次与开始时间。</li><li>收工前回放同步测试与抽段素材，核对掌声与切点；未通过不撤场。</li></ol>

## 完整例子

设定：2 小时行业论坛，3 台机位加 1 台导播台。开机前用同一时码发生器锁定 3 台机位，全部开 ISO 录制；导播台另接 1 台独立录音机。彩排时走一遍 Tally 与返送，开录前在返送屏上用同一计数确认 3 路画面同步。若某机位音频漂移 12 秒，直接改用独立录音机音轨重剪。

复算：2 小时、3 机位、1 套时码、1 台独立录音，按这四个条件逐项核对录制文件；任一机位未锁时码或未开 ISO，就不算多机位交付。

## 失败与修复

<ul>
<li><strong>三机位没接时码，B、C 机音频漂了 12 秒</strong>：只靠机内录音，没有统一时码与同步测试；修复：开机前接时码或打板，录 30 秒同步测试确认三机漂移为 0。</li>
<li><strong>掌声对不上，导播切点全乱</strong>：录音只进 A 机，后期大量镜头弃用；修复：独立录多轨音频并送返送给导播，现场监听各机位信号。</li>
<li><strong>后期花两天对波形，省下线材加倍还回来</strong>：预算里没写同步测试与返送环节；修复：把时码线、返送与同步测试写进通告和预算，测试通过才正式开录。</li>
</ul>

<p>一次两小时的行业论坛，三台机位都没有接时码，录音只进了 A 机。现场看起来顺利，后期却发现 B、C 机的音频漂了 12 秒，观众掌声对不上，导播切点也全乱。最后只能按 A 机的声音重剪，B、C 的镜头大量弃用。</p><p>真正的成本不是多买一条时码线，是三个人两天在对波形。多机位的预算里必须写出“同步测试”这一项，不然省下的线材会在后期加倍还回来。</p>

## 可复用产出

<a href="../../assets/templates/multicam-live-record.zh.md" download>下载多机位与直播：先把时间码、返送和录制锁死工作记录模板（Markdown）</a>

<figure data-media-id="shoot-multicam-live-deep-check">
  <img src="/images/diagrams/zh/shoot-multicam-live-check-zh.svg" width="1280" height="720" alt="多机位与直播：先把时间码、返送和录制锁死 开工前三步现场核对示意图">
</figure>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 每台机位都有一句职责，且至少一台保全景。 | 通过/不通过，记日期 |
| 检查 2 | 所有机位同一帧率、同一快门、同一白平衡。 | 通过/不通过，记日期 |
| 检查 3 | 时码或拍手同步方案已在彩排中验证。 | 通过/不通过，记日期 |
| 检查 4 | Program 与 ISO 分开录制，且有两张卡/两台录机。 | 通过/不通过，记日期 |
| 检查 5 | Tally、返送、通话至少彩排一次。 | 通过/不通过，记日期 |
| 检查 6 | 故障预案写到人名和替换线。 | 通过/不通过，记日期 |

<figure class="article-photo" data-media-id="photo-shoot-hugo-jaeggi-film-crew-bw" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-400.webp 640w, /assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-hugo-jaeggi-film-crew-bw-800.webp" alt="多机位与直播：先把时间码、返送和录制锁死 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位与直播：先把时间码、返送和录制锁死。 <span class="media-credit">摄影：Jérôme Depierre · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-400.webp 640w, /assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-in-the-green-screen-studio-shooting-an-episode-of-th-800.webp" alt="多机位与直播：先把时间码、返送和录制锁死 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="764" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位与直播：先把时间码、返送和录制锁死。 <span class="media-credit">摄影：Mblegacy · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「信号链：先画接口，再谈构图」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「时间码与同步：让三台机器进同一条时间线」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->

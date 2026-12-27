# 学视频开放课程 / Learn Video Course

> TVCN 的开源视频课程仓，只对应 **学视频**：从零基础拍出第一条片，到故事、拍摄、后期、片型、动画与工具模板的系统课程。中英双语 Markdown，**1,350 篇文章（675 组中英主题，7 大栏目）**，可直接在 GitHub 阅读、搜索、引用与贡献。
>
> AI 做视频内容已拆分到独立内容仓：[tvcn/local-ai-video-production](https://github.com/tvcn/local-ai-video-production)（本地 AI 实战片场 Studio、短剧与工作流课程）。

对应网站：

- 学视频：<https://learn.tvcn.org/>（7 大栏目 · 675 组中英双语主题 · 1,350 篇）
- 主站入口：<https://tvcn.org/>
- 姊妹内容仓：
  - AI 做视频：[local-ai-video-production](https://github.com/tvcn/local-ai-video-production)
  - 影像史：[visual-media-history](https://github.com/tvcn/visual-media-history)
  - 看视频指南与直播/短剧数据：[video-watch-guide](https://github.com/tvcn/video-watch-guide)
  - 免费可商用视频素材与许可：[free-video-resources](https://github.com/tvcn/free-video-resources)

## 目录结构

```text
video-production-course/
├─ learn/                         学视频：1,350 篇（7 栏目，中英各 675 篇）
│  ├─ start/{zh,en}/              入门与路线（176 篇 / 88 对）
│  ├─ story/{zh,en}/              故事与编剧（132 篇 / 66 对）
│  ├─ shoot/{zh,en}/              拍摄（128 篇 / 64 对）
│  ├─ post/{zh,en}/               剪辑与后期（152 篇 / 76 对）
│  ├─ formats/{zh,en}/            片型与栏目（212 篇 / 106 对）
│  ├─ animation/{zh,en}/          动画（122 篇 / 61 对）
│  └─ tools/{zh,en}/              工具与模板（428 篇 / 214 对）
├─ images/diagrams/{zh,en}/       学视频原创图解 SVG
├─ index.json                     学视频机器可读索引（1,350 条）
├─ README.md                      本文件
└─ LICENSE                        内容许可（CC BY-SA 4.0）
```

## 怎么读

- **想系统学拍片**：从 [`learn/start/zh/`](learn/start/zh/) 的第一条片、7 天路线开始；每篇都有 frontmatter、步骤与验收清单。
- **按环节查找**：故事与编剧看 `learn/story/`，拍摄看 `learn/shoot/`，剪辑与后期看 `learn/post/`，片型与栏目看 `learn/formats/`，动画看 `learn/animation/`，器材、软件、模板与清单看 `learn/tools/`。
- **英文阅读**：每个栏目下都有 `en/` 目录；中英页面按 `translation_key` 配对，英文页按英语读者习惯独立成稿，不是逐字翻译。
- **按索引找**：[`index.json`](index.json) 记录每篇的 `lang`、`v5_site`（`learn`）、`v5_section`、`title`、`summary`、`slug`、`file`、`diagram`、`level` 与 `deep_minutes`。
- **想用 AI 做视频**：请到独立内容仓 [local-ai-video-production](https://github.com/tvcn/local-ai-video-production)，从 `start/zh/route.md` 与 `studio/zh/index.md` 开始。

## 内容标准

- **出版级编辑**：每篇先给可执行步骤与验收清单，再给参数、成本、失败排查与参考来源；不写空泛的“AI 味”套话。
- **可复现**：器材、软件与工具页面写清适用场景、限制、价格口径与最后核对日期；价格与可用性会变，执行前以官方页为准。
- **中英成对**：`learn` 按 `translation_key` 做中英配对索引；英文页按英语读者习惯独立写作，不逐字直译。
- **图解齐全**：文章引用的 SVG 图解位于 `images/diagrams/`，为 TVCN 原创并标注 CC BY-SA 4.0。

## 如何贡献

1. 修错别字、补来源或更新过期信息：请直接提 Pull Request，并在说明里附官方链接与核对日期。
2. 新增文章：在对应 `learn/<栏目>/<语言>/` 下新建 `.md`，同步更新 `index.json`，保持 frontmatter 字段完整。
3. 新增图解：放入 `images/diagrams/<语言>/`，在正文用相对路径引用，并在 `index.json` 填入 `diagram`。
4. 不要提交广告、无来源断言、侵权图片或从其他网站整段复制的内容。

## 许可

- 文字、课程内容与原创图解：**CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- 文中引用或链接的第三方图片、软件、商标与素材归原权利人，按其官方条款执行。
- TVCN 名称与标识不在 CC BY-SA 4.0 授权范围内。

---

## English

Open **Learn Video** curriculum from TVCN: **1,350 bilingual Markdown lessons** across seven sections — start & route, story & script, shooting, editing & post, formats & genres, animation, and tools & templates — stored in `learn/` (675 paired zh/en topics) with original SVG diagrams in `images/`. Every lesson includes frontmatter, tables, checklists and relative links that work directly on GitHub. Chinese and English pages are paired by `translation_key` but edited for their own readers, not translated word for word. For AI video production, including the local-first Studio V2 track around *The Ferry Lamp*, see the dedicated [local-ai-video-production](https://github.com/tvcn/local-ai-video-production) repository. Content is licensed CC BY-SA 4.0; tools, prices and platform policies follow their official pages.
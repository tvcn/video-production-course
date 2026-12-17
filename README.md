# 视频制作开放课程 / Video Production Course

> TVCN 的开源视频课程仓：从零基础拍出第一条片，到用 AI 做视频并能交付。中英双语 Markdown，**1,252 篇学视频文章 + 75 篇 AI 做视频课程页**，可直接在 GitHub 阅读、搜索、引用与贡献。

对应网站：

- 学视频：<https://learn.tvcn.org/>（7 大栏目 · 626 组中英对照主题）
- AI 做视频：<https://ai.tvcn.org/>（16 个栏目 · 41 篇中文 + 34 篇英文）
- 主站入口：<https://tvcn.org/>
- 姊妹内容仓：[影像史知识库](https://github.com/tvcn/visual-media-history) · [免费可商用视频资源](https://github.com/tvcn/free-video-resources)

## 目录结构

```text
video-production-course/
├─ learn/                         学视频：1,252 篇（7 栏目，中英各 626 篇）
│  ├─ start/{zh,en}/              入门与路线（142 篇）
│  ├─ story/{zh,en}/              故事与编剧（132 篇）
│  ├─ shoot/{zh,en}/              拍摄（128 篇）
│  ├─ post/{zh,en}/               剪辑与后期（148 篇）
│  ├─ formats/{zh,en}/            片型与栏目（178 篇）
│  ├─ animation/{zh,en}/          动画（122 篇）
│  └─ tools/{zh,en}/              工具与模板（402 篇）
├─ ai/                            AI 做视频：75 篇（16 个栏目，41 中 + 34 英）
│  ├─ start/ drama/ short/ tools/ models/ workflow/ fix/ ...
│  ├─ index.json                  AI 课程子索引
│  └─ assets/                     图解、官方公开页截图、示例素材与模板
├─ images/diagrams/{zh,en}/       学视频原创图解 SVG
├─ index.json                     全仓机器可读索引（learn + ai）
├─ README.md                      本文件
└─ LICENSE                        内容许可（CC BY-SA 4.0）
```

## 怎么读

- **想系统学拍片**：从 [`learn/start/zh/`](learn/start/zh/) 的第一条片、7 天路线开始；每篇都有 frontmatter、步骤与验收清单。
- **想用 AI 做视频**：先看 [`ai/start/zh/route.md`](ai/start/zh/route.md)（判断走云、本地还是混合），再按任务进入 `ai/drama/`（短剧）、`ai/short/`（短视频）、`ai/tools/`、`ai/models/`、`ai/fix/`。
- **英文阅读**：每个栏目下都有 `en/` 目录；AI 课程英文页与中文页采用相同 `translation_key` 配对。
- **按索引找**：[`index.json`](index.json) 记录每篇的 `lang`、`v5_site`（`learn` / `ai`）、`v5_section`、`title`、`summary`、`slug`、`file`、`diagram`、`level` 与 `deep_minutes`。

### AI 课程 frontmatter 约定

每篇 `ai/**/*.md` 顶部包含：

| 字段 | 含义 |
| --- | --- |
| `title` / `summary` | 标题与摘要 |
| `lang` / `slug` / `section` | 语言、唯一 slug（如 `start-route`）、所属栏目 |
| `level` / `deep_minutes` | 难度（beginner / intermediate / advanced）与预计阅读分钟 |
| `diagram` | 首张原创图解的仓库相对路径（无则为空） |
| `license` / `source_url` | 许可与原始页面地址 |
| `legacy_path` / `translation_key` | 旧站路径（保持链接不失效）与中英配对键 |
| `hero_eyebrow` / `updated` / `task` / `meta` | 页面眉题、编辑日期、任务卡与页面元信息 |

正文是标准 Markdown：标题、段落、表格、列表、提示词代码块、图片与相对链接。站内链接写成相对 `.md` 路径，在 GitHub 上可直接跳转；站点构建时会还原为正式 URL。

## 内容标准

- **出版级编辑**：每篇先给可执行步骤与验收清单，再给参数、成本、失败排查与参考来源；不写空泛的“AI 味”套话。
- **可复现**：工具/模型页面写清价格口径、限制、许可与最后核对日期；价格与可用性会变，执行前以官方页为准。
- **中英对齐**：`learn` 课程按 `translation_key` 中英配对；`ai` 英文页覆盖核心栏目。
- **图解齐全**：文章引用的 SVG 图解随仓保存；AI 页的官方截图、示例素材与模板位于 `ai/assets/`，并标注来源与许可。

## 如何贡献

1. 修错别字、补来源或更新过期信息：请直接提 Pull Request，并在说明里附官方链接与核对日期。
2. 新增文章：在对应 `learn/<栏目>/<语言>/` 或 `ai/<栏目>/<语言>/` 下新建 `.md`，同步更新 `index.json`（及 `ai/index.json`），保持 frontmatter 字段完整。
3. 新增图解：放入 `images/diagrams/<语言>/` 或 `ai/assets/diagrams/`，在正文用相对路径引用。
4. 不要提交广告、无来源断言、侵权图片或从其他网站整段复制的内容。

## 许可

- 文字、课程内容与原创图解：**CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- `ai/assets/` 中的官方公开页截图、示例素材与模板：仅用于来源说明与教学引用，版权归原权利人；具体来源已在对应页面标注，转载前请自行核对。
- TVCN 名称与标识不在 CC BY-SA 4.0 授权范围内。

---

## English

Open video-production curriculum from TVCN: **1,252 bilingual lessons** in `learn/` (7 sections, 626 zh/en pairs) plus **75 AI-video course pages** in `ai/` (16 sections, 41 Chinese + 34 English). Every lesson is plain Markdown with frontmatter, tables, checklists and relative links that work directly on GitHub. Content is licensed CC BY-SA 4.0; tools, prices and platform policies follow their official pages.
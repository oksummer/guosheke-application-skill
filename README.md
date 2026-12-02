# 国社科申报与社科论文写作 Skill

一个面向**所有 AI 智能体**的中文 Skill，覆盖「国家社科基金申报」+「社科/人文论文写作」全流程：选题诊断 → 研究设计 → 申报书写作 → 论文写作 → 投稿前检查。

纯 Markdown 知识包，任何支持 Skill / 自定义知识库的 AI 智能体（Codex、Claude Code、ChatGPT、Cursor、Hermes 等）都能直接加载使用。

---

## 这是什么

一份可复用、可执行的操作指南，把「国社科课题写作与申报」和「社科论文写作」两件事蒸馏成"照着做就能做"的步骤、标准、清单和模板。

核心一句话：**国社科评审是淘汰赛不是选拔赛——评委在几分钟内先排除高风险本子，再优中选优。你写的不是"我想做什么"，而是"你为什么敢把钱给我"。**

## 主要作用

### 国社科基金申报（年度/青年/一般项目）
- 选题策略与三性判断标准（开拓性 / 新颖性 / 必要性）
- 申报书各模块写作要点（选题依据、文献综述、研究内容、思路方法、创新点、预期成果、研究基础）
- 论证逻辑与表达技巧
- 常见误区与避坑清单
- 可执行 SOP
- 申报书自检清单（挑错法）
- 验收标准

### 社科论文写作（选题 → 投稿）
- 九种写作模式：选题诊断 / 研究问题细化 / 大纲搭建 / 文献综述规划 / 文献检索→Zotero / 草稿评审 / 章节修订 / 引用与证据检查 / 投稿前检查
- 论文章节写作清单（标题 → 参考文献）
- 30+ 诊断标签与 Pass / Partial / Fail 三档评分
- 证据安全铁律（永不编造、可追溯）

### 研究设计
- 方法路由（质化 / 问卷 / 混合 / 文献）
- 问卷 / 访谈 / 质性编码 / 量化分析要点
- 文献检索 → Zotero → 综述 工作流

### 可复用模板
- 文献综述矩阵模板
- 修订报告模板
- 投稿前检查清单模板

## 如何产生

1. **视频蒸馏**：从 5 个 B 站「国社科申报」专家讲座视频（无官方字幕，音频 ASR 转写）蒸馏出申报知识。详见 `guosheke-application/references/video-sources.md`。
2. **开源融合**：融合 2 个开源社科论文 Skill：
   - [social-science-paperwork-skill](https://github.com/handsomeZR-netizen/social-science-paperwork-skill)（研究设计工作流）
   - [social-science-paper-writing-skill](https://github.com/fakerqwq/social-science-paper-writing-skill)（论文写作全流程）
3. **合并去重**：将申报与论文写作共用的底层逻辑（选题、文献综述、研究设计）统一，去重后整理成统一框架。

## 目录结构

```
guosheke-application/
├── SKILL.md                                    # 主指南（九大部分 + 论文写作/研究设计）
├── references/
│   ├── video-sources.md                        # 5 个视频的分视频提炼与来源
│   ├── paper-writing.md                        # 论文写作九模式 + 章节清单 + 诊断标签
│   ├── research-design-methods.md              # 研究设计与方法路由
│   └── literature-search-zotero.md             # 文献检索→Zotero 工作流
└── assets/
    ├── literature_review_matrix_template.md    # 文献综述矩阵模板
    ├── revision_report_template.md             # 修订报告模板
    └── submission_checklist_template.md        # 投稿前检查清单模板
```

## 安装方法（通用）

**最快方式**：复制下面这句话，直接发给你的 AI 助手（Hermes / Claude Code / Codex / ChatGPT 等），它会自动完成克隆与安装：

```text
帮我安装一个 Skill：git clone --depth 1 https://github.com/oksummer/guosheke-application-skill.git，然后把其中的 guosheke-application 目录复制到你的 skills 目录（Claude Code 用 ~/.claude/skills/，Codex 用 ~/.codex/skills/，Hermes 用 ~/.hermes/skills/）；若你不支持 Skill 目录，就把 SKILL.md 及 references 作为知识库加载。装完告诉我 skill 名称和触发方式。
```

本 Skill 采用最常见的 Skill 目录结构（一个目录 + `SKILL.md` + 可选 `references/`、`assets/`），与主流 AI 智能体兼容。把 `guosheke-application/` 目录放进你的智能体的 skills 目录即可：

| 智能体 | 安装位置 |
|---|---|
| Claude Code | `~/.claude/skills/`（或项目 `.claude/skills/`） |
| Codex CLI | `~/.codex/skills/`（或项目 `.codex/skills/`） |
| Hermes | `~/.hermes/skills/`（或 profile 的 skills 目录） |
| Cursor 等 | 项目的 `.cursor/` 规则，或作为自定义指令 |

**手动 / 通用方式**：如果不支持 Skill 机制，直接把 `SKILL.md`（连同需要的 `references/*.md`）作为知识库或上下文上传给任意智能体即可，内容自包含、纯 Markdown。

```bash
# 示例：克隆并安装到 Claude Code
git clone https://github.com/<你的用户名>/guosheke-application-skill.git
cp -r guosheke-application-skill/guosheke-application ~/.claude/skills/
```

## 如何使用

加载后直接用自然语言触发，例如：

- **申报类**：「按这个 skill 帮我判断这个选题能不能报国社科」「帮我改这份申报书的技术路线」「跑一遍申报书自检清单」
- **论文类**：「按这个 skill 诊断我的选题」「帮我细化研究问题」「评审我的论文草稿」「做投稿前检查」
- **研究设计类**：「我这个研究该用质化还是量化方法」「帮我规划文献综述并检索到 Zotero」

智能体会自动加载 `SKILL.md`，并按需读取 `references/` 与 `assets/` 中的对应文件。

## 许可与来源

- 本 Skill 内容为知识蒸馏与整理，供学习交流使用。
- 视频内容版权归原作者（B 站讲座主讲人）所有；开源 Skill 遵循各自许可证（MIT）。
- 转写基于音频 ASR，个别术语/人名可能有音误，结论级内容可信，逐字引用请以原视频为准。

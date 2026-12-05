🌐 [English](../../README.md) · **简体中文** · [Español](../es/README.md) · [हिन्दी](../hi/README.md) · [Français](../fr/README.md)

# Awesome AI Design

面向设计师、产品团队和 coding agent 的中文 AI 设计合集。收录可以复用的设计 Skills，可运行的设计 Agent、编辑器和桥接工具，以及能复核研究结论的论文与基准。

这里的“AI 设计”指 Agent 参与界面、原型、矢量图、图解、演示稿、海报等平面图像或设计系统的创建、修改、评审和交接。纯文生图模型、通用 coding agent、无可核验仓库的 SaaS 不作为核心工具收录。官方接入指南和设计系统索引单独标明；已有 [AI 视频合集](https://github.com/ZanePoe/awesome_ai_video_creation) 覆盖视频生成和剪辑。

## 分类导航

[设计 Agent 与原型工作台](#设计-agent-与原型工作台) · [可编辑画布与矢量设计](#可编辑画布与矢量设计) · [前端设计、动效与审查 Skills](#前端设计动效与审查-skills) · [设计系统与 DESIGN.md](#设计系统与-designmd) · [设计转代码与 MCP 桥接](#设计转代码与-mcp-桥接) · [图解与视觉表达](#图解与视觉表达) · [平面与图像设计](#平面与图像设计) · [演示与文档设计](#演示与文档设计) · [论文、基准与数据集](#论文基准与数据集) · [历史与归档项目](#历史与归档项目)

## 当前收录

**48 个项目，其中 4 个为用户参考项目，44 个为扩展收录。** 功能核验：2026-12-05；指标快照：`2026-12-05T01:08:32+00:00`（UTC）。

每个分类先按维护状态分层，再综合 star（40%）、90 天默认分支提交（35%）和最近提交（25%）排序。维护分不代表设计质量、模型能力、可访问性或生产成熟度。

## 活跃核心项目速览

仅展示核心候选、开放许可证已核验且近 90 天有提交的项目；受限许可、研究基准和相邻工具不进入此表。

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 |
| --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | 为 coding agent 提供设计词汇、精修、批评与审查命令，用于迭代已有界面。 | 122,067 | 2,704 | 2026-12-05 | 100.0 |
| [Penpot](https://github.com/penpot/penpot) | 可自托管的协作设计平台，提供设计 token、组件和 MCP 接口衔接设计与代码。 | 63,159 | 1,701 | 2026-12-04 | 98.3 |
| [OpenDesign](https://github.com/nexu-io/open-design) | 用本地 coding agent 或 OpenDesign Cloud 生成遵循设计系统的原型，并在团队工作台共享与迭代。 | 111,061 | 365 | 2026-12-03 | 97.8 |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | 将架构、流程、数据等图解输出为带品牌样式的自包含 HTML/SVG。 | 79,189 | 386 | 2026-12-01 | 96.9 |
| [OpenPencil（open-pencil）](https://github.com/open-pencil/open-pencil) | 具备 AI、CLI 与 MCP 的可编程设计编辑器，可打开 .fig 与 .pen 文件。 | 10,322 | 1,717 | 2026-12-05 | 92.1 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 单个 design-taste-frontend 技能（tasteskill 2.5.1）：让 coding agent 用一套设计系统做出 figma.com、x.ai 水准的公司官网，并在无头浏览器的四个断点上自查成品。 | 125,625 | 167 | 2026-11-26 | 91.7 |
| [Orkas](https://github.com/Orkas-AI/Orkas) | 在本地桌面工作区中，使用 UIDesigner 将产品需求、截图或 Figma 参考素材转化为可编辑的 HTML 界面原型。 | 7,687 | 689 | 2026-12-04 | 91.1 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 为多个前端技术栈提供风格、配色、排版和设计系统建议的 Agent Skill。 | 158,783 | 100 | 2026-12-05 | 91.0 |
| [OpenPencil（ZSeven-W）](https://github.com/ZSeven-W/openpencil) | 将自然语言转为画布里的可编辑界面，支持多个 Agent 并行设计和 MCP 操作。 | 7,444 | 784 | 2026-11-25 | 88.4 |
| [Onlook](https://github.com/onlook-dev/onlook) | 本地优先的代码可视化编辑器，由 Claude Code 或 Codex 等现有 Agent 在项目中工作。 | 28,167 | 104 | 2026-12-05 | 86.8 |
| [Hallmark](https://github.com/Nutlope/hallmark) | Together AI 出品的反 AI 味设计技能：从 50 套材料化主题里发三套、按页面业务目标搭结构，用 Floor/Reflex 分级闸门卡住对比度、焦点、减弱动效、编造事实与手机端破版。 | 66,897 | 146 | 2026-11-11 | 85.9 |
| [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit) | 将 OpenDesign 的设计 Skills、品牌设计系统与示例移植到 coding agent 内使用。 | 1,238 | 478 | 2026-12-02 | 83.8 |

## 分类目录

`★用户参考` 表示用户直接提供的项目。每个仓库只进入一个主分类；项目详表记录依赖和限制。

| 分类 | 数量 | 维护排序靠前的项目 |
| --- | --- | --- |
| 设计 Agent 与原型工作台 | 6 | OpenDesign、Orkas、Open CoDesign |
| 可编辑画布与矢量设计 | 5 | Penpot、OpenPencil（open-pencil）、OpenPencil（ZSeven-W） |
| 前端设计、动效与审查 Skills | 15 | Impeccable、Taste Skill、UI UX Pro Max |
| 设计系统与 DESIGN.md | 5 | Stitch Design Skills、Awesome DESIGN.md、StyleSeed |
| 设计转代码与 MCP 桥接 | 5 | AI Website Cloner Template、Figma MCP 官方指南、Screenshot to Code |
| 图解与视觉表达 | 4 | Archify、Diagram Design、Excalidraw MCP Server |
| 平面与图像设计 | 1 | Vane GPT Image Skills |
| 演示与文档设计 | 2 | PPT Agent Skill、Frontend Slides |
| 论文、基准与数据集 | 3 | DesignBench、Design2Code、WebDesignAgent |
| 历史与归档项目 | 2 | SuperDesign IDE 扩展（旧版）、Penpot MCP（旧仓库） |

### 设计 Agent 与原型工作台

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenDesign](https://github.com/nexu-io/open-design) · ★用户参考 | 用本地 coding agent 或 OpenDesign Cloud 生成遵循设计系统的原型，并在团队工作台共享与迭代。 | 111,061 | 365 | 2026-12-03 | 97.8 | Apache-2.0 |
| [Orkas](https://github.com/Orkas-AI/Orkas) | 在本地桌面工作区中，使用 UIDesigner 将产品需求、截图或 Figma 参考素材转化为可编辑的 HTML 界面原型。 | 7,687 | 689 | 2026-12-04 | 91.1 | MIT |
| [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) | 本地桌面设计 Agent，将提示转为可预览的设计产物，允许连接自选模型。 | 8,320 | 150 | 2026-11-28 | 82.8 | MIT |
| [GitHub Replica](https://github.com/github/replica) · ★用户参考 | 使用团队已有组件、模式和设计指导，通过 GitHub Copilot 生成并迭代交互原型。 | 454 | 173 | 2026-12-04 | 75.2 | MIT |
| [LangChain Content Studio](https://github.com/langchain-ai/design-agent) | 面向团队的品牌设计 Agent，从 Slack 接收素材与需求，交付平面图、演示或动态内容。 | 795 | 80 | 2026-12-03 | 72.5 | Apache-2.0 |
| [fx0](https://github.com/vercel-labs/fx0) | 基于 libfx 的轻量设计 Agent，用自然语言迭代并导出单文件 HTML 页面。 | 450 | 134 | 2026-11-18 | 69.6 | Apache-2.0 |

### 可编辑画布与矢量设计

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Penpot](https://github.com/penpot/penpot) | 可自托管的协作设计平台，提供设计 token、组件和 MCP 接口衔接设计与代码。 | 63,159 | 1,701 | 2026-12-04 | 98.3 | MPL-2.0 |
| [OpenPencil（open-pencil）](https://github.com/open-pencil/open-pencil) | 具备 AI、CLI 与 MCP 的可编程设计编辑器，可打开 .fig 与 .pen 文件。 | 10,322 | 1,717 | 2026-12-05 | 92.1 | MIT |
| [OpenPencil（ZSeven-W）](https://github.com/ZSeven-W/openpencil) | 将自然语言转为画布里的可编辑界面，支持多个 Agent 并行设计和 MCP 操作。 | 7,444 | 784 | 2026-11-25 | 88.4 | MIT |
| [Onlook](https://github.com/onlook-dev/onlook) | 本地优先的代码可视化编辑器，由 Claude Code 或 Codex 等现有 Agent 在项目中工作。 | 28,167 | 104 | 2026-12-05 | 86.8 | Apache-2.0 |
| [Velloo](https://github.com/velloo-design/velloo) | 让 coding agent 使用现有应用组件在本地画布探索多个方向，再将选中的设计写回应用。 | 11 | 201 | 2026-12-04 | 63.4 | Apache-2.0 |

### 前端设计、动效与审查 Skills

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | 为 coding agent 提供设计词汇、精修、批评与审查命令，用于迭代已有界面。 | 122,067 | 2,704 | 2026-12-05 | 100.0 | Apache-2.0 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 单个 design-taste-frontend 技能（tasteskill 2.5.1）：让 coding agent 用一套设计系统做出 figma.com、x.ai 水准的公司官网，并在无头浏览器的四个断点上自查成品。 | 125,625 | 167 | 2026-11-26 | 91.7 | MIT |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 为多个前端技术栈提供风格、配色、排版和设计系统建议的 Agent Skill。 | 158,783 | 100 | 2026-12-05 | 91.0 | MIT |
| [Hallmark](https://github.com/Nutlope/hallmark) | Together AI 出品的反 AI 味设计技能：从 50 套材料化主题里发三套、按页面业务目标搭结构，用 Floor/Reflex 分级闸门卡住对比度、焦点、减弱动效、编造事实与手机端破版。 | 66,897 | 146 | 2026-11-11 | 85.9 | MIT |
| [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit) | 将 OpenDesign 的设计 Skills、品牌设计系统与示例移植到 coding agent 内使用。 | 1,238 | 478 | 2026-12-02 | 83.8 | MIT |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) · ★用户参考 | 为设计师和工程师提供 UI 与动效 Skills，覆盖动效选择、审查和性能改进。 | 62,770 | 23 | 2026-12-02 | 80.6 | MIT |
| [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) | 16 个界面工程技能合集：better-interface/ui/motion/typography/colors/accessibility/layout/writing 审查与修订，interface-review 查分支与 PR，break/state-machine/variant 压测与变体，build-design 从 Figma 或设计图实现。 | 13,557 | 85 | 2026-11-19 | 79.1 | MIT |
| [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) · 许可注意 | 从 brief 到可交付 SVG 与品牌规范的 logo 设计技能，附 1,400+ 真实 logo 参考库、几何与光学修正规则和无依赖 Python 检查工具。 | 8,527 | 32 | 2026-11-13 | 70.8 | MIT（代码与技能）+ 第三方商标 logo 库除外 |
| [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) | 聚焦界面细节的 agent 技能：动效、字体、图标、hover 状态、光学对齐与同心圆角等，一条 skills CLI 命令安装。 | 4,464 | 4 | 2026-12-02 | 62.4 | MIT |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | 逆向复刻网页动效的 Claude Code 技能：录制参考站点/录屏/ GIF，逐帧拆出时长、缓动与错峰表，用项目已有的 CSS、Framer Motion、GSAP 或 three.js 重建，再录一遍对比像素与时序。 | 3,233 | 20 | 2026-10-31 | 62.3 | MIT |
| [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill) | LottieFiles 出的通用动效原则技能：先定时机、缓动、编排与情绪意图再写代码，含 8 步清单、动效人格原型、时长/缓动查表与 UI 版迪士尼 12 原则。 | 4,137 | 5 | 2026-11-19 | 60.0 | MIT |
| [cc-skills](https://github.com/samber/cc-skills) | 跨领域 Agent Skills 合集，按需加载；设计线里的 frontend-design-deslop 负责去掉前端的“AI 味”。 | 370 | 7 | 2026-12-01 | 56.2 | MIT |
| [Better Design](https://github.com/Moddingflow/better-design) | 给 coding agent 一套可复用的界面设计流程：产品专属艺术指导、共享 DESIGN.md、量化排版与控件规格，并附校验脚本与可点击演示。 | 119 | 9 | 2026-10-27 | 45.9 | MIT |
| [Scroll World](https://github.com/oso95/scroll-world) | 把任意品牌做成滚动驱动的「飞越世界」落地页：AI 生成等距场景静帧与镜头飞行视频，按帧对齐拼成一条无缝长镜头，滚动只驱动时间轴。 | 11,545 | 0 | 2026-07-29 | 38.5 | MIT |
| [Frontend AI Skills](https://github.com/JustineBijuPaul/frontend-ai-skills) | 可按需加载的模块化前端 Skills，覆盖动效、交互和可访问性等主题。 | 13 | 0 | 2026-09-04 | 18.2 | MIT |

### 设计系统与 DESIGN.md

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) | 面向 Google Stitch 的官方技能和插件集合，连接 Agent 与其设计流程。 | 16,477 | 60 | 2026-12-04 | 81.8 | Apache-2.0 |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | 汇集可复用的 DESIGN.md 参考文档，为 Agent 提供品牌风格、排版、色彩和组件约定。 | 133,461 | 10 | 2026-12-02 | 77.9 | MIT |
| [StyleSeed](https://github.com/bitjaru/styleseed) | 为产品生成起步设计系统（外观、配色、字阶、间距、圆角、动效），把决定锁进 STYLESEED.md 与 CSS token，并让 coding agent 在后续每个页面按 74 条 craft rules 和 0–100 打分闸门守住它。 | 1,082 | 98 | 2026-11-30 | 73.8 | MIT |
| [Google DESIGN.md](https://github.com/google-labs-code/design.md) | 视觉身份描述规范，将机器可读的设计 token 和供 Agent 阅读的设计原则放在同一文件。 | 29,469 | 9 | 2026-11-18 | 69.4 | Apache-2.0 |
| [extract-design-system](https://github.com/arvindrk/extract-design-system) | 从任意公开网站逆向出颜色、字体、间距、圆角与阴影等 design tokens，输出 W3C 兼容 tokens.json 与 CSS 自定义属性文件。 | 368 | 0 | 2026-06-19 | 24.4 | MIT |

### 设计转代码与 MCP 桥接

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template) | 给 coding agent 一个网址，按 Map→Observe→Build→Compare 四步把站点复刻成可编辑的 Next.js 16 + shadcn/ui + Tailwind v4 代码。 | 40,615 | 21 | 2026-11-26 | 76.9 | MIT |
| [Figma MCP 官方指南](https://github.com/figma/mcp-server-guide) · 许可注意 | Figma 官方接入指南，说明 Agent 获取设计上下文及部分远程写入工作流。 | 2,274 | 31 | 2026-12-03 | 71.0 | 未确认 |
| [Screenshot to Code](https://github.com/abi/screenshot-to-code) | 利用模型将截图、原型、Figma 设计或屏幕录制转为界面代码。 | 81,576 | 6 | 2026-11-15 | 70.4 | MIT |
| [Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP) | 向 coding agent 提供 Figma 文件的设计上下文，辅助实现已有界面。 | 16,384 | 0 | 2026-06-24 | 37.8 | MIT |
| [Talk to Figma MCP](https://github.com/grab/cursor-talk-to-figma-mcp) | 通过 MCP 服务、Figma 插件和 WebSocket 桥让 Agent 读取与修改 Figma 设计。 | 7,146 | 0 | 2026-07-26 | 36.6 | MIT |

### 图解与视觉表达

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Archify](https://github.com/tt-a1i/archify) · 许可注意 | 把想法、问题或代码库变成可交互 HTML 图：10 种图型、4 种一页式答案、架构诊断与带 1080p 视频的故事讲解，产物是自包含 HTML。 | 103,375 | 2,832 | 2026-12-01 | 99.1 | Apache-2.0 + 历史 MIT 授权、DeepSeek Harness 适配器 MIT |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) · ★用户参考 | 将架构、流程、数据等图解输出为带品牌样式的自包含 HTML/SVG。 | 79,189 | 386 | 2026-12-01 | 96.9 | MIT |
| [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw) | 提供可读写的 Excalidraw 画布，通过 CLI、Skill 或 MCP 修改并保存图解。 | 2,718 | 34 | 2026-11-28 | 70.8 | MIT |
| [Spotkit](https://github.com/Devesh-Shirsath/spotkit) | 把功能描述转成真正 SVG（不是位图）的抽象产品插图技能：先问功能实际做什么、表达何种关系，再选 2-5 个 UI 原语与版式。 | 179 | 33 | 2026-10-08 | 51.1 | MIT |

### 平面与图像设计

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills) | GPT Image 生图玩法合集，含 36 种版式的电影级海报设计：按影片情绪、故事与素材选构图、设计片名与信息层级，交付方案、可复制提示词或实际图片。 | 1,785 | 53 | 2026-12-03 | 73.1 | MIT |

### 演示与文档设计

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill) | 模拟高价 PPT 设计公司流程的 Claude Code Skill：需求调研→资料搜集→大纲→策划稿→HTML 设计稿→SVG+PPTX 后处理，把一句话变成可编辑演示稿。 | 251 | 11 | 2026-11-18 | 54.0 | MIT |
| [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) | 用 coding agent 做 HTML 演示：单文件内联 CSS/JS、零依赖，先给三张风格预览再定稿，可把 PPTX 转成网页，并附 PDF 导出脚本。 | 33,776 | 0 | 2026-06-23 | 40.3 | MIT |

### 论文、基准与数据集

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [DesignBench](https://github.com/WebPAI/DesignBench) · 许可注意 | 用于评估多框架前端代码生成、编辑与修复的研究基准。 | 62 | 0 | 2026-07-27 | 20.2 | 未确认 |
| [Design2Code](https://github.com/NoviScl/Design2Code) | 以真实网页的截图到代码为任务，提供数据与自动评估工具。 | 605 | 0 | 2024-11-02 | 22.3 | MIT |
| [WebDesignAgent](https://github.com/DAMO-NLP-SG/WebDesignAgent) | 网站生成研究原型，展示由描述、参考布局、图像和反馈驱动的设计流程。 | 267 | 0 | 2024-09-20 | 19.4 | Apache-2.0 |

### 历史与归档项目

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [SuperDesign IDE 扩展（旧版）](https://github.com/superdesigndev/superdesign) · 归档/历史 · 许可注意 | 保留原开放代码的 IDE 界面设计扩展，当前同名产品已改为 Web 应用。 | 7,669 | 0 | 2026-06-29 | 35.4 | AGPL-3.0 + 商业条款 |
| [Penpot MCP（旧仓库）](https://github.com/penpot/penpot-mcp) · 归档/历史 | 历史独立仓库的内容已并入 Penpot 主仓库的 mcp 目录。 | 538 | 0 | 2026-03-19 | 23.2 | MPL-2.0 |

## 怎么选

- 已有组件库，需要让团队生成交互原型：先看 [GitHub Replica](https://github.com/github/replica)；它依赖 GitHub Copilot app。希望自行选择 Agent 或模型时，看 [OpenDesign](https://github.com/nexu-io/open-design)。
- 已有网页或设计文件，需要继续编辑：代码工作区看 [Onlook](https://github.com/onlook-dev/onlook)；需要设计文件读写与脚本控制，看 [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil)。
- 已有页面，只想改善动效或设计质量：动效看 [Emil Kowalski Skills](https://github.com/emilkowalski/skills)，布局和可访问性审查可先试 [Impeccable](https://github.com/pbakaus/impeccable)，再用实际浏览器、键盘和辅助技术验证。
- 需要带品牌样式的架构图，或需要 Agent 在画布上反复编辑：分别看 [Diagram Design](https://github.com/cathrynlavery/diagram-design) 和 [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw)。
- 只有一句话、要能继续编辑的 PPTX 演示稿：看 [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill)；交付前先核对导出依赖与上游署名。
- 要海报、封面或社交图文这类平面成品：看 [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills)；实际成图依赖宿主环境的图像生成工具，片名、商标与发行信息不得编造。
- 想在多个 Agent 中复用同一视觉语言：先用 [DESIGN.md 规范](https://github.com/google-labs-code/design.md) 写出颜色、排版和布局规则；第三方品牌样例只作参考。

首次试用建议选一个可公开的页面或图解，核对交付物能否继续编辑，检查字体和远程模型的数据路径，再用同一输入比较备选项目。

## 数据与维护

- [项目详表与固定版本证据](docs/projects.md)
- [综合、Star、活跃度、最近提交排序](docs/rankings.md)
- [论文与基准](docs/research.md)
- [检索与收录决策](../../research/README.md)
- [排序方法](docs/methodology.md)
- [贡献指南](CONTRIBUTING.md)

## 许可

本目录原创整理与脚本采用 [MIT](../../LICENSE)。链接项目、托管服务、数据集、素材和字体遵循各自条款。部分维护脚本沿用 [视频合集](https://github.com/ZanePoe/awesome_ai_video_creation) 的 MIT 实现。

本目录的核验记录与收录决策保留核验当时的原文（中文），用于审计每条判断的来源和当时的措辞；`research/` 目录与变更记录不做机器翻译。

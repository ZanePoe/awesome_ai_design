🌐 **English** · [简体中文](locales/zh/README.md) · [Español](locales/es/README.md) · [हिन्दी](locales/hi/README.md) · [Français](locales/fr/README.md)

# Awesome AI Design

An AI design catalogue for designers, product teams and coding agents. It collects reusable design Skills, runnable design agents, editors and bridging tools, plus the papers and benchmarks behind the research conclusions.

Here, "AI design" means agents taking part in creating, modifying, reviewing or handing off interfaces, prototypes, vector graphics, diagrams, presentations, posters and other graphic artwork, or design systems. Pure text-to-image models, general coding agents and SaaS without a verifiable repository are not listed as core tools. Official integration guides and design-system indexes are marked separately; the existing [AI video catalogue](https://github.com/ZanePoe/awesome_ai_video_creation) covers video generation and editing.

## Jump to a category

[Design agents and prototyping workbenches](#design-agents-and-prototyping-workbenches) · [Editable canvas and vector design](#editable-canvas-and-vector-design) · [Front-end design, motion and review Skills](#front-end-design-motion-and-review-skills) · [Design systems and DESIGN.md](#design-systems-and-designmd) · [Design-to-code and MCP bridges](#design-to-code-and-mcp-bridges) · [Diagrams and visual expression](#diagrams-and-visual-expression) · [Graphic and image design](#graphic-and-image-design) · [Presentations and document design](#presentations-and-document-design) · [Papers, benchmarks and datasets](#papers-benchmarks-and-datasets) · [Historical and archived projects](#historical-and-archived-projects)

## Current coverage

**47 projects, of which 4 are user-reference projects and 43 were added in this round.** Feature verification: 2026-12-03; metrics snapshot: `2026-12-10T17:17:15+00:00` (UTC).

Within each category, projects are first tiered by maintenance status, then ranked by a blend of stars (40%), 90-day default-branch commits (35%) and recency of the last commit (25%). The maintenance score does not represent design quality, model capability, accessibility or production readiness.

## Active core projects at a glance

Shows only core candidates with a verified open license and commits in the last 90 days; restricted-license projects, research benchmarks and adjacent tools are excluded from this table.

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score |
| --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary, polish, critique and review commands for coding agents iterating on existing interfaces. | 124,913 | 3,288 | 2026-12-10 | 100.0 |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | Outputs architecture, flow and data diagrams as self-contained HTML/SVG with brand styling. | 81,274 | 434 | 2026-12-10 | 98.5 |
| [Penpot](https://github.com/penpot/penpot) | Self-hostable collaborative design platform with design tokens, components and an MCP interface bridging design and code. | 63,365 | 1,686 | 2026-12-10 | 98.4 |
| [OpenDesign](https://github.com/nexu-io/open-design) | Generate design-system-compliant prototypes with a local coding agent or OpenDesign Cloud, then share and iterate on a team workbench. | 111,824 | 294 | 2026-12-10 | 96.9 |
| [OpenPencil (open-source design editor)](https://github.com/open-pencil/open-pencil) | Programmable design editor with AI, CLI and MCP that opens .fig and .pen files. | 10,600 | 1,748 | 2026-12-10 | 92.1 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Agent Skill offering style, color, typography and design-system guidance across multiple front-end stacks. | 162,101 | 106 | 2026-12-10 | 91.2 |
| [OpenPencil (AI-native vector design tool)](https://github.com/ZSeven-W/openpencil) | Turns natural language into editable interfaces on the canvas, with parallel multi-agent design and MCP operations. | 7,523 | 818 | 2026-12-10 | 90.9 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | One skill, design-taste-frontend (tasteskill 2.5.1): it makes coding agents build company sites at the figma.com and x.ai level from a single design system, then checks the result in headless Chrome at four breakpoints. | 127,909 | 165 | 2026-11-26 | 90.2 |
| [Onlook](https://github.com/onlook-dev/onlook) | Local-first visual code editor in which existing agents such as Claude Code or Codex work inside your project. | 28,269 | 136 | 2026-12-10 | 88.1 |
| [Hallmark](https://github.com/Nutlope/hallmark) | An anti-AI-slop design skill from Together AI: it deals three of fifty material themes, builds the page around what the product must do, and enforces tiered Floor and Reflex gates on contrast, focus, reduced motion, invented facts and broken phone layouts. | 69,187 | 146 | 2026-11-11 | 84.9 |
| [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) | Sixteen interface-engineering skills: better-interface, better-ui, better-motion, better-typography, better-colors, better-accessibility, better-layout and better-writing review and fix screens, interface-review checks branches and pull requests, break, state-machine and variant stress-test components, and build-design implements from a Figma file or design image. | 13,943 | 106 | 2026-12-10 | 84.3 |
| [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) | Local desktop design agent that turns prompts into previewable design artifacts and lets you connect models of your choice. | 8,339 | 158 | 2026-12-08 | 84.2 |

## Category index

`★User reference` marks projects provided directly by the user. Each repository appears in one primary category only; the project detail table records dependencies and limitations.

| Category | Count | Top projects by maintenance rank |
| --- | --- | --- |
| Design agents and prototyping workbenches | 5 | OpenDesign, Open CoDesign, GitHub Replica |
| Editable canvas and vector design | 5 | Penpot, OpenPencil (open-source design editor), OpenPencil (AI-native vector design tool) |
| Front-end design, motion and review Skills | 15 | Impeccable, UI UX Pro Max, Taste Skill |
| Design systems and DESIGN.md | 5 | Stitch Design Skills, Awesome DESIGN.md, Google DESIGN.md |
| Design-to-code and MCP bridges | 5 | AI Website Cloner Template, Figma MCP Server Guide, Screenshot to Code |
| Diagrams and visual expression | 4 | Archify, Diagram Design, Excalidraw MCP Server |
| Graphic and image design | 1 | Vane GPT Image Skills |
| Presentations and document design | 2 | PPT Agent Skill, Frontend Slides |
| Papers, benchmarks and datasets | 3 | DesignBench, Design2Code, WebDesignAgent |
| Historical and archived projects | 2 | SuperDesign IDE Extension (legacy), Penpot MCP Server (archived repository) |

### Design agents and prototyping workbenches

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenDesign](https://github.com/nexu-io/open-design) · ★User reference | Generate design-system-compliant prototypes with a local coding agent or OpenDesign Cloud, then share and iterate on a team workbench. | 111,824 | 294 | 2026-12-10 | 96.9 | Apache-2.0 |
| [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) | Local desktop design agent that turns prompts into previewable design artifacts and lets you connect models of your choice. | 8,339 | 158 | 2026-12-08 | 84.2 | MIT |
| [GitHub Replica](https://github.com/github/replica) · ★User reference | Generate and iterate interactive prototypes with GitHub Copilot using the team's existing components, patterns and design guidance. | 556 | 412 | 2026-12-10 | 80.8 | MIT |
| [LangChain Content Studio](https://github.com/langchain-ai/design-agent) | Brand design agent for teams that receives assets and requests from Slack and delivers wireframes, presentations or dynamic content. | 812 | 87 | 2026-12-10 | 73.3 | Apache-2.0 |
| [fx0](https://github.com/vercel-labs/fx0) | Lightweight design agent built on libfx that iterates through natural language and exports single-file HTML pages. | 451 | 134 | 2026-11-18 | 68.3 | Apache-2.0 |

### Editable canvas and vector design

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Penpot](https://github.com/penpot/penpot) | Self-hostable collaborative design platform with design tokens, components and an MCP interface bridging design and code. | 63,365 | 1,686 | 2026-12-10 | 98.4 | MPL-2.0 |
| [OpenPencil (open-source design editor)](https://github.com/open-pencil/open-pencil) | Programmable design editor with AI, CLI and MCP that opens .fig and .pen files. | 10,600 | 1,748 | 2026-12-10 | 92.1 | MIT |
| [OpenPencil (AI-native vector design tool)](https://github.com/ZSeven-W/openpencil) | Turns natural language into editable interfaces on the canvas, with parallel multi-agent design and MCP operations. | 7,523 | 818 | 2026-12-10 | 90.9 | MIT |
| [Onlook](https://github.com/onlook-dev/onlook) | Local-first visual code editor in which existing agents such as Claude Code or Codex work inside your project. | 28,269 | 136 | 2026-12-10 | 88.1 | Apache-2.0 |
| [Velloo](https://github.com/velloo-design/velloo) | Lets coding agents explore multiple directions on a local canvas using existing app components, then write the chosen design back into the app. | 11 | 167 | 2026-12-10 | 62.4 | Apache-2.0 |

### Front-end design, motion and review Skills

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary, polish, critique and review commands for coding agents iterating on existing interfaces. | 124,913 | 3,288 | 2026-12-10 | 100.0 | Apache-2.0 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Agent Skill offering style, color, typography and design-system guidance across multiple front-end stacks. | 162,101 | 106 | 2026-12-10 | 91.2 | MIT |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | One skill, design-taste-frontend (tasteskill 2.5.1): it makes coding agents build company sites at the figma.com and x.ai level from a single design system, then checks the result in headless Chrome at four breakpoints. | 127,909 | 165 | 2026-11-26 | 90.2 | MIT |
| [Hallmark](https://github.com/Nutlope/hallmark) | An anti-AI-slop design skill from Together AI: it deals three of fifty material themes, builds the page around what the product must do, and enforces tiered Floor and Reflex gates on contrast, focus, reduced motion, invented facts and broken phone layouts. | 69,187 | 146 | 2026-11-11 | 84.9 | MIT |
| [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) | Sixteen interface-engineering skills: better-interface, better-ui, better-motion, better-typography, better-colors, better-accessibility, better-layout and better-writing review and fix screens, interface-review checks branches and pull requests, break, state-machine and variant stress-test components, and build-design implements from a Figma file or design image. | 13,943 | 106 | 2026-12-10 | 84.3 | MIT |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) · ★User reference | UI and motion Skills for designers and engineers, covering motion choices, review and performance improvements. | 64,419 | 29 | 2026-12-10 | 82.6 | MIT |
| [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit) | Ports OpenDesign's design Skills, brand design system and examples for use inside coding agents. | 1,250 | 478 | 2026-12-02 | 82.3 | MIT |
| [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) · License caution | A logo-design skill running from brief to deliverable SVG and brand guidelines, with a 1,400+ real-logo reference library, geometry and optical correction rules and dependency-free Python checks. | 9,048 | 33 | 2026-12-07 | 75.7 | MIT (code and skills) + third-party trademarked logo library excluded |
| [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) | An agent skill for the small details that make interfaces feel better: animation, typography, icons, hover states, optical alignment and concentric radii, installed with one skills CLI command. | 4,582 | 5 | 2026-12-10 | 64.2 | MIT |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | A Claude Code skill for reverse-engineering web motion: record a reference site, screen recording or GIF, break it down frame by frame into timing, easing and stagger tables, rebuild it with the project's existing CSS, Framer Motion, GSAP or three.js, then record again to compare pixels and timing. | 3,701 | 20 | 2026-10-31 | 61.7 | MIT |
| [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill) | A general-purpose motion-design skill from LottieFiles: establish timing, easing, choreography and emotional intent before coding, with an eight-step checklist, motion archetypes, duration/easing lookup tables and a UI-focused take on Disney's 12 principles. | 4,399 | 5 | 2026-11-19 | 59.0 | MIT |
| [cc-skills](https://github.com/samber/cc-skills) | Cross-domain collection of agent skills loaded on demand; its frontend-design-deslop skill strips the generic AI look from web frontends. | 382 | 4 | 2026-12-01 | 52.2 | MIT |
| [Better Design](https://github.com/Moddingflow/better-design) | A repeatable interface-design process for coding agents: product-specific art direction, a shared DESIGN.md, measured typography and control specs, plus validation scripts and a clickable demo. | 123 | 9 | 2026-10-27 | 45.0 | MIT |
| [Scroll World](https://github.com/oso95/scroll-world) | Turns any brand into a scroll-scrubbed fly-through landing page: AI-generated isometric scene stills and camera-flight clips are frame-locked into one seamless long take, and scrolling only drives the timeline. | 11,762 | 0 | 2026-07-29 | 38.2 | MIT |
| [Frontend AI Skills](https://github.com/JustineBijuPaul/frontend-ai-skills) | Modular front-end Skills loaded on demand, covering motion, interaction, accessibility and related topics. | 13 | 0 | 2026-09-04 | 17.7 | MIT |

### Design systems and DESIGN.md

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) | Official skills and plugins collection for Google Stitch, connecting agents to its design workflow. | 17,702 | 70 | 2026-12-10 | 82.9 | Apache-2.0 |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | Collection of reusable DESIGN.md reference documents giving agents brand style, typography, color and component conventions. | 138,581 | 11 | 2026-12-06 | 77.9 | MIT |
| [Google DESIGN.md](https://github.com/google-labs-code/design.md) | Visual-identity specification that puts machine-readable design tokens and agent-readable design principles in one file. | 29,865 | 14 | 2026-12-09 | 75.8 | Apache-2.0 |
| [StyleSeed](https://github.com/bitjaru/styleseed) | Builds a starting design system for a product (look, palette, type scale, spacing, radius, motion), locks the decisions in STYLESEED.md and CSS tokens, and keeps a coding agent to them on every screen through 74 craft rules and a 0-100 scored gate. | 1,091 | 93 | 2026-12-05 | 73.4 | MIT |
| [extract-design-system](https://github.com/arvindrk/extract-design-system) | Reverse-engineers design tokens - colors, typography, spacing, radius and shadows - from any public website and emits W3C-compatible tokens.json plus a CSS custom-properties file. | 389 | 0 | 2026-06-19 | 24.3 | MIT |

### Design-to-code and MCP bridges

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template) | Give a coding agent a URL and it recreates the site as editable Next.js 16, shadcn/ui and Tailwind v4 code through four steps: map, observe, build, compare. | 40,982 | 21 | 2026-11-26 | 75.6 | MIT |
| [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide) · License caution | Official Figma integration guide describing how agents obtain design context and some remote write workflows. | 2,558 | 31 | 2026-12-09 | 71.5 | Unverified |
| [Screenshot to Code](https://github.com/abi/screenshot-to-code) | Uses models to turn screenshots, prototypes, Figma designs or screen recordings into interface code. | 81,730 | 6 | 2026-11-15 | 69.2 | MIT |
| [Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP) | Provides coding agents with design context from Figma files to help implement existing interfaces. | 16,425 | 0 | 2026-06-24 | 37.5 | MIT |
| [Talk to Figma MCP](https://github.com/grab/cursor-talk-to-figma-mcp) | Lets agents read and modify Figma designs through an MCP server, a Figma plugin and a WebSocket bridge. | 7,160 | 0 | 2026-07-26 | 36.3 | MIT |

### Diagrams and visual expression

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Archify](https://github.com/tt-a1i/archify) · License caution | Turns an idea, a question or a codebase into interactive HTML visuals: 10 diagram types, one-page answers in 4 styles, architecture diagnosis and story walkthroughs with 1080p video, delivered as a self-contained HTML file. | 107,331 | 3,032 | 2026-12-10 | 99.8 | Apache-2.0 + historical MIT grants, DeepSeek Harness adapter MIT |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) · ★User reference | Outputs architecture, flow and data diagrams as self-contained HTML/SVG with brand styling. | 81,274 | 434 | 2026-12-10 | 98.5 | MIT |
| [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw) | Provides a readable, writable Excalidraw canvas that modifies and saves diagrams via CLI, Skill or MCP. | 2,742 | 31 | 2026-11-28 | 68.9 | MIT |
| [Spotkit](https://github.com/Devesh-Shirsath/spotkit) | A Claude Code skill that turns a feature description into real SVG abstract product illustrations, first working out what the feature does and which relationship it expresses, then picking 2-5 UI primitives and a layout. | 183 | 4 | 2026-10-08 | 39.6 | MIT |

### Graphic and image design

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills) | A collection of GPT Image skills including a cinematic poster designer with 36 layouts: it picks composition and typographic hierarchy from the film's mood, story and assets, and delivers a plan, a copy-ready prompt or an actual image. | 1,990 | 53 | 2026-12-03 | 72.0 | MIT |

### Presentations and document design

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill) | A Claude Code Skill that runs the workflow of a high-end presentation studio: research, source gathering, outline, deck plan, HTML slide design, then post-processing into SVG and editable PPTX, from one sentence to a deliverable deck. | 258 | 11 | 2026-11-18 | 52.9 | MIT |
| [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) | A coding-agent skill for HTML presentations: single files with inline CSS and JS and zero dependencies, three visual style previews before the deck is built, PowerPoint-to-web conversion and a PDF export script. | 34,259 | 0 | 2026-06-23 | 40.1 | MIT |

### Papers, benchmarks and datasets

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [DesignBench](https://github.com/WebPAI/DesignBench) · License caution | Research benchmark evaluating multi-framework front-end code generation, editing and repair. | 62 | 0 | 2026-07-27 | 19.9 | Unverified |
| [Design2Code](https://github.com/NoviScl/Design2Code) | Screenshot-to-code research on real web pages, with datasets and automatic evaluation tooling. | 605 | 0 | 2024-11-02 | 22.3 | MIT |
| [WebDesignAgent](https://github.com/DAMO-NLP-SG/WebDesignAgent) | Website-generation research prototype showing a design flow driven by descriptions, reference layouts, images and feedback. | 266 | 0 | 2024-09-20 | 19.4 | Apache-2.0 |

### Historical and archived projects

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [SuperDesign IDE Extension (legacy)](https://github.com/superdesigndev/superdesign) · Archived/historical · License caution | IDE interface-design extension preserving the original open code; the current same-name product is now a web app. | 7,676 | 0 | 2026-06-29 | 35.1 | AGPL-3.0 + commercial terms |
| [Penpot MCP Server (archived repository)](https://github.com/penpot/penpot-mcp) · Archived/historical | The contents of this historical standalone repository have been merged into the mcp directory of the main Penpot repository. | 539 | 0 | 2026-03-19 | 23.2 | MPL-2.0 |

## How to choose

- You have a component library and need the team to generate interactive prototypes: start with [GitHub Replica](https://github.com/github/replica); it depends on the GitHub Copilot app. When you want to choose the agent or model yourself, look at [OpenDesign](https://github.com/nexu-io/open-design).
- You have an existing web page or design file to keep editing: for a code workspace, see [Onlook](https://github.com/onlook-dev/onlook); for reading and writing design files with scripted control, see [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil).
- You only want better motion or design quality on existing pages: for motion, see [Emil Kowalski Skills](https://github.com/emilkowalski/skills); for layout and accessibility review, try [Impeccable](https://github.com/pbakaus/impeccable) first, then validate in real browsers, with keyboards and assistive technology.
- You need architecture diagrams with brand styling, or agents editing repeatedly on a canvas: see [Diagram Design](https://github.com/cathrynlavery/diagram-design) and [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw) respectively.
- You only have one sentence and need a deck whose PPTX stays editable: see [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill); check the export dependencies and the upstream attribution before shipping.
- You need a poster, cover or social-image deliverable rather than an interface: see [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills); the actual image depends on the host's image-generation tools, and titles, trademarks and release facts must not be invented.
- You want to reuse one visual language across several agents: write the color, typography and layout rules first with the [DESIGN.md specification](https://github.com/google-labs-code/design.md); third-party brand samples are for reference only.

For a first trial, pick one page or diagram you can publish, check that the deliverable stays editable, inspect the data paths of fonts and remote models, then compare the alternatives with the same input.

## Data and maintenance

- [Project notes and pinned-version evidence](docs/projects.md)
- [Balanced, stars, activity and recent-commit rankings](docs/rankings.md)
- [Papers and benchmarks](docs/research.md)
- [Search and inclusion decisions](research/README.md)
- [Ranking method](docs/methodology.md)
- [Contributing guide](CONTRIBUTING.md)

## Licenses

Original curation and scripts in this catalogue use the [MIT](LICENSE) license. Linked projects, hosted services, datasets, assets and fonts follow their own terms. Some maintenance scripts reuse the MIT implementation from the [AI video catalogue](https://github.com/ZanePoe/awesome_ai_video_creation).

Verification records and inclusion decisions in this catalogue keep the wording used at verification time (Chinese), so the source and original phrasing of every judgement stay auditable; the `research/` directory and change records are not machine-translated.

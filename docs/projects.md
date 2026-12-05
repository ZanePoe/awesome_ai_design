# Project notes and evidence

Each positioning statement comes from the official README at a pinned commit; not every project was installed and run. Metrics refreshes do not automatically re-audit features or licenses.


## [OpenDesign](https://github.com/nexu-io/open-design)

Generate design-system-compliant prototypes with a local coding agent or OpenDesign Cloud, then share and iterate on a team workbench.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: Treat the local workflow, the managed Cloud and the Go plan separately; terms for models, templates and brand assets are counted separately.
- Maintenance: Commits within the last 90 days; 53 commits in 30 days, 365 commits in 90 days.
- License: [Apache-2.0](https://github.com/nexu-io/open-design/blob/23812a9d081945704e5e1cdd63b41f653c208d9a/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/nexu-io/open-design/blob/23812a9d081945704e5e1cdd63b41f653c208d9a/README.md#L30) · [Source 2](https://github.com/nexu-io/open-design/blob/23812a9d081945704e5e1cdd63b41f653c208d9a/README.md#L105).

## [Orkas](https://github.com/Orkas-AI/Orkas)

In a local desktop workspace, UIDesigner turns product requirements, screenshots or Figma references into editable HTML interface prototypes.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: The open-source build supports local prototyping. Shared projects, cloud sync and web-app publishing are part of the packaged edition. Models and reference assets have their own terms.
- Maintenance: Commits within the last 90 days; 264 commits in 30 days, 689 commits in 90 days.
- License: [MIT](https://github.com/Orkas-AI/Orkas/blob/6702f709d654478385146db8f9dfe86016360eb1/LICENSE); Open license verified. Verified the public repository’s MIT licence. It does not automatically cover external models or reference assets.
- Feature verified: 2026-12-05; [Source 1](https://github.com/Orkas-AI/Orkas/blob/6702f709d654478385146db8f9dfe86016360eb1/README.md#L54) · [Source 2](https://github.com/Orkas-AI/Orkas/blob/6702f709d654478385146db8f9dfe86016360eb1/README.md#L91).

## [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign)

Local desktop design agent that turns prompts into previewable design artifacts and lets you connect models of your choice.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: A local workspace does not mean inference runs fully offline; concrete output formats and capabilities vary by model and release.
- Maintenance: Commits within the last 90 days; 21 commits in 30 days, 150 commits in 90 days.
- License: [MIT](https://github.com/OpenCoworkAI/open-codesign/blob/1779bb5b0f15c734ff8ba06e2eb2463b5578e5b6/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/OpenCoworkAI/open-codesign/blob/1779bb5b0f15c734ff8ba06e2eb2463b5578e5b6/README.md#L7).

## [GitHub Replica](https://github.com/github/replica)

Generate and iterate interactive prototypes with GitHub Copilot using the team's existing components, patterns and design guidance.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: The local flow depends on the GitHub Copilot app, Git and Node.js, officially listed for macOS/Linux; the optional Replica Hub is team-hosted.
- Maintenance: Commits within the last 90 days; 96 commits in 30 days, 173 commits in 90 days.
- License: [MIT](https://github.com/github/replica/blob/f468721924f63d885343acf61076dacb3c3dafc0/LICENSE); Open license verified. MIT covers the project's own code; the root NOTICE.md lists SIL OFL 1.1 licenses for fonts such as Mona Sans.
- Feature verified: 2026-11-18; [Source 1](https://github.com/github/replica/blob/f468721924f63d885343acf61076dacb3c3dafc0/README.md#L7) · [Source 2](https://github.com/github/replica/blob/f468721924f63d885343acf61076dacb3c3dafc0/README.md#L53) · [Source 3](https://github.com/github/replica/blob/f468721924f63d885343acf61076dacb3c3dafc0/NOTICE.md#L3).

## [LangChain Content Studio](https://github.com/langchain-ai/design-agent)

Brand design agent for teams that receives assets and requests from Slack and delivers wireframes, presentations or dynamic content.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: The official Slack deployment path depends on Managed Deep Agents; open-source code does not mean the hosted service is free.
- Maintenance: Commits within the last 90 days; 29 commits in 30 days, 80 commits in 90 days.
- License: [Apache-2.0](https://github.com/langchain-ai/design-agent/blob/8134d7ccdc3f91a0192d45499dc368e9f89d7910/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/langchain-ai/design-agent/blob/8134d7ccdc3f91a0192d45499dc368e9f89d7910/README.md#L26).

## [fx0](https://github.com/vercel-labs/fx0)

Lightweight design agent built on libfx that iterates through natural language and exports single-file HTML pages.

- Category: Design agents and prototyping workbenches; Core candidate.
- Scope boundary: The official deployment path involves Vercel and AI Gateway; a single-file artifact is not a full product codebase.
- Maintenance: Commits within the last 90 days; 8 commits in 30 days, 134 commits in 90 days.
- License: [Apache-2.0](https://github.com/vercel-labs/fx0/blob/ebc177ea055c863f6da50bfe4241fc8381a6b0c8/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/vercel-labs/fx0/blob/ebc177ea055c863f6da50bfe4241fc8381a6b0c8/README.md#L3).

## [Penpot](https://github.com/penpot/penpot)

Self-hostable collaborative design platform with design tokens, components and an MCP interface bridging design and code.

- Category: Editable canvas and vector design; Core candidate.
- Scope boundary: The editor works standalone; the MCP is an integration capability, not a built-in generation model.
- Maintenance: Commits within the last 90 days; 708 commits in 30 days, 1701 commits in 90 days.
- License: [MPL-2.0](https://github.com/penpot/penpot/blob/14abaf93f4ec220970b07e85e915446e7a11150d/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/penpot/penpot/blob/14abaf93f4ec220970b07e85e915446e7a11150d/README.md#L47).

## [OpenPencil (open-source design editor)](https://github.com/open-pencil/open-pencil)

Programmable design editor with AI, CLI and MCP that opens .fig and .pen files.

- Category: Editable canvas and vector design; Core candidate.
- Scope boundary: Still under active development; node, font and file round-trip fidelity must be verified against real files; it is not the same repository as the similarly named ZSeven-W project.
- Maintenance: Commits within the last 90 days; 761 commits in 30 days, 1717 commits in 90 days.
- License: [MIT](https://github.com/open-pencil/open-pencil/blob/82e3d6ad5e94a6017c1b55f4fc61c58803063644/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/open-pencil/open-pencil/blob/82e3d6ad5e94a6017c1b55f4fc61c58803063644/README.md#L9).

## [OpenPencil (AI-native vector design tool)](https://github.com/ZSeven-W/openpencil)

Turns natural language into editable interfaces on the canvas, with parallel multi-agent design and MCP operations.

- Category: Editable canvas and vector design; Core candidate.
- Scope boundary: Model integration and framework export need to be verified item by item; it is a separate repository and is not merged with open-pencil for metrics.
- Maintenance: Commits within the last 90 days; 208 commits in 30 days, 784 commits in 90 days.
- License: [MIT](https://github.com/ZSeven-W/openpencil/blob/2bbc658caba5139cdfeb768b65da7f6f0080a703/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/ZSeven-W/openpencil/blob/2bbc658caba5139cdfeb768b65da7f6f0080a703/README.md#L44).

## [Onlook](https://github.com/onlook-dev/onlook)

Local-first visual code editor in which existing agents such as Claude Code or Codex work inside your project.

- Category: Editable canvas and vector design; Core candidate.
- Scope boundary: Does not ship its own model; the code license does not cover some branding, fonts and third-party assets in the repository.
- Maintenance: Commits within the last 90 days; 104 commits in 30 days, 104 commits in 90 days.
- License: [Apache-2.0](https://github.com/onlook-dev/onlook/blob/7b17f48c59adb7ac4ec30a6982e4971f22846c2b/LICENSE); Open license verified. Apache-2.0 covers the source code, but the README and NOTICE state that some fonts, logos and images are not included in the code grant.
- Feature verified: 2026-11-18; [Source 1](https://github.com/onlook-dev/onlook/blob/7b17f48c59adb7ac4ec30a6982e4971f22846c2b/README.md#L45) · [Source 2](https://github.com/onlook-dev/onlook/blob/7b17f48c59adb7ac4ec30a6982e4971f22846c2b/README.md#L148).

## [Velloo](https://github.com/velloo-design/velloo)

Lets coding agents explore multiple directions on a local canvas using existing app components, then write the chosen design back into the app.

- Category: Editable canvas and vector design; Core candidate.
- Scope boundary: Aimed mainly at design iteration for existing apps; cross-framework support and actual write-back results are untested.
- Maintenance: Commits within the last 90 days; 38 commits in 30 days, 201 commits in 90 days.
- License: [Apache-2.0](https://github.com/velloo-design/velloo/blob/8c1f140049bcc1db4e1d6d5c578eddcd2ef74e4a/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/velloo-design/velloo/blob/8c1f140049bcc1db4e1d6d5c578eddcd2ef74e4a/README.md#L12).

## [Impeccable](https://github.com/pbakaus/impeccable)

Design vocabulary, polish, critique and review commands for coding agents iterating on existing interfaces.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Skill guidance and checks are not a human design review or an accessibility certification.
- Maintenance: Commits within the last 90 days; 1792 commits in 30 days, 2704 commits in 90 days.
- License: [Apache-2.0](https://github.com/pbakaus/impeccable/blob/d41d9860b0094dcb68030657da63461212835aaa/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/pbakaus/impeccable/blob/d41d9860b0094dcb68030657da63461212835aaa/README.md#L3).

## [Taste Skill](https://github.com/Leonxlnx/taste-skill)

One skill, design-taste-frontend (tasteskill 2.5.1): it makes coding agents build company sites at the figma.com and x.ai level from a single design system, then checks the result in headless Chrome at four breakpoints.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: This repo now holds only that skill; high-end-visual-design, minimalist-ui and the imagegen family moved to the author's other repositories under the same install names. Scripts need Node 22+ and a local Chrome, Edge or Chromium, with optional ffmpeg for WebP output and the phone crop; nothing is installed and no API keys are needed, bundled Wikimedia Commons photos work offline while fetching more photos or icons uses the network. The figma.com / x.ai bar is the author's own goal, not a third-party benchmark, and the README carries sponsors plus promotion for the author's TasteCode desktop app and a no-official-token notice.
- Maintenance: Commits within the last 90 days; 11 commits in 30 days, 167 commits in 90 days.
- License: [MIT](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/LICENSE); Open license verified. Repo root LICENSE is MIT (Copyright 2026 Leonxlnx); bundled and fetched Wikimedia Commons photographs keep their own licences and attribution requirements, and the moved skill repos and the TasteCode app are licensed separately.
- Feature verified: 2026-12-03; [Source 1](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md#L74) · [Source 2](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md#L99) · [Source 3](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md#L144) · [Source 4](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md#L167).

## [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

Agent Skill offering style, color, typography and design-system guidance across multiple front-end stacks.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Rules and generated results are a design starting point; accessibility and the final implementation still need testing.
- Maintenance: Commits within the last 90 days; 56 commits in 30 days, 100 commits in 90 days.
- License: [MIT](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/7436a6e0b6dc3add7c12d5b6ef1ccd3d410dd7fd/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/7436a6e0b6dc3add7c12d5b6ef1ccd3d410dd7fd/README.md#L30).

## [Hallmark](https://github.com/Nutlope/hallmark)

An anti-AI-slop design skill from Together AI: it deals three of fifty material themes, builds the page around what the product must do, and enforces tiered Floor and Reflex gates on contrast, focus, reduced motion, invented facts and broken phone layouts.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Needs Node 18 or later, and the browser checks (sloplint --render, screenshots) need a local browser. The 755 photographs are a list of Wikimedia Commons links, not image files in the repo, and each keeps its own licence and credit. /hallmark redesign rewrites the system and layout (say keep the layout for a restyle or polish for the tells only) while /hallmark audit only reports. The theme count and the does-not-look-AI claim are the author's own, with no third-party evaluation.
- Maintenance: Commits within the last 90 days; 11 commits in 30 days, 146 commits in 90 days.
- License: [MIT](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/LICENSE); Open license verified. Repo root LICENSE is MIT; photos.json only lists links to photographs hosted on Wikimedia Commons and holds no image files, so each photograph keeps its own licence and attribution.
- Feature verified: 2026-12-03; [Source 1](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L3) · [Source 2](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L15) · [Source 3](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L23) · [Source 4](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L91) · [Source 5](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L114).

## [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit)

Ports OpenDesign's design Skills, brand design system and examples for use inside coding agents.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Not the OpenDesign desktop app; examples, brand resources and generated results must be checked under their own use conditions.
- Maintenance: Commits within the last 90 days; 164 commits in 30 days, 478 commits in 90 days.
- License: [MIT](https://github.com/feimacode/open-design-agent-kit/blob/1b3832c3452720f028a96b1bdab805ecc1aa3213/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/feimacode/open-design-agent-kit/blob/1b3832c3452720f028a96b1bdab805ecc1aa3213/README.md#L7).

## [Emil Kowalski Skills](https://github.com/emilkowalski/skills)

UI and motion Skills for designers and engineers, covering motion choices, review and performance improvements.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Rules come from the author's design-engineering practice; apply them together with user testing, reduced-motion preferences and real-device behavior.
- Maintenance: Commits within the last 90 days; 13 commits in 30 days, 23 commits in 90 days.
- License: [MIT](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/README.md#L11) · [Source 2](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/README.md#L45).

## [Jakub Krehel Skills](https://github.com/jakubkrehel/skills)

Sixteen interface-engineering skills: better-interface, better-ui, better-motion, better-typography, better-colors, better-accessibility, better-layout and better-writing review and fix screens, interface-review checks branches and pull requests, break, state-machine and variant stress-test components, and build-design implements from a Figma file or design image.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: The same author's single-skill repo make-interfaces-feel-better is catalogued separately; the topics overlap but the install names differ. afk keeps working while you are away, finding improvements and building them on a branch, and upskill studies the project and your past agent sessions to propose skills, hooks and automations, so confirm the change scope and data boundaries before enabling them. The skills supply rules and process; results still need verification in real browsers, with keyboards and assistive technology.
- Maintenance: Commits within the last 90 days; 41 commits in 30 days, 85 commits in 90 days.
- License: [MIT](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/LICENSE); Open license verified. Repo root LICENSE is MIT; external resources, fonts and sample media referenced by the skills, and the author's other skill repositories, are licensed separately.
- Feature verified: 2026-12-03; [Source 1](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/README.md#L7) · [Source 2](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/README.md#L19) · [Source 3](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/README.md#L30) · [Source 4](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/README.md#L33).

## [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill)

A logo-design skill running from brief to deliverable SVG and brand guidelines, with a 1,400+ real-logo reference library, geometry and optical correction rules and dependency-free Python checks.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: The reference library exists to study construction, typology and look-alikes and must never be copied, traced or imitated; run your own trademark clearance, the README brands are fictional; the 16 px, one-color, reversed, mirror and competitor-shelf tests come from the bundled scripts and no unified quality benchmark was run.
- Maintenance: Commits within the last 90 days; 3 commits in 30 days, 32 commits in 90 days.
- License: [MIT (code and skills) + third-party trademarked logo library excluded](https://github.com/kaankiziltug/logo-design-skill/blob/e9eaddc07895575253d6663320354a708f53e955/TRADEMARKS.md); Composite/conditional license. TRADEMARKS.md states the 1,432 logos under assets/library/svg are trademarks of their respective owners, outside the MIT grant and included for study only, with takedown on request.
- Feature verified: 2026-11-26; [Source 1](https://github.com/kaankiziltug/logo-design-skill/blob/e9eaddc07895575253d6663320354a708f53e955/README.md#L7) · [Source 2](https://github.com/kaankiziltug/logo-design-skill/blob/e9eaddc07895575253d6663320354a708f53e955/README.md#L16) · [Source 3](https://github.com/kaankiziltug/logo-design-skill/blob/e9eaddc07895575253d6663320354a708f53e955/TRADEMARKS.md#L10).

## [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better)

An agent skill for the small details that make interfaces feel better: animation, typography, icons, hover states, optical alignment and concentric radii, installed with one skills CLI command.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: It supplies detail rules and checklists rather than layout or information-architecture decisions, and effects must be verified in real browsers, with keyboard and assistive technology; the author publishes no benchmark numbers.
- Maintenance: Commits within the last 90 days; 4 commits in 30 days, 4 commits in 90 days.
- License: [MIT](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/6d9f2f1df10e8ce2ae1708598a73b0506fb98794/LICENSE); Open license verified. Repo root LICENSE is MIT; external resources, fonts and sample assets referenced by SKILL.md follow their own terms.
- Feature verified: 2026-11-26; [Source 1](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/6d9f2f1df10e8ce2ae1708598a73b0506fb98794/README.md#L7) · [Source 2](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/6d9f2f1df10e8ce2ae1708598a73b0506fb98794/README.md#L9) · [Source 3](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/6d9f2f1df10e8ce2ae1708598a73b0506fb98794/README.md#L14).

## [reanimate](https://github.com/NiazMorshed2007/reanimate)

A Claude Code skill for reverse-engineering web motion: record a reference site, screen recording or GIF, break it down frame by frame into timing, easing and stagger tables, rebuild it with the project's existing CSS, Framer Motion, GSAP or three.js, then record again to compare pixels and timing.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Requires Bun 1.1+ and supports macOS and Linux only (Windows is untested); installs a static ffmpeg in the skill directory on first run; rebuilds using the project's existing CSS, Framer Motion, GSAP or three.js, matching motion rather than appearance; typically iterates 2-5 rounds and reports remaining differences; recreating motion from other sites grants no rights to their designs, brands or assets, so check permissions before commercial use.
- Maintenance: Commits within the last 90 days; 0 commits in 30 days, 20 commits in 90 days.
- License: [MIT](https://github.com/NiazMorshed2007/reanimate/blob/3f7a55a2986a84ca2173e86ee9127eefe31d046d/LICENSE); Open license verified. Repo root LICENSE is MIT; the static ffmpeg installed with the skill and the brands and assets of referenced sites have their own licenses, and MIT grants no rights to those sites.
- Feature verified: 2026-12-03; [Source 1](https://github.com/NiazMorshed2007/reanimate/blob/3f7a55a2986a84ca2173e86ee9127eefe31d046d/README.md#L3) · [Source 2](https://github.com/NiazMorshed2007/reanimate/blob/3f7a55a2986a84ca2173e86ee9127eefe31d046d/README.md#L41) · [Source 3](https://github.com/NiazMorshed2007/reanimate/blob/3f7a55a2986a84ca2173e86ee9127eefe31d046d/README.md#L47) · [Source 4](https://github.com/NiazMorshed2007/reanimate/blob/3f7a55a2986a84ca2173e86ee9127eefe31d046d/README.md#L49).

## [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill)

A general-purpose motion-design skill from LottieFiles: establish timing, easing, choreography and emotional intent before coding, with an eight-step checklist, motion archetypes, duration/easing lookup tables and a UI-focused take on Disney's 12 principles.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Focused on UI motion—buttons, cards, modals, page transitions, micro-interactions, loading/success/error states and scroll-triggered effects—not rendered-video production; the skill is implementation-agnostic, and exporting MP4/GIF/WebM/dotLottie/Lottie JSON requires LottieFiles' hosted Creator MCP service, subject to its own terms and account requirements; its principles and lookup tables are heuristics, so effects still need checking in real browsers and with assistive technology.
- Maintenance: Commits within the last 90 days; 5 commits in 30 days, 5 commits in 90 days.
- License: [MIT](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/LICENSE); Open license verified. Repo root LICENSE is MIT; LottieFiles Creator MCP is an external hosted service, so its service terms, account requirements and export-asset rights are separate.
- Feature verified: 2026-12-03; [Source 1](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/README.md#L12) · [Source 2](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/README.md#L26) · [Source 3](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/README.md#L50) · [Source 4](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/README.md#L60).

## [cc-skills](https://github.com/samber/cc-skills)

Cross-domain collection of agent skills loaded on demand; its frontend-design-deslop skill strips the generic AI look from web frontends.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Design is only one thread alongside copywriting, Git, deep research and security scanning; the -28% style deltas in the README are the author's own evaluations, not independently reproduced; Go skills live in the separate cc-skills-golang repository.
- Maintenance: Commits within the last 90 days; 1 commits in 30 days, 7 commits in 90 days.
- License: [MIT](https://github.com/samber/cc-skills/blob/50a33836b20f690c668af557bd9ef9d07a8c7ef2/LICENSE); Open license verified. Repo root LICENSE is MIT; sites, fonts and assets referenced by individual skills stay under their own terms.
- Feature verified: 2026-11-26; [Source 1](https://github.com/samber/cc-skills/blob/50a33836b20f690c668af557bd9ef9d07a8c7ef2/README.md#L3) · [Source 2](https://github.com/samber/cc-skills/blob/50a33836b20f690c668af557bd9ef9d07a8c7ef2/README.md#L20) · [Source 3](https://github.com/samber/cc-skills/blob/50a33836b20f690c668af557bd9ef9d07a8c7ef2/README.md#L229).

## [Better Design](https://github.com/Moddingflow/better-design)

A repeatable interface-design process for coding agents: product-specific art direction, a shared DESIGN.md, measured typography and control specs, plus validation scripts and a clickable demo.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: The README states that results depend on the model, brief, project, references and available runtime tools, and that the skill supplies process, recipes and review checklists only; the blind-judged demo is the author's experiment, not a unified benchmark; third-party sources in the references (including Impeccable, Apache-2.0) keep their own licenses.
- Maintenance: Commits within the last 90 days; 0 commits in 30 days, 9 commits in 90 days.
- License: [MIT](https://github.com/Moddingflow/better-design/blob/c373ad7fa122b8c0d63b1be756443cc93a56e71d/LICENSE); Open license verified. Repo root LICENSE is MIT and the README allows commercial use provided the notice is kept; referenced third-party sources are licensed separately.
- Feature verified: 2026-11-26; [Source 1](https://github.com/Moddingflow/better-design/blob/c373ad7fa122b8c0d63b1be756443cc93a56e71d/README.md#L5) · [Source 2](https://github.com/Moddingflow/better-design/blob/c373ad7fa122b8c0d63b1be756443cc93a56e71d/README.md#L11) · [Source 3](https://github.com/Moddingflow/better-design/blob/c373ad7fa122b8c0d63b1be756443cc93a56e71d/README.md#L302).

## [Scroll World](https://github.com/oso95/scroll-world)

Turns any brand into a scroll-scrubbed fly-through landing page: AI-generated isometric scene stills and camera-flight clips are frame-locked into one seamless long take, and scrolling only drives the timeline.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Asset generation costs money and depends on external services: the Monid CLI by default (API key and balance, Seedance 2.0 billed per clip, about $27 for a six-scene 1080p chain), the Higgsfield CLI for stills and as fallback biller, plus ffmpeg/ffprobe and Python with Pillow, with the Codex CLI optional for stills on a ChatGPT subscription. The mobile option renders a second 9:16 chain and doubles video generations. Generated mp4/webp assets are not shipped in the repo. The last commit is 2026-07-29, and the skill re-checks the Monid endpoint and pricing on every build, so real cost follows the provider.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/oso95/scroll-world/blob/71cc36d3bb150248ae36a2c552f9cbf88802a79c/LICENSE); Open license verified. Repo root LICENSE is MIT and covers the skill, prompts and scrub engine; the Monid, Higgsfield, Seedance, Kling and GPT Image services and models carry their own terms, and publishability of generated assets must be checked separately.
- Feature verified: 2026-12-03; [Source 1](https://github.com/oso95/scroll-world/blob/71cc36d3bb150248ae36a2c552f9cbf88802a79c/README.md#L7) · [Source 2](https://github.com/oso95/scroll-world/blob/71cc36d3bb150248ae36a2c552f9cbf88802a79c/README.md#L49) · [Source 3](https://github.com/oso95/scroll-world/blob/71cc36d3bb150248ae36a2c552f9cbf88802a79c/README.md#L63) · [Source 4](https://github.com/oso95/scroll-world/blob/71cc36d3bb150248ae36a2c552f9cbf88802a79c/README.md#L116).

## [Frontend AI Skills](https://github.com/JustineBijuPaul/frontend-ai-skills)

Modular front-end Skills loaded on demand, covering motion, interaction, accessibility and related topics.

- Category: Front-end design, motion and review Skills; Core candidate.
- Scope boundary: Also includes general front-end engineering knowledge; focus on the design and interaction modules.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/JustineBijuPaul/frontend-ai-skills/blob/f52d23c5b8f51caefccb97ea2bc88f6db7bc6120/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/JustineBijuPaul/frontend-ai-skills/blob/f52d23c5b8f51caefccb97ea2bc88f6db7bc6120/README.md#L5).

## [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills)

Official skills and plugins collection for Google Stitch, connecting agents to its design workflow.

- Category: Design systems and DESIGN.md; Adjacent infrastructure.
- Scope boundary: The skills and plugins are open source; Stitch service capabilities, accounts and usage follow the service terms.
- Maintenance: Commits within the last 90 days; 60 commits in 30 days, 60 commits in 90 days.
- License: [Apache-2.0](https://github.com/google-labs-code/stitch-skills/blob/4cf4db8e4143b09e40f9bc887429d81f41ab3947/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/google-labs-code/stitch-skills/blob/4cf4db8e4143b09e40f9bc887429d81f41ab3947/README.md#L3).

## [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md)

Collection of reusable DESIGN.md reference documents giving agents brand style, typography, color and component conventions.

- Category: Design systems and DESIGN.md; Adjacent infrastructure.
- Scope boundary: This is a reference collection, not a generator; third-party rights such as brand identities and fonts are not covered by the repository's MIT license.
- Maintenance: Commits within the last 90 days; 2 commits in 30 days, 10 commits in 90 days.
- License: [MIT](https://github.com/VoltAgent/awesome-design-md/blob/fcc70284932276d085f01ef9f83edde90b1258cb/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/VoltAgent/awesome-design-md/blob/fcc70284932276d085f01ef9f83edde90b1258cb/README.md#L30).

## [StyleSeed](https://github.com/bitjaru/styleseed)

Builds a starting design system for a product (look, palette, type scale, spacing, radius, motion), locks the decisions in STYLESEED.md and CSS tokens, and keeps a coding agent to them on every screen through 74 craft rules and a 0-100 scored gate.

- Category: Design systems and DESIGN.md; Core candidate.
- Scope boundary: The author's stated goal is repeatable application of expert judgment, not a claim of expert-level output today, and a score does not replace human design acceptance; the +5.3 points come from 120 self-made rendered benchmark cells (Codex and Claude Code measured separately; raw rules alone were inconsistent), not a third-party benchmark; installation runs through npx skills add and needs Node.js/npm; the core skill ships no runtime dependencies while THIRD_PARTY.md lists the build and verification components with versions and licenses.
- Maintenance: Commits within the last 90 days; 53 commits in 30 days, 98 commits in 90 days.
- License: [MIT](https://github.com/bitjaru/styleseed/blob/6963076194fdefd84933d87a1a4d282fdd0a7b0f/LICENSE); Open license verified. Repo root LICENSE is MIT; THIRD_PARTY.md itemizes the build and verification components (Playwright and TypeScript are Apache-2.0, lucide-react is ISC, the rest MIT), so keep each notice when redistributing.
- Feature verified: 2026-11-26; [Source 1](https://github.com/bitjaru/styleseed/blob/6963076194fdefd84933d87a1a4d282fdd0a7b0f/README.md#L7) · [Source 2](https://github.com/bitjaru/styleseed/blob/6963076194fdefd84933d87a1a4d282fdd0a7b0f/README.md#L22) · [Source 3](https://github.com/bitjaru/styleseed/blob/6963076194fdefd84933d87a1a4d282fdd0a7b0f/README.md#L88) · [Source 4](https://github.com/bitjaru/styleseed/blob/6963076194fdefd84933d87a1a4d282fdd0a7b0f/README.md#L216).

## [Google DESIGN.md](https://github.com/google-labs-code/design.md)

Visual-identity specification that puts machine-readable design tokens and agent-readable design principles in one file.

- Category: Design systems and DESIGN.md; Core candidate.
- Scope boundary: It is a portable specification and tooling, not a design agent; host support for the specification may differ.
- Maintenance: Commits within the last 90 days; 8 commits in 30 days, 9 commits in 90 days.
- License: [Apache-2.0](https://github.com/google-labs-code/design.md/blob/db977b3c1d1f309269f43d5d17ae828d54bd6ae3/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/google-labs-code/design.md/blob/db977b3c1d1f309269f43d5d17ae828d54bd6ae3/README.md#L3).

## [extract-design-system](https://github.com/arvindrk/extract-design-system)

Reverse-engineers design tokens - colors, typography, spacing, radius and shadows - from any public website and emits W3C-compatible tokens.json plus a CSS custom-properties file.

- Category: Design systems and DESIGN.md; Core candidate.
- Scope boundary: A skills-first repository where the bundled CLI is the workflow the agent runs; extracting a live site's palette, fonts and shapes grants no rights, so output must be checked against the site's terms, font licenses and trademark law.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/arvindrk/extract-design-system/blob/1873741ba8dea755e35e6e15134f7918cd58e036/LICENSE); Open license verified. Repo root LICENSE is MIT; trademarks, fonts and assets of the extracted site fall outside it.
- Feature verified: 2026-11-26; [Source 1](https://github.com/arvindrk/extract-design-system/blob/1873741ba8dea755e35e6e15134f7918cd58e036/README.md#L15) · [Source 2](https://github.com/arvindrk/extract-design-system/blob/1873741ba8dea755e35e6e15134f7918cd58e036/README.md#L19) · [Source 3](https://github.com/arvindrk/extract-design-system/blob/1873741ba8dea755e35e6e15134f7918cd58e036/README.md#L31).

## [AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template)

Give a coding agent a URL and it recreates the site as editable Next.js 16, shadcn/ui and Tailwind v4 code through four steps: map, observe, build, compare.

- Category: Design-to-code and MCP bridges; Core candidate.
- Scope boundary: Needs Node 24+ and an agent with browser access; the author recommends Claude Code with Opus 5.5. The README's Not Intended For section rules out phishing and impersonation, passing off someone else's design as your own, and violating site terms of service; logos, brand assets and original copy stay with their owners, so clearance and ToS checks are on you before cloning. The README is sponsored by Swiftproxy residential proxies, and MIT covers only the template and skill code, never rights to the cloned site.
- Maintenance: Commits within the last 90 days; 9 commits in 30 days, 21 commits in 90 days.
- License: [MIT](https://github.com/JCodesMore/ai-website-cloner-template/blob/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d/LICENSE); Open license verified. Repo root LICENSE is MIT and covers the template and the clone-website skill only; trademarks, assets, copy and terms of service of the cloned site are outside that grant, and the README explicitly forbids phishing, impersonation and ToS violations.
- Feature verified: 2026-12-03; [Source 1](https://github.com/JCodesMore/ai-website-cloner-template/blob/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d/README.md#L7) · [Source 2](https://github.com/JCodesMore/ai-website-cloner-template/blob/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d/README.md#L77) · [Source 3](https://github.com/JCodesMore/ai-website-cloner-template/blob/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d/README.md#L89) · [Source 4](https://github.com/JCodesMore/ai-website-cloner-template/blob/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d/README.md#L106).

## [Figma MCP Server Guide](https://github.com/figma/mcp-server-guide)

Official Figma integration guide describing how agents obtain design context and some remote write workflows.

- Category: Design-to-code and MCP bridges; Adjacent infrastructure.
- Scope boundary: The repository is documentation, not a self-hostable service; read, write, seat and rate-limit rules differ.
- Maintenance: Commits within the last 90 days; 10 commits in 30 days, 31 commits in 90 days.
- License: [Unverified](https://github.com/figma/mcp-server-guide/blob/490a73c7537123cb1f0bcaced658585f0ee32fd9/README.md); License unverified. No license confirmed in the repository root; included as a public reference, not as granted reuse permission.
- Feature verified: 2026-11-18; [Source 1](https://github.com/figma/mcp-server-guide/blob/490a73c7537123cb1f0bcaced658585f0ee32fd9/README.md#L3).

## [Screenshot to Code](https://github.com/abi/screenshot-to-code)

Uses models to turn screenshots, prototypes, Figma designs or screen recordings into interface code.

- Category: Design-to-code and MCP bridges; Core candidate.
- Scope boundary: Model cost, data flow and export stack depend on configuration; visual approximation is not maintainable or accessible code.
- Maintenance: Commits within the last 90 days; 4 commits in 30 days, 6 commits in 90 days.
- License: [MIT](https://github.com/abi/screenshot-to-code/blob/f2e5bbdd1dd5d93c259548d9bccf54e2a5f06a30/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/abi/screenshot-to-code/blob/f2e5bbdd1dd5d93c259548d9bccf54e2a5f06a30/README.md#L3).

## [Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP)

Provides coding agents with design context from Figma files to help implement existing interfaces.

- Category: Design-to-code and MCP bridges; Core candidate.
- Scope boundary: Requires authorized Figma access; it is a context bridge, not a standalone canvas or an official hosted MCP.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/GLips/Figma-Context-MCP/blob/c083d65c7e002923e7cb98f4e3bdafb105e90f6d/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/GLips/Figma-Context-MCP/blob/c083d65c7e002923e7cb98f4e3bdafb105e90f6d/README.md#L28).

## [Talk to Figma MCP](https://github.com/grab/cursor-talk-to-figma-mcp)

Lets agents read and modify Figma designs through an MCP server, a Figma plugin and a WebSocket bridge.

- Category: Design-to-code and MCP bridges; Core candidate.
- Scope boundary: Check the plugin, file write permissions and connection scope; the old address sonnylazuardi/cursor-talk-to-figma-mcp redirects to this repository.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/grab/cursor-talk-to-figma-mcp/blob/ddd90f3a6d454ea0b2fc29f1b084f50fd062b880/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/grab/cursor-talk-to-figma-mcp/blob/ddd90f3a6d454ea0b2fc29f1b084f50fd062b880/README.md#L3).

## [Archify](https://github.com/tt-a1i/archify)

Turns an idea, a question or a codebase into interactive HTML visuals: 10 diagram types, one-page answers in 4 styles, architecture diagnosis and story walkthroughs with 1080p video, delivered as a self-contained HTML file.

- Category: Diagrams and visual expression; Core candidate.
- Scope boundary: The HTML opens offline and viewers need no Archify install, but external sites and map links still need network access. The skill may GET a fixed manifest for an optional update reminder (roughly every 24 hours after a successful check, exposing only ordinary HTTP metadata, never downloading or installing updates). The README carries API-reseller sponsors such as PackyCode and Infistar. Licensing is now Apache-2.0 while historical MIT grants stay in force (NOTICE, LICENSE-MIT) and the DeepSeek Harness adapter remains MIT; the software licence grants no rights to Archify trademarks and does not change ownership of your authored content.
- Maintenance: Commits within the last 90 days; 886 commits in 30 days, 2832 commits in 90 days.
- License: [Apache-2.0 + historical MIT grants, DeepSeek Harness adapter MIT](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/NOTICE); Composite/conditional license. The current LICENSE is Apache-2.0; NOTICE keeps the MIT terms for contributions received before commit 82c7e0f089a02a4d514714adf37dc2061682da5f and for already published releases (LICENSE-MIT), the separately versioned DeepSeek Harness adapter stays MIT and third-party components keep their own licences, so redistribution must retain NOTICE and the matching licence texts.
- Feature verified: 2026-12-03; [Source 1](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/README.md#L13) · [Source 2](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/README.md#L15) · [Source 3](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/README.md#L212) · [Source 4](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/README.md#L296) · [Source 5](https://github.com/tt-a1i/archify/blob/3dccf81688933b5a019b2487c806ccf2c54e840b/README.md#L567).

## [Diagram Design](https://github.com/cathrynlavery/diagram-design)

Outputs architecture, flow and data diagrams as self-contained HTML/SVG with brand styling.

- Category: Diagrams and visual expression; Core candidate.
- Scope boundary: It is an Agent Skill; copyright of imported files, third-party dependencies and accessibility need separate checks.
- Maintenance: Commits within the last 90 days; 102 commits in 30 days, 386 commits in 90 days.
- License: [MIT](https://github.com/cathrynlavery/diagram-design/blob/f6db0decea96de66b901331a0f79a8d4b147ebae/LICENSE); Open license verified. Its own code is MIT; bundled dependencies are listed in THIRD_PARTY_LICENSES.md.
- Feature verified: 2026-11-18; [Source 1](https://github.com/cathrynlavery/diagram-design/blob/f6db0decea96de66b901331a0f79a8d4b147ebae/README.md#L10) · [Source 2](https://github.com/cathrynlavery/diagram-design/blob/f6db0decea96de66b901331a0f79a8d4b147ebae/README.md#L51).

## [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw)

Provides a readable, writable Excalidraw canvas that modifies and saves diagrams via CLI, Skill or MCP.

- Category: Diagrams and visual expression; Core candidate.
- Scope boundary: Requires a matching canvas or service environment; multiplayer collaboration and export fidelity need deployment testing.
- Maintenance: Commits within the last 90 days; 3 commits in 30 days, 34 commits in 90 days.
- License: [MIT](https://github.com/yctimlin/mcp_excalidraw/blob/81720ac819d2325177cd6137c6ad41d52d0f5374/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/yctimlin/mcp_excalidraw/blob/81720ac819d2325177cd6137c6ad41d52d0f5374/README.md#L8).

## [Spotkit](https://github.com/Devesh-Shirsath/spotkit)

A Claude Code skill that turns a feature description into real SVG abstract product illustrations, first working out what the feature does and which relationship it expresses, then picking 2-5 UI primitives and a layout.

- Category: Diagrams and visual expression; Core candidate.
- Scope boundary: Aimed at monochrome abstract illustration rather than photography or rich artwork; one rule set yields twelve layouts and both themes come from twelve CSS variables; the samples use the author's own feature set, so consistency against your own brand rules still needs verifying.
- Maintenance: Commits within the last 90 days; 0 commits in 30 days, 33 commits in 90 days.
- License: [MIT](https://github.com/Devesh-Shirsath/spotkit/blob/f9b6a611e14c68a88fae44b4c67777a25b9c1d2c/LICENSE); Open license verified. Repo root LICENSE is MIT with no stated third-party carve-out; re-check the example SVGs and the icons the scripts produce before redistributing.
- Feature verified: 2026-11-26; [Source 1](https://github.com/Devesh-Shirsath/spotkit/blob/f9b6a611e14c68a88fae44b4c67777a25b9c1d2c/README.md#L4) · [Source 2](https://github.com/Devesh-Shirsath/spotkit/blob/f9b6a611e14c68a88fae44b4c67777a25b9c1d2c/README.md#L18) · [Source 3](https://github.com/Devesh-Shirsath/spotkit/blob/f9b6a611e14c68a88fae44b4c67777a25b9c1d2c/README.md#L117).

## [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills)

A collection of GPT Image skills including a cinematic poster designer with 36 layouts: it picks composition and typographic hierarchy from the film's mood, story and assets, and delivers a plan, a copy-ready prompt or an actual image.

- Category: Graphic and image design; Core candidate.
- Scope boundary: The output is raster posters, covers and social images, not interfaces or vector work; the actual image depends on whichever generation or editing tools the host environment provides, since the repository ships no API calls of its own; GIF motion, in-image text and transparent backgrounds depend on the source material and available tools; SKILL.md forbids inventing release dates, laurels, scores, studio trademarks or endorsements; the 36 layouts and the Chinese and English previews are the author's own showcase, with no third-party evaluation.
- Maintenance: Commits within the last 90 days; 53 commits in 30 days, 53 commits in 90 days.
- License: [MIT](https://github.com/VaneAi888/vane-gpt-image-skills/blob/39256f5df550354ab2248bd5ee7a76506dab9c85/LICENSE); Open license verified. Repo root LICENSE is MIT; the poster previews are author-generated samples, while reusing real titles, trademarks or third-party material still needs separate permission.
- Feature verified: 2026-11-26; [Source 1](https://github.com/VaneAi888/vane-gpt-image-skills/blob/39256f5df550354ab2248bd5ee7a76506dab9c85/README.md#L3) · [Source 2](https://github.com/VaneAi888/vane-gpt-image-skills/blob/39256f5df550354ab2248bd5ee7a76506dab9c85/README.md#L34) · [Source 3](https://github.com/VaneAi888/vane-gpt-image-skills/blob/39256f5df550354ab2248bd5ee7a76506dab9c85/docs/vane-cinematic-poster.md#L62) · [Source 4](https://github.com/VaneAi888/vane-gpt-image-skills/blob/39256f5df550354ab2248bd5ee7a76506dab9c85/skills/vane-cinematic-poster/SKILL.md#L20).

## [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill)

A Claude Code Skill that runs the workflow of a high-end presentation studio: research, source gathering, outline, deck plan, HTML slide design, then post-processing into SVG and editable PPTX, from one sentence to a deliverable deck.

- Category: Presentations and document design; Core candidate.
- Scope boundary: The 26 styles, 18 charts and the benchmarked-against-world-class-brands framing are the author's own claims with no unified evaluation; exporting SVG/PPTX needs dependencies such as Python >=3.9 and Node >=18 and without them only the HTML preview is delivered; several references directories are adapted from the upstream sunbigfly/ppt-agent-skills, so redistribution must keep the MIT notice and ATTRIBUTIONS.md; styling after real brands grants no rights to their trademarks.
- Maintenance: Commits within the last 90 days; 11 commits in 30 days, 11 commits in 90 days.
- License: [MIT](https://github.com/Akxan/ppt-agent-skill/blob/e2f97f46a2f92633d3f9b95a1a61b0a668c704b3/LICENSE); Open license verified. Repo root LICENSE is MIT, with the copyright line naming the upstream author sunbigfly (2025); ATTRIBUTIONS.md lists the references subdirectories adapted from sunbigfly/ppt-agent-skills, so keep both the license and the attribution when redistributing.
- Feature verified: 2026-11-26; [Source 1](https://github.com/Akxan/ppt-agent-skill/blob/e2f97f46a2f92633d3f9b95a1a61b0a668c704b3/README.md#L59) · [Source 2](https://github.com/Akxan/ppt-agent-skill/blob/e2f97f46a2f92633d3f9b95a1a61b0a668c704b3/README.md#L69) · [Source 3](https://github.com/Akxan/ppt-agent-skill/blob/e2f97f46a2f92633d3f9b95a1a61b0a668c704b3/README.md#L118) · [Source 4](https://github.com/Akxan/ppt-agent-skill/blob/e2f97f46a2f92633d3f9b95a1a61b0a668c704b3/ATTRIBUTIONS.md#L13).

## [Frontend Slides](https://github.com/zarazhangrui/frontend-slides)

A coding-agent skill for HTML presentations: single files with inline CSS and JS and zero dependencies, three visual style previews before the deck is built, PowerPoint-to-web conversion and a PDF export script.

- Category: Presentations and document design; Core candidate.
- Scope boundary: Decks are fixed 16:9. PPT conversion needs Python with python-pptx, and PDF export uses Playwright to screenshot each slide at 1920x1080 and combine them (installing Playwright automatically when needed), so animations are not captured. The optional Bold template pack comes from the author's other repository beautiful-html-templates and loads progressively; its templates and media need separate licence checks. The last commit is 2026-06-23, so maintenance is quieter than others in this category.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/LICENSE); Open license verified. Repo root LICENSE is MIT; the optional Bold pack points at the author's beautiful-html-templates repository, whose templates, fonts and screenshots follow that repository's terms.
- Feature verified: 2026-12-03; [Source 1](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/README.md#L3) · [Source 2](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/README.md#L25) · [Source 3](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/README.md#L27) · [Source 4](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/README.md#L578) · [Source 5](https://github.com/zarazhangrui/frontend-slides/blob/9906a34d640d2111f724544cbc50f7f130569ae1/README.md#L586).

## [DesignBench](https://github.com/WebPAI/DesignBench)

Research benchmark evaluating multi-framework front-end code generation, editing and repair.

- Category: Papers, benchmarks and datasets; Research/benchmark.
- Scope boundary: No license confirmed in the repository root yet; the paper, code and data each have separate terms of use.
- Maintenance: No commits for 91–365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [Unverified](https://github.com/WebPAI/DesignBench/blob/a1e58d66ecbf1f77848bc5529ee7bbbe33bc25ba/README.md); License unverified. No license confirmed in the repository root; included as a public reference, not as granted reuse permission.
- Feature verified: 2026-11-18; [Source 1](https://github.com/WebPAI/DesignBench/blob/a1e58d66ecbf1f77848bc5529ee7bbbe33bc25ba/README.md#L8).

## [Design2Code](https://github.com/NoviScl/Design2Code)

Screenshot-to-code research on real web pages, with datasets and automatic evaluation tooling.

- Category: Papers, benchmarks and datasets; Research/benchmark.
- Scope boundary: The code license does not replace dataset and model weight terms; its results are not mixed with the catalogue's maintenance score.
- Maintenance: No commits for over 365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [MIT](https://github.com/NoviScl/Design2Code/blob/7a575e4c33f417c4be5c64072b8f5798de0d0f99/CODE_LICENSE); Open license verified. MIT covers the code; the dataset follows the repository's DATA_LICENSE, and model weights need checking on the publication page.
- Feature verified: 2026-11-18; [Source 1](https://github.com/NoviScl/Design2Code/blob/7a575e4c33f417c4be5c64072b8f5798de0d0f99/README.md#L13).

## [WebDesignAgent](https://github.com/DAMO-NLP-SG/WebDesignAgent)

Website-generation research prototype showing a design flow driven by descriptions, reference layouts, images and feedback.

- Category: Papers, benchmarks and datasets; Research/benchmark.
- Scope boundary: Academic prototype and examples; not assumed to serve directly as a production design workbench.
- Maintenance: No commits for over 365 days; 0 commits in 30 days, 0 commits in 90 days.
- License: [Apache-2.0](https://github.com/DAMO-NLP-SG/WebDesignAgent/blob/03707c4654c1627b4f8ec254147d31495955f44e/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/DAMO-NLP-SG/WebDesignAgent/blob/03707c4654c1627b4f8ec254147d31495955f44e/README.md#L6).

## [SuperDesign IDE Extension (legacy)](https://github.com/superdesigndev/superdesign)

IDE interface-design extension preserving the original open code; the current same-name product is now a web app.

- Category: Historical and archived projects; Historical reference.
- Scope boundary: The old extension is no longer actively maintained; the current web product is not the self-hosted version of this repository.
- Maintenance: Archived / historical; 0 commits in 30 days, 0 commits in 90 days.
- License: [AGPL-3.0 + commercial terms](https://github.com/superdesigndev/superdesign/blob/49e2b9dd9615c6dae936b326b1ddb85d4f1d6f19/LICENSE); Composite/conditional license. Most files are under AGPLv3; files marked Enterprise fall under a separate commercial license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/superdesigndev/superdesign/blob/49e2b9dd9615c6dae936b326b1ddb85d4f1d6f19/README.md#L4).

## [Penpot MCP Server (archived repository)](https://github.com/penpot/penpot-mcp)

The contents of this historical standalone repository have been merged into the mcp directory of the main Penpot repository.

- Category: Historical and archived projects; Historical reference.
- Scope boundary: New users should enter through the Penpot main repository; the old repository is kept only for migration traceability.
- Maintenance: Archived / historical; 0 commits in 30 days, 0 commits in 90 days.
- License: [MPL-2.0](https://github.com/penpot/penpot-mcp/blob/73e0cd21853dd03103f7ac675042b1277ee0b736/LICENSE); Open license verified. Repository license file verified; third-party assets, fonts, data and hosted services are not automatically covered by the code license.
- Feature verified: 2026-11-18; [Source 1](https://github.com/penpot/penpot-mcp/blob/73e0cd21853dd03103f7ac675042b1277ee0b736/README.md#L2).

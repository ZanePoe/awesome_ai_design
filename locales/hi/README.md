🌐 [English](../../README.md) · [简体中文](../zh/README.md) · [Español](../es/README.md) · **हिन्दी** · [Français](../fr/README.md)

# Awesome AI Design

डिज़ाइनरों, प्रोडक्ट टीमों और coding agent के लिए AI डिज़ाइन का संकलण। इसमें पुनउपयोग-योग्य डिज़ाइन Skills, चलाने-योग्य डिज़ाइन Agent, एडिटर और ब्रिज उपकरण, तथा शोध-निष्कर्षों को दोबारा जाँचने वाले पेपर और बेंचमार्क शामिल हैं।

यहाँ "AI डिज़ाइन" से भाव है UI, प्रोटोटाइप, वेक्टर ग्राफ़िक्स, डॉयाग्राम, प्रस्तुतियाँ, पोस्टर और अन्य ग्राफ़िक कार्य या डिज़ाइन सिस्टम के निर्माण, परिवर्तन, समीक्षा और हैंडऑफ़ में Agent की भागीदारी। केवल text-to-image मॉडल, सामान्य coding agent और बिना सत्यापन-योग्य रिपॉज़िटरी वाली SaaS मुख्य उपकरण के रूप में नहीं जोड़े जाते। आधिकारिक ऑनबोर्डिंग गाइड और डिज़ाइन सिस्टम इंडेक्स अलग से चिह्नित हैं; [वीडियो संकलण](https://github.com/ZanePoe/awesome_ai_video_creation) वीडियो जनरेशन और एडिटिंग पहले से कवर करता है।

## श्रेणी पर जाएँ

[डिज़ाइन Agent और प्रोटोटाइप वर्कबेंच](#डिज़ाइन-agent-और-प्रोटोटाइप-वर्कबेंच) · [संपादन-योग्य कैनवास और वेक्टर डिज़ाइन](#संपादन-योग्य-कैनवास-और-वेक्टर-डिज़ाइन) · [फ्रंटएंड डिज़ाइन, मोशन और समीक्षा Skills](#फ्रंटएंड-डिज़ाइन-मोशन-और-समीक्षा-skills) · [डिज़ाइन सिस्टम और DESIGN.md](#डिज़ाइन-सिस्टम-और-designmd) · [डिज़ाइन-टू-कोड और MCP ब्रिज](#डिज़ाइन-टू-कोड-और-mcp-ब्रिज) · [डॉयाग्राम और विज़ुअल एक्सप्रेशन](#डॉयाग्राम-और-विज़ुअल-एक्सप्रेशन) · [ग्राफ़िक और इमेज डिज़ाइन](#ग्राफ़िक-और-इमेज-डिज़ाइन) · [प्रस्तुति और दस्तावेज़ डिज़ाइन](#प्रस्तुति-और-दस्तावेज़-डिज़ाइन) · [पेपर, बेंचमार्क और डेटासेट](#पेपर-बेंचमार्क-और-डेटासेट) · [ऐतिहासिक और संग्रहित प्रोजेक्ट](#ऐतिहासिक-और-संग्रहित-प्रोजेक्ट)

## वर्तमान संग्रह

**कुल 47 प्रोजेक्ट, जिनमें 4 उपयोगकर्ता संदर्भ प्रोजेक्ट हैं और 43 इस दौर में जोड़े गए।** फ़ंक्शन सत्यापन: 2026-12-03; मीट्रिक स्नैपशॉट: `2026-12-12T17:19:37+00:00` (UTC)।

हर श्रेणी में पहले मेंटेनेंस स्थिति के अनुसार लेयर बनाई जाती है, फिर star (40%), 90 दिन की डिफ़ॉल्ट-ब्रांच कमिट (35%) और नवीनतम कमिट (25%) मिलाकर क्रम तय होता है। मेंटेनेंस स्कोर डिज़ाइन की गुणवत्ता, मॉडल की क्षमता, एक्सेसिबिलिटी या प्रोडक्शन परिपक्वता को नहीं दर्शाता।

## सक्रिय मुख्य प्रोजेक्ट की झलक

केवल मुख्य उम्मीदवार, सत्यापित खुला लाइसेंस रखने वाले और पिछले 90 दिनों में कमिट हुए प्रोजेक्ट ही यहाँ दिखते हैं; प्रतिबंधित लाइसेंस, शोध बेंचमार्क और संलग्न उपकरण इस तालिका में नहीं आते।

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर |
| --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | coding agent के लिए डिज़ाइन शब्दावली, रिफ़ाइन, क्रिटिक और रिव्यू कमांड, मौजूदा UI को इटेरेट करने हेतु। | 125,713 | 3,363 | 2026-12-12 | 99.9 |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | आर्किटेक्चर, फ़्लो, डेटा आदि डॉयाग्राम को ब्रांड स्टाइल वाले सेल्फ-कंटेन्ड HTML/SVG में आउटपुट करता है। | 81,687 | 454 | 2026-12-12 | 98.8 |
| [Penpot](https://github.com/penpot/penpot) | सेल्फ-होस्ट-योग्य कोलैबोरेटिव डिज़ाइन प्लेटफ़ॉर्म; डिज़ाइन token, कंपोनेंट और MCP इंटरफ़ेस से डिज़ाइन और कोड जोड़ता है। | 63,424 | 1,726 | 2026-12-11 | 98.2 |
| [OpenDesign](https://github.com/nexu-io/open-design) | लोकल AI coding agent या OpenDesign Cloud से डिज़ाइन सिस्टम का पालन करने वाले प्रोटोटाइप बनाएँ, फिर टीम वर्कबेंच में साझा और इटेरेट करें। | 112,042 | 293 | 2026-12-10 | 96.3 |
| [OpenPencil (open-pencil)](https://github.com/open-pencil/open-pencil) | AI, CLI और MCP वाला प्रोग्रामेबल डिज़ाइन एडिटर, जो .fig और .pen फ़ाइलें खोल सकता है। | 10,650 | 1,747 | 2026-12-12 | 92.2 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | कई फ्रंटएंड टेकस्टैक के लिए शैली, रंग, टाइपोग्राफ़ी और डिज़ाइन सिस्टम सुझाव देने वाला Agent Skill। | 162,889 | 108 | 2026-12-12 | 91.4 |
| [OpenPencil (ZSeven-W)](https://github.com/ZSeven-W/openpencil) | नेचुरल लैंग्वेज को कैनवास पर संपादन-योग्य UI में बदलता है; कई Agent के साथ समानांतर डिज़ाइन और MCP ऑपरेशन सपोर्ट करता है। | 7,567 | 838 | 2026-12-12 | 90.9 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | एक ही skill, design-taste-frontend (tasteskill 2.5.1): coding agent को एक design system से figma.com और x.ai स्तर की कंपनी-साइट बनवाती है, फिर headless Chrome में चार breakpoints पर नतीजा जाँचती है। | 128,605 | 165 | 2026-11-26 | 89.8 |
| [Onlook](https://github.com/onlook-dev/onlook) | लोकल-फर्स्ट कोड विज़ुअल एडिटर, जिसमें Claude Code या Codex जैसे मौजूदा Agent प्रोजेक्ट के भीतर काम करते हैं। | 28,285 | 167 | 2026-12-12 | 89.4 |
| [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) | सोलह interface-engineering skills: better-interface, better-ui, better-motion, better-typography, better-colors, better-accessibility, better-layout व better-writing स्क्रीन की समीक्षा-सुधार करते हैं, interface-review branch व pull request जाँचता है, break/state-machine/variant घटकों को stress-test करते हैं, और build-design Figma फ़ाइल या डिज़ाइन इमेज से लागू करता है। | 14,050 | 107 | 2026-12-12 | 84.5 |
| [Hallmark](https://github.com/Nutlope/hallmark) | Together AI की anti-AI-slop design skill: पचास material themes में से तीन बाँटती है, पेज को प्रोडक्ट के काम के अनुसार बनाती है, और contrast, focus, reduced motion, गढ़े तथ्य व टूटे मोबाइल layout पर Floor/Reflex स्तर के gates लगाती है। | 69,697 | 146 | 2026-11-11 | 84.5 |
| [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit) | OpenDesign के डिज़ाइन Skills, ब्रांड डिज़ाइन सिस्टम और उदाहरण coding agent के अंदर इस्तेमाल के लिए पोर्ट करता है। | 1,256 | 480 | 2026-12-11 | 84.3 |

## श्रेणी सूची

`★उपयोगकर्ता संदर्भ` उन प्रोजेक्टों को दर्शाता है जो उपयोगकर्ता ने सीधे दिए थे। हर रिपॉज़िटरी केवल एक मुख्य श्रेणी में आती है; निर्भरताएँ और सीमाएँ प्रोजेक्ट विवरण तालिका में दर्ज हैं।

| श्रेणी | संख्या | मेंटेनेंस क्रम में सबसे आगे के प्रोजेक्ट |
| --- | --- | --- |
| डिज़ाइन Agent और प्रोटोटाइप वर्कबेंच | 5 | OpenDesign, Open CoDesign, GitHub Replica |
| संपादन-योग्य कैनवास और वेक्टर डिज़ाइन | 5 | Penpot, OpenPencil (open-pencil), OpenPencil (ZSeven-W) |
| फ्रंटएंड डिज़ाइन, मोशन और समीक्षा Skills | 15 | Impeccable, UI UX Pro Max, Taste Skill |
| डिज़ाइन सिस्टम और DESIGN.md | 5 | Stitch Design Skills, Awesome DESIGN.md, Google DESIGN.md |
| डिज़ाइन-टू-कोड और MCP ब्रिज | 5 | AI Website Cloner Template, Figma MCP आधिकारिक गाइड, Screenshot to Code |
| डॉयाग्राम और विज़ुअल एक्सप्रेशन | 4 | Archify, Diagram Design, Excalidraw MCP Server |
| ग्राफ़िक और इमेज डिज़ाइन | 1 | Vane GPT Image Skills |
| प्रस्तुति और दस्तावेज़ डिज़ाइन | 2 | PPT Agent Skill, Frontend Slides |
| पेपर, बेंचमार्क और डेटासेट | 3 | DesignBench, Design2Code, WebDesignAgent |
| ऐतिहासिक और संग्रहित प्रोजेक्ट | 2 | SuperDesign IDE एक्सटेंशन (पुराना संस्करण), Penpot MCP (पुराना रिपॉज़िटरी) |

### डिज़ाइन Agent और प्रोटोटाइप वर्कबेंच

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenDesign](https://github.com/nexu-io/open-design) · ★उपयोगकर्ता संदर्भ | लोकल AI coding agent या OpenDesign Cloud से डिज़ाइन सिस्टम का पालन करने वाले प्रोटोटाइप बनाएँ, फिर टीम वर्कबेंच में साझा और इटेरेट करें। | 112,042 | 293 | 2026-12-10 | 96.3 | Apache-2.0 |
| [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) | लोकल डेस्कटॉप डिज़ाइन Agent जो prompt को प्रीव्यू-योग्य डिज़ाइन आउटपुट में बदलता है और अपना चुना गया मॉडल जोड़ने देता है। | 8,346 | 158 | 2026-12-08 | 83.7 | MIT |
| [GitHub Replica](https://github.com/github/replica) · ★उपयोगकर्ता संदर्भ | टीम के मौजूदा कंपोनेंट, पैटर्न और डिज़ाइन गाइडेंश का उपयोग कर GitHub Copilot से इंटरैक्टिव प्रोटोटाइप बनाकर इटेरेट करें। | 574 | 432 | 2026-12-12 | 81.1 | MIT |
| [LangChain Content Studio](https://github.com/langchain-ai/design-agent) | टीम के लिए ब्रांड डिज़ाइन Agent जो Slack से सामग्री और requirements लेता है और फ्लैट ग्राफ़िक्स, प्रेज़ेंटेशन या डायनामिक कंटेंट डिलीवर करता है। | 816 | 88 | 2026-12-10 | 73.0 | Apache-2.0 |
| [fx0](https://github.com/vercel-labs/fx0) | libfx पर आधारित हल्का डिज़ाइन Agent, जो नेचुरल लैंग्वेज से इटेरेशन करता है और सिंगल-फ़ाइल HTML पेज एक्सपोर्ट करता है। | 451 | 134 | 2026-11-18 | 67.9 | Apache-2.0 |

### संपादन-योग्य कैनवास और वेक्टर डिज़ाइन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Penpot](https://github.com/penpot/penpot) | सेल्फ-होस्ट-योग्य कोलैबोरेटिव डिज़ाइन प्लेटफ़ॉर्म; डिज़ाइन token, कंपोनेंट और MCP इंटरफ़ेस से डिज़ाइन और कोड जोड़ता है। | 63,424 | 1,726 | 2026-12-11 | 98.2 | MPL-2.0 |
| [OpenPencil (open-pencil)](https://github.com/open-pencil/open-pencil) | AI, CLI और MCP वाला प्रोग्रामेबल डिज़ाइन एडिटर, जो .fig और .pen फ़ाइलें खोल सकता है। | 10,650 | 1,747 | 2026-12-12 | 92.2 | MIT |
| [OpenPencil (ZSeven-W)](https://github.com/ZSeven-W/openpencil) | नेचुरल लैंग्वेज को कैनवास पर संपादन-योग्य UI में बदलता है; कई Agent के साथ समानांतर डिज़ाइन और MCP ऑपरेशन सपोर्ट करता है। | 7,567 | 838 | 2026-12-12 | 90.9 | MIT |
| [Onlook](https://github.com/onlook-dev/onlook) | लोकल-फर्स्ट कोड विज़ुअल एडिटर, जिसमें Claude Code या Codex जैसे मौजूदा Agent प्रोजेक्ट के भीतर काम करते हैं। | 28,285 | 167 | 2026-12-12 | 89.4 | Apache-2.0 |
| [Velloo](https://github.com/velloo-design/velloo) | coding agent मौजूदा ऐप कंपोनेंट से लोकल कैनवास पर कई दिशाएँ एक्सप्लोर करता है, फिर चुना गया डिज़ाइन ऐप में वापस लिखता है। | 11 | 170 | 2026-12-11 | 62.3 | Apache-2.0 |

### फ्रंटएंड डिज़ाइन, मोशन और समीक्षा Skills

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | coding agent के लिए डिज़ाइन शब्दावली, रिफ़ाइन, क्रिटिक और रिव्यू कमांड, मौजूदा UI को इटेरेट करने हेतु। | 125,713 | 3,363 | 2026-12-12 | 99.9 | Apache-2.0 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | कई फ्रंटएंड टेकस्टैक के लिए शैली, रंग, टाइपोग्राफ़ी और डिज़ाइन सिस्टम सुझाव देने वाला Agent Skill। | 162,889 | 108 | 2026-12-12 | 91.4 | MIT |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | एक ही skill, design-taste-frontend (tasteskill 2.5.1): coding agent को एक design system से figma.com और x.ai स्तर की कंपनी-साइट बनवाती है, फिर headless Chrome में चार breakpoints पर नतीजा जाँचती है। | 128,605 | 165 | 2026-11-26 | 89.8 | MIT |
| [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) | सोलह interface-engineering skills: better-interface, better-ui, better-motion, better-typography, better-colors, better-accessibility, better-layout व better-writing स्क्रीन की समीक्षा-सुधार करते हैं, interface-review branch व pull request जाँचता है, break/state-machine/variant घटकों को stress-test करते हैं, और build-design Figma फ़ाइल या डिज़ाइन इमेज से लागू करता है। | 14,050 | 107 | 2026-12-12 | 84.5 | MIT |
| [Hallmark](https://github.com/Nutlope/hallmark) | Together AI की anti-AI-slop design skill: पचास material themes में से तीन बाँटती है, पेज को प्रोडक्ट के काम के अनुसार बनाती है, और contrast, focus, reduced motion, गढ़े तथ्य व टूटे मोबाइल layout पर Floor/Reflex स्तर के gates लगाती है। | 69,697 | 146 | 2026-11-11 | 84.5 | MIT |
| [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit) | OpenDesign के डिज़ाइन Skills, ब्रांड डिज़ाइन सिस्टम और उदाहरण coding agent के अंदर इस्तेमाल के लिए पोर्ट करता है। | 1,256 | 480 | 2026-12-11 | 84.3 | MIT |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) · ★उपयोगकर्ता संदर्भ | डिज़ाइनरों और इंजीनियरों के लिए UI व मोशन Skills — मोशन चयन, समीक्षा और परफ़ॉर्मेंस सुधार। | 64,922 | 31 | 2026-12-10 | 82.5 | MIT |
| [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) · लाइसेंस चेतावनी | brief से डिलीवरेबल SVG और ब्रांड-गाइडलाइन तक ले जाने वाली logo-design skill, 1,400+ असली logos के संदर्भ-पुस्तकालय, ज्यामिति और optical सुधार नियमों तथा बिना-निर्भरता Python जाँच उपकरणों के साथ। | 9,179 | 33 | 2026-12-07 | 75.2 | MIT (कोड और skills) + थर्ड-पार्टी ट्रेडमार्क वाला logo पुस्तकालय छोड़कर |
| [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) | उन छोटे विवरणों पर केंद्रित एजेंट skill जो इंटरफ़ेस को बेहतर महसूस कराते हैं: एनिमेशन, टाइपोग्राफी, icons, hover अवस्थाएँ, optical संरेखण और concentric radius; एक skills CLI कमांड से इंस्टॉल। | 4,609 | 5 | 2026-12-10 | 63.7 | MIT |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | वेब motion की reverse engineering के लिए Claude Code skill: संदर्भ साइट, screen recording या GIF रिकॉर्ड करती है, फ्रेम-दर-फ्रेम timing, easing और stagger तालिकाएँ बनाती है, परियोजना के मौजूदा CSS, Framer Motion, GSAP या three.js से उसे फिर बनाती है, फिर pixels और timing की तुलना के लिए दोबारा रिकॉर्ड करती है। | 3,798 | 20 | 2026-10-31 | 61.4 | MIT |
| [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill) | LottieFiles की सामान्य motion-design skill: कोड लिखने से पहले timing, easing, choreography और भावनात्मक उद्देश्य तय करती है; इसमें 8-चरण की checklist, motion archetypes, duration/easing lookup tables और Disney के 12 सिद्धांतों का UI-केंद्रित रूप शामिल है। | 4,459 | 5 | 2026-11-19 | 58.6 | MIT |
| [cc-skills](https://github.com/samber/cc-skills) | एजेंट skills का बहु-विषय संग्रह, मांग पर लोड होने वाला; इसकी frontend-design-deslop skill वेब frontends से सामान्य AI-छवि हटाती है। | 384 | 4 | 2026-12-01 | 51.8 | MIT |
| [Better Design](https://github.com/Moddingflow/better-design) | कोडिंग एजेंट्स के लिए दोहराने-योग्य इंटरफ़ेस-डिज़ाइन प्रक्रिया: उत्पाद-विशिष्ट art direction, साझा DESIGN.md, मापी हुई टाइपोग्राफी और नियंत्रण-विनिर्देश, साथ में validation scripts और चलती demo। | 125 | 9 | 2026-10-27 | 44.7 | MIT |
| [Scroll World](https://github.com/oso95/scroll-world) | किसी भी ब्रांड को scroll-नियंत्रित «दुनिया में उड़ान» landing page बनाता है: AI से बने isometric दृश्य-stills और camera-flight clips फ़्रेम-लॉक होकर एक बिना-कट long take बनते हैं, और scroll केवल timeline चलाता है। | 11,814 | 0 | 2026-07-29 | 38.1 | MIT |
| [Frontend AI Skills](https://github.com/JustineBijuPaul/frontend-ai-skills) | मॉड्यूलर फ्रंटएंड Skills, ज़रूरत पर लोड होने वाले — मोशन, इंटरैक्शन और एक्सेसिबिलिटी जैसे विषय। | 13 | 0 | 2026-09-04 | 17.5 | MIT |

### डिज़ाइन सिस्टम और DESIGN.md

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) | Google Stitch के लिए आधिकारिक skills और plugins का संग्रह, Agent को उसकी डिज़ाइन फ़्लो से जोड़ता है। | 17,894 | 70 | 2026-12-10 | 82.4 | Apache-2.0 |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | पुनउपयोग-योग्य DESIGN.md रेफ़रेंस डॉक्युमेंट का संग्रह; Agent को ब्रांड शैली, टाइपोग्राफ़ी, रंग और कंपोनेंट कन्वेंशन देता है। | 139,534 | 13 | 2026-12-11 | 79.5 | MIT |
| [Google DESIGN.md](https://github.com/google-labs-code/design.md) | विज़ुअल पहचान का विनिर्देश; मशीन-रीडेबल डिज़ाइन token और Agent-पठनीय डिज़ाइन सिद्धांत एक ही फ़ाइल में। | 29,932 | 14 | 2026-12-09 | 75.2 | Apache-2.0 |
| [StyleSeed](https://github.com/bitjaru/styleseed) | प्रोडक्ट के लिए शुरुआती डिज़ाइन-सिस्टम बनाता है (लुक, पैलेट, टाइप-स्केल, स्पेसिंग, रेडियस, मोशन), निर्णय STYLESEED.md और CSS token में लॉक करता है, और 74 craft rules तथा 0-100 स्कोर्ड गेट से coding agent को हर स्क्रीन पर उनका पालन कराता है। | 1,095 | 95 | 2026-12-12 | 75.0 | MIT |
| [extract-design-system](https://github.com/arvindrk/extract-design-system) | किसी भी सार्वजनिक वेबसाइट से design tokens (रंग, टाइपोग्राफी, spacing, radius, छाया) की उलटी-इंजीनियरिंग करके W3C-संगत tokens.json और CSS custom properties की फ़ाइल बनाता है। | 393 | 0 | 2026-06-19 | 24.3 | MIT |

### डिज़ाइन-टू-कोड और MCP ब्रिज

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template) | coding agent को एक URL दें और वह साइट को संपादन-योग्य Next.js 16, shadcn/ui व Tailwind v4 कोड में चार चरणों से दोबारा बनाता है: map, observe, build, compare। | 41,048 | 26 | 2026-12-12 | 80.4 | MIT |
| [Figma MCP आधिकारिक गाइड](https://github.com/figma/mcp-server-guide) · लाइसेंस चेतावनी | Figma की आधिकारिक ऑनबोर्डिंग गाइड; बताती है कि Agent डिज़ाइन कॉन्टेक्स्ट कैसे प्राप्त करते हैं और कुछ रिमोट राइट-वर्कफ़्लो कैसे चलते हैं। | 2,624 | 32 | 2026-12-11 | 71.7 | अपुष्ट |
| [Screenshot to Code](https://github.com/abi/screenshot-to-code) | मॉडल से स्क्रीनशॉट, प्रोटोटाइप, Figma डिज़ाइन या स्क्रीन रिकॉर्डिंग को UI कोड में बदलता है। | 81,763 | 6 | 2026-11-15 | 68.8 | MIT |
| [Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP) | coding agent को Figma फ़ाइल का डिज़ाइन कॉन्टेक्स्ट देता है, मौजूदा UI को लागू करने में सहायता के लिए। | 16,435 | 0 | 2026-06-24 | 37.5 | MIT |
| [Talk to Figma MCP](https://github.com/grab/cursor-talk-to-figma-mcp) | MCP सर्विस, Figma प्लगइन और WebSocket ब्रिज से Agent को Figma डिज़ाइन पढ़ने और बदलने देता है। | 7,162 | 0 | 2026-07-26 | 36.1 | MIT |

### डॉयाग्राम और विज़ुअल एक्सप्रेशन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Archify](https://github.com/tt-a1i/archify) · लाइसेंस चेतावनी | किसी विचार, प्रश्न या codebase को interactive HTML विज़ुअल बनाता है: 10 diagram प्रकार, 4 शैलियों में one-page उत्तर, architecture diagnosis और 1080p वीडियो सहित story walkthroughs; आउटपुट self-contained HTML है। | 108,617 | 3,031 | 2026-12-12 | 99.8 | Apache-2.0 + ऐतिहासिक MIT grants, DeepSeek Harness adapter MIT |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) · ★उपयोगकर्ता संदर्भ | आर्किटेक्चर, फ़्लो, डेटा आदि डॉयाग्राम को ब्रांड स्टाइल वाले सेल्फ-कंटेन्ड HTML/SVG में आउटपुट करता है। | 81,687 | 454 | 2026-12-12 | 98.8 | MIT |
| [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw) | पढ़ने-संपादन-योग्य Excalidraw कैनवास देता है; CLI, Skill या MCP से डॉयाग्राम बदलकर सेव करें। | 2,747 | 31 | 2026-11-28 | 68.4 | MIT |
| [Spotkit](https://github.com/Devesh-Shirsath/spotkit) | Claude Code skill जो feature विवरण को असली SVG में सार रूपक-चित्र बदलती है: पहले देखती है कि feature असल में क्या करता है और कौन-सा संबंध दर्शाता है, फिर 2-5 UI primitives और layout चुनती है। | 183 | 4 | 2026-10-08 | 39.3 | MIT |

### ग्राफ़िक और इमेज डिज़ाइन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills) | GPT Image skills का संग्रह, जिसमें 36 लेआउट वाला सिनेमाई पोस्टर-डिज़ाइनर भी है: फ़िल्म के मूड, कहानी और सामग्री से रचना व टाइपोग्राफ़िक पदानुक्रम चुनता है, और योजना, कॉपी-योग्य prompt या असली छवि देता है। | 2,004 | 53 | 2026-12-03 | 71.5 | MIT |

### प्रस्तुति और दस्तावेज़ डिज़ाइन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill) | Claude Code skill जो एक प्रीमियम प्रस्तुति-स्टूडियो की प्रक्रिया दोहराती है: शोध, सामग्री-संग्रह, आउटलाइन, डेक-प्लान, HTML स्लाइड-डिज़ाइन, फिर SVG और संपादन-योग्य PPTX में पोस्ट-प्रोसेसिंग; एक वाक्य से डिलीवरेबल डेक। | 259 | 11 | 2026-11-18 | 52.4 | MIT |
| [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) | HTML प्रस्तुतियों के लिए coding-agent skill: inline CSS/JS वाली एकल फ़ाइलें और शून्य dependencies, deck बनने से पहले तीन style previews, PowerPoint से वेब रूपांतरण और PDF export script। | 34,368 | 0 | 2026-06-23 | 40.0 | MIT |

### पेपर, बेंचमार्क और डेटासेट

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [DesignBench](https://github.com/WebPAI/DesignBench) · लाइसेंस चेतावनी | मल्टी-फ़्रेमवर्क फ्रंटएंड कोड जनरेशन, एडिटिंग और फ़िक्स के मूल्यांकन का शोध बेंचमार्क। | 62 | 0 | 2026-07-27 | 19.8 | अपुष्ट |
| [Design2Code](https://github.com/NoviScl/Design2Code) | असली वेब पेजों के screenshot-to-code टास्क पर डेटा और ऑटोमैटिक मूल्यांकन टूल देता है। | 605 | 0 | 2024-11-02 | 22.3 | MIT |
| [WebDesignAgent](https://github.com/DAMO-NLP-SG/WebDesignAgent) | वेबसाइट जनरेशन का शोध प्रोटोटाइप; description, रेफ़रेंस लेआउट, इमेज और फ़ीडबैक से चलने वाली डिज़ाइन फ़्लो दिखाता है। | 266 | 0 | 2024-09-20 | 19.4 | Apache-2.0 |

### ऐतिहासिक और संग्रहित प्रोजेक्ट

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [SuperDesign IDE एक्सटेंशन (पुराना संस्करण)](https://github.com/superdesigndev/superdesign) · संग्रहित/ऐतिहासिक · लाइसेंस चेतावनी | मूल ओपन कोड सुरक्षित रखता IDE UI-डिज़ाइन एक्सटेंशन; वर्तमान उसी नाम का उत्पाद अब वेब ऐप है। | 7,679 | 0 | 2026-06-29 | 35.0 | AGPL-3.0 + वाणिज्यिक नियम |
| [Penpot MCP (पुराना रिपॉज़िटरी)](https://github.com/penpot/penpot-mcp) · संग्रहित/ऐतिहासिक | इतिहास में स्वतंत्र इस रिपॉज़िटरी की सामग्री Penpot के मुख्य रिपॉज़िटरी के mcp डायरेक्टरी में शामिल हो चुकी है। | 539 | 0 | 2026-03-19 | 23.1 | MPL-2.0 |

## कैसे चुनें

- पास कंपोनेंट लाइब्रेरी है और टीम को इंटरैक्टिव प्रोटोटाइप बनाने हैं: पहले [GitHub Replica](https://github.com/github/replica) देखें; यह GitHub Copilot app पर निर्भर है। अपना Agent या मॉडल स्वयं चुनना हो तो [OpenDesign](https://github.com/nexu-io/open-design) देखें।
- पास वेब पेज या डिज़ाइन फ़ाइल है और आगे संपादन करना है: कोड वर्कस्पेस के लिए [Onlook](https://github.com/onlook-dev/onlook) देखें; डिज़ाइन फ़ाइल पढ़ने-लिखने और स्क्रिप्ट-नियंत्रण के लिए [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil) देखें।
- पास पेज है और केवल मोशन या डिज़ाइन गुणवत्ता सुधारनी है: मोशन के लिए [Emil Kowalski Skills](https://github.com/emilkowalski/skills) देखें; लेआउट और एक्सेसिबिलिटी समीक्षा हेतु पहले [Impeccable](https://github.com/pbakaus/impeccable) आज़माएँ, फिर असली ब्राउज़र, कीबोर्ड और असिस्टिव टेक्नोलॉजी से जाँचें।
- ब्रांड-स्टाइल वाली आर्किटेक्चर डायग्राम चाहिए, या Agent को कैनवास पर बार-बार संपादन करना है: क्रमशः [Diagram Design](https://github.com/cathrynlavery/diagram-design) और [Excalidraw MCP Server](https://github.com/yctimlin/mcp_excalidraw) देखें।
- एक ही वाक्य है और संपादन-योग्य PPTX डेक चाहिए: [PPT Agent Skill](https://github.com/Akxan/ppt-agent-skill) देखें; शिप करने से पहले export dependencies और upstream एट्रिब्यूशन जाँचें।
- इंटरफ़ेस नहीं, पोस्टर/कवर/सोशल-इमेज जैसा ग्राफ़िक डिलीवरेबल चाहिए: [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills) देखें; असली छवि host के image-generation tools पर निर्भर है, और शीर्षक, ट्रेडमार्क या रिलीज़ तथ्य गढ़ने नहीं चाहिए।
- एक ही विज़ुअल लैंग्वेज कई Agent में दोहरानी है: पहले [DESIGN.md स्पेसिफ़िकेशन](https://github.com/google-labs-code/design.md) से रंग, टाइपोग्राफ़ी और लेआउट नियम लिखें; थर्ड-पार्टी ब्रांड नमूने केवल संदर्भ के लिए हैं।

पहली ट्रायल के लिए एक सार्वजनिक किया जा सकने वाला पेज या डायग्राम चुनें, जाँचें कि डिलीवेबल आगे संपादन-योग्य है या नहीं, फ़ॉन्ट और रिमोट मॉडल के डेटा पथ देखें, फिर उसी इनपुट से विकल्प प्रोजेक्टों की तुलना करें।

## डेटा और मेंटेनेंस

- [प्रोजेक्ट विवरण तालिका और फ़िक्स किए गए संस्करण के प्रमाण](docs/projects.md)
- [समग्र, Star, गतिविधि और नवीनतम कमिट के अनुसार रैंकिंग](docs/rankings.md)
- [पेपर और बेंचमार्क](docs/research.md)
- [खोज और संग्रह निर्णय](../../research/README.md)
- [रैंकिंग विधि](docs/methodology.md)
- [योगदान मार्गदर्िका](CONTRIBUTING.md)

## लाइसेंस

इस संकलण का मूल क्यूरेशन और स्क्रिप्ट [MIT](../../LICENSE) के तहत हैं, जबकि लिंक किए गए प्रोजेक्ट, होस्टेड सेवाएँ, डेटासेट, सामग्री और फ़ॉन्ट अपने-अपने नियमों से चलते हैं। कुछ मेंटेनेंस स्क्रिप्ट [वीडियो संकलन](https://github.com/ZanePoe/awesome_ai_video_creation) के MIT कार्यान्वयन से ली गई हैं।

इस संकलण के सत्यापन रिकॉर्ड और संग्रह निर्णय सत्यापन के समय का मूल पाठ (चीनी में) रखते हैं, ताकि हर निर्णय के स्रोत और उस समय के शब्द-चयन का ऑडिट हो सके; `research/` डायरेक्टरी और परिवर्तन रिकॉर्ड का मशीन अनुवाद नहीं किया जाता।

# Oum's Design Avengers

**One plugin for modern web design and frontend development.** A design
workflow plus nine specialist skills, so a coding agent can research, design,
build, animate, review and verify a website with discipline.

[![Version](https://img.shields.io/github/v/release/GuptaOum/oum-design-skill?label=version)](https://github.com/GuptaOum/oum-design-skill/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)
![Skills](https://img.shields.io/badge/skills-10-informational)

---

## Contents

- [Why](#why)
- [Install](#install)
- [What's included](#whats-included)
- [Usage](#usage)
- [How it works](#how-it-works)
- [The team](#the-team)
- [Connectors](#connectors)
- [Built-in guides](#built-in-guides)
- [Contributing](#contributing)
- [License](#license)

---

## Why

Agents asked to "make a website" tend to produce the same generic page.
This skill gives them a design team's discipline instead:

| Problem | What the skill does |
|---|---|
| Generic, template-looking pages | Commits to **one** design direction taken from the subject |
| Too many tools, wasted effort | A **chooser** picks what to use and what to skip from your chat, your project and the kind of site, then **routes** to only the steps needed |
| Breaks when a tool is missing | Every tool has a **written fallback** |
| Surprise logins and paid plans | Marks each tool's **needs**: none, install, connect or sign-in |
| "Looks fine in code" but not on screen | Always **verifies** in a real browser at desktop and phone sizes |

---

## Install

| Method | How |
|---|---|
| **Plugin marketplace** (recommended) | `/plugin install oum-design-skill --marketplace GuptaOum/oum-design-skill` |
| **Plugin zip** | Download `oum-design-plugin-*.zip` (about 31 MB) from the [latest release](https://github.com/GuptaOum/oum-design-skill/releases/latest) and upload it as a plugin |
| **Manual** | Copy the folders in `skills/` into your agent's skills directory |

> Already have some of these skills installed on their own? Remove those
> copies so each one appears only once.

---

## What's included

| Skill | What it does | Author | Licence |
|---|---|---|---|
| **oum-desing-skill** | The workflow that ties everything together | GuptaOum | MIT |
| design-taste-frontend | Art direction that avoids generic design | [Leonxlnx](https://github.com/Leonxlnx/taste-skill) | MIT |
| impeccable | Design critique, audit and polish | [pbakaus](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| apple-design | Apple-style interaction and materials | [Emil Kowalski](https://github.com/emilkowalski/skills) | MIT |
| emil-design-eng | UI polish and micro-interactions | [Emil Kowalski](https://github.com/emilkowalski/skills) | MIT |
| animate | Builds an animation the right way | [Emil Kowalski](https://github.com/emilkowalski/skills) | MIT |
| animation-performance | Keeps motion smooth | [Emil Kowalski](https://github.com/emilkowalski/skills) | MIT |
| break-ui | Stress-tests UI with worst-case data | [Emil Kowalski](https://github.com/emilkowalski/skills) | MIT |
| react-best-practices | React and Next.js performance rules | [Vercel Labs](https://github.com/vercel-labs/agent-skills) | MIT |
| web-design-guidelines | Interface guideline review | [Vercel Labs](https://github.com/vercel-labs/agent-skills) | MIT |

Bundled skills are copies of their authors' work, with versions listed in
[CREDITS.md](CREDITS.md). `impeccable` downloads its own helper program from
its GitHub releases the first time it runs.

---

## Usage

Ask for any web design task, or start with **"assemble"**,
**"design avengers"** or **"oum design"**.

| Example request | What runs |
|---|---|
| "Design a landing page for my startup" | All 8 steps |
| "Polish my portfolio" | Research, polish, review, verify |
| "My site looks generic" | Direction, review, verify |
| "Add a particle hero" | Research, 3D guide, verify |
| "Make it feel like Apple" | Apple guide, polish, review, verify |
| "I need an animated gradient background" | Gradient guide, build, verify |
| "My files page is messy" / "My dashboard is too technical" | App screen patterns, polish, review, verify |
| "Build a SaaS prototype for our hackathon" | SaaS track: screen list, prebuilt pages, fake data, demo-proofing |

---

## How it works

```
Briefing → Research → Direction → Build → Motion → Polish → Review → Verify
   0          1           2          3       4        5        6        7
```

| Step | Goal |
|---|---|
| 0 · Briefing | Purpose, audience, main action, brand. Existing page? Ask: polish or redesign |
| 1 · Research | 3–5 real reference sites, shown as a shortlist |
| 2 · Direction | One idea for layout, type, colour and imagery |
| 3 · Build | Design tokens first, then sections, in the project's own stack |
| 4 · Motion | The right motion tool for each effect |
| 5 · Polish | Hover, focus, press states, easing, timing |
| 6 · Review | Hierarchy, spacing, contrast, copy, responsiveness |
| 7 · Verify | Screenshots on desktop and phone, console errors, stress tests |

Public pages also get a **Before you ship** checklist: speed (Core Web Vitals),
search and social previews, accessibility, and the words on the page.

---

## The team

Each tool is a hero with one job. They don't all fight every battle.

| Hero | Tool | Job | Step |
|---|---|---|---|
| `NF` Nick Fury | design-taste-frontend | One clear design direction | 2 |
| `DS` Doctor Strange | Awwwards | Award-winning references | 1 |
| `SW` Scarlet Witch | AnimatedWebs | Cinematic heroes and backgrounds | 1, 3 |
| `SM` Spider-Man | Scrapling | Screenshots of reference sites | 1 |
| `VI` Vision | Figma | Figma designs to code | 0 |
| `IM` Iron Man | react-best-practices | Builds the page | 3 |
| `FA` Falcon | shadcn/ui | Buttons, forms, menus, dialogs | 3 |
| `AM` Ant-Man | HyperUI | Page sections to copy | 3 |
| `LK` Loki | Magic UI | Animated landing-page pieces | 3, 4 |
| `JA` Jarvis | Context7 | Latest library docs | 3, 4 |
| `TH` Thor | Framer Motion, GSAP, CSS | Motion | 4 |
| `WK` Wakanda | apple-design | Apple look and Liquid Glass | 2, 5 |
| `CM` Captain Marvel | Three.js, React Three Fiber, GLSL, TSL | 3D, particles, shaders | 4 |
| `RO` Rocket | Spline | 3D scenes | assets |
| `GR` Groot | Unicorn Studio | WebGL effects | assets |
| `SL` Star-Lord | LottieFiles | Animated illustrations | assets |
| `DX` Drax | Poly Haven, ambientCG | Free textures and materials | assets |
| `BW` Black Widow | emil-design-eng | Small details and micro-interactions | 5 |
| `CA` Captain America | impeccable | Honest design review | 6 |
| `HE` Hawkeye | Browser | Desktop and phone checks | 7 |
| `HU` Hulk | break-ui | Stress tests | 7 |

---

## Connectors

MCP servers are **not bundled**, and the workflow runs without any of them.
When a task clearly needs one, the agent asks you and gives the link.

| Connector | Adds | Account |
|---|---|---|
| [Awwwards](https://github.com/INSANE0777/Awwwards-mcp) | Award-winning references | none |
| [Scrapling](https://github.com/D4Vinci/Scrapling) | Reading and screenshotting sites | none |
| [Context7](https://github.com/upstash/context7) | Current library docs | none to start |
| [Playwright](https://github.com/microsoft/playwright-mcp) | Browser checks | none |
| [Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Speed checks | none |
| [Three.js](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/threejs-server) | 3D scene previews | none |
| [Figma](https://developers.figma.com/docs/figma-mcp-server/) | Your designs as code | sign-in |
| [AnimatedWebs](https://animatedwebs.com) | Animated heroes and components | sign-in; some code is paid |
| [Spline](https://docs.spline.design/generate/spline-mcp-server) | 3D scene editing | sign-in; daily limit |

---

## Built-in guides

| Guide | Covers |
|---|---|
| **Motion** | When to use Framer Motion, GSAP + ScrollTrigger, Three.js or plain CSS; the universal scroll recipe |
| **3D** | How Three.js renders, vertex / fragment / compute shaders, four levels of shader code, a TSL example, GPU particles |
| **Apple** | Apple's design habits; Liquid Glass as CSS frosted glass or true refraction |
| **Assets** | Free 3D, WebGL effects, animated illustrations and CC0 textures, with licence notes |
| **App screens** | How to lay out a file page and a calm home screen, with the mistakes to check for |
| **Gradients** | Video export, live coded gradients, ready WebGL gradients and plain CSS |
| **SaaS track** | Free, open-source pages and a demo-ready plan |

---

## Contributing

Issues and pull requests are welcome. When adding a tool, include its job,
what it needs (none, install, connect or sign-in) and a fallback, so the
skill keeps working for everyone. When adding a skill, check its licence
allows redistribution and add it to [CREDITS.md](CREDITS.md).

See [Releases](https://github.com/GuptaOum/oum-design-skill/releases) for the changelog.

## License

The workflow skill and repository are [MIT](LICENSE) © GuptaOum. Bundled
skills keep their own licences, included in each skill's folder.

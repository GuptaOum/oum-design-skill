# Oum's Design Avengers

**One plugin for modern web design and frontend work.** Describe what you want
in plain words. This plugin adds **one skill**, a guide. It tells your AI which
design skills and tools to use for your request, uses the ones you already have,
offers the ones you are missing, and checks the result before calling it done.
It also includes **84 ready brand styles**, so "make it look like Linear" starts
from exact colours, type and spacing.

[![Version](https://img.shields.io/github/v/release/GuptaOum/oum-design-skill?label=version)](https://github.com/GuptaOum/oum-design-skill/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#credits-and-licence)
![Skills](https://img.shields.io/badge/skills-1_guide-informational)

**Contents:** [Quick start](#quick-start) · [What you can ask](#what-you-can-ask) ·
[How it works](#how-it-works) · [What's inside](#whats-inside) ·
[Requirements](#requirements) · [Safety](#safety) ·
[Update or remove](#update-or-remove) · [Troubleshooting](#troubleshooting)

## Quick start

**1. Install.** In your coding agent, run these one after the other:

```
/plugin marketplace add GuptaOum/oum-design-skill
```

```
/plugin install oum-design-skill@oum-design
```

Using another AI that supports skills (such as Codex or Gemini CLI)?

```
npx skills add GuptaOum/oum-design-skill
```

No commands? Download `oum-design-plugin-vX.Y.Z.zip` from the
[latest release](https://github.com/GuptaOum/oum-design-skill/releases/latest)
and upload it in your AI app's plugins section.

**2. Ask.** Start with "oum design":

```
oum design, make a website for my bakery
```

That is all you need to learn. You never have to pick a skill yourself.

> The guide does not include the design skills it recommends. It checks what you
> have installed and offers the rest, one at a time. Nothing is installed
> without your yes.

## What you can ask

| You're building | Try saying | It follows |
|---|---|---|
| A website or landing page | "oum design, a landing page for my app" | The full design workflow |
| A web app, dashboard or MVP | "oum design, my dashboard is too confusing" | SaaS track and app screen patterns |
| 3D or WebGL for the web | "oum design, a 3D product hero" | 3D and shader guide |
| An iOS app | "oum design, polish my SwiftUI screens" | Apple's interface guidelines |
| An Android app | "oum design, review my Compose screens" | Material Design 3 |
| A presentation | "oum design, slides for my college pitch" | Storyline and slide rules |
| A video or motion graphics | "oum design, a 15-second launch video" | Remotion or motion-reel, with 12 directing rules |
| Something with a familiar look | "oum design, a dashboard like Linear" | The right design skill plus that brand's style |
| Nothing new, just a review | "oum design, what's wrong with this page?" | Critique only, no changes |

You can also run it directly: type `/oum-design-skill`.

### Getting better results

- **Give it real material:** your logo, photos, screenshots and actual text.
- **Name what you like:** one or two sites, or a style such as *minimal*,
  *editorial* or *dark technical*.
- **Say what matters:** who it's for and the one thing a visitor should do.
- **React to the result.** "The hero feels empty" works better than "make it
  nicer".

## How it works

**Brief → Research → Direction → Build → Motion → Polish → Review → Verify**

- It reads your project first and keeps the libraries you already use.
- It runs only the steps your request needs.
- It picks **one** direction instead of blending several.
- It checks the result in a real browser, or on rendered frames for video.
- Public pages also get a *Before you ship* check: speed, search previews,
  accessibility and wording.

It may ask a question about your project, or whether to add a tool. You can
always answer **"no, continue"**.

## What's inside

**One skill** (`oum-design-skill`) with a short guide and nine reference files:
the skill catalog, the brand style guide, the design workflow, the toolbox, style ideas, app screens,
platform guides, a video guide, and motion, 3D and asset guides.

**Skills it can recommend** (not included; the AI checks which you have):

| Job | Skills |
|---|---|
| Direction and taste | design-taste-frontend, design-elevation, design-guide, no-ui-slop, learn-taste, ask-emil |
| Critique and review | impeccable, design-critique, web-design-guidelines, web-review |
| UX and structure | ux-strategy, ux-research, uxkin-research, journey-mapping, information-architecture, interaction-design |
| Design systems | design-systems, design-ops, web-design-system, design-md |
| Words and accessibility | ux-writing, plain-language, accessibility-audit |
| Building | frontend, react-best-practices, modern-web-guidance, pick-ui-library, tabler-ui, prototype, build-ui, ui-from-screenshot, ui-states, ask-sonner |
| Motion | animate, choreograph, gestures, animation-vocabulary, review-animations, improve-animations, find-animation-opportunities, remove-animations, interrupt-ui, animation-performance |
| Polish | emil-design-eng, apple-design, mobile-native, fix-layout-shift |
| Native apps | ios-screens, write-swift, animate-expo |
| Assets, video, testing | design-assets, motion-reel, break-ui |

**84 brand styles** (included): exact colours, type, spacing and component rules
for looks such as Linear, Stripe, Notion, Apple, Airbnb, Figma, Vercel and
Spotify, sorted by industry and by feeling. The AI reads the index, then opens
only the one it needs.

**50 more styles** (not included): GitHub, OpenAI, PayPal, Tailwind and others
have a licence that forbids republishing. The guide gives you the command to
download one, and waits for your answer.

Brand styles are unofficial. Use the look for your own product; never copy a
logo, name or page.

Plus **14 style directions**: minimal, editorial, Swiss, dark technical,
Apple-like, glass, brutalist, playful, luxury, retro, organic, bento, immersive
3D and data-first.

Each one has its source, a one-line "if missing" fallback and the install
command in `skills/oum-design-skill/references/catalog.md`.

**Code libraries are not bundled.** When a project needs one (for example
shadcn/ui, React Bits, Framer Motion, Three.js or Remotion), it is added to that
project only.

<details>
<summary><b>Meet the team</b>: which tool does which job</summary>

| Hero | Tool | Job |
|---|---|---|
| Nick Fury | design-taste-frontend | Picks the design direction |
| Doctor Strange | Awwwards | Award-winning references |
| Scarlet Witch | AnimatedWebs | Animated heroes and components |
| Spider-Man | Scrapling | Screenshots reference sites |
| Vision | Figma | Designs into code |
| Iron Man | react-best-practices | Builds the page |
| Falcon | shadcn/ui | Buttons, forms, menus |
| Ant-Man | HyperUI | Page sections |
| Loki | Magic UI | Animated pieces |
| Gamora | React Bits | Animated text, cursors, backgrounds |
| Quicksilver | Remotion | Videos and motion graphics from code |
| Jarvis | Context7 | Latest library docs |
| Thor | Framer Motion, GSAP, CSS | Motion |
| Wakanda | apple-design | Apple look, Liquid Glass |
| Captain Marvel | Three.js, React Three Fiber | 3D and shaders |
| Rocket | Spline | 3D scenes |
| Groot | Unicorn Studio | WebGL effects |
| Star-Lord | LottieFiles | Animated illustrations |
| Drax | Poly Haven, ambientCG | Textures and materials |
| Black Widow | emil-design-eng | Small details |
| Captain America | impeccable | Design review |
| Hawkeye | Browser | Desktop and phone checks |
| Hulk | break-ui | Stress tests |

</details>

### Connectors (optional)

MCP connectors are not bundled. The plugin works without them and gives you a
link when one would help.

| No account | Sign-in |
|---|---|
| Awwwards, Scrapling, Context7, Playwright, Chrome DevTools, Three.js | Figma, AnimatedWebs (some code is paid), Spline |

### Inspiration and templates

- **Learn from:** [Awwwards](https://www.awwwards.com),
  [AnimatedWebs](https://animatedwebs.com), [Godly](https://godly.website),
  [FWA](https://thefwa.com), [One Page Love](https://onepagelove.com)
- **Build from:** [shadcn blocks](https://ui.shadcn.com/blocks),
  [HyperUI](https://hyperui.dev), [Magic UI](https://magicui.design),
  [React Bits](https://reactbits.dev), [Tremor](https://blocks.tremor.so),
  [HTML5 UP](https://html5up.net) (credit required)

## Requirements

- A coding agent or AI app that supports plugins and skills.
- For most web work: [Node.js](https://nodejs.org) and Git.
- For video only:
  - **Remotion:** Node 20.19+ or 22.13+.
  - **motion-reel:** Node 18+, ffmpeg, [uv](https://docs.astral.sh/uv/) and
    Playwright with Chromium.

## Safety

- Skills are instructions your agent follows, and some come with scripts. Read a
  request to run or install something before you say yes.
- `impeccable` downloads its own helper program from its GitHub releases the
  first time it runs.
- Connectors and some tools are outside services with their own terms and
  privacy rules.
- Check licences before commercial work. Some tools are free only up to a
  point: Remotion, for example, needs a paid licence for organizations of more
  than 3 people.

## Update or remove

Update to the latest version:

```
/plugin marketplace update oum-design
```

Remove:

```
/plugin uninstall oum-design-skill@oum-design
```

If you installed from a zip, upload the newer zip instead.

**Coming from 2.x?** Version 3 no longer includes the 53 individual skills.
Install the ones you want from the sources in `catalog.md`, for example
`npx skills add emilkowalski/skills --skill animate`. What changed in each
version is on the [releases page](https://github.com/GuptaOum/oum-design-skill/releases).

## Troubleshooting

| Problem | Try |
|---|---|
| "oum design" does nothing | Restart the session, then type `/oum-design-skill` |
| A recommended skill is missing | Say "continue without it", or add it with the command the guide gives you |
| It asks to download a style | Run the command it shows, say "yes, do it", or pick the similar style it offers |
| You also have `awesome-design-md` | Fine: the guide reads its files. Turn it off if both answer the same request |
| A tool is missing | Say "continue without it", or connect it when offered |
| Still on the old version | Update the marketplace, then restart |

Found a bug or have an idea?
[Open an issue](https://github.com/GuptaOum/oum-design-skill/issues).

## For maintainers

Styles are listed in `scripts/styles.tsv`. After adding or updating one, run
(Python 3.9+ with PyYAML):

```
python scripts/styles.py build
```

```
python scripts/styles.py check
```

The check fails if a style with the getdesign.md License is ever added.

## Credits and licence

The guide and this repository are [MIT](LICENSE) © GuptaOum. The
included brand styles are MIT © VoltAgent. The skills it recommends belong to
their authors and keep their own licences: see [CREDITS.md](CREDITS.md). The hero names are a playful label only; this project
is not affiliated with Marvel.

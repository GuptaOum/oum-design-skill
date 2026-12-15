---
name: oum-design
description: Oum's "Design Avengers" — one design skill for any interface project. It first works out what the user needs, then follows the right path — website or landing page, web app, dashboard or SaaS prototype, 3D or WebGL web, iOS app UI, Android app UI, cross-platform mobile, presentation or slide deck, or a design review. Use it whenever the user says "oum design", "assemble" or "design avengers", or asks to design, build, redesign, restyle, polish or review any screen, app, page or deck.
---

# Oum's Design Avengers

A good design comes from a sequence: know what great looks like, commit to one
direction, build it cleanly, add motion with restraint, then look at it in a
real browser and fix what's wrong. Each hero below owns one job. You are the
team leader: call only the heroes the request needs, in order, and never skip
the final look-and-fix.

## Start here: figure out what the user needs

Do this first, every time, including when the skill is called with no other
words. Don't ask the user what you can find out yourself.

**1. Look for clues**, in this order: their words and attached images or
links, then the project folder.

| In the project | It's probably |
|---|---|
| `package.json` with next, react, vue, svelte or astro; `.html` files | Website or web app |
| `three`, `@react-three/fiber`, `.glb`, `.gltf` or shader files | 3D web |
| `.xcodeproj`, `Package.swift`, `.swift` UI files | iOS app |
| `AndroidManifest.xml`, `build.gradle` with Android, Compose `.kt` files | Android app |
| `app.json` with expo, `react-native`, or `pubspec.yaml` | Cross-platform mobile |
| `.pptx`, `.key`, slide markdown, reveal.js | Presentation |
| `remotion` in `package.json`, `remotion.config.ts`, or a request for an MP4 | Video / motion graphics |

**2. Pick the path.**

| Path | Signals | Follow | Bundled skills to load |
|---|---|---|---|
| **Website** | landing, portfolio, event, product page, hero | Steps 0–7 | design-taste-frontend, impeccable |
| **Web app / SaaS** | dashboard, admin, files, MVP, hackathon | SaaS track, App screen patterns | frontend, ui-states, tabler-ui |
| **3D web** | 3D, particles, shaders, WebGL | 3D guide, steps 1, 4, 7 | animation-performance |
| **iOS** | iPhone, iPad, SwiftUI | iOS guide | ios-screens, apple-design, write-swift, impeccable |
| **Android** | Android, Material, Compose | Android guide | impeccable, interaction-design |
| **Cross-platform** | React Native, Expo, Flutter | iOS and Android guides, one per platform | animate-expo, impeccable |
| **Presentation** | slides, deck, pitch | Presentation guide | ux-writing, design-elevation |
| **Video / motion graphics** | title card, promo, launch video, explainer, reel, social cut, MP4 | Video guide | motion-reel, choreograph; Remotion's own skills, installed in the project |
| **Review only** | "review", "what's wrong", "audit" | Step 6, then report; change nothing | impeccable, design-critique, accessibility-audit |

**3. Say what you understood**, in one line, then carry on:
*"This looks like an iOS app (SwiftUI project): I'll polish the screens
following iOS conventions and check them in the simulator."*

**4. Ask only if it's still unclear** and the answer changes the work. Ask
**one** question with your best guess first. If the skill was called with
nothing at all and the folder gives no clue, ask: *"What are we designing:
a website, an app (web, iOS or Android), 3D, or a presentation?"*

The web steps, chooser and routing below apply to web paths. The other paths
use their own guide, plus the same sequence: brief, one direction, build,
polish, review, verify on the real target.

## How to use this skill

1. **Choose, then route.** Use the chooser to decide what fits this site and
   what to leave out, then find the closest row in the routing table and run
   only those steps.
2. **For each step, check the toolbox.** If the tool is available, use it.
   If it isn't, or it needs a sign-in the user hasn't done, use the fallback.
   Never stop because a tool is missing.
3. **Say your plan in one line** before starting: which steps and tools, and
   any tool that needs the user to connect or sign in first.
   **Ask for better tools when they'd help.** If the request would clearly
   gain from a `connect` or `sign-in` tool that isn't set up (for example a
   Figma file, a Spline 3D scene, AnimatedWebs heroes, live reference
   screenshots), tell the user once, before building, in this form:
   *"This would be better with **<tool>**: <what it adds>. It needs
   <connect / sign-in / paid plan>. Set it up, or should I continue with
   <fallback>?"* Mention only the tools that matter for this request (at
   most three), never block on the answer if the user says continue, and
   don't ask again for the same tool in the same task.
   Give its location from "Getting a missing tool".
4. **Finish with step 7 (Verify).** Code that compiles is not a page that
   looks right.

## Chooser: what to use and what to skip

Decide from the **chat**, the **project** and the **kind of site**, in four
quick looks. Don't ask the user what these already answer.

**1. Read the chat.** Note what the user asked for, links or screenshots they
gave, and everything they liked or refused earlier. A refusal ("no green
dots", "too technical") holds for the whole chat.

| The user says… | Use | Skip |
|---|---|---|
| "simple", "clean", "minimal", "professional" | Space, one accent colour, plain CSS hovers | Magic UI, 3D, gradients, video |
| "premium", "wow", "award-winning" | Research on Awwwards, one strong hero moment | More than one big effect |
| "fast", "hackathon", "today" | SaaS track, ready pages and sections | Custom 3D, long research |
| "messy", "confusing", "too technical" | App screen patterns, fewer things on screen | New features, new decoration |
| "like <product>" | Screenshots of that product for its patterns | Its logo, name or exact layout |
| "don't change much", "just fix" | Steps 5, 6 and 7 | Redesign, new libraries |

**2. Read the project** (`package.json`, the styles, one or two pages).

| The project has… | Components from | Don't add |
|---|---|---|
| Its own components or a UI library already | That library | A second one |
| React + Tailwind | shadcn/ui; HyperUI for sections | daisyUI, unless it is already there |
| Tailwind without React | daisyUI; HyperUI for sections | shadcn/ui, Magic UI, React Bits |
| No Tailwind | Its own CSS, components by hand; React Bits' `-CSS` variants if it is React | Tailwind, just to use a library |
| Nothing yet | React + Tailwind + shadcn/ui for an app; HTML + Tailwind + HyperUI for a simple page | More tools than the page needs |

Icons and fonts follow the same rule: keep what is there; otherwise Lucide and
one good font.

**3. Name the kind of site.**

| Kind of site | Look for ideas at | Motion | Good extras | Skip |
|---|---|---|---|---|
| Landing or product page | Awwwards, the web | Medium | HyperUI, up to two Magic UI or React Bits effects | Dashboard parts |
| Portfolio, event, creative | Awwwards | High, one big moment | AnimatedWebs, 3D, gradients | Tables, dense layouts |
| SaaS app, dashboard, admin, files | Mobbin, SaaS Interface | Low: hovers, skeletons | shadcn/ui, Tremor for charts | Awwwards, Magic UI, React Bits, 3D, video |
| Shop | Shops in the same trade | Low to medium | HyperUI product and cart sections | Anything that slows the page or hides Buy |
| Blog, docs, school, government | Clear reading sites | Very low | Good type, search, contents list | Effects, video backgrounds |

A site with both (a landing page and an app behind it) gets a row for each part,
with the same colours and font.

**4. If the clues disagree**, the higher one wins: the user's latest words →
their brand or Figma file → what the project already uses → the kind of site →
this skill's defaults. Still unsure, and it changes the result? Ask **one**
question with your pick first. Otherwise choose, and say it in the plan line:
*"App screen, plain CSS project: using App screen patterns and Lucide; skipping
Magic UI and 3D."*

**Where to look next** (read only the parts you need):

| You need… | Go to |
|---|---|
| Which steps to run | Routing |
| A tool's fallback, or whether it needs a sign-in | Toolbox |
| A whole app or a ready page to copy | SaaS track, Page gallery |
| A file page or home screen | App screen patterns |
| Something to move | Motion guide |
| 3D, particles, shaders | 3D guide |
| Apple look, pictures and textures, gradients | Apple, Asset and Gradient guides |

## Routing: what to run for each request

| The user asks for… | Run |
|---|---|
| A new page or site from scratch | 0 → 7, all steps |
| An existing page: "polish", "improve", "fix the design" | 0 (ask polish or redesign), 1 (light), 5, 6, 7 |
| "It looks generic / AI-made / cheap" | 2, 6, 7 |
| A single hero or section | 1, 2 (light), 3, 4, 7 |
| "Animations feel off" or new motion | 4, 5, 7 |
| 3D, particles, shaders, WebGL background | 1, 4 with the 3D guide, 7 |
| "Make it look like Apple" / Liquid Glass | 2 with the Apple guide, 5, 6, 7 |
| Art, 3D models, textures, animated illustrations | Asset guide, then 3, 7 |
| A custom animated gradient | Gradient guide, then 3, 7 |
| A video: title card, promo, explainer, motion graphics, social cut | **Video guide**, then 7 (look at rendered frames) |
| A SaaS app, dashboard, admin panel or hackathon MVP prototype | **SaaS track** below (S0 → S6), then 5, 6, 7. Skip cinematic motion and 3D unless asked |
| One app screen: "the files page is messy", "the dashboard is too technical" | 0, S3, **App screen patterns**, 5, 6, 7 |

## The steps

**0. Briefing.** Learn the page's purpose, audience, the one action a
visitor should take, the content, and any brand (logo, colours, fonts) or
Figma file. Read the project to learn its stack. Ask only what you can't
infer. If the page already exists, look at it first, then, unless the user
already said which, ask: **polish**
(keep the design, fix issues), **critique only**, or **full redesign kept
separate** (new branch or page). Recommend polish unless it looks generic
or broken.

**1. Research.** Find 3–5 real references close to the page's purpose and
mood, and show the user a short list with one line on why each fits. Learn
patterns; never copy a site.

**2. Direction.** Commit to **one** idea: composition, type pairing, palette,
imagery and a section-by-section plan, taken from the subject itself rather
than category defaults. Write it down briefly so later steps don't drift.
Mixing three references produces mush.

**3. Build.** Use the project's own stack. Set design tokens first (colour,
type scale, spacing, radius) as variables, then build sections top to
bottom. Use the general component library for everyday UI. Check library
APIs in current docs before writing non-trivial code.

**4. Motion.** For each element decide whether it should move at all, then
its purpose, property, curve and duration. Pick the tool from the motion
guide. Respect `prefers-reduced-motion`.

**5. Polish.** Every interactive element gets hover, focus-visible, active
and disabled states; consistent easing and timing; tap feedback on phones.

**6. Review.** Critique honestly: hierarchy, alignment, spacing rhythm,
colour contrast (body text ≥ 4.5:1), copy, responsive layout. Fix what you
find before moving on.

**7. Verify.** Run the page in a real browser. Screenshot at desktop and
phone widths (and dark mode if supported), check the console for errors,
stress it with long text, empty states and narrow screens. Fix and repeat
until it holds up, then show the user the screenshots.

### Before you ship (part of step 7, for any public page)

Check each line on the built page, fix what fails, and report anything you
couldn't check.

**Speed**
- [ ] Aim for Core Web Vitals "good": LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1
      (measure on a production build, phone profile, e.g. Lighthouse).
- [ ] Images in WebP/AVIF at display size with width and height set; lazy-load
      below the fold, never the hero.
- [ ] Video compressed, muted, with a poster; not loaded until needed.
- [ ] Heavy libraries (3D, embeds) loaded only where used.

**Search and sharing**
- [ ] A unique title and description per page; one `h1`; headings in order.
- [ ] Social preview: Open Graph and Twitter tags with a 1200×630 image.
- [ ] Favicon and app icon; `lang` on `html`; canonical URL.
- [ ] `sitemap.xml` and `robots.txt`; nothing public blocked by `noindex`.

**Accessibility**
- [ ] Everything works with the keyboard alone, focus is visible and in a
      sensible order, and menus and dialogs close with Esc.
- [ ] Meaningful alt text (empty for decoration); form fields have labels;
      buttons say what they do.
- [ ] Contrast: body text ≥ 4.5:1, large text and controls ≥ 3:1.
- [ ] Usable at 200% zoom and 320px width; motion respects
      `prefers-reduced-motion`.

**Words**
- [ ] The first screen says what this is, for whom, and what to do next.
- [ ] Concrete facts over vague claims; no lorem ipsum or placeholder text.
- [ ] No invented numbers, quotes, logos or reviews; confirm real ones with
      the user.

## Toolbox

**Needs:** `none` works immediately · `install` add a package or skill ·
`connect` add an MCP server, no account · `sign-in` the user must log in
to an account before it works. Tell the user before using a `sign-in` tool.

| Hero | Step | Tool | Job | Needs | If missing |
|---|---|---|---|---|---|
| Doctor Strange | 1 | Awwwards MCP | Award-winning references, design DNA, motion analysis | connect | Search the web for award-winning sites in the same category |
| Spider-Man | 1 | Scrapling MCP | Screenshots and content of any reference URL | connect | Open the URL in the browser tool and screenshot it |
| Scarlet Witch | 1, 3 | AnimatedWebs MCP | Cinematic heroes, video and WebGL backgrounds, animated components | **sign-in** (component code needs a paid plan) | Build the hero with the motion or 3D guide |
| Vision | 0 | Figma MCP | Turns the user's Figma design into code | **sign-in** | Ask for screenshots of the design |
| Nick Fury | 2 | `design-taste-frontend` skill | Commits to one non-generic direction | install | Follow step 2 above |
| Wakanda | 2, 5 | `apple-design` skill | Apple-style restraint and Liquid Glass | install | Follow the Apple guide below |
| Iron Man | 3 | `react-best-practices` skill | Clean, fast component code | install | Follow the project's own conventions |
| Falcon | 3 | **shadcn/ui** (React + Tailwind; `npx shadcn@latest add button` copies the component code into the project) | The one general component library: buttons, forms, dialogs, menus, tabs, cards | none (npm) | Not React but uses Tailwind (plain HTML, Vue, Svelte…) → **daisyUI**, the same kind of ready components as a Tailwind plugin (`@plugin "daisyui";`); no Tailwind → build simple accessible components by hand |
| Ant-Man | 3 | **HyperUI** (plain HTML + Tailwind v4; add `.md` to any hyperui.dev component page to read its code, index at `hyperui.dev/llms.txt`) | Whole page sections to copy: headers, features, pricing, FAQs, footers, app shells | none | Build the section with Falcon's components |
| Loki | 3, 4 | **Magic UI** (React + Tailwind, installs like shadcn/ui: `npx shadcn@latest add @magicui/bento-grid`) | Ready animated pieces for landing pages: text effects, marquees, bento grids, moving backgrounds | none (npm) | Build the effect with the motion guide |
| Gamora | 3, 4 | **React Bits** (`reactbits.dev`): a free copy-in component library plus a registry the shadcn MCP server can search. Not a skill. See "React Bits" below | 220+ single animated pieces: text effects, cursor effects, shader and particle backgrounds, animated cards, micro-interactions | none (shadcn CLI); MCP: connect, no account | Build the effect with the motion guide |
| Jarvis | 3, 4 | Context7 MCP | Current official docs for any library | connect | Read the library's official docs site |
| Thor | 4 | `animate` skill + Framer Motion / GSAP / CSS | Purposeful motion at 60 fps | install / none | Use the motion guide below |
| Captain Marvel | 4 | Three.js, React Three Fiber, GLSL, TSL; Three.js MCP | 3D, particles, shaders, GPU physics | none (npm); MCP: connect | Use the 3D guide below |
| Rocket | assets | Spline + Spline MCP | Build and edit 3D scenes, embed them | **sign-in** (Spline account; daily call allowance) | Embed a public Spline scene URL, or use Three.js |
| Groot | assets | Unicorn Studio | Ready WebGL effects: distortion, glow, liquid | **sign-in** (user designs it and shares the embed code) | Use the 3D guide or a gradient tool |
| Star-Lord | assets | LottieFiles | Animated illustrations, icons, loaders | none to play; free account to download many files | Use CSS or SVG animation |
| Drax | assets | Poly Haven, ambientCG | Free CC0 textures, materials, HDRIs, 3D models | none | — |
| Black Widow | 5 | `emil-design-eng` skill | Easing, timing, micro-interactions | install | Follow step 5 above |
| Captain America | 6 | `impeccable` skill | Design critique and fixes | install | Follow step 6 above |
| Hawkeye | 7 | Browser tool (built-in pane, browser extension or Playwright) | Screenshots, console errors, responsive checks | connect | Ask the user to check and share screenshots |
| Hulk | 7 | `break-ui` skill | Stress-tests long text, empty states, odd sizes | install | Follow step 7 above |
| Quicksilver | video | **Remotion** (`remotion.dev`): a React framework that renders video from code, with a live preview called Studio. Its own agent skills install into the project. See the Video guide | Motion graphics and videos as MP4: title cards, promos, explainers, captions, data and map animations | none (npm, Node 20.19+ or 22.13+); free for individuals and teams up to 3, otherwise a paid licence | Use `motion-reel` (canvas film, no React) |

### React Bits (Gamora) in detail

What it is: a **component library you copy in**, not a skill and not an
installed package. About 220 free components in five groups: text animations,
animations (cursor, hover, borders), components (cards, navigation, galleries),
micro (buttons, toggles) and backgrounds (gradients, particles, shaders).
Every component comes in four flavours, `JS` or `TS` and `CSS` or `TW`
(Tailwind). **Pick a `CSS` flavour when the project has no Tailwind.**

- **Install:** `npx shadcn@latest add @react-bits/SplitText-TS-CSS` (the
  registry must be in `components.json`), or the full URL form
  `npx shadcn@latest add https://reactbits.dev/r/SplitText-TS-CSS`, or
  `npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-CSS`. Names are
  PascalCase; the index of every component is `reactbits.dev/llms.txt`.
- **MCP (connect, no account):** React Bits has no server of its own. Add
  `"registries": { "@react-bits": "https://reactbits.dev/r/{name}.json" }` to
  `components.json`, then connect the **shadcn MCP server**
  (`npx shadcn@latest mcp init --client <client>`) so the agent can search and
  add components.
- **Free tools in the browser (no install, `reactbits.dev/tools`):** Background
  Studio (tune a background, export code, image or loop video), Center Stage
  (product shots from screenshots), Shape Magic (logo marks), Texture Lab
  (photo and video effects), Sound Lab (interface sounds). Exports can go in
  commercial work but can't be resold as packs.
- **Dependencies vary:** many use `gsap`, `motion`, `three` or `ogl`. Check a
  component's imports and install only those; skip it if the project would need
  a library it doesn't have for one small effect.
- **Other frameworks:** official ports exist: Vue Bits, Svelte Bits, Solid Bits.
- **Pro is separate and paid** (`pro.reactbits.dev`: page blocks, app UI,
  templates, and an Agent Kit of design-direction skills). Never suggest a Pro
  install command without a licence, and don't guess Pro item names. Two Pro
  items are free: the Portfolio template and the **Terminal Dark** skill.

## Bundled skills: which one for which job

All of these ship inside this plugin. Load one only when its job comes up.

| Job | Skills |
|---|---|
| Direction and taste | design-taste-frontend, design-elevation, design-guide, no-ui-slop, learn-taste, ask-emil |
| Critique and review | impeccable, design-critique, web-design-guidelines, web-review |
| UX, flows and structure | ux-strategy, ux-research, uxkin-research, journey-mapping, information-architecture, interaction-design |
| Design systems and teams | design-systems, design-ops, web-design-system, design-md |
| Words | ux-writing, plain-language |
| Accessibility | accessibility-audit |
| Building | frontend, react-best-practices, modern-web-guidance, pick-ui-library, tabler-ui, prototype, build-ui, ui-from-screenshot, ui-states, ask-sonner |
| Motion: build | animate, choreograph, gestures, animation-vocabulary |
| Motion: judge and fix | review-animations, improve-animations, find-animation-opportunities, remove-animations, interrupt-ui, animation-performance |
| Polish and platform feel | emil-design-eng, apple-design, mobile-native, fix-layout-shift |
| Native apps (iOS, React Native) | ios-screens, write-swift, animate-expo |
| Assets and video | design-assets, motion-reel |
| Stress testing | break-ui |

## Style directions: any taste

Never default to one look. Take the style from the subject and the user's
taste; if unsure, offer three very different ones and let them choose.

| Style | Feels like | Key moves |
|---|---|---|
| Minimal | Calm, confident | Space, one typeface, one accent |
| Editorial | Magazine | Big serif headlines, columns, strong photography |
| Swiss / grid | Precise | Visible grid, flush-left sans, few colours |
| Dark technical | Engineering, defence | Near-black, hairlines, mono data, real specs |
| Apple-like | Premium product | One idea per screen, large imagery, soft motion |
| Glass / liquid | Light, layered | Blur and translucency over rich backgrounds |
| Brutalist | Raw, loud | Hard edges, huge type, system colours |
| Playful | Friendly, young | Bright colour, rounded shapes, springy motion |
| Luxury | Quiet, expensive | Restraint, fine serif, slow reveals |
| Retro / nostalgic | Era-specific | Period type, textures, limited palette |
| Organic / natural | Warm, crafted | Earth tones, soft shapes, real textures |
| Bento / dashboard | Dense, scannable | Tiles of varied size, clear hierarchy |
| Immersive 3D | Experiential | One WebGL scene that carries the story |
| Data-first | Tool, product | Tables and charts first, decoration last |

These are starting points, not templates: mix only with a reason, and keep
contrast and readability in every style.

## Inspiration and templates

Start every new design from real, excellent work, then make something of your
own. Pick 3–5 references that fit the subject and say what you take from each.

**Look (inspiration only, never copy code, text, images or brand):**

| Source | Good for |
|---|---|
| https://www.awwwards.com | Award-winning sites, motion and interaction |
| https://animatedwebs.com | Beautiful animated heroes, backgrounds, templates and components |
| https://www.cssdesignawards.com, https://thefwa.com | Award winners and experimental work |
| https://godly.website, https://minimal.gallery | Curated modern and minimal sites |
| https://onepagelove.com, https://land-book.com, https://www.lapa.ninja | Landing pages by category |
| https://www.siteinspire.com | Editorial and studio sites |
| https://mobbin.com | Real app screens and flows (limited free tier) |

**Use (templates and blocks you may build from; check each licence):**

| Source | What you get | Licence note |
|---|---|---|
| https://animatedwebs.com | Animated components, hero templates, backgrounds and gradients, through its MCP (`https://mcp.animatedwebs.com`) | proprietary: sign-in needed, component code needs a paid plan, follow its terms |
| https://ui.shadcn.com/blocks | Dashboards, sidebars, auth blocks | MIT |
| https://hyperui.dev | Tailwind marketing and app sections | MIT |
| https://magicui.design | Animated landing-page pieces | free set is MIT |
| https://blocks.tremor.so | Dashboard and chart blocks | MIT |
| https://vercel.com/templates, https://astro.build/themes/ | Full starters | varies per template: read it |
| https://html5up.net | Static HTML templates | CC BY 3.0: credit required |

A template is a skeleton: change the type, colour, layout rhythm, imagery and
copy until it belongs to this subject and no longer looks like the template.

## Getting a missing tool

When a task **clearly needs** a skill or MCP server that isn't available,
ask the user to add it, giving its location from the tables below:

> "This needs **<tool>** (<what it adds for this task>). Get it here:
> <link>. To add it: <how>. Add it, or should I continue with <fallback>?"

Rules: ask only for what this task needs, once per tool; **never install,
connect or sign in without the user's yes**; if they say continue, use the
fallback. These are third-party projects: tell the user to look over the
source before installing. If a link fails, search the tool's official docs
and don't guess a replacement address.

### MCP servers (tools)

"Remote" means: add the URL as a remote (HTTP) MCP server in the agent's MCP
settings. "Local" means: install it, then register the command.

| Tool | Location | How to add | Account |
|---|---|---|---|
| Awwwards | https://github.com/INSANE0777/Awwwards-mcp (docs: https://awwwards-mcp.vercel.app) | Local: `npm i -g awwwards-mcp`, command `awwwards-mcp` | none |
| Scrapling | https://github.com/D4Vinci/Scrapling (docs: https://scrapling.readthedocs.io/en/latest/ai/mcp-server/) | Local: `pip install "scrapling[ai]"`, `scrapling install`, command `scrapling mcp` | none |
| Context7 | https://github.com/upstash/context7 | Remote: `https://mcp.context7.com/mcp` | none to start |
| Playwright (browser) | https://github.com/microsoft/playwright-mcp | Local: command `npx @playwright/mcp@latest` | none |
| Chrome DevTools (speed checks) | https://github.com/ChromeDevTools/chrome-devtools-mcp | Local: command `npx chrome-devtools-mcp@latest` | none |
| Three.js | https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/threejs-server | Local: run from source, see its README | none |
| Figma | https://developers.figma.com/docs/figma-mcp-server/ | Remote: `https://mcp.figma.com/mcp` | sign-in |
| AnimatedWebs | https://animatedwebs.com | Remote: `https://mcp.animatedwebs.com` | sign-in; some code needs a paid plan |
| Spline | https://docs.spline.design/generate/spline-mcp-server | Remote: `https://mcp.spline.design/mcp` | sign-in; daily call limit |

Unicorn Studio has no MCP server: the user designs the effect at
https://www.unicorn.studio and shares the embed code.

### Skills

All of these ship **inside this plugin**, so use them directly. Only if this
skill was installed without the plugin: add with `npx skills add <repo> --skill <name>`, or copy the skill's folder
from the repository into the agent's skills directory.

| Skill | Repository | Name |
|---|---|---|
| design-taste-frontend | https://github.com/Leonxlnx/taste-skill | `design-taste-frontend` |
| impeccable | https://github.com/pbakaus/impeccable | `impeccable` |
| apple-design | https://github.com/emilkowalski/skills | `apple-design` |
| emil-design-eng | https://github.com/emilkowalski/skills | `emil-design-eng` |
| animate | https://github.com/emilkowalski/skills | `animate` |
| animation-performance | https://github.com/emilkowalski/skills | `animation-performance` |
| break-ui | https://github.com/emilkowalski/skills | `break-ui` |
| react-best-practices | https://github.com/vercel-labs/agent-skills | `react-best-practices` |
| web-design-guidelines | https://github.com/vercel-labs/agent-skills | `web-design-guidelines` |

## SaaS track: fast app prototypes (hackathons, MVPs)

The goal is a clickable app that looks real in a demo, within hours. Start
from free, open-source code, not a blank page or a paid gallery. Use only
the sources in the table below. The paid parts of galleries such as SaaS
Interface or Mobbin are optional extras the user may already own; never
require them.

**S0. Briefing (5 minutes).** Learn the product in one sentence, the user,
the **one core action** the demo must show (e.g. "upload a CSV and see
insights"), and the stack. Ask only what you can't infer.

**S1. Screen list.** Plan screens in this order, so there's always something
to demo if time runs out:
1. App shell: sidebar, top bar, user menu, command palette (⌘K)
2. **Core action flow**: the screen(s) that do the one thing
3. Main dashboard: KPI cards, one chart, one recent-activity table
4. Sign in / sign up
5. Onboarding (2–3 steps) and **empty states** for every list
6. Settings (profile, team, billing tab)
7. Pricing page (3 tiers), only if the pitch needs it

**S2. Pick a starting point** (from the verified table):
- Next.js + want everything prebuilt → clone **`satnaing/shadcn-admin`**
  (Vite) or **`Kiranism/next-shadcn-dashboard-starter`** (Next.js).
- Need auth + Stripe billing wired → **`nextjs/saas-starter`**.
- Existing project or another React setup → add **shadcn/ui blocks**:
  `npx shadcn@latest add dashboard-01 sidebar-07 login-03 signup-01`.
- Analytics-heavy screens → **Tremor** components and blocks.

**S3. References (free).** Look at 3–5 real screens for the core flow:
screenshot the free tiers of real SaaS apps in the browser tool, browse
Mobbin's free tier (limited apps, 3 collections), look at SaaS Interface's
free category previews, and read the shadcn and Tremor block previews. Learn layout and patterns; never copy a product's
branding.

**S4. Direction, app-style.** One accent colour, a neutral base, one font
family (two at most), 4px or 8px spacing grid, a dense-but-calm table style,
light and dark themes from shadcn's CSS variables. For a stronger look, use
the `design-taste-frontend` skill in its app-screens mode.

**S5. Fake it convincingly.** Seed realistic data with **Faker** (fixed seed
so screenshots stay the same), serve it through **MSW** mock handlers or a
local JSON file, and simulate latency so loading skeletons show. Toasts with
**Sonner**, forms with **React Hook Form + Zod**, tables with **TanStack
Table**, charts with **Recharts** (what shadcn charts use), icons with
**Lucide**. Add a real backend only if the demo needs it: **Supabase** or
**Better Auth + Drizzle**.

**S6. Demo-proof.** Every screen has loading, empty and error states; the
core flow works end to end with no dead buttons; a seeded demo account logs
in with one click; it works on a phone width. Then run steps 5, 6 and 7.

### Page gallery: prebuilt pages to copy (all free, open source)

A bundle of real, working pages, grouped by what the screen does. Pick the
page, copy it from the repo path, then rename, recolour and re-seed it.
Paths were checked in each repo's main branch on 2026-12-03.

**A = `satnaing/shadcn-admin`** (Vite + TanStack Router, MIT, no paid services)
**K = `Kiranism/next-shadcn-dashboard-starter`** (Next.js 16, MIT; auth uses
Clerk and errors use Sentry, both hosted services: swap in Better Auth or
remove them if you want no sign-ups)
**S = `nextjs/saas-starter`** (Next.js, MIT; Postgres + Stripe test mode)
**B = shadcn/ui blocks** (`npx shadcn@latest add <name>`)
**T = Tremor** templates (`tremorlabs/template-*`) and blocks.tremor.so

| Page you need | Copy from | Includes |
|---|---|---|
| App shell: sidebar, collapsible nav, top bar, user menu | B `sidebar-07` (collapses to icons), `sidebar-03` (submenus); A `src/routes/_authenticated/route.tsx` | Sidebar toggle, mobile drawer, breadcrumbs |
| Dashboard: KPI numbers + charts + table | B `dashboard-01`; A `src/features/dashboard`; K `src/app/dashboard/overview` (area, bar, pie stats, recent sales) | Stat cards, area/bar/pie charts, data table |
| Analytics-heavy dashboard | T `template-dashboard`, `template-insights`, `template-overview` | KPI rows, line/bar/donut charts, filters |
| **CRUD table**: list, search, filter, sort, paginate, create/edit/delete | A `src/features/users`, `src/features/tasks`; K `src/app/dashboard/product` + `src/app/api/products` | TanStack Table, row actions, dialogs, bulk select |
| Record detail / edit form | K `src/app/dashboard/product/[productId]`; K `src/app/dashboard/forms/sheet-form` (edit in side sheet) | Zod-validated form, save and cancel |
| Forms: basic, advanced, multi-step wizard | K `src/app/dashboard/forms/basic`, `/advanced`, `/multi-step` | React Hook Form + Zod, stepper |
| Database or record browser | T `template-database` | Table-first data view |
| Planner / kanban board | K `src/app/dashboard/kanban`; T `template-planner` | Drag-and-drop columns |
| **Settings with toggles**: profile, account, appearance, notifications, display | A `src/features/settings/*` | Switches, theme toggle, radio groups, save bar |
| Team / workspace settings | K `src/app/dashboard/workspaces`, `/workspaces/team`; S `app/(dashboard)/dashboard/page.tsx` | Members list, invite, roles |
| Security / activity log | S `app/(dashboard)/dashboard/security`, `/activity` | Password change, delete account, audit feed |
| Billing / plans | K `src/app/dashboard/billing`; S `app/(dashboard)/pricing` | Plan cards, Stripe checkout (test mode) |
| Notifications inbox | K `src/app/dashboard/notifications` | List with read/unread |
| Chat / AI chat | A `src/features/chats`; K `src/app/dashboard/chat`, `/ai-chat` | Message list, composer |
| Apps / integrations grid | A `src/features/apps` | Connect/disconnect toggles, filter |
| Sign in, sign up, OTP, forgot password | B `login-01…05`, `signup-01…05`; A `src/features/auth/*` | Split-image and centred layouts |
| Error pages: 401, 403, 404, 500, maintenance | A `src/features/errors` | Ready-made states |
| Help centre | A `src/routes/_authenticated/help-center` | Simple support page |

**"Like Linear / Stripe / Vercel"**: when the user names a popular product,
screenshot its public or free-tier screens in the browser tool to learn its
patterns (density, spacing, nav, table style). Then build from the gallery
above with original branding. Never copy a real product's logo, name,
illustrations or pixel-exact layout, and never present the prototype as
that product.

**Assemble fast:** shell first (sidebar + nav + theme toggle), then the core
CRUD page wired to Faker + MSW data, then dashboard, settings, auth. Keep one
`lib/mock-data.ts` (Faker, fixed seed) feeding every page so numbers agree
across screens.

### App screen patterns: file pages and calm home screens

Rules for two screens people often find "messy" or "too technical". They come
from real redesigns, not from a template, so keep the project's own look.

**House style (when the project has no brand of its own).** Warm dark grey
background, one accent colour, one font (**Geist**), plenty of space. Say
status in plain words ("Connected and ready", "Last seen 2 hours ago"), not
glowing green dots; red is only for something wrong. Everyday words on every
label: "Server storage", not "Vault instance".

**File page** (file manager, media library, documents), like Dropbox or
Google Drive:
1. **Top:** one title, a switch if files live in more than one place, one
   search box and **one** main button (Upload). Nothing else.
2. **Finding your way:** breadcrumbs where every part is a link, an Up button,
   and on wide screens a left panel with quick places (Photos, Downloads…)
   above a folder tree that loads each folder when it is opened. The browser's
   **Back** button must go to the previous folder; if folder names are private,
   keep the path in the router's history state, not in the address, because
   servers log addresses.
3. **Contents:** folders first as small cards, then files as cards with real
   picture previews, or a coloured icon per file type. Offer grid and list,
   and sorting by name, date and size. Load previews only when on screen.
4. **Click a file:** a details panel on the right with a big preview, Download
   and Delete, then type, size, date and place. Esc closes it. Rows stay clean:
   at most Download and "…" on each.
5. **Quiet extras** in a thin bottom bar: number of items, space used, Show
   hidden files (off by default).
6. **States:** skeleton cards while loading, a short sentence when empty, and
   when locked or signed out **only** the one thing to do (the password box).
7. **Phone width:** hide the tree, show the quick places as buttons, and open
   details over the list.

**Home or overview page.** Answer two questions: is it working, and what can I
do? Show the name, one plain status line, 3–4 big tiles for the main actions
and at most one helper strip. Leave out IDs, addresses, versions and raw
numbers; put settings on the page that uses them and rare or risky actions in
a "…" menu. If people come to read numbers (sales, analytics), use the
dashboard from the gallery above instead.

**Check these, they broke before:**
- Short class names (`.folder`, `.app`) clash with other styles: prefix them.
- Phone overflow: use `minmax(0, 1fr)` in grids and `min-width: 0` in flex rows.
- Dates from different sources (numbers and text): convert before sorting.
- Private previews: forget them, and close the panel, when the user locks.

### Verified free and open-source sources (checked 2026-12-03)

Licences read from each GitHub repo's licence file or npm; "active" means
the repo was not archived and had commits in 2025–2026. Re-check a licence
before shipping commercially.

| Source | What you get | Licence | Status |
|---|---|---|---|
| shadcn/ui (`shadcn-ui/ui`), ui.shadcn.com/blocks | Components + blocks: dashboard-01, sidebar-01…16, login-01…05, signup-01…05, charts | MIT | Active; blocks page says "Open Source. Free forever."; block registry URLs tested (HTTP 200) |
| `satnaing/shadcn-admin` | Full admin dashboard: tables, settings, auth pages, dark mode (Vite + React) | MIT | Active |
| `Kiranism/next-shadcn-dashboard-starter` | Next.js dashboard starter with auth, tables, forms | MIT | Active |
| `nextjs/saas-starter` | Next.js SaaS with auth, Stripe billing, team settings, Postgres | MIT | Not archived; last commit Dec 2025 |
| `shadcn-ui/taxonomy` | Example Next.js app: auth, dashboard, billing, docs | MIT | Not archived; older Next.js patterns |
| Tremor (`tremorlabs/tremor`), blocks.tremor.so | Dashboard/chart components; blocks and templates | Apache-2.0 (components), MIT (blocks) | Blocks site: "now free and open-source" |
| Tremor templates (`tremorlabs/template-dashboard`, `-insights`, `-overview`, `-database`, `-planner`) | Full dashboard apps | MIT (`template-dashboard-oss`: Apache-2.0) | Not archived; commits Dec 2025–Jan 2026 |
| Origin UI → `cosscom/ui` | Extra shadcn-style components (inputs, tables, steppers) | MIT | Active (repo moved from `origin-space/originui`) |
| Recharts | Charts | MIT | Active |
| TanStack Table | Sorting, filtering, paginated tables | MIT | Active |
| React Hook Form + Zod | Forms and validation | MIT, MIT | Active |
| Sonner, cmdk (`dip/cmdk`) | Toasts; ⌘K command palette | MIT, MIT | Active |
| HyperUI (`markmead/hyperui`) | Copy-paste Tailwind sections and app parts | MIT | Active (checked 2026-12-07) |
| Magic UI (`magicuidesign/magicui`) | Animated landing-page components | MIT | Active (checked 2026-12-07); its Pro templates are paid, don't need them |
| Remotion (`remotion-dev/remotion`) | Videos and motion graphics from React code | Free for individuals and organizations of up to 3 people, paid above that (per Remotion's licence skill; read `remotion.dev/docs/license`) | Active (v4.0.550 tested 2026-12-16: scaffold, Studio and MP4 render all worked) |
| React Bits (`DavidHDev/react-bits`) | Animated text, cursor, background and card components | MIT + Commons Clause: use in any app or site, paid ones included; don't sell or redistribute the components themselves (GitHub lists the licence as "Other", so read `LICENSE.md`) | Active (checked 2026-12-16: not archived, pushed 2026-12-15, about 54k stars); React Bits Pro is a separate paid library, don't need it |
| Lucide | Icons | ISC | Active |
| Geist (`@fontsource-variable/geist`) | Clean app font, self-hosted | OFL-1.1 | v5.3.1 checked 2026-12-07 |
| Faker (`@faker-js/faker`) | Realistic seeded fake data | MIT | Active |
| MSW (`mswjs/msw`) | Mock API in the browser and Node | MIT | Active |
| Supabase | Postgres, auth, storage (self-host or hosted) | Apache-2.0 | Active; hosted free tier not verified here |
| Better Auth, Drizzle ORM | Auth library; type-safe ORM | MIT, Apache-2.0 | Active |
| Mobbin (free tier) | Real app screen gallery | Proprietary, free plan | Limited apps, no flows, max 3 collections |
| SaaS Interface (`saasinterface.com/pages/<kind>/`, e.g. `library`) | Real SaaS screens by page type | Proprietary, look only | About 9 previews per category without signing in (seen 2026-12-07); the rest is paid |

**Not used:** `vercel/nextjs-subscription-payments` and `pocketbase/pocketbase` (archived
on GitHub when checked), Refero and Figma Community (free access could not
be verified).

## iOS guide

Follow Apple's Human Interface Guidelines and check current docs.

- Structure: tab bar for top-level areas, navigation stack for depth, sheets
  for focused tasks; large titles where they help.
- Touch targets at least 44×44 pt; respect safe areas and the home indicator.
- System fonts with **Dynamic Type**, system colours, SF Symbols, light and
  dark mode.
- Keep standard gestures (swipe back); motion should be interruptible.
- Verify in the simulator on a small and a large iPhone, largest text size,
  dark mode, and with VoiceOver labels.

## Android guide

Follow Material Design 3 and check current docs.

- Structure: bottom navigation bar (3–5 destinations) on phones, navigation
  rail or drawer on larger screens; top app bar; one floating action button
  only for the main action.
- Theme with colour roles (primary, surface, on-surface…), dynamic colour
  where it suits the brand, the Material type scale, an 8 dp spacing grid.
- Touch targets at least 48×48 dp; draw edge to edge and handle system bar
  and keyboard insets; support the back gesture.
- In Jetpack Compose use `MaterialTheme` and Material 3 components rather
  than hand-drawn ones; don't copy iOS patterns.
- Verify in an emulator at two screen sizes, large font scale, dark theme and
  with TalkBack labels.

## Presentation guide

- Ask who is in the room, how long, and the one thing they should decide.
- Write the storyline before any slide: problem → what you do → proof → plan →
  ask. One idea per slide; each headline is a full claim, not a topic.
- Few words, large type (nothing under 24 pt), one grid, two fonts at most,
  one accent colour, real images and honest charts with labelled axes.
- Build in what the user needs: `.pptx` (python-pptx), web slides (reveal.js)
  or Figma / Canva if connected.
- Verify by rendering every slide and viewing it small: if the headlines alone
  don't tell the story, rewrite them. Never invent numbers, customers or logos.

## Video guide: motion graphics

Two tools make a video from code. Pick one and say why.

| The video is… | Use |
|---|---|
| React-based, edited in a live preview, built from the project's own fonts and components, or one that will be re-rendered with new text | **Remotion** (below) |
| A product reel or showreel with a synthesized score and sound effects, a lyric video, or a quick one-off with no React project | `motion-reel` skill (canvas film, needs ffmpeg, Playwright and `uv`) |

**Remotion** is the tool for motion graphics: every frame is a React component
driven by `useCurrentFrame()`, and `npx remotion render` writes an MP4. It is
not a skill; the skills below come from Remotion itself.

1. **Check:** Node 20.19+ or 22.13+, npm and Git. Look in the folder first,
   hidden files included. If it already holds a Remotion project, use it and
   keep its compositions. If the folder has other work in it (a website, say),
   make the video project in its own new folder, never inside that project.
2. **Create:** `npx --yes create-video@latest --yes --blank --skills my-video`
   scaffolds the blank template and installs Remotion's skills into the project
   under `.agents/skills/` (`remotion-create`, `remotion-studio`,
   `remotion-render`, `remotion-markup`, `remotion-interactivity`, and others).
   If they are missing, run `npx remotion skills add` in the project. They come
   from `remotion-dev/skills` on GitHub and run with full agent permissions, so
   read each `SKILL.md` before following it.
3. **Preview first:** run `npx remotion studio` and keep it running so the user
   watches every edit. In an in-app browser use `--no-open` and open the printed
   URL.
4. **Build:** follow `remotion-create` and `remotion-markup`. Animate only with
   `useCurrentFrame()` and `interpolate()`; CSS `transition`, CSS `animation` and
   Tailwind animation classes don't render. Use `translate`, `scale` and
   `rotate` properties, `Sequence` for scenes, and `fps` from `useVideoConfig()`
   for seconds. Load fonts with `npx remotion add @remotion/google-fonts`. Give
   each composition its own `<Composition>` with an inline `defaultProps`
   object.
5. **Design the frame, not a webpage:** one thing to notice per scene; keep key
   text 80 px from the sides and 100 px from the top and bottom at 1080 wide;
   headline 84 px or larger and supporting text 44 px or larger at 1920 wide.
   Use the project's own colours and fonts.
6. **Render and check:** `npx remotion compositions` lists IDs, then
   `npx remotion render <CompositionId> out/video.mp4`. Always pass the ID.
   Check real frames with `npx remotion render <Id> out/frames --frames=0,60,120
   --image-format=png` and view them. Confirm the MP4 exists, with `ffprobe` for
   size and length. Run `npm run lint`, which also type-checks.
7. **Licence:** Remotion is free for individuals and organizations of up to 3
   people. Anyone else needs a paid licence (`remotion.dev/docs/license/pricing`).
   Tell the user before delivering a commercial video and check, don't assume.

Other Remotion skills load only when the job needs them: captions and subtitles,
maps and routes, audio visualization, transitions, 3D, Lottie, Elements
(reusable video components), and `remotion-upgrade` for version changes.

### Directing a motion-graphics video (any tool)

For a web designer this is how to make a hero loop, a product demo, a launch
video, a case-study reel or a social cut. Work in four steps: **ingredients,
storyboard, build, sound.** Three levels, each adds to the one before:

1. **Prompt only:** the agent builds the whole film from your assets.
2. **Add outside tools:** AI voice-over, generated music, your own cut-out
   images animated with a puppet or parallax effect.
3. **Add 3D:** a free 3D program such as Blender, driven by the agent in the
   background (`blender --background --python scene.py`), gives real lighting,
   materials and camera moves for a product shot. Shapes-only scenes look flat.

Rules that raise quality (from a practitioner's walkthrough; they are one
author's tested opinions, so keep what the user's eye agrees with):

1. **Real, high-resolution references.** Give the logo as a clean high-res file
   and real screenshots of the interface. Without them the agent redraws a fake
   logo or app, and a logo cropped from a screenshot looks bad.
2. **Storyboard first, numbered, and approved** before any animation is built.
   It costs far less to change a storyboard than a render.
3. **Every shot becomes the next one.** Say "no cross-dissolves": a shape turns
   into the next shape, an object morphs into the next object, so the film is
   one continuous motion, not shots stacked.
4. **Keep the action in the dead centre** so the eye never has to jump; effects
   happen around it.
5. **Always something moving**, even a slow camera drift, or the film goes stale.
6. **Visuals first, sound last.** Changing the animation later breaks the sound
   timing.
7. **Shallow depth of field** (ask for it by name) blurs the background and gives
   a shot-on-camera look.
8. **Text:** each word slides up into place, one after another. No bouncing, no
   letter-by-letter fades.
9. **Voice-over after the cut.** Finish the animation at its exact length, then
   write words that fit those shots and generate the voice (an ElevenLabs
   connector works; it needs an account). For music, have the agent write the
   prompt for the exact length (Suno is one option; account needed).
10. **Sound effects:** use a licensed pack placed at the right moments; check
    the licence before commercial use.
11. **3D: light it like a studio,** not from one point, and compare the render to
    the real product, checking every detail (the walkthrough's first AirPods
    render had parts cutting through each other).
12. **Direct it.** A short generic prompt gives a generic film. Describe the
    idea, each transition, the camera and the end frame. To land on a real
    photo, give that photo as the exact last frame.

For the web: export a short loop, compress it, add a poster frame, mute it, and
pause it off screen (see "Before you ship").

## Motion guide: pick one tool per effect

| The effect is… | Use |
|---|---|
| UI motion in React: hover, fade-up on enter, tab and page transitions | **Framer Motion** (`motion.div`, `whileInView`, `layoutId`, `AnimatePresence`) |
| Scroll-driven scenes in React (pinned stage, values tied to scroll) | **Framer Motion**: sticky stage → scroll progress → `useSpring` → `useTransform` → `style` |
| Long cinematic timelines, non-React sites, SVG morphs, text splitting | **GSAP + ScrollTrigger** (in React via `@gsap/react` `useGSAP` with refs) |
| Thousands of particles, 3D, shaders, physics | **Three.js / React Three Fiber** (see the 3D guide) |
| Simple hovers and one-shot reveals | **Plain CSS** transitions + `IntersectionObserver` |

Rules: don't add GSAP to a Framer Motion project (or the reverse) without a
reason. Any scroll animation follows **sticky stage → progress 0–1 → map to
values → apply as styles**. Pause animation and video when off screen.

## 3D guide: Three.js, React Three Fiber, shaders

Use it only when the effect needs the GPU. For a ready-made shader background,
try a gradient tool first.

**How rendering works.** JavaScript describes the scene; Three.js turns it
into GPU commands and shader code; the browser compiles the shaders once and
reuses them every frame. `WebGLRenderer` is the default and works everywhere;
`WebGPURenderer` is newer and falls back to WebGL.

**Shader types:** *vertex* places each corner, the GPU fills in the pixels
inside each triangle, *fragment* colours each pixel, *compute* crunches data
(real on WebGPU, emulated on WebGL by rendering into textures).

**Where shader code comes from, cheapest first:**
1. Built-in materials (`MeshStandardMaterial`, `PointsMaterial`…): no shader code.
2. `onBeforeCompile`: patch a built-in material.
3. `ShaderMaterial` / `RawShaderMaterial`: your own GLSL in `.glsl` files (`?raw` imports).
4. **TSL**: shaders written in JavaScript, compiled to WGSL or GLSL.

```js
import * as THREE from "three/webgpu";
import { Fn, uv, time, sin, mix, color } from "three/tsl";

const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = Fn(() => {
  const t = sin(time.add(uv().x.mul(3))).mul(0.5).add(0.5); // 0..1 wave over time
  return mix(color("#1d1e22"), color("#a4a6ab"), t);        // graphite → silver
})();
const renderer = new THREE.WebGPURenderer(); // falls back to WebGL
```

TSL and WebGPU APIs change often: check current docs before writing them.

**Particles at scale:** store each particle's position and velocity in float
textures and update them with shaders every frame (ping-pong), or use TSL
compute on WebGPU. Plain JavaScript on a 2D canvas tops out near 20,000
particles at 60 fps; the GPU handles about a million.

**Always:** pause the render loop off screen and when the tab is hidden; cap
pixel ratio (`dpr={[1, 2]}`); use fewer particles on phones; dispose GPU
resources on unmount; show a still image for reduced motion or no WebGL;
match uniform and attribute names exactly between JS and GLSL (a typo
silently gives 0).

## Apple guide: Apple look and Liquid Glass

Apple's habits: one idea per screen, big confident type, generous space, real
product imagery, motion that explains rather than decorates.

| Liquid Glass level | How | Use for |
|---|---|---|
| Frosted glass (default) | Translucent fill, `backdrop-filter: blur(20–30px) saturate(150%)`, 1px light edge, brighter top highlight, soft shadow | Navbars, cards, menus |
| True refraction | SVG `feDisplacementMap` (Chromium only) or a GLSL refraction shader | One hero moment, never every surface |

Keep text on glass readable and give a solid fallback where `backdrop-filter`
or WebGL is missing.

## Asset guide: free art, 3D and textures

Use the project's own media first. Check each asset's licence before
shipping and credit it where required. Never present a stock asset as the
client's own product.

| Need | Source | Plugs in with |
|---|---|---|
| 3D scene | Spline | `@splinetool/react-spline` or iframe |
| WebGL effect (distortion, glow, liquid) | Unicorn Studio | Its embed script, lazy-loaded |
| Animated illustration, icon, loader | LottieFiles | `@lottiefiles/dotlottie-react` |
| Textures, PBR materials, HDRIs, 3D models | Poly Haven, ambientCG (CC0) | Three.js / React Three Fiber textures |
| Shader ideas | Shadertoy | Study only; most code there is non-commercial |

## Gradient guide

| You want | Use | Needs |
|---|---|---|
| A gradient **video** (pick colours, noise, speed; export MP4 or 4K stills) | Gradient maker at gradients.juangarcia.ch | none; no licence stated, confirm use rights |
| A **live, coded** flowing gradient | ShaderGradient (`@shadergradient/react`) or Paper Shaders (`@paper-design/shaders-react`) | none (npm) |
| A ready WebGL gradient for a hero | AnimatedWebs Gradient Studio | **sign-in** |
| A slow colour drift | Plain CSS (`@property` + animated radial or conic gradients) | none |

A video gives exactly what was designed with no runtime code; live code stays
sharp at any size and can react to the mouse or scroll.

## Rules that always apply

- Call only the tools the request needs, and name them first.
- One design direction, never a blend.
- One component library per project. HyperUI sections, Magic UI and React Bits
  effects get the project's own colours, font and spacing. At most two
  Magic UI or React Bits effects in total on a landing page, none on app screens.
- Check current library docs before writing library code; match the version in `package.json`.
- Respect `prefers-reduced-motion`; pause video, WebGL and animation off screen.
- Keep media light: compress video, lazy-load embeds, add poster frames.
- Before using a `sign-in` tool, tell the user it needs their account.
- When a `connect` or `sign-in` tool would clearly improve the result and
  isn't set up, offer it to the user with what it adds, what it needs and the
  fallback (see "How to use this skill", point 3).
- If a tool fails or is missing, use its fallback and say so in one line.

## Report back

End with: the direction chosen and why (one or two lines), the references
that inspired it, desktop and phone screenshots, any tool that needed a
sign-in and wasn't available, and anything not done or not verified.

# Toolbox: MCP servers, libraries and where to get them

The tools (not skills) the workflow can use, with a fallback for each. For skills see catalog.md.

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

## Getting a missing tool

When a task **clearly needs** a skill or MCP server that isn't available,
ask the user to add it, giving its location from the MCP table below, or from catalog.md for a skill:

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

---
name: oum-design-skill
description: Oum's design guide. One skill to ask when you are unsure how to design a website, app, dashboard, 3D page, iOS or Android screen, slide deck or video. It works out what is needed, tells the AI which design skills and tools to use and in what order, uses the ones already installed, and offers to add the ones that are missing. Use it whenever the user says "oum design", "design avengers", or asks to design, build, redesign, polish, review or improve any screen, page or deck, or asks which design skill to use.
---

# Oum's design guide

This skill is a **guide**, not a collection. It holds no design tools of its own. It tells you
**what to use for which request**, **how to tell whether the user already has it**, and **what to do when
they don't**, so the user only ever has to ask this one skill.

Read this file first. Open a file in `references/` only when its job comes up.

## The routine, every time

This skill works like a **reverse proxy**. The user talks only to this skill. You pick the one
skill that fits, check it is installed, and **hand the work to it** as if the user had typed its
name. The user never has to name a skill, and never has to say which one you picked.

1. **Understand the request.** Use the table in step 1. Read the project folder for clues before
   asking anything.
2. **Choose ONE lead skill** (step 2). Add at most two helpers, and only for steps that need them.
3. **Check it is installed** (step 3).
4. **Installed: load it with your skill tool and follow it right now.** Do not ask the user whether
   to use it. **Missing: offer it once, then use the fallback** (step 4).
5. **Load a helper only when its step arrives**, never all at the start.
6. **Look at the result** in a real browser, or on the real target, before calling it done.

Say what you are doing in one line, for example: *"This is a confusing dashboard, so I'm using
design-critique first."* The only other thing you may say about routing is a missing-skill offer (step 4).

## 1. What is the user asking for?

Look at their words and attachments first, then the project folder. The **Read** column is for when the lead skill is missing or the row has no lead skill: an installed lead brings its own guidance, so you don't need to read the file first.

| In the request or project | Path | Read |
|---|---|---|
| Landing page, portfolio, event, product page, hero, "make a website" | **Website** | `references/workflow.md` |
| Dashboard, admin, SaaS, files page, MVP, hackathon | **Web app** | `references/saas-and-app-screens.md` |
| 3D, particles, shaders, WebGL | **3D web** | `references/motion-3d-assets.md` |
| Something must move, scroll effects, "animations feel off" | **Motion** | `references/motion-3d-assets.md` |
| iPhone, iPad, SwiftUI | **iOS** | `references/platform-guides.md` |
| Android, Material, Compose | **Android** | `references/platform-guides.md` |
| React Native, Expo, Flutter | **Cross-platform** | `references/platform-guides.md`, one per platform |
| Slides, deck, pitch | **Presentation** | `references/platform-guides.md` |
| Launch video, promo, explainer, reel, MP4 | **Video** | `references/video-guide.md` |
| "Review", "what's wrong", "audit" | **Review only** | `references/workflow.md` step 6. Change nothing |
| "Which style?", "give me ideas", "like <site>" | **Direction** | `references/style-and-inspiration.md` |
| "Make it look like Apple" | **Apple look** | `references/motion-3d-assets.md` "Apple guide" |

Project clues: `package.json` with next, react, vue, svelte or astro means web. `three` or
`@react-three/fiber` means 3D. `.xcodeproj` or SwiftUI files mean iOS. `AndroidManifest.xml` or
Compose means Android. `app.json` with expo, or `pubspec.yaml`, means cross-platform. `remotion`
means video. Still unclear and it changes the work? Ask **one** question, with your best guess first (with no project to look at, offer two options).

## 2. Which lead skill

Match the request to the **most specific row**, not just the first one that fits ("a 3D hero" is the 3D row, "make it feel like Apple" is the Apple row). Every name is a row in `references/catalog.md`,
which says when to use it and what to do if it's missing.

| The request | Lead skill | Helpers, when their step comes |
|---|---|---|
| Not sure what they need: "I'm confused about design", "help me with my site" | none yet. Ask **one** question with your best guess, then re-match | |
| New website or landing page | `design-taste-frontend` | `web-design-system`, `frontend`, `animate`, `impeccable` |
| "It looks generic or AI-made" | `design-taste-frontend` | `impeccable`, `no-ui-slop` |
| Existing page: improve or polish | `web-review` | `emil-design-eng`, `impeccable` |
| "Review", "what's wrong", "audit" (read-only: report, change nothing) | `impeccable` | `design-critique`, `accessibility-audit` |
| New dashboard, SaaS or app screen | `build-ui` | `ui-states`, `impeccable` |
| Existing screen that is confusing, messy or hard to use (heuristics, not looks) | `design-critique` | `ui-states`, `ux-writing`, `information-architecture` |
| A screenshot or mockup to match | `ui-from-screenshot` | `ui-states` |
| Animation on the web | `animate` | `choreograph`, `animation-performance` |
| Motion feels wrong, jumpy or too much | `review-animations` | `interrupt-ui`, `remove-animations` |
| Drag, swipe, sheets | `gestures` | `apple-design`, `interrupt-ui` |
| "Make it feel like Apple" | `apple-design` | `emil-design-eng` |
| Web app should feel native on a phone | `mobile-native` | `fix-layout-shift` |
| iOS app | `ios-screens` | `apple-design`, `write-swift` |
| React Native or Expo | `animate-expo` | `ios-screens` |
| Words on the screen | `ux-writing` | `plain-language` |
| Accessibility | `accessibility-audit` | |
| Research, flows, strategy | `uxkin-research` | `ux-research`, `journey-mapping`, `ux-strategy` |
| Colours, fonts, tokens, design system | `design-md` | `design-systems` |
| Slides or documents | `design-elevation` | `ux-writing` |
| Video | `motion-reel` (else Remotion) | `choreograph` |
| About to ship, "stress test it" | `break-ui` | |
| Audit or find motion across a codebase | `improve-animations` | `find-animation-opportunities`, `remove-animations` |
| Need a library: toast, drawer, chart, command menu | `pick-ui-library` | `ask-sonner` for toasts |
| "Show me a few different versions" | `prototype` | |
| Icons, illustrations, textures, art | `design-assets` | |
| Check UI code against web guidelines, or use a new browser feature | `web-design-guidelines` | `modern-web-guidance` |
| States and behaviour of an interaction | `interaction-design` | `ui-states` |
| Team handoff, design QA, project design rules | `design-ops` | `design-guide`, `learn-taste` |
| 3D, particles, shaders | no lead skill: use `references/motion-3d-assets.md` | `animation-performance` |

Two requests at once (for example "build it and animate it")? Lead with the build, then the helper.
No row fits? Scan the *Use it when* column of the catalog (it also covers `animation-vocabulary`, `tabler-ui` and `ask-emil`), pick the closest, and say so, or ask one question.

Libraries, MCP servers and other tools (Figma, Spline, Context7, Playwright and so on) are in
`references/toolbox.md`. The same check and offer apply to them.

## 3. Is it installed?

For each skill you plan to use:

1. **Look at the skills your session lists.** A match is the exact name, or `<plugin>:<name>`.
   `react-best-practices` may also appear as `vercel-react-best-practices`.
2. **If you can read files**, look in the agent's skills folders (the user's, and the project's) and
   in its installed plugins for a folder with that name containing `SKILL.md`.
3. **Not sure? Treat it as not installed.** Never guess, and never claim to have used a skill you
   couldn't load.

Installed means: **load it with your skill tool and follow it now.** This guide only decides *which*
and *when*; the skill decides *how*. If both a bare name and a `<plugin>:<name>` copy are listed, use whichever your session lists.

## 4. Missing? Offer, then carry on

When a missing skill would **clearly change the result**, tell the user once, before you build:

> "This would go better with **<skill>**: <what it adds>. It comes from <source>. To add it:
> `npx skills add <source> --skill <name>`. Add it, or should I continue with <fallback>?"

- Take the source and the fallback from `references/catalog.md`.
- **Never install anything without the user's yes.** These are third-party projects, so suggest they
  look over the source first.
- **Offer and continue in the same turn.** Put every offer in one message before you build, then carry on with the fallback. Don't stop to wait for an answer.
- When the lead is missing but a helper is installed, start with the lead's fallback and load the installed helper at its step. Offer the lead; offer a missing helper only if it would clearly change the result.
- At most three offers per request. Never ask twice about the same skill. Don't ask for a skill that
  wouldn't change the result.
- "Continue" or no answer means: use the fallback and go on. Say in one line that you did.
- If the user asks "what should I install?", read the **starter set** in the catalog.
- A skill added mid-session may not load until the next session or a reload. Until then use the
  fallback, and tell the user once that a restart will bring the skill in.
- Never stop the work because something isn't installed.

## 5. Rules that always apply

- Call only the skills and tools the request needs, and name them in one line before starting.
- One design direction, never a blend of several.
- One component library per project. Keep the libraries, icons and fonts already there.
- Check current library docs before writing library code, and match the version in `package.json`.
- Respect `prefers-reduced-motion`; pause video, WebGL and animation when off screen.
- Keep media light: compress video, lazy-load embeds, add poster frames.
- Before using a tool that needs a sign-in, tell the user it needs their account.
- Don't invent screens, numbers, quotes, logos or reviews. Use the real product and real content.
- If a tool fails, use its fallback and say so in one line.

## 6. Report back

End with: the plan you followed (skills used, skills missing and what you did instead), the
direction chosen and why in a line or two, screenshots at desktop and phone width, and anything not
done or not verified.

## Files in `references/`

| File | Read it when |
|---|---|
| `catalog.md` | Choosing a skill, offering a missing one, or finding its source and fallback |
| `workflow.md` | Any full design task: briefing, research, direction, build, motion, polish, review, verify |
| `toolbox.md` | Choosing an MCP server or library, or helping the user connect one |
| `style-and-inspiration.md` | The user wants a style, ideas or references |
| `saas-and-app-screens.md` | Dashboards, admin panels, MVPs, file pages, home screens |
| `platform-guides.md` | iOS, Android, cross-platform apps, presentations |
| `video-guide.md` | Videos and motion graphics |
| `motion-3d-assets.md` | Motion libraries, 3D, the Apple look, art and textures, gradients |

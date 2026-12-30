# Skill catalog

Every skill this guide may recommend: what it is for, where it comes from, and what to do
if it is not installed. None of them ships with this plugin. (Brand styles do: they are looks,
not skills, and live in `brand-styles.md`.)

The name in brackets after a skill is its source's short name; the full address is in **Sources** at the end.

**How to read a row:** *Use it when* tells you the request that calls for it. *If missing* is
what to do instead, so the task never stops. Names are the skill's own name. Some agents show
it as `<plugin>:<name>`; that is the same skill.

**Installing (the user runs it, or you do after a clear yes):** `npx skills add <source> --skill <name>`. Or copy the
skill's folder from its repository into the agent's skills folder. Each group below names its
source. These are third-party projects: tell the user to look over the source first.

## Direction and taste


| Skill | Use it when | If missing |
|---|---|---|
| `design-taste-frontend` (taste-skill) | A new page or site needs one non-generic direction, or the user says it looks generic or "AI-made" | Follow workflow.md step 2: commit to one idea from the subject, one type pairing, one accent colour |
| `design-elevation` (design-skills) | A visual output, such as a deck or report, needs to look professional | Set one grid, two fonts, one accent; remove decoration |
| `design-guide` (zizi-skills) | The project needs its own design rules before building | Write the rules yourself as tokens: colour, type scale, spacing, radius |
| `no-ui-slop` (uxkin) | Any UI task where the result must fit the product, not look like defaults | Read the existing design system first, design every state, check at 390px and 1440px |
| `learn-taste` (emilkowalski) | The user has corrected the design several times and wants the lessons kept | Write the corrections, each with its reason, into the project's DESIGN.md |
| `ask-emil` (emilkowalski) | The user asks which animation or UI skill fits | Use the tables in SKILL.md |

## Critique and review

| Skill | Use it when | If missing |
|---|---|---|
| `impeccable` (pbakaus/impeccable) | Critique, audit or polish any interface; it downloads its own helper on first run | workflow.md step 6: hierarchy, spacing rhythm, contrast ≥ 4.5:1, copy, responsive |
| `design-critique` (design-skills) | A heuristic review with named principles | Review against hierarchy, consistency, feedback, error prevention, plain wording |
| `web-design-guidelines` (vercel-labs/agent-skills) | Check UI code against the Web Interface Guidelines | Check labels, focus states, touch targets, motion preferences, semantics |
| `web-review` (uxkin) | An existing site needs a ranked fix list | List fixes by impact: message, hierarchy, generic look, consistency, accessibility |
| `break-ui` (emilkowalski) | Stress-test with worst-case data before shipping | Try long names, empty lists, huge counts, one-letter names, narrow widths |

## UX, flows and structure


| Skill | Use it when | If missing |
|---|---|---|
| `ux-strategy` | Tie design to business goals, compare competitors, find opportunities | Ask who the user is, the job they hire the product for, and the one outcome |
| `ux-research` | Plan interviews, tests or surveys | Write 5 open questions and a task for a 5-person test |
| `uxkin-research` (uxkin) | See how real products solve a screen or flow before designing | Open 3 to 5 real examples in the browser and note the patterns |
| `journey-mapping` | Journey maps, service blueprints, empathy maps | Draw steps, feelings and pain points as a simple table |
| `information-architecture` (zizi-skills) | Navigation, labels and page structure | List the pages, group them by the visitor's task, name them by content |
| `interaction-design` | Behaviour, states and feedback of an interface | List every state: default, hover, focus, active, disabled, loading, empty, error, success |

## Design systems and teams

| Skill | Use it when | If missing |
|---|---|---|
| `design-systems` (design-skills) | Tokens, components, naming, governance | Define tokens first as CSS variables, then components from them |
| `design-ops` (design-skills) | Sprints, handoff, QA process | Write a short checklist for handoff and QA |
| `web-design-system` (uxkin) | Choose a direction from real sites and write it as DESIGN.md | Start from a style in `brand-styles.md`, or write DESIGN.md yourself: colours with roles, type, spacing, radius, shadows |
| `design-md` (uxkin) | Write or update a DESIGN.md from what the project really uses | Read the stylesheet and components, then list the values and rules |
| `tabler-ui` (zizi-skills) | The project uses Tabler for app screens | Use the project's own components |

## Words and accessibility

| Skill | Use it when | If missing |
|---|---|---|
| `ux-writing` (design-skills) | Buttons, labels, errors, empty states, onboarding copy | Name each control for what it does; errors say what happened and what to do |
| `plain-language` (zizi-skills) | Copy is vague, technical or long | Short sentences, everyday words, one idea each |
| `accessibility-audit` (design-skills) | WCAG 2.2 audit | Check keyboard use, focus, contrast, labels, alt text, zoom to 200% |

## Building

| Skill | Use it when | If missing |
|---|---|---|
| `frontend` (zizi-skills) | General frontend work in the project's stack | Follow the project's own conventions |
| `react-best-practices` (vercel-labs/agent-skills; also named `vercel-react-best-practices`) | Writing or reviewing React or Next.js for speed | Avoid waterfalls, keep bundles small, minimise client components |
| `modern-web-guidance` (GoogleChrome) | Use current web platform features correctly | Check MDN or web.dev for the feature before using it |
| `pick-ui-library` (emilkowalski) | A toast, drawer, command menu, chart or similar component is needed | Pick one maintained library, check its docs, add only one |
| `build-ui` (uxkin) | A new screen, page or feature that must end checked and working | workflow.md steps 3 to 7 |
| `ui-from-screenshot` (uxkin) | The user shares a screenshot or mockup to match | Rebuild it with the project's components, compare at the same width |
| `ui-states` (uxkin) | Empty, loading, error, offline, long-text states are missing | Add each state with a clear next action |
| `prototype` (emilkowalski) | The user wants several different versions to compare | Build 3 distinct versions behind a simple switch |
| `ask-sonner` (emilkowalski) | Toasts with Sonner | Read Sonner's docs through Context7 |

## Motion


| Skill | Use it when | If missing |
|---|---|---|
| `animate` | Build an animation: whether, why, which tool, curve and duration | motion-3d-assets.md "Motion guide", plus: only transform and opacity, ease-out, under 300ms, respect reduced motion |
| `choreograph` | Several elements move together | Stagger 30 to 80ms; one element leads; the rest stay still |
| `gestures` | Drag, swipe, sheets | Track the pointer 1:1, hand velocity to a spring on release |
| `animation-vocabulary` | The user describes an effect in vague words | Ask for a reference clip or describe it as enter, exit, loop or scroll-linked |
| `review-animations` | Review existing motion | Flag `transition: all`, `scale(0)` entrances, ease-in, motion on frequent actions |
| `improve-animations` | Audit all motion in a codebase | Search for transitions and keyframes, list those breaking the rules above |
| `find-animation-opportunities` | Find places that should animate | Look at state changes that teleport; reject frequent or keyboard actions |
| `remove-animations` | Remove motion that adds nothing | Remove motion on keyboard actions, dense lists and data |
| `interrupt-ui` | Animations jump, restart or block clicks | Use springs or transitions that start from the current value |
| `animation-performance` | Animation drops frames | Move to compositor-only properties, test with the profiler |

## Polish and platform feel

| Skill | Use it when | If missing |
|---|---|---|
| `emil-design-eng` (emilkowalski) | Press states, popover origin, easing and other invisible details | Add hover, focus-visible, active and disabled states; consistent easing |
| `apple-design` (emilkowalski) | Apple-style fluid, physical interfaces | motion-3d-assets.md "Apple guide": springs, interruptible, 1:1 tracking |
| `mobile-native` (emilkowalski) | A web app should feel installed on a phone | Safe areas, no sticky hover, 44px targets, correct meta tags |
| `fix-layout-shift` (emilkowalski) | Content jumps when fonts, images or data load | Set image sizes, reserve space, use `font-display` and fallback metrics |

## Native apps

| Skill | Use it when | If missing |
|---|---|---|
| `ios-screens` (uxkin) | iPhone screens that feel native | platform-guides.md "iOS guide" |
| `write-swift` (emilkowalski) | Modern Swift code | Value types first, Swift concurrency, check Apple's docs |
| `animate-expo` (emilkowalski) | Animation in React Native or Expo | Animate on the UI thread; check the library docs |

## Assets and video

| Skill | Use it when | If missing |
|---|---|---|
| `design-assets` (zizi-skills) | Free art, icons, textures, illustrations | motion-3d-assets.md "Asset guide" |
| `motion-reel` (Aries-Spring/motion-reel) | A product video or showreel rendered from code | video-guide.md, using Remotion instead |

## When a skill is missing, the offer

Say it once, in this form, then carry on whatever the answer:

> "This would go better with **<skill>**: <what it adds>. It comes from <source>. To add it:
> `npx skills add <source> --skill <name>`. Add it, or should I continue with <fallback>?"

The user can run the command themselves, or say yes and you run it. No terminal: they can download the
skill's folder from its source. Never install without a yes. Never ask twice for the same skill in one task. At most three
offers per request, only for skills that would clearly change the result.

## A starter set

If the user asks "what should I install?", suggest these first: `design-taste-frontend`,
`impeccable`, `animate`, `emil-design-eng`, `ux-writing`, `accessibility-audit`, `break-ui`.
Add the rest only for the work they do.

## Sources

Use these in the install command: `npx skills add <owner/repo> --skill <name>`.

| Source | Skills |
|---|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | animate, animate-expo, animation-performance, animation-vocabulary, apple-design, ask-emil, ask-sonner, break-ui, choreograph, emil-design-eng, find-animation-opportunities, fix-layout-shift, gestures, improve-animations, interrupt-ui, learn-taste, mobile-native, pick-ui-library, prototype, remove-animations, review-animations, write-swift |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | react-best-practices, web-design-guidelines |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | design-taste-frontend |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | impeccable |
| [cuellarfr/design-skills](https://github.com/cuellarfr/design-skills) | accessibility-audit, design-critique, design-elevation, design-ops, design-systems, interaction-design, journey-mapping, ux-research, ux-strategy, ux-writing |
| [uxkin/agent](https://github.com/uxkin/agent) | build-ui, design-md, ios-screens, no-ui-slop, ui-from-screenshot, ui-states, uxkin-research, web-design-system, web-review |
| [ziazon/zizi-skills](https://github.com/ziazon/zizi-skills) | design-assets, design-guide, frontend, information-architecture, plain-language, tabler-ui |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | modern-web-guidance |
| [Aries-Spring/motion-reel](https://github.com/Aries-Spring/motion-reel) | motion-reel |

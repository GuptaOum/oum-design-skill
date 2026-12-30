# Design workflow: briefing to verify

Read this for a website, landing page or any full design task. It works out what the user needs, decides what to use and skip, then runs the steps.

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

| Path | Signals | Follow | Skills to use if installed (catalog.md) |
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
| "like <product>" | Its brand style (`brand-styles.md`) for colour, type and spacing; screenshots for its patterns | Its logo, name or exact layout |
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
than category defaults. If the user chose a brand style, it is the direction:
fill in its style card (`brand-styles.md`) and plan the sections from the
user's own content. Write it down briefly so later steps don't drift.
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

# SaaS track, page gallery and app screen patterns

Read this for dashboards, admin panels, MVPs and single app screens.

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

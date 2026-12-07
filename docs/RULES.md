# NVP Associates Website — Project Rules

> These rules govern all agents, contributors, and sessions working on this project.
> Skills referenced here MUST be loaded before work begins.

---

## 1. Tech Stack (Non-negotiable)

| Layer | Technology | Version |
|---|---|---|
| Frontend | Astro | `7.4.13` |
| CMS | Sanity (core + Studio v3) | `6.24.0` |
| Sanity Client | `@sanity/client` | `8.17.0` |
| Sanity Astro Integration | `@sanity/astro` | `4.1.1` |
| Styling | Tailwind CSS | `4.3.5` |
| Animation (GSAP) | `gsap` + `ScrollTrigger` | `3.15.1` |
| Animation (React) | `motion` (Motion for React) | `14.14.0` |
| Icons | `@phosphor-icons/react` (weight `"light"`) | `2.1.10` |
| Fonts | Google Fonts via `@fontsource` or `@import` + `font-display: swap` | — |
| Package manager | pnpm | `12.23.0` |
| TypeScript | Strict mode — both `web/` and `studio/` | `7.0.2` |

**Sanity integration:** Use `@sanity/client` + Astro's `Astro.locals` or server-side fetching. No client-side Sanity queries on public pages (SEO + performance).

---

## 2. Folder Structure

```
nvp-website/                    ← repo root
├── web/                        ← Astro frontend
│   ├── src/
│   │   ├── components/         ← Reusable Astro/React components
│   │   │   ├── layout/         ← Nav, Footer, PageWrapper
│   │   │   ├── sections/       ← Hero, PracticeAreas, Team, CTA, etc.
│   │   │   └── ui/             ← Button, Card, Badge, etc.
│   │   ├── content/            ← Static content (if any)
│   │   ├── layouts/            ← Base layout, page layouts
│   │   ├── lib/                ← Sanity client, queries, utils
│   │   │   ├── sanity.ts       ← Sanity client config
│   │   │   └── queries/        ← GROQ query files
│   │   ├── pages/              ← Astro page routes
│   │   │   ├── index.astro     ← Home
│   │   │   ├── about.astro     ← About
│   │   │   ├── practice/       ← Practice area detail pages
│   │   │   │   └── [slug].astro
│   │   │   ├── team.astro      ← Team page
│   │   │   ├── insights/       ← Blog/Insights (if requested)
│   │   │   │   ├── index.astro
│   │   │   │   └── [slug].astro
│   │   │   └── contact.astro   ← Contact page
│   │   ├── styles/             ← Global CSS, design tokens
│   │   │   ├── global.css      ← CSS custom properties, resets
│   │   │   └── typography.css  ← Font imports, text utilities
│   │   └── types/              ← TypeScript types (Sanity document types)
│   ├── public/                 ← Static assets
│   │   ├── logo.png
│   │   ├── logo-white.png
│   │   └── og-default.jpg
│   ├── astro.config.mjs
│   ├── tailwind.config.mjs
│   ├── tsconfig.json
│   └── package.json
│
├── studio/                     ← Sanity Studio v3
│   ├── schemas/
│   │   ├── documents/          ← practiceArea, teamMember, post, etc.
│   │   ├── objects/            ← portableTextContent, officeInfo, etc.
│   │   └── index.ts            ← Schema registry
│   ├── structure/              ← Custom desk structure
│   ├── sanity.config.ts
│   └── package.json
│
├── knowledge/                  ← Source assets (DO NOT MODIFY)
│   ├── nvp-logo.jpeg
│   ├── NVP ASSOCIATES DETAILS.pdf
│   ├── profile_NVPASSOCIATES (Final).pdf
│   └── ADWISE LEGAL PROFILE.pdf
│
├── docs/                       ← Planning documents (this folder)
│   ├── DESIGN.md
│   ├── RULES.md
│   ├── PLAN.md
│   └── ARCHITECTURE.md
│
└── README.md
```

---

## 3. Mandatory Skill Invocations

Before ANY design or UI work:
1. `design-taste-frontend` — Anti-slop rules, dial system
2. `gpt-taste` — GSAP/motion patterns
3. `high-end-visual-design` — Premium component patterns

Before starting a feature or bug fix: `systematic-debugging`
Before writing a plan: `writing-plans`
Before any new feature: `brainstorming`

---

## 4. Design Rules (from DESIGN.md)

### Colors — Non-negotiable
- Primary: `#255279` (navy)
- Accent: `#8B5E3C` (copper) — the ONLY accent. Lock it.
- Ink: `#231F20`
- Never use copper text on navy background (fails contrast)
- Never introduce a second accent color without explicit approval

### Typography — Non-negotiable
- Display: Anton (Google Fonts) — UPPERCASE only, never below 32px
- Body/UI: Urbanist (Google Fonts) — variable weight 300–700
- Never default to Inter, Roboto, or Arial
- Never use Fraunces or Instrument Serif

### Motion — Non-negotiable
- Zero static sections — every section has entry animation
- GSAP + ScrollTrigger for scroll-driven sequences; `motion` (`import { motion } from "motion/react"`) for component-level animation — do NOT `import from "framer-motion"` (legacy alias)
- Never `window.addEventListener('scroll')`
- Never `linear` or `ease-in-out` transitions — always custom `cubic-bezier`
- Motion components (GSAP react hooks, `motion` elements) must live in `'use client'` React islands
- Always include `prefers-reduced-motion` fallback

### Layout — Non-negotiable
- `min-h-[100dvh]` on hero, never `h-screen`
- `max-w-7xl mx-auto` for content containers
- Section padding: minimum `py-24 md:py-40`
- CSS Grid over flexbox math
- Left-aligned hero (not centered)

---

## 5. Astro-Specific Rules

- Astro 7: use **hybrid rendering** — pages default SSG; opt-in SSR with `export const prerender = false` for dynamic routes (contact form, preview mode).
- `@sanity/astro` v4 integration handles Studio embedding — configure in `astro.config.mjs` via `sanity()` integration.
- Sanity queries run **server-side only** (`Astro.props`, `getStaticPaths`, or Astro API routes). Never expose `SANITY_API_TOKEN` in browser-side code.
- Animation components (GSAP hooks, `motion` elements) must be **React islands** with `client:visible` or `client:load`. Not bare `.astro` components.
- Keep `.astro` files as layout/data shells; interactive UI in `.tsx` React components.
- Use `<Image>` from `astro:assets` for all images — Astro 7 auto-optimises to AVIF/WebP.
- OG images: use Astro 7's built-in `@astrojs/og` or `astro-og-canvas`.

---

## 6. Sanity Rules

- Schema names: `camelCase` for type names, `kebab-case` for slugs
- Always include `slug` with `source: 'title'` on document types
- Validation: required fields must have `.validation(Rule => Rule.required())`
- Never store raw HTML in Sanity — use Portable Text
- Use `@portabletext/react` or `@portabletext/to-html` for rendering
- Preview config on every document type (required for Studio UX)
- Studio URL: `/studio` route served from `studio/` folder
- Environment variables: `SANITY_PROJECT_ID`, `SANITY_DATASET`, `SANITY_API_TOKEN` (read-only public token for frontend, write token for studio only)

---

## 7. Code Quality Rules

- TypeScript strict mode enabled in both packages
- No `any` types — use proper Sanity-generated types or manual interfaces
- Component props typed with `interface`, not `type` (preference)
- CSS variables from `docs/DESIGN.md` token table in `styles/global.css`
- No inline styles except `style={{ '--dynamic': value }}` for JS-driven CSS vars
- File naming: `PascalCase` for components, `kebab-case` for pages/utils
- Imports: Astro components `@/components/...`, utils `@/lib/...` (configure path aliases)

---

## 8. Performance Rules

- LCP target: < 2.5s (hero image must be `loading="eager"` + `fetchpriority="high"`)
- CLS target: < 0.1 (no layout shifts from fonts — use `font-display: swap` + size hints)
- INP target: < 200ms (no heavy JS on initial load)
- Never `backdrop-filter` on scrolling containers — sticky/fixed elements only
- Never animate `top/left/width/height` — only `transform` and `opacity`
- `will-change: transform` only on actively-animating elements
- Images: use WebP/AVIF via Astro Image optimization
- Fonts: load only the weights actually used

---

## 9. SEO Rules

- Every page needs: `<title>`, `<meta name="description">`, OG tags, canonical URL
- Use `<schema.org>` JSON-LD for: `LegalService`, `Attorney`, `Organization`
- Practice area pages: include `serviceType` schema
- Team member pages: include `Person` schema
- Sitemap: auto-generated via `@astrojs/sitemap`
- Robots.txt: allow all, except `/studio/`
- URL structure: flat where possible — `/practice/dispute-resolution/` not `/services/legal/dispute/resolution/`

---

## 10. Anti-AI-Slop Rules (Hard No)

The following are automatically rejected in code review:
- [ ] AI-purple / blue-glow gradient as default
- [ ] Three equal feature cards in a symmetric grid
- [ ] Centered hero with emoji bullets
- [ ] Generic glassmorphism on everything
- [ ] Hand-rolled SVG icon paths
- [ ] `h-screen` for full-height sections
- [ ] `window.addEventListener('scroll')`
- [ ] Static UI without entry/hover animations
- [ ] `Inter` as the display font
- [ ] White-on-white CTA text
- [ ] Section-numbering eyebrows (`01 / ABOUT`)
- [ ] Em-dashes (`—`) anywhere in visible text
- [ ] Scroll-cue text ("Scroll to explore ↓")
- [ ] Version labels in hero (BETA, V1.0)
- [ ] "Trusted by" logo strip with text wordmarks instead of real SVG logos

---

## 11. Environment Variables

| Variable | Description | Required in |
|---|---|---|
| `SANITY_PROJECT_ID` | Sanity project ID | Both |
| `SANITY_DATASET` | Sanity dataset (default: `production`) | Both |
| `PUBLIC_SANITY_PROJECT_ID` | Public project ID (Astro `PUBLIC_` prefix) | `web/` |
| `PUBLIC_SANITY_DATASET` | Public dataset | `web/` |
| `SANITY_API_TOKEN` | Read-only token for frontend fetching | `web/` (server-side) |
| `SANITY_WRITE_TOKEN` | Write token | `studio/` only |

Store in `.env` (gitignored). Template in `.env.example`.

---

## 12. Branching & Commit Convention

```
main          Production-ready
dev           Integration branch
feat/*        New features
fix/*         Bug fixes
content/*     Sanity schema changes
design/*      Visual/styling changes
```

Commit format: `type(scope): description`
Examples:
- `feat(web): add practice area detail page`
- `fix(studio): fix team member slug validation`
- `design(web): update hero section typography`
- `content(studio): add government bidding practice area`

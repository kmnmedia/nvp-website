# NVP Associates — Folder Structure & Architecture

## Repository Layout

```
nvp-website/
├── web/                              ← Astro 7 frontend
│   ├── public/
│   │   ├── logo.png                  ← Light-background logo
│   │   ├── logo-white.png            ← Dark-background reversed logo
│   │   ├── og-default.jpg            ← Default OG image
│   │   ├── favicon.ico
│   │   └── robots.txt
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── Nav.tsx           ← React island (client:load) — glass pill nav
│   │   │   │   └── Footer.astro      ← Static — dark navy footer
│   │   │   │
│   │   │   ├── sections/             ← One file per homepage/page section
│   │   │   │   ├── Hero.tsx          ← React island (client:load) — GSAP parallax
│   │   │   │   ├── StatsBar.tsx      ← React island (client:visible) — counter animation
│   │   │   │   ├── WhoWeAre.astro    ← Static split layout
│   │   │   │   ├── PracticeGrid.tsx  ← React island (client:visible) — stagger reveal
│   │   │   │   ├── HowWeWork.tsx     ← React island (client:visible) — GSAP pinned
│   │   │   │   ├── TeamPreview.astro ← Static with motion cards
│   │   │   │   ├── Manifesto.astro   ← Static pull-quote section
│   │   │   │   └── ContactCTA.astro  ← Static dark CTA section
│   │   │   │
│   │   │   └── ui/
│   │   │       ├── Button.tsx        ← Primary / ghost / outline variants
│   │   │       ├── Badge.tsx         ← Copper eyebrow pill
│   │   │       ├── Card.tsx          ← Double-bezel card wrapper
│   │   │       ├── PracticeCard.tsx  ← Practice area card with Anton number
│   │   │       ├── TeamCard.tsx      ← Dark team member card
│   │   │       └── PortableText.tsx  ← Sanity Portable Text renderer
│   │   │
│   │   ├── layouts/
│   │   │   ├── BaseLayout.astro      ← <head>, fonts, global CSS, SEO
│   │   │   ├── PageLayout.astro      ← BaseLayout + Nav + Footer
│   │   │   └── ArticleLayout.astro   ← Blog post layout
│   │   │
│   │   ├── lib/
│   │   │   ├── sanity.ts             ← @sanity/client config
│   │   │   ├── queries/
│   │   │   │   ├── home.ts           ← GROQ query for homepage data
│   │   │   │   ├── practiceAreas.ts  ← GROQ queries for practice areas
│   │   │   │   ├── team.ts           ← GROQ queries for team
│   │   │   │   ├── posts.ts          ← GROQ queries for blog posts
│   │   │   │   └── settings.ts       ← GROQ query for siteSettings singleton
│   │   │   └── utils.ts              ← Image URL builder, slug helpers, etc.
│   │   │
│   │   ├── pages/
│   │   │   ├── index.astro           ← Homepage
│   │   │   ├── about.astro           ← About page
│   │   │   ├── team.astro            ← Team overview
│   │   │   ├── contact.astro         ← Contact + offices
│   │   │   ├── practice/
│   │   │   │   ├── index.astro       ← Practice areas listing
│   │   │   │   └── [slug].astro      ← Dynamic practice area detail
│   │   │   ├── insights/             ← Blog (if enabled)
│   │   │   │   ├── index.astro
│   │   │   │   └── [slug].astro
│   │   │   └── api/
│   │   │       └── contact.ts        ← Contact form endpoint (SSR)
│   │   │
│   │   ├── styles/
│   │   │   ├── global.css            ← CSS custom properties (design tokens)
│   │   │   └── typography.css        ← Font imports, text utilities
│   │   │
│   │   └── types/
│   │       ├── sanity.ts             ← Generated/manual Sanity document types
│   │       └── index.ts              ← Shared types
│   │
│   ├── astro.config.mjs              ← Astro 7 config with @sanity/astro, @astrojs/react
│   ├── tailwind.config.mjs           ← Tailwind v4 config (or CSS-only approach)
│   ├── tsconfig.json                 ← Strict TS, path aliases
│   └── package.json
│
├── studio/                           ← Sanity Studio v3 (sanity 6.x)
│   ├── schemas/
│   │   ├── documents/
│   │   │   ├── practiceArea.ts
│   │   │   ├── teamMember.ts
│   │   │   ├── post.ts
│   │   │   ├── siteSettings.ts       ← Singleton
│   │   │   └── homePage.ts           ← Singleton
│   │   ├── objects/
│   │   │   ├── officeInfo.ts
│   │   │   ├── seo.ts
│   │   │   └── cta.ts
│   │   └── index.ts                  ← Schema array export
│   │
│   ├── structure/
│   │   └── deskStructure.ts          ← Custom desk (singletons pinned top)
│   │
│   ├── sanity.config.ts              ← Studio config with structure plugin
│   └── package.json
│
├── knowledge/                        ← Source material (READ-ONLY)
├── docs/                             ← This folder
├── .env.example                      ← Variable template
├── .gitignore
└── README.md
```

---

## Astro 7 Config Sketch

```ts
// web/astro.config.mjs
import { defineConfig } from 'astro/config'
import react from '@astrojs/react'
import sanity from '@sanity/astro'
import sitemap from '@astrojs/sitemap'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  site: 'https://nvpassociates.in',
  output: 'hybrid',           // SSG default, SSR opt-in per page
  integrations: [
    react(),
    sanity({
      projectId: import.meta.env.PUBLIC_SANITY_PROJECT_ID,
      dataset: import.meta.env.PUBLIC_SANITY_DATASET,
      studioBasePath: '/studio',
      useCdn: true,
    }),
    sitemap(),
  ],
  vite: {
    plugins: [tailwindcss()],  // Tailwind v4 Vite plugin
  },
})
```

---

## Tailwind v4 Token Strategy

```css
/* web/src/styles/global.css */
@import "tailwindcss";

@theme {
  --color-navy:        #255279;
  --color-navy-dark:   #0E1A27;
  --color-navy-mid:    #1A3A56;
  --color-copper:      #8B5E3C;
  --color-copper-light:#C4855A;
  --color-ink:         #231F20;
  --color-cream:       #F5F2ED;
  --color-muted:       #6B6462;
  --color-border:      #E2DDD8;

  --font-display: 'Anton', sans-serif;
  --font-body:    'Urbanist', sans-serif;
}
```

Usage: `bg-navy`, `text-copper`, `font-display`, etc. — Tailwind v4 infers utilities from `@theme`.

---

## Sanity Client Setup

```ts
// web/src/lib/sanity.ts
import { createClient } from '@sanity/client'

export const sanityClient = createClient({
  projectId: import.meta.env.PUBLIC_SANITY_PROJECT_ID,
  dataset: import.meta.env.PUBLIC_SANITY_DATASET ?? 'production',
  apiVersion: '2026-11-01',   // Keep current
  useCdn: true,
  token: import.meta.env.SANITY_API_TOKEN,  // server-side only
})
```

---

## Environment Variables

```bash
# .env.example
PUBLIC_SANITY_PROJECT_ID=your_project_id
PUBLIC_SANITY_DATASET=production

# Server-side only (never expose to browser)
SANITY_API_TOKEN=sk...
SANITY_WRITE_TOKEN=sk...   # studio only

# Optional — contact form
RESEND_API_KEY=re_...
CONTACT_EMAIL=contactus@nvpassociates.in
```

---

## Rendering Strategy per Page

| Page | Mode | Why |
|---|---|---|
| `/` | SSG (prerender) | Static, cached at build |
| `/about` | SSG | Static content |
| `/practice` | SSG | Static listing |
| `/practice/[slug]` | SSG via `getStaticPaths` | All slugs known at build |
| `/team` | SSG | Static listing |
| `/contact` | SSG | Form handled by API route |
| `/api/contact` | SSR | Needs server runtime for email |
| `/insights` | SSG with ISR trigger | Revalidated on Sanity webhook |
| `/insights/[slug]` | SSG via `getStaticPaths` | Revalidated on webhook |
| `/studio/*` | SSR (embedded Sanity) | Studio needs runtime |

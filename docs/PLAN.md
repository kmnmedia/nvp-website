# NVP Associates Website — Implementation Plan

> Stack: Astro 7.4.13 + Sanity 6.24.0 · pnpm 12 · TypeScript 7
> No code before design approval. This document is the source of truth for build order.

---

## Site Architecture

### Pages

| Route | Type | CMS-driven | Priority |
|---|---|---|---|
| `/` | Home | Partial (hero CTA, stats) | P0 |
| `/about` | About | Yes (content blocks) | P0 |
| `/practice` | Practice Areas index | Yes | P0 |
| `/practice/[slug]` | Practice Area detail | Yes (full Portable Text) | P0 |
| `/team` | Team overview | Yes | P1 |
| `/contact` | Contact + offices | Static + form | P0 |
| `/insights` | Blog/Insights index | Yes (if enabled) | P2 |
| `/insights/[slug]` | Blog post | Yes (if enabled) | P2 |
| `studio/` | Sanity Studio | — | P0 |

### Navigation Structure

```
Home   About   Practice Areas ▾   Our Team   Insights   Contact
                 ├── Corporate Advisory
                 ├── Dispute Resolution
                 ├── Intellectual Property
                 ├── Renewable Energy & Power
                 ├── Real Estate
                 ├── Banking & Finance
                 ├── Government Tender / RFP
                 ├── Insolvency & Bankruptcy
                 ├── Media & Sports
                 ├── Environment & Employment
                 ├── Income Tax Prosecution
                 └── Technology & Data Privacy
```

---

## Sanity Schema Plan

### Document Types

#### `practiceArea`
```ts
{
  _type: 'practiceArea'
  title: string              // "Corporate Advisory"
  slug: Slug                 // "corporate-advisory"
  shortDescription: string   // 1–2 lines for card/nav
  icon: string               // Phosphor icon name
  heroImage: Image
  body: PortableText         // Full detail content
  relatedAreas: Reference[]  // Other practice areas
  order: number              // Display sort order
  featured: boolean          // Show on homepage
}
```

#### `teamMember`
```ts
{
  _type: 'teamMember'
  name: string
  slug: Slug
  title: string              // "Founder & Managing Partner"
  role: 'partner' | 'principal' | 'senior' | 'associate' | 'ca' | 'other'
  photo: Image
  bio: PortableText
  practiceAreas: Reference[] // → practiceArea
  office: 'delhi' | 'gurgaon' | 'chandigarh'
  email: string
  linkedIn: url
  order: number
  featured: boolean          // Show on homepage team section
}
```

#### `post` (Blog/Insights — conditional)
```ts
{
  _type: 'post'
  title: string
  slug: Slug
  excerpt: string
  author: Reference          // → teamMember
  categories: string[]       // 'corporate', 'dispute', 'energy', 'ip', etc.
  coverImage: Image
  publishedAt: datetime
  body: PortableText
  seo: {
    metaTitle: string
    metaDescription: string
    ogImage: Image
  }
}
```

#### `siteSettings` (Singleton)
```ts
{
  _type: 'siteSettings'
  siteName: string           // "NVP Associates"
  tagline: string            // "Legal Insight. Lasting Impact."
  logo: Image
  logoDark: Image            // White version for dark backgrounds
  email: string
  phone: string
  socials: { linkedin, twitter, instagram }
  offices: OfficeInfo[]
}
```

#### `homePage` (Singleton)
```ts
{
  _type: 'homePage'
  heroHeadline: string       // "LEGAL INSIGHT. LASTING IMPACT."
  heroSubtext: string
  heroCta: { label, href }[]
  heroImage: Image
  statsBar: { number, label }[]  // "12+ Years", "500+ Clients"
  featuredPracticeAreas: Reference[]  // 5–6 practice areas for homepage
  approachSteps: { number, title, body }[]
  testimonials: Testimonial[]
}
```

### Object Types

#### `officeInfo`
```ts
{ name, address, city, mapUrl, phone, email }
```

#### `portableTextContent`
Full block editor with: headings, body, bullets, bold/italic, internal links, external links, images

---

## Phase Plan

### Phase 0 — Foundation (Day 1–2)

**Goal:** Both packages init, Sanity project created, design tokens in CSS, fonts loaded.

Tasks:
- [ ] `pnpm create astro@latest web` with blank template + TypeScript
- [ ] `pnpm create sanity@latest studio` with clean project
- [ ] Configure `@sanity/astro` integration in `astro.config.mjs`
- [ ] Install all dependencies (see package lists below)
- [ ] Create `styles/global.css` with all CSS custom properties from DESIGN.md
- [ ] Load Anton + Urbanist via Google Fonts `@import` with `font-display: swap`
- [ ] Tailwind v4 config with brand tokens mapped to utilities
- [ ] Create `.env.example` with all required variables
- [ ] Copy logo to `web/public/`
- [ ] Commit baseline

**web/package.json dependencies:**
```json
{
  "astro": "^7.4.13",
  "@sanity/astro": "^4.1.1",
  "@sanity/client": "^8.17.0",
  "@portabletext/react": "^3.0.0",
  "tailwindcss": "^4.3.5",
  "@tailwindcss/vite": "^4.3.5",
  "gsap": "^3.15.1",
  "motion": "^14.14.0",
  "@phosphor-icons/react": "^2.1.10",
  "@astrojs/react": "latest",
  "@astrojs/sitemap": "latest",
  "typescript": "^7.0.2",
  "react": "^19.0.0",
  "react-dom": "^19.0.0"
}
```

**studio/package.json dependencies:**
```json
{
  "sanity": "^6.24.0",
  "@sanity/vision": "latest",
  "typescript": "^7.0.2"
}
```

---

### Phase 1 — Layout Shell (Day 2–3)

**Goal:** Nav, Footer, base page layout. No content yet.

Tasks:
- [ ] `BaseLayout.astro` — `<head>` with SEO, fonts, global CSS
- [ ] `Nav.tsx` (React island `client:load`) — glass pill nav, hamburger morph
- [ ] `Footer.astro` — dark navy, columns, Adwise Legal link
- [ ] `PageWrapper.astro` — applies `BaseLayout` + `Nav` + `Footer`
- [ ] Design token CSS variables in `global.css`
- [ ] Mobile nav overlay with staggered link reveal (Motion)

---

### Phase 2 — Homepage (Day 3–5)

**Goal:** Full homepage from DESIGN.md spec.

Sections in order:
1. **Hero** — full-bleed dark, Anton H1, copper eyebrow pill, dual CTA, parallax bg
2. **Stats Bar** — thin strip, animated counters (12+ Years, X+ Clients, etc.)
3. **Who We Are** — split layout, editorial copy, copper rule separator
4. **Practice Areas** — 3-col grid with number accents, scroll-triggered stagger
5. **How We Work** — 5-step process (GSAP pinned left label + scrolling right)
6. **Team Preview** — 3 featured partners, dark navy cards, double-bezel
7. **Quote / Manifesto** — Full-width copper section, Anton pull-quote
8. **Contact CTA** — dark section, offices listed, "Schedule a Consultation" button

---

### Phase 3 — Sanity Schemas (Day 4–5)

**Goal:** All schemas defined + Studio structure configured.

Tasks:
- [ ] `practiceArea` schema with full Portable Text
- [ ] `teamMember` schema with photo + bio
- [ ] `siteSettings` singleton
- [ ] `homePage` singleton
- [ ] `post` schema (even if blog is deferred — schema costs nothing)
- [ ] Custom desk structure with singletons pinned at top
- [ ] Seed data for all 12 practice areas
- [ ] Seed data for 2–3 team members

---

### Phase 4 — Inner Pages (Day 6–8)

**Goal:** About, Practice Areas index + detail, Team, Contact.

Tasks:
- [ ] `about.astro` — firm story, philosophy, timeline, Adwise sister section
- [ ] `practice/index.astro` — full grid of all 12 practice areas with filter
- [ ] `practice/[slug].astro` — dynamic detail with Portable Text, related areas
- [ ] `team.astro` — full team grid with office filter
- [ ] `contact.astro` — office locations, contact form (static form with FormSubmit or Resend endpoint)
- [ ] `getStaticPaths` for all dynamic routes

---

### Phase 5 — Blog/Insights (Day 9–10, if requested)

**Goal:** Full blog powered by Sanity.

Tasks:
- [ ] `insights/index.astro` — paginated list, category filter
- [ ] `insights/[slug].astro` — full article with Portable Text renderer
- [ ] Author attribution linking to team page
- [ ] RSS feed via `@astrojs/rss`

---

### Phase 6 — Polish & Launch Prep (Day 10–12)

Tasks:
- [ ] SEO audit — all pages have title, description, OG, canonical
- [ ] Schema.org JSON-LD on all pages (`LegalService`, `Attorney`, `Organization`)
- [ ] Sitemap generation + robots.txt
- [ ] Performance audit — LCP, CLS, INP
- [ ] Mobile QA — all pages at 375px, 768px, 1280px
- [ ] Accessibility pass — focus states, alt text, ARIA labels, WCAG AA contrast
- [ ] Reduced-motion testing
- [ ] Cross-browser: Chrome, Safari, Firefox
- [ ] Deploy config (Vercel or Netlify)
- [ ] Sanity webhook for ISR/on-demand revalidation

---

## Open Questions for Client

Before writing any code, confirm:

1. **Blog/Insights section** — Do you want a blog powered by Sanity? (Affects Phase 5 and schema scope significantly)
2. **Page theme** — Primarily light (cream) background with dark hero sections, OR full dark site? The brand profile uses cream/light — the web could go either way.
3. **Contact form** — Display-only (email/phone listed) OR a working submission form? If form → what email service? (Resend, FormSubmit, etc.)
4. **Priority order** — Which pages must go live first if launching in stages?
5. **Team photos** — Do you have professional headshots, or will they be sourced/created?
6. **Client logos** — Can we display client/sector logos on the homepage? (adds credibility)

---

## Deployment Plan

| Environment | Platform | URL |
|---|---|---|
| Production | Vercel (SSG + serverless functions for form) | `nvpassociates.in` |
| Staging | Vercel preview | `nvp-staging.vercel.app` |
| Studio | Vercel `/studio` route | `nvpassociates.in/studio` |

Vercel environment variables must be set for all `SANITY_*` vars before deploy.

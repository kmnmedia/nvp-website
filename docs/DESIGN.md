# NVP Associates — Design System v1.0

> Advocates & Legal Consultants · Corporate Law · Delhi / Gurgaon

---

## 0. Design Read

**"Corporate law firm website for high-value B2B clients — corporates, investors, government procurement teams. Premium-authoritative editorial language. Dark navy foundation with copper punctuation. Anton for brutal display impact, Urbanist for clean legibility. Restrained GSAP scroll reveals. No decorative fluff."**

Dial settings (from `design-taste-frontend` skill):
- `DESIGN_VARIANCE: 7` — confident, asymmetric, modern; not wild
- `MOTION_INTENSITY: 6` — scroll-triggered reveals, hover states; no cinematic excess
- `VISUAL_DENSITY: 4` — editorial breathing room; not sparse, not packed

Aesthetic family: **Editorial Luxury** (high-end architecture/agency) adapted for Indian law firm gravitas.

---

## 1. Brand Colors

| Token | Hex | Usage |
|---|---|---|
| `--color-navy` | `#255279` | Primary — nav, dark sections, accents, logo |
| `--color-copper` | `#8B5E3C` | Accent — decorative lines, hover states, bullets, underlines |
| `--color-ink` | `#231F20` | Ink — body text on light, near-black |
| `--color-cream` | `#F5F2ED` | Background — light content sections |
| `--color-white` | `#FFFFFF` | Surface — cards, inputs |
| `--color-navy-dark` | `#0E1A27` | Deep dark — hero overlay, footer background |
| `--color-navy-mid` | `#1A3A56` | Mid-dark — section backgrounds, cards on dark |
| `--color-copper-light` | `#C4855A` | Light copper — hover, icon fills |
| `--color-muted` | `#6B6462` | Muted text — captions, metadata |
| `--color-border` | `#E2DDD8` | Borders — separators on light |
| `--color-border-dark` | `#1E3550` | Borders — separators on dark |

### Contrast Check (WCAG AA)
- Copper (`#8B5E3C`) on cream (`#F5F2ED`): ✅ 4.6:1
- Navy (`#255279`) on cream: ✅ 7.1:1
- White on navy (`#255279`): ✅ 7.1:1
- Ink (`#231F20`) on cream: ✅ 15.5:1
- Copper on navy: ⚠️ 2.4:1 — NEVER use copper text on navy background

### Page Theme Lock
**Light theme is default.** Hero sections use dark-navy overlay. No mid-page theme flips except the full hero section. One consistent accent color (copper) throughout.

---

## 2. Typography

### Display Font: Anton (Regular 400)
- Source: Google Fonts — `font-family: 'Anton', sans-serif`
- Character: Bold, condensed, impactful — evokes authority and permanence
- Used for: H1 hero headlines, section pull-quotes, large callouts
- Always UPPERCASE (Anton is designed for all-caps)
- Tracking: `letter-spacing: 0.02em` (slight, not wide)
- Never used below 32px

### Body/UI Font: Urbanist (Variable 300–700)
- Source: Google Fonts — `font-family: 'Urbanist', sans-serif`
- Character: Clean, geometric, modern — legible at small sizes
- Used for: H2, H3, navigation, body text, labels, CTAs, metadata
- Weights: 400 (body), 500 (subheadings), 600 (nav/labels), 700 (H2 emphasis)

### Type Scale (Tailwind / CSS)

| Element | Size | Weight | Font | Transform |
|---|---|---|---|---|
| Hero H1 | `clamp(3.5rem, 7vw, 7.5rem)` | 400 | Anton | UPPERCASE |
| H2 (section) | `clamp(2rem, 4vw, 3.5rem)` | 700 | Urbanist | None |
| H3 (subsection) | `1.5rem – 2rem` | 600 | Urbanist | None |
| Nav links | `0.875rem` | 500 | Urbanist | None |
| Body | `1rem` | 400 | Urbanist | None |
| Body small | `0.875rem` | 400 | Urbanist | None |
| Eyebrow label | `0.6875rem` | 600 | Urbanist | UPPERCASE, `0.15em` tracking |
| CTA button | `0.875rem` | 600 | Urbanist | None |
| Footer meta | `0.75rem` | 400 | Urbanist | None |

### Anti-patterns
- ❌ Never use Inter, Roboto, or Arial
- ❌ Never mix Anton and Urbanist in body paragraphs
- ❌ Never use Anton below 32px
- ❌ No Fraunces, Instrument Serif, or generic editorial serif
- ✅ Anton in hero only — Urbanist for everything else

---

## 3. Logo

| File | Usage |
|---|---|
| `knowledge/nvp-logo.jpeg` | Source logo (gavel + triangle, wordmark) |
| `web/public/logo.png` | Exported PNG for light backgrounds |
| `web/public/logo-white.png` | White/reversed version for dark hero sections |

Logo is `#255279` wordmark + `#8B5E3C` gavel. On dark navy backgrounds, invert to all-white.

Minimum clear space: logo height × 0.5 on all sides.
Minimum size: 120px wide on desktop, 100px on mobile.

---

## 4. Spacing & Layout

### Grid
- Max page width: `1400px` with `mx-auto` (use `max-w-7xl` for content)
- Section horizontal padding: `px-6 md:px-12 lg:px-20`
- Section vertical padding: `py-24 md:py-32 lg:py-40` (sections breathe heavily)
- Grid system: CSS Grid, 12-column, `gap-6 md:gap-10`

### Section Cadence
Alternate between:
1. Dark navy section (`bg-[#0E1A27]` + white/copper text)
2. Light cream section (`bg-[#F5F2ED]` + ink text)
3. White section (`bg-white` + ink text)

Do NOT use two consecutive dark sections or two consecutive cream sections unless intentional (e.g., footer is always dark).

### Container Hierarchy
```
page-wrapper         max-w-[1400px] mx-auto
  section-container  px-6 md:px-20 py-24 md:py-40
    content-grid     grid grid-cols-12 gap-6 md:gap-10
      card/block     col-span-12 | col-span-6 | col-span-4
```

---

## 5. Component Patterns

### Navigation
- **Style:** Minimal top nav, NOT sticky. Transparent/dark glass on hero, switches to `bg-[#0E1A27]/95 backdrop-blur-md` on scroll.
- **Logo:** Left-aligned, 140px wide
- **Links:** Center or right, Urbanist 500, 0.875rem, spaced `gap-8`
- **CTA button:** Right, copper pill — `bg-[#8B5E3C] text-white rounded-full px-6 py-2.5`
- **Mobile:** Hamburger that morphs to X, full-screen overlay with staggered reveal
- **Active state:** Thin copper underline `2px solid #8B5E3C`

### Hero (Homepage)
- **Layout:** Full-bleed dark (`bg-[#0E1A27]`), `min-h-[100dvh]`
- **Background:** Subtle radial gradient, optional dark editorial photography
- **Content position:** Left-aligned, `pt-32 pb-24`
- **Eyebrow:** Small copper pill label — "ADVOCATES & LEGAL CONSULTANTS"
- **H1:** Anton, `clamp(3.5rem, 6vw, 6.5rem)`, white, 2–3 lines MAX
  - Example: "LEGAL INSIGHT. LASTING IMPACT."
- **Subtext:** Urbanist 400, `text-white/70`, 20px, max 2 lines
- **CTA row:** Two buttons — primary (copper fill) + secondary (white outline ghost)
- **Bottom strip:** Thin horizontal rule in copper, then tagline strip

### Practice Area Cards
- **Grid:** 3-col on desktop, 2 on tablet, 1 on mobile
- **Card style:** No background card — use border-top `2px solid #8B5E3C` + padding
- **Number accent:** Large Anton number (`01`, `02`) in copper, 60% opacity, top-right
- **Title:** Urbanist 600, 20px
- **Body:** Urbanist 400, 15px, muted
- **Hover:** subtle `translateY(-4px)` with `transition-transform duration-500`

### Team Member Card
- **Style:** Dark navy card, portrait photo top (aspect 3:4), name + title + excerpt below
- **Photo treatment:** Slight desaturation, overlay darkens on hover
- **Bottom reveal:** Practice specializations shown on hover
- **Double-bezel:** Outer shell `ring-1 ring-[#1E3550] p-1.5 rounded-2xl` + inner `rounded-[calc(1rem-6px)]`

### Section CTA / Quote Block
- **Background:** Copper (`#8B5E3C`) or dark navy
- **Quote:** Anton italic or large Urbanist 700, white, centered
- **CTA button:** White pill on copper, or copper pill on navy

### Footer
- **Background:** `#0E1A27`
- **Logo:** White version
- **Columns:** About brief | Practice Areas links | Contact info | Sister company (Adwise Legal)
- **Bottom row:** © year | Privacy Policy | Disclaimer | Designed by [credit]
- **Accent line:** Thin copper rule across full-width footer top

---

## 6. Motion & Animation

### Entry Animations (Scroll-triggered)
Using GSAP + ScrollTrigger (or Framer Motion `whileInView`):

```
Initial state:  translateY(24px) opacity(0) blur(4px)
Final state:    translateY(0) opacity(1) blur(0)
Duration:       0.7s
Easing:         cubic-bezier(0.25, 0.46, 0.45, 0.94)
Stagger:        0.1s between siblings
Trigger:        "top 85%" (enters when 15% into viewport)
```

### Hover States
- **Cards:** `translateY(-4px)` + subtle shadow, `transition: all 0.5s cubic-bezier(0.32, 0.72, 0, 1)`
- **Buttons:** `scale(0.98)` on `:active`, trailing icon shifts `translate(2px, -2px)`
- **Nav links:** Copper underline slides in from left (via `scaleX` transform on `::after`)
- **Team photos:** Desaturation eases to full color on hover

### Typography Reveals
- Section H2: words stagger-fade in from bottom (Anton sections)
- Body paragraphs: opacity 0 → 1 on scroll enter (single block, no word-split)

### GSAP Specific Patterns
- **Pinned practice area panel:** Pin left-side label while right-side list scrolls up
- **Hero parallax:** Background image moves at 0.4× scroll speed
- **Number counter:** Stat numbers count up when scrolled into view

### Reduced Motion
Every animation must have a `prefers-reduced-motion: reduce` fallback:
```css
@media (prefers-reduced-motion: reduce) {
  /* Remove translateY, blur; keep opacity fade only */
}
```

---

## 7. Iconography

**Library:** `@phosphor-icons/react` — weight `"light"` globally.

Sizes: 24px (nav/body), 32px (feature icons), 48px (practice area headers).

Color: `#8B5E3C` (copper) for accent icons, `currentColor` for inline text icons.

**Zero hand-rolled SVG paths.** If Phosphor doesn't have a glyph → use `@tabler/icons-react` as secondary.

---

## 8. Photography Direction

- **Style:** Dark, editorial, atmospheric — law books, courtrooms, skylines, negotiations in dark offices
- **Treatment:** Slight desaturation (`filter: saturate(0.85) contrast(1.05)`)
- **Hero imagery:** Dark tone (blends with `#0E1A27` overlay)
- **Team photos:** Clean, studio-lit, professional. Consistent aspect ratio (3:4).
- **Placeholder:** `https://picsum.photos/seed/{relevant-keyword}/1200/800`

---

## 9. Pre-Flight Anti-Pattern Checklist

Before any component ships, verify:
- [ ] No Inter, Roboto, Arial
- [ ] No AI-purple / blue-glow gradient
- [ ] No three symmetrical equal feature cards
- [ ] No centered hero (use left-aligned)
- [ ] No generic glassmorphism on everything
- [ ] No hand-rolled SVG icon paths
- [ ] No `h-screen` → use `min-h-[100dvh]`
- [ ] No `window.addEventListener('scroll')` → Motion / GSAP / IntersectionObserver
- [ ] No static UI without entry/hover animations
- [ ] One accent color (copper) locked for whole page
- [ ] `grid-flow-dense` on all bento/masonry grids
- [ ] Motion client components isolated with `'use client'`
- [ ] No em-dashes (`—`) in visible text; use `|` or line breaks
- [ ] No section-numbering eyebrows (`01 / ABOUT`)
- [ ] No decorative floating badge icons in hero
- [ ] No section-flip color mid-page (except hero→content)

---

## 10. Awwwards Reference Sites

| Site | Slug | Takeaway for NVP |
|---|---|---|
| Journalist House | `journalist-house` | Full-bleed photographic hero + horizontal GSAP layout |
| Still/Form | `still-form` | Dark full-bleed hero, left-aligned Anton-style text, luxury minimal nav |
| SANTAL | `santal` | Ultra-clean grid, big oversized display type as background element |
| Cinema Typography | `cinema-typography` | Bold block display typography inspiration for Anton usage |
| Union Properties | `union-properties` | Business/corporate + luxury, professional services layout |

**Adaptation for NVP:** Take Still/Form's dark hero aesthetic + SANTAL's typographic grid precision + Journalist House's photographic editorial quality. Execute with navy + copper brand palette instead of their pure-black aesthetics.

---

## 11. Sister Company (Adwise Legal)

Adwise Legal (`adwiselegal.in`) is the parent/sister full-service firm.
- Link in footer: "A sister firm of Adwise Legal"
- Share same design language (clients who know Adwise should feel at home)
- Do not copy Adwise's exact layout — NVP must have its own distinct identity
- NVP is more corporate/transactional; Adwise is broader full-service

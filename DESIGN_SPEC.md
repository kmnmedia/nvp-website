# NVP Associates — Design Specification
> Version 1.0 — Hand this doc to the developer. Zero questions should remain.

---

## 1. Design Read

**Mode:** Persuade. Surface: single-page law firm website.

Reading this as: a **Persuade** surface for Indian corporate clients (CFOs, promoters, real estate developers, insolvency practitioners, banks), requiring an editorial-authority aesthetic — a Delhi financial broadsheet crossed with a Chambers-ranked firm's confidence. Reference points: *Kirkland & Ellis* (restrained, monochromatic, substance-first), *Financial Times* print layout (horizontal hairlines, column grids, editorial typesetting), a Supreme Court cause list (numbered roster rows, hairline separators). The design uses **Anton at extreme scale as structural mass**, not decoration — the way a broadsheet uses its masthead. Urbanist handles all running text with the precision of a legal memorandum. The mandated brand palette (cream/ink/navy/copper) is deployed with discipline: copper is a single accent, never a background; navy is structure and CTA; cream is the page. Zero added palettes, zero decorative color. Zero courthouse imagery, zero scales of justice, zero columns, zero gavel.

---

## 2. Design Dials

| Dial | Value | Reasoning |
|------|-------|-----------|
| DESIGN_VARIANCE | 7 | Asymmetric grids, oversize typographic elements, newspaper-column structure. Opinionated, not experimental. |
| MOTION_INTENSITY | 4 | Line-reveals on scroll, opacity fades, hover row fills. No ambient animations. No preloader. |
| VISUAL_DENSITY | 4 | Generous whitespace between sections. Within sections, text is information-dense like editorial print. |

---

## 3. Layout System

**Max-width container:** `1280px`, `margin: 0 auto`, `padding-inline: 80px` desktop.
Responsive: `padding-inline: 40px` at ≤1200px, `padding-inline: 24px` at ≤900px.

**Column grid:** 12-column CSS grid, `column-gap: 24px`. Used explicitly per section — not implied.

**Breakpoints:**
- `1200px` — reduce padding
- `900px` — mobile nav, collapse 2-col grids
- `600px` — stack everything single column

**Spacing scale (4px base):**
```
4 | 8 | 12 | 16 | 24 | 32 | 48 | 64 | 80 | 100 | 120 | 160 px
```

**Section rhythm:**
- NAV: fixed, `68px` height
- HERO: `padding-top: 68px` (nav height), `min-height: 100dvh`
- All body sections: `padding-block: 100px` desktop / `64px` mobile
- FOOTER: `padding-block: 72px`

**Corner-radius system:** ALL-SHARP. `border-radius: 0` everywhere — cards, buttons, inputs, images. No exceptions. This reads as legal authority, not consumer product. One consistent system; no mixing.

**Z-index scale (documented):**
```
--z-nav: 500
--z-drawer: 499
--z-toast: 100
```
Never use magic numbers like `9999`.

---

## 4. Typography Scale

### Display — NVP logotype mark (Anton)
- Font: Anton, `font-family: 'Anton', display`
- Weight: 400 (Anton has only one weight; letterform reads as bold)
- Size: `180px` (fixed — used ONLY as the typographic brand mark in hero)
- Letter-spacing: `-0.04em`
- Line-height: `0.85`
- Color: `#231F20`

### H1 — Section headlines (Anton)
- Size: `clamp(44px, 5.5vw, 80px)`
- Letter-spacing: `-0.03em`
- Line-height: `0.95`
- Color: `#231F20` (light sections) / `#F7F4EF` (navy section)
- `text-wrap: balance`

### H2 — Sub-section headings (Anton)
- Size: `clamp(32px, 4vw, 56px)`
- Letter-spacing: `-0.025em`
- Line-height: `1.0`
- Color: `#231F20`
- `text-wrap: balance`

### H3 — Practice area names (Anton)
- Size: `clamp(22px, 2.8vw, 36px)`
- Letter-spacing: `-0.02em`
- Line-height: `1.05`
- Color: `#231F20` (default) / `#F7F4EF` (hover state)

### H4 — Component labels, team member name (Urbanist)
- Weight: 700
- Size: `18px` (fixed)
- Letter-spacing: `-0.01em`
- Line-height: `1.3`
- Color: `#231F20`

### Body — Running prose (Urbanist)
- Weight: 400
- Size: `17px`
- Line-height: `1.65`
- Color: `#4A4440`
- Max-width: `64ch`
- `text-wrap: pretty`

### Body Small (Urbanist)
- Weight: 400
- Size: `15px`
- Line-height: `1.6`
- Color: `#4A4440`

### Labels / Meta (Urbanist) — functional labels only, never section eyebrows
- Weight: 600
- Size: `11px`
- Letter-spacing: `0.12em`
- Text-transform: uppercase
- Color: `#8B5E3C` (copper) for accent labels / `#4A4440` for neutral metadata

### Caption (Urbanist)
- Weight: 400
- Size: `13px`
- Line-height: `1.5`
- Color: `#8A8278`

### Stat numbers (Anton)
- Size: `clamp(32px, 4vw, 56px)`
- Letter-spacing: `-0.02em`
- Line-height: `1.0`
- Color: `#255279` (Navy)

### Nav links (Urbanist)
- Weight: 600
- Size: `13px`
- Letter-spacing: `0.04em`
- Color: `#4A4440` default; `#231F20` hover

### Button text (Urbanist)
- Weight: 700
- Size: `12px`
- Letter-spacing: `0.1em`
- Text-transform: uppercase

---

## 5. Color Usage Map

| Element | Color | Hex |
|---------|-------|-----|
| Page background | Cream | `#F7F4EF` |
| Alternate section bg | Sand | `#EDEAE4` |
| Footer background | Dark Navy | `#0E1A27` |
| Nav bg (scrolled) | Cream 96% opacity | `rgba(247,244,239,0.96)` |
| Nav border-bottom (scrolled only) | Hairline | `rgba(35,31,32,0.1)` |
| Primary headings | Ink | `#231F20` |
| Body text | Body | `#4A4440` |
| Muted / captions | Warm gray | `#8A8278` |
| Copper accent | ONLY for: label text, horizontal hairline marks (2px × 40px), practice area numbers, hover indicator, footer column headers, stat border-left, CTA hover bg | `#8B5E3C` |
| Navy | Primary CTA fill, stat numbers, Approach section bg, link color | `#255279` |
| Dark Navy | Footer bg only | `#0E1A27` |
| Hairlines / dividers | Ink at 12% | `rgba(35,31,32,0.12)` |
| Footer body text | Off-cream | `#D4CFC9` |
| Footer links | Off-cream → white | `#D4CFC9` hover `#F7F4EF` |
| Footer labels | Copper on dark | `#8B5E3C` |
| Input border default | Ink at 20% | `rgba(35,31,32,0.2)` |
| Input border focus | Navy | `#255279` |
| Input error | Muted red | `#B85450` |
| Practice area hover row bg | Ink | `#231F20` |
| Practice area hover text | Cream | `#F7F4EF` |

**Copper rule:** Never used as a background. Never for large text (>18px). It appears only as: short labels (11px uppercase), horizontal hairlines (2px wide, max 40px long), and CTA hover background.

**Theme lock:** One theme, light. No section inverts except the Approach section which uses Navy background — this is a deliberate single inversion, not alternating. All other sections are cream or sand.

---

## 6. Section-by-Section Visual Description

---

### NAV

**Layout:** Fixed, full-width, `height: 68px`. Single row. Logo flush left, links + CTA flush right inside `1280px` max-width container.

**Default state:** `background: transparent`. Visible on cream hero.

**Scrolled state** (triggers at `window.scrollY > 20`, class `is-scrolled` added to `<nav>`):
- `background: rgba(247,244,239,0.96)`
- `backdrop-filter: blur(12px)` — minimal, for legibility, not decoration
- `border-bottom: 1px solid rgba(35,31,32,0.1)`
- Transition: `background 0.3s ease-out, border-color 0.3s ease-out`

**Logo:** `<img src="knowledge/nvp-logo.jpeg" height="36" alt="NVP Associates">`, `mix-blend-mode: multiply` so it renders cleanly on cream.

**Nav links:** 5 items — "Practice Areas", "About", "Approach", "Leadership", "Contact". Urbanist 600, 13px, `letter-spacing: 0.04em`, `color: #4A4440`, `padding: 0 16px`, `line-height: 68px`. Hover: `color: #231F20`. Active section: `border-bottom: 1.5px solid #8B5E3C` aligned to bottom of nav (not a dot, not a background highlight).

**CTA button "Consult Now":** `background: #255279`, `color: #FFFFFF`, `padding: 10px 24px`, Urbanist 700, 12px, `letter-spacing: 0.1em`, uppercase, `border-radius: 0`, `border: none`. Hover: `background: #8B5E3C`, transition `0.2s ease-out`. Active: `transform: scale(0.97)`. Focus: `outline: 2px solid #255279; outline-offset: 2px`.

**What makes it not generic:** No glassmorphism on default. No drop shadow. No decorative separator lines beyond the scroll-triggered hairline. The active indicator is a bottom border line.

**Mobile (< 900px):** Logo left, hamburger right. Hamburger: 3 lines, `width: 22px`, `height: 1.5px each`, `gap: 5px`, `background: #231F20`. Open state: top line rotates `+45deg translateY(6.5px)`, middle fades out, bottom rotates `-45deg translateY(-6.5px)`. Drawer: full-width, `position: fixed; top: 68px; left: 0; right: 0`, `background: #F7F4EF`, `border-bottom: 1px solid rgba(35,31,32,0.12)`, `padding: 24px 24px 32px`. Links stacked, `min-height: 48px` (touch target), Urbanist 600, 16px, `border-bottom: 1px solid rgba(35,31,32,0.08)` between each. CTA button full-width at bottom of drawer.

---

### HERO

**Background:** `#F7F4EF` (cream). `min-height: 100dvh`. `padding-top: 68px` (nav offset).

**Layout:** CSS grid, `grid-template-columns: 1fr 420px`, `column-gap: 0`. Left column: typography. Right column: founder portrait. A single vertical hairline `width: 1px`, `background: rgba(35,31,32,0.12)` runs the full height on the left edge of the right column.

**Left column padding:** `padding: 100px 80px 80px 80px`

**Left column, top to bottom:**

1. **Brand typographic mark** — The word `NVP` in Anton at exactly `180px`, `letter-spacing: -0.04em`, `line-height: 0.85`, `color: #231F20`. This is NOT a headline — it is the brand weight, the newspaper masthead equivalent. It sits at the top of the column.

2. **Firm descriptor** — Directly below: `ASSOCIATES` in Urbanist 700, `font-size: 14px`, `letter-spacing: 0.28em`, `text-transform: uppercase`, `color: #8B5E3C`. Together with "NVP" above, the full name reads vertically.

3. **48px gap**

4. **Headline** — Urbanist 700, `font-size: clamp(28px, 3.5vw, 44px)`, `line-height: 1.25`, `color: #231F20`, `max-width: 22ch`, `text-wrap: balance`.
   > "Corporate law, delivered with the precision India's business demands."

5. **24px gap**

6. **Sub-line** — Urbanist 400, `17px`, `line-height: 1.65`, `color: #4A4440`, `max-width: 44ch`.
   > "12 practice areas. 11 states. One firm with the depth to handle what's real."

7. **36px gap**

8. **CTA row** — Two elements: Primary button "Schedule Consultation" (navy fill, as specced above). Then a text link "View Practice Areas" in Urbanist 600, 14px, `color: #255279`. On hover: `text-decoration: underline; text-decoration-color: #8B5E3C`. No secondary outlined button (one CTA intent per section).

9. **60px gap**

10. **Stats strip** — `border-top: 1px solid rgba(35,31,32,0.12)`, `padding-top: 32px`. Flex row, `gap: 0`. 3 items: "12 / Practice Areas", "11 / States", "2014 / Founded". Each item: Anton number at `clamp(32px, 4vw, 48px)`, navy `#255279`; Urbanist label below in 11px uppercase `#8A8278`. Items separated by `padding-right: 32px; border-right: 1px solid rgba(35,31,32,0.1)` on first two items. No separator after last.

**Right column:** Fills full height from nav bottom to viewport bottom. `position: relative; overflow: hidden`. Single element: `<img src="knowledge/founder.jpeg">`, `width: 100%`, `height: 100%`, `object-fit: cover`, `object-position: center top`. No overlay gradient. No caption overlaid on photo. The 1px hairline sits on the left edge of this column, outside the photo.

**What makes it not generic:** The "NVP" at 180px is structural typography, not a headline — it functions like a masthead, giving the left column mass without competing with actual content. Zero decorative elements: no blob animations, no gradient bg, no texture, no courthouse image. The asymmetric `1fr/420px` split with a hairline divider is a broadsheet device. The photo column is architecturally bare. Stats are typographic, not in boxes.

**Mobile (< 900px):** Grid collapses to single column. Photo becomes a fixed-height strip: `width: 100%; height: 60vw; object-fit: cover; object-position: center top`. Photo placed BEFORE text content (top of page, below nav). "NVP" drops to `100px` on mobile. Stats wrap to 2x2 grid `grid-template-columns: 1fr 1fr`.

---

### PRACTICE AREAS

**Background:** `#EDEAE4` (sand alternate). `padding-block: 100px`. Full 1280px container.

**Heading:** Anton `clamp(44px, 5.5vw, 80px)`, `color: #231F20`, `margin-bottom: 60px`. Text: "What We Practice".

**Layout:** No cards. An editorial list. 12 rows, each `min-height: 72px`, `align-items: center`. First row has `border-top: 1px solid rgba(35,31,32,0.12)`. Each row has `border-bottom: 1px solid rgba(35,31,32,0.12)`. Last row's bottom border suffices.

**Each row is a CSS grid:** `grid-template-columns: 60px 1fr 32px`, `align-items: center`, `padding-block: 16px`.
- **Column 1 (60px):** Area number. Urbanist 600, `11px`, `letter-spacing: 0.12em`, uppercase, `color: #8B5E3C`. Values "01" through "12".
- **Column 2:** Top: practice name in Anton `clamp(22px, 2.8vw, 36px)`, `letter-spacing: -0.02em`, `color: #231F20`. Bottom: one-line description, Urbanist 400, `14px`, `color: #8A8278`, `margin-top: 4px`.
- **Column 3 (32px, right-aligned):** Arrow — use a right-arrow SVG from Phosphor Icons (`arrow-right`, regular weight), `width: 20px`, `color: #8B5E3C`.

**Each row is wrapped in an `<a>` tag** (or `<div role="listitem">` if no link target yet). The hover state applies to the full row:
- `background: #231F20`
- Practice name: `color: #F7F4EF`
- Description: `color: rgba(247,244,239,0.6)`
- Number: stays `color: #8B5E3C`
- Arrow: `transform: translateX(6px)`, `color: #8B5E3C`
- Transition: `background 0.16s ease-out, color 0.16s ease-out, transform 0.16s cubic-bezier(0.23,1,0.32,1)`

**12 practice areas:**
1. Corporate Law — End-to-end advisory for incorporations, M&A, and governance.
2. Real Estate & Property — Title due diligence, transactions, and dispute resolution.
3. Insolvency & IBC — CIRP proceedings, resolution plans, and creditor representation.
4. Banking & Finance — Loan documentation, securitisation, and regulatory compliance.
5. RERA Compliance — Project registration, advisory, and builder-buyer dispute handling.
6. Dispute Resolution — Arbitration, mediation, and commercial litigation.
7. Media & Entertainment — Contracts, rights, licensing, and defamation matters.
8. Sports Law — Athlete agreements, federation disputes, and governance advisory.
9. Tax Advisory — Direct and indirect tax planning, assessments, and representations.
10. Intellectual Property — Trademarks, copyrights, patents, and IP enforcement.
11. Infrastructure & Energy — Project contracts, regulatory approvals, and power agreements.
12. Due Diligence — Commercial and legal due diligence for investments and transactions.

**What makes it not generic:** No cards. No icons. The numbered editorial rows are the layout of a court cause list and law review table of contents — it reads as legally native without trying to look "legal." The full-row hover fill in ink-black is deliberate and high-contrast.

**Mobile (< 600px):** Description line hidden. Each row: `grid-template-columns: 48px 1fr 24px`. Practice name drops to `clamp(18px, 5vw, 28px)`.

---

### ABOUT

**Background:** `#F7F4EF` (cream). `padding-block: 100px`.

**Layout:** CSS grid, `grid-template-columns: 440px 1fr`, `column-gap: 80px`, `align-items: start`. Max-width 1280px.

**Left column (440px wide):**
- Photo: `<img src="knowledge/founder.jpeg">`, `width: 100%`, `aspect-ratio: 3/4`, `object-fit: cover`, `object-position: center top`, `border-radius: 0`.
- Below photo, `padding-top: 20px`:
  - Name: Urbanist 700, `16px`, `color: #231F20`. "Vishwadeep Hooda".
  - 8px gap.
  - Title: Urbanist 600, `11px`, `letter-spacing: 0.12em`, uppercase, `color: #8A8278`. "FOUNDER & MANAGING PARTNER".
  - 16px gap.
  - Copper accent mark: `width: 40px; height: 2px; background: #8B5E3C`. Horizontal block element.

**Right column:**
- **H1:** Anton `clamp(44px, 5.5vw, 80px)`, `color: #231F20`, `text-wrap: balance`, `margin-bottom: 32px`.
  > "Built in Delhi. Practiced across India."
- **Body paragraph 1:** Urbanist 400, 17px, `line-height: 1.65`, `color: #4A4440`, `max-width: 56ch`.
  > "NVP Associates was founded in 2014 by Vishwadeep Hooda in New Delhi. The firm advises on corporate transactions, real estate, insolvency proceedings, banking matters, RERA compliance, media contracts, and taxation across 11 Indian states."
- **20px gap**
- **Body paragraph 2:** Same style.
  > "We work directly with promoters, CFOs, lenders, developers, and institutional clients who need legal counsel that is commercially aware and operationally reliable. No generalist briefs. No assembled teams. The partner handles your matter."
- **40px gap**
- **Stats block:** Flex row, `gap: 40px`, `align-items: flex-start`. 3 items. Each item has `border-left: 2px solid #8B5E3C`, `padding-left: 16px`:
  - Anton `clamp(32px, 4vw, 56px)`, navy `#255279`: "12" / Urbanist 600, 11px, uppercase `#8A8278`: "PRACTICE AREAS"
  - "11" / "STATES"
  - "10+" / "YEARS"
- **32px gap**
- **Text link:** "Download firm profile" — Urbanist 600, 14px, `color: #255279`. On hover: `text-decoration: underline; text-decoration-color: #8B5E3C`. Links to the firm profile PDF if hosted.

**What makes it not generic:** Photo in left column (not right). Column width is a specific `440px` fixed — not 50/50. Stats use a left-border treatment (2px copper) instead of boxes. The headline is personal and geographic.

**Mobile:** Single column. Photo first (full width, `aspect-ratio: 3/4`), then text content below.

---

### APPROACH

**Background:** `#255279` (Navy). `padding-block: 100px`. Full-width.

**Typography override:** Headings `#F7F4EF`, body `rgba(247,244,239,0.75)`, accent `#8B5E3C`.

**Section header:** 2-column grid, `grid-template-columns: 1fr 1fr`, `column-gap: 80px`, `margin-bottom: 60px`. Max-width 1280px.
- Left: H1 Anton `clamp(44px, 5.5vw, 80px)`, `color: #F7F4EF`. Text: "How we work."
- Right: Urbanist 400, 17px, `line-height: 1.65`, `color: rgba(247,244,239,0.75)`. Text: "Every matter we handle starts with the same question: what does this client actually need? We skip the boilerplate, structure the advice around the commercial outcome, and stay on the matter until it closes."

**Approach grid:** 4 items in a `2x2` CSS grid, `grid-template-columns: 1fr 1fr`. **Gap between cells is exactly `1px`** — this creates a hairline grid in navy, not four floating boxes. No `border-radius`. Background of each cell: `#255279`. When gap is 1px and cells are `#255279` on a `#255279` section background, the hairlines appear as very subtle separators. Developer note: set the grid's `background: rgba(247,244,239,0.1)` and `gap: 1px` — the 1px strips of that color form the hairlines.

Each cell: `padding: 56px 48px`. Contents:
- **Verb:** Anton, `56px`, `letter-spacing: -0.025em`, `color: #F7F4EF`. One word with period.
- **12px gap**
- **Description:** Urbanist 400, `16px`, `color: rgba(247,244,239,0.72)`, `max-width: 36ch`, `line-height: 1.65`.
- **32px gap**
- **Copper mark:** `width: 32px; height: 2px; background: #8B5E3C`.

**4 cells:**
1. "Listen." — We read the matter before we advise on it. Every client brief is different; every instruction is treated as such.
2. "Structure." — The advice is shaped around the commercial reality. We do not fit problems into templates.
3. "Execute." — Deadlines are non-negotiable. We work at the pace the matter demands, not at our convenience.
4. "Deliver." — The measure of this firm is what happens at closing, not at instruction. We stay until it is done.

**What makes it not generic:** No step numbers ("Phase 01"). No eyebrow labels. Single-word verbs as the heading — sparse and direct. The 2x2 grid with 1px hairline gaps looks like a typographer's table, not a feature card grid.

**Mobile:** 2x2 becomes single column (4 stacked cells). `padding: 40px 24px` per cell.

---

### LEADERSHIP

**Background:** `#F7F4EF`. `padding-block: 100px`.

**Layout:** 1280px container.

**Heading:** Anton `clamp(44px, 5.5vw, 80px)`, `color: #231F20`, `margin-bottom: 8px`. Text: "Leadership".
**Sub-line:** Urbanist 400, 17px, `color: #4A4440`, `margin-bottom: 64px`. Text: "The firm is led by practitioners with specialist depth, not generalist breadth."

**Featured leader strip:**
- `border-top: 1px solid rgba(35,31,32,0.12)`, `padding-top: 48px`.
- CSS grid: `grid-template-columns: 320px 1fr`, `column-gap: 60px`, `align-items: start`.

**Left (320px):**
- Photo `<img src="knowledge/founder.jpeg">`, `width: 320px`, `aspect-ratio: 2/3`, `object-fit: cover`, `object-position: center top`, `border-radius: 0`.

**Right:**
- Name: Anton `clamp(32px, 4vw, 56px)`, `letter-spacing: -0.025em`, `color: #231F20`. "Vishwadeep Hooda".
- 8px gap.
- Title: Urbanist 600, `11px`, `letter-spacing: 0.12em`, uppercase, `color: #8B5E3C`. "FOUNDER & MANAGING PARTNER".
- 24px gap.
- Bio: Urbanist 400, 16px, `color: #4A4440`, `line-height: 1.65`, `max-width: 56ch`. Two paragraphs, 20px gap between. Write actual firm content here — Vishwadeep's bar memberships, areas of specialisation, years of practice.
- 32px gap.
- Bar / credentials line: Urbanist 400, `14px`, `color: #8A8278`. e.g., "Advocate, Delhi High Court | Member, Bar Council of Delhi".

**Below leader strip:**
- `border-top: 1px solid rgba(35,31,32,0.12)`, `padding-top: 32px`, `margin-top: 48px`.
- Urbanist 400, 15px, `color: #8A8278`. "NVP Associates operates with a team of specialist advocates across New Delhi, Gurgaon, and Chandigarh. Matters are handled by advocates with direct expertise, not delegated to junior associates."

**What makes it not generic:** One real named person. No 3-column equal "Team" card grid. No SVG avatar placeholders. No fake team member cards. The layout is a single horizontal magazine profile strip.

**Mobile:** Grid collapses to single column. Photo full-width (maintain `aspect-ratio: 2/3`), content below.

---

### CONTACT

**Background:** `#EDEAE4` (sand alternate). `padding-block: 100px`.

**Layout:** CSS grid, `grid-template-columns: 1fr 1fr`, `column-gap: 80px`, max-width 1280px.

**Left column:**
- H1 Anton `clamp(44px, 5.5vw, 80px)`, `color: #231F20`. Text: "Talk to the team."
- 24px gap.
- Urbanist 400, 17px, `color: #4A4440`, `max-width: 44ch`. Text: "Contact NVP Associates for matters in corporate law, real estate, insolvency, banking, RERA compliance, and related practice areas."
- 48px gap.
- Contact details as a plain typographic list (no icons, no cards):
  - Each item: label (Urbanist 600, 11px, uppercase, `letter-spacing: 0.12em`, `color: #8B5E3C`) above value (Urbanist 400, 16px, `color: #231F20`). 24px gap between items.
  - PHONE: +91 99998 89977
  - EMAIL: contactus@nvpassociates.in
  - NEW DELHI: F-6, LGF, Block F, Jangpura Extension, New Delhi 110014
  - GURGAON: House No. 3597, 2nd Floor, Sector 23, Gurgaon, Haryana 122017

**Right column (contact form):**

Field pattern: label above, bottom-border-only input, no card wrapper.

```
Label: Urbanist 600, 11px, uppercase, letter-spacing: 0.08em, color: #231F20, margin-bottom: 8px
Input: border: none; border-bottom: 1.5px solid rgba(35,31,32,0.2); border-radius: 0;
       background: transparent; padding: 12px 0; font: 16px Urbanist; color: #231F20; width: 100%
Focus: border-bottom-color: #255279; outline: none
Error: border-bottom-color: #B85450 + error text below (Urbanist 400, 13px, #B85450, aria-describedby)
```

**4 fields, 24px gap between each:**
1. Full Name (type="text")
2. Organisation (type="text")
3. Contact Number (type="tel")
4. Message (`<textarea rows="5">`, same bottom-border style, `resize: vertical`)

**Submit button "Send Message":** Full-width on mobile, `width: auto` desktop. `background: #255279`, `color: #FFFFFF`, `padding: 16px 40px`, `border-radius: 0`, `border: none`. Urbanist 700, 12px, `letter-spacing: 0.1em`, uppercase. Hover: `background: #0E1A27`, transition `0.2s ease-out`. Active: `transform: scale(0.97)`. Loading state: button text "Sending...", `opacity: 0.7`, `cursor: not-allowed`, `pointer-events: none`. Focus: `outline: 2px solid #255279; outline-offset: 2px`.

**What makes it not generic:** No glassmorphic or card-wrapped form. Bottom-border-only inputs read as sophisticated and minimal. Contact details are plain typographic, not icon+text rows. No decorative separators in the contact block.

**Mobile:** Grid collapses to single column. Left column content first, then form below.

---

### FOOTER

**Background:** `#0E1A27` (Dark Navy). `padding-block: 72px`. Full-width.

**Layout:** CSS grid, `grid-template-columns: 220px 1fr 1fr 160px`, `column-gap: 48px`, max-width 1280px.

**Column 1 — Brand (220px):**
- Logo: `<img src="knowledge/nvp-logo.jpeg" height="32" alt="NVP Associates">`. Apply `filter: brightness(0) invert(1)` to render as white on dark navy. If the logo renders incorrectly, use `filter: brightness(10)` as fallback or embed the logo as an SVG with `fill: #F7F4EF`.
- 20px gap.
- Tagline: Urbanist 400, 14px, `color: rgba(212,207,201,0.65)`, `max-width: 180px`. "Advocates & Legal Consultants. New Delhi."
- 32px gap.
- Phone: Urbanist 400, 14px, `color: #D4CFC9`. "+91 99998 89977".
- 6px gap.
- Email: Urbanist 400, 14px, `color: #D4CFC9`. "contactus@nvpassociates.in".

**Column 2 — Practice Areas (first 6):**
- Header: Urbanist 600, 11px, uppercase, `letter-spacing: 0.12em`, `color: #8B5E3C`. "PRACTICE AREAS".
- 20px gap.
- 6 links: "Corporate Law", "Real Estate", "Insolvency & IBC", "Banking & Finance", "RERA Compliance", "Dispute Resolution". Each: Urbanist 400, 14px, `color: rgba(212,207,201,0.7)`, `display: block`, `padding: 4px 0`. Hover: `color: #F7F4EF`, transition `0.15s ease-out`.

**Column 3 — Practice Areas (remaining 6):**
- No column header (visual continuation of Column 2).
- 6 links: "Media & Entertainment", "Sports Law", "Tax Advisory", "Intellectual Property", "Infrastructure & Energy", "Due Diligence". Same style as Column 2.

**Column 4 — The Firm (160px):**
- Header: Urbanist 600, 11px, uppercase, `letter-spacing: 0.12em`, `color: #8B5E3C`. "THE FIRM".
- 20px gap.
- Links: "About", "Approach", "Leadership", "Contact". Same style as other columns.
- 32px gap.
- Addresses: Urbanist 400, 13px, `color: rgba(212,207,201,0.45)`, `line-height: 1.6`. New Delhi address. 12px gap. Gurgaon address.

**Bottom strip:**
- `border-top: 1px solid rgba(212,207,201,0.1)`, `padding-top: 24px`, `margin-top: 48px`.
- Flex row `justify-content: space-between`.
- Left: Urbanist 400, 13px, `color: rgba(212,207,201,0.4)`. "© 2025 NVP Associates. All rights reserved."
- Right: Urbanist 400, 13px, `color: rgba(212,207,201,0.4)`. "UDYAM-HR-05-0214259".

**What makes it not generic:** No social media icons. No "Back to top" button. The Udyam registration number is an authentic Indian legal/corporate detail — genuinely NVP-specific, not invented. Logo inverts cleanly to white. Copper column headers on dark navy read as editorial, not decorative.

**Mobile (< 600px):** Grid collapses to single column. Practice area columns (2 and 3) merge into one list of 12 links under one "PRACTICE AREAS" header. Bottom strip stacks vertically.

---

## 7. Component Details

### Navigation Bar
- Height: exactly `68px`
- Logo: `height: 36px`, `mix-blend-mode: multiply`
- Links: 5 items, Urbanist 600, 13px, `padding: 0 16px`, `line-height: 68px`
- CTA "Consult Now": `height: 40px`, `padding: 0 24px`, navy `#255279`, 0 radius, Urbanist 700 12px uppercase
- Scroll trigger: `window.scrollY > 20` adds class `is-scrolled` to `<nav>`. CSS transitions handle the bg/border changes.
- Mobile `< 900px`: Hamburger, full-width drawer from top at 68px offset

### Practice Area Rows
- `min-height: 72px`, `align-items: center`
- `grid-template-columns: 60px 1fr 32px`
- Number (col 1): Urbanist 600, 11px, uppercase, `color: #8B5E3C`
- Name (col 2 top): Anton `clamp(22px, 2.8vw, 36px)`, `color: #231F20`
- Description (col 2 bottom): Urbanist 400, 14px, `color: #8A8278`
- Arrow (col 3): Phosphor or Tabler `arrow-right` SVG, `width: 20px`, `color: #8B5E3C`
- Hover: `background: #231F20`, name `color: #F7F4EF`, desc `color: rgba(247,244,239,0.6)`, arrow translates `+6px`
- Transition: `0.16s ease-out` on background, color, transform

### Stat Display (two contexts)

**In hero bottom strip:**
- Flex row, `border-top: 1px solid rgba(35,31,32,0.12)`, `padding-top: 32px`
- Number: Anton `clamp(32px, 4vw, 48px)`, navy `#255279`
- Label: Urbanist 600, 11px, uppercase, `letter-spacing: 0.1em`, `color: #8A8278`, `display: block`
- Items separated by `padding-right: 32px; border-right: 1px solid rgba(35,31,32,0.1)` on first two

**In About right column:**
- Flex row, `gap: 40px`
- Each item: `border-left: 2px solid #8B5E3C`, `padding-left: 16px`
- Number: Anton `clamp(32px, 4vw, 56px)`, navy `#255279`
- Label: Urbanist 600, 11px, uppercase, `color: #8A8278`, `display: block`

### Contact Form Fields
```css
.field-label {
  font-family: 'Urbanist', sans-serif;
  font-weight: 600;
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #231F20;
  display: block;
  margin-bottom: 8px;
}

.field-input {
  border: none;
  border-bottom: 1.5px solid rgba(35,31,32,0.2);
  border-radius: 0;
  background: transparent;
  padding: 12px 0;
  font-family: 'Urbanist', sans-serif;
  font-size: 16px;
  color: #231F20;
  width: 100%;
  display: block;
  transition: border-color 0.2s ease-out;
}

.field-input:focus {
  border-bottom-color: #255279;
  outline: none;
}

.field-input[aria-invalid="true"] {
  border-bottom-color: #B85450;
}

.field-error {
  font-family: 'Urbanist', sans-serif;
  font-size: 13px;
  color: #B85450;
  margin-top: 6px;
  display: block;
}
```

### Submit Button States
- Default: `background: #255279`, `color: #FFF`, `padding: 16px 40px`, `border-radius: 0`, `border: none`
- Hover: `background: #0E1A27`
- Active: `transform: scale(0.97)`
- Loading: text "Sending...", `opacity: 0.7`, `pointer-events: none`
- Focus: `outline: 2px solid #255279; outline-offset: 2px`

### Footer
- Background: `#0E1A27`, `padding-block: 72px`
- 4-column grid desktop, single-column mobile
- Logo: `filter: brightness(0) invert(1)` for white rendering
- Column headers: Urbanist 600, 11px, uppercase, `color: #8B5E3C`, `letter-spacing: 0.12em`
- Links: Urbanist 400, 14px, `color: rgba(212,207,201,0.7)`, hover `#F7F4EF`, `transition: color 0.15s ease-out`
- Bottom strip: `border-top: 1px solid rgba(212,207,201,0.1)`, copyright left, Udyam reg right

---

## 8. Motion Spec

### What animates and how

**On scroll into view** (IntersectionObserver, `threshold: 0.15`, `rootMargin: '0px 0px -50px 0px'`):

| Element | Animation | Duration | Easing | Delay |
|---------|-----------|----------|--------|-------|
| Section H1 headings | `opacity: 0 -> 1; translateY(16px) -> none` | 600ms | `cubic-bezier(0.23,1,0.32,1)` | 0ms |
| Body paragraphs | `opacity: 0 -> 1; translateY(12px) -> none` | 500ms | `cubic-bezier(0.23,1,0.32,1)` | 80ms |
| Practice area rows | `opacity: 0 -> 1; translateY(10px) -> none` | 400ms | `cubic-bezier(0.23,1,0.32,1)` | 30ms per row (stagger) |
| About photo | `opacity: 0 -> 1` only (no translate) | 800ms | `cubic-bezier(0.23,1,0.32,1)` | 100ms |
| Approach cells | `opacity: 0 -> 1; translateY(12px) -> none` | 500ms | same | 60ms per cell (stagger) |
| Stat numbers | Count-up via JS, triggered by IO | 1000ms | `ease-out` | 0ms |
| Contact form | `opacity: 0 -> 1` | 600ms | same | 0ms |

Starting state (pre-animation): `opacity: 0; transform: translateY(Npx)`. Add class `is-visible` via IntersectionObserver to trigger.

**Hover transitions:**

| Element | Property | Duration | Easing |
|---------|----------|----------|--------|
| Practice row | background, color | 160ms | `ease-out` |
| Practice arrow | transform | 160ms | `cubic-bezier(0.23,1,0.32,1)` |
| Nav links | color | 150ms | `ease-out` |
| CTA buttons | background | 200ms | `ease-out` |
| Footer links | color | 150ms | `ease-out` |
| Text links | text-decoration-color | 150ms | `ease-out` |

**Button active press:**
- All buttons: `:active { transform: scale(0.97) }`. No `transition` on the press itself — instant. Release: `transition: transform 150ms ease-out`.

**Nav scroll state:**
- Class `is-scrolled` triggers CSS transition: `background 300ms ease-out, border-color 300ms ease-out`.

### What does NOT animate
- NO ambient animations (no blob motion, no pulsing, no floating)
- NO text character-by-character animations
- NO parallax scrolling
- NO page load preloader
- NO scroll progress bar
- NO marquee or ticker elements
- NO spinning / rotating elements
- NO CSS `@keyframes` on any element the user does not interact with
- NO keyboard-initiated action animations

### Reduced-motion fallback

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Color/opacity transitions remain at 0.01ms (not 0ms) to avoid jarring flash. Content-appearance animations resolve instantly. Hover states still work. The stat count-up runs instantly to its final value under reduced motion.

**Hover animations** are additionally wrapped:
```css
@media (hover: hover) and (pointer: fine) {
  /* hover-specific transforms here */
}
```

---

## 9. Anti-Slop Checklist

| Anti-Slop Item | Status |
|----------------|--------|
| Side-stripe borders | AVOIDED — Copper appears only as 2px × 40px horizontal mark and bottom-border on inputs. Zero side stripes. |
| Gradient text | AVOIDED — All text is solid color, no `background-clip: text`. |
| Glassmorphism as default | AVOIDED — Nav uses `backdrop-filter: blur(12px)` only after scroll, minimally, for legibility. Not decorative. |
| Hero-metric template (big number + gradient accent) | AVOIDED — Stats sit in a typographic bottom-strip behind a hairline, no colored boxes, no gradient accent. |
| Identical card grids | AVOIDED — Practice areas: editorial rows. Approach: 2x2 verb grid with 1px gaps. Zero cards. |
| Eyebrow on every section | AVOIDED — Zero eyebrow labels above any section heading. Copper labels appear only in contact block and footer columns (functional). |
| Numbered section markers (01/INDEX) | AVOIDED — Numbers appear only as practice area identifiers within the list (table-of-contents function, not section scaffolding). |
| Ghost-card (1px border + wide shadow on same element) | AVOIDED — Zero cards used. Zero box-shadow. |
| Over-rounded cards (32px+) | AVOIDED — All-sharp system, `border-radius: 0` everywhere, no exceptions. |
| Hand-drawn / sketchy SVG illustrations | AVOIDED — No SVG illustrations. Icons from Phosphor/Tabler library only. |
| Repeating-linear-gradient stripe backgrounds | AVOIDED — No stripe backgrounds. |
| "X theater" / marketing filler copy | AVOIDED — All copy is factual and specific: "12 practice areas. 11 states." |
| Em-dashes (U+2014) anywhere | AVOIDED — Zero em-dashes. Ranges use hyphen. Attribution uses ` - ` with spaces. |
| AI purple / blue glow | AVOIDED — Navy is flat structural color. No outer glows. No neon. |
| Pure black / pure white | AVOIDED — Ink `#231F20`, cream `#F7F4EF`. Never `#000000` or `#FFFFFF`. |
| Oversaturated accents | AVOIDED — Copper `#8B5E3C` and Navy `#255279` are both desaturated. |
| Custom mouse cursors | AVOIDED — Native cursor throughout. |
| Inter as default | AVOIDED — Urbanist specified. No Inter. |
| Oversized H1 that just screams | AVOIDED — The 180px "NVP" in hero is structural/typographic mass, not a headline. Actual headline is `clamp(28px, 3.5vw, 44px)`. |
| Three equal horizontal feature cards | AVOIDED — None exists anywhere on the page. |
| Generic names (John Doe) | AVOIDED — Real name used: Vishwadeep Hooda. |
| Generic avatars (SVG egg) | AVOIDED — Real founder photograph used throughout. |
| Fake-precise numbers (99.99%) | AVOIDED — 12, 11, 2014 are verified firm facts. |
| Startup-slop brand names | AVOIDED — Real firm name throughout. |
| Filler verbs (Elevate/Seamless/Unleash) | AVOIDED — All copy is specific and factual. |
| Div-based fake screenshots | AVOIDED — None. |
| Broken Unsplash links | AVOIDED — Local `knowledge/founder.jpeg` used. |
| Version labels in hero (V0.6, BETA) | AVOIDED — None. |
| "Brand - No. 01" sub-eyebrows | AVOIDED — None. |
| Section-number eyebrows (001 Capabilities) | AVOIDED — None. |
| Scroll cues (Scroll, down arrow, Scroll to explore) | AVOIDED — None. |
| Decoration text strip at hero bottom (BRAND. MOTION. SPATIAL.) | AVOIDED — None. |
| Floating top-right sub-text in section headings | AVOIDED — None. |
| Locale / city / time / weather strips | NOT APPLICABLE — Single city in footer contact is a factual address, not an atmospheric strip. |
| Scoring / progress bars with filled tracks | AVOIDED — None. |
| Marquee / ticker elements | AVOIDED — None. |
| Photo-credit captions as decoration | AVOIDED — None. |
| Version footers on marketing pages (v1.4.2) | AVOIDED — None. |
| Pills / labels overlaid on images | AVOIDED — None. |
| Micro-meta-sentences under eyebrows | AVOIDED — None. |
| "Quietly trusted by" / "From the field" captions | NOT APPLICABLE — No logo wall (firm does not list clients). |
| Middle-dot overuse | AVOIDED — Not used as separator. |
| Colored status dots on nav / badges | AVOIDED — None. |
| Blob / ambient animations | AVOIDED — Explicitly excluded from motion spec. |
| Preloader | AVOIDED — Eliminated entirely. |
| Premium-consumer cream+brass palette as reflex | ADDRESSED — The brand spec mandates these exact colors. The design avoids looking like a consumer product by using all-sharp geometry (0 border-radius), editorial list layouts, and Anton at extreme scale (which reads as mass-authority, not artisan warmth). |
| Section theme flipping (light/dark alternating) | AVOIDED — One deliberate dark section (Approach, navy). All others are cream or sand. Not random alternation. |

---

## 10. The One Thing

The practice area section is formatted as an Indian legal cause list — 12 numbered rows with hairline separators that fill solid ink-black on hover — a layout convention that belongs to court daily rosters and law review tables of contents, which no AI default and no website template ships, because it requires the designer to know what a legal practitioner's working document actually looks like.

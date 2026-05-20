# STACKD — Fix a Broken Mobile Layout

A hackathon project demonstrating responsive layout diagnosis and repair.  
**Stack:** Vite 8 · TypeScript · Tailwind CSS v4 · Space Grotesk

---

## Pages

| Route | Description |
|---|---|
| `/` | Neubrutalist hub page — links to both demos, lists every bug and fix |
| `/broken.html` | Landing page with **intentionally broken** mobile CSS (vanilla CSS, zero media queries) |
| `/fixed.html` | Same content, fully responsive via **Tailwind CSS v4** CDN |

---

## What was wrong

All eight bugs share one root cause: **pixel-locked values that assume a 1200 px+ desktop** with zero adaptation logic.

| # | Bug | Effect on mobile |
|---|-----|-----------------|
| 1 | `width: 1200px` on every container wrapper | Forces full-page horizontal scroll on any viewport < 1200 px |
| 2 | Navbar `flex` row with `flex-wrap: nowrap` | Logo + links + CTA spill off screen at 375 px |
| 3 | Hero columns: `.hero-text { width: 580px }` and `.hero-visual { width: 500px; flex-shrink: 0 }` | Panels are permanently side-by-side; total min-width ≈ 1140 px |
| 4 | `font-size: 72px` on hero `h1`, no scaling | Heading overflows its container on small screens |
| 5 | Feature cards: `width: 373px; flex-shrink: 0` × 3 | Three cards = ~1143 px minimum row; all three scroll off screen |
| 6 | Testimonial cards: `width: 576px; flex-shrink: 0` × 2 | ~1176 px minimum; identical overflow pattern |
| 7 | Pricing cards: same fixed-width flex pattern × 3 | Same overflow issue in the pricing section |
| 8 | Footer `justify-content: space-between` with `white-space: nowrap` | Logo, links, and copyright overlap or clip on narrow screens |

---

## How we fixed it

**Core principle:** _express dimensions as relationships, not absolutes._

| Fix | Code |
|-----|------|
| Fluid containers | `max-w-6xl mx-auto px-4 sm:px-6` — bounded but never viewport-overflowing |
| Stacking flex layouts | `flex flex-col md:flex-row` — mobile-first column, desktop row |
| CSS Grid for card sections | `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3` — auto-reflows, no fixed sizes |
| Responsive typography | `text-5xl sm:text-6xl lg:text-7xl` — scales with the viewport |
| Relative column widths | `w-full md:w-3/5` / `md:w-2/5` — fractions of available space |
| Body overflow guard | `overflow-x: hidden` on `<body>` — safety net against accidental overflow |

---

## Running locally

```sh
bun install
bun run dev
```

Open `http://localhost:5173` for the hub page.  
`/broken.html` and `/fixed.html` are served as static files by Vite.

---

## Project structure

```
fix-a-broken-mobile-layout/
├── index.html          # Hub page (Vite entry, Tailwind v4 via build)
├── broken.html         # Intentionally broken layout (vanilla CSS)
├── fixed.html          # Fixed layout (Tailwind CSS v4 CDN)
├── src/
│   ├── main.ts         # Entry — imports style.css
│   └── style.css       # Tailwind v4 import + Neubrutalist utilities
└── README.md
```

---

## Viewport coverage

Tested at: **320 px · 375 px · 414 px · 768 px · 1024 px · 1280 px · 1440 px**

- ✅ No horizontal scroll on `fixed.html` at any width  
- ❌ `broken.html` overflows at every width below 1200 px (by design)

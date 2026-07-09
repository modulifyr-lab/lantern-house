# Lantern House

A Tier 3 Launch Kit demo built by Modulifyr — a fictional lakeside boutique
hotel and restaurant, used to demonstrate full-animation static site
capability for hospitality clients (cafes, restaurants, hotels).

**Live scope:** 15 pages, fully responsive, no backend of any kind — in
line with the Launch Kit boundary (anything requiring data storage or
processing belongs in the Automation Layer, not here).

## Stack

Per `modulifyr-tech-stack-handbook-v1.1`, §2.1 (Static Website):

| Layer | Choice |
|---|---|
| Framework | Astro |
| Styling | Tailwind CSS v4 (CSS-first `@theme` tokens) |
| Animation | GSAP + ScrollTrigger |
| Deployment target | Vercel / Cloudflare Pages |

This is a deliberate correction relative to `meridian-health` and
`everest-academy`, which were built in plain HTML/CSS/JS. That was never
documented as an intentional exception in the handbook, so it's not being
repeated here. Astro was chosen over the Next.js static-export alternative
because this site has no plausible path to becoming a dynamic web app —
a real hotel client wanting live booking would move to the Automation
Layer tier, not grow this codebase in place.

## Design

Brand and visual direction belong to the fictional client (Lantern House),
not Modulifyr — this demo intentionally does not carry Modulifyr's own
brand colors or typography, since it's meant to show range across client
verticals, not reinforce Modulifyr's identity. Every page footer credits
Modulifyr with a link back to modulifyr.com.

Palette, type system, and the scroll-driven "ambient" concept (background
shifts from dawn to night as you scroll the homepage's Stay -> Dine -> Bar
-> Spa sequence) are documented as design decisions specific to this
brief — see `src/styles/global.css` for tokens.

## Structure

```
src/
  layouts/Layout.astro       shared HTML shell, fonts, nav + footer
  components/
    Nav.astro                 scroll-aware header, mobile menu
    Footer.astro               sitemap + required "Powered by Modulifyr" credit
    PageHeader.astro           shared inner-page hero header
  scripts/animations.js        GSAP utilities: reveal, hero intro, ambient
                                scroll, parallax, counters — reused across
                                every page rather than duplicated per-page
  pages/                       14 routes + 404
```

## Commands

```
npm install
npm run dev       # localhost:4321
npm run build     # outputs to dist/
npm run preview
```

## Sitemap (15 pages)

`/` `/rooms` `/rooms/the-canopy-suite` `/restaurant` `/menu` `/bar` `/spa`
`/events` `/gallery` `/about` `/offers` `/journal` `/journal/slow-mornings`
`/contact` `/404`

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Rebuild of the **LevelsTech** marketing landing page (levelstech.site) — a single scrolling page with 10 sections (see SPEC.md §4). Stack: **Astro 7** · **Tailwind CSS 4** · **TypeScript strict**.

Current state: fresh Astro scaffold. All sections must still be built.

## Development

```bash
# Dev server (always use background mode)
astro dev --background
astro dev status
astro dev logs
astro dev stop

# Build & preview
astro build
astro preview
```

## Architecture

### Stack constraints
- **Zero client-side JS by default** — Astro islands only where genuine interactivity is needed (`client:visible`). No React/Vue installed; keep it that way unless unavoidable.
- **Tailwind CSS 4** via `@tailwindcss/vite` (no `tailwind.config.ts` file — config lives in CSS using `@theme` directive). Define brand tokens (colors, type scale, spacing, border-radius) in a global CSS file under `src/styles/`, not scattered in markup.
- **TypeScript strict** — `tsconfig.json` extends `astro/tsconfigs/strict`. All component props must be typed.

### Directory conventions (to be created)
```
src/
  layouts/      # Base Layout.astro with <head> SEO tags, structured data, OG/Twitter meta
  components/   # One file per section + shared UI (Button, Card, etc.)
  styles/       # global.css with @theme tokens
  assets/       # Optimized images served via astro:assets <Image />
  content/      # Astro content collections if copy is extracted to markdown
```

### SEO requirements (enforce in every component)
- Semantic HTML5: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` — no `<div>` soup for structural elements
- Single `<h1>` on the page; logical h1 → h2 → h3 hierarchy, no skipped levels
- Every `<img>` has `alt`; decorative images use `alt=""`
- Use `<Image />` from `astro:assets` for all images (auto WebP/AVIF, responsive srcset)
- JSON-LD structured data: `Organization`, `LocalBusiness` (Amsterdam), `Service` ×6, `BreadcrumbList`
- `@astrojs/sitemap` for `sitemap.xml`; `robots.txt` in `public/`
- OG + Twitter Card meta on every page; canonical URL tag

### Performance targets (Lighthouse mobile throttled)
| Metric | Target |
|--------|--------|
| Performance | ≥ 95 |
| Accessibility | ≥ 95 |
| SEO | 100 |
| LCP | < 2.0s |
| CLS | < 0.1 |

No carousel/slider libraries. CSS-only animation for the client-logo trust bar marquee. Lazy-load all below-the-fold images.

### Accessibility (WCAG 2.1 AA)
- Color contrast AA for all text/bg combos
- Keyboard navigability for all interactive elements; visible focus states
- `aria-label` on icon-only buttons/links
- Form fields use `<label>` (not placeholder-only)
- Mobile nav: focus trap when menu is open

## Sections to build (in order)

1. **Header/Nav** — sticky, logo, links, primary CTA button
2. **Hero** — h1, subheadline, dual CTA ("Start Your Project" + "Book a Free Discovery Call")
3. **Trust bar** — client logo marquee (CSS-only, no JS library)
4. **Services** — 6 service cards (Web Dev, Mobile, Security/QA, Embedded/IoT, SEO Audits, SEO Fixes)
5. **Why Choose Us** — 5 brand pillars grid
6. **Process** — 5-step delivery stepper
7. **Social proof** — logos + testimonials placeholder
8. **SEO services spotlight** — dedicated section for SEO Audits + SEO Fixes
9. **Final CTA** — strong closing section
10. **Footer** — logo, tagline, GitHub, WhatsApp, address, KVK/BTW, copyright

## Brand reference

- **Name:** LevelsTech · **HQ:** Amsterdam, Netherlands
- **Tagline:** "Build Software That Scales"
- **KVK:** 92361722 · **BTW:** NL004951586B24
- **WhatsApp:** +31 6 108 709 32 · **GitHub:** github.com/levelstech
- **Tone:** Confident, plain-language, senior/expert. Business outcomes over technical detail. No buzzwords.
- **Clients:** ClickValue, NetProfiler, LevelUpGroup, Blackbear, Poolder, De Onderwijskracht, Geldmaat, Code Orange, Peugeot, UvA, HvA, TicketLeft, Import Partners

## Documentation

Full docs: https://docs.astro.build

- [Routing & pages](https://docs.astro.build/en/guides/routing/)
- [Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Framework components (islands)](https://docs.astro.build/en/guides/framework-components/)
- [Content collections](https://docs.astro.build/en/guides/content-collections/)
- [Styling & Tailwind](https://docs.astro.build/en/guides/styling/)
- [Internationalization](https://docs.astro.build/en/guides/internationalization/)
- [astro:assets (Image)](https://docs.astro.build/en/guides/images/)

# SPEC.md — LevelsTech Landing Page Rebuild

## 1. Project Overview

**Project:** Rebuild of the LevelsTech marketing landing page
**Client / Brand:** LevelsTech
**Goal:** Replace the current landing page with a new, single-page (or lightly multi-section) experience that is SEO-optimized, UX-led, professionally copywritten, and performance-tuned — built on a modern static-first stack.

**Tech stack:**

- **Astro** (static-first rendering, islands architecture for any interactive bits)
- **Tailwind CSS** (utility-first styling, design tokens via config)
- **TypeScript** (strict mode, typed content collections / props)

**Non-goals (for this phase):**

- No CMS integration (content lives in Astro content collections / markdown for now)
- No blog migration (existing `/blog/` stays out of scope unless stated otherwise)
- No backend/auth — contact form can post to a third-party form handler (e.g. Formspree, or a serverless function) rather than custom backend

---

## 2. Brand Reference (pulled from current site, levelstech.site)

This is the source-of-truth brand material extracted from the live site. Copy for the new page should stay on-brand but should be rewritten/improved per the copywriting guidelines in Section 5 — not copy-pasted verbatim.

### 2.1 Identity

| Element                   | Detail                                                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                      | LevelsTech                                                                                                                                               |
| Tagline (current)         | "Build Software That Scales"                                                                                                                             |
| Positioning               | Custom software development company; long-term engineering partner, not "just another vendor"                                                            |
| HQ                        | Amsterdam, Netherlands                                                                                                                                   |
| Languages on current site | EN, NL, AR, DE, FR                                                                                                                                       |
| Legal                     | KVK: 92361722 · BTW: NL004951586B24                                                                                                                      |
| Contact                   | WhatsApp: +31 6 108 709 32 · GitHub: github.com/levelstech                                                                                               |
| Logo assets (current)     | `logo-32.webp` (light/header), `white_logo-70.webp` (dark/footer) — new versions should be re-exported as SVG where possible for crispness + performance |

### 2.2 Brand Pillars / Value Props (from "Why Choose Us")

1. **Long-term partners, not vendors** — decisions made for scalability & maintainability, not quick wins
2. **Clear communication, no jargon** — translate engineering into business decisions
3. **Senior-level engineering** — proven architectures, no junior hand-off
4. **Security-first mindset** — security baked into infra and app logic from day one
5. **Flexible engagements** — full build, dedicated team, or advisory, adapted to client stage

### 2.3 Tone of Voice

Confident, plain-language, senior/expert without being cold. Speaks to business outcomes (growth, risk reduction, ROI) more than technical detail. Avoids buzzword-heavy enterprise tone.

### 2.4 Existing Social Proof / Clients

ClickValue, NetProfiler, LevelUpGroup, Blackbear, Poolder, De Onderwijskracht, Geldmaat, Code Orange, Peugeot, UvA (University of Amsterdam), HvA (Amsterdam University of Applied Sciences), TicketLeft, Import Partners

> Note: confirm with stakeholder whether all logos are still cleared for use, and whether testimonials/quotes exist anywhere to pair with logos (current site has logos only, no quotes — consider sourcing 2–3 short testimonials for the new page, as logo walls alone are weak social proof).

---

## 3. Services (6 total)

The new page must present **6 services**: the 4 existing offerings plus 2 new SEO-related services being added with this rebuild.

### 3.1 Web Development

Secure, scalable, high-performing web apps — customer portals, internal dashboards, SaaS products, enterprise web systems.

- **Who it's for:** Startups launching web products · SMBs improving online ops/CX · Enterprises needing scalable web infra
- **Benefits:** Faster time to market · Better UX/conversion · Scalable architecture · Seamless API/system integration

### 3.2 Mobile App Development

Native or cross-platform iOS/Android apps focused on solving real problems.

- **Who it's for:** Startups building consumer/B2B mobile products · SMBs extending services to mobile · Enterprises enabling mobile-first workflows
- **Benefits:** Stronger engagement · Improved on-the-go productivity · Cross-device consistency · Secure data/transaction handling

### 3.3 Software Security & QA

Testing, audits, performance validation, proactive risk mitigation — embedded throughout development, not bolted on.

- **Who it's for:** Startups pre-launch/investor review · SMBs protecting customer data · Enterprises meeting compliance standards
- **Benefits:** Reduced breach/downtime risk · Higher reliability & trust · Regulatory compliance · Lower long-term maintenance cost

### 3.4 Embedded & IoT Solutions

Software for hardware — sensors, machines, and connected ecosystems.

- **Who it's for:** Hardware startups · SMBs automating operations · Enterprises implementing Industry 4.0 / smart infrastructure
- **Benefits:** Real-time data & monitoring · Operational efficiency · Smarter connected products · Reliable performance in constrained environments

### 3.5 SEO Audits _(new)_

Comprehensive technical, on-page, and content audits that diagnose why a site underperforms in search — covering crawlability, indexation, Core Web Vitals, site structure, metadata, and content gaps versus competitors.

- **Who it's for:** Businesses with an existing site seeing flat/declining organic traffic · Teams about to redesign who want a pre-launch SEO baseline · Companies suspecting technical issues (slow pages, duplicate content, broken indexation)
- **Suggested deliverables:** Technical audit report, prioritized fix list (impact vs. effort), Core Web Vitals report, competitor gap analysis
- **Benefits:** Clear, prioritized roadmap · Avoid guesswork on what's actually hurting rankings · Baseline to measure future improvement against

### 3.6 SEO Fixes _(new)_

Hands-on implementation of audit recommendations — technical fixes, on-page optimization, structured data, performance improvements, and content/meta updates.

- **Who it's for:** Businesses who've had an audit (by LevelsTech or elsewhere) and need execution · Teams without in-house dev/SEO resourcing to implement fixes themselves
- **Suggested deliverables:** Implemented technical fixes, schema/structured data markup, optimized metadata & headings, performance remediation, before/after reporting
- **Benefits:** Faster path from audit → ranking improvement · No translation gap between "what to fix" and "who fixes it" · Measurable before/after results

> Open item: confirm pricing model for SEO Audits/Fixes (one-off audit fee + optional retainer for fixes? bundled package?) — needed for any pricing section/CTA copy.

### 3.7 Delivery Process (applies across services, reuse from current site)

1. **Discovery & Planning** — align on goals, users, technical requirements, success metrics
2. **Architecture & Design** — scalable, secure systems designed for future growth
3. **Agile Development** — iterative delivery, transparency, regular feedback
4. **Testing & Validation** — continuous QA and security checks
5. **Deployment & Support** — smooth launch + ongoing optimization/support

---

## 4. Page Structure / Sections

Single scrolling landing page (multi-section), in this order:

1. **Header / Nav** — logo, links (Services, About, Blog, Contact), language switcher (if retained), primary CTA button
2. **Hero** — headline, subheadline, dual CTA ("Start Your Project" + "Book a Free Discovery Call"), supporting visual
3. **Trust bar** — client logos (marquee or static grid), keep lightweight (see Performance section — no heavy carousel libraries)
4. **Services overview** — all 6 services as cards, linking to detail anchors or a `/services/` page
5. **Why Choose Us** — 5 brand pillars as a feature grid
6. **Process** — 5-step delivery approach, visual stepper
7. **Social proof** — client logos again and/or testimonials (recommend adding 2–3 real quotes if available — flag as content dependency)
8. **SEO services spotlight** — dedicated section for SEO Audits + SEO Fixes since these are new/strategic additions; should not be buried as just two more cards
9. **Final CTA** — strong closing section with single primary action
10. **Footer** — logo, tagline, GitHub, contact (email, WhatsApp, address), legal (KVK/BTW), copyright

---

## 5. Copywriting Requirements

- Rewrite all copy in LevelsTech's voice (Section 2.3) — do not lift sentences verbatim from the old site; treat existing copy as reference/brief, not final text
- Every section needs a clear, benefit-led headline (not just descriptive labels)
- CTAs should vary by intent and funnel stage — e.g. "Start Your Project" (high intent) vs. "Book a Free Discovery Call" (lower commitment) — avoid repeating the same CTA text everywhere
- Service descriptions follow a consistent pattern: **what it is → who it's for → business benefits** (matches current site's structure — keep it, it works)
- Headlines and meta titles should incorporate primary keywords naturally (see SEO section) without keyword-stuffing
- All copy reviewed for plain-language clarity — no unexplained jargon, per brand pillar #2
- Microcopy (button labels, form labels, error states) written deliberately, not left as placeholder text

---

## 6. SEO Requirements

### 6.1 Technical SEO

- Semantic HTML5 structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) — Astro encourages this by default, enforce in components
- One `<h1>` per page; logical heading hierarchy (h1 → h2 → h3, no skipped levels)
- Unique, descriptive `<title>` and `<meta name="description">` per page/route
- Open Graph + Twitter Card meta tags (image, title, description) — reuse/upgrade pattern already present on current site
- Canonical URL tag on every page
- `robots.txt` and `sitemap.xml` generated at build time (Astro has official sitemap integration — use `@astrojs/sitemap`)
- Structured data (JSON-LD): `Organization` schema sitewide, `LocalBusiness` schema (Amsterdam address), `Service` schema for each of the 6 services, `BreadcrumbList` where relevant
- Clean, descriptive URL slugs (no query-string-driven content for primary pages)
- `hreflang` tags if multi-language is retained (current site has EN/NL/AR/DE/FR) — confirm with stakeholder if all 5 languages are in scope for this rebuild or if it launches EN-only first
- Image `alt` text on every meaningful image; decorative images marked appropriately
- No broken links/redirect chains; 404 handling in place

### 6.2 On-Page / Content SEO

- Primary keyword target per section (e.g., Hero/H1 around "software development Amsterdam" or similar — confirm target keyword list with stakeholder/SEO research before writing final copy)
- Internal linking between services section and dedicated service pages (if/when built)
- FAQ section is a strong candidate to add (currently missing on live site) — good for featured snippets and `FAQPage` schema

### 6.3 Performance-as-SEO

Core Web Vitals are a ranking factor — see Section 7 for the technical targets; this section just flags that performance work _is_ SEO work, not a separate workstream.

---

## 7. UI/UX Requirements

- **Responsive, mobile-first** build — verify breakpoints at 375px, 768px, 1024px, 1440px minimum
- **Accessibility (WCAG 2.1 AA target):**
  - Color contrast ratios meet AA for text/background combos
  - Full keyboard navigability (nav, forms, CTAs)
  - Visible focus states on all interactive elements
  - `aria-label`s on icon-only buttons/links
  - Form fields have associated `<label>`s, not just placeholders
- **Navigation:** sticky or scroll-aware header, clear active states, mobile menu with proper open/close affordance and focus trapping
- **Visual hierarchy:** consistent type scale and spacing system defined in Tailwind config (not ad-hoc utility values scattered through markup)
- **Design tokens in `tailwind.config`:** brand colors, font families, spacing scale, border-radius scale — centralized, not hardcoded per component
- **Consistent CTA pattern:** primary vs. secondary button styles used predictably across the page
- **Trust signals placed early:** client logos should appear above the fold or just below hero, not buried at the bottom
- **Forms:** Contact/discovery-call form needs inline validation, clear error states, and a visible success confirmation (no dead-end submits)
- **Dark/light mode:** not required unless requested — confirm with stakeholder; current site has no dark mode

---

## 8. Performance Requirements

Targets (Lighthouse, mobile, throttled):

| Metric                           | Target               |
| -------------------------------- | -------------------- |
| Performance score                | ≥ 95                 |
| Accessibility score              | ≥ 95                 |
| Best Practices                   | ≥ 95                 |
| SEO score                        | 100                  |
| LCP (Largest Contentful Paint)   | < 2.0s               |
| CLS (Cumulative Layout Shift)    | < 0.1                |
| INP (Interaction to Next Paint)  | < 200ms              |
| Total page weight (initial load) | < 1MB where feasible |

**Implementation guidelines to hit these targets:**

- Astro's zero-JS-by-default model: ship no client-side JS unless a component genuinely needs interactivity (use Astro islands / `client:visible` directive sparingly)
- Images: use Astro's built-in `<Image />` component (`astro:assets`) for automatic optimization, responsive `srcset`, and modern formats (WebP/AVIF) — replace current `.png`/`.jpg` client logos with optimized assets
- Fonts: self-host with `font-display: swap`, subset if using non-system fonts, preload critical font files
- Avoid heavy third-party scripts (analytics should be lightweight — e.g. Plausible/Fathom over GA4 if performance is the priority; confirm analytics choice with stakeholder)
- No carousel/slider libraries for the client-logo trust bar — use pure CSS (marquee via CSS animation) if movement is wanted, or a static responsive grid
- Tailwind: purge/JIT ensures only used utility classes ship — verify production build CSS size stays minimal
- Critical CSS inlined automatically by Astro's build; verify no render-blocking external stylesheets remain
- Lazy-load below-the-fold images (`loading="lazy"`, native or via `astro:assets`)

---

## 9. Information Architecture / Content Inventory Needed from Stakeholder

Before final copy and design lock, confirm:

- [ ] Target keyword list (primary + secondary) for SEO-driven headline/meta writing
- [ ] Whether all 5 languages (EN/NL/AR/DE/FR) are in scope for launch, or EN-only first with i18n structure prepared for later
- [ ] Pricing/packaging for SEO Audits and SEO Fixes (needed for any pricing copy or CTA framing)
- [ ] Availability of real client testimonials/quotes (logo wall alone is weak proof)
- [ ] Final confirmation that all listed client logos are still permitted for use
- [ ] Analytics tool of choice (privacy-friendly preferred for performance + GDPR given EU client base)
- [ ] Contact form destination (email inbox, CRM, Formspree, etc.)
- [ ] Whether `/blog/`, `/about/`, `/contact/` are in scope for this phase or landing page only

---

## 10. Out of Scope (this phase)

- Blog content/migration
- Full multi-page site rebuild beyond the landing page (unless stakeholder confirms otherwise per Section 9)
- CMS / headless content management setup
- Paid media landing page variants (this is the primary organic/brand landing page only)

---

## 11. Definition of Done

- [ ] Astro + Tailwind + TypeScript project scaffolded, strict TS config
- [ ] All 10 sections (Section 4) built and responsive across target breakpoints
- [ ] All 6 services represented with consistent what/who/benefits structure
- [ ] Copy reviewed against brand voice and SEO keyword targets
- [ ] Lighthouse targets (Section 8) met on production build, mobile + desktop
- [ ] WCAG AA spot-checks pass (contrast, keyboard nav, screen reader landmark structure)
- [ ] JSON-LD structured data validated (Google Rich Results Test)
- [ ] Sitemap + robots.txt generated and correct
- [ ] OG/Twitter card images render correctly when URL is shared
- [ ] Contact form tested end-to-end (success + error states)
- [ ] Cross-browser check: Chrome, Safari, Firefox, mobile Safari, mobile Chrome

# TapCards Studio — Brand Site

> Built. Marketed. Sold. Wherever it counts. · One team, eight disciplines.

The studio/brand site for **TapCards LLC** — software, web, marketing, and a SaaS suite built by one team. I designed and hand-coded it as a **custom WordPress block theme with no page builder**, with a motion-rich, dark-first design and a strong technical-SEO foundation.

![live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![stack](https://img.shields.io/badge/stack-WordPress·PHP·GSAP-21759B?style=flat-square) ![source](https://img.shields.io/badge/source-private%20(brand)-lightgrey?style=flat-square)

🔗 **Live:** [tapcards.in](https://tapcards.in)

![TapCards home](docs/home.jpg)

> Case study — the theme is our own brand property, so the source is kept private. This documents the design and front-end engineering.

## Highlights

- **Hand-coded block theme, no builder** — deliberately built without Elementor/page-builders. PHP logic runs through `ob_start()` shortcodes wired into block templates, keeping the editor clean and the markup lean.
- **Design tokens** — a dark-first palette with a signal-lime accent in `theme.json`; hand-written CSS reads WordPress's generated custom properties instead of duplicating values.
- **Custom motion** — a dependency-free canvas node-link hero plus GSAP-driven kinetic headline reveals, scroll reveals, magnetic buttons, SVG line-draw diagrams, a custom cursor, and a once-per-session intro loader.
- **Accessibility & resilience** — every animation degrades under `prefers-reduced-motion`, and a forced-visible safety net guarantees content never gets stuck invisible for real users or crawlers.
- **Self-hosted variable fonts** — zero Google Fonts requests.
- **Technical SEO** — JSON-LD (`Organization` + `WebSite` + a `ProfessionalService` per office) kept in sync with the visible breadcrumb trail, from a single content/data model that powers multiple domains.

## Engineering notes

The theme uses **flexbox over CSS grid** for any looped/templated container (to avoid whitespace text-nodes being counted as phantom grid items), and scopes fixed-overlay stacking to a single wrapper so third-party plugin modals are never broken by blanket selectors — small, hard-won details that keep a hand-built theme robust.

## Tech

**WordPress (block theme) · PHP · JavaScript · GSAP · Canvas · CSS · JSON-LD / Schema.org**

## My role

Designer & front-end engineer — visual design, theme architecture, the animation layer, accessibility, and SEO.

---

<sub>© TapCards LLC. Branding and theme source belong to TapCards LLC. This case study is for portfolio purposes.</sub>

# CLAUDE.md

This file provides guidance for AI assistants working with the Mizu Site codebase.

## Project Overview

Mizu Light is a SaaS/startup landing page theme built with **Astro v5**, **Tailwind CSS v4**, and **TypeScript**. It targets 100/100 PageSpeed scores and is designed for product launches, beta signups, and early access campaigns. React 19 is available for interactive components.

**Node requirement:** v20.3.0+
**Package manager:** npm

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start dev server at localhost:4321 (hot reload)
npm run build        # Type-check (astro check) then build to ./dist/
npm run preview      # Preview production build locally
```

There is no separate test or lint command. The build script runs `astro check` for type validation before building. Prettier is configured (with Astro and Tailwind plugins) but has no dedicated script — run `npx prettier --write .` manually if needed.

## Architecture

### Directory Layout

```
src/
  components/
    blocks/       # Composed page sections (Hero, CTA, FAQ, Features, etc.)
    scripts/      # Analytics integrations, theme scripts, interactive JS
    ui/           # Atomic reusable components (Button, Section, Row, Col, cards/)
  config/         # TypeScript site configuration (SEO, nav, footer, analytics, social)
  content/blog/   # Markdown blog posts (Astro content collections)
  data/json-files/ # Structured content data (nav, footer, features, pricing, onboarding)
  icons/          # SVG icons (Heroicons)
  layouts/        # Layout.astro (main) and BlogLayout.astro
  pages/          # File-based routing (index, pricing, features, contact, terms, blog/, 404)
  styles/         # global.css (Tailwind theme, custom fonts, animations)
public/           # Static assets served as-is (images, fonts, favicons, backgrounds)
```

### Component Hierarchy

- **Layout components:** `Layout.astro` wraps all pages with NavigationBar, Footer, and scripts. `BlogLayout.astro` extends it for blog posts.
- **Block components** (`components/blocks/`): Full page sections composed from UI components. Each accepts data props and optional class overrides.
- **UI components** (`components/ui/`): Atomic elements — `Section`, `Row`, `Col` form the grid system; `Button`, `Link`, `Header` for content; `cards/` subdirectory has `CardContainer`, `CardHeader`, `CardBody`, `CardFooter` plus specialized cards (Action, Blog, Feature, Pricing, Testimonial).

### Data Flow

1. **JSON files** in `src/data/json-files/` are the source of truth for navigation, features, pricing, onboarding content.
2. **Config files** in `src/config/` define site metadata, navigation structure, analytics IDs, and social links — all with TypeScript interfaces.
3. **Content collections** use Astro's Loader API (`src/content.config.ts`) with Zod schemas for blog posts.
4. Pages import blocks, which import UI components and load data from JSON/config.

### Routes

| Path | File | Purpose |
|------|------|---------|
| `/` | `pages/index.astro` | Homepage |
| `/pricing` | `pages/pricing.astro` | Pricing tiers |
| `/features` | `pages/features.astro` | Feature showcase |
| `/contact` | `pages/contact.astro` | Contact form + info |
| `/terms` | `pages/terms.astro` | Terms of service |
| `/blog` | `pages/blog/[...page].astro` | Paginated blog listing |
| `/blog/:slug` | `pages/blog/[...id].astro` | Individual blog post |
| `/404` | `pages/404.astro` | Not found |
| `/robots.txt` | `pages/robots.txt.ts` | SEO robots file |

## Code Conventions

### Naming

- **Components:** PascalCase filenames (e.g., `NavigationBar.astro`, `CTAPrimary.astro`)
- **Pages/routes:** kebab-case filenames
- **Data attributes:** lowercase with hyphens (e.g., `data-modal`, `data-billing`)
- **CSS:** BEM for complex scoped styles (`.header__menu`, `.header__menu-item`), Tailwind utilities elsewhere

### Component Patterns

- Props are typed with TypeScript interfaces and destructured in the Astro frontmatter section.
- Optional props have defaults. A `class` prop is commonly accepted for external customization.
- Block components follow this structure: load data, compose layout with `Section > Row > Col`, render UI components inside.

### Styling

- **Tailwind CSS v4** with utility-first approach. The theme is defined in `src/styles/global.css` using OKLch color space.
- **Color system:** Primary (blue-based, 11 shades 50-950) and Neutral (grayscale, 11 shades).
- **Fonts:** Clash Display (headings), Clash Grotesk (body) — loaded from `public/fonts/` with `font-display: swap`.
- **Responsive:** Mobile-first. Key breakpoints: `md:` (768px), `lg:` (1024px).
- Container max-width is 1536px.

### TypeScript

- Strict mode enabled (`astro/tsconfigs/strict`).
- JSX configured for React (`react-jsx`).
- All config and data files are typed.

### Interactive Scripts

`ThemeScripts.astro` bundles all client-side behavior: dropdown menus, mobile toggle, modal system, light/dark theme switching (localStorage-persisted), scroll animations (IntersectionObserver), counter animations, parallax effects, scrollspy, and pricing toggle. Scripts use Astro lifecycle events (`astro:page-load`, `astro:after-swap`) and respect `prefers-reduced-motion`.

## Deployment

**Primary:** Netlify (adapter configured in `astro.config.mjs`, cache headers in `.netlify/v1/config.json`).
**Alternative:** Vercel (adapter available, analytics pre-integrated).

**Environment variables:**
- `PUBLIC_GA_TRACKING_ID` — Google Analytics measurement ID

## Key Files for Common Tasks

| Task | Files to Edit |
|------|--------------|
| Site metadata / SEO | `src/config/config.ts` |
| Navigation links | `src/data/json-files/navigationBarData.json`, `src/config/navigationBar.ts` |
| Footer links | `src/data/json-files/footerNavigationData.json`, `src/config/footerNavigation.ts` |
| Pricing plans | `src/data/json-files/pricing.json` |
| Features content | `src/data/json-files/featuresData.json` |
| Colors / theme | `src/styles/global.css` |
| Analytics IDs | `src/config/analytics.ts` |
| Social links | `src/config/socialLinks.ts` |
| Add a blog post | Create `.md` in `src/content/blog/` with required frontmatter: `title`, `pubDate`, `author`, `description` |
| Add a new page | Create `.astro` file in `src/pages/`, use `Layout.astro` wrapper |

# BodyKit Shop

![BodyKit Shop: a picture of the project above a band with its logo, its name and bodykit.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/BodyKit-Shop-Frontend-NextJS/images/banner.jpg)

BodyKit Shop is a front-end-only demo store for car body modification parts: front splitters, spoilers, diffusers, wheels and carbon fibre components. There is no backend. The whole store compiles to static HTML that can be hosted on GitHub Pages, any CDN, or behind nginx in a container.

The catalog is compiled into the bundle, cart state lives in `localStorage`, and every page is generated at build time in English and Polish. This is a demonstration project: orders are not fulfilled, no payments are taken, no form sends data, and the catalog and company details are fictional.

**Live site:** https://bodykit.dawidolko.pl

## Features

- English and Polish under `/en/` and `/pl/` (English slugs in both), `hreflang` pairs and a switcher that keeps you on the same page
- Catalog of 8 categories and 19 products, with filters, a parts wall or list view, product galleries and a vehicle fitment table (make, model, years)
- Cart persisted in `localStorage`, and a checkout flow with full validation in the browser
- Search, account, business, packages, help, contact, about, terms and a style guide route (`/en/style-guide/`) documenting tokens, contrast and components
- Light and dark themes with a persisted choice and system preference detection
- SEO: per-page metadata, `sitemap.xml` with language alternates, `robots.txt`, JSON-LD (Organization, WebSite, ItemList, FAQ, BreadcrumbList)
- Images as AVIF and WebP at three widths with LQIP placeholders, driven by a build-time manifest
- Self-hosted Saira fonts, an accessibility panel, an axe-core audit in CI

![The catalogue with filters and the photo wall](https://raw.githubusercontent.com/dawidolko/BodyKit-Shop-Frontend-NextJS/main/docs/screenshots/shop.webp)

![The contact page with an accessible, fully validated form](https://raw.githubusercontent.com/dawidolko/BodyKit-Shop-Frontend-NextJS/main/docs/screenshots/contact.webp)

## Tech stack

- Next.js 16 (App Router, `output: 'export'`), React 19
- TypeScript 5 (strict), Tailwind CSS 4 via `@tailwindcss/postcss`
- `next/font/local` with Saira WOFF2 subsets
- ESLint 9 with `eslint-config-next`, Prettier 3
- `sharp` for the image pipeline, axe-core with Playwright for the audit
- Docker: Node 22 build, nginx 1.27 runtime (`.tools/docker/`)
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

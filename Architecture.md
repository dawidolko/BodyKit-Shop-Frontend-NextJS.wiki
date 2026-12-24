# Architecture

A Next.js App Router project exported to static HTML. The catalogue, the rules and the texts are TypeScript modules, so the build needs no data source and no server.

## Folder structure

```text
.github/workflows/   deploy.yml, quality.yml
.tools/docker/       Dockerfile, docker-compose.yml, nginx.conf, security-headers.conf
docs/                seo.md (search plan), pictures of the README
public/              images/, og/ (share pictures), a11y/, support/, icons, CNAME,
                     llms.txt, site.webmanifest, sw.js, pwa.js
scripts/             photos, icons, share pictures, accessibility audit
src/
  app/
    page.tsx         sends the visitor to /en/
    [locale]/        every page in both languages
    drawings/        drawings of cars, written as SVG files during the build
    robots.ts, sitemap.ts, global-not-found.tsx
  components/
    car/             the drawn car
    configurator/    stage, options, colours, ready sets
    guides/          blocks of a guide, the offset calculator
    ui/              buttons, selects, dialogs, fields, switches, icons
    ...              brand, account, cart, checkout, contact, home, layout, product, search, seo, support
  content/           guides, notes on part types, help
  i18n/              languages and dictionaries
  lib/               catalogue, fitment, cart, search, metadata
tests/               rules and texts, and the check of the built pages
```

## Main modules

| File in `src/lib` | What it does |
| --- | --- |
| [`products.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/products.ts), [`categories.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/categories.ts) | Parts with prices, versions and fitment; part types |
| [`configurator.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/configurator.ts) | Cars, what fits what, the price of a set and its address |
| [`useBuild.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/useBuild.ts) | The set of the visitor in the address and in storage |
| [`drawings.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/drawings.ts), [`covers.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/covers.ts) | Which drawings the build writes and how their files are named |
| [`cart-lines.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/cart-lines.ts), [`validation.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/validation.ts) | Rules of the cart and of the forms, without React |
| [`search.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/search.ts) | Search over parts, cars and guides |
| [`offset.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/offset.ts) | The wheel offset calculator |
| [`seo.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/seo.ts), [`routes.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/routes.ts) | Titles, addresses, share pictures; the list of indexed pages |

## Key decisions

- **A language is part of the address** (`/en/...`, `/pl/...`), so each language can be found in search without a server. The rest of the address stays English in both, so the language switch changes only the first part.
- **Dictionaries have one shape.** `pl.ts` is typed against `en.ts`, so a missing Polish text fails the build.
- **Fitment has one source.** The configurator, the car pages and the product pages all read the lists in `products.ts`.
- **Only the configurator draws live.** Each drawing is hundreds of SVG elements, so other pages load finished SVG files through `CarPicture`.
- **Photos come from a list.** `Picture` reads only `src/lib/image-manifest.json`, so a page cannot ask for a size that does not exist.

## Build flow

```mermaid
flowchart LR
  U[Unsplash photos] -->|images:fetch<br>images:optimize| I[public/images<br>image-manifest.json]
  P[src/lib<br>catalogue and rules] --> B[next build]
  T[src/content, src/i18n<br>texts in two languages] --> B
  I --> B
  B --> O[out/<br>HTML, drawings, sitemap.xml]
  O --> C[tests/export-check.mjs]
  O --> G[GitHub Pages]
  O --> D[Docker: nginx on port 8080]
```

The photos are committed, so a normal build downloads nothing from Unsplash.

## Addresses

Each one exists under `/en/` and `/pl/`:

| Address | Page |
| --- | --- |
| `/` | Home with a working configurator |
| `/configurator/` | The whole configurator |
| `/packages/` | Ready sets |
| `/cars/`, `/cars/<car>/` | Cars |
| `/categories/`, `/categories/<type>/` | Part types |
| `/products/<part>/` | One part |
| `/guides/`, `/guides/<guide>/` | Guides |
| `/help/`, `/about/` | Text pages |

The cart, checkout, search, contact, terms, saved data (`/account/`), the page for shop owners (`/business/`) and the design system (`/style-guide/`) are marked `noindex` and are not in the sitemap.

## In the browser

- The cart, the set and the theme are kept in `localStorage` as `bodykit-cart-v1`, `bodykit-build-v1` and `bodykit-theme`. They are not sent anywhere.
- A Content-Security-Policy in every page allows files, scripts and requests from the site itself only.
- The service worker fetches pages from the network first and uses its cache when there is no connection.

# Getting Started

## Prerequisites

- Node.js 20.9 or newer (`engines.node` is `>=20.9.0`; README recommends 22, CI and Docker use 22)
- npm
- Optional: Docker

## Clone and install

```bash
git clone https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS.git
cd BodyKit-Shop-Frontend-NextJS
npm install
```

## Run and build

```bash
npm run dev     # http://localhost:3000, redirects to /en/
npm run build   # static export into out/
npm run serve   # preview out/ on http://localhost:3000
```

Reproduce the production build locally:

```bash
NEXT_PUBLIC_SITE_URL=https://bodykit.dawidolko.pl npm run build
```

![The BodyKit Shop home page: the headline above a red car and the car filter](https://raw.githubusercontent.com/dawidolko/BodyKit-Shop-Frontend-NextJS/main/docs/readme/desktop.webp)

## Quality checks

```bash
npm run typecheck      # tsc --noEmit
npm run lint           # eslint . (lint:fix to fix)
npm run format         # prettier --write (format:check to check)
npm run verify         # typecheck + lint + format:check + build
```

## Accessibility audit

The audit needs packages that are not in `devDependencies` and a running server:

```bash
npm i --no-save @axe-core/playwright axe-core playwright
npx playwright install chromium
npm run build
npx serve out -l 4321 &
npm run audit:a11y     # scripts/a11y-audit.mjs, AUDIT_URL overrides http://localhost:4321
```

## Images and brand assets

```bash
npm run images:fetch      # download Unsplash sources into .image-cache/ (git-ignored)
npm run images:optimize   # crop, convert to AVIF/WebP, write src/lib/image-manifest.json
npm run brand:assets      # favicons and the Open Graph card
```

## Docker

```bash
npm run docker:build   # docker build -f .tools/docker/Dockerfile -t bodykit-shop .
npm run docker:up      # compose, production on http://localhost:8080
npm run docker:down
docker compose -f .tools/docker/docker-compose.yml --profile dev up   # dev with hot reload on :3000
```

# Getting Started

## Prerequisites

- Node.js 22.18 or newer (`engines` in `package.json`); the workflows use Node.js 24
- npm
- Docker, only for the container

The build needs no browser.

## Clone and install

```bash
git clone https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS.git
cd BodyKit-Shop-Frontend-NextJS
npm install
```

## Run and build

```bash
npm run dev      # http://localhost:3000, redirects to /en/
npm run build    # static export into out/
npm run serve    # shows out/ on http://localhost:3000
```

`npm run serve` downloads the `serve` package with `npx`. `dev` and `serve` use the same port, so run one at a time.

## Checks

| Command | What it does |
| --- | --- |
| `npm run typecheck` | Types, `tsc --noEmit` |
| `npm run lint` | ESLint; `npm run lint:fix` repairs what it can |
| `npm run format:check` | Prettier, also for Markdown; `npm run format` rewrites the files |
| `npm test` | Rules of the configurator, cart, forms and search, and the texts in both languages |
| `npm run check:export` | Reads the pages in `out/`: titles, descriptions, links, languages, structured data, share pictures, sitemap |
| `npm run verify` | Types, lint, format, tests, build and the check of the built pages, in this order |

Run `npm run verify` before a pull request. Both workflows run the same steps.

## Accessibility audit

The audit needs packages that are not in `package.json`, and a running server:

```bash
npm i --no-save @axe-core/playwright axe-core playwright
npx playwright install chromium
npm run build
npx serve out -l 4321 &
npm run audit:a11y
```

[`scripts/a11y-audit.mjs`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/scripts/a11y-audit.mjs) opens a list of pages in both languages and both themes. `AUDIT_URL` changes the address, which is `http://localhost:4321` by default.

## Photos and pictures

| Command | What it does |
| --- | --- |
| `npm run images:fetch` | Downloads the photo sources from Unsplash into `.image-cache/`, which git ignores |
| `npm run images:optimize` | Crops the photos, writes AVIF and WebP files and `src/lib/image-manifest.json` |
| `npm run brand:assets` | Writes the PNG icons |
| `npm run images:render og` | Takes the share pictures from the built site |
| `npm run images:render docs` | Takes the pictures of the README |

`images:render` reads its tools from the environment, because the site does not depend on them. Run `npm run build` and `npm run serve` first.

| Name | Value |
| --- | --- |
| `PLAYWRIGHT` | Path to `playwright-core/index.mjs`; without it the script looks for an installed `playwright-core` |
| `CHROME` | Path to a Chrome or Chromium binary |
| `BASE` | Address of the served site, `http://localhost:3000` by default |

The pictures of the README also need `cwebp` and `img2webp`.

## Docker

```bash
npm run docker:up      # builds and starts the site on http://localhost:8080
npm run docker:down
npm run docker:build   # only builds the image bodykit-shop
```

Development with hot reload on http://localhost:3000:

```bash
docker compose -f .tools/docker/docker-compose.yml --profile dev up
```

## Add a car or a part

See [[Configurator]].

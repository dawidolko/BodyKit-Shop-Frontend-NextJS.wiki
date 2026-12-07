# Deployment

The store is a static export published to GitHub Pages at **https://bodykit.dawidolko.pl**. The domain is in [`public/CNAME`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/public/CNAME) (copied into `out/` on build) and also in a root `CNAME` file. The README describes the Pages source as "GitHub Actions" with the custom domain and "Enforce HTTPS" set in the repository settings, and a DNS `CNAME` record `bodykit` pointing to `dawidolko.github.io.`.

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch`
- **Node:** 22
- **Job `build`:** `actions/configure-pages`, `npm ci`, `typecheck`, `lint`, `npm run build` with `NEXT_PUBLIC_BASE_PATH=''`, `NEXT_PUBLIC_SITE_URL=https://bodykit.dawidolko.pl` and `NEXT_TELEMETRY_DISABLED=1`; then `touch out/.nojekyll`, check that `out/CNAME` exists, upload `out` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5`

### `quality.yml` - Quality checks

- **Triggers:** pull request to `main`, push to `main`, `workflow_dispatch`
- **Job `static`:** `typecheck`, `lint`, `format:check`, `build`, upload `out` as a build artifact
- **Job `accessibility`:** download the build, install `@axe-core/playwright`, `axe-core` and `playwright` (without saving), install Chromium, serve `out` on port 4321, run `scripts/a11y-audit.mjs`
- **Job `docker`:** build the image, run it read-only on port 8080, check that `/`, `/en/`, `/pl/`, `/en/categories/`, a product page, `/sitemap.xml` and `/robots.txt` return 200, an unknown page returns 404, and the `Content-Security-Policy` header is present

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Absolute site address for metadata and the sitemap |
| `NEXT_PUBLIC_BASE_PATH` | Sub-path prefix; empty on the custom domain, `/<repository-name>` for a `github.io/<repo>` site |
| `NEXT_TELEMETRY_DISABLED` | Set to `1` in CI to turn off Next.js telemetry |
| `AUDIT_URL` | Base URL for the accessibility audit (default `http://localhost:4321`) |

No secrets are used.

## Docker

`.tools/docker/Dockerfile` is multi-stage: `node:22-alpine` installs and builds, `nginx:1.27-alpine` serves `out/` on port 8080 as the `nginx` user. nginx sends security headers (CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) from `security-headers.conf`, included in every `location` block.

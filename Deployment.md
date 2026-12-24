# Deployment

The site is deployed to GitHub Pages at **https://bodykit.dawidolko.pl**.

## Workflow: `deploy.yml` (Deploy to GitHub Pages)

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/.github/workflows/deploy.yml)

- **Triggers:** push to `main`, `workflow_dispatch`
- **Node:** 24
- **Job `build`:** `npm ci`, `typecheck`, `lint`, `format:check`, `npm test`, `npm run build`, `check:export`; then it adds `out/.nojekyll`, checks that `out/CNAME` exists and uploads `out` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5`
- **Concurrency:** group `pages`; a running deployment is not cancelled

When a check fails, nothing is uploaded and the site stays as it was.

## Workflow: `quality.yml` (Quality checks)

File: [`.github/workflows/quality.yml`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/.github/workflows/quality.yml)

- **Triggers:** pull request to `main`, push to `main`, `workflow_dispatch`
- **Node:** 24
- **Job `static`:** the same checks and build as above, then upload of `out` for the next job
- **Job `accessibility`:** serves that build on port 4321 and runs `scripts/a11y-audit.mjs` in Chromium
- **Job `docker`:** builds the image, starts it read-only on port 8080, checks that seven addresses answer with 200, that an unknown page answers with 404 and that the `Content-Security-Policy` header is sent
- **Concurrency:** one group for each branch; a newer push cancels a running check

It runs beside the deployment and does not hold it back.

## Settings of the repository

- Settings > Pages > Source: **GitHub Actions**
- Settings > Pages > Custom domain: `bodykit.dawidolko.pl`, with **Enforce HTTPS**
- DNS: a `CNAME` record `bodykit` that points to `dawidolko.github.io.`

The domain is also in [`public/CNAME`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/public/CNAME), which the build copies into `out/`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Address of the site for metadata and the sitemap, `https://bodykit.dawidolko.pl` when not set |
| `NEXT_PUBLIC_BASE_PATH` | Empty on the own domain; `/<repository-name>` for a site at `github.io/<repository-name>` |
| `NEXT_TELEMETRY_DISABLED` | Set to `1` in the deployment and in Docker |

Values that start with `NEXT_PUBLIC_` end up in the public files, so never put a secret there. The workflows use no secrets. The variables of the local tools are listed in [[Getting Started|Getting-Started]].

## Docker

[`.tools/docker/Dockerfile`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/.tools/docker/Dockerfile) builds the site in `node:22-alpine` and serves `out/` from `nginx:1.27-alpine` on port 8080, as the `nginx` user. nginx sends the security headers from `security-headers.conf`. The compose file runs the container with a read-only file system.

The image is built with `NEXT_PUBLIC_SITE_URL=http://localhost:8080`. For another address pass it as a build argument.

## After a release

The service worker fetches pages from the network first, so a new version appears without clearing the cache. To drop all old caches, raise `VERSION` in [`public/sw.js`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/public/sw.js).

# FAQ

### Can I place a real order?
No. This is a demonstration project: orders are not fulfilled, no payments are taken, and no form sends data anywhere. Validation runs in the browser and the result stays there.

### `npm run audit:a11y` fails with a missing module.
`@axe-core/playwright`, `axe-core` and `playwright` are not in `devDependencies`. CI installs them with `npm i --no-save @axe-core/playwright axe-core playwright`; do the same locally, install Chromium, and serve the build on port 4321 (or set `AUDIT_URL`).

### Why does `http://localhost:3000` redirect to `/en/`?
Every page lives under a locale segment. The root `page.tsx` is a redirect stub; English is the default.

### Why are Polish URLs in English?
Slugs are shared by both languages (`/pl/products/carbon-mirror-caps/`), so the language switcher only swaps the locale segment and needs no translation table.

### I added a key to `en.ts` and the build fails.
That is intended. `pl.ts` is typed against `en.ts`, so a missing Polish translation is a compile error.

### What if I deploy to `<user>.github.io/<repo>` instead of a custom domain?
Set `NEXT_PUBLIC_BASE_PATH` to `/<repository-name>` in `deploy.yml` and remove `public/CNAME`.

### Why does the deploy add `.nojekyll`?
Without it GitHub Pages runs Jekyll, which skips folders starting with an underscore, including `_next/`.

### Which Node version?
`engines` allows `>=20.9.0`; CI and Docker use Node 22, which the README recommends.

### Why are the nginx security headers in a separate snippet?
nginx only inherits `add_header` into `location` blocks that declare none of their own, so `security-headers.conf` is included in every block.

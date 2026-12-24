# FAQ

### Can I place a real order?
No. This is a demonstration shop. The checkout checks the form in the browser, and the result stays there. Parts, prices and stock are invented.

### Is that exactly my car in the drawing?
No. The drawing shows a body shape: coupe, saloon or hatchback. The list of parts is made for the chosen model.

### Why does my car have fewer parts than another?
Only parts with that model in their fitment list are shown. The rules are in [[Configurator]].

### Which Node version?
22.18 or newer, as `engines` in `package.json` says. The tests are TypeScript files that Node.js runs directly. The workflows use Node.js 24 and the Docker image builds with Node.js 22.

### `npm run audit:a11y` fails with a missing module.
`@axe-core/playwright`, `axe-core` and `playwright` are not in `package.json`. Install them as described in [[Getting Started|Getting-Started]].

### `npm run check:export` says "no preview picture".
Every indexed page needs its own picture in `public/og/en` and `public/og/pl`. Take them with `npm run images:render og`.

### I added a text to `en.ts` and the build fails.
That is intended. `pl.ts` is typed against `en.ts`, so a missing Polish text is an error.

### Why are the Polish addresses in English?
Both languages share the same names (`/pl/products/carbon-mirror-caps/`), so the language switch changes only the first part of the address.

### Why does `http://localhost:3000` redirect to `/en/`?
Every page stands under a language, and English is the default.

### Did the addresses of version 1 change?
No. Version 2.0.0 only added `/configurator/`, `/cars/` and `/guides/`.

### Where are the ratings of the parts?
They were invented and were removed in version 2.0.0, together with the made-up phone number, e-mail and street address.

### Why are some parts drawn instead of photographed?
They had no photo that really showed them, so the build draws them on a car, close up.

### What if I deploy to `<user>.github.io/<repository>`?
Set `NEXT_PUBLIC_BASE_PATH` to `/<repository-name>` in `deploy.yml` and delete `public/CNAME`. The check of the built pages (`tests/export-check.mjs`) and the workflow step "Verify CNAME" expect the present domain, so change them as well.

### Why does the deployment add `.nojekyll`?
Without it GitHub Pages skips folders that start with an underscore, and `_next/` is one of them.

### Why are the nginx security headers in their own file?
nginx passes `add_header` down only to `location` blocks that have none of their own. The file is included in every block, so no header gets lost.

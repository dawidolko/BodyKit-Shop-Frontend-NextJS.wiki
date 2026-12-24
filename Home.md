# BodyKit Shop

BodyKit Shop is a demonstration shop for car body parts where you see the parts on the car before they go in the cart. Its centre is a configurator: choose one of eight cars, a colour and the parts that fit, and the drawing and the price change with every choice.

There is no backend. The whole site is static HTML in English and Polish, the cart lives in `localStorage` and no form sends anything. The parts, prices and stock are invented. How fitment, price and drawing work together is described in [[Configurator]].

**Live site:** https://bodykit.dawidolko.pl (English at `/en/`, Polish at `/pl/`)

**Version described here:** 2.0.0, see the [changelog](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/CHANGELOG.md).

## Features

- Configurator with eight cars in three body shapes, 16 parts that can be seen on them, eight colours, materials and finishes, and a comparison with the factory look
- A set as an address: it can be sent as a link, saved as a picture or put into the cart as a whole
- Three ready sets, and a page for every car with an example set and the parts that fit
- Catalogue of 19 parts in 8 types, with filters that start from the car, search, comparison tables and a fitment table for each part
- Six guides, among them a wheel offset calculator with a drawing to scale
- Cart and checkout with full validation in the browser and a clear note that the order is not sent
- English and Polish with the same page behind the language switch
- Light and dark theme, an accessibility panel, web app manifest and service worker

## Tech stack

From [`package.json`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | Next.js 16 (App Router, `output: 'export'`), React 19 |
| Language and styles | TypeScript 5 in strict mode, Tailwind CSS 4 with `@tailwindcss/postcss` |
| Checks | ESLint 9 with `eslint-config-next`, Prettier 3, the test runner of Node.js |
| Photos | `sharp` |
| Accessibility audit, installed only for the audit | axe-core with Playwright |
| Container | Docker with nginx (`.tools/docker/`) |
| Hosting | GitHub Actions and GitHub Pages |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Configurator]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: [MIT](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/LICENSE). The Saira font has its own licence in [`src/fonts/OFL.txt`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/fonts/OFL.txt), and the photos are credited in [`public/images/CREDITS.md`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/public/images/CREDITS.md).

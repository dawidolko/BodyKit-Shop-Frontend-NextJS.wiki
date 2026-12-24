# Configurator

A set is a small object: a car, a colour and one version of a part for each place on the car.

```ts
{ car: 'toyota-gr86', paint: 'red', parts: { front: 'tla-v2', rear: 'gtw-v1' } }
```

The rules are in [`src/lib/configurator.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/configurator.ts) as plain data and functions. The configurator, the ready sets, the car pages, the guides and the tests share them.

## Cars

| Car | Shape |
| --- | --- |
| Toyota GR86, Subaru BRZ ZD8, BMW 4 Series G22 | Coupe |
| BMW 3 Series G20, Audi A4 B9, Mercedes C-Class W205 | Saloon |
| Audi A3 8V/8Y, Volkswagen Golf VII/VIII | Hatchback |

The drawing shows the shape of the body, not one exact model.

## Places on the car

Each place takes one part:

| Tab | Places |
| --- | --- |
| Front | `front`, `canards` |
| Side | `side`, `arches`, `mirrors` |
| Rear | `rear`, `diffuser`, `exhaust` |
| Wheels | `wheels`, `ride` |

16 of the 19 parts can be drawn. The other three stay out of the configurator: wheel spacers and door sills, which cannot be seen on the drawing, and a bonnet that fits none of the eight cars.

## What fits

1. Every part in `products.ts` lists the makes, models and years it fits.
2. `fitsCar()` compares that list with the car. Wheels are listed by bolt pattern, so for them the make decides. A hatchback never gets the GT wing, because the wing stands on a boot lid.
3. `optionsFor(car, slot)` returns the parts that one place can take.
4. `cleanParts()` drops parts that are unknown, sold out or do not fit. Every set from outside goes through it: from an address, from storage or from another car.

When the visitor changes the car, `moveToCar()` keeps what fits and replaces the rest with a part for the same place, if there is one.

## Price

Prices are whole numbers of grosz. A part costs its base price plus the surcharge of its version, and a set costs the sum of its parts. There is no discount for a set.

The Carbon Touch set as an example:

| Place | Part | Price |
| --- | --- | --- |
| Front | Street GT splitter in gloss carbon, 749 + 890 | 1639 PLN |
| Diffuser | `vortex-carbon-diffuser` | 2199 PLN |
| Exhaust | `carbon-101-exhaust-tips` | 799 PLN |
| Mirrors | `carbon-mirror-caps` | 1499 PLN |
| | **Set** | **6136 PLN** |

All prices are invented.

## Address

```text
https://bodykit.dawidolko.pl/en/configurator/?car=toyota-gr86&paint=red&parts=tla-v2.afn-v1.wbf-v2.gtw-v1.rs1-v1
```

`parts` holds the ids of the versions, joined with dots. `buildToQuery()` writes the address and `buildFromQuery()` reads it. A set in the address wins over the one saved in the browser; without both, the visitor sees the default set.

## Drawing

- [`shapes.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/components/car/shapes.ts) holds the lines of the three bodies.
- [`Car.tsx`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/components/car/Car.tsx) draws the body and lays the parts on it as SVG. It has no state, so the browser and the build draw the same picture.
- Lower suspension is drawn to scale: 35 mm for the springs and 50 mm for the coilovers.
- [`views.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/views.ts) names the close-ups, such as `nose`, `tail` and `wheel`.

Pages that only show a car use [`CarPicture`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/components/car/CarPicture.tsx), which loads a file such as `/drawings/toyota-gr86_yellow_gtw-v1_tail.svg`. The build writes a file for every drawing listed by `allDrawings()` in `src/lib/drawings.ts`.

## Add a part

1. Add it to [`src/lib/products.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/products.ts) with texts in both languages, versions, fitment and pictures.
2. If it can be seen on a car, give it a place in `slotOfProduct` in `configurator.ts` and draw it in `Car.tsx`.
3. If no photo shows it, write `drawn` in its list of pictures and add a scene in [`src/lib/covers.ts`](https://github.com/dawidolko/BodyKit-Shop-Frontend-NextJS/blob/main/src/lib/covers.ts).
4. Take its share pictures with `npm run images:render og` (see [[Getting Started|Getting-Started]]).
5. Run `npm run verify`.

## Add a car

1. Add it to `cars` in `configurator.ts`. `fitmentName` is the text looked for in the fitment lists.
2. Add the model to the `fitment` of the parts that fit it in `products.ts`.
3. For a new body shape, add its lines to `shapes.ts`.
4. Take the share pictures and run `npm run verify`.

The tests check that every car has parts in at least three tabs and that ready sets hold only parts that fit and are in stock. The number and the names of the cars are also written in `src/i18n/dictionaries`, `public/llms.txt` and the README.

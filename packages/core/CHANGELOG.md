# @pixid/core

## 2.0.1

### Patch Changes

- cb7c577: The README uses `foobar` as its example seed: the second example icon, and the `npx @pixid/cli foobar` call in its caption. The icons each seed produces are unchanged.

## 2.0.0

### Major Changes

- 00c89bd: Build with TypeScript 7.0.2. The API is unchanged, and every published file is
  byte-identical to the previous release.

## 1.1.6

### Patch Changes

- 2cafc50: `@pixid/core`: `toPngDataURL` encodes with the built-in `btoa`. The output is unchanged.

  `@pixid/cli`: arguments are parsed by commander, bundled into the package, so nothing new is installed. Flags and written files are unchanged. What differs: the `--help` layout, the wording of parser errors (unknown flag, missing value), and a positional that starts with a dash and a digit, such as `-1`, is now a seed instead of an unknown flag.

## 1.1.5

### Patch Changes

- a28f327: Remove the `thilllon` example icon and the Packages table from the README.

## 1.1.4

### Patch Changes

- 222189a: README: the License section is removed; the license badge and the `LICENSE` file remain.

## 1.1.3

### Patch Changes

- fec5ff4: README: the package table lists core, cli, canvas, react, vue.

## 1.1.2

### Patch Changes

- d6fcffe: README: the package table no longer has an Install column.

## 1.1.1

### Patch Changes

- ac0600f: README: each package's npm page is now one short shared page that links to the pixid README on GitHub, where all documentation lives. The example icons have a caption that names their seeds.

## 1.1.0

### Minor Changes

- a091fba: Documentation only; the published code is unchanged. Each package README now links to the top of the pixid README instead of a section that pointed back at it, the React and Vue examples use a plain seed, and the CLI README splits its flags from its programmatic API.

## 1.0.0

### Major Changes

- 11ee642: 1.0.0: the first stable release. The API is unchanged from each package's latest 0.2.x release except for the two breaking changes below.

  - Node.js 22 or later is required (`engines.node` is `>=22`). It was `>=18`, and `>=18.3.0` for `@pixid/cli`. Browser builds are unaffected: the published JavaScript still targets ES2022 and is the same code as in the latest 0.2.x releases, apart from the version string that `@pixid/cli` embeds.
  - `toPng` in `@pixid/core` is typed as returning `Uint8Array<ArrayBuffer>` instead of `Uint8Array`. The bytes are the same. The result now goes straight into `new Blob([png])` or `new Response(png)` without an `as Uint8Array<ArrayBuffer>` cast, which the DOM types in TypeScript 5.9 and later required. Reading the new declaration needs TypeScript 5.7 or later; on older versions, enable `skipLibCheck`.

  Within 1.x, the same input always produces the same output: `createIcon` returns the same grid and colors, and `toSvg`, `toSvgDataURL`, `toPng` and `toPngDataURL` return the same bytes. Changing any of them requires a new major version. The markup that the React and Vue components render is not covered by this promise.

## 0.2.2

### Patch Changes

- ee2baa7: Add the SVG and PNG renderers that used to live in `@pixid/svg` and `@pixid/png`: `toSvg`, `toSvgDataURL`, `toPng` and `toPngDataURL`. Each takes the icon data from `createIcon()` and an optional scale, and produces exactly the bytes the old packages did:

  ```ts
  import { createIcon, toPng, toSvg } from '@pixid/core';

  const icon = createIcon({ seed: 'foobar' });
  toSvg(icon); // was toSvg({ seed: 'foobar' }) from @pixid/svg
  toPng(icon, 16); // was toPng({ seed: 'foobar', scale: 16 }) from @pixid/png
  ```

  `toSvgDataURL(options)` and `toPngDataURL(options)` become `toSvgDataURL(createIcon(options), scale)` and `toPngDataURL(createIcon(options), scale)`, and `iconToSvg` and `iconToPng` are the new `toSvg` and `toPng`. Passing options instead of icon data throws a `TypeError` that names the new form. `@pixid/svg` and `@pixid/png` are discontinued. A bundle that imports only `createIcon` does not grow, and one that uses only `toSvg` leaves the PNG encoder out; the input check adds under 0.1 kB to each renderer.

## 0.2.1

### Patch Changes

- 88ba607: The npm README now lists `@pixid/vue` among the renderers that draw the icons
  `@pixid/core` computes.

## 0.2.0

### Minor Changes

- 1e0301a: Colors now match ethereum-blockies-base64 exactly, and with it MetaMask
  Mobile's Blockies, which is a port of it. The hue is drawn in whole degrees, as
  in the original ethereum-blockies. Before, it kept its fraction, so most seeds
  got colors a few RGB steps off (up to 4 per channel): 29 of 3,507 test seeds
  matched ethereum-blockies-base64 before, and all of them match now.

  Grids are unchanged, but the colors, and so the rendered SVG, PNG, canvas, and
  React output, change for almost every seed. Re-render any icons you stored or
  cached if they must match what new versions produce.

  The original ethereum-blockies lets the browser convert CSS `hsl()` strings,
  which can round one step differently on rare seeds, and MetaMask's browser
  extension uses `blo`, which drops the fractions of saturation and lightness, so
  colors from those two can still differ slightly.

### Patch Changes

- 08f10d4: `createIcon` no longer renders non-string and empty seeds as a solid black
  icon:

  - A number or bigint seed, such as a numeric user id passed from JavaScript, is
    converted with `String()`, so `seed: 42` gives the same icon as `seed: '42'`
    and `IconData.seed` is `'42'`. Every numeric seed used to produce the same
    all-black icon, with the number echoed back on `IconData.seed`.
  - An empty seed (`''`) now counts as omitted, as it does in ethereum-blockies:
    `createIcon` generates a random seed and returns it on `IconData.seed`. It
    used to produce a solid black square.
  - Any other non-string seed, such as a boolean or an object, throws a
    `TypeError`. `undefined` and `null` still mean no seed.

  This seed handling does not affect non-empty string seeds. The renderers all
  call `createIcon`, so it applies to `@pixid/svg`, `@pixid/png`,
  `@pixid/canvas`, and `@pixid/react` too.

- 67db275: Built with tsdown 0.23. The type declarations (`dist/index.d.ts` and
  `dist/index.d.cts`) now mark each declaration with an inline `export` instead of
  a trailing export list. The exported names and types are the same, and the
  JavaScript output is byte-identical.
- 86993a5: Rebuilt with tsdown instead of tsup. The rebuild itself changes neither the API
  nor the output for any given options.

  - The CommonJS build is smaller. Measured on the 0.1.1 source, `dist/index.cjs`
    shrinks by 16–40% (for `@pixid/core`, from 2620 to 2166 bytes), and the
    `@pixid/canvas` IIFE build from 3036 to 2626 bytes. The ESM build, which
    bundlers use, stays within 1%. The new validation code in this release adds
    a little back.
  - The CommonJS entry no longer sets `__esModule`. `require()` returns the same
    named exports as before; only code that inspects the flag itself can tell,
    since none of these packages has a default export.
  - TypeScript projects that compile to CommonJS now get CommonJS type
    declarations (`dist/index.d.cts`). 0.1.1 gave them the ESM declarations, so
    under `"module": "node16"` every import of these packages failed with TS1479.
  - `<package>/package.json` is exported, so tools can resolve it.
  - The npm page now shows a README with install instructions and an example.

## 0.1.1

### Patch Changes

- Ship minified builds.

  The 0.1.0 tarballs for `@pixid/core`, `@pixid/svg`, `@pixid/png`,
  `@pixid/canvas`, and `@pixid/react` were published before `minify: true` was
  added to the tsup configs, so their `dist` output shipped unminified. This
  release republishes every package with minified ESM, CJS, and IIFE bundles. No
  API changes.

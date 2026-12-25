# @pixid/cli

## 2.0.1

### Patch Changes

- cb7c577: `pixid --help` uses `foobar` as the seed in its examples.
- cb7c577: The README uses `foobar` as its example seed: the second example icon, and the `npx @pixid/cli foobar` call in its caption. The icons each seed produces are unchanged.
- Updated dependencies [cb7c577]
  - @pixid/core@2.0.1

## 2.0.0

### Major Changes

- 00c89bd: Build with TypeScript 7.0.2. The API is unchanged, and every published file is
  byte-identical to the previous release.

### Patch Changes

- Updated dependencies [00c89bd]
  - @pixid/core@2.0.0

## 1.2.1

### Patch Changes

- 2fb9e44: Parse arguments with `node:util` `parseArgs` again, as in 1.1.5; commander is no longer bundled. `--help` output, parser error wording, and the rejection of `-1` are back to what they were.

## 1.2.0

### Minor Changes

- 2cafc50: `@pixid/core`: `toPngDataURL` encodes with the built-in `btoa`. The output is unchanged.

  `@pixid/cli`: arguments are parsed by commander, bundled into the package, so nothing new is installed. Flags and written files are unchanged. What differs: the `--help` layout, the wording of parser errors (unknown flag, missing value), and a positional that starts with a dash and a digit, such as `-1`, is now a seed instead of an unknown flag.

### Patch Changes

- Updated dependencies [2cafc50]
  - @pixid/core@1.1.6

## 1.1.5

### Patch Changes

- a28f327: Remove the `thilllon` example icon and the Packages table from the README.
- Updated dependencies [a28f327]
  - @pixid/core@1.1.5

## 1.1.4

### Patch Changes

- 222189a: README: the License section is removed; the license badge and the `LICENSE` file remain.
- Updated dependencies [222189a]
  - @pixid/core@1.1.4

## 1.1.3

### Patch Changes

- fec5ff4: README: the package table lists core, cli, canvas, react, vue.
- Updated dependencies [fec5ff4]
  - @pixid/core@1.1.3

## 1.1.2

### Patch Changes

- d6fcffe: README: the package table no longer has an Install column.
- Updated dependencies [d6fcffe]
  - @pixid/core@1.1.2

## 1.1.1

### Patch Changes

- ac0600f: README: each package's npm page is now one short shared page that links to the pixid README on GitHub, where all documentation lives. The example icons have a caption that names their seeds.
- Updated dependencies [ac0600f]
  - @pixid/core@1.1.1

## 1.1.0

### Minor Changes

- a091fba: Documentation only; the published code is unchanged. Each package README now links to the top of the pixid README instead of a section that pointed back at it, the React and Vue examples use a plain seed, and the CLI README splits its flags from its programmatic API.

### Patch Changes

- Updated dependencies [a091fba]
  - @pixid/core@1.1.0

## 1.0.0

### Major Changes

- 11ee642: 1.0.0: the first stable release. The API is unchanged from each package's latest 0.2.x release except for the two breaking changes below.

  - Node.js 22 or later is required (`engines.node` is `>=22`). It was `>=18`, and `>=18.3.0` for `@pixid/cli`. Browser builds are unaffected: the published JavaScript still targets ES2022 and is the same code as in the latest 0.2.x releases, apart from the version string that `@pixid/cli` embeds.
  - `toPng` in `@pixid/core` is typed as returning `Uint8Array<ArrayBuffer>` instead of `Uint8Array`. The bytes are the same. The result now goes straight into `new Blob([png])` or `new Response(png)` without an `as Uint8Array<ArrayBuffer>` cast, which the DOM types in TypeScript 5.9 and later required. Reading the new declaration needs TypeScript 5.7 or later; on older versions, enable `skipLibCheck`.

  Within 1.x, the same input always produces the same output: `createIcon` returns the same grid and colors, and `toSvg`, `toSvgDataURL`, `toPng` and `toPngDataURL` return the same bytes. Changing any of them requires a new major version. The markup that the React and Vue components render is not covered by this promise.

### Patch Changes

- Updated dependencies [11ee642]
  - @pixid/core@1.0.0

## 0.2.2

### Patch Changes

- ee2baa7: Depend on `@pixid/core` alone, which now renders SVG and PNG itself. A cold `npx @pixid/cli` downloads two packages instead of four. Output is unchanged.
- Updated dependencies [ee2baa7]
  - @pixid/core@0.2.2

## 0.2.1

### Patch Changes

- 0fb8f55: - `@pixid/cli/run` now ships type declarations and a CommonJS build. It used
  to be a bare path to the ESM bin, so `require('@pixid/cli/run')` failed with
  `ERR_REQUIRE_ESM` and TypeScript found no types for it under any module
  resolution. `import` still resolves to the same file `bin` points at.
  - The rendered image is capped at 4096 pixels per side, so `--size` times
    `--scale` may not exceed 4096. `pixid --scale 100000` now exits 1 with a
    message instead of spending minutes allocating a 640-billion-pixel image.
    The library functions are unchanged and still take any size.
- Updated dependencies [0fb8f55]
  - @pixid/png@0.2.1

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

- 6565a18: `pixid --help` examples now use `npx @pixid/cli`. They used to show `npx pixid`,
  which fails unless `@pixid/cli` is already installed, because there is no
  unscoped `pixid` package on npm.
- 86993a5: Writing the output file no longer crashes with a stack trace:

  - `--out` creates missing parent directories, so
    `npx @pixid/cli foobar --out avatars/foobar.svg` works without an `avatars/`
    directory. It used to die with an uncaught `ENOENT`.
  - A file that cannot be written (`--out` names a directory, a permission is
    missing, a name is too long) is reported as `pixid: <message>` with exit
    code 1, the same way as invalid input.
  - An empty seed (`--seed ''` or `''` as the positional) counts as no seed: the
    CLI generates a UUID and names the file after it. It used to write the icon
    for `''` to a hidden file named `.png`.
  - The default filename keeps at most the first 100 characters of the sanitized
    seed, so long seeds no longer fail with `ENAMETOOLONG`. The icon still uses
    the whole seed, and an explicit `--out` is never shortened.

  `engines.node` is now `>=18.3.0`, the first Node 18 release with
  `util.parseArgs`, which the CLI needs.

  Also rebuilt with tsdown instead of tsup, with the same programmatic API
  (`runCli`, `version`, `@pixid/cli/run`). The CommonJS entry no longer sets
  `__esModule`, TypeScript projects that compile to CommonJS now get CommonJS
  type declarations (`dist/index.d.cts`) instead of the ESM ones, and the npm
  page now shows a README.

- 67db275: Built with tsdown 0.23. The type declarations (`dist/index.d.ts` and
  `dist/index.d.cts`) now mark each declaration with an inline `export` instead of
  a trailing export list. The exported names and types are the same, and the
  JavaScript output is byte-identical.
- Updated dependencies [1e0301a]
- Updated dependencies [08f10d4]
- Updated dependencies [67db275]
- Updated dependencies [86993a5]
  - @pixid/svg@0.2.0
  - @pixid/png@0.2.0

## 0.1.1

### Patch Changes

- Ship minified builds.

  The 0.1.0 tarballs for `@pixid/core`, `@pixid/svg`, `@pixid/png`,
  `@pixid/canvas`, and `@pixid/react` were published before `minify: true` was
  added to the tsup configs, so their `dist` output shipped unminified. This
  release republishes every package with minified ESM, CJS, and IIFE bundles. No
  API changes.

- Updated dependencies
  - @pixid/png@0.1.1
  - @pixid/svg@0.1.1

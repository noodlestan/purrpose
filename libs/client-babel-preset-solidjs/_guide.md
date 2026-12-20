# Client Babel Preset Solidjs

The `@purrpose/client-babel-preset-solidjs` package provides SolidJS JSX transform preset for `@purrpose/client-babel`, providing the `solidPreset` Babel preset for `babel-plugin-jsx-dom-expressions` configured with `moduleName` `solid-js/web`, SolidJS built-ins, `contextToCustomElements`, `wrapConditionals`, `generate: 'dom'`, and a `solid-js/web` scope `require`.

## Recommended Reading

Agents SHOULD scan these files for definitions and resource locations when faced with uncertainty or ambiguity that may result from missing resources.

- `_guide.md` — this file: package overview, layout, and operating instructions.
- `README.md` — package readme.

## Package Layout

```
_guide.md           — this file
src/                — source code
```

## Conventions

This package follows strict conventions.

::READ `../../_guide.md` for repository-wide conventions.

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Verifying Step

**Instructions:**

Run from this package directory:

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run test # to run all tests
npm run build # to produce a full build
```

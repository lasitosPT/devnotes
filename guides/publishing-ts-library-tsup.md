# Publishing a dual ESM + CJS + types TypeScript library with tsup

Shipping a library that works for both `import` and `require`, with type declarations, in a few lines.

## tsup config

```ts
import { defineConfig } from 'tsup'

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm', 'cjs'],
  dts: true,
  clean: true,
  sourcemap: true,
})
```

## package.json exports

```json
{
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  },
  "files": ["dist", "README.md", "LICENSE"],
  "sideEffects": false,
  "scripts": { "build": "tsup", "prepublishOnly": "npm run build" }
}
```

`files` keeps the published tarball to `dist` + docs; `prepublishOnly` guarantees a fresh build on
every publish.

## Gotchas

- **TypeScript 6 breaks tsup's `dts` build.** TS 6 promoted the deprecated `baseUrl` option to an
  error (`TS5101`), and tsup's declaration step trips on it. Pin `typescript@5.9` until the toolchain
  catches up — everything else builds fine.
- **Shipping a CLI too?** Put `#!/usr/bin/env node` at the top of your `bin` entry's source file —
  esbuild/tsup preserves the shebang for that entry. Point `"bin"` at the built `.js`.
- **Don't commit `dist`.** Gitignore it; it's rebuilt by `prepublishOnly` on publish and in CI.
- **Check before you publish.** `npm publish --dry-run` prints exactly what will ship. Confirm the
  name is free with `npm view <name>` — if it's taken, scope it as `@you/name` and add
  `"publishConfig": { "access": "public" }`.

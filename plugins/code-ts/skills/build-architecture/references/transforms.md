# Compilation and source maps

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Source maps

| Target            | webpack `devtool`                                | Vite                                                                 |
| ----------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| Development       | `eval-cheap-module-source-map`                   | Each module served with its map; CSS maps through `css.devSourcemap` |
| Production client | `hidden-source-map`                              | `build.sourcemap: "hidden"`                                          |
| Server            | `source-map`, run by `node --enable-source-maps` | `build.sourcemap: true` in the server build                          |

- **Development trades exactness for speed.** `eval-cheap-module-source-map` maps each line to the
  original source, skips columns, and rebuilds fastest. `eval` needs `'unsafe-eval'` in the page's
  Content Security Policy, so that grant belongs to the development policy alone; a dev server that
  serves the production policy uses `cheap-module-source-map` instead. Vite serves each module with
  its own map and evaluates nothing.
- **Production maps exist, unlinked and unserved.** `hidden-source-map` writes them without the
  `sourceMappingURL` comment; the release uploads them to the error tracker and publishes without
  them ([§ Serving and deploying](web-deployment.md#serving-and-deploying)). `source-map` links
  every script to a public map, and `false` leaves production stack traces unreadable; a build too
  large to map on its host is built in CI instead.
- **The server maps its own stack traces.** Its bundle and map sit in `dist/server`, which is never
  served, and `node --enable-source-maps` turns a logged stack trace back into source lines.

## Transpile and minify

- **An app transpiles, and only that.** Nothing imports an app's types, so the bundler strips them
  with swc (`swc-loader`) and never runs the type checker; the check is its own step (`SKILL.md` §
  Build). A library that publishes types emits its declarations with `tsc --emitDeclarationOnly`,
  apart from bundling; in a workspace that consumes packages as source, nothing emits them.
- **Targets come from the browserslist.** swc's `env.targets` follows it; a fixed
  `jsc.target: "es6"` rewrites `async`/`await` into generator helpers and optional chaining into
  ternaries in every module, bigger and slower for browsers that run both natively. `env` and
  `jsc.target` exclude each other.
- **swc's options live in one place**: the rule with `swcrc: false`, or one `.swcrc`. Both at once
  merge silently. A Wasm plugin in `jsc.experimental.plugins` runs on every file, so only a used one
  stays (a loadable-components plugin in an app that uses `React.lazy` only costs build time).
- **`node_modules` is not transpiled**; a dependency that ships syntax the targets cannot run is the
  exception, included by name.
- **swc minifies too**: `TerserPlugin.swcMinify` with `extractComments: false`, since
  terser-webpack-plugin 5.6 passes that field to `@swc/core`, which rejects it.
- **Rspack is the cheapest large speed-up for an existing webpack config**: it reads the same config
  and has swc built in. Vite 8 transpiles with Oxc and needs `@vitejs/plugin-react-swc` only for an
  SWC plugin; a Babel plugin in `@vitejs/plugin-react` brings Babel's cost back.

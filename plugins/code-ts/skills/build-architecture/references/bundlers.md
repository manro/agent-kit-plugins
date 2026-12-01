# Bundlers

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [What each bundler gives](#what-each-bundler-gives)
- [webpack 5 config](#webpack-5-config)
- [Vite 8 config](#vite-8-config)
- [Dev loop](#dev-loop)

How the rules of `SKILL.md` § Every build, § First load, and § Browser assets look in code, for
webpack 5 and Vite 8. The app code is the same under both; only the config and the page differ.
Before Vite 8, `build.rolldownOptions` was `build.rollupOptions` and chunk groups were
`output.manualChunks`. Imports in the examples use an alias per layer (`#base/`, `#core/`,
`#skeleton/`); a repository writes them with its own.

## What each bundler gives

| Rule                        | webpack 5                                                    | Vite 8                                                              |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------- |
| Shell and app share modules | `dependOn` and `runtimeChunk: "single"`                      | Two entries in `build.rolldownOptions.input`: shared by default     |
| Shell JSX for Preact        | A `babel-loader` rule scoped to the shell folder             | `@jsxImportSource preact` per shell file; React plugin `exclude`    |
| Lazy pages, shared code     | `import()`; `splitChunks` shares                             | `import()`; shared and preloaded by default                         |
| A hand-made chunk group     | `optimization.splitChunks.cacheGroups`                       | `build.rolldownOptions.output.codeSplitting.groups`                 |
| Content-hashed names        | `[name].[contenthash:8]` in every output and asset file name | `[name].[hash]` on entries, chunks, and assets (default `-`)        |
| HTML that names the assets  | `html-webpack-plugin` injects them into a template           | Vite writes them into `index.html`; a server reads `build.manifest` |
| CSS per chunk               | `mini-css-extract-plugin`, `css-minimizer-webpack-plugin`    | Default (`build.cssCodeSplit`)                                      |
| A worker, classic           | `new Worker(new URL(…, import.meta.url))`                    | The same                                                            |
| A module worker             | The same, with `output.module`                               | The same, with `worker.format: "es"`                                |
| Build constants             | `DefinePlugin`                                               | `define`                                                            |
| Private source maps         | `devtool: "hidden-source-map"`                               | `build.sourcemap: "hidden"`                                         |
| Precompressed assets        | `compression-webpack-plugin`, or the release-step script     | The release-step script (`scripts/compress-assets.mjs`)             |
| Transpile                   | `swc-loader`: types stripped, targets from browserslist      | Built in (Oxc); `build.target`                                      |
| Type check                  | A forked checker beside the dev server; `tsc --noEmit` in CI | `tsc --noEmit`                                                      |
| Minify                      | `TerserPlugin.swcMinify`, `css-minimizer-webpack-plugin`     | Default                                                             |
| SVG as a component          | `@svgr/webpack` on `?react`                                  | `vite-plugin-svgr` on `?react`                                      |
| One React copy              | `resolve.alias`                                              | `resolve.dedupe`                                                    |
| Rebuild cache               | `cache: { type: "filesystem" }`                              | Prebundled dependencies, by default                                 |
| A budget that fails a build | `performance.hints: "error"`, plus the measuring script      | The measuring script (`chunkSizeWarningLimit` only warns)           |
| A chunk gone after a deploy | `import()` rejects with a `ChunkLoadError`                   | `import()` rejects with the browser's module-load error             |
| Layers and targets          | `merge()` per target; an exported array; `--config-name`     | `mergeConfig` per `--mode`; the server in its own config file       |
| Parts                       | Rule factories scoped once, made per mode                    | Plugin factories                                                    |
| Files by kind               | `generator.filename` per asset rule                          | An `assetFileNames` function                                        |
| No data URLs                | `asset/resource`                                             | `assetsInlineLimit: 0`                                              |
| Public files                | `copy-webpack-plugin`                                        | `publicDir`                                                         |
| Release id and file         | `DefinePlugin` and a `processAssets` plugin                  | `define` and `generateBundle` in one plugin                         |
| Library runtime files       | `createRuleLibraryRuntime`, an asset rule                    | `createLibraryRuntimePlugin`, a `load` hook                         |
| Server build                | A `target: "node"` config in the array, ES module output     | `build.ssr` in its own config, `publicDir: false`                   |
| What the build emitted      | `webpack --json` stats                                       | `.vite/manifest.json` and the emitted files                         |

## webpack 5 config

A fragment: the app's own TypeScript and CSS loaders and its asset rules sit beside it.

```js
// webpack.config.js
import path from "node:path";

import HtmlWebpackPlugin from "html-webpack-plugin";

export default {
  mode: "production",
  entry: {
    shell: "./src/skeleton/index-shell.ts",
    app: { import: "./src/index.ts", dependOn: "shell" }
  },
  output: {
    filename: "scripts/[name].[contenthash:8].js",
    chunkFilename: "scripts/[name].[contenthash:8].js"
  },
  resolve: { extensions: [".ts", ".tsx", "..."] },
  devtool: "hidden-source-map",
  optimization: {
    runtimeChunk: "single",
    splitChunks: {
      chunks: "all",
      cacheGroups: {
        shell: {
          test: /[\\/](src[\\/]skeleton|node_modules[\\/]preact)[\\/]/,
          name: "shell",
          chunks: "initial",
          enforce: true
        }
      }
    }
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        include: path.resolve("src/skeleton"),
        use: {
          loader: "babel-loader",
          options: {
            babelrc: false,
            configFile: false,
            presets: ["@babel/preset-typescript"],
            plugins: [
              [
                "@babel/plugin-transform-react-jsx",
                { runtime: "automatic", importSource: "preact" }
              ]
            ]
          }
        }
      }
    ]
  },
  plugins: [new HtmlWebpackPlugin({ template: "./src/index.html" })]
};
```

- `dependOn` keeps the shell's modules out of the app's chunks, and the single runtime gives both
  entries one instance of each module, so the app imports the shell's modules.
- The `shell` cache group keeps the shell folder and Preact in the shell chunk when chunk splitting
  would otherwise move them.
- The app's own TypeScript rule excludes `src/skeleton`; `babelrc: false` and `configFile: false`
  keep the project's Babel config from adding the app's transforms to the shell.

## Vite 8 config

```ts
// vite.config.ts
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react({ exclude: [/[\\/]node_modules[\\/]/, /[\\/]src[\\/]skeleton[\\/]/] })],
  build: {
    manifest: true,
    sourcemap: "hidden",
    rolldownOptions: {
      input: { shell: "src/skeleton/index-shell.ts", app: "src/index.ts" }
    }
  }
});
```

- Two inputs in one build make two entries that import the same emitted file for a module they
  share. From Vite 8.2 the top-level `input` option says the same and also reaches the dev server.
- Each shell file starts with `/** @jsxImportSource preact */`, which picks Preact's JSX for that
  file; the React plugin's `exclude` keeps Fast Refresh out of the shell.
- The first entry imports `vite/modulepreload-polyfill` when the browser target lacks module
  preload.
- The dev server serves source modules one by one, so the chunk layout is checked on a production
  build, never in dev.
- When the bootstrap's own imports are small, one `index.html` with both module scripts is enough:
  Vite bundles the two into one entry, and the app still loads behind the bootstrap's `import()`.

## Dev loop

- **The filesystem cache** (`cache: { type: "filesystem" }`, the config in `buildDependencies`)
  makes a restart reuse the last build; Vite keeps its prebundled dependencies.
- **`eval-cheap-module-source-map`** in development: fast rebuilds, lines mapped. It needs
  `'unsafe-eval'`, which only the development policy grants; a dev server that serves the production
  policy uses `cheap-module-source-map` ([§ Source maps](transforms.md#source-maps)).
- **React Refresh**: swc's `refresh` in development, `@pmmmwh/react-refresh-webpack-plugin`, and
  `devServer.hot`; under Vite the React plugin does it.
- **The type checker runs beside the dev server without blocking** (`fork-ts-checker-webpack-plugin`
  with `async: true`) and blocks in CI (`tsc --noEmit`).
- **One copy of React.** In a workspace, `resolve.alias` points `react` and `react-dom` at the app's
  copy (`resolve.dedupe` under Vite): a second copy breaks hooks and ships twice.
- **The dev server mounts the app's own server** (`setupMiddlewares`, or Vite's middleware mode):
  its headers, its API proxy, and its static rules are the ones production runs.
- **The watcher ignores build output and caches**, so a build never triggers another.

# Web workers and WebAssembly

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Library workers and Wasm

A library that runs a worker or WebAssembly needs URLs for files the bundler never imports as code.
Each URL is either one the app hands over, or one the library builds itself from a relative name.

- **A file the app hands over** is imported with `?url` and emitted as a hashed asset (the Wasm core
  below). The import reads the same under webpack and Vite.
- **Files a library loads by its own relative names** (a worker that imports `./const.js`) keep
  their names, side by side, in `vendor/<package>@<version>/`
  ([`createRuleLibraryRuntime`](webpack-production.md#webpack-parts) in `webpack.parts.ts`). The
  relative imports resolve, and an upgrade gets a new folder, so the folder is cached for good. Each
  sibling the worker imports is imported once with `?url`, so it ships.
- **The minifier skips `vendor/`**: those are ES modules a script minifier would misread, and the
  library built them. Parsing every file as a module instead changes how the app's own chunks parse.
- **A library's computed `import()` warning is silenced for that library alone** (`ignoreWarnings`
  with its module path), never with a switch for every module.
- **The page's Content Security Policy names what runs**: compiling WebAssembly needs
  `'wasm-unsafe-eval'` in `script-src`, never `'unsafe-eval'`, and a module worker from the page's
  origin needs `worker-src 'self'`.
- **The library itself loads lazily** with the feature that uses it
  ([§ Heavy libraries](web-chunks.md#heavy-libraries)).
- **Under Vite the same `?url` imports work**:
  [`createLibraryRuntimePlugin`](vite-production.md#vite-parts) in `vite.parts.ts` emits those files
  with their names in the versioned folder, where Vite's own `?url` would hash them, and development
  serves them from the package folder, where the names already hold. `optimizeDeps.exclude` keeps
  the library out of dependency prebundling.

```ts
// The library's worker imports `./const.js` at run time: both ship, names kept, side by side.
import "wasm-engine/dist/esm/const.js?url";
import workerUrl from "wasm-engine/dist/esm/worker.js?url";
// The core is handed over by URL, so it is hashed like any asset.
import coreWasmUrl from "wasm-engine/core/core.wasm?url";

export default { coreWasmUrl, workerUrl };
```

```ts
// src/core/media/media-engine.ts
import engineFiles from "#web/core/media/engine-files.ts";

/** Starts the engine the first time a view needs it: the library loads with it, not before. */
async function startEngine(): Promise<{ terminate(): void }> {
  const { createEngine } = await import("wasm-engine");

  return createEngine(engineFiles);
}

export default { startEngine };
```

## Workers

When a worker is worth it and how its owner drives it: `runtime-architecture` § Work off the main
thread.

```ts
const createTimerWorker = (): Worker => new Worker(new URL("./timer.worker.ts", import.meta.url));
```

Both bundlers build the worker as its own graph and name it by its hash, as a classic worker by
default. A module worker (`{ type: "module" }`) also needs module output: `output.module` in
webpack, which otherwise drops the type, or `worker.format: "es"` in Vite. A worklet, which
`addModule()` loads by URL, is built as its own ES module entry; webpack 5.109 and later also parse
`addModule(new URL(…))`.

---
name: build-architecture
description: >-
  Build standard for browser, server, and server-rendered apps on webpack or Vite: one graph per
  runtime, layered configs, type-stripping transpiles, private source maps, streaming and hydration,
  a first-paint shell, hashed assets, and release detection. Use when writing or reviewing a build.
---

# Build Architecture

Code a bundler builds, for the browser, a server, or both from one source, follows
`code-architecture`; this skill adds how it is built and, in the browser, delivered and kept
current, whatever its UI framework. The example in the files below is a React app and its Node
server on webpack 5 and Vite 8, where the React plugin and the shell's Preact JSX stand for the
repository's own framework: start a build from it, and hold an existing one to it.

## When to use

**MUST** apply when writing, changing, reviewing, or planning a bundled build for the browser, a
server, or both: its bundler config, entries and chunks, transpilation, source maps, first-load
shell, server rendering and hydration, assets, cache headers, or deploy.

## Scope

- A bundler config (`webpack.*.ts`, `vite.config.*`), its entries, and a web app's page template
- Its first-load shell, build scripts, and deploy step
- A server-rendered app's render code, page document, and client manifest reader

## Repository facts

- **Its runtimes**: browser, worker, server, or several, each built as a graph of its own.
- **Its bundler and that bundler's version** (webpack, Vite, or another): it spells every rule
  below.
- **Its UI framework**, when it has one: it names the framework chunk, the shell's small renderer,
  and the dev server's refresh plugin.
- **Its first-load budget**, which each browser build is measured against.
- **Which pages its server renders**, if any, and which of them hold per-request data.
- **Where it deploys** (a CDN, an object store, its own server), which decides who negotiates
  compression.

## Every build

For every runtime a bundler builds: the browser, a worker, a server, or a universal app's client and
server from one source.

- When choosing a bundler or editing the dev build, read [bundlers](references/bundlers.md).
- When setting up webpack, adding a target, or editing its production rules, read
  [webpack-production](references/webpack-production.md).
- When setting up Vite, adding a mode, or editing its production plugins, read
  [vite-production](references/vite-production.md).
- When adding or moving a path the build reads or writes, read
  [bundler-paths](references/bundler-paths.md).
- When changing source maps, transpilation, or minification, read
  [transforms](references/transforms.md).

- **Each runtime builds its own graph.** Browser, worker, and server code are separate graphs. A
  worker is created from `new URL("./<name>.worker.ts", import.meta.url)`, so it gets a hashed URL
  the bundler resolves; what goes in one is `runtime-architecture` § Work off the main thread. Only
  browser assets are published: the server bundle and source maps never sit in the served folder.
- **One build serves every deployment**: its constants and runtime settings follow
  `code-architecture` § Inputs and expensive steps, and every deployment serves its assets under the
  base path the build was made for, or the build uses relative asset URLs.
- **The bundler only strips types.** An app transpiles with swc or the bundler's own transpiler and
  emits no declarations; a browser graph's targets come from the browserslist, never a fixed older
  target that rewrites `async` and `await` in every module. Type checking runs as its own step
  (`tsc --noEmit`, or a checker beside the dev server) and gates the release, so a dev rebuild never
  waits for it.
- **Source maps stay private.** Production maps are emitted without a link in the served files,
  uploaded to the error tracker under the release, and left out of what is published; a build
  without maps leaves production errors unreadable. Development maps favour rebuild speed
  (`eval-cheap-module-source-map`), and the `'unsafe-eval'` they need stays in the development
  Content Security Policy; a dev server that serves the production policy uses
  `cheap-module-source-map`. The server bundle keeps its map and runs with `--enable-source-maps`.
- **A build config reads as layers.** Its paths come first, each named once as `p<What>` (`pRoot`,
  `pSrc`, `pDist`) from the config's own folder through one `createPackagePaths`; rules and plugins
  are factories scoped once (`{ includePathsList }`) and made per mode (`{ isDev }`); a common
  config holds what targets share, each target is `merge(common, { what differs })`, and a variant
  merges the target it extends. The file exports every target as an array of named configs that
  scripts pick by name, the dev server merges the development target in a file of its own, and the
  config files are TypeScript with a tsconfig of their own. Vite says the same with `mergeConfig`
  per `--mode`.

## First load

For a web app; a desktop renderer loads from disk, and its window shows once it holds its state.

A web app downloads before it runs, so its first paint must not wait for its code. It loads in
stages: the bootstrap entry, host setup when a host embeds it, the app entry, the mount, and the
first ready view. The files below spell each rule here and in [§ Browser assets](#browser-assets)
for webpack and for Vite.

- When editing the shell or bootstrap, read [web-first-load](references/web-first-load.md).
- When changing lazy imports, chunk groups, or chunk-load recovery, read
  [web-chunks](references/web-chunks.md).
- When changing when an open page learns of a release or reloads, read
  [web-release-watcher](references/web-release-watcher.md).
- When checking bundle sizes or the first-paint budget, read
  [web-build-measurement](references/web-build-measurement.md).

- **A shell paints before the app's code runs**, and the app hides it when its first view is ready
  or has failed for good. A shell that fits every route is static HTML and CSS in the page template.
  A shell that varies by route, and whose pieces the app reuses as loading fallbacks, is an entry of
  its own on a small renderer compatible with the app's framework (Preact, for React).
- **The shell entry stays small.** It imports only dependency-free leaves: never the app, a model, a
  service, an SDK, or a CSS-in-JS runtime, and nothing that reads host state when it loads. Its JSX
  targets the shell's renderer, and the app shares its modules instead of bundling a second copy;
  the emitted graph shows it.
- **The page paints the shell before the app evaluates.** The template holds the shell's element and
  CSS. A dynamic import orders evaluation but does not promise a paint, so a script shell lets the
  browser paint before the bootstrap goes on, and a cold and a cached load both show the shell.
- **The shell picks its layout from the URL**, before any router exists, through one route-to-shell
  map that the app's fallbacks use too.
- **The app reuses the shell's pieces** as its loading fallbacks, through one bridge that renders
  them into a ref and unmounts them on cleanup (a hook, in React). With the same CSS, the shell, the
  fallback, and the page line up without a jump.
- **The bootstrap entry imports the app after host setup** (`await import("./app/mount-app")`),
  since a module that reads host state when it loads must load after the host is set up.
- **Code arrives with its page.** Each page loads behind `import()`, and so does a heavy library
  (charts, drag and drop, QR codes), through one loader its users share (`useLazyQrCode`, in React).
  Code that only lazy pages use is shared among them, never copied into each and never pulled into
  the first load; the emitted initial and lazy files show where it landed. A hand-made chunk group
  answers a measurement, never a habit, and the emitted files are checked again after it.
- **Nothing drags a heavy library into the first load.** A page's state (its reducers, effects, or
  models) registers when the page mounts, never in the global store at startup, where it imports
  everything the page imports. A component the first views share loads a library only for the case
  that needs it, after checking what the browser does natively (HLS plays natively in Safari).
  Analytics, session replay, and chat widgets load once the first view is idle. A workspace package
  bundled from its `dist/` counts like any library, though no `node_modules` rule catches it.
- **Code one role uses never ships to everyone.** Admin tools and a role's API entry load behind
  `import()` inside the role's lazy pages; a package exposes its role-only part as an entry of its
  own, so its main entry never brings it, and the emitted initial files hold none of it.
- **A chunk that fails to load after a deploy reloads the page once** per tab session, under a
  session flag, so an outage does not loop; offline, or after that reload, the error reaches the
  page's boundary, and any other load error surfaces.
- **An open page learns of a new release.** The build writes one release id into the bundle and,
  from the same value, into `release.json` beside the HTML, revalidated like it. A framework-free
  watcher, started once at bootstrap with its network, page, and timers behind ports, checks the
  file on an interval and whenever the page comes back into view, and announces a newer release
  once. A hidden page then reloads by itself when nothing would be lost (no active leave blocker, no
  upload in flight); a visible one offers the person a refresh.
- **Each build is measured** against the budget the repository names, on what the page loads: the
  assets the shell's paint needs, and those the first ready view needs, each counted once and
  compressed. A build over the budget fails, and a trace of a cold and a cached load of the main
  routes shows when each one paints.

## Server rendering

For a web app whose server renders its pages from the app's own components. React names the APIs
here; another framework's streaming renderer takes their place.

- When adding server rendering, or editing the server's render code, page document, or manifest
  reader, read [server-rendering](references/server-rendering.md).
- When changing hydration or the page data, read
  [§ Hydrating it](references/server-rendering.md#hydrating-it).
- When changing a server-rendered app's dev server, read
  [server-dev-loop](references/server-dev-loop.md).

- **Two builds from one source.** The client build emits the hashed assets and a manifest of each
  entry's files. The server build bundles the same components for Node: its transpile rule reads the
  app's sources as well as its own, and its style imports emit nothing. The server reads the
  manifest once at start and fails without it; the manifest ships with the server, never with the
  published assets.
- **React runs its production build on the server.** A bundled server gets it from the bundler's
  production mode; a server that imports its dependencies at run time, as Vite's does, starts with
  `NODE_ENV=production`.
- **The server writes the document and streams the app into its root.** The head holds the
  manifest's stylesheets and preloads. The markup streams from shell ready
  (`renderToPipeableStream`, in React), where the status is set, and each Suspense boundary follows
  as it resolves. A shell that fails answers 500 with an empty root the client renders into; a load
  that fails reaches the error page. One deadline (about 10 seconds) covers the load and the render,
  and a visitor who leaves aborts both: a load still running reaches the error page, and what is
  still pending renders on the client.
- **The page carries what the server rendered with, once**, as JSON in a
  `<script type="application/json">` after the markup, with `<` escaped. The client hydrates from it
  (`hydrateRoot`), or renders (`createRoot`) when the root is empty, and starts once the document is
  parsed, since its bootstrap script runs `async`.
- **The first client render matches the server's.** It reads no clock, random value, viewport, or
  storage: those come from the page data or from an effect after hydration. Shared code touches no
  browser global when its module loads, and `src/` imports nothing from `server/`, held by the
  linter, so server-only code never reaches a browser chunk. Both roots take the app's reporting
  options, so a mismatch reaches the error tracker; a boundary the server aborted arrives as an
  expected recoverable error.
- **Each response carries its own nonce**, which the Content Security Policy grants for scripts and
  styles and the renderer stamps on every script it writes; no `'unsafe-inline'`.
- **A rendered page is `private, no-cache`**, never stored by a shared cache. A page with no
  per-request data is prerendered at build time with the same render code and served as static HTML.
- **A server-rendered page needs no script shell**: its HTML is the first paint. The shell of
  [§ First load](#first-load) stays for client-rendered routes.
- **The deploy switches the server after the assets**, from the same release, and keeps the earlier
  release's assets while its pages still hydrate.
- **Dev runs the app's own server.** Under Vite, the dev server runs in middleware mode inside it,
  sharing its port for hot updates, and loads the render code per request; under webpack, both
  targets build in watch mode and `node --watch` restarts the server.
- **Measurement adds the server's times**: time to first byte, the shell's arrival, and the stream's
  end, on the main routes.

## Browser assets

For a web app; a desktop renderer loads from disk and skips caching, compression, and the deploy
rules.

- When editing assets, public files, or SVG imports, read [web-assets](references/web-assets.md).
- When bundling a worker or its library’s Wasm files, read [web-workers](references/web-workers.md).
- When changing cache headers, compression, or deployment order, read
  [web-deployment](references/web-deployment.md).

- **Asset names carry their content hash; the HTML is revalidated.** Every emitted script,
  stylesheet, and media file is named by its content hash, and a public one is cached for good
  (`immutable`); the HTML that names them is revalidated on each visit. A deploy publishes the
  assets before the HTML and keeps earlier releases' assets, across several deploys, while open
  pages may still ask for them, under one prefix shared by every release: a prefix per release gives
  every file a new URL and makes returning visitors download unchanged chunks again. Each emitted
  file sits in its kind's folder (`scripts/`, `styles/`, `images/`, `fonts/`, `media/`, `wasm/`),
  asset rules match by type rather than by folder, so a dependency's fonts emit too, and no asset is
  inlined as a data URL.
- **Public files keep stable names at the site root.** The favicon set (`favicon.ico`, an SVG icon,
  `apple-touch-icon.png`, the manifest's icons) and the web manifest live in `public/`, are copied
  as they are, linked by the page, and get a short cache, since a deploy may replace one under its
  name. One tool owns each file.
- **CSS ships with the UI that uses it**: extracted, hashed, split by chunk, and loaded with its
  view. Unused styles stay out by being imported only where used; a scan that deletes selectors it
  cannot see in the source deletes the ones code builds at run time.
- **What ships is what is used.** Production output is minified. Icons, locales, and illustrations
  are imported by literal path or a narrow glob, so the build holds only what code names, and a
  module imports what it uses: no global the bundler injects. Images come in the sizes their slots
  show.
- **An SVG is a file unless it must be a component.** A plain import is a URL for `<img>`, cached
  and never parsed as script; a component import (`?react` with SVGR) makes a component, cleaned by
  SVGO with its `viewBox` kept, for a small icon that takes `currentColor` or a title. An icon is
  never lazy on its own: a few kilobytes are not worth a request and a blank loading moment, so an
  icon set chosen by data loads as one module.
- **Chunks split by default, plus one framework chunk.** The UI framework's runtime (React, React
  DOM, and the scheduler, for React) shares a chunk that outlives app deploys; everything else
  follows the bundler's own sharing. No catch-all vendor chunk, no `enforce` beside size settings,
  and deterministic production ids.
- **Compression is done once and negotiated.** Text assets above about a kilobyte are precompressed
  at build time, brotli at quality 11 and gzip at level 9, each kept only when it saves a fifth, and
  served by the request's `Accept-Encoding`. An object store negotiates nothing: its variants reach
  a browser only when the edge picks them, or else the CDN compresses within its size limits. A
  blanket `Cache-Control` set before the static files overrides their long cache.
- **A library's own runtime files keep their names.** A URL the app hands a library (its Wasm core)
  is a `?url` import, emitted under a hashed name; files the library loads by its own relative names
  (a worker and its siblings) ship side by side in `vendor/<package>@<version>/`, cached for good,
  and the minifier leaves them as the library built them. WebAssembly needs `'wasm-unsafe-eval'` in
  the Content Security Policy, never `'unsafe-eval'`.

## Review checklist

- First load of a client-rendered page: a shell paints before the app's code; the shell entry
  imports only leaves; pages and heavy libraries load behind `import()`, with no page state
  registered at startup and no role-only code in the first load; the first load is measured, and a
  build over budget fails; an open page learns of a new release from `release.json`.
- Build config: `p<What>` paths named first, rule factories scoped once and made per mode, `merge()`
  layers per target, an exported array of named configs, assets in folders by kind, a public favicon
  set, and source maps per target.
- Every build: one graph per runtime, build facts only in constants, private source maps, and swc
  with browserslist targets and a separate type check.
- Server rendering: a client manifest read at start, a server graph over the app's sources whose
  style imports emit nothing, React's production build, a status at shell ready, one deadline over
  the load and the render, page data once as JSON, a matching first client render on reporting
  roots, a nonce per response, and `private, no-cache` pages.
- Browser assets: hashed assets under revalidated HTML, CSS per view, SVGs as files unless small
  icons, default chunks plus a framework chunk, and brotli and gzip served by negotiation.

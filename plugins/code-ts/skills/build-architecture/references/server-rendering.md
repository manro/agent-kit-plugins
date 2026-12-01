# Server rendering

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [Two builds from one source](#two-builds-from-one-source)
- [The client manifest](#the-client-manifest)
- [The page document](#the-page-document)
- [Streaming a page](#streaming-a-page)
- [Hydrating it](#hydrating-it)
- [The server entry](#the-server-entry)

A React 19 app whose Express 5 server renders its pages, built with webpack 5 and with Vite 8. The
server writes the document and streams the app's markup into its root; the client hydrates it. The
same source was run under both bundlers: the shell arrives before a Suspense boundary's content, a
shell error answers 500 and the client renders the page, a load error reaches the error page, a
render past its deadline leaves the boundary to the client, and hydration reports no mismatch.

## Two builds from one source

The client build is the browser build of
[Vite production](vite-production.md#vite-8-production-config) or
[webpack production](webpack-production.md#webpack-5-production-config), plus a manifest of each
entry's files; the server build bundles the same components for Node. A release builds both from one
commit, and the server reads the client's manifest when it starts.

Under either bundler, the client's entry is the module that hydrates, in place of `index.tsx`. Under
Vite, the client modes gain a manifest and that module in place of `index.html`, and keep Vite
production's `root: pSrc`; the server config of Vite production stays as it is, since Vite compiles
the components' JSX without the React plugin and drops their style imports.

```ts
// vite.paths.ts and webpack.paths.ts: the client's entry hydrates the page the server wrote.
export const pClientEntry = path.resolve(pSrc, "entry-client.tsx");

// vite.config.ts: what server rendering adds to every client mode; `root` stays `pSrc`.
const clientCommon: UserConfig = {
  // …
  build: {
    // Each entry's files, for the server's tags; under `.vite/` in the output, never served.
    manifest: true,
    // No index.html: the server writes the page, so the entry is the client module itself.
    rolldownOptions: { input: pClientEntry }
  }
};
```

```jsonc
// package.json
{
  "scripts": {
    "dev": "tsx server/dev.ts",
    "build": "vite build && vite build -c vite.config.server.ts",
    // Vite leaves react-dom as an import, so Node picks its build by NODE_ENV at run time.
    "start": "NODE_ENV=production node --enable-source-maps dist/server/server.mjs"
  }
}
```

Under webpack, the targets of
[webpack production](webpack-production.md#webpack-5-production-config) change in three places:

```ts
// webpack.config.ts: what server rendering adds to the client and server targets.
import { WebpackManifestPlugin } from "webpack-manifest-plugin";

// The server renders the app, so its graph reads the app's sources as well as its own.
const serverRuleSwc = createRuleSwc({ includePathsList: [pSrc, pServer] });

const clientCommon: Configuration = {
  // …
  plugins: [
    // Each entry's files, for the server's tags; written beside the client folder, never served.
    new WebpackManifestPlugin({
      fileName: "../client-manifest.json",
      generate: (_seed, _files, entries) => ({ entries })
    })
  ]
};

export const serverDist: Configuration = {
  // …
  resolve: { extensions: [".ts", ".tsx", "..."] },
  module: {
    rules: [
      serverRuleSwc({ isDev: false }),
      // The client build ships the styles; the server's import of one emits nothing.
      { test: /\.css$/, type: "asset/resource", generator: { emit: false } }
    ]
  }
};
```

- **React runs its production build on the server.** webpack bundles `react-dom/server`, and
  `mode: "production"` inlines `NODE_ENV`, so the bundle holds the production build. Vite leaves
  dependencies as imports, so its server starts with `NODE_ENV=production`; without it, every
  request renders with React's development build.
- **A dependency Node cannot run as shipped is bundled.** Vite lists one that imports its own CSS or
  ships untranspiled syntax in `ssr.noExternal`; webpack bundles every dependency already, and lists
  a native addon in `externals`.
- **Style imports cost the server nothing.** Vite drops them from the server build; under webpack, a
  CSS rule of type `asset/resource` with `emit: false` resolves them and writes no file. A style
  module whose class names the markup uses (CSS modules) needs those names on the server too:
  `css-loader` with `modules.exportOnlyLocals` gives them without the CSS.
- **The manifest travels with the server, not with the assets.** webpack writes it beside the client
  folder. Vite writes only inside its output, under `.vite/`, which the static files skip as a dot
  folder and the publish allowlist leaves out.

## The client manifest

The server reads the manifest once, when it starts, into the tags the page needs; a release without
it fails before it serves a page.

```ts
// server/client-manifest.ts, under Vite.
import fs from "node:fs";

import type { EntryAssets } from "./page-document.ts";

type ManifestChunk = Readonly<{ file: string; css?: string[]; imports?: string[] }>;
type Manifest = Readonly<Record<string, ManifestChunk>>;

/** The chunks an entry imports statically, each once: the page preloads them. */
const collectImports = (manifest: Manifest, chunk: ManifestChunk): ManifestChunk[] => {
  const seenKeysSet = new Set<string>();
  const visit = (current: ManifestChunk): ManifestChunk[] =>
    (current.imports ?? []).flatMap(key => {
      const imported = manifest[key];

      if (seenKeysSet.has(key) || imported === undefined) {
        return [];
      }

      seenKeysSet.add(key);

      return [imported, ...visit(imported)];
    });

  return visit(chunk);
};

export const readEntryAssets = (manifestPath: string, entryKey: string): EntryAssets => {
  const manifest = JSON.parse(fs.readFileSync(manifestPath, "utf8")) as Manifest;
  const entry = manifest[entryKey];

  if (entry === undefined) {
    throw new Error(`${manifestPath} names no entry ${entryKey}`);
  }

  const importedList = collectImports(manifest, entry);
  const toUrl = (file: string): string => `/${file}`;

  return {
    scriptType: "module",
    scriptUrlsList: [toUrl(entry.file)],
    styleUrlsList: [entry, ...importedList].flatMap(chunk => chunk.css ?? []).map(toUrl),
    preloadUrlsList: importedList.map(chunk => toUrl(chunk.file))
  };
};
```

```ts
// server/client-manifest.ts, under webpack.
import fs from "node:fs";

import type { EntryAssets } from "./page-document.ts";

type Manifest = Readonly<{ entries: Readonly<Record<string, readonly string[]>> }>;

export const readEntryAssets = (manifestPath: string, entryName: string): EntryAssets => {
  const manifest = JSON.parse(fs.readFileSync(manifestPath, "utf8")) as Manifest;
  const filesList = manifest.entries[entryName];

  if (filesList === undefined) {
    throw new Error(`${manifestPath} names no entry ${entryName}`);
  }

  const toUrl = (file: string): string => `/${file}`;

  return {
    // The runtime, framework, and app chunks: webpack runs the entry once all have loaded.
    scriptType: "classic",
    scriptUrlsList: filesList.filter(file => file.endsWith(".js")).map(toUrl),
    styleUrlsList: filesList.filter(file => file.endsWith(".css")).map(toUrl),
    preloadUrlsList: []
  };
};
```

- **Vite emits one entry module**, which imports the rest: the page runs it and preloads its static
  imports. **webpack emits classic scripts** (runtime, framework chunk, app): the page runs all of
  them, and webpack starts the entry once every one has loaded, in whatever order they arrive.
- **Vite's manifest keys are paths from its `root`**: `entry-client.tsx` under Vite production's
  `root: pSrc`, and `src/entry-client.tsx` only for a build rooted at the package.

## The page document

The server writes the document around the app: React renders only the root's markup, so the head,
its tags, and the page data stay the server's.

```ts
// server/page-document.ts: the document's head and tail, and the page a failed shell answers.
import { PAGE_DATA_ELEMENT_ID, ROOT_ELEMENT_ID, type PageData } from "../src/types.ts";

/** The tags the client build's manifest names for the page's entry. */
export type EntryAssets = Readonly<{
  // Vite emits one entry module that imports the rest; webpack emits classic scripts, any order.
  scriptType: "module" | "classic";
  scriptUrlsList: readonly string[];
  styleUrlsList: readonly string[];
  preloadUrlsList: readonly string[];
  // Vite's dev client inserts each stylesheet as a <style>, under the nonce this tag carries.
  isDevServer?: boolean;
}>;

// `<` escaped, so no value can close the script element early.
const serializeData = (pageData: PageData): string =>
  JSON.stringify(pageData).replaceAll("<", "\\u003c");

export const createDocumentHead = (assets: EntryAssets, nonce: string): string =>
  [
    '<!doctype html><html lang="en"><head><meta charset="utf-8">',
    '<meta name="viewport" content="width=device-width, initial-scale=1">',
    assets.isDevServer === true ? `<meta property="csp-nonce" nonce="${nonce}">` : "",
    ...assets.styleUrlsList.map(url => `<link rel="stylesheet" href="${url}">`),
    ...assets.preloadUrlsList.map(url => `<link rel="modulepreload" href="${url}">`),
    `</head><body><div id="${ROOT_ELEMENT_ID}">`
  ].join("");

/** Closes #root, then writes what the server rendered with, read by the client as it hydrates. */
export const createDocumentTail = (pageData: PageData, scriptsHtml = ""): string =>
  `</div><script type="application/json" id="${PAGE_DATA_ELEMENT_ID}">` +
  `${serializeData(pageData)}</script>${scriptsHtml}</body></html>`;

const createScriptTag = (assets: EntryAssets, url: string, nonce: string): string =>
  assets.scriptType === "module"
    ? `<script type="module" nonce="${nonce}" src="${url}"></script>`
    : `<script defer nonce="${nonce}" src="${url}"></script>`;

/** The page a failed shell answers with: an empty root the client renders into. */
export const createFallbackDocument = (
  assets: EntryAssets,
  pageData: PageData,
  nonce: string
): string =>
  createDocumentHead(assets, nonce) +
  createDocumentTail(
    pageData,
    assets.scriptUrlsList.map(url => createScriptTag(assets, url, nonce)).join("")
  );
```

- **The page data is JSON, written once.** It sits after the markup in a
  `<script type="application/json">`, which never runs, so it needs no nonce, and `<` is escaped so
  no value ends the element. It holds what the server rendered with, never a second copy fetched by
  the client.
- **React writes its own preload links into the root.** Only a render of the whole document reaches
  the head, so React puts a `modulepreload` (Vite) or `preload` (webpack) link for each bootstrap
  script at the start of the root's markup; hydration skips them.

## Streaming a page

```ts
// server/render-page.ts: one request's page, streamed into the document the server writes.
import { randomBytes } from "node:crypto";
import { Transform } from "node:stream";

import type { Request, Response } from "express";

import { renderApp } from "../src/entry-server.tsx";
import type { PageData } from "../src/types.ts";
import { loadPage } from "./load-page.ts";
import {
  createDocumentHead,
  createDocumentTail,
  createFallbackDocument,
  type EntryAssets
} from "./page-document.ts";

// Past this, React stops waiting and the client renders what is still pending.
const ABORT_AFTER_MS = 10_000;

type Deps = Readonly<{ assets: EntryAssets; abortAfterMs?: number }>;

const createCspHeader = (nonce: string): string =>
  [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}'`,
    `style-src 'self' 'nonce-${nonce}'`,
    "object-src 'none'",
    "base-uri 'none'"
  ].join("; ");

/** An Express handler; a load that fails rejects, and Express 5 hands it to the error handler. */
export const createPageRenderer =
  ({ assets, abortAfterMs = ABORT_AFTER_MS }: Deps) =>
  async (request: Request, response: Response): Promise<void> => {
    const nonce = randomBytes(16).toString("base64");
    // One deadline for the whole page: the load first, then the render.
    const abortController = new AbortController();
    const { signal } = abortController;
    const abortTimer = setTimeout(() => {
      abortController.abort(new Error(`Not rendered within ${abortAfterMs} ms`));
    }, abortAfterMs);

    // `close` follows every response: one that finished, and one whose visitor left.
    response.on("close", () => {
      clearTimeout(abortTimer);

      if (!response.writableFinished) {
        abortController.abort(new Error("The visitor left"));
      }
    });

    const pageLoad = await loadPage(request, signal);

    // A load that ignored the signal and finished late stops here.
    signal.throwIfAborted();

    // What the markup was rendered with: the client hydrates from the same values.
    const pageData: PageData = { greeting: pageLoad.greeting, slowText: null };
    let didError = false;

    // A rejection reaches `onError` through its boundary; this copy only records a value.
    pageLoad.slowText.then(
      text => {
        pageData.slowText = text;
      },
      () => {}
    );

    response.setHeader("Content-Security-Policy", createCspHeader(nonce));
    response.setHeader("Cache-Control", "private, no-cache");
    response.setHeader("Content-Type", "text/html; charset=utf-8");

    const stream = renderApp(pageLoad, {
      nonce,
      ...(assets.scriptType === "module"
        ? { bootstrapModules: [...assets.scriptUrlsList] }
        : { bootstrapScripts: [...assets.scriptUrlsList] }),
      onShellReady() {
        response.statusCode = didError ? 500 : 200;
        response.write(createDocumentHead(assets, nonce));

        // React's markup passes through; once React ends, the tail closes #root with the data.
        const documentTail = new Transform({
          transform(chunk, _encoding, callback) {
            callback(null, chunk);
          },
          flush(callback) {
            callback(null, createDocumentTail(pageData));
          }
        });

        documentTail.pipe(response);
        stream.pipe(documentTail);
      },
      onShellError(error) {
        console.error("shell:", error);
        response.statusCode = 500;
        response.end(createFallbackDocument(assets, pageData, nonce));
      },
      onError(error) {
        didError = true;
        console.error("render:", error);
      }
    });

    signal.addEventListener("abort", () => stream.abort(signal.reason), { once: true });
  };
```

```tsx
// src/entry-server.tsx: the app's markup for #root; the server writes the document around it.
import { renderToPipeableStream, type RenderToPipeableStreamOptions } from "react-dom/server";

import { App } from "./App.tsx";
import type { PageLoad } from "./types.ts";

export const renderApp = (load: PageLoad, options: RenderToPipeableStreamOptions) =>
  renderToPipeableStream(<App load={load} />, options);
```

```ts
// src/types.ts
/** What a page renders from: values loaded before render, and one a Suspense boundary waits on. */
export type PageLoad = Readonly<{ greeting: string; slowText: Promise<string> }>;

/** What the server rendered with, written into the page once; null where it stopped waiting. */
export type PageData = { greeting: string; slowText: string | null };

export const ROOT_ELEMENT_ID = "root";
export const PAGE_DATA_ELEMENT_ID = "page-data";
```

- **`loadPage` awaits what the shell shows and leaves the rest as promises.** A value the first
  paint needs is loaded before the render; a slower one is a promise a Suspense boundary waits on,
  so the shell goes out without it. A load that fails has nothing to render and reaches the error
  page. It passes the signal to every request it starts, the slow ones too.
- **The status is set at shell ready.** The head, the shell, and the bootstrap tags go out at once;
  each boundary's content follows as it resolves, with React's inline script that swaps it in. A
  shell that fails answers 500 with an empty root, and the client renders the page, reaching its own
  error boundary if the error repeats.
- **One deadline covers the load and the render.** The timer and the close handler start before the
  load, and abort one signal at about 10 seconds or when the visitor leaves. A load still running
  rejects and reaches the error page; a render still streaming stops, React ends the response, and
  each pending boundary renders on the client.
- **Every script React writes carries the request's nonce**: its boundary scripts and its bootstrap
  tags. The policy grants that nonce for scripts and styles, and no `'unsafe-inline'`.
- **The page is `private, no-cache`.** It is rendered for one request, often for a signed-in person,
  so no shared cache stores it. A page with no per-request data is better prerendered at build time
  with the same render code and served as static HTML.

## Hydrating it

```tsx
// src/entry-client.tsx
// Starts React Refresh on the Vite dev server; an empty module in a build. Not under webpack.
import "@vitejs/plugin-react/preamble";

import { StrictMode } from "react";
import { createRoot, hydrateRoot } from "react-dom/client";

import { App } from "./App.tsx";
// The reporting options of the app's root (`react-architecture`), shared by both roots below.
import { rootOptions } from "./app/root-options.ts";
import { PAGE_DATA_ELEMENT_ID, ROOT_ELEMENT_ID, type PageData } from "./types.ts";

const readPageData = (): PageData => {
  const dataElement = document.getElementById(PAGE_DATA_ELEMENT_ID);

  if (dataElement?.textContent == null) {
    throw new Error("The page carries no page data");
  }

  return JSON.parse(dataElement.textContent) as PageData;
};

// The value the server rendered with, or, where it stopped waiting, loaded here.
const readSlowText = (pageData: PageData): Promise<string> =>
  pageData.slowText === null
    ? fetch("/api/slow-text")
        .then(response => response.json() as Promise<{ slowText: string }>)
        .then(body => body.slowText)
    : Promise.resolve(pageData.slowText);

const startApp = (): void => {
  const rootElement = document.getElementById(ROOT_ELEMENT_ID);

  if (rootElement === null) {
    throw new Error(`No #${ROOT_ELEMENT_ID} element`);
  }

  const pageData = readPageData();
  const app = (
    <StrictMode>
      <App load={{ greeting: pageData.greeting, slowText: readSlowText(pageData) }} />
    </StrictMode>
  );

  // A server that failed its shell sends an empty root, and the client renders the page itself.
  if (rootElement.hasChildNodes()) {
    hydrateRoot(rootElement, app, rootOptions);
  } else {
    createRoot(rootElement, rootOptions).render(app);
  }
};

// React loads its bootstrap script `async`, so it may run while the stream is still open; the page
// data comes after the app's markup, so the app starts once the document is parsed.
if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", startApp, { once: true });
} else {
  startApp();
}
```

- **The first client render matches the server's.** It renders from the page data, so the same
  values give the same markup; a render that reads a clock, a random value, the viewport, or storage
  differs, and those values come from the page data or from an effect after hydration. Shared code
  touches no browser global when its module loads, since the server imports it too.
- **A mismatch is reported, not hidden.** Both roots take the root options of `react-architecture`'s
  [§ 11](../../react-architecture/references/error-startup.md#11-the-entry-and-the-composition-root),
  so `onRecoverableError` sends each mismatch to the error tracker under the release; a boundary the
  server aborted arrives there as React error 419 and is expected, while any other is a bug.
- **Server-only code stays out of the client graph.** `src/` imports nothing from `server/`, held by
  the linter's import boundaries, so secrets and database clients never reach a browser chunk.

## The server entry

```ts
// server/index.ts, under Vite; webpack reads `dist/client-manifest.json` for its `app` entry.
import path from "node:path";

import express, { type ErrorRequestHandler } from "express";

import { readEntryAssets } from "./client-manifest.ts";
import { createPageRenderer } from "./render-page.ts";
import staticFiles from "./static-files.ts";

const PORT = Number(process.env["PORT"] ?? 3000);
// The server bundle sits in dist/server, beside the client build it serves.
const pClientDist = path.resolve(import.meta.dirname, "../client");

// The entry's key is its path from Vite's root, `src/`.
const assets = readEntryAssets(path.join(pClientDist, ".vite/manifest.json"), "entry-client.tsx");

// A page whose data failed to load has nothing to render: the plain error page.
const handleError: ErrorRequestHandler = (error, _request, response, _next) => {
  console.error("request:", error);
  response
    .status(500)
    .type("html")
    .send("<!doctype html><title>Error</title><p>Something went wrong.</p>");
};

const app = express();

app.disable("x-powered-by");
app.use(staticFiles.createStaticFiles(pClientDist));
app.get("/api/slow-text", (_request, response) => {
  response.json({ slowText: "Loaded by the client" });
});
app.use(createPageRenderer({ assets }));
app.use(handleError);
// Express 5 passes a failed listen to the callback, so a taken port stops the start.
app.listen(PORT, error => {
  if (error) {
    throw error;
  }

  process.stdout.write(`http://localhost:${PORT}\n`);
});
```

- **The static files come first**, with the cache headers of
  [§ Serving and deploying](web-deployment.md#serving-and-deploying); every other path renders a
  page.
- **The deploy switches the server after the assets.** The new server's manifest names assets that
  must already be published, and the earlier release's assets stay while its pages still hydrate.

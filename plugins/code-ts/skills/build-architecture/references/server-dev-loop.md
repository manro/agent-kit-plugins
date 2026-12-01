# Server dev loop

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

The dev server of a server-rendered app, the app of [Server rendering](server-rendering.md): its own
server serves the pages, and the bundler rebuilds what it renders. Run under Vite 8 and webpack 5:
an edit to the server's render code shows on the next request.

## Dev loop

Under Vite, the dev server runs inside the app's own server, in middleware mode, and loads the
render code per request:

```ts
// server/dev.ts: the app's server with Vite's dev middleware; `tsx server/dev.ts`.
import http from "node:http";
import path from "node:path";

import express from "express";
import { createServer } from "vite";

import type { EntryAssets } from "./page-document.ts";
import type * as RenderPage from "./render-page.ts";

const PORT = Number(process.env["PORT"] ?? 3000);

// The entry as source, at its URL from Vite's root, `src/`: Vite serves its modules one by one and
// injects the styles it imports.
const devAssets: EntryAssets = {
  scriptType: "module",
  scriptUrlsList: ["/entry-client.tsx"],
  styleUrlsList: [],
  preloadUrlsList: [],
  isDevServer: true
};

const app = express();
const httpServer = http.createServer(app);
// Hot updates share the page's port, so the page's `connect-src 'self'` covers them.
const vite = await createServer({
  server: { middlewareMode: true, hmr: { server: httpServer } },
  appType: "custom"
});

app.use(vite.middlewares);
app.use(async (request, response, next) => {
  try {
    // Loaded per request, so an edit to the server's render code applies on the next one.
    const { createPageRenderer } = (await vite.ssrLoadModule(
      path.resolve(import.meta.dirname, "render-page.ts")
    )) as typeof RenderPage;

    await createPageRenderer({ assets: devAssets })(request, response);
  } catch (error) {
    vite.ssrFixStacktrace(error as Error);
    next(error);
  }
});
httpServer.listen(PORT, () => process.stdout.write(`http://localhost:${PORT}\n`));
```

- **Vite's URLs start at its root, `src/`.** The page loads `/entry-client.tsx`, and the render code
  loads by its file path: `/server/render-page.ts` would resolve under `src/` and fail to load.
- **React Refresh needs its preamble** before any component module runs: the client entry imports
  `@vitejs/plugin-react/preamble` first, since no `index.html` passes through `transformIndexHtml`.
- **The dev page carries its nonce in a meta tag.** Vite's dev client inserts each imported
  stylesheet as a `<style>`, under the nonce it reads from `<meta property="csp-nonce">`.
- **Under webpack**, both targets build in watch mode and Node restarts on the server bundle:
  `webpack --watch --mode development --config-name clientDist --config-name serverDist` beside
  `node --watch dist/server/server.mjs`. Each rebuild writes a new manifest, which the restarted
  server reads; the page reloads by hand.

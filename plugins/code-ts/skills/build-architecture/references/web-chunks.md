# Web chunk splitting and loading

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [Heavy libraries](#heavy-libraries)
- [Chunks](#chunks)
- [Lazy chunks and a deploy](#lazy-chunks-and-a-deploy)
- [Splitting by role](#splitting-by-role)

## Heavy libraries

A library that one feature needs loads when that feature runs, never with the first view:

```tsx
// src/useLazyDateFormatter.tsx
import { useCallback, useEffect, useState } from "react";

type FormatDate = (isoText: string) => string;

/** Loads the date library the first time a view needs it; until then, formats nothing. */
export function useLazyDateFormatter(): FormatDate | null {
  const [formatDate, setFormatDate] = useState<FormatDate | null>(null);

  useEffect(() => {
    let isCurrent = true;

    void import("luxon").then(({ DateTime }) => {
      if (isCurrent) {
        setFormatDate(() => (isoText: string) => DateTime.fromISO(isoText).toLocaleString());
      }
    });

    return () => {
      isCurrent = false;
    };
  }, []);

  return useCallback<FormatDate>(isoText => formatDate?.(isoText) ?? "", [formatDate]);
}
```

The traps that put one in the first load anyway:

- **A page's state registered at startup.** Reducers, effects, or models a page owns, registered in
  the global store when the app boots, import everything the page imports: a lazy page whose effects
  load at boot is not lazy. They register when the page mounts, or import the heavy dependency
  inside the effect that uses it.
- **A shared component that serves every case.** A component used by first-load views loads the
  library only for the case that needs it, after checking what the browser does natively:

  ```ts
  // core/media/stream-player.ts
  /** Plays HLS natively where the browser can, elsewhere through hls.js loaded on demand. */
  async function attachStream({
    videoElement,
    streamUrl
  }: {
    videoElement: HTMLVideoElement;
    streamUrl: string;
  }): Promise<() => void> {
    if (videoElement.canPlayType("application/vnd.apple.mpegurl") !== "") {
      videoElement.src = streamUrl;

      return () => videoElement.removeAttribute("src");
    }

    const { default: Hls } = await import("hls.js");
    const hls = new Hls();

    hls.loadSource(streamUrl);
    hls.attachMedia(videoElement);

    return () => hls.destroy();
  }

  export default { attachStream };
  ```

- **Analytics, session replay, and chat widgets** load once the first view is ready, from an idle
  callback (`requestIdleCallback`, or a timeout where the browser has none).
- **A workspace package bundled from its `dist/`** is app code to the bundler: no `node_modules`
  rule notices it, and one static import from the first load ships all of it.
- **A library that bundles every locale through a dynamic `require`** is narrowed with
  `webpack.IgnorePlugin` or `ContextReplacementPlugin`; under Vite only the imported locales ship.
- The emitted initial files are the check: none of them names a library the first view does not run
  ([§ Measuring](web-build-measurement.md#measuring)).

## Chunks

- **Default splitting** (`splitChunks.chunks: "all"` with webpack's thresholds, one runtime chunk,
  deterministic ids) shares what several chunks use. Vite and Rolldown split by sharing by default.
- **One `framework` group** holds React, React DOM, and the scheduler, and the router when every
  route uses it: it changes when they do, so a returning visitor keeps it across app deploys.
- **No catch-all vendor chunk**, initial or async: every dependency bump changes it, and every page
  loads all of it.
- **No `enforce: true` beside size settings.** It makes webpack ignore `minSize`,
  `maxAsyncRequests`, `maxInitialRequests`, and `enforceSizeThreshold`, so a group that names one
  chunk per package turns into dozens of small requests.
- **Production ids stay deterministic.** `chunkIds: "named"` and a hand-written chunk-name hash
  repeat what `[name].[contenthash:8]` already gives; development names chunks by default.
- A further group answers a measurement ([§ Lazy chunks and a deploy](#lazy-chunks-and-a-deploy)).

## Lazy chunks and a deploy

Every lazy import goes through `loadChunk`, under either bundler.

```ts
// src/app/load-chunk.ts
const RELOAD_FLAG_KEY = "chunk-reload";
const MODULE_LOAD_MESSAGE_PREFIXES_LIST = [
  "Failed to fetch dynamically imported module",
  "error loading dynamically imported module",
  "Importing a module script failed",
  "Loading CSS chunk",
  "Unable to preload CSS"
];

/** A file that failed to arrive, as the browsers word it: a reload can fix it. */
export const getIsChunkLoadError = (error: unknown): boolean =>
  error instanceof Error &&
  (error.name === "ChunkLoadError" ||
    MODULE_LOAD_MESSAGE_PREFIXES_LIST.some(prefix => error.message.startsWith(prefix)));

/** True the first time this tab asks; false after that, or when storage is unavailable. */
const claimReload = (): boolean => {
  try {
    if (sessionStorage.getItem(RELOAD_FLAG_KEY)) return false;
    sessionStorage.setItem(RELOAD_FLAG_KEY, "1");
    return true;
  } catch {
    return false;
  }
};

/** Loads a chunk; when its file is gone, as after a deploy, reloads the page once per tab. */
export function loadChunk<T>(load: () => Promise<T>): Promise<T> {
  return load().catch((error: unknown) => {
    // Offline, a reload shows the browser's own error page; the error boundary says why instead.
    if (!getIsChunkLoadError(error) || !navigator.onLine || !claimReload()) throw error;
    location.reload();
    return new Promise<T>(() => {});
  });
}
```

```ts
const SettingsPage = lazy(() =>
  loadChunk(() => import("./pages/settings/SettingsPage")).then(module => ({
    default: module.SettingsPage
  }))
);
```

- webpack names a failed script fetch `ChunkLoadError`, and `mini-css-extract-plugin` a failed
  stylesheet `Loading CSS chunk … failed`; under Vite the browser's own module-load error and Vite's
  `Unable to preload CSS` arrive (Chromium, Firefox, and Safari each word the first differently).
  Any of them may mean the release changed; anything else rejects as it came. Matching by message is
  a heuristic, so a test per target browser checks the messages; a wrong match costs one reload,
  since the flag holds for the tab.
- The flag stays for the tab session, so a chunk that stays broken reloads once, not on every visit,
  and the pending promise keeps the fallback up while the page reloads. After that reload, the error
  reaches the page's boundary, whose fallback offers another
  ([error kinds and fallbacks](../../react-architecture/references/error-fallbacks.md#9-error-kinds-and-fallbacks)).
- Offline, nothing reloads: a reload would show the browser's own error page and spend the flag, so
  the error goes to the boundary, whose fallback says to reconnect.
- Nothing calls `preventDefault()` on Vite's `vite:preloadError`: that turns the failed import into
  one that resolves to `undefined`.

A hand-made chunk group, added after a measurement showed a library copied into several lazy chunks,
or loaded where it is not used:

```js
// webpack: optimization.splitChunks.cacheGroups
const cacheGroups = {
  markdown: {
    name: "shared-markdown",
    chunks: "async",
    minChunks: 2,
    reuseExistingChunk: true,
    test: /[\\/]node_modules[\\/](remark-|rehype-|micromark)/
  }
};
```

```ts
// Vite: build.rolldownOptions.output.codeSplitting
const codeSplitting = {
  groups: [
    {
      name: "shared-markdown",
      test: /[\\/]node_modules[\\/](remark-|rehype-|micromark)/,
      minShareCount: 2
    }
  ]
};
```

Neither group guarantees the result: webpack skips a group below its split thresholds, and
Rolldown's `minShareCount` counts entries, so a match can pull in initial code. The emitted initial
and lazy files are checked again after adding one. A catch-all vendor chunk is no goal: any
dependency bump changes it, and every page loads all of it.

## Splitting by role

- **Code only one role uses loads behind `import()`**: admin tools, an admin API client, internal
  dashboards. The route table renders the role's pages lazily
  ([the route table](../../react-architecture/references/router-pages.md#13-the-route-table-layouts-and-lazy-pages)),
  and nothing a first view imports reaches them, so every other person never downloads them.
- **A package with a role-only part exposes it as its own entry** (`@<scope>/api-client/admin`), so
  importing the main entry never brings it; the app imports the role entry only inside the role's
  lazy pages.
- **A large internal package that changes on its own rhythm** (a generated API client) may get a
  chunk group of its own after a measurement, so an app deploy that leaves it alone leaves it
  cached. The group takes `chunks: "initial"`, so the role entry, loaded lazily, stays in its own
  chunk.
- **The emitted initial files are the check**: none of them holds a module of a role-only entry
  ([§ Measuring](web-build-measurement.md#measuring)).
- **Under Vite and Rolldown**, a role entry reached only through `import()` gets its own chunk by
  default, and a `codeSplitting` group for the internal package tests its main entry alone.

```ts
// Only an administrator calls these: they load with the admin tools, never with the first view.
const ADMIN_ENDPOINTS_MAP = {
  auditLog: "/api/admin/audit-log",
  members: "/api/admin/members"
} as const;

async function fetchAuditLinesList(): Promise<string[]> {
  const response = await fetch(ADMIN_ENDPOINTS_MAP.auditLog);

  return response.ok ? ((await response.json()) as string[]) : [];
}

export default { fetchAuditLinesList, ADMIN_ENDPOINTS_MAP };
```

```tsx
// src/app/admin/AdminTools.tsx
import type React from "react";

import adminApiClient from "#web/core/api/admin-api-client.ts";

export const AdminTools: React.FC = () => (
  <section aria-label="Admin tools">{adminApiClient.ADMIN_ENDPOINTS_MAP.auditLog}</section>
);

AdminTools.displayName = "AdminTools";
```

```tsx
// src/app/router/lazy-pages.tsx
const AdminTools = lazy(() =>
  import("#web/app/admin/AdminTools.tsx").then(module => ({ default: module.AdminTools }))
);
```

# The web first-load shell

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [The page](#the-page)
- [The shell](#the-shell)
- [Shell pieces as app fallbacks](#shell-pieces-as-app-fallbacks)
- [Bootstrap and handoff](#bootstrap-and-handoff)

## The page

Each entry imports its own CSS (`import "./shell.css"` in `index-shell.ts`), so the bundler emits it
and lists it with the entry.

See how the [webpack](bundlers.md#webpack-5-config) and [Vite](bundlers.md#vite-8-config) entry
configs share shell and app modules.

```html
<!-- webpack: the template; html-webpack-plugin adds the CSS and the deferred scripts -->
<body>
  <div id="shell"></div>
  <div id="root"></div>
</body>
```

```html
<!-- Vite: the server writes the tags from .vite/manifest.json, in this order -->
<head>
  <link rel="stylesheet" href="/assets/shell-[hash].css" />
  <script type="module" src="/assets/shell-[hash].js"></script>
  <link
    rel="stylesheet"
    href="/assets/[each CSS file of the app entry and its imports, once].css"
  />
  <link rel="modulepreload" href="/assets/[each static import of the app entry].js" />
  <script type="module" src="/assets/app-[hash].js"></script>
</head>
<body>
  <div id="shell"></div>
  <div id="root"></div>
</body>
```

The server walks each entry's `imports` in the manifest for its CSS and preloads, and writes a file
once even when both entries reach it. The bootstrap imports no CSS, so the app's list is usually
empty: the app's styles come with its lazy chunk. Deferred and module scripts run in order after
parsing, so the shell renders before the bootstrap starts. A static shell is markup and inline CSS
inside `#shell`, with no shell script.

## The shell

```ts
// src/skeleton/shell.ts
import { h, render } from "preact";

import { pickShell } from "./pick-shell";
import { StartErrorShell } from "./StartErrorShell.preact";

const SHELL_ELEMENT_ID = "shell";

export const showShell = (): void => {
  const node = document.getElementById(SHELL_ELEMENT_ID);
  if (node) render(h(pickShell(location.pathname), {}), node);
};

/** The static error page: the app did not start, or React unmounted it after an uncaught error. */
export const showStartError = (): void => {
  let node = document.getElementById(SHELL_ELEMENT_ID);
  if (!node) {
    // The handoff removed the shell; it comes back for the error page alone.
    node = document.createElement("div");
    node.id = SHELL_ELEMENT_ID;
    document.body.append(node);
  }
  render(h(StartErrorShell, {}), node);
};

export const hideShell = (): void => {
  const node = document.getElementById(SHELL_ELEMENT_ID);
  if (!node) return;
  render(null, node);
  node.remove();
};
```

```ts
// src/skeleton/index-shell.ts
import "./shell.css";

import { showShell } from "./shell";

showShell();
```

```ts
// src/skeleton/pick-shell.ts
import type { FunctionComponent } from "preact";

import { DefaultShell } from "./DefaultShell.preact";
import { LibraryShell } from "./LibraryShell.preact";
import { VideoShell } from "./VideoShell.preact";

type ShellComponent = FunctionComponent;

const SHELL_BY_ROUTE: ReadonlyArray<readonly [RegExp, ShellComponent]> = [
  [/^\/video\/[^/]+$/, VideoShell],
  [/^\/library(\/|$)/, LibraryShell]
];

export const pickShell = (pathname: string): ShellComponent =>
  SHELL_BY_ROUTE.find(([pattern]) => pattern.test(pathname))?.[1] ?? DefaultShell;
```

A shell component is `<Name>.preact.tsx` and starts with `/** @jsxImportSource preact */`, so the
app's typecheck reads its JSX as Preact's. A lint region over `src/skeleton/**` bans `react`,
`react-dom`, the app, the core, and any CSS-in-JS runtime. The route patterns follow the route list:
when that list is a dependency-free module the shell imports it; otherwise a suite checks that every
declared route picks the shell it should.

With a static shell, `shell.ts` holds the same three functions as DOM operations on `#shell`
(`showStartError` swaps in an error message, `hideShell` removes the element), and no Preact loads.

## Shell pieces as app fallbacks

```tsx
// src/base/useShellPiece.tsx
import { render, type VNode } from "preact";
import { useLayoutEffect, useRef } from "react";

/** Renders a shell piece into the returned ref's element until the caller unmounts. */
export const useShellPiece = (piece: VNode): React.RefObject<HTMLDivElement | null> => {
  const nodeRef = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    const node = nodeRef.current;
    if (!node) return;
    render(piece, node);
    return () => render(null, node);
  }, [piece]);

  return nodeRef;
};
```

```tsx
// src/app/comp/ui/PageFallback.tsx
import { h } from "preact";
import { useMemo } from "react";

import { useShellPiece } from "#base/useShellPiece";
import { useCurrentPath } from "#core/router/useCurrentPath";
import { pickShell } from "#skeleton/pick-shell";

export const PageFallback: React.FC = () => {
  const ShellPiece = pickShell(useCurrentPath());
  const piece = useMemo(() => h(ShellPiece, {}), [ShellPiece]);
  const nodeRef = useShellPiece(piece);

  return <div ref={nodeRef} />;
};

PageFallback.displayName = "PageFallback";
```

The path comes from the router, so a fallback that stays up across a navigation follows it, and the
piece is memoized by the shell it picks, or every render would mount it again.

## Bootstrap and handoff

```ts
// src/index.ts
import { loadChunk } from "#web/app/load-chunk.ts";
import { setUpHost } from "#web/app/set-up-host.ts";
import ConsoleErrorSink from "#web/core/errors/console-error-sink.ts";
import ErrorReporter from "#web/core/errors/error-reporter.ts";
import UncaughtErrorListener from "#web/core/errors/uncaught-error-listener.ts";
import { showStartError } from "#web/skeleton/shell.ts";

/**
 * The app's type root: each module adds its types under it.
 * See `code-architecture` § Packages, namespaces, barrels.
 */
export namespace Web {}

/** Gives the browser one chance to paint; resolves at once in a hidden tab, which never paints. */
const waitForPaint = (): Promise<void> =>
  new Promise(resolve => {
    if (document.visibilityState === "hidden") {
      resolve();
      return;
    }
    const finish = (): void => {
      cancelAnimationFrame(frameId);
      document.removeEventListener("visibilitychange", finish);
      resolve();
    };
    document.addEventListener("visibilitychange", finish);
    const frameId = requestAnimationFrame(() => setTimeout(finish));
  });

// Reporting starts first, before anything else can fail.
const errorReporter = new ErrorReporter({
  releaseId: __RELEASE_ID__,
  readPath: () => location.pathname
});

errorReporter.addSink(new ConsoleErrorSink({ errorOutput: console }));
new UncaughtErrorListener({ errorReporter, eventTarget: window }).start();

// The app evaluates once the shell has painted, and its modules load after the host is set up.
const startApp = async (): Promise<void> => {
  await waitForPaint();
  await setUpHost();
  const { mountApp } = await loadChunk(() => import("#web/app/mount-app.ts"));
  await mountApp({ errorReporter });
};

startApp().catch((error: unknown) => {
  errorReporter.report(error, { source: "start" });
  showStartError();
});
```

A frame callback runs before the browser renders and a timer set inside it runs after, so the app
evaluates once the browser has had its chance to paint the shell; a trace confirms the paint. A tab
hidden before the frame never renders, so it starts at once. An app with no host drops `setUpHost`.

`index.ts` is the app's one entry, and it holds the type root. Everything that imports React, the
router, or a service sits behind its one `import()` of the composition root, `app/mount-app.ts`
([router-history.md § 6](../../react-architecture/references/router-history.md#6-the-composition-root)),
so a module that reads the host when it loads finds it set up. The error reporter starts first, so a
failure while starting is reported
([error-startup.md § 11](../../react-architecture/references/error-startup.md#11-the-entry-and-the-composition-root)).

```tsx
// src/app/useShellHandoff.tsx
import { useEffect } from "react";

import { hideShell } from "#skeleton/shell";

/** Hides the shell once the first view has committed, ready or failed for good. */
export const useShellHandoff = (startStatus: "starting" | "ready" | "failed"): void => {
  useEffect(() => {
    if (startStatus !== "starting") hideShell();
  }, [startStatus]);
};
```

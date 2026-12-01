# Starting React error handling

Details for [React Architecture](../SKILL.md).

Example order. [Reporting (§§ 1–5)](error-reporting.md),
[API client (§ 6)](request-errors.md#6-the-api-client),
[Boundary (§ 7)](error-fallbacks.md#7-the-boundary),
[Failures outside render (§ 8)](request-errors.md#8-failures-outside-render),
[Fallbacks and layers (§§ 9–10)](error-fallbacks.md#9-error-kinds-and-fallbacks),
[Startup (§ 11)](error-startup.md), [Tests (§ 12)](error-tests.md).

## Contents

- [11. The entry and the composition root](#11-the-entry-and-the-composition-root)
- [Porting](#porting)
- [Review checklist](#review-checklist)

## 11. The entry and the composition root

```ts
// index.ts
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

```ts
// app/mount-app.ts
import { createBrowserHistory } from "history";
import { createElement, StrictMode } from "react";

import { App } from "#web/app/App.tsx";
import { createAppRoot } from "#web/app/create-app-root.ts";
import RootElementMissingError from "#web/app/root-element-missing.error.ts";
import routeGuard from "#web/app/router/route-guard.ts";
import { startErrorTracker } from "#web/app/start-error-tracker.ts";
import IntervalScheduler from "#web/base/interval-scheduler.adapter.ts";
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import HttpClient from "#web/core/http/http-client.ts";
import BrowserPageHost from "#web/core/release/browser-page-host.adapter.ts";
import ReleaseFileSource from "#web/core/release/release-file-source.adapter.ts";
import ReleaseWatcher from "#web/core/release/release-watcher.ts";
import routeStore from "#web/core/route-store/route-store.ts";
import RouterHistory from "#web/core/router/router-history.ts";
import SessionService from "#web/core/session/session-service.ts";

const API_BASE_URL = "/api";

type Deps = Readonly<{ errorReporter: ErrorReporter }>;

/**
 * The composition root: it builds the app's services, connects and starts them in order, and
 * mounts the app. The entry loads it once the shell has painted; the order is the contract.
 */
export const mountApp = async ({ errorReporter }: Deps): Promise<void> => {
  const routerHistory = new RouterHistory({ baseHistory: createBrowserHistory() });
  const sessionService = new SessionService();
  const httpClient = new HttpClient({
    baseUrl: API_BASE_URL,
    errorReporter,
    fetchResponse: fetch.bind(window)
  });
  const releaseWatcher = new ReleaseWatcher(
    {
      releaseSource: ReleaseFileSource.open(),
      pageHost: BrowserPageHost.open(),
      scheduler: new IntervalScheduler(),
      // The app's own answer goes here: false while a leave blocker is active or an upload runs.
      getIsReloadSafe: () => true
    },
    { currentReleaseId: __RELEASE_ID__ }
  );

  // 1. The store's copy follows the history from the first accepted location.
  routerHistory.addEventListener("changed", routeState => routeStore.setRouteState(routeState));

  // 2. The session must be known before anything can be guarded.
  await sessionService.start();

  // 3. The guard checks the location the app opened on; no route has rendered yet.
  routerHistory.registerGuard(
    routeGuard.buildRouteGuard({ readSession: () => sessionService.readSnapshot() })
  );

  // 4. A change of who is signed in, or of what they may open, checks the current page again.
  sessionService.addEventListener("changed", () => routerHistory.recheckLocation());

  // 5. The watcher learns of newer releases; development has none.
  if (__RELEASE_ID__ !== "development") {
    releaseWatcher.start();
  }

  // 6. Only now do routes render; until here the page shows the first-load shell.
  const rootElement = document.getElementById("root");

  if (rootElement === null) {
    throw new RootElementMissingError("The page has no #root element");
  }

  // Signing out clears the session, and a full load leaves no state of the failed app behind.
  const signOutAndReload = (): void => {
    void sessionService.signOut().finally(() => location.assign("/"));
  };

  createAppRoot(rootElement, errorReporter).render(
    createElement(
      StrictMode,
      null,
      createElement(App, {
        errorReporter,
        httpClient,
        releaseWatcher,
        routerHistory,
        isAdmin: sessionService.readSnapshot().isAdmin,
        onSignOut: signOutAndReload
      })
    )
  );

  // 7. The tracker loads once the first view is idle, and receives what was reported until then.
  startErrorTracker(errorReporter);
};
```

```ts
// app/create-app-root.ts
import { createRoot, type Root } from "react-dom/client";

import { ErrorBoundary } from "#web/base/ErrorBoundary.tsx";
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import { showStartError } from "#web/skeleton/shell.ts";

/**
 * The app's React root. Every error React sees is reported once, here: a boundary's catch with
 * the boundary's name, and a render React retried. An error no boundary caught has unmounted the
 * app, so the shell's static error page takes its place.
 */
export const createAppRoot = (rootElement: HTMLElement, errorReporter: ErrorReporter): Root =>
  createRoot(rootElement, {
    onCaughtError: (error, { componentStack, errorBoundary }) => {
      errorReporter.report(error, {
        source: "boundary",
        componentStack,
        boundaryName: errorBoundary instanceof ErrorBoundary ? errorBoundary.props.name : undefined
      });
    },
    onUncaughtError: (error, { componentStack }) => {
      errorReporter.report(error, { source: "root", componentStack });
      showStartError();
    },
    onRecoverableError: (error, { componentStack }) => {
      errorReporter.report(error, { source: "recovered", componentStack });
    }
  });
```

```ts
// app/start-error-tracker.ts
import { loadChunk } from "#web/app/load-chunk.ts";
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import TrackerErrorSink from "#web/core/errors/tracker-error-sink.ts";

const IDLE_FALLBACK_DELAY_MS = 2000;

const runWhenIdle = (task: () => void): void => {
  if ("requestIdleCallback" in window) {
    requestIdleCallback(task);
  } else {
    setTimeout(task, IDLE_FALLBACK_DELAY_MS);
  }
};

/** Loads the error tracker once the first view is idle; it receives the reports made until then. */
export const startErrorTracker = (errorReporter: ErrorReporter): void => {
  runWhenIdle(() => {
    loadChunk(() => import("#web/app/error-tracker-client.adapter.ts"))
      .then(({ trackerClient }) => errorReporter.addSink(new TrackerErrorSink({ trackerClient })))
      .catch((error: unknown) => errorReporter.report(error, { source: "handled" }));
  });
};
```

```ts
// app/root-element-missing.error.ts
/** The page has no element to mount the app in: the HTML and the entry disagree. */
export default class RootElementMissingError extends Error {
  override readonly name = "RootElementMissingError";
}
```

- **One entry, one import.** `index.ts` is the page's app entry: it starts reporting, lets the shell
  paint, sets up the host, and loads the app through one `import()`. Everything that imports React,
  the router, or a service sits behind that import, so the shell paints before the app's code
  evaluates, and a module that reads the host when it loads finds it set up
  ([web-first-load.md § Bootstrap and handoff](../../build-architecture/references/web-first-load.md#bootstrap-and-handoff)).
  `index.ts` also holds the type root, which modules import only as types.
- **`app/mount-app.ts` is the composition root**: it builds every service, connects and starts them
  in the order of [router-history.md § 6](router-history.md#6-the-composition-root), creates the
  root, and mounts the app. It sits in `app/`, the layer that wires, which the naming checker reads
  as one (`--wiring-dir src/app`).
- **Reporting starts at the entry**, before the app loads: a failure while starting is reported and
  shows the shell's error page. The reporter and the listener are small and import nothing heavy, so
  the entry stays light.
- **The root options replace React's defaults.** `onCaughtError` replaces React's own console output
  of caught errors, which the console sink restores; `onUncaughtError` replaces React's report to
  the window. Without them, React 19 logs a caught error and reports an uncaught one to the window,
  where the listener would see it without its component stack.
- **`onRecoverableError`** hears a render React threw away and retried successfully, and hydration
  mismatches in a server-rendered app: worth a report, never a fallback.
- **The shell's error page is the last line.** `showStartError` recreates the shell's element when
  the handoff has removed it
  ([web-first-load.md § The shell](../../build-architecture/references/web-first-load.md#the-shell)),
  so it works both before the app mounts and after React has unmounted it.
- **`loadChunk` stays put offline.** A chunk that fails while the browser has no network is not a
  deploy, and a reload would show the browser's own error page, so the error goes to the boundary,
  whose fallback says to reconnect.

## Porting

- <a id="react-18-reporting"></a>**React 18's root takes only `onRecoverableError`.** The boundary
  reports from `componentDidCatch`, with the reporter from its context, and its
  `info.componentStack`; React 18's development build also reports a caught error to the window,
  which the reporter drops as already sent. An uncaught error unmounts the app and reaches the
  window, where the listener reports it and shows the shell's error page when the root is empty.
- **`react-error-boundary`**, when the repository has it, stays: `fallbackRender`, `onReset`,
  `resetKeys`, and `useErrorBoundary().showBoundary` are the roles of `renderFallback`, `onReset`,
  `resetKeysList`, and `useThrowToBoundary`. Its `onError` stays empty under React 19, since the
  root reports.
- <a id="query-cache-reset"></a>**A query cache** (TanStack Query) remembers a failed request: a
  query the page cannot do without sets `throwOnError`, and the page's boundary takes `reset` from
  `QueryErrorResetBoundary` as its `onReset`, so the retry fetches again. A mutation's failure stays
  inline. The query functions call the HttpClient, which reports.
- **The store's models** receive the HttpClient where the composition root builds the store, through
  the state library's own way of injecting a service (a thunk's extra argument, a store factory's
  parameter, a root store's constructor).
- **A desktop renderer** keeps the boundaries and the reporter. Its sink sends reports to the host
  process through the renderer's client, which logs them with the host's own; there are no chunks to
  reload, and the host restarts a renderer that crashed.
- **A server-rendered app** reports from the server separately; on the client, `hydrateRoot` takes
  the same options, and `onRecoverableError` hears the hydration mismatches.

## Review checklist

- One entry, `index.ts`, starts the reporter with the console sink and loads the app through one
  `import()` of `app/mount-app.ts`, the composition root; the tracker attaches when the first view
  is idle, its own global handlers off.
- The root is created with `onCaughtError`, `onUncaughtError`, and `onRecoverableError`, all
  reporting; an uncaught error shows the shell's error page.
- One listener for `error` and `unhandledrejection`; scripts from another origin load with CORS.
- Every request goes through the HttpClient, which reports a 5xx and a network failure while online;
  a hook that shows a failure itself reports it through `useErrorReporter`.
- Boundaries at three layers: the app's under the theme, the page's in the layout around Suspense
  keyed by the location, a widget's around a part that fails on its own. No boundary reports.
- A fallback uses no store, router, or request; says what to do by kind; retries a bug by mounting
  again, and reloads when offline, after a deploy replaced a chunk, or once a newer release is out;
  shows the error itself only in development.
- A hook hands a failure the view cannot survive to the boundary through state; every other failure
  is shown where it happened. No empty `catch`.
- Reports drop duplicates, cancellations, and noise, cap repeats, and carry the release, the path
  without its query, the source, the boundary, and the component stack.

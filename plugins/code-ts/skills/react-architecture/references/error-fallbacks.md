# React error boundaries and fallbacks

Details for [React Architecture](../SKILL.md).

Example order. [Reporting (§§ 1–5)](error-reporting.md),
[API client (§ 6)](request-errors.md#6-the-api-client),
[Boundary (§ 7)](error-fallbacks.md#7-the-boundary),
[Failures outside render (§ 8)](request-errors.md#8-failures-outside-render),
[Fallbacks and layers (§§ 9–10)](error-fallbacks.md#9-error-kinds-and-fallbacks),
[Startup (§ 11)](error-startup.md), [Tests (§ 12)](error-tests.md).

## Contents

- [7. The boundary](#7-the-boundary)
- [9. Error kinds and fallbacks](#9-error-kinds-and-fallbacks)
- [10. The layers](#10-the-layers)

## 7. The boundary

```tsx
// base/ErrorBoundary.tsx
import { Component, type ReactNode } from "react";

import { toError } from "#web/base/to-error.ts";

export type FallbackProps = Readonly<{ error: Error; resetBoundary: () => void }>;

type Props = Readonly<{
  /** The layer it guards ("app", "page", "video-player"), named in every report it causes. */
  name: string;
  renderFallback: (fallbackProps: FallbackProps) => ReactNode;
  /** A change of any key clears the error: a page's boundary passes the location. */
  resetKeysList?: readonly unknown[];
  /** Runs before the subtree mounts again, to clear what failed (a cached request). */
  onReset?: () => void;
  children?: ReactNode;
}>;

type State = Readonly<{ error: Error | null }>;

const getIsKeyChanged = (
  previousKeysList: readonly unknown[] = [],
  keysList: readonly unknown[] = []
): boolean =>
  previousKeysList.length !== keysList.length ||
  previousKeysList.some((key, keyIdx) => !Object.is(key, keysList[keyIdx]));

/**
 * Shows its fallback in place of a subtree that threw while rendering. React catches render errors
 * only in a class, so this is the app's one class component. It reports nothing itself: the root's
 * `onCaughtError` reports every caught error once, with this boundary's name.
 */
export class ErrorBoundary extends Component<Props, State> {
  static readonly displayName = "ErrorBoundary";

  static getDerivedStateFromError(error: unknown): State {
    return { error: toError(error) };
  }

  override readonly state: State = { error: null };

  readonly #resetBoundary = (): void => {
    this.props.onReset?.();
    this.setState({ error: null });
  };

  override componentDidUpdate(previousProps: Props, previousState: State): void {
    // An error caught in this update stays; a key that changes after it clears it.
    if (
      previousState.error !== null &&
      getIsKeyChanged(previousProps.resetKeysList, this.props.resetKeysList)
    ) {
      this.#resetBoundary();
    }
  }

  override render(): ReactNode {
    const { error } = this.state;

    if (error === null) {
      return this.props.children;
    }

    return this.props.renderFallback({ error, resetBoundary: this.#resetBoundary });
  }
}
```

- **A class, by React's rule.** Only a class component can catch: `getDerivedStateFromError` turns
  the error into state, and the next render shows the fallback. It is the app's one class component;
  the checker allows a framework's component base in a `.tsx` file, and an `override` method keeps
  its base's name (`code-standards` § Composition only).
- **It reports nothing.** React 19 passes every caught error to the root's `onCaughtError` with the
  boundary that caught it, so the boundary keeps no `componentDidCatch`
  ([§ 11](error-startup.md#11-the-entry-and-the-composition-root)).
- **`name` says which layer failed** in every report: `app`, `page`, or the widget's own name.
- **Reset by key or by hand.** A change of any key clears the error, but only one caught before the
  change: navigating into a broken page keeps its fallback, and navigating away clears it.
  `resetBoundary` mounts the subtree again, so a page's model is created anew and reads again.
- **`onReset` clears what would fail again**: a query cache that holds the failed request
  ([Porting](error-startup.md#porting)).
- **`renderFallback` takes the error and the reset**, and closes over anything else a layer passes
  (the app's sign-out).

## 9. Error kinds and fallbacks

```ts
// app/comp/errors/get-error-kind.ts
import { getIsChunkLoadError } from "#web/app/load-chunk.ts";

/** What went wrong, as the person can act on it. */
export type ErrorKind = "offline" | "release" | "bug";

type ErrorSituation = Readonly<{ isOnline: boolean; hasNewRelease: boolean }>;

/**
 * Offline explains any failure, and reconnecting is the fix. A chunk that failed online is a file a
 * deploy replaced, and any failure once a newer release is out may be this page's old code meeting
 * the new API: a reload fixes both. Anything else is a bug.
 */
export const getErrorKind = (
  error: Error,
  { isOnline, hasNewRelease }: ErrorSituation
): ErrorKind => {
  if (!isOnline) return "offline";

  return hasNewRelease || getIsChunkLoadError(error) ? "release" : "bug";
};
```

```ts
// core/release/release-watcher-context.ts
import { createContext } from "react";

import type { Web } from "@acme/app-web";

/** The app's ReleaseWatcher, for the views that offer the newer release. */
export default createContext<Web.Core.Release.ReleaseWatcher.INSTANCE | null>(null);
```

```tsx
// core/release/useReleaseWatcher.tsx
import { useContext } from "react";

import type { Web } from "@acme/app-web";
import ContextMissingError from "#web/base/context-missing.error.ts";
import releaseWatcherContext from "#web/core/release/release-watcher-context.ts";

export function useReleaseWatcher(): Web.Core.Release.ReleaseWatcher.INSTANCE {
  const releaseWatcher = useContext(releaseWatcherContext);

  if (releaseWatcher === null) {
    throw new ContextMissingError("useReleaseWatcher ran outside the app's release provider");
  }

  return releaseWatcher;
}
```

```tsx
// app/comp/errors/useErrorKind.tsx
import { getErrorKind, type ErrorKind } from "#web/app/comp/errors/get-error-kind.ts";
import { useNewReleaseId } from "#web/app/release/useNewReleaseId.tsx";
import { useIsOnline } from "#web/base/useIsOnline.tsx";
import { useReleaseWatcher } from "#web/core/release/useReleaseWatcher.tsx";

/** The error's kind as things stand, again when the network or the release changes. */
export const useErrorKind = (error: Error): ErrorKind => {
  const isOnline = useIsOnline();
  const hasNewRelease = useNewReleaseId(useReleaseWatcher()) !== null;

  return getErrorKind(error, { isOnline, hasNewRelease });
};
```

```tsx
// base/useIsOnline.tsx
import { useSyncExternalStore } from "react";

const subscribeToNetwork = (storeListener: () => void): (() => void) => {
  window.addEventListener("online", storeListener);
  window.addEventListener("offline", storeListener);

  return () => {
    window.removeEventListener("online", storeListener);
    window.removeEventListener("offline", storeListener);
  };
};

const readIsOnline = (): boolean => navigator.onLine;

/** Whether the browser has a network, following it as it comes and goes. */
export const useIsOnline = (): boolean => useSyncExternalStore(subscribeToNetwork, readIsOnline);
```

```ts
// app/comp/errors/reload-page.ts
/** A full load: fresh state, fresh files, and React's cache of failed lazy imports gone. */
export const reloadPage = (): void => {
  location.reload();
};
```

```tsx
// app/comp/errors/ErrorPanel.tsx
import type React from "react";
import { useId } from "react";

import errorsConfig from "#web/config/errors.config.ts";

type Props = Readonly<{
  title: string;
  description: string;
  error: Error;
  /** `page` fills the content area; `compact` sits in a widget's place. */
  size: "page" | "compact";
  /** The actions: buttons that reload, retry, or sign out. */
  children: React.ReactNode;
}>;

/** Says what failed and what the person can do; shows the error itself in development only. */
export const ErrorPanel: React.FC<Props> = ({ title, description, error, size, children }) => {
  const titleId = useId();

  return (
    <section role="alert" aria-labelledby={titleId} className={`error-panel error-panel--${size}`}>
      <h2 id={titleId}>{title}</h2>
      <p>{description}</p>
      {errorsConfig.IS_DETAIL_SHOWN && <pre>{error.stack ?? error.message}</pre>}
      <div className="error-panel__actions">{children}</div>
    </section>
  );
};

ErrorPanel.displayName = "ErrorPanel";
```

```tsx
// app/comp/errors/AppErrorFallback.tsx
import type React from "react";

import { ErrorPanel } from "#web/app/comp/errors/ErrorPanel.tsx";
import { reloadPage } from "#web/app/comp/errors/reload-page.ts";
import { useErrorKind } from "#web/app/comp/errors/useErrorKind.tsx";
import type { FallbackProps } from "#web/base/ErrorBoundary.tsx";

const KIND_MESSAGES_MAP = {
  offline: { title: "You're offline", description: "Reload once you're back online." },
  release: { title: "A new version is out", description: "Reload to open it." },
  bug: {
    title: "Something went wrong",
    description: "Reload the page. If it happens again, sign out and back in."
  }
} as const;

type Props = FallbackProps & Readonly<{ onSignOut: () => void }>;

/**
 * The app's last fallback, in place of everything under the theme. It uses nothing that may have
 * failed: no store, no router, no request. Reloading is its reset, since the app's state may be
 * what broke, and signing out clears what a reload keeps.
 */
export const AppErrorFallback: React.FC<Props> = ({ error, onSignOut }) => {
  const kind = useErrorKind(error);

  return (
    <ErrorPanel {...KIND_MESSAGES_MAP[kind]} error={error} size="page">
      <button type="button" onClick={reloadPage}>
        Reload
      </button>
      {kind === "bug" && (
        <button type="button" onClick={onSignOut}>
          Sign out
        </button>
      )}
    </ErrorPanel>
  );
};

AppErrorFallback.displayName = "AppErrorFallback";
```

```tsx
// app/comp/errors/SectionErrorFallback.tsx
import type React from "react";

import { ErrorPanel } from "#web/app/comp/errors/ErrorPanel.tsx";
import { reloadPage } from "#web/app/comp/errors/reload-page.ts";
import { useErrorKind } from "#web/app/comp/errors/useErrorKind.tsx";
import type { FallbackProps } from "#web/base/ErrorBoundary.tsx";

const KIND_MESSAGES_MAP = {
  offline: { title: "You're offline", description: "This needs the network. Reload once online." },
  release: { title: "A new version is out", description: "Reload to load this part of it." },
  bug: { title: "This part failed", description: "Try again; the rest of the app still works." }
} as const;

type Props = FallbackProps & Readonly<{ size: "page" | "compact" }>;

/**
 * The fallback of a page or a widget, inside the frame that stays. A bug is retried by mounting
 * the part again, with a fresh model; a chunk that failed is retried only by a reload, since
 * `lazy()` keeps its failed import.
 */
export const SectionErrorFallback: React.FC<Props> = ({ error, resetBoundary, size }) => {
  const kind = useErrorKind(error);

  return (
    <ErrorPanel {...KIND_MESSAGES_MAP[kind]} error={error} size={size}>
      {kind === "bug" ? (
        <button type="button" onClick={resetBoundary}>
          Try again
        </button>
      ) : (
        <button type="button" onClick={reloadPage}>
          Reload
        </button>
      )}
    </ErrorPanel>
  );
};

SectionErrorFallback.displayName = "SectionErrorFallback";
```

- **Three kinds, each with its own fix.** Offline, nothing works until the network returns. A chunk
  that failed online was replaced by a deploy, and `loadChunk` has already reloaded once, or could
  not because storage is unavailable
  ([`loadChunk`](../../build-architecture/references/web-chunks.md#lazy-chunks-and-a-deploy)).
  Anything else is a bug, unless a newer release is out: then this page's old code may be meeting
  the new API, which a retry runs into again and a reload fixes. The fallback follows the network
  and the
  [release watcher](../../build-architecture/references/web-release-watcher.md#release-subscription)
  as they change.
- **A retry mounts the part again; a reload starts over.** `lazy()` caches a rejected import, so
  "Try again" after a chunk failure would render the same failure. The suite checks this.
- **The app's fallback reloads, never resets.** The store, the router, or the session may be what
  broke, and mounting them again keeps their state. Its "Sign out" clears the session and what it
  stored, for a failure that survives a reload, through a full page load.
- **The person reads what to do, never the error.** The message and stack show only in a development
  build; in production they go to the tracker. A support contact, when the app has one, goes in the
  app's fallback.
- **`role="alert"`** announces the fallback, labelled by its heading.

## 10. The layers

```tsx
// app/App.tsx
import type React from "react";

import { AppErrorFallback } from "#web/app/comp/errors/AppErrorFallback.tsx";
import { StoreProvider } from "#web/app/providers/StoreProvider.tsx";
import { ThemeProvider } from "#web/app/providers/ThemeProvider.tsx";
import { AppRoutes } from "#web/app/router/AppRoutes.tsx";
import { ErrorBoundary } from "#web/base/ErrorBoundary.tsx";
import errorReporterContext from "#web/core/errors/error-reporter-context.ts";
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import httpClientContext from "#web/core/http/http-client-context.ts";
import type HttpClient from "#web/core/http/http-client.ts";
import releaseWatcherContext from "#web/core/release/release-watcher-context.ts";
import { HistoryRouter } from "#web/core/router/components/HistoryRouter.tsx";
import type { Web } from "#web/index.ts";

type Props = Readonly<{
  errorReporter: ErrorReporter;
  httpClient: HttpClient;
  releaseWatcher: Web.Core.Release.ReleaseWatcher.INSTANCE;
  routerHistory: Web.Core.Router.RouterHistory.INSTANCE;
  isAdmin: boolean;
  onSignOut: () => void;
}>;

/**
 * The providers. The services the composition root built come first, so every hook and fallback
 * can reach them; the app's boundary sits under what its fallback needs to look right (the theme)
 * and above everything that can fail: the store, the router, the pages.
 */
export const App: React.FC<Props> = ({
  errorReporter,
  httpClient,
  releaseWatcher,
  routerHistory,
  isAdmin,
  onSignOut
}) => (
  <errorReporterContext.Provider value={errorReporter}>
    <httpClientContext.Provider value={httpClient}>
      <releaseWatcherContext.Provider value={releaseWatcher}>
        <ThemeProvider>
          <ErrorBoundary
            name="app"
            renderFallback={fallbackProps => (
              <AppErrorFallback {...fallbackProps} onSignOut={onSignOut} />
            )}
          >
            <StoreProvider>
              <HistoryRouter routerHistory={routerHistory}>
                <AppRoutes isAdmin={isAdmin} />
              </HistoryRouter>
            </StoreProvider>
          </ErrorBoundary>
        </ThemeProvider>
      </releaseWatcherContext.Provider>
    </httpClientContext.Provider>
  </errorReporterContext.Provider>
);

App.displayName = "App";
```

```tsx
// app/router/layouts/MainLayout.tsx
import type React from "react";
import { Suspense } from "react";

import { SectionErrorFallback } from "#web/app/comp/errors/SectionErrorFallback.tsx";
import { ErrorBoundary, type FallbackProps } from "#web/base/ErrorBoundary.tsx";
import { Outlet } from "#web/core/router/components/Route.tsx";
import { useLocationUrl } from "#web/core/router/hooks/useRoutePayload.tsx";

const renderPageFallback = (fallbackProps: FallbackProps): React.ReactNode => (
  <SectionErrorFallback {...fallbackProps} size="page" />
);

/**
 * The frame of the signed-in app. A page that fails shows its fallback inside the frame, so the
 * navigation stays; going to another location clears it.
 */
export const MainLayout: React.FC = () => {
  const locationUrl = useLocationUrl();

  return (
    <div className="app-frame">
      <nav aria-label="Main" />
      <ErrorBoundary name="page" renderFallback={renderPageFallback} resetKeysList={[locationUrl]}>
        <Suspense fallback={<div role="status">Loading</div>}>
          <Outlet />
        </Suspense>
      </ErrorBoundary>
    </div>
  );
};

MainLayout.displayName = "MainLayout";
```

```tsx
// app/pages/video/sections/VideoPlayerSection.tsx
import type React from "react";
import { lazy, Suspense } from "react";

import { SectionErrorFallback } from "#web/app/comp/errors/SectionErrorFallback.tsx";
import { loadChunk } from "#web/app/load-chunk.ts";
import { ErrorBoundary, type FallbackProps } from "#web/base/ErrorBoundary.tsx";

const VideoPlayer = lazy(() =>
  loadChunk(() => import("#web/app/comp/player/VideoPlayer.tsx")).then(module => ({
    default: module.VideoPlayer
  }))
);

const renderPlayerFallback = (fallbackProps: FallbackProps): React.ReactNode => (
  <SectionErrorFallback {...fallbackProps} size="compact" />
);

type Props = Readonly<{ sourceUrl: string }>;

/** The player has a boundary of its own: when it fails, the rest of the page still works. */
export const VideoPlayerSection: React.FC<Props> = ({ sourceUrl }) => (
  <ErrorBoundary
    name="video-player"
    renderFallback={renderPlayerFallback}
    resetKeysList={[sourceUrl]}
  >
    <Suspense fallback={<div role="status">Loading the player</div>}>
      <VideoPlayer sourceUrl={sourceUrl} />
    </Suspense>
  </ErrorBoundary>
);

VideoPlayerSection.displayName = "VideoPlayerSection";
```

- **The services' providers come first**, so every hook and every fallback, the app's included,
  reaches them.
- **The app's boundary sits under the theme** its fallback needs to look right, and above the store,
  the router, and the pages. `ThemeProvider` and `StoreProvider` stand for the repository's own; a
  provider that cannot fail goes above the boundary, one that loads or computes below it.
- <a id="page-boundary"></a>**The page's boundary sits in the layout, around the Suspense
  boundary**, so a page's chunk that fails to load is caught there too, and the location is its key.
  See the [React 18 reporting exception](error-startup.md#react-18-reporting).
- **A widget gets a boundary when it fails on its own**: a third-party player or editor, a heavy
  library loaded lazily, a chart over data the page does not check. Its key is its input, so a new
  source tries again.
- **Not every component gets one.** A boundary around each small part hides failures behind many
  small fallbacks and costs a layer of tree each; the three layers cover what a person can act on.

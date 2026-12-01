# The router’s React interface

Details for [React Architecture](../SKILL.md).

Example order. [Routes](router-routes.md), [History and guard](router-history.md),
[React binding](router-react.md), [Pages](router-pages.md), [Tests](router-tests.md).

## Contents

- [8. The React binding](#8-the-react-binding)
- [9. Hooks](#9-hooks)
- [10. Page state in the query](#10-page-state-in-the-query)
- [11. Leaving with unsaved work](#11-leaving-with-unsaved-work)
- [12. Components](#12-components)

## 8. The React binding

```ts
// core/router/router-history-context.ts
import { createContext } from "react";

import type { Web } from "#web/index.ts";

/** The app's RouterHistory, for the hooks that need more than React Router gives (blocking). */
export default createContext<Web.Core.Router.RouterHistory.INSTANCE | null>(null);
```

```tsx
// core/router/hooks/useAcceptedUpdate.tsx
import type { Update } from "history";
import { useCallback, useSyncExternalStore } from "react";

import type { Web } from "#web/index.ts";

/** The last accepted location and action; renders again only when the guard accepts a new one. */
export function useAcceptedUpdate(routerHistory: Web.Core.Router.RouterHistory.INSTANCE): Update {
  const subscribe = useCallback(
    (onStoreChange: () => void) => routerHistory.listen(onStoreChange),
    [routerHistory]
  );
  const getSnapshot = useCallback(() => routerHistory.getAccepted(), [routerHistory]);

  return useSyncExternalStore(subscribe, getSnapshot);
}
```

```tsx
// core/router/hooks/useRouterHistory.tsx
import { useContext } from "react";

import type { Web } from "#web/index.ts";
import routerHistoryContext from "#web/core/router/router-history-context.ts";
import RouterContextMissingError from "#web/core/router/router-context-missing.error.ts";

export function useRouterHistory(): Web.Core.Router.RouterHistory.INSTANCE {
  const routerHistory = useContext(routerHistoryContext);

  if (routerHistory === null) {
    throw new RouterContextMissingError("a router hook ran outside HistoryRouter");
  }

  return routerHistory;
}
```

```tsx
// core/router/components/HistoryRouter.tsx
import type React from "react";
import { Router } from "react-router-dom";

import type { Web } from "#web/index.ts";
import { useAcceptedUpdate } from "#web/core/router/hooks/useAcceptedUpdate.tsx";
import routerHistoryContext from "#web/core/router/router-history-context.ts";

type Props = {
  routerHistory: Web.Core.Router.RouterHistory.INSTANCE;
  basename?: string;
  children: React.ReactNode;
};

/** React Router's low-level Router, fed by the app's RouterHistory instead of its own. */
export const HistoryRouter: React.FC<Props> = ({ routerHistory, basename, children }) => {
  const { action, location } = useAcceptedUpdate(routerHistory);

  return (
    <routerHistoryContext.Provider value={routerHistory}>
      <Router
        basename={basename}
        navigationType={action}
        location={location}
        navigator={routerHistory}
      >
        {children}
      </Router>
    </routerHistoryContext.Provider>
  );
};

HistoryRouter.displayName = "HistoryRouter";
```

- `useSyncExternalStore` reads the accepted location without tearing; the snapshot is one object per
  accepted location, so React renders again only when the guard accepts a new one.
- The context carries `RouterHistory` for what React Router does not expose, the blocker; React
  Router's own hooks (`useLocation`, `useNavigate`) read the location it was given.

## 9. Hooks

| Need                                    | Hook                                                  |
| --------------------------------------- | ----------------------------------------------------- |
| Go to a route                           | `useNavigate()` → `navigate(payload, { replace? })`   |
| Back and forward                        | `useBack()`, `useForward()`                           |
| Leave the app                           | `useNavigateExternal()`, typed to refuse every `Path` |
| The current route, anywhere             | `useRoutePayload()`, `useLocationUrl()`               |
| Whether the route is one of a set       | `useIsRoute(pathsList)`                               |
| Whether the route is in a zone or below | `useIsWithin(prefixesList)`                           |
| A page's params (and its zone layout's) | `usePathParams(path)`                                 |
| A page's query, raw or parsed           | `useQueryParams(path, parseQuery?)`                   |
| Change part of the page's query         | `useQueryUpdate(path)` → `updateQuery(patch)`         |
| Keep unsaved work                       | `useLeaveBlocker(isEnabled)`                          |

```tsx
// core/router/hooks/useNavigate.tsx
import { useCallback } from "react";
import { useNavigate as useRouterNavigate } from "react-router-dom";

import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";

type NavigateOptions = { replace?: boolean };
type Navigate = <P extends Web.Core.Router.Path>(
  to: Web.Core.Router.Payload<P>,
  options?: NavigateOptions
) => void;

/** Goes to a declared route; `replace` for a step Back should skip (a redirect, a filter). */
export function useNavigate(): Navigate {
  const navigate = useRouterNavigate();

  return useCallback<Navigate>(
    (to, options) => {
      void navigate(routeCodec.formatUrl(to), { replace: options?.replace ?? false });
    },
    [navigate]
  );
}

export function useBack(): () => void {
  const navigate = useRouterNavigate();

  return useCallback(() => {
    void navigate(-1);
  }, [navigate]);
}

export function useForward(): () => void {
  const navigate = useRouterNavigate();

  return useCallback(() => {
    void navigate(1);
  }, [navigate]);
}
```

```tsx
// core/router/hooks/useNavigateExternal.tsx
import { useCallback } from "react";

import type { Web } from "#web/index.ts";

/** Any URL but a declared route: those go through `useNavigate`, typed. */
type ExternalUrl<U extends string> = U extends Web.Core.Router.Path ? never : U;

type NavigateExternal = <U extends string>(to: {
  url: ExternalUrl<U>;
  query?: Record<string, string>;
  replace?: boolean;
}) => void;

/** Leaves the app: a full page load of another site, a server page, or a sign-in provider. */
export function useNavigateExternal(): NavigateExternal {
  return useCallback<NavigateExternal>(({ url, query, replace }) => {
    const target = new URL(url, window.location.origin);

    for (const [queryKey, queryValue] of Object.entries(query ?? {})) {
      target.searchParams.set(queryKey, queryValue);
    }

    if (replace === true) {
      window.location.replace(target);
    } else {
      window.location.assign(target);
    }
  }, []);
}
```

```tsx
// core/router/hooks/useRoutePayload.tsx
import { useMemo } from "react";
import { useLocation } from "react-router-dom";

import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";

/** The current route as a payload; for components that live across routes (a header, a menu). */
export function useRoutePayload(): Web.Core.Router.Payload {
  const location = useLocation();

  return useMemo(() => routeCodec.parseLocation(location), [location]);
}

/** The location as the browser shows it, path and query, for a link that stays where it is. */
export function useLocationUrl(): string {
  const { pathname, search } = useLocation();

  return `${pathname}${search}`;
}

/** Whether the current route is one of `pathsList`; pass a module-level list (a dependency). */
export function useIsRoute(pathsList: readonly Web.Core.Router.Path[]): boolean {
  const { path } = useRoutePayload();

  return useMemo(() => pathsList.includes(path), [path, pathsList]);
}

/** Whether the current route is one of `prefixesList` or under one: a zone, a section, a tab. */
export function useIsWithin(prefixesList: readonly Web.Core.Router.Path[]): boolean {
  const { path } = useRoutePayload();

  return useMemo(
    () => prefixesList.some(prefixPath => routeCodec.getIsUnder({ path, prefixPath })),
    [path, prefixesList]
  );
}
```

```tsx
// core/router/hooks/usePathParams.tsx
import { useMemo } from "react";
import { useLocation } from "react-router-dom";

import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";
import RouteMismatchError from "#web/core/router/route-mismatch.error.ts";

/**
 * `path`'s params, on `path` or any route under it: a page reads its own, a zone's layout reads the
 * owner id on every page of the zone. Anywhere else it throws: the component is mounted wrong.
 */
export function usePathParams<P extends Web.Core.Router.PathWithParams>(
  path: P
): Web.Core.Router.ParamsOf<P> {
  const location = useLocation();
  const paramsMap = useMemo(() => routeCodec.readParams({ location, path }), [location, path]);

  if (paramsMap === null) {
    throw new RouteMismatchError(`${location.pathname} is not ${path} or a route under it`);
  }

  return paramsMap;
}
```

```tsx
// core/router/hooks/useQueryParams.tsx
import { useMemo } from "react";
import { useLocation } from "react-router-dom";

import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";
import RouteMismatchError from "#web/core/router/route-mismatch.error.ts";

type QueryOf<P extends Web.Core.Router.PathWithQuery> = Web.Core.Router.QueryOf<P>;

/** The page's declared query keys, each a string or absent. */
export function useQueryParams<P extends Web.Core.Router.PathWithQuery>(path: P): QueryOf<P>;
/** The same, through `parseQuery` (numbers, enums, defaults); pass a module-level function. */
export function useQueryParams<P extends Web.Core.Router.PathWithQuery, T>(
  path: P,
  parseQuery: (queryMap: QueryOf<P>) => T
): T;
export function useQueryParams<P extends Web.Core.Router.PathWithQuery, T>(
  path: P,
  parseQuery?: (queryMap: QueryOf<P>) => T
): QueryOf<P> | T {
  const location = useLocation();
  const queryMap = useMemo(() => routeCodec.readQuery({ location, path }), [location, path]);

  if (queryMap === null) {
    throw new RouteMismatchError(`${location.pathname} is not ${path}`);
  }

  return useMemo(
    () => (parseQuery === undefined ? queryMap : parseQuery(queryMap)),
    [parseQuery, queryMap]
  );
}
```

- **A page names its route once** (`const PROJECT_PATH = "…" satisfies Web.Core.Router.Path`) and
  hands it to every hook, so the hook's answer is typed to that route.
- **A page hook off its route throws** `RouteMismatchError`: the component is mounted where it does
  not belong, and an error boundary shows it. A component that lives across routes (a header, a
  menu) reads `useRoutePayload`, `useIsRoute`, or `useIsWithin` instead.
- **What a hook takes as a dependency is stable**: a parse function and a list of paths are
  module-level values, never inline.
- **Leaving the app is a page load**: `useNavigateExternal` assigns `window.location`, and its URL
  type refuses a declared route, which must go through `useNavigate`, typed.

## 10. Page state in the query

The query hooks use the [keys accepted by the route](router-routes.md#1-the-route-list).

```tsx
// core/router/hooks/useQueryUpdate.tsx
import { useCallback } from "react";
import { useLocation } from "react-router-dom";

import type { Web } from "#web/index.ts";
import { useNavigate } from "#web/core/router/hooks/useNavigate.tsx";
import routeCodec from "#web/core/router/route-codec.ts";

type QueryPatch<P extends Web.Core.Router.PathWithQuery> = {
  [K in keyof Web.Core.Router.QueryOf<P>]?: string | null;
};

type UpdateQuery<P extends Web.Core.Router.PathWithQuery> = (
  queryPatch: QueryPatch<P>,
  options?: { push?: boolean }
) => void;

/**
 * Changes some of the page's query and keeps the rest: a filter, a tab, an open dialog. It replaces
 * by default, so Back leaves the page instead of undoing each change. `null` removes a key.
 */
export function useQueryUpdate<P extends Web.Core.Router.PathWithQuery>(path: P): UpdateQuery<P> {
  const location = useLocation();
  const navigate = useNavigate();

  return useCallback<UpdateQuery<P>>(
    (queryPatch, options) => {
      const current = routeCodec.parseLocation(location);

      if (current.path !== path) {
        return;
      }

      const queryMap: Record<string, string> = { ...("query" in current ? current.query : {}) };

      const patchMap: Partial<Record<string, string | null>> = queryPatch;

      for (const [queryKey, queryValue] of Object.entries(patchMap)) {
        if (queryValue === null || queryValue === undefined) {
          delete queryMap[queryKey];
        } else {
          queryMap[queryKey] = queryValue;
        }
      }

      navigate({ ...current, query: queryMap } as Web.Core.Router.Payload, {
        replace: options?.push !== true
      });
    },
    [location, navigate, path]
  );
}
```

- **What the person would share or reload into lives in the query**: the tab, the filters and sort,
  the page number, the open dialog and the selected item (`details`, `select`). A copy of the URL
  opens the same view; local state holds only what nobody would share
  ([§ State](../SKILL.md#state)).
- **A change of page state replaces**, so Back leaves the page instead of stepping through each
  filter; `{ push: true }` is for a step Back should undo, such as opening an item the person reads
  as a page of its own.
- An update keeps the keys it does not name, and `null` removes one.

## 11. Leaving with unsaved work

See the watcher's
[`getIsReloadSafe` contract](../../build-architecture/references/web-release-watcher.md#reload-safety).

```tsx
// core/router/hooks/useLeaveBlocker.tsx
import type { Transition } from "history";
import { useCallback, useEffect, useMemo, useRef, useState } from "react";

import { useRouterHistory } from "#web/core/router/hooks/useRouterHistory.tsx";

type LeaveBlocker = {
  /** A navigation is waiting: the page shows its own "leave without saving?" dialog. */
  isBlocked: boolean;
  /** Lets the waiting navigation through, a push or a Back alike. */
  confirmLeave: () => void;
  /** Stays on the page; the next navigation is stopped again. */
  cancelLeave: () => void;
};

/** While `isEnabled` (unsaved work, an upload in flight), stops every navigation away. */
export function useLeaveBlocker(isEnabled: boolean): LeaveBlocker {
  const routerHistory = useRouterHistory();
  const [transition, setTransition] = useState<Transition | null>(null);
  const unblockRef = useRef<(() => void) | null>(null);

  useEffect(() => {
    if (!isEnabled) {
      return;
    }

    unblockRef.current = routerHistory.block(blockedTransition => {
      setTransition(blockedTransition);
    });

    return () => {
      unblockRef.current?.();
      unblockRef.current = null;
    };
  }, [isEnabled, routerHistory]);

  const confirmLeave = useCallback(() => {
    if (transition === null) {
      return;
    }

    unblockRef.current?.();
    unblockRef.current = null;
    setTransition(null);
    transition.retry();
  }, [transition]);

  const cancelLeave = useCallback(() => {
    setTransition(null);
  }, []);

  return useMemo(
    () => ({ isBlocked: transition !== null, confirmLeave, cancelLeave }),
    [cancelLeave, confirmLeave, transition]
  );
}
```

- While enabled, every navigation away stops: a link, Back, a redirect. The page renders its own
  dialog while `isBlocked`; `confirmLeave` lifts the block and retries the stopped transition, push
  or pop alike; `cancelLeave` stays.
- The base history also asks before the tab closes or reloads while a block is on.
- It is built on `RouterHistory.block`, the app's own history, never on React Router internals.

## 12. Components

```tsx
// core/router/components/Link.tsx
import type React from "react";
import type { LinkProps, NavLinkProps } from "react-router-dom";
import { Link as RouterLink, NavLink as RouterNavLink } from "react-router-dom";

import type { Web } from "#web/index.ts";
import { useLocationUrl } from "#web/core/router/hooks/useRoutePayload.tsx";
import routeCodec from "#web/core/router/route-codec.ts";

type Props = Omit<LinkProps, "to"> & {
  /** A declared route; `null` links to where the person already is. */
  to: Web.Core.Router.Payload | null;
};

export const Link: React.FC<Props> = ({ to, ...linkProps }) => {
  const locationUrl = useLocationUrl();

  return <RouterLink to={to === null ? locationUrl : routeCodec.formatUrl(to)} {...linkProps} />;
};

Link.displayName = "Link";

type NavLinkPropsTyped = Omit<NavLinkProps, "to"> & { to: Web.Core.Router.Payload | null };

/** A link that knows whether it is active, for menus and tabs. */
export const NavLink: React.FC<NavLinkPropsTyped> = ({ to, ...navLinkProps }) => {
  const locationUrl = useLocationUrl();

  return (
    <RouterNavLink to={to === null ? locationUrl : routeCodec.formatUrl(to)} {...navLinkProps} />
  );
};

NavLink.displayName = "NavLink";
```

```tsx
// core/router/components/Route.tsx
import type React from "react";
import type { PathRouteProps } from "react-router-dom";
import { Outlet, Route as RouterRoute, Routes } from "react-router-dom";

import type { Web } from "#web/index.ts";

type Props = Omit<PathRouteProps, "path"> & { path?: Web.Core.Router.Path | "*" };

// `Routes` reads its children by component identity, so the typed Route is React Router's own,
// retyped: a path outside the route list fails typecheck. A route without a path is a layout.
export const Route = RouterRoute as React.FC<Props>;

export { Outlet, Routes };
```

- `Link` and `NavLink` take a payload; `to={null}` links to where the person already is.
- `Route` is React Router's own, retyped: `Routes` reads its children by identity, so a wrapper
  component would not work. A path outside the list fails typecheck; a route without a path is a
  layout.

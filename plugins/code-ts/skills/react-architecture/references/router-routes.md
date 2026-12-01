# Web app router

Details for [React Architecture](../SKILL.md).

Example order. [Routes](router-routes.md), [History and guard](router-history.md),
[React binding](router-react.md), [Pages](router-pages.md), [Tests](router-tests.md).

## Contents

- [The idea](#the-idea)
- [Files](#files)
- [1. The route list](#1-the-route-list)
- [2. Types](#2-types)
- [3. The route codec](#3-the-route-codec)

A complete router for a web app, built over React Router's low-level `Router` and a `history`
object, for [§ Routing and overlays](../SKILL.md#routing-and-overlays). Every module below
typechecks against React Router 7 and `history` 5, and the
[suites at the end](router-tests.md#16-tests) pass. It holds with any state library: the router owns
navigation, and the store only keeps a copy for selectors. `@acme/app-web` and its type root `Web`
stand for the app's package and namespace; `EventerBase` is the event lib's (`code-architecture` §
Lib roles).

## The idea

1. **Every route is declared once**, in one list in `config/`: its pattern, the query keys it
   accepts, and the zone it belongs to. All route types are inferred from that list.
2. **A route is a payload**, `{ path, params, query }`. Pages, links, the guard, and the store pass
   payloads; only the route codec turns a payload into a URL and a location into a payload.
3. **The app owns the history.** One `RouterHistory` wraps the browser's history and feeds React
   Router. A location reaches React Router, the store, and every listener only after the guard has
   accepted it, so no page ever renders on a location that is about to be refused.
4. **One guard decides access**, as a pure function of the target and a session snapshot. A refusal
   replaces the location, so Back never returns to it; a refused location stays in the history's log
   as a `GUARD` entry.
5. **The start order is a contract**: the store's copy subscribes, the session starts, the guard
   registers and checks the opening location, and only then do routes render.
6. **The store keeps a copy; the router navigates.** The history's `changed` event updates one copy
   of the route that selectors read. Nothing navigates by writing the store.
7. **Pages read the route through typed hooks** that name their route once, and keep page state
   (tabs, filters, an open dialog) in the query, replaced rather than pushed.
8. **Nothing but `core/router/` imports React Router or `history`**: lint bans both imports
   elsewhere, so the typed layer cannot be bypassed.

```mermaid
flowchart LR
  browser["Browser history"] --> history["RouterHistory"]
  history -->|"parse location"| codec["Route codec"]
  history -->|"to, from, log"| guard["Guard (app/router)"]
  guard -->|"redirect: replace"| browser
  guard -->|"accept"| history
  history -->|"accepted location"| router["React Router"]
  history -->|"changed"| store["Store copy"]
  router --> pages["Pages: typed hooks"]
  pages -->|"payload"| codec
  codec -->|"URL"| browser
```

## Files

```text
src/
  config/routes.config.ts            the route list, by zone
  core/router/
    types.ts                         Path, ParamsOf, QueryOf, Payload, Entry, Guard, RouteState
    route-codec.ts                   payload ↔ URL, params and query reads, zones
    router-history.ts                RouterHistory: the guarded history React Router renders from
    route-selectors.ts               plain selectors over the store's copy
    router-history-context.ts        RouterHistory for the hooks that need it
    *.error.ts                       RouterRedirectLoopError, RouteMismatchError, …
    hooks/                           useNavigate, usePathParams, useQueryParams, useQueryUpdate, …
    components/                      HistoryRouter, Link, NavLink, Route, Routes, Outlet
  core/session/                      the session the guard reads (the app's own)
  app/router/
    route-guard.ts                   the access rules
    lazy-pages.tsx                   every page behind import()
    layouts/                         layout routes: a frame around an Outlet
    AppRoutes.tsx                    the route table
  app/mount-app.ts                   the composition root: builds, connects, starts, mounts
```

`config/` holds the list because both `core/router/` (types and matching) and `app/router/` (the
table and the guard) read it, and a concept never imports `app/`.

## 1. The route list

Register the route in [`AppRoutes`](router-pages.md#app-routes).

```ts
// config/routes.config.ts
/**
 * Every route once: its pattern and the query keys it accepts, grouped into zones by the access
 * they need. The order is the match order, so a specific pattern precedes a general one.
 */

// A key set several routes accept, or a component on several routes reads, is declared once.
const FILTER_QUERY_KEYS = ["filter", "sort", "page"] as const;
const ITEM_DIALOG_QUERY_KEYS = ["details", "select"] as const;

const PUBLIC_ROUTES_LIST = [
  ["/404", []],
  ["/500", []],
  ["/no-access", []],
  ["/sign-in", ["returnTo"]],
  ["/invite/:inviteKey", []],
  ["/shared/:shareToken", []]
] as const;

// Signed in, but the account must be settled first: these pages settle it.
const ACCOUNT_ROUTES_LIST = [
  ["/account/verify", []],
  ["/account/waitlist", []],
  ["/account/blocked", []]
] as const;

const MEMBER_ROUTES_LIST = [
  ["/", ["tab"]],
  ["/search", [...FILTER_QUERY_KEYS, "text"]]
] as const;

// Owned by a team: the guard checks the person against `teamId`.
const TEAM_ROUTES_LIST = [
  ["/team/:teamId/project/:projectId", ["tab", ...ITEM_DIALOG_QUERY_KEYS]],
  ["/team/:teamId/projects", [...FILTER_QUERY_KEYS]],
  ["/team/:teamId", []]
] as const;

const ADMIN_ROUTES_LIST = [
  ["/admin/team/:teamId", ["tab"]],
  ["/admin", ["tab", ...FILTER_QUERY_KEYS]]
] as const;

export default {
  ROUTES_LIST: [
    ...PUBLIC_ROUTES_LIST,
    ...ACCOUNT_ROUTES_LIST,
    ...MEMBER_ROUTES_LIST,
    ...TEAM_ROUTES_LIST,
    ...ADMIN_ROUTES_LIST
  ],
  ZONE_ROUTES_MAP: {
    account: ACCOUNT_ROUTES_LIST,
    admin: ADMIN_ROUTES_LIST,
    member: MEMBER_ROUTES_LIST,
    public: PUBLIC_ROUTES_LIST,
    team: TEAM_ROUTES_LIST
  }
} as const;
```

- **The query keys are the route's contract.** Reading the query returns only declared keys, and a
  link with an undeclared key fails typecheck, so a page cannot quietly depend on a key another
  route forgets. A key set several routes accept, or that a component mounted on several routes
  reads, is one named tuple spread into each, so the routes cannot drift apart.
- **The order is the match order**: the first pattern that matches wins, so
  `/team/:teamId/project/:projectId` precedes `/team/:teamId`.
- **A zone is the access a route needs**, not the page it shows: public, the account pages that
  settle a signed-in account, member pages, pages owned by an id, admin pages. The guard, the route
  table, and the selectors read zones; none keeps its own list of paths.
- **Refusals are routes**: `/404`, `/500`, `/no-access`, and sign-in are public routes like any
  other, so a refused or unknown location still lands on a page with an address.

## 2. Types

```ts
// core/router/types.ts
import type routesConfig from "#web/config/routes.config.ts";

declare module "@acme/app-web" {
  namespace Web.Core.Router {
    type Route = (typeof routesConfig.ROUTES_LIST)[number];
    type Path = Route[0];
    type ZoneName = keyof typeof routesConfig.ZONE_ROUTES_MAP;
    type ZonePath<Z extends ZoneName> = (typeof routesConfig.ZONE_ROUTES_MAP)[Z][number][0];

    /** `/team/:teamId/project/:projectId` gives `{ teamId: string; projectId: string }`. */
    type ParamsOf<P extends string> = P extends `${string}:${infer Name}/${infer Rest}`
      ? { [K in Name | keyof ParamsOf<Rest>]: string }
      : P extends `${string}:${infer Name}`
        ? { [K in Name]: string }
        : Record<never, string>;

    /** Only the keys the route declares; each one optional, as a URL may leave it out. */
    type QueryOf<P extends Path> = {
      [K in Extract<Route, readonly [P, unknown]>[1][number]]?: string;
    };

    /** A route as data: what every caller above the router passes instead of a URL. */
    type Payload<P extends Path = Path> = P extends Path
      ? { path: P } & (keyof ParamsOf<P> extends never ? unknown : { params: ParamsOf<P> }) &
          (keyof QueryOf<P> extends never ? unknown : { query?: QueryOf<P> })
      : never;

    type PathWithParams = { [P in Path]: keyof ParamsOf<P> extends never ? never : P }[Path];
    type PathWithQuery = { [P in Path]: keyof QueryOf<P> extends never ? never : P }[Path];

    /** `GUARD` marks a location the guard refused; the others are the browser's own actions. */
    type EntryAction = "POP" | "PUSH" | "REPLACE" | "GUARD";

    type Entry = {
      readonly action: EntryAction;
      readonly location: import("history").Location;
      readonly payload: Payload;
    };

    type GuardInput = {
      readonly from: Payload | null;
      readonly to: Payload;
      readonly entriesList: readonly Entry[];
    };

    /** `null` accepts `to`; a payload is where to go instead. */
    type Guard = (input: GuardInput) => Payload | null;

    /** What the store keeps of the router: a copy for selectors, never a way to navigate. */
    type RouteState = {
      readonly payload: Payload | null;
      readonly entriesList: readonly Entry[];
    };
  }
}
```

- `Payload` distributes over `Path`, so each route has its own shape: a route with params requires
  them, a route without refuses them, and the query takes only declared keys, each optional.
- `PathWithParams` and `PathWithQuery` keep hooks honest: `usePathParams("/search")` fails because
  `/search` has no params.
- An `Entry` with action `GUARD` is a location the guard refused; the others are the browser's own.

## 3. The route codec

The one place a string becomes a payload and a payload a URL.

```ts
// core/router/route-codec.ts
import type { Location } from "history";
import { generatePath, matchPath } from "react-router-dom";

import routesConfig from "#web/config/routes.config.ts";
import type { Web } from "#web/index.ts";

type Path = Web.Core.Router.Path;
type Payload = Web.Core.Router.Payload;

const NOT_FOUND_PATH = "/404" satisfies Path;

/** Whether `path` is `prefixPath` or a route under it, compared by whole segments. */
function getIsUnder({ path, prefixPath }: { path: Path; prefixPath: Path }): boolean {
  return path === prefixPath || path.startsWith(prefixPath === "/" ? "/" : `${prefixPath}/`);
}

/**
 * Params as the page means them: `generatePath` encodes a param, `matchPath` does not decode it. A
 * malformed escape someone typed stays as typed rather than failing the page.
 */
function decodeParams(paramsMap: Partial<Record<string, string>>): Record<string, string> {
  const decodedMap: Record<string, string> = {};

  for (const [paramName, paramValue] of Object.entries(paramsMap)) {
    if (paramValue === undefined) {
      continue;
    }

    try {
      decodedMap[paramName] = decodeURIComponent(paramValue);
    } catch {
      decodedMap[paramName] = paramValue;
    }
  }

  return decodedMap;
}

function getQueryKeysList(path: Path): readonly string[] {
  return routesConfig.ROUTES_LIST.find(([routePath]) => routePath === path)?.[1] ?? [];
}

function readQueryMap({ path, search }: { path: Path; search: string }): Record<string, string> {
  const searchParams = new URLSearchParams(search);
  const queryMap: Record<string, string> = {};

  for (const queryKey of getQueryKeysList(path)) {
    const queryValue = searchParams.get(queryKey);

    if (queryValue !== null && queryValue !== "") {
      queryMap[queryKey] = queryValue;
    }
  }

  return queryMap;
}

/** A payload's URL: params filled in, query in declared order, empty values left out. */
function formatUrl(payload: Payload): string {
  const pathname =
    "params" in payload ? generatePath<string>(payload.path, payload.params) : payload.path;
  const searchParams = new URLSearchParams();

  if ("query" in payload && payload.query !== undefined) {
    const queryMap: Partial<Record<string, string>> = payload.query;

    for (const queryKey of getQueryKeysList(payload.path)) {
      const queryValue = queryMap[queryKey];

      if (queryValue !== undefined && queryValue !== "") {
        searchParams.set(queryKey, queryValue);
      }
    }
  }

  const searchText = searchParams.toString();

  return searchText === "" ? pathname : `${pathname}?${searchText}`;
}

/** The first route whose pattern matches, in list order; no match is the not-found route. */
function parseLocation({ pathname, search }: Pick<Location, "pathname" | "search">): Payload {
  for (const [path, queryKeysList] of routesConfig.ROUTES_LIST) {
    const match = matchPath(path, pathname);

    if (match === null) {
      continue;
    }

    const hasParams = Object.keys(match.params).length > 0;
    const hasQuery = queryKeysList.length > 0;

    // The one place a string becomes a payload: its shape follows the route it just matched.
    return {
      path,
      ...(hasParams ? { params: decodeParams(match.params) } : {}),
      ...(hasQuery ? { query: readQueryMap({ path, search }) } : {})
    } as Payload;
  }

  return { path: NOT_FOUND_PATH };
}

/**
 * `path`'s params when the location is on `path` or a route under it, so a zone's layout reads its
 * owner id on every page of the zone; null elsewhere.
 */
function readParams<P extends Web.Core.Router.PathWithParams>({
  location,
  path
}: {
  location: Pick<Location, "pathname" | "search">;
  path: P;
}): Web.Core.Router.ParamsOf<P> | null {
  const current = parseLocation(location);

  if (!getIsUnder({ path: current.path, prefixPath: path })) {
    return null;
  }

  const match = matchPath({ path, end: false }, location.pathname);

  return match === null ? null : (decodeParams(match.params) as Web.Core.Router.ParamsOf<P>);
}

/** `path`'s declared query when the location is exactly on `path`; null elsewhere. */
function readQuery<P extends Web.Core.Router.PathWithQuery>({
  location,
  path
}: {
  location: Pick<Location, "pathname" | "search">;
  path: P;
}): Web.Core.Router.QueryOf<P> | null {
  if (parseLocation(location).path !== path) {
    return null;
  }

  // Only the keys the route declares were read, so the map has the route's query shape.
  return readQueryMap({ path, search: location.search }) as Web.Core.Router.QueryOf<P>;
}

/** One param of a payload by name, or null when its route has none of that name. */
function getParam({ payload, paramName }: { payload: Payload; paramName: string }): string | null {
  if (!("params" in payload)) {
    return null;
  }

  const paramsMap: Partial<Record<string, string>> = payload.params;

  return paramsMap[paramName] ?? null;
}

function getZoneName(path: Path): Web.Core.Router.ZoneName {
  for (const [zoneName, zoneRoutesList] of Object.entries(routesConfig.ZONE_ROUTES_MAP)) {
    if (zoneRoutesList.some(([zonePath]) => zonePath === path)) {
      return zoneName as Web.Core.Router.ZoneName;
    }
  }

  return "public";
}

export default {
  formatUrl,
  getIsUnder,
  getParam,
  getZoneName,
  parseLocation,
  readParams,
  readQuery,
  NOT_FOUND_PATH
};
```

- **Parsing decodes what formatting encodes.** `generatePath` percent-encodes a param and
  `matchPath` returns it raw, so the codec decodes each param; a payload survives the round trip
  (the suite checks `p 2`).
- **Params are read on a route or under it.** `readParams({ location, path: "/team/:teamId" })`
  answers on every team route, so a zone's layout reads its owner id without knowing which page is
  open. The prefix compares whole segments.
- **The query is read only on its exact route**, and only its declared keys; empty values are
  absent. A component that lives on several routes reads `useRoutePayload().query` instead.
- **A location nothing matches parses as the not-found route**; the address bar keeps what the
  person typed, and the table's `*` route shows the not-found page.

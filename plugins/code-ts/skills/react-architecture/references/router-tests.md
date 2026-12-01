# Router tests and review

Details for [React Architecture](../SKILL.md).

Example order. [Routes](router-routes.md), [History and guard](router-history.md),
[React binding](router-react.md), [Pages](router-pages.md), [Tests](router-tests.md).

## Contents

- [16. Tests](#16-tests)
- [Porting](#porting)
- [Review checklist](#review-checklist)

## 16. Tests

The history and the codec run in a suite over a memory history, with no browser:

```ts
// test/router-history.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";

import { createMemoryHistory } from "history";

import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";
import RouterHistory from "#web/core/router/router-history.ts";

const buildRouterHistory = (initialUrl: string) =>
  new RouterHistory({ baseHistory: createMemoryHistory({ initialEntries: [initialUrl] }) });

test("a refused location is replaced, logged as GUARD, and never reaches a listener", () => {
  const routerHistory = buildRouterHistory("/");
  const heardList: string[] = [];

  routerHistory.listen(({ location }) => heardList.push(location.pathname));
  routerHistory.registerGuard(({ to }) => (to.path === "/admin" ? { path: "/no-access" } : null));
  routerHistory.push("/admin");

  assert.deepEqual(heardList, ["/", "/no-access"]);
  assert.equal(routerHistory.location.pathname, "/no-access");
  assert.deepEqual(
    routerHistory.getState().entriesList.map(({ action, payload }) => `${action} ${payload.path}`),
    ["POP /", "GUARD /admin", "REPLACE /no-access"]
  );
});

test("the location the app opened on is guarded when the guard registers", () => {
  const routerHistory = buildRouterHistory("/team/t1");

  routerHistory.registerGuard(({ to }) =>
    to.path === "/team/:teamId" ? { path: "/no-access" } : null
  );

  assert.equal(routerHistory.location.pathname, "/no-access");
});

test("a redirect chain is followed to its end; a loop throws", () => {
  const chainHistory = buildRouterHistory("/");

  chainHistory.registerGuard(({ to }) =>
    to.path === "/admin"
      ? { path: "/search" }
      : to.path === "/search"
        ? { path: "/no-access" }
        : null
  );
  chainHistory.push("/admin");
  assert.equal(chainHistory.location.pathname, "/no-access");

  const loopHistory = buildRouterHistory("/");

  loopHistory.registerGuard(({ to }) =>
    to.path === "/" ? null : to.path === "/search" ? { path: "/admin" } : { path: "/search" }
  );
  assert.throws(() => loopHistory.push("/admin"), /redirected 20 times/);
});

test("rechecking after the session changes moves the person off a page they lost", () => {
  const routerHistory = buildRouterHistory("/admin");
  let isAdmin = true;

  routerHistory.registerGuard(({ to }) =>
    to.path === "/admin" && !isAdmin ? { path: "/no-access" } : null
  );
  assert.equal(routerHistory.location.pathname, "/admin");

  isAdmin = false;
  routerHistory.recheckLocation();
  assert.equal(routerHistory.location.pathname, "/no-access");
});

test("a payload formats to a URL and parses back; an unknown location is not found", () => {
  const payload: Web.Core.Router.Payload = {
    path: "/team/:teamId/project/:projectId",
    params: { teamId: "t1", projectId: "p 2" },
    query: { tab: "files", details: "" }
  };
  const url = routeCodec.formatUrl(payload);

  assert.equal(url, "/team/t1/project/p%202?tab=files");
  assert.deepEqual(
    routeCodec.parseLocation({ pathname: "/team/t1/project/p%202", search: "?tab=files&x=1" }),
    {
      path: "/team/:teamId/project/:projectId",
      params: { teamId: "t1", projectId: "p 2" },
      query: { tab: "files" }
    }
  );
  assert.deepEqual(routeCodec.parseLocation({ pathname: "/nowhere", search: "" }), {
    path: "/404"
  });
});

test("a zone's params are read on every route under it, and nowhere else", () => {
  const location = { pathname: "/team/t1/project/p1", search: "" };

  assert.deepEqual(routeCodec.readParams({ location, path: "/team/:teamId" }), { teamId: "t1" });
  assert.equal(
    routeCodec.readParams({ location: { pathname: "/admin", search: "" }, path: "/team/:teamId" }),
    null
  );
});
```

The guard gets a suite of its own over fixed session snapshots: each zone's accept, each refusal,
the account pages' exception, and the landing forward. The types get misuse checks, per
`code-unit-tests-architecture` § Type-level tests; each line must fail typecheck:

```tsx
// app/misuse-check.tsx
// Every line under @ts-expect-error must fail typecheck; tsc reports an unused directive otherwise.
import type React from "react";

import { Link } from "#web/core/router/components/Link.tsx";
import { Route } from "#web/core/router/components/Route.tsx";
import { useNavigate } from "#web/core/router/hooks/useNavigate.tsx";
import { useNavigateExternal } from "#web/core/router/hooks/useNavigateExternal.tsx";
import { usePathParams } from "#web/core/router/hooks/usePathParams.tsx";
import { useQueryParams } from "#web/core/router/hooks/useQueryParams.tsx";
import { useQueryUpdate } from "#web/core/router/hooks/useQueryUpdate.tsx";

export const MisuseCheck: React.FC = () => {
  const navigate = useNavigate();
  const navigateExternal = useNavigateExternal();
  const updateQuery = useQueryUpdate("/search");

  // @ts-expect-error an undeclared route
  navigate({ path: "/nowhere" });
  // @ts-expect-error a missing param
  navigate({ path: "/team/:teamId", params: {} });
  // @ts-expect-error an undeclared query key
  navigate({ path: "/search", query: { tab: "x" } });
  // @ts-expect-error a declared route through the untyped door
  navigateExternal({ url: "/search" });
  navigateExternal({ url: "https://example.com/help" });
  // @ts-expect-error a route without params
  usePathParams("/search");
  // @ts-expect-error a route without query keys
  useQueryParams("/team/:teamId");
  // @ts-expect-error an undeclared query key in an update
  updateQuery({ tab: "x" });
  updateQuery({ page: null, text: "a" });

  return (
    <>
      {/* @ts-expect-error a link without its params */}
      <Link to={{ path: "/team/:teamId/project/:projectId", params: { teamId: "t" } }}>x</Link>
      {/* @ts-expect-error a route outside the list */}
      <Route path="/nowhere" element={null} />
      <Link to={null}>here</Link>
    </>
  );
};
```

## Porting

- **Another state library**: only `setRouteState` and the selector wrappers change
  ([§ 7](router-history.md#7-the-stores-copy)).
- **Another router library**: a library that infers types from its own route tree (TanStack Router)
  replaces [§§ 1–3](router-routes.md#1-the-route-list) with its tree and its types; keep one guard
  that only decides, run before any route loads (its `beforeLoad`), the store's copy, the start
  order, the query as page state, and one blocker.
- **Vite**: drop the chunk-name comments; the rest is unchanged.

## Review checklist

- One route list in `config/`, by zone, with each route's query keys; shared key sets are named
  tuples.
- Only `core/router/` imports React Router or `history`; pages use payloads and the typed hooks.
- One `RouterHistory`, given its base history; React Router renders from it; the guard runs before
  any listener, a refusal replaces, a loop throws.
- One guard in `app/router/`: ordered checks, a snapshot getter, no side effects; account pages open
  to their own status; forwarding routes are redirects.
- The composition root subscribes the copy, starts the session, registers the guard, connects the
  recheck, then renders.
- The store holds a copy for selectors and never navigates.
- Page state that would be shared lives in the query and is replaced; unsaved work goes through
  `useLeaveBlocker`.
- Pages are lazy; layout routes hold the Suspense boundary; zones the person cannot enter render the
  refusal page.

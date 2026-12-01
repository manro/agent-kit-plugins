# Page integration with the router

Details for [React Architecture](../SKILL.md).

Example order. [Routes](router-routes.md), [History and guard](router-history.md),
[React binding](router-react.md), [Pages](router-pages.md), [Tests](router-tests.md).

## Contents

- [13. The route table, layouts, and lazy pages](#13-the-route-table-layouts-and-lazy-pages)
- [14. A page](#14-a-page)
- [15. Errors](#15-errors)

## 13. The route table, layouts, and lazy pages

For lazy imports, see
[`loadChunk` recovery](../../build-architecture/references/web-chunks.md#lazy-chunks-and-a-deploy)
and the [boundary around Suspense](error-fallbacks.md#page-boundary).

```tsx
// app/router/lazy-pages.tsx
import { lazy } from "react";

// Every page behind import(), its named export mapped; one chunk per page, named after it.

export const HomePage = lazy(() =>
  import(/* webpackChunkName: "pages/HomePage" */ "#web/app/pages/home/HomePage.tsx").then(
    module => ({ default: module.HomePage })
  )
);

export const TeamPage = lazy(() =>
  import(/* webpackChunkName: "pages/TeamPage" */ "#web/app/pages/team/TeamPage.tsx").then(
    module => ({ default: module.TeamPage })
  )
);

export const ProjectPage = lazy(() =>
  import(/* webpackChunkName: "pages/ProjectPage" */ "#web/app/pages/team/ProjectPage.tsx").then(
    module => ({ default: module.ProjectPage })
  )
);

export const AdminPage = lazy(() =>
  import(/* webpackChunkName: "pages/AdminPage" */ "#web/app/pages/admin/AdminPage.tsx").then(
    module => ({ default: module.AdminPage })
  )
);
```

```tsx
// app/router/layouts/MainLayout.tsx
import type React from "react";
import { Suspense } from "react";

import { Outlet } from "#web/core/router/components/Route.tsx";

/** The frame of the signed-in app; only the content waits while a page's chunk loads. */
export const MainLayout: React.FC = () => (
  <div className="app-frame">
    <nav aria-label="Main" />
    <Suspense fallback={<div role="status">Loading</div>}>
      <Outlet />
    </Suspense>
  </div>
);

MainLayout.displayName = "MainLayout";
```

<a id="app-routes"></a>

See the [route declaration](router-routes.md#1-the-route-list) used by `AppRoutes`.

```tsx
// app/router/AppRoutes.tsx
import type React from "react";

import routesConfig from "#web/config/routes.config.ts";
import { Route, Routes } from "#web/core/router/components/Route.tsx";
import { MainLayout } from "#web/app/router/layouts/MainLayout.tsx";
import { AdminPage, HomePage, ProjectPage, TeamPage } from "#web/app/router/lazy-pages.tsx";
import { NoAccessPage } from "#web/app/pages/status/NoAccessPage.tsx";
import { NotFoundPage } from "#web/app/pages/status/NotFoundPage.tsx";

type Props = { isAdmin: boolean };

/**
 * The route table. The guard has already decided; the table renders what it allows, and a zone the
 * person cannot enter renders its refusal, so a guard mistake shows "no access", never the page.
 */
export const AppRoutes: React.FC<Props> = ({ isAdmin }) => (
  <Routes>
    <Route path="/404" element={<NotFoundPage />} />
    <Route path="/no-access" element={<NoAccessPage />} />
    <Route element={<MainLayout />}>
      <Route path="/" element={<HomePage />} />
      <Route path="/team/:teamId" element={<TeamPage />} />
      <Route path="/team/:teamId/project/:projectId" element={<ProjectPage />} />
      {routesConfig.ZONE_ROUTES_MAP.admin.map(([path]) => (
        <Route key={path} path={path} element={isAdmin ? <AdminPage /> : <NoAccessPage />} />
      ))}
    </Route>
    <Route path="*" element={<NotFoundPage />} />
  </Routes>
);

AppRoutes.displayName = "AppRoutes";
```

- **Each page loads behind `import()`**, its named export mapped, one chunk per page named after it
  (webpack reads the chunk name; Vite names chunks from the module).
- **A layout route keeps its frame.** The layout renders around an `<Outlet />` with the Suspense
  boundary inside it, so moving between its pages keeps the frame and only the content waits for a
  chunk. A page model sits below that boundary ([§ State](../SKILL.md#state)).
- <a id="table-refusal"></a>**The table renders what the guard allows, and refuses the rest
  itself**: a zone the person cannot enter maps its routes to the refusal page, so a guard mistake
  shows "no access", never the page. `*` renders the not-found page for a location nothing matched.

## 14. A page

```tsx
// app/pages/team/ProjectPage.tsx
import type React from "react";

import type { Web } from "#web/index.ts";
import { useLeaveBlocker } from "#web/core/router/hooks/useLeaveBlocker.tsx";
import { useNavigate } from "#web/core/router/hooks/useNavigate.tsx";
import { usePathParams } from "#web/core/router/hooks/usePathParams.tsx";
import { useQueryParams } from "#web/core/router/hooks/useQueryParams.tsx";
import { useQueryUpdate } from "#web/core/router/hooks/useQueryUpdate.tsx";
import { Link } from "#web/core/router/components/Link.tsx";

// A page names its route once and hands it to every router hook it uses.
const PROJECT_PATH = "/team/:teamId/project/:projectId" satisfies Web.Core.Router.Path;

const TABS_LIST = ["overview", "files"] as const;

const parseProjectQuery = ({ tab, details }: Web.Core.Router.QueryOf<typeof PROJECT_PATH>) => ({
  tabName: TABS_LIST.find(tabName => tabName === tab) ?? "overview",
  openItemId: details ?? null
});

export const ProjectPage: React.FC = () => {
  const { teamId, projectId } = usePathParams(PROJECT_PATH);
  const { tabName, openItemId } = useQueryParams(PROJECT_PATH, parseProjectQuery);
  const updateQuery = useQueryUpdate(PROJECT_PATH);
  const navigate = useNavigate();
  const { isBlocked, confirmLeave, cancelLeave } = useLeaveBlocker(openItemId !== null);

  return (
    <main>
      <h1>
        {teamId} / {projectId} / {tabName}
      </h1>
      <button type="button" onClick={() => updateQuery({ tab: "files" })}>
        Files
      </button>
      <button type="button" onClick={() => updateQuery({ details: null })}>
        Close details
      </button>
      <button type="button" onClick={() => navigate({ path: "/team/:teamId", params: { teamId } })}>
        Team
      </button>
      <Link to={{ path: "/search", query: { text: projectId } }}>Search</Link>
      {isBlocked && (
        <div role="dialog">
          <button type="button" onClick={confirmLeave}>
            Leave
          </button>
          <button type="button" onClick={cancelLeave}>
            Stay
          </button>
        </div>
      )}
    </main>
  );
};

ProjectPage.displayName = "ProjectPage";
```

## 15. Errors

```ts
// core/router/router-redirect-loop.error.ts
/** The guard kept redirecting: its rules send a location around in a circle. Fix the guard. */
export default class RouterRedirectLoopError extends Error {
  override readonly name = "RouterRedirectLoopError";
}
```

```ts
// core/router/route-mismatch.error.ts
/** A hook asked for a route the current location is not on: the component is mounted elsewhere. */
export default class RouteMismatchError extends Error {
  override readonly name = "RouteMismatchError";
}
```

```ts
// core/router/router-context-missing.error.ts
/** A router hook ran outside `HistoryRouter`. */
export default class RouterContextMissingError extends Error {
  override readonly name = "RouterContextMissingError";
}
```

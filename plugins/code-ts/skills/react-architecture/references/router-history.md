# The router history and access guard

Details for [React Architecture](../SKILL.md).

Example order. [Routes](router-routes.md), [History and guard](router-history.md),
[React binding](router-react.md), [Pages](router-pages.md), [Tests](router-tests.md).

## Contents

- [4. RouterHistory](#4-routerhistory)
- [5. The guard](#5-the-guard)
- [6. The composition root](#6-the-composition-root)
- [7. The store's copy](#7-the-stores-copy)

## 4. RouterHistory

```ts
// core/router/router-history.ts
import type { Blocker, History, Listener, Location, To, Update } from "history";
import { parsePath } from "history";

import EventerBase from "#web/base/eventer-base.ts";
import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";
import RouterRedirectLoopError from "#web/core/router/router-redirect-loop.error.ts";

type Entry = Web.Core.Router.Entry;
type Payload = Web.Core.Router.Payload;

// A guard that redirects more often than this sends a location around in a circle.
const MAX_REDIRECTS = 20;
// The log answers "where did the person come from", not "everything they did".
const MAX_ENTRIES = 100;

/**
 * The app's one history. It wraps the browser's (or a suite's memory) history, and a location
 * reaches React Router, the store's copy, and every listener only once the guard accepts it.
 */
export default class RouterHistory extends EventerBase<Web.Core.Router.RouterHistory.Listeners> {
  readonly #baseHistory: History;
  readonly #listenersSet = new Set<Listener>();
  #guard: Web.Core.Router.Guard | null = null;
  #stopBaseListening: (() => void) | null = null;
  #accepted: Update;
  #entriesList: Entry[];
  #guardKeyCount = 0;

  constructor({ baseHistory }: Readonly<{ baseHistory: History }>) {
    super();
    this.#baseHistory = baseHistory;
    this.#accepted = { action: baseHistory.action, location: baseHistory.location };
    this.#entriesList = [
      {
        action: baseHistory.action,
        location: baseHistory.location,
        payload: routeCodec.parseLocation(baseHistory.location)
      }
    ];
  }

  /** The location React Router renders: the last one the guard accepted. */
  get location(): Location {
    return this.#accepted.location;
  }

  get action(): Update["action"] {
    return this.#accepted.action;
  }

  /** One object per accepted location, so `useSyncExternalStore` can compare snapshots. */
  getAccepted(): Update {
    return this.#accepted;
  }

  getState(): Web.Core.Router.RouteState {
    return { payload: this.#getLastPayload(), entriesList: this.#entriesList };
  }

  /** Starts listening and guards the location the app opened on; nothing renders before this. */
  registerGuard(guard: Web.Core.Router.Guard): void {
    this.#guard = guard;
    this.#stopBaseListening ??= this.#baseHistory.listen(update => this.#onUpdate(update));
    this.recheckLocation();
    this.emit("changed", this.getState());
  }

  /** Runs the guard again on the current location: after sign-in, sign-out, or a role change. */
  recheckLocation(): void {
    this.#onUpdate({ action: this.#baseHistory.action, location: this.#baseHistory.location });
  }

  // React Router's navigator, delegated to the base history.

  createHref(to: To): string {
    return this.#baseHistory.createHref(to);
  }

  push(to: To, state?: unknown): void {
    this.#baseHistory.push(to, state);
  }

  replace(to: To, state?: unknown): void {
    this.#baseHistory.replace(to, state);
  }

  go(delta: number): void {
    this.#baseHistory.go(delta);
  }

  back(): void {
    this.#baseHistory.back();
  }

  forward(): void {
    this.#baseHistory.forward();
  }

  /** Hears accepted locations only; a refused one never reaches a listener. */
  listen(listener: Listener): () => void {
    this.#listenersSet.add(listener);

    return () => {
      this.#listenersSet.delete(listener);
    };
  }

  /** Stops navigation until the blocker retries it; the base history also asks before unload. */
  block(blocker: Blocker): () => void {
    return this.#baseHistory.block(blocker);
  }

  #onUpdate({ action, location }: Update): void {
    const guard = this.#guard;

    if (guard === null) {
      return;
    }

    const requested = routeCodec.parseLocation(location);
    let target = requested;
    let targetLocation = location;

    for (let redirectCount = 0; ; redirectCount += 1) {
      const redirect = guard({
        from: this.#getLastPayload(),
        to: target,
        entriesList: this.#entriesList
      });

      if (redirect === null) {
        break;
      }

      if (redirectCount === MAX_REDIRECTS) {
        throw new RouterRedirectLoopError(
          `the guard redirected ${MAX_REDIRECTS} times from ${routeCodec.formatUrl(requested)}`
        );
      }

      // The log keeps each refused location, so a page can tell where the person tried to go.
      this.#addEntry({ action: "GUARD", location: targetLocation, payload: target });
      target = redirect;
      targetLocation = this.#buildLocation(routeCodec.formatUrl(redirect));
    }

    if (target !== requested) {
      // Replace, so Back never returns to a refused location; the base history calls back with it.
      this.#baseHistory.replace(routeCodec.formatUrl(target));

      return;
    }

    this.#accept({ update: { action, location }, payload: requested });
  }

  #accept({ update, payload }: { update: Update; payload: Payload }): void {
    if (
      update.location.key !== this.#accepted.location.key ||
      update.action !== this.#accepted.action
    ) {
      this.#accepted = update;
    }

    for (const listener of this.#listenersSet) {
      listener(this.#accepted);
    }

    if (this.#entriesList.at(-1)?.location.key === update.location.key) {
      return;
    }

    this.#addEntry({ action: update.action, location: update.location, payload });
    this.emit("changed", this.getState());
  }

  #addEntry(entry: Entry): void {
    if (this.#entriesList.at(-1)?.location.key === entry.location.key) {
      return;
    }

    this.#entriesList = [...this.#entriesList, entry].slice(-MAX_ENTRIES);
  }

  #getLastPayload(): Payload | null {
    for (let entryIndex = this.#entriesList.length - 1; entryIndex >= 0; entryIndex -= 1) {
      const entry = this.#entriesList[entryIndex];

      if (entry !== undefined && entry.action !== "GUARD") {
        return entry.payload;
      }
    }

    return null;
  }

  #buildLocation(url: string): Location {
    this.#guardKeyCount += 1;

    return {
      pathname: "/",
      search: "",
      hash: "",
      ...parsePath(url),
      state: null,
      key: `guard-${this.#guardKeyCount}`
    };
  }
}

declare module "@acme/app-web" {
  namespace Web.Core.Router.RouterHistory {
    type INSTANCE = RouterHistory;

    type Listeners = {
      /** Each accepted location, with the log: the store's copy follows this event. */
      changed: (state: Web.Core.Router.RouteState) => void;
    };
  }
}
```

- **It is React Router's navigator.** `createHref`, `push`, `replace`, and `go` delegate to the base
  history; `listen` hears accepted locations only, and `location` and `action` are the last accepted
  ones. The base history is passed in: `createBrowserHistory()` at bootstrap,
  `createMemoryHistory()` in a suite.
- **Every update runs the guard chain.** The guard answers for the requested location; a redirect is
  guarded again, up to `MAX_REDIRECTS`, and a longer chain throws `RouterRedirectLoopError`. The
  final target replaces the location, the base history calls back with it, and that call accepts.
- **Nothing listens before the guard.** `registerGuard` starts listening, checks the location the
  app opened on, and publishes the first state; `recheckLocation` runs the chain on the current
  location again.
- **The log is bounded and published.** Each accepted location and each refusal is an entry; the
  `changed` event carries the current payload and the log, which is how the store's copy follows.

## 5. The guard

```ts
// core/session/types.ts
declare module "@acme/app-web" {
  namespace Web.Core.Session {
    /** What the guard reads: one plain snapshot, never the store or a hook. */
    type Snapshot = {
      readonly status: "signed-out" | "unverified" | "waitlisted" | "blocked" | "active";
      readonly isAdmin: boolean;
      readonly teamIdsSet: ReadonlySet<string>;
      /** Where `/` forwards a person who has a home, such as the team they last opened. */
      readonly homeRoute: Web.Core.Router.Payload<"/team/:teamId"> | null;
    };
  }
}

export {};
```

```ts
// app/router/route-guard.ts
import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";

type Payload = Web.Core.Router.Payload;
type AccountStatus = Exclude<Web.Core.Session.Snapshot["status"], "signed-out" | "active">;

// Each unsettled account status has the one page that settles it.
const ACCOUNT_PATHS_MAP = {
  blocked: "/account/blocked",
  unverified: "/account/verify",
  waitlisted: "/account/waitlist"
} as const satisfies Record<AccountStatus, Web.Core.Router.ZonePath<"account">>;

const NO_ACCESS: Payload = { path: "/no-access" };

/**
 * The app's access rules, in order: public routes pass; a signed-out person signs in and comes
 * back; an unsettled account goes to the page that settles it; `/` forwards to the person's home;
 * a zone owned by an id admits its members and admins. It only decides: work a redirect needs is
 * done by the page it lands on.
 */
function buildRouteGuard({
  readSession
}: Readonly<{ readSession: () => Web.Core.Session.Snapshot }>): Web.Core.Router.Guard {
  return ({ to }) => {
    const zoneName = routeCodec.getZoneName(to.path);

    if (zoneName === "public") {
      return null;
    }

    const session = readSession();

    if (session.status === "signed-out") {
      return { path: "/sign-in", query: { returnTo: routeCodec.formatUrl(to) } };
    }

    if (session.status !== "active") {
      const accountPath = ACCOUNT_PATHS_MAP[session.status];

      return to.path === accountPath ? null : { path: accountPath };
    }

    if (zoneName === "account") {
      return session.homeRoute ?? { path: "/" };
    }

    if (to.path === "/" && session.homeRoute !== null) {
      return session.homeRoute;
    }

    if (zoneName === "admin") {
      return session.isAdmin ? null : NO_ACCESS;
    }

    if (zoneName === "team") {
      const teamId = routeCodec.getParam({ payload: to, paramName: "teamId" });

      return session.isAdmin || (teamId !== null && session.teamIdsSet.has(teamId))
        ? null
        : NO_ACCESS;
    }

    return null;
  };
}

export default { buildRouteGuard };
```

- **The order of the checks is the policy**: public passes; signed out goes to sign-in with
  `returnTo`; an unsettled account goes to the one page that settles it, which it may open; a
  settled account leaves the account pages; `/` forwards to the person's home; admin and owned zones
  check the person. Reordering them changes who sees what. See the
  [table's independent refusal check](router-pages.md#table-refusal).
- **It only decides.** It reads a snapshot through the getter it is built with, never a store module
  or a hook, and answers `null` or a payload. Work a redirect needs is the landing page's: the
  sign-in page reads `returnTo` and starts the provider's login.
- **A route that only forwards is a guard decision.** `/` sending the person to their last team is a
  redirect, not a page effect, so the home page never flashes first.
- **A zone owned by an id checks that id**, read from the target payload; admins pass every owned
  zone.
- **An account page is open only to its own status.** Without that exception, an unverified person
  would be sent to `/account/verify` and refused there, and the chain would throw.

## 6. The composition root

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

- The order is the contract: the copy subscribes before the first state is published; the guard
  needs the session; routes render only after the guard checked the opening location, and the
  first-load shell ([§ First load](../../build-architecture/SKILL.md#first-load)) covers the wait.
- **The app's one entry, `index.ts`, loads this module through `import()`** once the shell has
  painted, and hands it the error reporter it started first
  ([error-startup.md § 11](error-startup.md#11-the-entry-and-the-composition-root)). The same root
  builds the API client and the release watcher, creates the React root with its error options, and
  passes the services to `App`, which provides them to the hooks.
- **What the guard reads changes, the current page is checked again**: sign-in, sign-out, a role or
  a membership change. The session publishes those changes; the root connects them to
  `recheckLocation`, so a person who loses access is moved off the page.

## 7. The store's copy

The selectors are plain functions over `RouteState`, so any state library wraps them:

```ts
// core/router/route-selectors.ts
import type { Web } from "#web/index.ts";
import routeCodec from "#web/core/router/route-codec.ts";

type RouteState = Web.Core.Router.RouteState;
type Payload = Web.Core.Router.Payload;

// Plain functions over the store's copy: every state library wraps them in its own selectors.

function getPayload(state: RouteState): Payload | null {
  return state.payload;
}

function getZoneName(state: RouteState): Web.Core.Router.ZoneName | null {
  return state.payload === null ? null : routeCodec.getZoneName(state.payload.path);
}

/** The owner id of the zone the person is in (`teamId` on every team route), or null. */
function getParam({ state, paramName }: { state: RouteState; paramName: string }): string | null {
  return state.payload === null ? null : routeCodec.getParam({ payload: state.payload, paramName });
}

/** The route before the current one, refused locations skipped: where Back would go in the app. */
function getPreviousPayload(state: RouteState): Payload | null {
  const acceptedList = state.entriesList.filter(entry => entry.action !== "GUARD");

  return acceptedList.at(-2)?.payload ?? null;
}

/** The last location the guard refused: where the person tried to go before a redirect. */
function getRefusedPayload(state: RouteState): Payload | null {
  return state.entriesList.findLast(entry => entry.action === "GUARD")?.payload ?? null;
}

export default { getParam, getPayload, getPreviousPayload, getRefusedPayload, getZoneName };
```

A library-free store shows the shape; the repository's own library takes its place:

```ts
// core/route-store/route-store.ts
import type { Web } from "#web/index.ts";
import routeSelectors from "#web/core/router/route-selectors.ts";

// A library-free store, standing in for the repository's own: Redux, Zustand, MobX, or signals.
// Whatever it is, it holds a copy of the route that selectors read, and it never navigates.

type RouteState = Web.Core.Router.RouteState;

let routeState: RouteState = { payload: null, entriesList: [] };
const listenersSet = new Set<() => void>();

function setRouteState(nextRouteState: RouteState): void {
  routeState = nextRouteState;

  for (const listener of listenersSet) {
    listener();
  }
}

function getZoneName(): Web.Core.Router.ZoneName | null {
  return routeSelectors.getZoneName(routeState);
}

function getTeamId(): string | null {
  return routeSelectors.getParam({ state: routeState, paramName: "teamId" });
}

export default { getTeamId, getZoneName, setRouteState };
```

| State library | `setRouteState(routeState)` is                     | Selectors                                                  |
| ------------- | -------------------------------------------------- | ---------------------------------------------------------- |
| Redux Toolkit | `dispatch(routeSlice.actions.changed(routeState))` | `createSelector(selectRoute, routeSelectors.…)`            |
| Zustand       | `useRouteStore.setState({ routeState })`           | `useRouteStore(state => routeSelectors.…(state))`          |
| MobX          | an `action` assigning an `observable.ref`          | `computed` getters calling `routeSelectors.…`              |
| Signals       | `routeStateSignal.value = routeState`              | `computed(() => routeSelectors.…(routeStateSignal.value))` |

- The copy holds what views and models need to read: the zone (which menu to show), the owner id
  (which team's data to load), the previous route (where a "back" button goes), the last refused
  route (where to return after sign-in).
- **It never navigates.** A model that must move the person calls the router (the navigate function
  the composition root hands it, or a hook in its view); writing the copy changes nothing on screen.
- Entries hold `history` locations; under a library that freezes or serializes state (Redux), store
  the payloads and plain location fields, not the objects with their keys and state.

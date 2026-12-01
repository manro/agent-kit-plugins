---
name: react-architecture
description: >-
  React standard for desktop renderers and web apps: components that only render, effects in named
  hooks, state through selectors and named requests, a layout per app kind, routing, error handling,
  and the repository's libraries. Use when writing or reviewing React code.
---

# React Architecture

React code follows `code-standards` and `code-architecture`; this skill adds what React decides. The
repository's state library and styling system stay: each rule below names a role, and the
repository's own tool fills it. A library is named only where it makes a rule concrete.

## When to use

**MUST** apply when writing, changing, reviewing, or planning React components, hooks, or the folder
layout of a React app.

## Scope

- `**/*.tsx`, and the `.ts` modules beside them in a React app

## Repository facts

- **Its app kind**, a desktop renderer or a web app ([§ App kinds](#app-kinds)), read from its
  entries and bundler config.
- **Its state library and styling system**, read from `package.json` and the existing components.
  Follow them. Never add a store, a query library, or a styling system to a repository that has its
  own; when a new app has none yet, ask the user which to use.
- **Its file naming and its import alias**, from its existing modules.

## App kinds

|             | Desktop renderer                                     | Web app                                                |
| ----------- | ---------------------------------------------------- | ------------------------------------------------------ |
| Runs        | In a window of a desktop shell (Electron), from disk | In a browser tab, downloaded on each visit             |
| Unit of UI  | A window, with its own entry                         | A page: one route, a lazy chunk of one entry           |
| State owner | The host process; a window holds a copy              | The app's own models, over its services and the server |
| First paint | The window shows once its copy holds the snapshot    | A shell paints before the app's code runs              |
| Layout      | [§ Desktop renderer](#desktop-renderer)              | [§ Web app](#web-app)                                  |

The other sections hold for both kinds, except where a rule names one. A desktop renderer's main
process, preload bridge, and app scheme follow `electron-architecture`. Packaging and updates follow
`electron-release`.

## Files and folders

- **`.tsx` is for components and hooks only.** A module with neither (a client, a helper, the mount
  function, types) is `.ts`, and a component or hook never sits in a `.ts` file. Lint can check both
  directions.
- **A component's file is its PascalCase name** (`SettingsWindow.tsx`, `ui/Button.tsx`), a hook's
  file is the hook (`useServerDraft.tsx`), and every other module follows the repository's naming.
- **Components are named exports** (`export const Button`), which React's tooling and its readers
  expect. A lazy page keeps its named export, and its `lazy()` call maps it
  (`import("./SettingsPage").then(module => ({ default: module.SettingsPage }))`). A component
  library built as a package follows `code-architecture` § Packages, namespaces, barrels for its
  entry.

### Desktop renderer

The renderer's folders follow its windows. A window is whatever the app shows as one unit with an
entry of its own: a window, a panel, a pop-over.

```text
renderer/
  assets/                   the default page every window starts from, and the theme
  common/                   what every window uses
    bus/                    the state's owner, as a window calls it
    hooks/                  hooks every window uses (useAppSelector)
    components/ui/          building blocks: Button, Row, Section
    window-mount.ts         the one mount function
  windows/window-<name>/
    index.ts                mounts the window's component
    <Name>Window.tsx
    sections/               the window's parts
    hooks/                  the window's own hooks
```

- **Code moves to `common/` only when every window uses it**; until then it stays in its window.
- **A window reaches its host only through `common/bus/`**: calls that resolve with data or throw,
  pushes it listens to, and named requests under `bus.actions`. In Electron the bus is built from
  the preload's bridge (`electron-architecture` § Layout).

### Web app

The source follows the layers of `code-architecture` § Layers, with `app/` as the entry layer in
place of `cli/` and `skeleton/` beside it:

```text
src/
  config/                 runtime settings, read once at startup, and the route list
  base/                   what knows no concept: log context, generic hooks
  core/<concept>/         one domain: its endpoints, service, model, and types
  core/http/              shared mechanics are concepts too: the HTTP client,
  core/router/            the typed router,
  core/errors/            error reporting,
  core/overlay/           and the dialog host
  app/
    mount-app.ts          the composition root: builds, starts, and mounts
    App.tsx               the providers
    router/               the route table, its lazy pages, and the guard
    pages/<page>/         <Name>Page.tsx, sections/, hooks/, and the model the page owns
    comp/ui/              building blocks: Button, Field, Dialog
    comp/<feature>/       a component two pages use
  skeleton/               the first-load shell (`build-architecture` § First load)
  index.ts                the one entry: error reporting, the shell's paint, then
                          app/mount-app.ts behind import(); also the type root
```

- **Imports point down**: `app/` → `core/` → `base/` and `config/`. A concept never imports `app/`:
  a route path, a theme value, or a dialog it needs is passed in, or moves down to it. `skeleton/`
  imports only dependency-free leaves. The lint region checks resolved imports, aliases and barrels
  included, and a cycle check on the same graph fails two concepts that import each other
  (`code-standards` § Module organisation).
- **The core aggregate is a facade for `app/`.** A module in `core/` or `base/` imports the concept
  it needs directly, never the aggregate, so no import order matters and no startup path evaluates
  every concept; the bootstrap entry and the shell never import it.
- **Services are built and started at bootstrap**, once, by the app's composition root
  (`code-architecture` § Inside an app): none subscribes to the window or opens a socket when its
  module loads.
- **A component moves to `comp/` when a second page uses it**; until then it stays in its page.
- **Route policy stays in `app/router/`**: the route table, the guard, and its access decisions.
  `core/router/` holds the mechanics, and `config/` the route list both read
  ([§ Routing and overlays](#routing-and-overlays)).

## Components

- **One declaration form.** A component is a PascalCase const typed `React.FC`, followed by its name
  for React's devtools and error messages:

  ```tsx
  type Props = Omit<React.ComponentProps<"button">, "type">;

  /** A plain push button; never submits a form. */
  export const Button: React.FC<Props> = ({ className, ...buttonProps }) => (
    <button type="button" className={mergeClasses(BUTTON_CLASSES, className)} {...buttonProps} />
  );

  Button.displayName = "Button";
  ```

- **The props type is `Props`** when it is the module's only type, and `<Component>Props` when other
  types sit beside it. A component that wraps an element extends that element's props
  (`React.ComponentProps<"button">`) and omits what it fixes.
- **A component renders.** It reads state, derives values, and returns markup. An effect
  (`useEffect`, `useLayoutEffect`) or a subscription lives in a hook, never in a component file;
  lint can refuse both there.
- **A small part used by one parent** stays a private component in the parent's module, declared the
  same way.
- **A request that takes no arguments is passed as is** (`onClick={client.actions.sendShowLogs}`),
  and one with arguments is an inline arrow building them.
- **Every control has a label** and each section is labelled by its heading (`aria-labelledby` with
  `useId`); a live message is a `role="status"` region. The repository's accessibility skill, when
  it has one, decides the rest.

## Hooks

- **A hook is named for what it gives** (`useServerDraft`, `useRealtimeUpdateStatus`) and lives in
  its window's or page's `hooks/`; the shared hooks folder holds only what several units use.
- **What a hook returns stays stable.** Each callback is a `useCallback`, and a returned object is a
  `useMemo` over them, so a caller can pass it on or depend on it.
- **A generic hook is a function declaration** (`export function useAppSelector<T>(…)`): an arrow
  needs `<T,>` in a `.tsx` file, which Prettier and lint disagree on.
- **An effect undoes what it starts**: its cleanup unsubscribes, cancels, and marks a read still on
  its way stale. When an effect both subscribes and reads once, it subscribes first and lets a push
  mark the read stale, so an older answer never overwrites a newer one.

## State

- **Components never fetch.** They read state through one typed selector hook
  (`useAppSelector(settingsSelectors.watch)`) and change it through named requests. In a desktop
  renderer the host process owns the state (`runtime-architecture` § State with one owner): a window
  never dispatches to its copy or writes it. In a web app the models live in the same process: they
  do the fetching, components read them through the selector hook and call them through hooks, and a
  view whose data has not arrived shows its fallback ([§ Mounting](#mounting)).
- **Local state holds what no one else needs**: an open menu, text the person is typing until they
  apply it. A value someone else owns is never mirrored into local state.
- **A model only for coordination.** In a web app, a request one component makes, with nothing else
  depending on it, stays an async handler in that component's hook, calling the concept's endpoint
  and holding its pending and error state. A model earns its place by coordinating: state several
  views read, dependent requests, retries, polling, or work that outlives a view.
- **A model lives as long as its state.** In a web app, state one page owns sits in a model created
  when the page mounts and disposed when it unmounts, one instance per mount, so two pages open at
  once never share it. State that outlives a page (the session, uploads in flight) sits in a
  long-lived model in its concept. Disposing a model drops its state and subscriptions; the requests
  and resources it started are stopped by their owner (`runtime-architecture` § Cancellable work).
- **Services publish, models translate.** A service owns what no render should touch (a recorder, a
  socket, the network status, a media engine): a framework-free class that publishes typed events
  (`code-standards` § Events). A long-lived model subscribes once, where the app wires it, and turns
  the events into state; a stream that one view shows goes to that view's hook, a subscriber that
  lives shorter than the service.
- **A Suspense boundary sits below a page's model.** In a web app, a tree that suspends before its
  first commit is thrown away and retried, so a model owned above the boundary starts while lazy
  children load, and one owned below it starts only after them. A model's lifetime follows
  `useEffect`, never a layout effect: when shown content suspends again, React hides it and runs its
  layout-effect cleanups but keeps its effects. It survives the extra cleanup and setup of strict
  mode.
- **Real-time streams go past React's render.** Progress and other values that change many times a
  second go neither through the store nor through a hook every unit shares: the window or page that
  shows one takes it in a `useRealtime<What>` hook, which writes each value into its element through
  a ref, or into local state only when the kind of state changes, so it renders again on a change of
  kind, not on every tick.

## Routing and overlays

For a web app; a desktop window with routes of its own follows them too, with its router mechanics
in `common/`. The router example in the files below is typechecked over React Router 7 and `history`
5 with any state library: build a new router from it, and hold an existing one to it.

- When adding or editing routes or the codec, read [router-routes](references/router-routes.md).
- When changing the history, access guard, startup order, or store copy, read
  [router-history](references/router-history.md).
- When changing route hooks, links, query state, or leave blockers, read
  [router-react](references/router-react.md).
- When adding a lazy page, layout, or router error, read [router-pages](references/router-pages.md).
- When editing route tests or reviewing the router, read [router-tests](references/router-tests.md).

- **Routes are declared once.** One list in `config/` holds each route's path pattern and the query
  keys it accepts, grouped into zones by the access they need. Links, navigation, params, and query
  take their types from it (`/video/:id` gives `{ id: string }`), so a link to an undeclared route,
  without a param, or with an undeclared query key fails typecheck, and reading the query returns
  only the keys its route declares. The app reaches the router library only through its router
  module (`core/router/` in a web app).
- **A route is a payload.** Code above the router passes `{ path, params, query }`; only the router
  turns a payload into a URL and a location back into a payload, and a location nothing matches is
  the not-found route.
- **The router owns the history.** The app creates the one history the router library renders from.
  Every location passes the guard before any listener hears of it; a refused one is replaced, so
  Back never returns to it, and stays in the history's log as a refusal; a redirect loop is a fault.
- **One guard decides access.** It sits in `app/router/`, reads a snapshot through the getter it is
  built with, and answers `null` or the payload to go to instead, through checks whose order is the
  policy. It starts nothing, so work a redirect needs belongs to the page it lands on, and a route
  that only forwards (`/` to the person's home) is a redirect, not a page effect. A refusal and an
  unknown location are routes (`/no-access`, `/404`). The composition root registers the guard once
  the session is known, no route renders before that, and it runs the guard again on the current
  location whenever what the guard reads changes.
- **The store keeps a copy; the router navigates.** Whatever the state library, the history's change
  event updates one copy of the current route that selectors read, and every navigation goes through
  the router's hooks (`useNavigate`, and `useLeaveBlocker` for unsaved work).
- **A page names its route once** and hands it to the router's hooks, which answer typed to that
  route; off it, they throw, since the component is mounted where it does not belong. A zone's
  layout reads the owner id on every route under the zone's prefix.
- **Page state someone would share lives in the query**: the tab, filters, the open dialog, the
  selected item. Changing it replaces the location, so Back leaves the page instead of undoing each
  change; a step Back should undo, such as opening an item to read, pushes
  ([router-react](references/router-react.md#10-page-state-in-the-query)). Unsaved work stops
  navigation through one blocker hook.
- **A layout route keeps its frame.** The layout renders around an `<Outlet />` with the Suspense
  boundary inside it, so only the content waits for a page's chunk. The route table renders a zone
  the person cannot enter as the refusal page, so a guard mistake never shows the page.
- **One dialog host.** A provider at the root owns the portal. A dialog is controlled (`isOpen`,
  `onClose(result)`) and gets focus trapping and keyboard handling from the shared dialog; its
  caller owns whether it is open and what the result means.

## Errors

For both app kinds; a desktop renderer's reports go to its host process through its client, and it
has no chunks to reload. The error-handling example in the files below is typechecked over React 19
and covered by its suites: build an app's error handling from it, and hold an existing one to it.

- When changing what gets reported, the tracker, or global listeners, read
  [error-reporting](references/error-reporting.md).
- When handling a failed request or a failure outside render, read
  [request-errors](references/request-errors.md).
- When editing boundaries or fallbacks, read [error-fallbacks](references/error-fallbacks.md).
- When changing or wiring error startup, read [error-startup](references/error-startup.md).
- When testing reporters, hooks, boundaries, or fallbacks, read
  [error-tests](references/error-tests.md).

- **Every error reaches one reporter, once.** The React 19 root reports what React sees
  (`onCaughtError`, `onUncaughtError`, `onRecoverableError`); React 18's root takes only
  `onRecoverableError`, so its boundaries report from `componentDidCatch`
  ([error-startup](references/error-startup.md#react-18-reporting)); one window listener reports
  what it never sees (`error` from handlers and timers, `unhandledrejection`); the API client every
  request goes through reports a 5xx and a network failure while online; a hook that shows a failure
  itself reports it through the reporter's context. The reporter drops an error already sent, a
  cancellation, and known noise, caps a repeating message, and starts first in the app's one entry.
  The error tracker attaches once the first view is idle, with its own global handlers off, and
  receives what it missed.
- **Boundaries go by layer.** The app's sits under the theme and above the store and the router. A
  page's sits in its layout around the Suspense boundary, keyed by the location, so the navigation
  stays and moving on clears it. A part that fails on its own (a player, an editor, a chart) gets
  one keyed by its input. Small parts get none.
- **A boundary only renders its fallback**, and the React 19 root reports what it caught, so none
  reports twice or forgets to; on React 18 the boundary reports it from `componentDidCatch`. It is
  the app's one class component, since React catches only in a class.
- **A fallback uses nothing that may have failed** (no store, router, or request) and says what the
  person can do: reconnect when offline, reload when a deploy replaced a chunk or a newer release is
  out, and otherwise try again, which mounts the part anew with a fresh model. A failed lazy import
  is retried only by a reload, since `lazy()` keeps its failure. The app's fallback reloads and
  offers sign-out; the error itself shows only in a development build.
- **A failure outside render goes where the person sees it.** One the view cannot survive, such as
  the data a page shows nothing without, reaches the nearest boundary through state, since a throw
  from a callback reaches the window instead; any other is the hook's or model's error state, shown
  where it happened. No `catch` is empty.
- **A report says where to look**: the release id, the page's path without its query, where the
  error was seen, the boundary's name, and the component stack, which the release's hidden source
  maps turn into source lines.
- **The shell is the last line.** An error no boundary caught unmounts the app, and the shell's
  static error page shows in its place.
- **Scripts from another origin load with CORS** (`crossorigin`), or their errors reach the page as
  `Script error.`, with no message or stack.

## First load and build

A web app's first load, build, and deploy, and a desktop renderer's bundler config, follow
`build-architecture`, whose example is a React app: its shell, pages behind `import()`, the release
watcher, server rendering and hydration, and the webpack and Vite configs.

## Mounting

Every React root mounts through one function: strict mode, the providers, and the root element. A
desktop window mounts only after its copy holds the snapshot. A web app mounts at once behind its
shell, and a view that needs data the app does not hold yet shows its fallback. Neither shows a
placeholder default as real state.

## Styling

The repository's styling system decides the mechanism; these rules hold in any of them:

- **A style sits with the element it styles**, in the system's own way: utility classes in the
  markup, a CSS module beside the component, a styled component.
- **A style used in several places becomes a component** in `components/ui/` or `comp/ui/`
  (`Section`, `Row`, `Button`), never a shared class or mixin copied into each place (`@apply`).
- **Theme values are named for their role** (`canvas`, `control`, `ink-muted`), never a raw colour
  in a component.
- **Variants are declared once** (a variant map such as `cva`, or the system's equivalent), and
  classes that change with state or are overridden merge through one helper (with Tailwind, one
  `clsx` plus `tailwind-merge` function).

## Tests

Logic leaves components for hooks, models, and helpers, which suites test per
`code-unit-tests-architecture`; a window's or page's behaviour is checked by a real run.

## Review checklist

- Only components and hooks are `.tsx`; component files are PascalCase, hook files are the hook.
- Each component is a `React.FC` const with its `displayName`; its props type is `Props`, or
  `<Component>Props` beside other types.
- No effect or subscription in a component file; hooks sit in their unit's `hooks/` and return
  stable values; generic hooks are function declarations.
- Components read state through the selector hook and change it through named requests; no fetch in
  a component; local state holds only what no one else needs.
- Real-time values are written through a ref in a `useRealtime<What>` hook, not through the store.
- Web app: imports point down, no concept imports `app/`, only `app/` imports the core aggregate,
  and services start at bootstrap.
- Web app: each model lives as long as its state; Suspense boundaries sit below per-mount models.
- Web app router, per [§ Routing and overlays](#routing-and-overlays): one route list in `config/`;
  payloads above the router; one history the guard gates; a guard in `app/router/` that only
  decides; the store copies the route and never navigates; shared page state in the query.
- Errors, per [§ Errors](#errors): one reporter started first in the one entry, the root's error
  options (on React 18, the boundaries' `componentDidCatch`), one window listener, and an API client
  that reports; boundaries at the app, page, and widget layers that only render fallbacks; fallbacks
  by kind, the newer release included, that use nothing that failed; failures outside render handed
  over through state, or shown and reported where they happened.
- A web app's first load and build pass the `build-architecture` review checklist.
- Styling uses the repository's system; repeated styles are `ui/` components; theme values are named
  for their role.
- Every React root mounts through the one function; every control has a label.

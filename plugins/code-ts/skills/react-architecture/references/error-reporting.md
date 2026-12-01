# Error boundaries and unhandled errors

Details for [React Architecture](../SKILL.md).

Example order. [Reporting (§§ 1–5)](error-reporting.md),
[API client (§ 6)](request-errors.md#6-the-api-client),
[Boundary (§ 7)](error-fallbacks.md#7-the-boundary),
[Failures outside render (§ 8)](request-errors.md#8-failures-outside-render),
[Fallbacks and layers (§§ 9–10)](error-fallbacks.md#9-error-kinds-and-fallbacks),
[Startup (§ 11)](error-startup.md), [Tests (§ 12)](error-tests.md).

## Contents

- [The idea](#the-idea)
- [Files](#files)
- [1. Configuration](#1-configuration)
- [2. Any thrown value as an Error](#2-any-thrown-value-as-an-error)
- [3. The reporter](#3-the-reporter)
- [4. Sinks](#4-sinks)
- [5. What React never sees](#5-what-react-never-sees)

How a React app catches, shows, and reports every error, for [§ Errors](../SKILL.md#errors). Every
module below typechecks against React 19.3 in one app with the router of
[the web router](router-routes.md) and the release watcher of
[the web build](../../build-architecture/references/web-release-watcher.md#new-releases), and the
[suites at the end](error-tests.md#12-tests) pass over a DOM in Node. It holds with any state
library and any error tracker. `@acme/app-web` and its type root `Web` stand for the app's package
and namespace.

## The idea

1. **Every error reaches one reporter, once.** React's root options report what React sees: an error
   a boundary caught, and a render React had to retry. A window listener reports what React never
   sees: an error thrown in an event handler or a timer, and a promise nobody awaited. The API
   client reports a request that failed unexpectedly, and a hook that shows a failure itself reports
   it through the reporter's context. The reporter drops an error it has already sent, noise, and a
   flood.
2. **Boundaries go by layer, and each keeps what is above it.** The app's sits under the theme and
   replaces everything else; a page's sits in its layout, so the navigation stays, and a new
   location clears it; a widget's surrounds a part that fails on its own (a player, an editor, a
   chart), so the rest of the page works.
3. **A boundary only renders a fallback.** Reporting stays at the root, so a boundary added later
   cannot forget to report, and none reports twice.
4. **A fallback uses nothing that may have failed**: no store, no router, no request.
5. **A fallback says what the person can do.** Offline, they reconnect. When a file a deploy
   replaced failed to load, or a newer release is out and this page's old code may be what broke, a
   reload brings the new release. A bug is retried by mounting the part again with a fresh model,
   and at the app's layer by a reload. A failed lazy import is never retried in place: `lazy()`
   keeps the failure.
6. **A failure outside render goes where the person sees it**: shown where it happened (an inline
   error, a toast), or handed to the nearest boundary when the view cannot go on. Nothing is
   swallowed.
7. **A report says where to look**: the release, the page's path without its query, where the error
   was seen, the boundary's name, and the component stack. The tracker loads when the first view is
   idle and receives what was reported before it.
8. **The shell is the last line.** An error no boundary caught unmounts the whole app; the shell's
   static error page then shows, since it needs no React.

```mermaid
flowchart LR
  render["Render error"] --> boundary["ErrorBoundary: app, page, widget"]
  hook["Async failure in a hook"] -->|"useThrowToBoundary"| boundary
  boundary --> fallback["Fallback"]
  watcher["ReleaseWatcher"] -->|"newer release"| fallback
  boundary -->|"onCaughtError"| reporter["ErrorReporter"]
  uncaught["Nothing caught it"] -->|"onUncaughtError"| reporter
  uncaught --> shell["Shell's error page"]
  outside["Handler, timer, promise"] --> listener["UncaughtErrorListener"] --> reporter
  api["HttpClient: 5xx, network"] --> reporter
  shown["A failure a hook shows"] -->|"useErrorReporter"| reporter
  reporter --> consoleSink["Console sink"]
  reporter --> trackerSink["Tracker sink, loaded when idle"]
```

## Files

```text
src/
  index.ts                              the one entry: reporting, then the app; the type root
  config/errors.config.ts               what the reporter drops and caps
  base/
    ErrorBoundary.tsx                   a fallback in place of a subtree that threw
    useThrowToBoundary.tsx              a failure from outside render, to the boundary
    useIsOnline.tsx                     the network, as it comes and goes
    to-error.ts, *.error.ts             any thrown value as an Error; a missing provider
  core/errors/
    error-reporter.ts                   ErrorReporter: once, filtered, capped, to every sink
    uncaught-error-listener.ts          window errors and rejections nobody awaited
    console-error-sink.ts               reports to the console
    tracker-error-sink.ts               reports to the error tracker
    error-reporter-context.ts           the reporter, for hooks
    useErrorReporter.tsx
  core/http/                            HttpClient, which reports what fails unexpectedly
  core/release/                         the release watcher (build-architecture's web-release-watcher.md), and its context
  app/
    mount-app.ts                        the composition root, loaded behind import()
    create-app-root.ts                  the React root and its error options
    start-error-tracker.ts              the tracker, once the first view is idle
    error-tracker-client.adapter.ts     the tracker's SDK, set up for this app
    load-chunk.ts                       lazy chunks (build-architecture's web-chunks.md), aware of the network
    comp/errors/                        the error kinds, ErrorPanel, and the fallbacks
    comp/player/                        a widget that shows and reports its own failure
    App.tsx                             the services' providers, and the app's boundary
    router/layouts/MainLayout.tsx       the page's boundary
    pages/video/                        a widget's boundary, and a hook handing a failure over
```

## 1. Configuration

```ts
// config/errors.config.ts
/** What the reporter drops, how much one page sends, and what a fallback shows. */
const errorsConfig = {
  // A stack that starts in a browser extension: code the page never shipped.
  EXTENSION_FRAME_PATTERN: /(chrome|moz|safari(-web)?)-extension:\/\//,
  // Cancelling is not failing: work stopped on purpose rejects with an AbortError.
  IGNORED_ERROR_NAMES_SET: new Set(["AbortError"]) as ReadonlySet<string>,
  // Browser noise with nothing to fix, and a third-party script's error with its details hidden.
  IGNORED_MESSAGE_PATTERNS_LIST: [/^ResizeObserver loop/, /^Script error\.?$/] as readonly RegExp[],
  // Development shows the error itself in a fallback; production never does.
  IS_DETAIL_SHOWN: __RELEASE_ID__ === "development",
  // The recent reports a sink that attaches late receives, such as the tracker loaded when idle.
  MAX_BACKLOG_REPORTS: 20,
  // One failure repeating in a loop is a few reports, not thousands.
  MAX_REPORTS_PER_MESSAGE: 5
} as const;

export default errorsConfig;
```

`__RELEASE_ID__` is the build's release id
([web-release-watcher.md § New releases](../../build-architecture/references/web-release-watcher.md#new-releases)),
`"development"` in a development build.

## 2. Any thrown value as an Error

```ts
// base/thrown-value.error.ts
/** Something other than an Error was thrown or rejected; `cause` holds the value itself. */
export default class ThrownValueError extends Error {
  override readonly name = "ThrownValueError";
}
```

```ts
// base/to-error.ts
import ThrownValueError from "#web/base/thrown-value.error.ts";

const describeThrown = (thrown: unknown): string => {
  if (typeof thrown === "string") return thrown;
  try {
    return JSON.stringify(thrown) ?? String(thrown);
  } catch {
    return String(thrown);
  }
};

/** The thrown value as an Error: an Error as it is, anything else wrapped, the value as `cause`. */
export const toError = (thrown: unknown): Error =>
  thrown instanceof Error
    ? thrown
    : new ThrownValueError(describeThrown(thrown), { cause: thrown });
```

JavaScript throws anything: a string, a response object, `undefined`. Everything past this point
holds an `Error`, with a message, a stack, and the original value as its `cause`.

## 3. The reporter

```ts
// core/errors/error-reporter.ts
import { toError } from "#web/base/to-error.ts";
import errorsConfig from "#web/config/errors.config.ts";
import type { Web } from "#web/index.ts";

type ErrorReport = Web.Core.Errors.ErrorReport;
type ErrorSink = Web.Core.Errors.ErrorSink;

const STACK_FRAME_PATTERN = /:\d+:\d+/;

/**
 * The one place an error is reported. Each error goes out once, whoever saw it first (the root, a
 * window listener, a catch); noise is dropped, a repeating failure is capped, and a sink that
 * attaches late receives the recent reports.
 */
export default class ErrorReporter {
  readonly #releaseId: string;
  readonly #readPath: () => string;
  readonly #sinksList: ErrorSink[] = [];
  readonly #reportedErrorsSet = new WeakSet<Error>();
  readonly #messageCountsMap = new Map<string, number>();
  readonly #backlogReportsList: ErrorReport[] = [];

  constructor({ releaseId, readPath }: Web.Core.Errors.ErrorReporter.ConstructorDeps) {
    this.#releaseId = releaseId;
    this.#readPath = readPath;
  }

  /** Adds a destination and sends it the recent reports it missed. */
  addSink(sink: ErrorSink): void {
    this.#sinksList.push(sink);

    for (const report of this.#backlogReportsList) {
      this.#sendToSink(sink, report);
    }
  }

  /** Reports a thrown value unless it went out already or is noise; true when it went out. */
  report(thrown: unknown, context: Web.Core.Errors.ErrorContext): boolean {
    const error = toError(thrown);

    if (this.#reportedErrorsSet.has(error) || this.#getIsIgnored(error)) {
      return false;
    }

    this.#reportedErrorsSet.add(error);

    const messageKey = `${error.name}: ${error.message}`;
    const messageCount = (this.#messageCountsMap.get(messageKey) ?? 0) + 1;

    this.#messageCountsMap.set(messageKey, messageCount);

    if (messageCount > errorsConfig.MAX_REPORTS_PER_MESSAGE) {
      return false;
    }

    const report: ErrorReport = {
      ...context,
      error,
      releaseId: this.#releaseId,
      pagePath: this.#readPath()
    };

    this.#backlogReportsList.push(report);

    if (this.#backlogReportsList.length > errorsConfig.MAX_BACKLOG_REPORTS) {
      this.#backlogReportsList.shift();
    }

    for (const sink of this.#sinksList) {
      this.#sendToSink(sink, report);
    }

    return true;
  }

  #getIsIgnored(error: Error): boolean {
    const firstFrameLine = error.stack?.split("\n").find(line => STACK_FRAME_PATTERN.test(line));

    return (
      errorsConfig.IGNORED_ERROR_NAMES_SET.has(error.name) ||
      errorsConfig.IGNORED_MESSAGE_PATTERNS_LIST.some(pattern => pattern.test(error.message)) ||
      errorsConfig.EXTENSION_FRAME_PATTERN.test(firstFrameLine ?? "")
    );
  }

  /** A failing sink neither breaks the caller nor keeps the report from the other sinks. */
  #sendToSink(sink: ErrorSink, report: ErrorReport): void {
    try {
      sink.send(report);
    } catch (sinkError) {
      console.warn("An error sink failed", sinkError);
    }
  }
}

declare module "@acme/app-web" {
  namespace Web.Core.Errors {
    /** Where an error was seen: the entry, React's root, a listener, the API client, a catch. */
    type ErrorSource =
      "start" | "boundary" | "root" | "recovered" | "window" | "promise" | "request" | "handled";

    type ErrorContext = Readonly<{
      source: ErrorSource;
      /** The `name` of the boundary that caught it. */
      boundaryName?: string | undefined;
      /** Where in the component tree it was thrown, as React reports it. */
      componentStack?: string | undefined;
    }>;

    type ErrorReport = ErrorContext &
      Readonly<{
        error: Error;
        releaseId: string;
        /** The page's path without its query, which may hold what a report must not carry. */
        pagePath: string;
      }>;

    /** A destination for reports: the console, the error tracker. */
    interface ErrorSink {
      send(report: ErrorReport): void;
    }
  }

  namespace Web.Core.Errors.ErrorReporter {
    type INSTANCE = ErrorReporter;
    type ConstructorDeps = Readonly<{ releaseId: string; readPath: () => string }>;
  }
}
```

- **Once per error.** The same error object can reach the reporter from the API client, a boundary,
  and the window; a `WeakSet` keeps the first and lets the rest go, without holding the error in
  memory.
- **Noise is dropped by rule, in the config**: a cancellation (`AbortError`), a resize observer's
  skipped frame, a third-party script's masked `Script error.`, and a stack that starts in a browser
  extension. Each pattern names something with nothing to fix in the app.
- **A flood is capped**: one message goes out five times per page. A failure inside a loop or a
  polling interval would otherwise send thousands of copies and spend the tracker's quota.
- **A late sink catches up.** The console sink attaches at the entry; the tracker loads when the
  first view is idle and receives the last twenty reports when it attaches.
- **A failing sink is contained.** A tracker that throws neither breaks the caller (React's root, a
  listener) nor keeps the report from the console.
- **The path, never the query.** A query may hold a token, an email, or a search; the report keeps
  the path, which locates the page.

## 4. Sinks

```ts
// core/errors/console-error-sink.ts
import type { Web } from "#web/index.ts";

/**
 * Writes each report to the console, where development reads it and a support session finds it.
 * React logs a caught error itself only while the root has no `onCaughtError` of its own.
 */
export default class ConsoleErrorSink implements Web.Core.Errors.ErrorSink {
  readonly #errorOutput: Pick<Console, "error">;

  constructor({ errorOutput }: Readonly<{ errorOutput: Pick<Console, "error"> }>) {
    this.#errorOutput = errorOutput;
  }

  send({ error, source, boundaryName, componentStack }: Web.Core.Errors.ErrorReport): void {
    const label = boundaryName === undefined ? source : `${source}: ${boundaryName}`;

    this.#errorOutput.error(`[${label}]`, error, componentStack ?? "");
  }
}
```

```ts
// core/errors/tracker-error-sink.ts
import type { Web } from "#web/index.ts";

/** @external The error tracker's client: its SDK takes an exception with tags and extra data. */
type TrackerClient = {
  captureException(
    error: Error,
    context: { tags: Record<string, string>; extra: Record<string, unknown> }
  ): unknown;
};

/** Sends each report to the error tracker, tagged so its issues group by source and release. */
export default class TrackerErrorSink implements Web.Core.Errors.ErrorSink {
  readonly #trackerClient: TrackerClient;

  constructor({ trackerClient }: Readonly<{ trackerClient: TrackerClient }>) {
    this.#trackerClient = trackerClient;
  }

  send(report: Web.Core.Errors.ErrorReport): void {
    const { error, source, releaseId, pagePath, boundaryName, componentStack } = report;

    this.#trackerClient.captureException(error, {
      tags: { source, release: releaseId, boundary: boundaryName ?? "none" },
      extra: { pagePath, componentStack }
    });
  }
}
```

- The tracker sink calls the client it is given; `error-tracker-client.adapter.ts` sets up the
  vendor's SDK with the release id and **turns off the SDK's own global handlers**, so the reporter
  alone decides what goes out, once.
- The tracker matches a report's stack to the hidden source maps the release uploaded under the same
  id ([transforms.md § Source maps](../../build-architecture/references/transforms.md#source-maps)).

## 5. What React never sees

```ts
// core/errors/uncaught-error-listener.ts
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import type { Web } from "#web/index.ts";

/**
 * Reports what nothing caught: an error thrown in an event handler or a timer, and a rejected
 * promise nobody awaited. React's boundaries never see these, and the page stays as it was.
 */
export default class UncaughtErrorListener {
  readonly #errorReporter: ErrorReporter;
  readonly #eventTarget: Web.Core.Errors.UncaughtErrorListener.ErrorEventTarget;
  readonly #reportErrorEvent = (event: ErrorEvent): void => {
    // A script from another origin, loaded without CORS, hides its error: only a message arrives.
    this.#errorReporter.report(event.error ?? new Error(event.message), { source: "window" });
  };
  readonly #reportRejection = (event: PromiseRejectionEvent): void => {
    this.#errorReporter.report(event.reason, { source: "promise" });
  };

  #isListening = false;

  constructor({
    errorReporter,
    eventTarget
  }: Web.Core.Errors.UncaughtErrorListener.ConstructorDeps) {
    this.#errorReporter = errorReporter;
    this.#eventTarget = eventTarget;
  }

  start(): void {
    if (this.#isListening) return;
    this.#isListening = true;
    this.#eventTarget.addEventListener("error", this.#reportErrorEvent);
    this.#eventTarget.addEventListener("unhandledrejection", this.#reportRejection);
  }

  stop(): void {
    if (!this.#isListening) return;
    this.#isListening = false;
    this.#eventTarget.removeEventListener("error", this.#reportErrorEvent);
    this.#eventTarget.removeEventListener("unhandledrejection", this.#reportRejection);
  }
}

declare module "@acme/app-web" {
  namespace Web.Core.Errors.UncaughtErrorListener {
    type INSTANCE = UncaughtErrorListener;

    /** The window, as far as the listener uses it. */
    type ErrorEventTarget = {
      addEventListener(type: "error", listener: (event: ErrorEvent) => void): void;
      addEventListener(
        type: "unhandledrejection",
        listener: (event: PromiseRejectionEvent) => void
      ): void;
      removeEventListener(type: "error", listener: (event: ErrorEvent) => void): void;
      removeEventListener(
        type: "unhandledrejection",
        listener: (event: PromiseRejectionEvent) => void
      ): void;
    };

    type ConstructorDeps = Readonly<{
      errorReporter: ErrorReporter;
      eventTarget: ErrorEventTarget;
    }>;
  }
}
```

- **React's boundaries catch only render errors**: an error in a component's render, a lifecycle
  method, or a hook's body while rendering. An error thrown in an event handler, a timer, or an
  awaited promise passes them by; React leaves the page as it was, and the window receives it.
- **`error` and `unhandledrejection` cover what is left.** A rejection fires the event only when
  nothing has handled it once its microtasks have run, so a failure that is awaited and handled
  never arrives.
- **A resource that fails to load** (an image, a script tag) fires its `error` on the element
  without bubbling, so it never reaches this listener; the component that shows it handles it.
- **Scripts from another origin load with CORS**, or their errors arrive as `Script error.`, with no
  message, file, or stack: the page's script tags carry `crossorigin` (Vite adds it; under webpack,
  `output.crossOriginLoading: "anonymous"` covers the chunks it loads), and the asset host answers
  with `Access-Control-Allow-Origin`.

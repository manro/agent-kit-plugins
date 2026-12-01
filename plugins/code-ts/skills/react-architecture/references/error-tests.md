# React error handling tests

Details for [React Architecture](../SKILL.md).

Example order. [Reporting (§§ 1–5)](error-reporting.md),
[API client (§ 6)](request-errors.md#6-the-api-client),
[Boundary (§ 7)](error-fallbacks.md#7-the-boundary),
[Failures outside render (§ 8)](request-errors.md#8-failures-outside-render),
[Fallbacks and layers (§§ 9–10)](error-fallbacks.md#9-error-kinds-and-fallbacks),
[Startup (§ 11)](error-startup.md), [Tests (§ 12)](error-tests.md).

## Contents

- [12. Tests](#12-tests)

## 12. Tests

The reporter, the listener, and the API client run in plain suites; the boundary, the hooks, and the
fallbacks render into a DOM (happy-dom, registered before the suites load) through the app's own
root:

```ts
import { GlobalRegistrator } from "@happy-dom/global-registrator";

GlobalRegistrator.register({ url: "https://app.test/video/v1?tab=notes" });
Object.assign(globalThis, { __RELEASE_ID__: "release-7", IS_REACT_ACT_ENVIRONMENT: true });
```

```ts
// test/core/errors/error-reporter.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";

import ErrorReporter from "#web/core/errors/error-reporter.ts";
import type { Web } from "#web/index.ts";

type ErrorReport = Web.Core.Errors.ErrorReport;

const buildReporter = (): { errorReporter: ErrorReporter; reportsList: ErrorReport[] } => {
  const reportsList: ErrorReport[] = [];
  const errorReporter = new ErrorReporter({ releaseId: "release-7", readPath: () => "/video/v1" });

  errorReporter.addSink({ send: report => reportsList.push(report) });

  return { errorReporter, reportsList };
};

test("an error seen twice, by the root and by a listener, is reported once", () => {
  const { errorReporter, reportsList } = buildReporter();
  const error = new TypeError("Cannot read properties of undefined");

  assert.equal(errorReporter.report(error, { source: "boundary", boundaryName: "page" }), true);
  assert.equal(errorReporter.report(error, { source: "window" }), false);
  assert.deepEqual(
    reportsList.map(({ source, boundaryName, releaseId, pagePath }) => ({
      source,
      boundaryName,
      releaseId,
      pagePath
    })),
    [{ source: "boundary", boundaryName: "page", releaseId: "release-7", pagePath: "/video/v1" }]
  );
});

test("a thrown value that is not an Error is wrapped, with the value as its cause", () => {
  const { errorReporter, reportsList } = buildReporter();

  errorReporter.report({ code: 42 }, { source: "promise" });

  assert.equal(reportsList[0]?.error.name, "ThrownValueError");
  assert.equal(reportsList[0]?.error.message, '{"code":42}');
  assert.deepEqual(reportsList[0]?.error.cause, { code: 42 });
});

test("cancelling, browser noise, and extension code are not reported", () => {
  const { errorReporter, reportsList } = buildReporter();
  const extensionError = new Error("x is not a function");

  extensionError.stack = "Error: x is not a function\n    at chrome-extension://abc/content.js:1:2";

  errorReporter.report(new DOMException("The user aborted a request.", "AbortError"), {
    source: "promise"
  });
  errorReporter.report(new Error("ResizeObserver loop completed with undelivered notifications."), {
    source: "window"
  });
  errorReporter.report(new Error("Script error."), { source: "window" });
  errorReporter.report(extensionError, { source: "window" });

  assert.deepEqual(reportsList, []);
});

test("one message repeating in a loop is reported five times at most", () => {
  const { errorReporter, reportsList } = buildReporter();

  for (let attemptNo = 1; attemptNo <= 8; attemptNo += 1) {
    errorReporter.report(new Error("Polling failed"), { source: "promise" });
  }

  assert.equal(reportsList.length, 5);
});

test("a sink that attaches late receives the recent reports, the newest twenty", () => {
  const { errorReporter } = buildReporter();
  const lateReportsList: ErrorReport[] = [];

  for (let errorNo = 1; errorNo <= 25; errorNo += 1) {
    errorReporter.report(new Error(`Failure ${errorNo}`), { source: "window" });
  }

  errorReporter.addSink({ send: report => lateReportsList.push(report) });

  assert.equal(lateReportsList.length, 20);
  assert.equal(lateReportsList[0]?.error.message, "Failure 6");
});

test("a failing sink keeps the report from neither the caller nor the other sinks", () => {
  const { errorReporter, reportsList } = buildReporter();
  const consoleWarn = console.warn;

  console.warn = () => {};

  try {
    errorReporter.addSink({
      send: () => {
        throw new Error("Tracker down");
      }
    });
    errorReporter.addSink({ send: report => reportsList.push(report) });

    assert.equal(errorReporter.report(new Error("Save failed"), { source: "handled" }), true);
    assert.equal(reportsList.length, 2);
  } finally {
    console.warn = consoleWarn;
  }
});
```

```ts
// test/core/errors/uncaught-error-listener.test.ts
import assert from "node:assert/strict";
import { afterEach, test } from "node:test";

import ErrorReporter from "#web/core/errors/error-reporter.ts";
import UncaughtErrorListener from "#web/core/errors/uncaught-error-listener.ts";
import type { Web } from "#web/index.ts";

let startedListener: UncaughtErrorListener | null = null;

afterEach(() => {
  startedListener?.stop();
  startedListener = null;
});

/** A listener on the suite's DOM window, and the reports it makes. */
const collectReportsList = (): Web.Core.Errors.ErrorReport[] => {
  const reportsList: Web.Core.Errors.ErrorReport[] = [];
  const errorReporter = new ErrorReporter({ releaseId: "release-7", readPath: () => "/" });

  errorReporter.addSink({ send: report => reportsList.push(report) });
  startedListener = new UncaughtErrorListener({ errorReporter, eventTarget: window });
  startedListener.start();

  return reportsList;
};

const emitRejection = (reason: unknown): void => {
  window.dispatchEvent(Object.assign(new Event("unhandledrejection"), { reason }));
};

test("an error thrown in a handler and a rejection nobody awaited are reported", () => {
  const reportsList = collectReportsList();

  window.dispatchEvent(new ErrorEvent("error", { error: new Error("Click handler failed") }));
  emitRejection(new Error("Upload failed"));

  assert.deepEqual(
    reportsList.map(({ error, source }) => [source, error.message]),
    [
      ["window", "Click handler failed"],
      ["promise", "Upload failed"]
    ]
  );
});

test("an error event without its error object is reported from its message", () => {
  const reportsList = collectReportsList();

  window.dispatchEvent(new ErrorEvent("error", { message: "Uncaught RangeError: bad" }));

  assert.equal(reportsList[0]?.error.message, "Uncaught RangeError: bad");
});

test("starting twice listens once, and a stopped listener reports nothing", () => {
  const reportsList = collectReportsList();

  startedListener?.start();
  window.dispatchEvent(new ErrorEvent("error", { error: new Error("First") }));
  startedListener?.stop();
  window.dispatchEvent(new ErrorEvent("error", { error: new Error("Second") }));

  assert.deepEqual(
    reportsList.map(({ error }) => error.message),
    ["First"]
  );
});
```

```ts
// test/core/http/http-client.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";

import ErrorReporter from "#web/core/errors/error-reporter.ts";
import HttpClient from "#web/core/http/http-client.ts";
import type { Web } from "#web/index.ts";

/** A client over a fetch that answers `respond`, and the reports it made. */
const buildClient = (
  respond: (signal: AbortSignal | null | undefined) => Promise<Response>
): { httpClient: HttpClient; reportsList: Web.Core.Errors.ErrorReport[] } => {
  const reportsList: Web.Core.Errors.ErrorReport[] = [];
  const errorReporter = new ErrorReporter({ releaseId: "release-7", readPath: () => "/" });

  errorReporter.addSink({ send: report => reportsList.push(report) });

  return {
    httpClient: new HttpClient({
      baseUrl: "/api",
      errorReporter,
      fetchResponse: async (_input, init) => respond(init?.signal)
    }),
    reportsList
  };
};

test("a server error is reported once and still reaches the caller", async () => {
  const { httpClient, reportsList } = buildClient(async () => new Response("", { status: 503 }));

  await assert.rejects(httpClient.readJson("/videos/v1"), {
    name: "HttpStatusError",
    statusCode: 503
  });
  assert.deepEqual(
    reportsList.map(({ source, error }) => [source, error.message]),
    [["request", "503 for /videos/v1"]]
  );
});

test("a 4xx is an answer for the caller, never a report", async () => {
  const { httpClient, reportsList } = buildClient(async () => new Response("", { status: 404 }));

  await assert.rejects(httpClient.readJson("/videos/gone"), { statusCode: 404 });
  assert.deepEqual(reportsList, []);
});

test("a network failure online is reported; a cancelled request is not", async () => {
  const failing = buildClient(async () => {
    throw new TypeError("Failed to fetch");
  });

  await assert.rejects(failing.httpClient.readJson("/videos/v1"), TypeError);
  assert.equal(failing.reportsList.length, 1);

  const abortController = new AbortController();
  const cancelled = buildClient(async signal => {
    abortController.abort();
    throw signal?.reason;
  });

  await assert.rejects(
    cancelled.httpClient.readJson("/videos/v1", { signal: abortController.signal })
  );
  assert.deepEqual(cancelled.reportsList, []);
});

test("a good answer is its JSON, unchecked", async () => {
  const { httpClient } = buildClient(async () => Response.json({ id: "v1", title: "Intro" }));

  assert.deepEqual(await httpClient.readJson("/videos/v1"), { id: "v1", title: "Intro" });
});
```

```tsx
// test/base/error-boundary.test.tsx
import assert from "node:assert/strict";
import { afterEach, test } from "node:test";

import { act, lazy, Suspense, useEffect } from "react";
import type { Root } from "react-dom/client";

import { SectionErrorFallback } from "#web/app/comp/errors/SectionErrorFallback.tsx";
import { VideoPlayer } from "#web/app/comp/player/VideoPlayer.tsx";
import { createAppRoot } from "#web/app/create-app-root.ts";
import { ErrorBoundary, type FallbackProps } from "#web/base/ErrorBoundary.tsx";
import { useThrowToBoundary } from "#web/base/useThrowToBoundary.tsx";
import errorReporterContext from "#web/core/errors/error-reporter-context.ts";
import ErrorReporter from "#web/core/errors/error-reporter.ts";
import releaseWatcherContext from "#web/core/release/release-watcher-context.ts";
import ReleaseWatcher from "#web/core/release/release-watcher.ts";
import type { Web } from "#web/index.ts";

const MODULE_LOAD_MESSAGE = "Failed to fetch dynamically imported module: /scripts/Player.js";

let mountedRoot: Root | null = null;
let latestReleaseId = "release-7";

/** A watcher whose release file says `latestReleaseId`, on a visible page. */
const releaseWatcher = new ReleaseWatcher(
  {
    releaseSource: { readReleaseId: async () => ({ status: "read", releaseId: latestReleaseId }) },
    pageHost: { getIsHidden: () => false, addVisibilityListener: () => () => {}, reload: () => {} },
    scheduler: { runEvery: () => () => {} },
    getIsReloadSafe: () => false
  },
  { currentReleaseId: "release-7" }
);

afterEach(async () => {
  await act(async () => mountedRoot?.unmount());
  mountedRoot = null;
  document.body.replaceChildren();
});

const mount = async (
  element: React.ReactNode
): Promise<{ container: HTMLElement; reportsList: Web.Core.Errors.ErrorReport[] }> => {
  const reportsList: Web.Core.Errors.ErrorReport[] = [];
  const errorReporter = new ErrorReporter({ releaseId: "release-7", readPath: () => "/video/v1" });
  const container = document.createElement("div");

  errorReporter.addSink({ send: report => reportsList.push(report) });
  document.body.append(container);
  mountedRoot = createAppRoot(container, errorReporter);
  await act(async () =>
    mountedRoot?.render(
      <errorReporterContext.Provider value={errorReporter}>
        <releaseWatcherContext.Provider value={releaseWatcher}>
          {element}
        </releaseWatcherContext.Provider>
      </errorReporterContext.Provider>
    )
  );

  return { container, reportsList };
};

const renderMessage = ({ error, resetBoundary }: FallbackProps): React.ReactNode => (
  <button type="button" onClick={resetBoundary}>
    {`failed: ${error.message}`}
  </button>
);

const crashState = { isCrashing: true };

const Crash: React.FC = () => {
  if (crashState.isCrashing) throw new Error("Crash");
  return <p>content</p>;
};

Crash.displayName = "Crash";

test("a render error shows the fallback, reported once with the boundary's name", async () => {
  crashState.isCrashing = true;

  const { container, reportsList } = await mount(
    <ErrorBoundary name="page" renderFallback={renderMessage}>
      <Crash />
    </ErrorBoundary>
  );

  assert.equal(container.textContent, "failed: Crash");
  assert.deepEqual(
    reportsList.map(({ source, boundaryName, pagePath }) => ({ source, boundaryName, pagePath })),
    [{ source: "boundary", boundaryName: "page", pagePath: "/video/v1" }]
  );
  assert.match(reportsList[0]?.componentStack ?? "", /Crash/);
});

test("a retry mounts the part again, and a changed key clears the error", async () => {
  crashState.isCrashing = true;

  const { container } = await mount(
    <ErrorBoundary name="page" renderFallback={renderMessage}>
      <Crash />
    </ErrorBoundary>
  );

  crashState.isCrashing = false;
  await act(async () => container.querySelector("button")?.click());
  assert.equal(container.textContent, "content");

  crashState.isCrashing = true;
  await act(async () =>
    mountedRoot?.render(
      <ErrorBoundary name="page" renderFallback={renderMessage} resetKeysList={["/a"]}>
        <Crash />
      </ErrorBoundary>
    )
  );
  assert.equal(container.textContent, "failed: Crash");

  crashState.isCrashing = false;
  await act(async () =>
    mountedRoot?.render(
      <ErrorBoundary name="page" renderFallback={renderMessage} resetKeysList={["/b"]}>
        <Crash />
      </ErrorBoundary>
    )
  );
  assert.equal(container.textContent, "content");
});

const FailingRead: React.FC = () => {
  const throwToBoundary = useThrowToBoundary();

  useEffect(() => {
    Promise.reject(new Error("Read failed")).catch(throwToBoundary);
  }, [throwToBoundary]);

  return <p>reading</p>;
};

FailingRead.displayName = "FailingRead";

test("a failure outside render reaches the boundary through useThrowToBoundary", async () => {
  const { container, reportsList } = await mount(
    <ErrorBoundary name="page" renderFallback={renderMessage}>
      <FailingRead />
    </ErrorBoundary>
  );

  assert.equal(container.textContent, "failed: Read failed");
  assert.deepEqual(
    reportsList.map(({ source, error }) => [source, error.message]),
    [["boundary", "Read failed"]]
  );
});

test("a failed lazy import stays failed after a retry: only a reload loads it again", async () => {
  let importCount = 0;
  const Player = lazy(() => {
    importCount += 1;
    return Promise.reject(new Error(MODULE_LOAD_MESSAGE));
  });

  const { container } = await mount(
    <ErrorBoundary name="video-player" renderFallback={renderMessage}>
      <Suspense fallback={<p>loading</p>}>
        <Player />
      </Suspense>
    </ErrorBoundary>
  );

  assert.equal(container.textContent, `failed: ${MODULE_LOAD_MESSAGE}`);
  await act(async () => container.querySelector("button")?.click());
  assert.equal(container.textContent, `failed: ${MODULE_LOAD_MESSAGE}`);
  assert.equal(importCount, 1);
});

test("an error nothing caught is reported from the root, and the shell's page shows", async () => {
  crashState.isCrashing = true;

  // Inside `act`, React throws such an error into the suite instead of calling `onUncaughtError`.
  const reportsList: Web.Core.Errors.ErrorReport[] = [];
  const errorReporter = new ErrorReporter({ releaseId: "release-7", readPath: () => "/video/v1" });
  const container = document.createElement("div");

  errorReporter.addSink({ send: report => reportsList.push(report) });
  document.body.append(container);
  Object.assign(globalThis, { IS_REACT_ACT_ENVIRONMENT: false });

  try {
    mountedRoot = createAppRoot(container, errorReporter);
    mountedRoot.render(<Crash />);
    await new Promise(resolve => setTimeout(resolve, 50));
  } finally {
    Object.assign(globalThis, { IS_REACT_ACT_ENVIRONMENT: true });
  }

  assert.equal(container.textContent, "");
  assert.deepEqual(
    reportsList.map(({ source, error }) => [source, error.message]),
    [["root", "Crash"]]
  );
  assert.equal(document.getElementById("shell")?.textContent, "The app could not start.");
});

test("the section fallback retries a bug, and reloads after a release or offline", async () => {
  const readButtonTextsList = async (error: Error): Promise<string[]> => {
    const fallback = await mount(
      <SectionErrorFallback error={error} resetBoundary={() => {}} size="compact" />
    );
    const textsList = [...fallback.container.querySelectorAll("button")].map(
      button => button.textContent
    );

    await act(async () => mountedRoot?.unmount());
    mountedRoot = null;

    return textsList;
  };

  assert.deepEqual(await readButtonTextsList(new Error("Cannot read x")), ["Try again"]);
  assert.deepEqual(await readButtonTextsList(new Error(MODULE_LOAD_MESSAGE)), ["Reload"]);

  const { container } = await mount(
    <SectionErrorFallback error={new Error("Cannot read x")} resetBoundary={() => {}} size="page" />
  );

  Object.defineProperty(navigator, "onLine", { configurable: true, value: false });
  await act(async () => window.dispatchEvent(new Event("offline")));

  assert.equal(container.querySelector("h2")?.textContent, "You're offline");
  assert.equal(container.querySelector("button")?.textContent, "Reload");
  Object.defineProperty(navigator, "onLine", { configurable: true, value: true });
});

test("once a newer release is out, a bug's fallback reloads instead of retrying", async () => {
  const { container } = await mount(
    <SectionErrorFallback error={new Error("Cannot read x")} resetBoundary={() => {}} size="page" />
  );

  assert.equal(container.querySelector("button")?.textContent, "Try again");

  latestReleaseId = "release-8";
  await act(async () => {
    await releaseWatcher.check();
  });

  assert.equal(container.querySelector("h2")?.textContent, "A new version is out");
  assert.equal(container.querySelector("button")?.textContent, "Reload");
});

test("a failure a hook shows itself is reported through the app's reporter", async () => {
  const { container, reportsList } = await mount(<VideoPlayer sourceUrl="/media/intro.mp4" />);

  await act(async () => container.querySelector("video")?.dispatchEvent(new Event("error")));

  assert.equal(container.textContent, "This video can't play here.");
  assert.deepEqual(
    reportsList.map(({ source, error }) => [source, error.name]),
    [["handled", "MediaPlaybackError"]]
  );
});
```

```ts
// test/app/comp/errors/get-error-kind.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";

import { getErrorKind } from "#web/app/comp/errors/get-error-kind.ts";

const BUG = new Error("Cannot read properties of undefined");

test("offline explains any failure; a failed chunk or a newer release asks for a reload", () => {
  const chunkError = Object.assign(new Error("Loading chunk 42 failed."), {
    name: "ChunkLoadError"
  });
  const cssError = new Error("Unable to preload CSS for /styles/a.css");

  assert.equal(getErrorKind(BUG, { isOnline: false, hasNewRelease: true }), "offline");
  assert.equal(getErrorKind(chunkError, { isOnline: true, hasNewRelease: false }), "release");
  assert.equal(getErrorKind(cssError, { isOnline: true, hasNewRelease: false }), "release");
  assert.equal(getErrorKind(BUG, { isOnline: true, hasNewRelease: true }), "release");
  assert.equal(getErrorKind(BUG, { isOnline: true, hasNewRelease: false }), "bug");
});
```

- **`act` throws an uncaught error into the suite** instead of calling `onUncaughtError`, so the
  suite for the root's last line renders outside `act` and waits a tick.
- **`lazy()` keeping its failure is a test, not a belief**: the retry renders the same failure, and
  the import ran once.

# The web release watcher

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [New releases](#new-releases)

## New releases

A page left open keeps running the release it loaded. It learns of a newer one by asking, and loads
it at a moment that costs the person nothing.

- **One id per release, from one source.** The client build defines the id in the bundle
  (`__RELEASE_ID__`) and writes `release.json` from the same value in the same compilation
  ([`createReleasePluginsList`](webpack-production.md#webpack-parts) in `webpack.parts.ts`). CI
  passes the commit as `RELEASE_ID`, so every build of one commit agrees; without it, the build's
  own time is the id. A static host serves the file like any other, so no server endpoint is needed.
  Development defines `development`, and the watcher stays off.
- **The release file is revalidated like the HTML** (`no-cache`), under a stable name beside it.
- **A service watches, not a component.** `ReleaseWatcher` is a framework-free class that the
  composition root builds and starts once. The network, the page, and the timers sit behind ports,
  so a suite drives it with fakes. It checks on an interval and whenever the page comes back into
  view, so a person returning after hours checks at once, and it announces each newer id once, as a
  typed event.
- **A hidden page reloads by itself; a visible one asks.** When the page is hidden, or goes hidden
  with a newer release known, it reloads if nothing would be lost: no active leave blocker, no
  upload in flight. A visible page shows a refresh offer, and the person chooses the moment.
- **Failures stay quiet.** An unreachable file (offline, mid-deploy) is an outcome, not an error,
  and the next check asks again.
- **It works beside `loadChunk`.** The watcher catches a release before anything breaks; `loadChunk`
  reloads once when a chunk fails anyway
  ([§ Lazy chunks and a deploy](web-chunks.md#lazy-chunks-and-a-deploy)).

Under Vite, [`createReleasePlugin`](vite-production.md#vite-parts) in `vite.parts.ts` does the same:
`define` for the constant, and `generateBundle` for the file.

```ts
// src/globals.d.ts
/** The release this bundle belongs to, defined by the build; `development` in development. */
declare const __RELEASE_ID__: string;
```

```ts
// src/core/release/types.ts
declare module "@acme/app-web" {
  namespace Web.Core.Release {
    /** What the release file says, or that it could not be read (offline, a deploy in progress). */
    type ReleaseRead = { status: "read"; releaseId: string } | { status: "unreachable" };

    /** Where the current release id comes from: `release.json` beside the HTML. */
    interface ReleaseSource {
      readReleaseId(): Promise<ReleaseRead>;
    }

    /** The page the app runs in: whether anyone sees it, and how to load it again. */
    interface PageHost {
      getIsHidden(): boolean;
      addVisibilityListener(listener: (isHidden: boolean) => void): () => void;
      reload(): void;
    }

    type CheckOutcome =
      { status: "current" } | { status: "released"; releaseId: string } | { status: "unreachable" };
  }
}

export {};
```

```ts
// src/core/release/release-watcher.ts
import EventerBase from "#web/base/eventer-base.ts";
import type { Web } from "@acme/app-web";

// A release rarely lands twice an hour; a returning person triggers a check of their own.
const DEFAULT_CHECK_INTERVAL_MS = 5 * 60 * 1000;

/**
 * Learns that a newer release is out. It checks the release file on an interval and whenever the
 * page comes back into view; on a new release it announces it once, and reloads a hidden page by
 * itself when nothing on it would be lost. A visible page shows the person a refresh instead.
 */
export default class ReleaseWatcher extends EventerBase<Web.Core.Release.ReleaseWatcher.Listeners> {
  readonly #releaseSource: Web.Core.Release.ReleaseSource;
  readonly #pageHost: Web.Core.Release.PageHost;
  readonly #scheduler: Web.Base.Scheduler;
  readonly #getIsReloadSafe: () => boolean;
  readonly #currentReleaseId: string;
  readonly #checkIntervalMs: number;

  #newReleaseId: string | null = null;
  #stopsList: (() => void)[] = [];

  constructor(
    {
      pageHost,
      releaseSource,
      scheduler,
      getIsReloadSafe
    }: Readonly<{
      pageHost: Web.Core.Release.PageHost;
      releaseSource: Web.Core.Release.ReleaseSource;
      scheduler: Web.Base.Scheduler;
      /** False while the page holds unsaved work: an active leave blocker, an upload. */
      getIsReloadSafe: () => boolean;
    }>,
    {
      currentReleaseId,
      checkIntervalMs = DEFAULT_CHECK_INTERVAL_MS
    }: Readonly<{ currentReleaseId: string; checkIntervalMs?: number }>
  ) {
    super();
    this.#pageHost = pageHost;
    this.#releaseSource = releaseSource;
    this.#scheduler = scheduler;
    this.#getIsReloadSafe = getIsReloadSafe;
    this.#currentReleaseId = currentReleaseId;
    this.#checkIntervalMs = checkIntervalMs;
  }

  /** The newer release the page has not loaded yet, or null. */
  getNewReleaseId(): string | null {
    return this.#newReleaseId;
  }

  start(): void {
    if (this.#stopsList.length > 0) {
      return;
    }

    this.#stopsList = [
      this.#scheduler.runEvery(this.#checkIntervalMs, () => void this.check()),
      this.#pageHost.addVisibilityListener(isHidden => {
        if (isHidden) {
          this.#reloadIfSafe();
        } else {
          void this.check();
        }
      })
    ];
  }

  stop(): void {
    for (const stop of this.#stopsList) {
      stop();
    }

    this.#stopsList = [];
  }

  async check(): Promise<Web.Core.Release.CheckOutcome> {
    const releaseRead = await this.#releaseSource.readReleaseId();

    if (releaseRead.status === "unreachable") {
      return { status: "unreachable" };
    }

    const { releaseId } = releaseRead;

    if (releaseId === this.#currentReleaseId) {
      return { status: "current" };
    }

    if (releaseId !== this.#newReleaseId) {
      this.#newReleaseId = releaseId;
      this.emit("released", releaseId);
    }

    if (this.#pageHost.getIsHidden()) {
      this.#reloadIfSafe();
    }

    return { status: "released", releaseId };
  }

  /** Loads the new release now, because the person asked for it. */
  reload(): void {
    this.#pageHost.reload();
  }

  #reloadIfSafe(): void {
    if (this.#newReleaseId !== null && this.#getIsReloadSafe()) {
      this.#pageHost.reload();
    }
  }
}

declare module "@acme/app-web" {
  namespace Web.Core.Release.ReleaseWatcher {
    type INSTANCE = ReleaseWatcher;

    type Listeners = {
      /** Once per newer release, with its id. */
      released: (releaseId: string) => void;
    };
  }
}
```

```ts
// src/core/release/release-file-source.adapter.ts
import type { Web } from "@acme/app-web";

// Beside the HTML, under a name every release keeps, revalidated like the HTML.
const RELEASE_FILE_NAME = "release.json";

type FetchFile = (url: string, init: RequestInit) => Promise<Pick<Response, "ok" | "json">>;

function getIsReleaseFile(parsedJson: unknown): parsedJson is { releaseId: string } {
  return (
    typeof parsedJson === "object" &&
    parsedJson !== null &&
    "releaseId" in parsedJson &&
    typeof parsedJson.releaseId === "string"
  );
}

/** Reads the deployed release id from `release.json`, never from a cache. */
export default class ReleaseFileSource implements Web.Core.Release.ReleaseSource {
  readonly #fetchFile: FetchFile;
  readonly #releaseFileUrl: string;

  constructor(
    { fetchFile }: Readonly<{ fetchFile: FetchFile }>,
    { releaseFileUrl }: Readonly<{ releaseFileUrl: string }>
  ) {
    this.#fetchFile = fetchFile;
    this.#releaseFileUrl = releaseFileUrl;
  }

  /** The page's own fetch, and the release file beside the page's base URL. */
  static open(): ReleaseFileSource {
    return new ReleaseFileSource(
      { fetchFile: (url, init) => fetch(url, init) },
      { releaseFileUrl: new URL(RELEASE_FILE_NAME, document.baseURI).href }
    );
  }

  async readReleaseId(): Promise<Web.Core.Release.ReleaseRead> {
    try {
      const response = await this.#fetchFile(this.#releaseFileUrl, { cache: "no-store" });

      if (!response.ok) {
        return { status: "unreachable" };
      }

      const parsedJson: unknown = await response.json();

      return getIsReleaseFile(parsedJson)
        ? { status: "read", releaseId: parsedJson.releaseId }
        : { status: "unreachable" };
    } catch {
      // Offline, or the file mid-deploy: the next check asks again.
      return { status: "unreachable" };
    }
  }
}
```

```ts
// src/core/release/browser-page-host.adapter.ts
import type { Web } from "@acme/app-web";

/** The browser page: its visibility, and a reload that fetches the HTML again. */
export default class BrowserPageHost implements Web.Core.Release.PageHost {
  readonly #document: Document;
  readonly #location: Location;

  constructor({ document, location }: Readonly<{ document: Document; location: Location }>) {
    this.#document = document;
    this.#location = location;
  }

  static open(): BrowserPageHost {
    return new BrowserPageHost({ document, location });
  }

  getIsHidden(): boolean {
    return this.#document.visibilityState === "hidden";
  }

  addVisibilityListener(listener: (isHidden: boolean) => void): () => void {
    const emitVisibility = () => listener(this.getIsHidden());

    this.#document.addEventListener("visibilitychange", emitVisibility);

    return () => this.#document.removeEventListener("visibilitychange", emitVisibility);
  }

  reload(): void {
    this.#location.reload();
  }
}
```

```ts
// src/base/interval-scheduler.adapter.ts
import type { Web } from "@acme/app-web";

/** Runs a task every interval on the page's timers; the returned function stops it. */
export default class IntervalScheduler implements Web.Base.Scheduler {
  runEvery(intervalMs: number, task: () => void): () => void {
    const intervalHandle = setInterval(task, intervalMs);

    return () => clearInterval(intervalHandle);
  }
}

declare module "@acme/app-web" {
  namespace Web.Base {
    /** Repeats a task; a suite passes one it fires by hand. */
    interface Scheduler {
      runEvery(intervalMs: number, task: () => void): () => void;
    }
  }
}
```

<a id="release-subscription"></a>

```tsx
// src/app/release/useNewReleaseId.tsx
import { useCallback, useSyncExternalStore } from "react";

import type { Web } from "@acme/app-web";

/** The newer release the page has not loaded yet, or null; renders again when one lands. */
export function useNewReleaseId(
  releaseWatcher: Web.Core.Release.ReleaseWatcher.INSTANCE
): string | null {
  const subscribe = useCallback(
    (storeListener: () => void) => {
      releaseWatcher.addEventListener("released", storeListener);

      return () => releaseWatcher.removeEventListener("released", storeListener);
    },
    [releaseWatcher]
  );
  const getSnapshot = useCallback(() => releaseWatcher.getNewReleaseId(), [releaseWatcher]);

  return useSyncExternalStore(subscribe, getSnapshot);
}
```

```tsx
// src/app/release/NewReleaseBanner.tsx
import type React from "react";

import type { Web } from "@acme/app-web";

import { useNewReleaseId } from "#web/app/release/useNewReleaseId.tsx";

type Props = { releaseWatcher: Web.Core.Release.ReleaseWatcher.INSTANCE };

/** Offers the newer release; the person chooses when to load it. */
export const NewReleaseBanner: React.FC<Props> = ({ releaseWatcher }) => {
  const newReleaseId = useNewReleaseId(releaseWatcher);

  if (newReleaseId === null) {
    return null;
  }

  return (
    <div role="status">
      A new version is ready.
      <button type="button" onClick={() => releaseWatcher.reload()}>
        Refresh
      </button>
    </div>
  );
};

NewReleaseBanner.displayName = "NewReleaseBanner";
```

<a id="reload-safety"></a>

See the
[leave blocker](../../react-architecture/references/router-react.md#11-leaving-with-unsaved-work)
used by `getIsReloadSafe`.

```tsx
// src/app/mount-app.ts, the composition root
// The composition root starts the watcher once, outside React; development has no release.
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

if (__RELEASE_ID__ !== "development") {
  releaseWatcher.start();
}
```

- The banner reads the watcher through a hook over `useSyncExternalStore`; a state library's model
  may subscribe instead, when more than one view needs the release.
- `onClick={() => releaseWatcher.reload()}` keeps the method bound to its instance.

```ts
// test/core/release/release-watcher.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";

import type { Web } from "@acme/app-web";

import ReleaseWatcher from "#web/core/release/release-watcher.ts";

type Fakes = {
  releaseReadsList: Web.Core.Release.ReleaseRead[];
  isHidden: boolean;
  isReloadSafe: boolean;
};

/** A watcher over fakes that answer from `fakes` and record what the watcher did. */
function buildWatcher(fakes: Fakes) {
  const calls = { reloadCount: 0, scheduledTasksList: [] as (() => void)[] };
  const visibilityListenersList: ((isHidden: boolean) => void)[] = [];

  const releaseSource: Web.Core.Release.ReleaseSource = {
    readReleaseId: async () => fakes.releaseReadsList.shift() ?? { status: "unreachable" }
  };
  const pageHost: Web.Core.Release.PageHost = {
    getIsHidden: () => fakes.isHidden,
    addVisibilityListener: listener => {
      visibilityListenersList.push(listener);

      return () => visibilityListenersList.splice(visibilityListenersList.indexOf(listener), 1);
    },
    reload: () => {
      calls.reloadCount += 1;
    }
  };
  const scheduler: Web.Base.Scheduler = {
    runEvery: (_intervalMs, task) => {
      calls.scheduledTasksList.push(task);

      return () => calls.scheduledTasksList.splice(calls.scheduledTasksList.indexOf(task), 1);
    }
  };
  const releaseWatcher = new ReleaseWatcher(
    { releaseSource, pageHost, scheduler, getIsReloadSafe: () => fakes.isReloadSafe },
    { currentReleaseId: "release-1" }
  );

  return { calls, releaseWatcher, visibilityListenersList };
}

test("the same release, or an unreachable file, changes nothing", async () => {
  const { calls, releaseWatcher } = buildWatcher({
    releaseReadsList: [{ status: "read", releaseId: "release-1" }, { status: "unreachable" }],
    isHidden: true,
    isReloadSafe: true
  });

  assert.deepEqual(await releaseWatcher.check(), { status: "current" });
  assert.deepEqual(await releaseWatcher.check(), { status: "unreachable" });
  assert.equal(releaseWatcher.getNewReleaseId(), null);
  assert.equal(calls.reloadCount, 0);
});

test("a newer release is announced once, and a visible page is never reloaded for it", async () => {
  const { calls, releaseWatcher } = buildWatcher({
    releaseReadsList: [
      { status: "read", releaseId: "release-2" },
      { status: "read", releaseId: "release-2" }
    ],
    isHidden: false,
    isReloadSafe: true
  });
  const announcedList: string[] = [];

  releaseWatcher.addEventListener("released", releaseId => announcedList.push(releaseId));

  assert.deepEqual(await releaseWatcher.check(), { status: "released", releaseId: "release-2" });
  await releaseWatcher.check();

  assert.deepEqual(announcedList, ["release-2"]);
  assert.equal(releaseWatcher.getNewReleaseId(), "release-2");
  assert.equal(calls.reloadCount, 0);
});

test("a hidden page reloads itself for a newer release, unless it holds unsaved work", async () => {
  const safe = buildWatcher({
    releaseReadsList: [{ status: "read", releaseId: "release-2" }],
    isHidden: true,
    isReloadSafe: true
  });
  const unsafe = buildWatcher({
    releaseReadsList: [{ status: "read", releaseId: "release-2" }],
    isHidden: true,
    isReloadSafe: false
  });

  await safe.releaseWatcher.check();
  await unsafe.releaseWatcher.check();

  assert.equal(safe.calls.reloadCount, 1);
  assert.equal(unsafe.calls.reloadCount, 0);
});

test("a page coming into view checks; one leaving view reloads for a known release", async () => {
  const fakes: Fakes = {
    releaseReadsList: [{ status: "read", releaseId: "release-2" }],
    isHidden: false,
    isReloadSafe: true
  };
  const { calls, releaseWatcher, visibilityListenersList } = buildWatcher(fakes);

  releaseWatcher.start();
  visibilityListenersList.forEach(listener => listener(false));
  await new Promise(resolve => setImmediate(resolve));

  assert.equal(releaseWatcher.getNewReleaseId(), "release-2");
  assert.equal(calls.reloadCount, 0);

  fakes.isHidden = true;
  visibilityListenersList.forEach(listener => listener(true));

  assert.equal(calls.reloadCount, 1);
});

test("start schedules one check and one visibility listener; stop removes both", () => {
  const { calls, releaseWatcher, visibilityListenersList } = buildWatcher({
    releaseReadsList: [],
    isHidden: false,
    isReloadSafe: true
  });

  releaseWatcher.start();
  releaseWatcher.start();

  assert.equal(calls.scheduledTasksList.length, 1);
  assert.equal(visibilityListenersList.length, 1);

  releaseWatcher.stop();

  assert.equal(calls.scheduledTasksList.length, 0);
  assert.equal(visibilityListenersList.length, 0);
});
```

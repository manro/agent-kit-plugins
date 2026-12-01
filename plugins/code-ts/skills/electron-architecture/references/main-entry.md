# Startup and the main lifecycle

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [2. The entry](#2-the-entry)
- [3. The composition root](#3-the-composition-root)
- [5. The lifecycle](#5-the-lifecycle)

## 2. The entry

A packaged app refuses the switches that let another process drive it, then takes the lock, so a
second launch builds nothing. The privileged scheme and the listeners for events that can fire
before ready follow; the composition root loads behind `import()`, which esbuild inlines into the
same bundle and resolves before Electron is ready. The first window opens once every part has
started, and `will-quit` disposes.

```ts
import { app } from "electron";

import AppSchemeHandler from "#desktop/main/shell/scheme/app-scheme-handler.ts";

// Chromium's own switches that let another process drive the app; no fuse turns them off
const REFUSED_SWITCH_LIST = ["remote-debugging-port", "remote-debugging-pipe"];

/** Builds the app, now that it is the only instance, and starts it once Electron is ready. */
async function startApp(): Promise<void> {
  const { default: root } = await import("#desktop/main/shell/composition-root.ts");

  // before ready: a failure while starting is logged, and a link the launch carries is kept
  root.PROCESS_ERROR_REPORTER.listen(process, app);
  root.OS_DEEP_LINK_LISTENER.listen(process.argv);

  // `will-quit`, not `before-quit`: a window's `beforeunload` can still cancel the quit before it
  app.on("will-quit", () => root.APP_LIFECYCLE.dispose());
  app.on("window-all-closed", () => {
    // a macOS app stays open without windows; elsewhere the last window closes the app
    if (process.platform !== "darwin") {
      app.quit();
    }
  });

  await app.whenReady();
  await root.APP_LIFECYCLE.start();

  root.LOGGER.info("app.config", {
    channel: root.CONFIG.channel,
    serverOrigin: root.CONFIG.serverOrigin,
    isPackaged: root.CONFIG.isPackaged
  });

  root.WINDOWS.main.open();
}

if (app.isPackaged && REFUSED_SWITCH_LIST.some(name => app.commandLine.hasSwitch(name))) {
  process.stderr.write("app.refused-switch\n");

  app.exit(1);
} else if (app.requestSingleInstanceLock()) {
  // One instance at a time: a second launch hands its arguments to the first (`second-instance`)
  // and quits before it builds anything, so it never reads a file or opens the log. Electron
  // accepts a privileged scheme only before it is ready.
  AppSchemeHandler.registerPrivilegedScheme();

  startApp().catch((err: unknown) => {
    process.stderr.write(`app.start-failed ${String(err)}\n`);

    app.exit(1);
  });
} else {
  app.quit();
}
```

- **No fuse covers `--remote-debugging-port`.** The fused, packaged app started with it listed
  `app://studio/` over the DevTools protocol, page and bridge included. With the check, it exits
  with code 1 and the port stays closed.
- **`before-quit` fires before the windows close**, and a window's `beforeunload` can still cancel
  the quit then. Disposing there left the app running with no IPC: the smoke test's cancelled quit
  then got `{"isOk":false,"code":"failed"}` from `getAppInfo`. On `will-quit` the quit is certain.

## 3. The composition root

Every part is built once, in dependency order, as a constant named after its class
(`code-architecture` § Inside an app). Building touches nothing; the lifecycle's list is the start
order, and its reverse the stop order. The IPC router is built last because its binding calls the
other parts, and started last so it stops first.

```ts
import path from "node:path";

import { app, ipcMain } from "electron";

import AppLifecycle from "#desktop/main/base/app-lifecycle.ts";
import ConsoleLogger from "#desktop/main/base/console-logger.ts";
import desktopConfig from "#desktop/main/config/desktop.config.ts";
import packageMetadata from "#desktop/main/config/package-metadata.ts";
import releaseChannelConfig from "#desktop/main/config/release-channel.config.ts";
import OsDeepLinkListener from "#desktop/main/shell/deep-link/os-deep-link-listener.ts";
import IpcMainPublisher from "#desktop/main/shell/ipc/ipc-main-publisher.ts";
import IpcMainRouter from "#desktop/main/shell/ipc/ipc-main-router.ts";
import ProcessErrorReporter from "#desktop/main/shell/lifecycle/process-error-reporter.ts";
import AppSchemeHandler from "#desktop/main/shell/scheme/app-scheme-handler.ts";
import AppSessionPolicy from "#desktop/main/shell/session/app-session-policy.ts";
import AppUpdater from "#desktop/main/shell/update/app-updater.ts";
import WindowMain from "#desktop/main/shell/windows/window-main.ts";

// Builds every part once, in dependency order. Building touches nothing: each part reaches the OS
// only in start(), which AppLifecycle calls in the order of its list.

const LOGGER = new ConsoleLogger();

const CONFIG = desktopConfig.buildDesktopConfig({
  env: process.env,
  packageMetadata: packageMetadata.readPackageMetadata(app.getAppPath()),
  isPackaged: app.isPackaged,
  userDataPath: app.getPath("userData"),
  logsPath: app.getPath("logs"),
  bundlePath: path.join(app.getAppPath(), "out")
});

const PROCESS_ERROR_REPORTER = new ProcessErrorReporter({ logger: LOGGER.createChild("process") });

const WINDOWS = {
  main: new WindowMain({ config: CONFIG, logger: LOGGER.createChild("window") })
} as const;

const IPC_MAIN_PUBLISHER = new IpcMainPublisher({
  pushTargetSource: {
    get pushTargetList() {
      return Object.values(WINDOWS).flatMap(window => window.pushTargetList);
    }
  }
});

const APP_UPDATER = new AppUpdater({
  config: CONFIG,
  publisher: IPC_MAIN_PUBLISHER,
  logger: LOGGER.createChild("update")
});

const APP_SCHEME_HANDLER = new AppSchemeHandler({
  config: CONFIG,
  versionHeader: desktopConfig.VERSION_HEADER,
  updateListener: APP_UPDATER,
  logger: LOGGER.createChild("scheme")
});

const APP_SESSION_POLICY = new AppSessionPolicy({
  appOrigin: CONFIG.appOrigin,
  logger: LOGGER.createChild("session")
});

const OS_DEEP_LINK_LISTENER = new OsDeepLinkListener({
  app,
  scheme: releaseChannelConfig.RELEASE_CHANNEL[CONFIG.channel].scheme,
  isPackaged: CONFIG.isPackaged,
  // a real app hands its sign-in callback to the sign-in service; the fixture logs the path only
  handler: {
    handleUrl: async url => LOGGER.info("deep-link.received", { path: new URL(url).pathname })
  },
  logger: LOGGER.createChild("deep-link")
});

const IPC_MAIN_ROUTER = new IpcMainRouter({
  appOrigin: CONFIG.appOrigin,
  ipcMain,
  binding: {
    invoke: {
      getAppInfo: () => ({
        productName: CONFIG.productName,
        version: CONFIG.appVersion,
        channel: CONFIG.channel
      }),
      getUpdateStatus: () => APP_UPDATER.status
    },
    send: {
      installUpdate: () => APP_UPDATER.install(),
      reportError: report => LOGGER.error("window.error", report)
    }
  },
  logger: LOGGER.createChild("ipc")
});

const APP_LIFECYCLE = new AppLifecycle({
  startableList: [
    APP_SESSION_POLICY, // before any page loads
    APP_SCHEME_HANDLER, // before any window: every page is on the app's origin
    WINDOWS.main, // its listeners only; the entry opens it once every part has started
    OS_DEEP_LINK_LISTENER,
    APP_UPDATER,
    IPC_MAIN_ROUTER // last, so disposed first: nothing answers a window while the rest stops
  ],
  logger: LOGGER.createChild("app")
});

export default {
  APP_LIFECYCLE,
  CONFIG,
  LOGGER,
  OS_DEEP_LINK_LISTENER,
  PROCESS_ERROR_REPORTER,
  WINDOWS
};
```

## 5. The lifecycle

Each part that holds a resource, a timer, or a subscription plays `Startable`. One failed dispose is
logged, and the rest still run; a second dispose does nothing.

```ts
import type { Desktop } from "#desktop/index.ts";

/** Starts the app's parts in the composition root's order and disposes the started ones in reverse. */
export default class AppLifecycle {
  readonly #startableList: readonly Desktop.Main.Base.Startable[];
  readonly #logger: Desktop.Main.Base.Logger;
  readonly #startedList: Desktop.Main.Base.Startable[] = [];

  constructor(deps: Desktop.Main.Base.AppLifecycle.ConstructorDeps) {
    this.#startableList = deps.startableList;
    this.#logger = deps.logger;
  }

  async start(): Promise<void> {
    for (const startable of this.#startableList) {
      await startable.start();

      this.#startedList.push(startable);
    }

    this.#logger.info("app.started", { partCount: this.#startedList.length });
  }

  /** Disposes each started part once, the last started first; one failure never skips the rest. */
  dispose(): void {
    for (const startable of this.#startedList.splice(0).reverse()) {
      try {
        startable.dispose();
      } catch (err: unknown) {
        this.#logger.error("app.dispose-failed", { part: startable.constructor.name, err });
      }
    }

    this.#logger.info("app.disposed");
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Base {
    /** A part that touches the host only in `start()`, once Electron is ready, and lets go in `dispose()`. */
    interface Startable {
      start(): void | Promise<void>;
      dispose(): void;
    }
  }

  namespace Desktop.Main.Base.AppLifecycle {
    type ConstructorDeps = {
      readonly startableList: readonly Startable[];
      readonly logger: Logger;
    };
  }
}
```

The reporter listens before the root starts anything, so nothing that fails while the app starts
vanishes.

```ts
import type { App } from "electron";

import type { Desktop } from "#desktop/index.ts";

/** Logs what would otherwise vanish: uncaught errors, unhandled rejections, crashed helpers. */
export default class ProcessErrorReporter {
  readonly #logger: Desktop.Main.Base.Logger;

  constructor(deps: Desktop.Main.Shell.Lifecycle.ProcessErrorReporter.ConstructorDeps) {
    this.#logger = deps.logger;
  }

  /** Called by the entry first, so nothing that fails while the app starts goes unlogged. */
  listen(proc: NodeJS.Process, app: App): void {
    proc.on("uncaughtException", err => this.#logger.error("process.uncaught-exception", { err }));
    proc.on("unhandledRejection", reason => {
      this.#logger.error("process.unhandled-rejection", { reason });
    });

    app.on("child-process-gone", (_event, details) => {
      this.#logger.error("process.child-gone", {
        type: details.type,
        reason: details.reason,
        exitCode: details.exitCode
      });
    });
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Lifecycle.ProcessErrorReporter {
    type ConstructorDeps = {
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

The fixture logs JSON lines to stderr, which the smoke test reads. A shipped app writes the same
events to a file in `app.getPath("logs")` through its log library, with secrets blanked.

```ts
import type { Desktop } from "#desktop/index.ts";

/**
 * The fixture's logger: one JSON line per event on stderr. A shipped app writes the same events to a
 * file in the OS's logs folder through its log library, with secrets blanked.
 */
export default class ConsoleLogger implements Desktop.Main.Base.Logger {
  readonly #scope: string;

  constructor(options: Desktop.Main.Base.ConsoleLogger.ConstructorOptions = {}) {
    this.#scope = options.scope ?? "main";
  }

  createChild(scope: string): Desktop.Main.Base.Logger {
    return new ConsoleLogger({ scope: `${this.#scope} ${scope}` });
  }

  info(event: string, fields: Desktop.Main.Base.LogFields = {}): void {
    this.#write("info", event, fields);
  }

  warn(event: string, fields: Desktop.Main.Base.LogFields = {}): void {
    this.#write("warn", event, fields);
  }

  error(event: string, fields: Desktop.Main.Base.LogFields = {}): void {
    this.#write("error", event, fields);
  }

  #write(level: string, event: string, fields: Desktop.Main.Base.LogFields): void {
    const line = JSON.stringify({ level, scope: this.#scope, event, ...fields }, (_key, value) =>
      value instanceof Error ? { name: value.name, message: value.message } : value
    );

    process.stderr.write(`${line}\n`);
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Base {
    type LogFields = Readonly<Record<string, unknown>>;

    interface Logger {
      createChild(scope: string): Logger;
      info(event: string, fields?: LogFields): void;
      warn(event: string, fields?: LogFields): void;
      error(event: string, fields?: LogFields): void;
    }
  }

  namespace Desktop.Main.Base.ConsoleLogger {
    type ConstructorOptions = {
      readonly scope?: string;
    };
  }
}
```

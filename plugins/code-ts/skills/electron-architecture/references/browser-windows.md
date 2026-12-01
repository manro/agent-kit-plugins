# Browser windows in main

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [6. Windows](#6-windows)

## 6. Windows

The window base holds every rule a window keeps; a window adds its spec and its events. Main's
`shell/windows/window-main.ts` opens the renderer's
[`windows/window-main/`](renderer-windows.md#renderer-mount).

See the [keyed window registry and publisher targets](main-entry.md#3-the-composition-root).
Navigation uses [`getIsAppPageUrl`](app-scheme.md#7-the-app-scheme).

```ts
const CRASH_WINDOW_MS = 60_000;
const MAX_RELOADS_PER_CRASH_WINDOW = 3;

/** More reloads than the budget within a minute: the page is left down instead of looping. */
const getIsCrashLoop = (recentCrashTimeMsList: readonly number[]): boolean =>
  recentCrashTimeMsList.length > MAX_RELOADS_PER_CRASH_WINDOW;

/** The crash times inside the last minute, the new crash included. */
const getRecentCrashTimeMsList = (crashTimeMsList: readonly number[], nowMs: number): number[] =>
  [...crashTimeMsList, nowMs].filter(timeMs => nowMs - timeMs <= CRASH_WINDOW_MS);

export default { getIsCrashLoop, getRecentCrashTimeMsList };
```

```ts
import { BrowserWindow, shell } from "electron";

import type { Desktop } from "#desktop/index.ts";
import appRoute from "#desktop/main/shell/scheme/utils/app-route.ts";
import crashLoop from "#desktop/main/shell/windows/utils/crash-loop.ts";

const EXTERNAL_PROTOCOL_SET: ReadonlySet<string> = new Set(["https:", "http:", "mailto:"]);

/**
 * Every window the app opens, opened one way: a page on the app's origin, isolated and sandboxed,
 * kept on the app's own pages (a web link opens in the system browser), shown once its page has
 * painted, titled by main, and reloaded when its page crashes, unless it keeps crashing. A window
 * adds only its spec and what it does.
 */
export default abstract class WindowBase implements Desktop.Main.Shell.Ipc.PushTargetSource {
  protected readonly config: Desktop.Main.Config.Values;
  protected readonly logger: Desktop.Main.Base.Logger;

  #crashTimeMsList: readonly number[] = [];
  #window: BrowserWindow | null = null;

  constructor(deps: Desktop.Main.Shell.Windows.WindowBase.ConstructorDeps) {
    this.config = deps.config;
    this.logger = deps.logger;
  }

  /** The page the window opens on and its frame; read each time it opens. */
  protected abstract get spec(): Desktop.Main.Shell.Windows.Spec;

  get isOpen(): boolean {
    return this.openWindow !== null;
  }

  get pushTargetList(): readonly Desktop.Main.Shell.Ipc.PushTarget[] {
    return this.openWindow ? [this.openWindow.webContents] : [];
  }

  /** The window while it is open. */
  protected get openWindow(): BrowserWindow | null {
    return this.#window && !this.#window.isDestroyed() ? this.#window : null;
  }

  /** Brings the window forward, opening it first if it was closed. */
  open(): void {
    const window = this.openWindow;

    if (window) {
      if (window.isMinimized()) {
        window.restore();
      }

      window.focus();

      return;
    }

    this.#window = this.#createWindow();
  }

  /** The app-origin URL of a path (`/windows/window-settings/index.html`). */
  protected getPageUrl(pagePath: string): string {
    return `${this.config.appOrigin}${pagePath}`;
  }

  #createWindow(): BrowserWindow {
    const { pagePath, options } = this.spec;

    const window = new BrowserWindow({
      ...options,
      show: false,
      webPreferences: {
        preload: this.config.preloadPath,
        contextIsolation: true,
        sandbox: true,
        nodeIntegration: false,
        webSecurity: true
      }
    });

    window.once("ready-to-show", () => window.show());

    // the title is main's (the spec's), never the page's own <title>
    window.on("page-title-updated", event => event.preventDefault());

    window.webContents.on("will-navigate", details => {
      if (!appRoute.getIsAppPageUrl(details.url, this.config.appOrigin)) {
        details.preventDefault();

        this.#openExternal(details.url);
      }
    });

    window.webContents.setWindowOpenHandler(({ url }) => {
      this.#openExternal(url);

      return { action: "deny" };
    });

    window.webContents.on("render-process-gone", (_event, details) => {
      this.#handleRenderGone(window, details);
    });

    window.on("closed", () => {
      if (this.#window === window) {
        this.#window = null;
      }
    });

    void window.loadURL(this.getPageUrl(pagePath));

    return window;
  }

  /** Only a web or mail link leaves the app, to the system's handler; anything else is dropped. */
  #openExternal(url: string): void {
    const protocol = URL.parse(url)?.protocol ?? "";

    if (!EXTERNAL_PROTOCOL_SET.has(protocol)) {
      this.logger.warn("window.external-refused", { protocol });

      return;
    }

    shell.openExternal(url).catch((err: unknown) => {
      this.logger.warn("window.external-failed", { err });
    });
  }

  /** A crashed page reloads; one that keeps crashing is left down instead of reloading in a loop. */
  #handleRenderGone(window: BrowserWindow, details: Electron.RenderProcessGoneDetails): void {
    this.logger.error("window.render-gone", {
      reason: details.reason,
      exitCode: details.exitCode
    });

    if (details.reason === "clean-exit") {
      return;
    }

    this.#crashTimeMsList = crashLoop.getRecentCrashTimeMsList(this.#crashTimeMsList, Date.now());

    if (crashLoop.getIsCrashLoop(this.#crashTimeMsList)) {
      this.logger.error("window.crash-loop", { crashCount: this.#crashTimeMsList.length });

      return;
    }

    window.reload();
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Windows {
    /** What makes one window itself: the page it opens on and its frame. */
    type Spec = {
      /** A path on the app's origin: `/windows/window-<name>/index.html`. */
      pagePath: string;
      options: Omit<Electron.BrowserWindowConstructorOptions, "show" | "webPreferences">;
    };
  }

  namespace Desktop.Main.Shell.Windows.WindowBase {
    /** What every window needs; a window that needs more extends it. */
    type ConstructorDeps = {
      readonly config: Desktop.Main.Config.Values;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

```ts
import { app } from "electron";

import type { Desktop } from "#desktop/index.ts";
import WindowBase from "#desktop/main/shell/windows/window-base.ts";

const BACKGROUND_COLOR = "#16171b";

/**
 * The app's main window: opened by the entry once the app has started, again from the Dock, and
 * brought forward when a second launch hands over to this one.
 */
export default class WindowMain extends WindowBase implements Desktop.Main.Base.Startable {
  protected override get spec(): Desktop.Main.Shell.Windows.Spec {
    return {
      pagePath: "/windows/window-main/index.html",
      options: {
        title: this.config.productName,
        width: 1200,
        height: 800,
        minWidth: 720,
        minHeight: 480,
        backgroundColor: BACKGROUND_COLOR
      }
    };
  }

  start(): void {
    app.on("second-instance", this.#handleOpenRequest);
    app.on("activate", this.#handleOpenRequest);
  }

  dispose(): void {
    app.off("second-instance", this.#handleOpenRequest);
    app.off("activate", this.#handleOpenRequest);
  }

  readonly #handleOpenRequest = (): void => {
    this.open();
  };
}
```

- `will-navigate` fires for a navigation the page starts; `loadURL` from main never triggers it, so
  main can still move a window to another app page.
- The window-open handler is the only way a page could make a window; it denies all, which also
  covers `target="_blank"` links.
- `BrowserWindow`'s `webPreferences` stay out of a window's spec (`Omit<…, "webPreferences">`), so
  no window can turn isolation or the sandbox off.

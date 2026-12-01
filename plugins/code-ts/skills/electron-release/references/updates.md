# Electron updates

Details for [Electron Release](../SKILL.md).

Example order. [Packaging and signing](packaging.md), [Updates](updates.md),
[Release workflow](release-workflow.md), [OIDC](release-oidc.md).

## Contents

- [4. Updates](#4-updates)

## 4. Updates

```ts
import { autoUpdater } from "electron-updater";
import type { ProgressInfo, UpdateDownloadedEvent } from "electron-updater";

import type { Desktop } from "#desktop/index.ts";

const CHECK_INTERVAL_MS = 5 * 60 * 1000;

/**
 * Keeps the app on the latest release of its channel, read from the channel's public feed: a newer
 * version downloads in the background, installs when the app quits, or at once when the person asks.
 * Only a packaged CI build has a feed; any other build says it cannot update itself.
 */
export default class AppUpdater
  implements Desktop.Main.Base.Startable, Desktop.Main.Shell.Scheme.UpdateRequiredListener
{
  readonly #config: Desktop.Main.Config.Values;
  readonly #publisher: Desktop.Main.Shell.Ipc.Publisher;
  readonly #logger: Desktop.Main.Base.Logger;

  #status: Desktop.Shared.UpdateStatus = {
    state: "idle",
    isRequired: false,
    progress: 0,
    version: null
  };

  #timer: NodeJS.Timeout | null = null;

  constructor(deps: Desktop.Main.Shell.Update.AppUpdater.ConstructorDeps) {
    this.#config = deps.config;
    this.#publisher = deps.publisher;
    this.#logger = deps.logger;
  }

  get status(): Desktop.Shared.UpdateStatus {
    return this.#status;
  }

  start(): void {
    const feedUrl = this.#config.updateFeedUrl;

    if (!feedUrl) {
      this.#setStatus({ state: "unsupported" });

      return;
    }

    autoUpdater.logger = null;
    autoUpdater.autoInstallOnAppQuit = true;
    autoUpdater.setFeedURL({ provider: "generic", url: feedUrl });
    autoUpdater.on("download-progress", this.#handleProgress);
    autoUpdater.on("update-downloaded", this.#handleDownloaded);
    autoUpdater.on("error", this.#handleError);

    this.#check();
    this.#timer = setInterval(() => this.#check(), CHECK_INTERVAL_MS);
  }

  dispose(): void {
    if (this.#timer) {
      clearInterval(this.#timer);
    }

    autoUpdater.off("download-progress", this.#handleProgress);
    autoUpdater.off("update-downloaded", this.#handleDownloaded);
    autoUpdater.off("error", this.#handleError);
  }

  /** The server refused this version (426): the windows show that an update is required. */
  requireUpdate(): void {
    if (this.#status.isRequired) {
      return;
    }

    this.#logger.warn("update.required", { version: this.#config.appVersion });

    this.#setStatus({ isRequired: true });

    this.#check();
  }

  /** Restarts into the downloaded version; nothing happens until one is ready. */
  install(): void {
    if (this.#status.state === "ready") {
      autoUpdater.quitAndInstall();
    }
  }

  #check(): void {
    const { state } = this.#status;

    if (state === "unsupported" || state === "downloading" || state === "ready") {
      return;
    }

    this.#setStatus({ state: "idle" });

    autoUpdater.checkForUpdates().catch((err: unknown) => {
      this.#logger.warn("update.check-failed", { err });

      this.#setStatus({ state: "failed" });
    });
  }

  #setStatus(change: Partial<Desktop.Shared.UpdateStatus>): void {
    this.#status = { ...this.#status, ...change };

    this.#publisher.publish("updateStatus", this.#status);
  }

  readonly #handleProgress = ({ percent }: ProgressInfo): void => {
    this.#setStatus({ state: "downloading", progress: percent / 100 });
  };

  readonly #handleDownloaded = ({ version }: UpdateDownloadedEvent): void => {
    this.#logger.info("update.downloaded", { version });

    this.#setStatus({ state: "ready", progress: 1, version });
  };

  readonly #handleError = (err: Error): void => {
    this.#logger.warn("update.failed", { err });

    this.#setStatus({ state: "failed" });
  };
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Update.AppUpdater {
    type ConstructorDeps = {
      readonly config: Desktop.Main.Config.Values;
      readonly publisher: Desktop.Main.Shell.Ipc.Publisher;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

| In the channel's folder                      | Written by          | Read by                   |
| -------------------------------------------- | ------------------- | ------------------------- |
| `Studio-1.4.0-universal.dmg`                 | The workflow, first | People installing the app |
| `Studio-1.4.0-universal.zip` and `.blockmap` | The workflow, first | The updater (in parts)    |
| `latest-mac.yml`                             | The workflow, last  | The updater, and the gate |

See the [packager metadata](packaging.md#1-what-ships),
[version gate](release-workflow.md#version-gate),
[publisher](release-workflow.md#release-publisher), and
[private-feed exception](packaging.md#private-feed).

- **The feed file goes last, and is never cached** (`Cache-Control: no-store`), so it never names a
  file that is not there yet, and an app sees a release as soon as it is out.
- **The blockmaps make updates differential**: the updater downloads only the parts of the zip that
  changed.
- **A release can roll out in stages**: `stagingPercentage: 10` in the feed file offers it to that
  share of installs, by a stable id each install keeps; raising it widens the rollout, and a release
  with a fault is stopped by publishing a higher version.
- **A server that cannot serve an old app raises its minimum version**, in the same deploy as the
  change. Every request names the app's version (`x-studio-version`); below the minimum the server
  answers 426, the scheme marks the update required, and the windows say so. Every other server
  change is additive, since installed apps call it at whatever version they are.
- **Only a packaged CI build has a feed**; any other build reports `unsupported` and never checks.
- **`quitAndInstall()` closes every window before `before-quit` fires**, so the lifecycle disposes
  as on any quit.

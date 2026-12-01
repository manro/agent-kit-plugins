# Operating system integration

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [11. The OS's doors](#11-the-oss-doors)

## 11. The OS's doors

A link to the app (the sign-in's callback) can arrive before the app is ready, on macOS as
`open-url` and elsewhere in a second instance's arguments.

See the [pre-ready entry wiring](main-entry.md#2-the-entry) and the packager's
[`protocols` declaration](../../electron-release/references/packaging.md#1-what-ships).

```ts
import type { App } from "electron";

import type { Desktop } from "#desktop/index.ts";

/**
 * Hands the app's own links (`studio://auth/callback?code=…`) to their handler. macOS delivers one
 * as `open-url`, which can fire before the app is ready, so the entry calls `listen` first; Windows
 * and Linux start a second instance with the link in its arguments, which the single-instance lock
 * hands to this one. A link that arrives before `start()` waits for it.
 */
export default class OsDeepLinkListener implements Desktop.Main.Base.Startable {
  readonly #app: App;
  readonly #scheme: string;
  readonly #isPackaged: boolean;
  readonly #handler: Desktop.Main.Shell.DeepLink.Handler;
  readonly #logger: Desktop.Main.Base.Logger;
  readonly #pendingUrlList: string[] = [];

  #isStarted = false;

  constructor(deps: Desktop.Main.Shell.DeepLink.OsDeepLinkListener.ConstructorDeps) {
    this.#app = deps.app;
    this.#scheme = deps.scheme;
    this.#isPackaged = deps.isPackaged;
    this.#handler = deps.handler;
    this.#logger = deps.logger;
  }

  /** Must run before the app is ready, with the launch's own arguments, or a link can be lost. */
  listen(argList: readonly string[]): void {
    this.#app.on("open-url", this.#handleOpenUrl);
    this.#app.on("second-instance", this.#handleSecondInstance);

    this.#receiveFromArgs(argList);
  }

  start(): void {
    // packaged, the scheme is also declared in the bundle (the packager's `protocols`); a development
    // Electron is not the app, so it registers nothing
    if (this.#isPackaged && !this.#app.setAsDefaultProtocolClient(this.#scheme)) {
      this.#logger.warn("deep-link.scheme-not-registered", { scheme: this.#scheme });
    }

    this.#isStarted = true;

    for (const url of this.#pendingUrlList.splice(0)) {
      this.#deliver(url);
    }
  }

  dispose(): void {
    this.#app.off("open-url", this.#handleOpenUrl);
    this.#app.off("second-instance", this.#handleSecondInstance);
  }

  readonly #handleOpenUrl = (event: Electron.Event, url: string): void => {
    event.preventDefault();

    this.#receive(url);
  };

  readonly #handleSecondInstance = (_event: Electron.Event, argList: string[]): void => {
    this.#receiveFromArgs(argList);
  };

  #receiveFromArgs(argList: readonly string[]): void {
    for (const arg of argList) {
      if (arg.startsWith(`${this.#scheme}://`)) {
        this.#receive(arg);
      }
    }
  }

  #receive(url: string): void {
    if (!url.startsWith(`${this.#scheme}://`)) {
      return;
    }

    if (!this.#isStarted) {
      this.#pendingUrlList.push(url);

      return;
    }

    this.#deliver(url);
  }

  #deliver(url: string): void {
    this.#handler.handleUrl(url).catch((err: unknown) => {
      this.#logger.error("deep-link.failed", { err });
    });
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.DeepLink {
    /** Who acts on one of the app's links: the sign-in, for its callback. */
    interface Handler {
      handleUrl(url: string): Promise<void>;
    }
  }

  namespace Desktop.Main.Shell.DeepLink.OsDeepLinkListener {
    type ConstructorDeps = {
      readonly app: App;
      readonly scheme: string;
      readonly isPackaged: boolean;
      readonly handler: Handler;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

The refresh token of a sign-in through the system browser is the one secret the app keeps.
`safeStorage`'s sync calls are deprecated in Electron 45; the async ones also say when the OS has
rotated the key (`shouldReEncrypt`). On Linux without a keyring the backend is `basic_text`, a key
built into Chromium, which still reports encryption as available, so the store refuses it by name.

```ts
import fs from "node:fs/promises";
import path from "node:path";

import { safeStorage } from "electron";

import type { Desktop } from "#desktop/index.ts";

const getIsMissingFile = (err: unknown): boolean =>
  err instanceof Error && "code" in err && err.code === "ENOENT";

/**
 * One secret (a refresh token) in a file encrypted with `safeStorage`, whose key the OS keeps for
 * this app (the macOS Keychain, DPAPI, the Linux secret service). Unreadable is signed out, and
 * without a key from the OS nothing is kept.
 */
export default class OsSecretStore implements Desktop.Main.Shell.Secret.SecretStore {
  readonly #filePath: string;
  readonly #platform: NodeJS.Platform;
  readonly #logger: Desktop.Main.Base.Logger;

  constructor(deps: Desktop.Main.Shell.Secret.OsSecretStore.ConstructorDeps) {
    this.#filePath = deps.filePath;
    this.#platform = deps.platform;
    this.#logger = deps.logger;
  }

  /**
   * Null when there is none, and also, with a warning, when it cannot be decrypted. A secret the OS
   * asks to encrypt again (its key rotated) is written back at once.
   */
  async read(): Promise<string | null> {
    try {
      const encrypted = await fs.readFile(this.#filePath);
      const { result, shouldReEncrypt } = await safeStorage.decryptStringAsync(encrypted);

      if (shouldReEncrypt) {
        await this.write(result);
      }

      return result;
    } catch (err: unknown) {
      if (!getIsMissingFile(err)) {
        this.#logger.warn("secret.read-failed", { err });
      }

      return null;
    }
  }

  /** Written to a temporary sibling, then renamed over the file, readable by this user only. */
  async write(secret: string): Promise<void> {
    await this.#assertOsKey();

    const tempPath = `${this.#filePath}.${process.pid}.tmp`;

    await fs.mkdir(path.dirname(this.#filePath), { recursive: true });
    await fs.writeFile(tempPath, await safeStorage.encryptStringAsync(secret), { mode: 0o600 });
    await fs.rename(tempPath, this.#filePath);
  }

  async clear(): Promise<void> {
    await fs.rm(this.#filePath, { force: true });
  }

  /** Linux without a keyring falls back to a key built into Chromium, which protects nothing. */
  async #assertOsKey(): Promise<void> {
    const isHardcodedKey =
      this.#platform === "linux" && safeStorage.getSelectedStorageBackend() === "basic_text";

    if (isHardcodedKey || !(await safeStorage.isAsyncEncryptionAvailable())) {
      throw new Error("The OS keeps no key for this app, so the secret cannot be kept.");
    }
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Secret {
    /** One secret kept between launches, encrypted at rest. */
    interface SecretStore {
      read(): Promise<string | null>;
      write(secret: string): Promise<void>;
      clear(): Promise<void>;
    }
  }

  namespace Desktop.Main.Shell.Secret.OsSecretStore {
    type ConstructorDeps = {
      readonly filePath: string;
      readonly platform: NodeJS.Platform;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

- The store is typechecked but was not run: a run would write the developer's keychain.
- Sign-in: main opens the provider's page in the system browser with PKCE and the channel's callback
  (`studio://auth/callback`, `studio-dev://` for the dev app), trades the code for tokens, keeps the
  refresh token in the secret store, and refreshes the session on a timer and after a restart. A
  development run cannot receive the callback on macOS: only an app bundle that declares the scheme
  gets it, so the sign-in is tested on a packaged build.
- Files opened from the OS: `open-file` events are collected from before ready and handled together
  a moment after the last one, once the app has started.

# The Electron session policy

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [10. The session policy](#10-the-session-policy)

## 10. The session policy

Permission checks use [`getIsAppPageUrl`](app-scheme.md#7-the-app-scheme).

```ts
import { app, session } from "electron";

import type { Desktop } from "#desktop/index.ts";
import appRoute from "#desktop/main/shell/scheme/utils/app-route.ts";

type Permission = Parameters<
  Exclude<Parameters<Electron.Session["setPermissionRequestHandler"]>[0], null>
>[1];

/** What the app's own pages may use without asking; everything else is refused. */
const ALLOWED_PERMISSION_SET: ReadonlySet<Permission> = new Set<Permission>([
  "clipboard-sanitized-write",
  "fullscreen"
]);

/**
 * What no page may do: a permission outside the app's short list, or one any page off the app's own
 * pages asks for, is refused, and no page may attach a `<webview>`.
 */
export default class AppSessionPolicy implements Desktop.Main.Base.Startable {
  readonly #appOrigin: string;
  readonly #logger: Desktop.Main.Base.Logger;

  constructor(deps: Desktop.Main.Shell.Session.AppSessionPolicy.ConstructorDeps) {
    this.#appOrigin = deps.appOrigin;
    this.#logger = deps.logger;
  }

  start(): void {
    session.defaultSession.setPermissionRequestHandler((webContents, permission, callback) => {
      const isAllowed = this.#getIsAllowed(webContents.getURL(), permission);

      if (!isAllowed) {
        this.#logger.warn("session.permission-refused", { permission });
      }

      callback(isAllowed);
    });

    session.defaultSession.setPermissionCheckHandler((_webContents, permission, requestingOrigin) =>
      this.#getIsAllowed(`${requestingOrigin}/`, permission)
    );

    app.on("web-contents-created", this.#handleWebContentsCreated);
  }

  /**
   * The deny handlers stay: Electron's default grants every permission, and a page can outlive this
   * call when a window cancels the quit.
   */
  dispose(): void {
    app.off("web-contents-created", this.#handleWebContentsCreated);
  }

  #getIsAllowed(pageUrl: string, permission: Permission): boolean {
    return (
      appRoute.getIsAppPageUrl(pageUrl, this.#appOrigin) && ALLOWED_PERMISSION_SET.has(permission)
    );
  }

  readonly #handleWebContentsCreated = (
    _event: Electron.Event,
    webContents: Electron.WebContents
  ): void => {
    webContents.on("will-attach-webview", event => {
      event.preventDefault();

      this.#logger.warn("session.webview-refused");
    });
  };
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Session.AppSessionPolicy {
    type ConstructorDeps = {
      readonly appOrigin: string;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

- The request handler answers a page that asks (the camera, notifications); the check handler
  answers a page that only queries (`navigator.permissions.query`). Both refuse by default.
- Both stay set after dispose: with no handler, Electron grants every permission, and a window that
  cancelled the quit is still open.
- An app that needs the camera or the microphone adds the permission to the list and, on macOS, the
  entitlement and its usage text
  ([signing § 3](../../electron-release/references/packaging.md#3-signing-and-notarizing)).

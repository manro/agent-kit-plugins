# Windows in the renderer

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [9. The windows](#9-the-windows)

## 9. The windows

The renderer is `react-architecture` § Desktop renderer: `assets/` for what every window starts
from, `common/` for what every window uses, and one `windows/window-<name>/` per window. Every
window starts from the same default page; the build copies it beside each window's script.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Studio</title>
    <script type="module" src="./index.js"></script>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

<a id="renderer-bus"></a>

`common/bus/` is the only module that reads the bridge. It turns the never-rejecting invokes into
calls that resolve with data or throw a `BusError` for the window's boundary, and names the requests
that do not wait.

```ts
import type { Desktop } from "#desktop/index.ts";

/** Main did not answer an invoke: it refused the call, failed, or took too long. */
export default class BusError extends Error {
  readonly code: Desktop.Shared.ErrorCode;

  constructor(key: string, code: Desktop.Shared.ErrorCode) {
    super(`Main did not answer ${key}: ${code}`);

    this.name = "BusError";
    this.code = code;
  }
}
```

```ts
import type { Desktop } from "#desktop/index.ts";
import BusError from "#desktop/renderer/common/bus/bus.error.ts";

declare global {
  interface Window {
    /** The preload's bridge; the windows reach it only through `bus`. */
    readonly studioDesktop: Desktop.Shared.WindowBridge;
  }
}

const bridge = window.studioDesktop;

/** An invoke's data, or a `BusError` for the window's boundary. */
async function call<K extends Desktop.Shared.InvokeKey>(
  key: K,
  ...args: Desktop.Shared.InvokeArgs<K>
): Promise<Desktop.Shared.InvokeResponse<K>> {
  const result = await bridge.invoke(key, ...args);

  if (!result.isOk) {
    throw new BusError(key, result.code);
  }

  return result.data;
}

/**
 * Main, as a window calls it: answers a window shows (`bus.getAppInfo()`), pushes it hears
 * (`bus.listen.updateStatus`), and requests that do not wait (`bus.actions.sendUpdateInstall()`),
 * whose failure main logs.
 */
const bus = {
  getAppInfo: () => call("getAppInfo"),
  getUpdateStatus: () => call("getUpdateStatus"),
  listen: {
    updateStatus: (listener: (status: Desktop.Shared.UpdateStatus) => void): (() => void) =>
      bridge.subscribe("updateStatus", listener)
  },
  actions: {
    sendErrorReport: (report: Desktop.Shared.ErrorReport): void => {
      bridge.send("reportError", report);
    },
    sendUpdateInstall: (): void => {
      bridge.send("installUpdate");
    }
  }
} as const;

export default bus;
```

<a id="renderer-mount"></a>

Every window mounts through one function, which sends main what React and the page see go wrong
(`react-architecture` § Mounting and § Errors).

```ts
import type React from "react";
import { createElement, StrictMode } from "react";
import { createRoot } from "react-dom/client";

import type { Desktop } from "#desktop/index.ts";
import bus from "#desktop/renderer/common/bus/bus.ts";

const MAX_MESSAGE_LENGTH = 2_000;
const MAX_STACK_LENGTH = 20_000;

const toErrorReport = (
  source: Desktop.Shared.ErrorReport["source"],
  thrown: unknown
): Desktop.Shared.ErrorReport => {
  const error = thrown instanceof Error ? thrown : new Error(String(thrown));

  return {
    source,
    message: error.message.slice(0, MAX_MESSAGE_LENGTH),
    stack: error.stack?.slice(0, MAX_STACK_LENGTH) ?? null
  };
};

/**
 * The one way a window mounts: strict mode on the page's `#root`, with every error React sees and
 * every one the page drops sent to main's log. A window with providers wraps its component in them.
 */
function mountWindow(WindowComponent: React.FC): void {
  const rootElement = document.getElementById("root");

  if (!rootElement) {
    throw new Error("The window's page has no #root element.");
  }

  window.addEventListener("error", event => {
    bus.actions.sendErrorReport(toErrorReport("window", event.error ?? event.message));
  });
  window.addEventListener("unhandledrejection", event => {
    bus.actions.sendErrorReport(toErrorReport("promise", event.reason));
  });

  createRoot(rootElement, {
    onCaughtError: error => bus.actions.sendErrorReport(toErrorReport("boundary", error)),
    onUncaughtError: error => bus.actions.sendErrorReport(toErrorReport("root", error))
  }).render(createElement(StrictMode, null, createElement(WindowComponent)));
}

export default { mountWindow };
```

```tsx
import type React from "react";

type Props = Omit<React.ComponentProps<"button">, "type">;

/** A plain push button; never submits a form. */
export const Button: React.FC<Props> = props => <button {...props} type="button" />;

Button.displayName = "Button";
```

A window's folder holds its entry, its component, its sections, and its own hooks.

```ts
import windowMount from "#desktop/renderer/common/window-mount.ts";
import { MainWindow } from "#desktop/renderer/windows/window-main/MainWindow.tsx";

windowMount.mountWindow(MainWindow);
```

```tsx
import type React from "react";

import { useAppInfo } from "#desktop/renderer/windows/window-main/hooks/useAppInfo.tsx";
import { UpdateSection } from "#desktop/renderer/windows/window-main/sections/UpdateSection.tsx";

/** The main window: which app this is, and its update. */
export const MainWindow: React.FC = () => {
  const appInfo = useAppInfo();

  return (
    <main>
      <h1 id="app-info">
        {appInfo ? `${appInfo.productName} ${appInfo.version} (${appInfo.channel})` : "Loading…"}
      </h1>
      <UpdateSection />
    </main>
  );
};

MainWindow.displayName = "MainWindow";
```

```tsx
import { useEffect, useState } from "react";

import type { Desktop } from "#desktop/index.ts";
import bus from "#desktop/renderer/common/bus/bus.ts";

/** Which app this is, once main has answered; a refused or failed answer goes to the boundary. */
export function useAppInfo(): Desktop.Shared.AppInfo | null {
  const [appInfo, setAppInfo] = useState<Desktop.Shared.AppInfo | null>(null);

  useEffect(() => {
    let isCurrent = true;

    bus.getAppInfo().then(
      answer => {
        if (isCurrent) {
          setAppInfo(answer);
        }
      },
      (err: unknown) => {
        if (isCurrent) {
          setAppInfo(() => {
            throw err;
          });
        }
      }
    );

    return () => {
      isCurrent = false;
    };
  }, []);

  return appInfo;
}
```

The update's progress changes every percent, so it skips both main's store and React's render: the
hook subscribes before it reads the snapshot, lets a push that arrives first win over it, writes the
text through a ref, and renders again only when the state changes (`runtime-architecture` § State
with one owner, `react-architecture` § State).

```tsx
import type React from "react";
import { useEffect, useState } from "react";

import type { Desktop } from "#desktop/index.ts";
import bus from "#desktop/renderer/common/bus/bus.ts";

const getUpdateText = (status: Desktop.Shared.UpdateStatus): string =>
  status.state === "downloading"
    ? `update: downloading ${Math.round(status.progress * 100)}%`
    : `update: ${status.state}`;

/**
 * The update's state, rendered again only when it changes; the text goes straight into the element
 * the ref holds, so a download's every percent skips React. It subscribes before it reads the
 * snapshot, and a push that arrives first wins over the snapshot.
 */
export function useRealtimeUpdateStatus(
  textRef: React.RefObject<HTMLElement | null>
): Desktop.Shared.UpdateStatus["state"] | null {
  const [state, setState] = useState<Desktop.Shared.UpdateStatus["state"] | null>(null);

  useEffect(() => {
    let hasPush = false;
    let isCurrent = true;

    const show = (status: Desktop.Shared.UpdateStatus): void => {
      setState(status.state);

      if (textRef.current) {
        textRef.current.textContent = getUpdateText(status);
      }
    };

    const stop = bus.listen.updateStatus(status => {
      hasPush = true;

      show(status);
    });

    bus.getUpdateStatus().then(
      status => {
        if (isCurrent && !hasPush) {
          show(status);
        }
      },
      (err: unknown) => {
        if (isCurrent) {
          setState(() => {
            throw err;
          });
        }
      }
    );

    return () => {
      isCurrent = false;

      stop();
    };
  }, [textRef]);

  return state;
}
```

```tsx
import type React from "react";
import { useRef } from "react";

import bus from "#desktop/renderer/common/bus/bus.ts";
import { Button } from "#desktop/renderer/common/components/ui/Button.tsx";
import { useRealtimeUpdateStatus } from "#desktop/renderer/windows/window-main/hooks/useRealtimeUpdateStatus.tsx";

/** Where the update stands, and the restart once it is downloaded. */
export const UpdateSection: React.FC = () => {
  const textRef = useRef<HTMLParagraphElement>(null);
  const state = useRealtimeUpdateStatus(textRef);

  return (
    <section>
      <p id="update-status" ref={textRef} />
      {state === "ready" && (
        <Button onClick={bus.actions.sendUpdateInstall}>Restart to update</Button>
      )}
    </section>
  );
};

UpdateSection.displayName = "UpdateSection";
```

- A state with many parts (settings, account, a list) lives in main's store and reaches the windows
  as a snapshot plus versioned slices; a window renders from its read-only copy through
  `common/hooks/useAppSelector.tsx` and changes it through `bus.actions`.
- A window that hosts the product's web app loads it at `/` (the scheme's app routes) instead of a
  `windows/` page, runs it unchanged, and lets it call the server through `/api/`. It finds the
  desktop through the bridge in one platform module of its own, never through main's store.

# Electron tests

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [12. Tests](#12-tests)

## 12. Tests

The suites run from source on plain Node, through the package's `#desktop/*` and `#test/*` imports.

| Suite                                      | What it proves                                                 |
| ------------------------------------------ | -------------------------------------------------------------- |
| `test/main/shell/scheme/utils/app-route`   | `/api/` goes to the server and is no page; traversal missing   |
| `test/main/shell/windows/utils/crash-loop` | Three reloads a minute, then the page stays down               |
| `test/main/config/desktop.config`          | Channels; the server's precedence, https, no override packaged |
| `test/main/base/app-lifecycle`             | Order, reverse disposal, once, a failed dispose logged         |
| `test/main/shell/ipc/ipc-main-router`      | Answers; refusals off the app's pages; failures; bad payloads  |
| `test/preload/ipc-renderer-bridge`         | Answers, timeout, transport failure, unknown keys, push        |

```ts
import assert from "node:assert/strict";
import { describe, it } from "node:test";

import type { Desktop } from "#desktop/index.ts";
import IpcMainRouter from "#desktop/main/shell/ipc/ipc-main-router.ts";
import ipcChannels from "#desktop/shared/ipc-channels.ts";
import RecordingLogger from "#test/support/recording-logger.ts";

const { IPC_INVOKE_CHANNEL, IPC_SEND_CHANNEL } = ipcChannels;

type Listener = (event: Desktop.Main.Shell.Ipc.SenderEvent, payload: unknown) => unknown;

/** Electron's `ipcMain`, as far as the router uses it: a handler or listener per channel. */
class FakeIpcMain implements Desktop.Main.Shell.Ipc.MainPort {
  readonly handlerMap = new Map<string, Listener>();
  readonly listenerMap = new Map<string, Listener>();

  handle(channel: string, listener: Listener): void {
    this.handlerMap.set(channel, listener);
  }

  removeHandler(channel: string): void {
    this.handlerMap.delete(channel);
  }

  on(channel: string, listener: Listener): void {
    this.listenerMap.set(channel, listener);
  }

  removeAllListeners(channel: string): void {
    this.listenerMap.delete(channel);
  }
}

const APP_PAGE = { senderFrame: { url: "app://studio/windows/window-main/index.html" } };
const SERVER_ANSWER = { senderFrame: { url: "app://studio/api/files/note.html" } };
const FOREIGN_PAGE = { senderFrame: { url: "https://example.com/" } };
const UPDATE_STATUS = { state: "idle", isRequired: false, progress: 0, version: null } as const;

const buildRouter = (change: Partial<Desktop.Main.Shell.Ipc.Binding["send"]> = {}) => {
  const ipcMain = new FakeIpcMain();
  const logger = new RecordingLogger();
  const reportList: unknown[] = [];
  const router = new IpcMainRouter({
    appOrigin: "app://studio",
    ipcMain,
    binding: {
      invoke: {
        getAppInfo: () => ({ productName: "Studio", version: "1.4.0", channel: "prod" }),
        getUpdateStatus: () => {
          throw new Error("updater down");
        }
      },
      send: { installUpdate: () => {}, reportError: report => reportList.push(report), ...change }
    },
    logger
  });

  router.start();

  const invoke = (channel: string, event: Desktop.Main.Shell.Ipc.SenderEvent, payload?: unknown) =>
    ipcMain.handlerMap.get(channel)?.(event, payload);

  return { ipcMain, logger, reportList, router, invoke };
};

describe("IpcMainRouter", () => {
  it("answers an app page with the handler's data", async () => {
    const { invoke } = buildRouter();

    assert.deepEqual(await invoke(IPC_INVOKE_CHANNEL.getAppInfo, APP_PAGE), {
      isOk: true,
      data: { productName: "Studio", version: "1.4.0", channel: "prod" }
    });
  });

  it("refuses a page off the app's origin, a server answer, and a frame-less sender", async () => {
    const { invoke, logger } = buildRouter();

    assert.deepEqual(await invoke(IPC_INVOKE_CHANNEL.getAppInfo, SERVER_ANSWER), {
      isOk: false,
      code: "refused"
    });

    assert.deepEqual(await invoke(IPC_INVOKE_CHANNEL.getAppInfo, FOREIGN_PAGE), {
      isOk: false,
      code: "refused"
    });
    assert.deepEqual(await invoke(IPC_INVOKE_CHANNEL.getAppInfo, { senderFrame: null }), {
      isOk: false,
      code: "refused"
    });
    assert.deepEqual(logger.eventList, [
      "ipc.foreign-sender",
      "ipc.foreign-sender",
      "ipc.foreign-sender"
    ]);
  });

  it("answers failed when the handler throws, and keeps the error in the log", async () => {
    const { invoke, logger } = buildRouter();

    assert.deepEqual(await invoke(IPC_INVOKE_CHANNEL.getUpdateStatus, APP_PAGE), {
      isOk: false,
      code: "failed"
    });
    assert.deepEqual(logger.eventList, ["ipc.handler-failed"]);
  });

  it("drops a notice whose payload fails its schema", () => {
    const { ipcMain, logger, reportList } = buildRouter();
    const listener = ipcMain.listenerMap.get(IPC_SEND_CHANNEL.reportError);

    listener?.(APP_PAGE, { bad: true });
    listener?.(APP_PAGE, { source: "window", message: "boom", stack: null });

    assert.deepEqual(reportList, [{ source: "window", message: "boom", stack: null }]);
    assert.deepEqual(logger.eventList, ["ipc.bad-payload"]);
  });

  it("lets go of every channel on dispose", () => {
    const { ipcMain, router } = buildRouter();

    router.dispose();

    assert.equal(ipcMain.handlerMap.size + ipcMain.listenerMap.size, 0);
  });

  it("checks the push payload type at compile time", () => {
    const status: Desktop.Shared.PushPayload<"updateStatus"> = UPDATE_STATUS;

    assert.equal(status.state, "idle");
  });
});
```

```ts
import type { Desktop } from "#desktop/index.ts";

/** A logger that keeps each event it is given, for a suite to read. */
export default class RecordingLogger implements Desktop.Main.Base.Logger {
  readonly eventList: string[] = [];

  createChild(): Desktop.Main.Base.Logger {
    return this;
  }

  info(event: string): void {
    this.eventList.push(event);
  }

  warn(event: string): void {
    this.eventList.push(event);
  }

  error(event: string): void {
    this.eventList.push(event);
  }
}
```

The test program includes the renderer, so the smoke test can name the window's bridge type.

```jsonc
{
  // The suites: Node, with the programs they test; the smoke reads the window's bridge type.
  "extends": "../tsconfig.base.json",
  "compilerOptions": { "lib": ["es2023", "dom"], "types": ["node"] },
  "include": [
    ".",
    "../src/main",
    "../src/preload",
    "../src/renderer",
    "../src/shared",
    "../src/index.ts"
  ]
}
```

The smoke test launches the built app the way a person would, with its own data folder and a stub
server, and checks each promise from inside a window.

```ts
// Launches the built app with a throwaway data folder against a stub server, and checks the shell's
// promises from a window: the app origin, its policy, the bridge, the proxy, and one instance.
import { spawn } from "node:child_process";
import fs from "node:fs";
import http from "node:http";
import type { AddressInfo } from "node:net";
import os from "node:os";
import path from "node:path";
import { fileURLToPath } from "node:url";

import { _electron as electron } from "playwright-core";

const STEP_TIMEOUT_MS = 15_000;

const WINDOW_URL = "app://studio/windows/window-main/index.html";

const appDirPath = fileURLToPath(new URL("../..", import.meta.url));
const electronPath = (await import("electron")).default as unknown as string;
const userDataPath = fs.mkdtempSync(path.join(os.tmpdir(), "studio-smoke-"));

const pass = (step: string): void => console.log(`PASS ${step}`);

const check = (isTrue: boolean, step: string, detail: unknown): void => {
  if (!isTrue) {
    throw new Error(`${step}: ${JSON.stringify(detail)}`);
  }

  pass(step);
};

// the stub server: echoes the version header, refuses an old app on /api/too-old, and serves a
// page with a script on /api/page, as a server that stores content might
const server = http.createServer((request, response) => {
  if (request.url === "/api/page") {
    response.writeHead(200, { "content-type": "text/html" });
    response.end("<script>window.studioDesktop.send('installUpdate')</script>");

    return;
  }

  const status = request.url === "/api/too-old" ? 426 : 200;

  response.writeHead(status, { "content-type": "application/json" });
  response.end(JSON.stringify({ version: request.headers["x-studio-version"] ?? null }));
});

await new Promise<void>(resolve => server.listen(0, "127.0.0.1", resolve));

const serverOrigin = `http://127.0.0.1:${(server.address() as AddressInfo).port}`;
const app = await electron.launch({
  executablePath: electronPath,
  args: [".", `--user-data-dir=${userDataPath}`],
  cwd: appDirPath,
  env: { ...process.env, STUDIO_SERVER: serverOrigin }
});

let mainLog = "";

app.process().stderr?.on("data", (chunk: Buffer) => {
  mainLog += chunk.toString();
});

const waitForLog = async (event: string): Promise<boolean> => {
  const endMs = Date.now() + STEP_TIMEOUT_MS;

  while (!mainLog.includes(event) && Date.now() < endMs) {
    await new Promise(resolve => setTimeout(resolve, 100));
  }

  return mainLog.includes(event);
};

try {
  const page = await app.firstWindow();

  await page.waitForFunction(() => document.getElementById("app-info")?.textContent?.includes("("));

  const appInfoText = await page.textContent("#app-info");

  check(appInfoText === "Studio Dev 1.4.0 (dev)", "the window shows main's answer", appInfoText);
  check(page.url() === WINDOW_URL, "the window loads from the app origin", page.url());

  const updateText = await page.textContent("#update-status");

  check(updateText === "update: unsupported", "a development run cannot update", updateText);

  const isolation = await page.evaluate(() => ({
    hasRequire: "require" in window,
    hasProcess: "process" in window,
    bridgeKeyList: Object.keys(window.studioDesktop).sort()
  }));

  check(
    !isolation.hasRequire &&
      !isolation.hasProcess &&
      isolation.bridgeKeyList.join() === "invoke,send,subscribe",
    "the page sees the bridge only",
    isolation
  );

  const policy = await page.evaluate(() =>
    fetch("/windows/window-main/index.html").then(response =>
      response.headers.get("content-security-policy")
    )
  );

  check(policy?.startsWith("default-src 'self'") === true, "pages carry the CSP", policy);

  const traversalStatus = await page.evaluate(() =>
    fetch("/..%2f..%2fpackage.json").then(response => response.status)
  );

  check(traversalStatus === 404, "a path out of the pages' folder is missing", traversalStatus);

  const echoed = await page.evaluate(() => fetch("/api/echo").then(response => response.json()));

  check(echoed.version === "1.4.0", "the proxy names the app's version", echoed);

  const serverPage = await page.evaluate(() =>
    fetch("/api/page").then(response => [
      response.headers.get("content-security-policy"),
      response.headers.get("x-content-type-options")
    ])
  );

  check(
    serverPage.join() === "sandbox; default-src 'none',nosniff",
    "a server answer runs nothing as a page",
    serverPage
  );

  const refusedKey = await page.evaluate(() =>
    // a page's script is not typed: it can pass any key
    (window.studioDesktop.invoke as (key: string) => Promise<unknown>)("deleteEverything")
  );

  check(
    JSON.stringify(refusedKey) === '{"isOk":false,"code":"refused"}',
    "a key off the contract is refused",
    refusedKey
  );

  await page.evaluate(() => {
    (window.studioDesktop.send as (key: string, payload: unknown) => void)("reportError", {
      bad: true
    });
  });

  check(await waitForLog("ipc.bad-payload"), "main refuses a payload off its schema", null);

  await page.evaluate(() => fetch("/api/too-old"));

  const required = await page.evaluate(() => window.studioDesktop.invoke("getUpdateStatus"));

  check(required.isOk && required.data.isRequired, "a 426 marks the update required", required);

  const geolocation = await page.evaluate(() =>
    navigator.permissions.query({ name: "geolocation" }).then(status => status.state)
  );

  check(geolocation === "denied", "a permission off the list is refused", geolocation);

  const popup = await page.evaluate(() => window.open("file:///etc/hosts") === null);

  check(popup, "window.open never makes a window", popup);

  for (const target of ["file:///etc/hosts", "app://studio/api/page"]) {
    await page.evaluate(url => {
      window.location.href = url;
    }, target);
    await page.waitForTimeout(500);

    check(page.url() === WINDOW_URL, `navigation to ${target} is refused`, page.url());
  }

  // a window that cancels the quit keeps a working app: nothing was disposed
  // a click gives the page the user activation a `beforeunload` needs; a raw click does not wait
  // for the refused navigation above
  await page.mouse.click(20, 20);
  await page.evaluate(() => {
    window.onbeforeunload = event => {
      event.preventDefault();
    };
  });
  await app.evaluate(({ app: electronApp }) => electronApp.quit());
  await page.waitForTimeout(1_000);

  const afterCancel = await page.evaluate(() => window.studioDesktop.invoke("getAppInfo"));

  check(
    afterCancel.isOk && !mainLog.includes("app.disposed"),
    "a cancelled quit disposes nothing",
    afterCancel
  );

  await page.evaluate(() => {
    window.onbeforeunload = null;
  });

  // a second launch with the same data folder hands its link to this one and exits
  const second = spawn(
    electronPath,
    [".", `--user-data-dir=${userDataPath}`, "studio-dev://auth/callback?code=x"],
    {
      cwd: appDirPath,
      stdio: "ignore"
    }
  );
  const exitCode = await new Promise<number | null>(resolve => second.on("exit", resolve));

  check(exitCode === 0, "a second instance quits", exitCode);
  check(await waitForLog('"path":"/callback"'), "its link reaches the first instance", null);
} finally {
  await app.close();

  server.close();
  fs.rmSync(userDataPath, { recursive: true, force: true });
}

check(await waitForLog("app.disposed"), "quitting disposes every part", null);
```

Its run on Electron 45.5.0, macOS on Apple silicon:

```text
PASS the window shows main's answer
PASS the window loads from the app origin
PASS a development run cannot update
PASS the page sees the bridge only
PASS pages carry the CSP
PASS a path out of the pages' folder is missing
PASS the proxy names the app's version
PASS a server answer runs nothing as a page
PASS a key off the contract is refused
PASS main refuses a payload off its schema
PASS a 426 marks the update required
PASS a permission off the list is refused
PASS window.open never makes a window
PASS navigation to file:///etc/hosts is refused
PASS navigation to app://studio/api/page is refused
PASS a cancelled quit disposes nothing
PASS a second instance quits
PASS its link reaches the first instance
PASS quitting disposes every part
```

- Playwright attaches through the inspector, which the packaged app's fuses turn off, so the smoke
  test drives `electron .`; [fuses § 2](../../electron-release/references/packaging.md#2-the-fuses)
  tries the packaged binary.
- A smoke run that fails can leave Electron running: kill the app's process before a rerun.
- Linux CI runs it under a virtual display (`xvfb-run`).

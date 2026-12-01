# The privileged app scheme

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [7. The app scheme](#7-the-app-scheme)

## 7. The app scheme

The route and the page check are pure functions, tested without Electron. A path under `/api/` is
the server's, never one of the app's pages.

[Navigation](browser-windows.md#6-windows),
[session permissions](session-policy.md#10-the-session-policy), and
[IPC sender checks](ipc.md#ipc-sender-check) use `getIsAppPageUrl`.

```ts
import path from "node:path";

import type { Desktop } from "#desktop/index.ts";

const SERVER_PREFIX = "/api/";

/**
 * Where an app-origin request goes: the server, a packaged file, or `index.html` for an app route
 * (a path without a file extension). A path that resolves outside the pages' folder is missing.
 */
function getAppRoute(pathname: string, rendererPath: string): Desktop.Main.Shell.Scheme.Route {
  if (pathname.startsWith(SERVER_PREFIX)) {
    return { kind: "proxy" };
  }

  const lastSegment = pathname.split("/").pop() ?? "";

  if (!lastSegment.includes(".")) {
    return { kind: "file", filePath: path.join(rendererPath, "index.html") };
  }

  let decodedPath: string;

  try {
    decodedPath = decodeURIComponent(pathname);
  } catch {
    return { kind: "missing" };
  }

  const basePath = path.resolve(rendererPath);
  const filePath = path.resolve(basePath, `.${decodedPath}`);

  return filePath.startsWith(basePath + path.sep)
    ? { kind: "file", filePath }
    : { kind: "missing" };
}

/**
 * A page of the app's own: on its origin, and not a server answer passed through the scheme, which
 * may be content the server stores. Windows navigate only to these, and IPC hears only these.
 */
const getIsAppPageUrl = (url: string, appOrigin: string): boolean =>
  url.startsWith(`${appOrigin}/`) && !url.startsWith(`${appOrigin}${SERVER_PREFIX}`);

export default { getAppRoute, getIsAppPageUrl };

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Scheme {
    type Route = { kind: "proxy" } | { kind: "file"; filePath: string } | { kind: "missing" };
  }
}
```

The handler serves the pages with their policy, and passes `/api/` to the server with a policy that
runs nothing. Comparing the request's URL as text matters: the first version compared
`new URL(request.url).origin` with `app://studio`, and every page answered 404, because Node's `URL`
gives a custom scheme the origin `"null"`.

```ts
import { pathToFileURL } from "node:url";

import { net, protocol } from "electron";

import type { Desktop } from "#desktop/index.ts";
import appRoute from "#desktop/main/shell/scheme/utils/app-route.ts";

const SCHEME = "app";
const UPGRADE_REQUIRED_STATUS_CODE = 426;
// the server sees main's request, not the page's: the app origin means nothing to it
const DROPPED_REQUEST_HEADER_LIST = ["origin", "referer", "host"];

/** The app's pages load only the app's own code, and reach only the app's own origin. */
const PAGE_POLICY = [
  "default-src 'self'",
  "script-src 'self'",
  "style-src 'self'",
  "img-src 'self' data: blob:",
  "connect-src 'self'",
  "object-src 'none'",
  "base-uri 'none'",
  "frame-ancestors 'none'"
].join("; ");

/** A server answer opened as a page runs nothing: no script, an opaque origin, no bridge use. */
const SERVER_ANSWER_POLICY = "sandbox; default-src 'none'";

/**
 * Serves the app's origin: the packaged pages, with a content security policy, and `/api/` passed
 * to the server with the app's version. The pages call the server on their own origin, so they need
 * no CORS, and a 426 from the server tells the updater this version is too old.
 */
export default class AppSchemeHandler implements Desktop.Main.Base.Startable {
  readonly #config: Desktop.Main.Config.Values;
  readonly #versionHeader: string;
  readonly #updateListener: Desktop.Main.Shell.Scheme.UpdateRequiredListener;
  readonly #logger: Desktop.Main.Base.Logger;

  constructor(deps: Desktop.Main.Shell.Scheme.AppSchemeHandler.ConstructorDeps) {
    this.#config = deps.config;
    this.#versionHeader = deps.versionHeader;
    this.#updateListener = deps.updateListener;
    this.#logger = deps.logger;
  }

  /** Electron accepts privileged schemes only before the app is ready, so the entry calls this. */
  static registerPrivilegedScheme(): void {
    protocol.registerSchemesAsPrivileged([
      {
        scheme: SCHEME,
        privileges: { standard: true, secure: true, supportFetchAPI: true, stream: true }
      }
    ]);
  }

  start(): void {
    protocol.handle(SCHEME, request => this.#respond(request));
  }

  dispose(): void {
    protocol.unhandle(SCHEME);
  }

  async #respond(request: Request): Promise<Response> {
    // compared as text: a custom scheme's `URL.origin` is "null", even a standard one
    if (!request.url.startsWith(`${this.#config.appOrigin}/`)) {
      return new Response("not found", { status: 404 });
    }

    const url = new URL(request.url);
    const route = appRoute.getAppRoute(url.pathname, this.#config.rendererPath);

    if (route.kind === "proxy") {
      return this.#proxy(request, url);
    }

    if (route.kind === "missing") {
      return new Response("not found", { status: 404 });
    }

    const response = await net.fetch(pathToFileURL(route.filePath).toString());

    if (!route.filePath.endsWith(".html")) {
      return response;
    }

    return this.#withHeaders(response, { "content-security-policy": PAGE_POLICY });
  }

  async #proxy(request: Request, url: URL): Promise<Response> {
    const headers = new Headers(request.headers);

    for (const name of DROPPED_REQUEST_HEADER_LIST) {
      headers.delete(name);
    }

    headers.set(this.#versionHeader, this.#config.appVersion);

    try {
      const body =
        request.method === "GET" || request.method === "HEAD"
          ? undefined
          : await request.arrayBuffer();
      const response = await net.fetch(this.#config.serverOrigin + url.pathname + url.search, {
        method: request.method,
        headers,
        body
      });

      if (response.status === UPGRADE_REQUIRED_STATUS_CODE) {
        this.#updateListener.requireUpdate();
      }

      return this.#withHeaders(response, {
        "content-security-policy": SERVER_ANSWER_POLICY,
        "x-content-type-options": "nosniff"
      });
    } catch (err: unknown) {
      this.#logger.warn("scheme.server-unreachable", { pathname: url.pathname, err });

      return Response.json({ detail: "The server cannot be reached." }, { status: 503 });
    }
  }

  #withHeaders(response: Response, headerMap: Readonly<Record<string, string>>): Response {
    const headers = new Headers(response.headers);

    for (const [name, value] of Object.entries(headerMap)) {
      headers.set(name, value);
    }

    return new Response(response.body, {
      status: response.status,
      statusText: response.statusText,
      headers
    });
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Scheme {
    /** Who hears that the server refused this version of the app. */
    interface UpdateRequiredListener {
      requireUpdate(): void;
    }
  }

  namespace Desktop.Main.Shell.Scheme.AppSchemeHandler {
    type ConstructorDeps = {
      readonly config: Desktop.Main.Config.Values;
      readonly versionHeader: string;
      readonly updateListener: UpdateRequiredListener;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

- **A server answer shares the app's origin**, so without its own policy, stored HTML or SVG that a
  window opened would run with the bridge. `sandbox` gives it an opaque origin and no script,
  `nosniff` keeps a mislabelled file from becoming a page, and the window and the router refuse
  `/api/` URLs besides.
- The page policy allows only the app's own scripts and styles. A bundler that injects styles at run
  time needs `'unsafe-inline'` in `style-src` only; `script-src` never takes it.
- With the policy set, Electron's "Insecure Content-Security-Policy" warning is gone from a
  development run; a packaged app never prints it, so the smoke test checks the header instead.
- An app that reads offline keeps the JSON of `GET /api/` answers in a bounded cache, answers from
  it when the server is unreachable with a header the page can show ("offline, read only"), saves it
  on dispose, and clears it on sign-out.

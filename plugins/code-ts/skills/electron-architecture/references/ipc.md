# The IPC contract and preload bridge

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [8. IPC](#8-ipc)

## 8. IPC

The channel names are their own module, so the preload bundles them without the schema library.

```ts
// The transport's names, imported only by the contract and the preload's bridge. A module of its
// own, so the sandboxed preload imports them without bundling the schema library.

const IPC_INVOKE_CHANNEL = {
  getAppInfo: "studio:get-app-info",
  getUpdateStatus: "studio:get-update-status"
} as const;

/** How long a window waits for main to answer an invoke before it reports a timeout. */
const IPC_INVOKE_TIMEOUT_MS = 10_000;

const IPC_PUSH_CHANNEL = {
  updateStatus: "studio:update-status"
} as const;

const IPC_SEND_CHANNEL = {
  installUpdate: "studio:install-update",
  reportError: "studio:report-error"
} as const;

export default { IPC_INVOKE_CHANNEL, IPC_INVOKE_TIMEOUT_MS, IPC_PUSH_CHANNEL, IPC_SEND_CHANNEL };
```

The contract has a schema per message, grouped by direction, and every type is inferred from it
(`runtime-architecture` § Contracts between processes).

```ts
import { z } from "zod";

import type { Desktop } from "#desktop/index.ts";
import ipcChannels from "#desktop/shared/ipc-channels.ts";

const { IPC_INVOKE_CHANNEL, IPC_PUSH_CHANNEL, IPC_SEND_CHANNEL } = ipcChannels;

const ReleaseChannelSchema = z.enum(["dev", "prod"]);

const AppInfoSchema = z.object({
  productName: z.string(),
  version: z.string(),
  channel: ReleaseChannelSchema
});

/** The app's own update; `isRequired` once the server refused this version (HTTP 426). */
const UpdateStatusSchema = z.object({
  state: z.enum(["unsupported", "idle", "downloading", "ready", "failed"]),
  isRequired: z.boolean(),
  progress: z.number().min(0).max(1),
  version: z.string().nullable()
});

/** A window's error, for main's log; the window's reporter dedupes and caps before it sends. */
const ErrorReportSchema = z.object({
  source: z.enum(["boundary", "root", "window", "promise"]),
  message: z.string().max(2_000),
  stack: z.string().max(20_000).nullable()
});

const INVOKE_DEFINITIONS = {
  getAppInfo: {
    channel: IPC_INVOKE_CHANNEL.getAppInfo,
    request: z.void(),
    response: AppInfoSchema
  },
  getUpdateStatus: {
    channel: IPC_INVOKE_CHANNEL.getUpdateStatus,
    request: z.void(),
    response: UpdateStatusSchema
  }
} as const;

const SEND_DEFINITIONS = {
  installUpdate: { channel: IPC_SEND_CHANNEL.installUpdate, payload: z.void() },
  reportError: { channel: IPC_SEND_CHANNEL.reportError, payload: ErrorReportSchema }
} as const;

const PUSH_DEFINITIONS = {
  updateStatus: { channel: IPC_PUSH_CHANNEL.updateStatus, payload: UpdateStatusSchema }
} as const;

type Definitions = Desktop.Shared.Definitions;

type InvokeEntry<K extends keyof Definitions["invoke"]> = {
  readonly channel: string;
  readonly request: z.ZodType<z.infer<Definitions["invoke"][K]["request"]>>;
  readonly response: z.ZodType<z.infer<Definitions["invoke"][K]["response"]>>;
};

type PayloadEntry<D extends Definitions["send"] | Definitions["push"], K extends keyof D> = {
  readonly channel: string;
  readonly payload: z.ZodType<
    z.infer<D[K] extends { payload: z.ZodType } ? D[K]["payload"] : never>
  >;
};

/**
 * The one list of messages between the windows and main, a schema each. Annotated as a mapped type
 * over its own keys, so `ipcContract.invoke[key]` with a generic key keeps that key's types.
 */
const ipcContract: {
  readonly invoke: { readonly [K in keyof Definitions["invoke"]]: InvokeEntry<K> };
  readonly send: {
    readonly [K in keyof Definitions["send"]]: PayloadEntry<Definitions["send"], K>;
  };
  readonly push: {
    readonly [K in keyof Definitions["push"]]: PayloadEntry<Definitions["push"], K>;
  };
} = { invoke: INVOKE_DEFINITIONS, send: SEND_DEFINITIONS, push: PUSH_DEFINITIONS };

export default ipcContract;

declare module "@acme/app-desktop" {
  namespace Desktop.Shared {
    type Definitions = {
      invoke: typeof INVOKE_DEFINITIONS;
      send: typeof SEND_DEFINITIONS;
      push: typeof PUSH_DEFINITIONS;
    };

    type InvokeKey = keyof Definitions["invoke"];

    type InvokeRequest<K extends InvokeKey> = z.infer<Definitions["invoke"][K]["request"]>;

    type InvokeResponse<K extends InvokeKey> = z.infer<Definitions["invoke"][K]["response"]>;

    /** An invoke's arguments after its key: none when the request is void. */
    type InvokeArgs<K extends InvokeKey> =
      InvokeRequest<K> extends void ? [] : [request: InvokeRequest<K>];

    type SendKey = keyof Definitions["send"];

    type SendPayload<K extends SendKey> = z.infer<Definitions["send"][K]["payload"]>;

    /** A notice's arguments after its key: none when the payload is void. */
    type SendArgs<K extends SendKey> = SendPayload<K> extends void ? [] : [payload: SendPayload<K>];

    type PushKey = keyof Definitions["push"];

    type PushPayload<K extends PushKey> = z.infer<Definitions["push"][K]["payload"]>;

    type ErrorCode = "refused" | "failed" | "timeout";

    /** What every invoke answers: it never rejects, so a window can always tell what happened. */
    type Result<T> = { isOk: true; data: T } | { isOk: false; code: ErrorCode };

    /** What the preload hands a window: typed calls by key, never the transport. */
    type WindowBridge = {
      invoke<K extends InvokeKey>(
        key: K,
        ...args: InvokeArgs<K>
      ): Promise<Result<InvokeResponse<K>>>;
      send<K extends SendKey>(key: K, ...args: SendArgs<K>): void;
      subscribe<K extends PushKey>(key: K, listener: (payload: PushPayload<K>) => void): () => void;
    };

    type AppInfo = z.infer<typeof AppInfoSchema>;

    type ReleaseChannel = z.infer<typeof ReleaseChannelSchema>;

    type UpdateStatus = z.infer<typeof UpdateStatusSchema>;

    type ErrorReport = z.infer<typeof ErrorReportSchema>;
  }
}
```

Main's router takes the binding in its deps and registers it in `start()`. `MainPort` and
`SenderEvent` are the parts of `ipcMain` it reads, so its suite runs on a fake.

See the [typed `IpcMainRouter` binding](main-entry.md#3-the-composition-root) in main and the
[renderer bus](renderer-windows.md#renderer-bus).

<a id="ipc-sender-check"></a>

The sender check uses [`getIsAppPageUrl`](app-scheme.md#7-the-app-scheme).

```ts
import type { z } from "zod";

import type { Desktop } from "#desktop/index.ts";
import appRoute from "#desktop/main/shell/scheme/utils/app-route.ts";
import ipcContract from "#desktop/shared/ipc-contract.ts";

type Accepted<T> = { isAccepted: true; value: T } | { isAccepted: false };

/**
 * Main's side of the contract. Every invoke and notice is bound in one object, so a message the
 * contract adds does not compile until it has a handler. Only the app's own pages are heard, and only
 * payloads that match their schema; an invoke answers a `Desktop.Shared.Result`, and the error's
 * text stays in the log.
 */
export default class IpcMainRouter implements Desktop.Main.Base.Startable {
  readonly #appOrigin: string;
  readonly #ipcMain: Desktop.Main.Shell.Ipc.MainPort;
  readonly #binding: Desktop.Main.Shell.Ipc.Binding;
  readonly #logger: Desktop.Main.Base.Logger;
  readonly #handledChannelSet = new Set<string>();
  readonly #listenedChannelSet = new Set<string>();

  constructor(deps: Desktop.Main.Shell.Ipc.IpcMainRouter.ConstructorDeps) {
    this.#appOrigin = deps.appOrigin;
    this.#ipcMain = deps.ipcMain;
    this.#binding = deps.binding;
    this.#logger = deps.logger;
  }

  start(): void {
    for (const key of Object.keys(this.#binding.invoke) as Desktop.Shared.InvokeKey[]) {
      this.#handle(key, this.#binding.invoke[key]);
    }

    for (const key of Object.keys(this.#binding.send) as Desktop.Shared.SendKey[]) {
      this.#listen(key, this.#binding.send[key]);
    }
  }

  dispose(): void {
    for (const channel of this.#handledChannelSet) {
      this.#ipcMain.removeHandler(channel);
    }

    for (const channel of this.#listenedChannelSet) {
      this.#ipcMain.removeAllListeners(channel);
    }

    this.#handledChannelSet.clear();
    this.#listenedChannelSet.clear();
  }

  #handle<K extends Desktop.Shared.InvokeKey>(
    key: K,
    handler: Desktop.Main.Shell.Ipc.InvokeHandler<K>
  ): void {
    const { channel, request } = ipcContract.invoke[key];

    this.#ipcMain.handle(
      channel,
      async (event, payload): Promise<Desktop.Shared.Result<Desktop.Shared.InvokeResponse<K>>> => {
        const accepted = this.#accept(channel, event, request, payload);

        if (!accepted.isAccepted) {
          return { isOk: false, code: "refused" };
        }

        try {
          return { isOk: true, data: await handler(accepted.value) };
        } catch (err: unknown) {
          this.#logger.error("ipc.handler-failed", { channel, err });

          return { isOk: false, code: "failed" };
        }
      }
    );

    this.#handledChannelSet.add(channel);
  }

  #listen<K extends Desktop.Shared.SendKey>(
    key: K,
    listener: Desktop.Main.Shell.Ipc.SendListener<K>
  ): void {
    const { channel, payload: schema } = ipcContract.send[key];

    this.#ipcMain.on(channel, (event, payload) => {
      const accepted = this.#accept(channel, event, schema, payload);

      if (accepted.isAccepted) {
        listener(accepted.value);
      }
    });

    this.#listenedChannelSet.add(channel);
  }

  /** The sender must be one of the app's own pages, and the payload must match its schema. */
  #accept<T>(
    channel: string,
    event: Desktop.Main.Shell.Ipc.SenderEvent,
    schema: z.ZodType<T>,
    payload: unknown
  ): Accepted<T> {
    const senderUrl = event.senderFrame?.url ?? null;

    if (!senderUrl || !appRoute.getIsAppPageUrl(senderUrl, this.#appOrigin)) {
      this.#logger.warn("ipc.foreign-sender", { channel, senderUrl });

      return { isAccepted: false };
    }

    const parsed = schema.safeParse(payload);

    if (!parsed.success) {
      const issueList = parsed.error.issues.map(issue => issue.message);

      this.#logger.warn("ipc.bad-payload", { channel, issueList });

      return { isAccepted: false };
    }

    return { isAccepted: true, value: parsed.data };
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Ipc {
    /** The part of Electron's `ipcMain` the router uses. */
    interface MainPort {
      handle(channel: string, listener: (event: SenderEvent, payload: unknown) => unknown): void;
      removeHandler(channel: string): void;
      on(channel: string, listener: (event: SenderEvent, payload: unknown) => void): void;
      removeAllListeners(channel: string): void;
    }

    /** The part of an Electron IPC event the router reads: which page sent it. */
    type SenderEvent = { readonly senderFrame: { readonly url: string } | null };

    type InvokeHandler<K extends Desktop.Shared.InvokeKey> = (
      request: Desktop.Shared.InvokeRequest<K>
    ) => Desktop.Shared.InvokeResponse<K> | Promise<Desktop.Shared.InvokeResponse<K>>;

    type SendListener<K extends Desktop.Shared.SendKey> = (
      payload: Desktop.Shared.SendPayload<K>
    ) => void;

    /** What main answers and hears: one handler per invoke and one listener per notice. */
    type Binding = {
      readonly invoke: { readonly [K in Desktop.Shared.InvokeKey]: InvokeHandler<K> };
      readonly send: { readonly [K in Desktop.Shared.SendKey]: SendListener<K> };
    };
  }

  namespace Desktop.Main.Shell.Ipc.IpcMainRouter {
    type ConstructorDeps = {
      readonly appOrigin: string;
      readonly ipcMain: MainPort;
      readonly binding: Binding;
      readonly logger: Desktop.Main.Base.Logger;
    };
  }
}
```

```ts
import type { Desktop } from "#desktop/index.ts";
import ipcContract from "#desktop/shared/ipc-contract.ts";

/** Main's pushes, by contract key, to every open window; nothing else calls `webContents.send`. */
export default class IpcMainPublisher implements Desktop.Main.Shell.Ipc.Publisher {
  readonly #pushTargetSource: Desktop.Main.Shell.Ipc.PushTargetSource;

  constructor(deps: Desktop.Main.Shell.Ipc.IpcMainPublisher.ConstructorDeps) {
    this.#pushTargetSource = deps.pushTargetSource;
  }

  publish<K extends Desktop.Shared.PushKey>(key: K, payload: Desktop.Shared.PushPayload<K>): void {
    const { channel } = ipcContract.push[key];

    for (const target of this.#pushTargetSource.pushTargetList) {
      target.send(channel, payload);
    }
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Shell.Ipc {
    /** Who sends main's pushes to the windows. */
    interface Publisher {
      publish<K extends Desktop.Shared.PushKey>(
        key: K,
        payload: Desktop.Shared.PushPayload<K>
      ): void;
    }

    type PushTarget = { send(channel: string, payload: unknown): void };

    /** The open windows' pages, read at each push. */
    interface PushTargetSource {
      readonly pushTargetList: readonly PushTarget[];
    }
  }

  namespace Desktop.Main.Shell.Ipc.IpcMainPublisher {
    type ConstructorDeps = {
      readonly pushTargetSource: PushTargetSource;
    };
  }
}
```

The preload's bridge, and the preload itself:

```ts
import type { Desktop } from "#desktop/index.ts";
import ipcChannels from "#desktop/shared/ipc-channels.ts";

const { IPC_INVOKE_CHANNEL, IPC_INVOKE_TIMEOUT_MS, IPC_PUSH_CHANNEL, IPC_SEND_CHANNEL } =
  ipcChannels;

type RendererListener = (event: unknown, payload: unknown) => void;

/**
 * IPC from a window's side, built from the channel list: one typed `invoke` for every request,
 * `send` for every notice, and `subscribe` for every push, so a new message is a contract entry, not
 * new preload code. An invoke always resolves.
 */
export default class IpcRendererBridge implements Desktop.Shared.WindowBridge {
  readonly #ipcRenderer: Desktop.Preload.RendererPort;
  readonly #timeoutMs: number;

  constructor(
    deps: Desktop.Preload.IpcRendererBridge.ConstructorDeps,
    options: Desktop.Preload.IpcRendererBridge.ConstructorOptions = {}
  ) {
    this.#ipcRenderer = deps.ipcRenderer;
    this.#timeoutMs = options.timeoutMs ?? IPC_INVOKE_TIMEOUT_MS;
  }

  async invoke<K extends Desktop.Shared.InvokeKey>(
    key: K,
    ...args: Desktop.Shared.InvokeArgs<K>
  ): Promise<Desktop.Shared.Result<Desktop.Shared.InvokeResponse<K>>> {
    // the page is not trusted to pass a key the contract has
    if (!Object.hasOwn(IPC_INVOKE_CHANNEL, key)) {
      return { isOk: false, code: "refused" };
    }

    let timer: ReturnType<typeof setTimeout> | undefined;

    const timeout = new Promise<Desktop.Shared.Result<never>>(resolve => {
      timer = setTimeout(() => resolve({ isOk: false, code: "timeout" }), this.#timeoutMs);
    });

    try {
      const response = this.#ipcRenderer.invoke(IPC_INVOKE_CHANNEL[key], ...args) as Promise<
        Desktop.Shared.Result<Desktop.Shared.InvokeResponse<K>>
      >;

      return await Promise.race([response, timeout]);
    } catch {
      return { isOk: false, code: "failed" }; // the transport broke; main logs its own failures
    } finally {
      clearTimeout(timer);
    }
  }

  send<K extends Desktop.Shared.SendKey>(key: K, ...args: Desktop.Shared.SendArgs<K>): void {
    if (Object.hasOwn(IPC_SEND_CHANNEL, key)) {
      this.#ipcRenderer.send(IPC_SEND_CHANNEL[key], ...args);
    }
  }

  subscribe<K extends Desktop.Shared.PushKey>(
    key: K,
    listener: (payload: Desktop.Shared.PushPayload<K>) => void
  ): () => void {
    const channel = IPC_PUSH_CHANNEL[key];
    const forward: RendererListener = (_event, payload) =>
      listener(payload as Desktop.Shared.PushPayload<K>);

    this.#ipcRenderer.on(channel, forward);

    return () => this.#ipcRenderer.off(channel, forward);
  }
}

declare module "@acme/app-desktop" {
  namespace Desktop.Preload {
    /** The part of Electron's `ipcRenderer` the bridge uses. */
    interface RendererPort {
      invoke(channel: string, ...args: unknown[]): Promise<unknown>;
      send(channel: string, ...args: unknown[]): void;
      on(channel: string, listener: RendererListener): void;
      off(channel: string, listener: RendererListener): void;
    }
  }

  namespace Desktop.Preload.IpcRendererBridge {
    type ConstructorDeps = {
      readonly ipcRenderer: RendererPort;
    };

    type ConstructorOptions = {
      readonly timeoutMs?: number;
    };
  }
}
```

```ts
import { contextBridge, ipcRenderer } from "electron";

import type { Desktop } from "#desktop/index.ts";
import IpcRendererBridge from "#desktop/preload/ipc-renderer-bridge.ts";

const bridge = new IpcRendererBridge({ ipcRenderer });

// contextBridge copies own properties only, so the class's methods are handed over bound
const exposed: Desktop.Shared.WindowBridge = {
  invoke: bridge.invoke.bind(bridge),
  send: bridge.send.bind(bridge),
  subscribe: bridge.subscribe.bind(bridge)
};

contextBridge.exposeInMainWorld("studioDesktop", exposed);
```

- A page drops a file on a window: the preload reads its path with `webUtils.getPathForFile(file)`
  and sends the path, since `File.path` no longer exists.

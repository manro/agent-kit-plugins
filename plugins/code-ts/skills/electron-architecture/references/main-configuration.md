# Main configuration and settings

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [4. Configuration](#4-configuration)

## 4. Configuration

The channel table is the one place that says what makes each channel its own app. The packager's
config reads it too
([release packaging § 1](../../electron-release/references/packaging.md#1-what-ships)). A channel
added here joins `ReleaseChannelSchema` in [§ 8. IPC](ipc.md#8-ipc) as well, which types
`Desktop.Shared.ReleaseChannel` and checks the channel that `getAppInfo` returns.

```ts
import type { Desktop } from "#desktop/index.ts";

/**
 * Each release channel is an app of its own on the computer: its id, name, link scheme, data
 * folder, and update cache. A dev build installs beside the released one with its own settings and
 * sign-in. The app and the packager's config both read this table.
 */
const RELEASE_CHANNEL = {
  prod: {
    appId: "com.example.studio",
    packageName: "studio",
    productName: "Studio",
    artifactPrefix: "Studio",
    scheme: "studio"
  },
  dev: {
    appId: "com.example.studio.dev",
    packageName: "studio-dev",
    productName: "Studio Dev",
    artifactPrefix: "Studio-Dev",
    scheme: "studio-dev"
  }
} as const;

const getIsReleaseChannel = (name: string): name is Desktop.Shared.ReleaseChannel =>
  Object.hasOwn(RELEASE_CHANNEL, name);

/** Where the system browser sends a sign-in back to, on the channel's own scheme. */
const getAuthRedirectUri = (channel: Desktop.Shared.ReleaseChannel): string =>
  `${RELEASE_CHANNEL[channel].scheme}://auth/callback`;

/** The channel's folder under the public releases URL, where CI publishes and the updater reads. */
const getUpdateFeedUrl = (releasesUrl: string, channel: Desktop.Shared.ReleaseChannel): string =>
  `${releasesUrl}/${channel}/`;

/** The channel a name stands for. No name is `dev`, so only a build that says `prod` is released. */
function parseReleaseChannel(name: string | null | undefined): Desktop.Shared.ReleaseChannel {
  if (!name) {
    return "dev";
  }

  if (!getIsReleaseChannel(name)) {
    const nameList = Object.keys(RELEASE_CHANNEL).join(" or ");

    throw new Error(`The release channel must be ${nameList}, got ${name}`);
  }

  return name;
}

export default { getAuthRedirectUri, getUpdateFeedUrl, parseReleaseChannel, RELEASE_CHANNEL };
```

The release build writes its facts into the packaged `package.json`; main reads them once.

<a id="packaged-manifest"></a>

```ts
import fs from "node:fs";
import path from "node:path";

import { z } from "zod";

import type { Desktop } from "#desktop/index.ts";

/**
 * The packaged package.json: its version, and what the release build wrote into it through the
 * packager's `extraMetadata` (the channel, the server, the update feed). A development run has no
 * `desktopRelease`.
 */
const PackageMetadataSchema = z.object({
  version: z.string(),
  desktopRelease: z
    .object({
      channel: z.string(),
      serverOrigin: z.string().nullable(),
      updateFeedUrl: z.string().nullable()
    })
    .optional()
});

/** Reads the app's own package.json once, at start; a malformed one stops the start. */
function readPackageMetadata(appPath: string): Desktop.Main.Config.PackageMetadata {
  const text = fs.readFileSync(path.join(appPath, "package.json"), "utf8");

  return PackageMetadataSchema.parse(JSON.parse(text));
}

export default { readPackageMetadata };

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Config {
    type PackageMetadata = z.infer<typeof PackageMetadataSchema>;
  }
}
```

A packaged app talks to the server its release names, over https. `STUDIO_SERVER` points a
development run elsewhere and is ignored by a packaged one: the fixture's packaged build, started
with `STUDIO_SERVER=http://127.0.0.1:9`, logged `"serverOrigin":"http://localhost:8787"`, its own.

```ts
import path from "node:path";

import type { Desktop } from "#desktop/index.ts";
import releaseChannelConfig from "#desktop/main/config/release-channel.config.ts";

const { getAuthRedirectUri, parseReleaseChannel, RELEASE_CHANNEL } = releaseChannelConfig;

const APP_ORIGIN = "app://studio";
const DEFAULT_SERVER_ORIGIN = "http://localhost:8787";

/** The header naming the app's version on every request; the server answers 426 below its minimum. */
const VERSION_HEADER = "x-studio-version";

/** The server a run talks to, checked: https for a release, http(s) for a development run. */
function parseServerOrigin(server: string, isRelease: boolean): string {
  const serverUrl = new URL(server);
  const protocolList = isRelease ? ["https:"] : ["https:", "http:"];

  if (!protocolList.includes(serverUrl.protocol)) {
    throw new Error(`The server must be an ${isRelease ? "https" : "http(s)"} URL, got ${server}`);
  }

  return serverUrl.origin;
}

/**
 * Only a development run takes `STUDIO_SERVER`: whoever starts a released app must not be able to
 * send its traffic elsewhere. A release talks to the server it was built for, over https.
 */
function getServerOrigin(host: Desktop.Main.Config.Host): string {
  const devServer = host.isPackaged ? undefined : host.env.STUDIO_SERVER;
  const releaseServer = host.packageMetadata.desktopRelease?.serverOrigin;

  if (devServer) {
    return parseServerOrigin(devServer, false);
  }

  if (releaseServer) {
    return parseServerOrigin(releaseServer, true);
  }

  return DEFAULT_SERVER_ORIGIN;
}

/**
 * The app's configuration, built once at start from where it runs; a bad value stops the start
 * rather than being guessed. Only a packaged release build has an update feed.
 */
function buildDesktopConfig(host: Desktop.Main.Config.Host): Desktop.Main.Config.Values {
  const release = host.packageMetadata.desktopRelease ?? null;
  const channel = parseReleaseChannel(release?.channel);

  return {
    appOrigin: APP_ORIGIN,
    appVersion: host.packageMetadata.version,
    authRedirectUri: getAuthRedirectUri(channel),
    channel,
    isPackaged: host.isPackaged,
    logsPath: host.logsPath,
    preloadPath: path.join(host.bundlePath, "preload.cjs"),
    productName: RELEASE_CHANNEL[channel].productName,
    rendererPath: path.join(host.bundlePath, "renderer"),
    serverOrigin: getServerOrigin(host),
    updateFeedUrl: host.isPackaged ? (release?.updateFeedUrl ?? null) : null,
    userDataPath: host.userDataPath
  };
}

export default { buildDesktopConfig, VERSION_HEADER };

declare module "@acme/app-desktop" {
  namespace Desktop.Main.Config {
    type Values = {
      /** The origin every window loads from, served by the app scheme. */
      readonly appOrigin: string;
      readonly appVersion: string;
      readonly authRedirectUri: string;
      readonly channel: Desktop.Shared.ReleaseChannel;
      readonly isPackaged: boolean;
      readonly logsPath: string;
      readonly preloadPath: string;
      /** The channel's app name (Studio, Studio Dev), shown on windows and notifications. */
      readonly productName: string;
      readonly rendererPath: string;
      readonly serverOrigin: string;
      /** The channel's feed; null when the app cannot update itself (not a packaged CI build). */
      readonly updateFeedUrl: string | null;
      readonly userDataPath: string;
    };

    /** Where the app runs, read once at start by the composition root. */
    type Host = {
      readonly env: Readonly<Record<string, string | undefined>>;
      readonly packageMetadata: PackageMetadata;
      readonly isPackaged: boolean;
      readonly userDataPath: string;
      readonly logsPath: string;
      /** The folder of the bundled main process, beside the preload and the windows' pages. */
      readonly bundlePath: string;
    };
  }
}
```

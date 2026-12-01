# Packaging, signing, updates, and the release workflow

Details for [Electron Release](../SKILL.md).

Example order. [Packaging and signing](packaging.md), [Updates](updates.md),
[Release workflow](release-workflow.md), [OIDC](release-oidc.md).

## Contents

- [1. What ships](#1-what-ships)
- [2. The fuses](#2-the-fuses)
- [3. Signing and notarizing](#3-signing-and-notarizing)
- [Porting](#porting)

How the app of [the runtime example](../../electron-architecture/references/electron-programs.md)
ships: what goes into the package, what the binary refuses, how macOS trusts it, how an installed
app updates, and the workflow that releases it with no stored cloud key. What was checked, and how,
is stated at each step:

- The packager's config typechecks against electron-builder 26.18. A directory build of it launches;
  its fuses were read back and tried, and so were the switches no fuse covers. A zip build with a
  feed URL wrote the feed file, the blockmap, and `app-update.yml`.
- The workflow's YAML parses, its shell passes `bash -n`, and its version gate ran against stub
  feeds in all eight cases [below](release-workflow.md#5-the-release-workflow).
- The Terraform passes `terraform fmt`. Signing, notarizing, publishing, the updater's install, and
  the AWS role follow a workflow in production use, but were not run here: they need the release
  identities.
- The rules behind the workflow are `ci-github-actions`' and those behind the role
  `ci-cloud-oidc`'s, in the `ci` plugin; this page keeps what a desktop release adds to them: the
  macOS runner, signing, notarizing, and the update feed.

```mermaid
flowchart LR
  bump["Raise the version"] --> run["Run the workflow<br/>channel, dry run"]
  run --> gate["Linux: settings, branch,<br/>version gate, typecheck, tests"]
  gate --> mac["macOS, in the channel's environment:<br/>build, sign, notarize, staple"]
  mac -->|"dry run"| report["What a real run would publish"]
  mac -->|"OIDC role, channel's folder only"| feed["Feed: dmg, zip, blockmaps,<br/>then latest-mac.yml"]
  feed -->|"at start and every 5 minutes"| app["Installed apps download,<br/>install on quit"]
```

## 1. What ships

The packager's config reads the channel table the app reads, so a channel's id, name, and scheme are
written once.

```ts
// The packager's config for the channel in DESKTOP_CHANNEL (dev unless it says prod). CI also sets
// DESKTOP_SERVER, the server the build talks to, and DESKTOP_RELEASES_URL, the public folder of the
// channels' feeds; a local build has neither, so it has no feed and never updates itself.
import type { Configuration } from "electron-builder";

import releaseChannelConfig from "#desktop/main/config/release-channel.config.ts";

const { getUpdateFeedUrl, parseReleaseChannel, RELEASE_CHANNEL } = releaseChannelConfig;

const { DESKTOP_CHANNEL, DESKTOP_SERVER, DESKTOP_RELEASES_URL } = process.env;

const channel = parseReleaseChannel(DESKTOP_CHANNEL);
const identity = RELEASE_CHANNEL[channel];
const updateFeedUrl = DESKTOP_RELEASES_URL ? getUpdateFeedUrl(DESKTOP_RELEASES_URL, channel) : null;

const config: Configuration = {
  appId: identity.appId,
  productName: identity.productName,
  artifactName: `${identity.artifactPrefix}-\${version}-\${arch}.\${ext}`,
  directories: { output: "dist", buildResources: "build" },
  // the bundles and the manifest only: every dependency is inside the bundles
  files: ["out/**", "package.json"],
  asar: true,
  // the product name names the data folder, the logs, and the keychain entry; the package name names
  // the updater's cache; `desktopRelease` is read at start (config/package-metadata.ts)
  extraMetadata: {
    name: identity.packageName,
    productName: identity.productName,
    desktopRelease: { channel, serverOrigin: DESKTOP_SERVER ?? null, updateFeedUrl }
  },
  // what the shipped binary refuses, whatever its environment says
  electronFuses: {
    runAsNode: false,
    enableCookieEncryption: true,
    enableNodeOptionsEnvironmentVariable: false,
    enableNodeCliInspectArguments: false,
    enableEmbeddedAsarIntegrityValidation: true,
    onlyLoadAppFromAsar: true,
    grantFileProtocolExtraPrivileges: false
  },
  protocols: [{ name: `${identity.productName} link`, schemes: [identity.scheme] }],
  mac: {
    // the zip is what the updater downloads; the dmg is what people install from
    target: [
      { target: "dmg", arch: "universal" },
      { target: "zip", arch: "universal" }
    ],
    category: "public.app-category.productivity",
    hardenedRuntime: true,
    entitlements: "build/entitlements.mac.plist",
    entitlementsInherit: "build/entitlements.mac.plist",
    notarize: true
  },
  win: { target: [{ target: "nsis", arch: ["x64", "arm64"] }] },
  nsis: { oneClick: true, perMachine: false },
  linux: { target: ["AppImage"], category: "Utility" },
  // writes the feed file (latest-mac.yml, latest.yml) beside the builds and app-update.yml into the app
  publish: updateFeedUrl ? { provider: "generic", url: updateFeedUrl } : null
};

export default config;
```

- **The package holds the bundles and the manifest only.** Every runtime dependency (zod,
  electron-updater) is a dev dependency the bundler inlines, so the packager finds no `node_modules`
  to copy. The asar of the fixture's build holds `out/main.cjs`, `out/preload.cjs`, `out/renderer/`,
  and `package.json`, nothing else.
- **`extraMetadata` carries the build's facts**: the channel's package name (the updater's cache)
  and product name (the data folder, the logs, the keychain entry), and `desktopRelease`, which main
  [parses at start](../../electron-architecture/references/main-configuration.md#packaged-manifest).
  The fixture's directory build wrote `{"channel":"dev","serverOrigin":null,"updateFeedUrl":null}`.
- **macOS ships a dmg and a zip, both universal**: people install from the dmg, and the updater
  downloads the zip (Squirrel.Mac takes nothing else).
- **`publish` writes the feed file** beside the builds (`latest-mac.yml`, `latest.yml`) and
  `app-update.yml` into the app, even with `--publish never`: a zip build of the fixture with
  `DESKTOP_RELEASES_URL` set wrote `latest-mac.yml`, the zip's blockmap, and `app-update.yml`. The
  workflow uploads them itself; the packager publishes nothing.

The fixture's own `package.json` scripts are in
[the programs § 1](../../electron-architecture/references/electron-programs.md#1-the-programs):
`dist` builds an ad hoc signed directory to try locally, and `release` builds what CI signs.

## 2. The fuses

The fuses are flipped in the Electron binary when it is packaged, so a shipped app refuses them
whatever its environment says.

| Fuse                                    | Set | So that                                              |
| --------------------------------------- | --- | ---------------------------------------------------- |
| `runAsNode`                             | off | `ELECTRON_RUN_AS_NODE` cannot turn the app into Node |
| `enableNodeOptionsEnvironmentVariable`  | off | `NODE_OPTIONS` cannot load code into main            |
| `enableNodeCliInspectArguments`         | off | `--inspect` opens no debugger                        |
| `enableEmbeddedAsarIntegrityValidation` | on  | A changed asar fails to load                         |
| `onlyLoadAppFromAsar`                   | on  | No loose `app/` folder replaces the asar             |
| `grantFileProtocolExtraPrivileges`      | off | `file://` pages get no more than a browser's         |
| `enableCookieEncryption`                | on  | Cookies on disk are encrypted with the OS's key      |

What the fixture's directory build did:

```text
$ npx @electron/fuses read --app "dist/mac-arm64/Studio Dev.app"
  RunAsNode is Disabled
  EnableCookieEncryption is Enabled
  EnableNodeOptionsEnvironmentVariable is Disabled
  EnableNodeCliInspectArguments is Disabled
  EnableEmbeddedAsarIntegrityValidation is Enabled
  OnlyLoadAppFromAsar is Enabled
  LoadBrowserProcessSpecificV8Snapshot is Disabled
  GrantFileProtocolExtraPrivileges is Disabled
```

- Launched, it logged `app.started`, and `app.disposed` on `SIGTERM`.
- With `ELECTRON_RUN_AS_NODE=1` and `-e 'console.log(…)'`, it started as the app and ran no code.
- With `--inspect=9339`, it started as the app, and nothing listened on the port.

No fuse covers Chromium's own `--remote-debugging-port` and `--remote-debugging-pipe`: before the
entry checked for them, the fused build started with `--remote-debugging-port=9447` and listed
`app://studio/` over the DevTools protocol, so any process that can start the app could script its
pages and their bridge. The entry now exits when a packaged app sees either
([the entry § 2](../../electron-architecture/references/main-entry.md#2-the-entry)), and the same
build printed `app.refused-switch`, exited with code 1, and left the port closed. Started with
`STUDIO_SERVER=http://127.0.0.1:9`, it kept its own server.

The cost: Playwright drives Electron through the inspector, so the smoke test runs the unpackaged
app (`electron .`), and the packaged binary is tried as above.

## 3. Signing and notarizing

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<!-- The hardened runtime's one exception Electron needs: V8's JIT. Add one only for a feature that
     needs it (the camera, the microphone), with its usage text in the packager's extendInfo. -->
<plist version="1.0">
<dict>
  <key>com.apple.security.cs.allow-jit</key>
  <true/>
</dict>
</plist>
```

- **A release is signed with the Developer ID Application certificate** (`CSC_LINK`, a base64
  `.p12`, and `CSC_KEY_PASSWORD`), under the hardened runtime, with the JIT entitlement only. An
  entitlement is added for a feature that needs it (the camera's
  `com.apple.security.device.camera`), with its usage text in `mac.extendInfo`.
- **It is notarized with an App Store Connect API key**, never an Apple ID and password: the
  packager reads `APPLE_API_KEY` (the `.p8` file's path), `APPLE_API_KEY_ID`, and
  `APPLE_API_ISSUER`, and staples the ticket. The [workflow](release-workflow.md#macos-signing)
  checks each app with `xcrun stapler validate` before anything is published.
- **A local build is signed ad hoc, with the hardened runtime off**
  (`-c.mac.identity=- -c.mac.hardenedRuntime=false -c.mac.notarize=false`). Both halves were needed:
  - `identity=null` left the binary unsigned after the fuses were flipped
    (`code has no resources but signature indicates they must be present`), and Apple silicon killed
    it at launch;
  - ad hoc with the hardened runtime on failed library validation, and the app never started.

  An ad hoc build opens on another Mac only through System Settings → Privacy & Security → Open
  Anyway, since macOS 15 no longer lets a right-click → Open pass Gatekeeper. It never updates
  itself: it has no feed, and macOS refuses to swap in an ad hoc app.

## Porting

- **Windows**: an `nsis` target per architecture, and `latest.yml` beside it. Sign with Authenticode
  through a cloud key (`win.azureSignOptions`: `publisherName`, `endpoint`,
  `certificateProfileName`, `codeSigningAccountName`), since a code-signing key may no longer live
  in a file on a runner. A new certificate starts with no SmartScreen reputation, so the first
  installs warn.
- **Linux**: an `AppImage` updates itself from `latest-linux.yml`; a `deb` or `rpm` updates through
  its package manager instead.
- **Releases on GitHub** in place of a bucket: the `github` publish provider, with the token's
  permission limited to `contents: write` on the release job. A public repository can also use
  `update.electronjs.org` with Electron Forge.
- <a id="private-feed"></a>**A private feed**: the updater sends `requestHeaders` (or
  `addAuthHeader(token)`) with each request, and the token comes from the signed-in session, never
  the build.
- **The release identities rotate** in the environments only; a developer never holds the
  certificate or the API key, and a local build never needs them.

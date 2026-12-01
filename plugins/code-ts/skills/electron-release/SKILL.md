---
name: electron-release
description: >-
  Guides packaging, signing, notarizing, and updates for Electron apps, including release channels
  and the release workflow. Applies when configuring, changing, or reviewing how an Electron app
  ships.
---

# Electron Release

An Electron release follows `electron-architecture` for the app's runtime, `ci-github-actions` for
its workflow, and `ci-cloud-oidc` for cloud access. Its references hold the packaging, the update
path, and the release workflow with its cloud access: the packaged build and the workflow's version
gate were run, while signing, notarizing, and publishing need the release identities and were not.
Build a release from them, and hold an existing one to them.

## When to use

**MUST** apply when packaging, signing, notarizing, or releasing an Electron app, and when adding,
changing, or reviewing its release channels, updater, or release workflow.

## Scope

- An Electron app's packager config, its `build/` resources, and the workflow that releases it

## Repository facts

- **Its packager** (electron-builder or Electron Forge), with its version, from `package.json`, and
  its supported platforms.
- **Its release channels**, the server each channel talks to, and each channel's update feed.
- **Where signing lives**: the secrets of one CI environment per channel. A developer's machine
  holds no release identity.

## Release channels

When adding a channel or changing its identity, read § 4. Configuration of `electron-architecture`'s
`main-configuration` reference, which holds the channel table, then the
[release workflow and environment setup](references/release-workflow.md#5-the-release-workflow) and
[OIDC and bucket grants](references/release-oidc.md#6-cloud-access-without-a-stored-key).

- **Each channel is an app of its own**: its id, name, link scheme, icons, data folder, and update
  cache, so a dev build installs beside the released one with its own settings and sign-in.
- **One channel table** is read by the app and by the packager's config. No name is `dev`, so only a
  build that says `prod` is the released app.

## Packaging, signing, and updates

- When changing the packager, fuses, signing, or notarization, read
  [packaging](references/packaging.md).
- When changing the feed, updater, or minimum server version, read [updates](references/updates.md).
- When editing the release jobs, environment settings, or version gate, read
  [release-workflow](references/release-workflow.md).
- When changing a release environment’s OIDC trust or bucket access, read
  [release-oidc](references/release-oidc.md).

- **Each program is bundled; no `node_modules` ships.** The package holds the bundles and the
  manifest in an asar, and its runtime dependencies are dev dependencies the bundler inlines.
- **The fuses lock the binary**: no `ELECTRON_RUN_AS_NODE`, `NODE_OPTIONS`, or `--inspect`; the app
  loads only from its asar, whose integrity is checked; `file://` gets no extra privileges; cookies
  are encrypted. A smoke test therefore drives the unpackaged app, and a check tries the packaged
  one.
- **macOS builds are signed with the Developer ID**, under the hardened runtime with the JIT
  entitlement only, notarized with an App Store Connect key, and stapled. A local build is signed ad
  hoc with the hardened runtime off, and never updates itself.
- **Updates come from the channel's public feed**: checked at start and every few minutes,
  downloaded in the background, installed on quit or when the person asks. The feed file is
  published last and never cached. A server that must break old apps raises its minimum version, and
  an app below it shows that an update is required.
- **A release runs by hand, per channel**, as a dry run by default. Checks that can refuse it run on
  Linux first, and a 403 from the feed passes only on a first release. The macOS build holds the
  signing secrets and no cloud access; a separate job that installs nothing publishes its artifact
  with the channel's role, assumed through the CI's OIDC token (`ci-cloud-oidc`), and no job
  restores a cache.
- **The signing identity is one for every channel**, so every environment that holds it, dev
  included, accepts protected branches only: a branch anyone can push must not reach the certificate
  or the notary key.

## Tests

When checking a packaged build, read [§ 2 of packaging](references/packaging.md#2-the-fuses).

- **The packaged build is tried too**: its fuses read back, it starts, it refuses
  `ELECTRON_RUN_AS_NODE`, `--inspect`, and `--remote-debugging-port`, and it ignores the development
  server variable.

## Review checklist

- Channels as separate apps from one table; build facts in the packaged manifest; the release's
  server over https and not overridable when packaged.
- No `node_modules` shipped; fuses set; signed, notarized, stapled; local builds ad hoc.
- Feed last and uncached; release by hand, dry run first, version gate, per-channel environment and
  OIDC role on a publish job that installs nothing, no cache; every environment holding the signing
  identity limited to protected branches.

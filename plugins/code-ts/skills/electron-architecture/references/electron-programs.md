# The main process, the preload, the contract, and the windows

Details for [Electron Architecture](../SKILL.md).

Example order. [Programs](electron-programs.md), [Entry and lifecycle](main-entry.md),
[Configuration](main-configuration.md), [Browser windows](browser-windows.md),
[App scheme](app-scheme.md), [IPC](ipc.md), [Renderer windows](renderer-windows.md),
[Session policy](session-policy.md), [OS integration](os-integration.md),
[Tests](electron-tests.md).

## Contents

- [1. The programs](#1-the-programs)
- [Porting](#porting)

A whole Electron app's runtime, on the layers of `code-architecture` and the rules of this skill's
`SKILL.md`. Every file below is from one fixture app, Studio, as it is:

- typechecked per program with TypeScript 5.9, against Electron 45.5, electron-updater 6.8, and
  React 19.3, with no finding from `code-standards`' naming checker;
- unit tested (31 tests on Node 24, without Electron);
- built with esbuild and launched under Electron by a smoke test that passes all 19 of its steps.

[Electron Release](../../electron-release/SKILL.md#packaging-signing-and-updates) packages, signs,
and releases the same app, and tries the packaged build.

```mermaid
flowchart LR
  subgraph app["The app"]
    window["windows/window-main<br/>React, through common/bus"]
    preload["Preload<br/>window.studioDesktop"]
    main["Main<br/>state, OS, network"]
  end
  server["The server"]
  os["The OS: keychain, browser, files"]
  feed["Update feed"]

  window <-->|"bridge: invoke, send, subscribe"| preload
  preload <-->|"typed IPC, sender checked"| main
  window -->|"app://studio/api/* (a hosted web app only)"| main
  main -->|"HTTP, version header"| server
  main <--> os
  main -->|"at start and every 5 minutes"| feed
```

## 1. The programs

Each process is a program with its own tsconfig, all extending one base. The base turns on what the
fixture relies on: strict checks, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`, and
`erasableSyntaxOnly`, so plain Node runs the suites from source.

```jsonc
{
  // Shared by every program's tsconfig.json; each adds only its own lib, types, and include.
  "compilerOptions": {
    "target": "es2023",
    "lib": ["es2023"],
    "module": "esnext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "jsx": "react-jsx",
    "skipLibCheck": true,
    "noEmit": true,
    "types": []
  }
}
```

```jsonc
{
  // The main process: Node and Electron, no DOM.
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "types": ["node"] },
  "include": [".", "../shared", "../index.ts"]
}
```

```jsonc
{
  // The sandboxed preload: the window's DOM and Electron's renderer API.
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "lib": ["es2023", "dom"], "types": ["node"] },
  "include": [".", "../shared", "../index.ts"]
}
```

```jsonc
{
  // The windows: the DOM only; the contract's types, never main's.
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "lib": ["es2023", "dom", "dom.iterable"] },
  "include": [".", "../shared", "../index.ts"]
}
```

```jsonc
{
  // What main, the preload, and the windows share: neither Node nor the DOM.
  "extends": "../../tsconfig.base.json",
  "include": [".", "../index.ts"]
}
```

Modules take `code-architecture`'s shape (§ Packages, namespaces, barrels):

- A class module default-exports its class (`export default class IpcMainRouter`).
- Any other module default-exports an object of its functions and constants, which callers read
  through the module's name (`appRoute.getIsAppPageUrl`, `desktopConfig.VERSION_HEADER`).
- React components and hooks are named exports (`react-architecture` § Files and folders).
- The type root holds one namespace. Each module adds its types with
  `declare module "@acme/app-desktop"`, in its folder's namespace (`Desktop.Main.Shell.Ipc`), with a
  class's own types under its name (`Desktop.Main.Shell.Ipc.IpcMainRouter.ConstructorDeps`).

A program sees a type only when its tsconfig includes the module that declares it: a renderer module
that names `Desktop.Main.Config.Values` fails with
`Namespace 'Desktop' has no exported member 'Main'`.

```ts
/**
 * The type root. A module adds the types it defines with `declare module "@acme/app-desktop"` at its
 * bottom, in the namespace of its folder (`Desktop.Main.Shell.Ipc`). A program sees a type only when
 * its tsconfig includes the module that declares it, so main's types never reach the preload or a
 * window.
 */
export namespace Desktop {}
```

The package maps `#desktop/*` to `src/*`, and every program builds with esbuild. Main and the
preload are CommonJS bundles with `electron` left out; the preload's bundle is 2.2 KB, since it
imports the channel names and never the contract's schemas. The windows build together, so code they
share splits into one chunk, and each gets the default page.

```json
{
  "name": "@acme/app-desktop",
  "productName": "Studio",
  "version": "1.4.0",
  "private": true,
  "type": "module",
  "main": "out/main.cjs",
  "exports": {
    ".": "./src/index.ts"
  },
  "imports": {
    "#desktop/*": "./src/*",
    "#test/*": "./test/*"
  },
  "scripts": {
    "build:main": "esbuild src/main/main.run.ts --bundle --platform=node --format=cjs --external:electron --outfile=out/main.cjs",
    "build:preload": "esbuild src/preload/preload.ts --bundle --platform=node --format=cjs --external:electron --outfile=out/preload.cjs",
    "build:renderer": "esbuild src/renderer/windows/*/index.ts --bundle --splitting --format=esm --jsx=automatic --define:process.env.NODE_ENV='\"production\"' --target=chrome130 --outbase=src/renderer --outdir=out/renderer --chunk-names=chunks/[name]-[hash] && for dir in out/renderer/windows/*/; do cp src/renderer/assets/index.html \"$dir\"; done",
    "build": "rm -rf out && npm run build:main && npm run build:preload && npm run build:renderer",
    "start": "npm run build && electron .",
    "typecheck": "tsc -p src/main && tsc -p src/preload && tsc -p src/shared && tsc -p src/renderer && tsc -p test && tsc -p .",
    "test": "node --test \"test/**/*.test.ts\"",
    "smoke": "npm run build && node test/smoke/smoke.ts",
    "dist": "npm run build && electron-builder --config electron-builder.config.ts --dir -c.mac.identity=- -c.mac.notarize=false -c.mac.hardenedRuntime=false",
    "release": "npm run build && electron-builder --config electron-builder.config.ts --publish never"
  },
  "devDependencies": {
    "@types/node": "24.10.1",
    "@types/react": "19.3.1",
    "@types/react-dom": "19.3.0",
    "electron": "45.5.0",
    "electron-builder": "26.18.0",
    "electron-updater": "6.8.11",
    "esbuild": "0.28.2",
    "playwright-core": "1.65.1",
    "react": "19.3.1",
    "react-dom": "19.3.1",
    "typescript": "5.9.3",
    "zod": "4.6.7"
  }
}
```

## Porting

- **Vite or webpack** builds the windows the same way (`build-architecture` § Every build), one
  entry per window from the default page; main and the preload stay separate CommonJS bundles with
  `electron` external.
- **Electron Forge** in place of electron-builder changes the packaging only; everything here holds.
- **A child process**: `child_process.fork` needs the `runAsNode` fuse on, so use
  `utilityProcess.fork` instead, with its own contract (`runtime-architecture` § Contracts between
  processes).
- **More windows**: each gets `shell/windows/window-<name>.ts` in main, extending the base with its
  spec, and `windows/window-<name>/` in the renderer; it joins the keyed object and gets the
  publisher's pushes through the same push-target source.
- **The tray, the menu, notifications, and the login item** are `shell/` parts that implement roles
  and take their text from `config.productName`; the login item exists only in a packaged app.
- **Windows and Linux**: the deep link arrives in `second-instance`, the first launch's link in
  `process.argv` (both handled [above](os-integration.md#11-the-oss-doors)), and the scheme is
  registered by the installer.

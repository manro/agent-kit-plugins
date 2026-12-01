# Bundler paths

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Paths named once

The paths file both production configs import:
[webpack production](webpack-production.md#webpack-5-production-config) as `webpack.paths.ts`, and
[Vite production](vite-production.md#vite-8-production-config) as `vite.paths.ts`, the same file
without `pConfigFilesList`, which only webpack's filesystem cache reads.

- **Paths first, named once.** `webpack.paths.ts` or `vite.paths.ts` resolves every path from the
  config's own folder (`import.meta.dirname`, never the working directory) through
  `createPackagePaths`, and names each one `p<What>`: `pRoot`, `pSrc`, `pDist`, `pBuild`,
  `pModules`, then the ones the targets read (`pClientEntry`, `pClientDist`). A bundler config
  spells its paths this way (`code-standards` § Names); neither config calls `path.resolve` inline.

<a id="paths-file"></a>

```ts
// webpack.paths.ts: every path the build reads or writes, named once, from the package root.
import path from "node:path";

// Each runtime's folder, under the sources and under each output.
const CLIENT_DIR_NAME = "client";
const SERVER_DIR_NAME = "server";

/** The folders every package has, from its root. */
export function createPackagePaths(pPackageRoot: string) {
  return {
    pSrc: path.resolve(pPackageRoot, "src"),
    pDist: path.resolve(pPackageRoot, "dist"),
    pBuild: path.resolve(pPackageRoot, "build"),
    pModules: path.resolve(pPackageRoot, "node_modules")
  };
}

// The config's own folder, not the working one: a build started anywhere resolves the same.
export const pRoot = import.meta.dirname;
export const { pSrc, pDist, pBuild, pModules } = createPackagePaths(pRoot);

export const pAssets = path.resolve(pSrc, "assets");
export const pServer = path.resolve(pRoot, SERVER_DIR_NAME);
// Files served as they are, under stable names at the site root: the icons and the manifest.
export const pPublic = path.resolve(pRoot, "public");

export const pClientEntry = path.resolve(pSrc, "index.tsx");
export const pIndexHtml = path.resolve(pSrc, "index.html");
export const pServerEntry = path.resolve(pServer, "index.ts");

export const pClientDist = path.resolve(pDist, CLIENT_DIR_NAME);
export const pClientBuild = path.resolve(pBuild, CLIENT_DIR_NAME);
export const pServerDist = path.resolve(pDist, SERVER_DIR_NAME);

// The files that shape the build: a change to one invalidates the filesystem cache.
export const pConfigFilesList = ["webpack.paths.ts", "webpack.parts.ts", "webpack.config.ts"].map(
  fileName => path.resolve(pRoot, fileName)
);
```

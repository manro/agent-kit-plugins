# Production Vite configuration

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [Vite 8 production config](#vite-8-production-config)

## Vite 8 production config

The same layers in Vite's terms, built over the same fixture app with Vite 8.3 and Rolldown 1.2: the
same `p<What>` paths ([`vite.paths.ts`](bundler-paths.md#paths-file)), plugin factories in place of
rule factories, and `mergeConfig` merging one layer onto another. Vite builds one config per run, so
the client's targets are modes picked by `--mode`, and the server is a config file of its own.

<a id="vite-parts"></a>

```ts
// vite.parts.ts: the plugins and naming every mode shares, each made once.
import fs from "node:fs";
import path from "node:path";

import type { Plugin } from "vite";
import svgr from "vite-plugin-svgr";

import { pModules } from "./vite.paths.ts";

// Each kind of file gets its own folder: a host gives a kind its own headers (a font fetched from
// another origin needs CORS), and a reader sees what a build ships.
const ASSET_FOLDER_PATTERNS_MAP = {
  styles: /\.css$/i,
  images: /\.(svg|png|jpe?g|gif|webp|avif|ico)$/i,
  fonts: /\.(woff2?|ttf|otf)$/i,
  media: /\.(mp3|mp4|webm)$/i,
  wasm: /\.wasm$/i
} as const;

// The file a running page polls to learn that a newer release is out.
const RELEASE_FILE_NAME = "release.json";
// What development defines: no release to compare against, so the watcher stays off.
export const DEVELOPMENT_RELEASE_ID = "development";

/** One id per release: the commit CI builds, or else the moment of this build. */
export const RELEASE_ID = process.env.RELEASE_ID ?? new Date().toISOString();

/** @external Rolldown's description of an asset it emits. */
type EmittedAsset = { names: string[] };

/** `<kind>/<name>.<hash><ext>`, the kind read from the emitted file's extension. */
export function getAssetFileName({ names: fileNamesList }: EmittedAsset): string {
  const fileName = fileNamesList[0] ?? "";
  const folderEntry = Object.entries(ASSET_FOLDER_PATTERNS_MAP).find(([, filePattern]) =>
    filePattern.test(fileName)
  );

  return `${folderEntry?.[0] ?? "assets"}/[name].[hash][extname]`;
}

/** `?react` makes a component, cleaned by SVGO with its viewBox kept; a plain import is a URL. */
export const createSvgComponentPlugin = (): Plugin =>
  svgr({
    include: "**/*.svg?react",
    svgrOptions: {
      plugins: ["@svgr/plugin-svgo", "@svgr/plugin-jsx"],
      titleProp: true,
      svgoConfig: {
        plugins: [{ name: "preset-default", params: { overrides: { removeViewBox: false } } }]
      }
    }
  });

/** The release id as a build constant, and `release.json` from the same value. */
export function createReleasePlugin(releaseId: string): Plugin {
  return {
    name: "release-file",
    config: () => ({ define: { __RELEASE_ID__: JSON.stringify(releaseId) } }),
    generateBundle() {
      this.emitFile({
        type: "asset",
        fileName: RELEASE_FILE_NAME,
        source: `${JSON.stringify({ releaseId })}\n`
      });
    }
  };
}

/** A dependency's version, read from its own manifest. */
function readPackageVersion(packageName: string): string {
  const manifestText = fs.readFileSync(path.join(pModules, packageName, "package.json"), "utf8");
  const manifestMap: { version?: unknown } = JSON.parse(manifestText);

  return typeof manifestMap.version === "string" ? manifestMap.version : "0.0.0";
}

/**
 * The files a library loads by its own relative names, asked for with `?url`: each keeps its name
 * beside its siblings in `vendor/<package>@<version>/`, where Vite's own `?url` would hash it.
 * Development serves them from the package folder, where the names already hold.
 */
export function createLibraryRuntimePlugin({
  packageName,
  runtimeFilePattern
}: Readonly<{ packageName: string; runtimeFilePattern: RegExp }>): Plugin {
  const vendorFolderName = `vendor/${packageName}@${readPackageVersion(packageName)}`;

  return {
    name: "library-runtime",
    apply: "build",
    enforce: "pre",
    load(moduleId) {
      const [filePath = "", queryText] = moduleId.split("?");

      if (queryText !== "url" || !runtimeFilePattern.test(filePath)) {
        return null;
      }

      const referenceId = this.emitFile({
        type: "asset",
        fileName: `${vendorFolderName}/${path.basename(filePath)}`,
        source: fs.readFileSync(filePath)
      });

      return `export default import.meta.ROLLUP_FILE_URL_${referenceId};`;
    }
  };
}
```

```ts
// vite.config.ts: every client mode, each one a layer merged onto the one it extends.
import react from "@vitejs/plugin-react";
import { defineConfig, mergeConfig, type UserConfig } from "vite";

import {
  createLibraryRuntimePlugin,
  createReleasePlugin,
  createSvgComponentPlugin,
  DEVELOPMENT_RELEASE_ID,
  getAssetFileName,
  RELEASE_ID
} from "./vite.parts.ts";
import { pClientDist, pDist, pPublic, pSrc } from "./vite.paths.ts";

/** What every mode shares: the page's folder, its plugins, the public files, one React. */
const clientCommon: UserConfig = {
  root: pSrc,
  publicDir: pPublic,
  plugins: [
    react(),
    createSvgComponentPlugin(),
    createLibraryRuntimePlugin({
      packageName: "wasm-engine",
      runtimeFilePattern: /[\\/]wasm-engine[\\/]dist[\\/]esm[\\/][^\\/]+\.js$/
    })
  ],
  resolve: { dedupe: ["react", "react-dom"] },
  // The library loads its worker by URL: prebundling would move it away from its files.
  optimizeDeps: { exclude: ["wasm-engine"] }
};

/** Development: no release to watch, CSS mapped to its source. */
const clientBuild: UserConfig = {
  plugins: [createReleasePlugin(DEVELOPMENT_RELEASE_ID)],
  css: { devSourcemap: true }
};

/** Production: files by kind, nothing inlined, private maps, one framework chunk, the release. */
const clientDist: UserConfig = {
  plugins: [createReleasePlugin(RELEASE_ID)],
  build: {
    outDir: pClientDist,
    emptyOutDir: true,
    manifest: true,
    sourcemap: "hidden",
    // Every file is its own request, cached on its own.
    assetsInlineLimit: 0,
    rolldownOptions: {
      output: {
        entryFileNames: "scripts/[name].[hash].js",
        chunkFileNames: "scripts/[name].[hash].js",
        assetFileNames: getAssetFileName,
        codeSplitting: {
          groups: [
            {
              // Changes only when React does, so it stays cached across app deploys.
              name: "framework",
              test: /[\\/]node_modules[\\/](react|react-dom|scheduler)[\\/]/,
              priority: 40
            }
          ]
        }
      }
    }
  }
};

/** The production build, written apart, for an analyzer. */
const clientDistProfile: UserConfig = mergeConfig(clientDist, {
  build: { outDir: `${pDist}/client-profile` }
});

const MODE_CONFIGS_MAP: Readonly<Record<string, UserConfig>> = {
  development: clientBuild,
  production: clientDist,
  profile: clientDistProfile
};

export default defineConfig(({ mode }) => mergeConfig(clientCommon, MODE_CONFIGS_MAP[mode] ?? {}));
```

```ts
// vite.config.server.ts: the app's server for Node, built apart from the client.
import { defineConfig } from "vite";

import { pServerDist, pServerEntry } from "./vite.paths.ts";

export default defineConfig({
  // The public files belong to the client; the server folder holds only the server.
  publicDir: false,
  build: {
    ssr: pServerEntry,
    outDir: pServerDist,
    emptyOutDir: true,
    // Maps beside the bundle, read by `node --enable-source-maps`; the folder is never served.
    sourcemap: true,
    rolldownOptions: { output: { entryFileNames: "server.mjs" } }
  }
});
```

```jsonc
// package.json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build && vite build -c vite.config.server.ts && npm run compress",
    "compress": "node scripts/compress-assets.mjs dist/client",
    "build:profile": "vite build --mode profile",
    "start": "node --enable-source-maps dist/server/server.mjs"
  }
}
```

- **The build ends by precompressing**: `scripts/compress-assets.mjs` is the release-step script of
  [Deployment § Compression](web-deployment.md#compression), shared with webpack.
- **The page names its entry.** Vite reads `src/index.html` as the build's input, so the template
  carries `<script type="module" src="./index.tsx"></script>` where webpack's has none.
- **Plugins are the parts.** Vite has no loader rules: `createSvgComponentPlugin`,
  `createReleasePlugin`, and `createLibraryRuntimePlugin` are made once and listed by the layer that
  needs them, the release plugin once per mode with its own id.
- **Hashed names match webpack's shape**, `<name>.<hash>.<ext>`, set on entries, chunks, and assets;
  Vite's default `<name>-<hash>` would slip past a server rule written for one bundler. Vite's hash
  is 8 base64url characters, webpack's 8 hex ones, and the static-files rule takes both.
- **`assetFileNames` puts every file in its kind's folder**, `assetsInlineLimit: 0` keeps files
  under 4 KB from becoming data URLs, and `publicDir` copies the icons and the manifest as they are.
- **The framework group is a Rolldown `codeSplitting` group**: `name`, `test`, and `priority`.
- **Development defines the release id through Vite's env module**, so the watcher sees
  `development` and stays off; CSS maps in development come from `css.devSourcemap`.
- **The server build sets `publicDir: false`**, or Vite copies the client's public files into
  `dist/server`. Vite leaves the server's dependencies as imports (`node_modules` at run time),
  where webpack bundles them; `ssr.noExternal: true` bundles them under Vite too.
- `optimizeDeps.exclude` keeps a library that loads its own files by URL out of dependency
  prebundling, which would move its entry away from those files.
- Vite transpiles TypeScript itself and never type-checks; its default target already ships modern
  syntax, and a browserslist that asks for less becomes `build.target`.
- `build.chunkSizeWarningLimit` only warns, so the budget is enforced by
  [§ Measuring](web-build-measurement.md#measuring).

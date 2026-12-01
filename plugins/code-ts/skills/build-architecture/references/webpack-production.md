# Production webpack configuration

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [webpack 5 production config](#webpack-5-production-config)

## webpack 5 production config

A build config is read far more often than it changes, so it reads as layers: the paths, then the
parts, then one layer per target. The files below build a fixture app's client in development,
production, and a profiling variant, and its server, from one exported array.

- **Paths first, named once**, in `webpack.paths.ts`: [Bundler paths](bundler-paths.md) holds it and
  its naming; nothing below calls `path.resolve` inline.
- **Rules and plugins are factories, scoped once and made per mode.**
  `const clientRuleSwc = createRuleSwc({ includePathsList: [pSrc] })` fixes what a rule reads and
  names it after the runtime it serves (`clientRuleSwc`, `serverRuleSwc`); the function it returns
  takes `{ isDev }`, so each target makes the same rule for its mode, and no copy of a rule drifts.
  `include` alone scopes a rule; `exclude` only carves a folder out of what `include` holds. Scripts
  are scoped to the sources, so no transpiler reads `node_modules`; stylesheets and asset files are
  not, since a dependency's stylesheet brings its own fonts. A factory shared by several apps takes
  a plugin's loader as a parameter (`MiniCssExtractPlugin.loader`), so each app keeps its own plugin
  version.
- **Every target is a layer.** `clientCommon` holds what every client build shares; a target is
  `merge(clientCommon, { … })` and states only what differs, and a variant merges the target it
  extends (`merge(clientDist, { … })`). `webpack-merge` appends arrays (rules, plugins) and merges
  objects, so a layer adds a plugin without restating the rest; `mergeWithRules` changes one rule's
  options in place, matched by `test` and loader.
- **The file exports every target as an array of named configs.** A script picks targets by name,
  and several names build in one process; separate processes are for a build that needs a process's
  whole memory. The dev server is its own file that merges the development target.
- **The configs are TypeScript with their own tsconfig**, which lists the config files and the
  server. webpack-cli loads a `.ts` config through `ts-node` (it must be installed; under
  `"type": "module"` Node itself then strips the types).

<a id="webpack-parts"></a>

```ts
// webpack.parts.ts: rules and plugins, each scoped once and made per mode.
import fs from "node:fs";
import path from "node:path";
import zlib from "node:zlib";

import browserslist from "browserslist";
import CompressionPlugin from "compression-webpack-plugin";
import CopyPlugin from "copy-webpack-plugin";
import CssMinimizerPlugin from "css-minimizer-webpack-plugin";
import MiniCssExtractPlugin from "mini-css-extract-plugin";
import TerserPlugin from "terser-webpack-plugin";
import webpack, { type Compiler, type RuleSetRule, type WebpackPluginInstance } from "webpack";

import { pModules, pPublic, pRoot } from "./webpack.paths.ts";

type RuleScope = { includePathsList: string[] };
type RuleMode = { isDev: boolean };

const SCRIPT_PATTERN = /\.[cm]?[jt]sx?$/;
// Text worth compressing; images, video, and woff2 are compressed already.
const COMPRESSIBLE_PATTERN = /\.(js|mjs|css|html|svg|json|wasm|txt|xml|ttf|otf)$/;
// Under about a kilobyte a response fits the same packets compressed or not.
const COMPRESS_MIN_BYTES = 1024;
// The folder that holds the files libraries load by their own relative names.
const VENDOR_FOLDER_PATTERN = /^vendor\//;
// A content hash names every emitted file, so a host caches it for good.
export const HASHED_NAME = "[name].[contenthash:8]";
// Each kind of file gets its own folder: a host gives a kind its own headers (a font fetched from
// another origin needs CORS), and a reader sees what a build ships.
const ASSET_FOLDER_PATTERNS_MAP = {
  images: /\.(png|jpe?g|gif|webp|avif|ico)$/i,
  fonts: /\.(woff2?|ttf|otf)$/i,
  media: /\.(mp3|mp4|webm)$/i,
  wasm: /\.wasm$/i
} as const;

const browserTargetsList = browserslist.loadConfig({ path: pRoot }) ?? ["defaults"];

/** TypeScript and TSX through swc: types stripped, syntax kept for the browserslist targets. */
export const createRuleSwc =
  ({ includePathsList }: RuleScope) =>
  ({ isDev }: RuleMode): RuleSetRule => ({
    test: SCRIPT_PATTERN,
    include: includePathsList,
    use: [
      {
        loader: "swc-loader",
        options: {
          swcrc: false,
          env: { targets: browserTargetsList },
          jsc: {
            parser: { syntax: "typescript", tsx: true },
            transform: { react: { runtime: "automatic", development: isDev, refresh: isDev } }
          }
        }
      }
    ]
  });

/** `?react` makes a component, cleaned by SVGO with its viewBox kept; script imports only. */
export const createRuleSvgComponent =
  ({ includePathsList }: RuleScope) =>
  (): RuleSetRule => ({
    test: /\.svg$/i,
    resourceQuery: /react/,
    issuer: SCRIPT_PATTERN,
    include: includePathsList,
    use: [
      {
        loader: "@svgr/webpack",
        options: {
          titleProp: true,
          svgoConfig: {
            plugins: [{ name: "preset-default", params: { overrides: { removeViewBox: false } } }]
          }
        }
      }
    ]
  });

/**
 * Every other asset is a hashed file in its kind's folder: SVG without `?react`, images, fonts,
 * media, Wasm. Not scoped to the sources: a dependency's stylesheet brings its own fonts.
 */
export const createAssetFileRulesList = (): RuleSetRule[] => [
  {
    test: /\.svg$/i,
    resourceQuery: { not: [/react/] },
    type: "asset/resource",
    generator: { filename: `images/${HASHED_NAME}[ext]` }
  },
  ...Object.entries(ASSET_FOLDER_PATTERNS_MAP).map(([folderName, filePattern]) => ({
    test: filePattern,
    type: "asset/resource" as const,
    generator: { filename: `${folderName}/${HASHED_NAME}[ext]` }
  }))
];

/** CSS injected by style tags in development, extracted per chunk in production. */
export const createRuleCss =
  ({ includePathsList }: RuleScope) =>
  ({ isDev }: RuleMode): RuleSetRule => ({
    test: /\.css$/i,
    include: includePathsList,
    use: [isDev ? "style-loader" : MiniCssExtractPlugin.loader, "css-loader"]
  });

/** The public folder's files, copied as they are to the site root under their stable names. */
export const createPublicFilesPlugin = (): WebpackPluginInstance =>
  new CopyPlugin({ patterns: [{ from: pPublic }] });

export const createMinimizersList = (): WebpackPluginInstance[] => [
  // A library's own runtime files ship as the library built them: they are ES modules the
  // minifier would read as scripts, and nothing here owns their code.
  new TerserPlugin({
    minify: TerserPlugin.swcMinify,
    extractComments: false,
    exclude: VENDOR_FOLDER_PATTERN
  }),
  new CssMinimizerPlugin()
];

/** Brotli 11 and gzip 9, written once, kept only when they save a fifth. */
export const createCompressionPluginsList = (): WebpackPluginInstance[] => [
  new CompressionPlugin<zlib.BrotliOptions>({
    filename: "[path][base].br",
    algorithm: "brotliCompress",
    compressionOptions: { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 11 } },
    test: COMPRESSIBLE_PATTERN,
    threshold: COMPRESS_MIN_BYTES,
    minRatio: 0.8
  }),
  new CompressionPlugin({
    filename: "[path][base].gz",
    algorithm: "gzip",
    compressionOptions: { level: 9 },
    test: COMPRESSIBLE_PATTERN,
    threshold: COMPRESS_MIN_BYTES,
    minRatio: 0.8
  })
];

// =================
// RELEASE

// The file a running page polls to learn that a newer release is out.
const RELEASE_FILE_NAME = "release.json";
// What development defines: no release to compare against, so the watcher stays off.
export const DEVELOPMENT_RELEASE_ID = "development";

/** One id per release: the commit CI builds, or else the moment of this build. */
export const RELEASE_ID = process.env.RELEASE_ID ?? new Date().toISOString();

/** Writes `release.json` at the site root from the same id the bundle carries. */
class ReleaseFilePlugin {
  readonly #releaseId: string;

  constructor({ releaseId }: Readonly<{ releaseId: string }>) {
    this.#releaseId = releaseId;
  }

  apply(compiler: Compiler): void {
    compiler.hooks.thisCompilation.tap(ReleaseFilePlugin.name, compilation => {
      compilation.hooks.processAssets.tap(
        {
          name: ReleaseFilePlugin.name,
          stage: webpack.Compilation.PROCESS_ASSETS_STAGE_ADDITIONAL
        },
        () => {
          const releaseText = `${JSON.stringify({ releaseId: this.#releaseId })}\n`;

          compilation.emitAsset(RELEASE_FILE_NAME, new webpack.sources.RawSource(releaseText));
        }
      );
    });
  }
}

/** The release id as a build constant, and the file that announces it: one value, one build. */
export const createReleasePluginsList = ({
  releaseId
}: Readonly<{ releaseId: string }>): WebpackPluginInstance[] => [
  new webpack.DefinePlugin({ __RELEASE_ID__: JSON.stringify(releaseId) }),
  new ReleaseFilePlugin({ releaseId })
];

// =================
// LIBRARY RUNTIME FILES

/** A dependency's version, read from its own manifest. */
function readPackageVersion(packageName: string): string {
  const manifestText = fs.readFileSync(path.join(pModules, packageName, "package.json"), "utf8");
  const manifestMap: { version?: unknown } = JSON.parse(manifestText);

  return typeof manifestMap.version === "string" ? manifestMap.version : "0.0.0";
}

/**
 * The files a library loads by its own relative names (a worker that imports `./const.js`), asked
 * for with `?url`: each keeps its name beside its siblings, in a folder named for the package and
 * its version, so the relative imports resolve and an upgrade gets a new URL.
 */
export const createRuleLibraryRuntime = ({
  packageName,
  runtimeFilePattern
}: Readonly<{ packageName: string; runtimeFilePattern: RegExp }>): RuleSetRule => ({
  test: runtimeFilePattern,
  resourceQuery: /url/,
  type: "asset/resource",
  generator: { filename: `vendor/${packageName}@${readPackageVersion(packageName)}/[name][ext]` }
});
```

```ts
// webpack.config.ts: every build target, each one a layer merged onto the one it extends.
import ReactRefreshPlugin from "@pmmmwh/react-refresh-webpack-plugin";
import HtmlWebpackPlugin from "html-webpack-plugin";
import MiniCssExtractPlugin from "mini-css-extract-plugin";
import type { Configuration } from "webpack";
import { merge } from "webpack-merge";

import {
  createAssetFileRulesList,
  createCompressionPluginsList,
  createMinimizersList,
  createPublicFilesPlugin,
  createReleasePluginsList,
  createRuleCss,
  createRuleLibraryRuntime,
  createRuleSvgComponent,
  createRuleSwc,
  DEVELOPMENT_RELEASE_ID,
  HASHED_NAME,
  RELEASE_ID
} from "./webpack.parts.ts";
import {
  pClientBuild,
  pClientDist,
  pClientEntry,
  pConfigFilesList,
  pDist,
  pIndexHtml,
  pModules,
  pServer,
  pServerDist,
  pServerEntry,
  pSrc
} from "./webpack.paths.ts";

// The emitted HTML, its scripts and styles, before compression: the first-load budget.
const ENTRY_BUDGET_BYTES = 300 * 1024;

// Rules scoped once; each target makes them for its mode.
const clientRuleSwc = createRuleSwc({ includePathsList: [pSrc] });
// A dependency's stylesheet is read too; only scripts stay scoped to the sources.
const clientRuleCss = createRuleCss({ includePathsList: [pSrc, pModules] });
const clientRuleSvgComponent = createRuleSvgComponent({ includePathsList: [pSrc] });
const serverRuleSwc = createRuleSwc({ includePathsList: [pServer] });

// =================
// CLIENT

/** What every client build shares: the entry, resolution, assets, the HTML, and the chunks. */
const clientCommon: Configuration = {
  target: "browserslist",
  entry: { app: pClientEntry },
  resolve: { extensions: [".ts", ".tsx", "..."] },
  output: { assetModuleFilename: `assets/${HASHED_NAME}[ext]` },
  module: {
    rules: [
      clientRuleSvgComponent(),
      ...createAssetFileRulesList(),
      createRuleLibraryRuntime({
        packageName: "wasm-engine",
        runtimeFilePattern: /[\\/]wasm-engine[\\/]dist[\\/]esm[\\/][^\\/]+\.js$/
      })
    ]
  },
  optimization: {
    runtimeChunk: "single",
    splitChunks: {
      chunks: "all",
      cacheGroups: {
        // Changes only when React does, so it stays cached across app deploys.
        framework: {
          name: "framework",
          test: /[\\/]node_modules[\\/](react|react-dom|scheduler)[\\/]/,
          chunks: "all",
          priority: 40,
          enforce: true
        }
      }
    }
  },
  plugins: [new HtmlWebpackPlugin({ template: pIndexHtml }), createPublicFilesPlugin()]
};

/** Development: fast rebuilds, React Refresh, readable names, a cache that survives restarts. */
export const clientBuild = merge(clientCommon, {
  name: "clientBuild",
  mode: "development",
  devtool: "eval-cheap-module-source-map",
  cache: { type: "filesystem", buildDependencies: { config: pConfigFilesList } },
  output: { path: pClientBuild, filename: "scripts/[name].js", clean: true },
  module: { rules: [clientRuleSwc({ isDev: true }), clientRuleCss({ isDev: true })] },
  plugins: [
    new ReactRefreshPlugin(),
    ...createReleasePluginsList({ releaseId: DEVELOPMENT_RELEASE_ID })
  ]
});

/** Production: hashed names, minified, private maps, a budget that fails the build, compressed. */
export const clientDist = merge(clientCommon, {
  name: "clientDist",
  mode: "production",
  devtool: "hidden-source-map",
  output: {
    path: pClientDist,
    filename: `scripts/${HASHED_NAME}.js`,
    chunkFilename: `scripts/${HASHED_NAME}.js`,
    clean: true
  },
  module: { rules: [clientRuleSwc({ isDev: false }), clientRuleCss({ isDev: false })] },
  optimization: { minimizer: createMinimizersList() },
  performance: {
    hints: "error",
    maxEntrypointSize: ENTRY_BUDGET_BYTES,
    maxAssetSize: ENTRY_BUDGET_BYTES
  },
  plugins: [
    new MiniCssExtractPlugin({
      filename: `styles/${HASHED_NAME}.css`,
      chunkFilename: `styles/${HASHED_NAME}.css`
    }),
    ...createReleasePluginsList({ releaseId: RELEASE_ID }),
    ...createCompressionPluginsList()
  ]
});

/** The production build with timings per module, for `webpack --json` and an analyzer. */
export const clientDistProfile = merge(clientDist, {
  name: "clientDistProfile",
  profile: true,
  output: { path: `${pDist}/client-profile` }
});

// =================
// SERVER

/** The app's server for Node: bundled, unminified, no hashes, never published with the client. */
export const serverDist: Configuration = {
  name: "serverDist",
  mode: "production",
  target: "node",
  // Maps beside the bundle, read by `node --enable-source-maps`; the server folder is never served.
  devtool: "source-map",
  entry: { server: pServerEntry },
  output: {
    path: pServerDist,
    filename: "[name].mjs",
    module: true,
    chunkFormat: "module",
    clean: true
  },
  experiments: { outputModule: true },
  // express loads view engines by a computed require; the server renders no views.
  ignoreWarnings: [{ module: /[\\/]express[\\/]lib[\\/]view\.js$/ }],
  resolve: { extensions: [".ts", "..."] },
  module: { rules: [serverRuleSwc({ isDev: false })] },
  optimization: { minimize: false }
};

export default [clientBuild, clientDist, clientDistProfile, serverDist];
```

```ts
// webpack.config.dev.server.ts: the development build behind a hot-reloading server.
import type { Configuration } from "webpack";
import type { Configuration as DevServerConfiguration } from "webpack-dev-server";
import { merge } from "webpack-merge";

import { clientBuild } from "./webpack.config.ts";
import { pClientBuild } from "./webpack.paths.ts";

const devServer: DevServerConfiguration = {
  hot: true,
  port: 3000,
  historyApiFallback: { index: "/index.html" },
  static: { directory: pClientBuild },
  client: { overlay: true }
};

export default merge<Configuration>(clientBuild, {
  name: "clientDevServer",
  devServer,
  watchOptions: { ignored: ["**/node_modules/**", "**/dist/**", "**/build/**"] }
});
```

```jsonc
// package.json
{
  "scripts": {
    "dev": "webpack serve --config webpack.config.dev.server.ts",
    "build": "webpack --config-name clientDist --config-name serverDist",
    "build:profile": "webpack --config-name clientDistProfile --json > stats.json",
    "start": "node --enable-source-maps dist/server/server.mjs"
  }
}
```

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "target": "es2022",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "files": [
    "webpack.paths.ts",
    "webpack.parts.ts",
    "webpack.config.ts",
    "webpack.config.dev.server.ts",
    "server/static-files.ts",
    "server/index.ts"
  ]
}
```

- **swc transpiles and only strips types**, with targets from the package's browserslist
  ([§ Transpile and minify](transforms.md#transpile-and-minify)); development turns on React
  Refresh, whose runtime the plugin injects even without a dev server, so the development target
  runs alone.
- **SVG has two rules**: `?react` makes a component, anything else is a hashed file
  ([§ SVG assets](web-assets.md#svg-assets)).
- **Splitting stays default** but for one `framework` group ([§ Chunks](web-chunks.md#chunks)).
- **`performance.hints: "error"` fails the build** when the entry outgrows the budget: a cheap first
  gate before [§ Measuring](web-build-measurement.md#measuring).
- **`hidden-source-map`** emits maps without a link in the served files.
- **Compression runs once, brotli 11 and gzip 9**, over text assets above a kilobyte
  ([§ Compression](web-deployment.md#compression)).
- **The server builds as an ES module** (`output.module`, `experiments.outputModule`): in a
  `"type": "module"` package, a CommonJS bundle named `.js` fails at its first `require`.
  `import.meta.dirname` stays a run-time value, so the server finds `dist/client` beside its own
  folder. A dependency's known computed `require` (express's view loader) is silenced for that
  module alone with `ignoreWarnings`, never for every module with `exprContextCritical: false`.

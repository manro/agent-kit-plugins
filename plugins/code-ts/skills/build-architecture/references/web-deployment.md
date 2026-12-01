# Web serving and deployment

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [Serving and deploying](#serving-and-deploying)
  - [Compression](#compression)

## Serving and deploying

| What                                              | `Cache-Control`                                |
| ------------------------------------------------- | ---------------------------------------------- |
| A hashed public script, stylesheet, or media file | `public, max-age=31536000, immutable`          |
| The HTML                                          | `no-cache`, plus `private` when it is personal |
| A library folder, `vendor/<package>@<version>/`   | `public, max-age=31536000, immutable`          |
| `release.json`                                    | `no-cache`, like the HTML                      |
| Any other file with a stable public name          | A short `max-age`                              |

- A deploy uploads the new assets, then switches the HTML, and keeps earlier releases' assets as
  long as an open page may still ask for them, across several deploys.
- **Assets share one prefix across releases.** Content hashes keep every name unique, so a release
  adds its files beside the last one's. A prefix per release (`/deployments/<commit>/`) gives every
  file a new URL on each deploy, and a returning visitor downloads the unchanged framework and
  library chunks again.
- A precompressed `.br` or `.gz` file is served for the request's `Accept-Encoding`, honouring its
  weights, with `Content-Encoding` naming the encoding, the original `Content-Type`, and
  `Vary: Accept-Encoding`; the plain file goes to a client that takes neither, unless it also rules
  out `identity`, which gets a 406.
- The release step uploads the hidden source maps to the error tracker under the release id, then
  publishes from an allowlist that leaves maps out.
- **Assets on another origin load with CORS.** A script from another origin than the page, such as a
  CDN host, loads with `crossorigin` and is answered with `Access-Control-Allow-Origin`; without
  both, its errors reach the page as `Script error.`, with no message or stack. Vite adds the
  attribute to its tags; under webpack, `output.crossOriginLoading: "anonymous"` covers the chunks
  it loads, and the page template's own tags carry the attribute.

### Compression

- **What**: text assets (scripts, styles, HTML, SVG, JSON, Wasm, TTF and OTF fonts). Images, video,
  and WOFF2 are compressed already.
- **How**: brotli at quality 11 and gzip at level 9, once per build, for files above about a
  kilobyte, keeping a variant only when it is at most 80 % of the file; the original stays for a
  client that takes neither. Brotli 11 is slow to write and fast to read, which suits files written
  once and read by every visitor: on the React chunk it gives 39 KB against gzip's 45 KB, from 141
  KB. zstd waits until every target browser sends it, and brotli 11 is smaller still.
- **Where**: the webpack plugin
  ([§ webpack 5 production config](webpack-production.md#webpack-5-production-config)), or this
  release step over the output folder, under any bundler:

```js
// scripts/compress-assets.mjs: precompresses a build's text assets, for any bundler.
import fs from "node:fs/promises";
import path from "node:path";
import { promisify } from "node:util";
import zlib from "node:zlib";

const brotliCompress = promisify(zlib.brotliCompress);
const gzip = promisify(zlib.gzip);

// Text worth compressing; images, video, and woff2 are compressed already.
const COMPRESSIBLE_PATTERN = /\.(js|mjs|css|html|svg|json|wasm|txt|xml|ttf|otf)$/;
// Under about a kilobyte a response fits the same packets compressed or not.
const COMPRESS_MIN_BYTES = 1024;
// A variant that saves less than a fifth is not worth a second file.
const MAX_COMPRESSED_RATIO = 0.8;

const ENCODINGS_LIST = [
  {
    extension: ".br",
    compress: bytes =>
      brotliCompress(bytes, {
        params: {
          [zlib.constants.BROTLI_PARAM_QUALITY]: zlib.constants.BROTLI_MAX_QUALITY,
          [zlib.constants.BROTLI_PARAM_SIZE_HINT]: bytes.length
        }
      })
  },
  { extension: ".gz", compress: bytes => gzip(bytes, { level: zlib.constants.Z_BEST_COMPRESSION }) }
];

async function compressFile(filePath) {
  const bytes = await fs.readFile(filePath);

  if (bytes.length < COMPRESS_MIN_BYTES) {
    return [];
  }

  const writtenList = [];

  for (const { extension, compress } of ENCODINGS_LIST) {
    const compressedBytes = await compress(bytes);

    if (compressedBytes.length <= bytes.length * MAX_COMPRESSED_RATIO) {
      await fs.writeFile(`${filePath}${extension}`, compressedBytes);
      writtenList.push(`${path.basename(filePath)}${extension}`);
    }
  }

  return writtenList;
}

const distPath = path.resolve(process.argv[2] ?? "dist");
const filePathsList = (await fs.readdir(distPath, { recursive: true }))
  .filter(relativePath => COMPRESSIBLE_PATTERN.test(relativePath))
  .map(relativePath => path.join(distPath, relativePath));
const writtenList = (await Promise.all(filePathsList.map(compressFile))).flat();

process.stdout.write(`${writtenList.length} compressed files in ${distPath}\n`);
```

- **Served by the app server**, negotiation and caching come from the static middleware, and the
  cache header is set per file:

  ```ts
  // server/static-files.ts
  import expressStaticGzip from "express-static-gzip";

  // `<name>.<hash>.<ext>`: webpack's 8 hex characters or Vite's 8 base64url ones, in any folder.
  const HASHED_FILE_PATTERN = /\.[\w-]{8}\.[a-z0-9]+$/;
  // `vendor/<package>@<version>/`: a library's own files, whose URL changes with its version.
  const VERSIONED_FOLDER_PATTERN = /[\\/]vendor[\\/][^\\/]+@[^\\/]+[\\/]/;
  // A stable public name (an icon, the manifest) may change on any deploy: a day at most.
  const STABLE_FILE_MAX_AGE_S = 86400;
  // The page and the file that names the current release: checked on every request.
  const REVALIDATED_FILE_PATTERN = /(\.html|[\\/]release\.json)$/;

  /** Hashed or versioned files never change; the HTML and the release file are always checked. */
  function getCacheControl(filePath: string): string {
    if (HASHED_FILE_PATTERN.test(filePath) || VERSIONED_FOLDER_PATTERN.test(filePath)) {
      return "public, max-age=31536000, immutable";
    }

    return REVALIDATED_FILE_PATTERN.test(filePath)
      ? "no-cache"
      : `public, max-age=${STABLE_FILE_MAX_AGE_S}`;
  }

  /** Serves the build: brotli or gzip by the request, each file cached as its name allows. */
  function createStaticFiles(clientDistPath: string) {
    return expressStaticGzip(clientDistPath, {
      enableBrotli: true,
      orderPreference: ["br", "gz"],
      index: false,
      serveStatic: {
        setHeaders: (response, filePath) => {
          response.setHeader("Cache-Control", getCacheControl(filePath.replace(/\.(br|gz)$/, "")));
        }
      }
    });
  }

  export default { createStaticFiles };
  ```

  A middleware that sets one `Cache-Control` for every response before the static files wins:
  `serve-static` keeps a header already set, so its `maxAge` never applies, and a blanket
  `max-age=0, must-revalidate` makes every hashed script revalidate on every load.

- **Served from an object store and a CDN**, nothing negotiates by default. A `.br` and a `.gz`
  uploaded beside the original are separate objects the browser never asks for, unless the edge
  picks one by `Accept-Encoding` (a CDN function that rewrites the key and adds `Vary`). Without
  that, the CDN compresses on the fly within its limits (CloudFront compresses 1 KB to 10 MB), so a
  large Wasm module or an unminified bundle goes out uncompressed. Each variant is uploaded with the
  original's `Content-Type`, its `Content-Encoding`, and the hashed file's `Cache-Control`.

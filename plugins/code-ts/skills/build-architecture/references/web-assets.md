# Web assets

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Contents

- [Asset folders and public files](#asset-folders-and-public-files)
- [SVG assets](#svg-assets)

## Asset folders and public files

- **Every emitted file lands in its kind's folder, named by its content hash**: `scripts/`,
  `styles/`, `images/`, `fonts/`, `media/`, `wasm/`. One rule per kind, made from a map, sets
  `generator.filename`, and `output.assetModuleFilename` catches the rest (a file reached through
  `new URL("./x.bin", import.meta.url)`). A host then gives one kind its own headers in one line (a
  font fetched from another origin needs `Access-Control-Allow-Origin`), and a reader of the output
  sees what ships.
- **Asset rules are scoped by type, not by folder.** A rule limited to `include: [pAssets]` refuses
  the font a dependency's stylesheet names, and the build fails on it; the asset rules take every
  matching file, and the stylesheet rule reads `node_modules` too.
- **A file stays a file.** Every asset is `asset/resource`, and Vite's `assetsInlineLimit` is `0`: a
  data URL is a third larger in base64, is copied into every chunk that uses it, and is cached only
  with that chunk, while a separate file costs one request over HTTP/2.
- **Public files keep stable names at the site root.** The favicon set and the web manifest live in
  `public/`, copied as they are (`copy-webpack-plugin`, or Vite's `publicDir`), and the page links
  them. They get a short cache, never `immutable`, since a deploy may replace one under its name.
- **A favicon set, not one PNG**: `favicon.ico` at 32 px for the clients that only ask for
  `/favicon.ico`, an SVG icon that follows the colour scheme, `apple-touch-icon.png` at 180 px, and
  the manifest's 192 px and 512 px PNGs. `HtmlWebpackPlugin`'s `favicon` option emits one file, so a
  set goes through the public folder; one tool owns each file, since the option and a copy of the
  same file write it twice.

## SVG assets

```ts
// src/assets.d.ts
declare module "*.svg?react" {
  import type React from "react";

  const SvgComponent: React.FC<React.SVGProps<SVGSVGElement> & { title?: string }>;
  export default SvgComponent;
}

declare module "*.svg" {
  const url: string;
  export default url;
}
```

```tsx
// src/index.tsx
import "./app.css";

import { lazy, Suspense } from "react";
import { createRoot } from "react-dom/client";

import CheckIcon from "./assets/check.svg?react";
import illustrationUrl from "./assets/illustration.svg";

const ReportPage = lazy(() =>
  import("./ReportPage.tsx").then(module => ({ default: module.ReportPage }))
);

const App = () => (
  <main className="frame">
    <CheckIcon aria-hidden="true" />
    <img src={illustrationUrl} alt="" width={400} height={100} loading="lazy" />
    <Suspense fallback={<p role="status">Loading</p>}>
      <ReportPage />
    </Suspense>
  </main>
);

const rootElement = document.getElementById("root");

if (rootElement !== null) {
  createRoot(rootElement).render(<App />);
}
```

- **A plain import is a URL**, shown by `<img>`: the browser caches it, parses no script for it, and
  builds no React nodes from it. That is the default for illustrations, logos, and anything over a
  few kilobytes; `loading="lazy"` defers one below the fold.
- **`?react` makes a component** for a small icon that takes `currentColor`, a size, or a title from
  its parent. It ships inside the importing chunk; the query is the same under
  [webpack](webpack-production.md#webpack-parts) and [Vite](vite-production.md#vite-parts).
- **SVGO runs on every component, with `viewBox` kept**: the icon scales, and editor metadata and
  comments are dropped.
- **No lazy import per icon.** A 1–4 KB icon behind `lazy()` costs a request and a blank Suspense
  moment to save its own size. A large inline SVG that is not in the first view (an animated
  illustration) loads lazily; an icon set chosen by data, such as a picker, is one module that maps
  names to components, loaded lazily as one chunk:

  ```tsx
  // app/comp/category-icon/CategoryIcon.tsx
  import type React from "react";

  import BooksIcon from "#assets/icons/books.svg?react";
  import FoodIcon from "#assets/icons/food.svg?react";

  const ICONS_MAP = { books: BooksIcon, food: FoodIcon } as const;

  type Props = React.SVGProps<SVGSVGElement> & { iconName: keyof typeof ICONS_MAP };

  export const CategoryIcon: React.FC<Props> = ({ iconName, ...svgProps }) => {
    const Icon = ICONS_MAP[iconName];

    return <Icon {...svgProps} />;
  };

  CategoryIcon.displayName = "CategoryIcon";
  ```

- **An SVG named from CSS stays a file**: the component rule's `issuer` limits it to script imports,
  so `url(./icon.svg)` keeps working.

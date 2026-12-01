# Measuring web builds

Details for [Build Architecture](../SKILL.md).

Example order. [Bundlers](bundlers.md), [Paths](bundler-paths.md),
[Webpack production](webpack-production.md), [Vite production](vite-production.md),
[Assets](web-assets.md), [Transforms](transforms.md), [First load](web-first-load.md),
[Chunks](web-chunks.md), [Release watcher](web-release-watcher.md), [Workers](web-workers.md),
[Deployment](web-deployment.md), [Server rendering](server-rendering.md),
[Server dev loop](server-dev-loop.md), [Measurement](web-build-measurement.md).

## Measuring

A script reads what the build emitted (webpack's stats, or Vite's manifest and output folder) and
counts two sets, each file once and compressed as it is served: the shell's paint (the runtime, the
shell's script, its CSS) and the first ready view (those, the app's initial scripts and CSS, and the
first route's lazy files). webpack's `performance` hints check each entry's raw bytes alone, so they
miss what two entries share and what loads after the entry; set to the budget with `hints: "error"`,
they still fail a build cheaply before the script runs. A browser trace of a cold and a cached load
of the main routes adds when each set paints.

The same output answers which library put weight in the first load: `webpack --json` stats with
`webpack-bundle-analyzer` (compressed sizes), Rsdoctor, or `rollup-plugin-visualizer` under Vite.
Without stats, the initial scripts' source maps list each source file; summing `sourcesContent` by
package names the heavy ones, though before minifying it counts code the minifier would drop.

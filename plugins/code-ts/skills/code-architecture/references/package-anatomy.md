# TypeScript package layout

Details for [Code Architecture](../SKILL.md).

## Contents

- [Package anatomy](#package-anatomy)
- [Packages, namespaces, barrels](#packages-namespaces-barrels)

## Package anatomy

In the default layout, each folder under `src/apps/` and `src/libs/` is a private workspace package,
listed in the package manager's workspace list (`pnpm-workspace.yaml`, or `workspaces` in the root
`package.json` under npm, Yarn, and Bun) and consumed as TypeScript source through tsx. Apply the
checks for this layout where the repository adopts it. For an existing layout, use its package
boundaries and launch path. In a single-package repository the table describes the root package: its
`package.json` keeps its own name, and its scripts run the entries.

| Path                         | Lib                    | App            | Holds                                                                                                                                                                                                         |
| ---------------------------- | ---------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `package.json`               | ✅                     | ✅             | `name` `@<scope>/lib-<folder>` or `@<scope>/app-<folder>`, `private`, `type: module`, `exports: { ".": "./src/index.ts" }`, `imports: { "#<folder>/*": "./src/*" }`, `typecheck` and `test` scripts, own deps |
| `tsconfig.json`              | ✅                     | ✅             | `extends` one [environment base](#environment-tsconfigs); `include` `src/**/*.ts`, plus `test/**/*.ts` when tests exist                                                                                       |
| `README.md`                  | ✅                     | ✅             | Per [§ README contract](../SKILL.md#readme-contract)                                                                                                                                                          |
| `src/index.ts`               | Barrel and type root   | Type root only | Per [§ Packages, namespaces, barrels](#packages-namespaces-barrels)                                                                                                                                           |
| `src/app.ts`                 | —                      | ✅             | The private barrel, grouped by folder                                                                                                                                                                         |
| `src/cli.run.ts`             | —                      | ✅             | The entry: passes `process` as the CLI lib's runner's argv source with the command list and sets `process.exitCode` from its result                                                                           |
| `bin/run.sh`                 | When it has an entry   | ✅             | Executable; `run.sh <entry> [args…]` runs `src/<entry>.run.ts` through tsx. The same bytes in every package                                                                                                   |
| `src/cli/commands/`          | —                      | ✅             | One command interface implementation per `<name>.command.ts`                                                                                                                                                  |
| `src/cli-interactive.run.ts` | —                      | When needed    | A menu entry over the same pipeline, run as the root script `app:<folder>:interactive`; its modules in `src/cli/interactive/`                                                                                 |
| `src/base/`                  | When needed            | When needed    | The [base layer](../SKILL.md#layers): building blocks no concept owns, shared interfaces, generic classes, and concept-free adapters (a cache, an Observer, a process runner)                                 |
| `src/base/utils/`            | When needed            | When needed    | Stateless functions that import nothing from `core/`, one topic per file (`units.ts`, `time-formatter.ts`); no classes                                                                                        |
| `src/core/<concept>/utils/`  | When needed            | When needed    | Stateless functions over that concept's data, one topic per file (`catalog-entries.ts`); no classes                                                                                                           |
| `src/config/`                | When needed            | When needed    | Runtime configuration and static inputs the package ships (paths, prompt files, its env and paths services), beside the [base layer](../SKILL.md#layers)                                                      |
| `src/core/<concept>/`        | ✅                     | ✅             | The [core layer](../SKILL.md#layers): one folder per concept (`core/deck/`, `core/verify/`), adapters beside the domain code they serve                                                                       |
| `test/`                      | When it has pure logic | ✅             | node:test suites mirroring `src/`, per `code-unit-tests-architecture`                                                                                                                                         |
| `docs/`                      | —                      | When needed    | An input contract too large for the README (`deck-format.md`)                                                                                                                                                 |

- **Code lives in `src/`, tests in `test/`, the launcher in `bin/run.sh`.** Nothing else sits at the
  package root; the checks fail on an entry outside the table.
- **Dependencies live where they are imported.** A dependency on a workspace package takes the
  manager's local form: `workspace:*` under pnpm, Yarn, and Bun, a version range under npm. pnpm's
  non-hoisted `node_modules` and Yarn Plug'n'Play turn an undeclared dependency into an error; a
  hoisted `node_modules` (npm, Yarn's `node-modules` linker) resolves it until the package moves, so
  review checks the declarations there. The root keeps the tooling (ESLint, Prettier, TypeScript,
  tsx) and preview CLIs; under Plug'n'Play, a package also declares each tool its own scripts run.
- **Pin what changes output.** A dependency whose version changes rendered output (mermaid-cli,
  marp-cli) is pinned exactly. After a lockfile change that moves it or a library it loads,
  re-render and recheck.
- **A package's `src/` is scoped by layer**, per [§ Layers](../SKILL.md#layers). Beside its entry
  files an app holds only `cli/` (the entry layer: `commands/`, `interactive/`), `config/`, `core/`
  (domain code, one folder per concept), and `base/` (what several concepts build on); a React web
  app holds `app/` and `skeleton/` in place of `cli/` (`react-architecture` § Web app); an Electron
  app holds one folder per process, and its main holds `shell/` in place of `cli/`
  (`electron-architecture` § Layout); a lib holds `config/`, `core/`, and `base/` beside its
  `index.ts`; the checks fail on anything else. Folders that share a prefix nest under it
  (`cli/commands/`, never `cli-commands/`); a hyphen only names one concept (`capture-builder/`). A
  `core/` of more than about eight concepts groups them into sub-scopes by stage, beside
  `composer/`: report-builder's `core/input/`, `core/output/`, `core/quality/`.
- **A role suffix names what a module is, from a closed set**, after the kebab-case stem
  `code-standards` § Names gives every file. `<name>.run.ts` is an entry Node runs, and only it
  reads argv and the working folder and sets the exit code, handing the first two down; nothing
  imports it. The environment and the streams have their own owners: the env lib reads
  `process.env`, a server log lib writes stdout and stderr, and an adapter reads stdin.
  `<name>.adapter.ts` imports a process or native library; `<name>.service.ts` holds a Service class
  (in its lib's `core/`) or the package's one instance of one (`config/env.service.ts`,
  `config/paths.service.ts`); `<name>.command.ts` is one command interface implementation and is all
  `cli/commands/` holds; `<name>.config.ts` holds configuration values in `config/`
  (`runtime.config.ts`); `<name>.error.ts` holds one typed error class, `<Name>Error`
  (`env.error.ts` holds `EnvError`, `cli-usage.error.ts` holds `CliUsageError`). The barrel key
  keeps the role except for an adapter's (`envService`, `buildCommand`, `runtimeConfig`, `EnvError`,
  but `archiveBundleSource`); `<name>.test.ts` and `types.ts` complete the set, and the checks fail
  on any other suffix or a misplaced one.
- **A type lives with its source.** A module declares the types it defines in its own
  `declare module` block, in its folder's namespace: a class's `INSTANCE`, a function's options and
  result, a command's report, a config's shape. A folder's `types.ts` holds only the vocabulary no
  single module defines: the role interfaces its adapters implement, with the types their signatures
  use, and the values several concepts pass between them. A `types.ts` left empty is deleted.
- **A module with no runtime value is `types.ts`.** It holds only its folder's `declare module`
  block (`core/quality/verify/types.ts`); the checks fail on any other module without a default
  export.
- **Utils sit at the level of what they know**, one topic per file, stateless, no classes.
  `base/utils/` takes functions that import nothing from `core/`: unit conversions, clock and stamp
  formatting, hashing, guards, math, and tokenizers over plain values (argv to a flag map). A
  function over one concept's data goes in that concept's `utils/`
  (`core/catalog/utils/catalog-entries.ts`). A class module holds its class and constants and no
  free functions: a helper that needs no state is a util, and one that needs the instance's state is
  a `#private` method. A module whose functions are the concept's own job, such as the deck parser,
  stays a concept module named for its role. A util two packages need moves to a lib.
- **Folders name concepts** (`deck/`, `layout/`, `verify/`), never build output. `build/` and
  `dist/` collide with ignore patterns: an unanchored `build/` hides every folder of that name from
  git and lint. Composition lives in `core/composer/`.
- **In this layout, an app runs as its root script**: `pnpm app:<app> <command>`, or
  `npm run app:<app> -- <command>`, since npm passes arguments on only after `--`. The script is
  named `app:<app>` or `app:<app>:<variant>`; the checks check this. For example,
  `"app:<app>": "src/apps/<app>/bin/run.sh cli"`, and `"app:<app>:interactive"` with
  `cli-interactive`. `bin/run.sh` is committed in each package and says how its entries run
  (`exec node --import tsx src/<entry>.run.ts`); a TypeScript entry carries no shebang. Every copy
  holds the same bytes, which the checks enforce, so a change to one is made to all. The launch
  depends on no install-time link: no `bin` field, nothing in `node_modules/.bin`, so a clone runs
  the same commands as this checkout once its dependencies are installed. It passes argv, the exit
  code, and both output channels through unchanged. Relative argv paths resolve against the repo
  root, where the package manager runs root scripts, wherever the command is typed.
- **A package owns the scripts over its own folder; the root only fans them out.** A root script
  reaches a package only through its `bin/run.sh`, never into its files. It runs `typecheck`,
  `test`, and `build:clear` (in parallel when packages build) through the manager's run over every
  workspace package, such as `pnpm -r` or `npm run <script> --workspaces`, never by globbing package
  folders. A package that builds names its output in its own `build:clear`. An app is not run
  through a per-package run (`pnpm --filter`, `npm run --workspace`, `yarn workspace`): it runs in
  the package folder, breaking relative argv paths, and pnpm's filtered run is recursive, so it also
  turns every failing exit into `1` (losing the CLI's `2`) and adds an error box on stderr.

### Environment tsconfigs

Each package's `tsconfig.json` extends one environment base: `universal` (the ES library only),
`server` (adds Node types), or `client` (adds the DOM). A package that runs in both places stays
`universal`, so a stray `process` or `document` fails typecheck; its suites typecheck through a
project of their own, per `code-unit-tests-architecture` § Typecheck. The root `typecheck` script
checks the root and every package.

## Packages, namespaces, barrels

A package exposes two names and nothing else:

- **Runtime barrel** — one UPPERCASE object in the package's `index.ts` (`ZIP`) that maps each
  module by name, with no spreads. A class module default-exports the class, keyed by it
  (`ZIP.ZipArchiveRW`); a module of one ready instance or constant exports that value, keyed by it
  (`ZIP.zipExporter`, `ZIP.toolPath`). Any other module — functions, with or without constants —
  default-exports an object of them, even of one, keyed by module name
  (`RB.core.input.deck.noteTimingParser.noteSeconds`, `ZIP.xmlText.escapeXml`): the key names the
  file, and a second function joins without moving a call site. The checks fail on a
  default-exported function. No class or function is exported by name. Keys in a barrel and in a
  default-export object run in three groups, each alphabetical: PascalCase classes, camelCase
  functions, instances, and folders, then UPPER_SNAKE constants
  (`{ ShapeReader, parseShape, MAX_SIZE }`); the checks check the order.
- **A barrel ends in `as const`**, so every key, nested folders included, is read-only to the type
  checker and nothing can swap a module out of it. It is never `Object.freeze`d: no code writes to a
  barrel at run time, the callers are typechecked, and a freeze stops at the top level while the
  classes and function objects it hands out stay open.
- **PascalCase constructs, camelCase is ready.** A module that exports a class is keyed by the class
  (`RB.verify.PdfFontReader`); one that exports a ready instance is keyed camelCase by it
  (`ZIP.zipExporter.convert`). A class that would hold only static members is exported as one
  instance instead, its public members delegating to private statics (`ZIP.zipTool.isAvailable`).
  The key spells the kebab-case file stem in camelCase, with a capital first letter for a class
  (`work-dir-rw.ts` is `RB.base.WorkDirRW`), and the checks fail on a mismatch. An app keeps its
  barrel private in `app.ts`, nested exactly like its folders: one camelCase key per folder from
  `src/` (`RB.cli.interactive.InteractiveSession`, `RB.core.output.render.RendererChain`,
  `RB.base.utils.timeFormatter.formatClock`), so a key says where the code lives and which layer it
  belongs to. Its `index.ts` holds only the type root. A lib's barrel is public, so it stays flat
  (`LOG.Logger`, never `LOG.core.logger.Logger`): a lib reorganizes its folders without moving a
  call site.
- **Type root** — an empty PascalCase namespace in `index.ts` (`export namespace Zip {}`). Each
  module adds its types with `declare module "<package>" { namespace Zip.Feature { … } }`; a class's
  type is `Zip.ZipArchiveRW.INSTANCE`, declared as
  `namespace ZipArchiveRW { type INSTANCE = ZipArchiveRW; }`. An app's namespaces follow the same
  folder path in PascalCase (`Rb.Core.Input.Deck`, `Rb.Cli.Interactive`, `Rb.Core.Composer`). A
  lib's type root is public like its barrel, so it never names a folder: a type sits at the root
  (`Log.Sink`) or under its module's name (`Cli.ProcessIo.IoFlags`), never `Cli.Core.Io`, and a move
  inside the lib changes no consumer. Consumers write `import { ZIP, type Zip } from "<package>"`,
  and the inline `type` erases the root. A module that only declares types, with no other import or
  export, is a script, where `declare module` declares a new module instead of adding to the root:
  it ends with `export {};`. A namespace member exists only in a program that contains its declaring
  file, so each tsconfig includes the folders that declare what it reads.
- **Module scope never reads the barrel.** A module and its barrel import each other, so a top-level
  read (a constant, a static field, an `extends`) runs before the barrel exists and throws
  `Cannot access … before initialization`. Read it inside functions and methods; the `barrelLoad`
  test catches a regression.
- **Lint the shape** — named exports only in barrel files, no spreads or renamed keys in a barrel, a
  barrel object without `as const`, no types exported from a barrel, no deep cross-package imports,
  no own-package self-import by name, and `consistent-type-imports` with inline type imports.

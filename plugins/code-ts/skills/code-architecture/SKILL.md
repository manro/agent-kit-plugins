---
name: code-architecture
description: >-
  Architecture standard for TypeScript apps, libraries, and skill and repository scripts: package
  boundaries, layers, composition roots, scripted pipelines, and validation. Use when creating,
  moving, or reviewing packages or scripts, or adding dependencies.
---

# Code Architecture

How TypeScript packages and skill scripts are built. The consuming repository names its scope, its
libs ([§ Lib roles](#lib-roles)), and its checks in its own wrapper skill or AGENTS.md. Examples use
`report-builder` (`RB` / `Rb`) and `@<scope>/lib-zip` (`ZIP` / `Zip`).

**The consuming repository owns its layout and toolchain.** Read its wrapper skill or `AGENTS.md`,
then check the existing packages and CI for package names, workspace layout, package manager,
TypeScript runtime, and launch commands. Preserve those choices in an existing project, and read
each rule through the repository's shape ([§ Repository shapes](#repository-shapes)). Use the
package layout below as the default where the project has no established choice. Its rules hold
under any package manager; its commands are spelled for pnpm and tsx, and a repository on npm, Yarn,
or Bun runs the same scripts through its own manager. Ask when a real conflict would change existing
package boundaries or entry points. `code-standards` decides the shape of code inside a module; this
skill decides where code lives, which package owns it, and how packages connect.

## When to use

**MUST** apply when creating, moving, renaming, or splitting a module, folder, or package of the
repository (in the default layout, under `src/apps/` or `src/libs/`) or of a skill's `scripts/`;
adding or moving a dependency; deciding whether code belongs in a skill script, an app, or a lib;
turning a shell script that grew past a few commands into a script package; and reviewing any change
in those locations.

## Scope

- Each package's code and tests: `src/apps/**` and `src/libs/**` in the default layout, the
  repository's own package folders, or the root `src/` of a single-package repository
- The code and tests owned by a skill's `scripts/`
- The workspace manifest, environment tsconfig bases, and the lint config's package overrides

## Repository shapes

The rules spell paths in the default layout. Read them through the shape the repository already has:

| Shape                                                                 | App                                                                                    | Lib, or a role lib                                                                    | Not used                                                                                                                       |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| One package at the root (`package.json`, `src/`, `test/`)             | The root package, its `src/` per the app rows of [§ Package anatomy](#package-anatomy) | A folder of its base layer (`src/base/log/`), reached through the package's own alias | `src/apps/`, `src/libs/`, the workspace list, the root fan-out, `bin/run.sh`, and `app:<folder>`: root scripts run the entries |
| A workspace in the default layout                                     | `src/apps/<app>/`                                                                      | `src/libs/<lib>/`                                                                     | —                                                                                                                              |
| A workspace in its own layout (`apps/` and `packages/`, `packages/*`) | Its app folder                                                                         | Its library folder                                                                    | The default folder names and the `lib-` and `app-` name prefixes                                                               |

- **The shape stands.** New code follows the repository's shape; a single-package repository gets no
  `src/apps/`, `src/libs/`, or workspace to fit these rules. When a change needs a second package (a
  second app, a lib two packages share), propose the split to the user before making it.
- **An existing package keeps its name.** A package, folder, or module the repository already has
  keeps its name, place, and exports, even where it breaks the default prefixes or fills a role
  under its own names ([§ Lib roles](#lib-roles)). The naming rules here and in `code-standards`
  name new code; renaming existing code is a migration the user asks for, never a side effect of
  another change.
- **The rules inside a package hold in every shape**: layers, barrels, role suffixes, and tests.
  Where an existing package settled one of them its own way, follow the package and name the
  difference in the review instead of converting it.

## Where code lives

| Code                                                                    | Home                      |
| ----------------------------------------------------------------------- | ------------------------- |
| Workflow, judgement, review steps, user-edit protocol, delegation       | The skill's `SKILL.md`    |
| Inputs for one use: profiles, starter files, brand rules                | The skill's `assets/`     |
| Tooling owned and run by one skill                                      | The skill's `scripts/`    |
| An engine with an independent workflow or an input contract to document | An app, `src/apps/<app>/` |
| Code two packages use                                                   | A lib, `src/libs/<lib>/`  |

The homes name the default layout; [§ Repository shapes](#repository-shapes) maps them to others.

- **One home per domain.** A domain is one area of knowledge the code relies on: an operating
  system, an external service, a file format, a tool, a workflow. Everything that belongs to it —
  its entities and types, the abstractions over it, its constants and paths, its configuration, and
  the adapters that reach it — lives in one home: the package that owns the domain, or one folder
  inside a package while only that package needs it. Every other place imports from that home. A
  second copy, even one line or one literal, is a defect: copies drift, and a reader cannot tell
  which one is right. A consumer keeps only what is its own — which part of the domain it uses and
  why — and asks the home for the rest. When a second package needs a domain that lives inside one
  package, the domain moves to a lib; it is never copied. The bullets below apply this rule; the
  lint and the checks enforce the parts they can.
- **An app is generic.** Every specific — template, profile, content, output path — arrives on argv
  or in a file named on argv. Nothing defaults to one template: report-builder requires
  `--profile <path>`, so a second template needs a profile, not code.
- **The skill calls the app through its documented entry point.** It does not import `src/`. The
  app's README and `docs/` own the engine facts (commands, input contract, engine notes) and
  `SKILL.md` links them instead of restating them. A behaviour change goes into the app, where every
  caller gets it.
- **A lib waits for its second consumer.** Code generic in shape but used by one package stays in
  that package until a second package needs it.
- **An operating system's layout lives in its platform lib.** Where the system installs
  applications, where it keeps per-user data, caches, and sandboxed app storage, and where its
  package managers put tools are facts of the platform, not of the package that needs them. The
  platform's lib exposes them as named paths built from what the caller passes in (a home folder, an
  application or bundle name); a package passes its own specifics and never spells a platform
  location itself, so supporting another system, or a new install location, changes one lib. The
  lint rejects platform locations outside the platform's lib and tests.

## Skill script packages

A one-file helper can stay directly in the skill's `scripts/`. For a skill-owned package, use
`scripts/package.json` as the package boundary, `scripts/src/` for implementation, and
`scripts/test/` for suites that mirror it, and `scripts/README.md` per
[§ README contract](#readme-contract). Keep the manifest, source, and tests inside the same package
so local imports resolve in each. `SKILL.md` tells the agent how to run the scripts; the README
tells the people who change them how they work, and neither restates the other. Preserve an existing
package boundary when splitting modules or moving tests, unless the task or repository's conventions
call for changing it.

Use `*.run.ts` for TypeScript entry points. Follow the repository's layout for their placement and
its supported runtime for launching them. When moving an entry point, update its callers and verify
the normal launch path.

## Scripted pipelines

A repository's own runs (its checks, a release build, smoke tests of what it ships, a setup) start
as a few shell lines and grow. Shell stays right while a person reads it at a glance; past that, no
one can say what a run does or in what order.

- **A shell script stays a few commands in a row**: clear a folder, copy a tree, call the build.
  Once it holds named steps, branches, loops over files it finds, temporary fixtures, assertions, or
  values read out of JSON, it becomes a script package laid out like an app
  ([§ Package anatomy](#package-anatomy)), with suites.
- **One plan module lists the whole run**: each part and its steps in order, each step one command
  or one call under a title a person reads (`names in scripts/validate-marketplace`). That file
  alone says what the run does; nothing else adds, reorders, or drops a step, and what the plan
  reads from the checkout (the paths a pattern matches, the release version) reaches it as values.
- **One runner runs every step**: it prints the step's title and command before it starts, shows the
  command's own output as it comes, then how the step ended and how long it took. It stops at the
  first failure and ends with each part's time. A step that cannot run here, such as a tool CI
  lacks, is listed as skipped with its reason, never dropped in silence.
- **Parts and shards are chosen by flag** (`--part test:2/3`), so a CI job per part
  (`ci-github-actions` § Parallel checks), a developer rerunning one part, and the pre-commit hook
  all call the same script.
- **Its suites run the plan, the choice of parts, and the runner over fakes**; the repository's own
  run of the script is the real run of its adapters.

## Dependency direction

```mermaid
flowchart LR
  skill["skill"] -->|"documented command"| app["@<scope>/app-<folder>"]
  app --> lib["@<scope>/lib-<folder>"]
  lib --> other["@<scope>/lib-<folder>"]
```

- Nothing under `src/` imports the skill tree.
- A lib never imports an app. An app never imports another app; code both need moves into a lib.
- A lib may depend on another lib (the PDF lib on the platform lib); the graph stays acyclic.
- A package reaches another only through its barrel, `@<scope>/lib-<folder>` or
  `@<scope>/app-<folder>`. `exports` lists only `.`, so a deep path does not resolve.
- A package reaches its own modules through its `#<folder>/*` alias
  (`#zip/zip-archive-rw.adapter.ts`, `#zip/index.ts`), never by its own package name, and never by
  `./` or `../`. Import the `.ts` file, not NodeNext's `.js` name. The alias needs a name after `#`:
  Node 22 rejects `#/…`.
- Only a `<name>.adapter.ts` file imports a process or native library (`node:child_process`, resvg,
  Prism, puppeteer, mermaid-cli) or the API of the host the app runs inside (an editor's, a desktop
  shell's, a browser's extension API); the rest of the code calls the adapter. An Electron main
  process keeps its host calls in its `shell/` entry layer instead (`electron-architecture` §
  Layout). An app with several tools to run keeps one process runner in `base/`
  (`RB.base.ProcessRunner`), and each tool's wrapper takes it as a collaborator, so its arguments
  and parsing test without a process. An OS facility two apps use (`osascript`, `textutil`, `zip`,
  Office export) is a lib adapter.
- A process takes its inputs as an argv array through `execFile`, never interpolated into a shell
  command or script text, so a path with quotes or spaces cannot break out.
- **The host is an outside system.** In an app that runs inside a framework's process, the code that
  does the app's work imports neither the framework nor its types. Each need of the host (windows,
  dialogs, notifications, storage paths, its message bus) is a port in the concept's `types.ts` that
  a host adapter implements; an adapter with no other use for the host gets the host's functions
  passed in by the composition root (the host's `fetch` as its `Fetch` port). The work then tests on
  fakes, with no host running.
- **Errors are translated where they are understood.** The adapter that runs requests gives every
  call a timeout and turns a network failure into its unreachable error; the API client over it
  turns an error status into its API error, carrying the server's own message (and surviving a
  proxy's HTML error page); the same client maps the statuses that mean something to its callers
  into their outcomes or errors (409 "already running" → busy), per `code-standards` § Outcomes and
  faults. Nothing above the client reads a status code or a transport error.

ESLint enforces the import rules. The overrides for `src/apps/**/*.adapter.ts` and
`src/libs/**/*.adapter.ts` are the allowlist, so a new adapter needs only its suffix.

## Lib roles

The rules here, in `code-standards`, and in `code-unit-tests-architecture` lean on a few libs by
role. The repository's wrapper skill names the package that fills each role it has, and maps its own
spellings to the names below, except where a checker takes a name as a flag (`--event-base`). A role
used by one package stays inside it until a second needs it
([§ Where code lives](#where-code-lives)); a role nothing needs gets no package.

**A role the repository already fills keeps its own names.** Its logger, configuration loader, or
command-line framework, as a package or as a module, keeps its package name, file names, and
exports; the wrapper skill maps them to the role names, and the rules read the role names as that
mapping. Add only a part the rules need and it lacks (a silent logger, a memory sink), inside it and
in its own naming. Never replace it with the reference below or wrap it to rename it.

| Role           | Owns                                                                     | The rules use                                                                                   |
| -------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Env lib        | Reading `process.env`; no other module reads it                          | `EnvService` over typed declarations: `values`, `read(source)`                                  |
| Paths lib      | Paths under a root found by a marker file, never by `..`                 | `PathsService`: `getPath(name)`                                                                 |
| Log lib        | Diagnostics apart from results, secret redaction; `universal`            | A logger interface and its silent form, a sink, an `Output`, memory sink and output             |
| Server log lib | Writing logs and outputs to the process streams                          | A stream sink, log options from flags and variables, stdout and stderr outputs                  |
| CLI lib        | Argv parsing, command dispatch, exit codes                               | The runner, `Command`, `CliUsageError`, `io` (`output`, `errorOutput`, `logger`), a memory `io` |
| Event lib      | Typed publish-subscribe                                                  | `EventerBase<Listeners>`, `Listenable<Listeners>`; the only `abstract` and `protected`          |
| Platform lib   | Where the system installs applications and keeps data, caches, and tools | Named paths built from what the caller passes in                                                |

**Start a missing role lib from its reference.** This skill ships a working lib with its suites for
each role but the platform lib: `references/libs/env/`, `references/libs/paths/`,
`references/libs/log/`, `references/libs/log-server/`, `references/libs/cli/`, and
`references/libs/eventer/`. Its README states the contract. In a workspace, copy the folder into the
repository's libs folder, then name the package the way the repository names its libs, point its
`tsconfig.json` at the repository's environment base
([§ Environment tsconfigs](#environment-tsconfigs)), rename its imports of the other role libs,
spell their dependencies the way the package manager links a workspace package
([§ Package anatomy](#package-anatomy)), and install with that manager. In a single-package
repository, copy only its `src/` modules into a folder of the package's base layer, add them to the
package's barrel in place of the lib's own, and move its `#<lib>/` imports and `declare module`
blocks to the package's alias and type root. Its own layer folders come along inside that base
folder (`base/log/core/logger/`): the layer lint reads a path from the alias, so they stay base
code.

## Layers

A package is built bottom-up in three layers, and a module imports only from its own layer or the
ones below it:

1. **Base** (`base/`, and `config/` beside it) — what knows none of the package's concepts. `base/`
   holds stateless functions in `base/utils/`, generic classes (a cache, an Observer), an adapter no
   concept owns (a process runner), and the errors they throw. `config/` holds the package's
   settings and static inputs; every layer may read it, and it imports nothing above it.
2. **Core** (`core/<concept>/`) — the package's concepts: their types and interfaces in the folder's
   `types.ts`, the rules, the classes that hold them, their typed errors, and the adapters and
   strategies that implement the concept's interfaces, beside the code they serve. An adapter that
   implements a concept's interface lives with that concept, never in `base/`.
3. **Implementation** — what wires and runs the core: the composition root and use cases in
   `core/composer/`, and the entry layer (`cli/` and the `*.run.ts` entries in an app; in a lib, the
   ready instances its barrel hands out). No concept imports it.

```mermaid
flowchart TB
  impl["implementation (core/composer/, cli/, *.run.ts)"] -->|imports| core["concepts (types, rules, their adapters)"]
  core -->|imports| base["base/ and config/"]
```

- **Decompose before writing.** For a new package, or a module that grew a second job, name what is
  base (it knows none of the package's concepts), what is core (a concept and its contract), and
  what wires them, then give each its folder. A module that mixes layers splits along them: a
  command-line module holding an argv tokenizer, a flag reader with its usage error, and the run
  loop that dispatches commands becomes `base/utils/argv-parser.ts`, `core/` for the reader and the
  error, and the runner on top.
- **The lint region fails an import from a higher layer**, through the `#<folder>/` alias or a `../`
  path: `base/` or `config/` importing `core/` or `cli/`, a concept importing `core/composer/` or
  `cli/`, and `core/composer/` importing `cli/`. A barrel the module imports is not followed, so a
  module reaches only its own layer and the ones below through it.
- **The same split holds between packages.** Contracts and environment-free logic live in a
  `universal` lib; the implementation for one environment or tool lives in a lib or app on top of it
  (a log lib of loggers and sink interfaces, a server log lib of the sinks that write to a process),
  never the reverse.
- **Every package has the same layers, from its first module.** A lib uses the layer folders an app
  does: `config/`, `base/`, and `core/<concept>/`, with ready instances that only wire concepts in
  `core/composer/`; `src/` holds nothing but `index.ts` and those folders, and an empty layer has no
  folder. A one-module lib still puts its module in a concept folder, so a lib that grows adds
  modules and never moves the ones it has.

## Package anatomy

When adding a module or a dependency to a TypeScript package, or laying one out or reviewing it,
read [`references/package-anatomy.md`](references/package-anatomy.md#package-anatomy).

### Environment tsconfigs

When choosing a TypeScript configuration for a package, read
[`references/package-anatomy.md`](references/package-anatomy.md#environment-tsconfigs).

## Packages, namespaces, barrels

When defining a package's barrel, exports, or type namespaces, read
[`references/package-anatomy.md`](references/package-anatomy.md#packages-namespaces-barrels).

## Inside an app

When wiring an app, adding an entry or a command to it, or defining its startup and shutdown, read
[`references/app-lifecycle.md`](references/app-lifecycle.md#inside-an-app).

### CLI contract

When adding or changing a command, its arguments, output, or exit status, read
[`references/app-lifecycle.md`](references/app-lifecycle.md#cli-contract).

### Inputs and expensive steps

When a package reads input files, the environment, its own paths, outside data, or a credential, or
plans expensive work, read
[`references/app-lifecycle.md`](references/app-lifecycle.md#inputs-and-expensive-steps).

## Contracts between processes

When defining messages across process boundaries, load `runtime-architecture` § Contracts between
processes.

## State with one owner

When deciding which process or component owns shared state, load `runtime-architecture` § State with
one owner.

## State that outlives a run

When designing state that persists between runs, load `runtime-architecture` § State that outlives a
run.

## Cancellable work

When work can be superseded or stopped (a newer request, a closed view, shutdown), load
`runtime-architecture` § Cancellable work.

## Work off the main thread

When deciding whether work leaves the main thread, or changing a worker, load `runtime-architecture`
§ Work off the main thread.

## Regression gates

- **Unit tests** follow `code-unit-tests-architecture`: what gets a suite, `test/` mirroring `src/`,
  fakes for adapters, and the `barrelLoad` guard. This section covers the gates above them.
- **Output is deterministic**, so bytes can be compared: ids follow call order (shape ids follow
  drawing order), written JSON has sorted keys, and volatile ids are masked when comparing (`w14`
  paragraph ids).
- **A move or refactor is gated on byte equality.** Before the first change, capture a baseline in a
  scratch folder outside the tree: a sha256 per package part, since zip container bytes vary between
  runs, plus the stdout of every command. Re-capture after each phase and diff; only differences the
  plan names in advance may appear.
- **A rename is checked past the type system.** Keys in untyped literals, spreads, JSON written or
  read, CLI flags, and caches rename silently; give such literals their type, keep external keys
  behind an `@external` type, and bump a cache's format version. A language-service rename of
  `#name` can drop the `#`: grep for it after.
- **A guard is proven by breaking it.** A new lint rule, type check, or repository check lands with
  a violation planted to see it fire, removed before the commit, and a boundary added to the code
  gets its rule in the same change. `@ts-expect-error` hides every error on its line, a missing
  import included, so prove such a line by making the misuse valid and seeing "Unused
  '@ts-expect-error' directive".
- **A lint rule explains itself.** A boundary between layers or processes is a lint rule, not a
  review note. Every restriction's message says what to do instead ("Import through the package's
  `#<folder>/*` alias, never a relative path"), and a comment above the rule says why it exists. An
  override replaces a rule's options rather than merging them, so a pattern every folder needs is
  repeated in each override, with a comment saying so.
- Run the repository's typecheck, lint, and package anatomy checks.

## README contract

A README is written for people: someone who has not seen the package learns what it is for, how its
parts fit, and how it is checked, in plain words. A diagram helps them more than a list does when
the parts depend on each other or data moves through steps: add one simple Mermaid diagram, a few
nodes, of the dependencies or the flow; a package a table explains needs none. This contract decides
when a README draws; `visual-explain`, where it is installed, says how to write and draw.

- **Lib** — `# @<scope>/lib-<folder>`, then one paragraph on what it gives the apps; a table of
  barrel keys and what each holds; a short usage snippet; who uses it, what it depends on, and
  platform limits.
- **App** — `# <folder>`, then what it builds and what comes from argv; `## Commands` with the
  command table and exit codes; sections for the input contract and engine behaviour; `## Structure`
  with the barrel, the folder table, and the libs it shares; `## Engine notes` for the gotchas;
  `## Tests`, with what the suites cover and the real runs that check the adapters.
- **Skill script package** — `# <package name>`, then one paragraph on what the scripts do and a
  link to `../SKILL.md` for how they run (commands, flags, and exit codes stay there);
  `## Structure` with the entries, the barrel, the folder table, and the libs it uses; `## Tests`,
  with what the suites cover and the real runs that check the adapters.
- An app that runs as several processes, or whose state moves between parts, shows both in
  `## Structure` as Mermaid diagrams: one of its parts and what each depends on, one of how data
  flows from a request to the screen.

## Adding a package

1. Follow the existing workspace's package and toolchain conventions. In the default layout, create
   `src/apps/<folder>/` or `src/libs/<folder>/` with the files in
   [§ Package anatomy](#package-anatomy) and run the package manager's install to link it. In a
   single-package repository, a second package changes the repository's shape: ask first
   ([§ Repository shapes](#repository-shapes)).
2. In the lint config, add a per-package override for `src/<apps|libs>/<folder>/**/*.ts` whose
   `@typescript-eslint/no-restricted-imports` bans its own name (`@<scope>/lib-<folder>` or
   `@<scope>/app-<folder>`); an app's also bans every other app package. Repeat the `src/**/*.ts`
   pattern group in it: an override replaces a rule's options rather than merging them. Name each
   adapter `<name>.adapter.ts`.
3. Follow the project's app launcher convention. In the default layout, copy an app's `bin/run.sh`
   with its executable bit and add the `app:<folder>` root script. Add the package's test command
   when it has tests.
4. Add the package's row and graph edges to the repository's architecture doc.
5. Link the README from the owning skill and name the real entry point in its router row, if any.
6. Run the repository's format, lint, typecheck, test, and package anatomy checks.

## Review checklist

- The code sits at the right level: workflow in the skill, the engine in an app, shared code in a
  lib that has two consumers.
- No import crosses a boundary, and no process or native import sits outside a named adapter.
- Each module sits in one layer and imports only its own or lower ones; a module mixing layers is
  split, and contracts sit below their implementations, in a package and between packages.
- Each type sits in the module that defines it, and `types.ts` holds only shared contracts; a class
  module holds no free functions, its stateless helpers living in its concept's `utils/`.
- Only a `*.run.ts` entry reads argv and the working folder, and it sets `process.exitCode`; the
  environment and the streams go through their libs or adapters.
- Every specific arrives on argv; nothing defaults to one template or profile.
- Commands alone write, results to `io.output` and diagnostics to `io.logger`; domain code returns
  warnings, takes an injected logger, and throws typed errors.
- Input files are validated, not cast. Outside data is parsed by `@external` schemas in its adapter
  and tolerated item by item; no secret value reaches a summary type or a log line.
- The host's API appears only in adapters and the composition root; errors are translated by the
  layer that understands them.
- Parts of a long-running process are `Startable`, built once in one composition root that passes
  inputs, not assembled state.
- Code with process messages, shared or saved state, cancellable work, or workers also passes the
  `runtime-architecture` review checklist.
- Every lint restriction names its fix, and a boundary between layers is a rule.
- Each new guard was seen to fail on a planted violation.
- In a package: one default export per module (the value itself when there is one), types in the
  module's `declare module` block, nothing read from the barrel at module scope, and the barrel
  `as const`.
- A shell script past a few commands in a row is a script package: one plan module lists its steps,
  and one runner prints each as it runs.
- A move or refactor shows its baseline diff.
- A new package passes the checks and appears in the repository's architecture doc.
- Its tests pass the `code-unit-tests-architecture` § Review checklist.

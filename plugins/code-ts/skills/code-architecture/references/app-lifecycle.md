# App lifecycle

Details for [Code Architecture](../SKILL.md).

## Inside an app

The entry, domain, and adapter layers of `code-standards` § Module organisation take this shape:

- **Entry** — `cli.run.ts` lists the commands, runs the CLI lib's runner on them, and sets
  `process.exitCode` from its result, never `process.exit()`, which can cut off output still
  buffered for a pipe. A command parses and validates its flags, wires the modules, writes, and
  returns the exit code. It gets two channels in `run(commandLine, io)`: results go verbatim to
  `io.output` (stdout), diagnostics to `io.logger`, a logger already scoped `<app> <command>`
  (stderr). Never `console` or `process.stdout`; lint bans both.
- **Domain** — returns values, reports, warnings, and expected outcomes for the command to write,
  and throws typed errors for faults (`code-standards` § Outcomes and faults). The CLI lib's
  `CliUsageError` marks bad flags, and the runner prints the command's usage after it. A class that
  must log mid-run takes the log lib's logger interface in its constructor, never a module-level
  logger, so tests pass the log lib's silent logger or a memory sink.
- **Composition root** — one class per pipeline constructs the concrete adapters and strategies and
  passes them down: `DeckBuilder` builds the `ImageCatalog` with its loaders and the
  `RendererChain`. Below it, collaborators arrive through constructors typed as interfaces. A
  process that stays up builds every part once in one root module:
  - Each part is a constant named after its class in UPPER_SNAKE (`UPLOAD_QUEUE_SERVICE`), parts of
    one kind are one object keyed by name, and every constructor gets its deps object in the
    repository's dependency order (`code-standards` § Encapsulation).
  - A part builds its own wiring. The root writes a closure or an adapter inline only when it needs
    several of the root's own values: `new ApiClient({ config, versionHeader })`, not a fetch
    wrapper written at the root.
  - The root passes inputs, never a state it assembled for a part: a store derives its starting
    state from the config and files it is given.
- **Use case** — when two entries run one workflow (a command and the interactive menu), the
  workflow is one class in `core/composer/` (`RB.core.composer.IngestUseCase`): the entries gather
  input, call it, and show the result, and neither wires the pipeline itself.
- **Lifecycle** — in a process that stays up (a server, a daemon, a watcher, an extension, a desktop
  app), each part that holds a resource, a timer, or a subscription plays one `Startable` role,
  `start()` and `dispose()`. Building a part does nothing: it touches the host, opens, or subscribes
  only in `start()`. One lifecycle class starts the parts in the composition root's order and, on
  shutdown, disposes the started ones in reverse. The part that takes requests stops first, so
  nothing answers while the rest goes down, and an error in one `dispose()` is logged while the
  others still run.

### CLI contract

- The documented entry point runs a command and can list commands, for example
  `pnpm app:<app> <command>` or `pnpm app:<app>`. An unknown command or bad flag prints usage.
- Flags are `--flag value` or `--flag=value`; a bare flag reads as `"true"`.
- Exit `0` when done, `1` on bad input or a failed step, `2` for findings the caller must act on
  (`verify`).
- stdout carries results only, so it pipes; logs, errors, and the usage a bad command or flag prints
  go to stderr, while `--help` asked for is a result. Every app takes the log flags the runner
  reads: at least `--log-level` and `--log-format`, each over its `LOG_*` variable, the flag
  winning. The server log lib documents the rest it offers, such as `--silent`, a destination, or
  colour.
- Outputs go only to paths named on argv, and a command never silently replaces a person's work on
  an output: report-builder stops when the deck changed since its build, until `--absorbed`.
- A command that writes to a live system (a database, a cloud account, a deployed app, a vendor API)
  also follows `code-ops-commands`.

### Inputs and expensive steps

- **Validate input files at the boundary.** A JSON input is parsed as `unknown` and checked into its
  type, with one error naming every missing or mistyped field (`parseProfile`). Never cast a parsed
  file to its type.
- **Skip unchanged work by content hash.** An expensive step records a sha256 over everything that
  changes its output (tool version, options, source) and reruns only on a mismatch or a missing
  output; `--force` overrides (`diagrams`).
- **Read the environment through `env.service.ts`.** A package that reads a variable declares it in
  its own `env.service.ts` (`src/config/`): a typed declaration of every variable it reads (a zod
  schema, or the env lib's own field readers), each with its type, whether it may be unset or has a
  default, and a one-line comment, default-exported as one instance of the env lib's `EnvService`
  (`RB.config.envService`). Code reads `envService.values` inside functions, never at module scope,
  so a bad value fails inside the command; a suite passes `envService.read(source)`. A package that
  starts a child process builds the child's environment through the env service, never from
  `process.env`. The env lib is the only reader of `process.env`, and ESLint fails it anywhere else.
- **A browser app with deployment settings reads them once, at bootstrap.** The server sends them
  with the page (an inline JSON element or a settings request), and `src/config/` parses them by a
  schema into readonly groups; a missing or bad value fails before the app or any service that reads
  them starts. Build-time constants carry only what the build knows (version, build mode), so one
  bundle serves every deployment, and nothing secret reaches the browser.
- **Name paths in `paths.service.ts`, never climb to them.** A package that reads its own files or
  the repo root declares them in its `paths.service.ts` (`src/config/`): one instance of the paths
  lib's `PathsService` over `import.meta.url`, the marker file that finds its root, and a map of
  names relative to that root (`RB.config.pathsService.getPath("prompts")`). Code reads it inside
  functions. ESLint fails a `..` segment in a string passed to `path.*` and any
  `import.meta.dirname`; a skill script, which cannot import `src/`, roots on the nearest folder
  above `import.meta.url` that holds its `SKILL.md`.
- **Parse outside data tolerantly.** Data the package observes rather than owns — a server's
  response, a record another tool keeps, a file a released version wrote — is parsed in its adapter
  by a schema tagged `@external` and mapped there to a domain type. One list item in an unexpected
  shape is skipped and logged, a field that may arrive malformed takes a default
  (`.catch(fallback)`), and keys the parser does not know are reported by name: one bad entry never
  fails the list. Input the user hands over stays strict, per the first bullet.
- **A secret stops at its parser.** Code that reads a credential record parses it into a summary
  type with no field that could hold the secret (`hasPassword: boolean`, a key id cut to its first
  and last four characters), so nothing downstream can print one; the secret itself travels only
  from the env service or the secret store to the client that sends it. The log lib blanks fields
  whose key names a secret (`token`, `secret`, `password`, `cookie`, `authorization`, `api-key`)
  before it writes, and variables that work only together (a key id and its secret) are checked
  both-or-neither by a refinement in the env schema.

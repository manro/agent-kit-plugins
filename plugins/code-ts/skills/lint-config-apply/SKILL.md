---
name: lint-config-apply
description: >-
  Sets up or updates a repository's ESLint, Prettier, and .editorconfig from agent-kit's shared
  rules, merging into the configs it already has and keeping local edits. Use when the user asks to
  set up, update, or check lint or formatting config, or align lint rules with the code standards.
---

# Lint config apply

## When to use

**MUST** apply when the user asks to set up, update, or check a repository's ESLint or Prettier
configuration, or to align its lint rules with `code-standards`.

## Scope

- The repository's `.editorconfig`, the Prettier config Prettier loads (any form), its ESLint config
  (`eslint.config.{js,mjs,cjs,ts,mts,cts}` or `.eslintrc.cjs`), and the lint devDependencies in
  `package.json`.

## How it works

The shared setup lives once, as templates in this skill's `assets/templates/`; agent-kit typechecks
and lints the TypeScript ones:

| Template                 | Holds                                                      |
| ------------------------ | ---------------------------------------------------------- |
| `editorconfig.ini`       | Width, indent, line ending, quotes, whitespace under `[*]` |
| `lint-rules.tpl.ts`      | `SHARED_RULES_MAP`, restricted syntax, type-aware rules    |
| `eslint.config.tpl.ts`   | Flat: `buildSharedConfigList`, `max-len`, the helpers      |
| `eslintrc.tpl.ts`        | Legacy: `SHARED_LEGACY_CONFIG`                             |
| `prettier.config.tpl.ts` | Prettier: `SHARED_PRETTIER_OPTIONS`, no width or indent    |
| `*.scaffold.*`           | What a new config file adds below its region               |

### Width and indentation

`.editorconfig` holds the line width, indentation, line ending, and quote style, and nothing else
restates them. Prettier maps `max_line_length` to `printWidth`, `indent_style` to `useTabs`,
`indent_size` or `tab_width` to `tabWidth`, `end_of_line` to `endOfLine`, and `quote_type` to
`singleQuote`, but an option set in a Prettier config wins, so the Prettier region sets none of
them. `charset`, `trim_trailing_whitespace`, and `insert_final_newline` are for editors: Prettier
already holds the files it formats to them, and editors hold the rest (shell scripts, ignore files).
A more specific section (`[*.md]`) overrides `[*]` for its files, and Prettier honours it. ESLint
reads no `.editorconfig`: the flat region asks Prettier for its resolved options (`resolveConfig`
with `editorconfig: true`, at load) and gives `max-len` that width and tab width, so it checks the
comments and long names Prettier cannot wrap at the width Prettier formats to;
`max_line_length = off` turns it off. `prettier/prettier` reads the same options. No other active
rule depends on width or indentation: `eslint-config-prettier` turns off the core formatting rules,
and typescript-eslint has none. The legacy region and a CommonJS flat region (`eslint.config.cjs`,
`.cts`) have no `max-len`: a CommonJS config cannot wait for Prettier's options at load, and
`prettier/prettier` still holds the width.

### Regions

A region is its template with each `./*.tpl.ts` import replaced by that template's body, type-only
imports removed, and types stripped by Node; in an `eslint.config.ts` or a `prettier.config.ts` the
types stay and each module's type imports merge into one. A sibling's literal constants are written
as their values. A CommonJS region drops `export` and turns each value import into `require`; a
`.cts` one keeps `import type` and asserts each `require` as `typeof import(…)`, so strict
TypeScript keeps the types. A template block between `// <module-only>` and `// </module-only>`
reaches only a module region, and one between the `commonjs-only` markers only a CommonJS one: the
flat CommonJS region sets `sourceType: "commonjs"` for `.cjs` and `.cts` files, which
typescript-eslint parses as modules, and lets its own config file `require` and keep unused helpers.
It is formatted with the repository's Prettier, then written between two markers:

```js
// <lint-config 0.10.2 sha256:…>
// Generated section; edits here are kept by updates.
… generated: imports, SHARED_* constants, buildSharedConfigList …
// </lint-config>

export default [...buildSharedConfigList({ ignoresList: ["dist/"] }) /* repository overrides */];
```

The markers and the note name neither agent-kit nor this skill, so the repository's files say what
the section is without naming its source. A region written before 0.10.2, with `agent-kit:` in its
markers, is still found and is rewritten with the plain markers at its next update.

`buildSharedConfigList` also adds the layer blocks of `code-architecture` § Layers: under `**/src/`,
`layers/higher-imports` (a copy of `no-restricted-imports`) fails an import from a higher layer
through the `#<folder>/` alias or a `../` path. The legacy region has none: a legacy config cannot
define a rule copy inline, and the core rule would take over the repository's own options.

The flat region also gives the repository's own blocks three helpers, so repositories share the
mechanics while each keeps its own rules:

- `readIgnoreGlobsList(url)`: the globs of an ignore file, one per line, `#` comments skipped. A
  repository keeps them in `eslint.ignore` (ESLint 9 warns while a `.eslintignore` exists).
- `readPackageFoldersList(url)`: the folders under a folder of packages (`src/apps/`, `packages/`)
  that hold a `package.json`, so per-package blocks need no list to maintain.
- `buildRuleCopiesPlugin({ copy: rule })`: a plugin of existing rules (core or
  `@typescript-eslint/`) under new names. A block that sets a rule replaces its whole option list,
  so a concern on its own copy (`<ns>/barrel-syntax`) never restates the options of another block.

Everything outside the markers belongs to the repository: its overrides, ignores, extra plugins, and
its own imports. A region applies only where that code uses it (`SHARED_PRETTIER_OPTIONS`,
`buildSharedConfigList`, `SHARED_LEGACY_CONFIG`); the report says `unused` when nothing does. The
repository may also edit lines inside the region. The start marker records a hash of the rendering
the region was written from; `assets/lint-region-history.json` keeps every released rendering under
that hash. An update is a line-by-line three-way merge of that base, the repository's region, and
agent-kit's new rendering, with all three in one Prettier layout so only content differs. Each
change gets a number:

| Change     | Meaning                                 | Default                    |
| ---------- | --------------------------------------- | -------------------------- |
| `update`   | agent-kit changed the line              | take agent-kit's line      |
| `edit`     | the repository changed the line         | keep the repository's line |
| `conflict` | both changed it, or the base is unknown | none; `--keep` or `--take` |

`--keep 2,5` keeps the repository's lines for those changes, `--take 3` takes agent-kit's, and
`--force` takes agent-kit's for every change not named in `--keep`, and rewrites a current region
with agent-kit's layout. The stamp always names agent-kit's new rendering, so an edit kept once is
an `edit` at the next update, never asked again as a conflict. A region stamped before 0.9.0 has no
recorded base: every difference is a conflict.

### Which file it writes

It writes into the config each tool loads, never a second one beside it. Prettier 3 searches a
folder in this order and loads the first it finds: `package.json` with a `prettier` key,
`package.yaml` with one, `.prettierrc`, `.prettierrc.{json,yml,yaml,json5}`, then
`.prettierrc.{js,ts,mjs,mts,cjs,cts}` and `prettier.config.*` of the same extensions pairwise, then
`.prettierrc.toml`. ESLint takes `eslint.config.{js,mjs,cjs,ts,mts,cts}`, then
`.eslintrc.{js,cjs,yaml,yml,json}`, `.eslintrc`, and `package.json` with an `eslintConfig` key.
Every other config of the tool is reported `ignored`, since the tool never reads it.

| The tool loads                                   | The run                                   |
| ------------------------------------------------ | ----------------------------------------- |
| No config                                        | Creates one in the module format          |
| A Prettier code config (`.js`, `.ts`, `.cjs`, …) | Merges the region, or adds one at the top |
| Prettier JSON, or a `prettier` key               | Adds the options it lacks, keeps its own  |
| YAML, TOML, JSON5 that is not JSON               | `skipped`: add the options by hand        |
| A `prettier` key naming a shared config package  | `skipped`: the package's options stay     |
| Legacy ESLint JSON, or an `eslintConfig` key     | Adds the settings it lacks, keeps its own |
| JSON with comments, a shared config package name | `skipped`: the repository's config stays  |
| An ESLint code config without a region           | `unmanaged`: the region goes in by hand   |
| `.editorconfig`                                  | Adds the sections and keys it lacks       |

A region's kind follows the file: `.ts` and `.mts` keep types; `.cjs`, `.cts`, and a Prettier `.js`
in a repository without `"type": "module"` are CommonJS, and `.cts` keeps types too. A region added
to an existing Prettier code config goes below its leading comments and directives, less any
imported name the file already imports from the same module (an import bound in part keeps the other
names); later runs keep that change as a local edit. The file's own code stays as it was, and the
report says `unused` until its export spreads `SHARED_PRETTIER_OPTIONS` first. A missing
`.editorconfig` section goes above the repository's own, so its more specific sections still win. A
key merge has no stamp: a value the repository sets, or one agent-kit later changes, is reported
`differs` and stays, and `--force` never rewrites it. A legacy ESLint data config takes
`SHARED_LEGACY_CONFIG` setting by setting: a missing key, rule, or `overrides` entry (matched by its
`files`) is added, a missing `extends` or `plugins` entry joins its list (`extends: "a"` becomes a
list), and each rule's value is one setting, so the repository's severity and options stay whole.
Only plain JSON is merged, so the skill needs no parser of its own: a YAML or TOML config,
Prettier's or ESLint's, and JSON with comments stay as they are, reported `skipped`, and the agent
tells the user which options to add by hand. A string that reads as another value (`"true"`) is
reported with its quotes, since the tool gets a string. A Prettier config that sets `printWidth`,
`tabWidth`, `useTabs`, `endOfLine`, or `singleQuote` is reported `overrides`, since that value wins
over `.editorconfig`.

Writes go in order, `.editorconfig` first, then Prettier's config, then ESLint's, so Prettier lays
out each region at the width the run just set.

## Scripts

A conflict without a choice writes neither config and exits 3. A person at a terminal is asked for
those choices instead; an agent always passes `--plain`, so it never is. `--help` lists the flags.

## Workflow

1. From the repository root, run:

   ```bash
   node <this skill's folder>/scripts/dist/lint-config-apply.run.mjs --plain --check
   ```

2. Act on each line it prints:
   - `current`: nothing to decide; `local edits kept` means the region holds the repository's edits
     and agent-kit has nothing new.
   - `missing`, `adopt`, or a key file's `stale`: rerun without `--check` to create the config, add
     the region, or add the listed keys.
   - `stale` or `merge`: the numbered changes follow. Show the user one short list: the options
     agent-kit will overwrite (`update`), the repository's options that stay (`edit`), and each
     conflict with both values. Ask which updates to refuse, which edits to overwrite, and which
     side wins each conflict. Never decide a conflict, and never overwrite an `edit`, without the
     user's answer.
   - `unmanaged`: the repository's own ESLint code config has no region. Propose adding it to that
     same file, never a second one: the region at the top, the file's duplicate imports removed,
     `...buildSharedConfigList(…)` first in its export with its own blocks after, and prove that
     `eslint --print-config <file>` is unchanged on a few representative files apart from the shared
     rules.
   - `differs`: the repository's own values stay. Show them to the user with agent-kit's; change one
     only when the user asks.
   - `overrides`: the Prettier config sets an option `.editorconfig` owns. Propose moving it to
     `.editorconfig` (or an `[*.md]`-style section there); keep it if the user wants it.
   - `unused`: wire the region in: spread `SHARED_PRETTIER_OPTIONS` first into the exported options,
     or start the ESLint export with `...buildSharedConfigList(…)`.
   - `skipped`: the config is not one this skill edits; tell the user which options to add by hand,
     or leave a shared config package alone.
   - `ignored`: a config the tool never reads, since another comes first; ask whether to delete it.
   - `packages`: the listed packages are missing; install them as devDependencies with the
     repository's own package manager, after the user agrees.

3. Run the script with `--plain` and without `--check`, passing the user's choices as `--keep` and
   `--take` with the numbers from step 1, then the repository's lint and format scripts.
4. A repository on the legacy format passes `--legacy` the first time, so the script creates
   `.eslintrc.cjs`; later runs find it by its region.

## Rules

- Never add an agent-kit package to the repository's dependencies; the generated region is the whole
  delivery.
- Prefer repository-specific rules outside the region, as overrides after the generated configs; an
  edit inside the region is kept, but every agent-kit change to the same line becomes a question. A
  rule that should apply everywhere belongs in `assets/templates/lint-rules.tpl.ts` (or
  `editorconfig.ini` for width, indentation, and the other `.editorconfig` keys), released through
  agent-kit.
- Follow the repository's module format: `.js` files when `package.json` has `"type": "module"`,
  `.mjs` otherwise; the legacy ESLint config is CommonJS (`.eslintrc.cjs`).
- Never restate width or indentation in a Prettier or ESLint config; change `.editorconfig`.
- Requires Node 22.18 or later, which strips the templates' types for a JavaScript region.
- An `eslint.config.ts` needs ESLint to load TypeScript: on Node 22.18 or later pass
  `--flag unstable_native_nodejs_ts_config` in the lint script (agent-kit does), or install `jiti`.
  A `prettier.config.ts` needs Prettier 3.5 or later on Node 22.18 or later. Convert either by
  renaming the file and rerunning; the region is then rewritten with types.

| Exit | Meaning                                                 |
| ---- | ------------------------------------------------------- |
| 0    | Done; every region is current or was written            |
| 1    | Bad arguments, or an unmanaged config needs a decision  |
| 2    | `--check` found something to write                      |
| 3    | A conflict has no `--keep` or `--take`; nothing written |

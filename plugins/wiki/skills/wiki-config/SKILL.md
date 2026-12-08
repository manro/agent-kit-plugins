---
name: wiki-config
description: >-
  Creates a Markdown knowledge-base vault (raw captures, topic pages, a `WIKI.md` schema) that opens
  in Obsidian, or compares an existing vault with the template and applies the improvements the user
  picks. Use when asked to set up a wiki, or to review or improve a vault's setup or schema.
---

# Wiki config

## When to use

**MUST** apply when the user asks to create or set up a wiki, a knowledge base, or an Obsidian vault
in a repository, or to review or improve an existing vault's setup or schema. Checking a vault's
pages is the `wiki-lint` skill's job.

## Scope

- The folder holding `WIKI.md` and the wiki content.
- `.obsidian/app.json` in the folder opened in Obsidian.
- One pointer line in the repository's root agent instructions, and the `.gitignore` entries for
  Obsidian's per-user files.

## Template

`assets/vault/` has the starter files, with placeholders in double braces:

| File                                        | Holds                                                         |
| ------------------------------------------- | ------------------------------------------------------------- |
| `assets/vault/WIKI.md`                      | The schema: layers, layout, page format, links, log, the loop |
| `assets/vault/AGENTS.md`                    | Points an agent working inside the vault at `WIKI.md`         |
| `assets/vault/index.md`                     | The vault home, linking each topic index                      |
| `assets/vault/log.md`                       | The append-only log, with no entries yet                      |
| `assets/vault/_templates/`                  | `page.md`, the page every new page starts from                |
| `assets/vault/.obsidian/app.json`           | Markdown links, vault-root paths, attachment folder           |
| `assets/vault/raw/`, `assets/vault/assets/` | Empty folders, kept by `.gitkeep`                             |

| Placeholder           | Becomes                                                                               |
| --------------------- | ------------------------------------------------------------------------------------- |
| `{{vault}}`           | The wiki content folder, relative to the repository root                              |
| `{{date}}`            | Today, `YYYY-MM-DD`                                                                   |
| `{{purpose}}`         | One sentence on what the vault holds, in the user's words                             |
| `{{topic-links}}`     | One `- [Topic](topic/index.md): what it holds` line per topic                         |
| `{{topic-list}}`      | One line per topic under the layout tree: the folder in backticks, then what it holds |
| `{{line-width-note}}` | `, and lines past N columns` with the width, or nothing without one                   |

## Workflow

Find the wiki first. Use the content folder the user names or the folder holding `WIKI.md` that the
root agent instructions point at. Create a wiki if there is none, or improve the one found.

### Obsidian root

Identify both the wiki content folder and the folder the user opens in Obsidian. Naming `wiki/` as
the content folder leaves the Obsidian root undecided. When neither the user nor the repository has
established the Obsidian root, ask the user to choose before writing any files. For an existing
wiki, read `WIKI.md` and use `.obsidian/` as a clue when its location is unambiguous.

| Open in Obsidian | Settings                  | Attachment path | Wiki link example           |
| ---------------- | ------------------------- | --------------- | --------------------------- |
| `wiki/`          | `wiki/.obsidian/app.json` | `assets`        | `repository/index.md`       |
| Repository root  | `.obsidian/app.json`      | `wiki/assets`   | `/wiki/repository/index.md` |

Substitute the actual content folder for `wiki/`. Both layouts keep the schema, notes, templates,
and attachments in the content folder. Keep `wiki-lint --vault` pointed at that folder.

### Create

1. Ask the user for all missing setup choices in one message. Include the choice under
   [Obsidian root](#obsidian-root) whenever it is unresolved. Use `wiki/` as the default content
   folder. Gather the following details in the same message when missing.
   - the topics, as two to six kebab-case folder names, each with one line on what it holds;
   - one sentence on the wiki's purpose;
   - the prose line width, if the repository holds Markdown to one (its `.editorconfig`
     `max_line_length` or Prettier's `printWidth` for Markdown); none by default.
2. Stop if the content folder exists and is not empty. Ask whether to use another folder or improve
   the wiki already there.
3. Copy the template's content files and dotfiles into the content folder, excluding `.obsidian/`,
   and replace every placeholder. Put `app.json` under `.obsidian/` at the chosen Obsidian root.
   Apply the template settings and chosen attachment path, preserving unrelated existing settings.
4. For each topic, create `<topic>/index.md` with `title` and `updated` frontmatter, a `#` heading,
   its one line, and an empty `## Pages` section. If Obsidian opens the repository root, update the
   opening instructions and Links section in `WIKI.md`. Use repository-root paths with a leading `/`
   for links between files and local `sources` in the schema, the starter files, and the page
   template. For example, link to `/wiki/WIKI.md` and `/wiki/repository/index.md`.
5. Append the first log entry: `## [<today>] create | Vault created`, with the topics in a line
   below it.
6. In the repository's `.gitignore`, ignore `.obsidian/workspace*.json` and `.trash/` under the
   chosen Obsidian root. Anchor the patterns to the repository and reuse any that cover the paths.
7. Add one line to the repository's root agent instructions (`AGENTS.md`, or `CLAUDE.md` when it is
   the only one) that names the wiki and points at its `WIKI.md`. When the repository loads
   `CLAUDE.md` files and not `AGENTS.md`, also create `CLAUDE.md` beside `WIKI.md` holding
   `@AGENTS.md`.
8. Run the `wiki-lint` skill over the new wiki, passing the line width when there is one, and fix
   every failure. Report the folder to open in Obsidian.

### Improve

1. Read `WIKI.md` and compare the wiki with the template for its Obsidian root, one row per gap:

   | Area       | A gap                                                                      |
   | ---------- | -------------------------------------------------------------------------- |
   | Files      | A template file or folder the vault lacks                                  |
   | Schema     | A template `WIKI.md` section with no counterpart in the vault's schema     |
   | Rules      | A schema rule `wiki-lint` contradicts: relative links, wikilinks, headings |
   | Topics     | A topic folder without `index.md`, or one the home `index.md` misses       |
   | Obsidian   | A missing or different `app.json` setting at the selected Obsidian root    |
   | Repository | A missing `.gitignore` entry, pointer line, or import (Create steps 6, 7)  |
   | Lint       | Each failure the `wiki-lint` skill reports, and a count of its warnings    |

2. Report the gaps as a numbered list: what is missing or differs, and the change that closes it.
   Name a section the vault holds and the template lacks (its own page kinds, people, tasks) as the
   vault's own; it is never a gap.
3. Apply only the numbers the user picks. Adapt any missing schema section to the wiki's folders and
   names, and preserve the wiki's own text and pages. Move Obsidian settings only when the user
   chooses a different root. Update the schema, internal links, attachments setting, and ignore
   paths together.
4. Append `## [<today>] update | Vault config updated` to the vault's `log.md`, or to the log the
   schema names for vault-wide changes, listing what changed.
5. Run the `wiki-lint` skill and fix every failure the change caused.

## Rules

- Set up only `.obsidian/app.json` for Obsidian. Leave other tool settings alone.
- Keep the schema's page rules when creating. A repository that needs more page kinds adds a section
  to its own `WIKI.md`, which Improve then keeps.
- `wiki-lint` checks repository-root links for existence. When Obsidian opens the repository root,
  verify whether a repository-root link or source already cites any file flagged as orphan or
  uncited.
- Wrap the generated Markdown to the repository's line width after substituting paths. Use the
  repository's Prettier settings where they apply and wrap by hand where needed.

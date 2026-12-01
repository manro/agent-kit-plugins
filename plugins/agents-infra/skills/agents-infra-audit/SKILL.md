---
name: agents-infra-audit
description: >-
  Audits a repository's agent infrastructure: paths and links in AGENTS.md, CLAUDE.md, and
  `.agents/`, skill frontmatter and unique names, the skill router, Claude skill links, MCP template
  parity, history in skills, line length, and token budget. Use after changing any of them.
---

# Agents infra audit

## When to use

**MUST** apply after any add, move, rename, or content update to `AGENTS.md`, `CLAUDE.md`, a file
under `.agents/` (a skill, a doc, the skill router), `.claude/skills/`, or an MCP template, and when
the user asks to audit or check the agent setup.

## Scope

- `AGENTS.md`, `CLAUDE.md`, `.agents/**`, `.claude/skills/`, and the MCP templates, read only. The
  script reports; the agent fixes.

## Repository facts

Read these from the repository before running; each is a flag.

- **The skill router**, if any: the file that lists every skill, under whatever name `AGENTS.md`
  gives it (`.agents/SKILL-ROUTER.md`, `.agents/SKILL-REGISTRY.md`). None means no `--router`.
- **Always-loaded docs** beyond `AGENTS.md` and `CLAUDE.md`: what `AGENTS.md` says every task loads.
- **The Markdown line limit**: what `AGENTS.md` states, else `.editorconfig` `max_line_length` for
  `[*]` or `[*.md]`; none means no `--line-limit`.
- **The skill description limit**: what the repository's rules state; none means no
  `--description-limit`, which keeps the spec's 1024.
- **The always-loaded token limit**: what the repository's rules state; none means no
  `--always-loaded-limit`.
- **How its links resolve**: `--link-base root` only when the repository's rules or the user say its
  docs link from the root, such as `.agents/x.md` from any file; else the default, from the linking
  file. Never infer it from failing links or use it to silence them; when neither says, ask.
- **The branch a change merges into**, such as `origin/main`, for `--line-width-base` when the task
  is a change; an audit of the whole setup runs without it.
- **Conventions it does not hold**: a check the repository's rules do not keep, such as no dates in
  skills, is off; one that holds for only some paths is off for the others. A repository whose own
  command runs this script keeps the switches in that command. One with checks of its own runs them
  after this script, which keeps the shared ones.

## Run

From the repository root, with Node 22 or later:

```bash
node <this skill's folder>/scripts/dist/agents-infra-audit.run.mjs --plain [--router <router file>]
```

| Flag                    | Default          | Meaning                                                         |
| ----------------------- | ---------------- | --------------------------------------------------------------- |
| `--root`                | `.`              | Repository root                                                 |
| `--agents-dir`          | `.agents`        | Agent docs, with skills in its `skills/`                        |
| `--links-dir`           | `.claude/skills` | Claude Code skill links                                         |
| `--router`              | none             | Skill router file; without it the router check skips            |
| `--always-loaded`       | none             | One more always-loaded doc for the budget; repeatable           |
| `--always-loaded-limit` | none             | Tokens past which the always-loaded docs warn                   |
| `--line-limit`          | none             | Markdown line limit; without it no line is too long             |
| `--line-width-base`     | none             | Judge line width only on lines changed since this ref's base    |
| `--link-base`           | `file`           | `root` also resolves a link without a leading `/` from the root |
| `--description-limit`   | 1024             | Skill description limit in characters                           |
| `--body-limit`          | none             | Skill body limit in lines after the closing frontmatter fence   |
| `--mcp-template`        | the usual three  | A template to compare; repeatable                               |
| `--off`                 | none             | A check to turn off, by name; repeatable                        |

`--line-width-base` takes the merge base of the ref and `HEAD` and judges the lines added since it,
committed or not, and every line of an untracked file. The overlong lines it leaves out come back as
one warning with their count. It needs `--line-limit`; without git history every line is judged.
Only `line-width` narrows: a change can break a link in a file it never touched.

`--link-base root` passes a link that resolves from the root but not from its file, and counts those
links in one warning: GitHub reads a link from its file, so it shows them broken.

`--off <name>` turns a check off, and `--off <name>=<glob>` only for the repo paths the glob matches
and the files under them: `*` stays within one folder, a `**` segment spans any; quote a glob so the
shell leaves it alone. A name the table does not list is a usage error.

The usual MCP templates are `.mcp.json.example`, `.cursor/mcp.json.example`, and
`.codex/config.toml.example`; the comparison runs when two or more exist.

## What it checks

Every check is a failure unless the table says otherwise, and each finding ends with its name in
brackets. The audited Markdown is `AGENTS.md`, `CLAUDE.md`, and every `.md` file under the agents
folder.

| Check                                                                                      | Name                | Also off with     |
| ------------------------------------------------------------------------------------------ | ------------------- | ----------------- |
| A backticked `.agents/…`, `AGENTS.md`, or `CLAUDE.md` path exists; `<x>`, `*`, `{}` skip   | `path-ref`          | —                 |
| A Markdown link resolves: `/` from the root, else from the file; URLs and anchors skip     | `link`              | —                 |
| With `--link-base root`, a link that resolves only from the root is counted (warning)      | `link`              | —                 |
| `SKILL.md` frontmatter: `name` equals the folder, lowercase-hyphen, at most 64 chars       | `skill-name`        | —                 |
| `SKILL.md` frontmatter: a `description` of at most `--description-limit` chars, else 1024  | `skill-description` | —                 |
| `SKILL.md` body has at most `--body-limit` lines after the closing frontmatter fence       | `skill-body`        | no `--body-limit` |
| Skill folder names are unique                                                              | `skill-unique`      | —                 |
| The router lists each skill by name or namespaced path in backticks, or a local skill link | `router`            | no `--router`     |
| Each link in the links folder resolves to the skill of its name; no real folder shadows    | `skill-link`        | —                 |
| A link named like no skill holds a skill folder outside the skills folder (it stays)       | `skill-link`        | —                 |
| A skill with no link in an existing links folder (warning)                                 | `skill-unlinked`    | —                 |
| A house `SKILL.md` names no date, ADR record, or month and year; vendored skills skip      | `skill-history`     | —                 |
| No Markdown line runs past the limit where it could wrap                                   | `line-width`        | no `--line-limit` |
| Every MCP template declares the same servers                                               | `mcp-templates`     | —                 |
| The always-loaded docs stay within `--always-loaded-limit` tokens (warning)                | `always-loaded`     | no limit flag     |

Fenced code and inline code hold examples, not links; frontmatter holds no links. A skill is
vendored when its frontmatter has `license:` or its body a `## License` section.

The report then prints the token budget (always-loaded docs, `SKILL.md` files, `references/` files,
all audited files) and, inside a git checkout, the token impact of each changed file against `HEAD`.
Tokens are words times 4/3.

## Workflow

1. Run the script and read its report: failures, warnings, budget, impact, status. For a change,
   pass `--line-width-base` with the branch it merges into.
2. For an implementation task, fix failures introduced by the current change. If link repair is in
   scope, use `claude-skill-links`. A request to audit or review reports findings only.
3. Rerun after fixes and report the actual CLI status. For a scoped change, finish once no failure
   it introduced remains. List pre-existing findings separately. Require an overall `PASS` when the
   task authorizes fixing all findings. Mention a large increase in always-loaded tokens.
4. Answer an `always-loaded` warning by reporting it, never by cutting a rule to pass it: a rule
   that only some tasks need moves into a skill or reference, where it stays loadable.

| Exit | Meaning                                                   |
| ---- | --------------------------------------------------------- |
| 0    | `PASS`: no failures; warnings may remain                  |
| 1    | Bad arguments, no agents folder, or no file at `--router` |
| 2    | `FAIL`: at least one failure is left to fix               |

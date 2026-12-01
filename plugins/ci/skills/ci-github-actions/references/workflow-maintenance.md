# Maintaining GitHub Actions workflows

Details for [GitHub Actions](../SKILL.md).

Example order. [Checks](check-workflow.md), [Manual release](release-workflow.md),
[Maintenance](workflow-maintenance.md).

## 4. Pinned actions, kept current

```yaml
version: 2
updates:
  # Keeps every pinned action at its latest release: a pull request moves the commit and its tag
  # comment together, and the checks run on it like on any change.
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

## 5. Linting a workflow

The fixture's linter runs actionlint over each workflow and ShellCheck over each `run:` block, with
every `${{ }}` replaced by a placeholder.

```js
// Lints workflow files with actionlint (its wasm build), then ShellCheck over every `run:` block,
// with each `${{ }}` replaced by a placeholder. Usage: node tools/lint-workflows.mjs <file>…
// The wasm build predates the `vars` context and the macos-15 runner, so those two messages are
// counted apart as known-stale, never as findings.
import { spawnSync } from "node:child_process";
import fs from "node:fs";
import path from "node:path";

import { createLinter } from "actionlint";
import YAML from "yaml";

const shellcheckPath = new URL("../node_modules/shellcheck/bin/shellcheck", import.meta.url)
  .pathname;
const runActionlint = await createLinter();
const STALE_PATTERN_LIST = [/undefined variable "vars"/, /label "macos-15" is unknown/];
let findingCount = 0;
let staleCount = 0;

for (const filePath of process.argv.slice(2)) {
  const text = fs.readFileSync(filePath, "utf8");

  for (const result of runActionlint(text, path.basename(filePath))) {
    if (STALE_PATTERN_LIST.some(pattern => pattern.test(result.message))) {
      staleCount += 1;

      continue;
    }

    findingCount += 1;
    console.log(`${filePath}:${result.line}:${result.column} ${result.kind}: ${result.message}`);
  }

  const workflow = YAML.parse(text);

  for (const [jobName, job] of Object.entries(workflow.jobs ?? {})) {
    for (const step of job.steps ?? []) {
      if (!step.run) {
        continue;
      }

      const script = `#!/usr/bin/env bash\nset -eo pipefail\n${step.run.replace(/\$\{\{[^}]*\}\}/g, "PLACEHOLDER")}`;
      const check = spawnSync(shellcheckPath, ["-s", "bash", "-"], {
        input: script,
        encoding: "utf8"
      });

      if (check.status !== 0) {
        findingCount += 1;
        console.log(
          `${filePath} ${jobName} "${step.name ?? step.run.slice(0, 30)}":\n${check.stdout}`
        );
      }
    }
  }
}

console.log(`${findingCount} findings (${staleCount} known-stale messages set apart)`);
process.exitCode = findingCount ? 1 : 0;
```

A repository with a current actionlint (`brew install actionlint`, or its release binary) runs it
directly: it calls ShellCheck itself and knows every context and runner label.

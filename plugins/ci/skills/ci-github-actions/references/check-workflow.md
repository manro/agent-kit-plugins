# Pull request and branch checks

Details for [GitHub Actions](../SKILL.md).

Example order. [Checks](check-workflow.md), [Manual release](release-workflow.md),
[Maintenance](workflow-maintenance.md).

## 1. The checks

```yaml
name: Checks

# Every pull request and every push to main: install from the lockfile, typecheck, test, and build.
# Required by main's branch rule, so nothing merges that fails here.
on:
  pull_request:
  push:
    branches: [main]

permissions: {}

concurrency:
  group: checks-${{ github.event.pull_request.number || github.ref }}
  # a newer push replaces a pull request's run; a push to main always runs to the end
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
    steps:
      # event data is input: it reaches the shell through env, quoted, never through ${{ }}
      - name: Check the pull request's title
        if: github.event_name == 'pull_request'
        env:
          TITLE: ${{ github.event.pull_request.title }}
        run: |
          if [[ ! "$TITLE" =~ ^[a-z0-9-]+:\ .+ ]]; then
            echo "::error::Start the title with its area, as in 'web: Add the sign-in page'"
            exit 1
          fi
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: "24"
          cache: pnpm
      - name: Install from the lockfile
        run: pnpm install --frozen-lockfile
      - name: Typecheck
        run: pnpm typecheck
      - name: Test
        run: pnpm test
      - name: Build
        run: pnpm build
```

- **The title check reads the title from `env:`**, quoted. Written as
  `[[ "${{ github.event.pull_request.title }}" =~ … ]]`, a title holding `"; curl … #` would run.
- **The concurrency group** cancels a pull request's run when it gets a new push, and lets every
  push to `main` run to the end.
- **The job asks for `contents: read` only**, and the checkout keeps no token, so the install's
  scripts cannot push or comment.

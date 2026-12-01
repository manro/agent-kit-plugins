# The release workflow

Details for [Electron Release](../SKILL.md).

Example order. [Packaging and signing](packaging.md), [Updates](updates.md),
[Release workflow](release-workflow.md), [OIDC](release-oidc.md).

## Contents

- [5. The release workflow](#5-the-release-workflow)

## 5. The release workflow

<a id="macos-signing"></a>

```yaml
name: Desktop release

# Run by hand with a channel: builds the macOS app (universal), signs it with the Developer ID
# certificate, notarizes it, and publishes the dmg, the zip, their blockmaps, and latest-mac.yml to
# the channel's folder in the public release bucket, where installed apps read their updates. Each
# channel's environment enforces its branches: dev any protected branch, since it holds the same
# signing identity as prod; prod the release branch only. A run releases only a version newer than
# its channel's feed. A dry run, the default, does all of it but publish, and reports what a real
# run would refuse instead of stopping.
on:
  workflow_dispatch:
    inputs:
      channel:
        description:
          dev (Studio Dev, from a protected branch) or prod (Studio, from the release branch)
        type: choice
        options: [dev, prod]
        default: dev
      dry_run:
        description: "Dry run: check, build, sign, and notarize, but publish nothing"
        type: boolean
        default: true
      first_release:
        description: "The channel's first release: read a 403 from its feed as nothing published"
        type: boolean
        default: false

# One run per channel at a time: a second waits, then finds its version published and stops.
concurrency:
  group: desktop-release-${{ inputs.channel }}
  cancel-in-progress: false

permissions: {}

jobs:
  # Everything that can refuse a run, on Linux, so a refused run never starts a macOS runner, which
  # costs about ten times the minutes.
  prepare:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
    outputs:
      version: ${{ steps.check.outputs.version }}
    defaults:
      run:
        working-directory: src/apps/desktop
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Check the channel and the version
        id: check
        env:
          CHANNEL: ${{ inputs.channel }}
          DRY_RUN: ${{ inputs.dry_run }}
          FIRST_RELEASE: ${{ inputs.first_release }}
          RELEASES_URL: ${{ vars.DESKTOP_RELEASES_URL }}
          RELEASE_BRANCH: ${{ vars.DESKTOP_RELEASE_BRANCH }}
        run: |
          fail() { echo "::error::$1"; exit 1; }
          # what a real run refuses, a dry run only reports
          refuse() {
            if [ "$DRY_RUN" = true ]; then echo "::warning::a real run stops here: $1"; else fail "$1"; fi
          }

          test -n "$RELEASES_URL" || fail "set the repository variable DESKTOP_RELEASES_URL"
          test -n "$RELEASE_BRANCH" || fail "set the repository variable DESKTOP_RELEASE_BRANCH"
          case "$RELEASES_URL" in */) fail "write DESKTOP_RELEASES_URL without the trailing slash" ;; esac

          if [ "$CHANNEL" = prod ] && [ "$GITHUB_REF" != "refs/heads/$RELEASE_BRANCH" ]; then
            refuse "prod releases from $RELEASE_BRANCH, not $GITHUB_REF_NAME"
          fi

          # MAJOR.MINOR.PATCH only: sort -V orders those as semver does, but not pre-releases
          semver='^[0-9]+\.[0-9]+\.[0-9]+$'
          version=$(node -p "require('./package.json').version")
          [[ $version =~ $semver ]] || fail "the version must be MAJOR.MINOR.PATCH, not $version"

          # a feed that cannot be read stops the run, so a network error never lets an old version out
          feed="$RUNNER_TEMP/latest-mac.yml"
          published=
          status=$(curl -s -o "$feed" -w '%{http_code}' "$RELEASES_URL/$CHANNEL/latest-mac.yml" || true)
          case "$status" in
            404) ;;
            # a bucket that may not be listed answers 403 for a missing key, but so does one whose
            # reads broke: only a first release, said so, reads 403 as nothing published
            403)
              if [ "$FIRST_RELEASE" != true ]; then
                refuse "the $CHANNEL feed answered HTTP 403: if $CHANNEL has never been released, run with first_release"
              fi
              ;;
            200)
              published=$(sed -n 's/^version: *//p' "$feed")
              [[ $published =~ $semver ]] || refuse "cannot read the version in the $CHANNEL feed"
              ;;
            *) refuse "cannot check the version: the $CHANNEL feed answered HTTP $status" ;;
          esac

          newest=$(printf '%s\n%s\n' "$version" "$published" | sort -V | tail -n 1)
          if [ -n "$published" ] && { [ "$version" = "$published" ] || [ "$newest" != "$version" ]; }; then
            refuse "$CHANNEL already has $published: raise the version in package.json (it says $version)"
          fi

          echo "::notice::$CHANNEL $version (published: ${published:-nothing})"
          echo "version=$version" >> "$GITHUB_OUTPUT"
      # no cache in a release: what ships is built from the lockfile's packages, never a restored one
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: "24"
      # the unit tests never start Electron, so its binary is not downloaded here
      - name: Install dependencies
        env:
          ELECTRON_SKIP_BINARY_DOWNLOAD: "1"
        run: npm ci
      - name: Typecheck and unit tests
        run: npm run typecheck && npm test

  # Builds, signs, and notarizes with the channel's signing secrets, and keeps the result as this
  # run's artifact. No cloud access: every step here runs the dependencies' code.
  macos-build:
    needs: prepare
    runs-on: macos-15
    timeout-minutes: 60
    environment: desktop-${{ inputs.channel }}
    permissions:
      contents: read
    defaults:
      run:
        working-directory: src/apps/desktop
    env:
      DESKTOP_CHANNEL: ${{ inputs.channel }}
      DESKTOP_RELEASES_URL: ${{ vars.DESKTOP_RELEASES_URL }}
    steps:
      # the environment's variables, which the prepare job cannot see, before the long build
      - name: Check the environment's variables
        working-directory: .
        env:
          SERVER: ${{ vars.DESKTOP_SERVER }}
          APPLE_API_KEY_ID: ${{ vars.DESKTOP_APPLE_API_KEY_ID }}
          APPLE_API_ISSUER: ${{ vars.DESKTOP_APPLE_API_ISSUER_ID }}
        run: |
          need() { test -n "$1" || { echo "::error::set the variable $2"; exit 1; }; }
          need "$SERVER" DESKTOP_SERVER
          need "$APPLE_API_KEY_ID" DESKTOP_APPLE_API_KEY_ID
          need "$APPLE_API_ISSUER" DESKTOP_APPLE_API_ISSUER_ID
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: "24"
      # again on macOS: Electron and native modules are per platform
      - name: Install dependencies
        run: npm ci
      - name: Build, sign, and notarize
        env:
          CSC_LINK: ${{ secrets.DESKTOP_CSC_LINK }}
          CSC_KEY_PASSWORD: ${{ secrets.DESKTOP_CSC_KEY_PASSWORD }}
          APPLE_API_KEY_P8: ${{ secrets.DESKTOP_APPLE_API_KEY }}
          APPLE_API_KEY_ID: ${{ vars.DESKTOP_APPLE_API_KEY_ID }}
          APPLE_API_ISSUER: ${{ vars.DESKTOP_APPLE_API_ISSUER_ID }}
          DESKTOP_SERVER: ${{ vars.DESKTOP_SERVER }}
        run: |
          export APPLE_API_KEY="$RUNNER_TEMP/notary.p8"
          printf '%s' "$APPLE_API_KEY_P8" > "$APPLE_API_KEY"
          npm run release
          for app in dist/mac-universal/*.app; do xcrun stapler validate "$app"; done
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: desktop-release
          path: |
            src/apps/desktop/dist/*.dmg
            src/apps/desktop/dist/*.zip
            src/apps/desktop/dist/*.blockmap
            src/apps/desktop/dist/latest-mac.yml
          if-no-files-found: error
          retention-days: 7

  # Publishes the build with the channel's role. It installs and builds nothing, so no dependency's
  # code runs in the one job that can ask for the OIDC token.
  publish:
    needs: [prepare, macos-build]
    runs-on: ubuntu-latest
    timeout-minutes: 15
    # DESKTOP_AWS_ROLE_ARN: the role that may write only this channel's folder and trusts only this
    # environment
    environment: desktop-${{ inputs.channel }}
    permissions:
      id-token: write
    env:
      DESKTOP_CHANNEL: ${{ inputs.channel }}
      DESKTOP_S3_PATH: ${{ vars.DESKTOP_S3_PATH }}
    steps:
      - name: Check the environment's variables
        env:
          ROLE_ARN: ${{ vars.DESKTOP_AWS_ROLE_ARN }}
          REGION: ${{ vars.DESKTOP_AWS_REGION }}
        run: |
          need() { test -n "$1" || { echo "::error::set the variable $2"; exit 1; }; }
          need "$DESKTOP_S3_PATH" DESKTOP_S3_PATH
          need "$ROLE_ARN" DESKTOP_AWS_ROLE_ARN
          need "$REGION" DESKTOP_AWS_REGION
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: desktop-release
          path: dist
      # credentials for an hour and no stored key; a dry run signs in too, which proves the role's
      # trust before a real run needs it
      - name: Sign in to AWS as the channel's role
        uses: aws-actions/configure-aws-credentials@e1253824e5c10ff9df46874f81ed3ec929e19cfd # v6.3.0
        with:
          role-to-assume: ${{ vars.DESKTOP_AWS_ROLE_ARN }}
          aws-region: ${{ vars.DESKTOP_AWS_REGION }}
      - name: Dry run (nothing published)
        if: inputs.dry_run
        run: |
          ls -l dist/*.dmg dist/*.zip dist/*.blockmap dist/latest-mac.yml
          echo "::notice::would publish the files above to s3://$DESKTOP_S3_PATH/$DESKTOP_CHANNEL/"
      # the feed goes last, so it never names a file that is not there yet
      - name: Publish to the release bucket
        if: ${{ !inputs.dry_run }}
        env:
          VERSION: ${{ needs.prepare.outputs.version }}
        run: |
          folder="s3://$DESKTOP_S3_PATH/$DESKTOP_CHANNEL"
          for file in dist/*.dmg dist/*.zip dist/*.blockmap; do
            aws s3 cp "$file" "$folder/$(basename "$file")"
          done
          aws s3 cp dist/latest-mac.yml "$folder/latest-mac.yml" --cache-control no-store
          echo "::notice::published $DESKTOP_CHANNEL $VERSION"
```

What each channel's GitHub environment holds; nothing release-specific sits at repository level
except the public URLs:

| Where                 | Name                                           | Holds                                                                           |
| --------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------- |
| Repository variables  | `DESKTOP_RELEASES_URL`, `DESKTOP_S3_PATH`      | Where apps read, where CI writes (no slash)                                     |
| Repository variables  | `DESKTOP_RELEASE_BRANCH`                       | The branch prod releases from                                                   |
| Environment variables | `DESKTOP_SERVER`                               | The server built into the channel's app                                         |
| Environment variables | `DESKTOP_AWS_ROLE_ARN`, `DESKTOP_AWS_REGION`   | The channel's role ([§ 6](release-oidc.md#6-cloud-access-without-a-stored-key)) |
| Environment variables | `DESKTOP_APPLE_API_KEY_ID`, `…_API_ISSUER_ID`  | The App Store Connect key's ids (not secret)                                    |
| Environment secrets   | `DESKTOP_CSC_LINK`, `DESKTOP_CSC_KEY_PASSWORD` | The Developer ID certificate                                                    |
| Environment secrets   | `DESKTOP_APPLE_API_KEY`                        | The App Store Connect key (`.p8` text)                                          |

- **The signing identity is one for both channels.** The Developer ID certificate and the notary key
  sign and notarize as the company, whichever channel's environment holds them, so the dev
  environment needs the same care as prod.
- **Each environment limits its branches** with a deployment branch rule: prod the release branch
  only, dev protected branches only, and either can require a reviewer, who then approves both of
  the run's jobs in it. GitHub itself withholds the secrets and the role from any other run, a dry
  run included, and from a branch whose pushed workflow would print them.
- <a id="release-publisher"></a>**Three jobs, each holding only what it needs.** `prepare` holds
  nothing. `macos-build` holds the signing secrets and no cloud access, since every step there runs
  the dependencies' code. `publish` installs and builds nothing, downloads the signed build, and is
  the one job with `id-token: write`: every step of a job with it can ask for the token, so no
  package's script runs there.
- **No cache**: the jobs install from the registry, since a cache the default branch's other
  workflows can write would reach the signed app.
- **The gate runs on Linux, before the macOS runner starts**, which costs about ten times the
  minutes. A dry run reports what a real run would refuse instead of stopping, and still signs,
  notarizes, and assumes the role, which proves the secrets and the trust before a real run needs
  them.
- <a id="version-gate"></a>**The gate reads the published feed and refuses the same or an older
  version.** A feed it cannot read stops the run, so a network error never lets an old version out.
  A 404 is nothing published; a 403 is only on a channel's first release, run with `first_release`,
  since a bucket that may not be listed answers 403 for a missing file, and so does every file once
  its reads break.
- **One run per channel at a time** (`concurrency`): a second waits, then finds the version
  published and stops.
- **Actions are pinned to a commit**, with the tag in a comment, and the checkout keeps no
  credentials.

The gate's step, run against stub feeds (`exit=1` is a refusal):

```text
feed      channel ref                 dry  first  result
1.3.9     prod    refs/heads/release  no   no     exit=0 prod 1.4.0 (published: 1.3.9)
none 403  dev     refs/heads/main     no   no     exit=1 the dev feed answered HTTP 403
none 403  dev     refs/heads/main     no   yes    exit=0 dev 1.4.0 (published: nothing)
1.4.0     dev     refs/heads/main     no   no     exit=1 dev already has 1.4.0
1.5.0     dev     refs/heads/main     no   no     exit=1 dev already has 1.5.0
HTTP 500  dev     refs/heads/main     no   no     exit=1 cannot check the version: HTTP 500
garbled   dev     refs/heads/main     no   no     exit=1 cannot read the version in the dev feed
1.3.9     prod    refs/heads/main     no   no     exit=1 prod releases from release, not main
1.4.0     dev     refs/heads/main     yes  no     exit=0 warning: a real run stops here
none 403  dev     refs/heads/main     yes  no     exit=0 warning: a real run stops here
HTTP 500  dev     refs/heads/main     yes  no     exit=0 warning: a real run stops here
```

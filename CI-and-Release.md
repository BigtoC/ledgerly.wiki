# CI, release and documentation site

Five workflows under `.github/workflows/` cover the whole shipping pipeline, plus a
sixth that maintains this wiki. Nothing deploys anywhere except through them: the
Android APKs users install come from `android-release.yml`, the public website at
`https://ledgerlylab.com` comes from `github-pages.yml`, and every change to `main`
has to pass the three parallel jobs of `check.yml` unless its path filter skips it.

| Workflow | Trigger | What it proves |
|---|---|---|
| `check.yml` | PRs and pushes to `main`, minus docs-only, site-only and `.github/scripts/**`-only changes | Generated code is current, formatting/analysis/lint are clean, architecture and tests pass, Android compiles |
| `android-release.yml` | Any tag push | The tag matches `pubspec.yaml`, and split signed APKs plus SHA-256 checksums are attached to a GitHub Release |
| `ios-nightly.yml` | PRs touching `pubspec.yaml`, `pubspec.lock` or `ios/**`, plus manual dispatch | The iOS debug build compiles, needs no CocoaPods, and embeds SQLite |
| `site-check.yml` | PRs and pushes touching `site/**` and the site's inputs | The Astro site installs from the lockfile, audits, tests, type-checks and builds |
| `github-pages.yml` | Push to `main` (except `.github/scripts/**`), a completed `Android release` run, manual dispatch | The site builds and deploys to GitHub Pages |
| `openwiki-update.yml` | Sundays 22:00 UTC and manual dispatch, on `main` only | Nothing ships: it updates the wiki's source branch and republishes the rendered pages to the wiki |

## `check.yml`: three parallel jobs

`check.yml` runs on `pull_request` and on `push` to `main`, and every job pins
`flutter-version: 3.50.3` on the `stable` channel with `cache: true`, runs
`flutter pub get --enforce-lockfile`, and has a 30-minute timeout. A `concurrency`
group of `ci-${{ github.ref }}` with `cancel-in-progress: true` means a new push to
the same branch or PR cancels the run already in flight.

Because generated files are committed (see
[Build, code generation and dependency hygiene](Build-and-Codegen)), only the
Analyse job runs `build_runner`; the Test and Android jobs use the committed
`.g.dart` / `.freezed.dart` files exactly as they are.

```mermaid
flowchart TD
    P["PR or push to main"] --> S{"Changed files only in docs, md, site, .github/scripts or site workflows"}
    S -->|"yes"| SKIP["check.yml skipped"]
    S -->|"no"| J1["Analyse job"]
    S -->|"no"| J2["Test job"]
    S -->|"no"| J3["Android APK builds job"]
    J1 --> A1["pub get --enforce-lockfile"] --> A2["build_runner, then fail if git status is dirty"] --> A3["dart format --set-exit-if-changed"] --> A4["dart analyze --fatal-infos, fail on analyzer plugin error"] --> A5["tool/check_riverpod_lint.sh probe"]
    J2 --> T1["flutter test test/unit/architecture/"] --> T2["flutter test -j nproc"]
    J3 --> B1["check the four signing secrets"] --> B2{"all four present"}
    B2 -->|"yes"| B3["signed release APK, android-arm64"]
    B2 -->|"no"| B4["debug APK, android-arm64"]
```

Caption: the path filter, the three jobs, and the ordered gates inside each.

### Path filter

Both triggers ignore `docs/**`, `**/*.md`, `site/**`,
`.github/workflows/github-pages.yml`, `.github/workflows/site-check.yml` and
`.github/scripts/**`. A PR that only touches markdown, documentation, the website
or the wiki converter script therefore skips the Flutter gates entirely; a
site-only change is covered by `site-check.yml` instead.

`.github/scripts/**` is ignored here and by `github-pages.yml`, and the two
remaining PR workflows (`site-check.yml`, `ios-nightly.yml`) use whitelists that
do not mention it, so a change confined to that directory triggers **no** workflow
at all. Such a change needs neither the Flutter gates nor a site redeploy — and
`openwiki_to_github_wiki.mjs` is first exercised by the next `openwiki-update.yml`
run, so review it with that in mind. The OpenWiki workflow's own pull request
touches only `AGENTS.md` (and `CLAUDE.md` when present), both of which match
`**/*.md`, so it falls under the same ignore list.

### Analyse

Four gates, in order, so a stale generated file fails before the slower steps run:

1. **Generated-code drift.** `dart run build_runner build --delete-conflicting-outputs`,
   then `git status --porcelain`. Any output — a modified or newly created
   generated file — prints the status and fails with `Generated files are stale`.
   This is the enforcement of the "commit the regenerated files with the source
   change" rule.
2. **Formatting.** `dart format --output=none --set-exit-if-changed .`
3. **Static analysis.** `set -o pipefail` plus
   `dart analyze --fatal-infos 2>&1 | tee analyze.log`, followed by a grep for
   `error occurred while executing an analyzer plugin`, which fails the job. The
   job deliberately uses `dart analyze` rather than `flutter analyze`: the former
   waits for the `riverpod_lint` analysis-server plugin configured under
   `plugins:` in `analysis_options.yaml`, so its diagnostics are reported every
   run, and `--fatal-infos` keeps info-level lints fatal. A plugin that loads but
   then crashes prints a message instead of diagnostics, hence the explicit grep.
4. **Riverpod lint probe.** `tool/check_riverpod_lint.sh` writes a throwaway
   `lib/riverpod_lint_probe.dart` (`RiverpodLintProbe extends Notifier<int>` with a
   public `count` field), runs `dart analyze` on that one file, and requires the
   `avoid_public_notifier_properties` diagnostic to appear; the file is deleted by
   a `trap`. A `riverpod_lint` version that cannot resolve on the current Dart SDK
   is skipped *silently*, so a clean `dart analyze` alone does not prove the plugin
   ran. A failure to see the deliberate violation fails the job and points at the
   version pin.

### Test

1. `flutter test test/unit/architecture/` — the layer-boundary check whose rules and
   `baseline:` of known violations live in `import_analysis_options.yaml`. It fails
   on a new violation or on a baseline entry that no longer occurs. See
   [Layer boundaries](Layer-Boundaries).
2. `flutter test -j "$(nproc)" --reporter expanded` — the full suite. The `-j` is
   deliberate: without it, `package:test` starts half as many test processes as the
   runner has CPUs, leaving half the machine idle.

The boundary test runs twice on purpose (its own step for a fast, legible signal,
then again inside the full suite). Note that this job runs in parallel with
Analyse, so a boundary violation does not stop the analysis job.

### Android APK builds

The job is a compile check, not a publishing step: it never uses
`actions/upload-artifact`, which is pinned by
`test/unit/app/android_release_signing_test.dart` because release APKs ship only
from `android-release.yml`.

- It sets up JDK 21 (Temurin, Gradle cache) alongside Flutter.
- A `check-secrets` step marks `available=true` only when **all four** of
  `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD` and `STORE_PASSWORD` are non-empty.
- When they are, it base64-decodes the keystore to `android/app/ledgerly-release.jks`
  and writes `android/key.properties` with `storeFile=ledgerly-release.jks`, then
  builds `flutter build apk --release`.
- When any secret is missing (the case for forks and Dependabot-style PRs), it builds
  `flutter build apk --debug` instead, so the job still compiles something.

Both branches pass `--target-platform android-arm64` and
`--dart-define=FOREX_API_URL=${{ vars.FOREX_API_URL }}`. Restricting the ABI skips
compiling arm and x64 and keeps the gate fast; release tags still build every ABI.
The dart-define supplies the exchange-rate endpoint read through
`String.fromEnvironment('FOREX_API_URL')` (see
[Exchange rates](Exchange-Rates)). On the Gradle side,
`android/app/build.gradle.kts` raises a `GradleException` when a task name contains
`release` and `android/key.properties` is missing, so a misconfigured release build
fails instead of silently signing with the debug key.

## `android-release.yml`: the release contract

The workflow triggers on a push of **any** tag and requests `contents: write`. Its
single `release-apk` job fails fast unless the tag is a real release of the version
in `pubspec.yaml`.

### The version-match gate

```bash
pubspec_version=$(sed -n 's/^version:[[:space:]]*\([^+[:space:]]*\).*/\1/p' pubspec.yaml)
tag_version="${GITHUB_REF_NAME#v}"
```

The regex drops an optional `+build` suffix and any trailing comment, and the tag's
leading `v` is stripped. Anything other than an exact string match fails with an
error annotation on `pubspec.yaml` telling you to bump the version and re-tag. The
consequences for a releaser:

- The tag must be `vX.Y.Z`, and `version:` in `pubspec.yaml` must be `X.Y.Z` (today
  `0.11.0`). A `+build` suffix in `pubspec.yaml` is tolerated; it is not part of the
  tag.
- Bumping the version and creating the tag are two separate commits: the tag has to
  be pushed after the bump, and the failing run cannot be "fixed" by re-running it.

A second, independent guard lives in the asset-preparation step: `${GITHUB_REF_NAME}`
must match `^v[0-9]+\.[0-9]+\.[0-9]+$`, or the run exits with
`Unexpected ref name`. That is what keeps non-release tags from producing oddly
named APKs.

### Build, rename, checksum, upload

1. JDK 21, Flutter 3.50.3, `flutter pub get --enforce-lockfile`, then
   `dart run build_runner build --delete-conflicting-outputs`. Unlike `check.yml`,
   the release job regenerates code and does not diff it.
2. Signing is unconditional: the keystore is decoded to `android/keystore.jks` and
   `android/key.properties` is written with `storeFile=../keystore.jks`. Note this
   differs from `check.yml`, which uses `ledgerly-release.jks` inside `android/app/`.
   With no secrets configured the properties file gets empty values and the Gradle
   release check fails the build.
3. `flutter build apk --release --split-per-abi
   --dart-define=FOREX_API_URL=${{ vars.FOREX_API_URL }}` produces one APK per ABI.
4. Each `build/app/outputs/flutter-apk/app-*-release.apk` is renamed to
   `ledgerly-${GITHUB_REF_NAME}-${abi}.apk`, where the ABI is derived by stripping
   the `app-` prefix and the `-release.apk` suffix. An empty file list fails the run.
5. `shasum -a 256 ledgerly-${GITHUB_REF_NAME}-*.apk` is written to
   `ledgerly-${GITHUB_REF_NAME}-checksums.txt`.
6. `softprops/action-gh-release` creates the release and uploads every
   `ledgerly-<tag>-*.apk` plus the checksums file.

```mermaid
flowchart TD
    TAG["Push tag vX.Y.Z"] --> GATE{"tag version equals pubspec version"}
    GATE -->|"no"| FAIL["Run fails, nothing published"]
    GATE -->|"yes"| BUILD["flutter build apk --release --split-per-abi"] --> RENAME["rename to ledgerly-vX.Y.Z-abi.apk"] --> SUM["shasum -a 256 into ledgerly-vX.Y.Z-checksums.txt"] --> REL["GitHub Release assets"]
    REL --> APP["AppUpdateRepository matches ledgerly-tag-abi.apk and reads GitHub digest"]
    REL --> SITE["ApkDownloadCard classifies -abi.apk and links -checksums.txt"]
    REL --> RUN["workflow_run triggers github-pages.yml"]
```

Caption: the release path and the three consumers of the published asset names.

### Why the asset names matter

The names produced by step 4 are a contract with two independent readers, and both
derive behaviour from the string:

- **The app.** `AppUpdateRepository.findUpdate` looks only for
  `ledgerly-${release.tagName}-$abi.apk`, with `abi` from its ABI map
  (`arm64-v8a`, `armeabi-v7a`, `x86_64`). A release without that exact name is
  treated as "no update for this device". The client prefers GitHub's own per-asset
  `digest` over the local `-checksums.txt` asset — the checksums file is for humans.
  Details on [In-app update check and APK install](App-Update).
- **The website.** `site/src/lib/apk-release.ts` classifies any `.apk` asset whose
  lowercased name contains `-<abi>.apk`, prefers `arm64-v8a` then `armeabi-v7a` then
  `x86_64` for the primary download button, and `ApkDownloadCard.astro` links the
  asset whose name ends with `-checksums.txt` as "View SHA-256 checksums".

Renaming the outputs in this workflow — or switching away from `--split-per-abi` —
breaks the in-app updater, the download card, or both.

## `ios-nightly.yml`: an unscheduled iOS compile gate

Despite the name it has no `schedule:` trigger. It runs on `workflow_dispatch` and
on PRs to `main` that change `pubspec.yaml`, `pubspec.lock`, `ios/**` or the
workflow file itself. `pubspec.lock` is in the filter so a lockfile-only dependency
upgrade still builds, because a package upgrade can change which native code ends
up in `Runner.app`.

On `macos-latest` (30-minute timeout) it runs `flutter pub get --enforce-lockfile`,
`dart run build_runner build --delete-conflicting-outputs`, then
`flutter build ios --no-codesign --debug`, followed by two assertions:

1. **No `ios/Podfile`.** Every iOS plugin in the graph ships a `Package.swift`, so
   the project uses Swift Package Manager only and has no CocoaPods integration. If
   `flutter build ios` creates `ios/Podfile`, a CocoaPods-only plugin has been added
   and the job fails so that change is made on purpose. Accepting CocoaPods means
   committing the generated Podfile and the `Pods-Runner` includes in
   `ios/Flutter/{Debug,Release}.xcconfig`, and removing this check.
2. **`sqlite3.framework` is embedded.** The job lists
   `build/ios/iphoneos/Runner.app/Frameworks` and requires
   `sqlite3.framework/sqlite3` to exist. `sqlite3` 3.x ships SQLite as a build-hook
   code asset that Flutter embeds as a framework; without it the app cannot open its
   database at startup.

No signing identity, secrets or artifacts are involved: it is a compile and packaging
check that keeps iOS-only breakage from surfacing at release time.

## The Astro site

`site/` is a Starlight (Astro) site with `packageManager: yarn@4.13.0` and five
scripts in `site/package.json`: `dev` (`astro dev`), `build` (`astro build`),
`preview` (`astro preview`), `check` (`astro check`) and `test` (`vitest run`).
`astro.config.mjs` sets `site: 'https://ledgerlylab.com'` with no `base`,
because GitHub Pages serves it from the custom domain root — a sub-path base would
404 every stylesheet, script and image. `site/src/lib/site-config.test.ts` pins
exactly that.

### `site-check.yml`

A whitelist filter, the mirror image of `check.yml`'s blacklist: it runs for PRs and
pushes that touch `site/**`, `README.md`, `.gitignore`,
`.github/workflows/site-check.yml`, `github-pages.yml` or `android-release.yml`
(the release workflow is included because the site's download card depends on the
asset names it produces). The `validate` job, with `contents: read`, does:

1. Node 22, `corepack enable` and `corepack prepare yarn@4.13.0 --activate`, then a
   Yarn cache keyed on `hashFiles('site/yarn.lock')`.
2. `yarn --cwd site install --immutable` — fails if `site/yarn.lock` would have to
   change, so a `package.json` edit must land with its lockfile update.
3. `yarn --cwd site npm audit --severity high` — fails on high or critical
   advisories in the site's dependency tree.
4. `yarn --cwd site test` — the Vitest suites in `site/src/lib/`: APK asset
   classification and primary-asset preference in `apk-release.test.ts`, and the
   custom-domain configuration in `site-config.test.ts`.
5. `yarn --cwd site check` — `astro check` type-checks the `.astro` and TS sources.
6. `yarn --cwd site build` — a full production build of the site.

Running the same four commands locally is the documented contributor loop:
`corepack enable`, then `yarn --cwd site install --immutable`, `test`, `check`,
`build`.

### `github-pages.yml`

The deploy workflow runs on a push to `main`, on `workflow_dispatch`, and on
`workflow_run` for the `Android release` workflow's `completed` event. Its push
trigger ignores `.github/scripts/**`, so a commit that only edits the wiki's
converter script — a path the site never reads — does not redeploy Pages. Because
`workflow_run` fires whatever the release run's conclusion was, both the `build` and
`deploy` jobs carry
`if: github.event_name != 'workflow_run' || github.event.workflow_run.conclusion == 'success'`,
so a failed release never redeploys the site. The dependency exists because
`ApkDownloadCard.astro` fetches
`https://api.github.com/repos/BigtoC/ledgerly/releases/latest` **at Astro build
time** to link the current APKs; without the `workflow_run` trigger a new release
would not appear on the site until the next push to `main`.

- The `build` job repeats the Node 22, Corepack/Yarn 4.13.0 and Yarn cache setup,
  then delegates the actual build to `withastro/action@v6` with `path: ./site`. Unlike
  `site-check.yml` it does not run `npm audit`, `yarn test` or `astro check`; those
  are the check workflow's job.
- The `deploy` job `needs: build`, runs in the `github-pages` environment, and
  requests `pages: write` and `id-token: write` to run `actions/deploy-pages@v5`.
- A `concurrency` group of `github-pages` with `cancel-in-progress: true` serialises
  deploys, so only one Pages deployment is in flight.

If the release fetch fails during the build, `ApkDownloadCard.astro` swallows the
error and renders a "Download from GitHub Releases" fallback link instead, so a
GitHub API hiccup degrades the card rather than failing the deploy.

## `openwiki-update.yml`: publishing this wiki

The sixth workflow maintains documentation rather than shipping code. It runs on a
Sunday 22:00 UTC `schedule:` and on `workflow_dispatch`, and its single `update`
job is gated on `github.ref == 'refs/heads/main'` so a run from another branch can
never publish that branch's unmerged docs.

It treats the GitHub wiki as a publishing target, not the repository:

- **Sources live on the wiki, not here.** The OpenWiki tree is the
  `openwiki-source` branch of this repository's GitHub wiki; the workflow checks
  that branch out at `openwiki/`, which is gitignored, and pushes the updated
  sources back to `openwiki-source`.
- **Pages are pushed straight to the wiki's `master`.** A separate step renders the
  updated tree into flat wiki pages with
  `.github/scripts/openwiki_to_github_wiki.mjs` and pushes them to `master`, the
  branch GitHub serves as the wiki. No page content is staged in this repository
  or reviewed through a pull request.
- **The only pull request covers agent instructions.** When OpenWiki rewrites its
  managed block in `AGENTS.md` (and `CLAUDE.md`, when present), the workflow opens
  a PR on branch `openwiki/update` from
  `peter-evans/create-pull-request`. Page edits are already published by then.

### Optional LangSmith tracing

The `openwiki code --update` run can be traced with LangSmith. Tracing is off unless
a repository configures it:

- **Tracing is gated on the secret existing.** `LANGSMITH_TRACING` is set from the
  expression `secrets.OPENWIKI_LANGSMITH_API_KEY != ''`, so a repository with no
  `OPENWIKI_LANGSMITH_API_KEY` never turns tracing on. The gate is what keeps a
  missing key from filling the log with upload errors, because tracing without a
  key fails every upload with a 401.
- **The trace target is fixed.** When the key is present it is passed as
  `LANGSMITH_API_KEY` and the run is traced to the project `ledgerly-openwiki`, a
  literal in the workflow's `env:` block rather than a configurable setting.
- **A non-US region is opt-in.** The optional `OPENWIKI_LANGSMITH_ENDPOINT`
  repository variable selects a non-US LangSmith region; unset means US. It is
  exported as `LANGSMITH_ENDPOINT` only when non-empty, because the LangSmith SDK
  takes an empty `LANGSMITH_ENDPOINT` as the API URL.

See [Wiki publishing](Wiki-Publishing) for the pipeline's internals: the
`.github/scripts/openwiki_to_github_wiki.mjs` flattening and link-rewriting rules,
the skip check against `.last-update.json`, and the full settings table for the
`openwiki code --update` run — its model, endpoint and tracing variables and
secrets.

## Reproducing CI locally

```bash
flutter pub get --enforce-lockfile
dart run build_runner build --delete-conflicting-outputs   # then check git status
dart format --output=none --set-exit-if-changed .
dart analyze --fatal-infos
tool/check_riverpod_lint.sh
flutter test test/unit/architecture/
flutter test -j "$(nproc)" --reporter expanded
flutter build apk --debug --target-platform android-arm64 \
  --dart-define=FOREX_API_URL=<url>
```

For the site, `corepack enable` then `yarn --cwd site install --immutable`,
`yarn --cwd site npm audit --severity high`, `yarn --cwd site test`,
`yarn --cwd site check`, `yarn --cwd site build`.

## Related pages

- [Build, code generation and dependency hygiene](Build-and-Codegen) — the generator commands the Analyse job re-runs, and the committed `pubspec.lock` that `--enforce-lockfile` pins.
- [Layer boundaries](Layer-Boundaries) — the rules the Test job's first step enforces, and its `baseline:` list.
- [In-app update check and APK install](App-Update) — the client that consumes the release asset names and digests.
- [Exchange rates](Exchange-Rates) — the `FOREX_API_URL` value passed into the APK builds.
- [Wiki publishing](Wiki-Publishing) — the `openwiki-update.yml` pipeline that owns the wiki's source branch, the page converter and the agent-instruction pull request.


<details>
<summary>Sources (18 files at <code>35466e5</code>)</summary>

- [`.github/workflows/android-release.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/android-release.yml)
- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/check.yml)
- [`.github/workflows/github-pages.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/github-pages.yml)
- [`.github/workflows/ios-nightly.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/ios-nightly.yml)
- [`.github/workflows/openwiki-update.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/openwiki-update.yml)
- [`.github/workflows/site-check.yml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.github/workflows/site-check.yml)
- [`.gitignore`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/.gitignore)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/AGENTS.md)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/analysis_options.yaml)
- [`docs/architecture/dependencies.md`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/docs/architecture/dependencies.md)
- [`lib/data/repositories/app_update_repository.dart`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/lib/data/repositories/app_update_repository.dart)
- [`site/astro.config.mjs`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/site/astro.config.mjs)
- [`site/package.json`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/site/package.json)
- [`site/src/components/ApkDownloadCard.astro`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/site/src/components/ApkDownloadCard.astro)
- [`site/src/lib/apk-release.ts`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/site/src/lib/apk-release.ts)
- [`site/src/lib/site-config.test.ts`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/site/src/lib/site-config.test.ts)
- [`test/unit/app/android_release_signing_test.dart`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/test/unit/app/android_release_signing_test.dart)
- [`tool/check_riverpod_lint.sh`](https://github.com/BigtoC/ledgerly/blob/35466e5a5c7319f8198408f0489e1b20d8dd3251/tool/check_riverpod_lint.sh)

</details>

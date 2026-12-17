# Files

- [Build, code generation and dependency hygiene](build-and-codegen.md) - The generator commands a contributor must run (build_runner, drift_dev schema dump and generate, l10n on pub get, flutter_native_splash:create), why every edit to a file with a generated part needs build_runner, and the dependency, asset and platform-folder rules that keep the build reproducible.
- [CI, release and documentation site](ci-and-release.md) - The GitHub Actions gates that guard Ledgerly — check.yml's Analyse, Test and Android APK jobs, the tag-driven android-release.yml release contract and its version-match gate, ios-nightly.yml's Podfile and sqlite3.framework checks, and the Astro site's check and GitHub Pages deploy workflows.

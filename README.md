# flutter-ci

Reusable GitHub Actions CI for Dart and Flutter repositories (both single-package repos and `packages/*/` monorepos), with test bundling, balanced sharding, import-graph test selection, and LCOV merging.

## Features

- **Automatic `public` vs `private` repo preset (`mode: auto`):**
  - **Public repos** (unlimited free GitHub Actions minutes): full parallelism (`max-runners: 14`), full sharded tests, and `--coverage` + Codecov on every PR and `main` push.
  - **Private repos** (2,000 free Linux min/month cap): Draft PRs run `Analyze` only; Ready PRs run symbol-pruned **Test Impact Analysis (TIA)** with bundled tests and `--no-coverage`; merges to `main` run the full sharded suite (`max-runners: 5`) + `--coverage` + Codecov.
- **Parallel `Analyze` and `Test`:** tests start immediately after change detection without waiting on analysis.
- **Test Barrel Bundling (`tool/ci/run_shard.py`):** bundles safe `*_test.dart` files under `.dart_tool/ci_bundles/` (outside `test/` so reflection/mirror tests stay untouched), cutting VM startup and `--coverage` overhead drastically.
- **Automatic Standalone Isolation (`tool/ci/discover.py`):** preserves unbundled execution for `leak_tracker` (`forceGC` / `expectAllFreed` / `LeakTesting.settings =`), `Process.run`, `defineReflectiveSuite`, `goldenFileComparator`, `Platform.script`, `HttpOverrides.global`, per-directory `flutter_test_config.dart`, and `@Tags(['standalone'])` / `@Tags(['no_bundle'])` / `@Tags(['skip_very_good_optimization'])`.
- **Symbol-Pruned Dart Import-Graph TIA (`tool/ci/impact.py`):** traces `import`, `export`, and `part` / `part of` graphs with barrel symbol pruning and conservative fallbacks (`extension`, `pubspec.yaml`, `flutter_test_config.dart`, deleted files, assets, `lib/`-scanning hygiene/mirror tests, and `>= 65%` blast radius).
- **Pure-Python LCOV Merger (`tool/ci/merge_lcov.py`):** merges shard `lcov.info` files in `<1s` without `apt-get install lcov`.

## Quick Start

### Standard Caller Workflow (Single-Package or Monorepo, Public or Private)

Add `.github/workflows/ci.yml` to any Flutter or Dart repository:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: koiralapankaj7/flutter-ci/.github/workflows/dart-flutter-ci.yml@v1
    with:
      flutter-version-file: .fvmrc # omit if using latest Flutter stable
    secrets: inherit
```

### With a Required `CI / CI` Branch-Protection Check

```yaml
jobs:
  pipeline:
    uses: koiralapankaj7/flutter-ci/.github/workflows/dart-flutter-ci.yml@v1
    with:
      enable-gate: false
    secrets: inherit

  ci-status:
    name: CI
    needs: [pipeline]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - run: test "${{ needs.pipeline.result }}" = "success"
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `mode` | `auto` | `auto` (detects `github.event.repository.private`), `public`, or `private` |
| `flutter-channel` | `stable` | Flutter channel when `flutter-version` and `flutter-version-file` are empty |
| `flutter-version` | `""` | Optional pinned Flutter version |
| `flutter-version-file` | `""` | Optional path to `.fvmrc`, `.fvm/fvm_config.json`, or `pubspec.yaml` |
| `dart-sdk` | `stable` | Dart SDK version for pure-Dart packages |
| `exclude-tags` | `golden,perf` | Test tags excluded via `-x` |
| `config-file` | `.github/ci-test-config.json` | Optional per-repo weights, slices, and `global_trigger_packages` |
| `max-runners` | `0` | `0` = auto (`14` public, `5` private) |
| `coverage-mode` | `auto` | `auto` (`always` public, `main-only` private), `always`, `main-only`, or `never` |
| `tia-mode` | `auto` | `auto` (`never` public, `pr-only` private), `pr-only`, or `never` |
| `tia-threshold` | `0.65` | Promote TIA to full sharded suite when impacted ratio >= threshold |
| `skip-tests-on-draft` | `auto` | `auto` (`false` public, `true` private), `true`, or `false` |
| `enable-gate` | `true` | Set `false` when the caller defines its own status check job |
| `cache-pub` | `true` | Cache `~/.pub-cache` and try `--offline` pub get first |
| `run-all` | `false` | Force analyzing and full sharded testing of all default packages |

## Optional `.github/ci-test-config.json`

```json
{
  "max_total_runners": 14,
  "global_trigger_packages": ["pkg_a", "pkg_b"],
  "packages": {
    "pkg_a": {
      "slices": [
        { "file": "test/heavy_fuzz_test.dart", "shards": 3, "weights": [40, 40, 40] }
      ],
      "weights": {
        "test/slow_test.dart": 30
      }
    }
  }
}
```

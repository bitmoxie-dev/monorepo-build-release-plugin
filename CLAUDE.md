# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Gradle plugin (Kotlin) that optimizes CI/CD build times in multi-module projects by detecting which Gradle projects have changed based on git history, including transitive dependents.

## Build & Test Commands

```bash
./gradlew build                  # Full build
./gradlew unitTest               # Unit tests only
./gradlew integrationTest        # Integration tests only
./gradlew functionalTest         # Functional tests only
./gradlew check                  # All tests + validation
./gradlew publishToMavenLocal    # Publish to local Maven repo
./gradlew validatePlugins        # Validate plugin descriptor
```

To run a single test class, use the `--tests` filter:
```bash
./gradlew unitTest --tests "io.github.doughawley.monorepo.build.git.GitChangedFilesDetectorTest"
./gradlew functionalTest --tests "io.github.doughawley.monorepo.build.functional.PrintChangedFunctionalTest"
```

After running tests, check results in `build/reports/tests/*/index.html` or `build/test-results/*/*.xml` for details.

## Architecture

The plugin follows a data-flow pipeline executed during the Gradle configuration phase (`projectsEvaluated`):

```
GitRepository  →  GitChangedFilesDetector  →  ProjectFileMapper  →  ProjectMetadataFactory  →  MonorepoProjects  →  Extension / Tasks
(git diff/ls-files)   (combine + filter)        (file → project)      (dependency graph)         (transitive deps)     (results stored)
```

**Key classes** (all under `src/main/kotlin/io/github/doughawley/monorepo/`):

| Class | Role |
|---|---|
| `MonorepoBuildReleasePlugin` | Plugin entry point; registers all extensions and tasks; triggers metadata computation in `projectsEvaluated` |
| `MonorepoExtension` | Root-level DSL wrapper (`monorepo { build { } release { } }`) |
| `MonorepoProjectExtension` | Per-subproject DSL wrapper (`monorepoProject { build { } release { } }`) |
| `build/MonorepoBuildExtension` | Inner build config (`lastSuccessfulBuildTag`, `includeUntracked`, `excludePatterns`, `resolvedBaseRef`) and internal metadata storage |
| `build/task/PrintChangedProjectsTask` | Reads pre-computed metadata from extension and outputs results |
| `build/ChangedProjectsPrinter` | Formats the `printChanged` report text: directly changed vs. transitively affected projects, and the root-triggered all-affected note |
| `build/git/GitRepository` | Shields callers from raw git command construction; runs `git diff`, `git diff --cached`, `git ls-files`, `git ls-remote`, and `git fetch` against the repository root |
| `build/git/GitChangedFilesDetector` | Combines `GitRepository`'s ref-diff, working-tree, staged, and untracked results into one changed-file set; applies exclude patterns |
| `build/domain/ProjectFileMapper` | Maps changed file paths to Gradle project paths |
| `build/domain/ProjectMetadataFactory` | Builds dependency graph by introspecting Gradle `ProjectDependency` objects |
| `build/domain/RootChangeImpactResolver` | Decides whether root-level changed files match the build-configuration allow-list (`settings.gradle(.kts)`, `buildSrc/**`, etc.), forcing every project to be treated as affected |
| `build/domain/MonorepoProjects` | Container for all project metadata; computes changed projects with transitive dependency resolution |
| `build/domain/ProjectMetadata` | Immutable data model; `hasChanges()` traverses transitive deps; `getTransitiveDependencies()` returns all upstream dep paths |
| `release/MonorepoReleaseExtension` | Release configuration DSL (`globalTagPrefix`, `primaryBranchScope`) |
| `release/task/ReleaseTask` | Creates versioned git tag for a subproject (patch releases from release branches) |
| `release/git/GitTagScanner` | Finds the most recent version tag or release branch for a project prefix |
| `release/git/GitReleaseExecutor` | Pushes tags and release branches via git; supports atomic multi-ref push |
| `release/git/ReleaseBranchCreator` | Two-phase release branch creation: create locally → `git push --atomic` → rollback on failure; scans tags and branches for version resolution |
| `build/git/LastSuccessfulBuildTagUpdater` | Force-updates and pushes the last-successful-build tag after successful builds |
| `git/GitCommandExecutor` | Low-level `ProcessBuilder` wrapper for executing git commands |

**Root project special case**: The root project is marked as changed only when files in the root directory (not inside any subproject directory) have changed.

**Results are stored** in `MonorepoBuildExtension` via `monorepoProjects` (full metadata) and `allAffectedProjects` (set of affected project paths) for use by downstream tasks.

## Test Structure

- **Unit tests**: `src/test/unit/kotlin/` — fast, isolated Kotest tests
- **Integration tests**: `src/test/integration/kotlin/` — tests against a real git backend (no Gradle TestKit)
- **Functional tests**: `src/test/functional/kotlin/` — Gradle TestKit tests that create real temporary projects with git repositories

The functional tests use a standard 5-module dependency tree (`common-lib` ← `module1`, `module2` ← `app1`, `app2`) created by `StandardTestProject` and `TestProjectBuilder`.

**Functional test file convention**: one file per task. All scenarios for a given task live in its file regardless of what behaviour they exercise. Current files:

| File | Task |
|---|---|
| `PrintChangedFunctionalTest.kt` | `printChanged` |
| `BuildChangedFunctionalTest.kt` | `buildChanged` |
| `MonorepoPluginConfigurationTest.kt` | `printChanged` (configuration/exclude scenarios) |
| `MonorepoPluginHierarchyNodeFunctionalTest.kt` | `printChanged` (intermediate hierarchy nodes, e.g. `:apps`, excluded from results) |
| `MonorepoPluginNestedProjectFunctionalTest.kt` | `printChanged` (three-level-deep project hierarchies, e.g. `:services:billing:api`) |
| `ReleaseTaskFunctionalTest.kt` | `release` (per-subproject) |
| `PerProjectBuildChangedFunctionalTest.kt` | `:sub:buildChanged` (per-subproject) |
| `ReleaseChangedFunctionalTest.kt` | `releaseChanged` |

## Code Style

- Always use block bodies with `{}` and explicit `return`; never expression bodies with `=`
- Prefer `val` over `var`; return empty collections instead of null
- Extract private methods >20 lines into separate focused classes
- Use `ProcessBuilder` (never `Runtime.exec()`) with exit code checks for all external processes
- Normalize file paths for cross-platform comparison (trailing slashes, `relativeTo()`)

## Testing Standards

Use Kotest FunSpec with Given/When/Then comments and Kotest matchers:

```kotlin
class MyTest : FunSpec({
    test("should do X when Y") {
        // given
        val input = ...
        // when
        val result = subject.process(input)
        // then
        result shouldBe expected
    }
})
```

Never use JUnit or `assertEquals` — use `shouldBe`, `shouldContain`, `shouldBeInstanceOf<T>()`, etc.

## Documentation & File Discipline

Only maintain `README.md`, `CHANGELOG.md`, and `CLAUDE.md`. Do not create summary files, migration guides, or status reports. Use KDoc for public APIs; keep inline comments minimal.

**Keep documentation current with every change.** When a change adds, removes, renames, or moves a class; changes a task's behavior, a DSL property, or a default; or changes which files/tests cover a given task, update the same change's `CLAUDE.md` architecture table, `README.md` configuration reference, and any affected KDoc in that same commit/PR — not as a follow-up. Do not leave a class undocumented in `CLAUDE.md`'s table or a behavior undocumented in `README.md` just because the change's primary goal was elsewhere.

## Release Process

Releases are automated by [release-please](https://github.com/googleapis/release-please) from [Conventional Commits](https://conventionalcommits.org) on `main` — never hand-edit `CHANGELOG.md`, bump the version, or create a release tag manually.

1. Merge commits to `main` with Conventional Commit prefixes (`feat:`, `fix:`, `docs:`, etc.); release-please reads these to determine the next version and changelog entries.
2. release-please keeps an open release PR on `main` that bumps the version in `build.gradle.kts` and the `x-release-please-version` marker in `README.md`, and updates `CHANGELOG.md`.
3. Merging that release PR makes `release-please-action` (in `.github/workflows/release-please.yml`) create the `vX.Y.Z` tag and GitHub Release, and run that workflow's own embedded `publish` job (`./gradlew build` + `publishPlugins`) in the same run.

> **Known issue:** `.github/workflows/release.yml` is intended to react to that tag push — running `./gradlew check`, attaching the jar to the release, and publishing — but it never actually fires. `release-please-action` creates the tag using the default `GITHUB_TOKEN`, and GitHub's anti-recursion rule means refs created that way don't trigger other workflows. Confirmed via `gh run list --workflow=release.yml` (zero runs ever, despite 20+ releases) and `gh release view <tag> --json assets` (no jar attached to any release). The embedded `publish` job in `release-please.yml` described above is the only thing that actually runs. It already runs the full test suite (`./gradlew build` depends on `check`, which is a superset — verified via `./gradlew build --dry-run`), but it attaches no jar to the release and writes no richer release body. Fixing the token so `release.yml` fires without also removing its duplicate `publishPlugins` step would make every release publish to the Gradle Plugin Portal twice.

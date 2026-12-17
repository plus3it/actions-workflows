# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository publishes reusable GitHub Actions workflows and one composite action for Plus3 IT repositories. Other repositories call them with `uses: plus3it/actions-workflows/.github/workflows/<name>.yml@<ref>`.

The reusable workflows are `lint.yml`, `test.yml`, `release.yml`, `test-salt-linux.yml`, `test-salt-windows.yml`, and `test-terrafirm-integration.yml`. The composite action is `.github/actions/release/action.yml`. The `local-*` workflows are the ones this repository runs on itself; they call the reusable ones.

Because other repositories depend on these files, treat input names, defaults, secret names, outputs, and runner labels as a public interface.

### What not to run

- Don't dispatch or trigger `local-release.yml` or `release.yml`. They create a GitHub release and tag. A person does that.
- Don't run the Terrafirm integration test (`test-terrafirm-integration.yml`). It runs on CodeBuild runners and launches real AWS resources through terrafirm. A person starts it from a caller repository.

### Checks you can run

- `make lint`: runs the tardigrade-ci lint targets, including yamllint and editorconfig checks.
- `make docker/run target=lint`: the same check in the pinned container, as `lint.yml` runs it.

### Files

- `.github/workflows/` — files without the `local-` prefix are reusable (`on: workflow_call`). Files with the `local-` prefix run on this repository.
- `.github/actions/release/action.yml` — composite action that creates a release. `release.yml` does not call it from this checkout. It sparse-checks-out this file from `plus3it/actions-workflows` into `.github/actions/release/` of the calling repository and then uses it.
- `tests/.gitkeep` — the only file in `tests/`.
- `Dockerfile` — only pins the tardigrade-ci image (`FROM plus3it/tardigrade-ci:0.34.0`).

### Caller-side requirements

Only what the files show:

- `test-terrafirm-integration.yml` runs on the runner labels `codebuild-p3-terrafirm-<run_id>-<run_attempt>` and `image-size:small`. The CodeBuild project's organization webhook must accept the job; see the naming bullets below.
- `test-salt-windows.yml` uses CodeBuild-hosted runner labels only when `salt-os-version` is exactly `windows-2019`: `codebuild-salt-build-<run_id>-<run_attempt>`, `image:windows-3.0`, and `image-size:medium`. Any other value of `salt-os-version` is used as the `runs-on` value unchanged (for example, a GitHub-hosted Windows runner name).
- `test-salt-linux.yml` takes `salt-os-version` as a number and only supports `8` and `9` (the image map holds `almalinux:8` and `almalinux:9`). It expects `./tests/requirements.txt` and `./tests/requirements-el{0}.txt` in the calling repository unless `salt-requirements-files` is overridden.
- `release.yml` requires the caller to pass the secret `release-token`. The README example maps it from `secrets.GH_RELEASES_TOKEN`. It reads the version from the `release-version` input, or, when that is empty, from `current_version` in the calling repository's `.bumpversion.cfg`.
- `release.yml` and `lint.yml` call `make` targets (`mockstack/up`, `mockstack/pytest`, `mockstack/clean`, and `docker/run target=<tardigradelint-target>`) in the calling repository.
- `test-terrafirm-integration.yml` sets `TF_VAR_user_formulas` from `github.event.repository.name` and the calling event, so it expects to run from a salt formula repository.
- The README and the `local-*` workflows show the trigger conditions callers use. The README says the `test-terrafirm-integration` caller defines its own triggers and test matrix.
- For `salt-os-version: windows-2019`, the CodeBuild webhook only starts builds for caller workflows named exactly `Run salt tests` (case-sensitive) in repositories whose names end in `-formula`. The webhook filters are configured outside this repository.
- For `test-terrafirm-integration.yml` called from a `-formula` repository, the caller workflow must be named exactly `Run terrafirm integration tests`. This also comes from the CodeBuild webhook filters, which are outside this repository.

### Testing

There are no tests an agent can run here. `tests/` holds only `.gitkeep`. `test.yml` is a reusable workflow that runs `make mockstack/up`, `make mockstack/pytest`, and `make mockstack/clean`; `local-test.yml` runs it on pull requests with the defaults. Run `make lint` instead. Changes to a reusable workflow cannot be exercised here; say so in your final report.

### CI/CD

- `local-lint.yml` ("Run lint and static analysis checks"): on `pull_request`, calls `lint.yml`. Cancels earlier runs for the same ref.
- `local-test.yml` ("Run test jobs"): on `pull_request`, calls `test.yml`. Cancels earlier runs for the same ref.
- `local-release.yml` ("Create GitHub Release"): on `workflow_dispatch`, and on push to `main` when `.bumpversion.cfg` changes. Calls `release.yml` with `secrets.GH_RELEASES_TOKEN` as `release-token`.
- `lint.yml` (reusable): job `tardigradelint` runs `make docker/run target="<tardigradelint-target>"` (default `lint`); job `actionlint` runs `reviewdog/action-actionlint`. Inputs `tardigradelint-enable` and `actionlint-enable` (default `true`) switch them off.
- `test.yml` (reusable): job `mockstacktest` runs the mock AWS stack targets. Inputs `mockstacktest-enable` and `mockstacktest-pytest-args` (default `-v`).
- `release.yml` (reusable): runs `lint.yml` and `test.yml`, then job `release` runs if both succeeded or were skipped. It sparse-checks-out the release action from `plus3it/actions-workflows`, then runs it. It exposes the output `release-condition`.
- `.github/actions/release/action.yml`: compares the latest tag from `git describe --abbrev=0 --tags` with the `release-version` input, or `current_version` in `.bumpversion.cfg` when the input is empty. If they differ, it creates a release named and tagged with that version through `softprops/action-gh-release`, with generated release notes, `target_commitish` set to `github.sha`, and `draft` and `prerelease` inputs.
- `test-salt-linux.yml`, `test-salt-windows.yml`, `test-terrafirm-integration.yml` (reusable): no workflow in this repository calls them. See "Caller-side requirements".
- Dependabot (`.github/dependabot.yml`) checks `github-actions` for `/` and `/.github/actions/*`, and `docker` for `/`, weekly.

### Releases

- `.bumpversion.cfg` sets `commit = True`, `tag = False`, and `message = Bumps version to {new_version}`. It also updates the `@<version>` refs in the `README.md` examples. Run `make bumpversion/patch` (or `minor` or `major`) to bump.
- `CHANGELOG.md` entries use the heading `### [x.y.z](https://github.com/plus3it/actions-workflows/releases/tag/x.y.z)`, then `**Released**: YYYY.MM.DD`, then `*   ` bullets. Dependency bumps go in a nested `Dependency Updates` list.
- Tags are plain versions with no `v` prefix (for example `1.11.1`). `local-release.yml` creates the tag and release after the bump merges to `main`.

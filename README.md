# actions-workflows
Repository of Plus3 IT reusable workflows for GitHub Actions.

This project publishes reusable workflows for the Plus3IT organization. All reusable
workflows are located in the directory [.github/workflows](.github/workflows).

* [lint](.github/workflows/lint.yml)
* [test](.github/workflows/test.yml)
* [test-salt-linux](.github/workflows/test-salt-linux.yml)
* [test-salt-windows](.github/workflows/test-salt-windows.yml)
* [test-terrafirm-integration](.github/workflows/test-terrafirm-integration.yml)
* [release](.github/workflows/release.yml)

The release logic is also available as a composite action. Only difference is that
the action does not execute the lint and test workflows.

* [release action](.github/actions/release)

Any workflow file that is not prefixed with `local-` is provided as a reusable
workflow. The `local-` workflow files are the workflows in use by _this_ project,
themselves using the reusable workflows. The `local-` workflows are also examples
of how the reusable workflows are expected to be invoked.

## Reusable workflows

### `lint`

Inputs:

* `actionlint-enable`: Controls whether to run the actionlint job. Defaults to
  `true`.
* `tardigradelint-enable`: Controls whether to run the tardigradelint job.
  Defaults to `true`.
* `tardigradelint-target`: Controls which tardigrade-ci Makefile target to run.
  Defaults to `lint`.

An example of calling the reusable `lint` workflow:

```yaml
name: Run lint and static analysis checks
on:
  pull_request:

# Cancel other lint workflows when source is updated
concurrency:
  group: lint-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    uses: plus3it/actions-workflows/.github/workflows/lint.yml@1.12.0
```

### `test`

Inputs:

* `mockstacktest-enable`: Controls whether to run the mockstacktest job. Defaults
  to `true`.
* `mockstacktest-pytest-args`: Passes PYTEST_ARGS to mockstacktest. Defaults to
  `-v`.

An example of calling the reusable `test` workflow:

```yaml
name: Run test jobs
on:
  pull_request:

# Cancel other test workflows when source is updated
concurrency:
  group: test-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

jobs:
  test:
    uses: plus3it/actions-workflows/.github/workflows/test.yml@1.12.0
```

### `test-salt-linux`

Reusable workflow for testing a salt formula on Linux. It runs in an AlmaLinux
container, installs salt from a salt repo file, then runs `state.show_sls` and
`state.sls` (with `mock=True`) for the given state.

Inputs:

* `salt-os-version`: **Required.** OS version to run the salt tests on. Either `8` or
  `9`.
* `salt-state`: **Required.** Salt state to execute.
* `salt-pillar-root`: **Required.** Relative path to the salt pillar to test.
* `salt-repo-version`: Version of the salt repo file to install, used to template
  `salt-repo-url`. Defaults to `v1.3.4`.
* `salt-repo-url`: URL to the salt repo file, `salt-repo-version` is templated as
  `{0}`. Defaults to
  `https://github.com/saltstack/salt-install-guide/releases/download/{0}/salt.repo`.
* `salt-requirements-files`: Space-separated list of paths to requirements files
  installed by yum, `salt-os-version` is templated as `{0}`. Defaults to
  `./tests/requirements.txt ./tests/requirements-el{0}.txt`.
* `salt-python-requirements-files`: Space-separated list of paths to python
  requirements files installed by salt-pip, `salt-os-version` is templated as
  `{0}`. Defaults to an empty string.

An example of calling the reusable `test-salt-linux` workflow:

```yaml
name: Run salt tests
on:
  pull_request:

jobs:
  salt-linux:
    strategy:
      matrix:
        salt-os-version:
          - 8
          - 9
    uses: plus3it/actions-workflows/.github/workflows/test-salt-linux.yml@1.12.0
    with:
      salt-os-version: ${{ matrix.salt-os-version }}
      salt-state: example
      salt-pillar-root: ./tests/pillar/
```

### `test-salt-windows`

Reusable workflow for testing a salt formula on Windows. It installs the salt
minion, then runs `state.show_sls` and `state.sls` (with `mock=True`) for the
given state.

Inputs:

* `salt-os-version`: **Required.** Runner to run the tests on. The value
  `windows-2019` runs on a CodeBuild-hosted runner. Any other value is used as a
  GitHub-hosted runner label.
* `salt-state`: **Required.** Salt state to execute.
* `salt-pillar-root`: Relative path to the salt pillar to test. Defaults to an
  empty string.
* `salt-installer-url`: URL to the salt installer, `salt-version` is templated as
  `{0}`. Defaults to
  `https://packages.broadcom.com/artifactory/saltproject-generic/windows/{0}/Salt-Minion-{0}-Py3-AMD64-Setup.exe`.
* `salt-version`: Version of salt to install. Defaults to `3006.10`.
* `salt-python-requirements-files`: Space-separated list of paths to python
  requirements files installed by salt-pip, `salt-os-version` is templated as
  `{0}`. Defaults to an empty string.

An example of calling the reusable `test-salt-windows` workflow:

```yaml
name: Run salt tests
on:
  pull_request:

jobs:
  salt-windows:
    strategy:
      matrix:
        salt-os-version:
          - windows-2019
          - windows-2022
    uses: plus3it/actions-workflows/.github/workflows/test-salt-windows.yml@1.12.0
    with:
      salt-os-version: ${{ matrix.salt-os-version }}
      salt-state: example
      salt-pillar-root: ./tests/pillar/
```

### `test-terrafirm-integration`

Reusable workflow for running terrafirm integration tests in salt formula repositories.
The caller workflow is responsible for defining trigger conditions (e.g., PR review comment,
workflow dispatch, schedule) and specifying the test matrix. This workflow handles test
execution with CodeBuild runners for a single source build.

Inputs:

* `source-build`: **Required.** Source build to test (e.g., al2023, centos9stream, rhel8, rhel9, rl9, ol9, win16, win19, win22).
* `watchmaker-git-url`: Watchmaker Git clone URL. Defaults to `https://github.com/plus3it/watchmaker.git`.
* `watchmaker-git-ref`: Watchmaker Git ref (branch/tag). Defaults to `main`.
* `watchmaker-common-args`: Watchmaker arguments passed to terrafirm, shared by linux and windows platforms. Defaults to `"-n -e dev"`.
* `formula-archive-url`: Optional URL for formula zip archive. If omitted, dynamically generated from event.
* `terrafirm-git-repo-name`: Terrafirm repository in owner/repo format. Defaults to `plus3it/terrafirm`.
* `terrafirm-git-ref`: Terrafirm Git ref (branch/tag/commit). Defaults to `master`.

An example of calling the reusable `test-terrafirm-integration` workflow:

```yaml
name: Run terrafirm integration tests

on:
  workflow_dispatch:
    inputs:
      watchmaker-git-url:
        description: Watchmaker git clone URL
        required: false
        default: https://github.com/plus3it/watchmaker.git
        type: string
      watchmaker-git-ref:
        description: Watchmaker git ref
        required: false
        default: main
        type: string
      formula-archive-url:
        description: Optional URL to the salt formula zip archive
        required: false
        default: ""
        type: string

  pull_request_review:
    types: [submitted]

permissions:
  contents: read

jobs:
  integration:
    if: contains(github.event.review.body, '/build') || github.event_name == 'workflow_dispatch'
    strategy:
      fail-fast: false
      matrix:
        source-build:
          - al2023
          - centos9stream
          - rhel8
          - rhel9
          - ol9
    uses: plus3it/actions-workflows/.github/workflows/test-terrafirm-integration.yml@1.12.0
    with:
      source-build: ${{ matrix.source-build }}
      watchmaker-git-url: ${{ github.event.inputs.watchmaker-git-url }}
      watchmaker-git-ref: ${{ github.event.inputs.watchmaker-git-ref }}
      formula-archive-url: ${{ github.event.inputs.formula-archive-url }}
```

### `release`

Inputs:

* `mockstacktest-enable`: Controls whether to run the mockstacktest job. Defaults
  to `true`.
* `mockstacktest-pytest-args`: Passes PYTEST_ARGS to mockstacktest. Defaults to
  `-v`.
* `tardigradelint-enable`: Controls whether to run the tardigradelint job.
  Defaults to `true`.
* `tardigradelint-target`: Name of the tardigrade-ci Makefile target to run.
  Defaults to `lint`.
* `prerelease`: Marks the GitHub Release as a prerelease. Defaults to `false`.
* `draft`: Creates the GitHub Release as a draft. Defaults to `false`.
* `release-version`: Version to release, also used as the tag name. Defaults to
  `current_version` in `.bumpversion.cfg`. Use it when the version comes from
  somewhere else, for example a pinned image version.

Outputs:

* `release-condition`: Whether the release was created or not.

Secrets:
  * `release-token`: Required. Token with permissions to create GitHub Releases.

An example of calling the reusable `release` workflow:

```yaml
name: Create GitHub Release

on:
  # Run on demand
  workflow_dispatch:

  # Run on push to main when .bumpversion.cfg version is updated
  push:
    branches:
      - main
    paths:
      - .bumpversion.cfg

jobs:
  release:
    uses: plus3it/actions-workflows/.github/workflows/release.yml@1.12.0
    secrets:
      release-token: ${{ secrets.GH_RELEASES_TOKEN }}
```

An example of using the composite `release` action:

Inputs:

* `release-files`: Optional. Newline-delimited globs of assets to upload.
* `prerelease`: Optional. Marks the GitHub Release as a prerelease. Defaults to `false`.
* `draft`: Optional. Creates the GitHub Release as a draft. Defaults to `false`.
* `release-token`: Required. Token with permissions to create GitHub Releases.
* `release-version`: Optional. Version to release, also used as the tag name.
  Defaults to `current_version` in `.bumpversion.cfg`.

```yaml
name: Create GitHub Release

on:
  # Run on demand
  workflow_dispatch:

  # Run on push to main when .bumpversion.cfg version is updated
  push:
    branches:
      - main
    paths:
      - .bumpversion.cfg

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: plus3it/actions-workflows/.github/actions/release@1.12.0
        with:
          release-token: ${{ secrets.GH_RELEASES_TOKEN }}
```

## actions-workflows

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

### [1.12.0](https://github.com/plus3it/actions-workflows/releases/tag/1.12.0)

**Released**: 2026.12.17

*   Adds a `release-version` input to the reusable release workflow and the release action, for repositories that don't keep their version in `.bumpversion.cfg`
*   Documents the inputs of every reusable workflow in the README, including the salt test workflows, and updates the README example refs with each release
*   Dependency Updates
    *   softprops/action-gh-release 3.0.5
    *   reviewdog/action-actionlint 1.85.0
    *   tardigrade-ci 0.34.0

### [1.11.1](https://github.com/plus3it/actions-workflows/releases/tag/1.11.1)

**Released**: 2026.09.28

*   Dependency Updates
    *   softprops/action-gh-release 3.0.3
    *   actions/checkout 7.0.1
    *   reviewdog/action-actionlint 1.77.0

### [1.11.0](https://github.com/plus3it/actions-workflows/releases/tag/1.11.0)

**Released**: 2026.07.15

*   Provides a reusable workflow for running terrafirm integration tests with salt formulas
*   Dependency Updates
    *   softprops/action-gh-release 3.0.1
    *   actions/checkout 7.0.0
    *   tardigrade-ci 0.29.6

### [1.10.0](https://github.com/plus3it/actions-workflows/releases/tag/1.10.0)

**Released**: 2026.04.27

*   Improves support for immutable releases by passing through draft and prerelease inputs
*   Dependency Updates
    *   softprops/action-gh-release 3.0.0

### [1.9.2](https://github.com/plus3it/actions-workflows/releases/tag/1.9.2)

**Released**: 2026.04.09

*   Dependency Updates
    *   softprops/action-gh-release 2.6.1

### [1.9.1](https://github.com/plus3it/actions-workflows/releases/tag/1.9.1)

**Released**: 2026.04.08

*   Avoids a double checkout, since actions/checkout 6.0.2 fetches all tags properly
*   Dependency Updates
    *   actions/checkout 6.0.2
    *   reviewdog/action-actionlint 1.72.0
    *   tardigrade-ci 0.29.3

### [1.9.0](https://github.com/plus3it/actions-workflows/releases/tag/1.9.0)

**Released**: 2025.10.21

*   Provides option to enable or disable the actionlint job

### [1.8.3](https://github.com/plus3it/actions-workflows/releases/tag/1.8.3)

**Released**: 2025.07.30

*   Coerces windows-2019 to use codebuild runner due to public runner deprecation

### [1.8.2](https://github.com/plus3it/actions-workflows/releases/tag/1.8.2)

**Released**: 2025.06.23

*   Retrieves the release action so it is available to reusable workflows

### [1.8.1](https://github.com/plus3it/actions-workflows/releases/tag/1.8.1)

**Released**: 2025.06.13

*   Retrieves the release action so it is available to reusable workflows

### [1.8.0](https://github.com/plus3it/actions-workflows/releases/tag/1.8.0)

**Released**: 2025.06.03

*   Provides release workflow as composite action
*   Adds output for release condition to reusable workflow
*   Supports uploading files as release assets

### [1.7.0](https://github.com/plus3it/actions-workflows/releases/tag/1.7.0)

**Released**: 2025.05.14

*   Supports skipping lint job in release workflow
*   Provides github token to makefile targets in lint and test workflows

### [1.6.4](https://github.com/plus3it/actions-workflows/releases/tag/1.6.4)

**Released**: 2025.05.05

*   Updates salt test workflows for new saltstack repos

### [1.6.3](https://github.com/plus3it/actions-workflows/releases/tag/1.6.3)

**Released**: 2025.01.24

*   Supports passing lint target through release workflow

### [1.6.2](https://github.com/plus3it/actions-workflows/releases/tag/1.6.2)

**Released**: 2024.08.16

*   Updates actions/checkout steps to use current v4 release, since EL7 containers
    no longer need to be supported.

### [1.6.1](https://github.com/plus3it/actions-workflows/releases/tag/1.6.1)

**Released**: 2024.07.02

*   Quotes inputs for lint action to support multiple targets

### [1.6.0](https://github.com/plus3it/actions-workflows/releases/tag/1.6.0)

**Released**: 2024.06.04

**Summary**:

*   Updates salt workflow for EL8 to use the Alma Linux 8 container. CentOS
    Stream 8 was discontinued as of June 1, 2024. Along with this
    discontinuation, the CentOS maintainers removed the CentOS Stream 8 yum
    repositories. Lack of repository-access breaks the ability to adequately
    customize the CI container, causing job failures. Explored image-options
    from Red Hat and both the Rocky and Alma projects. Found that the Red Hat
    images' repositories lacked critical RPMs. Found that the Official
    containers from Alma Linux seem to be getting updated with greater
    frequency than those from Rocky, so opted to switch to Alma.
*   Adds initial hooks for a salt workflow for EL9. Chose containers from the
    Alma project as a hedge against premature-discontinuation of the CentOS
    repos and because the Red Hat 9 container-images similarly lack critical
    RPMs.

### [1.5.0](https://github.com/plus3it/actions-workflows/releases/tag/1.5.0)

**Released**: 2024.02.22

**Summary**:

*   Updates salt workflows with option to install python requirements into salt
    runtime

### [1.4.1](https://github.com/plus3it/actions-workflows/releases/tag/1.4.1)

**Released**: 2024.02.21

**Summary**:

*   Updates Github Actions workflow to use previous version of action/checkout
    to v3 instead of v4 to support EL7 containers. Also updates dependabot config
    to ignore future action/checkout releases.

### [1.4.0](https://github.com/plus3it/actions-workflows/releases/tag/1.4.0)

**Released**: 2023.11.06

**Summary**:

*   Updates Windows Salt test to support retrieving the latest salt release for
    a given salt major version. (The Linux Salt test already works this way.)

### [1.3.2](https://github.com/plus3it/actions-workflows/releases/tag/1.3.2)

**Released**: 2023.08.14

**Summary**:

*   Remove install of docker-compose, it is no longer present in tardigrade-ci

### [1.3.1](https://github.com/plus3it/actions-workflows/releases/tag/1.3.1)

**Released**: 2023.07.17

**Summary**:

*   Uses bash on Windows runners to validate steps using shellcheck

### [1.3.0](https://github.com/plus3it/actions-workflows/releases/tag/1.3.0)

**Released**: 2023.06.26

**Summary**:

*   Adds reusable workflow for testing salt formulas on Windows

### [1.2.1](https://github.com/plus3it/actions-workflows/releases/tag/1.2.1)

**Released**: 2023.06.20

**Summary**:

*   Improves the logic getting the current version to avoid multiple returns

### [1.2.0](https://github.com/plus3it/actions-workflows/releases/tag/1.2.0)

**Released**: 2023.05.22

**Summary**:

*   Adds reusable workflow for testing salt formulas on Linux

### [1.1.0](https://github.com/plus3it/actions-workflows/releases/tag/1.1.0)

**Released**: 2023.03.27

**Summary**:

*   Adds option to pass PYTEST_ARGS to mockstack/pytest target

### [1.0.1](https://github.com/plus3it/actions-workflows/releases/tag/1.0.1)

**Released**: 2023.02.06

**Summary**:

*   Allows test job to be optional in release workflow

### [1.0.0](https://github.com/plus3it/actions-workflows/releases/tag/1.0.0)

**Released**: 2023.01.24

**Summary**:

*   Initial release

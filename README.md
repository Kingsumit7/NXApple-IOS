# NXApple iOS Build

A GitHub Actions-based build setup for creating iOS app packages with [NX2Apple](https://github.com/LNPANDY/NX2Apple).

## Overview

This repository is intended to provide an automated build workflow that uses the NX2Apple project to prepare iOS build outputs through GitHub Actions.

## Upstream Project

- **NX2Apple:** https://github.com/LNPANDY/NX2Apple

Please refer to the upstream repository for its source code, documentation, supported features, and build requirements.

## GitHub Actions

Build automation is managed through the workflows in the `.github/workflows/` directory.

To use the workflow:

1. Open the **Actions** tab in this repository.
2. Select the relevant workflow.
3. Review its inputs and required repository configuration.
4. Start the workflow and monitor the run for build logs and generated artifacts.

The exact workflow options depend on the workflow files committed to this repository.

## Repository Secrets

Sensitive values required by a workflow should be configured under:

**Settings → Secrets and variables → Actions**

Do not commit credentials, key files, signing materials, or other sensitive data to the repository. Use GitHub Actions secrets and reference them from workflows as needed.

## Build Artifacts

When a workflow completes successfully, download any available output from the run's **Artifacts** section.

## Disclaimer

This repository is an independent automation setup and is not affiliated with or endorsed by the NX2Apple project maintainers. See the [NX2Apple repository](https://github.com/LNPANDY/NX2Apple) for upstream licensing and usage information.

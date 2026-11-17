# NXApple iOS Build

A GitHub Actions-based project for building unsigned iOS app packages from your own Nintendo Switch game dumps, using [NX2Apple](https://github.com/LNPANDY/NX2Apple) and its underlying NXNative engine.

## Overview

This repository contains automated workflows for preparing iOS build outputs (including unsigned IPAs) through GitHub Actions. Builds are configured in the workflow files under `.github/workflows/`.

The workflows use your own game files and keys. No game files or console keys are included in this repository.

## Games

The following game projects have been built or worked on in this repository:

- **Bayonetta 2**
- **Elypse**
- **Sonic Forces: Digital Bonus Edition**
- **Demon Slayer -Kimetsu no Yaiba- The Hinokami Chronicles 2**
- **DRAGON BALL: Sparking! ZERO**

A successful IPA build does not necessarily mean the game has been tested in-game or confirmed fully playable. Compatibility and performance can vary by device and game.

## Projects Used

- **[NX2Apple](https://github.com/LNPANDY/NX2Apple)** — the iOS build project and documentation.
- **[NXNative](https://github.com/seedds/nxnative)** — the underlying engine used to prepare and run supported games.
- **[NXNative No-BC fork](https://github.com/mianmuhammadse/nxnative/tree/no-bc)** — an experimental fork/branch used by selected workflows to add handling for BC-compressed textures, including ASTC transcoding and decompression paths.

### Older-device experiments

Some workflows can use the No-BC branch to test compatibility on devices that may not handle the normal texture path. This is an experiment, not a guarantee of support: results depend on the game, its graphics features, the iOS version, and the device's hardware. A successful IPA build also does not prove that a game will launch or run correctly.

For the upstream project's current requirements and compatibility notes, check the [NX2Apple README](https://github.com/LNPANDY/NX2Apple#readme) and the [NXNative No-BC branch](https://github.com/mianmuhammadse/nxnative/tree/no-bc).

## GitHub Actions

Build automation is managed through the workflow files in `.github/workflows/`.

To run a build:

1. Open the **Actions** tab in this repository.
2. Select the workflow you want to run.
3. Review its configuration and required repository secrets.
4. Select **Run workflow** when available.
5. Wait for the run to finish, then download its output from the run's **Artifacts** section.

Each workflow may use a different engine branch, input set, and build configuration. Check the selected workflow before starting it.

## Repository Secrets

Configure required private values under:

**Settings → Secrets and variables → Actions**

Workflows may require URLs to your own game files and your own `prod.keys`. Use the exact secret names referenced by the selected workflow.

- Never commit `prod.keys`, game dumps, private download links, or other sensitive values.
- Do not paste secret values into workflow logs or source files.
- Keep each game's input secrets separate and use only the secrets expected by its workflow.

## Unsigned IPA Builds

Workflows that produce an unsigned IPA do not perform Apple signing. Download the artifact and use a compatible sideloading method, such as SideStore, subject to that tool's requirements.

A successful GitHub Actions run confirms that the workflow completed and produced its artifact; it does not confirm in-game compatibility or performance. Test the IPA on the target device.

## Build Artifacts

1. Open the completed workflow run.
2. Find the **Artifacts** section near the bottom of the run page.
3. Download the relevant artifact ZIP.
4. Extract it to access the generated IPA and any included diagnostics.

Artifacts are temporary and follow the retention period configured in each workflow.

## Disclaimer

This is an independent community project and is not affiliated with or endorsed by the NX2Apple or NXNative maintainers. Respect the licenses and documentation of the upstream projects. Only use game dumps and keys that you are legally entitled to use.

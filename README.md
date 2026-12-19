# CoreEngine

Independent source copy based on [amphora-build/amphora-engine](https://github.com/amphora-build/amphora-engine).

## Scope

CoreEngine currently preserves the upstream Android ARM64/Bionic Nix build definitions, pinned dependencies, patches, scripts, and license notices. It is a source snapshot, not a completed or tested runtime binary.

Original upstream GitHub Actions workflow files are retained as inactive reference files under `upstream-ci/workflows/`. They are not installed as active workflows because CoreEngine uses its own repository automation.

## Upstream and license

The upstream project is licensed under Apache-2.0. Its LICENSE and applicable notices are retained. CoreEngine is an independent copy, not a GitHub fork, and is not affiliated with the Amphora maintainers. Upstream Git history is not imported.

## Target and validation

- Android ARM64 / Bionic
- Nix Flake runtime build
- Wine / FEX / DXVK / vkd3d-proton
- Mali/non-Adreno support is not yet validated on a physical Mali-G57 device

No APK or runtime artifact is claimed to be built or tested yet.

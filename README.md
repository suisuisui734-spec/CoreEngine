# CoreEngine

Independent Android runtime build project based on the upstream Amphora Engine source.

## Scope

CoreEngine is focused on the Android ARM64/Bionic runtime pipeline. The initial source synchronization preserves the upstream Nix build definitions, pinned dependencies, patches, scripts, and CI tooling. GPU routing and Mali compatibility must be validated on real Mali devices before being described as supported.

## Upstream and license

This repository contains source derived from [amphora-build/amphora-engine](https://github.com/amphora-build/amphora-engine). The upstream project is licensed under Apache-2.0; its license and applicable notices are retained in this repository. CoreEngine is an independent copy, not a GitHub fork and is not affiliated with the Amphora maintainers.

Upstream source synchronization is performed by the workflow in `.github/workflows/sync-upstream.yml`. The original upstream history is not imported.

## Build target

- Android ARM64 / Bionic
- Nix Flake build factory
- Wine / FEX / DXVK / vkd3d-proton runtime components
- Non-Adreno graphics path: requires separate Mali-G57 validation

## Current status

Source synchronization is the first step. No Android runtime artifact is claimed to be built or tested yet.

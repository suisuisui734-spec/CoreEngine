# CoreEngine

**CoreEngine is an independently maintained Android ARM64 Windows-game runtime project by [suisuisui734-spec](https://github.com/suisuisui734-spec).**

This repository is maintained as its own project. It is not a GitHub fork, does not import Amphora's Git history, and no longer automatically synchronizes files from the upstream repository.

## Project scope

CoreEngine is developing an Android ARM64 / Bionic runtime using a Nix-based build system. The current source tree contains runtime build definitions and components for:

- Wine and FEX
- DXVK and vkd3d-proton
- Android graphics/runtime support components
- Pinned dependencies, patches, and build scripts

The current implementation is a source-derived starting point under active independent maintenance. A successful CI build confirms that the configured build target completed; it does **not** by itself prove that every Windows game works or that Mali-G57 compatibility has been validated on a physical device.

## Build

On x86_64 Linux with Nix flakes enabled:

```sh
nix build .#android-runtime --print-build-logs
```

The GitHub Actions workflow in `.github/workflows/build-android.yml` builds the Android ARM64 runtime and publishes a workflow artifact.

## Ownership and third-party licensing

The CoreEngine repository identity, project direction, independent maintenance, and original contributions are managed by suisuisui-spec.

Parts of the current source tree were copied from [amphora-build/amphora-engine](https://github.com/amphora-build/amphora-engine). Those upstream-derived portions remain subject to their applicable upstream licenses and notices, including Apache-2.0. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

CoreEngine does not claim ownership of third-party code, trademarks, or other upstream intellectual property. New CoreEngine-authored contributions will be identified separately as they are developed. No separate license is declared here for those future original contributions.

## Current validation

- [x] Independent GitHub repository (not a fork)
- [x] Independent Android ARM64 build workflow
- [x] Upstream auto-sync disabled
- [x] Existing Apache-2.0 license retained
- [ ] Mali-G57 physical-device validation
- [ ] Runtime/game compatibility testing across target titles
- [ ] Stable versioned release process

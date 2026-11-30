# Caelestia bar and popouts (curated source)

This repository is a working extraction of the vertical bar and its animated popouts from [`caelestia-dots/shell`](https://github.com/caelestia-dots/shell).

## Upstream snapshot

- Source repository: https://github.com/caelestia-dots/shell
- Source commit: `d88fc0a1e40e4387c951caabc9b3c21c17fe116a`
- Source tree: `modules/bar/` and `modules/bar/popouts/`

## Current contents

The `modules/bar/` and `modules/bar/popouts/` directories preserve the upstream QML module layout. This is a source extraction intended to be modified; it is **not yet standalone or verified runnable**. The upstream module expects Caelestia's `Caelestia.Config` plugin, `qs.components`, `qs.services`, Quickshell integrations, and host-level screen/pointer wiring.

See [DEPENDENCIES.md](DEPENDENCIES.md) for the call/dependency inventory and standalone-host work still needed. Upstream files should retain their original license and notices when copied; see the upstream [LICENSE](https://github.com/caelestia-dots/shell/blob/d88fc0a1e40e4387c951caabc9b3c21c17fe116a/LICENSE).

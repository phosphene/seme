---
uri: meta/agents/seme
owner: edphos
status: living
updated: 2026-12-01
---

# AGENTS.md — phosphene/seme

## Scope & Distribution
`phosphene/seme` is a private source repository providing multi-vertex predication, semantic feature bundles, and proof-carrying conformance over open referents.

## Distribution Rules
- **Do not publish directly to Clojars or public repositories.**
- Distributed packages are released as private Maven artifacts to `phosphene/phosphene-priv-pkgs` under `https://maven.pkg.github.com/phosphene/phosphene-priv-pkgs`.
- Tagging a release (`vX.Y.Z`) automatically triggers `.github/workflows/notify-priv-hub.yml`, which dispatches a `publish-package` event to `phosphene/phosphene-priv-pkgs`.
- Coordinate: `net.phosphene/seme`.
- AOT Mode: Enabled by default (`aot = true` in `packages.toml`) for bytecode-only distribution.

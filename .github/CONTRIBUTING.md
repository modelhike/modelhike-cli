# Contributing to modelhike-cli

Thank you for helping improve ModelHike.

## Before you start

- Keep changes focused and deterministic.
- Update documentation, generated files, and tests in the same change as behavior changes.
- Do not commit secrets, local absolute paths, generated caches, or machine-specific output.
- By contributing, you agree that your contributions are provided under the repository's MIT license.

## Development requirements

- Blood (the package manifest pins the exact toolchain; Blood selects it automatically)
- Clang 16 or newer
- macOS 15+ arm64, Linux x86-64-v3, or Linux arm64
- Node.js 20 or newer when running tests that execute the JavaScript conformance harness

## Verification

Locked dependencies are recorded in `package.lock` and fetched automatically by Blood. Regenerate the lock with `blood pkg lock` only when intentionally changing dependency versions or tags.

Run the package gate before submitting a change:

```sh
blood check
blood lint modelhike_cli
BLOOD_NO_VERDICT_CACHE=1 blood test
```

After rebuilding the full playground WASM artifact from `modelhike-blueprints` or editing web assets, regenerate embedded playground assets:

```sh
MODELHIKE_PLAYGROUND_WASM=<path-to-modelhike_playground.wasm> \
  blood run modelhike_cli.embedding.main
```

Set `MODELHIKE_BLUEPRINTS_SRC_DIR` when the `modelhike-blueprints` source package is not at `../modelhike-blueprints`, or `MODELHIKE_SRC_DIR` when the `modelhike` fixture package is not at `../modelhike`.

## Generated files

Some repositories commit generated embedding files because Blood has no compile-time filesystem access. Never hand-edit files marked `GENERATED`; update their source inputs and run the documented regeneration command. The CLI version embedding in `src/cli/package_version.blood` is generated from `package.blood` with `blood run modelhike_cli.versioning.main`.

## Pull requests

Please include:

1. A clear description of the behavioral change.
2. The verification commands you ran and their results.
3. Documentation or changelog notes when the public surface changes.
4. regenerated artifacts and digest-pinning tests when source assets changed.

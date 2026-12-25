# modelhike-cli agent notes

Package-local working notes for agents. Keep this file current when command behavior, public wire formats, package structure, generated assets, or verification workflows change.

## Scope

`modelhike_cli` contains the non-interactive `modelhike` executable, the reusable `ModelHikeEngine` library in `src/kit/`, the offline localhost WASM playground server, and the CLI end-to-end devtester. It depends on `modelhike` and `modelhike_blueprints`.

## Commands

Run normal Blood commands from this package directory:

```sh
# inner loop
blood test
blood test src/cli/cli_tests.blood
blood test -k '<test-name-substring>' src/kit/kit_tests.blood

# finish gate
blood check
blood lint modelhike_cli
BLOOD_NO_VERDICT_CACHE=1 blood test

# build the CLI binary into the package bin/ directory
mkdir -p bin
blood build modelhike_cli.main -o bin/modelhike
```

When this checkout is a member of the ModelHike monorepo workspace, run commands through `../../scripts/workspace` (for example `../../scripts/workspace test modelhike_cli`) so sibling dependencies resolve locally during development. For workflows that must execute with this package as the working directory, use `scripts/workspace --in modelhike-cli ...` from the monorepo root.

Package-directory regeneration workflow:

```sh
MODELHIKE_PLAYGROUND_WASM=<path-to-modelhike_playground.wasm>   blood run modelhike_cli.embedding.main
```

Set `MODELHIKE_SRC_DIR` when the `modelhike` source package is not at `../modelhike`. Run regeneration after editing playground web assets, verification fixtures, or rebuilding the playground WASM artifact. Run the socket-level smoke harness against a freshly built CLI before signing off playground server changes.

## Source map

| Path | Responsibility |
|---|---|
| `src/cli/` | subcommand dispatch, argument parsing, help text, output selection, error envelopes, and exit codes |
| `src/kit/` | `ModelInput`, `ModelHikeEngine`, reusable result types, human formatting, and JSON wire encoding |
| `src/wasm_playground/` | loopback HTTP codec, pure router, iterative server, browser launcher, and embedded playground assets |
| `devtester/` | end-to-end smoke flow over `ModelHikeEngine` plus the standalone entrypoint |
| `tools/embed_wasm_web.blood` | deterministic generator for playground embedded assets and generated tests |
| `examples/` | runnable example models used by the README and smoke checks |
| `docs/` | CLI reference, engine API reference, Blood integration guide, and playground/devtester internals |
| `.repo/REPO.md` | package file tree and module responsibilities |

## External contract invariants

The CLI surface is a compatibility contract. Do not change it silently; update `docs/cli-reference.md` and tests in the same change for any intentional behavioral change.

- **Zero interactivity.** Inputs arrive only through arguments, flags, environment variables, or stdin. Never add prompts.
- **Deterministic output.** Human output is the default; `--format json` selects structured JSON. Same input must produce the same output byte-for-byte.
- **stdin remains first-class.** `--input -` reads `.modelhike` content from standard input and is the primary automation flow.
- **Semantic exit codes.** Preserve `0` success, `1` warnings/not-ready/incomplete-fix, `2` errors, `3` parse failure, `4` generation failure, and `64` usage error exactly as documented.
- **Argument-validation precedence is exact.** Value errors, then missing required arguments, then unknown options, then unexpected positionals; the first failure wins.
- **Input-resolution failures use the documented envelope.** They print the JSON error envelope on stdout regardless of `--format` and use the command-specific parse/generation exit code.
- **The public command set is currently 14 subcommands.** `validate`, `generate`, `dry-run`, `inline-generate`, `explain`, `inspect`, `what-depends-on`, `list-types`, `fix`, `preflight`, `list-blueprints`, `dsl-schema-in-markdown`, `devtester`, and `wasm-playground`.
- **Result JSON is a wire format.** Field names, casing, optional-field omission, ordering, and diagnostic suggestion shapes are contractual.

## Architecture invariants

- `src/kit/` is the shared reusable brain; `src/cli/` is a thin shell over it. Keep reusable engine behavior in `src/kit/` and argument/terminal concerns in `src/cli/`.
- Blueprint resolution order is fixed: embedded official bundles first, then one overlay root chosen by explicit `--blueprints` before `MODELHIKE_BLUEPRINTS`; empty values are ignored and there is no merging of those two roots.
- Engine methods are stateless value-style operations over `ModelInput`. Do not introduce hidden global state, ambient filesystem reads beyond documented input/blueprint resolution, or nondeterministic ordering.
- `devtester` must exercise the same `ModelHikeEngine` path as production subcommands rather than a parallel implementation.

## WASM playground invariants

- `src/wasm_playground/web_assets_embedded.blood`, `wasm_assets_embedded.blood`, and `embedded_tests.blood` are generated. Never hand-edit them.
- Runtime WASM override precedence is `--wasm` first, then `MODELHIKE_WASM`, then the embedded copy. `MODELHIKE_PLAYGROUND_WASM` is only for the embedding-generation workflow.
- The server is loopback-only, iterative, offline, and intentionally small in scope. Do not add network access, telemetry, TLS complexity, or threaded architecture without an explicit design change.
- Only `GET` and `HEAD` are served. The router is pure and must remain testable without a live socket; preserve the 1 MiB request cap and documented route table.
- Browser worker protocol details are owned by the `modelhike` package's WASM guide; keep this package's server/routing documentation synchronized with that protocol.

## Documentation notes

- `docs/cli-reference.md` is the authoritative command reference; update it whenever flags, defaults, output, errors, or exit behavior change.
- `docs/kit-api.md` is the authoritative reusable-engine reference; update it whenever method signatures, result types, or JSON encoding change.
- `README.md` should stay user-focused. Blood-specific integration details belong in `docs/using-with-blood.md`; package layout belongs in `.repo/REPO.md`.

# modelhike-cli

The Smart CLI for [ModelHike](https://github.com/modelhike/modelhike/): a non-interactive command-line executable (`modelhike`), a reusable automation engine (`src/kit/`), an offline localhost WASM browser playground server (`src/wasm_playground/`), and an end-to-end dev smoke runner (`devtester/`).

ModelHike is not a code generator that uses AI. It is an **intent compiler** and a deterministic compilation target: the `.modelhike` file is the source of truth between human intent and production code, and this package is the structured interface layer — it parses inputs, invokes the [core pipeline](https://github.com/modelhike/modelhike/blob/main/docs/pipeline-and-diagnostics.md) at the correct phase, and returns machine-readable results. Humans and automation (including AI agents) use exactly the same surface.

## Design principles

- **Zero interactivity.** Every input arrives via arguments, flags, environment variables, or stdin. No prompts, ever.
- **Deterministic output.** Human-readable by default, structured JSON with `--format json`. Same input, same output, byte for byte.
- **Structured diagnostics.** Every diagnostic carries severity, an optional code (`W301`, `E101`, …), a source span, and machine-actionable suggestions (`didYouMean`, `availableOptions`, `note`).
- **Semantic exit codes.** `0` success, `1` warnings, `2` errors, `3` parse failure, `4` generation failure, `64` usage error — scripts can branch on them without parsing output.
- **stdin is first-class.** `--input -` reads `.modelhike` content from standard input, which is the primary automation flow: pipe a model in, get structured results out.

## Quick Start

Build the executable from this package directory:

```sh
blood run modelhike_cli.versioning.main
blood build modelhike_cli.main -o bin/modelhike
bin/modelhike --version
```

`modelhike_cli.versioning.main` refreshes `src/cli/package_version.blood` from the `version:` field in `package.blood`; repository build and release commands run it automatically.

Then run these commands from the package root using the bundled [HelpDesk model](examples/helpdesk/helpdesk.modelhike):

```sh
# validate a model directory (or pipe one in)
bin/modelhike validate --input examples/helpdesk
cat examples/helpdesk/helpdesk.modelhike | bin/modelhike validate --input - --format json

# inspect and explain
bin/modelhike explain --input examples/helpdesk
bin/modelhike inspect Requester --input examples/helpdesk
bin/modelhike what-depends-on Requester --input examples/helpdesk --change rename --new-name Reporter

# repair and check readiness
bin/modelhike fix --input examples/helpdesk/helpdesk.modelhike --codes W301
bin/modelhike preflight --input examples/helpdesk

# preview and persist generation
bin/modelhike dry-run --input examples/helpdesk --container HelpDesk --format json
bin/modelhike generate --input examples/helpdesk --container HelpDesk --output out/

# serve the offline browser playground
bin/modelhike wasm-playground --no-open
```

Open **Spec & Code → Generated files** in the playground to browse the React, NestJS, or Spring Boot output and fetch individual files on demand.

The HelpDesk model has no diagnostics to repair, so `fix` prints `Fixed: no` and exits `1`. Run the commands individually to see each result. The `HelpDesk #blueprint(web-react-app)` tag selects the React blueprint for preflight and generation. The [Shop example](examples/shop/shop.modelhike) is also available.

## Subcommands

| Subcommand | Purpose |
|---|---|
| `validate` | Validate model content and return structured diagnostics |
| `generate` | Generate code from a validated model and persist it to disk |
| `dry-run` | Preview generated files without persisting them |
| `inline-generate` | Generate from an inline model and inline blueprint JSON |
| `explain` | Explain the structure of a model in structured form |
| `inspect` | Show detailed information for a specific entity |
| `what-depends-on` | Show reverse dependencies and breaking-change impact for an entity |
| `list-types` | List all declared type names organized by module and container |
| `fix` | Auto-repair model diagnostics and return corrected model content |
| `preflight` | Pre-generation readiness check combining validation and blueprint checks |
| `list-blueprints` | List all available code-generation blueprints |
| `dsl-schema-in-markdown` | Print the canonical DSL documentation as markdown |
| `devtester` | Run a local end-to-end engine smoke flow |
| `wasm-playground` | Serve the offline WASM browser playground on localhost |

`modelhike help <subcommand>` (or `--help` / `-h`) prints the authoritative usage text. The complete reference — every flag, default, precedence rule, error envelope, and exit-code path — is in [docs/cli-reference.md](docs/cli-reference.md).

## Documentation

| Document | Contents |
|---|---|
| [CLI Reference](docs/cli-reference.md) | All 14 subcommands, flag parsing rules, input resolution, environment variables, exit codes |
| [Engine API](docs/kit-api.md) | `ModelHikeEngine` method-by-method reference and the complete result-type/derived-JSON catalog |
| [WASM Playground & DevTester](docs/wasm-playground-and-devtester.md) | Localhost server architecture, HTTP routes, asset embedding, smoke-runner internals |
| [Using modelhike-cli with Blood](docs/using-with-blood.md) | Blood package setup, engine embedding, build/test workflow, and asset regeneration |

## Project layout

[REPO.md](.repo/REPO.md) maps the package directories, generated files, and module responsibilities.

---

## Contributing and security

See [CONTRIBUTING.md](.github/CONTRIBUTING.md), [SECURITY.md](.github/SECURITY.md), and [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md). Third-party attribution is in [CREDITS.md](CREDITS.md).

## License

This package is licensed under the [MIT License](LICENSE).

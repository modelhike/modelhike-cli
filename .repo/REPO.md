# modelhike-cli package layout

This file maps the package directories, generated files, and module responsibilities for `modelhike-cli`.

```text
modelhike-cli/
├── package.blood
├── AGENTS.md
├── README.md
├── .github/
├── .repo/
├── docs/
│   ├── cli-reference.md
│   ├── kit-api.md
│   ├── using-with-blood.md
│   └── wasm-playground-and-devtester.md
├── src/
│   ├── cli/
│   │   ├── args.blood           # std.cli command schema, OutputFormat, help/usage reporting
│   │   ├── main.blood           # subcommand dispatch, output selection, error envelopes
│   │   ├── package_version.blood # GENERATED — package version constant from package.blood
│   │   ├── exit_codes.blood     # ToolExitCode enum
│   │   └── cli_tests.blood
│   ├── kit/
│   │   ├── input.blood          # ModelInput enum + resolution
│   │   ├── engine.blood         # ModelHikeEngine — the shared brain
│   │   ├── results.blood        # result structs, human formatting, derived std.Json encoding
│   │   └── kit_tests.blood
│   └── wasm_playground/
│       ├── http.blood           # minimal HTTP/1.1 codec
│       ├── router.blood         # pure request → response routing
│       ├── server.blood         # iterative localhost server + browser launcher
│       ├── web_assets_embedded.blood   # GENERATED — index.html, worker.js, fixtures
│       ├── wasm_assets_embedded.blood  # GENERATED — base64 WASM binary + runtime override
│       ├── embedded_tests.blood        # GENERATED — asset digests and lengths
│       └── wasm_playground_tests.blood
├── devtester/
│   ├── dev_main.blood       # CliDevTester smoke flow + clidev_run driver
│   ├── entry.blood          # standalone runnable entrypoint
│   └── devtester_tests.blood
├── examples/
│   └── shop/                # runnable model used by the README quick start
└── tools/
    ├── embed_version.blood  # regenerates the embedded package version
    └── embed_wasm_web.blood # regenerates the embedded assets and tests
```

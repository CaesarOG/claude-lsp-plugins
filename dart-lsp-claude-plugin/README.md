# dart-lsp

Dart Language Server integration for Claude Code, with Flutter-friendly defaults.

Modeled on [`wyattjoh/deno-lsp-claude-plugin`](https://github.com/wyattjoh/deno-lsp-claude-plugin) — a 3-file config plugin that wires Claude Code's harness to an existing community LSP server (`dart language-server`, bundled with the Dart SDK).

## Prerequisites

- Dart SDK installed and on PATH (verify with `which dart`). The Flutter SDK includes Dart, so `flutter doctor` working is sufficient.
- Verify the language server boots: `dart language-server --help` should print usage.

## Install

```bash
claude plugin marketplace add CaesarOG/claude-lsp-plugins
claude plugin install dart-lsp@caesarog
```

If you have the older `dart-lsp@dart-lsp-local`, run `claude plugin marketplace remove dart-lsp-local` first, which also uninstalls it.

Verify:

```bash
claude plugin list | grep dart-lsp
# expect: ✔ enabled, scope: user
```

## What this plugin does

- Registers `.dart` files with Claude Code's `LSP` tool.
- Spawns `dart language-server` over stdio JSON-RPC when needed.
- Init options enable `closingLabels`, `outline` and `flutterOutline`, which help most with Flutter widget trees, and `onlyAnalyzeProjectsWithOpenFiles`. `suggestFromUnimportedLibraries` is off.

## Supported file types

| Extension | Language |
|-----------|----------|
| `.dart` | Dart |

## Configuration

Edit `.lsp.json` to adjust init options. See the [Dart LSP docs](https://github.com/dart-lang/sdk/blob/main/pkg/analysis_server/tool/lsp_spec/README.md) for the full option list.

## Troubleshooting

- **LSP not starting**: run `dart language-server` manually; the server should hang waiting for stdin (that's correct — it speaks JSON-RPC). If it errors immediately, your Dart install is broken.
- **No type info**: ensure your project has a `pubspec.yaml` at the workspace root or above. The Dart analyzer discovers projects via pubspec walk-up (analogous to `tsconfig.json` for TS).
- **Beta-channel issues**: if you're on the Flutter beta channel and hit analyzer regressions, `flutter channel stable && flutter upgrade` is the standard workaround.

## License

MIT

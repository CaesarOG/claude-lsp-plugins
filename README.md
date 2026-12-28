# claude-lsp-plugins

A Claude Code marketplace, named `caesarog`, with language server plugins.

| Plugin | Use it for | Needs on your PATH |
|---|---|---|
| [`typescript-deno-lsp-router`](typescript-deno-lsp-plugin/README.md) | Repos that mix Deno and Node TypeScript, such as Supabase Edge Functions beside a React app | Node 20 or later, `deno`, `typescript-language-server` |
| [`dart-lsp`](dart-lsp-claude-plugin/README.md) | Dart and Flutter | `dart` |
| [`deno-lsp`](deno-lsp-claude-plugin/README.md) | Projects that only use Deno. Originally by [Wyatt Johnson](https://github.com/wyattjoh/deno-lsp-claude-plugin) | `deno` |

## Install

```bash
claude plugin marketplace add CaesarOG/claude-lsp-plugins
claude plugin install dart-lsp@caesarog
```

Swap in the plugin you want. For the router, follow [its README](typescript-deno-lsp-plugin/README.md#install), because it should only be on in the projects that need it.

Claude Code picks one server per file extension, so in any one project enable only one of `typescript-deno-lsp-router`, `deno-lsp` and `typescript-lsp`.

This repo was called `typescript-deno-lsp-plugin` when it held only the router. The marketplace and plugin names haven't changed, so existing installs keep working.

## License

MIT. `deno-lsp` is copyright Wyatt Johnson; the rest is copyright Neeraj Ramachandran. Each plugin folder has its own `LICENSE`.

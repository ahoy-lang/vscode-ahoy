# Ahoy Language Support for VS Code

Syntax highlighting, language configuration, and Language Server Protocol
(LSP) support for the [Ahoy programming language](https://github.com/ahoy-lang/ahoy).

The extension launches the standalone
[`ahoy-lsp`](https://github.com/ahoy-lang/ahoy-lsp) server; diagnostics and
editor features come from the compiler's own tokenizer, parser and checker.

## Features

### Syntax highlighting

- Current statement and declaration keywords, including `@` functions,
  `struct`, `enum`, `sum`, `contract`, `distinct`, `alias`, `loop`, `switch`,
  `guard`, `defer`, `unsafe`, `static`, `assert`, `halt`, `next`, and `ahoy`
  task spawns
- Compile-time `#if`/`#elif`/`#else` and runtime `if`/`elif`/`else`
- `? line` comments and `/? ... ?/` block comments
- Symbol arithmetic, bitwise and comparison operators, including `**`, `&`,
  `|`, `^`, `~`, `<<`, `>>`, and `is`/`is not`
- Types, function declarations/calls, methods, pipe calls (`print|"hi"|`),
  constants, struct fields, arrays, dictionaries, and typed object literals
- Bracket matching, folding, indentation and indentation-based injection
  queries

### Language server

- Real-time syntax and semantic diagnostics, quick fixes, and bounded
  publication
- Go to definition/declaration, references, call hierarchy, and cross-file
  type navigation
- Hover, signature help, completion (functions, methods, fields, variables,
  C headers, stdlib), and workspace symbols
- Document/workspace outline, folding ranges, document highlights, and
  selection ranges
- Scope-aware rename, semantic tokens (full/range/delta), and inlay hints
  for block-end labels
- Whole-document formatting through `ahoy.FormatSource`

## Installation

### Prerequisites

Install `ahoy-lsp` and make sure it is on `PATH` (or in
`~/.local/bin`/`/usr/local/bin`). See
[the LSP README](https://github.com/ahoy-lang/ahoy-lsp#build-and-install).
A release binary is available from the
[ahoy-lsp releases](https://github.com/ahoy-lang/ahoy-lsp/releases).

```bash
# from a checkout of ahoy-lang/ahoy-lsp
go build -o ~/.local/bin/ahoy-lsp .
ahoy-lsp --version
```

### Install the extension

From a packaged VSIX:

```bash
code --install-extension ahoy-lang-0.1.0.vsix
```

From source:

```bash
cd vscode-ahoy
npm install
npm run compile
npm run package
code --install-extension ahoy-lang-0.1.0.vsix
```

Restart VS Code after installing or upgrading either the extension or the
language server.

## Quick start

1. Open any `.ahoy` file; syntax highlighting activates automatically.
2. Install `ahoy-lsp` to enable diagnostics and editor features.
3. Check `View → Output → "Ahoy Language Server"` for server logs.
4. Use **Ahoy: Restart Ahoy Language Server** from the command palette after
   replacing the server binary.

## Example Ahoy code

```ahoy
? Functions, types and defaults
@ greet |name:string, greeting:string="Hello"| string do
    return f"{greeting} {name}"
$

struct Player:
    name: string
    health: int = 100
$

@ main || do
    p: Player{name: "Ada"}
    print(greet(p.name))

    total: 0
    loop i:1 to 10 do
        total = total + i
    $
    print("total", total)

    if total > 40 then
        print("done")
    else
        print("unexpected")
    $
$
```

Other current forms worth knowing:

```ahoy
? Constants and grouped constants
MAX::int = 100
(A, B = 2)::int = 1

? Arrays, dictionaries and methods
numbers: [1, 2, 3]
scores: {"ada": 10, "grace": 20}
@ Player.heal |amount:int| void do
    health = health + amount
$

? Compile-time conditional
#if DEBUG then
    print("debug")
$
```

## Configuration

The extension currently looks for `ahoy-lsp` in `PATH`, `~/.local/bin`, and
`/usr/local/bin`. It has no extension-specific settings yet. The server
honours `AHOY_LSP_DEBUG` for verbose logging.

## Troubleshooting

### The language server does not start

1. Open `View → Output → "Ahoy Language Server"`.
2. Run `which ahoy-lsp` (or `ahoy-lsp --version`) in a terminal.
3. Put the binary on `PATH` or in `~/.local/bin`.
4. Run **Ahoy: Restart Ahoy Language Server**.

### Diagnostics or completion are missing

- Confirm the file language mode is **Ahoy** (bottom-right status bar).
- Ensure the file has a supported extension (`.ahoy`).
- Check that the installed `ahoy-lsp` is recent enough for the current syntax;
  rebuild from `ahoy-lang/ahoy-lsp` if in doubt.

### Syntax highlighting looks stale

Reload the window (`Developer: Reload Window`) and confirm the extension is
enabled. Grammar changes ship in a new VSIX; reinstall with `--force` if
needed.

## Development

```bash
npm install
npm run compile       # TypeScript -> out/
npm run watch         # incremental compile
npm run package       # ahoy-lang-0.1.0.vsix
```

Press `F5` in VS Code to launch an Extension Development Host, then open a
`.ahoy` file. The test scripts `test_lsp.sh`, `verify_extension.sh` and
`test_lsp_protocol.js` exercise the server connection and syntax fixture.

The extension's source entry point is `src/extension.ts`; the TextMate grammar
is `syntaxes/ahoy.tmLanguage.json`, and tree-sitter-style queries live in
`queries/` for editors that consume them.

## Current limitations

- The server path is resolved from a fixed search list; there is no setting
  for a custom binary path yet.
- Some features depend on the installed server version; the extension does
  not pin or bundle a server build.
- Debugging (DAP) and REPL integration are not implemented in this extension.

## Release notes

### 0.1.0

- Syntax highlighting and language configuration for current Ahoy syntax
- LSP integration: diagnostics, completion, hover, definition, symbols, code
  actions, formatting, references, rename, semantic tokens and call hierarchy
  (feature availability follows the installed `ahoy-lsp`)
- Restart command and output channel for server diagnostics

## Links

- [Ahoy compiler](https://github.com/ahoy-lang/ahoy)
- [Ahoy LSP](https://github.com/ahoy-lang/ahoy-lsp)
- [tree-sitter-ahoy](https://github.com/ahoy-lang/tree-sitter-ahoy)
- [Zed extension](https://github.com/ahoy-lang/zed-ahoy)

## License

MIT. See [LICENSE](./LICENSE).

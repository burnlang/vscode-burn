<p align="center">
    <img src="images/icon.png" alt="Burn logo" width="128">
</p>

# Burn Language Support for VS Code

Language support for [Burn](https://github.com/burnlang/burn). Install it from the
[Marketplace](https://marketplace.visualstudio.com/items?itemName=burnlang.burn-language-server), or with:

```sh
code --install-extension burnlang.burn-language-server
```

## Features

- Syntax highlighting for `.bn` files, including `def` definitions, string templates, `unsafe` code and `asm`
  blocks (instructions, labels and `{name}` operands in assembly, JavaScript inside `js` sections)
- Snippets, including `unsafe`, `unsafe fun` and an `asm` block with a section per target
- Live diagnostics from the real Burn compiler with exact line and column
- Completion that keeps working while you type, for locals, globals, types, built-ins and members after `.`, with
  docs, parentheses and parameter hints
- Completion and quick fixes that add missing imports from the standard library and your project
- Hover with inferred types, signatures and documentation
- Clickable imports that open the module, including standard library modules
- Signature help for calls and inlay hints with inferred types
- Go to definition (also into the standard library, built-in functions and bytecode libraries), type definition and
  implementation
- Find all references, highlight references and rename across files
- Workspace symbols, an outline with struct members, folding, formatting, quick fixes and fix all
- Run, Debug, Run natively and Build links above `fun main`
- A debugger: breakpoints, stepping, the call stack, variables and hovers, through `burn debug --dap`. Press F5 in
  a `.bn` file, use **Burn: Debug Current File**, or add a `burn` configuration to `launch.json`
- **Burn: Reload Project (ash sync)**, like a Gradle sync: installs the packages in `burn.toml`, refreshes the
  package index and reloads the language server. When `burn.toml` changes, the extension offers to reload
  (`burn.reload.onChange`: `ask`, `always` or `never`), and a reload button sits in the title bar of `burn.toml`
- **Burn: Open Standard Library Module...** and **Burn: Show Built-in Functions** to read library sources

## Requirements

The extension is a thin client for the language server built into the `burn` binary (`burn lsp`), so
diagnostics always match the compiler. Install the Burn toolchain and make sure `burn` is on your `PATH`, or set
`burn.path` in the settings:

```sh
curl -fsSL https://raw.githubusercontent.com/burnlang/burnup/master/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/burnlang/burnup/master/install.ps1 | iex
```

- Visual Studio Code 1.82.0 or newer
- Burn with the built-in language server (`burn lsp`)

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `burn.path` | `burn` | path to the burn executable |
| `burn.trace.server` | `off` | trace the communication with the language server |
| `burn.codeLens.run` | `true` | show Run, Debug, Run natively and Build above `fun main()` |

## Debugging

The debugger runs the program on bvm with `burn debug --dap` (Burn with the debugger, from December 2026). Without a
`launch.json`, F5 debugs the open file. A configuration:

```json
{
  "type": "burn",
  "request": "launch",
  "name": "Debug app",
  "program": "${workspaceFolder}/src/main.bn",
  "args": [],
  "stopOnEntry": false
}
```

The program's output appears in the Debug Console. Variables of the current function are shown as text; the program
gets an empty standard input.

## Development

```sh
npm install
npm run compile
npx vsce package
code --install-extension burn-language-server-*.vsix
```

Press `F5` in VS Code to start an Extension Development Host.

## License

GNU General Public License v3.0 - see [LICENSE](LICENSE).

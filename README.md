# Aster for VS Code

Syntax highlighting and language support for the [Aster](https://github.com/brianp/asterc) programming language.

## Features

- Syntax highlighting for all Aster constructs
- String interpolation support (`"hello {name}"`)
- Auto-closing pairs for brackets and strings
- Comment toggling
- Indentation-aware folding
- `.aster` and `.astr` file extensions

## Installation

Search for "Aster Language" in the VS Code Extensions marketplace.

Or install from source:

```bash
npm install
npm run compile
npx vsce package
code --install-extension aster-lang-0.1.0.vsix
```

## LSP (Future)

When `aster-lsp` is available, the extension will connect to it automatically for diagnostics, hover, go-to-definition, and completions.

## License

MIT License. See [LICENSE](LICENSE) for details.

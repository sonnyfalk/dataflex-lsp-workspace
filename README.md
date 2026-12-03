# DataFlex-LSP-Workspace
Convenience workspace for building DataFlex-LSP along with related editor extension projects, e.g. VSCode extension.

## Installing
The easiest way to install and use DataFlex-LSP for Visual Studio Code is to install from the VSCode Marketplace, find `DataFlex Language Server` extension and install it.
Now you can open any DataFlex workspace folder, and get full syntax highlighting, code completion, goto definition, etc.

You can also manually install the pre-built binary VSCode extension. The latest pre-built binary release is [v1.0.0](https://github.com/sonnyfalk/dataflex-lsp/releases), download `dataflex-lsp-win32-x64-1.0.0.vsix` for Windows, or `dataflex-lsp-darwin-arm64-1.0.0.vsix` for macOS.
In the VSCode Extensions tab, select `Install from VSIX`, and then install the downloaded .vsix file.

## Building from Source
#### 1. Clone required workspace member repos inside, i.e. `dataflex-lsp`, `tree-sitter-dataflex`, `vscode-dataflex`:
```
$ cd dataflex-lsp-workspace
$ git clone https://github.com/sonnyfalk/dataflex-lsp.git
$ git clone https://github.com/sonnyfalk/tree-sitter-dataflex.git
$ git clone https://github.com/sonnyfalk/vscode-dataflex.git
```

For the following structure:
```
./dataflex-lsp-workspace/
./dataflex-lsp-workspace/dataflex-lsp/
./dataflex-lsp-workspace/tree-sitter-dataflex/
./dataflex-lsp-workspace/vscode-dataflex/
```

#### 2. Install cargo-make
This uses [cargo-make](https://crates.io/crates/cargo-make) to build the workspace and copy files into the VSCode extension, so it can be tested in VSCode.

Run `cargo install cargo-make` to install `cargo-make`.

#### 3. Build the workspace
Run `cargo make` to build the workspace for development and debugging, it will also copy the result into the VSCode extension folder so it's ready for debugging.

#### 4. Test in VSCode
Debug the extension in VSCode by opening `./dataflex-lsp-workspace/vscode-dataflex` and open `src/extension.ts`, then select `Run` -> `Start Debugging`. 

#### 5. Optionally install tree-sitter-cli
If you plan to modify `./tree-sitter-dataflex/grammar.js`, you need to install [tree-sitter CLI](https://tree-sitter.github.io/tree-sitter/creating-parsers/1-getting-started.html).
Note that this is only needed if you modify `grammar.js` since `tree-sitter-dataflex` repo already includes the generated output file `parser.c`.
You can install tree-sitter-cli via `cargo install tree-sitter-cli`, or `npm install -g tree-sitter-cli`.
To use the tree-sitter CLI, you also need node.js.

#### 6. Optionally install typescript compiler
If you plan to modify `./vscode-dataflex/src/extension.ts`, you need to install a typescript compiler.
You can install `tsc` via `npm install -g typescript`.

#### 7. Optionally install vsce
If you want to package a VSCode extension binary `.vsix` file for distribution, you need to install [vsce](https://code.visualstudio.com/api/working-with-extensions/publishing-extension).
You can install `vsce` via `npm install -g @vscode/vsce`.

#### 8. Optionally build and run all the tests
To build and run all the tests, run `cargo make test`.

#### 9. Optionally build for release and package the VSCode extension binary
To build for release and package the VSCode extension `.vsix` binary, run `cargo make release`.

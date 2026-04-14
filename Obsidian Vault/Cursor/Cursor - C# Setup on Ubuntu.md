
## Overview

Cursor is a VS Code fork with built-in AI features. Installing C# support on Linux requires
some workarounds due to Microsoft licensing restrictions on their debugger and extension
compatibility issues with Cursor's underlying VS Code version.

---

## 1. Installing Cursor

Download the `.deb` package from [cursor.com](https://www.cursor.com) and choose Linux.

```bash
sudo dpkg -i cursor_*.deb
sudo apt-get install -f   # fix any missing dependencies
```

This creates a desktop entry automatically and allows running `cursor` from the terminal.

> **Note:** The AppImage version requires `libfuse2` (`sudo apt install libfuse2`).
> The `.deb` is the cleaner option on Ubuntu.

---

## 2. .NET SDK

Install the .NET SDK via the official install script if not already present.
It is placed at `~/.dotnet` by default.

Ensure your `~/.bashrc` or `~/.profile` contains:

```bash
if [ -d "$HOME/.dotnet" ]; then
  export DOTNET_ROOT="$HOME/.dotnet"
  export PATH="$PATH:$DOTNET_ROOT:$DOTNET_ROOT/tools"
fi
```

Verify with:

```bash
dotnet --version
```

---

## 3. Why Not the Microsoft C# Extension?

Cursor 3.0.4 reports itself as VS Code **1.105.1**. This causes two problems with
Microsoft's official C# extensions:

| Problem | Detail |
|---|---|
| Latest `ms-dotnettools.csharp` | Requires VS Code ^1.106.0 — incompatible with Cursor 3.0.4 |
| Older `ms-dotnettools.csharp` v2.23.2 | Compatible but downloads arm64 by default via the marketplace API |
| Microsoft vsdbg debugger | Licensed for official Microsoft VS Code builds only — blocked in Cursor |

The vsdbg error message is:
> *".NET Debugging is supported only in Microsoft versions of VS Code."*

---

## 4. The Solution — blipk.csharp

Install **`blipk.csharp`** directly from Cursor's Extensions panel — it is available on
Open VSX which Cursor uses by default.

- Open Extensions (`Ctrl+Shift+X`) and search for `blipk.csharp`
- Version: 2.47.51 (April 2026)
- Description: *"Base language support for C# with libre NetCoreDbg debugger"*

This extension:
- Provides full C# language support (IntelliSense, Roslyn LSP, syntax highlighting, code navigation, refactoring)
- Bundles **Samsung's netcoredbg** — an MIT-licensed open-source debugger with no Microsoft license restriction
- Is compatible with Cursor's VS Code version without compatibility issues

Also keep **`ms-dotnettools.vscode-dotnet-runtime`** installed — it is required as a
dependency for the language server.

> **Do NOT install `ms-dotnettools.csharp`** alongside `blipk.csharp` — it will
> conflict, and its vsdbg debugger will refuse to run in Cursor.

---

## 5. launch.json Configuration

Create `.vscode/launch.json` in the project root. Keep it simple — **no `pipeTransport`**
(that is for SSH remote debugging only and causes exit code 127 locally).

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Debug",
      "type": "coreclr",
      "request": "launch",
      "program": "${workspaceFolder}/bin/Debug/net8.0/YourProjectName.dll",
      "args": [],
      "cwd": "${workspaceFolder}",
      "console": "internalConsole",
      "stopAtEntry": false
    }
  ]
}
```

> **Important:** Replace `YourProjectName.dll` with the actual output DLL name.
> Do not use `${workspaceFolderBasename}` — it resolves to the folder name, which
> may differ from the project/DLL name (e.g. folder `Open-AI` vs DLL `Open-AI-Batch.dll`).

---

## 6. Installed Extensions Summary

| Extension | Source | Purpose |
|---|---|---|
| `blipk.csharp` | Open VSX (built into Cursor) | C# language support + netcoredbg debugger |
| `ms-dotnettools.vscode-dotnet-runtime` | Auto-installed as dependency | .NET runtime acquisition for language server |

---

## 7. Known Warnings / Gotchas

### "Language server process exited with 2"
The wrong architecture VSIX was installed (arm64 vs x64). Installing `blipk.csharp`
via Cursor's Extensions panel avoids this — it selects the correct platform automatically.

### "Not compatible with VS Code 1.105.1"
The Microsoft extension requires a newer VS Code engine than Cursor's underlying version.
Use `blipk.csharp` instead.

### ".NET Debugging is supported only in Microsoft versions of VS Code"
The vsdbg license restriction. `blipk.csharp` bypasses this with its bundled netcoredbg.

### "End of central directory record signature not found" (when installing VSIX manually)
The marketplace `.vspackage` API returns gzip-compressed data, not a raw ZIP.
Decompress with `gunzip` before installing as VSIX:

```bash
curl -L "<marketplace_url>" -o extension.gz
gunzip extension.gz
mv extension extension.vsix
# Then install via Extensions → ... → Install from VSIX
```

Also specify `?targetPlatform=linux-x64` in the URL to get the correct architecture:

```bash
curl -L "https://marketplace.visualstudio.com/_apis/public/gallery/publishers/ms-dotnettools/vsextensions/csharp/2.23.2/vspackage?targetPlatform=linux-x64" \
  -o csharp.gz
```

### "pipeTransport — sh exited with code 127"
Remove the `pipeTransport` block from `launch.json`. It is not needed for local debugging.
`blipk.csharp` handles the debug adapter internally.

### Dapper / third-party Release build warning
> *"You are debugging a Release build of Dapper.dll..."*

Harmless — Just My Code skips third-party assemblies compiled in Release mode.
No action needed.

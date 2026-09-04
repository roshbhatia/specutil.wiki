## Install

### Homebrew

```bash
brew install roshbhatia/tap/specutil
```

### Nix

```bash
nix run github:roshbhatia/specutil -- --help
```

Add it to a flake with `github:roshbhatia/specutil`. The default package omits
optional integrations. Use the `full` package to include every provider extra.

### Release archive

Tagged releases publish archives for macOS and Linux on ARM64 and x86-64. Each
archive contains the binary and completions for Bash, Zsh, Fish, and Nushell.


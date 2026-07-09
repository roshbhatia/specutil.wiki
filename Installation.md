## Installation

### Nix (recommended)

```bash
# Run without installing
nix run github:roshbhatia/specutil -- --help

# Install via nix profile
nix profile install github:roshbhatia/specutil
```

### go install

Requires Go 1.24+.

```bash
go install github.com/roshbhatia/specutil/cmd/specutil@latest
```

### Binary releases

Pre-built binaries for macOS and Linux (amd64 + arm64) are available on the
[Releases](https://github.com/roshbhatia/specutil/releases) page. Download
the archive for your platform and put `specutil` on your `$PATH`.

```bash
# Example: macOS arm64
curl -L https://github.com/roshbhatia/specutil/releases/latest/download/specutil_$(uname -s)_$(uname -m).tar.gz \
  | tar xz && mv specutil /usr/local/bin/
```

### Homebrew

A tap is in the works. Once available:

```bash
brew install roshbhatia/tap/specutil
```

### From source

```bash
git clone https://github.com/roshbhatia/specutil
cd specutil
nix develop          # enter dev shell with Go toolchain
go build -o specutil ./cmd/specutil
```


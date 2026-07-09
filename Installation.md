## Installation

### Nix (recommended)

```bash
# Run without installing
nix run github:roshbhatia/specutil -- --help

# Install via nix profile
nix profile install github:roshbhatia/specutil
```

### From source

```bash
git clone https://github.com/roshbhatia/specutil
cd specutil
nix develop          # enter dev shell with Go toolchain
go build -o specutil ./cmd/specutil
```

### Via hack/install.sh

```bash
./hack/install.sh    # builds and installs to $GOPATH/bin
```


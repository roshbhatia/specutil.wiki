# Providers


The core package has no agent dependency. The `full` Nix package includes the
`command` suggestion provider. It sends the prompt to an executable on standard
input. Use a small wrapper when a command needs a prompt flag.

```bash
nix run github:roshbhatia/specutil#full -- \
  graph --suggest --provider command --command my-agent
```

Provider manifests use the shared `provider/v1` contract. Override discovery
with `SPECUTIL_PROVIDERS_DIRECTORY`, or install manifests under
`$XDG_DATA_HOME/specutil/providers`.


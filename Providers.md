# Providers

## Quickstart

```bash
# OpenSpec project (auto-detected)
specutil render --as rfc
specutil plan --target linear

# BMAD project
specutil render --from bmad stories/story-1.1.md --as tickets
specutil plan --from bmad --target github-issues

# AI-generated plan.md
specutil render --from plan plan.md --as rfc

# Pipe from any tool
./my-adapter.sh my-change | specutil render --from stdin --as design

# Script adapter (declared in openspec/specutil.yaml)
specutil render --from jira --change PROJ-123 --as rfc
```

### Input provider auto-detection

When `--from` is omitted, specutil detects the provider from the repo layout:

| Signal | Provider |
|--------|----------|
| `openspec/changes/` directory | `openspec` |
| `stories/*.md` files | `bmad` |
| `plan.md` at root | `plan` |

### plan.md convention

Any markdown file that follows this structure works with `--from plan`:

```markdown
# change-name

## Why
One paragraph explaining the motivation.

## What Changes
- capability: description

## Tasks

### Phase 1: Foundation
- [ ] 1.1 First task
- [ ] 1.2 Second task
```

### Script adapters

Declare custom providers in `openspec/specutil.yaml`:

```yaml
providers:
  - name: jira
    command: "./hack/fetch-jira.sh {change}"
  - name: confluence
    command: "./hack/fetch-confluence.sh {change}"
```

Scripts receive the `--change` value as `{change}` and emit openspec-compatible markdown to stdout.


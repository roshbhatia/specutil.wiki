# Examples

Working examples live in the [`examples/`](https://github.com/roshbhatia/specutil/tree/main/examples) directory.

## bmad-project

### BMAD Project Example

A minimal BMAD-format project showing specutil's BMAD provider. BMAD stores work
as story files under `stories/`; specutil loads them as changes.

#### What's here

```
stories/
├── story-1.1.md    # Add User Authentication (In Progress)
└── story-1.2.md    # User Profile API (Draft)
```

Story 1.2 builds on the auth middleware from 1.1 — a natural dependency.

#### Try it

Run all commands from this directory (`examples/bmad-project/`).

```bash
### List all stories as change names
specutil --from bmad render --as rfc --change story-1.1

### Render as a design doc
specutil --from bmad render --as design --change story-1.1

### See what a Linear sync plan would look like
specutil --from bmad plan --target linear --change story-1.1

### Interactive kanban
specutil --from bmad tui

### Dependency graph (mermaid)
specutil --from bmad graph --as mermaid
```

#### Workflow

```bash
### 1. Render story 1.1 for a design review
specutil --from bmad render --as rfc --change story-1.1 -o /tmp/auth-rfc.md

### 2. Plan tasks for Linear
specutil --from bmad plan --target linear --change story-1.1 -o /tmp/auth-plan.json

### 3. After syncing via the sync-to-linear skill, record the IDs:
###    specutil --from bmad lock set <identity> <linear-id> --target linear --change story-1.1
```

## getting-started

### Getting Started — specutil integration example

A minimal two-change OpenSpec repository demonstrating specutil's full workflow:
dependency DAG, rendering, sync planning, and the web dashboard.

#### What's here

```
openspec/
├── specutil.yaml                          # cross-change dependency manifest
└── changes/
    ├── add-auth-layer/                    # Phase 1: JWT auth middleware
    │   ├── proposal.md
    │   ├── tasks.md
    │   └── specs/auth-service/spec.md
    └── user-profile-api/                  # Phase 2: depends on add-auth-layer
        ├── proposal.md
        └── tasks.md
```

`user-profile-api` depends on `add-auth-layer` — the profile endpoints read
caller identity from JWT claims that the auth middleware puts in context.

#### Try it

Run all commands from this directory (`examples/getting-started/`).

```bash
### View the interactive terminal dashboard
specutil tui

### Open the web dashboard in your browser
specutil web

### Inspect the dependency graph
specutil graph --as mermaid

### Render add-auth-layer as an RFC
specutil render add-auth-layer --as rfc

### See what a Linear sync would create
specutil plan add-auth-layer --target linear

### Check for inferred dependency candidates
specutil graph --suggest
```

#### Workflow: render → plan → sync

```bash
### 1. Render the proposal as a design doc for review
specutil render add-auth-layer --as design -o /tmp/auth-design.md

### 2. Emit the sync plan (no network calls)
specutil plan add-auth-layer --target linear -o /tmp/auth-plan.json

### 3. Inspect what would be created
cat /tmp/auth-plan.json | jq '.operations[].action'

### 4. After syncing (via the sync-to-linear skill), record the mapping:
###    specutil lock set <identity> <linear-id> --target linear --change add-auth-layer

### 5. Check for drift after edits
specutil diff add-auth-layer --target linear
```

## plan-md

### plan.md Example

A standalone `plan.md` file used with specutil's `plan` input provider — no
framework setup required. Drop a `plan.md` in any directory and specutil can
render it or plan tasks from it.

#### What's here

```
plan.md    # Billing retry feature plan with phases and tasks
```

#### Try it

Run all commands from this directory (`examples/plan-md/`).

```bash
### Render the plan as an RFC
specutil --from plan render --as rfc --change billing-retry

### Render as a design doc
specutil --from plan render --as design --change billing-retry

### See the Linear sync plan
specutil --from plan plan --target linear --change billing-retry

### View in the TUI kanban
specutil --from plan tui
```

#### Reading from stdin

The plan provider also accepts stdin — useful for piping:

```bash
cat plan.md | specutil --from stdin render --as rfc --change billing-retry
```

#### Structure

A `plan.md` uses the same section conventions as OpenSpec's proposal + tasks artifacts:

| Section           | Maps to          | Notes                                      |
|-------------------|------------------|--------------------------------------------|
| `## Why`          | proposal.why     | Required for RFC/design render             |
| `## What Changes` | proposal.what    | Required for RFC/design render             |
| `## Capabilities` | proposal.caps    | Optional; structured capability list       |
| `## Impact`       | proposal.impact  | Optional; code/infra impact summary        |
| `## Phases`       | tasks.phases     | Numbered phases with task checkboxes       |

Any section can be omitted; specutil emits a warning but continues rendering.


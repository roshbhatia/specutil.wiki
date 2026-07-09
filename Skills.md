# Skills

Skills drive remote writes — the binary produces a plan; a skill applies it.

## sync-to-github-issues

---
name: sync-to-github-issues
description: Sync an OpenSpec change's tasks to GitHub Issues using the deterministic specutil CLI for planning and the gh CLI for the remote writes. Use when the user wants to push, sync, or reconcile OpenSpec tasks as GitHub Issues, or asks to "create GitHub issues" from a change.
license: MIT
compatibility: Requires the specutil binary on PATH and the gh CLI authenticated.
allowed-tools: Bash(specutil:*) Bash(gh:*) AskUserQuestion
metadata:
  author: specutil
  version: "1.0"
---

# Sync OpenSpec tasks to GitHub Issues

This skill is the **apply** half of specutil's determinism boundary. The
`specutil` binary is pure and never touches the network: it parses the change,
computes a deterministic plan with pre-rendered issue bodies, and owns the
local identity map (lockfile). You, the agent, are the **only** thing that
calls the GitHub API — via `gh issue` — and every local-state mutation routes
back through `specutil lock set`.

Never reimplement planning, label derivation, or body rendering. If you need
to know what to do, ask the binary.

## Inputs

- `<change>`: the change name (e.g. `add-auth`). If omitted and only one change
  exists, the binary auto-selects it; otherwise ask the user.
- `--auto` (optional): skip the per-operation confirmation prompt.
- `--repo` (optional): GitHub repo in `owner/name` form (e.g. `acme/backend`).
  If omitted, `gh` uses the current repo.

## Flow: plan → review → write → lock set

### 1. Plan (deterministic, offline)

```bash
specutil plan --change <change> --target github-issues
```

This emits JSON to stdout. Each operation in the `operations` array includes a
`github` object with pre-rendered fields:

```json
{
  "change": "add-auth",
  "target": "github-issues",
  "operations": [
    {
      "kind": "create",
      "identity": "01ac2154...",
      "contentHash": "b649...",
      "title": "1.1 Add login form",
      "ref": "1.1",
      "github": {
        "labels": ["phase:foundation"],
        "milestone": "add-auth",
        "body": "**Change:** add-auth\n**Phase:** Foundation\n..."
      }
    },
    {

## sync-to-linear

---
name: sync-to-linear
description: Sync an OpenSpec change's tasks to Linear issues using the deterministic specutil CLI for planning and the Linear MCP tools for the remote writes. Use when the user wants to push, sync, or reconcile OpenSpec tasks as Linear issues, or asks to "create Linear tickets" from a change.
license: MIT
compatibility: Requires the specutil binary on PATH and the Linear MCP server connected.
allowed-tools: Bash(specutil:*) mcp__claude_ai_Linear__save_issue mcp__claude_ai_Linear__get_issue mcp__claude_ai_Linear__list_teams AskUserQuestion
metadata:
  author: specutil
  version: "1.0"
---

# Sync OpenSpec tasks to Linear

This skill is the **apply** half of specutil's determinism boundary. The
`specutil` binary is pure and never touches the network: it parses the change,
computes a deterministic plan, and owns the local identity map (lockfile). You,
the agent, are the **only** thing that talks to Linear — via the Linear MCP
tools — and every local-state mutation routes back through `specutil lock set`.

Never reimplement planning, hashing, or diffing here. If you need to know what
to do, ask the binary.

## Inputs

- `<change>`: the OpenSpec change name (e.g. `add-auth`). If omitted and only one
  change exists, the binary auto-selects it; otherwise ask the user.
- `--auto` (optional): the user said "just go do it" — skip the per-operation
  confirmation prompt. Without it, **confirm before every remote write** (default).
- The target Linear `team` (required by Linear to create issues). Ask the user
  once if you don't already know it; reuse it for the whole run.

## Flow: plan → review → write → lock set

### 1. Plan (deterministic, offline)

```bash
specutil plan <change> --target linear
```

This emits `plan.json` to stdout:

```json
{
  "change": "add-auth",
  "target": "linear",
  "operations": [
    { "kind": "create", "identity": "01ac2154...", "contentHash": "b649...", "title": "Add login form", "ref": "1.2" },
    { "kind": "update", "identity": "06d998fb...", "externalId": "ENG-42", "contentHash": "eb73...", "title": "Harden session cookie", "ref": "1.5" },
    { "kind": "orphan", "identity": "ghost...", "externalId": "ENG-7", "title": "Removed task" }
  ]
}
```

Operation kinds:
- **create** — no lock entry; you will create a new Linear issue.
- **update** — lock entry exists but the task content changed; you will update
  the existing issue named by `externalId`.
- **orphan** — a lock entry whose task no longer exists locally; the binary will
  not delete anything. Surface it to the user and let them decide (close the
  Linear issue, leave it, or remove the lock entry).

## sync-to-notion

---
name: sync-to-notion
description: Sync an OpenSpec change to Notion as an RFC or design doc using the deterministic specutil CLI for rendering/planning and the Notion MCP tools for the remote writes. Use when the user wants to push, sync, or publish an OpenSpec proposal as a Notion RFC or a spec as a Notion design doc.
license: MIT
compatibility: Requires the specutil binary on PATH and the Notion MCP server connected.
allowed-tools: Bash(specutil:*) mcp__claude_ai_Notion__notion-create-pages mcp__claude_ai_Notion__notion-update-page mcp__claude_ai_Notion__notion-fetch AskUserQuestion
metadata:
  author: specutil
  version: "1.0"
---

# Sync an OpenSpec change to Notion

This skill is the **apply** half of specutil's determinism boundary. The
`specutil` binary is pure and never touches the network: it renders the change
to Markdown deterministically and owns the local identity map (lockfile). You,
the agent, are the **only** thing that talks to Notion — via the Notion MCP
tools — and every local-state mutation routes back through `specutil lock set`.

Notion is **document-grained**, not task-grained: a change projects to one
Notion page (an RFC from the proposal, or a design doc from the design/specs),
not one page per task. So the unit of sync here is the whole rendered document.

## Markdown handling (resolved)

`notion-create-pages` and `notion-update-page` accept **Notion-flavored Markdown
directly** in their `content` field — there is no manual block conversion. Pass
the rendered Markdown straight through. For full fidelity on advanced
constructs (callouts, columns, toggles), first read the MCP resource
`notion://docs/enhanced-markdown-spec` via your client's resource interface and
adjust the rendered Markdown to match. Do **not** put the page title inside
`content`; set it under `properties.title`.

## Inputs

- `<change>`: the OpenSpec change name. If omitted and only one change exists,
  the binary auto-selects it; otherwise ask the user.
- Which projection: `rfc` (from the proposal) or `design` (from the design/specs).
- The destination Notion parent (a `page_id`, or a `data_source_id` if filing
  under a database). Ask the user once if unknown.
- `--auto` (optional): the user said "just go do it" — skip confirmation.
  Without it, **confirm before the remote write** (default).

## Flow: render → review → write → lock set

### 1. Render (deterministic, offline)

```bash
specutil render <change> --as rfc      # or: --as design
```

This emits clean Markdown to stdout. Capture it. The binary also computes a
content fingerprint you can record; use `specutil diff <change> --target notion`
to learn whether this is a create (no lock entry) or an update (content drifted
vs the lockfile).

### 2. Review (confirmation default)

Tell the user what you're about to publish: change name, projection (rfc/design),
destination parent, and create-vs-update. Unless `--auto` was given, use


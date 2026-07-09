# Skills

Skills drive remote writes — the binary produces a plan; a skill applies it.
Install skills via your AI coding assistant (Claude Code, Cursor, etc.).

## discover-deps

Discover and suggest inter-change dependency edges using specutil graph --suggest, optionally powered by an AI harness. Use when the user wants to find implied dependencies, asks "what depends on what", or needs to map relationships between changes before planning a sync.


# Discover inter-change dependency edges

This skill finds implied dependency relationships between OpenSpec changes and
helps you record them in `openspec/specutil.yaml`.

Run this before planning a sync (`specutil plan`) to ensure the graph reflects
actual ordering constraints. Missing edges mean changes that should wait for a
prerequisite may be synced out of order.

## Flow

### 1. Heuristic discovery (always)

```bash
specutil graph --suggest
```

This finds changes that share capabilities — where one change adds a capability
and another modifies it, a dependency is implied. Review the output.

### 2. AI-powered discovery (optional, recommended)

If an AI harness is available, run semantic analysis too:

```bash
# Pick the harness matching your environment
specutil graph --suggest --harness claude
specutil graph --suggest --harness gemini
specutil graph --suggest --harness codex
specutil graph --suggest --harness pi
```

The harness reads all change proposals and suggests edges based on semantic
relationships (API usage, data flow, shared concerns) that heuristics miss. Both
modes output a `SuggestReport` JSON with `candidates`; each candidate has `from`
(prerequisite), `to` (dependent), and `capability` (reason).

### 3. Review with user


## sync-to-github-issues

Sync an OpenSpec change's tasks to GitHub Issues using specutil CLI for planning and the gh CLI for the remote writes. Use when the user wants to push, sync, or reconcile OpenSpec tasks as GitHub Issues, or asks to "create GitHub issues" from a change.


# Sync OpenSpec tasks to GitHub Issues

The `specutil` binary reads your local change artifacts and produces a plan
with pre-rendered issue bodies; it never touches the network. You, the agent,
are the **only** thing that calls the GitHub API — via `gh issue` — and every
local-state mutation routes back through `specutil lock set`.

Never reimplement planning, label derivation, or body rendering. If you need
to know what to do, ask the binary.

## Inputs

- `<change>`: the change name (e.g. `add-auth`). If omitted and only one change
  exists, the binary auto-selects it; otherwise ask the user.
- `--auto` (optional): skip the per-operation confirmation prompt.
- `--repo` (optional): GitHub repo in `owner/name` form (e.g. `acme/backend`).
  If omitted, `gh` uses the current repo.

## Flow: plan → review → write → lock set

### 1. Plan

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

## sync-to-linear

Sync an OpenSpec change's tasks to Linear issues using specutil CLI for planning and the Linear MCP tools for the remote writes. Use when the user wants to push, sync, or reconcile OpenSpec tasks as Linear issues, or asks to "create Linear tickets" from a change.


# Sync OpenSpec tasks to Linear

The `specutil` binary reads your local change artifacts and produces a plan; it
never touches the network. You, the agent, are the **only** thing that talks to
Linear — via the Linear MCP tools — and every local-state mutation routes back
through `specutil lock set`.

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

### 1. Plan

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

## sync-to-notion

Sync an OpenSpec change to Notion as an RFC or design doc using specutil CLI for rendering/planning and the Notion MCP tools for the remote writes. Use when the user wants to push, sync, or publish an OpenSpec proposal as a Notion RFC or a spec as a Notion design doc.


# Sync an OpenSpec change to Notion

The `specutil` binary renders your local change artifacts to Markdown; it never
touches the network. You, the agent, are the **only** thing that talks to
Notion — via the Notion MCP tools — and every local-state mutation routes back
through `specutil lock set`.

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

### 1. Render

```bash
specutil render <change> --as rfc      # or: --as design
```



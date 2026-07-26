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


## review-change

Run a human review of a spec change and its code in the browser, then fold the result back into the change. Opens the annotated work graph and working-tree diff with `specutil web`, ingests the reviewer's exported feedback with `specutil review ingest`, and acts on the brief. Use when the user wants to review a plan, change, or diff, asks for feedback on a proposal, says "let me look at this before you build it", or asks what a reviewer said.


# Review a change with a human in the loop

Everything specutil renders is a projection of what you wrote. This is the one
path that goes the other way: a person annotates the change in a browser, and
their decision comes back as a document you act on.

The binary never opens a socket. The page has nowhere to post to. The loop
closes because the reviewer hands you a JSON export, not because anything
connects.

## When to run this

Run it before you start building a change, and again after you revise. A review
that predates your edits is reported as stale rather than counted as approval,
so re-running is cheap and never silently blesses unread text.

## Flow

### 1. Open the page

```bash
specutil web                                # the plan only
specutil web --diff --change <name>         # the plan and the code you wrote
```

Use `--diff` once you have written code. It shows the working-tree diff, new
files included, based on the commit recorded at the last review.

Tell the user to open the change they want to review, then:

- comment on any task (the box under each task card)
- comment on any diff hunk (the box under each hunk)
- tick "request removal" for a task that should not exist
- pick a decision: Approve, Request changes, or Comment only
- press "Copy feedback", or "Download" for a file

Do not ask them to describe their feedback in chat. The page collects it in a
form you can act on precisely, keyed to specific tasks.


## sync-to-github-issues

Sync a spec change's tasks to GitHub Issues using specutil CLI for planning and the gh CLI for the remote writes. Use when the user wants to push, sync, or reconcile spec tasks as GitHub Issues, or asks to "create GitHub issues" from a change.


# Sync spec tasks to GitHub Issues

The `specutil` binary reads your local change artifacts and produces a plan with
pre-rendered issue bodies; it never touches the network. You, the agent, are the
**only** thing that calls the GitHub API — via `gh` — and every local-state
mutation routes back through `specutil lock set`.

Never reimplement planning, label derivation, or body rendering. If you need to
know what to write, ask the binary.

## The naming contract

The plan is already written for a GitHub reader. Copy its fields verbatim.

- Never write a source task identifier (`1.1`, `2.3`) into a title, a body, or a
  comment.
- Never write a phase number (`## 1.`), a sibling key (`1a`, `1b`), or a spec
  delta keyword (`ADDED`, `MODIFIED`) into GitHub.
- Use `plan.title` (`Add auth layer`) as the milestone title, not the change
  slug. The slug stays in the lockfile only.

## Mapping

GitHub has one grouping level, so the change becomes the milestone and the
delivery stage becomes a label.

| Local concept | GitHub primitive | Plan field |
|---|---|---|
| Change | Milestone | `title`, `overview` |
| Phase | `stage:` label | `operations[].labels` |
| Task | Issue | `operations[].title`, `operations[].body` |
| Task kind | `kind:` label | `operations[].labels` |
| Stage ordering | Task list in the milestone description | see step 3 |

## Inputs

- `<change>`: the change name (e.g. `add-auth`). If omitted and only one change
  exists, the binary auto-selects it; otherwise ask the user.
- `--auto` (optional): skip the per-operation confirmation prompt.

## sync-to-linear

Sync a spec change's tasks to Linear issues using specutil CLI for planning and the Linear MCP tools for the remote writes. Use when the user wants to push, sync, or reconcile spec tasks as Linear issues, or asks to "create Linear tickets" from a change.


# Sync spec tasks to Linear

The `specutil` binary reads your local change artifacts and produces a plan; it
never touches the network. You, the agent, are the **only** thing that talks to
Linear — via the Linear MCP tools — and every local-state mutation routes back
through `specutil lock set`.

Never reimplement planning, hashing, diffing, or wording here. If you need to
know what to write, ask the binary.

## The naming contract

The plan is already written for a Linear reader. Copy its fields verbatim.

- Never write a source task identifier (`1.1`, `2.3`) into a title, a
  description, or a comment.
- Never write a phase number (`## 1.`), a sibling key (`1a`, `1b`), or a spec
  delta keyword (`ADDED`, `MODIFIED`) into Linear.
- Never write the change slug (`add-auth-layer`) as a reader-facing name. Use
  `plan.title` (`Add auth layer`). The slug stays in the lockfile only.

If you find yourself reformatting a title, stop. The binary already did it.

## Mapping

| Local concept | Linear primitive | Plan field |
|---|---|---|
| Change | Project | `title`, `summary`, `overview` |
| Phase | Project milestone | `milestones[]`, `operations[].milestone` |
| Task | Issue | `operations[].title`, `operations[].body` |
| Task order | Issue sort position | `operations[].position` |
| Task kind and stage | Labels | `operations[].labels` |
| Stage ordering | Blocking relations | see step 3 |

## Inputs

- `<change>`: the change name (e.g. `add-auth`). If omitted and only one change
  exists, the binary auto-selects it; otherwise ask the user.
- `--auto` (optional): the user said "just go do it" — skip the per-operation

## sync-to-notion

Sync a spec change to Notion as an RFC or design doc using specutil CLI for rendering/planning and the Notion MCP tools for the remote writes. Use when the user wants to push, sync, or publish a spec proposal as a Notion RFC or a spec as a Notion design doc.


# Sync a spec change to Notion

The `specutil` binary renders your local change artifacts to Markdown; it never
touches the network. You, the agent, are the **only** thing that talks to
Notion — via the Notion MCP tools — and every local-state mutation routes back
through `specutil lock set`.

Notion is **document-grained**, not task-grained: a change projects to one Notion
page (an RFC from the proposal, or a design doc from the design and specs), not
one page per task. The unit of sync is the whole rendered document.

## The naming contract

Notion readers are the furthest from the repository, so the rule is strictest.

- Never write a source task identifier (`1.1`, `2.3`), a phase number (`## 1.`),
  or a sibling key (`1a`, `1b`) into a page.
- Never write a spec delta keyword (`ADDED Requirements`, `MODIFIED`) into a
  page. The renderer already translated requirements into acceptance criteria.
- Use the rendered document title (`Add auth layer`), not the change slug
  (`add-auth-layer`). The slug stays in the lockfile only.

The renderer emits acceptance criteria as Given/When/Then checkboxes under a
requirement heading. Leave that structure intact — it is what makes the page
verifiable for a reader who has never seen the repository.

## Mapping

| Local concept | Notion primitive |
|---|---|
| Change | Page |
| Projection (rfc or design) | Page, one per projection |
| Requirement | Heading |
| Scenario | Checkbox item with Given/When/Then sub-bullets |
| Delivery stage | Heading in the tickets projection |

## Markdown handling (resolved)

`notion-create-pages` and `notion-update-page` accept **Notion-flavored Markdown


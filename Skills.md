# Skills

Skills drive remote writes — the binary produces a plan; a skill applies it.
Install skills via your AI coding assistant (Claude Code, Cursor, etc.).

## discover-deps

Find candidate ordering constraints between OpenSpec changes using shared capabilities or a configured suggestion provider. Review the evidence before recording an edge.


# Discover inter-change dependency edges

This skill finds implied dependency relationships between OpenSpec changes and
helps you record them in `openspec/specutil.yaml`.

Run this before planning multi-change work, so the graph reflects actual
ordering constraints. A missing edge means `specutil next` reports a change as
runnable when a prerequisite is still open.

## Flow

### 1. Heuristic discovery (always)

```bash
specutil graph --suggest
```

This finds changes that share capabilities, where one change adds a capability
and another modifies it, a dependency is implied. Review the output.

### 2. Optional semantic suggestions

When semantic analysis is wanted, select an installed suggestion provider. For the optional command provider, pass an executable configured to handle its prompt and return the expected JSON.

```sh
specutil graph --suggest --provider command --command my-agent
```

Both the heuristic and provider results use `candidates`. Each candidate names the prerequisite in `from`, the dependent change in `to`, and the reason in `capability`.

### 3. Review the candidates

Show new edges with their evidence. A request to discover dependencies ends with the proposed edges. If the user asks to apply particular edges, use that selection.

### 4. Apply accepted edges

For each accepted candidate `{from, to}`, add it to `openspec/specutil.yaml`.
The manifest accepts two equivalent spellings. Match whichever the file already
uses; use `changes:` for a new file.

## review-change

Collect a human review of an OpenSpec change and its diff in the specutil browser view. Import the exported feedback and check whether the verdict covers the current revision.


# Review a change with a human in the loop

Everything specutil renders is a projection of what you wrote. This is the one
path that goes the other way. A person annotates the change in a browser, and
their decision comes back as a document you act on.

The binary never opens a socket. The page has nowhere to post to. The loop
closes because the reviewer hands you a JSON export, not because anything
connects.

## When to run this

Run it before you start building a change, and again after you revise. A review
that predates your edits is reported as stale, never counted as approval.
Re-running is cheap and never silently blesses unread text.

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



# Skills

Skills drive remote writes — the binary produces a plan; a skill applies it.
Install skills via your AI coding assistant (Claude Code, Cursor, etc.).

## discover-deps

Discover and suggest inter-change dependency edges using specutil graph --suggest, optionally powered by an AI harness. Use when the user wants to find implied dependencies, asks "what depends on what", or needs to map relationships between changes before planning a sync.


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



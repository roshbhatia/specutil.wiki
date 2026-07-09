# CLI Reference

> Auto-generated from `specutil --help`. Always reflects the current binary.

## specutil
```
specutil parses spec-framework change artifacts (OpenSpec in v1) into a normalized IR and projects them into RFCs, design docs, tickets, dependency graphs, and visualizations. Remote writes are delegated to an agent via the shipped sync skills.

Usage:
  specutil [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  diff        Show what has drifted between local tasks and the sync lockfile
  graph       Output the cross-change dependency graph in various formats
  help        Help about any command
  lock        Read and write the task-to-external-ID mapping used by sync skills
  plan        Output a create/update/orphan plan for syncing tasks to an external tracker
  render      Render a change into a shareable document (rfc|design|tickets)
  tui         Open an interactive terminal view of the change board and dependency graph
  web         Open a browser view of the change board, dependency graph, and task details

Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -h, --help          help for specutil
  -C, --repo string   repository root containing the openspec/ directory (default ".")
  -v, --version       version for specutil

Use "specutil [command] --help" for more information about a command.
```

## specutil render
```
Projects an OpenSpec change into a human-readable document for sharing with
stakeholders. Three output formats are supported:

  rfc      — RFC-style proposal doc (Why, What Changes, Requirements)
  design   — Technical design doc (Context, Goals, Decisions, Rollout)
  tickets  — Flat task checklist suitable for copy-paste into a tracker

Output goes to stdout by default; use -o to write a file. Combine with
git hooks or CI to auto-generate docs on change commits, or run manually
when preparing a design review or sprint planning session.

Typical invocations:
  specutil render --as rfc --change my-change
  specutil render --as tickets -o tickets.md

Usage:
  specutil render [change] [flags]

Flags:
      --as string          target format: rfc|design|tickets (required)
      --change string      change name to render (or pass as positional arg)
  -h, --help               help for render
  -o, --out string         write output to a file instead of stdout
      --templates string   override built-in template directory

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil plan
```
Computes what create, update, and orphan operations are needed to reconcile
a change's tasks with an external tracker (Linear, Notion, etc.). The output
is a JSON plan consumed by the sync skills — you rarely invoke this directly.

How it fits in the workflow:
  1. Edit tasks in tasks.md
  2. specutil plan --target linear --change my-change
  3. A skill reads the plan and performs the actual Linear/Notion API calls
  4. The skill calls `specutil lock set` to record the mapping

Invoke manually when debugging sync issues or building custom integrations.

Usage:
  specutil plan [change] [flags]

Flags:
      --change string      change name to plan (or pass as positional arg)
  -h, --help               help for plan
  -o, --out string         write output to a file instead of stdout
      --target string      sync target namespace: linear|notion|github-issues (required)
      --templates string   override built-in template directory (used for github-issues body rendering)

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil diff
```
Compares the current tasks.md against the per-change lockfile to surface
what has been added, changed, or removed since the last sync. Output is JSON.

Use this to audit drift before re-running a sync, or to understand why a
plan would issue create/update operations. Like `plan`, this is normally
called by sync skills rather than directly — but it is useful for debugging
when a task appears to sync-but-not-update.

Example:
  specutil diff --target linear --change my-change | jq '.changed'

Usage:
  specutil diff [change] [flags]

Flags:
      --change string   change name to diff (or pass as positional arg)
  -h, --help            help for diff
  -o, --out string      write output to a file instead of stdout
      --target string   sync target namespace: linear|notion|github-issues (required)

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil lock
```
Manages the per-change lockfile that records which local task maps to which
external ticket (Linear issue ID, Notion page ID, etc.).

  lock get <identity>                    — read a mapping; exits 3 if absent
  lock set <identity> <external-id>      — write a mapping

The lockfile is written by sync skills after they create or update an external
record. You should rarely need to call this directly — use `specutil diff` to
audit the mapping state, and `specutil plan` to preview what a sync would do.

When a task is renamed or moved between stages, the identity hash changes and
the old mapping becomes orphaned — `specutil plan` will flag it for deletion.

Usage:
  specutil lock [command]

Available Commands:
  get         Read a lock entry; exits 3 if no mapping exists
  set         Write a lock entry

Flags:
      --change string   change owning the lockfile
  -h, --help            help for lock
      --target string   sync target namespace (e.g. linear|notion)

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")

Use "specutil lock [command] --help" for more information about a command.
```

## specutil graph
```
Projects the cross-change dependency DAG into a machine-readable format for
integration with external tools. Primarily used by the skills and CI scripts;
for interactive browsing use `specutil web` or `specutil tui` instead.

Output formats:
  json     — Full graph model (nodes + edges) as JSON [default]
  mermaid  — Mermaid graph definition for embedding in docs or GitHub
  dot      — Graphviz DOT format for rendering with graphviz tools
  detail   — Per-change ticket detail feed (same as DETAIL in web view)

The --suggest flag infers candidate edges from shared capabilities without
writing anything. Pair with --harness to use an AI model (claude, gemini,
codex, pi, or any binary on PATH) for deeper semantic analysis.

Typical invocations:
  specutil graph --as mermaid                      # insert into a doc or README
  specutil graph --suggest                         # discover implied edges
  specutil graph --suggest --harness claude        # AI-powered discovery
  specutil graph --as json | jq                    # pipe to other tools

Usage:
  specutil graph [flags]

Flags:
      --as string        output format: json|mermaid|dot|detail (default "json")
      --harness string   AI harness for --suggest: claude|gemini|codex|pi|<binary> (default: heuristic only)
  -h, --help             help for graph
  -o, --out string       write output to a file instead of stdout
      --suggest          infer candidate edges from shared capabilities (read-only)

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil tui
```
Launches a keyboard-driven terminal UI with the same three views as
`specutil web` but rendered in the terminal — no browser required.

  Kanban  — lifecycle columns (proposed/active/archived) with progress cards.
            Left/right arrows move the selection; Enter opens the detail panel.

  Graph   — depth-ordered dependency columns; selection highlights neighbors.
            Tab switches between Kanban and Graph.

  Detail  — side panel showing the execution plan, Why/What Changes narrative,
            outstanding tasks, and per-stage progress meters.

Use `specutil web` when you want a shareable link or richer rendering.
Use `specutil tui` for quick in-terminal review or when a browser isn't handy.

Usage:
  specutil tui [flags]

Flags:
  -h, --help   help for tui

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil web
```
Renders all OpenSpec changes into a self-contained HTML file and opens it
in the default browser. The page has three views:

  Kanban  — lifecycle board (proposed / active / archived) with per-change
            progress meters. Click a card to open the detail drilldown.

  Graph   — interactive DAG showing each change's stages as nodes with
            sequential edges within changes and dependency edges across them.
            Hover to inspect a change; click to open its detail drilldown.

  Detail  — per-change drilldown: execution plan (stages → tasks), Why /
            What Changes narrative, outstanding tasks, and per-stage chart.

A fresh file is written to the system temp directory on each invocation so
you always see current data; old files accumulate in /tmp and can be cleared
periodically. Pass -o to write a specific path or '-' for stdout.

This is the primary day-to-day interface for spec review and progress
tracking. The TUI (specutil tui) provides the same views in the terminal.

Usage:
  specutil web [flags]

Flags:
  -h, --help         help for web
      --open         open the generated page in the default browser (default true)
  -o, --out string   output HTML file path (default: timestamped temp file; '-' for stdout)

Global Flags:
      --from string   input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil lock get / set
```
Read a lock entry; exits 3 if no mapping exists

Usage:
  specutil lock get <identity> [flags]

Flags:
  -h, --help   help for get

Global Flags:
      --change string   change owning the lockfile
      --from string     input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string     repository root containing the openspec/ directory (default ".")
      --target string   sync target namespace (e.g. linear|notion)

Write a lock entry

Usage:
  specutil lock set <identity> <external-id> [flags]

Flags:
      --content-hash string   content hash to record for drift detection
  -h, --help                  help for set
      --title string          item title to retain for fuzzy re-match

Global Flags:
      --change string   change owning the lockfile
      --from string     input provider: openspec|bmad|plan|stdin|<script-adapter> (default: auto-detect)
  -C, --repo string     repository root containing the openspec/ directory (default ".")
      --target string   sync target namespace (e.g. linear|notion)
```

# CLI Reference

> Auto-generated from `specutil --help`. Always reflects the current binary.

## specutil
```
specutil parses spec-framework change artifacts (OpenSpec in v1) into a normalized IR and projects them into RFCs, design docs, tickets, dependency graphs, and visualizations. It performs no network I/O.

Usage:
  specutil [command]

Available Commands:
  check       Validate changes against the rubric declared in specutil.yaml
  completion  Generate the autocompletion script for the specified shell
  graph       Output the cross-change dependency graph in various formats
  help        Help about any command
  next        Report which subtasks are runnable now
  render      Render a change into a shareable document (rfc|design|tickets)
  review      Record a human verdict on a change and report what moved since
  web         Open a browser view of the change board, dependency graph, and task details

Flags:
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
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil plan
```
Error: unknown command "plan" for "specutil"
Run 'specutil --help' for usage.
```

## specutil diff
```
Error: unknown command "diff" for "specutil"
Run 'specutil --help' for usage.
```

## specutil lock
```
Error: unknown command "lock" for "specutil"
Run 'specutil --help' for usage.
```

## specutil graph
```
Projects the cross-change dependency DAG into a machine-readable format for
integration with external tools. Primarily used by the skills and CI scripts;
for interactive browsing use `specutil web` instead.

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
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil web
```
Renders all OpenSpec changes into a self-contained HTML file and opens it
in the default browser. The page has three views:

  Kanban  — lifecycle board (proposed / active / archived) with per-change
            progress meters. Click a card to open the detail drilldown.

  Graph   — dependency DAG laid out in waves. A wave is the set of changes
            whose prerequisites are all satisfied at the same depth, so every
            change in a wave can be worked in parallel. Node color encodes
            readiness (ready / in progress / blocked / waiting / done).

  Detail  — per-change drilldown: execution plan (stages → tasks), Why /
            What Changes narrative, outstanding tasks, and per-stage chart.

Every task takes a comment or a removal request, and the Detail view collects
a decision. 'Copy feedback' and 'Download' produce the JSON that
`specutil review ingest` folds back into the change. Nothing is posted: there
is no server behind the page.

Pass --diff to review the working-tree code alongside the plan. It runs git
locally, needs --change to say which change the diff belongs to, and defaults
its base to the commit recorded at that change's last review.

A fresh file is written to the system temp directory on each invocation so
you always see current data; old files accumulate in /tmp and can be cleared
periodically. Pass -o to write a specific path or '-' for stdout.

Usage:
  specutil web [flags]

Flags:
      --base string     git ref for --diff (default: the reviewed commit, else HEAD)
      --change string   change the --diff belongs to
      --diff            include the working-tree diff for annotation (requires a single change)
  -h, --help            help for web
      --open            open the generated page in the default browser (default true)
  -o, --out string      output HTML file path (default: timestamped temp file; '-' for stdout)

Global Flags:
  -C, --repo string   repository root containing the openspec/ directory (default ".")
```

## specutil lock get / set
```
Error: unknown command "lock" for "specutil"
Run 'specutil --help' for usage.

Error: unknown command "lock" for "specutil"
Run 'specutil --help' for usage.
```

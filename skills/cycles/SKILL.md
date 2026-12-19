---
name: cycles
description: Finds recursive call loops and inheritance cycles in Anton Core's code graph, for one symbol, a package or the whole repo. Use for 'do functions in X call each other in a loop', 'recursive call cycles', 'does X call itself' or 'inheritance cycle'.
allowed-tools: Bash
---

## What it does

Finds simple directed cycles among symbols, each reported once with its edge types and per-hop confidence: functions that recurse through each other, or classes through inheritance. The graph has no import edge, so a loop between packages is the compiler's to report, not this query's. With `--containing X`, every simple cycle through `X`; without it, every strongly connected component holding a function, method or component yields its shortest cycle, over the whole graph.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

```
anton graph query cycle-detect [--containing <X>] --rel-types CALLS --max-cycles K --max-cycle-len N [--exclude-ambiguous] [--repo <slug>]
```

`--containing` takes a symbol id: resolve a name with `anton memory recall --code --query <name>` first. For a package, run all-mode and keep the cycles whose nodes sit under its path. For inheritance cycles, pass `--containing <Class> --rel-types EXTENDS,IMPLEMENTS`. Outside any checkout of the repo, pass `--repo <slug>`; inside a linked worktree the walk answers for its branch. Callers, callees, blast radius and call chains are [code-graph](../code-graph/SKILL.md)'s.

## Output

One row per cycle, shortest first, its `path[]` closing on its first node; `nodes` maps ids to titles and paths. `truncated` means `--max-cycles` cut the list. An unknown seed id or rel-type is an error, not an empty result. A `warnings` entry says the store is still building or stale and what to tell the operator.

Contract: `graph-query` in the anton-core CLI contract.

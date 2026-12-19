---
name: code-graph
description: Answers code-structure questions from Anton Core's code graph — callers, callees, blast radius and call chains. Use for 'who calls X', 'find usages of X', 'what does X call', 'what breaks if I change X' or 'how does A reach B', not grep.
allowed-tools: Bash
---

## What it does

Walks the graph each indexed repo keeps of its functions, methods, types and components, joined by `CALLS`, `EXTENDS`, `IMPLEMENTS`, `REFERENCES` and `RENDERS` edges. A `CALLS` edge is sourced at the enclosing function or method, so a caller is the calling function, not its file. `REFERENCES` is a markdown link to a document or heading: code that merely uses a type is not an edge, so a type's users show up only through calls, inheritance and renders.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

Every query takes symbol ids: resolve a name with `anton memory recall --code --query <name>` first, unless the input already is one. When several symbols share a name, `graph level --find` tells them apart by the chain of directories and files that reaches each. Outside any checkout of the repo, pass `--repo <slug>`; inside a linked worktree a query answers for its branch.

| Question | Query |
|---|---|
| who calls X, find usages of X | `transitive-walk --direction in --rel-types CALLS` |
| what X calls, all the way down | `transitive-walk --direction out --rel-types CALLS` |
| what breaks if X changes | `transitive-walk --direction in` over all five types |
| which complex dependents hurt most | `dependents-by-complexity` (defaults `--depth 5 --min-cyc 5 --top-n 30`; symbols with no cyclomatic score drop out) |
| how A reaches B | `paths-between`; `--shortest` for one chain |

```
anton graph query transitive-walk --seed-id <id> --direction in|out --rel-types CALLS[,EXTENDS,IMPLEMENTS,REFERENCES,RENDERS] --depth N [--exclude-ambiguous] [--repo <slug>]
anton graph query dependents-by-complexity --seed-id <id> --rel-types CALLS,EXTENDS,IMPLEMENTS,REFERENCES,RENDERS --depth N --min-cyc M --top-n K [--exclude-ambiguous] [--repo <slug>]
anton graph query paths-between --from-id <A> --to-id <B> --rel-types CALLS --max-depth N --max-paths K [--shortest] [--exclude-ambiguous] [--repo <slug>]
anton graph level --find <name> --view <slug>
anton graph level --view <slug> [--parent d:<dir>]
```

`--rel-types` is a comma-separated list or a JSON array; an unknown type or malformed JSON is refused with `invalid_argument`. Third-party code is not in the graph, so a walk into a library stops there.

Recursive call loops and inheritance cycles are [cycles](../cycles/SKILL.md)'s.

For a directory's size and coupling rather than one symbol, read a level of the repo's view with `graph level --view`; `anton graph views` lists the views.

## Output

One row per path, sorted by hop (`paths-between`: shortest first): a symbol reached by two paths appears twice, so count distinct `id`s for "how many callers", and repeats count against `--top-n`. `nodes` maps each id to its title and kind. Each row's `edge_types[]` says which relation entered it (`─CALLS─▶`, `─EXTENDS─▶`), with per-hop confidence on paths. An unreachable target is `rows: []`. An unknown seed id or rel-type is an error, not an empty result. A `warnings` entry says the store is still building or stale and what to tell the operator.

Contract: `graph-query`, `graph-level` in the anton-core CLI contract.

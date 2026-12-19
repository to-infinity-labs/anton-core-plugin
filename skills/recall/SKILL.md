---
name: recall
description: Searches Anton Core's saved notes, decisions, documents and sessions, and reads hits in full. Use for 'what do we know about X', 'what did I save about X', 'where is X defined' (--code), 'show me item ref-…' or 'tell me more about it'.
allowed-tools: Bash
---

## What it does

One ranked search over memory: meaning (vector), words (full text), the relationship graph, and freshness, fused. `--code` searches the current repo's code symbols instead, `--docs` its documents, and `--all` all three. A hit's id then reads its full body; what links to it is [explore](../explore/SKILL.md)'s.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

```
anton memory recall --query <text> [--code | --docs | --all] [--repo <slug>] [--type T]... [--tag T]... [--limit N] [--on-error] [--include-tests] [--format json|text]
anton repos add <path>
anton repos sync [--source <slug>]
```

One of `--query`, `--type` or `--tag` is required. `--on-error` treats the query as error text and ranks recorded fixes first. Outside any checkout of the repo, pass `--repo <slug>` with `--code`, `--docs` or `--all`. Code recall ranks test-file symbols below production ones; `--include-tests` lifts that. A code symbol's callers, callees and impact are the [code-graph](../code-graph/SKILL.md) skill's.

### Reading hits

```
anton item get --ids <id1>,<id2>[,...] [--session-id <sid>] [--include-relationships] [--no-bump]
```

`item get` returns full bodies; quote from its `content`, not the recall snippet. It reads the first 10 ids and drops the rest without naming them, so split a longer list across calls. Fetching two or more together records that they were read together, which teaches retrieval what belongs with what. `--include-relationships` adds each item's edges, suppressed ones marked.

## Output

`memory recall`: `items`, best first, each with an `id`. `--format text` renders a `<memory>` block, one `<hit>` per result with `id`, `type`, `cos` (vector similarity, `-` when none), `age` (memory hits only) and, for a code hit, `source` as `<slug>:<path>:<line>`; a `superseded-by` attribute marks a record replaced by a newer one. Read `warnings` before saying nothing was found: one naming `anton repos add` or `anton repos sync` means the repo is not indexed yet, so index it rather than rephrasing the query.

`item get`: `items` in input order, each with its full `content`; `missing_ids` lists ids that resolved to nothing.

Contract: `memory-recall`, `repos-add`, `repos-sync`, `item-get` in the anton-core CLI contract.

## Curation

A hit reflects what was true when it was saved; stale means inaccurate, not old. Check a hit's claim about state that moves (a PR open, a task in flight) before relying on it, and fix a wrong one in the same turn with [save](../save/SKILL.md), [remove](../remove/SKILL.md) or `anton task complete`.

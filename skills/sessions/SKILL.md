---
name: sessions
description: Reviews past coding sessions — counts, durations, tools, flags, tokens — and lists, approves or dismisses deep analysis's suggestions. Use for 'how did my sessions go this week', 'session stats', 'what did deep analysis suggest' or 'pending improvements'.
allowed-tools: Bash
---

## What it does

Reads what the session-end pass recorded about each session — a rollup over N days, a recent list, one session's detail — and works the review queue of deep analysis's suggestions. Approving records a suggestion as adopted; dismissing keeps it on record, hides it, and stops it being suggested again. Deep analysis never edits a file itself.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

```
anton session stats [--days N] [--harness claude|codex]
anton session list [--since <epoch-ms>] [--limit N] [--harness claude|codex]
anton session get --session-id <session-id>
anton improvement list [--pending-only | --applied-only | --regressed] [--limit N] [--since <epoch-ms|ISO-8601>]
anton improvement approve --id <id>
anton improvement dismiss --id <id>
```

For "how did my sessions go", run `session stats --days 30` and `session list --limit 10` together; "this week" is `--days 7`. `session list --since` is epoch milliseconds, not a date.

A bare `improvement list` returns both pending and applied rows; pass `--pending-only` for the queue. Approving may come with an offer to carry out the suggestion's described action, which needs the operator's explicit go.

## Output

`session stats` gives the session count, average duration and messages, flagged sessions, the top tools, `improvements` (pending), `improvement_regressions` (approved improvements whose flag rate rose) and `token_total` — main-transcript tokens only; subagent spend is in the [usage](../usage/SKILL.md) ledger. A list row carries `has_flags: 1` only when the session raised flags.

`improvement list`: `improvements`, newest first, each with its `item_id` (`impr-<16 hex>`), `category`, `target` and `state`. An approved row carries `decided_at` and an `effect`: the flag rate of sessions on its flag types for `window_days` before the approval against after, with a `verdict` of `improved`, `flat`, `regressed`, `insufficient` (too few sessions yet) or `undated`. Report a regression plainly, and say once that the measure is a correlation: it splits at the approval, spans every project, and backfilled sessions use today's thresholds. `--regressed` lists only the regressed ones. Report the remaining pending count after each approve or dismiss. An unknown id is `entity_not_found`.

Contract: `session-stats`, `session-list`, `session-get`, `improvement-list`, `improvement-approve`, `improvement-dismiss` in the anton-core CLI contract.

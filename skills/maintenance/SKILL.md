---
name: maintenance
description: Runs maintenance jobs in the foreground — daily cycle, consolidate, calibrate, dedup, purge, prune, retry, reset, status. Use for "run maintenance", "retry failed extractions", "dedupe tasks", "purge stale items", or "check maintenance status".
allowed-tools: Bash
disable-model-invocation: true
---

## What it does

Runs by hand the jobs the session hooks run in the background, under the same maintenance lock, so the two never race.

## When to use

- "run maintenance", "retry failed extractions", "dedupe tasks"
- "purge stale items", "reap orphaned graph stores", "reset access log", "re-judge refused pairs"
- "calibrate the judge thresholds", "consolidate now", "prune ineligible judge edges"
- "check maintenance status", `maintenance`

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

```
anton maintenance run [--dry-run] [--force] [--continue-on-error]
anton maintenance consolidate [--dry-run] [--force] [--quiet]
anton maintenance dedup --target tasks [--dry-run]
anton maintenance purge --target {stale|legacy-stubs} [--dry-run]
anton maintenance purge --target token-usage --before <YYYY-MM> [--dry-run]
anton maintenance prune --target graph-stores [--dry-run] [--include-populated --force] [--quiet]
anton maintenance prune-edges --target ineligible [--apply]
anton maintenance retry --target extraction [--limit N] [--dry-run]
anton maintenance calibrate --target link [--dry-run]
anton maintenance reset --target {access-log|extraction-rejected|judged-refusals|judged-unjudgeable|problem-reports|validation-unknown} [--dry-run]
anton maintenance reindex --target knowledge [--dry-run]
anton maintenance repair --target {fts|invariants} [--dry-run]
anton maintenance status [--history Nd]
```

Every write verb but `prune-edges` takes `--dry-run`, and `prune-edges` previews unless `--apply`: preview first and show the operator what would change.

- **`run`** is the daily cycle: ten jobs in a fixed order, starting with `fts_heal`, which rebuilds any full-text index that fails its integrity check. It runs once a day: a second `run` inside 24 hours of the last full success returns `jobs_run: []` and does nothing, unless `--force`. A non-empty `fts_heal.fts_still_failing` means the table behind that index is damaged; report it rather than retrying.
- **`consolidate`** builds the knowledge graph now; SessionStart runs one pass a day by itself. After the engine hits a rate limit, passes report `stop_reason: cooldown` and spend nothing until the reset; `--force` overrides that and the daily cooldowns. A pass whose judge reports a problem of any kind but `input` stops with `stop_reason: problem`; `anton report health` names the job under `headless_problems`.
- **`calibrate --target link`** suggests values for `link.auto_relate_min` and `link.min_similarity` from the judge's settled verdicts. It never writes them, and a `null` suggestion means too little evidence. Run it after a model change or re-embed.
- **`reset --target judged-refusals`** reopens pairs the judge refused, for a model revision that refuses a whole class; `related` and `not_related` verdicts are permanent. **`judged-unjudgeable`** reopens pairs retired after failing at the attempt cap. **`validation-unknown`** clears the validate pass's `unknown` verdicts, so those items are checked again on the next pass instead of after `validate.revalidate_days`. **`problem-reports`** acknowledges the headless problem reports `headless_problems` warns on: run it once the cause is fixed, never to silence a report you have not read. It deletes nothing and reports `cleared`. **`extraction-rejected`** returns the extraction stubs parked as permanently rejected to the retry queue, for a model or prompt fault that refused content it should have read; follow it with `retry --target extraction`. It reports `reopened`.
- **`purge --target token-usage`** is the only way rows leave the token ledger: it deletes the months strictly earlier than the one given, and refuses any month holding a session whose transcript is still on disk, since that spend is still auditable.
- **`prune --target graph-stores`** deletes code-graph stores whose repo is unregistered, gone from disk and holding no indexed files, and sweeps config rows left for unregistered repos. Every run, a `--dry-run` included, records one `GRAPH_STORES_PRUNED` event. `--include-populated --force` also deletes stores that still hold an index: use it only when the operator asks for it by name.
- **`prune-edges --target ineligible`** previews, unless `--apply`, the judge-minted edges with a templated end, then deletes them and reopens both ends of each to the next link pass; it refuses with `precondition_incomplete` until the daily cycle has backfilled the consolidation class: run `anton maintenance run --force`, since inside the daily cooldown a plain `run` runs no job.

## Output

Each verb returns one result: `jobs_run` and a result per job for `run`; `target` and its counts, plus `dry_run` (`applied` for `prune-edges`), for the targeted verbs; `link`, `dream`, `validate` and `run_all` blocks for `consolidate`; `report.last_run`, the last day's event counts and each consolidation stage's newest pass (`report.passes`) for `status`. A held lock is `concurrent_run` (exit 4): another maintenance run is in progress, so wait rather than retry at once. An unknown `--target` is `bad_input`, naming the accepted values.

Contract: `maintenance-run`, `maintenance-consolidate`, `maintenance-dedup`, `maintenance-purge`, `maintenance-prune`, `maintenance-prune-edges`, `maintenance-retry`, `maintenance-calibrate`, `maintenance-reset`, `maintenance-reindex`, `maintenance-repair`, `maintenance-status` in the anton-core CLI contract.

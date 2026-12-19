---
name: bulk-import
description: Imports a whole directory of files into Anton Core's memory, resuming an interrupted run. Use for 'import every markdown file in a folder', 'bulk import this folder' or 'ingest this directory'. For one file, use `save`.
allowed-tools: Bash
---

## What it does

Walks a directory and sends each file through the same intake as `save`, in concurrent batches. Each imported file is tagged with its content hash, so a re-run skips what is already in and an interrupted run picks up where it stopped.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

```
anton item bulk-import --path <dir> [--recursive] [--dry-run] [--format json|jsonl|summary] [--concurrency N] [--consolidate]
```

Preview with `--dry-run` first and tell the operator the file count. `--recursive` walks subdirectories; `--format summary` gives one closing summary instead of a line per file. `--consolidate` builds the graph over the import straight after a clean run; without it, that happens in the daily pass.

A re-run resumes from the content hashes; split a very large tree across sessions.

## Output

`imported`, `skipped` (already imported) and `errors`. `halted` with a `halt_reason` means the run stopped early, for example after repeated extractor failures; a re-run resumes it. A non-zero `degraded_no_vector` counts items saved without a vector, not yet searchable by meaning.

Contract: `item-bulk-import` in the anton-core CLI contract.

---
name: save
description: Saves, corrects and links durable memories in Anton Core, in place of native auto memory. Use for 'remember that…', 'save this', 'note that we decided…', 'that note is wrong, fix it', 'retag it' or 'this note supersedes that one'.
allowed-tools: Bash
---

## What it does

The one way content enters memory, and the way a stored item is corrected or linked. New content goes through intake, is deduplicated against what is stored, and is written with its relationships. A correction rewrites an item in place, keeping its id and edges, and re-embeds changed content. A link writes an operator edge between two items, which outranks any the pipeline infers for that pair.

## How

Run the command that fits with Bash, then answer from what it prints. Never answer before it has run: what the store holds is unknown until it does.

Before saving, `anton memory recall` what is already stored on the subject. If the new note corrects one, update that one in place rather than adding a competing version; when the old record must be kept, save the correction with `--relate supersedes:<old-id>`, so recall marks the old hit superseded. Never leave two unmarked records disagreeing.

### Save

```
anton item save --type <type> --title <title> --content <text> [--provenance <kind>] [--evidence <text>] [--summary S] [--importance F] [--relate <type>:<target-id> ...] [--tag <name> ...]
anton item save --source-path <file> [--tag <name> ...]
anton item save --items-json <array> | --items-file <file> [--tag <name> ...]
```

For a typed note, the first form. `--type` is one of `document`, `reference`, `project`, `feedback`, `note`, `fact`, `decision`, `question`; anything else is stored as `note` with the original kept on a `raw_type:` tag. `--importance` is `[0.0, 1.0]`, default 1. `--tag` takes one tag per occurrence. `--relate supersedes:<old-id>` links the new item over an existing one in the same write (first form only).

Always say how the note is known. `--provenance` is `ran` (a command or test showed it), `read` (a file read; `--evidence` names `path[:line]`, required), `operator` (the operator said it), `extracted` (taken from a document) or `inferred` (your own conclusion). `--evidence` says what showed it: the command, the path, the quote. Recall ranks checked notes above inferred ones, so never claim `ran` or `read` for something you did not run or read.

`--source-path` runs the full intake pipeline over a file and labels each item itself, so `--provenance` is refused there. A batch is a JSON array of `{type, title, content}` objects with optional `summary`, `tags`, `key`, `relations`, `provenance` and `evidence` (`[{"type":"supersedes","target":"<id or @key>"}]`); any other field rejects it, and the whole batch is validated and written in one transaction. For a whole directory, use [bulk-import](../bulk-import/SKILL.md).

### Correct

```
anton item update --id <id> [--title <title>] [--summary <summary>] [--content <text>] [--tag <name> ...] [--provenance <kind>] [--evidence <text>]
```

Without an id, find it with `anton memory recall --query <subject>`. Pass at least one field. `--tag` replaces the whole tag set: to add a tag, read the current tags with `anton item get --ids <id>` and pass every one you keep plus the new one. When you have checked the note against ground truth, record how with `--provenance` and `--evidence`, as for a save; `--evidence` alone updates it under the stored kind, and is refused on a note that has none yet. A new `--provenance` without `--evidence` drops the old evidence, so pass both when the kind changes. Any edit but a retag clears a stale flag the validate pass set, since the edit is a new claim. To retire a record rather than correct it, use [remove](../remove/SKILL.md).

### Link

```
anton item relate   --from <id> --to <id>[,<id>…] --type <type>
anton item unrelate --from <id> --to <id>[,<id>…] --type <type>
```

`--type` is one of these, read from `--from` to `--to`:

| Type | Meaning |
|---|---|
| `relates_to` | a loose association |
| `supersedes` | `--from` replaces or corrects `--to` (newer → older) |
| `part_of` | `--from` is a component of `--to` |
| `resolves` | `--from` answers or closes `--to` |

`updates` is read as `supersedes`; case and separators are ignored. Any other type, including the pipeline's own and the code graph's, is refused. Assert one direction only: traversal reads an edge both ways. `unrelate` suppresses an edge, which also stops the pipeline inferring that pair again; a later `relate` of the pair restores it.

## Output

`item save`: `written` lists the new ids; `noop` lists the existing id for each item whose content was already stored, which wrote nothing. A `warnings` entry naming an item as unembedded means it is saved but not yet searchable by meaning. A failed pipeline save names in `error.written` the ids already committed, so report those rather than nothing.

`item update`: the item's fields after the update; `changed: false` means the values already matched and nothing was written. A `warnings` entry means the patch committed but the re-embed did not, so the item is not yet searchable by its new meaning. An id that names no item is `entity_not_found`.

`item relate` / `unrelate`: `rel_type` is the canonical type written; `noop` lists the targets already in that state. A missing id, a self-edge or a repeated target rejects the whole call and writes nothing. Suppressed edges are hidden from recall and `memory explore`, and shown, marked, by `item get --include-relationships`.

Contract: `item-save`, `item-update`, `item-relate`, `item-unrelate` in the anton-core CLI contract.

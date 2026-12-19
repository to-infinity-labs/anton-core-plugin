---
name: share
description: Saves this conversation's work as one self-contained markdown document for a reader with no access to the project, and copies it to the clipboard. Use for 'write this up for a colleague', 'make this portable' or 'share this as a doc'.
allowed-tools: Read, Write, Bash
---

## What it does

Writes what this conversation produced — files changed, decisions, commands, gotchas, configuration — as one markdown document someone outside the project can follow, then copies it to the clipboard. Prompt-only: no `anton` verb backs it beyond finding the data root.

## How

Pick the 3–5 sections that apply from Overview, Setup, Config Files, Steps, Findings, Decisions, Gotchas, Customization. Quote file contents verbatim in fenced blocks; drop internal ids and paths a reader cannot open. Write the shortest document that carries the decisions, each fact once; show the draft in chat first when the operator asks for a preview.

```
anton report health --full
```

Write it to `<data root>/data/docs/shared/<YYYY-MM-DD>-<slug>.md`, where the data root is the `root` of the `data_root` check that command prints (`~/.anton-core` unless it was moved), and today's date comes from the environment. Copy it with `pbcopy` (macOS), `wl-copy` or `xclip -selection clipboard` (Linux); with none present, say so and give the path.

## Output

The document's path, and whether it reached the clipboard.

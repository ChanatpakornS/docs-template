# Agent memory: rules

Shared, persistent memory for every AI agent and session in this repository. It
lets a new session continue the work without a handover. It follows the
[LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
raw sources stay where they are, and these pages hold short summaries that link
to them.

## Every session

1. **Start:** read [index.md](index.md) and [status.md](status.md). Open other
   pages only when the task needs them.
2. **Work:** record each decision in [decisions.md](decisions.md), and each
   lasting fact on the page it belongs to.
3. **Finish:** if you changed the project or learned something lasting, update
   [status.md](status.md) and append one line to [log.md](log.md).

A session that only answers a question and learns nothing lasting writes nothing.

## Rules

1. **Summaries only.** One or two lines per fact. Leave out logs, command
   output, diffs, and transcripts; link to the source instead.
2. **Source for every claim.** Cite a path, `file:line`, commit, URL, or the
   user with a date. Write "unknown" rather than guess.
3. **One fact, one place.** Link to a fact that lives on another page.
4. **Skip what the repository already shows,** such as code structure.
5. **Fix stale facts** when you find them. When memory and the code disagree,
   trust the code.
6. **Keep pages under about 120 lines.** Fold old items into a short "History"
   line. Never fold `decisions.md` or `log.md`; they are append-only.
7. **No secrets or personal data.** No tokens, passwords, or `.env` values.

## Adding a page

Add a page when a topic outgrows the existing ones, and list it in
[index.md](index.md) in the same change. Start it with:

```markdown
---
title: <page title>
updated: YYYY-MM-DD
sources: [<path or URL>]
---
```

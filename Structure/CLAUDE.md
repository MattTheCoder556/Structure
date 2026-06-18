# CLAUDE.md — research brain

This is a **research second brain**: a folder of markdown files that Claude reads
and writes. Obsidian (optional) is only a viewer — the real artifact is this
folder. No vector DB / RAG; you navigate by the structure documented here.

> Keep this file lean (under ~300 lines). Its #1 job is the routing map below so
> you can find and file things in few tokens. Each subfolder has its own index
> `CLAUDE.md` describing that folder.

## The flow: capture -> codify -> derive

```
raw/      ->     wiki/      ->      output/
(dump)         (the asset)        (deliverables)
```

- **`raw/`** is disposable: paste chats, clips, links, half-thoughts. Never cite
  raw directly in finished work.
- **`wiki/`** is what compounds: each durable topic becomes ONE article, rewritten
  and improved over time. This is the layer worth protecting.
- **`output/`** is derived from the wiki: briefs, decks, docs you actually ship.

## Routing map — what goes where

| Folder | Holds | When to use it |
|--------|-------|----------------|
| `context/` | Who you are + current focus (static) | Read first to ground any answer |
| `raw/` | Unprocessed captures | Dump anything here; triage later |
| `wiki/` | One codified article per topic | The durable knowledge — keep it clean |
| `output/` | Finished artifacts | Anything you produce for an audience |
| `daily/` | Dated log (`YYYY-MM-DD.md`) | One per day: what you found/decided |
| `team/` | Who owns which area + per-member files | Route work to the right person |
| `.claude/skills/` | Repeatable research tasks | deep-research, summarize-source, etc. |

## Rules for Claude

- **Read `context/` first.** `me.md` (how I work) + `focus.md` (current questions)
  ground every research task. Don't guess my goals.
- **Route by ownership.** Check `team/assignments.md` to send research, drafts, and
  reviews to the right person's area.
- **Captures land in `raw/`** unless told otherwise. Promoting raw -> wiki means:
  write/extend a `wiki/` article, then the raw note can be deleted or left as a
  source trail.
- **One wiki article per topic.** Before creating a new one, check `wiki/` for an
  existing article to extend. Link related articles with `[[wikilinks]]`.
- **Cite sources.** A wiki claim should trace to a captured source (a `raw/` note,
  a URL in frontmatter). Don't assert facts without provenance.
- **Log the day in `daily/`** when a research session produces something.
- **Start simple.** Don't create new folders speculatively — add one only when a
  real recurring use appears.

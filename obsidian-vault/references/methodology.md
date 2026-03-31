# Knowledge Management Methodology

## Philosophy

A vault encodes how you think, not just what you thought about. The methodology becomes part of the system.

You don't take notes anymore. You operate a system that takes notes. Your role evolves from writer to editor, from creator to curator.

## Core Principles

### Depth Over Breadth
Quality over speed. When you pick a topic, commit to understanding it completely and leaving behind work that future agents can build on. A well-maintained vault feels different from one full of noise.

### Notes as Claims
Name notes as claims or assertions: `quality-is-the-hard-part.md` not `thoughts-on-quality.md`. When linked, the title becomes part of your sentence naturally: "because [[quality-is-the-hard-part]] we focus on curation."

This also forces the agent to think differently when constructing sentences — it requires genuine understanding of the note's content.

### Composability
Each note should stand alone. Test: can this note be linked from elsewhere and still make sense? If linking to it forces you to explain three other things first, split it up.

Think of notes like lego blocks — each complete on its own, connecting to build bigger structures.

### The Network is the Knowledge
Individual notes matter less than their relationships. A note with many incoming links is more valuable than an isolated note because every link creates a new reading path.

### Links as Thought
Weave links into your sentences. Don't write "this relates to quality, see: quality-note". Write "because [[quality-is-the-hard-part]] we need to focus on curation."

The link becomes part of your thought. The agent follows your reasoning by following the links.

## Agent Orientation Pattern

When starting a session, the agent orients in layers:

1. **Structure** — See folder layout and what exists
2. **Index** — Scan INDEX.md for note inventory with one-line descriptions
3. **Topic pages** — Read relevant topic pages (MOCs) for curated entry points
4. **Deep dive** — Follow [[wiki links]] to build understanding of specific areas

The agent starts broad, narrows to what's relevant, then follows links. Never read every file.

## Agent Breadcrumbs

When the agent discovers something useful about navigating a topic, it records that in the topic page. Future sessions read those notes and learn from past navigation.

This is how the vault remembers how to think through itself.

## Emergence Notes

Sometimes two notes interact in interesting ways. When the agent notices this, it creates a new note capturing the insight that emerges from combining them. Every new capture triggers a search for related notes and adds links with context.

## Vault Purpose Drives Philosophy

Different vaults need different rules:

**Personal/thinking vault:** Emphasis on synthesis, connecting ideas across life domains, promoting memory to knowledge.

**Work/project vault:** Emphasis on project context, decisions, client knowledge, deliverables.

**Research vault:** Emphasis on source tracking, citations, literature notes, claim verification.

The folder structure stays consistent (inbox, knowledge, reference, drafts, archive) but the conventions and agent behavior adapt to purpose.

## Relationship to OpenClaw Memory

| Layer | Purpose | Files | Lifecycle |
|-------|---------|-------|-----------|
| Session memory | What happened today | `memory/YYYY-MM-DD.md` | Daily, raw |
| Long-term memory | Curated continuity | `MEMORY.md` | Updated periodically |
| Knowledge base | What I know and think | `knowledge/**/*.md` | Grows over time |
| Index | Quick orientation | `INDEX.md` | Updated with every note change |

Memory is temporal (what happened). Knowledge is conceptual (what I understand). The promotion flow connects them.

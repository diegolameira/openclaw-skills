---
name: obsidian-vault
description: Manage Obsidian vaults as AI knowledge bases within OpenClaw workspaces. Use when creating, organizing, or maintaining knowledge notes, capturing ideas to inbox, promoting memory insights to knowledge, linking notes with [[wiki links]], maintaining vault indexes, syncing vaults via git, or setting up new project vaults from the workspace template. Triggers on phrases like "capture this", "add to inbox", "create a note", "link this to", "update the index", "sync the vault", "knowledge base", "what do I know about", "vault maintenance".
---

# Obsidian Knowledge Vault

Each OpenClaw workspace IS an Obsidian vault. The workspace folder structure doubles as vault organization — pillars and sub-agents coexist with knowledge management layers.

## Vault Types

**Personal vault** (`workspace-main`): Life management + personal knowledge base.
**Project vaults** (cloned from `workspace-template`): Isolated project/client knowledge.

## Knowledge Layer

These folders sit alongside existing workspace structure (pillars or sub-agents):

| Folder | Purpose | Flow |
|--------|---------|------|
| `inbox/` | Zero-friction capture zone. Anything goes. | Entry point |
| `knowledge/` | Synthesized notes and topic pages (MOCs) | From inbox or memory |
| `knowledge/notes/` | Individual atomic notes | Linked from topic pages |
| `reference/` | External sources — articles, docs, research | Imported material |
| `drafts/` | Content in progress — blog posts, documents | From knowledge |
| `archive/` | Inactive or completed content | End state |

## Note Conventions

**Name notes as claims, not topics.** Instead of `ai-agents.md`, write `agents-need-structured-memory-to-be-useful.md`. When linked, the title becomes part of the sentence naturally.

**Weave links into prose.** Don't write "see also: quality-note". Write "because [[quality is the hard part]] we focus on curation". The link IS the thought.

**Composable notes.** Each note stands alone. If someone follows a link, they shouldn't need to read five other notes first.

**Link aggressively.** After creating or capturing a note, search for related notes and add bidirectional links. The network IS the knowledge.

## INDEX.md

Every vault has an `INDEX.md` at root — a flat list of all knowledge notes with one-line descriptions. This lets the agent orient quickly without opening every file.

Format:
```markdown
# Vault Index

## Topic Pages
- [[knowledge/knowledge-work]] — How knowledge work differs from information processing
- [[knowledge/ai-agents]] — The role of AI agents in personal knowledge management

## Notes
- [[knowledge/notes/quality-is-the-hard-part]] — Depth matters more than breadth in knowledge bases
- [[knowledge/notes/vaults-give-llms-memory]] — Markdown vaults as persistent memory for AI
```

Update INDEX.md whenever notes are created, moved, or deleted.

## Memory → Knowledge Promotion

OpenClaw's `memory/YYYY-MM-DD.md` files are raw session logs. Periodically (during heartbeats or on request):

1. Review recent daily memory files
2. Identify insights, decisions, or learnings worth preserving
3. Create or update a note in `knowledge/notes/`
4. Link the new note to relevant topic pages
5. Update INDEX.md
6. The daily memory file stays as-is (it's a log, not a knowledge base)

This is the bridge between "what happened" and "what I know."

## Topic Pages (MOCs — Maps of Content)

Topic pages live in `knowledge/` and act as curated entry points to a subject. They contain:
- A brief synthesis of the topic
- Links to related notes, woven into prose
- Agent breadcrumbs — observations the agent leaves for future sessions about navigating this topic

Example structure:
```markdown
# Knowledge Work

Knowledge work is fundamentally different from information processing because [[quality is the hard part]]...

## Key Notes
- [[notes/vaults-give-llms-memory]] — why markdown vaults work as AI memory
- [[notes/notes-are-skills]] — every note is a skill in some sense

## Agent Notes
- 2026-03-31: This topic connects strongly to the career-professional pillar. Check there for practical applications.
```

## Vault Operations

### Capture to inbox
Write raw thought to `inbox/YYYY-MM-DD-slug.md`. No formatting required. Process later.

### Process inbox
For each inbox item: refine into a note, link to existing knowledge, move to `knowledge/notes/`, update INDEX.md, delete from inbox.

### Create a knowledge note
1. Name it as a claim
2. Write composable content
3. Search for related notes — add [[wiki links]]
4. Link from relevant topic pages
5. Update INDEX.md

### Search the vault
Use `obsidian-cli search` for titles, `obsidian-cli search-content` for content. For deeper exploration, follow [[wiki links]] from topic pages.

### Vault maintenance
Periodically: review INDEX.md accuracy, check for orphan notes (no incoming links), process inbox items, update topic pages with agent breadcrumbs.

## Git Sync

Vaults are git-versioned. See [references/git-sync.md](references/git-sync.md) for cron setup and sync strategy.

Key points:
- Auto-commit + push on schedule (every 30min recommended)
- Smart commit messages based on changed files
- Pull before commit for multi-device support
- `.gitignore` handles Obsidian config and attachments

## Vault Isolation

Each workspace = separate vault = separate git repo = separate memory. Knowledge NEVER leaks between vaults. This is enforced by workspace boundaries.

- Personal vault (`workspace-main`): Your life, your thoughts, your knowledge
- Project vaults: Cloned from template, isolated per project/client
- The agent only accesses the vault for the active workspace context

## Creating a New Project Vault

1. Clone `workspace-template` repo to `~/.openclaw/workspace-<type>-<name>`
2. Open the new workspace folder as an Obsidian vault
3. Fill in `{{placeholders}}` in CONTEXT.md, USER.md, workspace.config.md
4. The knowledge layer folders (inbox/, knowledge/, reference/, etc.) are already there
5. Start capturing and building knowledge

## Obsidian Setup

When opening a workspace as a vault for the first time:
- Obsidian creates `.obsidian/` automatically
- Recommended community plugins: Obsidian Git (for mobile sync)
- Set attachments folder to `attachments/` in Obsidian settings
- Enable wiki links in Obsidian settings (default)

## Full Methodology

For the complete knowledge management philosophy and principles, see [references/methodology.md](references/methodology.md).

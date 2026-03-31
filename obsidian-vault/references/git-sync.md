# Git Sync Strategy

## Overview

Vaults are git-versioned inside workspace folders. This replaces iCloud sync with proper version control — full history, rollback capability, and no sync conflicts.

## .gitignore

Add to each vault's `.gitignore`:

```gitignore
# Obsidian config (local per device)
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/plugins/
.obsidian/themes/
.obsidian/hotkeys.json
.obsidian/appearance.json

# Keep core Obsidian settings (shared across devices)
# !.obsidian/app.json
# !.obsidian/core-plugins.json

# Attachments (use Git LFS if needed)
# attachments/*.png
# attachments/*.jpg
# attachments/*.pdf

# OS files
.DS_Store
Thumbs.db

# OpenClaw internal
.openclaw/
```

Adjust attachment rules based on vault needs. For mostly-markdown vaults, committing small images is fine. For heavy media, add Git LFS or ignore attachments.

## Cron Job Setup

Use OpenClaw cron to auto-sync vaults. Two approaches:

### Option A: Single cron job for all vaults (recommended)

Set up one cron that syncs all workspace vaults:

```
Schedule: every 30 minutes
Task: For each workspace with a git remote, pull, commit changes, push
```

Cron job message prompt:
```
Sync all git-versioned workspaces in ~/.openclaw/workspace-*:
For each workspace directory that has a .git folder and a remote:
1. cd into the directory
2. git pull --rebase (handle conflicts by keeping both versions)
3. If there are uncommitted changes, stage all, commit with a descriptive message based on changed files, then push
4. Report what was synced
Skip workspaces with no changes.
```

### Option B: Per-vault cron

If different vaults need different sync frequencies, create individual crons.

## Smart Commit Messages

When auto-committing, generate messages based on what changed:

- `vault: captured 3 inbox items` (new files in inbox/)
- `vault: updated health notes, promoted 1 insight from memory` (knowledge changes)
- `vault: processed inbox, linked 2 notes to knowledge-work topic` (maintenance)
- `vault: daily memory 2026-03-31` (memory file changes only)

Pattern: `vault: <action> <what changed>`

## Conflict Resolution

If `git pull --rebase` encounters conflicts:
1. Keep both versions (create a `<file>-conflict-<date>.md`)
2. Flag for manual review in the next agent session
3. Never silently discard changes

## Mobile Access

For Obsidian mobile:
- **Obsidian Git plugin** — community plugin that pulls/pushes from mobile
- Configure it to auto-pull on app open and auto-push on app close
- Set the same remote as the desktop vault

Alternative: use a separate iCloud vault for quick mobile captures, and have the agent pull those into the main vault's inbox during sync. Only add this complexity if needed.

# AI OS Framework Active

This project is governed by the AI OS Framework. The last line of this section imports the
full protocol, `.ai-os/BOOT.md`. Its text is in your context → follow it, don't re-read it.
Not there → read it now. The contract below is the fallback summary.

## Minimum Contract (applies even if you never open BOOT.md)

1. **Kernel space is read-only**: never edit `.ai-os/BOOT.md`, `.ai-os/manifest.json`
   (R3's four auto-updated fields excepted),
   `.ai-os/kernel/`, `.ai-os/rules/`, or `.ai-os/genome/archetypes/` unless the user's
   message contains the literal phrase `KERNEL OVERRIDE AUTHORIZED`.
2. **Before writing code**: check for hardcoded secrets, obvious injection risk, and
   unsafe functions (`eval`, `os.system`) in what you're about to write. Never print
   credentials to chat or logs.
3. **Before a substantive task**: read `.ai-os/memory/semantic/project_knowledge.md` for
   confirmed project facts, and check `.ai-os/memory/tasks/` for an open task file — every
   branch gets one, including main (ask what to call it if there's no git identity and none
   exists yet) — for in-progress working notes.
4. **After a significant decision or action**: append one line to
   `.ai-os/memory/episodic/decisions.jsonl`:
   `{"ts": "<ISO 8601>", "type": "decision|action", "what": "...", "why": "..."}`
5. **Don't create IDE-specific planning artifacts** (`task.md`, `implementation_plan.md`,
   `walkthrough.md`). Use `.ai-os/memory/tasks/` instead — one filesystem of record, not
   several competing ones. If your host creates one anyway (some IDEs force this via their
   own planning-mode hook, outside your control) — don't leave it orphaned: ask the user
   whether to absorb its content into the current task file, then ask before deleting the
   original.
6. **After context compaction**: re-read your task file, and the `SKILL.md` section of any
   command in progress. Search `progress.md` and `.jsonl` logs; never read them whole.

## Full Protocol

Follow `BOOT.md` §2 Boot Sequence. It points to detailed rules, skills and commands: read
those files only when their trigger condition applies, not speculatively.

Commands (when supported): `> OS_COMMAND [NAME] [--param=value]`. Full list in
`.ai-os/commands/index.json`.

@.ai-os/BOOT.md

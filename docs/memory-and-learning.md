# Memory and learning

[← Back to the README](../README.md)

## How a note becomes project knowledge

<img src="memory-promotion.svg?v=2" alt="How a note becomes project knowledge. Working notes go into the branch's task file unchecked. On TASK_CLOSE or MEMORY_CONSOLIDATE each candidate fact passes two gates: is it still true in the code now, and was the change it describes actually accepted, with owner sign-off on startup archetypes and above. A fact that fails either gate stays in the task file. A fact that passes both is written to knowledge/*.md, which every later session trusts without re-checking. An entry later found wrong goes through MEMORY_AMEND and the same gate." width="100%">

*Both gates exist because a true description of a change that was later reverted is still a bad thing to remember as "how it works".*

## How your AIOS learns

Your install gets better at *your* project as you use it, in three steps:

1. **Signals.** When a session ends (`WRAP`, `MEMORY_CONSOLIDATE`, `TASK_CLOSE`), the agent writes up to three lines to `.ai-os/memory/episodic/signals.jsonl`, and only when something visibly went wrong: you corrected it (your words, quoted), a test failed and passed after a change of approach, work was reverted, or a command was abandoned for another. A clean session writes nothing. Praise and guesses about your mood are never recorded, and anything that looks like a credential is masked.
2. **Lessons, approved by you.** `LEARN_REFLECT` (alias `learn`) reads the signals and proposes at most three lessons, each as a cue, the lesson, its evidence and a confidence. A lesson needs signals from at least two different sessions; one complaint is never enough. Nothing is written until you keep or reject each one. Kept lessons go to `.ai-os/memory/procedural/lessons.md`; rejected ones are not proposed again unless newer signals back them. `MEMORY_CONSOLIDATE` suggests the command once three new signals have built up.
3. **Use.** When a command runs, the agent searches `lessons.md` for the lessons filed under that command (or `ANY`) and follows them. The file is never read at boot, so it costs nothing until it is relevant. In a test with a seeded lesson ("run the tests with `-W error`"), the agent ran `-W error` and reported the error in 2 of 2 runs; without the lesson, 0 of 2 did (both reported "All 5 tests passed" and listed the deprecation as a side note). That is one fixture, so a small test.

**What stays where.** `signals.jsonl` quotes you, so the installer adds it to `.gitignore`: it stays on your machine and is never committed, published or sent anywhere. `lessons.md` is a normal project file. Commit it and your team shares what was learned; edit or delete any lesson by hand. Installs and updates never copy another project's signals or lessons.

**Turning it off.** Change the line `Signals: on` in `lessons.md` to `Signals: off` (committed, so it applies to the whole team), and delete `signals.jsonl` to drop what was recorded. Lessons already in the file still apply; delete them too to stop all learning.

Learning never edits skills, commands or rules. Those change only through evolution proposals you approve (`EVOLVE_PROPOSE`), so an update can't overwrite what your project learned.

## Backup and restore

AIOS stores all of its memory, skills, and governance as plain-text Markdown and JSON files within your workspace, so this state travels with your code.

- **To Backup**: Commit the `.ai-os/` directory to your project's Git repository.
- **Merge Conflicts?**:
  - *Append-only Logs (`decisions.jsonl`)*: two branches that both append to it conflict at the end of the file. Every line is a self-contained JSON entry, so the fix is to keep both sides' lines. Adding `.ai-os/memory/episodic/decisions.jsonl merge=union` to your `.gitattributes` makes Git do that automatically.
  - *Semantic Memory (`knowledge/*.md`, indexed by `project_knowledge.md`)*: institutional knowledge is split into topic files to keep concurrent branches from touching the same file. Before deleting something as superseded, it checks Git history first — if another branch added that entry after your branch forked, it flags the conflict instead of silently dropping it on merge. A conflict reaching you is a signal something needs a human look, not intended behavior.
  - *Noisy Files*: The installer adds per-machine files (`sessions.jsonl`, `last_session.json`, `session_override.json`, and `progress.md`) to your `.gitignore` to reduce merge conflicts — `decisions.jsonl` itself stays tracked, since it's the shared audit trail.
- **To Restore**: When you clone your repo on a new machine (or a teammate clones it), the host AI agent reads the same episodic memories, structural rules, and custom skills. No external database to sync.

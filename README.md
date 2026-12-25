# AIOS

*Said "ayos": Tagalog slang for "all good" and "in order".*

AIOS gives AI coding agents a set of rules, a security checklist they run before writing code, and a memory that lasts between sessions. The rules and memory are plain Markdown and JSON files inside your own repository, with a few small helper scripts. It installs on Claude Code, Codex, GitHub Copilot, Cursor, Windsurf and Antigravity/Gemini; so far only Claude Code has been tested in the real host ([details](#what-it-does-not-do)).

<!-- GitHub turns the bare link below into a video player: keep it alone on its line.
     The full-quality file is attached to the v2.16.1 release: don't change that link on a version bump. -->
https://github.com/user-attachments/assets/c77f5053-37d6-4976-a1bc-c13916889a46

[Download the video in full quality](https://github.com/janblade/ai-os/releases/download/v2.16.1/aios-showcase.mp4) (34 MB)

**[Install in three steps](#install)** · [What you get](#what-you-get) · [What it does not do](#what-it-does-not-do) · [Documentation](#documentation)

<img src="docs/how-it-works.svg?v=2" alt="How AIOS works. Your AI coding agent reads a short bridge file such as AGENTS.md or CLAUDE.md, which points to BOOT.md, a small core of rules and pointers. From there the agent uses three things kept in your repository's .ai-os folder: rules, including a security checklist it runs before writing code; memory, holding decisions, project knowledge and per-branch task notes; and skills for planning, review, testing and more, loaded only when a command needs them. Everything is plain Markdown and JSON, committed with your code." width="100%">

## The problem

- **Agents forget.** A new session starts without yesterday's decisions, so you explain the project again.
- **Agents grade their own work.** The agent that wrote the code is the one telling you it is correct.
- **Every teammate's agent knows something different.** What one agent learned stays in one person's chat history.

AIOS keeps decisions, project knowledge and working notes in a `.ai-os/` folder beside your code. Anyone who clones the repository gets the same decisions, project knowledge and task notes, so their agent starts from the same knowledge (session logs stay on each machine). There is no vector database and no external service.

## What it looks like

One of the things AIOS stores is lessons: short instructions tied to a command, which the agent looks up when that command runs. We tested this with one lesson written in by hand ("run the tests with `-W error`") on a small project whose code raises a deprecation warning. A plain test run prints that warning but still passes.

| | Without the lesson | With the lesson |
|---|---|---|
| You say | "Run the tests" | "Run the tests" |
| The agent runs | the plain test command | the tests with `-W error` |
| The agent reports | "All 5 tests passed", with the deprecation as a side note | a failing run, caused by the deprecation |
| Runs that failed on it | 0 of 2 | 2 of 2 |

AIOS was installed on both sides; only the lesson differed. That is one project on Claude Code, with two valid runs each way (a third run without the lesson was blocked by the test harness and not counted): a small test, not a benchmark. In normal use, lessons are proposed from what went wrong in your own sessions, such as your corrections, and no lesson is saved until you approve it.

## Install

1. Clone or download this repository anywhere on your machine. It does **not** go inside your project.
2. Open your project in your AI editor or terminal assistant.
3. Tell the agent: **"Please install AIOS using the instructions in `<path-to-this-repo>/.ai-os-installer/INSTALL_PROMPT.md`"**

The agent copies the `.ai-os/` folder into your project, merges a short bridge file into your existing agent rules without replacing them, and asks for your project name on first boot. It also adds a root `AGENTS.md`, a few `.gitignore` lines and, on Claude Code and Copilot, hook and settings files. Details and upgrading: [Install and upgrade](docs/install-and-upgrade.md).

Each release also comes as two zips on the [Releases page](https://github.com/janblade/ai-os/releases): the full package, and a single-skill edition for hosts that load a `SKILL.md` folder, local-model hosts included. See [Downloads](docs/install-and-upgrade.md#downloads).

## What you get

- **Memory that travels with the repository.** Decisions, project knowledge and per-branch task notes are files you commit. A note is checked against the current code, and against whether the change was accepted, before it becomes permanent. [Memory and learning](docs/memory-and-learning.md)
- **A second opinion by default.** Plan execution and "implement this feature" requests get a review pass (small one-line edits do not): a separate reviewer subagent where the host supports one, a clearly labelled self-review where it doesn't. [Features](docs/features.md)
- **A security checklist before code is written.** The agent checks for hardcoded credentials, injection patterns and unsafe functions. [Features](docs/features.md)
- **A small start-up cost.** The boot read is roughly 5,500–6,500 tokens on a small project; the full rules and skills load only when something needs them. Claude Code repeats part of that cost for each subagent, and the optional Codex add-on loads the full rules at the start. [Token economics](docs/token-economics.md)
- **Commands in plain English.** Say "let's plan the export feature" or "review my changes"; the agent prints one line naming the skill it is using. [Command reference](docs/commands.md)
- **Learning you approve.** The agent proposes lessons from what went wrong in past sessions, needs evidence from at least two sessions, and saves no lesson without your say. The raw signals it works from (up to three lines per session, quoting your corrections) stay in a git-ignored file on your machine. [Memory and learning](docs/memory-and-learning.md)

<details>
<summary><b>Everyday commands</b> (click to expand)</summary>

| Say something like | Command | What happens |
|---|---|---|
| *"I want to add a user dashboard"* | `PLAN_BRAINSTORM` (`feature`) | Asks a few questions to settle the scope before any design or code |
| *"Write the plan for it"* | `PLAN_WRITE` (`plan`) | Writes an ordered, step-by-step plan to `.ai-os/memory/plans/` |
| *"Add a /health endpoint"* | `DEV_IMPLEMENT_REVIEWED` | Implements the task, then reviews it: a separate reviewer where the host has subagents, otherwise the same agent, labelled as such |
| *"Review my changes"* | `REVIEW` | Checks the change for correctness, conventions, security, tests and over-engineering, plus UI and documentation checks when the change touches them |
| *"Run the tests"* | `TEST_RUN` (`test`) | Runs the test suite |
| *"Why does this test keep failing?"* | `HEAL_DIAGNOSE` | Finds the root cause before any fix. The `fix` alias runs it with `--auto-repair` |
| *"Let's stop here for today"* | `WRAP` (`wrap`) | Saves a session summary and the next step, so the next session picks up from there |
| *"I'm done with this branch"* | `TASK_CLOSE` (`close`) | Checks each note against the code, moves the ones that are still true and accepted into project knowledge, and archives the task file |

The full list is in the [command reference](docs/commands.md).

</details>

## What it does not do

- **It does not enforce its rules at the host level, with one exception.** The rules and the security checklist are instructions the agent follows. On Claude Code only, the installer also adds permission rules so the host asks you before the agent's edit tool changes `BOOT.md`, `kernel/`, `rules/` or `genome/archetypes/`. That is a second layer, not a guarantee: `manifest.json` is not covered, and neither is a script that writes a file itself.
- **It does not replace a security scanner.** Keep a dedicated tool such as Semgrep or Snyk in CI.
- **It does not control what a session spends while working.** It only keeps its own start-up cost small. [Token economics](docs/token-economics.md) explains the difference.
- **It was not tested equally on every host:**

| Host | Loads by itself at session start | Tested in the real host |
|---|---|---|
| Claude Code | `BOOT.md` and the task file | Yes, except after compaction |
| GitHub Copilot | `BOOT.md` and the task file | No. The hook command was run on its own, outside the host |
| Codex (optional add-on) | `BOOT.md`, the full rules and the task file | No. The hook command was run on its own, outside the host |
| Cursor, Windsurf, Gemini, others | A short contract; the agent is asked to read `BOOT.md` | No. Follows each host's documentation |

## Documentation

- [Features](docs/features.md): the full feature list.
- [Install and upgrade](docs/install-and-upgrade.md): what gets installed, upgrading, and a daily workflow.
- [Memory and learning](docs/memory-and-learning.md): how notes become project knowledge, how lessons work, backup and merge conflicts.
- [Token economics](docs/token-economics.md): what loads and when, per host.
- [Command reference](docs/commands.md): every common command with an example prompt.

## License

MIT — see [LICENSE](LICENSE). Material adapted from other projects is credited in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

*AIOS v2.16.2*

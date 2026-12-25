# Install and upgrade

[← Back to the README](../README.md)

## Package layout (before install)
The downloaded/cloned package lives anywhere on your machine — not inside your project.
```
ai-os/
├── .ai-os/                          # The OS Kernel
├── .ai-os-installer/                # The Agentic Installer
│   ├── INSTALL_PROMPT.md            # The script you feed to your AI for first install
│   ├── UPDATE_PROMPT.md             # The script you feed to your AI for upgrading
│   └── templates/                   # Bridge file templates (CLAUDE.md, etc.)
└── README.md
```

## Downloads

Each release on the [Releases page](https://github.com/janblade/ai-os/releases) has two zips:

| File | What it is | Use it when |
|---|---|---|
| `aios-<version>.zip` | The full package, the same files as cloning this repository | Your agent can read a multi-file folder and follow `INSTALL_PROMPT.md` |
| `aios-skill-<version>.zip` | AIOS packed as one skill: a folder named `ai-os/` holding `SKILL.md` and its reference files | Your host loads skills from a `SKILL.md` folder, which includes several local-model hosts |

To use the skill edition, unzip it into your host's skills folder so that `ai-os/SKILL.md` sits there. It differs from the full install in three ways:

- The framework files stay inside the skill and are read-only. Your project's `.ai-os/` folder holds only its own memory, genome, manifest and progress log.
- The skill's core is about the size of `BOOT.md`. Rules, skills and the command list are reference files, read only when a trigger calls for one.
- No host hooks are shipped. The skill's own boot steps do their job.

The skill edition is generated from the same files as the full package at every release. It is newer and has had far less use than the full install, and the test suite checks only that it builds.

## First-time installation
1. Download or clone AIOS anywhere on your machine — it does **not** need to be inside your project. Leave it where it downloaded.
2. Open your project in your AI editor or launch your terminal assistant.
3. Open your AI chat and type: **"Please install the AIOS using the instructions in `<path-to-downloaded-package>/.ai-os-installer/INSTALL_PROMPT.md`"**
4. The agent acts as an installer: it copies just the `.ai-os/` folder into your project as its first step, merges the necessary bridge instructions into your existing rules (e.g., `.windsurfrules`, `CLAUDE.md`) without destroying them, and boots up. `.ai-os-installer/` is never copied in, so there's nothing to clean up afterward.
5. On first boot, the OS notices `manifest.json` is unpopulated and runs the **First-Boot Wizard** — it asks for your project name and runs a perception scan (`INFRA_DETECT_STACK`) to map your tech stack.

Once installed, your workspace looks like this:
```
your-project/
├── .ai-os/                          
│   ├── BOOT.md                      # Master boot prompt
│   ├── manifest.json                # Project config & metadata
│   ├── progress.md                  # Living dashboard & status tracker
│   ├── kernel/                      # System self-verification checks
│   ├── rules/                       # Governance rules, security & evolution policy
│   ├── commands/                    # User aliases and command catalog
│   ├── genome/                      # Detected stack DNA & Archetypes
│   ├── memory/                      
│   │   ├── episodic/                # decisions.jsonl, sessions.jsonl, last_session.json,
│   │   │                            # decisions.archive.jsonl (rotated on consolidation),
│   │   │                            # signals.jsonl (session signals, never committed)
│   │   ├── semantic/                # project_knowledge.md (index) + knowledge/*.md + patterns.json
│   │   │                            # + generated/ (regenerable caches, e.g. dataflow_map.json)
│   │   ├── procedural/              # workflows.json + playbooks.md + lessons.md (approved lessons)
│   │   ├── tasks/                   # Active Jira/feature branch working memory
│   │   ├── archived_tasks/          # History of closed tasks (pruned, not unbounded)
│   │   └── plans/                   # Dated approved plans (PLAN_WRITE / ARCHITECT_PLAN)
│   ├── agents/                      # Custom specialized agent profiles
│   ├── scripts/                     # task_identity.py, session hooks, context_footprint.py
│   └── registry/                    # Skill catalogs (.sk/), incl. core.memory.sk
│
├── .gitignore                       # (Updated by installer to ignore OS noise)
├── src/                             # (Your actual app code)
│
├── AGENTS.md                        # Root bridge — universal fallback, always added
└── [Host-Specific Bridge File]      # (Merged by the installer)
    ├── CLAUDE.md                    # ...if using Claude Code, plus .claude/settings.json
    │                                #    (hooks, kernel-edit prompts) and .claude/skills/ai-os-*/
    ├── .windsurfrules               # ...if using Windsurf
    ├── .cursor/rules/ai-os.mdc      # ...if using Cursor (alwaysApply: true frontmatter)
    ├── .github/copilot-instructions.md # ...if using GitHub Copilot, plus .github/hooks/ai-os.json
    └── .agents/AGENTS.md            # ...if using Antigravity/Gemini
```

## Upgrading
**WARNING**: Do **not** overwrite your existing `.ai-os/` folder manually — doing so will wipe out your AI's memory.

1. Download the new version of AIOS anywhere on your machine, as for a first install.
2. Open your AI chat and type: **"Please update my AIOS using the instructions in `<path-to-new-package>/.ai-os-installer/UPDATE_PROMPT.md`"**
3. The agent acts as a safe updater: it copies the new kernel, rules, and skills, while guarding your `memory/` folder so it isn't overwritten, and merges any new settings into your `manifest.json`.

## Efficient workflow

How to get the most out of AIOS in your daily development:

1. **The Boot**: While the bridge files naturally instruct the agent to read `.ai-os/BOOT.md` in the background, LLMs don't always act until spoken to. Begin your first chat of the day with: **`> OS_COMMAND BOOT`** to ensure a verified load of your project's memory.
2. **Branch Auto-Detection (Zero Setup)**: Start a new ticket by checking out a branch (e.g., `git checkout -b feature/JIRA-123`). The OS will automatically detect this branch and create a dedicated, isolated task memory file in `.ai-os/memory/tasks/`, named from a readable slug plus a SHA-256 of the exact branch name (`task-feature_JIRA-123-81ef6e….md`), so `feature/a_b` and `feature_a/b` never share one. It will use this file to log deep technical debugging steps so your main project memory isn't polluted — and it'll do the same even if you work directly on `main`/`release` (solo projects, hotfixes, trunk-based workflows). There's no branch where working notes are allowed to skip straight to permanent project memory unverified; on those protected branches the task file is just *rolling* — periodically drained into `project_knowledge.md` by `MEMORY_CONSOLIDATE` instead of closed all at once by `TASK_CLOSE`. Not in a git repo, or in a detached `HEAD` state with no branch to key off? The OS won't skip task memory or invent a name for you — it checks for an already-open task first, and if it can't find one, it just asks what you're working on before creating the file.
3. **Daily Development**: Code normally! You don't need to micromanage the OS. Just ask your agent to build features, fix bugs, or write tests. The OS's security and design rules govern it silently as it works.
4. **Complex Planning**: If you have a big structural change, don't just tell the agent to code. Which command depends on where you're starting from — the two don't overlap. Starting a whole new idea with no project yet? Type `> OS_COMMAND architect`; the `Architect` skill runs a structured interview through project scaffolding. Already inside this project and planning a feature or fix? Type `> OS_COMMAND feature` (`PLAN_BRAINSTORM`) instead; it clarifies scope through a few rounds of questions, writes a concrete step-by-step plan, then executes it with verification at each step.
5. **Task Completion & Consolidation**: When you finish your feature and are ready to open a Pull Request, tell the agent: **`> OS_COMMAND TASK_CLOSE`** (or just say "summarize and close this task"). The AI reads your task memory, checks each candidate fact two ways — is it still factually accurate, and was the underlying change actually accepted rather than still buggy or awaiting your sign-off — before saving anything to the `semantic/` hub, then archives the task file. Nothing gets promoted to permanent memory just because it was written down.

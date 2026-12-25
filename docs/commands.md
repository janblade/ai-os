# Command reference

[← Back to the README](../README.md)

AIOS commands can be invoked with **natural language** — you don't need exact command syntax; the AI matches your request to the closest command. The tables below list the commands you'll use most; `HELP` or `.ai-os/commands/index.json` has all of them. Every command — built-in or skill-owned — runs through the same invocation pipeline:

<img src="command-invocation-flow.svg?v=2" alt="Command invocation flow. A command arrives typed as OS_COMMAND, through an alias, or as a plain-English request matched to the closest command; all three resolve against commands/index.json. A built-in runs its procedure from BOOT.md; any other command loads its registry SKILL.md. Both print the one-line AI-OS banner, then run the procedure, optionally calling a reviewer subagent or a chained command. The result is verified: on pass a significant decision is logged and memory is written through its gate; on fail the result is reported as not verified, and an evolution is rolled back. Both end in a report to the user." width="100%">

*Blue = built-in · amber = skill command (loads a `registry/*/SKILL.md`) · green = verified · red = not verified · dashed = optional, not every command takes it.*

### Core System
| Command | Alias | Description | Example Prompt |
|---|---|---|---|
| `STATUS` | `status` | Show system health and memory stats | *"Can you check the OS status?"* |
| `HELP` | | List every available command | *"What commands can you run?"* |

### Security & Healing
| Command | Alias | Description | Example Prompt |
|---|---|---|---|
| `SECURITY_AUDIT` | `audit` | Full workspace security review (alias runs `--depth=all`) | *"Please audit the workspace before we commit"* |
| `SECURITY_SCAN_FILE` | `scan` | Security review on a specific file | *"Check auth.ts for security flaws"* |
| `HEAL_DIAGNOSE` | `fix` | Find the root cause of a failure (alias also runs `--auto-repair`) | *"I'm stuck in an error loop, please run a diagnosis"* |
| `HEAL_REPAIR` | `repair` | Execute an auto-repair sequence | *"Go ahead and repair that issue"* |
| `REVIEW_CREDIBILITY` | | Audit docs/claims for overclaims and stale info | *"Review this README for anything that's gone stale"* |

### Planning & Infrastructure
| Command | Alias | Description | Example Prompt |
|---|---|---|---|
| `ARCHITECT_PLAN` | `architect` | Greenfield only: interview an idea into an architecture plan and scaffold | *"I have an idea for a recipe app and nothing is built yet"* |
| `PLAN_BRAINSTORM` | `feature` | Clarify a feature or change inside this project before planning it | *"Let's plan a new user dashboard feature"* |
| `PLAN_WRITE` | `plan` | Write a step-by-step plan to `memory/plans/` | *"Write up the plan for the export feature"* |
| `PLAN_EXECUTE` | | Work an approved plan, with a review pass at the end | *"Execute the approved plan"* |
| `DEV_IMPLEMENT_REVIEWED` | | Implement a small task without a plan, then an independent review | *"Add a /health endpoint"* |
| `REVIEW` | | Review a change through every lens that applies: general, over-engineering, UI, doc credibility | *"Review my changes"* |
| `SIMPLIFY_REVIEW` | `simplify` | Review a diff for over-engineering only | *"Is this diff more complex than it needs to be?"* |
| `INFRA_DISCOVER_MODULES` | `discover` | Profile codebase to detect stack drift | *"Profile the codebase, I just added Next.js"* |
| `INFRA_SCAFFOLD` | | Generate boilerplate project structure | *"Scaffold the project structure for me"* |
| `INFRA_ANALYZE_COMMITS` | `absorb_history` | Seed semantic memory from recent PR-merge history | *"Absorb our commit history into project memory"* |
| `INFRA_MAP_DATAFLOW` | `trace` | Trace a field to every place it's read/stored/emitted, or trace a sink back to its inputs | *"Where does the signup email field end up?"* |

### Memory & Evolution
| Command | Alias | Description | Example Prompt |
|---|---|---|---|
| `WRAP` | `wrap` | Pause the session — save continuity, promote nothing | *"Let's stop here for today"* |
| `TASK_CLOSE` | `close` | Execute the Consolidation Protocol | *"I'm done with this branch, summarize and close the task"* |
| `MEMORY_CONSOLIDATE`| `consolidate`| Extract rules into semantic memory | *"Extract the rules we just learned into memory"* |
| `MEMORY_AMEND` | `amend` | Correct or retract a semantic-memory entry that turned out wrong | *"That convention in the docs is actually what caused this bug"* |
| `LEARN_REFLECT` | `learn` | Propose lessons from repeated session signals; you approve each one | *"What should you learn from my last few sessions?"* |
| `EVOLVE_PROPOSE` | `propose` | Draft a PDCA system upgrade | *"Propose a new command to automate docker builds"* |
| `EVOLVE_APPLY` | `apply` | Apply an approved evolution | *"That proposal looks good, apply it"* |

### Testing
| Command | Alias | Description | Example Prompt |
|---|---|---|---|
| `TEST_RUN` | `test` | Execute the test suite | *"Run the tests"* |
| `TEST_GENERATE` | | AI-assisted test generation | *"Write some robust tests for this new utility"* |

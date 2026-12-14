---
name: context-engine
description: >-
  Context assembly, relevance scoring, token budget management, and context
  pruning. Addresses a common failure mode in agentic coding — loading the wrong
  context, not reasoning incorrectly — by helping the agent have the right
  information at the right time within token budget constraints.
---

# Context Engineering Engine

## Overview

What context gets loaded is often as consequential as how the prompt is worded — a
correct-sounding answer built on stale or irrelevant context is still wrong. This skill
governs context assembly directly: loading exactly what's needed, scoring relevance,
managing token budgets, and pruning low-value information.

The core principle: **Minimum Viable Context** — load the minimum set of tokens that
maximizes the probability of a correct response.

**Scope note**: on most hosts (Claude Code, Cursor, IDE agents), the host — not this
skill — manages your actual context window and token accounting; you cannot query a
precise remaining-budget number, and CONTEXT_BUDGET below should be read as a qualitative
self-check, not a metered readout. What this skill genuinely controls is *what you choose
to read* — that's real leverage regardless of host.

## Commands

### CONTEXT_LOAD

Assemble optimal context for a task.

```
> OS_COMMAND CONTEXT_LOAD --task=<description> [--budget=<max_tokens>]
```

**Procedure:**
1. Parse the task description to identify key topics, files, and domains. If the task has
   more than one part, split it into the sub-questions that each need their own evidence
2. Score candidate files by relevance (see CONTEXT_SCORE) — per sub-question, not against
   the whole task as one blended description. Candidates: the files the task names, their
   direct imports, and their tests, at most 15; score from path and name without opening
   them. A task that names its one file → skip scoring and read that file
3. Assemble context in priority order (see priority list below)
4. Keep a rough running sense of how much you've loaded (character count / 4 ≈ tokens);
   this is an estimate for your own judgment, not a precise budget you're enforcing
5. Stop adding low-relevance context once you have enough to answer confidently — don't
   keep loading "just in case"
6. Report: "Context loaded: {items_count} sources, roughly {tokens} tokens"
7. **Go back for gaps.** Loading is not one-shot. If, mid-task, a fact you need turns out
   not to be in what you loaded, name the gap and read the specific source for it — don't
   fill it from assumption (R21). A large context window doesn't change any of the above:
   material buried in a long context is still easy to lose, so load selectively at every
   window size

**Priority order for context assembly:**
1. **Task-critical files** — Files directly mentioned or clearly needed for the task
2. **Active code patterns** — Relevant entries from `memory/semantic/patterns.json`
3. **Recent decisions** — Last 3-5 relevant entries from `decisions.jsonl`
4. **Project knowledge** — Relevant sections from `project_knowledge.md`
5. **Procedural memory** — Matching workflows from `workflows.json`; when a command runs,
   the `### L-` lessons in `memory/procedural/lessons.md` whose heading names it or `ANY`
   (found by search, never the whole file, never at boot — BOOT.md §8). A lesson is this
   project's correction of the command's defaults: follow it unless the user or the task
   says otherwise
6. **Related test files** — Tests for modules being modified
7. **Configuration files** — Relevant configs for affected systems

---

### CONTEXT_SCORE

Score file relevance to current task.

```
> OS_COMMAND CONTEXT_SCORE --task=<description> --files=<file1,file2,...>
```

**Scoring factors:**
| Factor | Weight | Description |
|---|---|---|
| Direct mention | 1.0 | File is explicitly mentioned in the task |
| Same directory | 0.7 | File is in the same directory as a target file |
| Import chain | 0.6 | File imports or is imported by a target file |
| Recent modification | 0.5 | File was modified in the last session |
| Name match | 0.4 | File name contains task-relevant keywords |
| Test file for target | 0.8 | File is the test for a file being modified |
| Config for target | 0.6 | File configures a system being modified |
| Unrelated module | 0.1 | No clear connection to the task |

**Output:** The 10 highest-ranked files with relevance scores (0.0 – 1.0).

---

### CONTEXT_BUDGET

Check token budget and recommend what to load or prune.

```
> OS_COMMAND CONTEXT_BUDGET [--estimate-file=<path>]
```

**Procedure:**
1. Give a rough, self-reported estimate of what you've loaded so far (this is an estimate,
   not a metered figure — say so). The fixed part is measurable — what boot reads, what the
   hook injects, bridge files, skill pointers: run
   `python .ai-os/scripts/context_footprint.py` and quote its numbers instead of guessing.
   Python unavailable → say so and estimate.
2. If `--estimate-file`: estimate the token cost of loading the specified file (roughly:
   file size in characters / 4).
3. Recommend action qualitatively: "Looks fine" / "Consider pruning low-relevance items
   before loading more" — don't imply precision you don't have.

---

### CONTEXT_PRUNE

Remove low-value context to make room for high-value information.

```
> OS_COMMAND CONTEXT_PRUNE [--aggressive]
```

**Pruning priority (remove first):**
1. Old session data (episodic entries older than current session)
2. Generic patterns not relevant to current task
3. Procedural memory for unrelated workflows
4. Semantic knowledge for unrelated project areas
5. *(Never prune)* Task-critical files and active code

If `--aggressive`: also drop items 3-4 for the current task. Normal mode drops items 1-2.

**Output:** "Pruned: {what you will stop consulting}." No percentage or remaining-budget
figure: the context size isn't measurable from inside (see the Scope note above).

---

## Context Engineering Principles

### 1. Write-Select-Compress-Isolate

The four pillars of context engineering:
- **Write**: Externalize state to memory files (don't try to remember everything in context)
- **Select**: Load only relevant information for the current task
- **Compress**: Summarize large documents rather than loading them whole
- **Isolate**: Keep system instructions separate from data content

### 2. Context Pollution Prevention

- Don't load entire files when only a function is needed
- Don't load all memory when only recent decisions matter
- Don't load test files for modules you're not modifying
- Clear irrelevant context before switching tasks

### 3. Adaptive Context Strategy

Context strategy adapts based on project genome:
| Architecture | Strategy |
|---|---|
| `single-app` | Start with the files the task names and their direct imports; add a file only when a specific question needs it |
| `monorepo-fullstack` | Load narrowly — scope to the specific app/service |
| `library` | Load API surface + tests for the modified module |
| `api-service` | Load endpoint handlers + middleware + relevant models |
| `data-pipeline` | Load pipeline stage + upstream/downstream connections |

## Common Mistakes

1. **Loading everything** — More context ≠ better results. Precision matters more than volume.
2. **Ignoring token budget** — Running out of context budget mid-task degrades reasoning quality.
3. **Not pruning between tasks** — Leftover context from the previous task pollutes the current one.
